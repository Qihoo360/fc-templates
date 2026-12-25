# 应用介绍

本案例将 DeepSeek Harness `dsh-v0.3.0-rc.2` 部署到函数计算 FC。

DeepSeek Harness 是 DeepSeek AI 开源的 agent harness，提供 Web UI、模型会话、工作区管理、文件操作、Shell 工具、Web 工具和可扩展的 Agent 能力。当前版本集成 `@deepseek-ai/dsh-im-bundle` 与推推插件 `@q/dsh-im-connector-tuitui@0.1.0`。

| 入口 | 说明 |
| --- | --- |
| Web UI | Agent 对话和设置界面 |
| Bots | 推推等 IM 渠道的机器人、权限与应答 Agent 配置 |
| Model Settings | 模型供应商、模型与凭据配置 |
| Workspace | 管理持久化工作区和 Session |
| Agent Tools | 文件、Shell、Web、Session 和 Subagent 能力，实际范围受运行环境限制 |

* [GitHub 仓库](https://github.com/deepseek-ai/deepseek-harness)
* [DeepSeek Harness 文档](https://deepseek-harness.github.io/deepseek-harness/)

# 前期准备

使用该模板需要准备：

* 函数计算 FC 及可用部署区域
* 持久化文件存储卷
* 兼容 OpenAI API 的模型服务
* 模型服务 API Key
* Web 登录 Token

应用以 `appmkt` 用户运行，UID / GID 为 `10001:10001`。持久化卷挂载到 `/home/appmkt`。

# 部署 & 体验

* 通过智汇云官网 → 产品列表 → Serverless 开发 → 应用商店部署。
* 填写 Web 登录 Token、模型服务地址、模型名称和模型调用密钥。
* 选择或创建持久化存储卷。
* 部署完成后，通过函数详情页的 HTTP 域名访问 Web UI。
* 首次访问时，在 URL 查询参数中使用部署时填写的 `DSH_WEB_AUTH_TOKEN` 完成登录。

# 变量对齐

模板参数名称和默认值与 `v0.2.3` 保持一致，`s.yaml` 按 `v0.3.0` 实际读取的环境变量进行映射：

| 模板参数 | 运行期环境变量 | 说明 |
| --- | --- | --- |
| `DSH_WEB_AUTH_TOKEN` | `DSH_TOKEN` | Web 登录 Token |
| `OPENAI_URL` | `APIMKT_URL` | OpenAI 兼容模型服务 BaseURL |
| `OPENAI_MODELNAME` | `APIMKT_MODELNAME` | APIMKT 模型 ID |
| `OPENAI_API_KEY` | `APIMKT_API_KEY` | APIMKT 模型调用密钥 |
| `APPMKT_APP_OWNER` / `APPMKT_APP_NAME` / `APPMKT_APP_UUID` | 同名变量 | AppMkt SSO 初始化 |

模板同时固定注入 `HOME=/home/appmkt`、`DSH_HOME=/home/appmkt/.dsh`、`PORT=8080` 与 `DSH_PROXY_AUTHORITY=auto`。`SENSITIVE_MODE` 作为模板参数保留，应用进程不读取该变量。

运行期不再注入旧版 `DSH_WEB_AUTH_TOKEN`、`APIMKT_BASE_URL`、`DSH_WORKSPACE_PATH`、`DSH_DEFAULT_MODEL_PROVIDER` 和 `DSH_DEFAULT_MODEL`，这些变量在当前版本中不再被读取。

| 配置 | 路径或值 |
| --- | --- |
| Volume 挂载点 | `/home/appmkt` |
| `HOME` | `/home/appmkt` |
| Harness 数据目录 | `/home/appmkt/.dsh` |
| 默认工作区 | `/home/appmkt/workspaces` |
| 容器入口端口 | `8080` |

# 登录 Token

部署时必须填写 `DSH_WEB_AUTH_TOKEN`：

* 模板将该参数映射为运行期 `DSH_TOKEN`。
* Token 由部署参数注入运行时，不写入镜像。
* 应用启动日志不会打印完整 Token。
* 丢失 Token 后需要更新函数环境变量 `DSH_TOKEN` 并重启实例。

访问地址形式：

```text
https://<函数域名>/?token=<DSH_WEB_AUTH_TOKEN>
```

认证成功后，应用通过 HttpOnly、SameSite=Strict Cookie 维护会话。模板设置 `DSH_PROXY_AUTHORITY=auto`，反向代理会把发往应用的 `Host` 和 `Origin` 统一改写为实例内部地址，以便函数计算域名通过 Host / Origin 校验；该模式仍需依赖 `DSH_TOKEN`、受控入口和 HTTPS。

# 模型配置

应用启动时会执行 `001-apimkt-config.sh`：

* 当 `APIMKT_MODELNAME` 非空且配置中尚不存在 APIMKT provider 时，向 `$DSH_HOME/profiles/web/cordis.patch.yml` 写入 `apimkt` 供应商配置。
* 供应商使用 `openai-completions` 协议，BaseURL 取 `APIMKT_URL`，模型 ID 取 `APIMKT_MODELNAME`，密钥通过 `APIMKT_API_KEY` 引用。
* 已有 APIMKT 配置时保留现有配置，不覆盖用户的模型设置。
* 配置文件不保存 API Key。

实例的全局默认模型仍由镜像内模型目录决定，不会因为模板参数自动切换。部署后请在 Web UI 的 Model Settings 中选择 `APIMKT` 下由 `OPENAI_MODELNAME` 初始化的模型。

# 推推机器人

镜像已预装 `@deepseek-ai/dsh-im-bundle` 和 `@q/dsh-im-connector-tuitui@0.1.0`。模板保持参数不变，不增加 `TUITUI_*` 表单参数，也不在公开模板中写入真实机器人密钥。

`s.yaml` 为推推初始化预留空环境变量，并设置应答 Agent 的默认工作目录与模型：

* `TUITUI_APP_ID`、`TUITUI_APP_SECRET`、`TUITUI_ALLOW_FROM`：默认空，应用会跳过自动创建。
* `TUITUI_DISPATCH_CWD=/home/appmkt/workspaces`
* `TUITUI_DISPATCH_PROVIDER=apimkt`
* `TUITUI_DISPATCH_MODEL=${OPENAI_MODELNAME}`

如需在实例启动后自动创建名为「推推」的机器人，可在函数环境变量中配置 `TUITUI_APP_ID`、`TUITUI_APP_SECRET` 和 `TUITUI_ALLOW_FROM`（多个账号可用逗号或空白分隔）。同一应用 ID 的机器人已存在时会保留现有机器人、配置和数据，不覆盖用户修改；也可以直接在 Web UI 的 Bots 页面创建和调整机器人。

# 工作区和持久化

默认工作区为 `/home/appmkt/workspaces`，由镜像固定配置。

持久化目录包括：

* `/home/appmkt/.dsh`：Harness 配置、凭据、Profile、Session 和机器人配置。
* `/home/appmkt/workspaces`：默认工作区和用户工作文件。
* `/home/appmkt/.logs`：应用及服务运行日志。

重建容器时需要继续挂载相同的 Volume，才能保留配置、凭据、Session、机器人配置和工作文件。

# 资源和运行方式

模板使用一个常驻 Web 函数：

| 配置 | 值 |
| --- | --- |
| 容器端口 | `8080` |
| CPU | 2 |
| 内存 | 4096 MB |
| 最小实例数 | 1 |
| 最大实例数 | 1 |
| 实例并发 | 1 |
| 运行用户 | `appmkt` |
| 网络 | VPC |
| 存储访问 | `ReadWriteOncePod` |

应用依赖持久化文件系统和常驻进程。模板默认使用单实例，避免共享工作区产生文件锁和并发写入问题。

# 注意事项

* 模板 Dockerfile 当前引用 `wfwqjs-eventing-zevent-pub/deepseek-harness:0.3.0-rc.2-r1`；发布到 AppMKT 前必须确认该 Tag 已发布并可拉取，或替换为实际构建环境可访问的固定 Registry 镜像 Tag / digest。
* 镜像构建阶段需要从私有源 `https://registry.qnpm.qihoo.net/` 安装推推插件。
* 模型服务必须兼容 `openai-completions` 协议，实际支持的模型和请求字段由模型网关决定。
* 真实模型调用、FC 实际部署、VPC 出网、网络存储文件锁和反向代理行为需要在目标环境单独验证。
* Shell、Subprocess、SSH、Browser 和 Computer Use 能力可能受 FC 运行时权限、网络和系统依赖限制。
* 不建议多个实例共享同一个可写工作区；扩容前应验证 Session、SQLite / JSONL 和文件锁语义。
