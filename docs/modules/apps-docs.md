# Apps Docs — 文档站点

**路径**: `apps/docs/`（npm: `@multica/docs`）

基于 Fumadocs 的文档站点，用于托管项目文档。

## 技术栈

- **Next.js 15** — 框架
- **Fumadocs** — 文档框架（`fumadocs-core`, `fumadocs-mdx`, `fumadocs-ui`）
- **MDX** — 文档内容格式

## 目录结构

```
apps/docs/
├── app/
│   ├── (home)/      # 首页
│   ├── docs/        # 文档页面
│   ├── api/         # API 页面
│   ├── layout.tsx   # 布局
│   ├── layout.config.tsx  # 布局配置（导航、侧边栏）
│   └── global.css   # 全局样式
├── content/         # MDX 文档内容
└── lib/             # 工具函数
```

## 命令

```bash
pnpm --filter @multica/docs dev    # 开发模式，端口 4000
pnpm --filter @multica/docs build  # 构建（包含 fumadocs-mdx）
pnpm --filter @multica/docs start  # 生产模式
```
