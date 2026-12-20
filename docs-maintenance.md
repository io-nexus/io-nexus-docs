# 文档维护记录

## 2026-12-20

- 在首页和项目目录增加「工程工具与扩展」入口，收录生成器、BOM 和扩展库，更新框架、数据库、AI 与服务端项目说明。顶部 GitHub 链接指向 io-nexus 组织。
- `pnpm install --frozen-lockfile`、`pnpm run docs:build` 通过。本站没有 `docs:check`；用 Python 解析生成的 HTML，确认首页链接命中对应标题，十个项目的源码地址也都出现在项目页、Markdown 镜像及 `llms-full.txt` 中。
