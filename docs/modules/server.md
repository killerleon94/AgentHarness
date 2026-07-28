# Server — Go 后端

**路径**: `server/`

Go 后端是 Multica 的核心服务层，提供 RESTful API、WebSocket 实时通信、任务调度、Agent 执行管理等功能。

## 技术栈

- **路由**: Chi (`github.com/go-chi/chi/v5`)
- **数据库**: PostgreSQL + pgvector (通过 `jackc/pgx` + `sqlc`)
- **实时通信**: `gorilla/websocket`
- **认证**: JWT (HS256)
- **事件系统**: 自研内存事件总线
- **模板引擎**: `bluemonday` (HTML 消毒)
- **邮件**: Resend API
- **文件存储**: 本地文件系统 / AWS S3 / MinIO

## 目录结构

```
server/
├── cmd/                 # 可执行程序入口
│   ├── server/          # HTTP API 服务
│   ├── multica/         # CLI 工具
│   └── migrate/         # 数据库迁移工具
├── internal/            # 内部包
│   ├── auth/            # JWT 认证、Token 生成
│   ├── cli/             # CLI 共享工具（API 客户端、配置管理）
│   ├── crypto/          # AES-GCM 加密
│   ├── daemon/          # 本地 Agent 运行时
│   │   ├── execenv/     # 任务执行环境管理
│   │   ├── repocache/   # Git 仓库缓存
│   │   └── usage/       # Token 用量扫描
│   ├── events/          # 事件总线
│   ├── handler/         # HTTP 请求处理器
│   ├── logger/          # 结构化日志
│   ├── mention/         # Issue 引用扩展
│   ├── middleware/      # HTTP 中间件
│   ├── realtime/        # WebSocket Hub
│   ├── sanitize/        # HTML 消毒
│   ├── service/         # 业务服务（task, email）
│   ├── storage/         # 文件存储抽象
│   └── util/            # 通用工具函数
├── migrations/          # SQL 迁移文件
├── pkg/                 # 可导出的包
│   ├── agent/           # Agent SDK（统一后端接口）
│   ├── db/              # 数据库相关
│   │   ├── queries/     # sqlc SQL 查询
│   │   └── generated/   # sqlc 生成的 Go 代码
│   ├── protocol/        # WebSocket 事件和消息协议
│   ├── redact/          # 敏感信息脱敏
│   └── util/            # 共享工具函数
├── go.mod / go.sum
└── sqlc.yaml
```

## 数据流

```
Browser → REST API (Chi Handlers) → sqlc Queries → PostgreSQL
Browser ← WebSocket ─ Hub.Broadcast() ─ Handlers/TaskService
Agent Daemon ← HTTP ← REST API → TaskService
```
