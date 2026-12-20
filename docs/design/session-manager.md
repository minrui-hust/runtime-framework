# SessionManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与目录布局

`session.directory` 直接作为会话根目录，默认 `./runtime`，不追加进程名。相对路径以部署文件所在目录为基准。

```text
<session.directory>/
├── .process.lock
├── current -> 20261213_113000
└── 20261213_113000/
    ├── config/                         # 启动时创建
    └── log/  trace/  monitor/  record/  # 按需创建
```

### 1.1 类设计

按[类关系图](../runtime-framework-design.md#22-类关系图)，Runtime 构造 SessionManager 时注入同一个 Context。构造阶段只绑定引用。

```cpp
namespace dflow {
class SessionManager {
 public:
  explicit SessionManager(Context& ctx) : ctx_(ctx) {}
  ~SessionManager() noexcept;
  SessionManager(const SessionManager&) = delete;
  SessionManager& operator=(const SessionManager&) = delete;

  bool init(const Config& cfg, const std::optional<std::string>& original = std::nullopt);
  void fini() noexcept;

 private:
  Context& ctx_;  // 非拥有引用
  int process_lock_fd_ = -1;
};
}  // namespace dflow
```

- `init` 在 `initComponents()` 中创建会话，失败时释放已取得的进程锁并返回 `false`，Runtime 返回退出码 `3`。
- `fini` 在 `finiComponents()` 末尾释放进程锁，可重复调用。析构时兜底调用。

## 2. 创建流程

`SessionManager::init()` 先填写进程名、运行模式、构建版本、PID、启动时间和 Runtime UUID，再创建会话。

1. 确保根目录存在，对 `.process.lock` 获取非阻塞排他锁（`flock(LOCK_EX | LOCK_NB)`），持有至 Runtime 关闭。同一根目录只允许一个实例运行，锁冲突时启动失败，退出码为 `3`。
2. 按本地时间 `YYYYMMDD_HHMMSS` 创建目录，目录名即 Session ID。重名时依次追加 `_1`、`_2` 等后缀。
3. 创建 `config/`。其余输出目录由对应组件按需创建。将补全默认值、解析路径后的配置写入 `config/effective.json`。有部署文件时，将原文件原样复制为 `config/deploy.json`。
4. 创建指向本次目录名的相对软链接，通过 `rename` 原子替换 `current`，再执行轮转。
5. SessionManager 将 Session ID 和真实目录路径写入 `ctx_.process_info_` 的会话字段。其他组件通过 `ctx.getProcessInfo()` 只读访问 [ProcessInfo](context.md#2-静态信息与状态归属)。

若本次目录已创建但 `current` 尚未更新，初始化失败时仅尝试删除本次未完成的目录。更新成功后，即使后续组件启动失败，也保留该 Session 供排查。

## 3. 轮转

- `session.max_sessions` 默认 10，最小 1，包含当前 Session。
- 只统计根目录下符合 Session 命名规则的真实子目录。始终保留当前 Session，从最旧的历史 Session 开始清理，直至数量不超过上限。删除失败时继续处理其余目录。此时日志尚未初始化，不记录轮转告警。
- **待确认**：是否按目录名中的时间和数字后缀排序。系统时间回拨时，该顺序可能与启动顺序不一致。

## 4. 独立运行

`run(std::move(node))` 沿用构造时的 `session` 配置，缺省时采用默认值，沿用相同的加锁、创建和轮转流程。仅构造 Runtime 不创建目录。
