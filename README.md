# GEO · 品牌 AI 可见性监测

维护品牌和监测问题，提交任务采集模型回答，查看品牌在回答中是否出现、出现了哪些别名，以及不同问题下的回答记录。采集任务在后台执行，页面可以查询进度、查看结果和统计。

## 界面预览

截图来自本地运行页面，使用演示账号和示例品牌；采集回答为离线模拟数据，统计数值仅用于展示页面。

**数据概览**

![GEO 数据概览](assets/screenshots/overview.png)

<details>
<summary>查看品牌管理、采集任务和回答详情</summary>

**品牌与监测问题**

![品牌与监测问题](assets/screenshots/brands.png)

**采集任务**

![采集任务列表](assets/screenshots/tasks.png)

**回答详情**

![采集回答详情](assets/screenshots/answer-detail.png)

</details>

## 项目流程

### 从问题到统计结果

```mermaid
flowchart LR
    U[维护品牌与别名] --> Q[创建监测问题]
    Q --> J[提交采集任务]
    J --> W[后台 Worker 领取任务]
    W --> A[模型 API]
    W --> B[Playwright 网页采集]
    A --> R[保存回答和来源]
    B --> R
    R --> M[匹配品牌及别名]
    M --> S[更新回答记录并清理统计缓存]
    S --> UI[工作台查看结果]
```

用户先创建品牌，设置品牌名称、别名和问题。例如，监测“有哪些适合小团队的知识库工具”，再查看回答是否提到了目标品牌。问题本身是否已经提及品牌会单独记录，统计时区分自然提及和问题引导提及。

品牌提及使用名称和别名的字符串匹配。平台保存原始回答，便于回看匹配依据。

### 服务架构

```mermaid
flowchart TD
    UI[React + TypeScript 工作台] --> N[Nginx]
    N --> API[FastAPI 接口]
    API --> AUTH[FastAPI Users 登录与资源归属检查]
    AUTH --> DB[(SQLite)]
    API --> REDIS[(Redis 缓存与限流)]
    subgraph BACKEND[FastAPI 后端进程]
        W[后台 Worker]
        H[心跳与租约检查]
    end
    DB -->|领取 queued 任务| W
    W --> P[DeepSeek API / Playwright]
    P -->|回答与来源| W
    W -->|保存结果与状态| DB
    W -->|结果提交后清理缓存| REDIS
    H -->|检查执行状态| DB
```

| 模块 | 负责的事情 |
| --- | --- |
| React / Vite | 登录、品牌、问题、采集任务、回答记录和统计工作台 |
| FastAPI / FastAPI Users | HTTP 接口、邮箱注册登录、登录令牌及退出撤销 |
| SQLAlchemy Async / Alembic | 数据访问、事务和数据库迁移 |
| SQLite | 用户、品牌、问题、任务、输入快照和回答 |
| Redis | 统计缓存、登录与任务提交限流 |
| Worker / Provider | 后台领取任务，调用 API 或浏览器渠道，保存采集结果 |
| Nginx / Docker Compose | 提供静态页面、转发 API 请求和启动服务 |

登录使用数据库保存的 Bearer 令牌。业务接口沿品牌检查资源归属，用户只能访问自己的品牌、问题、任务和回答。Redis 缓存命中前同样需要通过归属检查。

### 采集任务怎么执行

```mermaid
sequenceDiagram
    participant U as 前端
    participant A as FastAPI
    participant D as SQLite
    participant W as Worker
    participant P as 采集渠道
    U->>A: 提交问题和 Idempotency-Key
    A->>A: 检查登录、归属和提交限额
    A->>D: 同一事务保存 Job、输入快照和幂等记录
    A-->>U: 返回 jobId
    W->>D: 原子领取任务并写入执行令牌、租约
    W->>P: 按任务快照采集回答
    loop 任务执行期间
        W->>D: 心跳续租
    end
    P-->>W: 返回回答和来源
    W->>D: 核对执行令牌，保存回答和成功状态
    U->>A: 查询任务状态与结果
    A-->>U: 返回进度、回答和统计
```

重复提交同一个 `Idempotency-Key` 会返回已有任务。Worker 在等待模型时不持有数据库事务，领取和写回分别使用短事务。租约过期的任务由恢复逻辑处理，旧执行者不能覆盖新状态；不确定是否已完成的外部请求不会自动重发。

Worker 是后端进程中的异步任务，数量由 `GEO_WORKER_COUNT` 控制。任务保存在 SQLite，不依赖内存队列保存进度。

## 启动项目

### 1. 启动演示环境

安装 Git、Docker 和 Docker Compose。Windows 使用 Docker Desktop 时选择 Linux 容器模式。以下 PowerShell 命令在仓库根目录执行：

```powershell
git clone https://github.com/hac-ce/GEO.git
cd GEO

# 首次启动复制；已有配置不要覆盖
if (-not (Test-Path docker/.env.docker)) { Copy-Item docker/.env.docker.example docker/.env.docker }

docker compose --env-file docker/.env.docker -f docker/compose.yaml config --quiet
docker compose --env-file docker/.env.docker -f docker/compose.yaml up -d --build
docker compose --env-file docker/.env.docker -f docker/compose.yaml ps
```

打开 **http://127.0.0.1:8085**，在登录页面注册邮箱账号，再登录工作台。容器启动时会自动运行数据库迁移。

默认 `GEO_MODE=demo`，使用模拟回答，不需要模型 API Key。演示环境和真实采集环境使用不同的数据库文件。

### 2. 使用工作台

1. 创建品牌，填写名称和别名。
2. 在品牌下创建监测问题，选择需要采集的问题和渠道。
3. 提交采集任务，在任务页面查看排队、执行和完成状态；尚未执行的任务可以取消。
4. 打开回答记录，查看正文、采集时间、来源和品牌提及结果。
5. 在概览中查看统计；问题、回答和品牌列表支持分页。

### 3. 使用真实模型 API

修改 `docker/.env.docker`：

```dotenv
GEO_MODE=live
DEEPSEEK_API_KEY=替换为自己的API密钥
```

重新创建服务使环境变量生效：

```powershell
docker compose --env-file docker/.env.docker -f docker/compose.yaml up -d
```

重新注册或使用真实环境已有账号登录，在采集渠道中选择 API。当前 API 渠道调用 DeepSeek 的 `deepseek-chat`；密钥只配置在后端。演示环境中的账号和业务数据不会自动复制到真实环境。

### 4. 可选的网页采集

网页渠道通过 Playwright 打开豆包页面，发送监测问题并读取回答。浏览器资料按用户隔离，需要先由本人完成登录和验证码。

默认 Docker 镜像不安装浏览器，`GEO_BROWSER_ENABLED=false`。本机使用时，安装 Python 依赖和 Playwright Chromium，在根目录 `.env` 中设置 `GEO_BROWSER_ENABLED=true`、`GEO_BROWSER_CHANNEL=chromium`。在与后端相同的 Python 环境中，执行以下命令打开登录窗口：

```powershell
# 将 3 换成当前账号的用户 ID，可通过 GET /api/auth/me 查询
python -m backend.app.services.browser_provider --login-user 3
```

登录完成后关闭窗口，后续采集复用该用户的浏览器资料。Docker 部署还需要在镜像构建时启用 `INSTALL_BROWSER=true`，并为同一数据目录准备登录资料；仅修改开关不会安装浏览器。

## 配置与维护

常用配置在 `docker/.env.docker`：

| 配置项 | 默认值 | 用途 |
| --- | --- | --- |
| `GEO_HTTP_PORT` | `8085` | 本机访问端口 |
| `GEO_MODE` | `demo` | `demo` 使用模拟回答，`live` 使用真实渠道 |
| `GEO_WORKER_COUNT` | `2` | 每个后端进程的 Worker 数量 |
| `GEO_JOB_LEASE_SECONDS` | `60` | 任务租约时长 |
| `GEO_JOB_HEARTBEAT_SECONDS` | `15` | 心跳续租间隔 |
| `GEO_REDIS_TTL` | `60` | 统计缓存有效期，单位为秒 |
| `GEO_COLLECTION_RATE_LIMIT` | `10` | 每个限流窗口允许提交的采集次数 |
| `GEO_RATE_WINDOW_SECONDS` | `60` | 限流窗口长度，单位为秒 |

```powershell
# 查看后端日志
docker compose --env-file docker/.env.docker -f docker/compose.yaml logs --tail 100 backend

# 检查就绪状态
Invoke-RestMethod http://127.0.0.1:8085/api/health/ready

# 停止容器，保留数据卷
docker compose --env-file docker/.env.docker -f docker/compose.yaml down
```

`geo_data` 卷保存 SQLite，`redis_data` 卷保存 Redis 数据。备份应用数据时保留数据库；不要使用 `down -v` 删除已有数据卷。默认只向本机开放前端端口，后端和 Redis 在容器网络中通信。

常见问题：

- 看到了模拟回答：检查 `GEO_MODE`，修改 env 后需要重新创建容器。
- 登录后没有原来的品牌：确认是否切换了 demo/live 环境，或使用了另一个账号。
- 任务一直排队：查看后端容器和 Worker 日志；Worker 随后端启动。
- API 任务失败：检查后端密钥配置和返回错误，demo 模式不验证真实密钥。

## 代码与文档

```text
backend/app/api/       HTTP 路由
backend/app/core/      认证、日志、限流和配置
backend/app/database/  ORM 模型、数据库引擎与 Session
backend/app/services/  Worker、Provider、缓存和业务服务
backend/migrations/   Alembic 数据库迁移
frontend/src/         React 页面和 API 客户端
docker/               Dockerfile、Compose 和 Nginx 配置
```

业务接口见 [后端路由](backend/app/api/routes.py)，任务领取、心跳和结果写回见 [Worker](backend/app/services/worker.py)，认证配置见 [登录模块](backend/app/core/auth.py)。容器启动配置见 [Compose](docker/compose.yaml)。

第三方来源与许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
