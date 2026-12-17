# Runtime Framework Design

版本：v1.2 草案 | 日期：2026-12-17 | 关联文档：Runtime Framework Specification v0.9.3

## 1. 使用与部署

### 1.1 示例

#### 1.1.1 组合部署

在同一进程中启动感知和控制两个 Node。将以下配置保存为 `ad_core.json`，业务库和节点配置文件分别放在同级的 `lib/` 和 `config/` 目录下。

```json
{
  "name": "ad_core",
  "libraries": [
    "./lib/libperception.so",
    "./lib/libcontrol.so"
  ],
  "nodes": {
    "perception": {
      "type": "PerceptionNode",
      "config": "./config/perception.yaml"
    },
    "control": {
      "type": "ControlNode",
      "config": "./config/control.json"
    }
  }
}
```

在配置文件所在目录执行：

```bash
dflow ad_core.json
```

dflow 加载两个共享库，依次启动 `control` 和 `perception`。按 Ctrl+C 可请求有序退出。

#### 1.1.2 独立运行

单独调试感知节点时，应用直接构造 Node，将实例交给 Runtime。以下为调用侧伪代码。

```cpp
int main() {
    dflow::Runtime runtime;
    PerceptionNode node("perception", dflow::Config("./config/perception.yaml"));

    return runtime.run(node);
}
```

独立运行时，应用自行指定配置路径，感知节点在初始化时读取 `perception.yaml`。`run(node)` 无需注册类型或加载部署列表。按 Ctrl+C 后，Runtime 完成关闭流程并返回，调用者负责销毁 Node。

### 1.2 CLI

```bash
dflow ad_core.json                # 启动
dflow ad_core.json --check        # 校验部署
dflow ad_core.json --list-nodes   # 查看可用的 Node 类型
dflow --help                      # 查看用法
dflow --version                   # 查看构建版本
```

| 参数 | 行为 |
| --- | --- |
| `<file>` | 部署 JSON 文件路径，作为唯一位置参数。启动、`--check` 和 `--list-nodes` 均必填。运行模式、日志等级和运行目录在 JSON 中配置（§1.3）。 |
| `--check` | 校验框架配置，加载业务库，检查注册冲突、实例类型和名称。不会执行 Node 或组件初始化阶段的校验。 |
| `--list-nodes` | 先校验配置结构并加载指定的业务库，再按名称排序列出全部已注册的 Node 类型（含编译期链接的类型），每行一个。 |
| `--help`、`--version` | 单独使用，打印用法或构建版本后退出，不加载业务库。 |

`--check` 和 `--list-nodes` 互斥，均不创建 Node、Session 或运行线程。加载共享库会执行静态初始化代码，请仅使用可信配置和业务库。

查询或校验成功返回 0。参数错误、配置校验失败、库加载或注册失败时向 stderr 报告原因并返回 2。运行期退出码见 §3.5。

### 1.3 CFG（JSON 配置）

#### 1.3.1 JSON Schema

一份部署 JSON 对应一个进程。[dflow.schema.json](../dflow.schema.json)（JSON Schema Draft 2020-12）定义字段、类型、必填项、取值范围和字段之间的约束。每个字段的 `description` 说明用途，已确定的固定默认值用 `default` 标注。

可选字段 `"$schema": "./dflow.schema.json"` 供编辑器关联同目录下的 Schema，提供字段提示和格式检查。

`nodes` 以实例名为键。读取部署 JSON 时须拒绝重复的实例名，避免解析器静默覆盖。

`libraries` 中的共享库路径和 `nodes.<实例名>.config` 均可使用绝对路径或相对路径。相对路径以部署 JSON 所在目录为基准。每个 Node 自行决定配置文件格式、读取和校验方式，以及是否允许省略 `config`。

组件配置暂时只约定入口和外层类型。下例中的 `{}` 表示占位，实际部署时可省略这些可选字段。第 7–11 章涉及的组件配置项均为设计草案，字段和默认值待对应组件评审后再纳入 Schema。

#### 1.3.2 配置示例

```json
{
  "$schema": "./dflow.schema.json",
  "name": "ad_core",
  "libraries": [
    "./lib/libperception.so",
    "./lib/libcontrol.so"
  ],
  "nodes": {
    "perception": {
      "type": "PerceptionNode",
      "config": "./config/perception.yaml",
      "threads": {}
    },
    "control": {
      "type": "ControlNode",
      "config": "./config/control.json",
      "threads": {}
    }
  },
  "session": {
    "directory": "./runtime",
    "max_sessions": 10
  },
  "thread": {},
  "parameter": {},
  "log": {},
  "trace": {},
  "monitor": {}
}
```

## 2. 总体架构

### 2.1 核心组件及职责

dflow 在 `dflow` 命名空间提供进程级运行管理。Runtime 通过统一的 Node 接口编排生命周期，具体执行方式由 Node 决定。现有代码的改造范围见 §12。

| 对象 | 职责 | 可见性 |
| --- | --- | --- |
| `Node` | 业务实现基类 | 公开 |
| `Runtime` | 持有各组件和 Node，编排生命周期，更新 Node 状态并协调退出 | 服务接口公开，编排内部使用 |
| `Context` | 集中保存进程信息、Session 信息、Node 状态及共享动态状态，派发变化通知 | 通过 Runtime 访问 |
| `ThreadManager` | 线程创建、调度属性应用、注册、扫描、漂移检测 | 通过 Runtime 访问 |
| `SessionManager` | Session 创建、锁、快照、软链接、轮转 | 内部 |
| `Logger` | 配置外部日志库、输出目录和标签，退出时刷盘 | 内部 |
| `Tracer` | 配置外部 Trace 库、信号筛选与输出，退出时停止采集 | 内部 |
| `ParameterManager` | 组织参数加载、声明校验、运行期变更与持久化，保存生效参数快照 | 内部 |
| `Monitor` | 接入外部监控库，提供 Node 和线程元数据，管理采集启停 | 内部 |

### 2.2 类关系图

Runtime 直接持有以下对象。Context 将属于 Runtime 的进程级数据集中组织起来。实心菱形表示组合，实线箭头表示借用，虚线箭头表示使用依赖。图中展示初始化后的关系。每个 Node 都借用一个 Runtime，组合部署时 Runtime 持有 Node，独立运行时 Runtime 只在调用期间借用外部实例。

```mermaid
classDiagram
    direction TB
    Runtime *-- Context
    Runtime *-- ThreadManager
    Runtime *-- SessionManager
    Runtime *-- Logger
    Runtime *-- Tracer
    Runtime *-- ParameterManager
    Runtime *-- Monitor
    Runtime *-- "0..*" Node : 组合部署
    Node --> "1" Runtime : 初始化时注入
    Runtime --> "0..1" Node : 独立运行期间借用
    ThreadManager --> Context : 读取进程信息
    SessionManager --> Context : 写入会话信息
    Logger --> Context : 读取日志目录
    Tracer --> Context : 读取采集目录
    ParameterManager --> Context : 读取快照和持久化目录
    Monitor --> Context : 读取目录、Node 状态和动态状态
    Monitor ..> ThreadManager : 查询线程信息
```

**构造与初始化**。Runtime 在构造各组件时传入同一个 Context。组件保存非拥有引用，构造阶段只绑定引用。进程和会话信息在 §3.2 步骤 3–4 填充完毕后，其他组件才读取这些信息。

- SessionManager 持有 `Context&`，用于写入会话信息。ThreadManager、Logger、Tracer、ParameterManager 和 Monitor 持有 `const Context&`。Monitor 的状态订阅由 Runtime 登记和注销。
- Context 最先构造、最后析构。Runtime 在绑定后保持地址稳定，确保组件引用和 Node 对 Runtime 的引用始终有效。
- Monitor 从持有的 Context 引用读取 Node 状态快照，通过查询回调获取线程信息（§11）。

同名工作线程按所属 Node 区分。例如，perception 和 planning 各自的 `worker` 使用各自的部署配置。

### 2.3 工程组织与构建

框架交付一个共享库和一个启动程序。源码按职责组织，数据流、运行管理和各基础库适配代码统一编入共享库。

| CMake 目标 | 类型 | Linux 产物 | 内容 |
| --- | --- | --- | --- |
| `dflow` | SHARED | `libdflow.so` | Node、数据流组件、Runtime、Context、线程与 Session 管理、四项基础库集成 |
| `dflow_main` | EXECUTABLE | `dflow` | 通用入口与 CLI 解析，可选编入业务类型 |

```cmake
# 默认启动程序不编入业务源码
add_library(dflow SHARED ${DFLOW_SRCS})
target_link_libraries(dflow PRIVATE ${CMAKE_DL_LIBS})
add_executable(dflow_main app/main.cpp)
target_link_libraries(dflow_main PRIVATE dflow)
set_target_properties(dflow_main PROPERTIES OUTPUT_NAME dflow)
```

```mermaid
flowchart TD
    APP["dflow 启动程序"] --> LIB["libdflow.so"]
    LIB -. 启动时加载 .-> BIZ["业务共享库"]
    BIZ --> LIB
    USER["自带 main 的独立应用"] --> LIB
    LIB --> INFRA["Log / Trace / Parameter / Monitor 外部库"]
    LIB --> DEPS["nlohmann/json / Boost.Serialization"]
```

- **标准部署**。产品工程将 Node 和 Module 编译成一个或多个业务共享库，例如 `libcontrol.so`。各库与启动程序链接同一份 `libdflow.so`，使用兼容的 dflow 头文件、编译器及 C++ ABI。增加业务库无需重新链接启动程序。
- **编译期链接**。产品工程也可将选定的业务源文件或对象文件直接链接到 `dflow_main`。使用静态归档时须确保链接器保留仅含注册代码的目标文件。两种方式可以混用，共享同一套注册和冲突规则。
- 业务应用自带 `main()` 时直接链接 `dflow` 库。只使用数据流组件的应用也需满足共享库的运行时依赖。
- 四个基础库独立交付，均不反向依赖 dflow。通信中间件由业务 Node 或 ext 引入，框架库保持通信无关（S06）。

## 3. Runtime

### 3.1 职责、接口与关键成员

Runtime 只公开两个组件访问入口。业务通过 `context()` 获取进程信息、目录、Node 状态及共享动态状态，通过 `threads()` 使用线程服务。SessionManager、ParameterManager、Logger、Tracer 和 Monitor 由 Runtime 内部持有。业务直接调用外部日志、参数、Trace 和监控库的原生接口。

```cpp
namespace dflow {
class Runtime {
 public:
  Runtime();
  explicit Runtime(const Config& cfg);
  ~Runtime();

  int run();
  int run(Node& node);

  Context& context();
  ThreadManager& threads();
  void requestShutdown(int code = 0, const std::string& reason = {});

 private:
  Config config_;  // 运行配置快照
  Context context_;
  ThreadManager thread_manager_;
  SessionManager session_manager_;
  Logger logger_;
  Tracer tracer_;
  ParameterManager parameter_manager_;
  Monitor monitor_;
  std::vector<std::unique_ptr<Node>> nodes_;  // 仅持有托管实例
};
}  // namespace dflow
```

| 接口 | 调用约定 |
| --- | --- |
| `Runtime()` | 保存默认配置并建立组件依赖，供独立运行使用。 |
| `explicit Runtime(const Config& cfg)` | 保存配置副本并建立组件依赖。 |
| `int run()` | 组合部署。按配置创建、驱动并销毁 Node。 |
| `int run(Node& node)` | 独立运行。借用调用者构造的单个 Node，驱动相同的生命周期，不接管对象所有权。 |
| `~Runtime()` | 兜底释放残余资源，不重复执行生命周期回调，不抛异常。 |

构造阶段不校验部署配置、不创建 Session、不初始化外部库、不启动线程。两个 `run` 重载均负责初始化环境、执行 Node 生命周期、阻塞等待退出、清理资源并返回退出码。调用者无需另行调用初始化或关闭接口。

`Logger`、`Tracer`、`ParameterManager`、`Monitor` 是 dflow 内部的具体类。Runtime 在构造时注入同一个 Context（各组件章节记作 `ctx`），再按 §3.2 的固定顺序初始化各组件。各组件从 Context 读取目录，负责配置映射、资源接入与收尾。四个组件固定接入，不参与业务库加载。各组件的外部库验收要求见第 8–11 章，集成负责人逐项核对，缺失能力由对应组件补齐并在代码注释和合并请求中说明。

| 环节 | `run()` | `run(Node&)` |
| --- | --- | --- |
| 实例来源 | 按部署配置创建 | 调用者提供尚未初始化的实例 |
| 生命周期 | Runtime 按实例名字典序编排 | Runtime 驱动同一套五阶段接口 |
| 对象销毁 | Runtime 逆序销毁 | 调用者在返回后销毁 |
| 运行服务 | 部署配置 | 默认配置，使用相同的 Context、线程服务、通知和退出机制 |

调用者保证 Node 在整个调用期间有效，且 Runtime 的对象寿命覆盖 Node。运行结束所需的资源释放应在 `fini()` 完成；返回后 Node 析构函数不能依赖已经关闭的运行服务。独立运行的 Session 规则见 §6.5。

自带入口的应用将解析后的配置传给 `Runtime(const Config&)`，再调用 `run()`。该调用阻塞至关闭完成。

### 3.2 启动与运行流程

组合部署按实例名字典序升序创建 Node，不依赖 JSON 键的书写顺序。按创建顺序逐个 `init(Runtime&)`，全部成功且基础库准备完成后再按相同顺序逐个 `start()`。每阶段之间检查关闭请求。v1 不声明 Node 依赖图。

**运行阶段边界**。步骤 1 仅用于 CLI 入口。两个 `run` 重载均执行步骤 2–17，完成清理后才返回。独立运行跳过部署列表校验和工厂创建，差异见 §1.1.2。

| 步骤 | 动作 | 失败处理（退出码） |
| --- | --- | --- |
| 1 | 启动入口解析 CLI，读取部署 JSON，省略进程名时使用配置文件名去掉扩展名，解析相对路径并保留原始配置供快照使用 | stderr，2 |
| 2 | 组合部署按 §1.3.1 的 Schema 校验部署 JSON，再按 §4.3 加载业务库，再检查注册冲突、Node 类型及实例名。创建线程前屏蔽 `SIGINT`、`SIGTERM`、`SIGHUP` | stderr，2 |
| 3 | SessionManager 按模式获取进程锁，创建 Session、写快照、更新 `current`、轮转并将 SessionInfo 写入 Context（§6） | stderr，3 |
| 4 | Runtime 补齐 Context 的 ProcessInfo，初始化动态状态并准备 ThreadManager | stderr，3 |
| 5 | 初始化 Logger | stderr，4 |
| 6 | 启动 Runtime 内部线程：信号线程、通知派发线程、线程扫描线程、看门狗 | 4 |
| 7 | 依次初始化 Tracer、ParameterManager、Monitor | 4，回滚已初始化组件 |
| 8 | 组合部署逐个调用 `Node::Create`；独立运行直接使用传入的 Node | 2，进入步骤 13 |
| 9 | 逐个调用 `init(Runtime&)`；成功后注册通知监听 | 1，进入步骤 13 |
| 10 | ParameterManager 检查参数覆盖值并保存快照 | 4，进入步骤 13 |
| 11 | 逐个 `start()`，全部成功后对未创建的配置线程记 WARN | 5，进入步骤 13 |
| 12 | 等待关闭请求（信号或 `requestShutdown`） | — |
| 13 | 按阶段记录分轮执行 stop、join、fini，仅销毁 Runtime 自建的 Node | — |
| 14 | 逆序关闭 Monitor、ParameterManager、Tracer | — |
| 15 | 停止 Runtime 内部线程 | — |
| 16 | 关闭 Logger（刷盘） | — |
| 17 | 写 Session 结束状态（§6.4），释放锁并恢复调用线程原有信号掩码 | — |

### 3.3 关闭顺序

步骤 13 由 Runtime 统一驱动。各轮按创建顺序的逆序遍历，**全部 stop 完成后才开始任何 join**。

1. 关闭 Node 通知入口并等待在途回调结束，禁止新建业务线程。
2. 对进入过 `start()` 的 Node 置 `kStopping`，请求其受管线程停止并调用 `stop()`。
3. 对同一批 Node 调用 `join()`，ThreadManager 兜底等待尚未回收的受管线程，完成后置 `kJoined`。
4. 对全部初始化成功的 Node 调用 `fini()`。正常结束置 `kStopped`，失败保留错误记录。组合部署最后逆序析构自建实例，独立运行仅解除对外部实例的借用。

### 3.4 失败回滚与超时

初始化失败的组件负责释放自身已申请的资源，Runtime 逆序关闭此前已完成初始化的组件。

- **环境初始化失败**。步骤 2–7 失败时，跳过 Node 生命周期，按步骤 14–17 逆序清理已完成的部分。只释放实际获取的资源，恢复原信号掩码，返回对应退出码。
- **提前关闭**。初始化期间收到关闭请求时，当前步骤结束后停止启动，按阶段记录执行清理。
- **Node 运行失败**。步骤 8–12 失败时，按步骤 13 回滚，再执行步骤 14–17。无论正常退出还是可恢复的失败，两个入口均在返回前停止内部线程并释放已获取的锁。

**失败回滚（建议）**。用阶段进入记录决定清理范围，不能只看当前枚举值。每个适用的清理阶段最多调用一次。

| 中断点 | 处理 |
| --- | --- |
| 构造失败 | 逆序析构已构造实例，不调用业务生命周期接口 |
| `init(Runtime&)` 返回 false 或抛异常 | 标记 `kInitFailed`，失败实例自行回滚部分资源，已成功实例仅调用 `fini()` |
| `start()` 返回 false 或抛异常 | 标记错误，失败实例可能已启动部分线程，连同已启动实例一起 stop、join。未启动但初始化成功的实例也要 fini |
| 回调或线程函数抛异常 | 在调用边界捕获，记录实例及阶段，请求关闭（退出码 5） |
| 清理阶段返回 false 或抛异常 | 记录错误并继续其他实例的清理。无法确认线程已退出时禁止释放其依赖对象，按致命故障退出 |

看门狗分别监控每次 init、start（默认 10000、1000 ms）。建议每个 Node 的 stop、join（含兜底等待）、fini 共用累计 5000 ms 预算，不计其他实例的耗时。超时记 FATAL、刷日志并 `_exit(6)`。

### 3.5 关闭请求与退出码

Node 可调用 `requestShutdown()` 请求正常退出，默认退出码为 0，原因字符串为空。该调用立即返回，与退出信号共用 §3.3 的有序关闭流程。Node 通过 `stop()` 接收停止通知，受管线程可通过 `StopToken` 感知停止请求。

- 关闭来源：`SIGINT`/`SIGTERM`/`SIGHUP`（由信号线程 `sigwait` 接收）、`Runtime::requestShutdown`、致命异常。
- 首个关闭请求的退出码生效，后续请求只记日志。
- 关闭过程中再次收到 `SIGINT`/`SIGTERM`：记 FATAL、`_exit(128 + signo)`。
- `SIGSEGV`/`SIGABRT`/`SIGFPE`/`SIGILL`/`SIGBUS` 由 Log 外部库的崩溃处理器负责（刷盘后终止），Runtime 不注册这些信号。

| 退出码 | 含义 |
| --- | --- |
| 0 | 正常关闭（信号、`requestShutdown()` 或显式传入退出码 0） |
| 1 | Node `init(Runtime&)` 失败 |
| 2 | CLI / 配置 / 业务库加载 / 注册错误 |
| 3 | Session 或进程锁错误 |
| 4 | 基础库组件初始化失败 |
| 5 | 启动失败或运行期致命错误（未捕获异常、动态状态类型名冲突） |
| ≥ 10 | `requestShutdown(code, reason)` 传入的业务自定义码 |
| 6 | 生命周期调用超时（看门狗） |
| 128+N | 关闭过程中再次收到信号 N |

> `requestShutdown(code, reason)`：`code` 为 0 表示正常关闭；业务错误码必须 ≥ 10，传入 1–9 时按 5 处理。

### 3.6 异常退出与恢复

- 进程崩溃时：Log 外部库刷盘；`flock` 锁由内核自动释放；Session 的 `session.json` 保持 `"end_state": "running"`。
- 下次启动的步骤 3 识别上次异常结束的 Session（§6.4），记 WARN 并将其标记为 `abnormal`。
- Framework 不做跨进程清理；共享内存等外部资源由持有它的 Node 在 `init(Runtime&)` 中自行处理残留。

## 4. Node

### 4.1 职责与接口

Node 是部署和生命周期管理的基本单元，负责业务资源及主动创建的线程。

```cpp
namespace dflow {
class Node {  // 仅展示 Runtime 相关接口，省略基类
 public:
  Node(const std::string& name, const Config& cfg);
  virtual ~Node();
  virtual void onContextChanged(const ContextChange&);
  virtual bool init(Runtime& runtime);
  virtual bool start();
  virtual bool stop();
  virtual bool join();
  virtual bool fini();

 protected:
  Runtime* runtime_ = nullptr;  // 非拥有，由 Node::init 赋值
};
}  // namespace dflow

#define REGISTER_NODE(Type)  // 见 §4.3
```

五个生命周期接口均为非纯虚函数。派生类按需重写，并满足 §4.2 的阶段要求。

| 接口 | Node 默认行为 |
| --- | --- |
| `init(Runtime&)` | 将传入的 Runtime 地址保存到 `runtime_`，返回 `true` |
| `start()`、`stop()`、`join()`、`fini()` | 不执行额外操作，返回 `true` |
| `onContextChanged(change)` | 空操作 |

**初始化约定**。托管和独立运行均由调用方提供 Runtime，每个实例只调用一次 `init(Runtime&)`。重写时，派生类须先调用直接基类的 `init(runtime)`，成功后再执行业务初始化，失败则返回 `false`。构造期间不可访问 Runtime。调用方保证 Runtime 的生命周期覆盖 Node。失败回滚见 §3.4。

Node 访问 Runtime、创建线程及读写状态的辅助接口暂不规定。

### 4.2 生命周期与状态机

```cpp
namespace dflow {
enum class NodeState { kCreated, kInitializing, kInitialized, kStarting, kRunning,
                       kStopping, kJoined, kStopped, kInitFailed, kError };

struct NodeInfo {
  std::string name;
  std::string type;
  NodeState state;
  int64_t state_since_ns;                    // 状态变更时间
  std::string last_error;                    // 最近一次错误描述，无则为空
};
}  // namespace dflow
```

正常路径为 `Created → Initializing → Initialized → Starting → Running → Stopping → Joined → Stopped`。两种模式下，Runtime 在管理线程串行调用各阶段，业务执行由 Node 自行驱动。

| 调用 | 成功返回时的保证 |
| --- | --- |
| `init(Runtime&)` | 资源和配置就绪，尚未启动业务线程 |
| `start()` | 已启动业务，非阻塞返回。创建线程失败须向上传递 |
| `stop()` | 已发出停止请求并唤醒等待者，不等待其他 Node 或线程退出 |
| `join()` | Node 已等待自身工作线程退出，后续不再执行业务回调 |
| `fini()` | 释放初始化资源 |
| `onContextChanged(change)` | 在通知线程执行，不阻塞。超过告警阈值时记 WARN，阈值待定 |

### 4.3 注册与实例化

组合部署在 `run()` 的步骤 2 完成加载和校验，早于 Session 创建。独立运行的 `run(Node&)` 直接使用传入的实例，跳过业务库加载。

1. 校验 `libraries` 的结构和路径。由 CLI 解析相对路径；自带入口传入 Config 时，调用者按同一规则补全进程名并解析路径。纯内存配置没有文件名时，由调用者提供进程名。
2. 按顺序调用 `dlopen` 加载业务库。库加载时由 `REGISTER_NODE(Type)` 和 `REGISTER_MODULE(Type)` 静态注册，注册名为宏参数原文（含命名空间）。静态初始化仅登记类型，不创建业务实例或启动线程。
3. 汇总编译期链接和动态加载的注册结果。按 §12.2 检查同类别重名，再检查各部署类型是否为已注册 Node、实例名是否唯一。库与类型无需一一对应。
4. 库文件、依赖或符号解析失败时，报告配置项路径、库路径和加载器错误。注册及实例校验失败时报告相关类型或实例。上述失败均停止启动，退出码为 2，不忽略失败库继续执行。

**库的生命周期**。建议使用 `RTLD_NOW | RTLD_LOCAL`，由各业务库显式链接自身依赖。已加载的库保留到进程退出，避免注册表中的创建函数、回调或析构函数失效。当前不支持运行中热加载或卸载。

- 部署文件解析为 `dflow::Config`。Runtime 按实例名字典序调用 `Node::Create(name, type, cfg)`。取对象键作为 `name`，用 `Config` 字符串传递解析后的配置文件路径，省略 `config` 时传入 JSON `null`。
- 构造函数仅保存实例名和配置路径。Node 在 `init(Runtime&)` 中读取、解析和校验业务配置。缺少必需配置或读取、解析、校验失败时返回 `false`。

```cpp
namespace dflow {
struct NodeConfig {                          // 初始化后只读
  std::string name;
  std::string type;
  std::optional<std::string> config_path;    // 解析后的业务配置文件路径
};
}  // namespace dflow
```

## 5. Context

### 5.1 职责、接口与关键成员

一次运行对应一个 Context。它是 Runtime 的数据成员，集中提供四类信息。

| 数据 | 写入方 | 读取方式 |
| --- | --- | --- |
| ProcessInfo | Runtime 在启动时填充 | `ctx.GetProcessInfo()` 返回只读进程名、Runtime ID、构建版本等 |
| SessionInfo | SessionManager 在会话创建成功后填充 | `ctx.session()` 返回只读 Session ID、运行目录、各输出目录及持久化目录 |
| NodeInfo | Runtime 在接入 Node 和状态变化时更新 | `ctx.getAllNodeInfo()` 返回本次运行所有 Node 的线程安全快照，包含实例名、类型、状态、变化时间和最近错误 |
| 动态状态 | 各状态的责任方 | 按类型读取最新值，按需接收变化通知 |

Context 维护动态状态的版本、写入者和待派发变化。Context 保存 Node 状态表，查询返回值不引用 Node 实例。Runtime 负责生命周期编排和状态更新，SessionManager 负责文件系统操作，ThreadManager 负责线程资源。

```cpp
namespace dflow {
// 仅列出服务接口和体现职责、所有权的关键成员。
class Context {
 public:
  const ProcessInfo& GetProcessInfo() const;
  const SessionInfo& session() const;
  std::vector<NodeInfo> getAllNodeInfo() const;
  template<class T> T Get() const;
  template<class T> bool Set(std::string_view owner, T value);

 private:
  ProcessInfo process_info_;
  SessionInfo session_info_;
  std::vector<NodeInfo> node_infos_;
  // 动态状态和订阅的存储结构暂不规定。
};
}  // namespace dflow
```

### 5.2 静态信息与状态归属

```cpp
namespace dflow {
enum class RunMode { kDev, kStrict };

struct ProcessInfo {                         // 初始化后只读
  std::string runtime_id;                    // UUIDv4，每次启动唯一
  std::string process_name;
  std::string build_version;                 // 编译期宏 RTF_BUILD_VERSION（git describe）
  RunMode mode;
  pid_t pid;
  int64_t start_time_ns;                     // 启动时间
  std::map<std::string, std::string> extra;  // 扩展元数据，新增字段优先放此处
};

struct SessionInfo {                         // 由 SessionManager 填充，发布后只读
  std::string session_id;                    // 等于 Session 目录名
  std::filesystem::path process_dir;         // <session.directory>/<name>
  std::filesystem::path session_dir;         // <process_dir>/<session_id>
  std::filesystem::path persistent_dir;      // <process_dir>/persistent
  std::filesystem::path config_dir;
  std::filesystem::path log_dir;
  std::filesystem::path trace_dir;
  std::filesystem::path monitor_dir;
  std::filesystem::path record_dir;
};
}  // namespace dflow
```

线程归属与动态状态写入者均使用 Node 实例身份。

Runtime 在 Node 初始化成功后向 Context 登记回调，停止前注销并等待在途调用结束。Monitor 需要录制联动时单独订阅，关闭前解除订阅。

### 5.3 动态状态类型

```cpp
struct RecordingState {
  enum class Value { kIdle, kActive };
  Value value = Value::kIdle;
};
RTF_CONTEXT_STATE(RecordingState, "recording_state");  // 必须在全局命名空间、头文件中声明
```

- `RTF_CONTEXT_STATE(T, name)` 特化 `dflow::ContextStateTraits<T>`，提供唯一字符串名。未声明的类型调用 `Get/Set` 编译失败（`static_assert`）。
- `T` 必须可默认构造、可拷贝。建议为小型值类型（≤ 数百字节）。
- 两个不同 C++ 类型使用同一 name：首次访问时检测（`std::type_index` 不一致），记 FATAL 并 `requestShutdown(5, reason)`。
- 约定状态类型（如 `RecordingState`）放在独立的约定头文件 `dflow/states/*.h`，Core 不引用任何具体状态类型。

### 5.4 状态读写

| 操作 | 行为 |
| --- | --- |
| `Get<T>()` | 读锁下拷贝返回当前值；从未 `Set` 过则返回 `T{}`。线程安全。 |
| `Set<T>(owner, v)` | 写锁下存储新值（`shared_ptr<const T>`），版本号 +1，将 name 加入待派发集合，唤醒派发线程，**立即返回**。不比较新旧值，每次 `Set` 均产生通知。 |
| 责任方校验 | 某状态首次被 `Set` 时，调用方实例名记为责任方。之后其他身份 `Set` 返回 `false`、不修改值、记 ERROR。 |

### 5.5 变化通知

- 每个 `Context` 一个派发线程 `rtf.notify`（受管线程，归属 `shared/runtime`）。
- 派发循环：等待唤醒 → 加锁取走待派发集合（多次 `Set` 自然合并）→ 解锁 → 构造 `ContextChange` → 按监听注册顺序依次调用 `onContextChanged`（在锁外）。
- `ContextChange` 接口：`template<class T> bool Contains() const;`、`const std::vector<std::string>& Names() const;`。不携带值，接收方用 `Get<T>()` 读最新值。
- 监听集合：两种模式下 Runtime 在 `init(Runtime&)` 成功后注册、关闭序列第 1 步注销；故仅 `Initialized`/`Starting`/`Running` 状态的 Node 收到通知。注册前发生的变化不补发。
- 注销：标记失效；若派发线程正在执行该监听回调，调用方等待其返回。若在派发线程自身内注销（回调中），不等待。
- 回调抛异常：捕获，Node 置 `kError`，`requestShutdown(5, reason)`；继续派发给其余监听者。
- 回调中允许调用 `Set`（产生下一轮通知）。
- 关闭：步骤 15 停止派发线程，丢弃未派发的变化。

## 6. SessionManager

### 6.1 职责与目录布局

SessionManager 负责目录创建、进程锁、配置快照和轮转。其他组件通过 `Context::session()` 读取 §5.2 的 SessionInfo。

```text
<session.directory>/<name>/
├── .process.lock              # 托管模式的进程互斥锁（flock）
├── .session_seq               # 单调递增序号
├── current -> 20261213_113000 # 相对路径软链接
├── 20261213_113000/
│   ├── session.json           # Session 元数据（§6.4）
│   ├── session.lock           # 活动标识（flock，进程存活期间持有）
│   ├── config/                # 启动时创建
│   ├── log/  trace/  monitor/  record/   # 按需创建
└── persistent/                # 按需创建，永不轮转
```

### 6.2 创建流程

1. 托管模式：对 `.process.lock` 加 `flock(LOCK_EX|LOCK_NB)`，失败即“同名进程已运行”，退出码 3。独立运行不加进程锁。
2. 读取 `.session_seq`，加 1 后以“写临时文件 + `rename`”方式回写。文件不存在或内容非法时，取现有所有 `session.json` 中 `seq` 最大值 + 1（无则为 1）。
3. Session ID = 本地时间 `YYYYMMDD_HHMMSS`；目录已存在则依次追加 `_1`、`_2`…直到不存在。
4. 创建 Session 目录、`config/`；创建 `session.lock` 并加 `flock(LOCK_EX)`，持有至进程结束。
5. 写 `session.json`（`"end_state": "running"`）。
6. 写配置快照：原始部署配置文件逐字节复制为 `config/deploy.json`；补全默认值并解析路径后的生效配置写为 `config/effective.json`。参数快照见 §8。
7. 更新 `current`：创建 `current.tmp` 软链接指向新 Session 目录名，再 `rename` 为 `current`。
8. 处理上次异常结束 Session（§6.4）。
9. 轮转（§6.3）。
10. SessionManager 将最终 Session ID 和实际路径一次性写入 Context 的 SessionInfo。路径指向本次会话的真实目录，不经过 `current`。持久化目录位于进程目录下，跨会话保留。

读取 `ctx.session()` 只访问内存。对于按需创建的目录，Runtime 在启用对应输出前安排 SessionManager 创建目录。路径已确定和目录已落盘是两个不同状态。

未校时场景：目录名可能乱序或重复，由第 3 步去重；排序与轮转只依据 `seq`，不依赖目录名或 mtime。

### 6.3 轮转

- `session.max_sessions`：默认 10，最小 1，计数包含当前 Session。
- 候选集：`<process_dir>` 下含合法 `session.json` 的子目录。不含 `session.json` 的目录（包括 `persistent`、未知目录）一律不处理。
- 排除：当前 Session；`session.lock` 可被他人持有（`flock(LOCK_EX|LOCK_NB)` 失败）的 Session。
- 按 `seq` 升序删除，直到 Session 总数 ≤ `max_sessions`。删除失败记 WARN 并继续。

### 6.4 session.json 与结束状态

```json
{
  "seq": 42,
  "session_id": "20261213_113000",
  "runtime_id": "3f1cb144-bedd-4aec-a983-364dcf346c77",
  "process_name": "ad_core",
  "pid": 12345,
  "build_version": "v1.2.0-5-gabc123",
  "mode": "strict",
  "start_time_ns": 1765596600000000000,
  "end_state": "running",
  "end_time_ns": null,
  "exit_code": null
}
```

`mode` 可取 `dev`、`strict` 或 `standalone`。

- 正常结束（步骤 17）：写 `"end_state": "clean"`、`end_time_ns`、`exit_code`。
- 异常识别：候选 Session 中 `"end_state": "running"` 且 `session.lock` 可加锁者，判定为异常结束，改写为 `abnormal`，记 WARN（含 session_id）。
- 所有 JSON 写入采用“临时文件 + `rename`”。

### 6.5 独立运行

- `run(Node&)` 在步骤 3 创建默认 Session，执行 §6.2 的目录创建流程并跳过进程锁。模式记为 `standalone`。仅构造 Runtime 不产生目录。

## 7. ThreadManager

### 7.1 职责与数据结构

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

### 7.2 CreateThread

1. 校验 `name`：`[a-z0-9_]{1,32}`，在该 Node 内唯一，否则返回错误。
2. 查找配置 `nodes[<node>].threads.<name>`：
   - 存在：使用其属性。
   - 不存在：开发模式使用 Framework 默认（不设置任何调度属性，即继承进程的 `SCHED_OTHER`、nice、亲和性，系统默认栈）；严格模式返回错误。
3. 以 `pthread_attr` 设置栈大小后创建线程。新线程内依次：取 TID → 设置 OS 线程名（`name` 截断至 15 字节）→ 设置线程标签 → 应用调度属性（`sched_setscheduler`、`setpriority`、`sched_setaffinity`，针对本 TID）→ 登记到线程表 → 通过 promise 回报结果。
4. 任一属性应用失败：线程不执行 `fn` 并退出，登记状态 `kConfigFailed`，`CreateThread` 返回错误（含 errno 描述）（S05.2 失败处理）。
5. 成功：调用方收到 `ThreadHandle` 后 `fn(stop_token)` 开始执行。`fn` 返回或抛异常后线程登记为 `kExited`；抛异常按 §3.4 处理。
6. 所有权：线程归属创建它的 Node；Node 负责停止和等待，Runtime 广播停止请求并兜底回收（§3.3）。`fn` 必须周期性检查 `StopToken` 或响应 Node 自身的停止机制。

### 7.3 已有线程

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

### 7.4 Framework 内部线程

| 线程 | 归属 | 说明 |
| --- | --- | --- |
| 主线程 `main` | `shared/runtime` | 启动时自注册 |
| `rtf.signal` | `shared/runtime` | `sigwait` 接收关闭信号 |
| `rtf.notify` | `shared/runtime` | 通知派发 |
| `rtf.thread_scan` | `shared/runtime` | 线程扫描 |
| `rtf.watchdog` | `shared/runtime` | 生命周期超时监控 |

其调度属性通过 `thread.framework.<线程名去掉 rtf. 前缀>` 配置，规则同 Node 线程。外部库（Log/Trace/Parameter/Monitor/中间件）的内部线程通过 `thread.external` 规则纳管，集成负责人须在默认配置模板中为四项外部基础库的内部线程补齐规则。

## 8. ParameterManager

### 8.1 职责与运行约定

ParameterManager 负责把外部参数库接入 Runtime，统一配置加载顺序、校验时机、快照和持久化路径。外部库执行具体的参数存取、校验和变更回调。步骤编号见 §3.2。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7；Node `init(Runtime&)` 之前完成文件加载 |
| 文件路径 | 快照使用 `ctx.session().config_dir / "parameters.json"`，持久化使用 `ctx.session().persistent_dir / "parameter/params.json"` |
| 命名空间 | 每个 Node 的参数以 `<node_name>.` 为前缀声明（`node_name` 取自 `name_`），保证同类型多实例互不冲突 |
| 加载优先级 | `persistent/parameter/params.json` > `parameter.file` > 声明默认值。ParameterManager 初始化时加载两个文件作为“覆盖值”；Node 声明参数时取最高优先级的覆盖值，校验失败则声明返回错误，Node 应使 `init(Runtime&)` 返回 `false` |
| 未使用覆盖值 | `ParameterManager::onNodesInitialized` 中对未匹配任何声明的覆盖键逐条记 WARN |
| 快照 | `ParameterManager::onNodesInitialized` 中将全部参数（名、类型、生效值、来源）写入 `<session>/config/parameters.json` |
| 读取 | Node 使用外部库的缓存读取接口；单个参数读写原子，读者只会看到旧值或新值 |
| 运行期修改 | 外部库接口：先校验，失败拒绝并保持原值；成功后在**修改调用方线程**同步调用变更回调。回调必须非阻塞；Node 若需在业务线程中生效，在回调中仅记录标志，由业务循环在下一周期读取 |
| 持久化 | 仅在显式调用外部库保存接口时写 `persistent/parameter/params.json`（临时文件 + `rename`），不自动保存 |

### 8.2 外部库验收要求

支持命名空间、`bool/int/double/string` 及数组、默认值与范围校验；支持“先加载覆盖值、后声明”；线程安全低开销读取；枚举参数及元信息；运行期修改带校验与回调；可保存到指定文件。来源为 S07.5。

## 9. Logger

### 9.1 职责与运行约定

Logger 负责在业务启动前配置进程级日志库，维护统一的输出目录、等级和线程标签，退出时刷盘。步骤编号见 §3.2。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | Runtime 步骤 5，早于所有 Node 及其他基础库组件；关闭为步骤 16，晚于所有 Node 完成清理（S07.2 生命周期） |
| 输出目录 | `ctx.session().log_dir` |
| 每条记录字段 | 时间戳、等级、TID、标签、消息 |
| 标签 | `dflow` 提供线程局部标签 `dflow::SetThreadTag(std::string_view)` / `dflow::GetThreadTag()`。Framework 在以下场景设置为 Node 名：调用 Node 的 `init/start/stop/join/fini/onContextChanged` 期间；`CreateThread` 线程全程；`RegisterCurrentThread` 之后。Framework 内部线程标签为 `runtime`。适配层通过外部库的格式化/Sink 扩展点将标签写入每条日志。Node 也可直接使用外部库原生接口显式附带标签 |
| 等级 | 五级 `DEBUG/INFO/WARN/ERROR/FATAL`，进程全局。初始等级由 `log.level` 指定，默认 `INFO`。运行期由外部库接口查询/修改，立即生效 |
| Sink | 文件 Sink 默认开启，单文件上限 `log.file.max_file_size_mb`（默认 100），最多 `log.file.max_files`（默认 20）个；终端 Sink 由 `log.console`（默认 `false`）控制；ext 通过外部库接口追加/替换/关闭 Sink |
| 信号 | 外部库禁止处理 `SIGINT`/`SIGTERM`/`SIGHUP`；崩溃信号由外部库处理（§3.5） |
| Node 用法 | 直接使用外部库原生宏/接口，Framework 不再封装 |

### 9.2 外部库验收要求

可指定输出目录；支持文件大小轮转；五级等级且可运行期修改；多线程安全；可扩展格式化以写入 TID 与线程标签；可追加/移除 Sink；可显式刷盘关闭；可关闭对 `SIGINT/SIGTERM` 的处理。来源为 S07.2。

## 10. Tracer

### 10.1 职责与运行约定

Tracer 配置进程共享的采集后端、信号过滤和本地输出，业务通过外部 Trace 库写入信号。步骤编号见 §3.2。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7，Log 之后、Node 之前；关闭在所有 Node 完成清理后 |
| 输出目录 | 默认本地 Sink 写入 `ctx.session().trace_dir` |
| 采集控制 | 启动时按 `trace.include` / `trace.exclude`（信号名前缀，`*` 表示全部）设置；exclude 优先。运行期控制与信号查询使用外部库接口 |
| Sink 扩展 | ext 通过外部库接口追加/替换/关闭 Sink |
| Node 用法 | 直接使用外部库原生接口 |

### 10.2 外部库验收要求

可指定输出目录；多线程安全；可枚举已注册信号及元信息；可按前缀启停采集；可追加/替换/关闭 Sink；可显式刷盘关闭。来源为 S07.3。

## 11. Monitor

### 11.1 职责与运行约定

Monitor 将 Node 和线程快照接入外部监控库，按配置采集运行指标，支持录制状态联动。步骤编号见 §3.2。

| 项 | 规定 |
| --- | --- |
| 初始化时机 | 步骤 7，Log/Trace/Parameter 之后、Node 之前；关闭在所有 Node 完成清理之后、Parameter/Trace/Log 之前 |
| 输出目录 | 默认本地 Sink 写入 `ctx.session().monitor_dir` |
| Runtime 元数据注入 | Monitor 通过 `ctx.getAllNodeInfo()` 读取 Node 快照。Runtime 在初始化 Monitor 时提供线程查询回调，调用 ThreadManager 的 `GetThreadInfo()` 获取线程快照。Monitor 向外部库提供按 TID 查询归属、逻辑名称和调度属性的回调，并注册 `RuntimeCollector`，定期比较两类快照，按变化上报 `node.state` 和 `thread.anomaly`。关闭时注销采集器和回调，等待在途查询完成。 |
| 动态状态联动 | `monitor.detail_on_recording: true` 时，`Monitor::onContextChanged` 监听 `RecordingState`：变为 `kActive` 时调用外部库接口开启详细事件模式，变为 `kIdle` 时恢复配置初始值 |
| 采集控制与 Sink 扩展 | 启动时按 `monitor` 配置段初始化外部库；运行期启停、切换详细模式及追加/替换/关闭 Sink 由业务或 `ext` 直接调用外部库原生接口 |
| 内部线程 | 外部 Monitor 库的后台线程通过 `thread.external` 规则纳管（或自注册为 `shared/monitor`） |
| Node 用法 | 直接使用外部 Monitor 库原生埋点与控制接口，Framework 不再封装 |

### 11.2 外部库验收要求

可指定输出目录；支持文件轮转；多线程安全且热路径低开销；支持常驻聚合与按需详细模式及运行期启停；可追加/替换/关闭 Sink；可显式刷盘关闭；支持注入可选的线程元数据查询回调；支持注册自定义 `Collector`（用于 `RuntimeCollector` 及平台扩展如 GPU）；不依赖 `dflow`。来源为 S07.6。

## 12. 现有 dflow 的改造清单

### 12.1 拆分 Node 与 FlowNode

| 改动位置 | 改造内容 |
| --- | --- |
| `node.h/.cpp` | 将原 Node 的根模块、执行器和工作线程实现迁到 FlowNode。通用 Node 保留 `(name, cfg)` 构造方式，实现 §4.1 的运行服务入口和生命周期契约。普通 Node 无需 `top` 配置。 |
| `flow_node.h/.cpp` | 新增 `FlowNode : public Node`，重写全部五个生命周期接口，负责模块树和执行线程的启动、停止、等待及资源释放。在 `init(Runtime&)` 中读取自身的 JSON 配置文件，按文件中 `top` 的 `type/config` 创建根 Module 并配置、连接模块树。工作线程统一由 ThreadManager 创建。 |
| 现有业务派生类 | 将 Node 派生类的 `init() override` 迁移到 `init(Runtime&) override`，先调用直接基类的初始化接口，例如 FlowNode 调用 `Node::init(runtime)`，其派生类调用 `FlowNode::init(runtime)`。依赖原数据流能力的类（如 `Ros2NodeV2`）改继承 FlowNode，同步修改基类构造和工作线程的启动、等待逻辑。 |

默认 FlowNode 用一个工作线程驱动一个 Executor。派生类可自行安排多个执行器、共享驱动线程或联合驱动中间件。Module、Port、Executor 均不注入 Runtime。

### 12.2 调整注册与创建逻辑

- `component.h`、`node.h`、`module.h`：从 Component 移除 `EnableFactory<Component>`。Node 和 Module 分别继承 `EnableFactory<Node>` 和 `EnableFactory<Module>`。FlowNode 及其派生类共用 Node 注册表。
- 注册宏：新增 `REGISTER_NODE`，调整 `REGISTER_MODULE`，分别登记到对应基类的注册表，编译期检查派生关系。Node 和 Module 的注册表由 `libdflow.so` 分别提供唯一存储与共享访问入口。启动程序及各业务库不得各自维护一份模板静态表。
- `utils.h`：为工厂模板增加类型枚举和冲突查询。同类别重名保留首项、记录冲突，跨类别允许同名。启动时汇总两类冲突并按类别报告。部署类型校验和 CLI 列表只查询 Node 表。
- 创建调用点：将 `Component::Create` 按类别迁到 `Node::Create` 或 `Module::Create`。保留 `Module::Create<T>` 供 `spawnModule<T>` 使用。先确认类型转换成功再转移所有权，区分未知类型、类型不匹配和构造异常。创建失败不得向模块树插入空指针。

### 12.3 调整执行和停止行为

- **失败传播**。Module 各阶段将失败逐层返回给 FlowNode，部分启动失败也按 §3.4 回滚。
- **执行线程**。将 `node_test.cpp` 中 SourceModule 的定时生产线程移到测试 Node。跨线程输入通过 `enqueue` 投递，直接执行回调的 `put` 只在对应执行器线程内使用。
- **空闲与退出**。默认工作循环在队列为空时等待输入，不能仅凭源 Module 的 `running_` 判断退出。同步访问停止标志，关闭队列时唤醒等待中的消费者和因队列满而阻塞的生产者。待驱动线程退出后再断开 Port、释放模块树，避免排队任务访问已销毁对象。

### 12.4 构建与迁移验证

保留现有 `dflow` 共享库目标，纳入新增源码和公开头文件，按 §2.3 增加启动目标。验证普通 Node 无需数据流配置即可启动，原有数据流示例迁移后仍能从源模块传递到下游。注册隔离、类型转换失败、空闲后恢复、满队列退出和部分启动失败的验收见[实施计划](runtime-framework-implementation-plan.md) WP3、WP13。

## 附录 A. 设计决策记录

本节记录 Spec 未规定、由本设计确定的事项。状态为“待确认”的决策在评审通过后改为“已确认”；变更任一决策须同步修改对应章节。

| 编号 | 决策 | 理由 | 未采用的备选 | 章节 | 状态 |
| --- | --- | --- | --- | --- | --- |
| D01 | 语言标准 C++17，构建 CMake ≥ 3.16，平台仅 Linux | 车载工具链普遍支持；线程/调度/`/proc` 依赖 Linux | C++20（工具链覆盖不足） | 附录 C.3 | 待确认 |
| D02 | 部署配置、参数文件、快照与会话元数据统一使用 JSON | 复用 dflow::Config，避免跨格式转换 | 引入第二种配置格式 | 附录 C.3、§4.3、§1 | 已确认 |
| D03 | Runtime 直接持有 Logger、Tracer、ParameterManager、Monitor，业务使用外部库原生接口 | 集成细节由具体类负责 | 通用插件体系 | §8–11 | 已确认 |
| D04 | `dflow` 直接依赖 Log 外部库；四项外部库均不依赖 `dflow` | Core 自身需要日志；保持全部基础库可独立使用 | Core 内置独立日志（重复实现） | §2.3 | 待确认 |
| D05 | 默认按 libraries 在启动时动态加载业务库，支持编译期链接及混合部署 | 新增业务类型无需重编通用入口 | 仅编译期链接、运行中热替换 | §2.3、§1.3、§4.3 | 已确认 |
| D06 | `start()` 为非阻塞，Node 使用受管线程执行业务循环 | Runtime 可顺序启动全部 Node 并统一监控 | `start()` 阻塞、Runtime 为每个 Node 开线程 | §4.2 | 待确认 |
| D07 | 启动按实例名字典序逐个 `init(Runtime&)` 再逐个 `start()`，关闭逆序；v1 不支持依赖声明 | 行为确定、易排查 | 依赖图拓扑排序 / 并行启动（列入 v2） | §3.2、§3.3 | 待确认 |
| D08 | 进入 start 的实例参与 stop 和 join，初始化成功的实例参与 fini | 覆盖部分启动及未启动状态 | 只清理 Running 实例 | §3.4 | 待确认 |
| D09 | 生命周期调用超时由看门狗记 FATAL 后 `_exit(6)`，交给外部进程管理器重启 | 无法安全抢占卡死的 Node 调用 | 仅告警继续运行（可能永久挂起） | §3.4 | 待确认 |
| D10 | Framework 捕获 Node 代码抛出的异常：`init(Runtime&)` 中视为失败，其余触发致命关闭（退出码 5） | 防止异常逸出导致无日志崩溃 | 不捕获（`std::terminate`） | §3.4 | 待确认 |
| D11 | 关闭信号由专用线程 `sigwait` 处理，主线程在创建任何线程前屏蔽信号；崩溃信号交给 Log 外部库 | 避免异步信号处理函数中的不安全操作 | 传统 `signal` 处理函数 | §3.2、§3.5 | 待确认 |
| D12 | 退出码表固定（0–6 Framework 保留，业务码 ≥ 10） | 供进程管理器区分故障类型 | 统一非 0 | §3.5 | 待确认 |
| D13 | Runtime ID 为每次启动生成的 UUIDv4；Session ID 等于目录名 | Runtime ID 不依赖时钟，未校时也全局唯一 | Runtime ID 与 Session ID 合一 | §5.2、§6.2 | 待确认 |
| D14 | Session 目录名使用本地时间，同名追加 `_N`；排序与轮转只依据 `.session_seq` 单调序号 | 解决同秒重启与未校时导致的乱序 | 按目录名或 mtime 排序 | §6.2、§6.3 | 待确认 |
| D15 | 活动 Session 以 `session.lock` 的 `flock` 识别；同名进程互斥以 `.process.lock` 实现（仅托管模式） | 进程崩溃时内核自动释放锁，无残留误判 | PID 文件（PID 复用导致误判） | §6.2、§6.4 | 待确认 |
| D16 | `max_sessions` 默认 10，计数包含当前 Session；无 `session.json` 的目录永不删除 | 防止误删 `persistent` 及人工放置的数据 | 按时间/空间配额清理 | §6.3 | 待确认 |
| D17 | 独立运行在进入 run 后创建 Session，默认进程名取可执行文件名 | 两种模式复用环境初始化流程 | 构造时创建 | §6.5 | 待确认 |
| D18 | Node 借用 Runtime，Context 只承担进程信息、动态状态和通知 | Node 自带实例身份 | 为每个 Node 分配运行环境视图 | §2、§5 | 已确认 |
| D19 | 动态状态类型须用 `RTF_CONTEXT_STATE(T, name)` 声明唯一名；未 `Set` 时 `Get` 返回 `T{}` | 编译期约束 + 可读名称（日志、Monitor）；避免空值语义 | `std::optional<T>` 返回值 | §5.3、§5.4 | 待确认 |
| D20 | 首个 `Set` 者自动成为该状态的唯一写入方，之后他人写入被拒绝 | 无需额外配置即可强制单一写入方 | 在配置中预先声明写入方 | §5.4 | 待确认 |
| D21 | `Set` 不比较新旧值，每次均产生通知 | 不要求 `T` 实现 `operator==`，语义简单 | 值相同不通知 | §5.4 | 待确认 |
| D22 | 每进程一个通知派发线程，按注册顺序串行回调；回调须非阻塞，超时仅告警 | 实现简单、顺序确定 | 每 Node 独立派发线程（线程数增加） | §5.5 | 待确认 |
| D24 | 日志 Node 标签通过线程局部变量由 Framework 自动设置 | Node 零改动即可区分归属 | 每条日志手动带标签 | §9 | 待确认 |
| D25 | 参数命名空间固定为 `<node_name>.`；运行期变更回调在修改方线程同步执行；仅显式调用时持久化 | 同类型多实例不冲突；语义确定 | 自动持久化；回调异步派发 | §8 | 待确认 |
| D26 | Monitor 通过线程元数据回调 + 自定义 `RuntimeCollector` 接入 Runtime 归因信息，`RecordingState` 联动由 `Monitor` 桥接 | 外部 Monitor 库零依赖 `dflow`，同时支持独立运行与进程内归因 | 外部监控库直接依赖 `dflow::Runtime` | §11 | 待确认 |
| D27 | `CreateThread` 在新线程内先应用调度属性再执行业务函数，失败则不执行并返回错误 | 满足“业务代码执行前生效、失败终止启动” | 创建后由外部线程设置（存在竞态窗口） | §7.2 | 待确认 |
| D28 | 未登记线程须在连续两次扫描中出现才判定；漂移只检测显式配置字段，且不自动纠正 | 避免与自注册竞争造成误报；纠正策略属于集成决策 | 自动纠正属性 | §7.3 | 待确认 |
| D29 | 按部署 Schema 检查未知键，仅校验业务配置路径的类型和非空约束，保留组件占位字段；相对路径相对部署配置文件目录解析 | 尽早暴露拼写错误；路径与工作目录无关 | 忽略未知键；相对工作目录 | §1.3 | 待确认 |
| D30 | dflow 内采用 Component → Node → FlowNode | 通用 Node 无需数据流 | NodeBase → Node | §12.1 | 已确认 |
| D31 | `Node::init(Runtime&)` 默认保存 Runtime，重写时由派生类先调用直接基类 | 保留工厂构造签名，确保业务初始化前可访问运行环境 | 构造函数注入或单独绑定 | §4.1、§3.2、§1.1.2、§12.1 | 已确认 |
| D32 | 默认 FlowNode 单线程驱动一个 Executor，派生类自定执行模型 | 线程归 Node，Module 专注数据流 | Runtime 统一编排执行器 | §12.1、§12.3 | 已确认 |
| D33 | 单库 `libdflow.so`，启动目标 `dflow_main` 输出为 `dflow` | 沿用现有库名，简化业务链接和部署 | 按内部模块分别建库 | §2.3、§1.2 | 已确认 |
| D34 | Node 和 Module 分别继承 `EnableFactory<Node>` 和 `EnableFactory<Module>` | 复用工厂逻辑并隔离类型 | 共用注册表或另建专用工厂 | §12.2 | 已确认 |
| D35 | Context 集中保存进程和会话信息，基础库组件通过 `ctx.session()` 读取路径 | SessionManager 统一负责目录操作，使用方只读路径 | 各组件直接查询 SessionManager | §2.2、§6.2、§5.2、§8–11 | 已确认 |
| D36 | 构造仅保存配置和建立依赖，两个 run 重载管理环境及 Node 生命周期，析构兜底 | 统一运行流程，外部实例保留调用者所有权 | 公开多阶段接口或构造时启动服务 | §3.1、§3.2、§1.1.2 | 已确认 |
| D37 | Runtime 仅通过 context() 和 threads() 暴露组件，Context 提供 Node 快照，Runtime 保留 requestShutdown() | 统一状态查询入口和有序退出流程 | 公开所有内部组件及退出轮询接口 | §3.1、§5.1 | 已确认 |
| D38 | 一份部署文件对应一个进程，部署字段直接放在顶层，省略 name 时使用文件名去掉扩展名 | 简化常用配置 | 嵌套进程对象并强制填写进程名 | §1.1.1、§1.3 | 已确认 |
| D39 | 部署 JSON 以 dflow.schema.json 定义结构与字段说明，运行时补充环境校验 | 编辑器、启动入口和 --check 共用配置约束 | 在文档和代码中重复维护字段表 | §1.3 | 已确认 |

## 附录 B. 待讨论事项

### B.1 评审索引

附录 A 保留每条决策的状态。以下按评审主题列出尚待确认的事项。

- 技术基线、链接与配置（D01、D04、D29）

- 启动、关闭、异常处理与退出码（D06、D07、D08、D09、D10、D11、D12）

- Session 标识、锁与轮转（D13、D14、D15、D16、D17）

- 动态状态与通知（D19、D20、D21、D22）

- 日志标签、参数生效及监控接入（D24、D25、D26）

- 线程调度与漂移检测（D27、D28）

### B.2 范围外与后续事项

| 编号 | 事项 | 归属 |
| --- | --- | --- |
| T07 | ROS Context、Executor 等中间件共享资源管理 | ext |
| T11 | Monitor 基础库内部设计与实现（M01–M07 采集器、埋点热路径、GPU 扩展等） | 外部 Monitor 基础库专项设计 |
| T12 | 安全关键状态切换及故障隔离 | 范围外（业务协调与安全门禁） |
| T15 | Trace/Monitor/通信数据接入 Record 的录制后端与策略 | ext；Core 已提供 `record/` 目录、`RecordingState` 约定 |
| — | Node 依赖声明与并行启动 | v2 |
| — | 对外控制/查询服务（LoggerNode、MonitorNode、ParameterNode、RecorderNode） | ext |

## 附录 C. 设计概述

### C.1 设计目标

dflow 在单个进程中运行一个或多个 Node。部署人员通过 JSON 选择实例、配置线程和运行目录。开发者通过同一套 Node 接口完成组合部署和单实例调试。Runtime 统一编排生命周期，业务自行选择通信方式和执行模型。

本文对应 [Spec v0.9.3](runtime-framework-spec.md)。Spec 中的三阶段接口和独立运行示例尚未同步，当前方案见 §1、§3–4。文中的 S、M、A 编号沿用 Spec。开发任务和验收项见[实施计划](runtime-framework-implementation-plan.md)。

### C.2 设计原则

| 编号 | 原则 |
| --- | --- |
| DT01 | Node 是逻辑功能单元；Process 是部署与故障隔离单元。 |
| DT02 | 工厂注册 + 配置驱动实现组合部署。 |
| DT03 | Framework 提供机制，Node 实现策略与功能。 |
| DT04 | Core 通信无关；通信机制由 Node 或 ext 选择。 |
| DT05 | Node 管理业务线程并决定执行方式，Runtime 统一提供线程服务。 |
| DT06 | Runtime 提供服务入口，Node 保留自身身份与配置，Context 存储进程信息和动态状态。 |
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

### C.3 技术基线

| 项 | 规定 |
| --- | --- |
| 语言 | C++17 |
| 编译器 | GCC ≥ 9（或同等 Clang） |
| 平台 | Linux（内核 ≥ 4.9），依赖 `/proc`、`pthread`、`sched_*`、`flock` |
| 构建 | CMake ≥ 3.16 |
| 配置 | JSON，复用现有 `dflow::Config`（`nlohmann::json`），见 §1.3 |
| Log | 外部进程级日志库（基于 g3log），集成见 §9 |
| Trace | 外部进程级 Trace 库，集成见 §10 |
| Parameter | 外部参数库，集成见 §8 |
| Monitor | 外部独立 Monitor 库，集成见 §11 |
| 命名空间 | `dflow`（外部基础库各自保留原命名空间） |
