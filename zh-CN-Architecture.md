# 系统架构

[返回首页](Home) · [English](en-US-Architecture) · [开发指南](zh-CN-Development)

统一服务端通过一个公开端口承载 Web 和 API，Python Worker 处理导入及后台任务；数据库使用 SQLite，原文件位于已配置的书库根目录。应用数据需持久化到 STORAGE_ROOT。

Web 使用 Next.js；后端使用 Python 3.11、FastAPI 与 SQLAlchemy。原生客户端以 KMP 共享业务和契约，Android Compose 与 iOS SwiftUI 各自拥有界面及平台 SDK 适配器，不嵌入 Web Reader。

数据身份是 LibrarySourceNode → LibraryBook → LibraryReadableResource → LibraryResourceAsset。来源节点记录路径树，图书聚合可独立打开的文件或目录资源，资产代表真实文件。进度归属 resourceId，媒体访问使用 assetId；不存在旧 Work → MediaVersion → Volume 层级。

第一方阅读进度使用 Reader v5。引擎提供完整 Locator，展示百分比独立传递；授权和保存协议由服务端及共享契约负责。可重排阅读器基于 Readium 集成，本地解析完整原文件；PDF、漫画和音频使用各自平台适配器。安全规则由版本化机器契约生成，不维护第二套策略。

详细职责和当前实现以[代码结构](https://github.com/GMD170629/ermao-library/blob/develop/docs/business-code-layering-and-refactoring.md)、[Reader 架构](https://github.com/GMD170629/ermao-library/blob/develop/docs/mobile-reader-architecture.md)及其已接受 ADR 为准。
