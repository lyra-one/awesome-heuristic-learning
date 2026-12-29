# Awesome Heuristic Learning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | [简体中文](README_zh.md)

A curated list of foundational essays, research papers, benchmarks, and open-source **Heuristic Learning (HL)** / **Heuristic System (HS)** implementations — evolving executable, interpretable, zero-weight code policies using coding agents and verifiable feedback loops instead of gradient descent.

> **What is Heuristic Learning?**  
> Instead of updating neural network weights via backpropagation, a coding agent iteratively edits executable code (rules, detectors, controllers, parsers, strategies) against fixed evaluators, regression suites, and error traces — turning previously unmaintainable heuristics into continuously evolving **Heuristic Systems**.

## Contents

- [Foundational Essays & Paradigm](#foundational-essays--paradigm)
- [Web, NLP & Document Extraction](#web-nlp--document-extraction)
- [Scientific Computing & Control](#scientific-computing--control)
- [Medicine & Tabular Decision Rules](#medicine--tabular-decision-rules)
- [Computer Vision & Games](#computer-vision--games)
- [Quantitative Finance](#quantitative-finance)
- [Related Curated Lists](#related-curated-lists)
- [Contributing](#contributing)

## Foundational Essays & Paradigm

- [Trinkle23897/learning-beyond-gradients](https://github.com/Trinkle23897/learning-beyond-gradients) — Jiayi Weng's foundational essay introducing **Heuristic Learning (HL)** and **Heuristic Systems (HS)**: why coding agents invert the maintenance cost curve of programmatic policies and enable regression-testable continual learning.
- [Trinkle23897/beating-neural-nets](https://github.com/Trinkle23897/beating-neural-nets) — Follow-up empirical study and reproducible code policies comparing Heuristic Learning against neural networks across control, vision, and board games.

## Web, NLP & Document Extraction

- [lyra-one/hl-webxtract](https://github.com/lyra-one/hl-webxtract) — Zero-dependency, zero-weight pure JavaScript HTML article, Markdown, and metadata extractor (~9.9 KB gzipped) evolved over 36 generations via Heuristic Learning; includes a Chrome MV3 Clipper Extension, CLI, npm package, and the open ClipBench-20 benchmark.

## Scientific Computing & Control

- [DonsetPG/fluid-heuristic-learning](https://github.com/DonsetPG/fluid-heuristic-learning) — *Heuristic Learning for Active Flow Control Using Coding Agents* ([arXiv:2607.11565](https://arxiv.org/html/2607.11565v1)). Reproducible HL protocol across 13 fluid-dynamics control benchmarks (FluidGym & BEACON) matching or outperforming DRL baselines with compact, physically interpretable controllers.

## Medicine & Tabular Decision Rules

- [MPU-Li-OmicsLab/medical-heuristic-learning](https://github.com/MPU-Li-OmicsLab/medical-heuristic-learning) — **Medical Heuristic Learning (MHL)**: LLM-driven white-box rule generation and continual learning for small-sample, class-imbalanced medical tabular data requiring full auditability.

## Computer Vision & Games

- [xisen-w/hl-imagenet](https://github.com/xisen-w/hl-imagenet) — **HL-ImageNet**: Experimenting with Heuristic Learning for static image classification without neural networks, exploring the memorization vs. generalization boundary of symbolic vision rules.
- [zpjbtdjm/pong-heuristic-learning](https://github.com/zpjbtdjm/pong-heuristic-learning) — Atari Pong heuristic learning experiment achieving a 30–0 evaluation record across 100 Codex-guided code iterations.

## Quantitative Finance

- [toddwyl/hl-quant](https://github.com/toddwyl/hl-quant) — Minimalist Heuristic Learning loop for quantitative trading strategy optimization (`Probe -> Diagnose -> Propose -> Patch -> Evaluate -> Decide`) over a fixed backtester.

## Related Curated Lists

- [pengqianhan/awesome-AI-for-research](https://github.com/pengqianhan/awesome-AI-for-research) — Curated list of AI-for-Research, self-evolving agents, and LLM-driven heuristic evolution projects.
- [yenanjing/awesome-ai-for-science](https://github.com/yenanjing/awesome-ai-for-science) — Curated list of AI for Science and research automation tools.
- [theseus-labs-rsi/awesome-rsi](https://github.com/theseus-labs-rsi/awesome-rsi) — Curated roadmap and papers on Recursive Self-Improvement (RSI) and closed-loop verifier-driven improvement.

## Contributing

Pull requests are very welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new Heuristic Learning papers, benchmarks, or open-source systems.
