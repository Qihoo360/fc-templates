# Toonflow AppMkt 适配

Toonflow v2.0.10 是一个开源 AI 短剧、漫剧和视频创作平台。本模板使用单个 FC 自定义容器、Basic Auth 和 Polefs 保存服务器工作区数据；模型参数可在首次启动时注入。

## 运行边界

- Web UI/API 监听容器端口 3000。
- Polefs 挂载到 `/data`，应用数据目录为 `/data/toonflow`。
- 首期固定单实例，桌面端、移动端、设备互联和外部浏览器能力不在本模板支持范围。
- `/healthz` 用于进程探针；业务访问需要 Basic Auth。

## 必填配置

- `TOONFLOW_AUTH_USERNAME`：Basic Auth 用户名。
- `TOONFLOW_AUTH_PASSWORD`：至少 16 位的 Secret 密码。
- `POLEFS_VOLUME`：持久化卷名称。

## 模型配置

首次启动可以填写平台参数 `OPENAI_URL`、`OPENAI_API_KEY`、`OPENAI_MODELNAME` 和可选的 `TOONFLOW_MODEL_PROTOCOL`，应用会把它们写入 Toonflow 的语言模型供应商设置。三项核心参数必须同时填写；全部留空时，部署后仍可在页面配置。

`s.yaml` 负责平台参数与容器环境变量之间的显式映射；应用初始化代码再将它们转换成 `settings.customProviders`：

| 市场参数 | 容器环境变量 | Toonflow 配置 |
|---|---|---|
| `OPENAI_URL` | `TOONFLOW_MODEL_API_URL` | `customProviders[].apiUrl` |
| `OPENAI_MODELNAME` | `TOONFLOW_MODEL_NAME` | `customProviders[].models[0].id/label` |
| `OPENAI_API_KEY`（Secret） | `TOONFLOW_MODEL_API_KEY` | `customProviders[].apiKey` |

市场输入不再使用这三个 `TOONFLOW_MODEL_*` 名称；本地直接启动镜像时仍使用容器环境变量。`TOONFLOW_MODEL_PROTOCOL` 保持为可选参数，默认 `openai-completions`。

可选的 `TOONFLOW_MEDIA_APIMART_API_KEY` 与 `TOONFLOW_MEDIA_APIMART_REGION` 会初始化内置 APIMart 媒体供应商。图片和视频模型目录来自 Toonflow 内置供应商，具体模型在节点中选择。

初始化按域只执行一次：已有用户供应商配置不会被覆盖，重启不会重复写入。模型 Key 通过 Secret 参数注入，不写入镜像或模板默认值。真实模型调用需由部署者在运行环境中单独验证。
