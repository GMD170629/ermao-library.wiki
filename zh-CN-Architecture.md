# 系统架构

[返回首页](Home) · [English](en-US-Architecture) · [开发指南](zh-CN-Development)

生产环境使用单个统一镜像，对外提供一个 Web 端口。

```mermaid
flowchart LR
    Client["浏览器 / PWA"] -->|HTTP 3000| Web["Next.js Web"]
    Web -->|/api/*| API["FastAPI API<br/>127.0.0.1:8000"]
    API --> DB["SQLite"]
    API --> Storage["应用存储<br/>/app/storage"]
    Worker["Python Import Worker"] --> DB
    Worker --> Libraries["原始读物<br/>任意已挂载目录"]
    Worker --> Storage
    Web --> Libraries
```

## 组件

### Next.js Web

- Next.js 16、React 19、TypeScript 和 Tailwind CSS
- 提供桌面、移动端与 PWA 界面
- 负责书库、详情、设置、阅读器和播放器页面
- 将 `/api/*` 转发到容器内 FastAPI

### FastAPI API

- Python、FastAPI 和 SQLAlchemy
- 负责账户、书库数据、设置、备份、健康检查、OPDS 和媒体相关接口
- 启动时初始化或升级 SQLite schema
- 在统一容器内监听 `127.0.0.1:8000`

### Python Worker

- 持久化处理导入和监控队列
- 使用 Watchdog 发现监控目录变化
- 解析元数据、封面、章节、音频信息和漫画页面
- 使用 libmobi、EbookLib、lxml 和 Mutagen 等组件
- 可选地将支持的文本电子书转换为独立的派生 EPUB 卷册
- 异步处理元数据查询、旁车 OPF/封面回写和可恢复队列

### SQLite

SQLite 是当前唯一支持的数据库，默认位于：

```text
STORAGE_ROOT/database/shuku.sqlite3
```

数据库保存账户、作品、媒介版本、卷册资源、导入任务、逐卷阅读进度和系统设置等结构化数据。原始读物不存入数据库。

书库聚合固定为 `LibraryWork → LibraryMediaVersion → LibraryVolume → LibraryFile`。`LibraryMediaVersion` 只表示 `EBOOK / COMIC / AUDIOBOOK`，并以 `(workId, mediaKind)` 保证每个作品每种媒介最多一个。格式、出版信息、朗读者、封面、统计、进度和书签均以 `volumeId` 为资源边界。

## 文件边界

- `/monitor`：Compose 提供的默认书库挂载示例，不是固定根目录
- 其他已挂载目录：可从文件系统路径树选择任意真实存在、可读的绝对路径作为监控文件夹；上传目标还必须可写并位于已启用监控文件夹内
- `/app/storage`：数据库、会话密钥、缓存、日志和派生文件
- 原始文件在转换和导入后继续保留
- 目录级备份必须覆盖 `/app/storage` 和所有实际配置的书库挂载点

## 阅读器与播放器

- EPUB：通过官方 EPUB.js npm 依赖及项目自身适配层集成
- MOBI、AZW、AZW3、PRC、FB2、TXT：通过 Foliate 适配层直接阅读
- PDF：PDF.js
- 漫画：项目自研的漫画阅读适配器
- 有声书：HTML5 Audio 与项目播放器状态管理

阅读偏好以卷册阅读器为入口统一管理。EPUB 支持分页或滚动；漫画支持分页或垂直连续阅读；PDF 在 v0.5.1 固定使用分页模式。

EPUB.js 被视为不可修改的第三方依赖；阅读器行为由项目自己的控制器、输入处理和展示层通过其公共 API 实现。

Reader 公共合同使用 v3 卷册接口：`/api/reader/v3/volumes/{volumeId}/bootstrap`、`progress` 和 `bookmarks`。媒体文件使用 `/api/volumes/{volumeId}/file`。Reader v2 与旧 Edition 资源接口仅返回 HTTP 410，不再维护第二套业务实现。

## 国际化

Web 支持 `zh-CN` 和 `en-US`。界面消息由 `apps/web/i18n` 统一管理，日期、数字和动态内容应按当前语言环境格式化。

## 运行与健康检查

统一启动脚本运行：

```text
uvicorn app.main:app
python -m app.worker.main
node apps/web/server.js
```

健康检查入口：

```text
/api/health
/api/system/health
```

部署时只需暴露 Web 端口。API 和 Worker 在统一容器内部协作。
