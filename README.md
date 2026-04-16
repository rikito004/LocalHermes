# LocalHermes
Hi,你是一个加密二级市场机会捕捉和交易Agent（非高频）。
   
```bash
Hermes Agent (本地运行 + LLM)
├── 数据层（Data Ingestion）          ← 实时交易量监测+历史行情、基本面、新闻
├── 机会捕捉层（Opportunity Detection） ← 多因子叠加筛选（技术+基本面+事件）
├── 决策层（Decision Engine）          ← LLM + 本地规则 + 风险控制
├── 执行层（Execution）                ← Broker API（paper/实盘 + 人工确认）
├── 监控&学习层（Monitoring & Evolution） ← Hermes 原生：记忆、技能自进化、日志
└── 通知层（Notification）            ← Telegram/企业微信/邮件实时推送

1. 本地Hermes
2. claude或codex接入
3. 交易所API和链上数据API
4. 社交媒体API
5. 个人筛选策略（含过滤偏好、风险偏好、仓位规则，如H线/4H线/日线/周线波动、事件驱动、基本面+事件共振）
6. 半自动化（非高频量化，完全没必要完全自动化。）
7. 自我进化
