# Server Pkg — 共享 Go 包

**路径**: `server/pkg/`

## Agent SDK (`pkg/agent/`)

统一的 Agent 执行接口，支持多种 CLI 后端：

```go
type Backend interface {
    Execute(ctx context.Context, prompt string, opts ExecOptions) (*Session, error)
}
```

| 文件 | 后端 | 说明 |
|------|------|------|
| `agent.go` | — | Backend 接口定义 + Session/Message/Result 类型 |
| `shared.go` | — | 共享逻辑：检测可用 CLI、查找可执行文件 |
| `opencode.go` | OpenCode CLI | 通过子进程执行 OpenCode 命令 |
| `openclaw.go` | OpenClaw CLI | 通过子进程执行 OpenClaw 命令 |
| `hermes.go` | Hermes CLI | 通过子进程执行 Hermes 命令 |
| `kimi.go` | Kimi CLI | 通过子进程执行 Kimi 命令 |
| `version.go` | — | 各 CLI 版本检测 |

每个后端实现都支持：
- 流式消息输出（text, thinking, tool-use 等）
- 会话恢复（ResumeSessionID）
- 超时控制
- 自定义 System Prompt

## Database (`pkg/db/`)

- `queries/` — sqlc 所需的 SQL 查询文件
- `generated/` — sqlc 自动生成的 Go 代码（请勿手动编辑）
- 数据库 PostgreSQL 17 + pgvector 扩展

生成命令: `make sqlc`（等价于 `cd server && sqlc generate`）

## Protocol (`pkg/protocol/`)

WebSocket 通信协议定义：
- `events.go` — 所有 WS 事件类型常量（issue/comment/agent/task/inbox/workspace/member/subscriber 等）
- `messages.go` — 消息结构体定义

## Redact (`pkg/redact/`)

敏感信息脱敏工具，在 Agent 输出保存到数据库前处理：
- AWS Access Key / Secret Key
- PEM 私钥
- GitHub Token（ghp/gho/ghu/ghs/ghr）
- OpenAI / Anthropic API Key
- Slack Token
- GitLab PAT
- 当前用户的 Home 路径

## Util (`pkg/util/`)

通用工具函数，与 `internal/util/` 互补。
