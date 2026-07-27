# Multica 项目模块概览

Multica 是一个 AI-native 的任务管理平台，后端使用 Go，前端使用 Next.js。项目采用 monorepo 结构，通过 pnpm 和 Turborepo 管理。

## 顶层模块

| 模块 | 路径 | 说明 |
|------|------|------|
| Server | `server/` | Go 后端，包含 HTTP API、WebSocket、认证、任务调度、Agent 管理等 |
| Web App | `apps/web/` | Next.js 16 前端应用，面向用户的主要交互界面 |
| Desktop App | `apps/desktop/` | Electron 桌面客户端 |
| Docs App | `apps/docs/` | 基于 Fumadocs 的文档站点 |
| Core Package | `packages/core/` | 共享业务逻辑层（状态管理、API 客户端、类型定义） |
| UI Package | `packages/ui/` | 共享 UI 组件库（基于 shadcn + Base UI） |
| Views Package | `packages/views/` | 共享视图层组件（业务呈现组件） |
| E2E | `e2e/` | Playwright 端到端测试 |
| Scripts | `scripts/` | 开发运维脚本 |
| Docker | `docker/` | Docker 部署相关文件 |

## 模块间依赖关系

```
apps/web ──→ packages/core ──→ server (Go API)
apps/web ──→ packages/ui
apps/web ──→ packages/views ──→ packages/core, packages/ui
apps/desktop → packages/core, packages/ui, packages/views
```

浏览器端通过 `ApiClient (REST)` 和 `WSClient (WebSocket)` 与 Go 后端通信。
