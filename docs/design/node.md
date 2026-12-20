# NodeBase 与 Node

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与接口

Runtime 通过 `NodeBase` 管理所有节点。普通业务直接继承 `NodeBase`，需要模块树和执行器的业务继续继承 `Node`。

```cpp
namespace dflow {
class NodeBase : public Component, public EnableFactory<NodeBase> {
 public:
  using EnableFactory<NodeBase>::Create;
  using EnableFactory<NodeBase>::Creator;
  using EnableFactory<NodeBase>::HasCreator;
  using EnableFactory<NodeBase>::Register;
  using EnableFactory<NodeBase>::RegisteredTypes;
  using EnableFactory<NodeBase>::SimpleCreator;
  using EnableFactory<NodeBase>::TryRegister;

  static void Register(const std::string& type, const Creator& creator);
  NodeBase(const std::string& name, const Config& cfg);
  ~NodeBase() override;
  const std::string& name() const noexcept;
  NodeState state() const noexcept;
  param2::ParamPack& params();
  virtual bool init(Runtime& runtime);
  virtual bool start();
  virtual bool stop();
  virtual bool join();
  virtual bool fini();

 protected:
  Runtime* runtime_ = nullptr;  // 非拥有，由 NodeBase::init 赋值

 private:
  friend class Runtime;
  param2::ParamPack params_;
  std::atomic<NodeState> state_{NodeState::kCreated};
  bool initNode(Runtime& runtime);
  bool startNode();
  void stopNode();
  bool joinNode();
  void finiNode();
};

struct Node : NodeBase {
  Node(const std::string& name, const Config& cfg);
  bool init(Runtime& runtime) override;
  virtual bool init();
  bool start() override;
  bool stop() override;
  bool join() override;
  bool fini() override;

 protected:
  bool running_ = false;
  std::unique_ptr<Module> module_;
  std::unique_ptr<Executor> m_executor_;
  std::unique_ptr<std::thread> worker_;
};
}  // namespace dflow

#define REGISTER_NODE(Type)  // 见第 3 节
```

`name()` 返回构造时保存的实例名，`params()` 返回 NodeBase 持有的参数包。两者在构造完成后即可访问。Runtime 在 `init(Runtime&)` 前将 `NodeBase&` 传给 [ParameterManager](parameter-manager.md#2-加载与关闭)，按实例名挂载参数包。业务代码只操作本实例的 `params()`，自行组织 Module 子包。Node 和 Module 须保证参数包及 Hook 在参数访问结束前有效。销毁时无需解除挂载。

五个生命周期接口均为非纯虚函数。派生类按需重写，并满足 [生命周期与状态机](#2-生命周期与状态机) 的阶段要求。

| 接口 | NodeBase 默认行为 |
| --- | --- |
| `init(Runtime&)` | 将传入的 Runtime 地址保存到 `runtime_`，返回 `true` |
| `start()`、`stop()`、`join()`、`fini()` | 不执行额外操作，返回 `true` |

**Runtime 驱动**。Runtime 通过基类引用调用一次 `init(Runtime&)`。重写该接口须先调用直接基类实现。`Node::init(Runtime&)` 先调用 `NodeBase::init(runtime)`，成功后调用虚函数 `init()` 并原样返回结果。旧派生类保留 `init() override` 和原有的 `Node::init()` 调用，无需再实现带参重载。Runtime 不再单独调用无参版本。失败处理见 [Runtime · 失败回滚](runtime.md#4-失败回滚)。

**旧应用自行驱动**。调用者仍按原顺序构造 `Node(name, cfg)`、调用无参 `init()` 并管理后续生命周期。`runtime_` 保持为空，不创建 Session，不挂载新版参数包。已初始化的实例不能再交给 `run(std::move(node))`。

## 2. 生命周期与状态机

```cpp
namespace dflow {
enum class NodeState { kCreated, kInitializing, kInitialized, kStarting, kRunning,
                       kStopping, kJoined, kStopped, kInitFailed, kError };
}  // namespace dflow
```

Runtime 按阶段调用 NodeBase 的私有入口。NodeBase 在调用业务虚函数前标记当前阶段，返回后按结果更新 `state_`。五个生命周期接口以返回值报告结果，节点自行处理内部异常，不得让异常逸出。派生类无需维护状态。首版不记录状态变化时间。

持有有效节点引用的调用方可跨线程调用 `state() const noexcept` 查询当前状态。状态读写使用 `std::memory_order_relaxed`，仅供观测，不保证其他业务数据同步。直接调用业务虚函数不更新状态。

下表适用于 Runtime 驱动的实例。旧节点迁移前须单独验证[托管要求](../runtime-framework-design.md#43-旧节点兼容与托管要求)，尤其是 `start()` 失败时执行器或线程尚未创建的情况。正常路径为 `Created → Initializing → Initialized → Starting → Running → Stopping → Joined → Stopped`。Runtime 在管理线程串行调用各阶段，业务执行由 Node 自行驱动。

| 调用 | 成功返回时的保证 |
| --- | --- |
| `init(Runtime&)` | 完成参数声明和所需的 Module 子包挂载，此时使用默认值，尚未启动业务线程 |
| `start()` | 使用加载后的生效参数启动业务，非阻塞返回。将每个返回的 `std::thread` 存入成员，创建失败时捕获异常、记录原因并返回 `false` |
| `stop()` | 已发出停止请求并唤醒等待者，不等待其他 Node 或线程退出 |
| `join()` | Node 已回收所有成功创建的工作线程，包括部分启动失败时已持有的线程，后续不再执行业务回调 |
| `fini()` | 释放初始化资源 |

## 3. 注册与实例化

[Runtime](runtime.md#2-启动与运行流程) 在 Session 和日志就绪后执行 `loadLibraries()`，完成加载与注册冲突检查。组件就绪后先登记外部实例，再由 `createNodes()` 构造配置中的节点。外部实例无需工厂注册。

`REGISTER_NODE` 和 `REGISTER_MODULE` 分别注册到 `EnableFactory<NodeBase>` 和 `EnableFactory<Module>`。两者仍继承 `Component`，通过 `using` 选定本类工厂的接口与类型别名。普通组件继续使用 `EnableFactory<Component>`。Runtime 调用 `NodeBase::Create` 创建节点，根模块和子模块均使用 Module 工厂。

1. `RuntimeConfig::load` 读取并校验配置，补全默认值和解析路径。省略进程名时，文件配置取文件名去掉扩展名。内存配置在传入外部实例时取可执行文件名，否则必须指定进程名。
2. 按顺序调用 `dlopen` 加载业务库。库加载时由 `REGISTER_NODE(Type)` 和 `REGISTER_MODULE(Type)` 静态注册，注册名为宏参数原文（含命名空间）。静态初始化仅登记类型，不创建业务实例或启动线程。
3. 汇总编译期链接和动态加载的注册结果。按 [调整注册与创建逻辑](../runtime-framework-design.md#42-调整注册与创建逻辑) 检查同类别重名。仅 `--check` 调用 `NodeBase::HasCreator()` 逐个检查配置中的类型。正常启动直接调用 `NodeBase::Create()`，未知类型按构造失败处理。库与类型无需一一对应。
4. 库文件、依赖或符号解析失败时，报告配置项路径、库路径和加载器错误。注册及实例校验失败时报告相关类型或实例。退出码为 2。正常启动时加载及创建错误写入 Session 日志。CLI 检查和列表命令的错误写入 stderr，不创建 Session。

**库的生命周期**。建议使用 `RTLD_NOW | RTLD_LOCAL`，由各业务库显式链接自身依赖。已加载的库保留到进程退出，避免注册表中的创建函数、回调或析构函数失效。当前不支持运行中热加载或卸载。

部署文件的 `nodes.<实例名>.config` 是可选的业务 JSON 文件路径。Runtime 在 `createNodes()` 中按实例名字典序读取并解析配置，调用 `NodeBase::Create(name, type, config)`。省略路径时传入 JSON `null`。读取、解析或构造失败时回滚并返回 2。`--check` 不读取业务文件。

注册宏统一将实例名和解析后的 `Config` 传给构造函数。普通节点自行校验业务字段。数据流 `Node` 从 `top.type` 和 `top.config` 创建根 Module。

配置创建的节点在 `NodeInfo.config_path` 中保留解析后的文件路径。外部实例由调用者传入已解析的配置并构造，Runtime 不推断其类型或配置路径。
