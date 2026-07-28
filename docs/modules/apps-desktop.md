# Apps Desktop — Electron 桌面客户端

**路径**: `apps/desktop/`（npm: `@multica/desktop`）

基于 Electron + Vite 的桌面客户端。

## 技术栈

- **Electron** — 桌面壳
- **electron-vite** — 构建工具
- **React** + **React Router DOM** — 页面渲染
- **Tailwind CSS** — 样式
- **electron-builder** — 打包分发

## 目录结构

```
apps/desktop/
├── src/
│   ├── main/       # Electron 主进程
│   ├── preload/    # Preload 脚本（IPC Bridge）
│   └── renderer/   # 渲染进程（React 界面）
└── resources/      # 静态资源
```

## 依赖关系

- `@multica/core` — 共享业务逻辑
- `@multica/ui` — 共享 UI 组件
- `@multica/views` — 共享视图组件

## 命令

```bash
pnpm dev:desktop          # electron-vite 开发模式
pnpm build               # 构建
pnpm package             # electron-builder 打包
```

## 特性

- 桌面端使用 React Router DOM（而非 Next.js Router）
- 共享 `@multica/core` 的 Zustand 状态管理和 API 客户端
- 通过 Electron IPC 桥接系统和原生功能
- 使用 `@fontsource/geist-sans` 和 `@fontsource/geist-mono` 字体
