# Runtime

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

[实现差异记录](../runtime-framwork-impl.md#6-实现与设计的差异)列出当前代码对部署配置、实例所有权和关闭流程的具体处理。待确认的改动单独记录。

## 1. 职责、接口与关键成员

Runtime 通过 `context()` 提供进程信息、目录、Node 静态信息及共享动态状态，通过 `thread()` 提供线程服务。上层扩展直接调用 `param2::Root` 查询和修改参数，通过 `param().save()` 显式保存活动文件。业务 Node 和 Module 直接使用 param 库声明和读取参数。

```cpp
namespace dflow {
class Runtime {
 public:
  explicit Runtime(const Config& cfg = Config::object());
  ~Runtime();

  int run(std::unique_ptr<NodeBase> node = nullptr);

  Context& context();
  ThreadManager& thread();
  ParameterManager& param();
  void stop(const std::string& reason = {});

 private:
  detail::RuntimeConfig config_;  // 生效配置、文件来源及可选的原文快照
  Context context_;
  ThreadManager thread_manager_;
  SessionManager session_manager_;
  LogManager log_manager_;
  TraceManager trace_manager_;
  ParameterManager parameter_manager_;
  Monitor monitor_;
  std::vector<std::unique_ptr<NodeBase>> nodes_;  // 按登记顺序持有所有节点
};
}  // namespace dflow
```

| 接口 | 调用约定 |
| --- | --- |
| `explicit Runtime(const Config& cfg = Config::object())` | 保存配置副本。省略参数时使用空对象。JSON 字符串表示部署文件路径，JSON 对象表示内存配置。 |
| `int run(std::unique_ptr<NodeBase> node = nullptr)` | 按配置创建节点。传入非空指针时，接管该实例的所有权，返回前销毁。 |
| `~Runtime()` | 兜底释放残余资源，不重复执行生命周期回调，不抛异常。 |

`detail::RuntimeConfig` 负责读取和校验 JSON、补全默认值及解析路径。Runtime 负责加载业务库、检查注册结果和创建节点。配置解析过程中不会加载业务库或构造节点。分工及原因见[实施方案第 6.1 节](../runtime-framwork-impl.md#61-runtimeconfig-与-runtime-的职责)。

Runtime 构造时创建非阻塞 `eventfd`，析构时关闭。构造阶段不读取或校验部署配置、不创建 Session、不初始化外部库、不启动线程。`run()` 负责初始化组件、执行 Node 生命周期、阻塞等待退出、清理资源并返回退出码。调用者无需另行调用初始化或关闭接口。

`LogManager`、`TraceManager`、`ParameterManager`、`Monitor` 是 dflow 内部的具体类。Runtime 在构造时注入同一个 Context（各组件章节记作 `ctx`），再按 [启动与运行流程](#2-启动与运行流程) 的固定顺序初始化各组件。各组件从 Context 读取目录，负责配置映射、资源接入与收尾。四个组件固定接入，不参与业务库加载。各组件的外部库验收要求见[ParameterManager](parameter-manager.md)、[LogManager](log-manager.md)、[TraceManager](trace-manager.md)。[Monitor](monitor.md) 仅预留接入点。集成负责人逐项核对，缺失能力由对应组件补齐并在代码注释和合并请求中说明。

| 调用 | 配置中的 `nodes` | 实例来源 |
| --- | --- | --- |
| `runtime.run()` | 必填 | Runtime 按配置创建 |
| `runtime.run(std::move(node))` | 省略 | 只运行调用者移交的实例 |
| `runtime.run(std::move(node))` | 已配置 | 先登记外部实例，再按配置创建其余实例 |

调用者使用 `std::move` 移交尚未初始化的节点。即使配置校验或启动失败，所有权也不会退回。节点在 `fini()` 释放依赖运行服务的资源。外部实例名与配置中的实例名不能重复。线程配置可以引用任一来源的节点。

## 2. 启动与运行流程

进程只允许调用一次 `run()`。CLI 正常启动时直接调用 `dflow::Runtime(file).run()`。文件在 `run()` 中读取一次，同时保留原文供 Session 存档。省略配置校验与信号初始化的提前返回分支后，主流程如下。

```cpp
config_.load(node ? std::optional(node->name()) : std::nullopt);
initSignals();

int result = initComponents();
if (result == 0) {
  if (node) {
    addNode(std::move(node));
  }
  result = createNodes();
}
if (result == 0) {
  result = startNodes();
}
if (result == 0) {
  spin();
}

destroyNodes();
finiComponents();
finiSignals();
return result;
```

| 阶段 | 主要操作 |
| --- | --- |
| 配置校验 | `RuntimeConfig::load` 按需读取部署文件，校验字段、实例名和线程归属，补默认值并解析路径。此时不加载动态库，也不创建 Session。 |
| 信号、Session 和日志 | `initSignals()` 屏蔽退出信号并创建 `signalfd`。`initComponents()` 先由 SessionManager 填写 ProcessInfo 并创建会话，再启动 LogManager。 |
| 加载业务库 | `loadLibraries` 按 `libraries` 的顺序加载动态库，检查注册冲突及配置中的节点类型。仅使用编译期链接时也校验所配置的类型。 |
| 其余组件 | 加载成功后依次初始化 ThreadManager、TraceManager、ParameterManager 和 Monitor。 |
| 节点登记与创建 | 如有外部实例，先用 `addNode` 登记。随后始终调用 `createNodes`，按实例名字典序创建并登记配置中的节点。省略 `nodes` 时直接返回。详见[注册与实例化](node.md#3-注册与实例化)。 |
| 节点启动 | `startNodes()` 先挂载全部参数包，按登记顺序逐个 `init`，统一[加载参数](parameter-manager.md#21-参数文件)，再按相同顺序逐个 `start`。对未创建的配置线程记 WARN。 |
| 进程运行 | 全部节点启动成功后，主线程进入 `spin()`，等待退出并定期刷新线程表。 |
| 关闭 | 按[关闭顺序](#3-关闭顺序)回收节点和组件，最后关闭 `signalfd`、恢复信号掩码并返回退出码。 |

### 主线程事件循环

`spin()` 在调用 `run()` 的主线程上执行。Runtime Core 不额外创建线程，业务 Node 和基础库自行管理各自的工作线程。

- 主线程在创建其他线程前屏蔽退出信号，后续线程继承掩码。自带入口若已有其他线程，须确保它们也屏蔽这些信号。启动期间不检查退出请求，已屏蔽的退出信号保持挂起。
- `spin()` 用 `poll()` 等待 `signalfd` 和 `eventfd`。任一描述符就绪即返回。启动阶段积累的信号和停止请求在首次等待时生效。
- 按单调时钟计算距下次扫描的剩余时间，作为 `poll()` 超时。每秒调用一次 `thread_manager_.refresh()`。等待被 `EINTR` 中断时重新计算剩余时间。

## 3. 关闭顺序

`destroyNodes()` 按登记顺序的逆序分轮执行，**全部 stop 完成后才开始任何 join**。

1. 禁止新建业务线程。ext 停止接收参数管理请求并等待在途调用结束。Context 停止接受新监听和新回调，等待在途回调结束。
2. 对进入过 `start()` 的 Node 置 `kStopping`，调用其 `stop()`，由 Node 通知工作线程退出并唤醒等待者。
3. 对同一批 Node 调用 `join()`，由各 Node 回收自己持有的线程，完成后置 `kJoined`。
4. 调用 `parameter_manager_.fini()`，当前实现为空，不卸载参数包。此后不再访问 Root，进程退出前不再启动 Runtime。
5. 对全部初始化成功的 Node 调用 `fini()`。正常结束置 `kStopped`，失败保留错误记录。Runtime 按登记顺序逆序销毁全部实例。
6. `finiComponents()` 依次关闭 Monitor、TraceManager、ThreadManager、LogManager、SessionManager。停止全部采集调用后再关闭 TraceManager，日志保持到 Trace 尾批处理结束。
7. `finiSignals()` 排空并关闭 `signalfd`，恢复主线程原有信号掩码。

## 4. 失败回滚

配置校验失败向 stderr 报错并返回 2，不创建 Session。信号初始化失败时关闭已创建的 `signalfd` 并恢复原信号掩码。正常启动时，业务库加载、注册冲突或节点类型检查失败返回 2，保留本次 Session 和错误日志。

`initComponents()` 失败时直接返回错误码，跳过节点登记与创建。`run()` 统一执行 `destroyNodes()`、`finiComponents()` 和 `finiSignals()`，在返回前清理已初始化的组件并恢复信号掩码。进程信息、Session 或主线程初始化失败返回 3，其余组件初始化失败返回 4。

启动期间调用 `Runtime::stop()` 会使 `eventfd` 保持可读，节点继续初始化和启动。若启动本身失败，直接进入回滚流程，跳过 `spin()`。

`run()` 不统一捕获框架内部的意外异常。异常一旦逃逸，后续清理步骤可能被跳过。

NodeBase 按自身状态判断哪些回调需要执行。`start()` 失败后仍执行 `stop()` 和 `join()`，`stop()` 失败后仍执行 `join()`。只有初始化成功但尚未启动或已经完成 `join()` 的节点执行 `fini()`。

| 中断点 | 处理 |
| --- | --- |
| 节点构造或参数包挂载失败 | 跳过全部 Node 生命周期接口。结束参数管理后逆序销毁托管实例，保留已完成的挂载，退出码 2 |
| `init(Runtime&)` 返回 false 或抛异常 | 标记 `kInitFailed`，失败实例自行回滚部分资源，已成功实例仅调用 `fini()` |
| `parameter_manager_.load()` 失败 | 跳过所有 Node 的 `start()`，逆序执行 `fini()` 并清理组件，退出码 4 |
| `start()` 返回 false 或抛异常 | 包括 `createThread()` 抛出的异常。记录错误并返回 5，进入回滚。失败实例与已启动实例一同执行 stop、join，回收已成功创建的线程。全部初始化成功的实例执行 fini |
| 回调或线程函数抛异常 | 在调用边界捕获，记录实例及阶段，请求有序关闭 |
| 清理阶段返回 false 或抛异常 | 记录错误并继续其他实例的清理。无法确认线程已退出时禁止释放其依赖对象，按致命故障退出 |

Runtime 不为生命周期调用设置超时。主线程执行这些调用期间不会处理退出信号。若调用卡死，重复发送退出信号也无法强制退出，必要时由外部发送 `SIGKILL`。

## 5. 关闭请求与退出码

Node 可调用 `runtime_->stop()` 或 `runtime_->stop("原因")`。非空原因在调用时写入日志，日志未就绪或已关闭时写入 stderr，Runtime 不保存原因。`stop()` 写入 `eventfd` 唤醒主线程，不等待节点清理。调用方须在 Runtime 析构前结束所有 `stop()` 调用。

- `SIGINT`、`SIGTERM`、`SIGHUP` 和 `stop()` 触发相同的[关闭顺序](#3-关闭顺序)。
- 恢复原信号掩码时，仍挂起的退出信号按原有信号处理方式处置。若信号导致进程终止，`run()` 不保证返回下表中的退出码。
- `run()` 返回启动结果。受管线程、Context 或 `poll()` 发生运行期错误时，记录错误并有序关闭，退出码保持为 0。
- `SIGSEGV`/`SIGABRT`/`SIGFPE`/`SIGILL`/`SIGBUS` 由 Log 外部库的崩溃处理器负责（刷盘后终止），Runtime 不注册这些信号。

| 退出码 | 含义 |
| --- | --- |
| 0 | 启动成功后完成关闭，包括因运行期错误触发的有序关闭 |
| 1 | Node `init(Runtime&)` 失败 |
| 2 | CLI / 配置 / 业务库加载 / 注册错误 |
| 3 | 信号屏蔽、进程信息、Session、进程锁或主线程初始化失败 |
| 4 | 事件描述符创建、基础库组件初始化或参数加载失败 |
| 5 | 节点 `start()` 失败或同一进程重复调用 `run()` |

## 6. 异常退出与恢复

- 进程异常退出后，内核释放进程锁。再次启动无需删除锁文件。
- Framework 不做跨进程清理；共享内存等外部资源由持有它的 Node 在 `init(Runtime&)` 中自行处理残留。
