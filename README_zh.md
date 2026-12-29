<div align="center">

<img src="assets/logo.png" width="76" height="76" alt="Awesome Heuristic Learning Logo" />

# Awesome Heuristic Learning

**精选整理 Heuristic Learning（启发式学习，HL）与 Heuristic System（启发式系统，HS）方向的奠基文章、论文、评测基准、亚千字节代码分类器与零权重代码演化开源项目。**

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![Domains](https://img.shields.io/badge/领域覆盖-6%20大方向-EA580C.svg?style=flat-square)](#生态总览)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-16A34A.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181B.svg?style=flat-square)](LICENSE)

[English](README.md) · **简体中文**

[生态总览](#生态总览) · [奠基文章](#奠基文章与范式) · [亚千字节与 Code-Golf](#亚千字节分类器与-code-golf-ml) · [分领域目录](#webnlp-与文档提取) · [相关清单](#相关精选清单) · [参与贡献](#参与贡献)

</div>

<br />

<div align="center">
  <img src="assets/hero_banner.png" width="100%" alt="Heuristic Learning 闭环范式与生态图谱" />
</div>

<br />

## 什么是 Heuristic Learning

不再通过反向传播更新黑盒神经网络权重，而是由 Coding Agent 根据固定评估器、回归测试集与错误日志持续修改可执行代码（规则、解析器、控制器、检测器、交易策略等），将传统难以维护的启发式脚本演化为可验证、可持续迭代的 **Heuristic System**。

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>零权重 · 亚千字节极致紧凑</h3>
      最终产物是可直接阅读与审查的源码——从 <strong>365 字节</strong>灵巧手控制器到 <strong>12.65 KB</strong> 网页剪藏器，全白盒可审计。
    </td>
    <td width="33%" valign="top">
      <h3>可验证闭环演化</h3>
      每次迭代由具体失败样例与确定性评测指标驱动，直接定位边界条件并修补逻辑，而非盲目调参。
    </td>
    <td width="33%" valign="top">
      <h3>可回归测试的持续学习</h3>
      新增规则与边界修复沉淀为单元测试与留出集回归门禁，持续演化且不发生灾难性遗忘。
    </td>
  </tr>
</table>

---

## 生态总览

| 项目 | 领域 | 核心思路 / 已验证亮点 | 类型 |
| :--- | :--- | :--- | :---: |
| [learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) | 范式奠基 | 提出 Heuristic Learning (HL) 与 Heuristic System (HS) 概念的奠基长文 | 长文 |
| [beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) | 范式实证 | 无 NN 实现 ImageNet-1K 66.0%、1.7 KB CIFAR-100 81.15%、19×19 围棋与 365B 宇树转笔 | 实证 |
| [hl-webxtract](https://github.com/lyra-one/hl-webxtract) | Web 与 NLP | 37 代演化的纯 JS HTML5 解析与 Markdown 剪藏器（`12.65 KB` gzip-9，零依赖）+ ClipBench-20 | 系统 |
| [unitree (`365b.py`)](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) | 亚千字节 / 机器人 | 365 字节纯 Python 灵巧手接笔转笔策略（1,024 次下落通过 `89.2%`，8 秒适配达 `90.1%`） | 策略 |
| [mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) | 亚千字节分类 | Philleo-993：993 字节压缩 Python MNIST 分类器（官方测试集 `99.25%` 准确率） | 分类器 |
| [fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) | 生物与科学 | 13 个 FluidGym & BEACON 流体控制基准的可复现 HL 协议（[arXiv:2607.11565](https://arxiv.org/html/2607.11565v1)） | 论文+代码 |
| [medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) | 医疗表格 | 面向小样本、类别不平衡与临床可审计需求的白盒决策规则持续学习框架 | 框架 |
| [polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) | 推理智能体 | 面向 ARC-AGI-3 的免训练启发式系统求解器，在交互中生长代码、测试与验证器 | Agent |
| [AAArena](https://github.com/THU-CST-SAST/AAArena) | 游戏评测 | 12 款游戏的 Coding Agent 评测套件，内置官方 Codex 与 Claude Code harness | 基准 |
| [hl-quant](https://github.com/toddwyl/hl-quant) | 量化金融 | 基于固定回测器的 `Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide` 演化闭环 | 框架 |

---

## 奠基文章与范式

- [Trinkle23897/learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) — Jiayi Weng 提出 **Heuristic Learning (HL)** 与 **Heuristic System (HS)** 的奠基长文，系统阐述 Coding Agent 如何改写程序化策略的维护成本曲线，并实现可回归测试的持续学习。
- [Trinkle23897/beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) — 后续实证研究与可复现代码策略仓库：无神经网络/无梯度在 ImageNet-1K 达到 66.0% top-1 超越 AlexNet，1,704 字节实现 CIFAR-100 81.15%，约 2,000 行 C++ 实现 19×19 围棋对 Pachi 75% 胜率，365 字节宇树灵巧手接笔转笔，以及 Atari-57 与 MuJoCo-11 全面实测。

## Web、NLP 与文档提取

- [lyra-one/hl-webxtract](https://github.com/lyra-one/hl-webxtract) — 经过 37 代启发式学习演化的零依赖、零权重纯 JavaScript 网页正文、Markdown 与元数据提取器（gzip-9 仅 `12.65 KB`，较量化 GBDT 快 3–4 倍），附带 Chrome MV3 剪藏插件（支持知乎/X 单条回答拾取与微信公众号原生解析）、CLI、npm 包及开源评测集 ClipBench-20。

## 亚千字节分类器与 Code-Golf ML

- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — **365 字节宇树灵巧手接笔转笔策略**：单行纯 Python（`365b.py`）将 22 自由度 × 8 姿态共 176 个关节目标角压缩进 Unicode 字符串，并用免 `math` 导入的复数相位对齐公式完成接笔与 60 秒持续转笔，零神经网络/零 GPU/零示教数据在 1,024 次随机下落中通过 **913 次（89.2%）**；面对粗 10% 的笔仅用 8 秒仿真微调即恢复至 **90.1%**（`365b-thick.py`）。
- [jphilleo/mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) — **Philleo-993**：仅 993 字节的压缩 Python MNIST 分类器（含权重与推理代码），通过 Codex 迭代架构、量化与 gzip 布局优化在官方测试集达到 99.25% 准确率。
- **社区代表性极致压缩里程碑（2026 年 12 月）** *(欢迎 PR 补充官方仓库链接)*：
  - Miles Cranmer — 154 字节、3 行纯 Python + NumPy 的 MNIST 分类器（95% 准确率），结合 PySR 与 64 位整数溢出 ASCII 权重生成。
  - LotusDecoder — 562 字节 Speech Commands 12 类语音指令分类器（70.9% 平衡准确率，单核 CPU 0.15 ms，零神经网络/零反传）。
  - Lixin Xu — 103 字节无神经网络灵巧手手内旋转控制器。
  - Yibo Wen — 114 字节蛋白质跨膜位置预测模型（F1 0.81）。

## 生物、医疗与科学计算

- [Open-SSI/life.zip](https://github.com/Open-SSI/life.zip) — 将从 DNA 到 RNA、蛋白质、细胞乃至组织的完整生命逻辑链压缩进 100 KB 以内可执行代码的探索项目。
- [MPU-Li-OmicsLab/medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) — **Medical Heuristic Learning (MHL)**：面向小样本、极端类别不平衡且要求可审计临床场景的白盒决策规则演化与持续学习框架。
- [DonsetPG/fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) — 论文 *Heuristic Learning for Active Flow Control Using Coding Agents*（[arXiv:2607.11565](https://arxiv.org/html/2607.11565v1)）官方仓库，在 13 个流体力学控制基准（FluidGym & BEACON）上用紧凑可解释的显式控制器追平或超越强 DRL 基线。

## 计算机视觉、游戏与推理

- [xisen-w/hl-imagenet](https://github.com/xisen-w/hl-imagenet) — **HL-ImageNet**：在不使用神经网络的前提下，用启发式学习演化符号化图像分类器，并系统分析符号视觉规则的记忆与泛化边界。
- [Mininglamp-AI/polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) — **Polyphony Agent**：面向 ARC-AGI-3 的免训练启发式系统求解器，基于小参数开源模型在交互中持续生长代码、测试、规划器与验证器。
- [THU-CST-SAST/AAArena](https://github.com/THU-CST-SAST/AAArena) — 涵盖 12 款游戏的 Coding Agent 评测套件，内置官方 Codex 与 Claude Code harness。
- [zpjbtdjm/pong-heuristic-learning](https://github.com/zpjbtdjm/pong-heuristic-learning) — Atari Pong 启发式学习实验，经 100 轮 Codex 引导迭代达成 `30–0` 全胜评估成绩。

## 控制、机器人、组合优化与量化

- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — 零神经网络 365 字节开环极限环控制器，在 MuJoCo 中用宇树 22 自由度灵巧手空中接笔并连续转笔 60 秒（1,024 次随机下落通过率 89.2%，换粗 10% 的笔 8 秒仿真适配后达 90.1%）。
- [toddwyl/hl-quant](https://github.com/toddwyl/hl-quant) — 面向固定回测评估器的极简量化策略启发式学习闭环（`Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide`）。
- [nico-koltermann/LitCEoH](https://github.com/nico-koltermann/LitCEoH) — 结合文献先验的上下文启发式演化框架，用于组合优化问题。

## 相关延伸：权重空间编程（Weight-Space Programming）

- [MatinKhajavi/Weight-Space-Programming](https://github.com/MatinKhajavi/Weight-Space-Programming) — *Sparks of Weight-Space Programming*（Takehi et al., 2026）独立复现，探索前沿大模型直接读写与编辑神经网络权重。
- [shapor/weight-space-experiments](https://github.com/shapor/weight-space-experiments) — *Sparks of Weight-Space Programming* 盲测复现与对照实验。

## 相关精选清单

- [pengqianhan/awesome-AI-for-research](https://github.com/pengqianhan/awesome-AI-for-research) — AI for Research、自我演化智能体与 LLM 驱动启发式演化项目汇总。
- [yenanjing/awesome-ai-for-science](https://github.com/yenanjing/awesome-ai-for-science) — AI for Science 与科研自动化精选清单。
- [theseus-labs-rsi/awesome-rsi](https://github.com/theseus-labs-rsi/awesome-rsi) — 递归自我改进（RSI）与闭环验证驱动优化的论文路线图。
- [CIAM-Group/awesome-llm4aad](https://github.com/CIAM-Group/awesome-llm4aad) — LLM 自动化算法设计（EoH、CoupleEvo 等）。
- [ai4co/awesome-fm4co](https://github.com/ai4co/awesome-fm4co) — 面向组合优化的基础模型与 LLM 启发式演化论文列表。

---

## 参与贡献

欢迎提交 Pull Request 补充新的启发式学习论文、评测基准或开源系统，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

基于 [MIT License](LICENSE) 开源。
