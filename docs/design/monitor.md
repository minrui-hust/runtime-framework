# Monitor

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

Monitor 将 Node 和线程快照接入外部监控库，按配置采集运行指标，支持录制状态联动。步骤编号见 [Runtime · 启动与运行流程](runtime.md#2-启动与运行流程)。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7，Log/Trace/Parameter 之后、Node 之前；关闭在所有 Node 完成清理之后、Parameter/Trace/Log 之前 |
| 输出目录 | 默认本地 Sink 写入 `ctx.session().monitor_dir` |
| Runtime 元数据注入 | Monitor 通过 `ctx.getAllNodeInfo()` 读取 Node 快照。Runtime 在初始化 Monitor 时提供线程查询回调，调用 ThreadManager 的 `GetThreadInfo()` 获取线程快照。Monitor 向外部库提供按 TID 查询归属、逻辑名称和调度属性的回调，并注册 `RuntimeCollector`，定期比较两类快照，按变化上报 `node.state` 和 `thread.anomaly`。关闭时注销采集器和回调，等待在途查询完成。 |
| 动态状态联动 | `monitor.detail_on_recording: true` 时，`Monitor::onContextChanged` 监听 `RecordingState`：变为 `kActive` 时调用外部库接口开启详细事件模式，变为 `kIdle` 时恢复配置初始值 |
| 采集控制与 Sink 扩展 | 启动时按 `monitor` 配置段初始化外部库；运行期启停、切换详细模式及追加/替换/关闭 Sink 由业务或 `ext` 直接调用外部库原生接口 |
| 内部线程 | 外部 Monitor 库的后台线程通过 `thread.external` 规则纳管（或自注册为 `shared/monitor`） |
| Node 用法 | 直接使用外部 Monitor 库原生埋点与控制接口，Framework 不再封装 |

## 2. 外部库验收要求

可指定输出目录；支持文件轮转；多线程安全且热路径低开销；支持常驻聚合与按需详细模式及运行期启停；可追加/替换/关闭 Sink；可显式刷盘关闭；支持注入可选的线程元数据查询回调；支持注册自定义 `Collector`（用于 `RuntimeCollector` 及平台扩展如 GPU）；不依赖 `dflow`。来源为 S07.6。
