# Linux Trace 库设计

[组件设计索引](../runtime-framework-design.md#3-组件设计索引) · [dflow 接入](tracer.md)

## 1. 对外接口

### 使用约束

| 范围 | 调用方约定 |
| --- | --- |
| 进程生命周期 | 每个进程只允许成功初始化一次。`init()` 成功后才能采集。调用 `fini()` 前停止新采集并等待在途调用返回，关闭后不能重新初始化。 |
| 信号命名 | 同一调用点可传入不同实例的信号名。需要独立记录和限频的信号使用不同名称，例如 `front/imu` 和 `rear/imu`。 |
| 名称生命周期 | 线程缓存用 `std::string` 持有名称，支持临时拼接的字符串。名称只需在本次查找期间有效。 |
| 线程归属 | 同一信号只由一个线程采集。不同信号可以在不同线程并发采集。 |
| 数据所有权 | 传入的数据必须能生成独立快照。含引用或借用内存的对象须先转为自持有的值，见[数据快照与类型擦除](#34-数据快照与类型擦除)。 |
| 重入 | 采集表达式不得重入 Tracer。序列化函数、Sink 方法及框架调用的用户析构函数不得调用 `init`、`fini`、`addSink`、`removeSink` 或 `Tracer::stat()`，避免与持锁等待的管理线程互相阻塞。 |

同一线程内，同名信号共用限频状态。框架不检查线程归属，跨线程使用同名信号会分别限频。每个线程缓存见过的信号名，避免把帧号、时间戳等持续变化的值拼入名称。

### 1.1 业务采集接口

`<trace/trace.h>` 提供采集宏 `TRACE(name, data)`，无返回值。

- 总开关关闭时直接返回，不求值 `name` 和 `data`。启用时按完整信号名匹配，空名称跳过。
- 采集间隔由[启动配置](#14-启动配置)中的 `items.<name>.interval_ms` 指定，缺省或为零时不限频。
- 首次符合采集范围的调用立即放行。之后仅在调用时检查间隔，不启动定时器或补采。
- 信号未启用或间隔未到时，不求值 `data`。放行后在调用线程求值一次并生成[快照](#34-数据快照与类型擦除)。
- `data` 求值抛出的异常由调用方处理，框架不捕获，也不计入 `dropped`。

框架在选中后、求值 `data` 前自动记录采集时间。需要保留传感器测量时间等业务时间时，由业务对象自行携带。

业务条件由调用方用外层 `if` 判断。

业务类型可在同一命名空间定义 `serialize`。每次调用须写出一个完整的 MessagePack 值。需要保留字段名时使用 `ar.map`。

```cpp
struct Position { double x, y, z; };

template<class Archive>
void serialize(Archive& ar, Position& p) {
    ar.map(msgpack::kv("x", p.x), msgpack::kv("y", p.y), msgpack::kv("z", p.z));
}
```

整数、布尔、`float`、`double`、`std::string`、`std::array`、`std::vector` 可直接编码。其他内置 STL 适配如下。

| 类型 | MessagePack 编码 |
| --- | --- |
| `std::pair`、`std::tuple` | 按元素顺序编码为数组，空元组写成空数组 |
| `std::map`、`std::unordered_map` | `std::string` 键写成 map，其他键沿用键值对数组 `[[key, value], …]`，兼容现有 JSON 解码器。无序容器不保证输出顺序 |

STL 数组或映射的元素数超过 `UINT32_MAX` 时，编码器在写入容器头前拒绝该记录，保留同批其他记录，`dropped` 加一。其他容器由业务侧按需提供适配。采集数据只使用 MessagePack。仅提供 `to_json` 或 `adl_serializer` 的类型无法通过编译，业务侧需自行实现 `serialize` 或 `save`。直接编码的 `double` 保持 64 位，业务 map 的字段顺序和浮点压缩后的字节数不作为兼容性要求。

### 1.2 Tracer 管理接口

`<trace/trace.h>` 暴露一个进程级单例。主程序或 `dflow::Tracer` 管理其生命周期，所有业务线程通过同一个实例采集。

```cpp
namespace trace {
using Stamp = std::int64_t;

class ISink;

struct SinkStatistics {
    std::size_t dropped_batches;
    std::size_t write_errors;
};

struct Statistics {
    std::size_t dropped;
    std::size_t queue_capacity;
    std::size_t queue_depth;
    std::size_t queue_hwm;
    std::map<std::string, SinkStatistics> sinks;
};

class Tracer {
 public:
    static Tracer& getInstance();
    Tracer(const Tracer&) = delete;
    Tracer& operator=(const Tracer&) = delete;

    bool init(const nlohmann::json& cfg);
    void fini() noexcept;
    Statistics stat() const;

    bool addSink(std::unique_ptr<ISink> sink);
    bool removeSink(const std::string& name);

 private:
    Tracer() = default;
    ~Tracer();
};
}  // namespace trace
```

| 管理接口 | 调用约定 |
| --- | --- |
| `getInstance()` | 返回共享库中唯一的实例。首次获取不启动线程 |
| `init(cfg)` | 校验配置。启用时先启动各 Sink 工作线程，再启动 Tracer 线程。关闭采集时成功返回，不启动线程。每个进程只允许成功初始化一次，此后即使已调用 `fini()`，再次初始化也返回 `false` |
| `addSink(sink)` | 接管已可用的实例。初始化前登记实例，不启动线程。配置关闭采集时拒绝新增。运行时由 Tracer 线程处理请求，工作线程启动且注册成功后才返回 `true`。空指针、空名称、重名或线程启动失败返回 `false` |
| `removeSink(name)` | 停止向该实例投递，等待其已接收的批次处理完毕，回收线程并销毁实例后返回 `true`。名称不存在返回 `false` |
| `stat()` | 返回当前运行的统计快照。第一级队列深度和高水位按事件统计，丢弃量按采集记录统计。第二级按当前注册的 Sink 汇总丢弃批次和写入错误，见[统计信息](#38-统计信息) |
| `fini()` | 停止接收，依次排空两级队列，回收线程并销毁所有 Sink。未启动时也释放预先添加的实例。可重复调用 |

成功初始化后调用 `fini()`，此后 `init()`、`addSink()` 和 `removeSink()` 均返回 `false`，重复调用 `fini()` 直接返回。`stat()` 保留累计 `dropped`，队列容量、深度和高水位均为零，`sinks` 为空。首次成功初始化前调用 `fini()` 只清理预注册的 Sink，仍可初始化。

运行中可并发采集不同信号、查询统计和增删 Sink。增删的分发顺序和等待条件见[Sink 管理](#32-sink-管理)。

### 1.3 Sink 接口

```cpp
namespace trace {
class ISink {
 public:
    explicit ISink(const std::string& name);
    virtual ~ISink() = default;
    const std::string& name() const;

    virtual bool write(const std::uint8_t* data, std::size_t len) = 0;

 private:
    std::string name_;
};
}  // namespace trace
```

调用方构造具体 Sink，将文件路径、发布器等依赖直接传给构造函数。实例名称在同一个 Tracer 内唯一，由 `ISink` 保存，生命周期内保持不变。调用 `addSink` 时转移所有权，即使添加失败也不返还实例。Tracer 只通过 `ISink` 管理输出，新增类型无需修改 Trace 核心或注册工厂。

- **资源管理**。构造成功即表示资源可用。构造失败由调用方处理。析构函数负责必要的刷新和资源释放，不得抛出异常。框架不要求统一的打开、关闭或刷盘接口。
- **写入契约**。框架为每个实例分配一个工作线程，串行调用该实例的 `write(data, len)`。每次传入一个完整的 MessagePack 数组，`len` 为字节数，缓冲区仅在调用期间有效。完整接收返回 `true`，失败返回 `false`。
- **外部依赖**。`FileSink(name, directory, max_file_size, compress = true)` 在构造时创建首卷，容量参数以字节为单位，见[文件分卷与恢复](#37-filesink)。依赖发布器的扩展在发布器就绪后添加 Sink，在 `removeSink` 成功返回后才可释放发布器。具体 Sink 无需再创建队列和线程。

### 1.4 启动配置

下例为部署 JSON 的 `trace` 对象。所有字段可选，省略 `trace` 等价于 `{}`。调用方取出 `max_file_size_mib` 用于构造本地 FileSink，其余字段传给 `Tracer::init(cfg)`。

```json
{
  "enable": true,
  "include": ["imu_acc", "position", "point_cloud"],
  "exclude": ["point_cloud"],
  "items": {
    "imu_acc": { "interval_ms": 10 },
    "position": { "interval_ms": 100 }
  },
  "queue_capacity": 1024,
  "sink_queue_capacity": 128,
  "batch_size": 16,
  "batch_timeout_ms": 10,
  "max_file_size_mib": 512
}
```

#### 采集范围与间隔

| 字段 | 类型 | 默认值 | 语义 |
| --- | --- | --- | --- |
| `enable` | bool | `true` | 总开关。设为 `false` 即可停采，名单与间隔配置可原样保留 |
| `include` | 字符串数组 | `[]` | 空数组允许全部信号，非空时只允许列出的名称 |
| `exclude` | 字符串数组 | `[]` | 排除所列名称，同时命中两份名单时以排除为准 |
| `items` | 对象 | `{}` | 以信号名为键，单独设置采集间隔，不改变采集范围 |
| `items.<name>.interval_ms` | 非负整数 | `0` | 最小采集间隔，单位为毫秒。零表示不限频。初始化时校验不超过 9223372036854，确保换算为有符号 64 位纳秒时不溢出 |

名称非空、区分大小写，按完整名称匹配。名单顺序不影响结果，不解释通配符。示例只采集 `imu_acc` 和 `position`。临时屏蔽 `position` 时只需把它加入 `exclude`，恢复时将其移出。未在 `items` 中配置的信号仍按名单规则判断。

#### 队列与批次

| 字段 | 默认值 | 单位 | 生效范围 |
| --- | ---: | --- | --- |
| `queue_capacity` | 1024 | 个事件 | 采集记录和 Sink 增删请求共用的第一级队列容量 |
| `sink_queue_capacity` | 128 | 批次 | 每个 Sink 的第二级队列独立使用该容量，运行时新增的 Sink 同样生效 |
| `batch_size` | 16 | 条记录 | 每批记录数上限。设为 1 时每条单独编码 |
| `batch_timeout_ms` | 10 | 毫秒 | 从首条记录进入空批次时计时。到期后不再等待新记录，不因后续记录到达而续期 |

上述四项均为 `1..4294967295` 范围内的整数。`init()` 在转换为 `std::uint32_t` 前校验原值，再将超时转换为 `std::chrono::milliseconds`。容量合法但队列分配失败时按初始化失败回滚。

条数与超时先满足者触发分发，增删 Sink 或退出时也会提前分发非空批次。超时只限制组批时等待新记录的时间。若到期时 Tracer 正在休眠或转换数据，会在下一轮检查时分发，实际输出还受排队、编码和写入耗时影响。队列容量限制元素个数，不保证内存字节数上限。

配置须为对象。未知字段、类型错误、空信号名或超出上述取值范围时 `init` 返回 `false`。字段约束见 [dflow.schema.json](../../dflow.schema.json)。

#### 本地文件输出

`max_file_size_mib` 为正整数，默认 `512`。调用方校验后乘以 1,048,576 换算为字节，结果不得超过 `std::size_t` 的上限。该值按实际写入的字节数控制单卷大小，不限制整个 Session 的总容量。单个批次超过上限时独占一卷。输出目录由调用方指定，dflow 使用当前 Session 的 `trace/`。

### 1.5 使用示例

```cpp
#include <trace/trace.h>
#include <trace/sinks/file_sink.h>

struct Position { double x, y, z; };

template<class Archive>
void serialize(Archive& ar, Position& p) {
    ar.map(msgpack::kv("x", p.x), msgpack::kv("y", p.y), msgpack::kv("z", p.z));
}

// cfg 已通过部署 Schema 校验，按值传入以便取出 FileSink 配置。
int run(nlohmann::json cfg) try {
    constexpr std::size_t MiB = 1024 * 1024;
    const auto limit = cfg.value("max_file_size_mib", std::uint64_t{512});
    if (!limit || limit > std::numeric_limits<std::size_t>::max() / MiB) return 1;
    cfg.erase("max_file_size_mib");

    auto& tracer = trace::Tracer::getInstance();
    if (cfg.value("enable", true)) {
        auto file = std::make_unique<trace::FileSink>("local", "./trace", limit * MiB);
        if (!tracer.addSink(std::move(file))) return 1;
    }

    if (!tracer.init(cfg)) return 1;
    const Position pos{1, 2, 3};
    TRACE("position", pos);
    TRACE("imu_acc", 9.81);
    tracer.fini();
    return 0;
} catch (const std::exception&) {
    return 1;
}
```

## 2. 总体设计

### 2.1 设计思路

Tracer 线程将记录逐条写入 MessagePack 缓冲区，分发前补齐数组头，再将编码后的 `Batch` 分发给各个 Sink。各 Sink 的工作线程共享这份只读数据，独立完成输出。

沿用 Autoware `common::DataTracer` 的组批方式，每条记录使用固定三元素数组，采集频率统一按时间间隔控制。输出层参考 Middleware MCU Trace 的 `ISink`，将 ROS 发布和录包留给上层扩展。为使业务线程只承担筛选和快照开销，在出队后用 msgpack 直接编码业务数据。基于 MCU 的 msgpack 实现，类型萃取和容器均使用 C++17 标准库。STL 适配统一放在 `msgpack/serialize.h`，定长类型共用 `serialize`，动态容器分别实现 `save/load`，`std::string_view` 仅支持写入。

参考 g3log 的两级线程模型，框架为每个 Sink 管理独立的有界队列和工作线程。这样文件写入和 ROS 发布可以并行，任一路变慢时，另一路仍能接收新批次。

| 实现 | 业务线程入队前 | 队列元素 | 消费线程 |
| --- | --- | --- | --- |
| Autoware DataTracer | 筛选，构造完整 JSON 记录 | `shared_ptr<json>` | 组批并编码 MessagePack，发布 ROS 消息或写 bag |
| Middleware MCU Trace | 计算长度、从池中分配 packet、编码单条 MessagePack | 已编码的 packet 指针 | 逐个写 Sink，归还 packet |
| Linux Trace | 筛选，保存名称、时间戳和数据副本 | 携带 `Record` 或 `SinkOperation` 的 `Event` | 将快照逐条编码到同一批次，分别投递给各 Sink 工作线程 |

### 2.2 数据流与线程模型

以文件和 ROS 两路输出为例，框架创建一个 Tracer 线程和两个 Sink 工作线程。每增加一个 Sink，就增加一条批次队列和一个工作线程。

```mermaid
flowchart TD
    subgraph App["业务线程"]
        Call["TRACE(name, data)"] --> Check{"信号启用且满足采集间隔？"}
        Check -->|否| Skip["返回，不求值 data"]
        Check -->|是| Snapshot["记录时间戳，求值 data 并保存快照"]
    end
    Snapshot -->|Record| FIFO["第一级事件队列（Event）"]
    Manager["管理调用方"] -->|SinkOperation| FIFO
    FIFO --> Dispatch
    subgraph Worker["Tracer 线程"]
        Dispatch{"Event 类型"} -->|Record| HasSink{"有 Sink？"}
        HasSink -->|否| Drop["丢弃记录并计数"]
        HasSink -->|是| Convert["从快照读取业务数据"]
        Dispatch -->|SinkOperation| Flush["先向原有 Sink 分发当前非空批次"]
        Flush --> Op{"操作类型"}
        Op -->|AddSink| Add["查重，创建并启动 SinkWorker，注册成功后应答"]
        Op -->|RemoveSink| Remove["移出 Sink"]
        Convert --> Group["直接追加 MessagePack 记录"]
        Group --> Encode["达到条数或超时后补齐数组头，以只读方式分发 Batch"]
    end
    Encode -->|BatchPtr| FQ["文件批次队列"]
    Encode -->|BatchPtr| RQ["ROS 批次队列"]
    FQ --> File["文件工作线程 · FileSink.write"]
    RQ --> ROS["ROS 工作线程 · Ros2Sink.write"]
```

Tracer 线程按第一级队列的顺序处理数据和增删请求。遇到增删请求时，先将当前非空批次分发给原有 Sink，再更新接收者。退出时也会分发剩余记录。

两条批次队列中的 `BatchPtr` 指向同一份 `Batch`，最后一个引用释放时回收缓冲区。每个 Sink 按自己的队列顺序写入。某一路队列满时，仅该路丢弃新批次，Tracer 继续向其他 Sink 分发。

### 2.3 类关系图及职责

```mermaid
classDiagram
    TraceItem --> Tracer : 持有引用并提交记录
    Tracer *-- "0..1" Queue : 事件队列
    Queue ..> Event : 第一级元素
    SinkWorker *-- "0..1" Queue : 批次队列
    Queue ..> Batch : 第二级共享引用
    Event ..> Record : 数据
    Event ..> SinkOperation : 管理
    SinkOperation ..> AddSink : 添加
    AddSink *-- "1" ISink : 待注册实例
    SinkOperation ..> RemoveSink : 移除
    Record *-- Value
    Value <|-- ValueT
    Value ..> Batch : 写入业务数据
    Tracer *-- "0..*" SinkWorker : 按名称索引
    SinkWorker *-- "1" ISink
    Tracer ..> Batch : 消费线程组批
    SinkWorker --> Batch : 共享只读批次
    ISink <|-- FileSink
```

| 类型 | 职责 |
| --- | --- |
| `Tracer` | 管理采集策略、队列、消费线程及所有 Sink 的生命周期 |
| `TraceItem` | 按信号名存放在线程局部表中，持有 Tracer 引用，负责限频、记录时间和提交数据 |
| `Queue<T>` | 两级共用的有界 FIFO 模板，每个实例独立管理存储和互斥锁 |
| `Event` | 第一级队列的元素，表示采集记录 `Record` 或管理操作 `SinkOperation` |
| `SinkOperation` | 表示添加请求 `AddSink` 或移除请求 `RemoveSink`，各自保留独立的参数和返回类型 |
| `Record` | 保存信号名、采集时间和数据快照 |
| `Value`、`ValueT<T>` | `Value` 提供统一的序列化接口，`ValueT<T>` 保存具体类型的数据 |
| `Batch` | 在 Tracer 消费线程内逐条编码、回滚失败的追加并补齐数组头 |
| `BatchPtr` | 指向封装后的只读批次，各个 SinkWorker 共享同一份数据 |
| `SinkWorker` | 框架内部对象，独占一个 Sink、一个有界队列和一个写入线程，维护该实例的统计计数 |
| `ISink`、`FileSink` | 定义二进制输出接口，文件实现负责路径和文件资源 |

业务类型无需继承 `dflow::Data`。日志级别、源码位置和 g3log 镜像属于 `LogTracer`，不进入 Tracer 的事件队列。

## 3. 详细设计

以下各节按职责列出 `Tracer` 的成员声明，与[管理接口](#12-tracer-管理接口)共同构成类定义。`Record` 和 `Value` 定义在内部头文件中，先于 `Tracer` 声明。

### 3.1 Tracer 单例与生命周期

`getInstance()` 在共享库源文件中定义，返回函数局部静态实例。`initialized_` 记录本进程是否曾成功初始化，成功后不再重置。`enabled_` 由 `init()` 根据启动配置 `enable` 赋值，运行期间只读。调用方保证初始化和关闭不与采集并发，因此使用普通 `bool`。

```cpp
private:
    mutable std::mutex management_mutex_;
    bool initialized_ = false;
    bool enabled_ = false;
    std::thread worker_;
```

`management_mutex_` 串行化 `init`、`fini`、`addSink`、`removeSink` 和 `stat`。管理调用方持锁直到操作完成，包括等待增删结果和回收线程。Tracer 线程和 Sink 工作线程不获取这把锁。运行期间事件队列和采集配置的生命周期固定，`TRACE()` 不获取管理锁。筛选和限频均不加锁，放行后仅在提交记录时获取队列锁。

**初始化**

1. 若本进程已成功初始化过，直接返回 `false`，保留当前状态。
2. 校验配置，设置 `enabled_`，保存启动配置供[信号首次采集时读取](#33-采集控制)，重置统计计数。
3. 若启用采集，创建事件队列，依次启动已添加的 Sink 工作线程和 Tracer 线程。若关闭采集，跳过此步，保留已添加的 Sink。
4. 置 `initialized_ = true`，返回 `true`。

配置校验或资源初始化失败时，停止并回收已启动的线程，释放队列并清空 `workers_`，恢复未初始化状态并返回 `false`。

**关闭**。`fini` 按数据流方向退出，避免尾批丢失。

1. 调用方已停止采集并等待在途调用返回。`fini()` 持管理锁，置 `enabled_=false`。
2. 未启动线程时直接清空 `workers_`，保留 `initialized_` 原值后返回。否则调用事件队列的 `close()`。Tracer 线程在下一轮检查队列状态，排空事件队列并分发尾批后退出。管理线程等待其退出。
3. 先对所有 `SinkWorker` 调用 `stop()`，让各路并行排空队列，再逐个调用 `join()`。清空 `workers_` 以销毁 Sink，释放事件队列和启动配置，保留 `initialized_=true`。关闭期间仍遵循有界队列的投递规则，已接收的批次全部处理完才退出。

管理接口持锁检查状态。`initialized_ && !enabled_` 时拒绝添加，只允许移除仍在表中的预注册实例。关闭后注册表已清空，增删均返回 `false`，无需新增状态。

### 3.2 Sink 管理

**Tracer 线程决定向谁投递，SinkWorker 线程负责实际写入。** 增删请求和采集记录共用第一级 FIFO。运行期间只有 Tracer 线程修改分发集合。

#### 工作线程与批次队列

```cpp
using BatchPtr = std::shared_ptr<const Batch>;

class SinkWorker {
 public:
    explicit SinkWorker(std::unique_ptr<ISink> sink);
    ~SinkWorker() noexcept;
    bool start(std::size_t capacity);
    bool push(const BatchPtr& batch);
    SinkStatistics stat() const noexcept;
    void stop();
    void join();

 private:
    void consume();
    std::unique_ptr<ISink> sink_;
    std::thread thread_;
    std::unique_ptr<Queue<BatchPtr>> queue_;
    std::atomic<std::size_t> dropped_batches_{0};
    std::atomic<std::size_t> write_errors_{0};
};
```

- `push()` 调用 `queue_->push(BatchPtr{batch})`，复制一份共享指针交给队列，不等待空位。底层返回 `Success` 时才返回 `true`，否则（含投递异常）丢弃本路新批次、计数并返回 `false`，Tracer 继续投递下一路。`start` 在启动线程前按 `sink_queue_capacity` 创建独立的[有界队列](#35-事件队列与后台消费)。
- `consume` 通过 `pop` 取出批次，在队列锁外调用 `sink_->write(batch->data(), batch->written())`。返回 `false` 或抛出异常时只记录本路错误，不重试，继续处理下一批。返回 `Empty` 时休眠 1 ms 后重试，返回 `Closed` 时退出。
- `stop()` 关闭批次队列，不等待线程退出。队列尚未创建或已关闭时直接返回。
- `join()` 仅在 `thread_.joinable()` 时等待线程排空队列并退出。两者均允许所有者重复调用。
- `~SinkWorker() noexcept` 依次调用 `stop()` 和 `join()` 兜底，确保工作线程退出后才销毁 `sink_` 和队列。Worker 由其他线程回收，禁止工作线程等待自身。

#### 添加与移除

以下为 `Tracer` 的私有声明。

```cpp
private:
    struct AddSink {
        std::unique_ptr<ISink> sink;
        std::promise<bool> done;
    };
    struct RemoveSink {
        std::string name;
        std::promise<std::unique_ptr<SinkWorker>> done;
    };
    using SinkOperation = std::variant<AddSink, RemoveSink>;

    std::unordered_map<std::string, std::unique_ptr<SinkWorker>> workers_;
```

`workers_` 是唯一的 Sink 注册表，以 `ISink::name()` 为键。注册表不保证不同 Sink 之间的投递顺序，每个 Sink 内部仍按 FIFO 写入。

- **启动前**，管理调用方持管理锁直接操作 `workers_`。添加时先查重，再创建未启动的 `SinkWorker` 并插入表中，工作线程由 `init()` 启动。移除时按名称删除，未找到返回 `false`。若初始化后配置关闭采集，只允许移除。
- **运行中**，只有 Tracer 线程修改 `workers_`，负责重名检查、插入、移除和遍历分发。`stat()` 可按[统计信息](#38-统计信息)的约定并发读取注册表。管理调用方只校验空指针和空名称，通过队列提交请求。
- **关闭时**，管理调用方等待 Tracer 线程退出后再接管 `workers_`，按第 3.1 节排空并回收线程。

管理调用方持有 `management_mutex_`，同一时间最多有一个增删请求。取得 `done.get_future()` 后，`enqueueOperation` 将请求移入一个 `Event`。若 `push` 返回 `Full`，调用方休眠 1 ms 后重试同一事件，保留其中的资源和 promise。请求没有入队优先权，持续满载时可能一直等待。入队成功后等待 future，若返回 `Closed` 则回收资源并返回 `false`。

| 操作 | 管理调用方 | Tracer 线程 |
| --- | --- | --- |
| 添加 | 将 `ISink` 的所有权移入 `AddSink`，提交请求并等待布尔结果 | 先分发当前批次，再按下述流程注册新 Sink |
| 移除 | 提交名称。若 future 返回空指针则返回 `false`，否则对移出的 Worker 依次调用 `stop()` 和 `join()`，销毁后返回 `true` | 先分发当前批次，再按名称查找。未找到时返回空指针，找到时移出 Worker 并删除表项，通过 promise 移交所有权 |

**运行时添加**。Tracer 线程从第一级 FIFO 取出请求并释放队列锁后，向原有 Sink 分发当前非空批次，随后执行以下步骤。

1. 读取 `sink->name()` 并查询 `workers_`。若重名，销毁传入的 Sink，返回 `false`，不创建 Worker 或线程。
2. 保存名称，将 `sink` 移交给新建的 `SinkWorker`，调用 `start(sink_queue_capacity_)`。
3. 启动成功后将 Worker 按名称注册到 `workers_`，再调用 `done.set_value(true)`。新 Sink 从下一批开始接收数据。

创建、启动或注册失败时，Tracer 线程先停止并回收已启动的新线程，释放新实例，再调用 `done.set_value(false)`。注册完成前由局部 `unique_ptr` 持有 Worker，原有输出保持不变。

**移除时由管理调用方等待慢 Sink 排空。** Tracer 线程不等待该 Sink 的 I/O，其他 Sink 仍能接收后续数据。此时其他增删、关闭和统计查询都要等待管理锁。若某个 `write` 长时间不返回，对应的 `removeSink` 和全局 `fini` 仍会等待，具体 Sink 应为可能阻塞的外部操作设置合理超时。

请求构造或入队失败时，调用方释放未移交的资源并返回 `false`，不等待 future。请求入队后，Tracer 线程逐个捕获请求处理异常，每个 promise 必须恰好完成一次。添加失败按上述流程回滚并应答 `false`。移除失败应答空指针，原 Worker 保持注册。移出成功后直接通过 promise 移交所有权。前一批分发失败也必须继续处理当前请求。

**动态增删 Sink 只改变分发目标，不改变采集开关或限频状态。** 移除最后一个 Sink 后，事件队列和 Tracer 线程继续运行。符合采集条件的 `TRACE` 仍会求值、生成快照并入队。重新加入的 Sink 只接收排在添加请求之后的记录。

#### 分发边界

下表假设各路队列有空位。每次增删前都先封装并投递当前批次，数据归属由第一级入队顺序决定。

| FIFO 顺序 | 文件队列收到 | ROS 队列收到 |
| --- | --- | --- |
| A → 添加 ROS | A | — |
| B → 移除 ROS | B | B |
| C → 退出 | C | — |

### 3.3 采集控制

**每个线程按信号名缓存 `TraceItem`。** 总开关关闭时跳过查表。启用时用当前名称查找，命中时只需一次哈希表查询。首次遇到该名称时读取启动配置并插入表项。查表、插入和更新 `last` 均无需加锁，放行后入队仍使用队列锁。

例如两个 IMU 实例在同一线程交替执行 `TRACE(name_, getAcc())`。当 `name_` 分别为 `front/imu` 和 `rear/imu` 时，两者使用独立的启用状态、间隔和上次放行时间。

以下成员补充到 `Tracer` 类中。宏需要访问的成员放在 `public` 区域，业务代码只调用 `TRACE`。

```cpp
public:
    struct TraceItem {
        Tracer& tracer;
        std::string_view name;
        bool enabled;
        std::int64_t interval_ns;
        std::optional<Stamp> last;

        bool shouldTrace();

        template<class T> void submit(T&& data) const noexcept;
    };

    bool enabled() const noexcept { return enabled_; }
    TraceItem& getItem(const std::string& name);
    TraceItem& getItem(std::string_view name);
    TraceItem& getItem(const char* name) { return getItem(std::string(name)); }

private:
    TraceItem createItem(const std::string& name);
    nlohmann::json config_;
```

#### 核心代码

`init(cfg)` 保存校验后的配置，运行期间只读。`getItem()` 定义在 `trace/tracer.cpp`，让主程序与动态库通过同一入口访问线程局部表。哈希表持有名称，`TraceItem::name` 引用插入后的键，扩容不影响引用。被过滤的名称也缓存。复用 `std::string` 时命中无需构造临时字符串，字面量和 `std::string_view` 会先转换为 `std::string`，长名称可能产生堆分配。名称转换、建表或插入时的内存分配异常不在采集框架内恢复。

`shouldTrace()` 读取一次系统时间。首次采集、达到间隔或当前时间早于 `last` 时放行，并用当前时间更新 `last`。不限频时每次都更新。`submit()` 直接将 `last` 复制到 `Record::stamp`，无需再次读时钟。组批超时仍使用单调时钟。

```cpp
#define TRACE(signal, data)                                                  \
    do {                                                                     \
        static auto& trace_instance_ = ::trace::Tracer::getInstance();        \
        if (!trace_instance_.enabled()) break;                               \
        auto& trace_item_ = trace_instance_.getItem((signal));                \
        if (trace_item_.shouldTrace()) trace_item_.submit((data));           \
    } while (false)

namespace trace {
bool Tracer::TraceItem::shouldTrace() {
    if (!enabled) return false;
    using namespace std::chrono;
    const Stamp now = duration_cast<nanoseconds>(
        system_clock::now().time_since_epoch()).count();
    if (last && now >= *last && now - *last < interval_ns) return false;
    last = now;
    return true;
}

Tracer::TraceItem& Tracer::getItem(std::string_view name) {
    return getItem(std::string(name));
}

Tracer::TraceItem& Tracer::getItem(const std::string& name) {
    static thread_local std::unordered_map<std::string, TraceItem> items;
    auto it = items.find(name);
    if (it == items.end()) {
        it = items.emplace(name, createItem(name)).first;
        it->second.name = it->first;
    }
    return it->second;
}

Tracer::TraceItem Tracer::createItem(const std::string& name) {
    TraceItem item{*this, {}, false, 0, std::nullopt};
    if (name.empty()) return item;

    const auto allow = config_.find("include");
    const auto deny = config_.find("exclude");
    if (allow != config_.end() && !allow->empty() &&
        std::find(allow->begin(), allow->end(), name) == allow->end())
        return item;
    if (deny != config_.end() &&
        std::find(deny->begin(), deny->end(), name) != deny->end())
        return item;

    item.enabled = true;
    if (auto items = config_.find("items"); items != config_.end()) {
        if (auto it = items->find(name); it != items->end()) {
            item.interval_ns = it->value("interval_ms", std::int64_t{0}) * 1'000'000;
        }
    }
    return item;
}

template<class T>
void Tracer::TraceItem::submit(T&& data) const noexcept {
    try {
        using U = std::remove_reference_t<T>;
        using V = std::decay_t<T>;
        std::unique_ptr<Value> value;
        if constexpr (std::is_array_v<U> &&
                      (std::is_same_v<V, char*> || std::is_same_v<V, const char*>)) {
            constexpr auto N = std::extent_v<U>;
            const auto len = data[N - 1] == '\0' ? N - 1 : N;
            value = std::make_unique<ValueT<std::string>>(std::string(data, len));
        } else if constexpr (std::is_same_v<V, std::string_view>) {
            value = std::make_unique<ValueT<std::string>>(std::string(data));
        } else {
            static_assert(!std::is_pointer_v<V> && !std::is_array_v<U>,
                          "TRACE requires an owning value");
            value = std::make_unique<ValueT<V>>(std::forward<T>(data));
        }
        if (!tracer.enqueue(Record{std::string(name), *last, std::move(value)})) {
            tracer.dropped_.fetch_add(1, std::memory_order_relaxed);
        }
    } catch (...) {
        tracer.dropped_.fetch_add(1, std::memory_order_relaxed);
    }
}
}  // namespace trace
```

以 `TRACE("position", getPose())` 为例，总开关关闭、信号被过滤或间隔未到时，宏跳过提交，`getPose()` 不执行。放行后先记录系统时间，再在调用线程执行一次 `getPose()`，将结果直接传给 `submit()`。左值复制，右值可移动。入队时 `Record` 持有名称副本，后台序列化不依赖生产线程的名称存储。

`getPose()` 在进入 `submit()` 前求值，异常直接传给调用方。`submit()` 内部的快照构造失败、入队异常或队满均计一次丢弃。上述情况均不回退放行时间。

### 3.4 数据快照与类型擦除

```cpp
struct Value {
    virtual ~Value() = default;
    virtual bool pack(Batch& batch) const = 0;
};

template<class T>
struct ValueT final : Value {
    template<class U>
    explicit ValueT(U&& value) : data(std::forward<U>(value)) {}

    bool pack(Batch& batch) const override {
        return msgpack::pack(batch, data);
    }

    T data;
};

struct Record {
    std::string name;
    Stamp stamp;
    std::unique_ptr<Value> data;
};
```

调用方实例化 `ValueT<T>`，构造时只保存值。Tracer 线程通过 `Value::pack` 调用具体类型的编码函数。`Batch` 本身实现 msgpack 输出流，`write()` 直接追加到批次缓冲区，`written()` 返回已写字节数。禁止将业务回调、局部引用或借用缓冲区直接放进队列。

| 现有调用中的数据 | 快照要求 |
| --- | --- |
| 标量、`std::vector`、按值持有位姿的 `loc::TUMPose` | 复制值。回调返回的临时对象可移入快照 |
| 字符串字面量、`char[N]` 和 `const char[N]` | 按数组长度复制为 `std::string`，只去掉末尾的一个 `\0`，保留内嵌的 `\0`。数组未全部填入有效数据时，传入 `std::string_view(buf, len)` 指定有效长度 |
| `std::string_view` | 按视图长度复制为 `std::string`。其他裸指针和数组须先转换为拥有数据的类型 |
| Eigen 表达式、映射或含引用成员的结构体 | 调用方先物化。复制表达式对象仍可能引用原数据，模板无法通用地识别这种借用关系 |

例如 Autoware 定位模块在采集点传入 `imu_meas->acc.transpose()`。原实现当场转 JSON，迁移到异步转换后必须在调用期间取得矩阵值。以下调用只采集加速度。

```cpp
TRACE("imu_acc_meas", imu_meas->acc.transpose().eval());
```

若还要按测量时间对齐，应把测量时间和加速度一起保存到拥有数据的业务结构体中，再将该结构体传给 `TRACE`。

### 3.5 事件队列与后台消费

#### 两级共用的有界队列

`Queue<T>` 在 `trace/queue.h` 中实现，采用预分配环形缓冲区和 `std::mutex`，只依赖 C++17 标准库。第一级由多个业务线程和管理调用方写入，Tracer 线程读取。每个第二级队列由 Tracer 线程写入，对应的 Sink 工作线程读取。

```cpp
template<class T>
class Queue {
 public:
    enum class Result { Success, Full, Empty, Closed };
    struct Stats { std::size_t capacity, depth, high_watermark; };

    explicit Queue(std::size_t capacity);
    Result push(T&& item);
    Result pop(T& out);
    void close();
    Stats stats() const;

 private:
    std::vector<std::optional<T>> slots_;
    std::size_t head_ = 0, tail_ = 0;
    std::size_t depth_ = 0, peak_ = 0;
    bool closed_ = false;
    mutable std::mutex mutex_;
};
```

- **存储**。容量必须大于零。构造时分配 `capacity` 个环形槽位，所有元素按入队顺序出队。`depth_` 表示已占用槽位数。
- **等待方式**。两级队列共用同一实现。获取互斥锁后只检查当前状态，不等待空位或数据。休眠和重试由调用方在锁外处理。
- **入队**。已关闭时返回 `Closed`，队满时返回 `Full`，两种情况均不移动实参。成功时移动构造元素，更新深度和高水位，返回 `Success`。
- **出队**。有元素时移出队首、清空槽位并递减深度，返回 `Success`。空队列返回 `Empty`，已关闭且为空时返回 `Closed`。失败时保持输出不变。调用方在下次出队前释放上一项，避免在锁内析构业务数据。
- **元素类型**。`T` 须支持无异常移动构造和移动赋值，无需支持复制。
- **关闭**。`close()` 在锁内置 `closed_`，拒绝新元素。已入队元素可继续取出，排空后返回 `Closed`。允许重复关闭，所有使用者退出后才能销毁队列。
- **统计**。`stats()` 在锁内读取容量、深度和高水位。序列化、Sink 写入和管理请求处理均在队列锁外执行。

#### 第一级事件队列

```cpp
private:
    using Event = std::variant<Record, SinkOperation>;
    bool enqueue(Record&& record);
    bool enqueueOperation(SinkOperation&& op);
    void consume();
    std::unique_ptr<Queue<Event>> queue_;
    std::size_t sink_queue_capacity_;
```

队列容量和批次阈值取自[启动配置](#14-启动配置)。第一级容量、深度和高水位按事件统计，`Record` 和 `SinkOperation` 各占一个槽位。第二级按批次统计，统一通过 `SinkWorker::push()` 投递。

**入队**。`enqueue` 将 `Record` 包装为 `Event`，调用 `push(std::move(event))`，仅在返回 `Success` 时返回 `true`。队满时立即丢弃本条记录，由 `TraceItem::submit()` 计数。管理请求由调用方遇满重试，队列无需识别事件类型。

**后台消费流程**

1. 每轮先检查非空批次的单调时钟截止时间，已到期则分发，再调用 `pop(event)`。返回 `Empty` 时保留未到期批次，休眠 1 ms 后重新检查。返回 `Closed` 时分发尾批并退出。连续有数据时不休眠。
2. 返回 `Success` 时按事件类型分派。
   - `Record` 出队时若没有 Sink，直接丢弃该条记录并将 `dropped_` 加一，跳过序列化和组批。否则按需创建批次并调用 `batch->append(record)`。该方法内部调用 `record.data->pack(*this)` 编码 `data` 字段。追加完成后即可释放快照。
   - `SinkOperation` 交给[Sink 管理](#32-sink-管理)处理。先分发当前非空批次，再根据 `AddSink` 或 `RemoveSink` 更新分发集合并通知调用方。
3. 达到 `batch_size_` 条、到期、处理增删请求前或退出时，`writeBatch(batch)` 对非空批次调用 `finish()`，按实际条数原地写入数组头。
4. 将当前批次的可写指针移动到只读的 `BatchPtr`，依次调用各 `SinkWorker::push`。分发结束后释放 Tracer 持有的引用。每路只复制共享指针，不复制批次内容。

**后台异常处理**。在各处理步骤内捕获异常，完成计数或应答后继续消费，避免异常逃出线程入口。

| 失败位置 | 处理方式 |
| --- | --- |
| 单条转换或 MessagePack 追加失败 | `dropped` 加一，保留已入批记录及原截止时间。首条追加成功后才开始计时 |
| 创建新批次失败 | 仅丢弃当前记录，`dropped` 加一，下一条记录到达时重新创建批次 |
| 单路投递或写入 | 仅按第 3.8 节计入该路的丢批数或写入错误数，其他路继续分发 |
| Sink 增删 | 按第 3.2 节回滚并应答，不计入数据丢弃数 |

### 3.6 序列化与数据格式

```cpp
private:
    void writeBatch(std::shared_ptr<Batch>& batch);
    std::size_t batch_size_;
    std::chrono::milliseconds batch_timeout_;
```

`consume()` 在消费线程内持有 `std::shared_ptr<Batch> batch`，收到每批首条记录时调用 `std::make_shared<Batch>(batch_size_)`。首条记录追加成功时设置 `deadline = steady_clock::now() + batch_timeout_`，后续记录不续期。

```cpp
class Batch {
 public:
    explicit Batch(std::size_t limit);
    bool empty() const;
    std::size_t size() const;
    void append(const Record& record);
    void finish() noexcept;
    const std::uint8_t* data() const;

    bool write(const std::uint8_t* data, std::size_t size);
    std::size_t written() const;

 private:
    const std::size_t header_size_;
    std::size_t count_ = 0;
    std::unique_ptr<std::uint8_t[]> bytes_;
    std::size_t capacity_ = 0;
    std::size_t pos_ = 0;
};
```

- **缓冲区**。每批首次追加时分配 4 KiB，`pos_` 指向下次写入位置。空间不足时取当前容量的两倍与本次写入所需总长度中的较大值，一次扩容并复制已写字节。长度溢出或分配失败时回滚当前记录。
- **逐条编码**。首条追加时按批次上限预留 1、3 或 5 字节的 MessagePack 数组头。每条记录写入 `fixarray(3)`（`0x93`），再依次写入名称、采集时间和业务值。业务值直接编码到同一缓冲区。
- **失败回滚**。追加前保存缓冲区长度，完整写入后才增加计数。中途失败时恢复原长度，已入批记录及其截止时间不变。
- **批次封装**。实际条数为 1–15、16–65535、65536 及以上时分别使用 fixarray、array16、array32。短批跨过长度边界时移除多余的头部占位字节。每批只调用一次 `finish()`，封装后保留记录数和字节数组。`size()` 返回记录数，`written()` 返回实际字节数。最后一个引用释放时销毁批次。

每批是一个 MessagePack 数组，每条记录固定为 `[name, stamp, data]`。字段名不写入文件。

| 下标 | 字段 | 含义 |
| --- | --- | --- |
| 0 | `name` | 字符串形式的信号名 |
| 1 | `stamp` | 采集时的系统时间，按 `stamp_ns / 1e9` 计算 Unix 秒。能用 float32 精确表示时写 float32，否则写 float64 |
| 2 | `data` | 一个完整的 MessagePack 值。业务需要测量时间时自行携带 |

`TRACE("event", "takeoff")` 是普通字符串信号，沿用相同的采集和输出规则。

```json
[
  ["position", 123.456, {"x": 1.0, "y": 2.0, "z": 3.0}],
  ["event", 123.457, "takeoff"]
]
```

**读取边界**。旧版五字段 map 的解析器需改为按位置读取，新记录不含 `kind` 和 `version`。压缩卷先逐帧解压。解压后或未压缩卷中，多个数组首尾相接，逐卷使用独立的流式 MessagePack 解码器。异常中断时保留已解出的完整批次，忽略不完整的尾批，下一卷从头解码。现有 MCAP 脚本仍需 ROS 消息封装，不能直接将该文件当作 bag 打开。

### 3.7 FileSink

FileSink 默认在已有的 Sink 工作线程中压缩。每个[MessagePack 批次](#36-序列化与数据格式)独立编码为一个标准 LZ4 Frame（级别 `-4`），连续写入，不加自定义头。用 `LZ4F_compressFrameBound` 估算上限，复用输出缓冲区。`compress=false` 时直接写入原始批次。

```cpp
class FileSink final : public ISink {
 public:
    FileSink(const std::string& name, const std::filesystem::path& directory,
             std::size_t max_file_size, bool compress = true);
    ~FileSink() noexcept override;
    FileSink(const FileSink&) = delete;
    FileSink& operator=(const FileSink&) = delete;
    bool write(const std::uint8_t* data, std::size_t len) override;

 private:
    std::filesystem::path directory_;
    std::size_t max_file_size_;  // 实际文件字节数
    bool compress_;
    std::vector<std::uint8_t> compression_buffer_;
    std::uint64_t next_sequence_ = 1;
    std::size_t current_size_ = 0;
    std::FILE* file_ = nullptr;
    std::chrono::steady_clock::time_point retry_at_{};
};
```

#### 创建与分卷

文件名为 `<Sink 名称>_<序号>_YYYYMMDD_HHMMSS.msgpack[.lz4]`。压缩卷带 `.lz4` 后缀。两种格式共用序号，同一目录下各名称独立编号。序号从 1 开始，至少 6 位，左侧补零。时间取创建该卷时的本地时间。按序号的数值确定分卷顺序，即使同秒切卷或系统时间回拨，顺序也明确。

```text
local_000001_20261219_103015.msgpack.lz4
local_000002_20261219_103015.msgpack
debug_000001_20261219_102958.msgpack
```

FileSink 名称直接用作文件名前缀，不能为空或含有 `/`、NUL。调用方须保证同一目录下同名 FileSink 的生命周期不重叠。构造时即创建首卷，`addSink()` 的重名检查发生在此之后。

1. 构造时校验容量非零，将目录解析为绝对路径并创建缺失的目录。相对路径以进程工作目录为基准。仅扫描目录中名称与当前 Sink 完全一致且符合分卷格式的普通文件，将 `next_sequence_` 设为最大序号加一，无匹配时从 1 开始，然后创建首卷。重新添加 Sink 时同样扫描。构造失败抛出异常，由调用方处理。
2. 首卷、切卷和故障恢复均使用 `next_sequence_` 生成文件名，通过 `std::fopen(path, "wbx")` 独占创建。创建成功后序号加一。遇到 `EEXIST` 时序号加一并重试，其他错误按打开失败处理。已有文件不覆盖、不续写。
3. 每次 `write` 接收一个完整批次。`len` 为实际写入长度，开启压缩时包含完整帧的开销。若当前卷非空，且 `current_size_ >= max_file_size_` 或 `len > max_file_size_ - current_size_`，先关闭当前卷并创建新卷。恰好能放下的批次留在当前卷。空卷直接接收超大批次，下一批再切卷。
4. `std::fwrite(data, 1, len, file_)` 完整写入且流无错误时，累加 `current_size_` 并返回 `true`。每个新卷从零计数。分卷只创建新文件，历史卷随 Session 清理。

#### 刷新与失败恢复

使用标准 I/O 缓冲，仅在关闭文件时刷新并检查 `std::fclose` 的结果。关闭发生在切卷、故障清理或析构时。不逐批刷新，不调用 `fsync`。`write` 成功表示缓冲流已接收数据，异常退出可能丢失未刷新的尾部数据。

| 场景 | 行为 |
| --- | --- |
| 压缩失败、写入不完整、流报错、切卷时关闭或创建失败 | 关闭仍打开的文件并置空句柄，记录错误，将 `retry_at_` 设为单调时钟当前时间加 5 秒。本批返回 `false`，不重试、不再追加到受损文件 |
| 恢复等待期间收到批次 | 直接返回 `false`，不休眠、不尝试打开文件、不重复打印同一故障 |
| 到期后收到下一批 | 创建新卷并写入当前批次。若再次失败，从本次失败起重新等待 5 秒。无新数据时不触发重试 |
| 析构时关闭失败 | 记录错误，不抛出异常，不再创建文件 |

每次 `write` 返回 `false` 由 SinkWorker 累计一次 `write_errors`，包括恢复等待期间跳过的批次。关闭时才发现的缓冲写入错误无法追溯到具体批次，析构错误仅记录诊断信息。

### 3.8 统计信息

```cpp
private:
    std::atomic<std::size_t> dropped_{0};
```

**第一级**。Tracer 持有 `dropped_`，快照失败、入队失败、出队时无 Sink、新批次创建失败、单条转换或编码失败各计一条。事件队列的 `stats()` 提供容量、深度和高水位，无队列时这三项为零。

**第二级**。每个 `SinkWorker` 自行维护两个计数器。它们均从零开始，不计入第一级的 `dropped_`。

| 计数器 | 写入线程 | 递增条件 |
| --- | --- | --- |
| `dropped_batches_` | Tracer 线程 | `SinkWorker::push()` 投递失败或抛出异常，每批加一 |
| `write_errors_` | Sink 工作线程 | `ISink::write()` 返回 `false` 或抛出异常，每次加一 |

递增使用 `fetch_add(1, std::memory_order_relaxed)`，`SinkWorker::stat()` 使用 `load(std::memory_order_relaxed)` 读取计数并按值返回 `SinkStatistics`。查询不清零，各项读数允许来自不同时刻。

**汇总与生命周期**。`Tracer::stat() const` 先取得 `management_mutex_`，读取 `dropped_`，调用事件队列的 `stats()`，再只读遍历 `workers_`，按名称复制各 Worker 的统计。队列仅在 `stats()` 内部短暂持有自己的锁。已移除的 Worker 不再出现在结果中，同名重新添加从零计数。

增删调用方从提交请求前一直持有管理锁，直到 Tracer 线程完成注册表修改并通过 promise 通知，且调用方完成必要的线程回收。因而查询期间注册表和队列的生命周期稳定，Tracer 线程可以同时只读遍历注册表进行分发。采集、序列化、分发、Sink 写入和计数递增均不获取管理锁。

## 4. 工程文件组织

[独立仓库](https://github.com/minrui-hust/trace) 在 `thirdparty/` 中直接包含 msgpack 和 nlohmann/json 的头文件源码。头文件与实现文件同目录。Linux 版只支持一个平台，具体 Sink 直接放在 `trace/sinks/` 下。

```text
CMakeLists.txt
trace/
├── trace.h                 # 对外入口，包含 tracer.h，定义 TRACE 宏
├── tracer.h                # Tracer 声明、统计类型和采集模板
├── tracer.cpp              # 单例、采集项缓存、限频、配置解析、批量编码和分发
├── batch.h                 # Batch 输出流和 BatchPtr 只读共享指针
├── batch.cpp               # 逐条编码、失败回滚、原地补齐批次头
├── record.h                # Record、Value 和 ValueT<T>
├── queue.h                 # 两级共用的有界队列模板
├── sink.h                  # ISink 接口和名称管理
├── sink_worker.h
├── sink_worker.cpp         # 批次投递、独立写入线程和排空退出
└── sinks/
    ├── file_sink.h
    └── file_sink.cpp       # 文件写入、分卷和失败恢复
example/
└── basic_usage.cpp
test/
```

根目录 `CMakeLists.txt` 将核心和 FileSink 编译为同一个 C++17 共享库 `libtrace.so`，私有链接系统 `liblz4`，主程序和用户动态库链接同一份 Trace 库。安装时保留 `trace/` 下的相对路径，提供 `trace.h`、`tracer.h`、`record.h`、`batch.h`、`sink.h`、`sinks/file_sink.h` 及 nlohmann/json 和 msgpack 头文件。`queue.h` 和 `sink_worker.h` 仅供库内部使用。

### 验收与性能评估

| 验证点 | 可观察结果 |
| --- | --- |
| 采集语义 | 用带计数器的 `getPose()` 验证总开关关闭、信号被过滤或间隔未到时调用次数为零。放行时只调用一次，采集时间戳不晚于函数开始时间 |
| 名单筛选 | 空名单允许全部。非空白名单以外的信号、同时命中两份名单的信号都不采集。仅设置 `items` 不会放行被排除的信号 |
| 异常与计数 | `data` 抛出异常时调用方能捕获，记录不入队且 `dropped` 不变。快照构造抛异常、入队抛异常或队满时，调用方正常返回，`dropped` 各增加一次 |
| 线程局部缓存 | 总开关关闭时不求值名称、不查表。启用后同一线程内每个名称只调用一次 `createItem()`，原名称修改或销毁、缓存扩容后，已缓存名称和限频状态仍有效。多个调用点使用同名信号时共享限频状态 |
| 多实例 | 同一线程在同一调用点交替采集两个实例，分别配置不同间隔。验证记录名称、数据、放行次数互不影响。再禁用其中一路，确认仅该路停止求值 |
| 按信号名限频 | 同一信号间隔为 100 ms 时，在 0 ms 和 100 ms 放行，50 ms 跳过。从 100 ms 回拨到 20 ms 时立即放行，下一次从 20 ms 起算。每条记录的时间戳等于放行时的 `last`，不限频时也逐条更新 |
| 有界队列 | 容量为 1 时反复回绕，入队失败仍保留只移动对象的所有权。多生产者并发时已接收元素不重不漏，各生产者内部有序 |
| 空队列轮询 | 两级消费者在空队列休眠后继续处理新数据。未满批次在队空时保留，到期后即使没有新事件也应分发 |
| 读写边界 | 满队列写入返回 `Full`，空队列读取返回 `Empty`。失败时保留输入和输出，重试同一移动对象仍能成功 |
| 队满与关闭 | 填满容量为 1 的队列，确认管理调用方重试、采集立即丢弃。恢复消费后管理请求成功。重复关闭后拒绝写入，按序排空后读取返回 `Closed` |
| 队列与批次 | 设置两级容量分别为 3 条和 1 批，验证两级分别溢出时的计数。批量为 2 时两条立即分发，单条到期分发，空批次不输出 |
| 字符数组 | `"abc"` 保存 3 字节，`"a\0b"` 保存 3 字节，`""` 保存 0 字节。无终止符的 3 字节数组完整保存，不越界读取 |
| 快照 | 暂停消费，提交位姿和物化后的 Eigen 数据，修改或销毁原对象后恢复消费。解码结果仍为原值，`serialize` 或 `save` 在消费线程执行 |
| 编码兼容性 | 固定时间戳和输入，验证三元素数组的字节和顺序，对照独立构造的参考批次，覆盖 15/16、65535/65536 条边界、短尾批、长名称、嵌套结构及二进制值 |
| 输出 | 同批交给两个输出，字节一致。连续写两批，流式解码得到两个数组。逐条验证 `[name, stamp, data]` 的类型和值 |
| 文件压缩 | 逐帧解压并对比原始批次，覆盖连续帧、跨块大批次、按压缩后大小切卷及两种后缀交替续号 |
| 文件分卷 | 验证恰好达到上限、下一批切卷、超大批次独占一卷。同秒切卷、时间回拨及故障恢复后序号递增，同目录不同名称独立编号，重新添加 Sink 从该名称已有最大序号加一开始，同名冲突时跳过且不覆盖旧卷。逐卷解码，确认批次完整且无重复 |
| 文件恢复 | 模拟短写、切卷失败和关闭错误，验证失败批次不重放，5 秒内不重新打开，到期后的首批写入新卷。旧卷尾部不完整不影响新卷读取 |
| 慢输出隔离 | 阻塞 ROS 写入并填满其队列，文件输出继续，只有 ROS 的丢批计数增加。解除阻塞后按序处理已接收批次 |
| 移除与关闭 | 移除阻塞中的 ROS 输出时文件继续接收新批次，直到 ROS 写入返回并排空队列，移除调用才返回。关闭时验证两级队列均已排空 |
| 管理锁隔离 | 两路输出时阻塞一路写入，移除该路期间另一线程仍能采集，另一路持续收到批次。此时并发调用 `Tracer::stat()` 应等待，解除写入阻塞并完成移除后，查询结果不含已移除的 Sink。停止采集并等待所有调用返回后再执行 `fini()` |
| 运行期添加 | 暂停 Tracer 消费，提交添加请求，确认尚未创建 Worker。恢复后验证重名请求不启动线程，成功请求在注册后返回。模拟启动和注册失败，确认无残留线程且已有输出不受影响 |
| 运行期增删 | 顺序提交 A、添加第二个 Sink、B、移除第二个 Sink、C。首个 Sink 收到 A、B、C，第二个仅收到 B。移除返回后释放外部依赖，验证无后续访问 |
| 管理与统计 | 启动前和运行中均拒绝重名，原 Sink 继续输出。移除不存在的名称返回 `false`，成功移除后可重新使用该名称。打开失败不影响已有输出。队满时移除请求等待空位，入队后按 FIFO 处理。并发读取统计不清零 |
| Sink 计数 | 分别模拟队满、写入返回失败和抛异常，验证仅对应 Worker 的计数递增。并发查询和移除时不访问已销毁的 Worker。移除后查询不含该名称，同名重新添加后两个计数均为零 |
| 无 Sink 时采集 | 启用采集但未添加 Sink，或移除最后一个 Sink 后，符合条件的调用仍求值并入队。每条出队记录使 `dropped` 加一，且不调用 `pack()`。添加 Sink 后只分发后续记录 |
| 配置边界 | 四项队列与批次配置分别校验 1 和 4294967295 合法，0、负数、非整数和 4294967296 非法。上限只测校验与时间换算，无需分配超大队列 |
| 后台异常 | 注入单条追加和新批次分配失败，核对丢弃数，后续批次仍能输出。增删请求前的分发失败、请求处理异常均不导致 future 悬挂 |
| 关闭后接口 | 启用和禁用两种配置均验证关闭后初始化与增删返回 false，重复关闭安全，统计保留累计丢弃数，队列各项为零且无 Sink |
| 失败与收尾 | 模拟第二个工作线程启动失败，确认第一个线程已回收。队列满时业务调用返回且丢弃计数增加。关闭时不足一批的数据只写一次。成功初始化后，关闭前后再次调用 `init()` 均返回 `false`，重复关闭安全 |

分别测量禁用、标量和大对象采集的调用延迟、峰值内存、后台吞吐与丢弃率。记录数上限无法限制单个快照的大小。压缩对照使用相同的生产者数量、休眠限速方式、随机种子和默认队列配置。FileSink 写入 `/dev/shm` 的 tmpfs，比较原始输出与 LZ4 的文件大小、后台 CPU、调用 P99 和两级丢弃情况。
