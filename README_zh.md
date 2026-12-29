# Awesome Heuristic Learning（启发式学习精选清单） [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | [简体中文](README_zh.md)

精选整理 **Heuristic Learning（启发式学习，HL）** 与 **Heuristic System（启发式系统，HS）** 方向的奠基文章、论文、评测基准与开源工程实现——用 Coding Agent 与可验证反馈闭环直接演化可执行、可解释、零权重的代码策略，而非依赖反向传播更新神经网络参数。

> **什么是 Heuristic Learning？**  
> 不再通过梯度下降更新黑盒权重，而是由 Coding Agent 根据固定评估器、回归测试集和错误日志持续修改可执行代码（规则、检测器、控制器、解析器、交易策略等），将过去难以维护的启发式规则转化为可持续迭代的 **Heuristic System**。

## 奠基文章与范式

- [Trinkle23897/learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) — Jiayi Weng 提出 **Heuristic Learning (HL)** 与 **Heuristic System (HS)** 的奠基长文，系统阐述 Coding Agent 如何改写程序化策略的维护成本曲线，并实现可回归测试的持续学习。
- [Trinkle23897/beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) — 后续实证研究与可复现代码策略仓库，在控制、视觉与棋类任务上将代码策略与神经网络直接对比。

## Web、NLP 与文档提取

- [lyra-one/hl-webxtract](https://github.com/lyra-one/hl-webxtract) — 经过 36 代启发式学习演化的零依赖、零权重纯 JavaScript 网页正文、Markdown 与元数据提取器（gzip 后仅 ~9.9 KB），附带 Chrome MV3 剪藏插件、CLI、npm 包以及开源评测集 ClipBench-20。

## 科学计算与控制

- [DonsetPG/fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) — 论文 *Heuristic Learning for Active Flow Control Using Coding Agents*（[arXiv:2607.11565](https://arxiv.org/html/2607.11565v1)）官方仓库，在 13 个流体力学控制基准（FluidGym & BEACON）上用紧凑可解释的显式控制器追平或超越强 DRL 基线。

## 医疗与表格决策规则

- [MPU-Li-OmicsLab/medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) — **Medical Heuristic Learning (MHL)**：面向小样本、极端类别不平衡且要求可审计临床场景的白盒决策规则演化与持续学习框架。

## 计算机视觉与游戏

- [xisen-w/hl-imagenet](https://github.com/xisen-w/hl-imagenet) — **HL-ImageNet**：在不使用神经网络的前提下，用启发式学习演化符号化图像分类器，并系统分析符号视觉规则的记忆与泛化边界。
- [zpjbtdjm/pong-heuristic-learning](https://github.com/zpjbtdjm/pong-heuristic-learning) — Atari Pong 启发式学习实验，经 100 轮 Codex 引导迭代达成 30–0 全胜评估成绩。

## 量化金融

- [toddwyl/hl-quant](https://github.com/toddwyl/hl-quant) — 面向固定回测评估器的极简量化策略启发式学习闭环（`Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide`）。

## 相关精选清单

- [pengqianhan/awesome-AI-for-research](https://github.com/pengqianhan/awesome-AI-for-research) — AI for Research、自我演化智能体与 LLM 驱动启发式演化项目汇总。
- [yenanjing/awesome-ai-for-science](https://github.com/yenanjing/awesome-ai-for-science) — AI for Science 与科研自动化精选清单。
- [theseus-labs-rsi/awesome-rsi](https://github.com/theseus-labs-rsi/awesome-rsi) — 递归自我改进（RSI）与闭环验证驱动优化的论文路线图。

## 参与贡献

欢迎提交 Pull Request 补充新的启发式学习论文、基准测试或开源系统，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
