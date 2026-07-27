# Server Cmd — 可执行程序入口

**路径**: `server/cmd/`

三个独立可执行程序，通过 `go build` 分别在 `server/bin/` 下生成。

## `cmd/server` — HTTP API 服务

主入口 `main.go`:

1. 初始化结构化日志（`slog` + `tint` 彩色输出）
2. 连接 PostgreSQL 数据库
3. 创建事件总线 (`events.Bus`) 和 WebSocket Hub (`realtime.Hub`)
4. 注册事件监听器（订阅者、活动日志、通知）
5. 初始化所有路由（`NewRouter()`）
6. 启动后台 Runtime Sweeper（标记过期 runtime 为离线）
7. 优雅关闭（信号等待 + 10s 超时）

**相关文件**:
| 文件 | 说明 |
|------|------|
| `main.go` | 启动入口，初始化组件 |
| `router.go` | Chi 路由定义，所有 API 端点 |
| `listeners.go` | 基础事件监听器注册 |
| `activity_listeners.go` | 活动日志事件监听 |
| `notification_listeners.go` | 通知事件监听 |
| `subscriber_listeners.go` | 订阅者事件监听 |
| `runtime_sweeper.go` | Runtime 状态清理 |
| `admin_bootstrap.go` | 确保初始管理员用户存在 |

## `cmd/multica` — CLI 工具

`multica` 命令行工具，使用 Cobra 框架。主要子命令：

| 命令 | 文件 | 说明 |
|------|------|------|
| `daemon` | `cmd_daemon.go` | 启动本地 daemon |
| `agent` | `cmd_agent.go` | Agent 管理（create, list, archive） |
| `issue` | `cmd_issue.go` | Issue 管理（create, list, update） |
| `auth` | `cmd_auth.go` | 用户认证（login, logout, whoami） |
| `login` | `cmd_login.go` | 交互式登录 |
| `workspace` | `cmd_workspace.go` | 工作区管理 |
| `project` | `cmd_project.go` | 项目管理 |
| `runtime` | `cmd_runtime.go` | Runtime 管理 |
| `config` | `cmd_config.go` | 本地配置管理 |
| `skill` | `cmd_skill.go` | Skill 管理 |
| `repo` | `cmd_repo.go` | 仓库检出 |
| `run` | `cmd_run.go` | 运行一次 Agent 任务 |
| `ctrl` | `cmd_ctrl.go` | 远程 daemon 控制 |
| `attachment` | `cmd_attachment.go` | 附件管理 |
| `update` | `cmd_update.go` | 自更新 |
| `version` | `cmd_version.go` | 版本信息 |

## `cmd/migrate` — 数据库迁移

基于 `server/migrations/` 目录下的 SQL 文件进行数据库迁移：
- `make migrate-up` — 执行所有待迁移
- `make migrate-down` — 回滚上一次迁移

迁移文件命名: `NNN_description.up.sql` / `NNN_description.down.sql`
