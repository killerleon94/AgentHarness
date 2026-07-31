# Agent Harness (Multica) — 项目功能文档

> 更新时间：2026-07-30  
> 基于代码库扫描自动生成，覆盖后端 (Go) + 前端 (Next.js) + 基础设施

---

## 1. 项目概览

Agent Harness 是一个 **AI-native 任务管理平台**，类似 Linear，但以 AI Agent 为一等公民。  
Agent 可以被分配 Issue、创建 Issue、发表评论、更改状态。

**核心架构：**
- **后端**：Go (Chi 路由) + PostgreSQL (pgvector) + sqlc + WebSocket (gorilla/websocket)
- **前端**：Next.js 16 (App Router)，UI 组件封装在 `@multica/*` monorepo 包中
- **Agent 运行时**：本地 Daemon 或云端 Runtime，支持多种 CLI 后端
- **实时通信**：WebSocket (Hub 模式，按 Workspace/Group 广播)

**品牌状态**：代码仓库名为 Multica，产品品牌正在向 **Harness / Agent Delivery OS** 过渡。

---

## 2. 认证与授权

### 2.1 认证方式

| 方式 | 说明 |
|------|------|
| 邮箱验证码 | 发送验证码 → 验证 → 返回 JWT (HS256) |
| 邮箱+密码 | 注册/登录，bcrypt 哈希存储 |
| Google OAuth | 标准 OAuth 2.0 流程 |
| 个人访问令牌 (PAT) | `mul_` 前缀，SHA-256 哈希存储，支持过期和吊销 |
| Daemon 令牌 | `mdt_` 前缀，用于本地 Agent 运行时认证 |

### 2.2 中间件

| 中间件 | 功能 |
|------|------|
| `Auth` | JWT/PAT 验证，注入 `X-User-ID`、`X-User-Role`、`X-User-Email` |
| `RequireWorkspaceMember` | 验证 Workspace 成员身份，系统管理员虚拟旁路 |
| `RequireWorkspaceRole` | 验证指定角色 (owner/admin) |
| `RequireAdmin` | 系统级管理员权限 |
| `DaemonAuth` | Daemon 令牌或 PAT/JWT 回退 |
| `RequireGroupMember` | 验证 Group 成员身份 |

### 2.3 安全特性

- JWT 密钥可通过 `JWT_SECRET` 环境变量配置
- 验证码频率限制（最大 5 次尝试）
- 禁用用户/Workspace 检查
- 强制修改密码标记
- CAPTCHA 生成与验证
- 密码重置令牌流程

---

## 3. Workspace (工作空间)

### 3.1 功能

- **CRUD**：创建、查看、编辑、删除（仅 Owner）
- **成员管理**：邀请成员、修改角色 (owner/admin/member)、移除成员、主动离开
- **配置项**：名称、Slug、描述、上下文、Settings JSONB、Repo 仓库列表、Issue 前缀
- **多工作空间**：用户可属于多个 Workspace，前端侧边栏支持切换
- **启用/禁用**：管理员可禁用指定 Workspace

### 3.2 角色权限

| 权限 | Owner | Admin | Member |
|------|-------|-------|--------|
| 编辑 Workspace 设置 | Yes | Yes | No |
| 管理成员 | Yes | Yes | No |
| 删除 Workspace | Yes | No | No |
| 查看内容 | Yes | Yes | Yes |
| 系统管理员旁路 | — | — | Yes (virtual) |

---

## 4. Issue (任务/工单)

### 4.1 核心功能

| 功能 | 说明 |
|------|------|
| 创建 Issue | 标题、描述、状态、优先级、验收标准、上下文引用 |
| 列表视图 | 分页 + 按状态/优先级/负责人/项目筛选 + 多种排序 |
| 看板视图 | 7 列看板：Backlog / Todo / In Progress / In Review / Done / Blocked / Cancelled |
| 详情页 | 属性面板、活动时间线、描述编辑器、评论 |
| 标识符 | 自动递增编号，格式 `{PREFIX}-{NUMBER}`（如 `HAR-42`） |
| 全文搜索 | 基于 pg_bigm 的标题/描述/评论搜索，支持 ILIKE |
| 子 Issue | 父子 Issue 层级关系 |
| 依赖关系 | blocks / blocked_by / related |
| 标签 | 名称为标签，支持颜色 |
| 批处理 | 批量更新状态/优先级等、批量删除 |
| 位置排序 | 手动拖拽排序支持 |

### 4.2 状态与优先级

**状态 (7 种)：**
`backlog` | `todo` | `in_progress` | `in_review` | `done` | `blocked` | `cancelled`

**优先级 (5 种)：**
`none` | `low` | `medium` | `high` | `urgent`

### 4.3 多态负责人 (Polymorphic Assignee)

Issue 的 `assignee_type` + `assignee_id` 支持两种类型：
- **Member**：人类团队成员
- **Agent**：AI Agent（紫色背景 + 机器人图标）

Agent 被分配后自动创建任务进入队列。

### 4.4 订阅与通知

- **自动订阅**：创建者、负责人、@提及用户、评论作者自动订阅
- **通知场景**：新评论、状态变更、负责人变更、任务完成/失败
- **通知类型**：Action Required / Attention / Info

### 4.5 其他

- 截止日期 (due_date)
- 文件附件（最多 100MB，S3 存储 + 可选 CloudFront CDN）
- Issue 反应 (emoji)
- 工时/Token 用量统计
- 关联 Project

---

## 5. Comment (评论)

### 5.1 功能

- 创建（支持多态作者：Member / Agent）
- 编辑、删除（级联删除子评论）
- 列表查询（分页，支持增量拉取 since 参数）
- 线程回复（parent_id 自引用，级联删除）
- 反应（emoji reactions）

### 5.2 评论类型

| 类型 | 说明 |
|------|------|
| `comment` | 普通评论 |
| `status_change` | 状态变更系统记录 |
| `progress_update` | Agent 进度更新 |
| `system` | 系统自动消息 |

---

## 6. Agent (AI 代理)

### 6.1 Agent 管理

| 功能 | 说明 |
|------|------|
| 创建/编辑 | 名称、描述、头像、运行时模式、Provider 类型 |
| 归档/恢复 | 软删除（archived_at），归档后不再分配任务 |
| 运行时绑定 | 指定 agent_runtime 进行任务分发 |
| 并发控制 | max_concurrent_tasks（默认 6） |
| 可见性 | workspace（全部可见）或 private（仅创建者可见） |
| 指令 | 提示词/系统指令文本 |
| API 密钥 | Workspace 级 + Agent 级，AES 加密存储，合并下发 |
| 技能 | 通过 agent_skill 关联结构化技能 |

### 6.2 Agent 状态生命周期

```
offline → idle → working → (blocked / error)
```

- 由 TaskService 自动协调（基于运行中任务计数）
- Runtime Sweeper 检测超时并标记失败

### 6.3 运行时模式

| 模式 | 说明 |
|------|------|
| `local` | 本地 Daemon 执行（用户机器） |
| `cloud` | 云端 Runtime 执行（平台托管） |

---

## 7. Agent 任务系统

### 7.1 任务生命周期

```
queued → dispatched → running → completed / failed / cancelled
```

- **Enqueue**：Agent 被分配 Issue 或 @提及 时入队
- **Claim**：Daemon/Runtime 认领任务，原子操作，遵守并发限制
- **Start**：开始执行，记录 started_at
- **Progress**：实时进度报告（WebSocket 广播）
- **Complete**：完成，结果自动作为评论发布
- **Fail**：失败，错误信息作为评论发布
- **Cancel**：取消（用户可手动取消）

### 7.2 任务类型

| 类型 | 触发条件 | 特殊处理 |
|------|---------|---------|
| Issue 任务 | Agent 被分配 Issue | 自动跟随 Issue 状态 |
| Mention 任务 | Agent 在评论中被 @提及 | 关联 trigger_comment |
| Chat 任务 | 用户与 Agent 聊天 | 无 Issue，纯对话 |
| Group 任务 | Agent 在群聊中被 @提及 | 委托深度限制 10 层 |

### 7.3 执行环境

- 每个任务有独立工作目录 (work_dir)
- 支持复用上次会话（session_id + work_dir）
- 任务上下文中注入关联文件和技能
- 流式传输实时消息（thinking / tool_use / text 等）

---

## 8. Agent SDK (后端抽象)

### 8.1 统一接口

```go
type Backend interface {
    Execute(ctx context.Context, prompt string, opts ExecOptions) (*Session, error)
}
```

### 8.2 支持的 CLI 后端

| 后端 | CLI | Provider |
|------|-----|----------|
| OpenCode | opencode | OpenAI / 兼容 |
| OpenClaw | openclaw | Anthropic |
| Hermes | hermes | 多模型 |
| Kimi | kimi | Moonshot |

每个后端包装 CLI 进程，流式返回结构化消息。

---

## 9. Daemon (本地代理运行时)

### 9.1 工作流程

1. 读取 CLI 配置，发现受监控的 Workspace
2. 向服务端注册 Agent 运行时
3. 自动检测已安装的 CLI（opencode / openclaw / hermes / kimi）
4. 轮询认领任务（遵守并发上限）
5. 在隔离工作目录中执行 Agent CLI
6. 上报进度、消息、完成/失败结果

### 9.2 高级功能

- **Token 用量统计**：扫描 CLI 日志（Claude / Codex / Kimi 格式）
- **自动更新**：心跳响应中包含更新指令，支持 brew upgrade / 直接下载
- **Ping 探测**：服务端健康检测，结果回传
- **Workspace 自动发现**：从 API 同步新 Workspace
- **配置热加载**：支持配置文件变更自动生效
- **健康检查**：HTTP 端口绑定防止重复进程
- **Git 仓库缓存**：加速 Agent 执行时的 Repo 准备

---

## 10. Runtime (运行时监控)

| 功能 | 说明 |
|------|------|
| 运行时列表 | 在线/离线状态、所属用户、元数据 |
| 心跳检测 | 30s 间隔扫描，45s 无心跳标记离线 |
| 用量统计 | 按 Provider/Model/日期 统计 Token 用量 |
| 活动热力图 | 按小时汇总任务活动 |
| Ping 探测 | 服务端发起健康检查 |
| 更新管理 | 服务端触发 CLI 自更新 |

---

## 11. Group (群组聊天)

### 11.1 功能

- **CRUD**：创建、查看、编辑、解散 (dissolve) 群组
- **成员管理**：邀请（单个/批量）、移除、离开
- **角色**：Owner（群主）/ Member（成员）
- **多态成员**：支持 Member（人）和 Agent
- **安民告示**：群公告 (announcement)

### 11.2 实时消息

- **消息类型**：内容包含 @提及解析、全文搜索 (pgvector)
- **@提及语法**：`@all` / `@everyone` / `@allagents` / `@UserName`
- **Agent 任务**：Agent 被 @提及 时创建任务，委托深度限制 10 层
- **感谢过滤**：表达感谢的 @提及不触发新任务
- **WebSocket 事件**：消息发送/确认/错误、成员加入/离开、群解散

---

## 12. Chat (Agent 私聊)

### 12.1 功能

- 创建聊天会话（用户 + Agent）
- 发送/接收消息（user / assistant 角色）
- 归档会话
- 会话列表（支持 active / archived 筛选）
- Agent 响应自动流式推送

### 12.2 WebSocket 事件

- `chat:message`：新消息推送
- `chat:done`：Agent 响应完成

---

## 13. Project (项目)

### 13.1 功能

- **CRUD**：创建、查看、编辑、删除、全文搜索
- **属性**：标题、描述、图标、状态、优先级、负责人（多态）
- **Issue 关联**：Issue 可归属到 Project
- **统计数据**：总数 + 已完成数 + 完成率
- **UI 交互**：侧边栏图钉固定、网格/列表视图切换

### 13.2 状态与优先级

**Project 状态：**
`planned` | `in_progress` | `paused` | `completed` | `cancelled`

**Project 优先级：**
`urgent` | `high` | `medium` | `low` | `none`

---

## 14. Skill (技能库)

### 14.1 功能

- **CRUD**：创建、查看、编辑、删除技能
- **技能内容**：代码 / 配置 / 上下文 + 关联文件列表
- **Agent 关联**：多对多关系（agent_skill）
- **导入**：从 ClawHub / Skills.sh 导入
- **执行注入**：Agent 执行任务时自动加载关联技能和文件

---

## 15. Inbox (收件箱)

### 15.1 功能

- **列表**：分页未读/已读通知
- **操作**：标记已读、归档、批量标记/归档
- **过滤**：Action Required / Attention / Info 严重程度

### 15.2 通知类型

分配 | 取消分配 | 状态变更 | 优先级变更 | 截止日期变更  
新评论 | @提及 | 任务完成 | 任务失败 | Agent 阻塞  
反应添加 | 新订阅者

### 15.3 实时推送

通过 WebSocket 向目标用户发送个人事件（非广播）。

---

## 16. Pin (图钉/收藏)

- 用户级快捷访问，支持 Issue 和 Project 两种类型
- 支持排序/拖拽重排
- 侧边栏固定展示

---

## 17. Attachment (文件附件)

- 上传文件（最大 100MB）
- 关联到 Issue 或 Comment
- S3-compatible 对象存储
- 可选 CloudFront CDN (私有分发 + 签名 URL)

---

## 18. API Keys (密钥管理)

| 级别 | 说明 |
|------|------|
| Workspace 级 | 所有 Agent 共享 |
| Agent 级 | 特定 Agent 专属 |

- AES 加密存储（X-Encryption-Key 头或 `MULTICA_ENCRYPTION_KEY` 环境变量）
- Agent 执行时合并下发（Agent 级覆盖 Workspace 级）

---

## 19. Activity Log (活动日志)

### 19.1 审计事件

创建 Issue | 更新状态 | 变更优先级 | 变更负责人 | 变更标题  
变更描述 | 变更父 Issue | 变更 Project | 添加评论 | 添加成员 | 移除成员

### 19.2 查询

- 分页查询 + 合并时间线（Activity + Comment）
- 负责人变更频率统计

---

## 20. 管理员功能

| 功能 | 说明 |
|------|------|
| 用户管理 | 列表、创建（单个/批量）、CSV 导入（模板下载） |
| 用户编辑 | 修改名称、禁用/启用（单个/批量） |
| Workspace 管理 | 禁用/启用 |
| 系统设置 | 开放/关闭注册 |

---

## 21. CLI 工具 (multica)

### 21.1 命令分组

| 分组 | 子命令 |
|------|--------|
| **Issue** | list, get, create, update, delete, search |
| **Project** | list, get, create, update, delete |
| **Agent** | list, get, create, update, delete |
| **Workspace** | list, watch, unwatch |
| **Skill** | list, get, create, update, delete, import |
| **Attachment** | list, get, upload, download, delete |
| **Daemon** | start, stop, status |
| **Runtime** | list, get |
| **Auth** | login, logout, status, token |
| **其他** | config, update, version, repo |

---

## 22. 前端架构

### 22.1 技术栈

- **框架**：Next.js 16 (App Router)，全部页面为 Client Component
- **状态管理**：Zustand (auth, workspace, i18n 等)
- **服务端状态**：TanStack Query
- **数据获取**：REST API + WebSocket 实时推送
- **组件库**：shadcn/ui (Radix UI + Tailwind)
- **国际化**：en / zh-CN，字典完整覆盖
- **主题**：next-themes (亮色/暗色)

### 22.2 页面路由

| 路由 | 功能 |
|------|------|
| `/` | 营销落地页（多语言） |
| `/login` | 登录（邮箱+密码 / Google OAuth） |
| `/issues` | Issue 看板/列表 |
| `/issues/[id]` | Issue 详情 |
| `/my-issues` | 我的 Issue（分配/创建/代理） |
| `/inbox` | 收件箱 |
| `/projects` | 项目列表 |
| `/projects/[id]` | 项目详情 |
| `/agents` | Agent 管理 |
| `/groups` | 群组列表 |
| `/groups/[id]` | 群组聊天 |
| `/skills` | 技能管理 |
| `/runtimes` | 运行时监控 |
| `/settings` | 工作空间设置 |
| `/admin/workspaces` | 管理工作空间 |
| `/admin/users` | 管理用户 |

### 22.3 关键 UI 特性

- **搜索命令面板** (Cmd+K)：快速定位 Issue/页面/Project
- **浮动聊天按钮**：Agent 对话入口
- **实时同步**：WebSocket 事件驱动缓存失效
- **拖拽排序**：看板 + 图钉
- **多语言**：中英双语完整覆盖

---

## 23. 实时通信系统 (WebSocket)

### 23.1 Hub 架构

- 按 Workspace + Group 组织客户端房间
- 支持广播到 Workspace / Group / 个人
- 慢速客户端自动清理
- 入站消息路由（通过 InboundHandler 配置，当前为 TODO 状态）

### 23.2 事件类型

| 类别 | 事件 |
|------|------|
| **Issue** | created, updated, deleted |
| **Comment** | created, updated, deleted |
| **Reaction** | added, removed (comment + issue) |
| **Agent** | created, status, archived, restored |
| **Task** | dispatch, progress, completed, failed, cancelled, message |
| **Chat** | message, done |
| **Group** | message, message-ack, message-error, task-status, member-joined, member-left, dissolved |
| **Inbox** | new, read, archived, batch-read, batch-archived |
| **Workspace** | updated, deleted |
| **Member** | added, updated, removed |
| **Skill** | created, updated, deleted |
| **Project** | created, updated, deleted |
| **Pin** | created, deleted |
| **Activity** | created |

### 23.3 内部事件总线

- 同步发布/订阅模型
- 类型特定处理器 + 全局处理器
- 每个处理器独立 panic 恢复
- 事件流转：Publish → Listeners → WS Broadcast + Activity Log + Subscriber + Notification

---

## 24. 数据库概览

### 24.1 核心表 (31+)

| 表名 | 用途 |
|------|------|
| `user` | 用户账号 |
| `workspace` | 工作空间 |
| `member` | 工作空间成员 |
| `agent` | AI Agent |
| `issue` | 任务/工单 |
| `issue_label` / `issue_to_label` | 标签 |
| `issue_dependency` | 依赖关系 |
| `issue_subscriber` | 订阅者 |
| `comment` | 评论 |
| `comment_reaction` | 评论反应 |
| `issue_reaction` | Issue 反应 |
| `inbox_item` | 收件箱 |
| `agent_task_queue` | 任务队列 |
| `task_message` | 任务消息 |
| `task_usage` | 任务用量 |
| `agent_runtime` | Agent 运行时 |
| `runtime_usage` | 运行时用量 |
| `chat_session` / `chat_message` | 聊天 |
| `group` / `group_member` / `group_message` | 群组 |
| `project` | 项目 |
| `skill` / `skill_file` / `agent_skill` | 技能 |
| `attachment` | 文件附件 |
| `api_key` | 加密 API 密钥 |
| `pinned_item` | 固定项 |
| `activity_log` | 活动日志 |
| `personal_access_token` | 个人访问令牌 |
| `daemon_token` | Daemon 令牌 |
| `verification_code` | 验证码 |
| `password_reset_token` | 密码重置 |
| `captcha` | CAPTCHA |
| `system_settings` | 系统设置 |

### 24.2 技术特性

- pgcrypto 扩展（UUID 生成）
- pg_bigm 扩展（全文搜索 GIN 索引）
- 部分唯一索引（如每 Issue 最多一个待处理任务）
- 级联删除（评论线程、附件等）
- JSONB 灵活字段（Settings, Repos, Context, Runtime Config）

---

## 25. 测试体系

| 层级 | 技术栈 | 说明 |
|------|--------|------|
| Go 单元测试 | go test | 测试数据库 + 独立 fixture |
| TS 单元测试 | Vitest + Testing Library | Mock 第三方依赖 |
| E2E 测试 | Playwright | 前后端集成测试，自启服务 |

**E2E 覆盖范围（当前 6 个 spec）：**
- 登录/登出流程
- Issue 看板/列表/创建/详情
- 导航（侧边栏各页面）
- 评论（添加/空提交验证）
- 设置（工作空间名称修改 + 实时同步）
- 群组（创建/详情/消息）
