# ParameterManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

ParameterManager 负责把外部参数库接入 Runtime，统一配置加载顺序、校验时机、快照和持久化路径。外部库执行具体的参数存取、校验和变更回调。步骤编号见 [Runtime · 启动与运行流程](runtime.md#2-启动与运行流程)。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7；Node `init(Runtime&)` 之前完成文件加载 |
| 文件路径 | 快照使用 `ctx.getProcessInfo().config_dir / "parameters.json"`，持久化使用 `ctx.getProcessInfo().persistent_dir / "parameter/params.json"` |
| 命名空间 | 每个 Node 的参数以 `<node_name>.` 为前缀声明（`node_name` 取自 `name_`），保证同类型多实例互不冲突 |
| 加载优先级 | `persistent/parameter/params.json` > `parameter.file` > 声明默认值。ParameterManager 初始化时加载两个文件作为“覆盖值”；Node 声明参数时取最高优先级的覆盖值，校验失败则声明返回错误，Node 应使 `init(Runtime&)` 返回 `false` |
| 未使用覆盖值 | `ParameterManager::onNodesInitialized` 中对未匹配任何声明的覆盖键逐条记 WARN |
| 快照 | `ParameterManager::onNodesInitialized` 中将全部参数（名、类型、生效值、来源）写入 `<session>/config/parameters.json` |
| 读取 | Node 使用外部库的缓存读取接口；单个参数读写原子，读者只会看到旧值或新值 |
| 运行期修改 | 外部库接口：先校验，失败拒绝并保持原值；成功后在**修改调用方线程**同步调用变更回调。回调必须非阻塞；Node 若需在业务线程中生效，在回调中仅记录标志，由业务循环在下一周期读取 |
| 持久化 | 仅在显式调用外部库保存接口时写 `persistent/parameter/params.json`（临时文件 + `rename`），不自动保存 |

## 2. 外部库验收要求

支持命名空间、`bool/int/double/string` 及数组、默认值与范围校验；支持“先加载覆盖值、后声明”；线程安全低开销读取；枚举参数及元信息；运行期修改带校验与回调；可保存到指定文件。来源为 S07.5。
