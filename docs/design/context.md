# Context

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责、接口与关键成员

一次运行对应一个 Context。它是 Runtime 的数据成员，集中提供四类信息。

| 数据 | 写入方 | 读取方式 |
| --- | --- | --- |
| ProcessInfo | Runtime 在启动时填充 | `ctx.GetProcessInfo()` 返回只读进程名、Runtime ID、构建版本等 |
| SessionInfo | SessionManager 在会话创建成功后填充 | `ctx.session()` 返回只读 Session ID、运行目录、各输出目录及持久化目录 |
| NodeInfo | Runtime 在接入 Node 和状态变化时更新 | `ctx.getAllNodeInfo()` 返回本次运行所有 Node 的线程安全快照，包含实例名、类型、状态、变化时间和最近错误 |
| 动态状态 | 各状态的责任方 | 按类型读取最新值，按需接收变化通知 |

Context 维护动态状态的版本、写入者和待派发变化。Context 保存 Node 状态表，查询返回值不引用 Node 实例。Runtime 负责生命周期编排和状态更新，SessionManager 负责文件系统操作，ThreadManager 负责线程资源。

```cpp
namespace dflow {
// 仅列出服务接口和体现职责、所有权的关键成员。
class Context {
 public:
  const ProcessInfo& GetProcessInfo() const;
  const SessionInfo& session() const;
  std::vector<NodeInfo> getAllNodeInfo() const;
  template<class T> T Get() const;
  template<class T> bool Set(std::string_view owner, T value);

 private:
  ProcessInfo process_info_;
  SessionInfo session_info_;
  std::vector<NodeInfo> node_infos_;
  // 动态状态和订阅的存储结构暂不规定。
};
}  // namespace dflow
```

## 2. 静态信息与状态归属

```cpp
namespace dflow {
enum class RunMode { kDev, kStrict };

struct ProcessInfo {                         // 初始化后只读
  std::string runtime_id;                    // UUIDv4，每次启动唯一
  std::string process_name;
  std::string build_version;                 // 编译期宏 RTF_BUILD_VERSION（git describe）
  RunMode mode;
  pid_t pid;
  int64_t start_time_ns;                     // 启动时间
  std::map<std::string, std::string> extra;  // 扩展元数据，新增字段优先放此处
};

struct SessionInfo {                         // 由 SessionManager 填充，发布后只读
  std::string session_id;                    // 等于 Session 目录名
  std::filesystem::path process_dir;         // <session.directory>/<name>
  std::filesystem::path session_dir;         // <process_dir>/<session_id>
  std::filesystem::path persistent_dir;      // <process_dir>/persistent
  std::filesystem::path config_dir;
  std::filesystem::path log_dir;
  std::filesystem::path trace_dir;
  std::filesystem::path monitor_dir;
  std::filesystem::path record_dir;
};
}  // namespace dflow
```

线程归属与动态状态写入者均使用 Node 实例身份。

Runtime 在 Node 初始化成功后向 Context 登记回调，停止前注销并等待在途调用结束。Monitor 需要录制联动时单独订阅，关闭前解除订阅。

## 3. 动态状态类型

```cpp
struct RecordingState {
  enum class Value { kIdle, kActive };
  Value value = Value::kIdle;
};
RTF_CONTEXT_STATE(RecordingState, "recording_state");  // 必须在全局命名空间、头文件中声明
```

- `RTF_CONTEXT_STATE(T, name)` 特化 `dflow::ContextStateTraits<T>`，提供唯一字符串名。未声明的类型调用 `Get/Set` 编译失败（`static_assert`）。
- `T` 必须可默认构造、可拷贝。建议为小型值类型（≤ 数百字节）。
- 两个不同 C++ 类型使用同一 name：首次访问时检测（`std::type_index` 不一致），记 FATAL 并 `requestShutdown(5, reason)`。
- 约定状态类型（如 `RecordingState`）放在独立的约定头文件 `dflow/states/*.h`，Core 不引用任何具体状态类型。

## 4. 状态读写

| 操作 | 行为 |
| --- | --- |
| `Get<T>()` | 读锁下拷贝返回当前值；从未 `Set` 过则返回 `T{}`。线程安全。 |
| `Set<T>(owner, v)` | 写锁下存储新值（`shared_ptr<const T>`），版本号 +1，将 name 加入待派发集合，唤醒派发线程，**立即返回**。不比较新旧值，每次 `Set` 均产生通知。 |
| 责任方校验 | 某状态首次被 `Set` 时，调用方实例名记为责任方。之后其他身份 `Set` 返回 `false`、不修改值、记 ERROR。 |

## 5. 变化通知

- 每个 `Context` 一个派发线程 `rtf.notify`（受管线程，归属 `shared/runtime`）。
- 派发循环：等待唤醒 → 加锁取走待派发集合（多次 `Set` 自然合并）→ 解锁 → 构造 `ContextChange` → 按监听注册顺序依次调用 `onContextChanged`（在锁外）。
- `ContextChange` 接口：`template<class T> bool Contains() const;`、`const std::vector<std::string>& Names() const;`。不携带值，接收方用 `Get<T>()` 读最新值。
- 监听集合：两种模式下 Runtime 在 `init(Runtime&)` 成功后注册、[Runtime · 关闭顺序](runtime.md#3-关闭顺序) 第 1 步注销；故仅 `Initialized`/`Starting`/`Running` 状态的 Node 收到通知。注册前发生的变化不补发。
- 注销：标记失效；若派发线程正在执行该监听回调，调用方等待其返回。若在派发线程自身内注销（回调中），不等待。
- 回调抛异常：捕获，Node 置 `kError`，`requestShutdown(5, reason)`；继续派发给其余监听者。
- 回调中允许调用 `Set`（产生下一轮通知）。
- 关闭：[Runtime · 启动与运行流程](runtime.md#2-启动与运行流程) 的步骤 15 停止派发线程，丢弃未派发的变化。
