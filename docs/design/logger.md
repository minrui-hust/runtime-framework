# Logger

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

Logger 只负责进程级 Log 库的初始化和关闭。Runtime 按值持有 Logger，构造时注入同一个 Context 的只读引用。

```cpp
namespace dflow {
class Logger {
 public:
  explicit Logger(const Context& ctx) : ctx_(ctx) {}

  bool init(const Config& cfg);
  void fini() noexcept;

 private:
  const Context& ctx_;
};
}  // namespace dflow
```

- `init`（[Runtime 步骤 5](runtime.md#2-启动与运行流程)）：从 `ctx_.getProcessInfo().log_dir` 读取输出目录，按 `cfg.log` 配置初始等级和默认 Sink，初始化 Log 库。失败时清理已申请的资源并返回 `false`，Runtime 向 stderr 报错并返回退出码 `4`。
- `fini`（步骤 16）：所有 Node 清理完成、Runtime 内部线程停止后，刷盘并关闭 Log 库。

调用方直接使用 Log 库原生宏和接口写日志、按需附带模块或 Node 标签、查询或修改全局等级。上层 Node 直接通过 Log 库追加、替换或关闭 Sink。Logger 不维护线程标签，也不封装这些操作。

### 启动配置（草案）

| 配置项 | 默认值 | 含义 |
| --- | --- | --- |
| `log.level` | `INFO` | 进程初始日志等级 |
| `log.max_file_size_mb` | `100` | 单个日志文件大小上限（MB），达到上限后新建文件继续写入 |
| `log.console` | `false` | 是否启用终端 Sink |

文件 Sink 默认开启。当前 Session 内不限制日志文件数量，不删除或覆盖旧文件。历史日志由 SessionManager 在轮转时随所属 Session 一并清理。

## 2. 外部库验收要求

- 进程内共享，支持多线程并发写入。每条日志自动包含时间戳、等级和 TID，支持调用方附带标签。
- 支持 `DEBUG/INFO/WARN/ERROR/FATAL` 五级，运行期修改全局等级立即生效。
- 支持指定输出目录、按大小分文件、显式刷盘和关闭。支持追加、替换或关闭 Sink。
- Log 库处理崩溃信号，`SIGINT`、`SIGTERM`、`SIGHUP` 由 [Runtime](runtime.md#5-关闭请求与退出码) 处理。
