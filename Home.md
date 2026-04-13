Welcome to the openagent wiki!
本目录是仓库内可版本化的 **Wiki（简体中文）**：路线图、当前状态与文档导航。若你使用 GitHub 自带 Wiki，可将这些页面同步过去；权威技术细节仍以根目录与 `docs/` 下的链接为准。

## 项目是什么

**OpenAgent** 是面向单用户的 **智能体（Agent）** 应用：以 Kernel 编排、工具与 Skills 注册表、运行预算与 Trace 为主干；文档侧的向量/关键词检索与可溯源 **Evidence** 是 Agent 在需要 grounded 知识时使用的子能力，**不是**单独的「只做 RAG」产品形态。

更完整的架构与 WebSocket 事件约定见仓库根目录 [OPENAGENT_ARCHITECTURE.md](../../OPENAGENT_ARCHITECTURE.md)。

## 技术栈（摘要）

| 层级 | 说明 |
|------|------|
| 后端 | Python 3.11+、FastAPI、Uvicorn、SQLite、Qdrant、可选 Ollama / OpenAI 兼容接口 |
| 前端 | Next.js 15、React 18、TypeScript、WebSocket 流式对话 |
| 配置 | `config/openagent.yaml`（可用 `OPENAGENT_CONFIG` 指定路径） |

安装、启动与测试命令见 [README.md](../../README.md)（英文：[README.en.md](../../README.en.md)）。

## 下一步读什么

| 主题 | 文档 |
|------|------|
| 里程碑与 P0–P10 任务细节 | [docs/DEVELOPMENT_PLAN.md](../DEVELOPMENT_PLAN.md) |
| 环境变量、Tools / Skills / 提示词约定 | [docs/CONFIGURATION.md](../CONFIGURATION.md)（英文：[CONFIGURATION.en.md](../CONFIGURATION.en.md)） |
| 实现进度与能力边界 | [当前状态](Current-Status.md) |
| 组件关系速览 | [架构速览](Architecture-Overview.md) |
| 各子模块设计文档索引 | [文档地图](Documentation-Map.md) |
| 名词对照 | [术语表](Glossary.md) |
| 漏洞报告方式 | [SECURITY.md](../../SECURITY.md) |