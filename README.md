# Rein 官方交付包（Releases）

本仓库为 **Rein** 自托管代码搜索与 AI 问答平台的官方发布分发仓库，仅包含部署编排包与说明文档，不包含源码。

## 获取交付包

请前往右侧 **[Releases](https://github.com/rein-ai-tech/rein-releases/releases)** 页面下载对应版本的部署包：

| 部署包 | 适用场景 | 包含内容 |
|---|---|---|
| `rein-docker-compose-<version>.tar.gz` | 单机 / 虚拟机 Docker Compose 在线部署 | `docker-compose.yml`、`.env.example`、`config.json.example`、`DEPLOY.md`、`SHA256SUMS` |
| `rein-helm-<version>.tar.gz` | Kubernetes 集群 Helm 3 在线部署 | `rein-<chart-version>.tgz`、`values.example.yaml`、`DEPLOY.md`、`SHA256SUMS` |

## 镜像拉取凭据与纯内网离线包

- **在线部署**：解压交付包后，请参考包内 `DEPLOY.md`，使用授权方提供的只读拉取 Token 登录镜像仓库：
  ```sh
  docker login ghcr.io -u rein -p <只读拉取Token>
  ```
- **纯内网离线部署（Air-gapped）**：如需内置全部容器镜像的离线交付包（`rein-airgap-<version>-<arch>.tar.gz`），请联系授权方定向获取。
- **企业版离线许可证**：服务启动并完成首个 OWNER 管理员注册后，进入「设置 → 许可证」复制实例指纹与部署域名发给授权方，即可获取 `rein_ee_...` 离线许可证并在页面中直接激活。
