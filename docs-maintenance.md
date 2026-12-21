# 文档维护记录

## 2026-12-21

- 在首页增加 Tio WebVNC 文档入口，在项目目录「工具」中更新原有的 tio-websockify 条目。文档域名统一为 `tio-webvnc.io.nexus`，文档仓库为 `io-nexus/tio-webvnc-docs`。
- `pnpm run docs:build` 通过。用 Python 解析首页和项目页的 HTML，确认文档入口正确，项目页、Markdown 镜像、`llms-full.txt` 和 `ai/chunks.jsonl` 均包含文档、项目源码和文档源码链接。

## 2026-12-20

- 在首页和项目目录增加「工程工具与扩展」入口，收录生成器、BOM 和扩展库，更新框架、数据库、AI 与服务端项目说明。顶部 GitHub 链接指向 io-nexus 组织。
- `pnpm install --frozen-lockfile`、`pnpm run docs:build` 通过。本站没有 `docs:check`；用 Python 解析生成的 HTML，确认首页链接命中对应标题，十个项目的源码地址也都出现在项目页、Markdown 镜像及 `llms-full.txt` 中。
