# Logger

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

Logger 负责在业务启动前配置进程级日志库，维护统一的输出目录、等级和线程标签，退出时刷盘。步骤编号见 [Runtime · 启动与运行流程](runtime.md#2-启动与运行流程)。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | Runtime 步骤 5，早于所有 Node 及其他基础库组件；关闭为步骤 16，晚于所有 Node 完成清理（S07.2 生命周期） |
| 输出目录 | `ctx.session().log_dir` |
| 每条记录字段 | 时间戳、等级、TID、标签、消息 |
| 标签 | `dflow` 提供线程局部标签 `dflow::SetThreadTag(std::string_view)` / `dflow::GetThreadTag()`。Framework 在以下场景设置为 Node 名：调用 Node 的 `init/start/stop/join/fini/onContextChanged` 期间；`CreateThread` 线程全程；`RegisterCurrentThread` 之后。Framework 内部线程标签为 `runtime`。适配层通过外部库的格式化/Sink 扩展点将标签写入每条日志。Node 也可直接使用外部库原生接口显式附带标签 |
| 等级 | 五级 `DEBUG/INFO/WARN/ERROR/FATAL`，进程全局。初始等级由 `log.level` 指定，默认 `INFO`。运行期由外部库接口查询/修改，立即生效 |
| Sink | 文件 Sink 默认开启，单文件上限 `log.file.max_file_size_mb`（默认 100），最多 `log.file.max_files`（默认 20）个；终端 Sink 由 `log.console`（默认 `false`）控制；ext 通过外部库接口追加/替换/关闭 Sink |
| 信号 | 外部库禁止处理 `SIGINT`/`SIGTERM`/`SIGHUP`；崩溃信号由外部库处理（[Runtime · 关闭请求与退出码](runtime.md#5-关闭请求与退出码)） |
| Node 用法 | 直接使用外部库原生宏/接口，Framework 不再封装 |

## 2. 外部库验收要求

可指定输出目录；支持文件大小轮转；五级等级且可运行期修改；多线程安全；可扩展格式化以写入 TID 与线程标签；可追加/移除 Sink；可显式刷盘关闭；可关闭对 `SIGINT/SIGTERM` 的处理。来源为 S07.2。
