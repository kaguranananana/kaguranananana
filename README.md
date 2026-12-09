# Hi, I'm anontokyo 👋

中国矿业大学 2028 届计算机本科生，平时主要做 **AI Agent** 和 **后端开发** 相关的项目。

`Python` · `Java` · `Spring Boot` · `FastAPI` · `MySQL` · `Redis` · `RocketMQ`

## Featured Projects

### [Trivae](https://github.com/kaguranananana/Trivae)

群聊智能检索与分析工具。基于 Python、FastAPI 和 OpenAI Agents SDK，结合全文检索、语义检索与 Agent 工具调用，从历史聊天记录中查找信息、整理讨论，并提供可回溯的消息来源。

### [PerkFlow](https://github.com/kaguranananana/perkflow)

高并发营销权益发放与异步履约引擎。基于 Java、Spring Boot、Redis、RocketMQ 与 MySQL 单库 6 表，热路径采用动态攒批与 Redis 分片单 Lua（含 WAL）完成幂等、配额与库存原子扣减，后台经 RocketMQ 微批异步落库与批量履约，并完成双 1 刷盘隔离压测（~10k RPS、41 万笔零偏差对账）与 Redis Sentinel 主节点强杀故障转移演练。

## Open Source Contributions

给 [OpenClaw](https://github.com/openclaw/openclaw)、[Raven](https://github.com/EverMind-AI/Raven) 等开源项目提交过一些修复：

- **[OpenClaw #185186](https://github.com/openclaw/openclaw/pull/185186)** — 修复纯媒体消息导致 Codex 会话上下文恢复失败的问题。
- **[OpenClaw #197035](https://github.com/openclaw/openclaw/pull/197035)** — 修复模型目录加载缓慢时图片未正确传入视觉模型的问题。
- **[Raven #1138](https://github.com/EverMind-AI/Raven/pull/1138)** — 为 Agent 异常报告中的不可信证据增加边界隔离与长度限制。
