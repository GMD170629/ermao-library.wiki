# 安装与更新

[返回首页](Home) · [English](en-US-Installation) · [快速开始](zh-CN-Quick-Start)

> v1.1.0 仅更新 Docker／fnOS，不构建或提供新的 APK／IPA；手机端继续使用已有安装包。

## Android v1.0.2 安装

正式包名为 `com.ermao.library`，版本 1.0.2（versionCode 3），最低 Android 8.0 / API 26。从 [GitHub Releases](https://github.com/GMD170629/ermao-library/releases) 下载正式 APK 与同名 .sha256 文件并校验，再允许下载工具安装该 APK。连接同版本服务端并登录。

Beta 使用 `com.ermao.library.beta`，与正式版可共存，需独立登录。已有同包名开发版可能因签名不同无法覆盖安装；不要通过清数据或卸载绕过，先确认备份与所需保留数据。iOS 版本同步不代表此次交付 IPA。

1.0 验收面向全新应用数据，不承诺从 0.x 直接升级。请保留旧存储，使用独立的数据目录初始化。先部署匹配的后端，再安装新版客户端；卷册源文件删除接口应先更新。

v1.0.0 正式 Android 可直接覆盖升级至 v1.0.2，保留应用数据。fnOS 在 v1.1.0 Release 下载 `ermao-books-1.1.0-all.fpk` 及 SHA-256；Docker 版本镜像为 `gamersgu/shuku-starship-web:1.1.0`，支持 amd64/arm64。

## 部署要求

- 安装 Docker Engine 和 Docker Compose v2
- 支持 `linux/amd64` 或 `linux/arm64`
- 为应用准备持久化存储目录和书库目录
- 确保映射端口可从需要使用的设备访问

生产环境推荐使用仓库提供的 [`docker-compose.prod.yml`](https://github.com/GMD170629/ermao-library/blob/main/docker-compose.prod.yml)，镜像为 `gamersgu/shuku-starship-web:prod`。

## 目录与权限

| 宿主机目录 | 容器目录 | 用途 |
| --- | --- | --- |
| 你的书库目录 | `/libraries/books`（示例） | 原始读物及监控文件夹 |
| `${STORAGE_PATH:-./data/storage}` | `/app/storage` | SQLite、缓存、日志、会话密钥及其他应用数据 |

可以增加任意数量的书库挂载，例如 `/srv/books:/libraries/books` 和 `/srv/comics:/libraries/comics`，再从应用路径树中选择这些容器路径。

容器默认以 `1000:1000` 运行。可以通过 `PUID` 和 `PGID` 调整；对应用户必须能读写应用存储和上传目标，对仅用于扫描与阅读的现有书库至少需要读取权限。

Linux 示例：

```bash
id
sudo chown -R 1000:1000 ./library ./data/storage
sudo chmod -R u+rwX ./library ./data/storage
```

不要为了省事将数据目录设置为全员可写。NAS 上应使用其文件管理器或权限面板，将目录授权给容器所使用的 UID/GID。

## 使用 `.env`

可以在 `compose.yaml` 同目录创建 `.env`：

```dotenv
WEB_PORT=3000
PUID=1000
PGID=1000
STORAGE_PATH=./data/storage
```

## 启动和停止

```bash
docker compose up -d
docker compose ps
docker compose logs -f web
```

停止但保留数据：

```bash
docker compose down
```

## 应用内更新

支持该能力的部署可由管理员进入“设置 → 关于”，点击橙色状态条中的“下载更新”。下载、校验和解压完成后，点击“立即更新”，核对版本并确认。下载期间服务继续运行；安装时暂停队列领取、等待运行中的任务结束，再重启应用服务。期间请勿关闭容器或设备。刷新页面可继续查看状态。

旧部署需先通过 Docker 或 fnOS 安装包手动升级到 v1.1.0，之后的应用内更新从 GHCR 匿名下载对应版本资源，无需 GitHub 账号。请允许访问 ghcr.io 和 pkg-containers.githubusercontent.com；环境不兼容时按页面提示处理。

## 更新

更新前建议先执行应用内数据库备份，并备份整个 `STORAGE_PATH`。

```bash
docker compose pull
docker compose up -d
docker compose ps
```

更新后确认：

- 容器状态为 `healthy`
- `/api/health` 返回成功
- 能正常登录、查看书库和打开读物
- 导入 Worker 正常处理新文件

## 迁移到另一台设备

1. 停止旧设备上的容器。
2. 复制完整的 `STORAGE_PATH` 和所有已配置的书库宿主机目录。
3. 在新设备上保持 `/app/storage` 以及每个书库目录原有的容器挂载目标路径；数据库记录的是这些容器绝对路径。
4. 修正新设备上的 UID/GID 与目录权限。
5. 启动容器并验证数据库、封面和读物访问。

## 反向代理

如果通过域名和 HTTPS 访问：

- 将反向代理目标指向 `http://服务器地址:WEB_PORT`
- 转发常见的 `Host`、`X-Forwarded-For` 和 `X-Forwarded-Proto` 请求头
- 不要把内部 FastAPI 端口 `8000` 直接暴露到公网

## 卸载

`docker compose down` 只删除容器和网络，不删除宿主机挂载目录。确认不再需要数据后，再手动处理 `STORAGE_PATH` 和各个书库挂载。删除存储目录前务必先备份。
