# Context

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责、接口与关键成员

Runtime 持有 Context。按 Spec S04.1，Context 提供三类属性。

| 属性类别 | 写入方 | 读取方式 |
| --- | --- | --- |
| 进程公共静态属性 | Runtime 填充进程信息，SessionManager 填充 Session ID 和目录 | `ctx.getProcessInfo()` 返回只读的 `ProcessInfo` |
| Node 实例静态属性 | Runtime 在首个 Node 初始化前登记全部实例 | `ctx.getNodeInfo(name)` 返回实例名、类型和配置路径的只读引用 |
| 进程公共动态属性 | Node | 按 `key` 读取最新值，按需接收变化通知 |

`getNodeInfo(name)` 按实例名查找，名称不存在时抛出 `std::out_of_range`。登记完成后，实例信息不再修改，引用在 Context 销毁前有效。

Context 维护每个 `key` 的状态值、类型和监听器列表。Runtime 负责生命周期编排和状态更新，SessionManager 负责文件系统操作，ThreadManager 负责线程资源。

```cpp
namespace dflow {
// 仅列出服务接口和体现职责、所有权的关键成员。
class Context {
 public:
  const ProcessInfo& getProcessInfo() const;
  const NodeInfo& getNodeInfo(const std::string& name) const;
  using ListenerId = std::uint64_t;
  template<class T> T get(std::string_view key) const;
  template<class T> bool set(std::string_view key, T value);
  template<class T>
  ListenerId listen(std::string_view key, std::function<void(const T&)> callback);
  bool unlisten(ListenerId id);

 private:
  friend class SessionManager;  // 启动时填写会话字段
  ProcessInfo process_info_;
  std::map<std::string, NodeInfo> node_infos_;
  // 动态状态和监听器的存储结构暂不规定。
};
}  // namespace dflow
```

## 2. 静态信息与状态归属

```cpp
namespace dflow {
struct NodeInfo {
  std::string name;
  std::string type;
  std::optional<std::string> config_path;    // 未提供配置文件时为空
};

enum class RunMode { kDev, kStrict };

struct ProcessInfo {                         // 初始化后只读
  std::string runtime_id;                    // UUIDv4，每次启动唯一
  std::string process_name;
  std::string build_version;                 // 编译期宏 RTF_BUILD_VERSION（git describe）
  RunMode mode;
  pid_t pid;
  int64_t start_time_ns;                     // 启动时间
  std::map<std::string, std::string> extra;  // 扩展元数据，新增字段优先放此处

  // SessionManager 在启动时填充以下字段
  std::string session_id;                    // 等于 Session 目录名
  std::filesystem::path process_dir;         // session.directory 解析后的会话根目录
  std::filesystem::path session_dir;         // <process_dir>/<session_id>
  std::filesystem::path config_dir;
  std::filesystem::path log_dir;
  std::filesystem::path trace_dir;
  std::filesystem::path monitor_dir;
  std::filesystem::path record_dir;
};
}  // namespace dflow
```

## 3. 动态状态类型

`key` 在当前 Context 内唯一标识一个变量，`T` 指定值的类型。同一类型可以对应多个独立变量，无需按类型注册。

```cpp
ctx.set("vehicle_speed", 12.5);
ctx.set("target_speed", 15.0);
auto speed = ctx.get<double>("vehicle_speed");
```

- 首次成功的 `set<T>` 或 `listen<T>` 将 `key` 绑定到类型 `T`，直到 Context 销毁。类型冲突时记 FATAL 并调用 `requestShutdown(5, reason)`。读取返回 `T{}`，写入返回 `false`，监听返回无效 ID `0`，原状态不变。
- `T` 必须可默认构造、可拷贝。建议使用小型值类型。业务自定义类型由读写双方约定，Core 无需引用具体类型。

## 4. 状态读写

- `get<T>(key)` 在线程安全的前提下返回当前值的副本。未写入时返回 `T{}`，读取不会创建变量。
- `set<T>(key, value)` 在锁内更新值并取得该键的监听器快照，释放锁后同步执行回调，完成后返回 `true`。每次成功写入都触发回调，即使值未变化。
- Context 保存键名副本。每次写入独立保留本次回调所需的值，直到该轮回调结束。

## 5. 变化通知

```cpp
auto id = ctx.listen<bool>("recording", [this](bool active) {
    updateRecordingState(active);
});
ctx.set("recording", true);  // 回调在当前线程执行
ctx.unlisten(id);
```

- `listen<T>` 只监听指定的 `key`，返回当前 Context 内唯一的非零 ID。注册时不回放已有值。空回调返回 `0`。
- 同一次 `set` 按注册顺序调用仍有效的监听器，传入本次写入的值。引用仅在回调期间有效。不同线程的写入可并发调用同一监听器，不保证跨线程回调顺序。
- 回调应保持轻量。回调内可读取状态或写入其他键，避免循环触发。回调抛异常时记录错误、请求关闭，并继续调用其余监听器。
- Runtime 在调用任何 Node 的 `stop()` 前等待在途回调结束。回调不得等待 Node 生命周期推进，也不得等待依赖停止流程才能完成的操作，例如等待由 `stop()` 唤醒的工作线程退出。
- `unlisten(id)` 使该监听器立即失效，尚未开始的回调跳过。无效或已注销的 ID 返回 `false`。成功注销返回 `true`。在回调外注销时，等待该监听器正在执行的回调结束。在 Context 回调内注销时只标记失效，避免互相等待。
- Node 自行保存 ID，在释放回调依赖的资源前从回调外注销。若在回调内注销，调用方须另行保证对象存活至所有在途调用结束。Runtime 在 [关闭流程](runtime.md#3-关闭顺序) 开始时停止接受新监听和新回调，并等待在途回调结束。
