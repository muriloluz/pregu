# PREGU — Partial Reasoning Guided by Uncertainty

<div align="center">
<pre>
██████╗ ██████╗ ███████╗ ██████╗ ██╗   ██╗
██╔══██╗██╔══██╗██╔════╝██╔════╝ ██║   ██║
██████╔╝██████╔╝█████╗  ██║  ███╗██║   ██║
██╔═══╝ ██╔══██╗██╔══╝  ██║   ██║██║   ██║
██║     ██║  ██║███████╗╚██████╔╝╚██████╔╝
╚═╝     ╚═╝  ╚═╝╚══════╝ ╚═════╝  ╚═════╝

entropy: ▁▂▃▄▅▆▇███▇▆▅▄▃▂▁
             ▲ τ
             └── pause → latent refine → answer ✓
</pre>
</div>


<div align="center"> <img src="imgs/solution.png" width="85%" alt="PREGU overview"> <br> <small> <b>PREGU</b> monitors uncertainty during generation and triggers localized latent-space refinement only when the model hesitates. </small> </div>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Idea](#core-idea)
3. [Method](#method)
4. [Results](#results)
5. [Code Release](#code-release)
6. [Acknowledgments](#acknowledgments)
7. [Citation](#citation)
8. [License](#license)

---

## Introduction

This repository accompanies the paper:

**Partial Reasoning in Language Models: Search and Refinement Guided by Uncertainty**  
Murilo da Luz, Bruno Brandão, Luana Martins, Gustavo Oliveira, Bryan de Oliveira, Luckeciano Melo, Telma Soares  
arXiv:2601.12040 (cs.AI)  

Presented at **LaCATODA 2026** — The 10th Linguistic and Cognitive Approaches to Dialog Agents Workshop @ **AAAI-26**, **Jan 20–27, 2026**, Singapore Expo

📄 Paper (arXiv): https://arxiv.org/abs/2601.12040

🌐 HTML: https://arxiv.org/html/2601.12040v1


### TL;DR
PREGU is a two-stage inference framework that tracks next-token entropy during generation and triggers localized latent-space refinement when uncertainty spikes, aiming to improve the final answer without exhaustive exploration.

## Core Idea

PREGU operationalizes a **dual-process** view of inference:

- **Token space (System 1):** fast generation while tracking Shannon entropy of the next-token distribution.
- **Latent space (System 2):** when entropy exceeds a threshold, stop and refine only the uncertain region via localized latent-space search (Soft Reasoning).

---

## Method

High-level procedure:

1. Generate **N partial reasoning paths** and track next-token entropy.
2. When entropy exceeds a threshold **τ**, halt generation at that point.
3. Refine the partial reasoning prefix via **localized latent-space search** (Soft Reasoning).
4. Select the final answer using a combined verification signal (e.g., coherence + auxiliary judge score).

---

## Results

PREGU is evaluated with **LLaMA-3-8B**, **Mistral-7B**, and **Qwen2-7B** on standard reasoning benchmarks such as **GSM8K**, **GSM-Hard**, **SVAMP**, and **StrategyQA**. Overall, results suggest that uncertainty-triggered refinement can be beneficial in several settings, with performance depending on the model, dataset, and configuration.

---

## Code Release

🚧 **Code will be released soon.**  
This README will be updated with installation instructions and reproduction scripts.

---

## Acknowledgments

This work has been fully/partially funded by the project **Research and Development of Digital Agents Capable of Planning, Acting, Cooperating and Learning** supported by the **Advanced Knowledge Center in Immersive Technologies (AKCIT)**, with financial resources from the **PPI IoT/Manufatura 4.0 / PPI HardwareBR** of the **MCTI** grant number **057/2023**, signed with **EMBRAPII**.


## Citation

If you use this work, please cite:

```bibtex
@misc{daluz2026partialreasoninglanguagemodels,
      title={Partial Reasoning in Language Models: Search and Refinement Guided by Uncertainty},
      author={Murilo da Luz and Bruno Brandão and Luana Martins and Gustavo Oliveira and Bryan de Oliveira and Luckeciano Melo and Telma Soares},
      year={2026},
      eprint={2601.12040},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2601.12040},
}
```
## License

This repository's text and figures are licensed under **CC BY 4.0**:
https://creativecommons.org/licenses/by/4.0/