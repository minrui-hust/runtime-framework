# LogManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

LogManager 只负责进程级 Log 库的初始化和关闭。Runtime 按值持有 LogManager，构造时注入同一个 Context 的只读引用。

```cpp
namespace dflow {
class LogManager {
 public:
  explicit LogManager(const Context& ctx) : ctx_(ctx) {}

  bool init(const Config& cfg);
  void fini() noexcept;

 private:
  const Context& ctx_;
};
}  // namespace dflow
```

- `init`（[Runtime 初始化组件](runtime.md#2-启动与运行流程)）：从 `ctx_.getProcessInfo().log_dir` 读取输出目录，按 `cfg.log` 配置初始等级和默认 Sink，初始化 Log 库。失败时清理已申请的资源并返回 `false`，Runtime 向 stderr 报错并返回退出码 `4`。
- `fini`：所有 Node、Monitor 和 TraceManager 清理完成后，刷盘并关闭 Log 库。

调用方直接使用 Log 库原生宏和接口写日志、按需附带模块或 Node 标签、查询或修改全局等级。上层 Node 直接通过 Log 库追加、替换或关闭 Sink。LogManager 不维护线程标签，也不封装这些操作。

日志从 LogManager 初始化成功时开始记录。在此之前只向 stderr 报告启动失败原因，其他日志不记录、不缓存、不回放。`--check` 和 `--list-nodes` 不初始化日志库，错误直接写入 stderr。日志开头的进程、配置来源和 Session 目录是就绪后的摘要。

INFO 用 `starting`、`running`、`stopping`、`stopped` 分隔正常运行的四个阶段，记录加载成功的库、节点来源、参数文件、启动完成和退出过程。DEBUG 另记录后续组件初始化和各节点生命周期回调。

日志就绪后框架直接使用 g3log 原生宏，关闭后不再记录。日志等级使用 `DEBUG`、`INFO`、`WARNING`、`ERROR`、`FATAL`。配置中的 `WARN` 对应 `WARNING`。可回滚的错误使用 `G3LOG(ERROR)`。原生 FATAL 会终止进程，无法完成有序清理。

日志等级在启动时注册，运行期间调整阈值只更新原子开关。文件 Sink 使用行缓冲，分卷和关闭时检查 `fflush` 和 `fclose` 的结果。强制终止时，异步队列里尚未写出的消息仍可能丢失。行缓冲不保证断电持久性。

### 启动配置

| 配置项 | 默认值 | 含义 |
| --- | --- | --- |
| `log.level` | `INFO` | 进程初始日志等级 |
| `log.max_file_size_mb` | `100` | 单个日志文件大小上限（MB），达到上限后新建文件继续写入 |
| `log.console` | `false` | 是否启用终端 Sink |

文件 Sink 默认开启。当前 Session 内不限制日志文件数量，不删除或覆盖旧文件。历史日志由 SessionManager 在轮转时随所属 Session 一并清理。

## 2. 外部库验收要求

- 进程内共享，支持多线程并发写入。终端和文件统一按本地时间显示到微秒（`YYYY-MM-DD HH:MM:SS.ffffff`）。每条日志自动包含时间戳、等级和 TID，支持调用方附带标签。
- 支持 `DEBUG/INFO/WARN/ERROR/FATAL` 五级，运行期修改全局等级立即生效。
- 支持指定输出目录、按大小分文件、显式刷盘和关闭。支持追加、替换或关闭 Sink。
- Log 库处理崩溃信号，`SIGINT`、`SIGTERM`、`SIGHUP` 由 [Runtime](runtime.md#5-关闭请求与退出码) 处理。
