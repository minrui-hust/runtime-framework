# dflow Runtime 实施方案

在现有 dflow 上扩展进程级 Runtime。先交付可以独立构建的 dflow，再让 Autoware 逐步接入。本文规定工程边界、兼容策略和实施顺序。具体接口与行为见 [Spec](runtime-framework-spec.md)、[Design](runtime-framework-design.md) 和 [部署 Schema](../dflow.schema.json)。

本地实现与设计的差异、采用理由及待确认事项见[第六章](#6-实现与设计的差异)。

## 1. 实施约束

1. **旧业务继续可用。** 现有应用可保留自己的 `main()`、配置对象、工厂调用和线程创建方式。`Ros2Node`、`Ros2NodeV2` 无需改基类或重写生命周期。允许随框架重新编译，不保证旧二进制与新库混用。
2. **dflow 能脱离 Autoware 开发。** 安装系统依赖后，单独检出 dflow 即可离线构建、测试和安装。核心不依赖 ROS、Autoware 的目录布局或业务代码。
3. **一个进程共用一套基础库。** 启动程序、业务共享库、旧业务和新节点共用同一份 dflow 注册表、g3log、Trace 后端及新版参数根。跨库传递的 JSON 使用同一套头文件和编译选项。旧参数树单独保留。
4. **基础库可单独使用。** trace、param2 保留各自的构建入口、公开头文件、测试和文档，不反向依赖 dflow。今后拆仓时，只需调整依赖来源和构建入口。
5. **执行权留在节点。** Node 持有并回收业务线程，可自行组织多个 Executor。Module 描述数据流，由 Executor 驱动。Runtime 负责生命周期和运行服务，不给每个节点额外分配线程。
6. **控制首版范围。** Linux 内核 ≥ 4.9，C++17，GCC ≥ 9 或同等 Clang，CMake ≥ 3.16。配置使用 JSON，复用 `dflow::Config`。Log、Trace 和 Monitor 的事件时间统一为 Unix 纳秒，超时与调度使用单调时钟。仅管理一个进程。Monitor 预留接入点，录制后端、远程参数服务和具体通信适配归上层扩展。

## 2. 工程决议

### 2.1 仓库和目录归属

| 事项 | 决议 | 理由 |
| --- | --- | --- |
| dflow | 从 Autoware 提取现有源码，建立独立仓库。Autoware 最终以一个 dflow Git Submodule 固定版本 | 框架独立迭代，产品可以按提交升级或回退 |
| Runtime | 源码放在 `dflow/runtime/`，沿用 `dflow` 命名空间，和数据流组件共同编入 `libdflow.so` | Node 与 Runtime 共用生命周期和注册表，避免拆库后的双向依赖 |
| 基础库 | g3log、nlohmann、msgpack、trace、param2 平铺在 `thirdparty/`，全部直接纳入源码 | 单次检出即可构建，跨库变更可在同一提交交付 |
| trace、param2 | 各保留独立共享库。纳入后，以 dflow 内的源码为本次产品开发基线 | 应用可单独链接，避免同时维护两套产品版本 |
| 新旧并存 | 保留 Autoware 旧 param、DataTracer 和 LogTracer。新参数库统一命名为 param2 | 允许按业务节点迁移，避免旧参数符号和头文件被覆盖 |

### 2.2 版本与构建依赖

dflow 顶层 CMake 决定依赖来源和构建顺序。各库通过 target 声明直接依赖，不依赖全局头文件搜索顺序，不硬编码兄弟目录。图中箭头表示使用关系。

```mermaid
flowchart TD
    Main[dflow 启动程序] --> DF[libdflow.so]
    Biz[业务共享库] --> DF
    DF --> TR[trace]
    DF --> PA[param2]
    DF --> LOG[g3log]
    DF --> JSON[nlohmann]
    TR --> JSON
    TR --> MSG[msgpack]
    PA --> JSON
```

- **日志**。采用 Autoware 的定制 g3log，保留 `G3LOG` 宏、`USE_DYNAMIC_LOGGING_LEVELS=ON` 和共享库构建。dflow 通过 `LogWorker::addSink` 接入按大小分卷的文件 Sink 和可选终端 Sink，二者编入 `libdflow.so`。首版不引入 g3sinks。同一进程只由一个入口初始化和关闭日志。
- **公共头文件**。nlohmann 取自 Autoware，msgpack 取自新版 trace。工程内统一链接 `nlohmann::nlohmann` 和 `msgpack::msgpack`。C++ 保留 `<nlohmann/json.hpp>` 和 `nlohmann::json`。
- **独立构建**。trace、param2 缺少依赖目标时通过 `find_package` 获取。若使用官方 `nlohmann_json` 包，将其目标适配为 `nlohmann::nlohmann`。使用 dflow 提供的版本时，保留 `nlohmann_json::nlohmann_json` 作为兼容别名，两种名称指向同一套头文件。msgpack 使用随仓版本的安装配置。
- **系统依赖**。dflow 使用 Boost.Serialization、Threads 和系统动态加载库，trace 使用 LZ4。公开头文件引用的依赖通过 `PUBLIC` 或 `INTERFACE` 传递。业务库直接使用某基础库时显式链接对应目标。
- **版本维护**。记录每份源码的来源、提交、补丁和许可证。Autoware 切换后跟随 dflow 的提交获取整套依赖。保留过渡期源码时，每次构建只启用一套。

当前独立 Linux param 仍使用 `<param/param.h>` 和 `libparam.so`，只有 C++ 命名空间已在本地改为 `param2`。第 2 步完成路径和产物改名，并同步 [Linux Param 设计](design/linux-param.md) 的安装说明。Autoware 的旧版 `param` 不改名。

### 2.3 Node 兼容策略

```mermaid
classDiagram
    class ComponentFactory["EnableFactory&lt;Component&gt;"]
    class ModuleFactory["EnableFactory&lt;Module&gt;"]
    class NodeFactory["EnableFactory&lt;NodeBase&gt;"]
    ComponentFactory <|-- Component
    ModuleFactory <|-- Module
    NodeFactory <|-- NodeBase
    Component <|-- NodeBase
    Component <|-- Module
    NodeBase <|-- Node
    Node <|-- Ros2Node
    Node <|-- Ros2NodeV2
    Runtime *-- "0..*" NodeBase : 统一持有
    NodeBase *-- ParamPack
```

模块注册与创建均使用 Module 工厂，普通组件继续使用 Component 工厂。跨类别查找模块的调用须改用 `Module::Create<T>`。

普通业务节点直接继承 `NodeBase`，需要模块树和执行器的业务节点继承 `Node`。下表列出三种使用方式。

| 使用方式 | 谁构造节点 | 配置与初始化 | 线程与参数 |
| --- | --- | --- | --- |
| 旧应用自行驱动 | 原应用 | 传入含 `top` 的配置对象，构造时创建根 Module，直接调用虚函数 `init()` | 沿用原线程和参数路径，`runtime_` 为空 |
| 移交外部节点 `run(std::move(node))` | 调用者 | 传入尚未初始化的实例，Runtime 接管所有权并执行五阶段生命周期 | 沿用传入的运行配置及默认值，Runtime 在返回前销毁实例 |
| 组合部署 `run()` | Runtime | 按部署配置创建并持有实例。普通节点自行读取配置路径。数据流节点由注册创建函数先读取 JSON，再调用原构造函数 | Runtime 按实例名挂载新版参数包，统一加载后再启动 |

混合运行时，两种来源的节点可以共存，外部节点先登记。Runtime 通过 `NodeBase&` 调用 `init(Runtime&)`。`Node` 的带参重载先保存 Runtime，再虚调用一次原有 `init()` 并返回其结果。后续沿用 `start/stop/join/fini`。已有派生类无需感知重载。旧线程仍由节点自己回收，只有通过 ThreadManager 创建的线程能保证在业务执行前应用调度属性。

首版保留 Module 生命周期、Executor 和 fifo 的现有行为。旧 Node 仅调整继承关系和初始化入口。Runtime 负责按阶段调度回滚，受管节点负责报告失败、停止业务并回收已创建的线程。旧节点转为托管前逐个验证，未通过的继续由原入口驱动。已知问题见[后续改进](#5-后续改进)。

保留 `Component::Create<T>`、`Module::Create<T>` 和 `REGISTER_MODULE`。新增 `REGISTER_NODE`，部署校验和 CLI 只查询节点表。具体约定见 [NodeBase 与 Node](design/node.md)。

## 3. 最终效果

### 3.1 dflow 独立仓库

```text
dflow/
├── CMakeLists.txt
├── cmake/                         # 依赖、安装和包配置
├── dflow/
│   ├── node_base.h / .cpp         # 通用节点接口
│   ├── node.h / .cpp              # 原有数据流节点
│   ├── module.h / .cpp
│   ├── executor.h / .cpp
│   ├── ...                        # Component、Port、Data 等
│   └── runtime/                   # 各组件的 .h 与 .cpp 同目录
│       ├── runtime.h
│       ├── runtime_config.h        # 配置读取、校验、默认值和路径解析
│       ├── node_registry.h         # 查询注册类型和创建函数
│       ├── config_file.h           # 框架读取普通配置文件的内部函数
│       ├── context.h
│       ├── session_manager.h
│       ├── thread_manager.h
│       ├── parameter_manager.h
│       ├── log_manager.h
│       ├── sinks/                 # 日志文件分卷和终端输出
│       ├── trace_manager.h
│       └── monitor.h
├── app/dflow.cpp                  # CLI，目标 dflow_main
├── example/                       # 独立运行、组合部署示例
├── test/                          # 原有数据流测试和 runtime/ 集成测试
├── docs/
└── thirdparty/
    ├── g3log/
    ├── nlohmann/
    ├── msgpack/
    ├── trace/                     # CMakeLists.txt、trace/、test/、README
    └── param2/                    # CMakeLists.txt、param2/、test/、README
```

### 3.2 安装与使用

| 交付项 | 使用方式 |
| --- | --- |
| `bin/dflow` | `dflow ad_core.json` 启动，支持 `--check`、`--list-nodes`、`--help`、`--version` |
| `lib/libdflow.so` | 业务共享库和自带入口的应用共用，公开 `<dflow/node_base.h>`、`<dflow/node.h>`、`<dflow/runtime/runtime.h>` |
| `lib/libtrace.so`、`lib/libparam2.so` | 可分别通过 `<trace/trace.h>`、`<param2/param.h>` 使用 |
| `lib/libg3log.so` | 新旧应用共用同一构建版本和生成的配置头 |
| `include/`、`lib/cmake/`、`share/dflow/` | 安装公共头文件、CMake 包配置和 `dflow.schema.json`，下游不需要源码目录 |

### 3.3 Autoware 接入后

```text
dmd_autoware/
├── application/                   # 保留原启动入口
├── common/
│   ├── node/param/                # 原参数服务及适配
│   └── utils/                     # 原 DataTracer、LogTracer
└── thirdparty/
    ├── dflow/                     # 固定到已验收的框架提交
    │   └── thirdparty/            # 五个基础库由 dflow 提供
    ├── param/                     # 原 param_core，namespace param
    └── ...                        # 其余产品依赖不变
```

产品可同时交付原有可执行程序和由 `dflow` 加载的业务共享库。旧参数树与新参数树独立，业务迁移时显式选择参数来源。一次构建只产出一份框架库和一套日志库。

## 4. 分步实施

按以下顺序推进。每步先加入对应的回归用例并复现缺失行为，再实现、复测和独立提交。源码导入与行为改造分开提交。下文路径默认相对于新 dflow 仓库，标明 Autoware 的文件在产品仓库内修改。测试名是计划新增的 CTest 分组或用例。

| 阶段 | 交付条件 | 对应需求 |
| --- | --- | --- |
| 第 1–2 步，独立工程 | 旧样例可运行，基础库可独立消费 | S06、S07 |
| 第 3–4 步，节点接入 | 兼容旧节点，能识别部署配置和业务库 | S01、S02 |
| 第 5–7 步，进程运行 | 独立实例和组合部署共用生命周期，失败可回滚 | S03–S08 |
| 第 8–9 步，安装与迁移 | 已安装的 CLI 能启动示例，Autoware 新旧入口均通过回归 | S01–S08 |

每一步重点复查五类风险：旧 `init()` 被调用两次、插件持有私有单例、同名头文件选错、部分启动失败后线程未回收、退出时回调访问已释放的对象。对应验证分布在第 2、3、5、6、7、9 步。

### 第一步　提取 dflow，建立旧行为基线

- [ ] 以 Autoware 最新 `origin/dev` 切出的 `codex/dflow-runtime` 为开发分支，本次基线为 `66077679b`。从该提交的 `thirdparty/dflow/` 提取现有源码、测试、配置和说明，建立独立仓库。记录源提交。此阶段保持 Autoware 原目录不变。
- [ ] 将 Autoware 的 nlohmann 源码放入 `thirdparty/nlohmann/`，提供 `nlohmann::nlohmann` 接口目标。调整根目录、`dflow/`、`test/` 的 `CMakeLists.txt`，去掉强制 `-O0` 和父目录搜索路径。按构建类型选择优化级别。
- [ ] 为现有 `data_test`、`node_test` 增加 `legacy_` 回归。使用 `test/node_test.json` 启动，确认收到下游数据后发送 SIGINT，限时检查正常退出。保留旧样例作为后续对照。

**验收**　从干净目录独立构建 Release。数据序列化往返一致，原节点不创建 Runtime 即可启动、传输和退出。编译命令中没有 Autoware 的包含路径。

### 第二步　统一基础库与构建依赖

- [ ] 在 `cmake/dependencies.cmake` 组织五个同级目录。先建立两个头文件目标，再构建 g3log、trace 和 param2。保留来源许可证，排除嵌套 Git 元数据和构建产物。
- [ ] 导入同一基线的定制 g3log，使用本次构建的共享库目标和生成头目录。验证 `G3LOG(INFO)`、运行期切级和自定义 Sink 注册。
- [ ] 从独立 trace 仓库导入源码及测试，将其 msgpack 移到顶层 `thirdparty/msgpack/`。删除子库内 nlohmann 副本及重复安装规则。同步改造 `test_msgpack_stl`，确保只依赖 msgpack 头文件即可编译。
- [ ] 将导入的 trace 采集宏改为 `TRACE_DATA(name, ...)`，`TRACE_EVENT(msg)` 转调 `TRACE_DATA("_evt", (msg))`。新版不定义 `TRACE` 别名。同步更新示例、测试和 README，验证延迟求值、限频及输出格式不变。
- [ ] 从独立 Linux param 工作树导入，包含已经完成的 `param2` 命名空间改动。统一目录、头文件、`param2::param2`、`libparam2.so` 和 `param2Config.cmake`。同步更新 README、负向编译测试和安装消费测试，移除私有 nlohmann 副本。
- [ ] 在顶层显式接入两套子库测试，处理原先仅独立构建时启用测试的条件。新增 `test/runtime/dependencies/`，从临时安装前缀编译独立消费者及插件，验证公共依赖传递。分别用简化目标名和官方兼容名编译同一 JSON 示例，检查二者引用相同的头文件。

**验收**　分别运行 trace、param2 原有测试及安装测试。另用 Autoware 的旧 param 作为外部兼容性测试输入，不纳入 dflow 构建依赖。以同一程序同时包含 `<param/param.h>` 和 `<param2/param.h>`，验证两个 Root 地址不同。主程序与插件看到同一个新版 Root 和 Trace 单例。单独使用基础库的程序不链接 `libdflow.so`。

### 第三步　引入 NodeBase，保留旧节点

- [ ] 在 `test/runtime/node_compat.cpp` 写一个只重写无参 `init()` 的旧派生类，直接访问 `module_`、`m_executor_`、`worker_` 和 `running_`。记录根 Module 构造次数、初始化次数和回调顺序。
- [ ] 新增 `dflow/node_base.h/.cpp`，实现 `name()`、`params()` 和五个非纯虚生命周期接口。`init(Runtime&)` 保存非拥有指针，其余默认返回 `true`。普通节点无需 `top`。在 `dflow/CMakeLists.txt` 将新增源码编入 `dflow`，公开链接 param2。
- [ ] 修改 `dflow/node.h/.cpp` 的直接基类和构造转发，增加带参初始化入口。保留旧节点构造时创建根 Module 的行为、无参虚函数、受保护成员和执行循环。
- [ ] 在 `test/runtime/factory_compat.cpp` 验证普通组件、Module、NodeBase 同名注册与创建，覆盖无参和双参数入口、同类冲突、类型不匹配时的析构。

**验收**　`legacy_` 和 `node_compat` 通过。旧调用的 `runtime_` 为空，根模块和无参初始化各执行一次。第七步用真实 Runtime 对同一派生类补测带参入口。

### 第四步　实现节点注册与部署校验

- [ ] 在 `test/runtime/registry/` 构建两个小型业务共享库，覆盖同类型多实例、节点与模块同名、同类重复注册、未注册类型和构造抛异常。
- [ ] 在 `dflow/node_base.h`、`dflow/module.h`、`dflow/utils.h` 和对应实现中接入注册逻辑。Module 和 NodeBase 在继承 Component 的同时分别继承 `EnableFactory<Module>` 和 `EnableFactory<NodeBase>`，通过 `using` 消除歧义。普通组件沿用 `EnableFactory<Component>`。节点创建函数返回 `std::unique_ptr<NodeBase>`。主程序和插件共用 `libdflow.so` 中的注册存储，防止转换失败时泄漏对象。
- [ ] 在 `dflow/runtime/runtime_config.h/.cpp` 集中实现部署文件解析、默认进程名、相对路径解析和配置校验。保留原始文件用于快照。业务配置仍按第 2.3 节分流。
- [ ] Runtime 在 Session 和日志就绪后调用 `loadLibraries()`，按 `libraries` 顺序加载共享库，通过 `node_registry.h/.cpp` 检查注册冲突和节点类型。保留编译期链接路径。业务库驻留至进程退出，避免后台序列化或析构时访问失效代码。
- [ ] 在 `test/runtime/deployment.cpp` 用 [Schema](../dflow.schema.json) 的正反样例核对字段、默认值和边界。另测重复实例键、无效正则、离线 CPU、未知线程归属和缺失共享库。重复键须在 JSON 对象覆盖旧值前识别。

**验收**　`registry_` 和 `deployment_` 通过。从另一工作目录启动仍能定位业务库并解析节点配置路径。部署检查不构造节点、不读取节点业务配置、不创建 Session。错误包含字段路径及相关库名、类型或实例名。

### 第五步　建立进程上下文、Session 和线程服务

以下组件实现文件均位于 `dflow/runtime/`。先按组件测试，涉及实际启动和退出的用例在第七步联测。

| 顺序 | 实现文件与职责 | 对应验收 |
| --- | --- | --- |
| 5.1 | [Context](design/context.md) · `context.h/.cpp`。保存 ProcessInfo、NodeInfo 和动态状态，实现 `get/set/listen/unlisten` | `context_` 覆盖同类型不同键、类型冲突、回调重入、回调内注销、外部注销等待在途回调 |
| 5.2 | [SessionManager](design/session-manager.md) · `session_manager.h/.cpp`。锁定会话根，创建目录和快照，更新 `current`，执行轮转 | `session_` 覆盖同根互斥、同秒后缀、异常退出后重启。上限为 1 时保留当前会话，跳过软链接和无关目录 |
| 5.3 | [ThreadManager](design/thread-manager.md) · `thread_manager.h/.cpp`。登记主线程，实现 `createThread()`、`refresh()` 和 `getThreadInfo()` | `thread_` 覆盖 dev/strict、同节点重名、跨节点同名、调度设置失败、外部线程规则和 TID 复用 |

- [ ] 在 `test/runtime/context.cpp` 验证未赋值的键读取为 `T{}`，同值写入仍通知，类型冲突保留原值并请求有序关闭。验证同步回调收到本次写入的值，回调不持状态表锁。关闭时停止接受新回调，并等待在途回调结束。
- [ ] 在 `test/runtime/session.cpp` 用两个进程争用同一 `.process.lock`。校验 `config/deploy.json` 与原文件逐字节一致，`config/effective.json` 含有效配置。默认最多保留 10 个 Session。
- [ ] 在 `test/runtime/thread.cpp` 用业务函数第一条指令记录调度属性。线程创建或设置失败时断言业务函数调用次数为零。返回的 `std::thread` 交给节点持有和回收。

### 第六步　接入日志、采集、参数和 Monitor

组件实现继续放在 `dflow/runtime/`。用同一份 Context 提供实际目录，由 Runtime 控制各组件的初始化和收尾顺序。

- [ ] **[LogManager](design/log-manager.md)**　在 `log_manager.h/.cpp` 按 Context 的 `log_dir` 初始化日志，关闭时刷盘。在 `sinks/` 实现文件和终端输出。文件达到大小上限后新建分卷，保留当前 Session 的所有分卷。历史目录由 SessionManager 清理。验证动态等级、TID、标签、跨卷保留及退出前最后一条日志。检查定制 g3log 的信号处理，退出信号由 Runtime 接管，崩溃信号交给日志库。
- [ ] **[TraceManager](design/trace-manager.md)**　在 `trace_manager.h/.cpp` 区分 `dflow::TraceManager` 和 `trace::Tracer`。由 Context 提供 `trace_dir`，将 `max_file_size_mib` 转为字节传给本地 FileSink。验证禁用时无文件和采集线程，启用时可解码整批及关闭时的尾批，时间戳为 Unix 纳秒整数。
- [ ] **[ParameterManager](design/parameter-manager.md)**　在 `parameter_manager.h/.cpp` 实现 `mount(NodeBase&)`、`load()`、`save()` 和 `fini()`。将参数包按实例名挂到 `param2::Root`，先注册后加载。活动文件存在时只读它，缺失时从出厂文件复制，两者都缺失时使用声明值。显式保存用临时文件原子替换活动文件。
- [ ] **[Monitor](design/monitor.md)**　在 `monitor.h/.cpp` 接入初始化、关闭、目录和快照访问。通过 Context 提供 `record/` 路径及动态状态通道，不新增录制后端或采集线程。
- [ ] 在 `test/runtime/` 下分别建立 `log_manager.cpp`、`trace_manager.cpp`、`parameter_manager.cpp` 和 `monitor.cpp`。涉及进程级单例的场景用独立测试进程运行。

**验收**　两个同类型实例的参数互不覆盖。`config/parameters.json` 与 `root.describe("", out)` 一致。活动文件损坏或 Hook 拒绝时不启动业务，不回退覆盖活动文件。停用依赖节点资源的扩展 Sink 后，才允许释放对应资源。

### 第七步　贯通 Runtime 和独立运行

- [ ] 在 `test/runtime/lifecycle.cpp` 用两个可注入失败的 `NodeBase` 派生测试节点记录调用顺序和 NodeState。分别模拟首个线程创建前失败和部分线程创建后失败，确认节点只回收实际创建的线程。在 `test/runtime/shutdown.cpp` 由父进程发送信号并校验退出码。各用例设置测试超时，避免回归时卡住测试进程。
- [ ] 在 `dflow/runtime/runtime.h/.cpp` 实现唯一的构造函数 `explicit Runtime(const Config& cfg = Config::object())`、`int run(std::unique_ptr<NodeBase> node = nullptr)`、`stop()` 及 `context()/thread()/param()`。构造时保存配置、建立组件引用并创建 `eventfd`。全部场景共用[同一套主流程](design/runtime.md#2-启动与运行流程)。
- [ ] 先登记外部实例，再按实例名字典序创建配置中的节点，登记全部 NodeInfo 后逐个挂载参数包。NodeBase 在生命周期回调前后更新自身状态。逐个 `init(Runtime&)`，统一 `load()` 一次，随后逐个 `start()`。外部实例不经过工厂，允许同时配置其他节点。
- [ ] 创建后台线程前屏蔽 `SIGINT/SIGTERM/SIGHUP`。启动期间不检查退出请求。全部节点启动后，主线程在 `spin()` 中检查退出请求，用 `poll()` 等待 `signalfd` 和 `eventfd`，每秒刷新线程表。`stop(reason)` 记录非空原因并唤醒主线程，日志不可用时写入 stderr。完成清理后恢复信号掩码。覆盖启动期间收到信号、业务线程异常、重复停止请求与节点收尾并发三种情况。
- [ ] 按已进入的阶段逆序回滚。先停止新线程和新监听，等回调结束。对进入过 `start()` 的节点先全部 `stop()`，再全部 `join()`。结束参数访问后，对初始化成功的节点执行 `fini()`。最后依次清理 Monitor、Trace、线程管理、日志、Session 和信号描述符。清理失败时继续处理其他节点。无法确认线程退出时，禁止释放其依赖对象，按致命故障退出。
- [ ] 在 `example/standalone/main.cpp` 演示 `runtime.run(std::move(node))`。复用第三步的旧派生类，验证带参入口仅调用一次无参虚函数，返回 `false` 时不调用 `start()`。验证传入的节点在返回前由 Runtime 销毁。

**验收**　以下各行独立执行。每个进程只启动一次 Runtime。关闭后不再访问参数根，不在同一进程内重新挂载。

| 场景 | 预期结果 |
| --- | --- |
| A、B 正常运行后收到退出信号 | 依次 stop B、A，再 join B、A，最后 fini B、A。退出 0 |
| B 初始化失败 | B 自行清理部分资源，仅 fini A，退出 1 |
| 部署、注册、实例创建或挂载失败 | 不进入节点初始化，退出 2 |
| Session 加锁失败或主线程初始化失败 | 组件记录错误，统一收尾后返回 3，不重复报告 |
| 基础库初始化失败 | 跳过节点生命周期，关闭已启动的组件，释放会话锁并恢复信号掩码后返回 4 |
| 参数加载失败 | 无节点进入 start，已初始化的节点执行 fini，退出 4 |
| B 进入 start 后失败（已创建零个或部分线程） | B、A 都执行 stop 和 join，所有初始化成功的节点执行 fini，退出 5 |
| 多线程并发请求关闭 | 任何一次 `stop()` 都可唤醒主线程，重复请求不改变退出码 |

### 第八步　交付 CLI 和可安装示例

- [ ] 在 `test/runtime/flow.cpp` 加入受管数据流样例。由节点持有生产线程，跨线程输入用 `enqueue`。验证正常数据传递、节点主动停止和执行线程退出后再释放模块树。保留原有 `node_test` 作为兼容对照。
- [ ] 在 `app/dflow.cpp` 实现 [CLI](runtime-framework-design.md#12-cli)。CMake 目标为 `dflow_main`，将输出目录设为 `build/bin/`、文件名设为 `dflow`，避开构建树中的同名子目录。
- [ ] 在 `example/composed/` 提供两个节点、业务库和 `ad_core.json`。用同一组业务类型验证动态加载、编译期链接和混合部署。纯注册代码不能被链接器裁掉。
- [ ] 在 `test/runtime/cli.cpp` 验证缺失位置参数、互斥选项及错误配置退出 2。`--list-nodes` 只列出已注册节点并排序。`--check` 与列表命令都不创建节点、Session 或工作线程。
- [ ] 将本仓库的 `dflow.schema.json` 与 dflow 交付版本对齐，安装到 `share/dflow/`。将示例配置和业务库按相对路径一起安装到 `share/dflow/example/`。增加仅使用安装目录的消费测试，移除对构建树、源码树和开发机库路径的依赖。

在新 dflow 仓库根目录执行以下验收命令。使用全新的构建目录和可写安装前缀，预先安装系统依赖。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON \
  -DCMAKE_INSTALL_PREFIX="$PWD/stage" -DCMAKE_INSTALL_LIBDIR=lib
cmake --build build --parallel 4
(cd build && ctest --output-on-failure)
cmake --install build
./stage/bin/dflow --version
./stage/bin/dflow ./stage/share/dflow/example/ad_core.json --check
./stage/bin/dflow ./stage/share/dflow/example/ad_core.json --list-nodes
./stage/bin/dflow ./stage/share/dflow/example/ad_core.json
```

**验收**　安装后的启动程序可直接找到本次安装的共享库。最后一条命令启动两个节点，按 Ctrl+C 后正常退出。检查会话快照、日志、Trace 尾批和锁释放。独立消费工程可以通过 `CMAKE_PREFIX_PATH` 找到安装包。

### 第九步　接入 Autoware，分批迁移

- [ ] **先保留基线。** 记录 Autoware 原提交、构建选项、启动配置和旧业务回归结果。选择同时依赖数据流和旧参数服务的应用作为首个验证对象。
- [ ] **切换框架来源。** 将 Autoware 的 `thirdparty/dflow` 从内嵌源码切为固定提交的 Submodule。调整 `thirdparty/thirdparty.cmake`，沿用产品现有的 ExternalProject 安装前缀和交叉工具链，由 dflow 构建并安装整套依赖。
- [ ] **切换消费方。** 停用产品内重复的 g3log 构建，修改 `thirdparty/middleware/uros2.cmake` 中 `dnet_core`、`uros2_core` 对 `G3LOG` 的构建顺序依赖，确保先完成 dflow 安装。让 BehaviorTree 的 ExternalProject 依赖 dflow 安装步骤，显式传入安装头文件目录，兼容旧代码的 `"json.hpp"` 和 `<nlohmann/json.hpp>` 两种写法。
- [ ] **解除旧日志构建依赖。** 当前 Autoware 使用自有 `FileLogSink` 和 `ColorCoutSinkModify`。在集成分支同步移除 `thirdparty/thirdparty.cmake` 中的 `G3SINKS` 构建和 `g3log_libraries` 中的 `g3logrotate`，将 `hal/ntp/CMakeLists.txt` 中 `ntp`、`ntp_app` 对 `G3SINKS` 的依赖改为 `DFLOW`。保留原日志归档所需的 ZLIB。全新构建后验证 NTP、日志分卷和终端输出，检查产物不再依赖 `libg3logrotate`。旧二进制回退包保留原配套库。
- [ ] **验证旧业务。** 保留 `common/CMakeLists.txt` 的 `param_core` 和原 DataTracer、LogTracer。全量重编应用和插件。用旧配置验证 `Ros2Node`、`Ros2NodeV2`、参数读写、日志与原有 ROS Topic。检查进程加载的共享库路径，确认没有重复初始化 g3log。
- [ ] **验证采集宏共存。** 在同一编译单元按两种顺序包含 Autoware 的 `common/utils/trace.h` 和新版 `<trace/trace.h>`，验证旧 `TRACE(key)` 和新 `TRACE_DATA`、`TRACE_EVENT` 可同时使用，无宏重定义。
- [ ] **试点迁移。** 对候选节点逐个验证初始化失败上报、部分启动回滚和正常退出。选择通过验证的节点试点，在其进程内明确由 Runtime 负责日志、Trace、参数和退出。保留原配置及启动入口供回退。验证同一二进制依赖集合下新旧进程可以分别启动。
- [ ] **清理重复源码。** 在全新构建目录完成本机和产品目标平台回归后，单独提交删除 Autoware 重复的 g3log、nlohmann 源码的变更。旧 param 与两个旧 Tracer 继续保留。

**验收与回退**　切换必须同时验证旧应用和新部署。试点失败时恢复原启动入口。框架或依赖不兼容时，首次切换回退产品集成提交，之后升级可回退 dflow 的固定提交。每次回退都使用对应版本的头文件、共享库和业务插件重新构建，禁止混用新旧 ABI。

## 5. 后续改进

以下三项留待 dflow 单独修复和回归，不纳入首版 Runtime 验收。第七步仍须验证 Runtime 对受管节点的回滚顺序。

| 事项 | 已知问题 | 后续验证 |
| --- | --- | --- |
| Module 失败传播 | Module 忽略部分生命周期回调的返回值，旧 Node 也可能返回成功 | 注入子模块配置和启动失败，确认失败能传到节点，清理能覆盖已申请的资源 |
| Executor 与 fifo 停止 | 无活跃源时工作循环可能提前退出，停止时阻塞读写可能无法返回，停止标志存在并发访问风险 | 覆盖空闲后恢复、空队列等待、满队列停止和并发退出，保留原有自然结束场景 |
| 旧 Node 部分启动回滚 | 执行器或线程尚未创建时，旧 `stop()`、`join()` 可能解引用空指针 | 在各资源创建点注入失败，验证清理只访问已创建的资源，所有已启动线程均被回收 |

## 6. 实现与设计的差异

对照基线为 [Runtime 设计](design/runtime.md)及各组件设计。以下记录对应独立 dflow 仓库的 `codex/dflow-runtime` 本地分支，基于 `647f93c` 和本地工作目录。表中的实现选择尚未经设计评审，不能据此推定接口或行为已经定稿。源码位置均相对 dflow 仓库根目录。

### 6.1 RuntimeConfig 与 Runtime 的职责

初版 `Deployment` 同时处理配置、加载业务库、查询注册表和创建实例。调用 `prepare()` 会执行共享库的静态初始化，调用方也很难从 `prepare(bool, bool)` 看出实际行为。现已按职责拆分，移除该类型及两个模式开关。

| 位置 | 当前职责 |
| --- | --- |
| `dflow/runtime/runtime_config.h/.cpp` | `RuntimeConfig::load()` 处理文件路径或内存对象，统一校验、补默认值并解析路径。文件原文保留给 Session。配置解析不加载业务库 |
| `dflow/runtime/runtime.cpp` | 配置校验和信号初始化后，SessionManager 填写 ProcessInfo 并创建会话。启动日志后调用 `loadLibraries()`，便于追查缺库、注册冲突及未知类型。组件就绪后 `createNodes()` 只负责构造与登记 |
| `dflow/runtime/node_registry.h/.cpp` | 显式实例化三类工厂，加载动态库、记录重复注册并检查节点类型。节点类型列表取自 `EnableFactory<NodeBase>`，不另存创建函数表 |
| `dflow/node_base.h`、`dflow/node.cpp` | 注册创建函数根据继承关系选择参数。普通节点接收配置路径或空值，数据流节点在构造前由 `readFlowConfig()` 读取业务 JSON |
| `app/dflow.cpp` | `--check` 和 `--list-nodes` 复用配置解析、加载和注册冲突检查。前者校验实例类型，后者列出已注册类型。两者均不创建节点或会话 |

Runtime 内部按值保存 `detail::RuntimeConfig`。正常启动时 CLI 直接调用 `dflow::Runtime(file).run()`。`--check` 和 `--list-nodes` 不构造 Runtime，直接调用 `RuntimeConfig::load()` 和 `detail::loadLibraries()`。类型检查与列表输出由 CLI 选择，Runtime 无需公开配置或增加查询接口。

**回归验证**　`test/runtime/mixed.cpp` 验证外部节点与配置节点共同运行、重名拒绝、缺库或未知类型时保留 Session，以及构造失败时的日志和锁释放。`test/runtime/deployment.cpp` 验证解析完成后注册表仍为空，显式加载后才能找到插件类型。`test/runtime/cli.py` 验证正常启动加载失败会切换 `current` 并留下错误日志，检查与列表命令不切换 `current`。配置引用未知类型时检查失败，列表命令仍可列出已注册类型。

### 6.2 对调用者可见的差异

| 对照项 | 当前实现与理由 | 影响及待确认点 |
| --- | --- | --- |
| [外部实例与混合运行](design/runtime.md#2-启动与运行流程) | `run(std::move(node))` 先登记外部实例，再执行 `createNodes()`。外部实例不写入部署表，`NodeInfo.type` 留空，不通过编译器接口反推类型 | 同名在创建 Session 前返回 2。线程归属可引用两种来源的实例。外部参数包名须非空且不能含 `/` |
| [配置校验](runtime-framework-design.md#131-json-schema) | `runtime_config.cpp` 读取部署文件时拒绝任一 JSON 对象中的重复键，避免解析器悄悄覆盖配置。纯内存配置无法恢复已经被覆盖的键 | 原设计只明确要求拒绝重复实例名。当前对其他字段也更严格。自带入口未预先解析的相对路径以执行 `run()` 时的工作目录为基准 |
| [配置文件](design/parameter-manager.md#21-参数文件) | `readConfigFile` 非阻塞打开文件后检查同一文件描述符，避免启动时阻塞在没有写端的管道上 | 部署文件、框架读取的数据流 JSON 和参数文件须为普通文件。读取失败分别返回 2、2、4。普通业务节点自行读取的格式和方式不受影响 |
| [Context 类型冲突](design/context.md#3-动态状态类型) | 冲突时记录 ERROR 并请求有序关闭。g3log 原生 FATAL 会直接终止进程，妨碍回滚 | 后续框架错误仍逐条记录，节点异常附实例名、阶段和异常原文 |
| [Session 目录](design/session-manager.md#2-创建流程) | SessionManager 创建配置目录、写快照并切换 `current`。LogManager 和 Trace 初始化时各自创建输出目录，避免为关闭的功能建目录 | 输出目录不可写可能返回 4，且 `current` 已指向本次启动。历史目录按本地时间及数字后缀排序，时钟回拨可能改变清理顺序 |
| [进程内再次启动](design/runtime.md#3-关闭顺序) | `Runtime::run` 使用进程级一次性标记。参数根借用节点参数包且首版不卸载，重复挂载可能访问失效对象 | 设计已限制每个进程只运行一次。代码额外规定即使第一次在挂载前失败，再调用任一 Runtime 的 `run` 也返回 5 |
| [日志接入](design/log-manager.md#2-外部库验收要求) | 提供 `g3::activeLogWorker()`、`G3LOG_ERROR`、发送端时间和 TID。启动时注册等级，运行中只改原子开关，避免并发读写等级表 | Worker 指针只在日志运行期间有效。文件 Sink 按行输出，在分卷和关闭时检查刷新与关闭结果，未提供运行中显式刷盘接口 |
| [进程版本](design/context.md#2-静态信息与状态归属) | 为支持脱离 Git 的源码包构建，顶层 CMake 暂定项目版本为 `1.0.0`。`--version` 打印该版本，`ProcessInfo.build_version` 优先取 `git describe`，缺失时回退到项目版本 | 当前两个值可能不同。`1.0.0` 为构建占位值，尚未发布 |
| [旧工厂及 Node](runtime-framework-design.md#42-调整注册与创建逻辑) | 取消工厂注册时向标准输出打印类型名，保证 `--list-nodes` 输出可解析。旧 Node 根模块构造改用带检查的 JSON 访问和类型检查 | 旧程序少了注册打印。错误配置会在构造阶段抛异常，托管启动返回 2，避免把空指针留到初始化阶段 |

### 6.3 内部实现选择

| 位置 | 增加的实现 | 理由与边界 |
| --- | --- | --- |
| `dflow/runtime/runtime.h`、`dflow/node_base.h` | `nodes_` 按登记顺序持有节点。NodeBase 在私有入口中调用业务虚函数并维护 `state_` | Runtime 只编排阶段。节点依据当前状态执行适用的清理回调，派生类无需手动更新状态 |
| `dflow/runtime/runtime.cpp`、`dflow/runtime/shutdown.cpp` | 启动错误码由各阶段直接返回，运行期错误记录日志并触发有序关闭，不改变退出码。`stop()` 仅打印可选原因并写入 `eventfd` | 描述符随 Runtime 构造和析构，无需保存请求内容或加锁。调用方保证 Runtime 对象在调用期间有效 |
| `cmake/schema.h.in`、`runtime_config.cpp` | 构建时嵌入随仓 Schema，校验器只实现当前配置使用的规则 | 减少运行时文件依赖。以后新增 Schema 关键字或调整约束时需同步校验器和反例测试，不能假定任意 Draft 2020-12 规则自动生效 |
| `dflow/runtime/session_manager.h` | `init(cfg, original)` 增加可选的原始部署内容，缺省为空 | 复用已读取的字节，避免向业务 JSON 添加内部字段。保留单参数调用方式 |
| `dflow/runtime/context.h/.cpp` | `State`、`Listener` 和线程局部回调深度，值与监听器通过共享指针保留到回调结束 | 同步回调在锁外执行。外部注销等待在途回调，回调内注销避免等待自己。没有增加通知线程 |
| `dflow/runtime/thread_manager.h/.cpp` | `Record` 保存线程快照和启动时钟滴答。两把锁分别协调创建、扫描与关闭，以及登记、查询与退出更新 | 创建方等待子线程回报时不能占用子线程登记所需的锁。按 TID 和启动时间识别退出中的线程，避免误用外部规则 |
| `dflow/runtime/parameter_manager.cpp` | 同目录写临时文件。首次发布优先用 `renameat2(RENAME_NOREPLACE)`，不可用时尝试硬链接。显式保存用 `rename` | 首次发布兼容不支持硬链接但支持无覆盖重命名的分区。两种操作都不可用时返回加载失败，避免覆盖已有文件或暴露半写入内容 |
| `dflow/runtime/runtime.cpp`、`dflow/runtime/thread_manager.cpp` | 线程管理器通过 `getNodeInfo()` 校验归属，通过 Runtime 注入的回调报告错误。外部线程正则只在初始化时编译 | 不依赖 Context 私有节点表，避免每轮扫描重复编译正则 |
| `dflow/runtime/session_manager.cpp` | 快照写完后原子更新 `current`。更新前失败只回收本次未完成的目录 | 避免残留目录参与下次轮转，同时保留已发布的失败现场 |
| `dflow/utils.h`、`dflow/runtime/node_registry.cpp` | `EnableFactory` 补齐 `TryRegister`、`HasCreator` 和 `RegisteredTypes`，供双参数创建函数使用 | 注册宏保留首次注册并报告冲突。原有通用 `Register` 仍允许覆盖，无参工厂保持独立 |

### 6.4 尚未完成的验收

- 文件 Sink 的行缓冲无法保护异步队列中尚未送达的消息。外部发送 `SIGKILL` 仍可能丢失尾部日志。
- 启用框架私有编译告警后，旧 `dflow/json_archive.h` 第 100、105 行提示按地址比较字符串。为避免改变旧归档行为，本轮未改动，需结合旧格式样本单独验证。
- [Monitor](design/monitor.md) 当前仅接入目录和生命周期。节点状态查询留待专项设计。线程管理器可提供线程快照。
- 本地兼容性测试只使用 Autoware 的原有源码和安装后的 dflow。正式子模块切换、产品全量构建、ROS Topic 联调和目标平台验证仍在第九步范围内，按约定暂缓。
- 第五章列出的旧 Module、Executor、fifo 和旧 Node 部分启动回滚问题继续保留。根模块类型错误的检查仅拦截无效构造，不改变正常执行循环。
