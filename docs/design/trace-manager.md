# TraceManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

[Linux Trace 库](linux-trace.md) 可独立使用。进程内所有 Node 和 Module 共享同一个采集实例。每个进程只允许成功初始化一次，关闭后不能重新启动。

`dflow::TraceManager` 负责创建本地 FileSink，初始化和关闭 Trace 库。Runtime 按值持有 TraceManager，构造时注入 Context 的只读引用。

```cpp
namespace dflow {
class TraceManager {
 public:
  explicit TraceManager(const Context& ctx);
  bool init(const Config& cfg);
  void fini() noexcept;

 private:
  const Context& ctx_;
};
}  // namespace dflow
```

### 启动与关闭

[Runtime 初始化组件](runtime.md#2-启动与运行流程)时先启动 LogManager，再启动 TraceManager。此时 Session 目录已就绪，`dflow::TraceManager` 负责创建本地文件输出。

1. 复制部署 JSON 的 `trace` 子对象，缺省使用空对象。取出 `max_file_size_mib`（默认 512），剩余字段作为 [Trace 启动配置](linux-trace.md#14-启动配置) `trace_cfg`。若 `enable=false`，跳过本地文件创建，直接调用 `init(trace_cfg)`，不启动采集线程。
2. 启用时从 `ctx_.getProcessInfo().trace_dir` 取得输出目录 `directory`。检查容量换算不会溢出，将 MiB 换算为字节数 `max_file_size`。
3. 构造 `trace::FileSink("local", directory, max_file_size)`，通过 `addSink` 把实例所有权交给 `trace::Tracer`。构造时创建首卷，失败时由接入层捕获异常并返回 `false`。运行期间的[分卷和失败恢复](linux-trace.md#37-filesink)由 FileSink 负责。
4. 调用 `trace::Tracer::getInstance().init(trace_cfg)`，启动文件写入线程和 Tracer 线程。添加或初始化失败时返回 `false`，Runtime 返回退出码 4。若后续组件初始化失败，Runtime 在 `finiComponents()` 中关闭采集。

Runtime 保证初始化和关闭不与 `TRACE_DATA`、`TRACE_EVENT` 并发。正常退出和启动回滚时，Node 在 `destroyNodes()` 中完成最后一次采集，停止采集来源并等待在途调用返回。`finiComponents()` 先关闭 Monitor，确认所有采集调用已结束后再调用 `trace::Tracer::getInstance().fini()`，先排空第一级队列并分发尾批，再等待文件线程写完剩余批次，销毁 FileSink。

## 2. Node 接入

- 同名信号在线程内共享限频状态，跨线程独立限频。多个实例可在同一调用点传入各自的信号名。线程缓存持有名称副本，支持临时字符串，详见[使用约束](linux-trace.md#使用约束)。多个 Node 或线程需要分别采集同类数据时，使用不同的信号名，例如 `front/imu_acc` 和 `rear/imu_acc`。
- Node 和 Module 直接使用库的[业务采集接口](linux-trace.md#11-业务采集接口)，用 `TRACE_DATA` 采集数据，用 `TRACE_EVENT` 记录事件。自定义类型（含 `dflow::Data` 派生类）须提供可独立保存的[数据快照](linux-trace.md#34-数据快照与类型擦除)，并实现 MessagePack 的 `serialize` 或 `save`。仅提供 JSON 转换无法通过编译。
- [业务共享库](node.md)保留到进程退出，确保 Node 销毁后，队列中快照的序列化函数和析构函数仍然有效。

### 扩展 Sink

启用采集时，扩展 Node 在依赖就绪后调用 [`addSink()`](linux-trace.md#32-sink-管理)。注册成功后，Trace 持有 Sink。

- 借用 Node 资源的 Sink，Node 在释放资源前须成功调用 `removeSink(name)`，启动回滚时同样适用。移除失败由 Node 重试或终止进程。
- 独立持有依赖资源的 Sink 可交由 Trace 在 `fini()` 时销毁。

## 3. 集成验收

验证多个 Node 共用采集实例和筛选规则，不同线程采集不同信号，同一调用点的多个实例按信号名独立限频，本地分卷位于当前 Session 的 `trace/`，文件名符合 `local_<序号>_YYYYMMDD_HHMMSS.msgpack.lz4`，借用资源的 Sink 在资源释放前移除，独立持有资源的 Sink 可随 Trace 关闭。覆盖初始化失败回滚和正常退出，确认 Node 清理期间提交的最后一批数据也能写出。库本身的测试见[验收与性能评估](linux-trace.md#验收与性能评估)。
