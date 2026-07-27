# 基础设施

## Docker

**路径**: `docker/`, `Dockerfile`, `Dockerfile.web`, `docker-compose*.yml`

### Docker Compose

| 文件 | 说明 |
|------|------|
| `docker-compose.yml` | 开发环境 — PostgreSQL 17 + pgvector |
| `docker-compose.selfhost.yml` | 自托管部署 |
| `docker-compose.deploy.yml` | 生产部署 |

### Dockerfile

| 文件 | 说明 |
|------|------|
| `Dockerfile` | Go 后端多阶段构建 → Alpine 运行镜像，包含 server、multica CLI、migrate 三个二进制 |
| `Dockerfile.web` | Next.js 前端多阶段构建（pnpm + Node 22 Alpine） |
| `docker/entrypoint.sh` | 后端容器入口脚本 |

## 数据库

- PostgreSQL 17 + pgvector 扩展
- sqlc 生成类型安全的 Go 查询代码
- 迁移文件位于 `server/migrations/`（命名: `NNN_description.up.sql` / `NNN_description.down.sql`）

### 迁移历史

| 迁移 | 说明 |
|------|------|
| `001_init` | 初始表结构 |
| `002_agent_config` | Agent 配置 |
| `003_task_context` | 任务上下文 |
| `004_agent_runtime_loop` | Runtime 循环 |
| `005_daemon_pairing` | Daemon 配对 |
| `006_workspace_context` | 工作区上下文 |
| `007_drop_issue_repository` | 删除 Issue 仓库字段 |
| `008_structured_skills` | 结构化 Skills |
| `009_verification_code` | 验证码 |
| `010_verification_code_attempts` | 验证码尝试限制 |

## 脚本

**路径**: `scripts/`

| 脚本 | 说明 |
|------|------|
| `check.sh` | 全量检查（typecheck + 单元测试 + Go 测试 + E2E） |
| `dev.sh` | 一键开发环境启动 |
| `ensure-postgres.sh` | 确保 PostgreSQL 容器在运行 |
| `init-worktree-env.sh` | 生成 Worktree 隔离环境配置 |
| `deploy_remote.sh` | 远程部署脚本 |
| `deploy_remote_native.sh` | 原生远程部署 |
| `install-claw.sh` | 安装 Claw CLI |
| `compare-agents.sh` | 比较不同 Agent 输出 |
| `debug-kimi.sh` | Kimi CLI 调试 |
| `debug-kimi-execution.sh` | Kimi 执行调试 |
| `merge_runtime_env.py` | Python 运行时环境合并工具 |
| `start-garage.sh` | 启动 MinIO 兼容的 Garage 对象存储 |
| `test-garage-creds.sh` | 测试 Garage 凭据 |
| `test-kimi-vs-opencode.sh` | 对比测试 Kimi 和 OpenCode |
| `kimi-test-commands.sh` | Kimi 测试命令 |

## CI/CD

`.github/workflows/ci.yml` — GitHub Actions CI：
- Node 22 + Go 1.24
- pgvector/pgvector:pg17 数据库服务
- 运行 typecheck、单元测试、Go 测试、E2E 测试

## Worktree 支持

- 所有 checkout 共享同一个 PostgreSQL 容器
- 数据库级别隔离（每个 worktree 有自己的数据库名和端口）
- `make worktree-env` → 生成 `.env.worktree`
- `make setup-worktree` / `make start-worktree`
