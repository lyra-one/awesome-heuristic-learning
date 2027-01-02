<div align="center">

<img src="assets/logo.png" width="76" height="76" alt="Awesome Heuristic Learning Logo" />

# Awesome Heuristic Learning

**A curated directory of Heuristic Learning (HL) & Heuristic System (HS) essays, papers, benchmarks, sub-kilobyte classifiers, and zero-weight code-evolution projects.**

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![Domains](https://img.shields.io/badge/Domains-8%20Active-EA580C.svg?style=flat-square)](#at-a-glance)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-16A34A.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181B.svg?style=flat-square)](LICENSE)

**English** · [简体中文](README_zh.md)

[At a Glance](#at-a-glance) · [Foundational & Critique](#foundational-essays--critique) · [Benchmarks & Auditing](#benchmarks-auditing--verification) · [Sub-KB Code-Golf](#sub-kilobyte-classifiers--code-golf-ml) · [Domains](#web-nlp--systems) · [Related Lists](#related-curated-lists) · [Contributing](#contributing)

</div>

<br />

<div align="center">
  <img src="assets/hero_banner.png" width="100%" alt="Heuristic Learning Closed-Loop Paradigm and Curated Ecosystem Map" />
</div>

<br />

## Why Heuristic Learning

Instead of updating black-box neural network weights via backpropagation, a coding agent iteratively edits executable source code — rules, parsers, controllers, detectors, and strategies — against fixed evaluators, regression suites, and error traces.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Zero-Weight &amp; Sub-KB</h3>
      Policies compile down to plain, human-readable source code — from <strong>68-byte</strong> MoE schedulers and <strong>365-byte</strong> robotics controllers to <strong>12.65 KB</strong> HTML5 clippers — fully auditable line by line.
    </td>
    <td width="33%" valign="top">
      <h3>Verifiable Closed-Loop</h3>
      Every edit is driven by concrete failure diffs and deterministic evaluators rather than stochastic gradient steps, turning brittle scripts into evolving <strong>Heuristic Systems</strong>.
    </td>
    <td width="33%" valign="top">
      <h3>Regression-Testable</h3>
      Bug fixes and edge-case patches lock in via unit tests and held-out suites, enabling continual improvement without catastrophic forgetting.
    </td>
  </tr>
</table>

## At a Glance

| Project | Domain | Key Idea / Verified Highlight | Type |
| :--- | :--- | :--- | :--- |
| [learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) | Paradigm | Foundational essay defining Heuristic Learning (HL) & Heuristic Systems (HS) | Essay |
| [beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) | Paradigm | ImageNet-1K 66.0% (0 NN), CIFAR-100 81.15% (1.7 KB), 19×19 Go, 365B Unitree hand | Study |
| [What HL Leaves Behind](https://github.com/koriyoshi2041/heuristic-learning-experiments) | Critique / Audit | Counterfactual audit of Unitree pen-spinning friction & taxonomy of code artifacts ([arXiv:2612.48218](https://arxiv.org/abs/2612.48218)) | Paper + Code |
| [HeurTS](https://github.com/lixus7/HeurTS) | Time Series | Zero-weight CPU forecasters beating 13 trained nets by 9.0% MSE & 6 pretrained models post-cutoff ([arXiv:2612.50186](https://arxiv.org/abs/2612.50186)) | Paper + Code |
| [HL Joint Optimization](https://github.com/giogio444/heuristic-learning) | Robotics / CV | Multi-module joint optimization & incremental replacement (34.25% lower error, 6.42× faster vs. WildPose; [arXiv:2612.48653](https://arxiv.org/abs/2612.48653)) | Paper + Code |
| [HyMeS](https://arxiv.org/abs/2608.09410) | Robotics / Hybrid | Motor skills in VLA weights + symbolic memory in HL code; RoboMemArena TSR 41.3% → 60.1% over π0.5 | Paper |
| [hl-webxtract](https://github.com/lyra-one/hl-webxtract) | Web & NLP | Pure JS HTML5 parser & Markdown clipper (12.65 KB gzip-9, 37 gens, 0 deps) + ClipBench-20 | System |
| [RSI-heuristic-learning](https://github.com/lidangzzz/RSI-heuristic-learning) | NLP | Non-neural GLUE CoLA system (official val MCC 0.39468, Acc 75.74%, beating BERT-Small/Medium) | System |
| [beating-bert-without-nn](https://github.com/RZFan525/beating-bert-without-neural-network) | Information Retrieval | Pure-code MS MARCO passage retrieval reaching 0.370 MRR@10 (surpassing BERT-Large at 0.369) | System |
| [hl-moe](https://github.com/the0cp/hl-moe) | AI Infra / Sub-KB | 68-byte MoE expert placement & offloading scheduler for Qwen3-Coder-Next | Policy |
| [unitree (`365b.py`)](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) | Sub-KB / Robotics | 365-byte pure Python pen-spinning policy (89.2% on 1,024 drops; 90.1% in 8s adapt) | Policy |
| [mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) | Sub-KB Code-Golf | Philleo-993: 993-byte compressed Python MNIST classifier (99.25% test acc) | Classifier |
| [fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) | Science / CFD | Reproducible HL across 13 FluidGym & BEACON benchmarks ([arXiv:2607.11565](https://arxiv.org/abs/2607.11565)) | Paper + Code |
| [medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) | Medicine | Auditable white-box clinical decision rules for small-sample, imbalanced tabular data | Framework |
| [AAArena](https://github.com/THU-CST-SAST/AAArena) | Games / Eval | 12-game adversarial HL suite vs. 1,920 human programs ([arXiv:2610.12341](https://arxiv.org/abs/2610.12341)) | Benchmark |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) | Evaluation | 45-task shielded benchmark evaluating LLM agents via iterative executable policy authoring | Benchmark |
| [polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) | Reasoning | Training-free ARC-AGI-3 Heuristic System solver growing code, tests & verifiers | Agent |
| [hl-quant](https://github.com/toddwyl/hl-quant) | Quant Finance | Minimalist `Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide` backtest loop | Framework |

## Foundational Essays & Critique

- [Trinkle23897/learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) — Jiayi Weng's foundational essay introducing Heuristic Learning (HL) and Heuristic Systems (HS): why coding agents invert the maintenance cost curve of programmatic policies and enable regression-testable continual learning.
- [Trinkle23897/beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) — Follow-up empirical study and reproducible code policies: ImageNet-1K 66.0% top-1 beating AlexNet with zero neural nets/gradients, CIFAR-100 81.15% in 1,704 bytes, 19×19 Go 75% win rate vs. Pachi in ~2,000 lines of C++, 365-byte Unitree dexterous-hand pen spinning, plus Atari-57 and MuJoCo-11.
- [koriyoshi2041/heuristic-learning-experiments](https://github.com/koriyoshi2041/heuristic-learning-experiments) — *What Heuristic Learning Leaves Behind* ([arXiv:2612.48218](https://arxiv.org/abs/2612.48218)). Empirical and counterfactual critique of the Unitree pen-spinning friction experiment (showing finger-to-finger friction leakage at 180 ms before pen contact) and a taxonomy of artifacts retained in code after agent debugging (action rules, partitions, diagnostics, learning biases).

## Benchmarks, Auditing & Verification

- [THU-CST-SAST/AAArena](https://github.com/THU-CST-SAST/AAArena) — *Can AI Agents Learn Their Way to the Top?* ([arXiv:2610.12341](https://arxiv.org/abs/2610.12341)). 12-game adversarial heuristic learning ladder against 1,920 archived human programs with official Codex and Claude Code harnesses (Opus 5.5 + Claude Code earned 6/12 gold medals).
- [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) — *Evaluating LLM Agents by Authoring Executable Policies* (under review at ICLR 2027). 45 discrete and continuous tasks spanning solo, competitive, and cooperative settings inside a shielded execution sandbox.
- [SEAL](https://arxiv.org/abs/2607.24300) — Investigates verifier-hacking failure modes when coding agents author both policies and self-tests, introducing independent verification checks to filter inflated revisions.
- [RoboNemesis](https://arxiv.org/abs/2612.35259) — Active adversarial tester probing hidden assumptions in frozen robotic code policies, surfacing verified counterexamples for 366 out of 490 programs that passed passive evaluation suites.
- [HLBench](https://hlbench.github.io/) — 42-task benchmark across 8 domains evaluating two-stage program synthesis and compression under fixed time budgets.
- [EvoPolicyGym](https://arxiv.org/abs/2607.02440) — Evaluates iterative policy-file editing and unseen-scenario generalization under fixed environment interaction budgets.
- [ControlHarbor](https://arxiv.org/abs/2611.16867) — Audits submitted Python control policies against physical disturbances and held-out random seeds.
- [Heuristic-NLP](https://heuristic-nlp.github.io/) — Evaluates 10 coding agents authoring and revising executable non-neural programs across 15 language benchmarks over 3 rounds.

## Sub-Kilobyte Classifiers & Code-Golf ML

- [the0cp/hl-moe](https://github.com/the0cp/hl-moe) — 68-byte MoE expert scheduler for Qwen3-Coder-Next, deciding GPU/CPU execution and expert weight swapping with zero neural overhead.
- [Joshwong1908/exoplanet-150b](https://github.com/Joshwong1908/exoplanet-150b) — 141-byte analytical formula vetting exoplanet transits against false positives across Kepler, K2, and TESS light curves.
- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — 365-Byte Unitree Dexterous Hand Pen-Spinning Policy: pure Python one-liner (`365b.py`) packing 176 joint targets (22 DoF × 8 poses) and an import-free complex-number yaw phase aligner (`(e[3]+1j*e[4])**1e-6`), spinning a falling pen for 60s on 913/1,024 drops (89.2%) with zero NN/GPU/demos — and adapting to a 10% thicker pen (90.1%, `365b-thick.py`) in 8 seconds of simulation.
- [Riverotime/tts-993b-zh](https://github.com/Riverotime/tts-993b-zh) — 993-byte pure-NumPy Mandarin Chinese speech synthesizer evolved via Heuristic Learning.
- [jphilleo/mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) — Philleo-993: a 993-byte compressed Python MNIST classifier (weights + inference code) achieving 99.25% official test accuracy via Codex-guided architecture, quantization, and gzip-layout optimization.
- [ZemingL/Maskless](https://github.com/ZemingL/Maskless) — 1,492-byte zero-NN video object segmentation kernel reaching 56.39 J&F on DAVIS 2017 val.
- **Notable Community Code-Golf Milestones (Dec 2026)** *(PRs with canonical repo links welcome)*:
  - **Miles Cranmer** — 154-byte, 3-line pure Python + NumPy MNIST classifier (95% accuracy) using PySR and 64-bit integer-overflow ASCII weight generation.
  - **LotusDecoder** — 562-byte Speech Commands 12-class voice classifier (70.9% balanced accuracy, 0.15 ms CPU, zero NN/backprop) using energy-quantile time warping.
  - **Lixin Xu** — 103-byte neural-network-free dexterous in-hand rotation controller.
  - **Yibo Wen** — 114-byte protein transmembrane position predictor (0.81 F1).

## Web, NLP & Systems

- [lyra-one/hl-webxtract](https://github.com/lyra-one/hl-webxtract) — Zero-dependency, zero-weight pure JavaScript HTML article, Markdown, and metadata extractor (**12.65 KB** gzip-9, 3–4× faster than quantized GBDT) evolved over 37 generations via Heuristic Learning; includes a Chrome MV3 Clipper Extension (with Zhihu/X single-answer picker & WeChat native support), CLI, npm package, and the open **ClipBench-20** benchmark.
- [lidangzzz/RSI-heuristic-learning](https://github.com/lidangzzz/RSI-heuristic-learning) — From-scratch non-neural, zero-backprop GLUE CoLA system built from classical features, hand-written rules, and shallow learners iterated by coding agents; reaches official validation **MCC 0.39468** (75.74% accuracy), surpassing BERT-Small and BERT-Medium.
- [RZFan525/beating-bert-without-neural-network](https://github.com/RZFan525/beating-bert-without-neural-network) — Agent-authored pure-code passage retrieval systems on MS MARCO dev, reaching **0.370 MRR@10** without neural networks (vs. BERT-Large 0.369).
- [koriyoshi2041/cawl-inferior](https://github.com/koriyoshi2041/cawl-inferior) — A purely heuristic language system with a 374 KB core capable of grammar induction, event tracking, word-problem solving, and Python code generation.

## Biology, Medicine & Science

- [Open-SSI/life.zip](https://github.com/Open-SSI/life.zip) — Compressing the biological logic chain from DNA to RNA, proteins, cells, and tissues into under 100 KB of executable code.
- [MPU-Li-OmicsLab/medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) — Medical Heuristic Learning (MHL): LLM-driven white-box rule generation and continual learning for small-sample, class-imbalanced medical tabular data requiring full auditability.
- [DonsetPG/fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) — *Heuristic Learning for Active Flow Control Using Coding Agents* ([arXiv:2607.11565](https://arxiv.org/abs/2607.11565)). Reproducible HL protocol across 13 fluid-dynamics control benchmarks (FluidGym & BEACON) matching or outperforming DRL baselines with compact, physically interpretable controllers.
- [JGong-CatenaryGong/beating-schnet-without-neural-nets](https://github.com/JGong-CatenaryGong/beating-schnet-without-neural-nets) — Neural-network-free QM9 molecular energy prediction combining agent-evolved geometric descriptors with linear fitting.
- [Medical Image Segmentation Is Now Just Another Coding Task](https://arxiv.org/abs/2611.31673) — Coding agents iteratively synthesize and inspect classical segmentation pipelines directly from annotated medical images.

## Computer Vision, Games & Reasoning

- [xisen-w/hl-imagenet](https://github.com/xisen-w/hl-imagenet) — HL-ImageNet: Experimenting with Heuristic Learning for static image classification without neural networks, analyzing the memorization vs. generalization boundary of symbolic vision rules.
- [ReClassic](https://arxiv.org/abs/2612.50249) — Agent-driven classical image segmentation that diagnoses mask errors to iteratively revise image features, region proposals, and boundary rules.
- [Mininglamp-AI/polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) — Polyphony Agent: a training-free ARC-AGI-3 Heuristic System solver running on small open models, growing code, traces, tests, planners, and verifiers during play.
- [zpjbtdjm/pong-heuristic-learning](https://github.com/zpjbtdjm/pong-heuristic-learning) — Atari Pong heuristic learning experiment achieving a 30–0 evaluation record across 100 Codex-guided code iterations.

## Control, Robotics, Time Series & Quant

- [lixus7/HeurTS](https://github.com/lixus7/HeurTS) — *Heuristic Learning for Time Series Forecasting: Beating Neural Forecasters with Code and Common Sense* ([arXiv:2612.50186](https://arxiv.org/abs/2612.50186), [Project Page](https://lixus7.github.io/HeurTS/)). Zero-weight CPU forecasting programs combining 11 empirical observations, holiday almanacs, and dataset-tailored code; achieves **9.0% lower MSE** than the best of 13 trained neural networks across 7 standard benchmarks and outperforms 6 pretrained forecasters on 54 post-cutoff sources.
- [giogio444/heuristic-learning](https://github.com/giogio444/heuristic-learning) — *Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision* ([arXiv:2612.48653](https://arxiv.org/abs/2612.48653)). Extends HL to multi-module joint optimization (G1→H2 retargeting, arm trajectory+speed co-optimization, online tracking, and multiview camera motion estimation with **34.25% lower trajectory error at 6.42× speed** vs. WildPose).
- [HyMeS](https://arxiv.org/abs/2608.09410) — *Skills in Weights, Memory in Code: Hybrid Learning for Memory-Dependent Robot Manipulation*. Pairs a Markovian flow-matching VLA (motor skills in weights) with an HL-evolved executable symbolic memory steering the denoising loop, boosting RoboMemArena CSR from 52.5% → **66.2%** and TSR from 41.3% → **60.1%** over π0.5.
- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — Zero-NN 365-byte open-loop limit-cycle controller for catching and spinning a falling pen for 60s on a 22-DoF Unitree dexterous hand (89.2% pass rate across 1,024 randomized drops in MuJoCo; 90.1% after 8s adaptation to a 10% thicker pen).
- [toddwyl/hl-quant](https://github.com/toddwyl/hl-quant) — Minimalist Heuristic Learning loop for quantitative trading strategy optimization (`Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide`) over a fixed backtester.
- [nico-koltermann/LitCEoH](https://github.com/nico-koltermann/LitCEoH) — Literature-Based Contextual Evolution of Heuristics for combinatorial optimization problems.

## Adjacent: Weight-Space Programming

- [MatinKhajavi/Weight-Space-Programming](https://github.com/MatinKhajavi/Weight-Space-Programming) — Independent replication of *Sparks of Weight-Space Programming* (Takehi et al., 2026), where frontier models directly inspect and edit neural network weights.
- [shapor/weight-space-experiments](https://github.com/shapor/weight-space-experiments) — Blind replication and control experiments for *Sparks of Weight-Space Programming*.

## Related Curated Lists

- [LV-Robotics-Lab/awesome-heuristic-learning](https://github.com/LV-Robotics-Lab/awesome-heuristic-learning) — Interactive browser demos and reproductions (`REPRODUCTIONS.md`) of Heuristic Learning policies across Go, Atari, MuJoCo, Speech Commands, and robotics.
- [Ryanhu2001/awesome-heuristic-learning](https://github.com/Ryanhu2001/awesome-heuristic-learning) — Curated list of Heuristic Learning papers, projects, and benchmarks.
- [Boom5426/Awesome-Weight-Space-Programming](https://github.com/Boom5426/Awesome-Weight-Space-Programming) — Curated list and active tracker for Weight-Space Programming (WSP) and adjacent Heuristic Learning projects.
- [brighterr/awesome-wsp](https://github.com/brighterr/awesome-wsp) — Bilingual curated collection and website (`awesome-wsp.github.io`) for Weight-Space Programming papers, replications, and benchmarks.
- [lobehub/awesome-rsi](https://github.com/lobehub/awesome-rsi) — Comprehensive research map of Recursive Self-Improvement spanning model, harness/program, infra, and embodied loops.
- [YanjieZe/awesome-agentic-robotics](https://github.com/YanjieZe/awesome-agentic-robotics) — Reading list on agentic robotics tracking recent HL robotics papers.
- [Eurekaleo/awesome-ai-for-games](https://github.com/Eurekaleo/awesome-ai-for-games) — Curated list of AI for games tracking adversarial heuristic learning benchmarks such as AAArena.
- [pengqianhan/awesome-AI-for-research](https://github.com/pengqianhan/awesome-AI-for-research) — Curated list of AI-for-Research, self-evolving agents, and LLM-driven heuristic evolution projects.
- [yenanjing/awesome-ai-for-science](https://github.com/yenanjing/awesome-ai-for-science) — Curated list of AI for Science and research automation tools.
- [theseus-labs-rsi/awesome-rsi](https://github.com/theseus-labs-rsi/awesome-rsi) — Curated roadmap and papers on Recursive Self-Improvement (RSI) and closed-loop verifier-driven improvement.
- [CIAM-Group/awesome-llm4aad](https://github.com/CIAM-Group/awesome-llm4aad) — LLM for Automated Algorithm Design (EoH, CoupleEvo, etc.).
- [ai4co/awesome-fm4co](https://github.com/ai4co/awesome-fm4co) — Foundation models and LLM-driven heuristic evolution for combinatorial optimization.

## Contributing

Pull requests are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new Heuristic Learning papers, benchmarks, or open-source systems.

Released under the [MIT License](LICENSE).
