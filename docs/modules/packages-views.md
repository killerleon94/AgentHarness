# Packages Views — 视图层组件

**路径**: `packages/views/`（npm: `@multica/views`）

业务视图层组件，组合 `@multica/core` 的数据层和 `@multica/ui` 的 UI 组件。

## 模块结构

```
@multica/views
├── auth/         # 登录、注册页
├── issues/       # Issue 详情、列表
├── projects/     # 项目视图
├── agents/       # Agent 管理页
├── inbox/        # 收件箱视图
├── chat/         # 聊天视图
├── settings/     # 设置页
├── admin/        # 管理后台视图
├── modals/       # 弹窗注册表
├── my-issues/    # 我的 Issue 视图
├── navigation/   # 主导航
├── layout/       # 页面布局
├── search/       # 搜索视图
├── skills/       # Skill 管理
├── runtimes/     # Runtime 管理视图
├── groups/       # 群组视图
├── workspace/    # 工作区设置
├── common/       # 通用视图组件
└── editor/       # 富文本编辑器
```

## 主要模块说明

| 模块 | 说明 |
|------|------|
| `issues/` | Issue 列表、详情、状态/优先级选择器，Issue 拖拽排序（@dnd-kit） |
| `projects/` | 项目视图和项目管理 |
| `agents/` | Agent 列表、创建、编辑、归档 |
| `modals/` | 弹窗注册表（CreateIssue, CreateWorkspace） |
| `common/` | 通用组件：`actor-avatar`，`markdown` 渲染 |
| `editor/` | 基于 Tiptap 的富文本编辑器，支持 @mentions、代码块、表格、Markdown |
| `layout/` | 页面布局组件 |
| `navigation/` | 主导航和侧边栏 |
| `search/` | 全局搜索 |
| `auth/` | 认证页面组件 |
| `admin/` | 管理后台页面（用户管理、工作区管理、设置） |
| `settings/` | 用户和工作区设置 |
| `inbox/` | 通知收件箱 |
| `chat/` | AI 聊天界面 |
| `skills/` | Skill 管理 |
| `runtimes/` | Agent Runtime 管理 |
| `groups/` | 群组列表和群聊 |
| `workspace/` | 工作区设置 |
| `my-issues/` | 分配给用户的 Issue |
| `test/` | 测试工具 |

## 技术栈补充

- **Tiptap** — 富文本编辑器（`@tiptap/react`, `@tiptap/starter-kit` 等）
- **@dnd-kit** — 拖拽排序
- **react-resizable-panels** — 可调节面板
- **reaCharts** — 图表
- **cmdk** — 命令面板
