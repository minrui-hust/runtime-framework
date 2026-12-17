# SessionManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与目录布局

SessionManager 负责组合部署的进程互斥、Session 目录创建、配置快照、`current` 更新和轮转。其他组件通过 `ctx.getProcessInfo()` 读取 [ProcessInfo](context.md#2-静态信息与状态归属) 中的目录。

```text
<session.directory>/<name>/
├── .process.lock              # 组合部署的进程互斥锁（flock）
├── current -> 20261213_113000 # 相对路径软链接
├── 20261213_113000/
│   ├── session.lock           # 保存轮转序号，持锁表示会话正在使用
│   ├── config/                # 启动时创建
│   ├── log/  trace/  monitor/  record/   # 按需创建
└── persistent/                # 按需创建，永不轮转
```

## 2. 创建流程

1. 组合部署对进程目录下的 `.process.lock` 获取非阻塞排他锁（`flock(LOCK_EX | LOCK_NB)`），持有至 Runtime 关闭。同名进程使用同一会话根目录时，第二个实例启动失败，退出码为 `3`。根目录或进程名不同则互不影响。
2. 按[轮转](#3-轮转)的目录筛选规则扫描已有 Session（含活动会话），读取各 `session.lock` 中的序号。取最大有效序号加一作为本次轮转序号，无有效序号时从 1 开始。
3. 按本地时间 `YYYYMMDD_HHMMSS` 创建 Session 目录，以目录名为 Session ID。重名时依次追加 `_1`、`_2` 等后缀。
4. 创建 `session.lock`，加排他锁并写入本次轮转序号。持锁至 Runtime 关闭。
5. 创建 `config/`，将补全默认值、解析路径后的配置写入 `config/effective.json`。有部署文件时，将原文件逐字节复制为 `config/deploy.json`。参数快照见 [ParameterManager](parameter-manager.md)。
6. 创建指向本次目录名的临时软链接，通过 `rename` 原子替换 `current`，再执行[轮转](#3-轮转)。
7. 将 Session ID 和实际路径写入 Context 的 `ProcessInfo`。路径指向真实目录，不经过 `current`。持久化目录位于进程目录下，跨会话保留。

为避免并发启动时分配重复序号或相互干扰，两种模式在步骤 2–6 期间对进程目录短暂加排他锁，完成后立即释放。

读取 `ctx.getProcessInfo()` 只访问内存。Runtime 在启用对应输出前安排 SessionManager 按需创建目录。

## 3. 轮转

- `session.max_sessions` 默认 10，最小 1，包含当前 Session。
- 只统计进程目录下符合 Session 命名规则、且 `session.lock` 含有效序号的真实子目录。跳过软链接、`persistent/` 和未知目录。
- 按序号从小到大清理，直到数量不超过上限。跳过当前 Session。删除其他目录前须取得其 `session.lock` 的非阻塞排他锁，并持有至删除完成。无法加锁时跳过，删除失败时记 WARN 并继续。
- 活动会话过多时允许暂时超限，下次启动再清理。

## 4. 独立运行

`run(Node&)` 在 [Runtime 启动流程](runtime.md#2-启动与运行流程)的步骤 3 创建默认 Session。独立运行跳过 `.process.lock`，允许多个同名实例并行运行。仅构造 Runtime 不产生目录。
