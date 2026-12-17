# Runtime Framework Specification

版本：Draft v0.9.3 | 日期：2026-12-13 | 关联文档：Runtime Framework Design

> [!NOTE]
> 本文档定义 Runtime Framework **做什么**：功能需求、对外接口及行为约束。实现机制、技术选型、设计原则及待设计事项见 Design 文档。
> 本版明确了 **Runtime Framework（Core + 本地基础库）** 与 **扩展层（ext）** 的边界：对外基础设施服务节点及具体通信中间件适配（含中间件录制）剥离至后续 `ext` 单独设计。

---

## 概述

### 目标

构建轻量化 C++ Runtime Framework，以单个进程为管理范围，实现 Node 组合部署、生命周期管理、统一运行环境、Session 管理和线程资源管理。自动驾驶核心功能可组合部署在一个进程，上层 App 按需独立部署。

### 范围

| 范围内 | 范围外 |
| --- | --- |
| 单进程内 Node 的组合部署与生命周期管理 | 多进程拉起、保活与进程间编排（由外部进程管理器负责） |
| 进程级运行环境、Session、动态状态及通知 | 跨进程业务协调（由相关 Node 实现） |
| 线程创建、调度属性配置及运行信息查询 | 通信机制选择与实现（由 Node 自主选择） |
| 通信无关的本地基础设施基础库（Log、Trace、Monitor、Parameter）及 Core 对基础设施/录制的通用支撑 | 通信中间件适配及对外基础设施服务节点（如 LoggerNode、MonitorNode、ParameterNode、RecorderNode、rosbag2 录制适配等，归入后续扩展层 `ext`） |
| Node 独立运行调试 | 逐条处理的事件传递（采用独立事件机制） |
| | 安全关键状态切换（由业务协调与安全门禁保障） |
| | 系统级性能采集（可由外部工具独立执行） |

### 术语

| 术语 | 定义 |
| --- | --- |
| Node | 基本运行单元，负责业务逻辑及资源管理。 |
| Process | 部署单元，运行一个或多个 Node。 |
| Runtime | 进程内的 Framework 管理者，只管理当前单个进程内的 Node 组合部署及生命周期。 |
| RuntimeContext | 进程内运行环境，为 Node 提供共享状态、Session 信息及线程服务。 |
| Session | 一次 Runtime 启动对应的运行会话及其目录。 |
| 责任 Node | 负责更新某项动态属性的 Node。 |
| 扩展层（ext） | 位于 Runtime Framework 之上的可选适配层，负责具体通信中间件集成及对外基础设施服务节点，独立于本 Spec 设计。 |
| 开发模式 / 严格模式 | 开发模式自动使用默认配置；严格模式要求显式部署配置。 |
| 组合部署 / 独立运行 | 由 Runtime 托管 Node / 用户直接构造并管理 Node。 |

---

## 需求总览

| 编号 | 模块 | 核心要求 |
| --- | --- | --- |
| S01 | Node Model | 定义统一 Node 基类及运行接口。 |
| S02 | Node Factory & Deployment | 通过工厂和配置实现单进程内 Node 实例化与组合部署。 |
| S03 | Lifecycle Management | 统一管理 Node 生命周期、运行状态查询及异常处理。 |
| S04 | Runtime Context | 提供进程内运行环境、Session 目录及轮转、动态状态读写及异步通知。 |
| S05 | Thread Management | 统一线程创建、调度属性配置及运行信息查询。 |
| S06 | Communication Middleware Agnostic | Runtime Core 与本地基础库均不绑定通信中间件，Node 自主选择通信实现。 |
| S07 | Infrastructure Capabilities | 提供通信无关的本地基础库（Log、Trace、Monitor、Parameter）及 Core 支撑能力。 |
| S08 | Standalone Development | 支持直接调用 Node 接口，使用默认 Context 独立运行。 |

---

## 功能需求

### S01 Node Model

- Node 是基本运行单元，负责业务逻辑及资源管理。
- Framework 通过统一的 Node 基类管理 Node 运行。
- Node 基类提供初始化、运行、停止接口，以及可选重载的 Context 变化回调。

```cpp
class Node {
public:
    virtual ~Node() = default;
    virtual bool Init(RuntimeContext& ctx) = 0;
    virtual void Run() = 0;
    virtual void Stop() = 0;
    virtual void OnContextChanged(const ContextChange& change) {}
};
```

以上为概念接口，生命周期细节待设计（Design T01）。

### S02 Node Factory & Deployment

- Node 类型通过 `REGISTER_NODE(Type)` 注册。同名 Node 类型重复注册时禁止静默覆盖；Runtime 启动前检查并明确报告冲突类型名，拒绝启动。
- Factory 根据配置创建 Node 实例，支持同类型多实例。
- Runtime 只管理当前单个进程，不负责拉起或管理其他进程。
- 每个进程对应一份独立的配置文件；Runtime 启动时读取配置并实例化当前进程内的 Node。通过调整各进程配置即可改变 Node 的部署与组合关系。
- `nodes` 以实例名为键。可选的 `config` 指向业务配置文件，相对路径以部署文件所在目录为基准。各 Node 自行决定文件格式、读取和校验方式及配置是否必需。

```json
{
  "name": "ad_core",
  "nodes": {
    "perception": {
      "type": "PerceptionNode",
      "config": "./config/perception.yaml"
    },
    "fusion": {
      "type": "FusionNode"
    },
    "planning": {
      "type": "PlanningNode"
    },
    "control": {
      "type": "ControlNode",
      "config": "./config/control.json"
    }
  }
}
```

### S03 Lifecycle Management

- Runtime 负责当前进程内 Node 的实例化、初始化、启动、停止、销毁、状态管理及异常处理。
- Node 负责业务资源的申请与释放。
- Context 的生命周期覆盖 Node 及其线程、回调的完整生命周期。
- Runtime 提供 Node 实例、类型、生命周期状态及状态变化时间的查询能力，供 Monitor 等基础设施使用。

### S04 Runtime Context

#### S04.1 通用要求

- RuntimeContext 不依赖 Runtime 托管，支持使用默认配置直接创建（供独立运行及单元测试使用），为 Node 提供运行环境、共享状态和线程管理能力。
- 共享状态的作用域为当前进程；每个进程独立维护 Context。
- 每个 Node 通过传入的 Context 访问进程公共状态及自身属性；静态属性初始化后只读。
- **可扩展性**：RuntimeContext 保持核心接口精简，仅提供通用的状态存取与扩展机制；具体动态状态类型及未来上层服务/共享资源按需增量扩展，不侵入核心接口。

| 属性类别 | 基础内容（第一版） | 扩展方式与约束 |
| --- | --- | --- |
| 进程公共静态属性 | `Runtime ID`、`Session ID`、`Process Name`、运行目录、`Build Version`（进程构建版本，用于溯源） | 统一归入只读进程信息结构体（或只读 key-value 元数据）按需增补字段；不为单个新字段膨胀 Context 接口，初始化后只读 |
| Node 实例静态属性 | `Node Name`、`Node Type`、初始化配置 | 业务自定义静态配置统一放在 JSON 对应 Node 的配置子树下，由 Node 在 `Init` 阶段自行解析，不侵入 Core 结构 |
| 进程公共动态属性 | 不在 Core 中硬编码具体业务状态（示例：工作模式、录制状态、调试状态） | 统一通过 `Get<T>()` / `Set<T>()` 按类型扩展，每种类型约定单一责任 Node；仅用于少量进程级共享运行状态，不替代常规通信消息或参数系统 |

#### S04.2 Session 管理

- 一次 Runtime 启动对应一个 Session，启动时创建唯一的 Session ID 和 Session 目录。
- Session 目录采用**日期时间命名**（如 `20261213_113000/`；同秒重启去重及未校时场景处理见 Design T13）。
- 各进程独立创建、管理和轮转自己的 Session 目录；同进程 Node 共享本次 Session 的目录。
- 启动时保存运行配置快照，并将 `current` 软链接指向当前 Session。
- 按部署配置中的 `session.max_sessions`（未配置时采用框架默认值）保留最近的会话，优先清理最旧的已结束会话；活动会话及 `persistent` 不清理。
- Node 与基础库通过 Context 获取实际 Session 路径及各子目录（子目录可按需创建，避免生成空目录）；独立运行时通过默认 Context 获得运行目录。

目录结构：

```text
runtime/
└── ad_core/
    ├── current -> 20261213_113000/
    ├── 20261213_091522/
    ├── 20261213_113000/
    │   ├── config/
    │   ├── log/
    │   ├── trace/
    │   ├── monitor/
    │   └── record/
    └── persistent/
```

#### S04.3 Dynamic Context

- **读写方式**：Node 在 `Init(ctx)` 阶段保存 Context 引用；读取状态调用 `ctx.Get<T>()`（返回线程安全的值或快照），责任 Node 修改状态调用 `ctx.Set<T>(new_state)`（每项动态属性约定单一责任 Node）。
- **异步通知语义**：
  - `Set` 更新状态并触发通知后**立即返回**，不在调用方线程中同步执行其他 Node 的回调，不阻塞写入方。
  - 状态变化由 Runtime 异步派发至各监听 Node 的 `OnContextChanged(change)`；接收方在回调中通过 `ctx.Get<T>()` 读取最新状态。
  - 短时间内的多次更新允许合并通知，Node 以最新状态为准；回调在 Context 锁之外执行。
- **生命周期边界保证**：
  - 仅向**已完成 `Init` 且尚未进入 `Stop`** 的 Node 派发通知；未初始化或已进入停止/销毁流程的 Node 不会收到回调（细化状态边界随 Design T01 确定）。
  - 停止时关闭通知入口，Node 销毁前保证所有在途回调执行完毕。
- **独立运行**：独立运行时支持主动读取，按需使用本地通知派发。

概念示例（写入与接收通知）：

```cpp
// 责任 Node：在业务/控制逻辑中更新动态状态
class ControlOrInfraNode : public Node {
    RuntimeContext* ctx_ = nullptr;
public:
    bool Init(RuntimeContext& ctx) override { ctx_ = &ctx; return true; }
    void StartRecording() {
        ctx_->Set<RecordingState>(RecordingState::kActive);  // 更新后立即返回，Runtime 异步通知其他 Node
    }
};

// 监听 Node：重载 OnContextChanged 响应变化
class PerceptionNode : public Node {
    RuntimeContext* ctx_ = nullptr;
public:
    bool Init(RuntimeContext& ctx) override { ctx_ = &ctx; return true; }
    void OnContextChanged(const ContextChange& change) override {
        if (change.Contains<RecordingState>()) {
            auto state = ctx_->Get<RecordingState>();  // 以最新状态为准
            // 按需调整内部 Trace / 调试行为
        }
    }
};
```

> 以上为概念用法，具体类型系统与通知机制待设计（Design T03、T05）。

### S05 Thread Management

#### S05.1 线程创建与属性配置

- 业务主动创建的线程统一使用 `ctx.CreateThread(name, func)`。
- Node 声明线程逻辑名称和执行内容；调度属性由系统集成人员通过部署配置指定，在业务代码执行前生效。
- 管理属性：线程名称、所属 Node、Linux TID、调度策略、实时优先级、Nice、CPU 亲和性及栈大小。

线程配置挂在部署配置的对应 Node 实例下（数值仅为示例）：

```json
{
  "name": "ad_core",
  "nodes": {
    "control": {
      "type": "ControlNode",
      "threads": {
        "worker": {
          "policy": "SCHED_FIFO",
          "priority": 90,
          "cpus": [
            4
          ]
        }
      },
      "config": "./config/control.json"
    }
  }
}
```

#### S05.2 配置优先级与运行模式

- **配置优先级**：部署配置 > Framework 默认配置（Node 仅在代码中声明逻辑名称与执行内容，不硬编码调度属性）。
- **Framework 默认配置**：`SCHED_OTHER`、继承默认 `nice` 与 CPU 资源约束、系统默认栈大小。
- **运行模式**：开发模式自动使用默认值；严格模式要求显式部署配置。
- **失败处理**：显式调度配置失败时报告错误，并终止对应线程启动。

#### S05.3 已有线程注册、配置与监控

- **注册方式**：支持两种方式将非 `CreateThread` 创建的线程（如第三方库、通信中间件线程池）纳入管理，并按实际归属标记（归属单个 Node 或进程级共享，如 `shared/ros2`）：
  - **线程内自注册**：在线程入口或初始化回调中主动登记当前线程，由 Framework 自动获取其 TID；
  - **规则匹配**：对黑盒第三方线程，在部署配置中按 OS 线程名模式（如 `dds.*`、`cuda-*`）自动发现并归类。
- **属性修改**：支持对已注册或规则匹配的外部线程应用调度策略、实时优先级、Nice 及 CPU 亲和性配置（受 OS 限制，不支持修改已创建线程的栈大小）。
- **线程快照查询**：维护全进程线程视图（归属、名称与 Linux TID 映射、生命周期、期望属性及 OS 实际调度属性），通过 `ctx.GetThreadInfo()` 提供快照，供 Monitor 及外部工具做线程归因。
- **异常发现**：对比登记表与进程实际线程状态，识别并报告两类异常：
  - **未注册线程**：绕过 Framework 私自创建的线程（如直接调用 `std::thread` 或未登记的第三方线程）；
  - **属性漂移**：线程在 OS 中的实际调度策略、优先级或 CPU 亲和性与期望配置不一致。

外部线程规则配置示例：

```json
{
  "name": "ad_core",
  "thread": {
    "external": [
      {
        "match": "dds.*",
        "owner": "shared/dds",
        "policy": "SCHED_OTHER",
        "cpus": [
          0,
          1
        ]
      }
    ]
  }
}
```

线程信息快照示意：

| TID | 归属 | 名称 | 来源 | 期望属性 | 实际属性（OS） | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 1021 | `control` | `worker` | 受管 | `FIFO/90, CPU 4` | `FIFO/90, CPU 4` | 正常 |
| 1025 | `shared/dds` | `dds.udp.0` | 规则匹配 | `OTHER/0, CPU 0-1` | `OTHER/0, CPU 0-1` | 正常 |
| 1030 | `perception` | `infer` | 受管 | `FIFO/60, CPU 2` | `OTHER/0, CPU 0-7` | 属性漂移 |
| 1048 | `unknown` | `Thread-4` | 未注册 | — | `OTHER/0, CPU 0-7` | 未注册 |

### S06 Communication Middleware Agnostic

- Runtime Core 仅依赖 Node 基类及其运行接口，不绑定任何通信中间件。
- Node 自主管理通信机制及相关资源。
- 本地基础设施基础库不依赖特定通信中间件；对外服务与中间件适配由上层扩展层（ext）实现。

### S07 Infrastructure Capabilities

#### S07.1 总体要求与边界

- 本 Framework 提供 **Log、Trace、Monitor、Parameter** 四项通信无关的本地基础设施能力，均以独立基础库形式交付，支持脱离 Runtime 独立使用。
- Runtime Core 为基础设施及后续扩展层（ext）提供统一支撑：Session 目录、Node 运行信息查询、线程注册信息查询、动态状态通道及基础库生命周期挂载时机。
- **统一时间基准**：Log、Trace、Monitor 输出的数据均采用可关联的统一时间戳基准（具体时钟与仿真时间机制见 Design T09、T15），确保跨模块排查及上层录制扩展离线分析时可对齐到同一时间轴。
- 对外控制/查询服务及具体中间件的录制实现（如 LoggerNode、MonitorNode、ParameterNode、RecorderNode 等）归入后续扩展层（ext），不属于本 Spec 范围。

#### S07.2 Log

| 功能 | 预期行为 |
| --- | --- |
| 进程内共享 | 当前进程内所有 Node 共用同一日志实例与输出通道，不按 Node 独立初始化或拆分日志文件；支持多线程并发写入 |
| 分级输出 | 支持 `DEBUG`、`INFO`、`WARN`、`ERROR`、`FATAL` 五级日志输出 |
| 日志格式与标签 | 每条日志自动包含统一时间戳、等级、TID，并支持附带模块/Node 标签，便于多 Node 同进程下的归属识别与过滤 |
| 等级控制 | 进程全局生效：<br>- **启动配置**：部署配置指定初始等级（默认回退框架值）<br>- **运行期控制**：本地接口查询及动态修改，立即生效 |
| 生命周期与刷盘 | 在所有 Node `Init` 前完成初始化，在所有 Node 停止并销毁后完成刷盘并关闭，确保启动与退出阶段日志不丢失 |
| Sink 输出与扩展 | - **默认 Sink**：本地文件 Sink，写入当前 Session 的 `log/` 目录（独立存储，不纳入 Record），负责单文件大小限制与文件级轮转<br>- **扩展 Sink**：支持通过配置或接口按需追加、替换或关闭 Sink（如终端输出或上层 `ext` 转发） |

#### S07.3 Trace

| 功能 | 预期行为 |
| --- | --- |
| 进程内共享 | 当前进程内所有 Node 共用同一套 Trace 采集后端与信号空间，不按 Node 独立维护采集实例；支持多线程并发写入 |
| 数据格式与时间戳 | 每条采集记录包含信号名、结构化数值及统一可关联的时间戳 |
| 信号查询 | 提供本地接口支持运行期查询当前进程已注册的信号列表及元信息 |
| 采集控制 | 支持通过启动配置或运行期本地接口按信号名/前缀动态启停与筛选采集（供进程内或后续 `ext` 调用） |
| Sink 输出与扩展 | - **默认 Sink**：通信无关的本地 Sink，默认写入当前 Session 的 `trace/` 目录<br>- **扩展 Sink**：上层 `ext` 可按需追加、替换或关闭 Sink |

#### S07.4 Record 对接支撑

具体录制后端（如 rosbag2/MCAP）与通信数据录制归入扩展层（ext）；本 Framework 仅预留以下跨模块协作支撑与约定：

- **存储目录支撑**：Runtime Core 在当前 Session 下提供 `record/` 子目录，供上层录制扩展统一落盘，使同一次运行的 `config/`、`log/`、`trace/`、`monitor/`、`record/` 归档在同一 Session 目录内。
- **状态联动协作**：不将录制状态硬编码进 Core；上层录制扩展与业务 Node / Monitor 通过 Dynamic Context 机制传递约定的录制状态（如 `RecordingState`），在录制启停时实现异步联动（例如录制期间按需开启详细 Trace 或 Monitor 事件采集）。

#### S07.5 Parameter

面向算法/业务可调参数（区别于只读的 Node 初始化配置与进程级 Dynamic Context）；本节定义顶层核心能力及与 Runtime 的集成约束，参数系统自身详细设计独立展开：

| 功能 | 预期行为 |
| --- | --- |
| 参数声明 | 按模块/Node 命名空间声明参数名、数据类型（如 `bool`、`int`、`double`、`string` 及数组）、默认值及校验规则 |
| 加载与优先级 | 支持纯本地加载，优先级：`persistent/` 持久化参数 > 启动参数文件 > 声明默认值；加载前强制执行类型与范围校验，非法配置明确报错 |
| 本地缓存读取 | 提供线程安全、低开销的读取接口，供算法主循环高频访问 |
| 参数查询 | 提供本地接口枚举参数列表、当前生效值及元信息（供 `session/config/` 快照留档、调试及后续 `ext` 使用） |
| 运行期修改 | 提供本地接口动态修改参数；修改前强制校验（失败则拒绝并保持原值），成功后触发变更通知回调（生效语义见 Design T10） |
| 持久化保存 | 支持将参数保存至 `persistent/` 目录，跨 Session 持久保留，供下次启动自动生效 |

#### S07.6 Monitor

本节定义 Monitor 的顶层核心能力、与 Runtime 的集成约束及采集域范围；面向系统工程师的性能与实时性分析细项（原 P01–P09）及具体采集实现方案归入 Monitor 专项设计（见 Design T11）。

| 功能 | 预期行为 |
| --- | --- |
| 分层采集模式 | 支持**常驻低开销统计**（默认开启聚合指标）与**按需详细事件采集**（排障时按需开启）；采集范围、权限及开销按目标平台确定 |
| Runtime 元数据接入 | 通过 `ctx.GetAllNodeInfo()`、`ctx.GetThreadInfo()` 获取 Node 状态及线程/TID 映射，实现采集数据的进程内归因 |
| 采集控制 | 支持通过启动配置及运行期本地接口动态启停或切换采集项（供进程内或后续 `ext` 调用） |
| Sink 输出与扩展 | 采集指标与事件携带统一可关联的时间戳，通过统一 Sink 接口输出：<br>- **默认 Sink**：通信无关的本地 Sink，默认写入当前 Session 的 `monitor/` 目录<br>- **扩展 Sink**：上层 `ext` 可按需追加、替换或关闭 Sink |

监控采集域：

| 编号 | 采集域 | 主要采集指标或数据 | 采集方式（侵入性） |
| --- | --- | --- | --- |
| M01 | Resource Monitor | CPU、内存、GPU、磁盘资源占用及 IO 吞吐量 | 后台自动采集（OS/硬件厂商接口，业务零侵入） |
| M02 | Interface Monitor | Ethernet、CAN、UART 等接口的带宽、丢包、错误计数及帧率/消息频率 | 网口/CAN 帧级统计后台自动采集；UART 及应用层消息频率需驱动/通信层配合 |
| M03 | Thread Monitor | 线程 CPU 占用、调度策略、优先级、CPU 亲和性及上下文切换 | 后台自动采集（Framework 线程表 + OS，业务零侵入） |
| M04 | Execution Monitor | 函数及任务耗时、CPU 时间、调用频率 | 应用层埋点（CPU 调用栈热点采样由外部工具配合） |
| M05 | Real-time Monitor | 周期、抖动、Deadline Miss | 应用层埋点 |
| M06 | Pipeline Monitor | 数据链路 DAG、各阶段及端到端耗时，基于数据关联 ID | 应用层及通信层埋点（需传递数据关联 ID） |
| M07 | Scheduling Monitor | 运行、就绪等待（调度延迟）、阻塞、抢占及 CPU 迁移 | 累计调度延迟可后台免特权采集；逐次抢占/阻塞/迁移依赖内核追踪权限或外部工具配合 |

### S08 Standalone Development

- 支持用户直接构造 Node 和默认 RuntimeContext，自行管理生命周期。
- 独立运行与组合部署复用相同的线程管理和运行环境机制。

```cpp
int main() {
    RuntimeContext ctx;
    PerceptionNode node;
    if (!node.Init(ctx)) return 1;
    node.Run();
    WaitForExit();
    node.Stop();
}
```

示例假设 Run 为非阻塞接口，WaitForExit 由用户实现；最终语义待定（Design T01）。

---

## 接口

### 用户角色

| 角色 | 使用方式 |
| --- | --- |
| Runtime Operator | CLI 与 JSON 配置：Node 组合、运行目录、会话保留数量及线程属性配置 |
| Node Developer | C++ API：实现、注册及独立运行 Node，访问 Context 和线程管理能力 |

### Runtime Operator：CLI 与配置

```json
{
  "session": {
    "directory": "/data/runtime",
    "max_sessions": 5
  },
  "name": "ad_core",
  "nodes": {
    "perception": {
      "type": "PerceptionNode",
      "config": "./config/perception.yaml"
    },
    "fusion": {
      "type": "FusionNode"
    },
    "control": {
      "type": "ControlNode",
      "threads": {
        "worker": {
          "policy": "SCHED_FIFO",
          "priority": 90,
          "cpus": [
            4
          ]
        }
      },
      "config": "./config/control.json"
    }
  }
}
```

```bash
dflow ad_core.json
```

### Node Developer：C++ API

| 编号 | API（概念接口） | 用途 |
| --- | --- | --- |
| A01 | `Node::Init(ctx)`, `Run()`, `Stop()` | 实现及控制 Node 生命周期 |
| A02 | `REGISTER_NODE(Type)` | 注册 Node 类型 |
| A03 | `Node::OnContextChanged(change)` | 响应动态 Context 变化 |
| A04 | `ctx.Get<T>()`, `ctx.Set<T>()` | 读取及更新进程公共动态状态 |
| A05 | `ctx.CreateThread(name, func)`, `ctx.RegisterCurrentThread(...)` | 创建受管理线程及自注册外部线程 |
| A06 | `ctx.GetProcessInfo()`, `ctx.GetNodeConfig()` | 获取只读进程静态信息结构体（含 Session 路径等）及当前 Node 静态配置 |
| A07 | `ctx.GetAllNodeInfo()`, `ctx.GetThreadInfo()` | 查询全进程 Node 运行状态及线程信息快照 |

### 公开接口边界

- **公开接口**：Node、RuntimeContext、注册宏、CLI、部署配置。
- **内部实现**：NodeFactory、LifecycleManager、ThreadManager 等。

CLI、配置和 API 均为概念定义，详细签名及行为在接口设计阶段确定（Design T14）。
