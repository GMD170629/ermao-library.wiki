# Docker 快速开始

[首页](Home) · [English](en-US-Quick-Start)

如果家里已经有人搭好了二毛图书，拿到服务器地址和账号就能[开始阅读](zh-CN-User-Guide)。想从飞牛应用中心安装，请看 [fnOS 安装步骤](zh-CN-Installation)。

## 1. 给书和阅读记录各留一个位置

在装有 Docker 和 Compose 的服务器上，进入准备长期使用的部署目录，运行 `mkdir -p data/storage library`。

- **`library`** 放原书。先放一本无 DRM 的 EPUB 或 TXT，稍后用它试读。
- **`data/storage`** 保存账号、进度、封面和设置。更新容器时保留这个目录。

已有藏书可以直接用。把下面的 `./library` 换成原书目录的绝对路径，例如 `/srv/books`，右侧的 `/libraries/books` 保持不变。

## 2. 启动服务

将下面的内容保存为部署目录下的 `compose.yaml`。默认用户 `1000:1000` 需要能读写数据目录、读取原书。NAS 上的用户编号不同时，先[设置目录权限](zh-CN-Configuration)。

```yaml
services:
  web:
    image: gamersgu/shuku-starship-web:prod
    restart: unless-stopped
    user: "${PUID:-1000}:${PGID:-1000}"
    environment:
      STORAGE_ROOT: /app/storage
      PORT: 3000
      HOSTNAME: 0.0.0.0
    ports:
      - "3000:3000"
    volumes:
      - ./data/storage:/app/storage
      - ./library:/libraries/books
```

在同一目录运行 `docker compose up -d`。首次启动需要下载镜像并准备运行文件，容器刚启动时网页可能还打不开。

## 3. 打开第一本书

假设服务器的局域网地址是 `192.168.1.10`，在电脑浏览器打开 `http://192.168.1.10:3000`。请换成自己服务器的地址。

1. 填写用户名、登录账号和密码，点「创建账户」。用户名用于显示，登录时用的是登录账号。
2. 点「添加书库」，名称填「书房」，路径填 `/libraries/books`，组织方式选「单本」。
3. 点「添加」，回到列表再点「确认」。首次导入可能需要一点时间。
4. 回到首页，在「最近加入」点书的封面，选「开始阅读」。

准备导入整套漫画或有声书时，先看看[同一批文件在两种组织方式下的区别](zh-CN-Import-Guide)。
