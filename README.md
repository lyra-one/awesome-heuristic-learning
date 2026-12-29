<div align="center">

<img src="assets/logo.png" width="76" height="76" alt="Awesome Heuristic Learning Logo" />

# Awesome Heuristic Learning

**A curated directory of Heuristic Learning (HL) & Heuristic System (HS) essays, papers, benchmarks, sub-kilobyte classifiers, and zero-weight code-evolution projects.**

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![Domains](https://img.shields.io/badge/Domains-6%20Active-EA580C.svg?style=flat-square)](#at-a-glance)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-16A34A.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181B.svg?style=flat-square)](LICENSE)

**English** · [简体中文](README_zh.md)

[At a Glance](#at-a-glance) · [Foundational](#foundational-essays--paradigm) · [Sub-KB Code-Golf](#sub-kilobyte-classifiers--code-golf-ml) · [Domains](#web-nlp--document-extraction) · [Related Lists](#related-curated-lists) · [Contributing](#contributing)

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
      Policies compile down to plain, human-readable source code — from <strong>365-byte</strong> robotics controllers to <strong>12.65 KB</strong> HTML5 clippers — fully auditable line by line.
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

---

## At a Glance

| Project | Domain | Key Idea / Verified Highlight | Type |
| :--- | :--- | :--- | :---: |
| [learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) | Paradigm | Foundational essay defining Heuristic Learning (HL) & Heuristic Systems (HS) | Essay |
| [beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) | Paradigm | ImageNet-1K 66.0% (0 NN), CIFAR-100 81.15% (1.7 KB), 19×19 Go, 365B Unitree hand | Study |
| [hl-webxtract](https://github.com/lyra-one/hl-webxtract) | Web & NLP | Pure JS HTML5 parser & Markdown clipper (`12.65 KB` gzip-9, 37 gens, 0 deps) + ClipBench-20 | System |
| [unitree (`365b.py`)](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) | Sub-KB / Robotics | 365-byte pure Python pen-spinning policy (`89.2%` on 1,024 drops; `90.1%` in 8s adapt) | Policy |
| [mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) | Sub-KB Code-Golf | Philleo-993: 993-byte compressed Python MNIST classifier (`99.25%` test acc) | Classifier |
| [fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) | Bio / Science | Reproducible HL across 13 FluidGym & BEACON benchmarks ([arXiv:2607.11565](https://arxiv.org/html/2607.11565v1)) | Paper + Code |
| [medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) | Medicine | Auditable white-box clinical decision rules for small-sample, imbalanced tabular data | Framework |
| [polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) | Reasoning | Training-free ARC-AGI-3 Heuristic System solver growing code, tests & verifiers | Agent |
| [AAArena](https://github.com/THU-CST-SAST/AAArena) | Games / Eval | 12-game coding-agent evaluation suite with official Codex & Claude Code harnesses | Benchmark |
| [hl-quant](https://github.com/toddwyl/hl-quant) | Quant Finance | Minimalist `Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide` backtest loop | Framework |

---

## Foundational Essays & Paradigm

- [Trinkle23897/learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) — Jiayi Weng's foundational essay introducing **Heuristic Learning (HL)** and **Heuristic Systems (HS)**: why coding agents invert the maintenance cost curve of programmatic policies and enable regression-testable continual learning.
- [Trinkle23897/beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) — Follow-up empirical study and reproducible code policies: ImageNet-1K 66.0% top-1 beating AlexNet with zero neural nets/gradients, CIFAR-100 81.15% in 1,704 bytes, 19×19 Go 75% win rate vs. Pachi in ~2,000 lines of C++, 365-byte Unitree dexterous-hand pen spinning, plus Atari-57 and MuJoCo-11.

## Web, NLP & Document Extraction

- [lyra-one/hl-webxtract](https://github.com/lyra-one/hl-webxtract) — Zero-dependency, zero-weight pure JavaScript HTML article, Markdown, and metadata extractor (`12.65 KB` gzip-9, 3–4× faster than quantized GBDT) evolved over 37 generations via Heuristic Learning; includes a Chrome MV3 Clipper Extension (with Zhihu/X single-answer picker & WeChat native support), CLI, npm package, and the open ClipBench-20 benchmark.

## Sub-Kilobyte Classifiers & Code-Golf ML

- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — **365-Byte Unitree Dexterous Hand Pen-Spinning Policy**: pure Python one-liner (`365b.py`) packing 176 joint targets (22 DoF × 8 poses) and an import-free complex-number yaw phase aligner (`(e[3]+1j*e[4])**1e-6`), catching and spinning a falling pen for 60s on **913/1,024 drops (89.2%)** with zero NN/GPU/demos — and adapting to a 10% thicker pen (**90.1%**, `365b-thick.py`) in 8 seconds of simulation.
- [jphilleo/mnist-golf-1000](https://github.com/jphilleo/mnist-golf-1000) — **Philleo-993**: a 993-byte compressed Python MNIST classifier (weights + inference code) achieving 99.25% official test accuracy via Codex-guided architecture, quantization, and gzip-layout optimization.
- **Notable Community Code-Golf Milestones (Dec 2026)** *(PRs with canonical repo links welcome)*:
  - Miles Cranmer — 154-byte, 3-line pure Python + NumPy MNIST classifier (95% accuracy) using PySR and 64-bit integer-overflow ASCII weight generation.
  - LotusDecoder — 562-byte Speech Commands 12-class voice classifier (70.9% balanced accuracy, 0.15 ms CPU, zero NN/backprop) using energy-quantile time warping.
  - Lixin Xu — 103-byte neural-network-free dexterous in-hand rotation controller.
  - Yibo Wen — 114-byte protein transmembrane position predictor (0.81 F1).

## Biology, Medicine & Science

- [Open-SSI/life.zip](https://github.com/Open-SSI/life.zip) — Compressing the biological logic chain from DNA to RNA, proteins, cells, and tissues into under 100 KB of executable code.
- [MPU-Li-OmicsLab/medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) — **Medical Heuristic Learning (MHL)**: LLM-driven white-box rule generation and continual learning for small-sample, class-imbalanced medical tabular data requiring full auditability.
- [DonsetPG/fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) — *Heuristic Learning for Active Flow Control Using Coding Agents* ([arXiv:2607.11565](https://arxiv.org/html/2607.11565v1)). Reproducible HL protocol across 13 fluid-dynamics control benchmarks (FluidGym & BEACON) matching or outperforming DRL baselines with compact, physically interpretable controllers.

## Computer Vision, Games & Reasoning

- [xisen-w/hl-imagenet](https://github.com/xisen-w/hl-imagenet) — **HL-ImageNet**: Experimenting with Heuristic Learning for static image classification without neural networks, analyzing the memorization vs. generalization boundary of symbolic vision rules.
- [Mininglamp-AI/polyphony-arc-3](https://github.com/Mininglamp-AI/polyphony-arc-3) — **Polyphony Agent**: a training-free ARC-AGI-3 Heuristic System solver running on small open models, growing code, traces, tests, planners, and verifiers during play.
- [THU-CST-SAST/AAArena](https://github.com/THU-CST-SAST/AAArena) — 12-game coding-agent evaluation suite with official Codex and Claude Code harnesses for long-running heuristic policy evolution.
- [zpjbtdjm/pong-heuristic-learning](https://github.com/zpjbtdjm/pong-heuristic-learning) — Atari Pong heuristic learning experiment achieving a `30–0` evaluation record across 100 Codex-guided code iterations.

## Control, Robotics, Combinatorial Optimization & Quant

- [Trinkle23897/beating-neural-nets/tree/main/unitree](https://github.com/Trinkle23897/beating-neural-nets/tree/main/unitree) — Zero-NN 365-byte open-loop limit-cycle controller for catching and spinning a falling pen for 60s on a 22-DoF Unitree dexterous hand (89.2% pass rate across 1,024 randomized drops in MuJoCo; 90.1% after 8s adaptation to a 10% thicker pen).
- [toddwyl/hl-quant](https://github.com/toddwyl/hl-quant) — Minimalist Heuristic Learning loop for quantitative trading strategy optimization (`Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide`) over a fixed backtester.
- [nico-koltermann/LitCEoH](https://github.com/nico-koltermann/LitCEoH) — Literature-Based Contextual Evolution of Heuristics for combinatorial optimization problems.

## Adjacent: Weight-Space Programming

- [MatinKhajavi/Weight-Space-Programming](https://github.com/MatinKhajavi/Weight-Space-Programming) — Independent replication of *Sparks of Weight-Space Programming* (Takehi et al., 2026), where frontier models directly inspect and edit neural network weights.
- [shapor/weight-space-experiments](https://github.com/shapor/weight-space-experiments) — Blind replication and control experiments for *Sparks of Weight-Space Programming*.

## Related Curated Lists

- [pengqianhan/awesome-AI-for-research](https://github.com/pengqianhan/awesome-AI-for-research) — Curated list of AI-for-Research, self-evolving agents, and LLM-driven heuristic evolution projects.
- [yenanjing/awesome-ai-for-science](https://github.com/yenanjing/awesome-ai-for-science) — Curated list of AI for Science and research automation tools.
- [theseus-labs-rsi/awesome-rsi](https://github.com/theseus-labs-rsi/awesome-rsi) — Curated roadmap and papers on Recursive Self-Improvement (RSI) and closed-loop verifier-driven improvement.
- [CIAM-Group/awesome-llm4aad](https://github.com/CIAM-Group/awesome-llm4aad) — LLM for Automated Algorithm Design (EoH, CoupleEvo, etc.).
- [ai4co/awesome-fm4co](https://github.com/ai4co/awesome-fm4co) — Foundation models and LLM-driven heuristic evolution for combinatorial optimization.

---

## Contributing

Pull requests are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new Heuristic Learning papers, benchmarks, or open-source systems.

Released under the [MIT License](LICENSE).
