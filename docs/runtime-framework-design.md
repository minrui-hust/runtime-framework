# Runtime Framework Design

版本：v1.0 | 日期：2026-12-13 | 关联文档：Runtime Framework Specification v0.9.3

> [!NOTE]
> 本文档定义 Framework 的**实现方案**，可直接作为开发任务依据。需求编号（S01–S08、M01–M07、A01–A07）引用 Spec。
> Log、Trace、Parameter 已有外部实现，本文档只定义**集成方式**（生命周期、配置映射、目录、时间基准、验收要求），不重新设计其内部。
> 文中“必须 / 禁止”为强制要求；未列出的行为不在 v1 范围内。

---

## 1. 技术基线

| 项 | 规定 |
| --- | --- |
| 语言 | C++17 |
| 编译器 | GCC ≥ 9（或同等 Clang） |
| 平台 | Linux（内核 ≥ 4.9），依赖 `/proc`、`/sys`、`pthread`、`sched_*`、`flock` |
| 构建 | CMake ≥ 3.16 |
| YAML | yaml-cpp（公开 API 中直接暴露 `YAML::Node`） |
| Log | 现有进程级日志实现（基于 g3log），集成见 §9.2 |
| Trace | 现有进程级 Trace 实现，集成见 §9.3 |
| Parameter | 现有参数库，集成见 §9.4 |
| Monitor | 本项目新建，见 §10 |
| 命名空间 | `rtf`（基础库分别为 `rtf::monitor` 等；外部库保留其原命名空间） |

---

## 2. 设计原则

| 编号 | 原则 |
| --- | --- |
| DT01 | Node 是逻辑功能单元；Process 是部署与故障隔离单元。 |
| DT02 | 工厂注册 + 配置驱动实现组合部署。 |
| DT03 | Framework 提供机制，Node 实现策略与功能。 |
| DT04 | Core 通信无关；通信机制由 Node 或 ext 选择。 |
| DT06 | Context 统一提供身份、目录、配置、运行状态与线程服务。 |
| DT07 | 环境变化采用异步通知；安全关键切换不经过 Context（范围外）。 |
| DT08 | Node 声明线程，部署配置决定调度属性，OS 执行调度。 |
| DT09 | 开发模式默认可运行；严格模式强制显式配置。 |
| DT10 | 优先复用成熟库及 OS 能力。 |
| DT11 | Context 表达当前状态；通知可合并，以最新值为准。 |
| DT12 | Node 支持 Runtime 托管与独立运行，两者复用同一套 Context 与线程机制。 |
| DT13 | 每项动态状态只有一个责任方写入。 |
| DT14 | Runtime、Context、ThreadManager、Session 均以进程为作用域。 |
| DT15 | Framework 管理 Session 目录生命周期；各基础库管理目录内文件内容。 |
| DT16 | 基础库提供能力；ext 提供对外服务；Framework 提供运行环境与信息查询。 |

---

## 3. 架构

### 3.1 模块与依赖

| 模块（CMake target） | 内容 | 依赖 | 可见性 |
| --- | --- | --- | --- |
| `rtf_base` | `Result`/`Status`、时钟（§8）、线程标签（§9.2）、UUID | 无 | 公开 |
| `rtf_core` | `Node`、`RuntimeContext`、`ProcessContext`、动态状态、通知派发、`ThreadManager`、`SessionManager`、`NodeFactory`、`InfraModule` 接口、配置模型 | `rtf_base`、Log 外部库、yaml-cpp | 公开头文件 + 内部实现 |
| `rtf_log_integration` | Log 的 `InfraModule` 适配 | `rtf_core`、Log 外部库 | 内部 |
| `rtf_trace_integration` | Trace 的 `InfraModule` 适配 | `rtf_core`、Trace 外部库 | 内部 |
| `rtf_param_integration` | Parameter 的 `InfraModule` 适配 | `rtf_core`、Parameter 外部库 | 内部 |
| `rtf_monitor` | Monitor 基础库及其 `InfraModule` | `rtf_core` | 公开 |
| `rtf_runtime` | `Runtime`（生命周期编排、信号、看门狗）、`StandaloneInfra` | 以上全部 | 内部 + `StandaloneInfra` 公开 |
| `rtf_runtime_main` | `main()`、CLI 解析 | `rtf_runtime` | 内部 |

约束：
- `rtf_core` 禁止依赖任何通信中间件（S06）。
- Log/Trace/Parameter 外部库不得依赖 `rtf_core`（保持可独立使用）。
- 产品工程将所需 Node 库与 `rtf_runtime_main` 链接，生成可执行文件 `runtime`。

```mermaid
flowchart TD
    MAIN[rtf_runtime_main] --> RT[rtf_runtime]
    RT --> CORE[rtf_core]
    RT --> LOGI[rtf_log_integration]
    RT --> TRI[rtf_trace_integration]
    RT --> PRI[rtf_param_integration]
    RT --> MON[rtf_monitor]
    LOGI --> CORE
    TRI --> CORE
    PRI --> CORE
    MON --> CORE
    CORE --> BASE[rtf_base]
    CORE --> LOG[Log 外部库]
    LOGI --> LOG
    TRI --> TR[Trace 外部库]
    PRI --> PR[Parameter 外部库]
    NODES[业务 Node 库] --> CORE
```

### 3.2 核心对象

| 对象 | 职责 | 可见性 |
| --- | --- | --- |
| `Node` | 业务实现基类 | 公开 |
| `RuntimeContext` | **Node 级视图**：持有 `ProcessContext` 共享指针 + 本 Node 身份；所有公开 Context API 的入口 | 公开 |
| `ProcessContext` | 进程级共享状态：进程信息、动态状态表、通知派发器、ThreadManager、SessionManager、Node 信息表 | 内部 |
| `Runtime` | 托管模式下的编排者：加载配置、创建 Session、初始化基础库、驱动 Node 生命周期、信号与看门狗 | 内部 |
| `NodeFactory` | Node 类型注册与实例化 | 内部 |
| `ThreadManager` | 线程创建、调度属性应用、注册、扫描、漂移检测 | 内部 |
| `SessionManager` | Session 创建、锁、快照、软链接、轮转 | 内部 |
| `InfraModule` | 基础库生命周期挂载接口 | 公开（供 ext） |

---

## 4. 公开 API

### 4.1 基础类型（`rtf_base`）

```cpp
namespace rtf {
class Status {
 public:
  static Status Ok();
  static Status Error(std::string message);
  bool ok() const;
  const std::string& message() const;
};

template <class T>
class Result {            // 成功时持有 T，失败时持有错误信息
 public:
  bool ok() const;
  T& value();             // !ok() 时调用为未定义行为
  const std::string& error() const;
};

int64_t NowNs();          // 统一时间戳，见 §8
int64_t MonoNowNs();      // CLOCK_MONOTONIC，仅用于测量间隔
}  // namespace rtf
```

### 4.2 Node（A01、A03）

```cpp
namespace rtf {
class ContextListener {
 public:
  virtual ~ContextListener() = default;
  virtual void OnContextChanged(const ContextChange& change) {}
};

class Node : public ContextListener {
 public:
  virtual ~Node() = default;
  virtual bool Init(RuntimeContext& ctx) = 0;  // 返回 false 表示初始化失败
  virtual void Run() = 0;                      // 非阻塞，见 §5.2
  virtual void Stop() = 0;                     // 阻塞直到 Node 自身资源释放完成
};
}  // namespace rtf

#define REGISTER_NODE(Type)  // 见 §5.1
```

### 4.3 RuntimeContext（A04–A07）

```cpp
namespace rtf {
enum class RunMode { kDev, kStrict };

struct ProcessInfo {                         // 初始化后只读
  std::string runtime_id;                    // UUIDv4，每次启动唯一
  std::string session_id;                    // 等于 Session 目录名
  std::string process_name;
  std::filesystem::path process_dir;         // <runtime.directory>/<process.name>
  std::filesystem::path session_dir;         // <process_dir>/<session_id>
  std::filesystem::path persistent_dir;      // <process_dir>/persistent
  std::string build_version;                 // 编译期宏 RTF_BUILD_VERSION（git describe）
  RunMode mode;
  pid_t pid;
  int64_t start_time_ns;                     // NowNs()
  std::map<std::string, std::string> extra;  // 扩展元数据，新增字段优先放此处
};

struct NodeConfig {                          // 初始化后只读
  std::string name;
  std::string type;
  YAML::Node config;                         // 部署配置中该 Node 的 config 子树，未配置时为 Null
};

enum class NodeState { kCreated, kInitializing, kInitialized, kRunning,
                       kStopping, kStopped, kInitFailed, kError, kUnmanaged };

struct NodeInfo {
  std::string name;
  std::string type;
  NodeState state;
  int64_t state_since_ns;                    // NowNs()
  std::string last_error;                    // 最近一次错误描述，无则为空
};

class RuntimeContext {
 public:
  // ---- 独立运行构造（S04.1、S08） ----
  RuntimeContext();                                   // 等价于 RuntimeContext(StandaloneOptions{})
  explicit RuntimeContext(const StandaloneOptions& opts);
  RuntimeContext CreateSibling(std::string node_name, std::string node_type) const;  // 共享同一 ProcessContext
  RuntimeContext(RuntimeContext&&) noexcept;
  RuntimeContext(const RuntimeContext&) = delete;

  // ---- 静态信息（A06） ----
  const ProcessInfo& GetProcessInfo() const;
  const NodeConfig& GetNodeConfig() const;
  std::filesystem::path GetSessionSubdir(std::string_view name) const;  // 不存在则创建；name 仅允许 [a-z0-9_]+
  std::filesystem::path GetPersistentSubdir(std::string_view name) const;

  // ---- 动态状态（A04） ----
  template <class T> T Get() const;
  template <class T> bool Set(T value);
  bool EnableNotification(ContextListener* listener);  // 仅独立运行可用，托管模式返回 false
  void DisableNotification();                           // 同上；阻塞直到在途回调结束

  // ---- 线程（A05） ----
  Result<ThreadHandle> CreateThread(std::string name, std::function<void(const StopToken&)> fn);
  Result<ThreadRegistration> RegisterCurrentThread(std::string name, std::string owner = "");

  // ---- 运行信息（A07） ----
  std::vector<NodeInfo> GetAllNodeInfo() const;
  std::vector<ThreadInfo> GetThreadInfo() const;

  // ---- 异常处理 ----
  void RequestShutdown(int exit_code, std::string reason);  // 见 §5.4
  bool ShutdownRequested() const;
};

struct StandaloneOptions {
  std::string process_name;          // 空 = 可执行文件名（/proc/self/exe basename）
  std::string node_name = "standalone";
  std::string node_type = "standalone";
  YAML::Node node_config;            // 作为 GetNodeConfig().config
  std::filesystem::path runtime_dir; // 空 = 环境变量 RTF_RUNTIME_DIR，仍为空则 ./runtime
  bool enable_thread_scan = true;
};
}  // namespace rtf
```

---

## 5. 生命周期（S01、S02、S03；原 T01、T02、T08）

### 5.1 Node 注册与构建

- `REGISTER_NODE(Type)` 展开为一个静态对象，在静态初始化期调用 `NodeFactory::Register("<Type 字面量>", []{ return std::make_unique<Type>(); })`。注册名即宏参数的字面字符串（含命名空间，如 `ns::Foo`），配置中 `type` 必须与之完全一致。
- `Type` 必须可默认构造；构造函数禁止访问 Context、禁止创建线程、禁止阻塞。
- 重复注册：`Register` 不覆盖，记录冲突名到冲突列表。Runtime 启动第 2 步检查冲突列表，非空则打印全部冲突类型名到 stderr，退出码 2。
- 链接保留：提供 CMake 函数 `rtf_add_node_library(<target> <sources...>)`，内部创建 `OBJECT` 库；产品工程用 `rtf_add_runtime(<exe> NODES <targets...>)` 生成可执行文件。禁止以普通静态库方式链接 Node 库。

### 5.2 Node 状态机与调用约定

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Initializing: Init()
    Initializing --> Initialized: 返回 true
    Initializing --> InitFailed: 返回 false / 抛异常
    Initialized --> Running: Run() 返回
    Initialized --> Stopping: 启动中止
    Running --> Error: 未捕获异常 / RequestShutdown(非0)
    Running --> Stopping: 关闭
    Error --> Stopping: 关闭
    Stopping --> Stopped: Stop() 返回且线程全部 join
    InitFailed --> [*]: 销毁
    Stopped --> [*]: 销毁
```

| 接口 | 约定 | 超时（`runtime.timeouts_ms`） |
| --- | --- | --- |
| 构造 | 由 Factory 调用，轻量 | — |
| `Init(ctx)` | 解析配置、声明参数、申请资源；可调用 `CreateThread`（线程随即开始执行）。返回 `false` 或抛异常视为失败 | `init`，默认 10000 |
| `Run()` | **非阻塞**：启动业务（创建线程、注册回调等）后立即返回 | `run`，默认 1000 |
| `Stop()` | 通知业务线程退出并释放资源，返回时 Node 不再访问 Context 之外的共享资源 | `stop`，默认 5000（含线程 join） |
| `OnContextChanged` | 在通知线程执行，必须非阻塞；超过 `runtime.notify_warn_ms`（默认 10）记 WARN | — |
| 析构 | 由 Runtime 在所有 Node `Stop` 之后逆序调用 | — |

- `Stop()` 对所有 `Init` 成功的 Node 都会调用（无论是否已 `Run`），Node 必须支持从 `Initialized` 状态直接 `Stop`。
- Framework 调用的 Node 代码（`Init/Run/Stop/OnContextChanged`、`CreateThread` 的线程函数）抛出的异常由 Framework 捕获：`Init` 中视为初始化失败；其余视为致命错误，Node 置 `kError`，触发 `RequestShutdown(5, ...)`。
- 看门狗：Runtime 线程 `rtf.watchdog` 监控上表各调用及 join。超时则记 FATAL（含 Node 名与阶段）、刷日志、`_exit(6)`。

### 5.3 启动与关闭顺序

- 启动：Node 按配置 `nodes` 列表顺序**逐个** `Init`，全部成功后按同一顺序逐个 `Run`。v1 不支持依赖声明，依赖关系由配置顺序表达。
- 关闭：按列表**逆序**对每个 Node 执行关闭序列，然后逆序析构。

单个 Node 关闭序列（整体受 `stop` 超时约束）：

1. 注销通知监听（阻塞至该 Node 在途回调结束）。
2. 对该 Node 拥有的全部 `CreateThread` 线程调用 `RequestStop()`（置 `StopToken`）。
3. 调用 `Node::Stop()`。
4. join 该 Node 的全部未 join 线程。
5. 状态置 `kStopped`。

Runtime 完整流程：

| 步骤 | 动作 | 失败处理（退出码） |
| --- | --- | --- |
| 1 | 主线程屏蔽 `SIGINT`/`SIGTERM`/`SIGHUP`（须在创建任何线程前），解析 CLI，加载并校验配置 | stderr，2 |
| 2 | 检查 Node 注册冲突、配置中 `type` 均已注册、`name` 唯一 | stderr，2 |
| 3 | 获取进程锁，创建 Session，写快照，更新 `current`，轮转（§6） | stderr，3 |
| 4 | 创建 `ProcessContext`（不启动内部线程） | stderr，3 |
| 5 | 初始化 Log 模块 | stderr，4 |
| 6 | 启动 `ProcessContext` 内部线程：信号线程、通知派发线程、线程扫描线程、看门狗 | 4 |
| 7 | 依次初始化 Trace、Parameter、Monitor 模块，再按 `process.infra_modules` 顺序初始化 ext 模块 | 4 |
| 8 | 按配置顺序通过 Factory 构造全部 Node | 2 |
| 9 | 逐个 `Init`；成功后注册通知监听 | 1，进入步骤 13 |
| 10 | 调用所有模块的 `OnNodesInitialized()` | 4，进入步骤 13 |
| 11 | 逐个 `Run`；全部完成后对“配置了但未被创建的线程名”逐条记 WARN | — |
| 12 | 等待关闭请求（信号或 `RequestShutdown`） | — |
| 13 | 逆序执行 Node 关闭序列（仅 `Init` 成功者），逆序析构全部 Node | — |
| 14 | 逆序关闭模块：ext 模块 → Monitor → Parameter → Trace | — |
| 15 | 停止 `ProcessContext` 内部线程 | — |
| 16 | 关闭 Log 模块（刷盘） | — |
| 17 | 写 Session 结束状态（§6.4），释放锁，以最终退出码退出 | — |

启动期间（步骤 5–11）收到关闭请求：当前调用返回后不再继续后续步骤，直接进入步骤 13。

### 5.4 关闭请求与退出码

- 关闭来源：`SIGINT`/`SIGTERM`/`SIGHUP`（由信号线程 `sigwait` 接收）、`ctx.RequestShutdown(code, reason)`、致命异常。
- 首个关闭请求的退出码生效，后续请求只记日志。
- 关闭过程中再次收到 `SIGINT`/`SIGTERM`：记 FATAL、`_exit(128 + signo)`。
- `SIGSEGV`/`SIGABRT`/`SIGFPE`/`SIGILL`/`SIGBUS` 由 Log 外部库的崩溃处理器负责（刷盘后终止），Runtime 不注册这些信号。

| 退出码 | 含义 |
| --- | --- |
| 0 | 正常关闭（信号或 `RequestShutdown(0)`） |
| 1 | Node `Init` 失败 |
| 2 | CLI / 配置 / 注册错误 |
| 3 | Session 或进程锁错误 |
| 4 | 基础库模块初始化失败 |
| 5 | 运行期致命错误（未捕获异常、动态状态类型名冲突） |
| ≥ 10 | `RequestShutdown(code)` 传入的业务自定义码 |
| 6 | 生命周期调用超时（看门狗） |
| 128+N | 关闭过程中再次收到信号 N |

> `RequestShutdown(code, ...)`：`code` 为 0 表示正常关闭；业务错误码必须 ≥ 10，传入 1–9 时按 5 处理。调用方 Node 状态置 `kError`（`code` 为 0 时不变）。

### 5.5 异常退出与恢复（原 T08）

- 进程崩溃时：Log 外部库刷盘；`flock` 锁由内核自动释放；Session 的 `session.yaml` 保持 `end_state: running`。
- 下次启动的步骤 3 识别上次异常结束的 Session（§6.4），记 WARN 并将其标记为 `abnormal`。
- Framework 不做跨进程清理；共享内存等外部资源由持有它的 Node 在 `Init` 中自行处理残留。

---

## 6. Session 管理（S04.2；原 T13）

### 6.1 目录布局

```text
<runtime.directory>/<process.name>/
├── .process.lock              # 托管模式的进程互斥锁（flock）
├── .session_seq               # 单调递增序号
├── current -> 20261213_113000 # 相对路径软链接
├── 20261213_113000/
│   ├── session.yaml           # Session 元数据（§6.4）
│   ├── session.lock           # 活动标识（flock，进程存活期间持有）
│   ├── config/                # 启动时创建
│   ├── log/  trace/  monitor/  record/   # 首次 GetSessionSubdir() 时创建
└── persistent/                # 首次 GetPersistentSubdir() 时创建，永不轮转
```

### 6.2 创建流程

1. 托管模式：对 `.process.lock` 加 `flock(LOCK_EX|LOCK_NB)`，失败即“同名进程已运行”，退出码 3。独立运行不加进程锁。
2. 读取 `.session_seq`，加 1 后以“写临时文件 + `rename`”方式回写。文件不存在或内容非法时，取现有所有 `session.yaml` 中 `seq` 最大值 + 1（无则为 1）。
3. Session ID = 本地时间 `YYYYMMDD_HHMMSS`；目录已存在则依次追加 `_1`、`_2`…直到不存在。
4. 创建 Session 目录、`config/`；创建 `session.lock` 并加 `flock(LOCK_EX)`，持有至进程结束。
5. 写 `session.yaml`（`end_state: running`）。
6. 写配置快照：原始部署配置文件逐字节复制为 `config/deploy.yaml`；合并默认值与 CLI 覆盖后的生效配置写为 `config/effective.yaml`。参数快照见 §9.4。
7. 更新 `current`：创建 `current.tmp` 软链接指向新 Session 目录名，再 `rename` 为 `current`。
8. 处理上次异常结束 Session（§6.4）。
9. 轮转（§6.3）。

未校时场景：目录名可能乱序或重复，由第 3 步去重；排序与轮转只依据 `seq`，不依赖目录名或 mtime。

### 6.3 轮转

- `runtime.max_sessions`：默认 10，最小 1，计数包含当前 Session。
- 候选集：`<process_dir>` 下含合法 `session.yaml` 的子目录。不含 `session.yaml` 的目录（包括 `persistent`、未知目录）一律不处理。
- 排除：当前 Session；`session.lock` 可被他人持有（`flock(LOCK_EX|LOCK_NB)` 失败）的 Session。
- 按 `seq` 升序删除，直到 Session 总数 ≤ `max_sessions`。删除失败记 WARN 并继续。

### 6.4 session.yaml 与结束状态

```yaml
seq: 42
session_id: 20261213_113000
runtime_id: 3f1c...-...       # UUIDv4
process_name: ad_core
pid: 12345
build_version: v1.2.0-5-gabc123
mode: strict                  # dev | strict | standalone
start_realtime_ns: 1765596600000000000
start_monotonic_ns: 81234567890      # 与 start_realtime_ns 同时采样，用于时间轴换算
end_state: running            # running | clean | abnormal
end_realtime_ns: null
exit_code: null
```

- 正常结束（步骤 17）：写 `end_state: clean`、`end_realtime_ns`、`exit_code`。
- 异常识别：候选 Session 中 `end_state: running` 且 `session.lock` 可加锁者，判定为异常结束，改写为 `abnormal`，记 WARN（含 session_id）。
- 所有 YAML 写入采用“临时文件 + `rename`”。

### 6.5 独立运行

- 默认 Context 的 Session 在**首次调用** `GetProcessInfo().session_dir`、`GetSessionSubdir()` 或 `StandaloneInfra` 初始化时才创建（避免单元测试产生无用目录），流程同 §6.2（跳过第 1 步）。`mode` 写为 `standalone`。
- 在 Session 创建前，`ProcessInfo.session_id`/`session_dir` 已确定（构造时计算）但目录尚未落盘。

---

## 7. RuntimeContext 与动态状态（S04；原 T03、T05）

### 7.1 实例视图

- 每个 Node 持有独立的 `RuntimeContext` 对象（Node 级视图），所有视图共享同一个 `ProcessContext`。视图携带 Node 身份，用于：`GetNodeConfig`、线程归属、动态状态责任方校验、日志标签。
- 托管模式：Runtime 为每个 Node 创建视图并持有，生命周期覆盖 Node 析构之后（S03）。基础库模块使用身份为 `shared/<module>` 的视图。
- 独立运行：`RuntimeContext()` 创建新的 `ProcessContext` 及首个视图；`CreateSibling` 创建共享同一 `ProcessContext` 的新视图（用于多 Node 联调测试）。`ProcessContext` 在最后一个视图析构时销毁；销毁时对仍存活的受管线程 `RequestStop` 并 join。
- `GetAllNodeInfo()`：托管模式返回全部 Node 实时状态；独立运行返回所有视图，`state = kUnmanaged`。

### 7.2 动态状态类型

```cpp
struct RecordingState {
  enum class Value { kIdle, kActive };
  Value value = Value::kIdle;
};
RTF_CONTEXT_STATE(RecordingState, "recording_state");  // 必须在全局命名空间、头文件中声明
```

- `RTF_CONTEXT_STATE(T, name)` 特化 `rtf::ContextStateTraits<T>`，提供唯一字符串名。未声明的类型调用 `Get/Set` 编译失败（`static_assert`）。
- `T` 必须可默认构造、可拷贝。建议为小型值类型（≤ 数百字节）。
- 两个不同 C++ 类型使用同一 name：首次访问时检测（`std::type_index` 不一致），记 FATAL 并 `RequestShutdown(5)`。
- 约定状态类型（如 `RecordingState`）放在 `rtf_core` 之外的头文件 `rtf/states/*.h`，Core 不引用任何具体状态类型。

### 7.3 Get / Set 语义

| 操作 | 行为 |
| --- | --- |
| `Get<T>()` | 读锁下拷贝返回当前值；从未 `Set` 过则返回 `T{}`。线程安全。 |
| `Set<T>(v)` | 写锁下存储新值（`shared_ptr<const T>`），版本号 +1，将 name 加入待派发集合，唤醒派发线程，**立即返回**。不比较新旧值，每次 `Set` 均产生通知。 |
| 责任方校验 | 某状态首次被 `Set` 时，调用方视图身份记为责任方。之后其他身份 `Set` 返回 `false`、不修改值、记 ERROR。 |

### 7.4 通知派发

- 每个 `ProcessContext` 一个派发线程 `rtf.notify`（受管线程，归属 `shared/runtime`）。
- 派发循环：等待唤醒 → 加锁取走待派发集合（多次 `Set` 自然合并）→ 解锁 → 构造 `ContextChange` → 按监听注册顺序依次调用 `OnContextChanged`（在锁外）。
- `ContextChange` 接口：`template<class T> bool Contains() const;`、`const std::vector<std::string>& Names() const;`。不携带值，接收方用 `Get<T>()` 读最新值。
- 监听集合：托管模式下 Runtime 在 `Init` 成功后注册、关闭序列第 1 步注销；故仅 `Initialized`/`Running` 状态的 Node 收到通知。注册前发生的变化不补发。
- 注销：标记失效；若派发线程正在执行该监听回调，调用方等待其返回。若在派发线程自身内注销（回调中），不等待。
- 回调抛异常：捕获，Node 置 `kError`，`RequestShutdown(5)`；继续派发给其余监听者。
- 回调中允许调用 `Set`（产生下一轮通知）。
- 关闭：步骤 15 停止派发线程，丢弃未派发的变化。

---

## 8. 统一时间基准（S07.1；原 T09）

- `rtf::NowNs()`：默认返回 `CLOCK_REALTIME` 纳秒（Unix epoch）。Log、Trace、Monitor 记录的时间戳及 `NodeInfo.state_since_ns` 必须使用此函数（或同一时钟源）。
- `rtf::MonoNowNs()`：`CLOCK_MONOTONIC`，只用于测量耗时、周期、超时。
- 时间源可替换：`rtf::SetTimeSource(int64_t(*)())`，只允许在 Runtime 步骤 5 之前调用一次（供 ext 注入仿真时间），之后调用返回失败。v1 Framework 本身不实现仿真时间。
- `session.yaml` 记录同时采样的 realtime / monotonic 值，供离线换算。

---

## 9. 基础库集成（S07）

### 9.1 InfraModule 挂载接口

```cpp
namespace rtf {
class InfraModule : public ContextListener {
 public:
  virtual ~InfraModule() = default;
  virtual std::string_view Name() const = 0;                       // 等于配置顶层 key
  virtual Status Init(RuntimeContext& ctx, const YAML::Node& cfg) = 0;  // cfg 为配置中同名段，缺省为 Null
  virtual Status OnNodesInitialized() { return Status::Ok(); }
  virtual void Shutdown() = 0;                                      // 必须完成刷盘
};
}
#define REGISTER_INFRA_MODULE(Type)   // 供 ext 注册，按 process.infra_modules 中的 Name 启用
```

- 内置模块固定顺序：`log` → `trace` → `parameter` → `monitor`；ext 模块随后按 `process.infra_modules` 顺序。关闭逆序（`log` 最后）。
- 模块禁止调用 `ctx.EnableNotification`。Runtime 在模块 `Init` 成功后自动将其注册为监听者（默认 `OnContextChanged` 为空实现），`Shutdown` 前注销。
- 独立运行：`rtf::StandaloneInfra infra(ctx, cfg = YAML::Node());` 以同样顺序初始化内置模块，析构时逆序关闭。

### 9.2 Log 集成

| 项 | 规定 |
| --- | --- |
| 初始化时机 | Runtime 步骤 5，早于所有 Node 及其他模块；关闭为步骤 16，晚于所有 Node 析构（S07.2 生命周期） |
| 输出目录 | `ctx.GetSessionSubdir("log")` |
| 时间戳 | 使用 `rtf::NowNs()` 时钟源（§8） |
| 每条记录字段 | 时间戳、等级、TID、标签、消息 |
| 标签 | `rtf_base` 提供线程局部标签 `rtf::SetThreadTag(std::string_view)` / `rtf::GetThreadTag()`。Framework 在以下场景设置为 Node 名：调用 Node 的 `Init/Run/Stop/OnContextChanged` 期间；`CreateThread` 线程全程；`RegisterCurrentThread` 之后。Framework 内部线程标签为 `runtime`。适配层通过外部库的格式化/Sink 扩展点将标签写入每条日志。Node 也可直接使用外部库原生接口显式附带标签 |
| 等级 | 五级 `DEBUG/INFO/WARN/ERROR/FATAL`，进程全局。初始值 = CLI `--log-level` > 配置 `log.level` > `INFO`。运行期由外部库接口查询/修改，立即生效 |
| Sink | 文件 Sink 默认开启，单文件上限 `log.file.max_file_size_mb`（默认 100），最多 `log.file.max_files`（默认 20）个；终端 Sink 由 `log.console`（默认 `false`）控制；ext 通过外部库接口追加/替换/关闭 Sink |
| 信号 | 外部库禁止处理 `SIGINT`/`SIGTERM`/`SIGHUP`；崩溃信号由外部库处理（§5.4） |
| Node 用法 | 直接使用外部库原生宏/接口，Framework 不再封装 |

配置：

```yaml
log:
  level: INFO
  console: false
  file: {max_file_size_mb: 100, max_files: 20}
```

### 9.3 Trace 集成

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7，Log 之后、Node 之前；关闭在所有 Node 析构后 |
| 输出目录 | 默认本地 Sink 写入 `ctx.GetSessionSubdir("trace")` |
| 时间戳 | 使用 `rtf::NowNs()` 时钟源 |
| 采集控制 | 启动时按 `trace.include` / `trace.exclude`（信号名前缀，`*` 表示全部）设置；exclude 优先。运行期控制与信号查询使用外部库接口 |
| Sink 扩展 | ext 通过外部库接口追加/替换/关闭 Sink |
| Node 用法 | 直接使用外部库原生接口 |

配置：

```yaml
trace:
  enabled: true          # false 时模块不初始化外部库采集
  include: ["*"]
  exclude: []
```

### 9.4 Parameter 集成（含原 T10）

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7；Node `Init` 之前完成文件加载 |
| 命名空间 | 每个 Node 的参数以 `<node_name>.` 为前缀声明（`node_name` 取自 `ctx.GetNodeConfig().name`），保证同类型多实例互不冲突 |
| 加载优先级 | `persistent/parameter/params.yaml` > `parameter.file` > 声明默认值。模块 `Init` 时加载两个文件作为“覆盖值”；Node 声明参数时取最高优先级的覆盖值，校验失败则声明返回错误，Node 应使 `Init` 返回 `false` |
| 未使用覆盖值 | `OnNodesInitialized` 中对未匹配任何声明的覆盖键逐条记 WARN |
| 快照 | `OnNodesInitialized` 中将全部参数（名、类型、生效值、来源）写入 `<session>/config/parameters.yaml` |
| 读取 | Node 使用外部库的缓存读取接口；单个参数读写原子，读者只会看到旧值或新值 |
| 运行期修改 | 外部库接口：先校验，失败拒绝并保持原值；成功后在**修改调用方线程**同步调用变更回调。回调必须非阻塞；Node 若需在业务线程中生效，在回调中仅记录标志，由业务循环在下一周期读取 |
| 持久化 | 仅在显式调用外部库保存接口时写 `persistent/parameter/params.yaml`（临时文件 + `rename`），不自动保存 |

配置：

```yaml
parameter:
  file: params/ad_core_params.yaml   # 可选；相对路径相对部署配置文件目录
  persistent: true                    # false 时不加载 persistent 覆盖值
```

### 9.5 外部库验收要求

集成负责人须逐项确认；不满足项由对应适配层补齐，补齐方式写入适配层代码注释与 MR 描述。

| 库 | 要求 | 来源 |
| --- | --- | --- |
| Log | 可指定输出目录；支持文件大小轮转；五级等级且可运行期修改；多线程安全；可扩展格式化以写入 TID 与线程标签；可追加/移除 Sink；可显式刷盘关闭；可关闭对 `SIGINT/SIGTERM` 的处理；时间戳可使用 `CLOCK_REALTIME` | S07.2 |
| Trace | 可指定输出目录；多线程安全；可枚举已注册信号及元信息；可按前缀启停采集；时间戳可使用 `CLOCK_REALTIME`；可追加/替换/关闭 Sink；可显式刷盘关闭 | S07.3 |
| Parameter | 支持命名空间、`bool/int/double/string` 及数组、默认值与范围校验；支持“先加载覆盖值、后声明”；线程安全低开销读取；枚举参数及元信息；运行期修改带校验与回调；可保存到指定文件 | S07.5 |

---

## 10. Monitor 基础库（S07.6、M01–M07；原 T11）

### 10.1 结构

```mermaid
flowchart LR
    API["埋点 API（M02 计数 / M04 / M05 / M06）"] --> SH["每线程分片（原子聚合 + SPSC 事件环）"]
    COL["内置 Collector（M01/M02/M03/M07/runtime）"] --> W
    SH --> W["rtf.monitor 线程：周期采集、聚合、输出"]
    CTX["ctx.GetAllNodeInfo / GetThreadInfo"] --> COL
    W --> SK["Sink（默认文件 Sink，可扩展）"]
```

- 单个后台线程 `rtf.monitor`（受管线程，归属 `shared/monitor`），周期 `monitor.period_ms`（默认 1000）：依次运行已启用 Collector、汇总埋点分片、批量交给所有 Sink。
- Sink 只在 `rtf.monitor` 线程中被调用，无需自身线程安全。

### 10.2 数据模型与 Sink

```cpp
namespace rtf::monitor {
struct Record {
  enum class Kind { kMetric, kEvent } kind;
  int64_t ts_ns;                                           // rtf::NowNs()
  std::string name;
  std::vector<std::pair<std::string, std::string>> labels;
  std::vector<std::pair<std::string, double>> fields;
};

class Sink {
 public:
  virtual ~Sink() = default;
  virtual std::string_view Name() const = 0;
  virtual void Write(const std::vector<Record>& batch) = 0;
  virtual void Flush() {}
};

class Collector {                                          // 平台扩展（如 GPU）实现此接口
 public:
  virtual ~Collector() = default;
  virtual std::string_view Name() const = 0;
  virtual Status Init(const YAML::Node& cfg) = 0;          // 不支持的平台返回错误，模块记 WARN 并禁用该 Collector
  virtual void Collect(int64_t ts_ns, std::vector<Record>& out) = 0;
};
}
```

默认文件 Sink（名 `file`）：写入 `ctx.GetSessionSubdir("monitor")/monitor-NNNN.jsonl`，每行一个 Record：

```json
{"ts":1765596600000000000,"kind":"metric","name":"thread.cpu","labels":{"tid":"1021","owner":"control","thread":"worker"},"fields":{"cpu_pct":12.5,"nvcsw_ps":100,"nivcsw_ps":2}}
```

单文件上限 `monitor.file.max_file_size_mb`（默认 64），最多 `monitor.file.max_files`（默认 20），超出删除最旧文件。

### 10.3 控制接口

```cpp
namespace rtf::monitor {
Status SetEnabled(std::string_view collector, bool on);   // 运行期启停 Collector
Status SetDetail(std::string_view collector, bool on);    // 切换详细事件模式（execution/realtime/pipeline）
void AddSink(std::unique_ptr<Sink> sink);                 // 同名替换
void RemoveSink(std::string_view name);
void AddCollector(std::unique_ptr<Collector> c);          // 须在 monitor 模块 Init 之前调用
std::vector<std::string> ListCollectors();
}
```

- 所有控制接口线程安全，在下一个采集周期生效。
- `monitor.detail_on_recording: true` 时，模块监听 `RecordingState`：变为 `kActive` 时对 execution/realtime/pipeline 开启详细模式，变为 `kIdle` 时恢复配置值。

### 10.4 埋点 API

```cpp
namespace rtf::monitor {
// M04 执行耗时
TimerId RegisterTimer(std::string name, bool measure_cpu = false);
class ScopedTimer { public: explicit ScopedTimer(TimerId id); ~ScopedTimer(); };

// M05 周期任务
CycleId RegisterCycle(std::string name, int64_t period_ns, int64_t deadline_ns);
void CycleBegin(CycleId id);
void CycleEnd(CycleId id);

// M02 应用层消息频率 / 通用计数
CounterId RegisterCounter(std::string name);
void Add(CounterId id, uint64_t n = 1);

// M06 数据链路
void PipelineMark(std::string_view pipeline, std::string_view stage, uint64_t correlation_id);
}
```

- `Register*`：同名重复注册返回同一 Id；线程安全；建议在 `Init` 中调用。总数上限 `monitor.max_metrics`（默认 1024），超出返回无效 Id，对无效 Id 的埋点调用为空操作并记一次 WARN。
- 热路径实现：每线程一个分片（首次使用时注册到全局列表），分片内按 Id 存放原子聚合量（count/sum/min/max）；`rtf.monitor` 线程以 `exchange` 读取并清零。详细事件写入每线程 SPSC 环（容量 4096），满则丢弃并累计 `monitor.dropped`。
- 开销目标：常驻模式单次 `ScopedTimer`（不测 CPU）≤ 100 ns，`Add` ≤ 20 ns，在目标平台验证。
- `CycleBegin/CycleEnd` 必须在同一线程成对调用。周期 = 相邻两次 `CycleBegin` 间隔；抖动 = |周期 − `period_ns`|；执行时间 = `CycleEnd − CycleBegin`；执行时间 > `deadline_ns` 计一次 Deadline Miss。
- `PipelineMark`：stage 顺序由配置 `monitor.collectors.pipeline.pipelines.<pipeline>` 给出；同一 `correlation_id` 的相邻 stage 时间差计入该阶段耗时，首末 stage 时间差计入端到端耗时；超过 `timeout_ms` 未完成的链路丢弃并计入 `incomplete`。仅关联本进程内的 Mark；跨进程关联由 ext 离线完成。

### 10.5 内置 Collector 与指标

| Collector | 采集域 | 数据源 | Record（kind） | 主要字段 / labels |
| --- | --- | --- | --- | --- |
| `resource` | M01 | `/proc/self/stat`、`/proc/self/status`、`/proc/self/io`、`/proc/stat`、`/proc/meminfo`、`/proc/diskstats` | `process.cpu`、`process.mem`、`process.io`、`system.cpu`、`system.mem`、`system.disk`（metric） | `user_pct`、`sys_pct`；`rss_bytes`、`vms_bytes`；`read_bps`、`write_bps`；`usage_pct`(label `cpu`=all/N)；`total_bytes`、`available_bytes`；`read_bps`、`write_bps`、`busy_pct`(label `dev`) |
| `interface` | M02 | `/sys/class/net/<if>/statistics/*`（以太网及 SocketCAN） | `net.if`（metric） | `rx_bps`、`tx_bps`、`rx_pps`、`tx_pps`、`rx_errors`、`tx_errors`、`rx_dropped`、`tx_dropped`（label `if`）；接口列表 `interfaces`，空 = 全部非 `lo` |
| `counter` | M02 | 埋点 `Add` | `counter`（metric） | `count`、`rate_ps`（label `name`） |
| `thread` | M03 | `ctx.GetThreadInfo()` + `/proc/self/task/<tid>/stat`、`status` | `thread.cpu`（metric） | `cpu_pct`、`priority`、`nice`、`nvcsw_ps`、`nivcsw_ps`（labels `tid`、`owner`、`thread`、`policy`、`cpus`、`status`） |
| `execution` | M04 | 埋点 | `exec`（metric）；详细模式 `exec.call`（event） | `count`、`avg_ns`、`min_ns`、`max_ns`、`cpu_avg_ns`（label `name`） |
| `realtime` | M05 | 埋点 | `cycle`（metric）；详细模式 `cycle.tick`（event） | `count`、`period_avg_ns`、`period_min_ns`、`period_max_ns`、`jitter_max_ns`、`exec_avg_ns`、`exec_max_ns`、`deadline_miss` |
| `pipeline` | M06 | 埋点 | `pipeline.stage`、`pipeline.e2e`（metric）；详细模式 `pipeline.mark`（event） | `count`、`avg_ns`、`max_ns`、`incomplete`（labels `pipeline`、`stage`） |
| `sched` | M07（累计） | `/proc/self/task/<tid>/schedstat` | `thread.sched`（metric） | `run_ns_ps`、`wait_ns_ps`、`timeslices_ps`；文件不存在时禁用并记一次 WARN |
| `runtime` | 归因 | `ctx.GetAllNodeInfo()`、`ctx.GetThreadInfo()` | `node.state`、`thread.anomaly`（event，仅在变化时） | `state`；`status`（unregistered/drift/config_failed） |

v1 不实现：GPU（平台相关，通过 `Collector` 接口由平台适配任务提供）、UART 统计（由驱动以 `counter` 埋点提供）、逐次抢占/阻塞/迁移事件（依赖内核追踪，由外部工具完成）。

配置：

```yaml
monitor:
  period_ms: 1000
  max_metrics: 1024
  detail_on_recording: false
  file: {max_file_size_mb: 64, max_files: 20}
  collectors:
    resource:  {enabled: true, disks: []}       # disks 空 = 全部非 loop/ram 设备
    interface: {enabled: true, interfaces: []}
    counter:   {enabled: true}
    thread:    {enabled: true}
    sched:     {enabled: true}
    execution: {enabled: true, detail: false}
    realtime:  {enabled: true, detail: false}
    pipeline:
      enabled: true
      detail: false
      timeout_ms: 1000
      pipelines:
        lidar: [driver, perception, fusion, planning]
    runtime:   {enabled: true}
```

---

## 11. 线程管理（S05；原 T06）

### 11.1 数据结构

```cpp
namespace rtf {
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

### 11.2 CreateThread

1. 校验 `name`：`[a-z0-9_]{1,32}`，在该 Node 内唯一，否则返回错误。
2. 查找配置 `nodes[<node>].threads.<name>`：
   - 存在：使用其属性。
   - 不存在：开发模式使用 Framework 默认（不设置任何调度属性，即继承进程的 `SCHED_OTHER`、nice、亲和性，系统默认栈）；严格模式返回错误。
3. 以 `pthread_attr` 设置栈大小后创建线程。新线程内依次：取 TID → 设置 OS 线程名（`name` 截断至 15 字节）→ 设置线程标签 → 应用调度属性（`sched_setscheduler`、`setpriority`、`sched_setaffinity`，针对本 TID）→ 登记到线程表 → 通过 promise 回报结果。
4. 任一属性应用失败：线程不执行 `fn` 并退出，登记状态 `kConfigFailed`，`CreateThread` 返回错误（含 errno 描述）（S05.2 失败处理）。
5. 成功：调用方收到 `ThreadHandle` 后 `fn(stop_token)` 开始执行。`fn` 返回或抛异常后线程登记为 `kExited`；抛异常按 §5.2 处理。
6. 所有权：线程归属创建它的 Node 视图；Node 关闭序列中由 Runtime `RequestStop` 并 join（§5.3）。`fn` 必须周期性检查 `StopToken` 或响应 Node 自身的停止机制。

### 11.3 已有线程

**自注册**：`ctx.RegisterCurrentThread(name, owner)`

- `owner` 为空：归属当前视图 Node，属性取 `nodes[<node>].threads.<name>`。
- `owner` 非空：必须形如 `shared/<x>`，属性取 `process.external_threads` 中第一条 `owner` 相同且 `match` 匹配 `name` 的规则。
- 不设置 OS 线程名、不修改栈。属性应用失败：仍登记（`kConfigFailed`）并返回错误，线程继续运行。
- 同一线程重复注册返回错误。

**规则匹配**：扫描线程 `rtf.thread_scan`（归属 `shared/runtime`，周期 `runtime.thread_scan_period_ms`，默认 1000）

1. 枚举 `/proc/self/task/*`，读 `comm`。
2. 未登记的 TID：需在**连续两次**扫描中出现才处理（避免与自注册竞争）。按 `process.external_threads` 顺序以 ECMAScript 正则**整串匹配** `comm`，首条命中即登记为 `kRuleMatched` 并应用属性（失败记 ERROR，状态 `kConfigFailed`）；均不命中登记为 `kUnregistered`、owner `unknown`，记一次 WARN。
3. 已登记 TID 消失：置 `kExited`、记录 `exit_ns`。已退出条目保留 60 秒后从表中移除。
4. 读取所有存活线程的实际属性（`sched_getscheduler`、`sched_getparam`、`getpriority`、`sched_getaffinity`），写入 `actual`。

**漂移检测**：对 `desired` 中已设置的每个字段与 `actual` 比较，任一不一致置 `kDrift`，状态变化时记一次 WARN（恢复一致时置回 `kRunning` 并记 INFO）。Framework 不自动纠正。

**快照**：`GetThreadInfo()` 返回线程表拷贝，`actual` 为最近一次扫描值。

### 11.4 Framework 内部线程

| 线程 | 归属 | 说明 |
| --- | --- | --- |
| 主线程 `main` | `shared/runtime` | 启动时自注册 |
| `rtf.signal` | `shared/runtime` | `sigwait` 接收关闭信号 |
| `rtf.notify` | `shared/runtime` | 通知派发 |
| `rtf.thread_scan` | `shared/runtime` | 线程扫描 |
| `rtf.watchdog` | `shared/runtime` | 生命周期超时监控 |
| `rtf.monitor` | `shared/monitor` | Monitor 采集输出 |

其调度属性通过 `process.framework_threads.<线程名去掉 rtf. 前缀>` 配置，规则同 Node 线程。外部库（Log/Trace/Parameter/中间件）的内部线程通过 `external_threads` 规则纳管，集成负责人须在默认配置模板中为 Log/Trace/Parameter 的内部线程补齐规则。

---

## 12. 部署配置与 CLI（原 T14）

### 12.1 配置完整定义

```yaml
runtime:
  directory: ./runtime          # 默认 ./runtime
  max_sessions: 10              # ≥ 1
  mode: dev                     # dev | strict
  timeouts_ms: {init: 10000, run: 1000, stop: 5000}
  thread_scan_period_ms: 1000
  notify_warn_ms: 10

process:
  name: ad_core                 # 必填，[a-z][a-z0-9_]{0,31}
  nodes:                        # 必填，至少 1 个；顺序即启动顺序
    - type: ControlNode         # 必填，已注册类型名
      name: control             # 必填，[a-z][a-z0-9_]{0,31}，进程内唯一，禁止为 shared/unknown/runtime
      config: {}                # 可选，原样传给 Node
      threads:                  # 可选
        worker: {policy: SCHED_FIFO, priority: 90, cpus: [4], stack_size: 1048576}
  external_threads:             # 可选，按顺序匹配
    - {match: "dds.*", owner: shared/dds, policy: SCHED_OTHER, nice: 0, cpus: [0, 1]}
  framework_threads:            # 可选
    notify: {cpus: [0]}
  infra_modules: []             # 可选，ext 模块名列表

log: {...}        # §9.2
trace: {...}      # §9.3
parameter: {...}  # §9.4
monitor: {...}    # §10.5
```

校验规则（任一失败：退出码 2，stderr 列出全部错误及所在 YAML 路径）：

- `runtime`、`process`、`threads`/`external_threads`/`framework_threads` 条目中出现未定义的键即报错；`config` 子树不校验；`log/trace/parameter/monitor` 段由对应模块在 `Init` 中校验（失败退出码 4）。
- 调度属性：`policy` 取值 `SCHED_OTHER|SCHED_BATCH|SCHED_IDLE|SCHED_FIFO|SCHED_RR`；`priority` 仅 FIFO/RR 且必填（1–99）；`nice` 仅 OTHER/BATCH；`cpus` 非空且为在线 CPU 编号；`stack_size` ≥ `PTHREAD_STACK_MIN`，仅允许出现在 `nodes[].threads` 与 `framework_threads`。
- `external_threads[].match` 必须为合法正则；`owner` 必须形如 `shared/<[a-z0-9_]+>`；不允许 `stack_size`。
- 配置中的相对路径均相对**部署配置文件所在目录**解析。

### 12.2 CLI

```bash
runtime --config <file> [--mode dev|strict] [--log-level DEBUG|INFO|WARN|ERROR|FATAL] [--runtime-dir <dir>]
runtime --config <file> --check      # 只做步骤 1–2 的校验，成功退出码 0
runtime --list-nodes                 # 打印已注册 Node 类型，每行一个
runtime --version                    # 打印 build_version
```

- CLI 参数优先级高于配置文件对应项。
- 未知参数：退出码 2。

---

## 13. 独立运行（S08）

```cpp
int main() {
  rtf::RuntimeContext ctx;                 // 默认 Context：dev 模式，线程/动态状态机制与托管一致
  rtf::StandaloneInfra infra(ctx);         // 可选：初始化 Log/Trace/Parameter/Monitor
  PerceptionNode node;
  if (!node.Init(ctx)) return 1;
  ctx.EnableNotification(&node);           // 可选：接收 OnContextChanged
  node.Run();                              // 非阻塞
  WaitForExit();                           // 用户实现
  ctx.DisableNotification();
  node.Stop();
  return 0;
}                                          // infra 先析构（关闭基础库），ctx 后析构（join 残留受管线程）
```

- 独立运行无看门狗、无信号线程、无进程锁；`RequestShutdown` 仅记录日志并置标志，用户可通过 `ctx.ShutdownRequested()` 查询。
- 用户负责以正确顺序调用 `Init/Run/Stop`；`EnableNotification` 应在 `Init` 成功后、`DisableNotification` 应在 `Stop` 前调用。

---

## 14. 开发任务拆分

| WP | 内容 | 章节 | 依赖 | 验收要点 |
| --- | --- | --- | --- | --- |
| WP1 | `rtf_base`、CMake 脚手架、`rtf_add_node_library`/`rtf_add_runtime` | §3.1、§4.1、§5.1、§8 | — | Node 库静态注册不被链接器丢弃；`SetTimeSource` 只能调用一次 |
| WP2 | 配置模型、校验、CLI | §12 | WP1 | 每条校验规则有正反用例；错误信息含 YAML 路径 |
| WP3 | `NodeFactory`、`REGISTER_NODE`、冲突检测 | §5.1 | WP1 | 重复注册拒绝启动并列出类型名；`--list-nodes` 正确 |
| WP4 | `SessionManager` | §6 | WP1、WP2 | 同秒重启去重；`seq` 排序轮转；活动/未知目录/`persistent` 不删；kill -9 后下次启动标记 `abnormal`；同名进程二次启动退出码 3 |
| WP5 | `ThreadManager` | §11 | WP1 | 属性应用成功/失败路径；严格模式缺配置失败；规则匹配；未注册线程与漂移检测（含连续两次扫描规则）；栈大小生效 |
| WP6 | `ProcessContext`/`RuntimeContext`、动态状态、通知派发 | §4.3、§7 | WP4、WP5 | `Set` 不阻塞；合并通知；责任方校验；注销等待在途回调；回调中 `Set`/注销不死锁；TSan 无告警 |
| WP7 | `Runtime`、生命周期、信号、看门狗、退出码、`rtf_runtime_main` | §5 | WP2–WP6 | §5.3 每一步失败路径的退出码；逆序关闭；超时 `_exit(6)`；二次信号；启动中途收到信号 |
| WP8 | Log 集成 | §9.1、§9.2、§9.5 | WP6 | 启动/退出阶段日志不丢；标签与 TID 正确；运行期改等级立即生效；文件轮转 |
| WP9 | Trace 集成 | §9.3、§9.5 | WP6 | 输出位于 `trace/`；include/exclude 生效；时间戳与 Log 同源 |
| WP10 | Parameter 集成 | §9.4、§9.5 | WP6 | 三级优先级；非法覆盖值导致 `Init` 失败；未使用覆盖值 WARN；快照文件内容正确；保存原子 |
| WP11 | Monitor 基础库 | §10 | WP6 | 各 Collector 输出字段齐全；埋点开销达标（目标平台基准测试）；环满丢弃计数；`detail_on_recording` 联动；文件轮转 |
| WP12 | `StandaloneInfra`、示例 Node、端到端集成测试 | §13 | WP7–WP11 | 独立运行与托管运行同一 Node 行为一致；示例配置在 dev/strict 模式均可运行 |

---

## 15. 范围外与后续事项

| 编号 | 事项 | 归属 |
| --- | --- | --- |
| T07 | ROS Context、Executor 等中间件共享资源管理 | ext |
| T12 | 安全关键状态切换及故障隔离 | 范围外（业务协调与安全门禁） |
| T15 | Trace/Monitor/通信数据接入 Record 的录制后端与策略 | ext；Core 已提供 `record/` 目录、`RecordingState` 约定与统一时间基准 |
| — | 仿真时间实现 | ext（通过 `SetTimeSource` 注入） |
| — | GPU Collector | 平台适配任务（实现 `monitor::Collector`） |
| — | Node 依赖声明与并行启动 | v2 |
| — | 对外控制/查询服务（LoggerNode、MonitorNode、ParameterNode、RecorderNode） | ext |

---

## 16. 设计决策记录

本节记录 Spec 未规定、由本设计确定的事项。状态为“待确认”的决策在评审通过后改为“已确认”；变更任一决策须同步修改对应章节。

| 编号 | 决策 | 理由 | 未采用的备选 | 章节 | 状态 |
| --- | --- | --- | --- | --- | --- |
| D01 | 语言标准 C++17，构建 CMake ≥ 3.16，平台仅 Linux | 车载工具链普遍支持；线程/调度/`/proc` 依赖 Linux | C++20（工具链覆盖不足） | §1 | 待确认 |
| D02 | YAML 解析使用 yaml-cpp，公开 API 直接暴露 `YAML::Node` | Node 配置子树结构任意，自定义抽象收益低 | 自定义配置树类型（增加封装成本） | §1、§4.3 | 待确认 |
| D03 | Log/Trace/Parameter 由 Node 直接使用外部库原生接口，Framework 只做 `InfraModule` 适配 | 只集成不重写；避免二次封装 | Framework 统一门面接口（工作量大、易与外部库演进脱节） | §9 | 待确认 |
| D04 | `rtf_core` 直接依赖 Log 外部库；外部库不依赖 `rtf_core` | Core 自身需要日志；保持外部库可独立使用 | Core 内置独立日志（重复实现） | §3.1 | 待确认 |
| D05 | Node 库以 `OBJECT` 库链接，产品工程链接生成 `runtime` 可执行文件；v1 不支持动态加载插件 | 静态注册可靠、统一版本发布 | `dlopen` 插件（ABI 与版本管理复杂） | §5.1 | 待确认 |
| D06 | `Run()` 为非阻塞，业务循环由 Node 通过 `CreateThread` 承载 | Runtime 可顺序启动全部 Node 并统一监控 | `Run()` 阻塞、Runtime 为每个 Node 开线程 | §5.2 | 待确认 |
| D07 | 启动按配置列表顺序逐个 `Init` 再逐个 `Run`，关闭逆序；v1 不支持依赖声明 | 行为确定、易排查 | 依赖图拓扑排序 / 并行启动（列入 v2） | §5.3 | 待确认 |
| D08 | 对所有 `Init` 成功的 Node 均调用 `Stop`，Node 必须支持从 `Initialized` 直接 `Stop` | 启动中途失败时可完整释放资源 | 仅对 `Running` Node 调用 `Stop` | §5.2 | 待确认 |
| D09 | 生命周期调用超时由看门狗记 FATAL 后 `_exit(6)`，交给外部进程管理器重启 | 无法安全抢占卡死的 Node 调用 | 仅告警继续运行（可能永久挂起） | §5.2 | 待确认 |
| D10 | Framework 捕获 Node 代码抛出的异常：`Init` 中视为失败，其余触发致命关闭（退出码 5） | 防止异常逸出导致无日志崩溃 | 不捕获（`std::terminate`） | §5.2 | 待确认 |
| D11 | 关闭信号由专用线程 `sigwait` 处理，主线程在创建任何线程前屏蔽信号；崩溃信号交给 Log 外部库 | 避免异步信号处理函数中的不安全操作 | 传统 `signal` 处理函数 | §5.3、§5.4 | 待确认 |
| D12 | 退出码表固定（0–6 Framework 保留，业务码 ≥ 10） | 供进程管理器区分故障类型 | 统一非 0 | §5.4 | 待确认 |
| D13 | Runtime ID 为每次启动生成的 UUIDv4；Session ID 等于目录名 | Runtime ID 不依赖时钟，未校时也全局唯一 | Runtime ID 与 Session ID 合一 | §4.3、§6.2 | 待确认 |
| D14 | Session 目录名使用本地时间，同名追加 `_N`；排序与轮转只依据 `.session_seq` 单调序号 | 解决同秒重启与未校时导致的乱序 | 按目录名或 mtime 排序 | §6.2、§6.3 | 待确认 |
| D15 | 活动 Session 以 `session.lock` 的 `flock` 识别；同名进程互斥以 `.process.lock` 实现（仅托管模式） | 进程崩溃时内核自动释放锁，无残留误判 | PID 文件（PID 复用导致误判） | §6.2、§6.4 | 待确认 |
| D16 | `max_sessions` 默认 10，计数包含当前 Session；无 `session.yaml` 的目录永不删除 | 防止误删 `persistent` 及人工放置的数据 | 按时间/空间配额清理 | §6.3 | 待确认 |
| D17 | 独立运行的 Session 目录延迟到首次访问时创建；进程名默认取可执行文件名 | 单元测试不产生无用目录；多测试程序互不冲突 | 构造即创建 | §6.5 | 待确认 |
| D18 | `RuntimeContext` 为 Node 级视图，所有视图共享一个 `ProcessContext` | 无需额外参数即可确定调用方身份（配置、线程归属、写入方校验、日志标签） | 单一进程级 Context + 显式传 Node 名 | §7.1 | 待确认 |
| D19 | 动态状态类型须用 `RTF_CONTEXT_STATE(T, name)` 声明唯一名；未 `Set` 时 `Get` 返回 `T{}` | 编译期约束 + 可读名称（日志、Monitor）；避免空值语义 | `std::optional<T>` 返回值 | §7.2、§7.3 | 待确认 |
| D20 | 首个 `Set` 者自动成为该状态的唯一写入方，之后他人写入被拒绝 | 无需额外配置即可强制单一写入方 | 在配置中预先声明写入方 | §7.3 | 待确认 |
| D21 | `Set` 不比较新旧值，每次均产生通知 | 不要求 `T` 实现 `operator==`，语义简单 | 值相同不通知 | §7.3 | 待确认 |
| D22 | 每进程一个通知派发线程，按注册顺序串行回调；回调须非阻塞，超时仅告警 | 实现简单、顺序确定 | 每 Node 独立派发线程（线程数增加） | §7.4 | 待确认 |
| D23 | 统一时间戳使用 `CLOCK_REALTIME`；时间源可在启动前替换一次，仿真时间由 ext 实现 | 跨进程可对齐；为仿真保留注入点 | `CLOCK_MONOTONIC`（跨进程/跨机器不可对齐） | §8 | 待确认 |
| D24 | 日志 Node 标签通过线程局部变量由 Framework 自动设置 | Node 零改动即可区分归属 | 每条日志手动带标签 | §9.2 | 待确认 |
| D25 | 参数命名空间固定为 `<node_name>.`；运行期变更回调在修改方线程同步执行；仅显式调用时持久化 | 同类型多实例不冲突；语义确定 | 自动持久化；回调异步派发 | §9.4 | 待确认 |
| D26 | Monitor 使用单个后台线程完成采集、聚合与输出；默认 Sink 为 JSONL 文件 | 开销可控、格式通用易分析 | 二进制格式（需配套工具） | §10.1、§10.2 | 待确认 |
| D27 | Monitor 埋点热路径采用每线程分片原子聚合 + SPSC 事件环，环满即丢弃并计数 | 埋点不加锁、不阻塞业务线程 | 全局锁队列 | §10.4 | 待确认 |
| D28 | Monitor v1 不实现 GPU 采集、UART 统计及逐次抢占/阻塞/迁移事件 | 平台相关或依赖内核追踪权限；分别由平台适配、驱动埋点、外部工具承担 | v1 内全部实现 | §10.5 | 待确认 |
| D29 | `CreateThread` 在新线程内先应用调度属性再执行业务函数，失败则不执行并返回错误 | 满足“业务代码执行前生效、失败终止启动” | 创建后由外部线程设置（存在竞态窗口） | §11.2 | 待确认 |
| D30 | 未登记线程须在连续两次扫描中出现才判定；漂移只检测显式配置字段，且不自动纠正 | 避免与自注册竞争造成误报；纠正策略属于集成决策 | 自动纠正属性 | §11.3 | 待确认 |
| D31 | 配置中未定义的键直接报错（`config` 子树除外）；相对路径相对部署配置文件目录解析 | 尽早暴露拼写错误；路径与工作目录无关 | 忽略未知键；相对工作目录 | §12.1 | 待确认 |
