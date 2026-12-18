<div align="center">

# 谢晨 (GMorning0602)

**2027 届本科在读（信息与计算科学） · 深圳 · 意向岗位：AI 应用开发 / Java 后端**

[![Email](https://img.shields.io/badge/Email-3247017691%40qq.com-blue?style=flat-square&logo=maildotru)](mailto:3247017691@qq.com)
[![GitHub](https://img.shields.io/badge/GitHub-3247017691-181717?style=flat-square&logo=github)](https://github.com/3247017691)
![Focus](https://img.shields.io/badge/Focus-AI_Agent_%7C_RAG_%7C_Java_Backend-0ea5e9?style=flat-square)

</div>

---

## 核心代表项目（Featured Projects）

### 1. 天天有保 AI 保险助手 & 平台生态（个人全栈自建项目）

围绕在线保险销售与 AI 辅助投保场景，独立构建了「**Java 微服务主平台 + 多智能体编排 + RAG/A2A 知识库 + RAGAS 评测体系**」完整工程链路：

| 仓库 | 定位与职责 | 核心技术与亮点 |
| :--- | :--- | :--- |
| [**policy-assistant**](https://github.com/3247017691/policy-assistant) | **AI 保险助手核心编排** | Python 3.13 + FastAPI + LangGraph；5 智能体状态图编排（问答/核保/推荐/查单/闲聊）、规则+大模型两级意图路由、PostgreSQL Checkpoint 多轮记忆、核保 HITL 追问槽位、MCP 工具调用与 A2A 协同 |
| [**policy-knowledge**](https://github.com/3247017691/policy-knowledge) | **RAG 知识库与 A2A 服务** | 文档解析切分 + Milvus 向量库 + MySQL 结构化问答双路协同；提供标准 Google A2A 协议（`/.well-known/agent-card.json` & `/a2a` JSON-RPC）与线程安全流式桥接 |
| [**retrieval-evaluation-lab**](https://github.com/3247017691/retrieval-evaluation-lab) | **RAG 检索与生成评测** | 评测集构建、`jieba` + `rank-bm25` 中文检索实验、基于 `ragas 0.3.x` 的四维自动化评估（`Faithfulness` / `ResponseRelevancy` / `ContextPrecision` / `ContextRecall`） |
| [**policyhub-cloud**](https://github.com/3247017691/policyhub-cloud) | **天天有保 Java 微服务平台** | Java 17 + Spring Boot + Spring Cloud `2024.0.3`（12 模块）：`gateway` / `insurance`（app・mgt・service・interface）/ `rule`（核保规则）/ `trade` / `task` / `security` 等 |

**平台配套生态仓库：**
- 前端端侧：[**policyhub-mobile-web**](https://github.com/3247017691/policyhub-mobile-web)（Vue 3 + TS C端）· [**policyhub-admin-web**](https://github.com/3247017691/policyhub-admin-web)（Vue 3 + TS 管理后台）· [**coverage-advisor**](https://github.com/3247017691/coverage-advisor)（全栈 AI 保险顾问原型）
- 外部桥接与模拟：[**payment-bridge**](https://github.com/3247017691/payment-bridge)（支付服务与 Java SDK）· [**policy-provider-simulator**](https://github.com/3247017691/policy-provider-simulator)（保司接口模拟器）· [**notification-bridge**](https://github.com/3247017691/notification-bridge)（消息短信通道）

---

### 2. AI Agent 运行时与 Java 21 工程作品

| 仓库 | 定位 | 核心技术与亮点 |
| :--- | :--- | :--- |
| [**Harness**](https://github.com/3247017691/Harness) | **Java 21 Agent 运行时与工作台** | 模块化 `harness-core`（零框架依赖运行时、仅追加事件日志、可逆副作用、并行工具调度）+ `harness-spring-app`（Spring Boot + SSE 实时会话工作台 + 上下文占用投影），附完整中英文档 |
| [**UniDelivery**](https://github.com/3247017691/UniDelivery) | **短剧全域投放（巨量引擎 MAPI）服务** | Java 21 / Spring Boot 3；投前预检闸门、唯一标的、分批创建、SPI + RDS 实时订阅、Journal 审计对账，30/30 契约测试全通过 |

---

### 3. 其他开源与技术写作

- [**NetScopeRepair**](https://github.com/3247017691/NetScopeRepair)（2⭐）：Windows 代理网络诊断与受控修复伴随助手（.NET 10 / C#，1026 项单元测试通过，Apache 2.0）
- [**wms-book-2026**](https://github.com/3247017691/wms-book-2026)（1⭐ 1 Fork）：《2026 现代 WMS 系统：从零到精通》—— 9 册 62 章现代仓储管理系统与架构教材（配套实现：[**stockroom-platform**](https://github.com/3247017691/stockroom-platform) / [**stockroom-web**](https://github.com/3247017691/stockroom-web)）

---

## 技术栈（Tech Stack）

- **AI 应用与 Agent 工程**：LangGraph、LangChain、Spring AI、MCP (Model Context Protocol)、A2A (Agent-to-Agent)、RAG 全链路（解析 / 切分 / BGE-M3 / 混合检索 / 重排 / Prompt）、RAGAS 评估
- **向量与模型服务**：Milvus、FAISS、FastAPI、Uvicorn、SSE / WebSocket 流式响应
- **Java 后端与微服务**：Java 17 / 21、Spring Boot 3、Spring Cloud Alibaba、Nacos、MyBatis-Plus、并发编程、设计模式
- **数据、中间件与工程化**：MySQL、PostgreSQL、Redis / Redisson、RabbitMQ、XXL-JOB、Docker、Maven、uv、Git
