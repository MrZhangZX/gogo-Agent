# GoGo Agent Python 重构项目

本目录用于逐步将同级 `../gogo-agent` 的 Java 后端迁移到 Python，复用现有 React 前端和业务资源。

当前仅完成文件迁移准备，尚未创建 Python 后端、依赖清单或数据库迁移程序。

## 目录

| 路径 | 内容 |
|---|---|
| `frontend/` | React + TypeScript + Vite 前端源码、静态资源、配置及 npm 锁文件 |
| `docs/API接口清单.md` | 23 个已实现接口、SSE 事件、兼容约定与已知问题 |
| `docs/项目流程文档.md` | 原 Java 项目的流程说明，作为重构参考 |
| `docs/Java项目README.md` | 原项目 README 快照，包含旧启动说明 |
| `docs/SKILL对比.md` | 原项目的技能对比参考 |
| `resources/db/schema.sql` | 原 MySQL 建表脚本与演示数据，未执行 |
| `resources/prompts/` | 智能体提示词及片段 |
| `resources/skills/` | 业务技能文档、参数定义、脚本及参考资料 |
| `resources/dataset/` | 差旅政策、指南与景点资料 |
| `resources/city-tier.yml` | 城市分级业务配置 |
| `resources/intent-seed.yml` | 意图识别种子数据 |

接口文档的前端链接指向当前项目；Java 源码链接指向同级原项目。原流程文档中的 Java 路径和技术栈描述仍表示迁移前的实现。

## 启动前端

在 `frontend` 目录执行：

```powershell
npm ci
Copy-Item .env.example .env.local
npm run dev -- --host 127.0.0.1 --port 5173
```

前端默认访问 `http://localhost:8080`。修改 `frontend/.env.local` 的 `VITE_API_BASE` 可切换 Python 后端地址；改完后重启 Vite。前端环境变量会进入浏览器，不要填写服务密钥。

如果原项目的前端仍占用 5173，可将启动参数改为 `--port 5174`。新目录没有复制 node_modules，需自行安装依赖。

## 首期认证重构范围

- 保持 `POST /api/auth/login`、`POST /api/auth/logout`、`GET /api/auth/info` 的路径与响应结构。
- 保持请求头 `Authorization: <token>`，以及 401 / 403 的前端处理语义。
- Redis 登录态、管理员校验和密码哈希方案在后端实现时确定。
- 若 Java 与 Python 同时提供接口，需要明确 token 签发和校验的共用方案；新实现不自动兼容 Sa-Token 旧会话。

## 迁移边界

- 未复制 Java 源码、Maven pom.xml、Spring 日志配置、旧 Git 元数据和编辑器工作配置。
- 未复制包含服务连接与密钥的 application.yml，也未复制本机 .env 配置。
- 未复制 node_modules、dist 或日志；前端业务代码和锁文件保持原样。
- 数据库脚本包含原项目演示数据与开发用明文密码。此文件当前只作为结构参考，后续需拆分正式建表/迁移和演示数据，并采用密码哈希。
- 提示词和技能描述保留原始内容，其中工具名、路径、模板语法及 Java 专属依赖仍需在 Python 重构时逐项适配；复制资源不代表功能已移植完成。

迁移文件记录见 [迁移文件清单](docs/迁移文件清单.json)。
