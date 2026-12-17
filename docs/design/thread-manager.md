# ThreadManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与数据结构

Node 通过 `Runtime::threads()` 使用线程服务。ThreadManager 按 Node 实例和线程逻辑名称匹配调度配置，维护线程归属及期望属性和实际属性的快照。

```cpp
namespace dflow {
enum class SchedPolicy { kOther, kBatch, kIdle, kFifo, kRr };

struct SchedAttr {                         // 未设置的字段 = 不配置，使用继承值
  std::optional<SchedPolicy> policy;
  std::optional<int> priority;             // 仅 FIFO/RR，1–99
  std::optional<int> nice;                 // 仅 OTHER/BATCH，-20–19
  std::optional<std::vector<int>> cpus;    // 必须是在线 CPU
  std::optional<size_t> stack_size;        // 字节，≥ PTHREAD_STACK_MIN，仅 CreateThread
};

enum class ThreadSource { kManaged, kSelfRegistered, kRuleMatched, kUnregistered };
enum class ThreadStatus { kRunning, kExited, kDrift, kConfigFailed, kUnregistered };

struct ThreadInfo {
  pid_t tid;
  std::string owner;        // Node 名 / "shared/<x>" / "unknown"
  std::string name;         // 逻辑名
  std::string os_name;      // /proc/.../comm
  ThreadSource source;
  SchedAttr desired;        // 仅显式配置的字段
  SchedAttr actual;         // 最近一次扫描读取的 OS 实际值（policy/priority/nice/cpus）
  ThreadStatus status;
  int64_t start_ns;
  int64_t exit_ns;          // 未退出为 0
};

class StopToken { public: bool stop_requested() const; };

class ThreadHandle {        // 可移动；析构不 join（线程归 ThreadManager 所有）
 public:
  pid_t Tid() const;
  void RequestStop();
  void Join();              // 幂等；禁止在本线程内调用
};

class ThreadRegistration {  // RAII：析构时将该线程标记为 kExited
 public:
  ~ThreadRegistration();
};
}
```

## 2. CreateThread

1. 校验 `name`：`[a-z0-9_]{1,32}`，在该 Node 内唯一，否则返回错误。
2. 查找配置 `nodes[<node>].threads.<name>`：
   - 存在：使用其属性。
   - 不存在：开发模式使用 Framework 默认（不设置任何调度属性，即继承进程的 `SCHED_OTHER`、nice、亲和性，系统默认栈）；严格模式返回错误。
3. 以 `pthread_attr` 设置栈大小后创建线程。新线程内依次：取 TID → 设置 OS 线程名（`name` 截断至 15 字节）→ 设置线程标签 → 应用调度属性（`sched_setscheduler`、`setpriority`、`sched_setaffinity`，针对本 TID）→ 登记到线程表 → 通过 promise 回报结果。
4. 任一属性应用失败：线程不执行 `fn` 并退出，登记状态 `kConfigFailed`，`CreateThread` 返回错误（含 errno 描述）（S05.2 失败处理）。
5. 成功：调用方收到 `ThreadHandle` 后 `fn(stop_token)` 开始执行。`fn` 返回或抛异常后线程登记为 `kExited`；抛异常按 [Runtime · 失败回滚与超时](runtime.md#4-失败回滚与超时) 处理。
6. 所有权：线程归属创建它的 Node；Node 负责停止和等待，Runtime 广播停止请求并兜底回收（[Runtime · 关闭顺序](runtime.md#3-关闭顺序)）。`fn` 必须周期性检查 `StopToken` 或响应 Node 自身的停止机制。

## 3. 已有线程

**自注册**。线程通过 ThreadManager 登记逻辑名称和归属。

- `owner` 为空：归属调用方 Node，属性取 `nodes[<node>].threads.<name>`。
- `owner` 非空：必须形如 `shared/<x>`，属性取 `thread.external` 中第一条 `owner` 相同且 `match` 匹配 `name` 的规则。
- 不设置 OS 线程名、不修改栈。属性应用失败：仍登记（`kConfigFailed`）并返回错误，线程继续运行。
- 同一线程重复注册返回错误。

**规则匹配**：扫描线程 `rtf.thread_scan`（归属 `shared/runtime`，扫描周期待定）

1. 枚举 `/proc/self/task/*`，读 `comm`。
2. 未登记的 TID：需在**连续两次**扫描中出现才处理（避免与自注册竞争）。按 `thread.external` 顺序以 ECMAScript 正则**整串匹配** `comm`，首条命中即登记为 `kRuleMatched` 并应用属性（失败记 ERROR，状态 `kConfigFailed`）；均不命中登记为 `kUnregistered`、owner `unknown`，记一次 WARN。
3. 已登记 TID 消失：置 `kExited`、记录 `exit_ns`。已退出条目保留 60 秒后从表中移除。
4. 读取所有存活线程的实际属性（`sched_getscheduler`、`sched_getparam`、`getpriority`、`sched_getaffinity`），写入 `actual`。

**漂移检测**：对 `desired` 中已设置的每个字段与 `actual` 比较，任一不一致置 `kDrift`，状态变化时记一次 WARN（恢复一致时置回 `kRunning` 并记 INFO）。Framework 不自动纠正。

**快照**：`GetThreadInfo()` 返回线程表拷贝，`actual` 为最近一次扫描值。

## 4. Framework 内部线程

| 线程 | 归属 | 说明 |
| --- | --- | --- |
| 主线程 `main` | `shared/runtime` | 启动时自注册 |
| `rtf.signal` | `shared/runtime` | `sigwait` 接收关闭信号 |
| `rtf.notify` | `shared/runtime` | 通知派发 |
| `rtf.thread_scan` | `shared/runtime` | 线程扫描 |
| `rtf.watchdog` | `shared/runtime` | 生命周期超时监控 |

其调度属性通过 `thread.framework.<线程名去掉 rtf. 前缀>` 配置，规则同 Node 线程。外部库（Log/Trace/Parameter/Monitor/中间件）的内部线程通过 `thread.external` 规则纳管，集成负责人须在默认配置模板中为四项外部基础库的内部线程补齐规则。
