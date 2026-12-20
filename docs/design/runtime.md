# Runtime

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责、接口与关键成员

Runtime 通过 `context()` 提供进程信息、目录、Node 静态信息及共享动态状态，通过 `thread()` 提供线程服务。上层扩展直接调用 `param::Root` 查询和修改参数，通过 `param().save()` 显式保存活动文件。业务 Node 和 Module 直接使用 param 库声明和读取参数。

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
  ThreadManager& thread();
  ParameterManager& param();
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

`Logger`、`Tracer`、`ParameterManager`、`Monitor` 是 dflow 内部的具体类。Runtime 在构造时注入同一个 Context（各组件章节记作 `ctx`），再按 [启动与运行流程](#2-启动与运行流程) 的固定顺序初始化各组件。各组件从 Context 读取目录，负责配置映射、资源接入与收尾。四个组件固定接入，不参与业务库加载。各组件的外部库验收要求见[ParameterManager](parameter-manager.md)、[Logger](logger.md)、[Tracer](tracer.md)。[Monitor](monitor.md) 仅预留接入点。集成负责人逐项核对，缺失能力由对应组件补齐并在代码注释和合并请求中说明。

| 环节 | `run()` | `run(Node&)` |
| --- | --- | --- |
| 实例来源 | 按部署配置创建 | 调用者提供尚未初始化的实例 |
| 生命周期 | Runtime 按实例名字典序编排 | Runtime 驱动同一套五阶段接口 |
| 对象销毁 | Runtime 逆序销毁 | 调用者在返回后销毁 |
| 运行服务 | 部署配置 | 默认配置，使用相同的 Context、线程服务、通知和退出机制 |

调用者保证 Node 在整个调用期间有效，且 Runtime 的对象寿命覆盖 Node。运行结束所需的资源释放应在 `fini()` 完成；返回后 Node 析构函数不能依赖已经关闭的运行服务。独立运行的 Session 规则见 [SessionManager · 独立运行](session-manager.md#4-独立运行)。

自带入口的应用将解析后的配置传给 `Runtime(const Config&)`，再调用 `run()`。该调用阻塞至关闭完成。

## 2. 启动与运行流程

组合部署按实例名字典序升序创建 Node，不依赖 JSON 键的书写顺序。按创建顺序逐个 `init(Runtime&)`，全部成功后统一加载参数，加载成功后再按相同顺序逐个 `start()`。启动期间在各步骤之间及每次 Node 生命周期调用返回后检查关闭请求。v1 不声明 Node 依赖图。

**运行阶段边界**。步骤 1 仅用于 CLI 入口。两个 `run` 重载均执行步骤 2–17，完成清理后才返回。独立运行跳过部署列表校验和工厂创建，差异见 [独立运行](../runtime-framework-design.md#112-独立运行)。

| 步骤 | 动作 | 失败处理（退出码） |
| --- | --- | --- |
| 1 | 启动入口解析 CLI，读取部署 JSON，省略进程名时使用配置文件名去掉扩展名，解析相对路径并保留原始配置供快照使用 | stderr，2 |
| 2 | 组合部署按 [JSON Schema](../runtime-framework-design.md#131-json-schema) 校验部署 JSON，再按 [Node · 注册与实例化](node.md#3-注册与实例化) 加载业务库，再检查注册冲突、Node 类型及实例名。创建线程前屏蔽 `SIGINT`、`SIGTERM`、`SIGHUP` | stderr，2 |
| 3 | 调用 [SessionManager](session-manager.md) 的 `init(config_)`，获取进程锁、创建会话并将会话信息写入 Context | stderr，3 |
| 4 | Runtime 补齐 `ProcessInfo` 的进程字段并将其设为只读，初始化动态状态，调用 `thread_manager_.init(config_)` | stderr，3 |
| 5 | 初始化 Logger | stderr，4 |
| 6 | 创建非阻塞的 `signalfd` 和 `eventfd`，检查已挂起的退出信号 | 4 |
| 7 | 初始化 Tracer，调用 `parameter_manager_.init(config_)` 解析默认和活动参数文件路径，再初始化 Monitor | 4，回滚已初始化组件 |
| 8 | 组合部署逐个调用 `Node::Create`；独立运行直接使用传入的 Node。登记全部实例的 `NodeInfo`，再逐个调用 `parameter_manager_.mount(node)` | 2，进入步骤 13 |
| 9 | 逐个调用 Node 的 `init(Runtime&)`，完成参数声明和 Module 子包挂载 | 1，进入步骤 13 |
| 10 | 调用一次 [ParameterManager](parameter-manager.md#2-加载与关闭) 的 `load()`，按[参数文件规则](parameter-manager.md#21-参数文件)初始化并加载活动参数，并写入启动快照 | 4，进入步骤 13 |
| 11 | 逐个 `start()`，全部成功后对未创建的配置线程记 WARN | 5，进入步骤 13 |
| 12 | 主线程执行事件循环，等待退出请求并定期刷新线程表 | 运行期错误返回 5，进入步骤 13 |
| 13 | 按阶段记录执行 stop、join，结束参数管理，再执行 fini 并销毁托管 Node | — |
| 14 | 关闭 Monitor，确认所有 `TRACE()` 调用已结束且不会再发起采集，再关闭 Tracer | — |
| 15 | 停止向 `eventfd` 写入并关闭该描述符 | — |
| 16 | 关闭 Logger（刷盘） | — |
| 17 | 调用 `thread_manager_.fini()` 清理线程管理资源，再调用 `session_manager_.fini()` 释放进程锁，读完挂起的退出信号，关闭 `signalfd` 并恢复主线程原有信号掩码 | — |

### 主线程事件循环

两个入口均由调用 `run` 的主线程驱动。Runtime Core 不额外创建线程，业务 Node 和基础库自行管理各自的工作线程。

- 主线程在创建其他线程前屏蔽退出信号，后续线程继承掩码。自带入口若已有其他线程，须确保它们也屏蔽这些信号。步骤 6 之前的退出信号在屏蔽后保持挂起，之后启动期间通过非阻塞读取 `signalfd` 检查信号。
- 步骤 12 用 `poll()` 等待 `signalfd` 和 `eventfd`。前者接收 `SIGINT`、`SIGTERM`、`SIGHUP`，后者由任意线程调用 `requestShutdown()` 时唤醒。进入等待前先检查已记录的请求，收到退出请求后立即离开循环，停止刷新。
- 按单调时钟计算距下次扫描的剩余时间，作为 `poll()` 超时。每秒调用一次 `thread_manager_.refresh()`。等待被 `EINTR` 中断时重新计算剩余时间。

## 3. 关闭顺序

步骤 13 由 Runtime 统一驱动。各轮按创建顺序的逆序遍历，**全部 stop 完成后才开始任何 join**。

1. 禁止新建业务线程。ext 停止接收参数管理请求并等待在途调用结束。Context 停止接受新监听和新回调，等待在途回调结束。
2. 对进入过 `start()` 的 Node 置 `kStopping`，调用其 `stop()`，由 Node 通知工作线程退出并唤醒等待者。
3. 对同一批 Node 调用 `join()`，由各 Node 回收自己持有的线程，完成后置 `kJoined`。
4. 调用 `parameter_manager_.fini()`，当前实现为空，不卸载参数包。两个入口此后均不再访问 Root，进程退出前不再启动 Runtime。
5. 对全部初始化成功的 Node 调用 `fini()`。正常结束置 `kStopped`，失败保留错误记录。组合部署最后逆序析构自建实例，独立运行仅解除对外部实例的借用。

## 4. 失败回滚

初始化失败的组件负责释放自身已申请的资源，Runtime 逆序关闭此前已完成初始化的组件。

- **环境初始化失败**。步骤 2–7 失败时，跳过 Node 生命周期，按步骤 14–17 清理已获取的资源。若 ParameterManager 已初始化，回滚时调用一次 `fini()`。若 `signalfd` 尚未创建或创建失败，跳过信号读取和描述符关闭，清理后恢复原信号掩码。
- **提前关闭**。初始化期间收到关闭请求时，当前调用返回后停止启动，按阶段记录执行清理。
- **Node 运行失败**。步骤 8–12 失败时，按步骤 13 回滚，再执行步骤 14–17。无论正常退出还是可恢复的失败，两个入口均在返回前关闭事件描述符并释放已获取的锁。

**失败回滚（建议）**。用阶段进入记录决定清理范围，不能只看当前枚举值。每个适用的清理阶段最多调用一次。

| 中断点 | 处理 |
| --- | --- |
| 构造或参数包挂载失败 | 跳过全部 Node 生命周期接口。按步骤 13 结束参数管理后逆序销毁托管实例，保留已完成的挂载，退出码 2 |
| `init(Runtime&)` 返回 false 或抛异常 | 标记 `kInitFailed`，失败实例自行回滚部分资源，已成功实例仅调用 `fini()` |
| `parameter_manager_.load()` 失败 | 跳过所有 Node 的 `start()`，逆序执行 `fini()` 并清理组件，退出码 4 |
| `start()` 返回 false 或抛异常 | 包括 `createThread()` 抛出的异常。记录错误，以退出码 `5` 进入步骤 13。失败实例与已启动实例一同执行 stop、join，回收已成功创建的线程。全部初始化成功的实例执行 fini |
| 回调或线程函数抛异常 | 在调用边界捕获，记录实例及阶段，请求关闭（退出码 5） |
| 清理阶段返回 false 或抛异常 | 记录错误并继续其他实例的清理。无法确认线程已退出时禁止释放其依赖对象，按致命故障退出 |

Runtime 不为生命周期调用设置超时。主线程执行这些调用期间不会处理退出信号。若调用卡死，重复发送退出信号也无法强制退出，必要时由外部发送 `SIGKILL`。

## 5. 关闭请求与退出码

Node 可调用 `requestShutdown()` 请求正常退出，默认退出码为 0，原因字符串为空。该调用立即返回，与退出信号遵循相同的[关闭顺序](#3-关闭顺序)。

- `signalfd` 创建成功后，主线程通过它读取退出信号并请求正常关闭。业务线程和异常处理路径通过 `requestShutdown()` 提交关闭请求。
- 恢复原信号掩码时，仍挂起的退出信号按原有信号处理方式处置。若信号导致进程终止，`run()` 不保证返回下表中的退出码。
- 首个请求保存退出码和原因，后续请求不覆盖。请求状态与 `eventfd` 的写入和关闭同步，避免写入已关闭的描述符。
- `SIGSEGV`/`SIGABRT`/`SIGFPE`/`SIGILL`/`SIGBUS` 由 Log 外部库的崩溃处理器负责（刷盘后终止），Runtime 不注册这些信号。

| 退出码 | 含义 |
| --- | --- |
| 0 | 正常关闭（信号、`requestShutdown()` 或显式传入退出码 0） |
| 1 | Node `init(Runtime&)` 失败 |
| 2 | CLI / 配置 / 业务库加载 / 注册错误 |
| 3 | Session 或进程锁错误 |
| 4 | 事件描述符创建、基础库组件初始化或参数加载失败 |
| 5 | 启动失败或运行期致命错误（未捕获异常、动态状态类型名冲突） |
| ≥ 10 | `requestShutdown(code, reason)` 传入的业务自定义码 |

> `requestShutdown(code, reason)`：`code` 为 0 表示正常关闭；业务错误码必须 ≥ 10，传入 1–9 时按 5 处理。

## 6. 异常退出与恢复

- 进程异常退出后，内核释放进程锁。再次启动无需删除锁文件。
- Framework 不做跨进程清理；共享内存等外部资源由持有它的 Node 在 `init(Runtime&)` 中自行处理残留。
