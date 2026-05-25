# AI Research Agent Workflow

基于 OpenClaw + MiMo API 的科研辅助智能体工作流

## 研究方向
- PFAS（全氟化合物）对 α-synuclein 淀粉样聚集的影响
- RT-QuIC 实验数据分析与自动化处理
- 神经退行性疾病相关文献检索与精读

## 功能模块
- 📄 **文献管理**：自动检索、摘要、分析学术论文
- 🔬 **实验数据处理**：ThT 荧光曲线分析、lag phase 计算
- 📊 **数据可视化**：96 孔板读数图表生成
- ✍️ **科研文档**：实验报告、论文草稿辅助撰写

## Tech Stack
- **Agent Framework**: OpenClaw / Hermes Agent
- **LLM**: MiMo-V2.5-Pro (1M context window), GPT-4o, Claude
- **Language**: Python, PowerShell
- **Tools**: BioTek Synergy H1, Eppendorf Reference 2

## 接入计划
- [x] 创建 GitHub 仓库
- [ ] 申请 MiMo Orbit Token
- [ ] 接入 MiMo API 到 OpenClaw
- [ ] 构建实验数据分析 Skill
