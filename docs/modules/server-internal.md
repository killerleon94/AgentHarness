# Server Internal — 内部核心包

**路径**: `server/internal/`

## Handler (`internal/handler/`)

HTTP 请求处理器，通过 Chi 路由分发。每个领域一个文件：

| 文件 | 领域 |
|------|------|
| `auth.go` | 用户注册、登录、验证码、密码重置 |
| `issue.go` | Issue CRUD、搜索、批量操作 |
| `comment.go` | 评论 CRUD |
| `agent.go` | Agent CRUD、归档、Skill 绑定 |
| `daemon.go` | Daemon 注册/注销/心跳 |
| `workspace.go` | 工作区管理、成员管理 |
| `project.go` | 项目管理 |
| `file.go` | 文件上传 |
| `inbox.go` | 收件箱管理（通知） |
| `runtime.go` | Agent Runtime 管理 |
| `skill.go` | Skill CRUD、导入 |
| `chat.go` | 聊天会话管理 |
| `group.go` | 群组管理 |
| `group_chat.go` | 群聊消息 |
| `activity.go` | 活动日志 |
| `pin.go` | 固定项管理 |
| `reaction.go` | 评论反应 |
| `issue_reaction.go` | Issue 反应 |
| `subscriber.go` | Issue 订阅管理 |
| `api_key.go` | API Key 管理 |
| `personal_access_token.go` | PAT 管理 |
| `captcha.go` | 验证码生成/验证 |
| `multica.go` | CLI 多渠道处理 |
| `admin_user.go` | 管理员用户管理 |
| `admin_settings.go` | 管理员设置 |
| `admin_workspace.go` | 管理工作区 |
| `admin_import.go` | 批量导入用户 |
| `handler.go` | 基础结构体定义、辅助函数 |

核心结构 `Handler` 包含：
- `Queries` — 数据库查询接口
- `Hub` — WebSocket Hub
- `Bus` — 事件总线
- `TaskService` — 任务调度服务
- `Storage` — 文件存储
- `EmailService` — 邮件服务

## Auth (`internal/auth/`)

JWT 认证系统：
- `jwt.go` — JWT 密钥管理、Token 生成（PAT、Daemon Token）、Token 哈希
- `cloudfront.go` — CloudFront 签名 URL 生成

## Middleware (`internal/middleware/`)

Chi 中间件链：

| 文件 | 说明 |
|------|------|
| `auth.go` | JWT / PAT 验证，设置 X-User-ID/Role |
| `daemon_auth.go` | Daemon Token 验证 |
| `workspace.go` | 工作区成员验证、上下文注入 |
| `group.go` | 群组成员验证 |
| `admin.go` | 管理员权限验证 |
| `request_logger.go` | 请求日志记录 |
| `cloudfront.go` | CloudFront Cookie 刷新 |

## Realtime (`internal/realtime/`)

WebSocket 实时通信系统：
- `Hub` — 按 workspace 和 group 管理连接房间
- `Client` — 单个 WebSocket 连接，带用户/工作区身份
- `InboundHandler` — 入站消息处理回调（由 handler 层注入）
- 支持 PAT 和 JWT 两种 ws 连接认证方式
- 广播：工作区广播、群组广播、全局广播（daemon 事件）

## Events (`internal/events/`)

轻量级进程内同步事件总线：
- `Bus` — 同步发布-订阅
- 支持事件类型订阅和全局订阅
- 事件包含：Type, WorkspaceID, ActorType, ActorID, Payload
- 单个处理器 panic 不影响其他处理器

## Service (`internal/service/`)

| 文件 | 说明 |
|------|------|
| `task.go` | 任务生命周期管理：入队 → 认领 → 启动 → 进度 → 完成/失败。支持 Agent 间委托（最多 10 层），自动同步 Issue 状态，广播 WS 事件 |
| `email.go` | 邮件服务，通过 Resend API 发送验证码 |

## Daemon (`internal/daemon/`)

本地 Agent 运行时代理：
- 轮询服务器获取待处理任务
- 管理多个工作区和 Runtime
- 子模块：
  - `execenv/` — 每个任务创建隔离的执行环境（目录、上下文文件、CLAUDE.md）
  - `repocache/` — Git 仓库缓存管理
  - `usage/` — 本地 CLI 日志 Token 用量扫描（支持 Claude Code、Codex CLI、Kimi CLI）
- 支持自动更新（下载最新二进制并重启）

## 其他内部模块

| 模块 | 文件 | 说明 |
|------|------|------|
| Logger | `logger/logger.go` | 基于 `slog` + `tint` 彩色格式化输出，支持 LOG_LEVEL 环境变量 |
| Mention | `mention/expand.go` | 将 Issue 引用（如 `MUL-117`）扩展为 Mention 链接 |
| Sanitize | `sanitize/html.go` | 基于 `bluemonday` 的 HTML 消毒，白名单策略 |
| Crypto | `crypto/encrypt.go` | AES-256-GCM 加密/解密 |
| Storage | `storage/` | 文件存储接口及实现（LocalStorage / S3Storage） |
| Util | `util/pgx.go` | pgx 类型转换工具 |
