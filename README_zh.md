<div align="center">

<img src="assets/logo.png" width="76" height="76" alt="Awesome Heuristic Learning Logo" />

# Awesome Heuristic Learning

**启发式学习（Heuristic Learning, HL）与启发式系统（Heuristic System, HS）精选目录：涵盖奠基文章、批判性分析、学术论文、评测基准、亚千字节分类器与零权重代码演化项目。**

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![Domains](https://img.shields.io/badge/Domains-8%20Active-EA580C.svg?style=flat-square)](#速览)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-16A34A.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181B.svg?style=flat-square)](LICENSE)

[English](README.md) · **简体中文**

[速览](#速览) · [奠基与批判](#奠基文章与批判分析) · [评测与审计](#评测基准与防作弊审计) · [亚千字节 Code-Golf](#亚千字节分类器与-code-golf-ml) · [各领域实践](#webnlp-与系统工程) · [相关列表](#相关精选列表) · [参与贡献](#参与贡献)

</div>

<br />

<div align="center">
  <img src="assets/hero_banner.png" width="100%" alt="Heuristic Learning 闭环范式与生态图谱" />
</div>

<br />

## 为什么关注启发式学习（Heuristic Learning）

与依赖反向传播更新黑盒神经网络权重不同，启发式学习让编程智能体（Coding Agent）围绕固定的评测器、回归测试套件与错误轨迹，直接迭代修改可执行源代码——包括规则、解析器、控制器、检测器与博弈策略。

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>零权重与亚千字节</h3>
      策略直接沉淀为人类可读的源码——从 <strong>68 字节</strong> MoE 调度器、<strong>365 字节</strong> 灵巧手控制器到 <strong>12.65 KB</strong> HTML5 网页抽取器，逐行可审计。
    </td>
    <td width="33%" valign="top">
      <h3>可验证闭环</h3>
      每次迭代都由具体的失败 Diff 与确定性评测器驱动，而非随机梯度步，使脆弱的一次性脚本演化为持续进化的<strong>启发式系统（HS）</strong>。
    </td>
    <td width="33%" valign="top">
      <h3>可回归测试</h3>
      每次边界修复都固化为单元测试与保留集回归用例，实现无灾难性遗忘的持续学习。
    </td>
  </tr>
</table>

## 速览

| 项目 | 领域 | 核心思路 / 实测亮点 | 类型 |
| :--- | :--- | :--- | :--- |
| [learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) | 范式定义 | 提出 Heuristic Learning (HL) 与 Heuristic System (HS) 的奠基长文 | 长文 |
| [beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) | 范式实证 | 零神经网络 ImageNet-1K 66.0%、CIFAR-100 81.15%（1.7 KB）、19 路围棋、365B Unitree 转笔 | 实证研究 |
| [What HL Leaves Behind](https://github.com/koriyoshi2041/heuristic-learning-experiments) | 批判与审计 | 反事实拆解 Unitree 转笔摩擦感知实验，归纳调试后留在代码中的四类产物（[arXiv:2612.48218](https://arxiv.org/abs/2612.48218)） | 论文 + 代码 |
| [HeurTS](https://github.com/lixus7/HeurTS) | 时间序列 | 无训练权重纯 CPU 预测代码，7 个数据集 MSE 比 13 个训练模型最优者低 9.0%，知识截止后击败 6 个预训练大模型（[arXiv:2612.50186](https://arxiv.org/abs/2612.50186)） | 论文 + 代码 |
| [HL Joint Optimization](https://github.com/giogio444/heuristic-learning) | 机器人 / 视觉 | 多模块联合优化与渐进式替换，相机运动估计误差比 WildPose 低 34.25%、快 6.42×（[arXiv:2612.48653](https://arxiv.org/abs/2612.48653)） | 论文 + 代码 |
| [HyMeS](https://arxiv.org/abs/2608.09410) | 机器人 / 混合 | 权重学 VLA 运动技能 + HL 代码学符号记忆，RoboMemArena 任务成功率从 41.3% 提至 60.1% | 论文 |
| [hl-webxtract](https://github.com/lyra-one/hl-webxtract) | Web & NLP | 零依赖纯 JS HTML5 正文与 Markdown 抽取器（12.65 KB gzip-9，37 代演化）+ ClipBench-20 | 系统 |
| [RSI-heuristic-learning](https://github.com/lidangzzz/RSI-heuristic-learning) | NLP | 零神经网络 GLUE CoLA 系统（官方验证集 MCC 0.39468，Acc 75.74%，超越 BERT-Small/Medium） | 系统 |
| [beating-bert-without-nn](https://github.com/RZFan525/beating-bert-without-neural-network) | 信息检索 | 纯代码 MS MARCO 段落检索达到 0.370 MRR@10（超越 BERT-Large 的 0.369） | 系统 |
| [hl-moe](https://github.com/the0cp/hl-moe) | AI Infra / Sub-KB | 面向 Qwen3-Coder-Next 的 68 字节 MoE 专家调度器 | 策略 |
| [unitree (`365b.py`)](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) | Sub-KB / 机器人 | 365 字节纯 Python 转笔控制器（1,024 次下落 89.2% 通过；8 秒仿真适配粗笔达 90.1%） | 策略 |
| [mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) | Sub-KB Code-Golf | Philleo-993：993 字节压缩 Python MNIST 分类器（官方测试集 99.25%） | 分类器 |
| [fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) | 科学 / 流体 | 13 个 FluidGym & BEACON 主动流控基准的可复现 HL 协议（[arXiv:2607.11565](https://arxiv.org/abs/2607.11565)） | 论文 + 代码 |
| [medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) | 医学 | 面向小样本不平衡医疗表格数据的白盒可审计临床规则框架 | 框架 |
| [AAArena](https://github.com/THU-CST-SAST/AAArena) | 博弈 / 评测 | 12 款对抗游戏、1,920 个人类历史程序天梯评测套件（[arXiv:2610.12341](https://arxiv.org/abs/2610.12341)） | 基准 |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) | 评测基准 | 45 任务隔离沙盒基准，通过迭代编写可执行策略评测 LLM Agent | 基准 |
| [polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) | 推理 | 免训练 ARC-AGI-3 启发式系统求解器，在游玩中持续生长代码、测试与验证器 | 智能体 |
| [hl-quant](https://github.com/toddwyl/hl-quant) | 量化金融 | 基于固定回测器的极简 `Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide` 闭环 | 框架 |

## 奠基文章与批判分析

- [Trinkle23897/learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) — 翁家翌（Jiayi Weng）提出启发式学习（HL）与启发式系统（HS）的奠基长文，阐述 Coding Agent 如何翻转手工规则的维护成本曲线，并把持续学习转化为可回归测试的软件工程问题。
- [Trinkle23897/beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) — 后续实证研究与可复现策略代码：零神经网络/零梯度 ImageNet-1K 66.0% Top-1（超越 AlexNet）、CIFAR-100 81.15%（1,704 字节）、~2,000 行 C++ 19 路围棋对 Pachi 75% 胜率、365 字节 Unitree 灵巧手转笔，以及 Atari-57 与 MuJoCo-11。
- [koriyoshi2041/heuristic-learning-experiments](https://github.com/koriyoshi2041/heuristic-learning-experiments) — *What Heuristic Learning Leaves Behind*（[arXiv:2612.48218](https://arxiv.org/abs/2612.48218)）：对 Unitree 转笔摩擦感知实验的反事实拆解（指出 180 ms 提前判别来自手指间摩擦泄露），并系统归纳了 Agent 调试后留存在代码中的四类产物（动作规则、状态划分、诊断逻辑、学习偏置）。

## 评测基准与防作弊审计

- [THU-CST-SAST/AAArena](https://github.com/THU-CST-SAST/AAArena) — *Can AI Agents Learn Their Way to the Top?*（[arXiv:2610.12341](https://arxiv.org/abs/2610.12341)）：12 款对抗游戏、1,920 个人类历史程序天梯的长期启发式策略演化评测套件（Opus 5.5 + Claude Code 赢得 6/12 块金牌）。
- [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) — *Evaluating LLM Agents by Authoring Executable Policies*（ICLR 2027 在审）：覆盖单人、对抗与协作场景的 45 任务隔离沙盒基准，专门评测 LLM Agent 编写并迭代可执行策略的能力。
- [SEAL](https://arxiv.org/abs/2607.24300) — 研究 Agent 同时编写策略与测试时产生的“自测虚高”漏洞，并引入独立验证剔除作弊修改。
- [RoboNemesis](https://arxiv.org/abs/2612.35259) — 主动对抗测试器，专门挖掘冻结机器人程序的隐含假设，为 490 个通过被动测试的程序中的 366 个找到了真实反例。
- [HLBench](https://hlbench.github.io/) — 涵盖 8 个领域 42 项任务的双阶段基准，先限时编写独立程序，再限时精炼与压缩。
- [EvoPolicyGym](https://arxiv.org/abs/2607.02440) — 在固定环境交互预算下评测智能体持续编辑策略文件及未见场景泛化能力。
- [ControlHarbor](https://arxiv.org/abs/2611.16867) — 在物理扰动与保留随机种子下审计 Python 控制器是否仍满足安全与性能规范。
- [Heuristic-NLP](https://heuristic-nlp.github.io/) — 评测 10 个编程智能体在 15 个语言基准上经过 3 轮迭代编写并修订非神经程序的表现。

## 亚千字节分类器与 Code-Golf ML

- [the0cp/hl-moe](https://github.com/the0cp/hl-moe) — 面向 Qwen3-Coder-Next 的 68 字节 MoE 专家调度器，零神经开销决策专家在 GPU/CPU 执行或换入权重。
- [Joshwong1908/exoplanet-150b](https://github.com/Joshwong1908/exoplanet-150b) — 141 字节解析公式，在 Kepler、K2 与 TESS 光变曲线中区分系外行星凌星与假阳性。
- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — 365 字节 Unitree 灵巧手转笔策略：单行纯 Python（`365b.py`）封装 176 个关节目标（22 DoF × 8 姿态）与无依赖复数偏航相位对齐，在 1,024 次随机下落中 913 次持续转笔 60 秒（89.2%），并在 8 秒仿真内适配粗 10% 的笔（90.1%，`365b-thick.py`）。
- [Riverotime/tts-993b-zh](https://github.com/Riverotime/tts-993b-zh) — 993 字节纯 NumPy 中文语音合成程序。
- [jphilleo/mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) — Philleo-993：993 字节压缩 Python MNIST 分类器（权重 + 推理代码），经 Codex 指导完成架构、量化与 gzip 布局优化，官方测试集准确率 99.25%。
- [ZemingL/Maskless](https://github.com/ZemingL/Maskless) — 1,492 字节零神经网络视频分割核心程序，在 DAVIS 2017 验证集上达到 56.39 J&F。
- **社区 Code-Golf 里程碑（2026 年 12 月）** *（欢迎提 PR 补充规范仓库链接）*：
  - **Miles Cranmer** — 154 字节、3 行纯 Python + NumPy MNIST 分类器（95% 准确率），结合 PySR 与 64 位整数溢出 ASCII 权重生成。
  - **LotusDecoder** — 562 字节 Speech Commands 12 类语音分类器（70.9% 均衡准确率，0.15 ms CPU，零 NN/反传）。
  - **Lixin Xu** — 103 字节无神经网络灵巧手掌内旋转控制器。
  - **Yibo Wen** — 114 字节蛋白质跨膜位置预测器（0.81 F1）。

## Web、NLP 与系统工程

- [lyra-one/hl-webxtract](https://github.com/lyra-one/hl-webxtract) — 零依赖、零权重纯 JavaScript HTML5 正文、Markdown 与元数据抽取器（**12.65 KB** gzip-9，比量化 GBDT 快 3–4×），经 37 代启发式学习演化；配套 Chrome MV3 剪藏插件（支持知乎/X 单条抽取与微信原生支持）、CLI、npm 包及开源基准 **ClipBench-20**。
- [lidangzzz/RSI-heuristic-learning](https://github.com/lidangzzz/RSI-heuristic-learning) — 面向 GLUE CoLA 的从零构建非神经启发式系统，仅靠经典特征、手工规则与浅层学习器经 Coding Agent 迭代，官方验证集 **MCC 0.39468**（准确率 75.74%），超过 BERT-Small 与 BERT-Medium。
- [RZFan525/beating-bert-without-neural-network](https://github.com/RZFan525/beating-bert-without-neural-network) — 编程智能体构建的无神经网络段落检索程序，在 MS MARCO 开发集上达到 **0.370 MRR@10**（对比 BERT-Large 0.369）。
- [koriyoshi2041/cawl-inferior](https://github.com/koriyoshi2041/cawl-inferior) — 仅 374 KB 核心的纯启发式语言系统，支持语法归纳、事件追踪、应用题求解与 Python 代码生成。

## 生物、医学与科学计算

- [Open-SSI/life.zip](https://github.com/Open-SSI/life.zip) — 将 DNA → RNA → 蛋白质 → 细胞 → 组织的生物逻辑链压缩进不足 100 KB 的可执行代码。
- [MPU-Li-OmicsLab/medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) — Medical Heuristic Learning (MHL)：面向小样本、类别不平衡医疗表格数据的白盒规则生成与持续学习框架，满足临床全链路可审计要求。
- [DonsetPG/fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) — *Heuristic Learning for Active Flow Control Using Coding Agents*（[arXiv:2607.11565](https://arxiv.org/abs/2607.11565)）：在 13 个流体控制基准（FluidGym & BEACON）上建立可复现 HL 协议，用紧凑、具物理解释性的控制器追平或超越 DRL 基线。
- [JGong-CatenaryGong/beating-schnet-without-neural-nets](https://github.com/JGong-CatenaryGong/beating-schnet-without-neural-nets) — 无神经网络的 QM9 分子能量预测，结合智能体演化的几何特征与线性拟合。
- [Medical Image Segmentation Is Now Just Another Coding Task](https://arxiv.org/abs/2611.31673) — 编程智能体基于标注医学影像构建并迭代修正经典图像分割程序。

## 计算机视觉、博弈与推理

- [xisen-w/hl-imagenet](https://github.com/xisen-w/hl-imagenet) — HL-ImageNet：探索无神经网络静态图像分类中的启发式学习，剖析符号视觉规则的记忆与泛化边界。
- [ReClassic](https://arxiv.org/abs/2612.50249) — 智能体通过检查失败掩码，迭代修订经典图像分割中的图像特征、区域生成与边界规则。
- [Mininglamp-AI/polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) — Polyphony Agent：基于小型开源模型的免训练 ARC-AGI-3 启发式系统求解器，在交互中生长代码、轨迹、测试、规划器与验证器。
- [zpjbtdjm/pong-heuristic-learning](https://github.com/zpjbtdjm/pong-heuristic-learning) — Atari Pong 启发式学习实验，经 100 轮 Codex 引导迭代取得 30–0 评测战绩。

## 控制、机器人、时间序列与量化

- [lixus7/HeurTS](https://github.com/lixus7/HeurTS) — *Heuristic Learning for Time Series Forecasting*（[arXiv:2612.50186](https://arxiv.org/abs/2612.50186)，[项目页](https://lixus7.github.io/HeurTS/)）：无训练权重纯 CPU 时序预测程序，融合 11 条通用时序观测、节假日年历与数据集定制规则，在 7 个标准数据集上平均 MSE 比 13 个训练模型最优者低 **9.0%**，在知识截止日后的 54 个数据源上击败 6 个预训练时序大模型。
- [giogio444/heuristic-learning](https://github.com/giogio444/heuristic-learning) — *Applications and Extensions of Heuristic Learning*（[arXiv:2612.48653](https://arxiv.org/abs/2612.48653)）：将 HL 拓展至机器人与视觉的多模块联合优化和渐进式替换（涵盖 G1→H2 运动重定向、轨迹速度联合优化、在线跟踪及多视角相机运动估计，轨迹误差比 WildPose 低 **34.25%**、速度快 **6.42×**）。
- [HyMeS](https://arxiv.org/abs/2608.09410) — *Skills in Weights, Memory in Code*：权重空间训练无记忆 VLA 运动技能、代码空间用 HL 演化符号记忆以引导去噪循环，在 RoboMemArena 上相比 π0.5 将累计成功率从 52.5% 提至 **66.2%**、任务成功率从 41.3% 提至 **60.1%**。
- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — 365 字节零神经网络开环极限环控制器，在 22-DoF Unitree 灵巧手上完成下落接笔并持续旋转 60 秒（MuJoCo 1,024 次随机下落 89.2% 通过，8 秒适配粗 10% 的笔达 90.1%）。
- [toddwyl/hl-quant](https://github.com/toddwyl/hl-quant) — 面向固定回测引擎的极简量化策略启发式学习闭环（`Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide`）。
- [nico-koltermann/LitCEoH](https://github.com/nico-koltermann/LitCEoH) — 面向组合优化问题的基于文献上下文的启发式演化框架。

## 相邻方向：权重空间编程（Weight-Space Programming）

- [MatinKhajavi/Weight-Space-Programming](https://github.com/MatinKhajavi/Weight-Space-Programming) — *Sparks of Weight-Space Programming*（Takehi et al., 2026）的独立复现，探索前沿模型直接检查并编辑神经网络权重。
- [shapor/weight-space-experiments](https://github.com/shapor/weight-space-experiments) — *Sparks of Weight-Space Programming* 的盲测复现与对照实验。

## 相关精选列表

- [LV-Robotics-Lab/awesome-heuristic-learning](https://github.com/LV-Robotics-Lab/awesome-heuristic-learning) — 主打浏览器内实时交互 Demo 与复现记录（`REPRODUCTIONS.md`），覆盖围棋、Atari、MuJoCo、语音与机器人控制。
- [Ryanhu2001/awesome-heuristic-learning](https://github.com/Ryanhu2001/awesome-heuristic-learning) — 启发式学习论文、项目与基准精选清单。
- [Boom5426/Awesome-Weight-Space-Programming](https://github.com/Boom5426/Awesome-Weight-Space-Programming) — Weight-Space Programming 精选清单与活跃追踪库。
- [brighterr/awesome-wsp](https://github.com/brighterr/awesome-wsp) — 权重空间编程（WSP）中英双语精选库与配套站点（`awesome-wsp.github.io`）。
- [lobehub/awesome-rsi](https://github.com/lobehub/awesome-rsi) — 覆盖模型层、程序/脚手架层、底层 Infra 与具身方向的递归自改进（RSI）研究图谱。
- [YanjieZe/awesome-agentic-robotics](https://github.com/YanjieZe/awesome-agentic-robotics) — Agentic Robotics 论文清单，持续跟进具身方向的 HL 新论文。
- [Eurekaleo/awesome-ai-for-games](https://github.com/Eurekaleo/awesome-ai-for-games) — 游戏 AI 精选库，追踪 AAArena 等对抗启发式学习基准。
- [pengqianhan/awesome-AI-for-research](https://github.com/pengqianhan/awesome-AI-for-research) — AI-for-Research、自演化智能体与 LLM 驱动启发式演化精选列表。
- [yenanjing/awesome-ai-for-science](https://github.com/yenanjing/awesome-ai-for-science) — AI for Science 与科研自动化工具精选列表。
- [theseus-labs-rsi/awesome-rsi](https://github.com/theseus-labs-rsi/awesome-rsi) — 递归自我改进（RSI）与验证器驱动闭环改进路线图及论文集。
- [CIAM-Group/awesome-llm4aad](https://github.com/CIAM-Group/awesome-llm4aad) — LLM 自动化算法设计（EoH、CoupleEvo 等）。
- [ai4co/awesome-fm4co](https://github.com/ai4co/awesome-fm4co) — 面向组合优化的基础模型与 LLM 驱动启发式演化列表。

## 参与贡献

非常欢迎提交 Pull Request！新增启发式学习论文、评测基准或开源系统前请参考 [CONTRIBUTING.md](CONTRIBUTING.md)。

本项目基于 [MIT License](LICENSE) 开源。
