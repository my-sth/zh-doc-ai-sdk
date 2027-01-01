# AI SDK Chinese Documentation

[简体中文](README.zh-CN.md) | [Read the mirror](https://my-sth.github.io/zh-doc-ai-sdk/) | [Official English documentation](https://ai-sdk.dev/docs/)

An unofficial, standalone Simplified Chinese mirror of the AI SDK v7 documentation, covering 305 documents from the official snapshot dated 2026-12-29 (UTC). The site preserves original routes, section anchors, code examples, and source links.

The reader is a static Astro site with navigation, syntax-highlighted code, copy buttons, light/dark themes, and local Pagefind search. Interactive examples link to the official site.

## Local development

Use Node.js 24.24+ and pnpm 11.24.

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm check
```

`pnpm check` runs unit tests, builds the static site, generates the Pagefind index, and checks internal links, heading anchors, and fenced code blocks. Build output is in `dist/`. The GitHub Pages workflow is in `.github/workflows/pages.yml`; the repository uses GitHub Actions as its Pages source.

An optional browser smoke test uses Playwright and a locally available Chromium executable. Provide `PLAYWRIGHT_MODULE` (if Playwright is not installed in this project), `CHROME_PATH`, and optionally `AXE_SCRIPT` for accessibility checks.

```sh
node scripts/smoke-browser.mjs . docs/ai-sdk-core/overview/ 工具
```

Set `VERIFY_ALL=1` to test every navigation entry.

## Sources and maintenance

- `src/content/docs/`: Chinese translations and the site index.
- `source/catalog.json` and `source/snapshot.json`: pinned English source catalog and snapshot, with SHA-256 checksums.
- [Translation conventions](source/TRANSLATION.md): source evidence, terminology, links, and maintenance.
- `packages/` and `skills/`: self-contained reader, utilities, and maintenance guidance from [Docs Mirror Kit](https://github.com/my-sth/docs-mirror-kit).

## Attribution and licensing

Original AI SDK documentation: Copyright 2023 Vercel, Inc. Source: [vercel/ai](https://github.com/vercel/ai) and [AI SDK documentation](https://ai-sdk.dev/docs/). The original documentation is licensed under the Apache License 2.0; see [LICENSE.txt](public/LICENSE.txt) and [NOTICE.txt](public/NOTICE.txt).

This independent Chinese translation and static adaptation are not official or endorsed by Vercel.
