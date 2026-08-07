# 配置说明

[返回首页](Home) · [English](en-US-Configuration) · [安装与更新](zh-CN-Installation)

生产部署主要由 Compose 挂载和应用内“设置”共同管理。不要把旧版 `.env` 示例中出现过的变量直接当成当前功能；以下只列出当前部署流程实际使用的项目。

## Compose 变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `WEB_PORT` | `3000` | 宿主机对外提供的 Web 端口 |
| `PUID` | `1000` | 容器进程使用的用户 ID |
| `PGID` | `1000` | 容器进程使用的组 ID |
| `STORAGE_PATH` | `./data/storage` | 宿主机上的持久化应用数据目录 |

可在 `compose.yaml` 同目录创建 `.env`：

```dotenv
WEB_PORT=3000
PUID=1000
PGID=1000
STORAGE_PATH=./data/storage
```

统一镜像会在持久化应用存储中生成并复用会话密钥；迁移时必须复制完整的 `STORAGE_PATH`，不要只复制数据库文件。

## 应用存储与书库挂载

容器内的 `STORAGE_ROOT` 默认为 `/app/storage`，用于数据库、会话密钥、缓存、日志和其他应用数据。它不是书库目录。

每个宿主机书库都需要先挂载到容器可见的路径，例如：

```yaml
volumes:
  - ${STORAGE_PATH:-./data/storage}:/app/storage
  - /srv/books:/libraries/books
  - /srv/comics:/libraries/comics
```

随后在路径树中选择相应的容器路径作为监控文件夹。监控文件夹可以是应用运行环境中任意真实存在、可读的绝对目录；浏览器上传的目标目录还必须可写，并位于已启用的监控文件夹内。Docker 部署中不要填写只在宿主机存在、但没有映射进容器的路径。

## 应用内设置

当前界面中的主要配置入口如下：

- “设置 → 书库来源和导入”：监控文件夹、文件管理、导入记录、文件稳定性、允许后缀和忽略规则
- “设置 → 智能整理”：本地元数据顺序、外部元数据来源和旁车 OPF/封面写回
- “设置 → 邮件与 Kindle”：当前用户的 Kindle 邮箱和发送记录；系统管理员可配置全局 SMTP
- “设置 → OPDS”：服务开关和第三方阅读器可访问的公开 URL
- “设置 → 数据和系统”：数据库备份与恢复
- “设置 → 系统健康检查 / 系统日志”：运行状态与诊断信息

SMTP、Kindle 收件地址和 OPDS 公开 URL 应在上述页面保存，不需要在 Compose 示例中重复声明。

## 反向代理

将反向代理目标指向 `http://服务器地址:WEB_PORT`，并转发 `Host`、`X-Forwarded-For` 和 `X-Forwarded-Proto`。外部只需暴露 Web 端口；不要把容器内 FastAPI 端口 `8000` 直接开放到公网。

使用 OPDS 时，请在“设置 → OPDS”中填写第三方阅读器实际能够访问的 HTTPS 地址。OPDS 使用二毛图书账户进行 HTTP Basic 认证，不要在日志、截图或公开配置中泄露地址和凭据。

## 修改后生效

应用内设置保存后按界面提示立即或由后台任务生效。修改 Compose 或 `.env` 后执行：

```bash
docker compose up -d
docker compose logs --tail=100 web
```
