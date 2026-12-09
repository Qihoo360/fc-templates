# Toonflow v2.0.10

`src/toonflow-web/Dockerfile` 指向 Harbor 镜像 `wfwqjs-eventing-zevent-pub/toonflow-appmkt:2.0.10.2`（模板可部署格式：去 Harbor 域名前缀和 digest 后缀）。该镜像为 B 线正式 Tag `wisgit.qihoo.net:5050/appmkt/templates/toonflow:2.0.10-r2`（manifest `sha256:7c43dd726f100945368e68a46a48f8330bfb9a796afca3b606650523e0035e87`，amd64）的同步副本，已于 2026-12-09 推送到 Harbor 并读回验证：远端 digest `sha256:7c43dd72…`、config `sha256:eaf9274b…`，与 wisgit 源镜像一致。FC 构建集群只能访问 harbor.qihoo.net，因此模板引用 Harbor 副本。
