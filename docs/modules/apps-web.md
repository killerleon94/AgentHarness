# Apps Web — Next.js 前端应用

**路径**: `apps/web/`（npm: `@multica/web`）

Next.js 16 前端应用，使用 App Router。

## 目录结构

```
apps/web/
├── app/                # 路由层
│   ├── (auth)/         # 认证相关路由组
│   ├── (dashboard)/    # 仪表盘路由组
│   └── (landing)/      # 落地页路由组
├── features/           # 特性模块（业务逻辑 + UI）
│   ├── auth/           # 认证（useAuthStore, AuthInitializer）
│   ├── workspace/      # 工作区（useWorkspaceStore, useActorName）
│   ├── issues/         # Issue 管理（useIssueStore, 状态/优先级配置）
│   ├── inbox/          # 收件箱（useInboxStore）
│   ├── realtime/       # WebSocket 连接和同步（WSProvider, useWSEvent）
│   ├── modals/         # 弹窗注册和状态
│   ├── skills/         # Skill 管理
│   └── landing/        # 落地页
├── shared/             # 跨功能工具
│   ├── api/            # API 客户端单例
│   ├── types/          # 类型定义
│   └── logger.ts       # 日志工具
├── components/         # 应用级组件
│   ├── web-providers.tsx    # 根 Provider 组合
│   ├── theme-provider.tsx   # 主题 Provider
│   └── locale-sync.tsx      # 国际化同步
├── test/               # 测试工具
├── public/             # 静态资源
└── next.config.ts      # Next.js 配置
```

## 架构分层

```
app/ (路由层) → features/ (业务逻辑) → shared/ (基础设施)
                              ↓
                      packages/core / packages/ui / packages/views
```

- **`app/`** — 路由文件应保持精简，从 `features/` 导入。布局组件和路由特定 glue 代码保留在此层。
- **`features/`** — 每个特性模块包含自己的 components、hooks、stores、config。
- **`shared/`** — 跨 feature 使用的代码。

## Feature 模块注册表

| Feature | 导出 | 说明 |
|---------|------|------|
| `features/auth/` | `useAuthStore`, `AuthInitializer` | 认证状态管理 |
| `features/workspace/` | `useWorkspaceStore`, `useActorName` | 工作区、成员、Agent |
| `features/issues/` | `useIssueStore`, 图标/选择器/状态/优先级配置 | Issue 管理 |
| `features/inbox/` | `useInboxStore` | 收件箱通知 |
| `features/realtime/` | `WSProvider`, `useWSEvent`, `useRealtimeSync` | WebSocket 实时同步 |
| `features/modals/` | Modal store 和组件 | 弹窗注册表 |
| `features/skills/` | Skill 组件 | Skill 管理 |

## 状态管理

- **Zustand** — 全局客户端状态（按 feature 划分 store）
- **React Context** — 仅用于连接生命周期（`WSProvider`）
- **useState** — 组件级 UI 状态

## 导入路径

- 使用 `@/` 别名映射到 `apps/web/`
- 同一 feature 内使用相对路径
- 跨 feature 或向 shared 使用 `@/`
