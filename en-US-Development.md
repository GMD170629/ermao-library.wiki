# Development Guide

[Home](Home) · [简体中文](zh-CN-Development)

Use the pinned toolchain: Node.js 22.23.1, pnpm 9.12.2, and Python 3.11.15. Web lives in apps/web, API and worker in apps/api-python, and KMP/Android/iOS in apps/mobile. Reader and design contracts live under packages.

Install dependencies from the lockfiles after cloning. Windows development uses `pnpm dev:test:windows`; consult the root and API READMEs for other environments. Create the administrator through first-run setup with fresh data.

Select affected module checks using the [test policy](https://github.com/GMD170629/ermao-library/blob/develop/docs/testing/test-execution-policy.md). Validate release metadata with `pnpm release:validate --tag v1.0.1`. In apps/mobile, `./gradlew :androidApp:assembleRelease :androidApp:lintRelease` creates an unsigned release build; publication also requires signing and physical-device acceptance. Windows defaults to Android and macOS to physical iOS targets.

Follow [engineering standards](https://github.com/GMD170629/ermao-library/blob/develop/docs/engineering-standards.md), AGENTS.md, and accepted ADRs for boundaries, approved dependency patches, contract generation, and localization. Do not edit generated files or commit keys, databases, or real library content.
