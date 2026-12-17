# Monitor

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

Monitor 将 Node 和线程快照接入外部监控库，按配置采集运行指标，支持录制状态联动。步骤编号见 [Runtime · 启动与运行流程](runtime.md#2-启动与运行流程)。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7，Log/Trace/Parameter 之后、Node 之前；关闭在所有 Node 完成清理之后、Parameter/Trace/Log 之前 |
| 输出目录 | 默认本地 Sink 写入 `ctx.getProcessInfo().monitor_dir` |
| Runtime 元数据注入 | Runtime 初始化 Monitor 时提供两个内部查询回调，分别返回 Node 运行状态快照（实例名、类型、生命周期状态、变化时间和最近错误）和 ThreadManager 的线程快照。Monitor 向外部库提供按 TID 查询归属、逻辑名称和调度属性的回调，并注册 `RuntimeCollector`，按 Node 状态变化上报 `node.state`。关闭时注销采集器和回调，等待在途查询完成。 |
| 线程异常（可选） | Monitor 或上层 Node 按需分析线程快照。检测漂移时，仅比较存活线程已成功配置且有实际读数的字段。Monitor 可在异常出现或恢复时上报 `thread.anomaly`。未匹配本身不视为异常。 |
| 动态状态联动 | `monitor.detail_on_recording: true` 时，Runtime 通过 `ctx.listen<bool>("recording", ...)` 为 Monitor 注册监听。值为 `true` 时开启详细事件模式，为 `false` 时恢复初始配置。Runtime 在关闭 Monitor 前调用 `unlisten` |
| 采集控制与 Sink 扩展 | 启动时按 `monitor` 配置段初始化外部库；运行期启停、切换详细模式及追加/替换/关闭 Sink 由业务或 `ext` 直接调用外部库原生接口 |
| 内部线程 | 外部 Monitor 库的后台线程通过 `thread.external` 规则纳管，归属为 `shared/monitor` |
| Node 用法 | 直接使用外部 Monitor 库原生埋点与控制接口，Framework 不再封装 |

## 2. 外部库验收要求

可指定输出目录；支持文件轮转；多线程安全且热路径低开销；支持常驻聚合与按需详细模式及运行期启停；可追加/替换/关闭 Sink；可显式刷盘关闭；支持注入可选的线程元数据查询回调；支持注册自定义 `Collector`（用于 `RuntimeCollector` 及平台扩展如 GPU）；不依赖 `dflow`。来源为 S07.6。
