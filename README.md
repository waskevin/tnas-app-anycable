# AnyCable for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://anycable.io/
- Docker 镜像：`anycable/anycable-go:latest-alpine`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name anycable --restart unless-stopped -e TZ=Asia/Shanghai anycable/anycable-go:latest-alpine
```

AnyCable 使用官方 `ANYCABLE_HOST=0.0.0.0`、`ANYCABLE_PRESET=broker` 和 Redis 广播配置，WebSocket/健康端口为容器 8080；Compose 已包含 Redis 依赖。仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
