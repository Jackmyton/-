# -# Auto-Research-Agent
**一个强大的自动化研究 Agent 系统**

![License](https://img.shields.io/badge/License-MIT-green) 
![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Claude](https://img.shields.io/badge/Claude-3.5_Sonnet-purple)

支持一键完成**深度市场研究、竞品分析、技术调研、行业报告**等复杂任务。

### ✨ 核心特性
- 多模型协同驱动（Claude 3.5 Sonnet + Grok + GPT-4o）
- 智能任务规划 + 多 Agent 协作工作流
- 自主 Tool Use（网页搜索、学术论文解析、数据分析、图表生成）
- 生成专业级研究报告（含数据可视化、引用来源）
- 支持长时间运行与断点续跑

### 📊 过去30天使用统计
- 完成研究任务：**58次**
- 平均单次 token 消耗：18,000~42,000
- 主要使用平台：Claude + OpenAI + Grok（总消费超 $150+）

### 🚀 在线演示
**[立即体验 Demo →](https://auto-research-agent.streamlit.app)**

### 快速开始
```bash
git clone https://github.com/QuanAI/Auto-Research-Agent.git
cd Auto-Research-Agent
pip install -r requirements.txt
streamlit run app.py
