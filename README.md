# Nginx with QUIC/HTTP3 Support

[![Build and Push Nginx with QUIC](https://github.com/ZBaimo/Nginx-quic/actions/workflows/build.yml/badge.svg)](https://github.com/ZBaimo/Nginx-quic/actions/workflows/build.yml)
[![GHCR Image](https://img.shields.io/badge/ghcr.io-nginx--quic-blue.svg)](https://github.com/ZBaimo/Nginx-quic/pkgs/container/nginx-quic)
[![Docker Hub](https://img.shields.io/badge/docker.io-nginx--quic-blue.svg)](https://hub.docker.com/r/zbaimo/nginx-quic)

支持 HTTP/3 (QUIC) 协议的 Nginx Docker 镜像，从源码编译 Nginx 和 OpenSSL。版本号见 [`versions.env`](versions.env)。

## ✨ 特性

- HTTP/3 (QUIC) + HTTP/2 支持
- 多架构：linux/amd64、linux/arm64
- 自动构建并发布到 Docker Hub 和 GHCR
- 一个文件管理版本号和自动更新
- 基于 Alpine Linux，镜像轻量

## 🚀 快速开始

默认配置启用了 HTTPS，**启动前必须提供证书**（`ssl/cert.pem` 和 `ssl/key.pem`）。

```bash
git clone https://github.com/ZBaimo/Nginx-quic.git && cd Nginx-quic

# 生成测试证书（生产环境请使用正式证书）
chmod +x generate-ssl.sh && ./generate-ssl.sh
```

### 使用预构建镜像

```bash
docker run -d --name nginx-quic \
  -p 80:80 -p 443:443 -p 443:443/udp \
  -v "$PWD/ssl:/etc/nginx/ssl:ro" \
  zbaimo/nginx-quic:latest
```

GHCR 镜像地址：`ghcr.io/zbaimo/nginx-quic:latest`

### 使用 Docker Compose

新建一个目录，放入 `ssl/cert.pem` 和 `ssl/key.pem`，再创建 `docker-compose.yml`：

```yaml
services:
  nginx-quic:
    image: zbaimo/nginx-quic:latest
    container_name: nginx-quic
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"   # QUIC / HTTP3
    volumes:
      - ./ssl:/etc/nginx/ssl:ro
      # 需要自定义时取消注释（对应文件必须存在）
      # - ./nginx.conf:/etc/nginx/nginx.conf:ro
      # - ./default.conf:/etc/nginx/conf.d/default.conf:ro
      # - ./html:/usr/share/nginx/html:ro
    environment:
      - TZ=Asia/Shanghai
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "--no-check-certificate", "https://127.0.0.1/"]
      interval: 30s
      timeout: 3s
      retries: 3
```

```bash
docker compose up -d      # 启动
docker compose ps         # 查看状态
docker compose logs -f    # 查看日志
```

### 本地构建运行

```bash
# docker-compose.yml 会挂载 ./html，需先放一个首页
mkdir -p html && echo '<h1>Nginx with QUIC</h1>' > html/index.html

docker compose --env-file versions.env up -d --build
```

## 📦 版本管理

所有版本和更新设置都在 `versions.env` 中：

```bash
NGINX_VERSION=1.31.11
OPENSSL_VERSION=4.1.1
# 自动检查更新：on 开启，off 关闭
AUTO_UPDATE=on
# 检查间隔（天）：1=每天，7=每周
CHECK_INTERVAL_DAYS=7
```

QUIC 内置于 Nginx，没有单独的版本号。注释需单独成行。

- **手动指定版本**：修改版本号并推送到 `main`。如需长期固定，请设置 `AUTO_UPDATE=off`。
- **自动更新**：到检查日时，如有新版本会更新 `versions.env`、提交并构建。Nginx 跟随官网下载页的首个版本（主线版）。

## 🔄 CI/CD 自动构建

| 触发方式 | 行为 |
|----------|------|
| 推送 `versions.env`、`Dockerfile`、`nginx.conf`、`default.conf` 或 `build.yml` 到 `main` / `develop` | 按文件中的版本构建 |
| 针对 `main` 的 Pull Request | 仅构建，不推送 |
| 定时任务（每天 00:00 UTC） | 开启自动更新且到检查日时检查，有新版本才构建 |
| 手动运行 | `AUTO_UPDATE=on` 时先检查更新，然后构建 |

同一分支的并发构建会自动取消，只保留最新一次。

发布镜像需要在仓库 Secrets 中设置 `DOCKERHUB_USERNAME` 和 `DOCKERHUB_PASSWORD`。

## ✅ 验证

```bash
# 查看版本和编译参数
docker run --rm zbaimo/nginx-quic:latest nginx -V

# 测试 HTTP/3（需支持 HTTP/3 的 curl，-k 用于自签名证书）
curl -kI --http3-only https://localhost
```

## ⚙️ 配置说明

### 端口

| 端口 | 协议 | 说明 |
|------|------|------|
| 80/tcp | HTTP | 重定向到 HTTPS |
| 443/tcp | HTTPS | HTTP/1.1、HTTP/2 |
| 443/udp | QUIC | HTTP/3 |

### 核心配置

- **QUIC**：`quic_retry on`、`quic_gso on`
- **TLS 1.3 0-RTT**：`ssl_early_data on`（存在重放风险，反向代理非幂等接口时请注意）
- **Gzip**：压缩常见文本类型
- **状态页**：`/status`（默认对外开放，生产环境请限制访问）

### 自定义配置

```bash
docker run -d \
  -p 80:80 -p 443:443 -p 443:443/udp \
  -v "$PWD/nginx.conf:/etc/nginx/nginx.conf:ro" \
  -v "$PWD/default.conf:/etc/nginx/conf.d/default.conf:ro" \
  -v "$PWD/ssl:/etc/nginx/ssl:ro" \
  zbaimo/nginx-quic:latest
```

## 📝 版本历史

| 日期 | Nginx | OpenSSL | 镜像标签 |
|------|-------|---------|----------|
| 2026-12-21 | 1.31.11 | 4.1.1 | `v26.12.21` |
| 2026-05-17 | 1.30.0 | 4.0.0 | `v26.5.17` |

## 📚 参考

- [Nginx QUIC 文档](https://nginx.org/en/docs/quic.html)
- [HTTP/3 explained](https://http3-explained.haxx.se/)

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

⭐ 如果这个项目对你有帮助，请给个 Star！
