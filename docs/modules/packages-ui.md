# Packages UI — UI 组件库

**路径**: `packages/ui/`（npm: `@multica/ui`）

基于 shadcn/ui 和 Base UI React 的共享 UI 组件库。

## 技术栈

- **shadcn/ui** — 基础 UI 组件（Button, Dialog, Dropdown, Table 等）
- **@base-ui/react** — 无样式交互原语（下拉菜单、弹出框等）
- **lucide-react** — 图标库
- **Tailwind CSS** — 样式系统
- **react-markdown** — Markdown 渲染
- **emoji-mart** — Emoji 选择器
- **reaCharts** — 图表组件
- **react-day-picker** — 日期选择
- **shiki** — 代码语法高亮
- **sonner** — Toast 通知

## 组件结构

### UI 组件 (`components/ui/`)

基于 shadcn/ui 的基础交互组件（50+ 个）：

Button, Input, Dialog, Select, DropdownMenu, Table, Tabs, Card, Badge, Avatar, Switch, Checkbox, Tooltip, Popover, Sheet, Drawer, Calendar, Command, Combobox, Accordion, Alert, Breadcrumb, Carousel, Chart, Collapsible, ContextMenu, Field, HoverCard, InputOTP, Kbd, Label, Menubar, NavigationMenu, Pagination, Progress, RadioGroup, Resizable, ScrollArea, Separator, Sidebar, Skeleton, Slider, Sonner, Spinner, Textarea, Toggle, ToggleGroup, Empty, Item, ButtonGroup, InputGroup, NativeSelect, Direction

### 通用组件 (`components/common/`)

业务相关的共享 UI 组件：

| 组件 | 说明 |
|------|------|
| `actor-avatar.tsx` | 用户/Agent 头像（支持成员和 Agent 双类型） |
| `emoji-picker.tsx` | Emoji 选择器弹窗 |
| `quick-emoji-picker.tsx` | 快速 Emoji 选择 |
| `file-upload-button.tsx` | 文件上传按钮 |
| `mention-hover-card.tsx` | @提及悬浮卡片 |
| `reaction-bar.tsx` | 反应操作栏 |
| `multica-icon.tsx` | Multica 品牌图标 |
| `theme-provider.tsx` | 主题 Provider（亮/暗） |

### Markdown (`markdown/`)

Markdown 渲染组件链：

| 文件 | 说明 |
|------|------|
| `index.ts` | 主 Markdown 渲染组件（基于 react-markdown + remark-gfm + shiki 代码高亮） |
| `linkify.ts` | URL 自动链接化 |
| `mentions.ts` | @提及渲染 |

### 样式 (`styles/`)

- `tokens.css` — 设计 Token CSS 变量
- `base.css` — 基础样式重置和排版

### Hooks (`hooks/`)

共享自定义 Hooks。

### Lib (`lib/`)

- `utils.ts` — `cn()` 工具函数（`clsx` + `tailwind-merge`）

## 设计原则

- 使用 shadcn 设计 Token（`bg-primary`, `text-muted-foreground` 等）
- 避免硬编码颜色值（`text-red-500`, `bg-gray-100`）
- 使用 `npx shadcn add` 安装缺失组件
