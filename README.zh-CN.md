# AI SDK 中文文档

[English](README.md) | [阅读中文镜像](https://my-sth.github.io/zh-doc-ai-sdk/) | [官方英文文档](https://ai-sdk.dev/docs/)

AI SDK v7 官方英文文档的非官方独立简体中文镜像，覆盖截至 2026-12-29（UTC）官方快照中的 305 篇文档。本站保留官方路由、章节锚点、代码示例和原文链接。

阅读器基于 Astro 静态构建，支持导航、代码高亮与复制、明暗主题及 Pagefind 本地搜索。互动示例仍引导至官方站点。

## 本地开发

使用 Node.js 24.24+ 和 pnpm 11.24。

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm check
```

`pnpm check` 执行单元测试、静态构建、Pagefind 索引生成，并校验内部链接、标题锚点及围栏代码块。构建产物位于 `dist/`。GitHub Pages 工作流位于 `.github/workflows/pages.yml`，仓库使用 GitHub Actions 作为 Pages 发布来源。

浏览器冒烟测试为可选功能，使用 Playwright 和本机可用的 Chromium。若项目中未安装 Playwright，请提供 `PLAYWRIGHT_MODULE`；可设置 `CHROME_PATH` 和用于无障碍检查的 `AXE_SCRIPT`。

```sh
node scripts/smoke-browser.mjs . docs/ai-sdk-core/overview/ 工具
```

设置 `VERIFY_ALL=1` 可以遍历全部导航页。

## 来源与维护

- `src/content/docs/`：中文译文和站点目录。
- `source/catalog.json` 与 `source/snapshot.json`：固定英文目录与源文快照，包含 SHA-256 校验值。
- [翻译规范（英文）](source/TRANSLATION.md)：来源证据、术语、链接及维护约定。
- `packages/` 和 `skills/`：基于 [Docs Mirror Kit](https://github.com/my-sth/docs-mirror-kit) 的独立阅读器、工具和维护指引。

## 版权与许可

AI SDK 原始文档 Copyright 2023 Vercel, Inc.，来自 [vercel/ai](https://github.com/vercel/ai) 与 [AI SDK 文档](https://ai-sdk.dev/docs/)，原始文档采用 Apache License 2.0。参见 [LICENSE.txt](public/LICENSE.txt) 和 [NOTICE.txt](public/NOTICE.txt)。

本站是独立中文译本与静态页面适配，并非 Vercel 官方或认可的翻译。
