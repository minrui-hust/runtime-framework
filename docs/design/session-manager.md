# SessionManager

[返回组件设计索引](../runtime-framework-design.md#3-组件设计索引)

## 1. 职责与目录布局

SessionManager 负责目录创建、进程锁、配置快照和轮转。其他组件通过 `Context::session()` 读取 [Context · 静态信息与状态归属](context.md#2-静态信息与状态归属) 的 SessionInfo。

```text
<session.directory>/<name>/
├── .process.lock              # 托管模式的进程互斥锁（flock）
├── .session_seq               # 单调递增序号
├── current -> 20261213_113000 # 相对路径软链接
├── 20261213_113000/
│   ├── session.json           # Session 元数据（第 4 节）
│   ├── session.lock           # 活动标识（flock，进程存活期间持有）
│   ├── config/                # 启动时创建
│   ├── log/  trace/  monitor/  record/   # 按需创建
└── persistent/                # 按需创建，永不轮转
```

## 2. 创建流程

1. 托管模式：对 `.process.lock` 加 `flock(LOCK_EX|LOCK_NB)`，失败即“同名进程已运行”，退出码 3。独立运行不加进程锁。
2. 读取 `.session_seq`，加 1 后以“写临时文件 + `rename`”方式回写。文件不存在或内容非法时，取现有所有 `session.json` 中 `seq` 最大值 + 1（无则为 1）。
3. Session ID = 本地时间 `YYYYMMDD_HHMMSS`；目录已存在则依次追加 `_1`、`_2`…直到不存在。
4. 创建 Session 目录、`config/`；创建 `session.lock` 并加 `flock(LOCK_EX)`，持有至进程结束。
5. 写 `session.json`（`"end_state": "running"`）。
6. 写配置快照：将补全默认值、解析路径后的生效配置写入 `config/effective.json`。仅在有部署文件时，将原文件逐字节复制为 `config/deploy.json`。参数快照见 [ParameterManager](parameter-manager.md)。
7. 更新 `current`：创建 `current.tmp` 软链接指向新 Session 目录名，再 `rename` 为 `current`。
8. 处理上次异常结束 Session（[session.json 与结束状态](#4-sessionjson-与结束状态)）。
9. 轮转（[轮转](#3-轮转)）。
10. SessionManager 将最终 Session ID 和实际路径一次性写入 Context 的 SessionInfo。路径指向本次会话的真实目录，不经过 `current`。持久化目录位于进程目录下，跨会话保留。

读取 `ctx.session()` 只访问内存。对于按需创建的目录，Runtime 在启用对应输出前安排 SessionManager 创建目录。路径已确定和目录已落盘是两个不同状态。

未校时场景：目录名可能乱序或重复，由第 3 步去重；排序与轮转只依据 `seq`，不依赖目录名或 mtime。

## 3. 轮转

- `session.max_sessions`：默认 10，最小 1，计数包含当前 Session。
- 候选集：`<process_dir>` 下含合法 `session.json` 的子目录。不含 `session.json` 的目录（包括 `persistent`、未知目录）一律不处理。
- 排除：当前 Session；`session.lock` 可被他人持有（`flock(LOCK_EX|LOCK_NB)` 失败）的 Session。
- 按 `seq` 升序删除，直到 Session 总数 ≤ `max_sessions`。删除失败记 WARN 并继续。

## 4. session.json 与结束状态

```json
{
  "seq": 42,
  "session_id": "20261213_113000",
  "runtime_id": "3f1cb144-bedd-4aec-a983-364dcf346c77",
  "process_name": "ad_core",
  "pid": 12345,
  "build_version": "v1.2.0-5-gabc123",
  "mode": "strict",
  "start_time_ns": 1765596600000000000,
  "end_state": "running",
  "end_time_ns": null,
  "exit_code": null
}
```

`mode` 可取 `dev`、`strict` 或 `standalone`。

- 正常结束（[Runtime · 启动与运行流程](runtime.md#2-启动与运行流程) 的步骤 17）：写 `"end_state": "clean"`、`end_time_ns`、`exit_code`。
- 异常识别：候选 Session 中 `"end_state": "running"` 且 `session.lock` 可加锁者，判定为异常结束，改写为 `abnormal`，记 WARN（含 session_id）。
- 所有 JSON 写入采用“临时文件 + `rename`”。

## 5. 独立运行

- `run(Node&)` 在 [Runtime · 启动与运行流程](runtime.md#2-启动与运行流程) 的步骤 3 创建默认 Session，按[创建流程](#2-创建流程)执行，跳过进程锁。模式记为 `standalone`。仅构造 Runtime 不产生目录。
