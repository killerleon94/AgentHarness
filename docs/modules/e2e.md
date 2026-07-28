# E2E — 端到端测试

**路径**: `e2e/`

基于 Playwright 的端到端测试。

## 技术栈

- **Playwright** — 浏览器自动化
- **TypeScript** — 测试语言
- **pg** — 直接数据库操作（测试数据清理）

## 文件结构

| 文件 | 说明 |
|------|------|
| `auth.spec.ts` | 认证流程测试（登录、注册、密码重置） |
| `comments.spec.ts` | 评论功能测试 |
| `groups.spec.ts` | 群组功能测试 |
| `issues.spec.ts` | Issue CRUD 和操作测试 |
| `navigation.spec.ts` | 导航测试 |
| `settings.spec.ts` | 设置页测试 |
| `fixtures.ts` | 测试夹具（TestApiClient） |
| `helpers.ts` | 辅助函数（loginAsDefault, createTestApi） |

## 测试模式

E2E 测试应是自包含的。使用 `TestApiClient` 进行数据准备和清理：

```typescript
import { loginAsDefault, createTestApi } from "./helpers";
import type { TestApiClient } from "./fixtures";

let api: TestApiClient;

test.beforeEach(async ({ page }) => {
  api = await createTestApi();
  await loginAsDefault(page);
});

test.afterEach(async () => {
  await api.cleanup(); // 删除测试中创建的所有数据
});
```

## 运行

```bash
# 自动启动依赖服务
make check

# 要求后端和前端已在运行
pnpm exec playwright test e2e/auth.spec.ts
```

## 配置

`playwright.config.ts` — Playwright 全局配置（浏览器、并行、超时等）。
