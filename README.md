# AutoSys · 面向系统软件的自主 AI 软件工程师

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/status-alpha-orange)]()

AutoSys 是一个基于大语言模型的分层多智能体系统，致力于在**百万行级系统软件**（操作系统内核、编译器、数据库）的尺度上，实现自动化功能补全、缺陷修复与架构重构。

## 🎯 核心目标

- **长程自主规划**：理解完整代码仓的语义，自动拆解任务为可执行的子目标
- **超长上下文利用**：充分利用 100 万 Token 上下文窗口，一次性加载整个代码库
- **自进化记忆**：跨会话持久记忆与技能自优化，减少重复劳动

## 🧠 技术架构

```mermaid
graph TD
    A["自然语言指令"] --> B["Orchestrator Agent"]
    B --> C["Architecture Agent"]
    B --> D["Coding Agent"]
    B --> E["Testing Agent"]
    B --> F["PR Agent"]
    C --> G["MiMo-V2.5-Pro (MoE)"]
    D --> G
    E --> G
    F --> G
    G --> H["长期记忆 / 向量数据库"]
    G --> I["工具调用: Git, CMake, LLVM, pytest"]
    I --> J["执行环境 / 沙箱"]
    J --> K["反馈 → 规划迭代"]
```

## 🔄 迁移动机：从 CODEX / Claude Code 到小米 MiMo

| 模型 | 优势 | 局限 |
|------|------|------|
| CODEX | 早期原型快速验证 | 百万级上下文丢失严重 |
| Claude Code | 规划能力优于 CODEX | Token 消耗高，工具适配受限 |
| **MiMo-V2.5-Pro** | 原生 100 万上下文，ClawEval 中 Token 节省 40%-60%，兼容 Claude Code 接口 | — |

AutoSys 已决定**完全迁移至 MiMo**，并深度测试其在 Agent 长序列任务中的稳定性与成本效益。

## 📦 当前状态

- ✅ 核心框架设计
- ✅ 分层 Agent 通信协议
- 🔄 基于 MiMo API 的适配层开发中
- 📝 内部原型已在 RISC-V 工具链小模块上完成可行性验证

## 🛣️ 路线图

详见 [docs/ROADMAP.md](docs/ROADMAP.md)

## 🤝 贡献

本项目处于早期建设阶段，欢迎通过 Issue 或 PR 讨论设计思路。

## 📄 许可证

MIT
