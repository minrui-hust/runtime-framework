# Monitor

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

当前只保留 Monitor 与 Runtime 的接入点。

- Runtime 在[初始化组件](runtime.md#2-启动与运行流程)调用 `init()`，在 `finiComponents()` 中调用 `fini()`。
- Monitor 从 `ctx.getProcessInfo().monitor_dir` 获取目录。单个节点的状态通过 `NodeBase::state()` 查询，状态汇总留待 Monitor 专项设计。
- 部署配置 `monitor` 可省略或填写 `{}`。

采集指标与周期、录制联动、Sink 管理、动态控制和异常告警留待专项设计。[Spec S07.6](../runtime-framework-spec.md#s076-monitor) 的 M01–M07 仅为候选需求。
