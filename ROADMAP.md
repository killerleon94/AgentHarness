# Agent Harness (Multica) — 后续开发路线图

> 更新时间：2026-07-30  
> 基于现有代码库的完备性评估，按优先级分层梳理。

---

## 优先级说明

| 级别 | 含义 |
|------|------|
| **P0** | 阻塞性问题 / 功能缺口，需立即补齐 |
| **P1** | 核心体验增强，短期应完成 |
| **P2** | 重要但不紧急，中期规划 |
| **P3** | 长期愿景 / Nice to have |

---

## 一、P0 — 立即修复与补齐

### 1.1 WebSocket 入站消息路由

**现状**：`InboundHandler` 设置入口存在，但路由逻辑标注为 TODO。  
**影响**：客户端无法通过 WebSocket 发送请求（如实时评论、实时状态变更），所有写操作依赖 REST API，实时性打折。  
**建议**：实现入站消息分发，支持 issue update / comment create / status change 等高频操作走 WS。

### 1.2 测试覆盖率大幅提升

**现状**：
- Go 单元测试：仅部分 handler 有测试
- E2E 测试：仅 6 个 spec（auth、issues、navigation、comments、settings、groups），覆盖不足总功能的 15%
- TS 单元测试：无独立测试文件

**建议**：
- **Go**：为每个 handler 的核心业务逻辑添加表驱动测试（issue / agent / task / group / project / skill / chat / inbox）
- **E2E**：补充 Agent 创建/分配/执行、Project 管理、Skill 导入/关联、Chat 对话、Inbox 通知、Admin 管理流程
- **TS**：为 store actions 和 API client 添加单元测试

### 1.3 API 限流与 DDoS 防护

**现状**：无 API 速率限制。  
**建议**：添加 token bucket / sliding window 限流中间件，按 IP + User 粒度，保护 `/auth/send-code` 等高危端点。

---

## 二、P1 — 核心体验增强

### 2.1 Agent 协作体 (Agent Swarm)

**现状**：Agent 间仅通过 @提及链式委托（深度限制 10 层），缺少并行协作和编排。  
**建议**：
- 支持 "Agent 团队" 概念（将一个 Issue 同时分配/通知多个 Agent）
- 支持 Agent 之间并行执行 + 结果汇总
- 支持自定义协作工作流（如：Agent A 编写代码 → Agent B 审查 → Agent C 测试）

### 2.2 工作流自动化

**现状**：Issue 状态变更纯手动或由 Agent 任务触发，无可配置规则。  
**建议**：
- 自动化规则引擎：当 Issue 满足条件时自动执行动作（状态流转、分配 Agent、添加标签、发送通知）
- 模板：Issue 模板（预设标题/描述/标签/负责人）
- SLAs：基于优先级的响应时间 / 解决时间自动提醒

### 2.3 Webhook / 第三方集成

**现状**：无任何对外集成机制。  
**建议**：
- 对外 Webhook：Issue 创建/更新/删除、Comment 创建、Task 完成等事件推送
- 对内 Incoming Webhook：允许外部系统创建 Issue
- 优先集成：Slack / Discord / Teams 消息推送
- Git 集成：GitHub / GitLab PR 与 Issue 联动（commit 关联、自动状态更新）

### 2.4 通知渠道扩展

**现状**：通知仅限 Inbox 站内通知（WebSocket 实时推送）。  
**建议**：
- Email 通知（已有 EmailService，扩展模板和触发策略）
- Slack / Discord Bot 推送
- 通知偏好设置（用户可选通知渠道和频率）

### 2.5 Dashboard 首页 / 分析面板

**现状**：无首页 Dashboard，用户登陆后直接进入 `/issues`。  
**建议**：
- 首页概览：今日待办、活跃 Agent 状态、未读通知数、最近活动
- 分析：Issue 吞吐量趋势（创建 vs 解决）、Agent 效率（完成数/平均时间/Token 用量）、团队负载热力图

### 2.6 移动端适配

**现状**：UI 未做移动端适配。  
**建议**：
- 响应式布局优化（看板横向滚动、详情抽屉式展开）
- PWA 支持（离线缓存、推送通知）
- 或开发独立的 React Native / Flutter App

---

## 三、P2 — 重要功能扩展

### 3.1 向量搜索 (Semantic Search)

**现状**：全文搜索基于 pg_bigm 的 bigram 匹配，不支持语义搜索。数据库已安装 pgvector 扩展。  
**建议**：
- 对 Issue 标题/描述、Comment 内容生成 embedding
- 支持自然语言语义搜索（"上周哪个 Agent 处理了数据库迁移相关的问题"）
- 支持相似 Issue 去重推荐

### 3.2 知识库 / 文档系统

**现状**：Workspace 有 context/repos 字段，Skills 有结构化代码/配置，但缺少统一知识管理。  
**建议**：
- 工作空间级 Wiki / Notion 式文档编辑器
- Agent 执行时可引用知识库内容作为上下文
- 自动从 Issue 讨论中提取 FAQ / 解决方案归档

### 3.3 时间追踪与用量计费

**现状**：有 Token 用量统计，但无时间追踪。  
**建议**：
- Issue 时间预估 vs 实际耗时对比
- Agent 执行时长统计
- 用量计费系统（Token 消耗 / 执行时长 / Agent 数量）
- 计费计划：Free / Pro / Team / Enterprise

### 3.4 国际化完善

**现状**：中英双语覆盖（字典 ~1000 行/语言）。  
**建议**：
- 日语、韩语、德语等
- Crowdin / Lokalise 集成实现社区翻译
- 日期/时间/数字格式本地化

### 3.5 多工作空间的统一视图

**现状**：用户可在多个 Workspace 之间切换，但无法跨空间查看。  
**建议**：
- 全局收件箱（跨 Workspace 聚合通知）
- 全局搜索（跨所有 Workspace 搜索 Issue）
- 全局日历（跨 Workspace 截止日期视图）

### 3.6 性能优化

**现状**：部分查询无缓存层。  
**建议**：
- Redis 缓存层（热门 Issue、Agent 状态、Workspace 设置）
- 数据库查询优化（EXPLAIN ANALYZE 审查慢查询，添加缺失索引）
- 前端代码分割和懒加载优化
- WebSocket 连接池优化（大量 Agent 连接时）

---

## 四、P3 — 长期愿景

### 4.1 Agent 市场 (Agent Marketplace)

- 社区可发布/分享 Agent 配置模板
- 一键安装常用 Agent（Code Reviewer / Tester / Document Writer / DevOps）
- Agent 评分和反馈系统

### 4.2 可视化工作流构建器

- 拖拽式工作流编辑器
- Agent 节点 + 条件分支 + 人工审批节点
- 类似 Zapier / n8n 的低代码自动化

### 4.3 多 LLM Provider 扩展

**现状**：4 种 CLI 后端（OpenCode / OpenClaw / Hermes / Kimi）。  
**建议**：
- 直接 API 集成模式（不依赖 CLI）：OpenAI / Anthropic / Google / DeepSeek API
- 统一 API Provider 抽象层，支持任意 OpenAI 兼容接口
- 按 Agent / 任务类型智能路由到不同模型

### 4.4 数据导出与合规

- GDPR 数据导出 / 删除
- 审计日志完整导出（CSV / JSON）
- SOC2 / ISO27001 合规基础设施

### 4.5 自托管优化

**现状**：Docker 自托管支持，但文档精简。  
**建议**：
- 一键部署脚本（Docker Compose / Kubernetes Helm Chart）
- SSO 集成（SAML / OIDC / LDAP）
- 自托管 License 管理
- 监控与告警（Prometheus + Grafana）

---

## 五、技术债务清理

| 项目 | 说明 |
|------|------|
| 品牌统一 | Multica → Harness 代码/配置/文档全面重命名 |
| `@multica/*` 包合并 | 将核心包从外部 monorepo 移入仓库或考虑 pnpm workspace |
| `apps/web` 残留清理 | `shared/` 目录不存在，AGENTS.md 描述与代码实际不符，需更新文档 |
| Daemon 配置简化 | 当前配置项较复杂，可减少必填项，增加自动检测 |
| 数据库迁移整理 | 49 个迁移文件，部分（如索引重建）可合并 squash |
| 错误处理标准化 | 部分 handler 中 error 处理不一致，缺少统一的错误码和错误响应格式 |
| API 文档 | 当前无 OpenAPI/Swagger 文档，建议从路由自动生成 |

---

## 六、建议执行顺序 (3 个月视角)

```
Month 1 (P0 + P1 选)
├─ WS 入站消息路由实现
├─ API 限流中间件
├─ Go + E2E 测试补全 (覆盖 Agent/Project/Skill/Chat/Inbox)
└─ Dashboard 首页 MVP (概览 + Agent 状态卡片)

Month 2 (P1 主体)
├─ 工作流自动化引擎 (规则 + 模板)
├─ Webhook 系统 (对外推送 + 入站 Issue 创建)
├─ Email 通知 + 通知偏好设置
└─ Slack/Discord Bot 集成

Month 3 (P1 收尾 + P2 启动)
├─ 移动端响应式适配 + PWA
├─ 向量搜索 MVP
├─ 知识库初版
└─ 性能优化 (Redis 缓存 + 慢查询优化)
```

---

## 七、关键指标 (North Star Metrics)

| 指标 | 目标 |
|------|------|
| Agent 任务完成率 | > 95% |
| Agent 首次响应 P50 | < 30s |
| 用户 Issue 创建到关闭平均时间 | 持续下降 |
| Agent 有效工作时间占比 | > 60% (非 blocked/error) |
| E2E 测试覆盖率 | > 60% 核心用户旅程 |
| API P99 延迟 | < 200ms |
