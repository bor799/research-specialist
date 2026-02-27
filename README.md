# Research Specialist - 深度领域调研专家

[English](#english) | [中文](#chinese)

---

## 中文

### 📌 简介

Research Specialist 是一个基于 **6-Agent 集群架构** 的深度领域调研工具。通过调用 6 个专业 Agent 从不同维度并行分析，互相质询暴露盲点，最终输出结构化的调研报告。

### ✨ 核心特性

- **6视角并行分析** - 从需求、流程、技术、集成、合规、商业 6 个维度同时分析
- **智能交叉验证** - Agent 之间互相质询，暴露盲点和矛盾
- **优先级排序** - 基于多维分析结果生成优先级清单
- **行动路线图** - 输出可执行的实施路径和里程碑
- **风险提示** - 识别潜在风险和挑战

### 🏗️ 架构设计

```
用户输入研究主题
        │
        ▼
┌─────────────────────────────────────┐
│     6个Agent并行分析 (6个维度)       │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐      │
│  │需求│ │流程│ │技术│ │集成│      │
│  └────┘ └────┘ └────┘ └────┘      │
│  ┌────┐ ┌────┐                    │
│  │合规│ │商业│                     │
│  └────┘ └────┘                     │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│    Agent互相质询 - 暴露盲点           │
│   (交叉验证，寻找遗漏和矛盾)          │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│   总控Agent裁决 + 综合输出           │
│   ✓ 优先级清单                      │
│   ✓ 行动路线图                      │
│   ✓ 风险提示                        │
└─────────────────────────────────────┘
```

### 🎯 6个Agent角色

| Agent | 角色 | 分析重点 |
|-------|------|---------|
| **需求分析师** | User Requirements Analyst | 用户需求、痛点、成功指标 |
| **工作流专家** | Workflow Expert | 业务流程、操作路径、瓶颈 |
| **技术可行性专家** | Technical Feasibility Expert | 技术要求、实现难度、挑战 |
| **系统集成专家** | System Integration Expert | 系统集成、数据流、API |
| **合规安全专家** | Compliance & Security Expert | 法规要求、安全隐私、风险 |
| **商业模式分析师** | Business Model Analyst | 市场规模、盈利模式、ROI |

### 📦 安装

```bash
# 克隆仓库
git clone https://github.com/your-username/research-specialist.git
cd research-specialist

# 安装依赖（如果有）
pip install -r requirements.txt
```

### 🚀 快速开始

```python
from research_agent import ResearchSpecialist

# 创建调研专家
specialist = ResearchSpecialist()

# 进行调研
report = specialist.research("AI Agents in Insurance Industry")

# 获取完整报告
print(report.get_full_report())
```

### 📊 输出结构

1. **执行摘要** - 核心结论和关键洞察
2. **6维度分析** - 每个 Agent 的详细分析
3. **交叉验证** - Agent 互相质询发现的盲点
4. **优先级清单** - 按重要性排序的行动项
5. **路线图** - 建议的实施路径
6. **风险提示** - 需要注意的风险和挑战

### 💡 使用场景

- 行业趋势研究
- 产品可行性分析
- 技术方案评估
- 商业模式探索
- 竞品分析
- 投资尽调

### 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 📄 许可证

MIT License

---

## English

### 📌 Overview

Research Specialist is a deep domain research tool powered by a **6-Agent Cluster Architecture**. It orchestrates 6 specialized agents to analyze from different perspectives in parallel, cross-validate to expose blind spots, and output a structured research report.

### ✨ Key Features

- **6-Perspective Parallel Analysis** - Simultaneous analysis from requirements, workflow, technical, integration, compliance, and business dimensions
- **Intelligent Cross-Validation** - Agents challenge each other to expose blind spots and contradictions
- **Prioritized Action Items** - Generate priority lists based on multi-dimensional analysis
- **Actionable Roadmap** - Output executable implementation paths and milestones
- **Risk Assessment** - Identify potential risks and challenges

### 🏗️ Architecture

```
User inputs research topic
        │
        ▼
┌─────────────────────────────────────┐
│   6 Agents Parallel Analysis        │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐      │
│  │Reqs│ │Work│ │Tech│ │Intg│      │
│  └────┘ └────┘ └────┘ └────┘      │
│  ┌────┐ ┌────┐                    │
│  │Comp│ │Bizn│                     │
│  └────┘ └────┘                     │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│   Cross-Validation & Blind Spots     │
│   (Cross-validate, find gaps)       │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│   Synthesis & Final Output           │
│   ✓ Priority List                   │
│   ✓ Actionable Roadmap               │
│   ✓ Risk Assessment                  │
└─────────────────────────────────────┘
```

### 🎯 The 6 Agents

| Agent | Role | Focus Areas |
|-------|------|-------------|
| **Requirements Analyst** | User Requirements Analyst | User needs, pain points, success metrics |
| **Workflow Expert** | Workflow Expert | Business processes, workflows, bottlenecks |
| **Technical Feasibility Expert** | Technical Feasibility Expert | Tech requirements, complexity, challenges |
| **System Integration Expert** | System Integration Expert | System integration, data flow, APIs |
| **Compliance & Security Expert** | Compliance & Security Expert | Regulations, security, privacy, risks |
| **Business Model Analyst** | Business Model Analyst | Market size, monetization, ROI |

### 📦 Installation

```bash
# Clone the repository
git clone https://github.com/your-username/research-specialist.git
cd research-specialist

# Install dependencies (if any)
pip install -r requirements.txt
```

### 🚀 Quick Start

```python
from research_agent import ResearchSpecialist

# Create research specialist
specialist = ResearchSpecialist()

# Conduct research
report = specialist.research("AI Agents in Insurance Industry")

# Get full report
print(report.get_full_report())
```

### 📊 Report Structure

1. **Executive Summary** - Core conclusions and key insights
2. **6-Dimension Analysis** - Detailed analysis from each agent
3. **Cross-Validation** - Blind spots discovered through agent challenges
4. **Priority List** - Action items sorted by importance
5. **Roadmap** - Recommended implementation path
6. **Risk Assessment** - Risks and challenges to watch

### 💡 Use Cases

- Industry trend research
- Product feasibility analysis
- Technical solution evaluation
- Business model exploration
- Competitor analysis
- Investment due diligence

### 🤝 Contributing

Issues and Pull Requests are welcome!

### 📄 License

MIT License

---

## Links

- **Repository**: [https://github.com/your-username/research-specialist](https://github.com/your-username/research-specialist)
- **Original Prompt**: [@python_xxt](https://x.com/python_xxt/status/2027263311205843029)

---

<p align="center">
Made with ❤️ for better research
</p>
