# 开发指南

[首页](Home) · [English](en-US-Development)

使用仓库固定工具链：Node.js 22.23.1、pnpm 9.12.2、Python 3.11.15。Web 位于 apps/web，API 与 Worker 位于 apps/api-python，KMP/Android/iOS 位于 apps/mobile。共享阅读与设计契约位于 packages。

克隆仓库后按锁文件安装依赖。Windows 开发入口为 `pnpm dev:test:windows`；其他环境读取根 README 与 API README。空数据首次启动通过向导创建管理员。

验证按[测试策略](https://github.com/GMD170629/ermao-library/blob/develop/docs/testing/test-execution-policy.md)选择实际受影响模块。发布版本使用 `pnpm release:validate --tag v1.0.2`。Android 在 apps/mobile 执行 `./gradlew :androidApp:assembleRelease :androidApp:lintRelease`，默认产物未签名；正式发布还需签名与真机验收。Windows 默认 Android，macOS 默认 iOS 真机。

业务边界、允许的依赖补丁、机器契约生成和双语要求以[工程规范](https://github.com/GMD170629/ermao-library/blob/develop/docs/engineering-standards.md)、AGENTS.md 与当前 Accepted ADR 为准；不手改生成文件，不提交私钥、数据库或真实书库内容。
