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
| 通信无关的本地基础设施基础库（Log、Trace、Parameter）、Monitor 接入点及 Core 对基础设施/录制的通用支撑 | 通信中间件适配及对外基础设施服务节点（如 LoggerNode、MonitorNode、ParameterNode、RecorderNode、rosbag2 录制适配等，归入后续扩展层 `ext`） |
| Node 独立运行调试 | 逐条处理的事件传递（采用独立事件机制） |
| | 安全关键状态切换（由业务协调与安全门禁保障） |
| | 系统级性能采集（可由外部工具独立执行） |

### 术语

| 术语 | 定义 |
| --- | --- |
| Node | 基本运行单元，负责业务逻辑及资源管理。 |
| Process | 部署单元，运行一个或多个 Node。 |
| Runtime | 进程内的 Framework 管理者，只管理当前单个进程内的 Node 组合部署及生命周期。 |
| Context | 由 Runtime 持有，保存进程信息、Session 信息和共享状态。 |
| Session | 一次 Runtime 启动对应的运行会话及其目录。 |
| 扩展层（ext） | 位于 Runtime Framework 之上的可选适配层，负责具体通信中间件集成及对外基础设施服务节点，独立于本 Spec 设计。 |
| 开发模式 / 严格模式 | 开发模式自动使用默认配置；严格模式要求显式部署配置。 |
| 组合部署 / 独立运行 | Runtime 按配置创建节点 / 调用者创建节点并将所有权移交 Runtime。 |

---

## 需求总览

| 编号 | 模块 | 核心要求 |
| --- | --- | --- |
| S01 | Node Model | 定义统一 Node 基类及运行接口。 |
| S02 | Node Factory & Deployment | 通过工厂和配置实现单进程内 Node 实例化与组合部署。 |
| S03 | Lifecycle Management | 统一驱动 Node 生命周期并处理失败。 |
| S04 | Runtime Context | 提供进程内运行环境、Session 目录及轮转、动态状态读写及按键同步监听。 |
| S05 | Thread Management | 统一线程创建、调度属性配置及运行信息查询。 |
| S06 | Communication Middleware Agnostic | Runtime Core 与本地基础库均不绑定通信中间件，Node 自主选择通信实现。 |
| S07 | Infrastructure Capabilities | 提供通信无关的本地基础库（Log、Trace、Parameter）、Monitor 接入点及 Core 支撑能力。 |
| S08 | Standalone Development | 通过 `Runtime::run(std::unique_ptr<NodeBase>)` 独立运行。 |

---

## 功能需求

### S01 Node Model

- 节点是基本运行单元。Runtime 的统一接口为 `dflow::NodeBase`，原有数据流节点 `dflow::Node` 继承它，保留原构造方式、无参 `init()` 和执行行为。
- Runtime 通过 `init(Runtime&)`、`start()`、`stop()`、`join()`、`fini()` 驱动 Node。重写 `init(Runtime&)` 时须先调用基类实现。`Node::init(Runtime&)` 注入 Runtime 后调用虚函数 `init()`，兼容旧派生类。
- Node 可通过 Context 监听指定键的状态变化。

### S02 Node Factory & Deployment

- Node 类型通过 `REGISTER_NODE(Type)` 注册。同名 Node 类型重复注册时禁止静默覆盖；Runtime 在创建配置节点前检查并明确报告冲突类型名，拒绝启动。
- Factory 根据配置创建 Node 实例，支持同类型多实例。
- Runtime 只管理当前单个进程，不负责拉起或管理其他进程。
- 每个进程对应一份独立的配置文件；Runtime 启动时读取配置并实例化当前进程内的 Node。通过调整各进程配置即可改变 Node 的部署与组合关系。
- `nodes` 以实例名为键。可选的 `config` 指向业务 JSON 文件，相对路径以部署文件所在目录为基准。Runtime 将解析后的 JSON 传给节点构造函数，省略时传 `null`。数据流节点要求配置包含 `top`。

```json
{
  "name": "ad_core",
  "nodes": {
    "perception": {
      "type": "PerceptionNode",
      "config": "./config/perception.json"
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

- Runtime 捕获按配置创建节点时的异常。五个生命周期接口由节点自行处理异常并通过返回值报告结果。Runtime 统一持有并逆序销毁传入的节点和按配置创建的节点。
- Node 负责业务资源的申请与释放。
- Context 的生命周期覆盖 Node 及其线程、回调的完整生命周期。
- NodeBase 自行记录当前生命周期状态，通过 `state() const noexcept` 提供跨线程只读查询。Context 提供实例名和类型等静态信息。

### S04 Runtime Context

#### S04.1 通用要求

- Runtime 持有进程级 Context。Node 通过 `runtime.context()` 访问只读进程信息和共享状态，通过 `runtime.thread()` 使用线程服务。

| 属性类别 | 基础内容（第一版） | 扩展方式与约束 |
| --- | --- | --- |
| 进程公共静态属性 | `Runtime ID`、`Session ID`、`Process Name`、运行目录、`Build Version`（进程构建版本，用于溯源） | 统一归入只读进程信息结构体（或只读 key-value 元数据）按需增补字段；不为单个新字段膨胀 Context 接口，初始化后只读 |
| Node 实例静态属性 | 实例名、类型、配置路径 | Node 自行校验业务配置 |
| 进程公共动态属性 | 不在 Core 中硬编码具体业务状态（示例：工作模式、录制状态、调试状态） | 用 `key` 标识变量，`T` 约束值类型；仅用于少量进程级共享运行状态，不替代常规通信消息或参数系统 |

#### S04.2 Session 管理

- `session.directory` 直接作为会话根目录，默认 `./runtime`，不追加进程名。组合部署和独立运行均在根目录持有 `.process.lock`，锁冲突时返回退出码 3。
- 每次启动创建一个 Session，同进程 Node 共享。目录名即 Session ID，采用本地时间 `YYYYMMDD_HHMMSS`，重名时依次追加 `_1`、`_2` 等后缀。
- 启动时保存生效配置快照，有部署文件时一并保存原件，并将 `current` 软链接指向当前 Session。
- `session.max_sessions` 默认 10，最小 1，包含当前 Session。始终保留当前 Session，仅清理符合命名规则的真实历史目录，按目录名字典序轮转。轮转失败时报告错误并终止启动，退出码为 3。详见[轮转规则](design/session-manager.md#3-轮转)。
- Node 与基础库通过 Context 获取实际 Session 路径及各子目录（子目录可按需创建，避免生成空目录），独立运行时同样适用。

目录结构：

```text
<session.directory>/
├── .process.lock
├── current -> 20261213_113000
├── 20261213_091522/
└── 20261213_113000/
    ├── config/                         # 启动时创建
    └── log/  trace/  monitor/  record/  # 按需创建
```

#### S04.3 Dynamic Context

- Node 通过 `runtime_->context()` 访问动态状态。不同键可使用相同类型。
- `listen<T>(key, callback)` 注册监听并返回 ID，`unlisten(id)` 取消监听。
- 每次成功写入后，`set` 在调用线程中、Context 锁外按注册顺序执行该键的回调，传入本次写入的值。并发写入时回调可能并发执行。
- 组合部署和独立运行使用相同机制。释放回调依赖的资源前须取消监听并确保在途回调已结束。

```cpp
auto id = ctx.listen<bool>("recording", [this](bool active) {
    updateRecordingState(active);
});
ctx.set("recording", true);
ctx.unlisten(id);
```

### S05 Thread Management

#### S05.1 线程创建与属性配置

- 新接入的业务线程使用 `runtime.thread().createThread(...)`。兼容旧 Node 直接创建的线程，按外部线程处理。
- Node 声明线程逻辑名称和执行内容；调度属性由系统集成人员通过部署配置指定，在业务代码执行前生效。
- 管理属性：线程名称、所属 Node、Linux TID、调度策略、实时优先级、Nice 和 CPU 亲和性。

业务线程配置统一放在 `thread.nodes.<实例名>.<线程逻辑名>`，按两个名称精确查找。实例名必须已在顶层 `nodes` 中声明（数值仅为示例）：

```json
{
  "name": "ad_core",
  "nodes": {
    "control": {
      "type": "ControlNode",
      "config": "./config/control.json"
    }
  },
  "thread": {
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
    }
  }
}
```

#### S05.2 配置优先级与运行模式

- **调度属性**：Node 仅声明线程逻辑名和执行内容。框架只应用部署配置中显式指定的属性，未指定的调度策略、优先级、nice 和 CPU 亲和性沿用直接创建 `std::thread` 时的继承行为。
- **运行模式**：部署 JSON 顶层 `mode` 默认为 `dev`。通过 `createThread()` 创建线程时若未匹配到配置，开发模式（`dev`）不干预调度属性，严格模式（`strict`）抛异常。
- **失败处理**：`createThread()` 失败时抛出异常，不执行业务函数。ThreadManager 在抛出异常前回收已创建但初始化失败的线程。Node 在 `start()` 中捕获异常并返回 `false`，Runtime 有序关闭，退出码为 `5`。

#### S05.3 外部线程发现、配置与快照

- **自动发现**：周期扫描进程内的外部线程，按 OS 线程名依次匹配 `thread.external`。首条命中规则指定所属 Node 或进程级共享归属（如 `shared/ros2`）及调度属性。
- **属性应用**：首次匹配后应用调度策略、实时优先级、Nice 和 CPU 亲和性。配置生效前线程可能已经运行，扫描间隔内结束的短生命周期线程可能无法发现。
- **线程快照查询**：维护全进程线程视图（归属、名称与 Linux TID 映射、来源、生命周期、配置错误码、期望属性及 OS 实际调度属性），通过 `runtime.thread().getThreadInfo()` 提供快照，供 Monitor 及外部工具做线程归因。
- **未匹配线程**：保留在快照中，归属为 `unknown`，不修改调度属性，不因未匹配而告警。

外部线程规则配置示例：

```json
{
  "name": "ad_core",
  "nodes": { "control": { "type": "ControlNode" } },
  "thread": {
    "external": [
      {
        "match": "dds[.].*",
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

| TID | 归属 | 名称 | 来源 | 期望属性 | 实际属性（OS） | 配置错误码 |
| --- | --- | --- | --- | --- | --- | --- |
| 1021 | `control` | `worker` | 受管 | `FIFO/90, CPU 4` | `FIFO/90, CPU 4` | 0 |
| 1025 | `shared/dds` | `dds.udp.0` | 规则匹配 | `OTHER/0, CPU 0-1` | `OTHER/0, CPU 0-1` | 0 |
| 1030 | `perception` | `infer` | 受管 | `FIFO/60, CPU 2` | `OTHER/0, CPU 0-7` | 0 |
| 1048 | `unknown` | `Thread-4` | 未匹配 | — | `OTHER/0, CPU 0-7` | 0 |

### S06 Communication Middleware Agnostic

- Runtime Core 仅依赖 Node 基类及其运行接口，不绑定任何通信中间件。
- Node 自主管理通信机制及相关资源。
- 本地基础设施基础库不依赖特定通信中间件；对外服务与中间件适配由上层扩展层（ext）实现。

### S07 Infrastructure Capabilities

#### S07.1 总体要求与边界

- Log、Trace、Parameter 以独立基础库形式交付，可脱离 Runtime 使用。Monitor 当前仅预留接入点。
- Runtime Core 为基础设施及后续扩展层（ext）提供统一支撑：Session 目录、Node 运行信息查询、线程快照查询、动态状态通道及基础库生命周期挂载时机。
- **统一时间基准**：Log、Trace、Monitor 仅记录 `CLOCK_REALTIME` 时间戳，以 Unix Epoch 起算，单位为纳秒。日志可格式化显示。系统校时可能导致时间戳跳变或回退，记录保留原值。
- 对外控制/查询服务及具体中间件的录制实现（如 LoggerNode、MonitorNode、ParameterNode、RecorderNode 等）归入后续扩展层（ext），不属于本 Spec 范围。

#### S07.2 Log

| 功能 | 预期行为 |
| --- | --- |
| 进程内共享 | 当前进程内所有 Node 共用同一日志实例与输出通道，不按 Node 独立初始化或拆分日志文件；支持多线程并发写入 |
| 分级输出 | 支持 `DEBUG`、`INFO`、`WARN`、`ERROR`、`FATAL` 五级日志输出 |
| 日志格式与标签 | 每条日志自动包含统一时间戳、等级、TID，并支持附带模块/Node 标签，便于多 Node 同进程下的归属识别与过滤 |
| 等级控制 | 进程全局生效：<br>- **启动配置**：部署配置指定初始等级（默认回退框架值）<br>- **运行期控制**：本地接口查询及动态修改，立即生效 |
| 生命周期与刷盘 | 在所有 Node `init` 前完成初始化，在所有 Node 完成清理后完成刷盘并关闭，确保启动与退出阶段日志不丢失 |
| Sink 输出与扩展 | - **默认 Sink**：本地文件 Sink，写入当前 Session 的 `log/` 目录（独立存储，不纳入 Record）。单文件达到大小上限后新建文件继续写入，不删除或覆盖旧文件。历史日志随所属 Session 一并清理<br>- **扩展 Sink**：上层 Node 直接调用 Log 库原生接口追加、替换或关闭 Sink，Runtime Core 不封装这些操作 |

#### S07.3 Trace

| 功能 | 预期行为 |
| --- | --- |
| 进程内共享 | 当前进程内所有 Node 共用同一套 Trace 采集后端与信号空间，不按 Node 独立维护采集实例；支持多线程并发写入 |
| 数据格式与时间戳 | 每条采集记录包含信号名、结构化数值及统一可关联的时间戳 |
| 采集配置 | 默认全采、不限频。启动时可设置总开关、按完整信号名筛选并配置采集间隔。运行期间配置保持不变 |
| Sink 输出与扩展 | 默认写入当前 Session 的 `trace/` 目录。上层 Node 可直接调用 Trace 库的 `addSink()` 和 `removeSink()` 增删输出，Runtime Core 不封装这些操作 |

#### S07.4 Record 对接支撑

具体录制后端（如 rosbag2/MCAP）与通信数据录制归入扩展层（ext）；本 Framework 仅预留以下跨模块协作支撑与约定：

- **存储目录支撑**：Runtime Core 在当前 Session 下提供 `record/` 子目录，供上层录制扩展统一落盘，使同一次运行的 `config/`、`log/`、`trace/`、`monitor/`、`record/` 归档在同一 Session 目录内。
- **状态联动协作**：上层录制扩展通过 Dynamic Context 传递约定的录制状态（如布尔键 `recording`），在录制启停时同步触发回调。Core 不硬编码录制状态。

#### S07.5 Parameter

面向算法/业务可调参数（区别于只读的 Node 初始化配置与进程级 Dynamic Context）；本节定义顶层核心能力及与 Runtime 的集成约束，参数系统自身详细设计独立展开：

| 功能 | 预期行为 |
| --- | --- |
| 参数声明 | 按模块/Node 命名空间声明参数名、数据类型（如 `bool`、`int`、`double`、`string` 及数组）、默认值及校验规则 |
| 参数加载 | 仅加载活动文件。活动文件不存在时从出厂文件复制，两者都不存在时使用代码默认值。忽略未知键，类型转换由 Param 执行，业务范围由前置 Hook 校验。加载失败时保留已写入的值，跳过全部 Node 的 `start()` |
| 本地缓存读取 | 提供线程安全、低开销的读取接口，供算法主循环高频访问 |
| 参数查询 | 通过 `Root::describe` 查询参数树的默认值、当前值、只读和易失属性，用于启动快照和调试 |
| 运行期修改 | `Root::set` 忽略未知键，拒绝写入只读参数。批量写入允许部分成功，任一项失败则返回 `false`，已成功项保留。有成功写入的参数包触发已注册的后置 Hook |
| 持久化保存 | 仅在显式保存时将当前可持久化参数写入 `active_param_file`，跨 Session 保留 |

#### S07.6 Monitor

Runtime 负责 Monitor 的 `init()` 和 `fini()`，通过 Context 提供 `monitor_dir`。单个节点的状态通过 `NodeBase::state()` 查询，状态汇总留待 Monitor 专项设计。`monitor` 配置可省略或为空对象。

M01–M07 仅为候选需求，具体范围及实现留待 Monitor 专项设计（T11），不纳入当前验收。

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

旧应用仍可自行构造 `dflow::Node` 并调用无参 `init()`，无需创建 Runtime。此路径不提供 Runtime 服务。

调用者创建 Runtime 和 NodeBase 派生实例，通过 `std::unique_ptr` 将节点所有权移交 Runtime。`run(std::move(node))` 使用传入的运行配置创建 Session，未指定的字段采用默认值。未配置 `nodes` 时只驱动传入的实例。若同时配置 `nodes`，外部实例先登记，配置实例按名字典序登记，重名返回 2。全部节点关闭完成后返回。独立运行与组合部署共用 Context 和线程服务机制。

```cpp
int main() {
    dflow::Runtime runtime;
    std::ifstream file("./config/perception.json");
    auto config = dflow::Config::parse(file);
    auto node = std::make_unique<PerceptionNode>("perception", config);
    return runtime.run(std::move(node));
}
```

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
      "config": "./config/perception.json"
    },
    "fusion": {
      "type": "FusionNode"
    },
    "control": {
      "type": "ControlNode",
      "config": "./config/control.json"
    }
  },
  "thread": {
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
| A01 | `init(Runtime&)`、`start()`、`stop()`、`join()`、`fini()` | 实现及控制 Node 生命周期 |
| A02 | `REGISTER_NODE(Type)` | 注册 Node 类型 |
| A03 | `ctx.listen<T>(key, callback)`、`ctx.unlisten(id)` | 注册和取消动态状态监听 |
| A04 | `ctx.get<T>(key)`、`ctx.set(key, value)` | 读取及更新进程公共动态状态 |
| A05 | `runtime.thread().createThread(...)` | 返回由 Node 持有并回收的 `std::thread`，失败抛异常 |
| A06 | `ctx.getProcessInfo()` | 获取只读进程信息及 Session 路径 |
| A07 | `ctx.getNodeInfo(name)`、`runtime.thread().getThreadInfo()` | 按实例名获取单个 Node 的静态信息只读引用，查询线程信息快照 |

### 公开接口边界

- **公开接口**：Runtime、Node、Context、ThreadManager、注册宏、CLI、部署配置。
- **内部实现**：SessionManager 等。

CLI、配置和 API 均为概念定义，详细签名及行为在接口设计阶段确定（Design T14）。
