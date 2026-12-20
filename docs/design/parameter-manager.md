# ParameterManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与接口

Runtime 持有 ParameterManager，负责集成 [Linux Param 库](linux-param.md)。上层直接访问 `param2::Root::getInstance()`，仅在显式保存参数文件时调用 `runtime.param().save()`。

| 角色 | 职责 |
| --- | --- |
| Node / Module | 使用 param 库声明参数、默认值和校验规则，注册变更回调，通过 `ParamHandle` 读取参数。Node 通过 `params()` 访问自己的参数包，业务侧负责挂载 Module 子包。 |
| Runtime | 负责调用 ParameterManager 的 `init()`、`mount()`、`load()` 和 `fini()`。 |
| ParameterManager | 挂载 Node 参数包，管理参数文件的初始化、加载、启动快照和显式保存。 |
| ext | 处理对外请求，直接调用 Root 查询和修改参数，串行执行修改与保存。 |
| param 库 | 维护参数树，执行参数存取、校验和变更回调。 |

```cpp
namespace dflow {
class NodeBase;

class ParameterManager {
 public:
  explicit ParameterManager(const Context& context);

  bool save();

 private:
  friend class Runtime;
  bool init(const Config& config);
  bool mount(NodeBase& node);
  bool load();
  void fini() noexcept;

  const Context& context_;
  std::filesystem::path default_param_file_;
  std::filesystem::path active_param_file_;
};
}  // namespace dflow
```

## 2. 加载与关闭

组合部署和独立运行使用相同的[启动顺序](runtime.md#2-启动与运行流程)。

| 阶段 | 动作 |
| --- | --- |
| 初始化组件 | Runtime 调用 `parameter_manager_.init(config_.values)`，解析 `parameter.default_param_file` 和 `parameter.active_param_file` 的路径，暂不读取参数值。 |
| 挂载 | 登记全部 Node 信息后，Runtime 在首个 Node 初始化前逐个调用 `parameter_manager_.mount(node)`。 |
| 节点初始化 | 各 Node 在 `init(Runtime&)` 返回前完成参数声明和 Module 子包挂载。此时只使用声明默认值。 |
| 加载 | 全部 Node 初始化成功后，Runtime 调用一次 `parameter_manager_.load()`，有活动文件时通过 `root.load(cfg)` 应用参数，并写入启动快照。 |
| 启动 | `load()` 成功后才调用各 Node 的 `start()`。依赖最终参数值的业务初始化放在此阶段。 |
| 关闭 | 业务线程退出后、Node 的 `fini()` 前，Runtime 调用 `parameter_manager_.fini()`，当前实现为空。此后不再通过 Root 访问参数树。 |

```cpp
bool ParameterManager::mount(NodeBase& node) {
  return param2::Root::getInstance().pack().mount(node.name(), node.params());
}
```

实例名和参数包均通过 `NodeBase` 获取。原有 `param::Root` 参数树与新版 `param2::Root` 相互独立，旧参数不会自动挂载到新树。根包复制实例名，只借用 Node 持有的参数包。名称冲突或重复挂载时返回 `false`，保留已有条目。

**挂载随进程结束。** 正常退出、部分挂载失败和后续启动失败均不卸载参数包。Node 和 Module 保持参数包及 Hook 有效，直到所有参数访问结束。进入销毁阶段后不再访问 Root，也不在同一进程内重新建树或重试启动。

### 2.1 参数文件

`default_param_file` 是只读的出厂默认文件，`active_param_file` 是跨 Session 使用的活动文件。两个路径均相对于部署 JSON 所在目录解析，也可使用绝对路径。配置默认文件时须指定活动路径，两者不能指向同一文件。

| 启动时的文件状态 | `load()` 的行为 |
| --- | --- |
| 活动文件存在 | 只加载活动文件。缺少的键沿用代码声明的默认值，不从出厂文件补齐。 |
| 活动文件不存在，出厂文件存在 | 将出厂文件复制到活动路径，再加载活动文件。复制不得覆盖并发创建的活动文件。 |
| 两个文件均不存在，或未配置文件 | 使用代码声明的默认值。已配置活动路径时，可在首次显式保存时创建文件。 |

首次复制时先写完同目录的临时文件，再用 `renameat2(RENAME_NOREPLACE)` 发布。不支持该操作时尝试用硬链接发布。若其他进程抢先创建活动文件，直接加载已有文件。两种方式都无法安全发布时，加载失败。

删除活动文件后，下次启动会重新执行上述初始化流程。`root.set()` 只修改内存，`runtime.param().save()` 只写活动文件，出厂文件始终只读。

`root.load(cfg)` 忽略未知键，按声明类型转换参数，业务范围由前置 Hook 校验。批量加载允许部分成功，返回 `false` 时已写入的值不回滚。

文件读取、复制、JSON 解析、`root.load()` 或快照生成、写入失败时，`load()` 返回 `false`。Runtime 保留已有活动文件，跳过全部 `start()`，清理资源并返回退出码 4。

启动快照将 `root.describe("", out)` 的结果直接写入 `config/parameters.json`，每个参数包含 `default`、`value`、`read_only` 和 `volatile`。

## 3. 运行期管理

以下 `root` 为 `param2::Root::getInstance()` 返回的引用。

| 调用 | 行为 |
| --- | --- |
| `root.get(path, value)` | 读取当前值或子树，空路径读取整棵树。 |
| `root.describe(path, out)` | 查询默认值、当前值、只读和易失属性。 |
| `root.set(path, value)` | 修改内存中的参数，在调用线程同步执行 Hook。批量写入允许部分成功，详见[写入结果与回调](linux-param.md#写入结果与回调)。 |
| `runtime.param().save()` | 调用 `root.save(cfg)` 导出可持久化参数，再用临时文件和 `rename` 原子替换活动文件。未配置活动路径、导出或写文件失败时返回 `false`。 |

ext 在加载完成后开放请求，将所有 `set()` 和显式保存请求串行执行，避免导出期间参数被修改。关闭时先停止接收请求并等待在途调用结束。

## 4. 集成验证

按 S07.5 验证标量及数组、命名空间隔离、句柄并发读取和变更回调。验证未知键被忽略、快照与 `describe()` 一致、转换失败或 Hook 拒绝导致部分加载时不启动 Node。覆盖正常退出、部分挂载失败和初始化失败，确认销毁参数包前所有相关访问已结束。每次启动使用独立进程。
