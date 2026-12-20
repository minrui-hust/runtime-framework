# Runtime Framework 实施计划

设计依据见 [Runtime Framework Design](runtime-framework-design.md)。各组件对外部库的验收要求见 [ParameterManager](design/parameter-manager.md)、[Logger](design/logger.md)、[Tracer](design/tracer.md)、[Monitor](design/monitor.md)。

| WP | 内容 | 章节 | 依赖 | 验收要点 |
| --- | --- | --- | --- | --- |
| WP1 | 构建 `dflow` 和 `dflow_main`，沿用 dflow 现有类型，实现线程标签与 UUID | [工程组织与构建](runtime-framework-design.md#23-工程组织与构建)、[Node · 注册与实例化](design/node.md#3-注册与实例化) | — | 生成 `libdflow.so` 和 `dflow`；默认启动程序无需业务源码即可构建；可选链接的 Node 注册可见 |
| WP2 | 部署 Schema 随版本交付、配置校验与 CLI | [CLI](runtime-framework-design.md#12-cli)、[CFG（JSON 配置）](runtime-framework-design.md#13-cfgjson-配置) | WP1 | 启动和 --check 复用 dflow.schema.json；验证 `thread.nodes` 仅引用已部署实例，拒绝旧版 Node 内嵌线程配置；验证文档示例、默认值补齐、组件占位类型、实例名键、重复键、可选业务配置路径及错误路径；覆盖帮助与版本、互斥选项、缺少必填参数、配置相对路径、按配置加载并列出类型、缺少配置文件时返回 2、校验时加载业务库但不创建实例；错误信息含 JSON 路径 |
| WP3 | 业务库加载、注册与创建迁移 | [Node · 注册与实例化](design/node.md#3-注册与实例化)、[调整注册与创建逻辑](runtime-framework-design.md#42-调整注册与创建逻辑) | WP1 | 跨类别同名可分别创建；同类别冲突拒绝启动；动态、编译期及混合部署共享注册表；缺库、缺依赖、未解析符号及跨库同类重名返回 2，未创建 Session；仅替换配置并新增业务库即可创建新类型；列表排除 Module；转换失败无泄漏 |
| WP4 | `SessionManager` | [SessionManager](design/session-manager.md) | WP1、WP2 | Context 中目录与实际 Session 一致；读取路径不创建目录；同秒重启去重；无有效序号时从 1 开始，否则取已有 `session.lock` 的最大有效序号加一（含活动会话），按序号轮转；活动/未知目录/`persistent` 不删；异常退出后可重启；组合部署同根目录同名冲突退出码 3，不同根目录互不影响；独立运行允许同名并发启动 |
| WP5 | `ThreadManager` | [ThreadManager](design/thread-manager.md) | WP1 | 同名线程按实例精确配置；同一创建线程下对照原生 `std::thread` 验证开发模式未匹配时的继承行为，只配 CPU 时调度策略和优先级保持继承值，严格模式缺配置失败；成功返回可 join 的 `std::thread`；调度属性在业务执行前生效，失败时跳过业务函数、回收新线程并向调用方抛异常；扫描仅对外部线程按 OS 名匹配，首次发现应用首条命中规则；ThreadManager 不创建扫描线程；快照保留未匹配线程、配置错误码及期望和实际属性，未匹配或属性不一致时不告警 |
| WP6 | `Context`、动态状态、同步监听 | [Context](design/context.md) | WP4、WP5 | 按实例名查询的只读引用在 Context 销毁前有效，未知实例名抛出 `std::out_of_range`；同类型不同键互不影响；验证调用线程、回调顺序和并发写入；回调外注销等待在途调用，回调内注销不死锁；TSan 无告警 |
| WP7 | `Runtime`、生命周期、信号、看门狗、退出码、`dflow_main` | [Runtime](design/runtime.md) | WP2–WP6 | 仅构造无目录和线程副作用；两个入口初始化失败均回滚并返回对应退出码；第二个工作线程创建失败时，Node 停止并回收第一个线程，Runtime 有序退出并返回 5；工作线程请求退出不阻塞，run 返回前托管 Node 已销毁；逆序关闭；超时 `_exit(6)`；二次信号；启动中途收到信号 |
| WP8 | Log 集成 | [Runtime · 启动与运行流程](design/runtime.md#2-启动与运行流程)、[Logger](design/logger.md) | WP6 | 启动/退出阶段日志不丢；标签与 TID 正确；运行期改等级立即生效；按大小分文件，旧日志完整保留至所属 Session 被清理 |
| WP9 | Linux Trace 库与集成 | [Linux Trace 库](design/linux-trace.md)、[Tracer](design/tracer.md) | WP6 | 验证名单筛选、按信号名限频、两级队列容量与批次阈值；验证快照独立性、后台 MessagePack 直接编码、仅有 JSON 转换的类型编译失败及超限容器的单条回滚；本地输出位于 `trace/`；验证启动前添加 Sink 时先查重再创建 Worker、运行中增删、慢 Sink 隔离、分路统计和两级队列排空 |
| WP10 | ParameterManager 集成 | [ParameterManager](design/parameter-manager.md) | WP6 | 两种入口均在 Node 初始化前调用 `mount(node)`，验证同类型不同实例的参数包分别挂载在各自的 `node.name()` 下，全部注册后统一加载，验证活动文件存在时忽略默认文件、缺失时复制初始化、两者均缺失时使用代码默认值；非法生效值导致 `load()` 失败，未调用任何 `start()`，退出码 4；未知键 WARN；快照文件内容正确；通过 `param::Root` 的 `get/set/describe` 读写参数及查询元信息，验证调用方串行执行修改与保存，`runtime.param().save()` 只原子替换活动文件，损坏的活动文件不得自动覆盖；重名挂载不覆盖，部分挂载失败、启动失败及正常退出均在 Node 销毁前结束参数访问并调用 `parameter_manager_.fini()`，不卸载，重启使用新进程 |
| WP11 | Monitor 集成 | [Monitor](design/monitor.md) | WP6 | 输出位于 `monitor/`；线程元数据归因与 `node.state` 上报正常；启用漂移检测时验证 `thread.anomaly` 上报与恢复；`detail_on_recording` 联动；刷盘关闭正常 |
| WP12 | 独立运行与端到端集成测试 | [独立运行](runtime-framework-design.md#112-独立运行) | WP7–WP11 | 借用实例无须注册，返回后由调用者销毁；两种模式下，未重写生命周期接口的 Node 五阶段均返回 true；多层派生类逐级初始化后可访问同一 Runtime；示例配置在 dev/strict 模式均可运行 |
| WP13 | 数据流迁移与回归测试 | [拆分 Node 与 FlowNode](runtime-framework-design.md#41-拆分-node-与-flownode)、[调整执行和停止行为](runtime-framework-design.md#43-调整执行和停止行为)、[构建与迁移验证](runtime-framework-design.md#44-构建与迁移验证) | WP6、WP7 | 普通 Node 无 top 可运行；空闲后投递仍执行；满队列可停止；部分启动失败无残留线程；派生类可自定义驱动 |
