# 项目目录

## Web 框架与基础库

| 项目 | 介绍 | 链接 |
| --- | --- | --- |
| tio-boot | 基于 Java AIO 和 t-io 的 Web 框架，提供 HTTP 路由、SSE 推送、WebSocket 消息分发和公网地址检查工具。 | [文档](https://tio-boot.com/) · [GitHub](https://github.com/io-nexus/tio-boot) |
| aio-socket | 异步非阻塞的 Java IO 库，通过内存页池复用缓冲区。代码出自 smart-socket。 | [GitHub](https://github.com/io-nexus/aio-socket) |
| jfinal-aop | 从 JFinal 独立出来的 AOP 与依赖注入库，也是 tio-boot 的 Bean 容器。 | [文档](https://jfinal-aop.io.nexus/) · [GitHub](https://github.com/io-nexus/jfinal-aop) |
| java-model | 共用的注解、数据源信息、游标分页模型和 SSE 数据包。 | [GitHub](https://github.com/io-nexus/java-model) |
| hotswap-classloader | 基于 JVM 的动态类加载器，用于开发时热加载。 | [GitHub](https://github.com/litongjava/hotswap-classloader) |

## 工程工具与扩展

新项目可从生成器开始。已有项目可以单独导入 BOM 管理版本，再声明需要的依赖。导入 BOM 不会自动启用任何服务。

| 项目 | 介绍 | 链接 |
| --- | --- | --- |
| tio-boot-generator | 用 Java API 生成 JDK 21 单体或 Nacos 服务工程，可预览模板、写入文件或导出 ZIP。 | [用法与示例](https://github.com/io-nexus/tio-boot-generator#readme) |
| nexus-bom | 集中管理 `nexus.io` 组件的 Maven 版本，支持应用按需选择模块。 | [导入示例](https://github.com/io-nexus/nexus-bom#readme) |
| tio-boot-extensions | 按模块接入数据库、Redis、WebSocket 跨实例转发、短信、邮件、模板、OAuth 和对象存储。 | [文档](https://tio-boot.com/zh/74_tio-boot-extensions/) · [GitHub](https://github.com/io-nexus/tio-boot-extensions) |

## 数据库

| 项目 | 介绍 | 链接 |
| --- | --- | --- |
| java-db | 提供 ActiveRecord、Row、SQL 模板、事务与 JDBC 表结构查询；Redis 工具支持原子取值删除和延迟队列。 | [文档](https://java-db.io.nexus/) · [GitHub](https://github.com/io-nexus/java-db) |
| api-table | 基于 java-db 的数据表操作工具，支持资源 CRUD、字段规则、读写回调和 HTTP 路由。 | [文档](https://api-table.io.nexus/) · [GitHub](https://github.com/io-nexus/api-table) |

## 微服务与后台

| 项目 | 介绍 | 链接 |
| --- | --- | --- |
| tio-cloud | 为 tio-boot 提供基于接口的 RPC、Nacos 多服务注册、服务发现、负载均衡和 API 网关。 | [文档](https://tio-boot.com/zh/78_tio-cloud/) · [GitHub](https://github.com/io-nexus/tio-cloud) |
| tio-boot-admin | 基于 tio-boot 的后台管理中间层，复用数据库、Redis、对象存储、邮件和 OAuth 扩展。 | [文档](https://tio-boot.com/zh/75_tio-boot-admin/01.html) · [GitHub](https://github.com/io-nexus/tio-boot-admin) |

## AI

| 项目 | 介绍 | 链接 |
| --- | --- | --- |
| java-openai | 统一调用 OpenAI、Gemini、Claude 等平台，提供流式回调、用量选项与图片生成接口。 | [文档](https://java-openai.io.nexus/) · [GitHub](https://github.com/io-nexus/java-openai) |
| DeepSeek Code | 开源的 AI 编程助手，包含命令行 dcl 和桌面客户端 dcd，支持多种模型、工具审批、子代理、MCP 和定时任务，并提供 Java SDK。 | [文档](https://deepseek-code.io.nexus/) · [GitHub](https://github.com/deepseek-code-dev/deepseek-code) |
| HAPI | 在手机上接续电脑中的编程会话。上游采用 AGPL-3.0，分支增加 DeepSeek Code 接入。非官方手册区分公开功能与本地测试选项。 | [原作者仓库](https://github.com/tiann/hapi) · [非官方手册](https://hapi.io.nexus/) · [DeepSeek Code 分支](https://github.com/litongjava/hapi) · [文档仓库](https://github.com/deepseek-code-dev/hapi-docs) |
| DeepSeek Code TTS | 本地中英文语音合成，支持通过 dc-server HTTP API 或 Rust 库生成 WAV 音频。文档提供样音、模型缓存说明和性能实测。 | [文档](https://deepseek-code-tts.io.nexus/) · [GitHub](https://github.com/deepseek-code-dev/deepseek-code-tts-docs) |
| DeepSeek Browser Use | 面向 AI 智能体的有状态浏览器服务，基于 Java 21、tio-boot 和 Playwright。 | [文档](https://deepseek-browser-use.io.nexus/) · [GitHub](https://github.com/deepseek-code-dev/deepseek-browser-use) |
| deepseek-ocr.rs | Rust 文档识别工具，支持在本地运行 DeepSeek-OCR 和 PaddleOCR-VL 1.8，提供命令行与 HTTP API。 | [文档](https://deepseek-ocr.io.nexus/) · [GitHub](https://github.com/litongjava/deepseek-ocr.rs) |
| telegram-bot-plus | 基于 TelegramBots 的 Java 机器人开发套件，提供发送限流、429 重试和按聊天顺序处理更新。 | [文档](https://telegram-bot.io.nexus/) · [GitHub](https://github.com/litongjava/telegram-bot-plus) |
| max-translator-bot | 基于 telegram-bot-plus 和 tio-boot 的中英翻译机器人。 | [文档](https://telegram-bot.io.nexus/telegram-bot-plus/02) · [GitHub](https://github.com/litongjava/max-translator-bot) |
| java-llm-proxy | 支持多模型的大语言模型代理服务。 | [GitHub](https://github.com/litongjava/java-llm-proxy) |
| whisper-cpp-server | 基于 OpenAI Whisper 的 C/C++ 实现的实时语音识别服务。 | [GitHub](https://github.com/litongjava/whisper-cpp-server) |

## 工具

| 项目 | 介绍 | 链接 |
| --- | --- | --- |
| eshell | 面向多项目开发的 Windows 桌面终端（原 BranchTerm），包含本地终端 BranchTerm 与 SSH 工作台 eShell，将项目、会话和文件预览放在同一窗口。 | [文档](https://eshell.io.nexus/) · [Gitee](https://gitee.com/ppnt/eshell) |
| deploy | 轻量、自托管的 CI/CD 平台：项目负责构建与部署、任务负责一次性运维作业，含 Git 准备、运行日志、Hook 触发与中间件管理，提供 CLI 与 Web 界面。 | [文档](https://deploy.io.nexus/) · [Gitee](https://gitee.com/ppnt/deploy) |
| ByteFerry 使用手册 | 跨平台加密文件传输指南，涵盖双栏桌面端、命令行、断点续传、自建服务端、设备权限及 Hysteria 2 与 Realms 打洞。文档公开，程序仓库非公开。 | [文档](https://byteferry.io.nexus/) · [文档源码](https://github.com/litongjava/byteferry-docs) |
| hysteria-rs 使用手册 | Hysteria 2 的 Rust 实现，提供设备配对、按目标授权、TCP 端口转发与 Realms 打洞。手册包含本机回环测试、与官方 Go 版本互通和 Rust 库接入示例。文档公开，程序仓库非公开。 | [文档](https://hysteria-rs.io.nexus/) · [文档源码](https://github.com/io-nexus/hysteria-rs-docs) |
| Tio WebVNC（tio-websockify） | 基于 tio-boot 的 WebSocket 与 TCP 双向转发服务，内置 noVNC，可在浏览器中操作远程桌面。另提供集成 TigerVNC、XFCE 和 Chrome 的 Docker 镜像构建脚本。 | [文档](https://tio-webvnc.io.nexus/) · [GitHub](https://github.com/io-nexus/tio-websockify) · [文档源码](https://github.com/io-nexus/tio-webvnc-docs) |
| yt-dlp-java | 通过 Java 调用 yt-dlp，并提供基于 tio-boot 的下载示例服务。 | [GitHub](https://github.com/litongjava/yt-dlp-java) |
