# ThreadManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与数据结构

Node 通过 `Runtime::thread()` 使用线程服务。按 [Spec S05](../runtime-framework-spec.md#s05-thread-management)，线程来源决定配置查找方式。旧版 `Node` 直接创建的线程保持原行为，Runtime 运行时只能按外部线程发现，无法保证业务代码执行前应用调度属性。

| 线程来源 | 归属与配置 |
| --- | --- |
| 通过 `createThread()` 创建 | 按 Node 实例名和线程逻辑名精确查找 `thread.nodes[node_name][thread_name]` |
| 外部线程自动发现 | `refresh()` 按 OS 线程名匹配 `thread.external`，首条命中规则决定归属和调度属性 |

```cpp
namespace dflow {
enum class SchedPolicy { kOther, kBatch, kIdle, kFifo, kRr };

struct SchedAttr {                         // 只记录显式配置的调度属性
  std::optional<SchedPolicy> policy;
  std::optional<int> priority;             // 仅 FIFO/RR，1–99
  std::optional<int> nice;                 // 仅 OTHER/BATCH，-20–19
  std::optional<std::vector<int>> cpus;    // 必须是在线 CPU
};

enum class ThreadSource { kManaged, kRuleMatched, kUnregistered };

struct ThreadInfo {
  pid_t tid;
  std::string owner;        // Node 名 / "shared/<x>" / "unknown"
  std::string name;         // 逻辑名
  std::string os_name;      // /proc/.../comm
  ThreadSource source;
  SchedAttr desired;        // 仅显式配置的字段
  SchedAttr actual;         // 最近一次扫描读取的 OS 实际值（policy/priority/nice/cpus）
  int config_error = 0;     // 调度属性配置错误码，0 表示无错误
  int64_t start_ns;
  int64_t exit_ns = 0;          // 未退出为 0
};

class ThreadManager {
 public:
  using ThreadFunction = std::function<void()>;

  explicit ThreadManager(const Context& ctx) : ctx_(ctx) {}
  std::thread createThread(const std::string& node_name,
                           const std::string& thread_name,
                           ThreadFunction fn);
  std::vector<ThreadInfo> getThreadInfo() const;

 private:
  friend class Runtime;
  bool init(const Config& cfg);
  void refresh();
  void fini() noexcept;

  const Context& ctx_;
};
}  // namespace dflow
```

### 1.1 生命周期

构造时只绑定 Context。由 [Runtime](runtime.md#2-启动与运行流程) 统一调用 `init` 和 `fini`，Node 通过 `thread()` 使用线程服务。

- `init(config_.values)` 从 `cfg.thread` 加载主线程、业务线程配置和外部线程匹配规则，预先解析调度属性、编译外部线程正则，再初始化线程表并登记主线程。失败时自行回滚并返回 `false`。
- Runtime 主线程在[事件循环](runtime.md#主线程事件循环)中每次 `poll()` 等待 1000 ms 超时后调用一次私有接口 `refresh()`，退出循环后停止扫描。ThreadManager 不创建扫描线程，业务 Node 不能直接调用 `refresh()`。
- `fini()` 清理线程表和配置资源。业务线程已在 `destroyNodes()` 回收。初始化未完成时也允许调用 `fini()`。

## 2. createThread

成功时返回可 `join()` 的 `std::thread`，所有权交给 Node。失败时在调用线程抛出异常，不返回空线程。ThreadManager 只保留线程信息。

```cpp
// worker_ 是 Node 的 std::thread 成员
worker_ = runtime_->thread().createThread(name(), "worker", fn);
```

1. 调用方传入自身实例名。通过 `ctx_.nodes().count(node_name)` 校验实例。线程逻辑名须匹配 `[a-z0-9_]{1,32}`，同一实例内唯一。将两个名称复制到线程记录，不保留参数引用。
2. 按 `thread.nodes[node_name][thread_name]` 查找配置。未匹配时，严格模式抛异常，开发模式按普通 `std::thread` 创建。仅应用显式配置的属性，未指定的调度策略、优先级、nice 和 CPU 亲和性沿用原生创建时的继承行为。
3. 新线程取得 TID，设置 OS 名称（逻辑名截断至 15 字节），应用调度属性并登记到线程表。创建与扫描协调，避免扫描将新线程误判为外部线程。
4. 创建方等待新线程通过 promise 回报初始化结果。初始化成功后新线程即可执行 `fn()`，不保证晚于 `createThread()` 返回。若初始化失败，新线程跳过 `fn()`，记录配置错误和退出时间，ThreadManager 在调用线程中先 `join()` 再抛出异常。

参数校验、操作系统创建线程或线程初始化失败时，异常应包含 Node 实例名、线程名和失败原因。Node 在 `start()` 内捕获创建异常，记录原因并返回 `false`。Runtime 按[失败回滚流程](runtime.md#4-失败回滚)有序关闭（退出码 `5`）。业务函数自身抛出的异常由线程入口捕获并请求 Runtime 关闭，线程退出时记录 `exit_ns`。

Node 在 `stop()` 中通知工作线程退出并唤醒等待者，在 `join()` 中对每个 `joinable()` 的线程调用 `join()`。部分启动失败时同样回收此前已创建的线程。

## 3. 已有线程

### 3.1 外部线程发现与匹配

`thread.external` 按配置顺序对 OS 线程名做正则整串匹配。例如以下规则将 `dds.udp.0` 和 `dds.recv` 归入 `shared/dds`，限制在 CPU 0、1 上运行。

```json
{
  "nodes": { "control": { "type": "ControlNode" } },
  "thread": {
    "external": [
      { "match": "dds[.].*", "owner": "shared/dds", "cpus": [0, 1] }
    ]
  }
}
```

线程表内部用 TID 和 `/proc/self/task/<tid>/stat` 第 22 字段 `starttime`（自系统启动以来的时钟滴答数）识别线程实例。主线程和受管线程登记时也记录该值。两次扫描之间创建并退出的线程可能无法发现。

每次调用 `refresh()` 执行一轮扫描：

1. 枚举 `/proc/self/task/*`，读取 `starttime` 和 `comm`。若同一 TID 的 `starttime` 与存活记录不同，按第 3 步结束旧记录，将当前线程作为新实例登记并按来源处理，不沿用旧归属或配置。读取失败时跳过本轮对该线程的匹配和配置。
2. 对新发现的外部线程和所有仍为 `kUnregistered` 的存活线程，每轮都用最新的 `comm` 按顺序匹配规则（ECMAScript 正则）。
   - 未命中时标记为 `kUnregistered`，归属为 `unknown`，保留原调度属性，不告警。下一轮继续匹配。
   - 首次命中时按第一条命中规则确定归属，标记为 `kRuleMatched`，应用一次调度属性。配置失败时写入 `config_error` 并记 ERROR。后续扫描不再对该线程重新匹配或重复配置。
3. 已登记的 TID 消失或被复用时，若旧记录的 `exit_ns` 仍为 0，记录本次发现退出的时间。已退出条目保留 60 秒，不参与存活线程查找。
4. 读取所有存活线程的实际属性（`sched_getscheduler`、`sched_getparam`、`getpriority`、`sched_getaffinity`），写入 `actual`。

### 3.2 线程快照

`getThreadInfo()` 返回全进程线程表的只读快照副本，包含归属、名称、TID、来源、生命周期、配置错误、期望属性和最近一次读取的实际属性。查询不触发扫描或调度变更。

ThreadManager 不判断或纠正属性漂移。
