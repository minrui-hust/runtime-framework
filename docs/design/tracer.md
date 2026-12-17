# Tracer

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与运行约定

Tracer 只负责进程级 Trace 库的初始化和关闭。Runtime 按值持有 Tracer，构造时注入 Context 的只读引用。部署配置保留 `"trace": {}`，当前无配置项，供后续扩展。

```cpp
namespace dflow {
class Tracer {
 public:
  explicit Tracer(const Context& ctx) : ctx_(ctx) {}

  bool init(const Config& cfg);
  void fini() noexcept;

 private:
  const Context& ctx_;
};
}  // namespace dflow
```

- `init`（[Runtime 步骤 7](runtime.md#2-启动与运行流程)）：从 `ctx_.getProcessInfo().trace_dir` 获取本地输出目录，初始化 Trace 库。失败时清理已申请的资源并返回 `false`。
- `fini`（步骤 14）：所有 Node 清理完成后，停止采集、刷盘并关闭 Trace 库。

Trace 库默认采集全部信号，包括运行中新注册的信号。业务 Node 直接调用 Trace 库注册信号、写入数据。只有上层 Node（如 `trace_ctrl`）显式修改采集策略时，采集范围才会改变。信号查询、筛选、启停和 Sink 管理均由上层 Node 直接调用 Trace 库原生接口完成。

## 2. 外部库验收要求

- 进程内共享信号空间，支持多线程并发写入。每条记录包含信号名、结构化数值和统一时间戳。
- 支持查询已注册信号及元信息，按信号名或前缀动态启停采集。
- 支持指定本地输出目录、显式刷盘和关闭。支持追加、替换或关闭 Sink。
