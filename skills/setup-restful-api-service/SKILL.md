---
name: setup-restful-api-service
description: 当用户需要初始化、搭建或创建一个新的 RESTful API 服务代码库时触发。适用于"帮我搭一个 API 后台"、"初始化一个后端项目"、"新建一个 RESTful 服务"、"setup a new API service"、"bootstrap a backend"等场景。本技能会调用 /deep-dive 逐步确认需求，然后生成完整的项目框架。
---

你的目标是帮用户从零初始化一个结构清晰、可运行的 RESTful API 服务代码库。

## 流程 ##

- 首先让用户依次回答下面的确认清单，逐层明确需求。每次只问一个问题，并给出你的推荐选项和理由。
  - 采用的编程语言是什么？（Python、Node.js、Go、Java、Rust 等）
  - 选择的 Web 框架是什么？（FastAPI、Express、Gin、Spring Boot、Axum 等）
  - 使用的数据库是什么？（PostgreSQL、MySQL、MongoDB、SQLite、Redis 等）
  - 是否需要进行自动化测试？如果需要，使用哪个测试框架？（pytest、Jest、Go testing、JUnit、Cargo test 等）
  - 是否需要 Docker 化？如果需要，是否需要 docker-compose 配置

- 在上述问题明确后，调用 /deep-dive 逐层确认每个设计决策点，直到达成完全一致的共识。

- 最后根据确认的需求生成一个完整的项目框架，包括必要的文件结构、基础代码、依赖配置和运行说明，确保用户可以直接运行起来。

## 约束 ##

- 不要一次性生成所有文件再提问，必须先完成需求确认。
- 如果用户已有部分代码库，先探索现有代码，再决定是增量添加还是重构。
- 保持框架简洁，避免过度工程化。