# Packages Core — 共享业务逻辑

**路径**: `packages/core/`（npm: `@multica/core`）

核心业务逻辑层，提供 API 客户端、状态管理、类型定义等跨 feature 共享能力。

## 架构

```
@multica/core
├── api/        # API 通信
├── types/      # 类型定义
├── auth/       # 认证逻辑
├── workspace/  # 工作区数据层
├── issues/     # Issue 数据层
├── inbox/      # 收件箱数据层
├── chat/       # 聊天数据层
├── runtimes/   # Runtime 数据层
├── projects/   # 项目数据层
├── groups/     # 群组数据层
├── pins/       # 固定项数据层
├── modals/     # 弹窗状态
├── navigation/ # 导航状态
├── realtime/   # WebSocket 事件
├── admin/      # 管理后台数据
├── hooks/      # 共享 Hooks
├── constants/  # 常量
├── i18n/       # 国际化
└── platform/   # 平台适配
```

## 核心模块

### API 客户端 (`api/`)

| 文件 | 说明 |
|------|------|
| `client.ts` | REST API 客户端，封装 fetch，自动附加 auth token 和 workspace header |
| `ws-client.ts` | WebSocket 客户端，自动重连、心跳、事件分发 |
| `provider-keys.ts` | AI 提供商 API Key 管理 |

每个领域子模块（issues, workspace, inbox, chat, runtimes, projects, groups, pins）提供 `queries.ts` 和 `mutations.ts`，封装该领域的 API 请求（基于 TanStack Query）。

### 类型定义 (`types/`)

Domain 类型定义：Issue、Agent、Workspace、Member、Comment、Reaction、Task、InboxItem、Project、Pin、Group、Chat 等，以及 WebSocket 事件类型。

### 状态管理 (`stores/`)

基于 Zustand 的全局状态：

| Store | 文件 | 说明 |
|-------|------|------|
| Auth | `auth/index.ts` | 用户认证状态（user, token, session） |
| Workspace | `workspace/index.ts` | 工作区、成员、Agent 列表 |
| Issues | `issues/stores/` | Issue 列表、视图状态、筛选、排序 |
| Inbox | `inbox/index.ts` | 收件箱通知 |
| Modals | `modals/index.ts` | 弹窗注册和状态 |

### 其他

| 模块 | 说明 |
|------|------|
| `realtime/` | WebSocket 事件 Hook 和同步逻辑 |
| `hooks/` | 跨功能共享 Hook |
| `provider.tsx` | 根 Provider（Context 注入） |
| `query-client.ts` | TanStack Query 客户端配置 |
| `logger.ts` | 前端日志工具 |
| `navigation/` | 导航状态管理 |
| `admin/` | 管理后台 API 查询 |
| `platform/` | 平台适配层 |
| `i18n/` | 国际化支持 |
| `constants/` | 项目常量 |

## 关键规则

- Store 不能调用 `useRouter` 或 React Hooks
- 跨 store 读使用 `useOtherStore.getState()`
- 依赖方向：`workspace` → `auth`, `realtime` → `auth`, `issues` → `workspace`
