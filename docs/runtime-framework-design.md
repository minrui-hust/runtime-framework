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
| `<file>` | 部署 JSON 文件路径，作为唯一位置参数。启动、`--check` 和 `--list-nodes` 均必填。运行模式、日志等级和运行目录在 JSON 中配置（[CFG（JSON 配置）](#13-cfgjson-配置)）。 |
| `--check` | 校验框架配置，加载业务库，检查注册冲突、实例类型和名称。不会执行 Node 或组件初始化阶段的校验。 |
| `--list-nodes` | 先校验配置结构并加载指定的业务库，再按名称排序列出全部已注册的 Node 类型（含编译期链接的类型），每行一个。 |
| `--help`、`--version` | 单独使用，打印用法或构建版本后退出，不加载业务库。 |

`--check` 和 `--list-nodes` 互斥，均不创建 Node、Session 或运行线程。加载共享库会执行静态初始化代码，请仅使用可信配置和业务库。

查询或校验成功返回 0。参数错误、配置校验失败、库加载或注册失败时向 stderr 报告原因并返回 2。运行期退出码见 [Runtime · 关闭请求与退出码](design/runtime.md#5-关闭请求与退出码)。

### 1.3 CFG（JSON 配置）

#### 1.3.1 JSON Schema

一份部署 JSON 对应一个进程。[dflow.schema.json](../dflow.schema.json)（JSON Schema Draft 2020-12）定义字段、类型、必填项、取值范围和字段之间的约束。每个字段的 `description` 说明用途，已确定的固定默认值用 `default` 标注。

可选字段 `"$schema": "./dflow.schema.json"` 供编辑器关联同目录下的 Schema，提供字段提示和格式检查。

`nodes` 以实例名为键。读取部署 JSON 时须拒绝重复的实例名，避免解析器静默覆盖。

`libraries` 中的共享库路径和 `nodes.<实例名>.config` 均可使用绝对路径或相对路径。相对路径以部署 JSON 所在目录为基准。每个 Node 自行决定配置文件格式、读取和校验方式，以及是否允许省略 `config`。

线程配置统一放在 `thread` 下。`framework` 配置框架线程，`nodes` 配置业务线程，`external` 配置外部线程规则。Schema 校验结构和名称格式，启动和 `--check` 还须校验 `thread.nodes` 的每个键均存在于顶层 `nodes`，遇到未知实例时报出配置路径并返回 2。

`parameter.active_param_file` 指定加载和保存的活动文件。仅在活动文件不存在时，才从只读的 `parameter.default_param_file` 复制初始化。配置后者须同时指定前者，详见[参数文件](design/parameter-manager.md#21-参数文件)。

下例中的 `{}` 表示占位，实际部署时可省略这些可选字段。[组件设计](#3-组件设计索引)中的线程调度属性、日志和监控配置项均为设计草案，字段和默认值待对应组件评审后再纳入 Schema。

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
      "config": "./config/perception.yaml"
    },
    "control": {
      "type": "ControlNode",
      "config": "./config/control.json"
    }
  },
  "session": {
    "directory": "./runtime",
    "max_sessions": 10
  },
  "thread": {
    "framework": {},
    "nodes": {
      "control": {
        "worker": {
          "policy": "SCHED_FIFO",
          "priority": 90,
          "cpus": [
            4
          ]
        }
      }
    },
    "external": []
  },
  "parameter": {
    "default_param_file": "./config/params.json",
    "active_param_file": "/data/params.json"
  },
  "log": {},
  "trace": {
    "enable": true,
    "items": {
      "vehicle/speed": { "interval_ms": 100 }
    },
    "queue_capacity": 1024,
    "sink_queue_capacity": 128,
    "batch_size": 16,
    "batch_timeout_ms": 10,
    "max_file_size_mib": 512
  },
  "monitor": {}
}
```

## 2. 总体架构

### 2.1 核心组件及职责

dflow 在 `dflow` 命名空间提供进程级运行管理。Runtime 通过统一的 Node 接口编排生命周期，具体执行方式由 Node 决定。现有代码的改造范围见 [现有 dflow 的改造清单](#4-现有-dflow-的改造清单)。

| 对象 | 职责 | 可见性 |
| --- | --- | --- |
| `Node` | 业务实现基类 | 公开 |
| `Runtime` | 持有各组件和 Node，编排生命周期，更新 Node 状态并协调退出 | 服务接口公开，编排内部使用 |
| `Context` | 集中保存进程信息（含 Session）、Node 信息及共享动态状态，同步调用指定键的监听器 | 通过 Runtime 访问 |
| `ThreadManager` | 线程创建、调度属性应用、外部线程扫描、快照查询 | 通过 Runtime 访问 |
| `SessionManager` | Session 创建、锁、快照、软链接、轮转 | 内部 |
| `Logger` | 配置外部日志库、输出目录和标签，退出时刷盘 | 内部 |
| `Tracer` | 按会话目录创建并添加 FileSink，初始化和关闭进程级 Trace 库 | 内部 |
| `ParameterManager` | 挂载 Node 参数包、加载参数文件、保存启动快照和活动文件 | 查询和修改直接使用 `param::Root`，显式保存调用 `runtime.param().save()` |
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
    Node *-- "1" ParamPack : 持有实例参数包
    ParamRoot --> "0..*" ParamPack : 按实例名引用
    Runtime --> "0..1" Node : 独立运行期间借用
    ThreadManager --> Context : 读取进程信息
    SessionManager --> Context : 写入会话信息
    Logger --> Context : 读取日志目录
    Tracer --> Context : 读取采集目录
    ParameterManager ..> Node : 按实例名挂载参数包
    ParameterManager --> Context : 读取快照目录
    ParameterManager ..> ParamRoot : 按需访问 param::Root 单例
    Monitor --> Context : 读取目录和动态状态
    Monitor ..> ThreadManager : 查询线程信息
```

**构造与初始化**。Runtime 在构造各组件时传入同一个 Context。组件保存非拥有引用，构造阶段只绑定引用。进程和会话信息在 [Runtime · 启动与运行流程](design/runtime.md#2-启动与运行流程) 步骤 3–4 填充完毕后，其他组件才读取这些信息。

- SessionManager 持有 `Context&`，用于填充 `ProcessInfo` 中的 Session ID 和目录。ThreadManager、Logger、Tracer、ParameterManager 和 Monitor 持有 `const Context&`。Runtime 为 Monitor 注册和注销录制状态监听器。
- Context 最先构造、最后析构。Runtime 在绑定后保持地址稳定，确保组件引用和 Node 对 Runtime 的引用始终有效。
- Monitor 通过 Runtime 提供的内部回调获取 Node 运行状态和线程快照（[Monitor](design/monitor.md)）。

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

## 3. 组件设计索引

| 组件 | 设计内容 |
| --- | --- |
| [Runtime](design/runtime.md) | [职责、接口与关键成员](design/runtime.md#1-职责接口与关键成员)、[启动与运行流程](design/runtime.md#2-启动与运行流程)、[关闭顺序](design/runtime.md#3-关闭顺序)、[失败回滚与超时](design/runtime.md#4-失败回滚与超时)、[关闭请求与退出码](design/runtime.md#5-关闭请求与退出码)、[异常退出与恢复](design/runtime.md#6-异常退出与恢复) |
| [Node](design/node.md) | [职责与接口](design/node.md#1-职责与接口)、[生命周期与状态机](design/node.md#2-生命周期与状态机)、[注册与实例化](design/node.md#3-注册与实例化) |
| [Context](design/context.md) | [职责、接口与关键成员](design/context.md#1-职责接口与关键成员)、[静态信息与状态归属](design/context.md#2-静态信息与状态归属)、[动态状态类型](design/context.md#3-动态状态类型)、[状态读写](design/context.md#4-状态读写)、[变化通知](design/context.md#5-变化通知) |
| [SessionManager](design/session-manager.md) | [职责与目录布局](design/session-manager.md#1-职责与目录布局)、[创建流程](design/session-manager.md#2-创建流程)、[轮转](design/session-manager.md#3-轮转)、[独立运行](design/session-manager.md#4-独立运行) |
| [ThreadManager](design/thread-manager.md) | [职责与数据结构](design/thread-manager.md#1-职责与数据结构)、[createThread](design/thread-manager.md#2-createthread)、[已有线程](design/thread-manager.md#3-已有线程) |
| [ParameterManager](design/parameter-manager.md) | [职责与接口](design/parameter-manager.md#1-职责与接口)、[加载与关闭](design/parameter-manager.md#2-加载与关闭)、[运行期管理](design/parameter-manager.md#3-运行期管理)、[集成验证](design/parameter-manager.md#4-集成验证) |
| [Logger](design/logger.md) | [职责与运行约定](design/logger.md#1-职责与运行约定)、[外部库验收要求](design/logger.md#2-外部库验收要求) |
| [Tracer](design/tracer.md) | [职责与运行约定](design/tracer.md#1-职责与运行约定)、[Node 接入](design/tracer.md#2-node-接入)、[集成验收](design/tracer.md#3-集成验收) |
| [Linux Param 库](design/linux-param.md) | [Linux 化改造](design/linux-param.md#1-linux-化改造)、[类与接口](design/linux-param.md#2-类与接口)、[校验与更新](design/linux-param.md#3-校验与更新)、[并发与生命周期](design/linux-param.md#4-并发与生命周期)、[缺陷修复与回归测试](design/linux-param.md#5-缺陷修复与回归测试) |
| [Linux Trace 库](design/linux-trace.md) | [对外接口](design/linux-trace.md#1-对外接口)、[启动配置](design/linux-trace.md#14-启动配置)、[总体设计](design/linux-trace.md#2-总体设计)、[详细设计](design/linux-trace.md#3-详细设计)、[工程文件组织](design/linux-trace.md#4-工程文件组织) |
| [Monitor](design/monitor.md) | [职责与运行约定](design/monitor.md#1-职责与运行约定)、[外部库验收要求](design/monitor.md#2-外部库验收要求) |

## 4. 现有 dflow 的改造清单

### 4.1 拆分 Node 与 FlowNode

| 改动位置 | 改造内容 |
| --- | --- |
| `node.h/.cpp` | 将原 Node 的根模块、执行器和工作线程实现迁到 FlowNode。通用 Node 通过 `name()` 和 `params()` 分别返回实例名与参数包的引用，保留 `(name, cfg)` 构造方式，实现 [Node · 职责与接口](design/node.md#1-职责与接口) 的运行服务入口和生命周期契约。普通 Node 无需 `top` 配置。 |
| `flow_node.h/.cpp` | 新增 `FlowNode : public Node`，重写全部五个生命周期接口，负责模块树和执行线程的启动、停止、等待及资源释放。在 `init(Runtime&)` 中读取自身的 JSON 配置文件，按文件中 `top` 的 `type/config` 创建根 Module 并配置、连接模块树。工作线程统一由 ThreadManager 创建。 |
| 现有业务派生类 | 将 Node 派生类的 `init() override` 迁移到 `init(Runtime&) override`，先调用直接基类的初始化接口，例如 FlowNode 调用 `Node::init(runtime)`，其派生类调用 `FlowNode::init(runtime)`。依赖原数据流能力的类（如 `Ros2NodeV2`）改继承 FlowNode，同步修改基类构造和工作线程的启动、等待逻辑。 |

默认 FlowNode 用一个工作线程驱动一个 Executor。派生类可自行安排多个执行器、共享驱动线程或联合驱动中间件。Module、Port、Executor 均不注入 Runtime。

### 4.2 调整注册与创建逻辑

- `component.h`、`node.h`、`module.h`：从 Component 移除 `EnableFactory<Component>`。Node 和 Module 分别继承 `EnableFactory<Node>` 和 `EnableFactory<Module>`。FlowNode 及其派生类共用 Node 注册表。
- 注册宏：新增 `REGISTER_NODE`，调整 `REGISTER_MODULE`，分别登记到对应基类的注册表，编译期检查派生关系。Node 和 Module 的注册表由 `libdflow.so` 分别提供唯一存储与共享访问入口。启动程序及各业务库不得各自维护一份模板静态表。
- `utils.h`：为工厂模板增加类型枚举和冲突查询。同类别重名保留首项、记录冲突，跨类别允许同名。启动时汇总两类冲突并按类别报告。部署类型校验和 CLI 列表只查询 Node 表。
- 创建调用点：将 `Component::Create` 按类别迁到 `Node::Create` 或 `Module::Create`。保留 `Module::Create<T>` 供 `spawnModule<T>` 使用。先确认类型转换成功再转移所有权，区分未知类型、类型不匹配和构造异常。创建失败不得向模块树插入空指针。

### 4.3 调整执行和停止行为

- **失败传播**。Module 各阶段将失败逐层返回给 FlowNode，部分启动失败也按 [Runtime · 失败回滚与超时](design/runtime.md#4-失败回滚与超时) 回滚。
- **执行线程**。将 `node_test.cpp` 中 SourceModule 的定时生产线程移到测试 Node。跨线程输入通过 `enqueue` 投递，直接执行回调的 `put` 只在对应执行器线程内使用。
- **空闲与退出**。默认工作循环在队列为空时等待输入，不能仅凭源 Module 的 `running_` 判断退出。同步访问停止标志，关闭队列时唤醒等待中的消费者和因队列满而阻塞的生产者。待驱动线程退出后再断开 Port、释放模块树，避免排队任务访问已销毁对象。

### 4.4 构建与迁移验证

保留现有 `dflow` 共享库目标，纳入新增源码和公开头文件，按 [工程组织与构建](#23-工程组织与构建) 增加启动目标。验证普通 Node 无需数据流配置即可启动，原有数据流示例迁移后仍能从源模块传递到下游。注册隔离、类型转换失败、空闲后恢复、满队列退出和部分启动失败的验收见[实施计划](runtime-framework-implementation-plan.md) WP3、WP13。

## 附录 A. 设计决策记录

本节记录 Spec 未规定、由本设计确定的事项。状态为“待确认”的决策在评审通过后改为“已确认”；变更任一决策须同步修改对应章节。

| 编号 | 决策 | 理由 | 未采用的备选 | 章节 | 状态 |
| --- | --- | --- | --- | --- | --- |
| D01 | 语言标准 C++17，构建 CMake ≥ 3.16，平台仅 Linux | 车载工具链普遍支持；线程/调度/`/proc` 依赖 Linux | C++20（工具链覆盖不足） | [技术基线](#c3-技术基线) | 待确认 |
| D02 | 部署配置、参数文件与快照统一使用 JSON | 复用 dflow::Config，避免跨格式转换 | 引入第二种配置格式 | [技术基线](#c3-技术基线)、[Node · 注册与实例化](design/node.md#3-注册与实例化)、[使用与部署](#1-使用与部署) | 已确认 |
| D03 | Runtime 直接持有 Logger、Tracer、ParameterManager、Monitor，业务使用外部库原生接口 | 集成细节由具体类负责 | 通用插件体系 | [ParameterManager](design/parameter-manager.md)、[Logger](design/logger.md)、[Tracer](design/tracer.md)、[Monitor](design/monitor.md) | 已确认 |
| D04 | `dflow` 直接依赖 Log 外部库；四项外部库均不依赖 `dflow` | Core 自身需要日志；保持全部基础库可独立使用 | Core 内置独立日志（重复实现） | [工程组织与构建](#23-工程组织与构建) | 待确认 |
| D05 | 默认按 libraries 在启动时动态加载业务库，支持编译期链接及混合部署 | 新增业务类型无需重编通用入口 | 仅编译期链接、运行中热替换 | [工程组织与构建](#23-工程组织与构建)、[CFG（JSON 配置）](#13-cfgjson-配置)、[Node · 注册与实例化](design/node.md#3-注册与实例化) | 已确认 |
| D06 | `start()` 为非阻塞，Node 使用受管线程执行业务循环 | Runtime 可顺序启动全部 Node 并统一监控 | `start()` 阻塞、Runtime 为每个 Node 开线程 | [Node · 生命周期与状态机](design/node.md#2-生命周期与状态机) | 待确认 |
| D07 | 启动按实例名字典序逐个 `init(Runtime&)` 再逐个 `start()`，关闭逆序；v1 不支持依赖声明 | 行为确定、易排查 | 依赖图拓扑排序 / 并行启动（列入 v2） | [Runtime · 启动与运行流程](design/runtime.md#2-启动与运行流程)、[Runtime · 关闭顺序](design/runtime.md#3-关闭顺序) | 待确认 |
| D08 | 进入 start 的实例参与 stop 和 join，初始化成功的实例参与 fini | 覆盖部分启动及未启动状态 | 只清理 Running 实例 | [Runtime · 失败回滚与超时](design/runtime.md#4-失败回滚与超时) | 待确认 |
| D09 | 生命周期调用超时由看门狗记 FATAL 后 `_exit(6)`，交给外部进程管理器重启 | 无法安全抢占卡死的 Node 调用 | 仅告警继续运行（可能永久挂起） | [Runtime · 失败回滚与超时](design/runtime.md#4-失败回滚与超时) | 待确认 |
| D10 | Framework 捕获 Node 代码抛出的异常：`init(Runtime&)` 中视为失败，其余触发致命关闭（退出码 5） | 防止异常逸出导致无日志崩溃 | 不捕获（`std::terminate`） | [Runtime · 失败回滚与超时](design/runtime.md#4-失败回滚与超时) | 待确认 |
| D11 | 关闭信号由专用线程 `sigwait` 处理，主线程在创建任何线程前屏蔽信号；崩溃信号交给 Log 外部库 | 避免异步信号处理函数中的不安全操作 | 传统 `signal` 处理函数 | [Runtime · 启动与运行流程](design/runtime.md#2-启动与运行流程)、[Runtime · 关闭请求与退出码](design/runtime.md#5-关闭请求与退出码) | 待确认 |
| D12 | 退出码表固定（0–6 Framework 保留，业务码 ≥ 10） | 供进程管理器区分故障类型 | 统一非 0 | [Runtime · 关闭请求与退出码](design/runtime.md#5-关闭请求与退出码) | 待确认 |
| D13 | Runtime ID 为每次启动生成的 UUIDv4；Session ID 等于目录名 | Runtime ID 不依赖时钟，未校时也全局唯一 | Runtime ID 与 Session ID 合一 | [Context · 静态信息与状态归属](design/context.md#2-静态信息与状态归属)、[SessionManager · 创建流程](design/session-manager.md#2-创建流程) | 待确认 |
| D14 | Session 目录名使用本地时间，同名追加 `_N`；扫描已有 `session.lock`，取最大有效序号加一，按序号轮转 | 解决同秒重启与未校时导致的乱序 | 按目录名或 mtime 排序 | [SessionManager · 创建流程](design/session-manager.md#2-创建流程)、[SessionManager · 轮转](design/session-manager.md#3-轮转) | 待确认 |
| D15 | 组合部署通过 `.process.lock` 限制同一会话根目录下的同名进程，冲突时退出码为 3。独立运行不受此限制 | 进程崩溃时内核自动释放锁，无残留误判 | PID 文件（PID 复用导致误判） | [SessionManager · 创建流程](design/session-manager.md#2-创建流程)、[SessionManager · 独立运行](design/session-manager.md#4-独立运行) | 已确认 |
| D16 | `max_sessions` 默认 10，计数包含当前 Session；只清理可加锁且轮转序号有效的历史 Session | 防止误删 `persistent` 及人工放置的数据 | 按时间/空间配额清理 | [SessionManager · 轮转](design/session-manager.md#3-轮转) | 待确认 |
| D17 | 独立运行在进入 run 后创建 Session，默认进程名取可执行文件名 | 两种模式复用环境初始化流程 | 构造时创建 | [SessionManager · 独立运行](design/session-manager.md#4-独立运行) | 待确认 |
| D18 | Node 借用 Runtime，Context 只承担进程信息、动态状态和通知 | Node 自带实例身份 | 为每个 Node 分配运行环境视图 | [总体架构](#2-总体架构)、[Context](design/context.md) | 已确认 |
| D19 | 按 `key` 区分变量，首次写入或监听绑定类型，未写入时读取返回 `T{}` | 同类型变量可独立使用 | 按类型标识变量 | [Context](design/context.md) | 待确认 |
| D20 | `listen<T>(key, callback)` 返回监听 ID，`unlisten(id)` 取消监听 | 只接收指定键的变化 | 向全部 Node 广播 | [Context](design/context.md) | 已确认 |
| D21 | 每次成功的 `set` 都触发监听回调 | 无需比较值是否相等 | 值相同不通知 | [Context](design/context.md) | 待确认 |
| D22 | 在 `set` 调用线程中释放锁后按注册顺序同步执行回调 | 简化执行流程 | 专用线程异步派发 | [Context](design/context.md) | 已确认 |
| D24 | 日志 Node 标签通过线程局部变量由 Framework 自动设置 | Node 零改动即可区分归属 | 每条日志手动带标签 | [Logger](design/logger.md) | 待确认 |
| D25 | Node 参数包按实例名挂载至进程退出。上层直接使用 Root，回调在修改线程同步执行，显式保存由 ParameterManager 负责 | 同类型多实例不冲突；语义确定 | 自动持久化；回调异步派发 | [ParameterManager](design/parameter-manager.md) | 已确认 |
| D26 | Monitor 通过线程元数据回调 + 自定义 `RuntimeCollector` 接入 Runtime 归因信息，录制状态联动由 `Monitor` 桥接 | 外部 Monitor 库零依赖 `dflow`，同时支持独立运行与进程内归因 | 外部监控库直接依赖 `dflow::Runtime` | [Monitor](design/monitor.md) | 待确认 |
| D27 | `createThread` 在新线程内先应用调度属性再执行业务函数，成功返回由 Node 持有的 `std::thread`，失败跳过业务函数并抛异常 | 满足“业务代码执行前生效、失败终止启动” | 创建后由外部线程设置（存在竞态窗口） | [ThreadManager · createThread](design/thread-manager.md#2-createthread) | 已确认 |
| D28 | ThreadManager 提供线程快照，Monitor 或上层 Node 按需检测异常 | 调度配置与告警策略分离 | ThreadManager 内置漂移检测和告警 | [ThreadManager · 线程快照](design/thread-manager.md#32-线程快照)、[Monitor](design/monitor.md) | 已确认 |
| D29 | 按部署 Schema 检查未知键，仅校验业务配置路径的类型和非空约束，保留组件占位字段；相对路径相对部署配置文件目录解析 | 尽早暴露拼写错误；路径与工作目录无关 | 忽略未知键；相对工作目录 | [CFG（JSON 配置）](#13-cfgjson-配置) | 待确认 |
| D30 | dflow 内采用 Component → Node → FlowNode | 通用 Node 无需数据流 | NodeBase → Node | [拆分 Node 与 FlowNode](#41-拆分-node-与-flownode) | 已确认 |
| D31 | `Node::init(Runtime&)` 默认保存 Runtime，重写时由派生类先调用直接基类 | 保留工厂构造签名，确保业务初始化前可访问运行环境 | 构造函数注入或单独绑定 | [Node · 职责与接口](design/node.md#1-职责与接口)、[Runtime · 启动与运行流程](design/runtime.md#2-启动与运行流程)、[独立运行](#112-独立运行)、[拆分 Node 与 FlowNode](#41-拆分-node-与-flownode) | 已确认 |
| D32 | 默认 FlowNode 单线程驱动一个 Executor，派生类自定执行模型 | 线程归 Node，Module 专注数据流 | Runtime 统一编排执行器 | [拆分 Node 与 FlowNode](#41-拆分-node-与-flownode)、[调整执行和停止行为](#43-调整执行和停止行为) | 已确认 |
| D33 | 单库 `libdflow.so`，启动目标 `dflow_main` 输出为 `dflow` | 沿用现有库名，简化业务链接和部署 | 按内部模块分别建库 | [工程组织与构建](#23-工程组织与构建)、[CLI](#12-cli) | 已确认 |
| D34 | Node 和 Module 分别继承 `EnableFactory<Node>` 和 `EnableFactory<Module>` | 复用工厂逻辑并隔离类型 | 共用注册表或另建专用工厂 | [调整注册与创建逻辑](#42-调整注册与创建逻辑) | 已确认 |
| D35 | Context 集中保存进程和会话信息，基础库组件通过 `ctx.getProcessInfo()` 读取路径 | SessionManager 统一负责目录操作，使用方只读路径 | 各组件直接查询 SessionManager | [类关系图](#22-类关系图)、[SessionManager · 创建流程](design/session-manager.md#2-创建流程)、[Context · 静态信息与状态归属](design/context.md#2-静态信息与状态归属)、[ParameterManager](design/parameter-manager.md)、[Logger](design/logger.md)、[Tracer](design/tracer.md)、[Monitor](design/monitor.md) | 已确认 |
| D36 | 构造仅保存配置和建立依赖，两个 run 重载管理环境及 Node 生命周期，析构兜底 | 统一运行流程，外部实例保留调用者所有权 | 公开多阶段接口或构造时启动服务 | [Runtime · 职责、接口与关键成员](design/runtime.md#1-职责接口与关键成员)、[Runtime · 启动与运行流程](design/runtime.md#2-启动与运行流程)、[独立运行](#112-独立运行) | 已确认 |
| D37 | Runtime 通过 `context()`、`thread()` 和 `param()` 暴露组件，Context 按实例名提供只读 Node 信息，Runtime 保留 requestShutdown() | 统一状态查询入口和有序退出流程 | 公开所有内部组件及退出轮询接口 | [Runtime · 职责、接口与关键成员](design/runtime.md#1-职责接口与关键成员)、[Context · 职责、接口与关键成员](design/context.md#1-职责接口与关键成员) | 已确认 |
| D38 | 一份部署文件对应一个进程，部署字段直接放在顶层，省略 name 时使用文件名去掉扩展名 | 简化常用配置 | 嵌套进程对象并强制填写进程名 | [组合部署](#111-组合部署)、[CFG（JSON 配置）](#13-cfgjson-配置) | 已确认 |
| D39 | 部署 JSON 以 dflow.schema.json 定义结构与字段说明，运行时补充环境校验 | 编辑器、启动入口和 --check 共用配置约束 | 在文档和代码中重复维护字段表 | [CFG（JSON 配置）](#13-cfgjson-配置) | 已确认 |

## 附录 B. 待讨论事项

### B.1 评审索引

[附录 A](#附录-a-设计决策记录)保留每条决策的状态。以下按评审主题列出尚待确认的事项。

- 技术基线、链接与配置（D01、D04、D29）

- 启动、关闭、异常处理与退出码（D06、D07、D08、D09、D10、D11、D12）

- Session 标识与轮转（D13、D14、D16、D17）

- 动态状态与通知（D19、D21）

- 日志标签及监控接入（D24、D26）


### B.2 范围外与后续事项

| 编号 | 事项 | 归属 |
| --- | --- | --- |
| T07 | ROS Context、Executor 等中间件共享资源管理 | ext |
| T11 | Monitor 基础库内部设计与实现（M01–M07 采集器、埋点热路径、GPU 扩展等） | 外部 Monitor 基础库专项设计 |
| T12 | 安全关键状态切换及故障隔离 | 范围外（业务协调与安全门禁） |
| T15 | Trace/Monitor/通信数据接入 Record 的录制后端与策略 | ext；Core 已提供 `record/` 目录、`recording` 布尔键约定 |
| — | Node 依赖声明与并行启动 | v2 |
| — | 对外控制/查询服务（LoggerNode、MonitorNode、ParameterNode、RecorderNode） | ext |

## 附录 C. 设计概述

### C.1 设计目标

dflow 在单个进程中运行一个或多个 Node。部署人员通过 JSON 选择实例、配置线程和运行目录。开发者通过同一套 Node 接口完成组合部署和单实例调试。Runtime 统一编排生命周期，业务自行选择通信方式和执行模型。

本文对应 [Spec v0.9.3](runtime-framework-spec.md)。文中的 S、M、A 编号沿用 Spec。开发任务和验收项见[实施计划](runtime-framework-implementation-plan.md)。

### C.2 设计原则

| 编号 | 原则 |
| --- | --- |
| DT01 | Node 是逻辑功能单元；Process 是部署与故障隔离单元。 |
| DT02 | 工厂注册 + 配置驱动实现组合部署。 |
| DT03 | Framework 提供机制，Node 实现策略与功能。 |
| DT04 | Core 通信无关；通信机制由 Node 或 ext 选择。 |
| DT05 | Node 管理业务线程并决定执行方式，Runtime 统一提供线程服务。 |
| DT06 | Runtime 提供服务入口，Node 保留自身身份与配置，Context 存储进程信息和动态状态。 |
| DT07 | 环境变化按键同步通知；安全关键切换不经过 Context（范围外）。 |
| DT08 | Node 声明线程，部署配置决定调度属性，OS 执行调度。 |
| DT09 | 开发模式默认可运行；严格模式强制显式配置。 |
| DT10 | 优先复用成熟库及 OS 能力。 |
| DT11 | Context 保存最新状态，每次回调接收对应写入的值。 |
| DT12 | Node 支持 Runtime 托管与独立运行，两者复用同一套 Context 与线程机制。 |
| DT13 | 监听方负责在释放相关资源前取消监听。 |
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
| 配置 | JSON，复用现有 `dflow::Config`（`nlohmann::json`），见 [CFG（JSON 配置）](#13-cfgjson-配置) |
| Log | 外部进程级日志库（基于 g3log），集成见 [Logger](design/logger.md) |
| Trace | 进程级 [Linux Trace 库](design/linux-trace.md)，集成见 [Tracer](design/tracer.md) |
| Parameter | [Linux Param 库](design/linux-param.md)，集成见 [ParameterManager](design/parameter-manager.md) |
| Monitor | 外部独立 Monitor 库，集成见 [Monitor](design/monitor.md) |
| 命名空间 | `dflow`（外部基础库各自保留原命名空间） |
