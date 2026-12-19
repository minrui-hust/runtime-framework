# Tracer

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

[Linux Trace 库](linux-trace.md) 可独立使用。进程内所有 Node 和 Module 共享同一个采集实例。每个进程只允许成功初始化一次，关闭后不能重新启动。

`dflow::Tracer` 负责创建本地 FileSink，初始化和关闭 Trace 库。Runtime 按值持有 Tracer，构造时注入 Context 的只读引用。

```cpp
namespace dflow {
class Tracer {
 public:
  explicit Tracer(const Context& ctx);
  bool init(const Config& cfg);
  void fini() noexcept;

 private:
  const Context& ctx_;
};
}  // namespace dflow
```

### 启动与关闭

[Runtime 步骤 7](runtime.md#2-启动与运行流程)在 Node 初始化之前执行。此时 Session 目录已就绪，`dflow::Tracer` 负责创建本地文件输出。

1. 复制部署 JSON 的 `trace` 子对象，缺省使用空对象。取出 `max_file_size_mib`（默认 512），剩余字段作为 [Trace 启动配置](linux-trace.md#14-启动配置) `trace_cfg`。若 `enable=false`，跳过本地文件创建，直接调用 `init(trace_cfg)`，不启动采集线程。
2. 启用时从 `ctx_.getProcessInfo().trace_dir` 取得输出目录 `directory`。检查容量换算不会溢出，将 MiB 换算为字节数 `max_file_size`。
3. 构造 `trace::FileSink("local", directory, max_file_size)`，通过 `addSink` 把实例所有权交给 `trace::Tracer`。构造时创建首卷，失败时由接入层捕获异常并返回 `false`。运行期间的[分卷和失败恢复](linux-trace.md#37-filesink)由 FileSink 负责。
4. 调用 `trace::Tracer::getInstance().init(trace_cfg)`，启动文件写入线程和 Tracer 线程。添加或初始化失败时返回 `false`，Runtime 以退出码 4 回滚。

Runtime 保证初始化和关闭不与 `TRACE()` 并发。正常退出和启动回滚时，Node 在步骤 13 完成最后一次采集，停止采集来源并等待在途调用返回。步骤 14 先关闭 Monitor，确认所有采集调用已结束后再调用 `trace::Tracer::getInstance().fini()`，先排空第一级队列并分发尾批，再等待文件线程写完剩余批次，销毁 FileSink。

## 2. Node 接入

- 同一信号只由一个线程采集。多个实例可在同一调用点传入各自的信号名。名称存储须在线程退出前保持有效且不变，详见[使用约束](linux-trace.md#使用约束)。多个 Node 或线程需要分别采集同类数据时，使用不同的信号名，例如 `front/imu_acc` 和 `rear/imu_acc`。
- Node 和 Module 直接使用库的[业务采集接口](linux-trace.md#11-业务采集接口)。自定义类型（含 `dflow::Data` 派生类）须提供可独立保存的[数据快照](linux-trace.md#34-数据快照与类型擦除)，并实现 MessagePack 的 `serialize` 或 `save`。仅提供 JSON 转换无法通过编译。
- [业务共享库](node.md)保留到进程退出，确保 Node 销毁后，队列中快照的序列化函数和析构函数仍然有效。

### 依赖 Node 的输出

全局停采时扩展跳过输出创建。启用时，扩展 Node 在步骤 9 或 11 取得发布器等依赖后，按[Sink 管理](linux-trace.md#32-sink-管理)的约定自行构造 Sink 并调用 `addSink`。例如 ROS2 扩展可以把发布器直接传给 `Ros2Sink` 的构造函数。Tracer 线程取出添加请求并确认名称唯一后，创建并启动该实例的 `SinkWorker`，注册成功后 `addSink` 才返回 `true`。文件和 ROS 两路共用一个 Tracer 线程，合计三个后台线程。Trace 核心无需链接 ROS2。

步骤 13 中，添加成功的 Node 在销毁依赖前调用 `removeSink(name)` 并等待该路队列排空、线程退出和实例销毁。初始化中途失败时也按此顺序回滚。扩展只移除自己添加的实例，本地文件继续接收其他 Node 的收尾数据。

## 3. 集成验收

验证多个 Node 共用采集实例和筛选规则，不同线程采集不同信号，同一调用点的多个实例按信号名独立限频，本地分卷位于当前 Session 的 `trace/`，文件名符合 `local_<序号>_YYYYMMDD_HHMMSS.msgpack`，扩展输出在依赖就绪后加入、依赖释放前移除。覆盖初始化失败回滚和正常退出，确认 Node 清理期间提交的最后一批数据也能写出。库本身的测试见[验收与性能评估](linux-trace.md#验收与性能评估)。
