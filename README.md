# PipeFlow — 多 Agent 协作的 CI/CD 故障自愈平台

CI 管道挂了不用叫人起床——让 Agent 自己修。

## 解决什么问题

CI/CD 管道半夜炸了，on-call 的人被叫起来看日志、定位、修配置、重跑。一套流程走下来平均 47 分钟，而且大部分故障是重复的（依赖版本漂移、Runner 磁盘满了、环境变量丢了之类）。

PipeFlow 用三个协作的 LLM Agent 把这件事自动化了。管道失败 → Agent 看日志定位根因 → 出修复方案 → 改代码提 PR → 自动跑回归验证。MTTR 从 47 分钟压到 6 分钟。

## 核心逻辑流

### 三 Agent 串行协作 + RAG 增强推理

1. **Diagnostician Agent** — 拉取失败 Job 的完整日志，提取错误行，在故障知识库（Chroma 向量库）里做相似检索。命中历史同类故障直接复用结论，没命中走 CoT 多步推理定位根因。
2. **Planer Agent** — 拿诊断结果生成 2-3 个修复路径，跑依赖分析评估影响面，选最优方案。
3. **Executor Agent** — 根据故障等级执行修复：L1 全自动合入、L2 提 PR 等人确认、L3 只发告警。
4. **Verifier** — 盯着修复 PR 的 CI 结果，修好了自动 approve+merge，没修好喂回 Diagnostician 再来一轮。最多跑 3 轮。

整个链路包含：RAG 检索增强 + CoT 长链推理 + 故障等级判定 + 闭环回归验证。

## 落地数据

- **团队规模**：后端 14 人 + 前端 6 人，共 20 人
- **每日 Token 消耗**：约 300 万（Diagnostician 50%，Planer 25%，Executor 25%）
- **MTTR**：47 分钟 → 6 分钟（降低 87%）
- **自动修复率**：87% 的 CI 故障无需人工介入
- **运行时间**：生产环境跑了 4 个月

## 技术栈

- **Agent 引擎**：Claude API（三个 Agent 共用一套 system prompt 模板，挂不同 tool 和 context）
- **编排层**：Python Orchestrator + Go Webhook Gateway
- **向量库**：Chroma（故障知识库 RAG 检索）
- **CI/CD**：GitHub Actions
- **仪表盘**：GitHub Pages 静态页面

## 许可证

MIT
