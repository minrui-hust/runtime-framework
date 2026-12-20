# Linux Param 库设计

[组件设计索引](../runtime-framework-design.md#3-组件设计索引)

**草案**。以 param 仓库 `20f9e93` 为基线，改造成独立的 Linux C++17 共享库。保留参数树、类型化句柄、校验和变更通知，移除固件依赖。库只处理内存中的参数和 JSON 数据，不管理文件，不创建后台线程。

## 1. Linux 化改造

| 现有实现 | 改造方法 |
| --- | --- |
| Kconfig、west、`dmd_hal`、`CONFIG_PARAM_HOST_PORT` | 使用独立 CMake 工程，保留 `<param/param.h>` 入口，安装 `libparam.so`、公共头文件和 `param::param` 目标。 |
| `Root` 管理参数树和 Flash A/B 分区 | 保留根包和 `getInstance()`。删除 `Storage`、分区切换、CRC/MD5、脏标记及 `Save/Load/Erase(Storage*)`。 |
| ArduinoJson、`host/param_json_store.*` | `param2::Config` 统一为 `nlohmann::json`。读写接口使用引用传参，保留嵌套 JSON 导入、导出，删除文件读写和其余 `host/` 适配代码。 |
| `etl::flat_map`、`etl::string_view` | 用 `std::map<std::string, std::unique_ptr<ParamBase>>` 持有键和条目，取消每包 32 项限制。 |
| `etl::delegate`、`SchedulerLock` | 回调改用 `std::function`，全局互斥锁替换为 `std::shared_mutex`。 |

## 2. 类与接口

| 类 | 设计 |
| --- | --- |
| `Root` | 在共享库的 `.cpp` 中定义 `getInstance()`，主程序和动态库通过同一份 `libparam.so` 访问根包。 |
| `ParamPack` | 管理参数和子包的统一命名空间。拥有叶子参数，挂载子包时只保存引用。 |
| `ParamBase` / `ParamT<T>` | 仅供库内部使用。基类提供类型擦除，派生类保存声明默认值、当前值和属性。叶子写入由参数包统一管理。 |
| `ParamHandle<T>` | 只读句柄。注册时绑定叶子对象，`get()` 返回值副本，无需查路径或解析 JSON。 |

### 接口声明

管理操作统一由 `Root` 暴露。`ParamPack` 负责声明参数、挂载子包和注册包级回调，业务侧通过 `ParamHandle<T>` 读取当前值。以下省略内部存储和模板实现。

```cpp
namespace param2 {
using StringView = std::string_view;
using Config = nlohmann::json;
using ConstConfig = const Config&;

enum ParamAttribute : std::uint8_t {
  PARAM_ATTR_DEFAULT   = 0,
  PARAM_ATTR_VOLATILE  = 1 << 0,
  PARAM_ATTR_READ_ONLY = 1 << 1
};

template<class T>
class ParamHandle {
  static_assert(!std::is_reference_v<T> &&
                !std::is_same_v<std::decay_t<T>, std::string_view>,
                "Parameter values must own their data");
  static_assert(!std::is_pointer_v<std::decay_t<T>> &&
                !std::is_null_pointer_v<std::decay_t<T>>,
                "Use mount() for packs and std::string for text");
 public:
  using value_type = T;
  ParamHandle() = default;
  bool valid() const;
  explicit operator bool() const;
  T get() const;
};

class ParamPack {
 public:
  ParamPack() = default;
  ParamPack(const ParamPack&) = delete;
  ParamPack& operator=(const ParamPack&) = delete;
  ParamPack(ParamPack&&) = delete;
  ParamPack& operator=(ParamPack&&) = delete;

  using PreSetCallback = std::function<bool(const StringView&, ConstConfig)>;
  using PostSetCallback = std::function<void(const StringView&)>;

  template<class T>
  ParamHandle<T> add(const StringView& name, T def = T{},
                     ParamAttribute attr = PARAM_ATTR_DEFAULT);
  bool mount(const StringView& name, ParamPack& child);
  void setPreSetHook(PreSetCallback cb);
  void setPostSetHook(PostSetCallback cb);

 private:
  friend class Root;
  ParamPack* parent_ = nullptr;  // 非拥有指针，根包和未挂载的包为空

  bool read(const StringView& path, Config& value, bool include_volatile) const;
  struct WriteResult {
    bool has_succeed = false;
    bool has_failed = false;

    void merge(WriteResult child) {
      has_succeed |= child.has_succeed;
      has_failed |= child.has_failed;
    }
  };
  WriteResult write(const StringView& path, ConstConfig value,
                    bool include_read_only);
  bool describe(const StringView& path, Config& out) const;
};

class Root {
 public:
  static Root& getInstance();
  Root(const Root&) = delete;
  Root& operator=(const Root&) = delete;

  ParamPack& pack() { return pack_; }

  bool get(const StringView& path, Config& value) const {
    return pack_.read(path, value, true);
  }
  bool set(const StringView& path, ConstConfig value) {
    return !pack_.write(path, value, false).has_failed;
  }
  bool load(ConstConfig cfg) { return !pack_.write("", cfg, true).has_failed; }
  bool save(Config& cfg) const;
  bool describe(const StringView& path, Config& out) const {
    return pack_.describe(path, out);
  }

 private:
  Root() = default;
  ParamPack pack_;
};
}  // namespace param2
```

- `ParamPack` 禁止复制和移动，保持挂载地址稳定。`add()` 和 `mount()` 共享名称空间，名称不能为空、包含 `/` 或与当前包已有条目重名。注册失败保留已有条目，`add()` 返回无效句柄，`mount()` 返回 `false`。
- `add<T>()` 在编译期拒绝引用、裸指针、`nullptr_t` 和 `std::string_view`。文本参数使用 `std::string`，名称和路径仍可使用 `StringView`。子包通过 `mount(name, child)` 按引用挂载，父包不接管所有权。
- `get/set/describe` 使用相对于根包的路径，空路径表示整棵树。`get/describe` 查询不存在的路径返回 `false`。写入时未知参数按[校验与更新](#3-校验与更新)处理。
- `read/write` 递归访问子包时原样传递内部标志位。公开接口不接收标志位。

### 单一挂载约束

每个子包只能挂载一次，`parent_` 记录其唯一父包。建树时串行执行 `parent.mount(name, child)`。

1. 拒绝将根包作为子包。若 `child.parent_ != nullptr`，无论同父异名还是跨父挂载，均返回 `false`。
2. 从 `parent` 自身沿 `parent_` 向上检查，遇到 `child` 就拒绝，覆盖自挂载和祖先回挂。
3. 在父包中用 `try_emplace` 插入。仅在插入成功后设置 `child.parent_ = this`，失败不影响后续合法挂载。

查重只需读取一个指针，防环只需遍历父链。父子包在挂载期间均须保持有效。

### 使用示例

```cpp
bool example() {
  // 声明和挂载，子包在挂载期间保持有效
  static param2::ParamPack filter;
  auto gain = filter.add<double>("gain", 1.0);
  if (!gain || !filter.add<int>("count", 0, param2::PARAM_ATTR_VOLATILE))
    return false;

  auto& root = param2::Root::getInstance();
  if (!root.pack().mount("filter", filter)) return false;

  // 启动加载和运行期修改
  if (!root.load({{"filter", {{"gain", 1.5}}}})) return false;
  if (!root.set("filter/gain", 2.0)) return false;

  // 业务侧直接读取，管理侧按路径查询和导出
  const double current = gain.get();
  param2::Config value, info, saved;
  return root.get("filter/gain", value) && value == current &&
         root.describe("filter/gain", info) && root.save(saved);
}
```

示例中 `saved` 为 `{"filter":{"gain":2.0}}`，易失项 `count` 不导出。`info` 为以下对象。

```json
{
  "default": 1.0,
  "value": 2.0,
  "read_only": false,
  "volatile": false
}
```

`default` 保留注册时的值，后续写入只更新 `value`。两者沿用参数自身的 JSON 转换。自定义结构体序列化为对象时仍作为一个叶子返回。调用方可从 `value` 判断 JSON 类型，库不输出 `type`，无需注册 C++ 类型名。

### 旧接口迁移

- 子包挂载由 `parent.add(name, &child)` 改为 `parent.mount(name, child)`，`add<T>()` 仅用于声明叶子参数。
- 取消全局 `param::Get/Set`、`PARAM_ROOT()` 和 `PARAM_ROOT_PACK()`。使用 `Root::getInstance()` 获取根实例，调用 `root.pack()` 访问根包。
- 移除 `ParamPack::params()` 和 `param<T>()`。原先通过裸指针读取的代码改用句柄，按路径读写改用 `root.get/set`，枚举改用 `root.describe()`。
- 直接使用 ArduinoJson 或 ETL 的调用点需适配。原有包级 Hook 名称不变，回调可直接传入函数或 lambda。

## 3. 校验与更新

| 属性 | 查询 `get()` | 运行期修改 `set()` | 启动加载 `load()` | 导出 `save()` |
| --- | --- | --- | --- | --- |
| 默认 | 包含 | 允许 | 加载 | 包含 |
| `PARAM_ATTR_READ_ONLY` | 包含 | 拒绝 | 加载 | 包含 |
| `PARAM_ATTR_VOLATILE` | 包含 | 允许 | 加载 | 排除 |

- **加载与导出**。调用方在建树后、开始运行前调用 `load()`。输入中显式配置的易失项也会生效，但 `save()` 不导出该项。只读项允许加载，运行期通过 `Root::set()` 修改时返回 `false`。
- **保存**。`Root::save(cfg)` 从空 JSON 对象开始构建临时结果，成功后与 `cfg` 交换，完整替换原内容。没有可导出参数时输出 `{}`。导出失败返回 `false`，保留 `cfg` 原内容。
- **校验**。业务范围校验沿用包级 `setPreSetHook`，参数为相对路径和待写值，返回 `false` 拒绝写入。
- **转换**。`set()` 和 `load()` 在锁外直接调用 `cfg.get<T>()` 构造临时值，自定义类型通过 `from_json` 适配。转换抛出异常时保留该项原值，继续处理其他项。数值转换沿用 `nlohmann::json` 的行为，暂不额外检查截断或越界。
- **更新粒度**。数组和自定义结构体各算一个叶子，完整转换和校验通过后才写入。定长数组沿用 `nlohmann::json` 的转换行为，超出长度的元素可能被忽略。需要严格长度时由前置 Hook 检查原始数组。
- **自定义类型**。参数值须自持有数据。赋值抛异常时，类型自身须保证原值不变。库将该叶子记为失败，继续处理其他项，不额外备份或回滚。

### 写入结果与回调

`set()` 和 `load()` 逐项生效，成功项不回滚，未提供的项保持原值。各包通过私有的 `WriteResult::merge()` 逐项合并子树结果。`has_succeed` 表示至少一项写入成功，决定是否调用该包的后置 Hook。`has_failed` 表示至少一项失败，`Root` 对外返回 `!has_failed`。

| 本包结果 | `has_succeed` | `has_failed` | 作为根包时的返回值 | 后置 Hook |
| --- | --- | --- | --- | --- |
| 全部成功 | true | false | true | 调用 |
| 部分成功 | true | true | false | 调用 |
| 全部失败 | false | true | false | 跳过 |
| 无待写项 | false | false | true | 跳过 |

| 情况 | 处理 |
| --- | --- |
| 未知路径或未知键 | 忽略，不计失败，不触发该项回调。仅含未知项时返回 `true`。 |
| 已知叶子转换、赋值失败或 `set()` 写入只读项 | 当前项失败，保留原值，继续处理兄弟项。 |
| 已知子包收到非对象值、前置 Hook 拒绝或抛异常 | 当前写入目标失败。若目标是包，跳过整棵目标子树，继续处理兄弟项。 |
| 后置 Hook 抛异常 | 保留已生效的值，报告通知异常，继续处理其他项，不改变写入结果。 |

- 写入入口用 `std::string` 保存规范化路径，去掉首尾斜线并合并连续斜线。空路径表示整树，仅含斜线的路径按未知路径忽略。过滤、Hook 和更新共用这份路径，调用方修改原字符串不影响写入目标。
- 路径准备、JSON 复制或过滤抛异常时，`set()` 和 `load()` 返回 `false`，不调用 Hook，不修改参数。进入逐项更新后仍允许部分成功。
- 先按声明递归过滤未知键，逐层跳过过滤后为空的包。无待写项时返回 `WriteResult{}`，前后置 Hook 均不调用。已知包收到非对象值仍记为失败。过滤只到叶子为止，自定义结构体内部的空对象或未知字段由 `from_json` 处理。前置 Hook 从父包到子包执行。
- 前后置 Hook 使用相同的相对路径。例如 `set("a/b", obj)` 写入子包时，根包和 `a` 分别收到 `"a/b"` 和 `"b"`，目标包 `b` 收到空路径。批量递归进入的子包收到空路径和对应子树，只有前置 Hook 接收待写值。
- 每个有成功写入的包在遍历结束后调用一次后置 Hook，顺序从子包到父包。同值写入也算成功，全部失败或仅有忽略项的包不通知。Hook 可读取参数，禁止递归调用 `set()` 或 `load()`。

## 4. 并发与生命周期

整个进程的参数树共用一把 `std::shared_mutex`，在 `libparam.so` 的 `.cpp` 中定义唯一实例。所有参数类型使用同一套同步方式。读与读可并发，读与写、写与写互斥，即使访问不同参数也一样。

仅在叶子参数 `ParamT<T>` 的两个内部函数中加锁。

- `getValue()` 用 `std::shared_lock` 复制当前值并返回副本。`ParamHandle<T>::get()`、`Root::get()`、`Root::save()` 和 `Root::describe()` 均通过它读取当前值。
- `setValue()` 用 `std::unique_lock` 更新单个参数值。`Root::set()` 和 `Root::load()` 逐项调用它。调用方串行发起写请求。
- **锁范围**。路径查找、参数包递归遍历、JSON 转换、校验和前后置 Hook 均在锁外执行。Hook 可通过句柄读取参数。自定义类型的复制、赋值和析构可能在持锁时执行，期间禁止调用参数库的读写接口，以免递归加锁。
- **一致性**。只保证单个叶子值的读写互斥。整包 `get()`、`save()` 和 `describe()` 逐项读取，并发写入时可能同时包含新旧值，不保证同一时刻的快照。
- **Hook 注册**。调用方仅在初始化阶段调用 `setPreSetHook()` 和 `setPostSetHook()`，在首次 `load()` 或 `set()` 前完成注册。运行期间禁止新增、替换或清空 Hook。库不为 Hook 注册额外加锁。
- **对象寿命**。初始化阶段完成建树，运行期间只修改参数值，不增删条目，不提供 `remove()`。子包须在挂载期间保持有效。句柄不延长叶子寿命，所属包销毁前须停止使用句柄。

## 5. 缺陷修复与回归测试

以下位置对应改造前的 param 源码。

| 位置与风险 | 修复及验证 |
| --- | --- |
| `param.cpp:314` 子包注册误查子包自身，可能覆盖父包已有条目，也会误拒绝父子同名 | 验证 `mount()` 在编译期拒绝 `nullptr` 和临时子包。在父包用 `try_emplace` 插入。验证与已有叶子、子包重名时均失败且原句柄仍可读，子包内部有同名键时允许挂载。 |
| `param.h:200` 容器保存非拥有的字符串视图，调用方修改或释放名称后键可能失效 | 复制键名。用临时字符串注册，销毁原字符串后仍能按原名查询。 |
| `param.h:242` 首个错误导致后续合法项未处理，非对象输入可能被当作空对象接受 | 验证中间项转换抛出异常时，前后合法项均生效，失败项保持原值，整体返回 `false`。子包收到标量时拒绝该子树并继续处理兄弟项。 |
| `param.h:68,151` 普通布尔脏标记在值锁外更新，并发访问存在数据竞争 | 随 Flash 路径删除脏标记。用 TSan 验证多线程读取与写入同一参数、不同参数。 |

- 编译期检查包不可复制、不可移动，验证 `add<int&>()`、`add<std::string_view>()`、`add("child", &child)` 和 `add("key", nullptr)` 均无法编译。验证空名称、含斜线名称和重名均被拒绝。
- 验证同父异名、跨父挂载、自挂载、祖先回挂和挂载根包均失败。未挂载的子包因名称冲突被拒绝后，`parent_` 仍为空，换名可成功挂载。
- 覆盖四种写入结果及其向父包的合并。仅含未知键的嵌套子树应返回成功，各层前后置 Hook 调用次数均为零。混合写入时仅跳过空分支。验证嵌套包的 Hook 路径、整包否决、前后置异常和兄弟项继续处理。

对 `set()` 和 `load()` 分别验证字符串写入整数、数组元素转换失败、自定义 `from_json` 或赋值抛异常及前置 Hook 拒绝写入时，该项保留原值。定长数组分别验证默认转换和前置 Hook 拒绝超长输入。

复用含旧键和易失项的 `cfg` 调用 `save()`，验证成功后仅保留当前可导出的参数，无可导出项时得到 `{}`。模拟序列化失败，验证返回 `false` 且原内容不变。

验证只读项可加载、可导出、运行期写入失败，易失项可加载、可查询、可修改且不导出。对嵌套子包验证相同规则。验证批量写入部分成功时对应包只通知一次，全部失败时不通知。

验证 `describe()` 查询叶子、子包和整包，覆盖自定义结构体、属性标志及写入后默认值不变。

以 CTest 替换依赖固件的示例测试。验证外部不能直接调用参数包的私有读写和查询函数，或通过公开接口删除条目、直接写入叶子。补测单包超过 32 项、跨动态库共享根包、原有调用示例、同值写入通知和批量 Hook 顺序。验证跨包并发读、全局读写互斥、嵌套遍历和 Hook 中读取句柄不会递归加锁。并发写入时，整包读取只检查每个叶子值的完整性。对比全局互斥锁与全局读写锁在同一参数和不同参数上的并发读取吞吐与 P99，标量和数组分开统计。
