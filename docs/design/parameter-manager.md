# ParameterManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与接口

Runtime 持有一个 ParameterManager，负责管理参数文件、启动快照和运行期管理请求。ParameterManager 在访问参数树时通过 `param::Root::getInstance()` 按需获取进程级单例。

| 角色 | 职责 |
| --- | --- |
| Node / Module | 使用 param 库声明参数、默认值和校验规则，注册变更回调，通过 `ParamHandle` 读取参数。Node 通过 `params()` 访问自己的参数包，业务侧负责挂载 Module 子包。 |
| Runtime | 获取各 Node 的参数包，统一调用 `mount()`、`load()` 和 `fini()`。 |
| ParameterManager | 管理 Root 下的 Node 挂载，确定文件路径，加载并应用参数，检查未使用的配置项，保存启动快照，向 ext 提供查询、修改和显式保存接口。 |
| ext | 负责对外通信，将请求转交给 `runtime.parameters()`。 |
| param 库 | 维护参数树，执行参数存取、校验和变更回调。 |

```cpp
namespace dflow {
class ParameterManager {
 public:
  explicit ParameterManager(const Context& context);

  bool get(const std::string& path, Config& value) const;
  bool set(const std::string& path, const Config& value);
  bool save();

 private:
  friend class Runtime;
  bool init(const Config& config);
  bool mount(const std::string& name, param::ParamPack& pack);
  bool load();
  void fini();

  const Context& context_;
  std::filesystem::path default_param_file_;
  std::filesystem::path active_param_file_;
};
}  // namespace dflow
```

## 2. 加载与关闭

组合部署和独立运行使用相同的[启动顺序](runtime.md#2-启动与运行流程)。

| 步骤 | 动作 |
| --- | --- |
| 7 | Runtime 调用 `parameter_manager_.init(config_)`，解析 `parameter.default_param_file` 和 `parameter.active_param_file` 的路径，暂不读取参数值。 |
| 8 | 所有 Node 就绪后，Runtime 逐个调用 `parameter_manager_.mount(name, node.params())`，以实例名为根键挂载参数包。 |
| 9 | 各 Node 在 `init(Runtime&)` 返回前完成参数声明和 Module 子包挂载。此时只使用声明默认值。 |
| 10 | 全部 Node 初始化成功后，Runtime 调用一次 `parameter_manager_.load()`，应用参数、检查未使用项并写入启动快照。 |
| 11 | `load()` 成功后才调用各 Node 的 `start()`。依赖最终参数值的业务初始化放在此阶段。 |
| 13 | 业务线程退出后、Node 的 `fini()` 前，Runtime 调用 `parameter_manager_.fini()`，统一清除本次运行的挂载。 |

`mount()` 只建立引用，参数包始终由 Node 持有。挂载后新增的参数直接出现在同一棵树中。实例名与 Root 已有键冲突或根包容量不足时返回 `false`，保留已有条目。Root 的键直接引用 `ctx.getNodeInfo(name).name`。该字符串由 Context 持有，挂载期间保持不变。

### 2.1 参数文件

`default_param_file` 是只读的出厂默认文件，`active_param_file` 是跨 Session 使用的活动文件。两个路径均相对于部署 JSON 所在目录解析，也可使用绝对路径。配置默认文件时须指定活动路径，两者不能指向同一文件。

| 启动时的文件状态 | `load()` 的行为 |
| --- | --- |
| 活动文件存在 | 只加载活动文件。缺少的键沿用代码声明的默认值，不从出厂文件补齐。 |
| 活动文件不存在，出厂文件存在 | 将出厂文件复制到活动路径，再加载活动文件。复制不得覆盖并发创建的活动文件。 |
| 两个文件均不存在，或未配置文件 | 使用代码声明的默认值。已配置活动路径时，可在首次显式保存时创建文件。 |

删除活动文件后，下次启动会重新执行上述初始化流程。`set()` 只修改内存，`save()` 只写活动文件，出厂文件始终只读。

加载前校验已声明参数的类型和范围，未匹配声明的键逐项记 WARN。文件不可读、复制失败、JSON 解析失败、参数校验失败或快照写入失败时，`load()` 返回 `false`。已有活动文件损坏时保留原文件，Runtime 跳过全部 `start()`，执行回滚并返回退出码 4。

启动快照写入 `ctx.getProcessInfo().config_dir / "parameters.json"`，记录参数名、类型、生效值和来源。快照仅用于本次运行留档。

## 3. 运行期管理

| 调用 | 行为 |
| --- | --- |
| `get(path, value)` | 按路径读取当前值或子树，空路径读取整棵参数树。 |
| `set(path, value)` | 修改单个参数。校验失败时返回 `false` 并保留原值。成功后在调用线程同步执行变更回调，不自动保存。 |
| `save()` | 将可持久化参数写入 `active_param_file`，使用临时文件加 `rename` 原子替换。未配置活动路径或写入失败时返回 `false`。 |

ext 在参数加载完成后开放管理请求，关闭时先停止接收请求并等待在途调用结束。正常退出和启动失败时，`fini()` 遍历 Root 顶层，仅移除键的字符串视图指向本次 Context 中对应实例名存储的条目。名称相同但存储地址不同的已有条目原样保留。第一版仅提供 `mount()`，业务侧无需管理 Root。

## 4. 集成验证

按 Spec S07.5 验证标量及数组、命名空间隔离、类型与范围校验、线程安全的句柄读取和变更回调。集成时还需验证参数元信息枚举及部分挂载失败后的清理，确保后续运行可复用相同实例名。
