# Node

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与接口

Node 是部署和生命周期管理的基本单元，负责业务资源及主动创建的线程。

```cpp
namespace dflow {
class Node {  // 仅展示 Runtime 相关接口，省略基类
 public:
  Node(const std::string& name, const Config& cfg);
  virtual ~Node();
  const std::string& name() const noexcept;
  param::ParamPack& params();
  virtual bool init(Runtime& runtime);
  virtual bool start();
  virtual bool stop();
  virtual bool join();
  virtual bool fini();

 protected:
  Runtime* runtime_ = nullptr;  // 非拥有，由 Node::init 赋值

 private:
  param::ParamPack params_;
};
}  // namespace dflow

#define REGISTER_NODE(Type)  // 见第 3 节
```

`name()` 返回构造时保存的实例名，`params()` 返回 Node 持有的参数包。两者在构造完成后即可访问。Runtime 在 `init()` 前将 Node 引用传给 [ParameterManager](parameter-manager.md#2-加载与关闭)，按实例名挂载参数包。业务代码只操作本实例的 `params()`，自行组织 Module 子包。Node 和 Module 须保证参数包及 Hook 在参数访问结束前有效。销毁时无需解除挂载。

五个生命周期接口均为非纯虚函数。派生类按需重写，并满足 [生命周期与状态机](#2-生命周期与状态机) 的阶段要求。

| 接口 | Node 默认行为 |
| --- | --- |
| `init(Runtime&)` | 将传入的 Runtime 地址保存到 `runtime_`，返回 `true` |
| `start()`、`stop()`、`join()`、`fini()` | 不执行额外操作，返回 `true` |

**初始化约定**。托管和独立运行均由调用方提供 Runtime，每个实例只调用一次 `init(Runtime&)`。重写时，派生类须先调用直接基类的 `init(runtime)`，成功后再执行业务初始化，失败则返回 `false`。构造期间不可访问 Runtime。调用方保证 Runtime 的生命周期覆盖 Node。失败回滚见 [Runtime · 失败回滚与超时](runtime.md#4-失败回滚与超时)。

Node 访问 Runtime、创建线程及读写状态的辅助接口暂不规定。

## 2. 生命周期与状态机

```cpp
namespace dflow {
enum class NodeState { kCreated, kInitializing, kInitialized, kStarting, kRunning,
                       kStopping, kJoined, kStopped, kInitFailed, kError };
}  // namespace dflow
```

正常路径为 `Created → Initializing → Initialized → Starting → Running → Stopping → Joined → Stopped`。两种模式下，Runtime 在管理线程串行调用各阶段，业务执行由 Node 自行驱动。

| 调用 | 成功返回时的保证 |
| --- | --- |
| `init(Runtime&)` | 完成参数声明和所需的 Module 子包挂载，此时使用默认值，尚未启动业务线程 |
| `start()` | 使用加载后的生效参数启动业务，非阻塞返回。将每个返回的 `std::thread` 存入成员，创建异常向上传递 |
| `stop()` | 已发出停止请求并唤醒等待者，不等待其他 Node 或线程退出 |
| `join()` | Node 已回收所有成功创建的工作线程，包括部分启动失败时已持有的线程，后续不再执行业务回调 |
| `fini()` | 释放初始化资源 |

## 3. 注册与实例化

组合部署在 [Runtime · 启动与运行流程](runtime.md#2-启动与运行流程) 的步骤 2 完成加载和校验，早于 Session 创建。独立运行的 `run(Node&)` 直接使用传入的实例，跳过业务库加载。

1. 校验 `libraries` 的结构和路径。由 CLI 解析相对路径；自带入口传入 Config 时，调用者按同一规则补全进程名并解析路径。纯内存配置没有文件名时，由调用者提供进程名。
2. 按顺序调用 `dlopen` 加载业务库。库加载时由 `REGISTER_NODE(Type)` 和 `REGISTER_MODULE(Type)` 静态注册，注册名为宏参数原文（含命名空间）。静态初始化仅登记类型，不创建业务实例或启动线程。
3. 汇总编译期链接和动态加载的注册结果。按 [调整注册与创建逻辑](../runtime-framework-design.md#42-调整注册与创建逻辑) 检查同类别重名，再检查各部署类型是否为已注册 Node、实例名是否唯一。库与类型无需一一对应。
4. 库文件、依赖或符号解析失败时，报告配置项路径、库路径和加载器错误。注册及实例校验失败时报告相关类型或实例。上述失败均停止启动，退出码为 2，不忽略失败库继续执行。

**库的生命周期**。建议使用 `RTLD_NOW | RTLD_LOCAL`，由各业务库显式链接自身依赖。已加载的库保留到进程退出，避免注册表中的创建函数、回调或析构函数失效。当前不支持运行中热加载或卸载。

- 部署文件解析为 `dflow::Config`。Runtime 按实例名字典序调用 `Node::Create(name, type, cfg)`。取对象键作为 `name`，用 `Config` 字符串传递解析后的配置文件路径，省略 `config` 时传入 JSON `null`。
- 构造函数仅保存实例名和配置路径。Node 在 `init(Runtime&)` 中读取、解析和校验业务配置。缺少必需配置或读取、解析、校验失败时返回 `false`。
- 实例名、类型和配置路径统一记录在 [NodeInfo](context.md#2-静态信息与状态归属) 中。
