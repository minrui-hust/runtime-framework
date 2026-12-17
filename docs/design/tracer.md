# Tracer

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

Tracer 配置进程共享的采集后端、信号过滤和本地输出，业务通过外部 Trace 库写入信号。步骤编号见 [Runtime · 启动与运行流程](runtime.md#2-启动与运行流程)。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7，Log 之后、Node 之前；关闭在所有 Node 完成清理后 |
| 输出目录 | 默认本地 Sink 写入 `ctx.getProcessInfo().trace_dir` |
| 采集控制 | 启动时按 `trace.include` / `trace.exclude`（信号名前缀，`*` 表示全部）设置；exclude 优先。运行期控制与信号查询使用外部库接口 |
| Sink 扩展 | ext 通过外部库接口追加/替换/关闭 Sink |
| Node 用法 | 直接使用外部库原生接口 |

## 2. 外部库验收要求

可指定输出目录；多线程安全；可枚举已注册信号及元信息；可按前缀启停采集；可追加/替换/关闭 Sink；可显式刷盘关闭。来源为 S07.3。
