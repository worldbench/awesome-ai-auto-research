[![Awesome Logo](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![arXiv](https://img.shields.io/badge/arXiv-2605.18661-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.18661)
[![Project Page](https://img.shields.io/badge/Project-Page-orange?style=flat-square&logo=gitbook)](https://worldbench.github.io/awesome-ai-auto-research)
![Visitors](https://komarev.com/ghpvc/?username=worldbench&repo=awesome-ai-auto-research&label=Hello,%20Visitor%20&color=yellow&style=social)
[![PR's Welcome](https://img.shields.io/badge/PRs-welcome-red.svg?style=flat)](https://github.com/worldbench/awesome-ai-auto-research/pulls)

# :sunglasses: Awesome AI Auto-Research

| <img width="100%" src="docs/assets/teaser_paper.png"> |
|:-:|

This repository accompanies the survey paper **"[AI for Auto-Research: Roadmap & User Guide](https://worldbench.github.io/awesome-ai-auto-research)"** and tracks papers on AI-assisted and automated scientific research, covering the **full research lifecycle**.

### :robot: AI Auto-Research

We organize the academic research lifecycle as eight interconnected stages grouped into four epistemological phases. Each phase serves a distinct function in producing, scrutinizing, and communicating scientific knowledge.

| | |
|:-:|:-|
| <img width="360px" src="docs/assets/s1.png"> | **Phase 1: Creation**<br>Generating novel research ideas, searching and synthesizing literature, running coding experiments, and creating publication-quality tables and figures. This phase spans **Idea Generation**, **Literature Review**, **Coding & Experiments**, and **Tables & Figures**. |
| <img width="360px" src="docs/assets/s5.png"> | **Phase 2: Writing**<br>Drafting, editing, and polishing academic manuscripts. AI assistance ranges from semi-automated grammar and citation tools to fully automated paper generation — the most commercially mature yet ethically contested stage. |
| <img width="360px" src="docs/assets/s6.png"> | **Phase 3: Validation**<br>Automated peer review generation, reviewer-paper matching, review quality assessment, and AI-assisted author rebuttals. This phase covers **Peer Review** and **Rebuttal & Revision**. |
| <img width="360px" src="docs/assets/s8.png"> | **Phase 4: Dissemination**<br>Converting papers into slides, posters, videos, websites, and social media content. Each output format targets a different audience and demands its own design logic and AI tool chain. |
| | |

For additional details, kindly refer to our :books: [**Paper**](https://worldbench.github.io/assets_common/papers/survey-ai-auto-research.pdf) and :earth_asia: [**Project Page**](https://worldbench.github.io/awesome-ai-auto-research).

### :books: Citation
If you find this work helpful for your research, please kindly consider citing our paper:
```bibtex
@article{survey-ai-auto-research,
  title   = {{AI} for {Auto-Research}: Roadmap \& User Guide},
  author  = {Kong, Lingdong and Sun, Xian and Chow, Wei and Li, Linfeng and Lin, Kevin Qinghong and Zhang, Xuan Billy
             and Wang, Song and Li, Rong and Wu, Qing and Gao, Wei and Wang, Yingshuo and Xie, Shaoyuan
             and Liu, Jiachen and Qu, Leigang and Li, Shijie and Ng, Lai Xing and Cottereau, Benoit R.
             and Liu, Ziwei and Chua, Tat-Seng and Ooi, Wei Tsang},
  journal = {arXiv preprint arXiv:2605.18661},
  year    = {2026}
}
```



## Table of Contents
- [**0. Background**](#background)
<!--
    - [What Is AI Auto-Research?](#what-is-ai-auto-research)
    - [Five Central Findings](#five-central-findings)
- [**Exhibition: AI-Generated Artifacts**](#exhibition-ai-generated-research-artifacts)
    - [Slide Decks](#ai-generated-slide-decks)
    - [Research Posters](#ai-generated-research-posters)
-->
- [**1. Idea Generation**](#1-idea-generation)
    - [LLM Internal Knowledge-Based Generation](#llm-internal-knowledge-based-generation)
    - [External Signal-Driven Generation](#external-signal-driven-generation)
    - [Multi-Agent Collaborative Generation](#multi-agent-collaborative-generation)
    - [Novelty and Feasibility Assessment](#novelty-and-feasibility-assessment)
- [**2. Literature Review & Paper Search**](#2-literature-review-paper-search)
    - [Literature Retrieval](#literature-retrieval)
    - [Survey & Related Work Generation](#survey-related-work-generation)
    - [Deep Research Agents](#deep-research-agents)
    - [Retrieval and Synthesis Quality Assessment](#retrieval-and-synthesis-quality-assessment)
- [**3. Coding & Experimentation**](#3-coding-experimentation)
    - [Code Generation](#code-generation)
    - [Paper-to-Code](#paper-to-code)
    - [Experiment Execution & Orchestration](#experiment-execution-orchestration)
    - [Code Correctness and Reproducibility Assessment](#code-correctness-and-reproducibility-assessment)
- [**4. Tables & Figures**](#4-tables-figures)
    - [Scientific Figure Generation](#scientific-figure-generation)
    - [Table Understanding & Generation](#table-understanding-generation)
    - [Mathematical Formulas & TikZ](#mathematical-formulas-tikz)
    - [Visual Fidelity and Scientific Accuracy Assessment](#visual-fidelity-and-scientific-accuracy-assessment)
- [**5. Paper Writing**](#5-paper-writing)
    - [Semi-Automated Writing Assistance](#semi-automated-writing-assistance)
    - [Fully Automated Paper Generation](#fully-automated-paper-generation)
    - [Societal Analysis](#societal-analysis)
    - [Writing Quality and AI Detection Assessment](#writing-quality-and-ai-detection-assessment)
- [**6. Peer Review**](#6-peer-review)
    - [Automated Review Generation](#automated-review-generation)
    - [Meta-Review & Reviewer Matching](#meta-review-reviewer-matching)
    - [Review Quality Assessment](#review-quality-assessment)
    - [Adversarial Attacks & Bias Analysis](#adversarial-attacks-bias-analysis)
    - [Detection & Policy](#detection-policy)
    - [Review Consistency and Bias Assessment](#review-consistency-and-bias-assessment)
- [**7. Rebuttal**](#7-rebuttal)
    - [Reviewer Comment Analysis](#reviewer-comment-analysis)
    - [Automated Rebuttal Generation](#automated-rebuttal-generation)
    - [Rebuttal Effectiveness Assessment](#rebuttal-effectiveness-assessment)
- [**8. Dissemination (Paper2X)**](#8-dissemination-paper2x)
    - [Slides & Presentations](#slides--presentations)
    - [Posters](#posters)
    - [Video & Web](#video--web)
    - [Fidelity and Adoption Assessment](#fidelity-and-adoption-assessment)
- [**9. End-to-End Systems**](#9-end-to-end-systems)
    - [Fully Automated Research Systems](#fully-automated-research-systems)
    - [Domain-Specific Systems](#domain-specific-systems)
    - [Evolutionary & Self-Improving Systems](#evolutionary-self-improving-systems)
    - [Research Platforms & Infrastructure](#research-platforms-infrastructure)
- [**10. Societal & Critical Perspectives**](#10-societal-critical-perspectives)
- [**11. Surveys & Curated Lists**](#11-surveys-curated-lists)
- [**12. Tools & GitHub Repos**](#12-tools-github-repos)




| <img width="100%" src="docs/assets/phase1.png"> |
|:-:|


<!--
# Background

| | |
|:-:|:-|
| <img width="260px" src="docs/assets/teaser.png"> | AI-assisted research is crossing a threshold. Fully automated systems can now generate research papers for as little as **$15**, while long-horizon agents execute experiments, draft manuscripts, and simulate critique with minimal human input. Yet this productivity frontier exposes a deeper integrity problem: under scientific pressure, even frontier LLMs still **fabricate results**, miss hidden errors, and fail to judge novelty reliably. |
| | |


## What Is AI Auto-Research?

"AI auto-research" refers to the use of AI systems to automate, assist, or accelerate stages of the **complete academic research lifecycle** -- from hypothesis formation to public dissemination. We organize the lifecycle into **eight interconnected stages** across **four phases**:

| Phase | Stages | Function |
|:-|:-|:-|
| **Phase 1: Creation** | Idea Generation · Literature Review · Coding & Experiments · Tables & Figures | Materially producing a research contribution |
| **Phase 2: Writing** | Paper Writing | Organizing outputs into a formal manuscript |
| **Phase 3: Validation** | Peer Review · Rebuttal & Revision | External scrutiny and iterative refinement |
| **Phase 4: Dissemination** | Paper2X (posters, slides, videos, agents) | Communicating findings to broader audiences |


## What Is the Capability-Integrity Challenge?

The central challenge is not whether AI can produce the *forms* of research, but whether it can preserve the *substance* -- evidence, judgment, provenance, and accountability:

- **Artifact generation outpaces verification.** Generated ideas can appear novel yet weaken after implementation; generated code may run but implement the wrong algorithm; fluent prose can conceal unsupported claims.
- **Capability boundaries emerge on open-ended tasks.** Performance drops sharply for genuinely novel ideas, long-horizon experiments, and scientific judgment.
- **Human-governed collaboration is most credible.** AI should reduce mechanical friction while researchers retain responsibility for interpretation, experimental design, and accountability.


## Five Central Findings

| # | Finding |
|:-:|:-|
| 1 | **Structured tasks benefit most.** AI excels at grounded, externally checkable tasks; capability drops for novel, underspecified, or long-horizon work. |
| 2 | **Artifact generation outpaces verification.** AI can produce plausible outputs faster than it can prove those outputs are correct, faithful, or meaningful. |
| 3 | **Human-governed collaboration is most reliable.** The strongest deployment pattern across all stages is not full autonomy but human-AI collaboration. |
| 4 | **Effective systems converge on layered architectures.** Exploration + execution + verification; orchestration and feedback design matter as much as model scale. |
| 5 | **AI use is a governance problem, not a detection problem.** The key questions are disclosure, attribution, and whether scientific integrity is preserved. |

| <img width="100%" src="docs/assets/teaser_paper.png"> |
|:-:|
| **AI auto-research across the complete lifecycle.** Four phases, eight stages. |



# Exhibition: AI-Generated Research Artifacts

> AI-generated outputs produced from this survey paper using state-of-the-art Paper2X tools. Click any thumbnail to visit the project page gallery.


## AI-Generated Slide Decks

Four automatically-generated presentation decks, each using a different AI tool.

| | |
|:-:|:-:|
| [![GPT-5.5 Slides](https://worldbench.github.io/assets/auto-research/slides/slides-teaser-GPT5.5.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) | [![NotebookLM Slides](https://worldbench.github.io/assets/auto-research/slides/slides-teaser-NotebookLM.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) |
| **GPT-5.5** (28 slides) &nbsp; [Download](https://worldbench.github.io/assets/auto-research/slides/slides-GPT5.5.pptx) | **NotebookLM** (11 slides) &nbsp; [Download](https://worldbench.github.io/assets/auto-research/slides/slides-NotebookLM.pptx) |
| [![Claude Opus 4.7 Slides](https://worldbench.github.io/assets/auto-research/slides/slides-teaser-Opus4.7.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) | [![Manus 1.6 Slides](https://worldbench.github.io/assets/auto-research/slides/slides-teaser-Manus-1.6.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) |
| **Claude Opus 4.7** (27 slides) &nbsp; [Download](https://worldbench.github.io/assets/auto-research/slides/slides-Opus4.7.pptx) | **Manus 1.6** (12 slides) &nbsp; [Download](https://worldbench.github.io/assets/auto-research/slides/slides-Manus-1.6.pptx) |


## AI-Generated Research Posters

Nine AI-generated posters -- six portrait and three landscape -- produced from the survey paper.

**Portrait Format**

| | | |
|:-:|:-:|:-:|
| [![01](https://worldbench.github.io/assets/auto-research/posters/Gemini-Pro.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) | [![02](https://worldbench.github.io/assets/auto-research/posters/Qwen-Image-2.0.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) | [![03](https://worldbench.github.io/assets/auto-research/posters/Claude-Opus4.7.jpg)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) |
| **01 Gemini Pro** | **02 Qwen-Image-2.0** | **03 Claude Opus 4.7** |
| [![04](https://worldbench.github.io/assets/auto-research/posters/SenseNova-U1-8B-MoT.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) | [![05](https://worldbench.github.io/assets/auto-research/posters/GPT-5.5.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) | [![06](https://worldbench.github.io/assets/auto-research/posters/Seedream-4.0.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) |
| [ReMynd](https://remyndai.com) | Local photographic memory for your Mac and your AI agents. | - |
| **04 SenseNova-U1** | **05 GPT-5.5** | **06 Seedream 4.0** |

**Landscape Format**

| | |
|:-:|:-:|
| [![07](https://worldbench.github.io/assets/auto-research/posters/Gemini-Pro-Landscape.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) | [![08](https://worldbench.github.io/assets/auto-research/posters/Qwen-Image-2.0-Landscape.png)](https://worldbench.github.io/awesome-ai-auto-research#exhibition) |
| **07 Gemini Pro** | **08 Qwen-Image-2.0** |

| [![09]( https://worldbench.github.io/assets/auto-research/posters/Claude-Opus4.7-Landscape.jpg)]( https://worldbench.github.io/awesome-ai-auto-research#exhibition) |
|:-:|
| **09 Claude Opus 4.7** |
-->
# 1. Idea Generation

### LLM Internal Knowledge-Based Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `PRIME` | [![arXiv](https://img.shields.io/badge/arXiv-2611.03055-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.03055)<br>PRIME: Predictive Routing of Interventions by Modeling Effects for Scientific Ideation | arXiv '26 | - | - |
| `BVSR` | [![arXiv](https://img.shields.io/badge/arXiv-2611.12184-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.12184)<br>Blind Variation, Selective Retention: Improving Creative Idea Generation in AI Scientists | arXiv '26 | [Project](https://zou-group.github.io/BVSR/) | [![GitHub](https://img.shields.io/github/stars/zou-group/BVSR)](https://github.com/zou-group/BVSR) |
||
| `Chain of Ideas` | [![arXiv](https://img.shields.io/badge/arXiv-2410.13185-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2410.13185)<br>Chain of Ideas: Revolutionizing Research Via Novel Idea Development with LLM Agents | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/DAMO-NLP-SG/CoI-Agent)](https://github.com/DAMO-NLP-SG/CoI-Agent) |
| `ResearchAgent` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.naacl-long.342/)<br>ResearchAgent: Iterative Research Idea Generation over Scientific Literature with Large Language Models | NAACL '25 | - | [![GitHub](https://img.shields.io/github/stars/JinheonBaek/ResearchAgent)](https://github.com/JinheonBaek/ResearchAgent) |
| `SciMON` | [![arXiv](https://img.shields.io/badge/arXiv-2305.14259-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2305.14259)<br>SciMON: Scientific Inspiration Machines Optimized for Novelty | ACL '24 | - | [![GitHub](https://img.shields.io/github/stars/EagleW/CLBD)](https://github.com/EagleW/CLBD) |
| `Idea Gen Agent` | [![arXiv](https://img.shields.io/badge/arXiv-2409.04109-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2409.04109)<br>Can LLMs Generate Novel Research Ideas? A Large Scale Human Study with 100+ NLP Researchers | arXiv '24 | - | - |
| `IRIS` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.acl-demo.57/)<br>IRIS: Interactive Research Ideation System for Accelerating Scientific Discovery | ACL '25 | - | [![GitHub](https://img.shields.io/github/stars/Anikethh/IRIS-Interactive-Research-Ideation-System)](https://github.com/Anikethh/IRIS-Interactive-Research-Ideation-System) |
| `Spark` | [![arXiv](https://img.shields.io/badge/arXiv-2504.20090-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.20090)<br>Spark: A System for Scientifically Creative Idea Generation | ICCC '25 | - | - |
| `Diverse Hypo. Search` | [![arXiv](https://img.shields.io/badge/arXiv-2606.10587-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.10587)<br>Towards Diverse Scientific Hypothesis Search with Large Language Models | arXiv '26 | - | - |
| `Tree-of-Ideas` | [![arXiv](https://img.shields.io/badge/arXiv-2608.10740-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.10740)<br>Tree-of-Ideas: Automated Research Ideation via Cross-Trajectory Reasoning over Scholarly Evolution | arXiv '26 | - | - |
| `IDEAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2607.22375-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.22375)<br>IDEAgent: Agentic Quality-Diversity Search for Research Idea Generation | arXiv '26 | - | - |
||

### External Signal-Driven Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `ActLim-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.23038-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.23038)<br>Where Research Ideation Begins: Forward-Citation Supervision for Actionable Limitation Generation | arXiv '26 | - | - |
| `IdeaAnchor` | [![arXiv](https://img.shields.io/badge/arXiv-2610.08781-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.08781)<br>IdeaAnchor: Teaching LLMs to Turn Literature into Research Ideas | arXiv '26 | [Project](https://ziyu.ch/research/ideaanchor) | - |
| `SGHA` | [![arXiv](https://img.shields.io/badge/arXiv-2608.17501-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.17501)<br>SGHA: Evidence-Grounded Research Problem Discovery with Local Language Models | arXiv '26 | - | - |
| `MAIL` | [![arXiv](https://img.shields.io/badge/arXiv-2608.28315-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.28315)<br>MAIL: Memory-driven, Adaptive, Incremental, and Literature-grounded Framework for Hypothesis Generation in Chemistry | arXiv '26 | - | - |
| `Retrieved Literature and Ideation` | [![arXiv](https://img.shields.io/badge/arXiv-2610.39060-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.39060)<br>Tracing the Influence of Retrieved Literature on Scientific Ideation in LLMs | arXiv '26 | - | - |
||
| `MOOSE-Chem` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openreview.net/forum?id=X9OfMNNepI)<br>MOOSE-Chem: Large Language Models for Rediscovering Unseen Chemistry Scientific Hypotheses | ICLR '25 | - | - |
| `Nova` | [![arXiv](https://img.shields.io/badge/arXiv-2410.14255-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2410.14255)<br>Nova: An Iterative Planning and Search Approach to Enhance Novelty and Diversity of LLM Generated Ideas | arXiv '24 | - | - |
| `SciAgents` | [![arXiv](https://img.shields.io/badge/arXiv-2409.05556-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2409.05556)<br>SciAgents: Automating Scientific Discovery through Multi-Agent Intelligent Graph Reasoning | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/lamm-mit/SciAgentsDiscovery)](https://github.com/lamm-mit/SciAgentsDiscovery) |
| `SciPIP` | [![arXiv](https://img.shields.io/badge/arXiv-2410.23166-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2410.23166)<br>SciPIP: An LLM-based Scientific Paper Idea Proposer | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/cheerss/SciPIP)](https://github.com/cheerss/SciPIP) |
| `IdeaSynth` | [![arXiv](https://img.shields.io/badge/arXiv-2410.04025-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2410.04025)<br>IdeaSynth: Iterative Research Idea Development Through Evolving and Composing Idea Facets with Literature-Grounded Feedback | CHI '25 | - | - |
| `MOOSE-Chem2` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://nips.cc/virtual/2025/poster/118171)<br>MOOSE-Chem2: Exploring LLM Limits in Fine-Grained Scientific Hypothesis Discovery via Hierarchical Search | NeurIPS '25 | - | - |
| `Alien Space of Science` | [![arXiv](https://img.shields.io/badge/arXiv-2603.01092-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.01092)<br>The Alien Space of Science: Sampling Coherent but Cognitively Unavailable Research Directions | NeurIPS '26 | - | [![GitHub](https://img.shields.io/github/stars/alejandrohdez00/alien-space-of-science)](https://github.com/alejandrohdez00/alien-space-of-science) |
| `HALO` | [![arXiv](https://img.shields.io/badge/arXiv-2607.18564-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.18564)<br>HALO: Interactive Co-abductive Reasoning in Scientific Hypothesis Generation | arXiv '26 | - | - |
| `TCA-SIR` | [![arXiv](https://img.shields.io/badge/arXiv-2607.28498-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.28498)<br>TCA-SIR: Learning Target-Conditioned Abstractions for Scientific Inspiration Retrieval | arXiv '26 | - | - |
| `ECLAIR` | [![arXiv](https://img.shields.io/badge/arXiv-2608.02323-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.02323)<br>ECLAIR: A Causally-Grounded AI Framework for Scientific Discovery in Empirical Software Engineering | arXiv '26 | - | - |
| `Principia` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32195-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32195)<br>Principia: Test-Time Hypotheses to Principle Construction for Scientific Discovery | arXiv '26 | - | [Repository (code forthcoming)](https://github.com/DongkiKim95/Principia) |
||

### Multi-Agent Collaborative Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `HypoForge` | [![arXiv](https://img.shields.io/badge/arXiv-2608.25770-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.25770)<br>HypoForge: A Self-Improving Multi-Agent Framework for Automated Hypothesis Generation and Testing via Scientific Skill Learning | arXiv '26 | - | - |
||
| `Combi. Creativity` | [![arXiv](https://img.shields.io/badge/arXiv-2412.14141-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2412.14141)<br>Combi. Creativity | arXiv '24 | - | - |
| `Deep Ideation` | [![arXiv](https://img.shields.io/badge/arXiv-2511.02238-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.02238)<br>Deep Ideation: Designing LLM Agents to Generate Novel Research Ideas on Scientific Concept Network | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/kyZhao-1/Deep-Ideation)](https://github.com/kyZhao-1/Deep-Ideation) |
| `VirSci` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.acl-long.1368/)<br>Many Heads Are Better Than One: Improved Scientific Idea Generation by A LLM-Based Multi-Agent System | ACL '25 | - | [![GitHub](https://img.shields.io/github/stars/open-sciencelab/Virtual-Scientists)](https://github.com/open-sciencelab/Virtual-Scientists) |
| `Multi-Agent Dial.` | [![arXiv](https://img.shields.io/badge/arXiv-2507.08350-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2507.08350)<br>Multi-Agent Dial. | SIGDIAL '25 | - | - |
| `Artificial Hivemind` | [![arXiv](https://img.shields.io/badge/arXiv-2510.22954-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.22954)<br>Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and Beyond) | NeurIPS '25 | - | - |
| `Auditable AI Sci.` | [![arXiv](https://img.shields.io/badge/arXiv-2607.09195-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.09195)<br>Toward Auditable AI Scientists: A Hypothesis Evolution Protocol for LLM Agents | arXiv '26 | - | - |
| `Diverse Personalized Ideation` | [![arXiv](https://img.shields.io/badge/arXiv-2607.28087-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.28087)<br>Diversifying Personalized Research Ideation against AI-Induced Homogenization | arXiv '26 | - | - |
||

### Novelty and Feasibility Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `MechHypoBench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.05197-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.05197)<br>From Scientific Observations to Mechanisms: Benchmarking Hypothesis Generation by AI Scientists | arXiv '26 | - | - |
| `RATIO` | [![arXiv](https://img.shields.io/badge/arXiv-2608.27394-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.27394)<br>RATIO: A Benchmark for Retrieval Across Typed Ideation Operations in Scientific Literature | arXiv '26 | - | - |
| `Lit2Test` | [![arXiv](https://img.shields.io/badge/arXiv-2608.22948-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.22948)<br>What Proves You Wrong: Benchmarking Language Models on Falsifiable Research Ideation | arXiv '26 | - | - |
| `Energy Scoring` | [![arXiv](https://img.shields.io/badge/arXiv-2608.17270-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.17270)<br>Do LLMs Know a Good Hypothesis When They See One? Logit-Based Energy Scoring Outperforms Prompted LLM-as-Judge for Scientific Hypothesis Ranking | arXiv '26 | - | - |
| `Think-Probe-Respond` | [![arXiv](https://img.shields.io/badge/arXiv-2608.25660-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.25660)<br>Think-Probe-Respond: Improving Large Language Models as Judges of Research Idea Novelty | EMNLP '26 | - | - |
| `AlphaIdeaBench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.33644-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.33644)<br>AlphaIdeaBench: Benchmarking Automated Research Idea Generation under Feasibility Constraints with Peer Review Alignment | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/SHUNCHAOZHOU/AlphaIdeaBench)](https://github.com/SHUNCHAOZHOU/AlphaIdeaBench) |
| `ClaimNov` | [![arXiv](https://img.shields.io/badge/arXiv-2610.36511-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.36511)<br>Do AI Scientists Know What's New? | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/emmatliu/claimnov)](https://github.com/emmatliu/claimnov) |
| `rTaste` | [![arXiv](https://img.shields.io/badge/arXiv-2610.40488-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.40488)<br>rTaste: Do Research Agents Have Taste? Evaluating Early Stage Research Judgment | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/ArtKanke/rTaste)](https://github.com/ArtKanke/rTaste) |
||
| `IdeaBench` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://doi.org/10.1145/3711896.3737419)<br>IdeaBench: Benchmarking Large Language Models for Research Idea Generation | KDD '25 | - | - |
| `LiveIdeaBench` | [![Article](https://img.shields.io/badge/Article-Nature_Communications-E30613?style=flat-square)](https://www.nature.com/articles/s41467-026-70245-1)<br>Evaluating LLMs' divergent thinking capabilities for scientific idea generation with minimal context | Nature Communications '26 | [Website & Leaderboard](https://liveideabench.com)<br>Data: [v1](https://huggingface.co/datasets/6cf/liveideabench) · [DLC-250127](https://huggingface.co/datasets/6cf/liveideabench-DLC-250127) · [v2](https://huggingface.co/datasets/6cf/liveideabench-v2)<br>Models: [IdeaWhiz](https://huggingface.co/6cf/QwQ-32B-Preview-IdeaWhiz-v1) · [GGUF](https://huggingface.co/6cf/QwQ-32B-Preview-IdeaWhiz-v1-GGUF) | [![GitHub](https://img.shields.io/github/stars/x66ccff/liveideabench)](https://github.com/x66ccff/liveideabench) |
| `AI Idea Bench 2025` | [![arXiv](https://img.shields.io/badge/arXiv-2504.14191-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.14191)<br>AI Idea Bench 2025: AI Research Idea Generation Benchmark | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/yansheng-qiu/AI_Idea_Bench_2025)](https://github.com/yansheng-qiu/AI_Idea_Bench_2025) |
| `HeurekaBench` | [![arXiv](https://img.shields.io/badge/arXiv-2601.01678-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.01678)<br>HeurekaBench: A Benchmarking Framework for AI Co-scientist | ICLR '26 | [Project](https://brbiclab.epfl.ch/projects/heurekabench-ai-co-scientist/) / [Dataset](https://huggingface.co/datasets/sibasmarakp/sc-HeurekaBench) | [![GitHub](https://img.shields.io/github/stars/mlbio-epfl/HeurekaBench)](https://github.com/mlbio-epfl/HeurekaBench) |
| `ResearchBench` | [![arXiv](https://img.shields.io/badge/arXiv-2503.21248-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.21248)<br>ResearchBench: Benchmarking LLMs in Scientific Discovery via Inspiration-Based Task Decomposition | ACL '26 | - | - |
| `HindSight` | [![arXiv](https://img.shields.io/badge/arXiv-2603.15164-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.15164)<br>HindSight: Evaluating LLM-Generated Research Ideas via Future Impact | arXiv '26 | - | - |
| `Rubric Rewards` | [![arXiv](https://img.shields.io/badge/arXiv-2512.23707-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.23707)<br>Training AI Co-Scientists Using Rubric Rewards | arXiv '25 | - | - |
| `DeepInnovator` | [![arXiv](https://img.shields.io/badge/arXiv-2602.18920-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.18920)<br>DeepInnovator: Triggering the Innovative Capabilities of LLMs | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/HKUDS/DeepInnovator)](https://github.com/HKUDS/DeepInnovator) |
| `FlowPIE` | [![arXiv](https://img.shields.io/badge/arXiv-2603.29557-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.29557)<br>FlowPIE: Test-Time Scientific Idea Evolution with Flow-Guided Literature Exploration | arXiv '26 | [Project](https://flowpie.wangqiyao.me/) | [![GitHub](https://img.shields.io/github/stars/AIforIP/FlowPIE)](https://github.com/AIforIP/FlowPIE) |
| `SoundnessBench` | [![arXiv](https://img.shields.io/badge/arXiv-2605.30329-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.30329)<br>SoundnessBench: Can Your AI Scientist Really Tell Good Research Ideas from Bad Ones? | arXiv '26 | [Project](https://hosytuyen.github.io/projects/SoundnessBench/) | [![GitHub](https://img.shields.io/github/stars/hosytuyen/SoundnessBench)](https://github.com/hosytuyen/SoundnessBench) |
| `LLM-Judge Novelty` | [![arXiv](https://img.shields.io/badge/arXiv-2606.12071-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.12071)<br>On the Limits of LLM-as-Judge for Scientific Novelty Assessment | arXiv '26 | - | - |
| `LigBench` | [![arXiv](https://img.shields.io/badge/arXiv-2608.13136-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.13136)<br>LigBench: A Unified and Human-Aligned Benchmark for LLM-based Research Idea Generation | arXiv '26 | - | - |
| `Reconstruction` | [![arXiv](https://img.shields.io/badge/arXiv-2608.16645-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.16645)<br>Reconstruction: A Blind Benchmark for Recovering Research Ideas from Pre-Publication Bibliographies | arXiv '26 | - | - |
| `AgentIdeaBench` | [![arXiv](https://img.shields.io/badge/arXiv-2609.07611-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.07611)<br>AgentIdeaBench: Benchmarking Scientific Ideation in the Agent Era | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/HKUST-KnowComp/AgentIdeaBench)](https://github.com/HKUST-KnowComp/AgentIdeaBench) |
| `IdeaAMBIG` | [![arXiv](https://img.shields.io/badge/arXiv-2609.10539-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.10539)<br>IdeaAMBIG: Benchmarking Implementation-Critical Gaps in Research-Idea Specifications | arXiv '26 | - | - |
| `NovGauge` | [![arXiv](https://img.shields.io/badge/arXiv-2609.11234-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.11234)<br>NovGauge: A Fine-Grained Benchmark for Diagnosing LLMs' Capability in Paper Novelty Assessment | arXiv '26 | - | - |
| `Human-AI Ideation Study` | [![arXiv](https://img.shields.io/badge/arXiv-2610.30568-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.30568)<br>Beyond Better Ideas: How Human-AI Collaboration Shapes Scientific Ideas and Human Perceptions | arXiv '26 | - | - |
| `Tampered ML` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32114-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32114)<br>Tampered ML: Evaluating LLM Judgment of Machine Learning Research | arXiv '26 | - | [Benchmark repository (public split pending)](https://github.com/tamperedml/tamperedml) |
||



# 2. Literature Review & Paper Search

### Literature Retrieval

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `ITER` | [![arXiv](https://img.shields.io/badge/arXiv-2608.27912-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.27912)<br>ITER: Interaction-Aware Retrieval for Agentic Search | WSDM Findings '27 | [![Website](https://img.shields.io/badge/Website-Page-blue?style=flat-square)](https://ielab.io/skim-search-agent/iter/) | [![GitHub](https://img.shields.io/github/stars/ielab/ITER)](https://github.com/ielab/ITER) |
| `Multi-Aspect Retrieval` | [![arXiv](https://img.shields.io/badge/arXiv-2608.15624-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.15624)<br>Can Retrievers Find the Same Paper from Different Aspects? A Multi-Aspect Full-Paper Scientific Retrieval Benchmark | arXiv '26 | - | - |
||
| `CiteME` | [![arXiv](https://img.shields.io/badge/arXiv-2407.12861-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2407.12861)<br>CiteME: Can Language Models Accurately Cite Scientific Claims? | arXiv '24 | - | - |
| `LitLLM` | [![arXiv](https://img.shields.io/badge/arXiv-2402.01788-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2402.01788)<br>LitLLM: A Toolkit for Literature Review with Large Language Models | arXiv '24 | - | - |
| `LitSearch` | [![arXiv](https://img.shields.io/badge/arXiv-2407.18940-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2407.18940)<br>LitSearch: A Retrieval Benchmark for Scientific Literature Search | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/princeton-nlp/LitSearch)](https://github.com/princeton-nlp/LitSearch) |
| `PaperQA2` | [![arXiv](https://img.shields.io/badge/arXiv-2409.13740-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2409.13740)<br>Language Agents Achieve Superhuman Synthesis of Scientific Knowledge | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/Future-House/paper-qa)](https://github.com/Future-House/paper-qa) |
| `OpenResearcher` | [![arXiv](https://img.shields.io/badge/arXiv-2408.06941-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2408.06941)<br>OpenResearcher: Unleashing AI for Accelerated Scientific Research | EMNLP '24 | - | - |
| `PaSa` | [![arXiv](https://img.shields.io/badge/arXiv-2501.10120-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2501.10120)<br>PaSa: An LLM Agent for Comprehensive Academic Paper Search | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/bytedance/pasa)](https://github.com/bytedance/pasa) |
| `Self-Evolving Retrieval` | [![arXiv](https://img.shields.io/badge/arXiv-2605.14306-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.14306)<br>Towards Self-Evolving Agentic Literature Retrieval | arXiv '26 | - | - |
| `MasterSet` | [![arXiv](https://img.shields.io/badge/arXiv-2604.17680-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.17680)<br>MasterSet: A Large-Scale Benchmark for Must-Cite Citation Recommendation in the AI/ML Literature | SDM '26 | - | [![GitHub](https://img.shields.io/github/stars/NIU-Graph-Intelligence/MasterSet)](https://github.com/NIU-Graph-Intelligence/MasterSet) |
| `Search, Inspect, Fetch` | [![arXiv](https://img.shields.io/badge/arXiv-2608.02751-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.02751)<br>Search, Inspect, Fetch: Exploiting Structure-Aware Boolean Retrieval for Deep-Search Agents | EACL '27 | [![Website](https://img.shields.io/badge/Website-Page-blue?style=flat-square)](https://ielab.io/skim-search-agent/sieve/) | [![GitHub](https://img.shields.io/github/stars/ielab/skim-search-agent)](https://github.com/ielab/skim-search-agent) |
| `Rubric Reranker` | [![arXiv](https://img.shields.io/badge/arXiv-2608.03527-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.03527)<br>Training Documents Reranker with Search Rubrics for Deep Research Agent | arXiv '26 | - | - |
| `Personalized DR Refinement` | [![arXiv](https://img.shields.io/badge/arXiv-2608.05876-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.05876)<br>Personalized Deep Research Query Refinement with Graph-Scaffolded Evidence Grounding | arXiv '26 | - | - |
||

### Survey & Related Work Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `ReviewPilot` | [![arXiv](https://img.shields.io/badge/arXiv-2610.21042-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.21042)<br>ReviewPilot: A Multi-Agent System for Screening and Data Extraction in Systematic Reviews | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/ZhaoqianXue/ReviewPilot)](https://github.com/ZhaoqianXue/ReviewPilot) |
| `DAS` | [![arXiv](https://img.shields.io/badge/arXiv-2608.18034-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.18034)<br>Deep Academic Survey: Stateful Agentic Closed-Loop Paradigm for Academic Survey Automation | arXiv '26 | [Project](https://zhikaixu24.github.io/projects/DAS/) | [![GitHub](https://img.shields.io/github/stars/ZhikaiXu24/DAS)](https://github.com/ZhikaiXu24/DAS) |
| `Tree-of-Concerns` | [![arXiv](https://img.shields.io/badge/arXiv-2608.20777-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.20777)<br>Tree-of-Concerns: Hierarchical Multi-Agent Debate for Unstated-Limitation Extraction in Scientific Critique | EMNLP '26 | - | - |
||
| `ChatPaper` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/kaixindelele/ChatPaper)<br>ChatPaper: Use LLM to summarize papers | GitHub '23 | - | [![GitHub](https://img.shields.io/github/stars/kaixindelele/ChatPaper)](https://github.com/kaixindelele/ChatPaper) |
| `PaperQA` | [![arXiv](https://img.shields.io/badge/arXiv-2312.07559-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2312.07559)<br>PaperQA: Retrieval-Augmented Generative Agent for Scientific Research | arXiv '23 | - | [![GitHub](https://img.shields.io/github/stars/Future-House/paper-qa)](https://github.com/Future-House/paper-qa) |
| `AutoSurvey` | [![arXiv](https://img.shields.io/badge/arXiv-2406.10252-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2406.10252)<br>AutoSurvey: Large Language Models Can Automatically Write Surveys | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/AutoSurveys/AutoSurvey)](https://github.com/AutoSurveys/AutoSurvey) |
| `GPT Researcher` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/assafelovic/gpt-researcher)<br>GPT Researcher: Autonomous Agent for Comprehensive Online Research | GitHub '24 | - | [![GitHub](https://img.shields.io/github/stars/assafelovic/gpt-researcher)](https://github.com/assafelovic/gpt-researcher) |
| `LLMs for Lit. Review` | [![arXiv](https://img.shields.io/badge/arXiv-2412.13612-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2412.13612)<br>LLMs for Lit. Review | arXiv '24 | - | - |
| `STORM` | [![arXiv](https://img.shields.io/badge/arXiv-2402.14207-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2402.14207)<br>Assisting in Writing Wikipedia-like Articles From Scratch with Large Language Models | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/stanford-oval/storm)](https://github.com/stanford-oval/storm) |
| `Agentic AutoSurvey` | [![arXiv](https://img.shields.io/badge/arXiv-2509.18661-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.18661)<br>Agentic AutoSurvey: Let LLMs Survey LLMs | arXiv '25 | - | - |
| `Citegeist` | [![arXiv](https://img.shields.io/badge/arXiv-2503.23229-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.23229)<br>Citegeist: Automated Generation of Related Work Analysis on the arXiv Corpus | arXiv '25 | - | - |
| `IterSurvey` | [![arXiv](https://img.shields.io/badge/arXiv-2510.21900-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.21900)<br>IterSurvey: Deep Literature Survey Automation with an Iterative Workflow | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/HancCui/IterSurvey_Autosurveyv2)](https://github.com/HancCui/IterSurvey_Autosurveyv2) |
| `LiRA` | [![arXiv](https://img.shields.io/badge/arXiv-2510.05138-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.05138)<br>LiRA: A Multi-Agent Framework for Reliable and Readable Literature Review Generation | arXiv '25 | - | - |
| `SurveyForge` | [![arXiv](https://img.shields.io/badge/arXiv-2503.04629-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.04629)<br>SurveyForge: On the Outline Heuristics, Memory-Driven Generation, and Multi-dimensional Evaluation for Automated Survey Writing | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/Alpha-Innovator/SurveyForge)](https://github.com/Alpha-Innovator/SurveyForge) |
| `SurveyG` | [![arXiv](https://img.shields.io/badge/arXiv-2510.07733-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.07733)<br>SurveyG: A Multi-Agent LLM Framework with Hierarchical Citation Graph for Automated Survey Generation | arXiv '25 | - | - |
| `SurveyX` | [![arXiv](https://img.shields.io/badge/arXiv-2502.14776-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.14776)<br>SurveyX: Academic Survey Automation via Large Language Models | arXiv '25 | - | - |
| `InteractiveSurvey` | [![arXiv](https://img.shields.io/badge/arXiv-2504.08762-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.08762)<br>InteractiveSurvey: An LLM-based Personalized and Interactive Survey Paper Generation System | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/TechnicolorGUO/InteractiveSurvey)](https://github.com/TechnicolorGUO/InteractiveSurvey) |
| `CiteLLM` | [![arXiv](https://img.shields.io/badge/arXiv-2602.23075-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.23075)<br>CiteLLM: An Agentic Platform for Trustworthy Scientific Reference Discovery | arXiv '26 | - | - |
| `DeepSurvey` | [![arXiv](https://img.shields.io/badge/arXiv-2605.29522-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.29522)<br>DeepSurvey: Enhancing Analytical Depth and Citation Reliability in Automated Survey Generation | arXiv '26 | - | - |
| `STRUCTSURVEY` | [![arXiv](https://img.shields.io/badge/arXiv-2607.01243-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.01243)<br>STRUCTSURVEY: Structured Agentic Retrieval for Automated Survey Paper Generation | arXiv '26 | - | - |
||

### Deep Research Agents

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `MIRA` | [![arXiv](https://img.shields.io/badge/arXiv-2610.25926-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.25926)<br>MIRA: A Multimodal Illustrated Deep Research Agent for Controllable Reports | arXiv '26 | [Project](https://mira-mmdeepresearch.github.io/) | - |
| `OpenSaC` | [![arXiv](https://img.shields.io/badge/arXiv-2610.25779-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.25779)<br>OpenSaC: A Python Library for Search as Code in Deep Research Agents | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/liuqi6777/OpenSaC)](https://github.com/liuqi6777/OpenSaC) |
| `HybridResearcher` | [![arXiv](https://img.shields.io/badge/arXiv-2610.24899-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.24899)<br>HybridResearcher: Bridging the Structured-Unstructured Boundary for Deep Research Agents | arXiv '26 | - | - |
| `JevGPT` | [![arXiv](https://img.shields.io/badge/arXiv-2610.18272-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.18272)<br>JevGPT: Thinking Fast and Slow in Autonomous Research | arXiv '26 | [Project](https://sunyasheng.github.io/projects/JevGPT.html) | [![GitHub](https://img.shields.io/github/stars/sunyasheng/JevGPT)](https://github.com/sunyasheng/JevGPT) |
| `Crase` | [![arXiv](https://img.shields.io/badge/arXiv-2608.24809-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.24809)<br>Structurally-bounded Agentic Graph Exploration for Evidence-Grounded Scholarly DeepSearch | arXiv '26 | - | - |
| `DeepWeaver` | [![arXiv](https://img.shields.io/badge/arXiv-2608.18988-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.18988)<br>DeepWeaver: Bridging the Evidence Synthesis Gap in Open-Ended Question Answering | arXiv '26 | - | - |
| `AgentR` | [![arXiv](https://img.shields.io/badge/arXiv-2608.15264-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.15264)<br>AgentR A Stateful and Recovery-Aware Software Architecture for LLM-based Auditable Workflows | arXiv '26 | - | - |
||
| `ASReview` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s42256-020-00287-7)<br>An Open Source Machine Learning Framework for Efficient and Transparent Systematic Reviews | Nature MI '21 | - | [![GitHub](https://img.shields.io/github/stars/asreview/asreview)](https://github.com/asreview/asreview) |
| `CHIME` | [![arXiv](https://img.shields.io/badge/arXiv-2407.16148-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2407.16148)<br>CHIME: LLM-Assisted Hierarchical Organization of Scientific Studies for Literature Review Support | arXiv '24 | - | - |
| `DeepResearch-Agent` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/SkyworkAI/DeepResearchAgent)<br>DeepResearchAgent: A Hierarchical Multi-Agent System for Deep Research | GitHub '25 | - | [![GitHub](https://img.shields.io/github/stars/SkyworkAI/DeepResearchAgent)](https://github.com/SkyworkAI/DeepResearchAgent) |
| `DeerFlow` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/bytedance/deer-flow)<br>DeerFlow: A Deep Research Framework Orchestrating Sub-Agents, Memory, and Sandboxes | GitHub '25 | - | [![GitHub](https://img.shields.io/github/stars/bytedance/deer-flow)](https://github.com/bytedance/deer-flow) |
| `OpenScholar` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://doi.org/10.1038/s41586-025-10072-4)<br>OpenScholar: Synthesizing Scientific Literature with Retrieval-Augmented LMs | Nature '26 | - | - |
| `AutoAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2502.05957-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.05957)<br>AutoAgent | arXiv '25 | - | - |
| `Tongyi DeepResearch` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/Alibaba-NLP/DeepResearch)<br>Tongyi DeepResearch | GitHub '25 | - | [![GitHub](https://img.shields.io/github/stars/Alibaba-NLP/DeepResearch)](https://github.com/Alibaba-NLP/DeepResearch) |
| `MiroThinker` | [![arXiv](https://img.shields.io/badge/arXiv-2511.11793-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.11793)<br>MiroThinker: Pushing the Performance Boundaries of Open-Source Research Agents via Model, Context, and Interactive Scaling | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/MiroMindAI/MiroThinker)](https://github.com/MiroMindAI/MiroThinker) |
| `O-Researcher` | [![arXiv](https://img.shields.io/badge/arXiv-2601.03743-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.03743)<br>O-Researcher: An Open Ended Deep Research Model via Multi-Agent Distillation and Agentic RL | arXiv '26 | - | - |
| `OpenResearcher` | [![arXiv](https://img.shields.io/badge/arXiv-2603.20278-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.20278)<br>OpenResearcher: A Fully Open Pipeline for Long-Horizon Deep Research Trajectory Synthesis | EMNLP '26 | - | [![GitHub](https://img.shields.io/github/stars/TIGER-AI-Lab/OpenResearcher)](https://github.com/TIGER-AI-Lab/OpenResearcher) |
| `AREX` | [![arXiv](https://img.shields.io/badge/arXiv-2607.21461-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.21461)<br>AREX: Towards a Recursively Self-Improving Agent for Deep Research | arXiv '26 | - | - |
| `Predictive Navigation` | [![arXiv](https://img.shields.io/badge/arXiv-2608.00432-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.00432)<br>Deep Research Pretraining via Predictive Navigation | arXiv '26 | - | - |
| `On-Device DR (4B)` | [![arXiv](https://img.shields.io/badge/arXiv-2607.12257-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.12257)<br>On-Device Deep Research at 4B: Exposure Bounds Faithfulness, Retrieval Bounds Coverage | arXiv '26 | - | - |
| `Carnot` | [![arXiv](https://img.shields.io/badge/arXiv-2608.09532-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.09532)<br>Carnot: Interpretable, Interactive, and Optimized Execution of Deep Research Queries | VLDB '26 | - | - |
| `Marginal Value Est.` | [![arXiv](https://img.shields.io/badge/arXiv-2608.08389-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.08389)<br>Not Worth Another Token: Marginal Value Estimation for Efficient Deep Research Agents | arXiv '26 | - | - |
| `Retrieval-Aware Control` | [![arXiv](https://img.shields.io/badge/arXiv-2608.15191-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.15191)<br>When Deep Research Agents Stagnate: Enhancing Reasoning with Retrieval-Aware Agent Control | arXiv '26 | - | - |
| `Analogical Deep Research` | [![arXiv](https://img.shields.io/badge/arXiv-2607.13602-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.13602)<br>Analogical Deep Research: Retrieving and Integrating Historical Analogies for Foresight Analysis | arXiv '26 | - | - |
| `Plato-Bio` | [![arXiv](https://img.shields.io/badge/arXiv-2607.23975-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.23975)<br>Plato-Bio: verification-first biological novelty screening with temporal rediscovery and structural benchmarks | arXiv '26 | - | - |
| `Albilich` | [![arXiv](https://img.shields.io/badge/arXiv-2607.27705-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.27705)<br>Albilich: Steerable Proof-State Orchestration for LLM-Based Mathematical Research with CAS Integration | arXiv '26 | - | - |
||

### Retrieval and Synthesis Quality Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `IBIS` | [![arXiv](https://img.shields.io/badge/arXiv-2608.23045-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.23045)<br>From Inertia to Objectivity: Improving Deep Research Agents with Noise Isolation | EMNLP '26 | - | - |
| `Agent to Blame` | [![arXiv](https://img.shields.io/badge/arXiv-2608.24306-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.24306)<br>Who is the Agent to Blame? Localizing Faithfulness and Citation Mistakes in Agentic Deep Research | EMNLP '26 | - | [![GitHub](https://img.shields.io/github/stars/eranhirs/who-is-the-agent-to-blame)](https://github.com/eranhirs/who-is-the-agent-to-blame) |
||
| `DeepScholar-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2508.20033-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2508.20033)<br>DeepScholar-Bench: A Live Benchmark and Automated Evaluation for Generative Research Synthesis | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/guestrin-lab/deepscholar-bench)](https://github.com/guestrin-lab/deepscholar-bench) |
| `ReportBench` | [![arXiv](https://img.shields.io/badge/arXiv-2508.15804-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2508.15804)<br>ReportBench: Evaluating Deep Research Agents via Academic Survey Tasks | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/ByteDance-BandAI/ReportBench)](https://github.com/ByteDance-BandAI/ReportBench) |
| `Dr. Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2510.02190-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.02190)<br>Dr. Bench: A Multidimensional Evaluation for Deep Research Agents, from Answers to Reports | arXiv '25 | [Dataset](https://huggingface.co/datasets/EVIGBYEN/DrBench) | [![GitHub](https://img.shields.io/github/stars/EVIGBYEN/DrBench)](https://github.com/EVIGBYEN/DrBench) |
| `IDRBench` | [![arXiv](https://img.shields.io/badge/arXiv-2601.06676-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.06676)<br>IDRBench: Interactive Deep Research Benchmark | arXiv '26 | - | - |
| `ScholarGym` | [![arXiv](https://img.shields.io/badge/arXiv-2601.21654-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.21654)<br>ScholarGym: Benchmarking Large Language Model Capabilities in the Information-Gathering Stage of Deep Research | arXiv '26 | - | - |
| `SciNetBench` | [![arXiv](https://img.shields.io/badge/arXiv-2601.03260-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.03260)<br>SciNetBench: A Relation-Aware Benchmark for Scientific Literature Retrieval Agents | arXiv '26 | - | - |
| `Super Research` | [![arXiv](https://img.shields.io/badge/arXiv-2603.00582-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.00582)<br>Super Research: Answering Highly Complex Questions with Large Language Models through Super Deep and Super Wide Research | arXiv '26 | [Website](https://cnsdqd-dyb.github.io/Super-Research-Benchmark/)<br>Data: [Hugging Face](https://huggingface.co/datasets/FreeFrank/Super-Research-Benchmark) | [![GitHub](https://img.shields.io/github/stars/cnsdqd-dyb/Super-Research-Benchmark)](https://github.com/cnsdqd-dyb/Super-Research-Benchmark) |
| `Null-Result Asymmetry` | [DOI](https://doi.org/10.5281/zenodo.18867694)<br>The Asymmetric Burden of Proof: LLMs Show a Null-Result Asymmetry in a Matched-Vignette Benchmark | Zenodo working paper '26 | [Archived Gemini follow-up](https://hermes-labs.ai/research#gemini-replication) | [GitHub](https://github.com/hermes-labs-ai/the-asymmetric-burden-of-proof) |
| `AutoResearchBench` | [![arXiv](https://img.shields.io/badge/arXiv-2604.25256-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.25256)<br>AutoResearchBench: Benchmarking AI Agents on Complex Scientific Literature Discovery | arXiv '26 | [Website](https://cheryou.github.io/autoresearchbench.github.io/)<br>Data: [Hugging Face](https://huggingface.co/datasets/Lk123/AutoResearchBench) | [![GitHub](https://img.shields.io/github/stars/CherYou/AutoResearchBench)](https://github.com/CherYou/AutoResearchBench) |
| `PaperMind` | [![arXiv](https://img.shields.io/badge/arXiv-2604.21304-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.21304)<br>PaperMind: Benchmarking Agentic Reasoning and Critique over Scientific Papers in Multimodal LLMs | arXiv '26 | - | - |
| `DRNOISE` | [![arXiv](https://img.shields.io/badge/arXiv-2607.17291-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.17291)<br>DRNOISE: Benchmarking Deep Research Agents in Misleading Evidence Environments | arXiv '26 | [Dataset](https://github.com/junnie00/drnoise-benchmark/blob/main/benchmark/tasks/index.json)<br>[Evaluation guide](https://github.com/junnie00/drnoise-benchmark/blob/main/REPRODUCE.md) | [![GitHub](https://img.shields.io/github/stars/junnie00/drnoise-benchmark)](https://github.com/junnie00/drnoise-benchmark) |
| `HiEviDR-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2607.25151-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.25151)<br>HiEviDR-Bench: A Benchmark for Hierarchical Evidence Aggregation in Deep Research | arXiv '26 | [Website](https://ai9stars.github.io/HiEviDR-Bench.github.io/)<br>[Dataset](https://huggingface.co/datasets/ai9stars/HiEviDR-Bench) | [![GitHub](https://img.shields.io/github/stars/AI9Stars/HiEviDR-Bench)](https://github.com/AI9Stars/HiEviDR-Bench) |
| `SciExplore` | [![arXiv](https://img.shields.io/badge/arXiv-2607.20926-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.20926)<br>SciExplore: Evaluating Autonomous Agents from Scientific Navigation to Information Integration | arXiv '26 | - | - |
| `WANDR` | [![arXiv](https://img.shields.io/badge/arXiv-2608.14747-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14747)<br>WANDR: A Benchmark for Wide and Deep Research | arXiv '26 | - | - |
| `QA-to-DR Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2608.02163-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.02163)<br>From Simple QA to Deep Research: A Verifiable Benchmark Constructed through Iterative Task Evolution | arXiv '26 | - | - |
| `PRISMA-LLM` | [![arXiv](https://img.shields.io/badge/arXiv-2609.11559-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.11559)<br>PRISMA-LLM: An Empirical Reporting Framework for AI-Assisted Systematic Reviews | arXiv '26 | - | - |
| `INSPIRE` | [![arXiv](https://img.shields.io/badge/arXiv-2609.33233-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.33233)<br>Inspire: Benchmarking Scientific Literature Search for Open Research Problems | arXiv '26 | - | - |
| `CESS` | [![arXiv](https://img.shields.io/badge/arXiv-2609.39026-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.39026)<br>Search Shapes Conclusions: Auditing Evidence Selection Bias in Deep Research Agents | arXiv '26 | - | - |
| `ScholarCatalyst` | [![arXiv](https://img.shields.io/badge/arXiv-2610.02202-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.02202)<br>ScholarCatalyst: A Benchmark for Retrieving Papers That Inspire New Research | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/stanford-iris-lab/ScholarCatalyst)](https://github.com/stanford-iris-lab/ScholarCatalyst) |
| `Deep Research Error Analysis` | [![arXiv](https://img.shields.io/badge/arXiv-2610.29346-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.29346)<br>Benchmarking and Error Analysis of Deep Search and Deep Research LLM Agents | arXiv '26 | - | - |
| `Real PMIDs, Wrong Papers` | [![arXiv](https://img.shields.io/badge/arXiv-2610.29812-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.29812)<br>Real PMIDs, Wrong Papers: Harness Design for Biomedical Claim-Verification Agents | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/saqlain2204/real-pmids-wrong-papers)](https://github.com/saqlain2204/real-pmids-wrong-papers) |
| `OmniDR-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.31158-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.31158)<br>Beyond Watching and Searching: Benchmarking Agents for Video-centered Deep Research Reports | arXiv '26 | [Dataset](https://huggingface.co/datasets/marinero4972/OmniDR-Bench) | [![GitHub](https://img.shields.io/github/stars/marinero4972/OmniDR-Bench)](https://github.com/marinero4972/OmniDR-Bench) |
||



# 3. Coding & Experimentation

### Code Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `SWE-bench` | [![arXiv](https://img.shields.io/badge/arXiv-2310.06770-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2310.06770)<br>SWE-bench: Can Language Models Resolve Real-World GitHub Issues? | ICLR '24 | - | [![GitHub](https://img.shields.io/github/stars/princeton-nlp/SWE-bench)](https://github.com/princeton-nlp/SWE-bench) |
| `SWE-agent` | [![arXiv](https://img.shields.io/badge/arXiv-2405.15793-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2405.15793)<br>SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/princeton-nlp/SWE-agent)](https://github.com/princeton-nlp/SWE-agent) |
| `OpenHands` | [![arXiv](https://img.shields.io/badge/arXiv-2407.16741-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2407.16741)<br>OpenHands: An Open Platform for AI Software Developers as Generalist Agents | ICLR '25 | - | [![GitHub](https://img.shields.io/github/stars/All-Hands-AI/OpenHands)](https://github.com/All-Hands-AI/OpenHands) |
| `SWE-bench Pro` | [![arXiv](https://img.shields.io/badge/arXiv-2509.16941-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.16941)<br>SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks? | arXiv '25 | - | - |
| `SWE-EVO` | [![arXiv](https://img.shields.io/badge/arXiv-2512.18470-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.18470)<br>SWE-EVO: Benchmarking Coding Agents in Long-Horizon Software Evolution Scenarios | arXiv '25 | - | - |
||

### Paper-to-Code

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `ReproAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2608.24291-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.24291)<br>ReproAgent: Contract-Guided Paper-to-Code Reproduction | EMNLP '26 | - | - |
| `DeepRepro` | [![arXiv](https://img.shields.io/badge/arXiv-2608.26557-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.26557)<br>DeepRepro: State-Aware Subplanning for Paper-to-Code Reproduction in Evolving Repositories | CIKM '26 | - | - |
| `DeepCode` | [![arXiv](https://img.shields.io/badge/arXiv-2512.07921-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.07921)<br>DeepCode: Open Agentic Coding | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/HKUDS/DeepCode)](https://github.com/HKUDS/DeepCode) |
||
| `FunSearch` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s41586-023-06924-6)<br>Mathematical Discoveries from Program Search with Large Language Models | Nature '24 | - | [![GitHub](https://img.shields.io/github/stars/google-deepmind/funsearch)](https://github.com/google-deepmind/funsearch) |
| `SciCode` | [![arXiv](https://img.shields.io/badge/arXiv-2407.13168-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2407.13168)<br>SciCode: A Research Coding Benchmark Curated by Scientists | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/scicode-bench/SciCode)](https://github.com/scicode-bench/SciCode) |
| `PaperBench` | [![arXiv](https://img.shields.io/badge/arXiv-2504.01848-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.01848)<br>PaperBench: Evaluating AI's Ability to Replicate AI Research | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/openai/preparedness)](https://github.com/openai/preparedness) |
| `PaperCoder` | [![arXiv](https://img.shields.io/badge/arXiv-2504.17192-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.17192)<br>Paper2Code: Automating Code Generation from Scientific Papers in Machine Learning | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/going-doer/Paper2Code)](https://github.com/going-doer/Paper2Code) |
| `ResearchCodeBench` | [![arXiv](https://img.shields.io/badge/arXiv-2506.02314-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2506.02314)<br>ResearchCodeBench: Benchmarking LLMs on Implementing Novel ML Research Code | arXiv '25 | - | - |
| `SciReplicate-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2504.00255-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.00255)<br>SciReplicate-Bench: Benchmarking LLMs in Agent-driven Algorithmic Reproduction from Research Papers | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/xyzCS/SciReplicate-Bench)](https://github.com/xyzCS/SciReplicate-Bench) |
| `PaperCompiler` | [![arXiv](https://img.shields.io/badge/arXiv-2609.02272-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.02272)<br>PaperCompiler: Faithful Paper-to-Code Generation via Repository-Level Specification Compilation | arXiv '26 | - | - |
||

### Experiment Execution & Orchestration

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `BMD` | [![arXiv](https://img.shields.io/badge/arXiv-2610.25747-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.25747)<br>Bayesian Model Discovery with Language Models: Closing the Loop between Hypotheses and Experiments | arXiv '26 | - | - |
| `DAGLoop` | [![arXiv](https://img.shields.io/badge/arXiv-2610.25089-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.25089)<br>DAGLoop: Aligning Method Design with Experimental Feedback in Automated AI Research | arXiv '26 | [Project](https://github.com/deng34567/DAGLoop) | - |
| `ResearchTrails` | [![arXiv](https://img.shields.io/badge/arXiv-2610.07184-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.07184)<br>Learning Scientific Exploration from Human Research Decision Trajectories | arXiv '26 | [Project](https://researchtrails.org) | [Code](https://github.com/xuchengong/ResearchTrails) |
| `Praxist` | [![arXiv](https://img.shields.io/badge/arXiv-2608.25955-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.25955)<br>Praxist: From Experimental Artifacts to Solution Lineages | arXiv '26 | - | - |
| `Skill-Based Baselines` | [![arXiv](https://img.shields.io/badge/arXiv-2608.23336-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.23336)<br>Can Coding Agents Build Robust Baselines? A Skill-Based Approach for Automating the Medical Imaging Model-Development Pipeline | MICCAI '26 | - | - |
| `Contrastive Discovery` | [![arXiv](https://img.shields.io/badge/arXiv-2611.14514-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.14514)<br>Contrastive Discovery: Open-Ended Scientific Discovery over Competing Explanations | arXiv '26 | - | - |
||
| `BioPlanner` | [![arXiv](https://img.shields.io/badge/arXiv-2310.10632-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2310.10632)<br>BioPlanner: Automatic Evaluation of LLMs on Protocol Planning | arXiv '23 | - | [![GitHub](https://img.shields.io/github/stars/bioplanner/bioplanner)](https://github.com/bioplanner/bioplanner) |
| `CRISPR-GPT` | [![arXiv](https://img.shields.io/badge/arXiv-2404.18021-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2404.18021)<br>CRISPR-GPT for Agentic Automation of Gene-Editing Experiments | arXiv '24 | - | - |
| `DS-Agent` | [![arXiv](https://img.shields.io/badge/arXiv-2402.17453-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2402.17453)<br>DS-Agent: Automated Data Science by Empowering Large Language Models with Case-Based Reasoning | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/guosyjlu/DS-Agent)](https://github.com/guosyjlu/DS-Agent) |
| `MLE-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2410.07095-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2410.07095)<br>MLE-Bench: Evaluating Machine Learning Agents on Machine Learning Engineering | arXiv '24 | - | - |
| `MLAgentBench` | [![arXiv](https://img.shields.io/badge/arXiv-2310.03302-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2310.03302)<br>MLAgentBench: Evaluating Language Agents on Machine Learning Experimentation | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/snap-stanford/MLAgentBench)](https://github.com/snap-stanford/MLAgentBench) |
| `MLR-Copilot` | [![arXiv](https://img.shields.io/badge/arXiv-2408.14033-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2408.14033)<br>MLR-Copilot: Autonomous Machine Learning Research based on Large Language Models Agents | arXiv '24 | - | - |
| `AIDE` | [![arXiv](https://img.shields.io/badge/arXiv-2502.13138-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.13138)<br>AIDE: AI-Driven Exploration in the Space of Code | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/WecoAI/aideml)](https://github.com/WecoAI/aideml) |
| `AlphaEvolve` | [![arXiv](https://img.shields.io/badge/arXiv-2506.13131-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2506.13131)<br>AlphaEvolve: A Coding Agent for Scientific and Algorithmic Discovery | arXiv '25 | - | - |
| `AutoReproduce` | [![arXiv](https://img.shields.io/badge/arXiv-2505.20662-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.20662)<br>AutoReproduce: Automatic AI Experiment Reproduction with Paper Lineage | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/AI9Stars/AutoReproduce)](https://github.com/AI9Stars/AutoReproduce) |
| `CURIE` | [![arXiv](https://img.shields.io/badge/arXiv-2502.16069-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.16069)<br>Curie: Toward Rigorous and Automated Scientific Experimentation with AI Agents | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/Just-Curieous/Curie)](https://github.com/Just-Curieous/Curie) |
| `MLGym` | [![arXiv](https://img.shields.io/badge/arXiv-2502.14499-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.14499)<br>MLGym: A New Framework and Benchmark for Advancing AI Research Agents | arXiv '25 | - | - |
| `MLR-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2505.19955-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.19955)<br>MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research | arXiv '25 | - | - |
| `Execution-Grounded` | [![arXiv](https://img.shields.io/badge/arXiv-2601.14525-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.14525)<br>Towards Execution-Grounded Automated AI Research | arXiv '26 | - | - |
| `Learn to Discover` | [![arXiv](https://img.shields.io/badge/arXiv-2601.16175-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.16175)<br>Learning to Discover at Test Time | arXiv '26 | - | - |
| `AutoNumerics` | [![arXiv](https://img.shields.io/badge/arXiv-2602.17607-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.17607)<br>AutoNumerics: An Autonomous, PDE-Agnostic Multi-Agent Pipeline for Scientific Computing | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/Daviddjddu/Autonumerics)](https://github.com/Daviddjddu/Autonumerics) |
| `SciNav` | [![arXiv](https://img.shields.io/badge/arXiv-2603.20256-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.20256)<br>SciNav: A General Agent Framework for Scientific Coding Tasks | arXiv '26 | - | - |
| `FrontierScience` | [![arXiv](https://img.shields.io/badge/arXiv-2601.21165-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.21165)<br>FrontierScience: Evaluating AI's Ability to Perform Expert-Level Scientific Tasks | arXiv '26 | - | - |
| `EvoDS` | [![arXiv](https://img.shields.io/badge/arXiv-2606.03841-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.03841)<br>EvoDS: Self-Evolving Autonomous Data Science Agent with Skill Learning and Context Management | arXiv '26 | - | - |
| `AutoTTS` | [![arXiv](https://img.shields.io/badge/arXiv-2605.08083-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.08083)<br>LLMs Improving LLMs: Agentic Discovery for Test-Time Scaling | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/zhengkid/AutoTTS)](https://github.com/zhengkid/AutoTTS) |
| `AutoScientists` | [![arXiv](https://img.shields.io/badge/arXiv-2605.28655-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.28655)<br>AutoScientists: Self-Organizing Agent Teams for Long-Running Scientific Experimentation | arXiv '26 | - | - |
| `PerspectiveGap` | [![arXiv](https://img.shields.io/badge/arXiv-2606.08878-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.08878)<br>PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting | arXiv '26 | [Dataset](https://huggingface.co/datasets/sun1245/PerspectiveGap) / [Leaderboard](https://huggingface.co/spaces/sun1245/PerspectiveGap-Leaderboard) | [![GitHub](https://img.shields.io/github/stars/WhymustIhaveaname/PerspectiveGap)](https://github.com/WhymustIhaveaname/PerspectiveGap) |
| `EurekAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2606.13662-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.13662)<br>EurekAgent: Agent Environment Engineering is All You Need For Autonomous Scientific Discovery | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/THU-Team-Eureka/EurekAgent)](https://github.com/THU-Team-Eureka/EurekAgent) |
| `Experimental Experience Modeling` | [![arXiv](https://img.shields.io/badge/arXiv-2609.39392-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.39392)<br>Experimental Experience Modeling for Autonomous Research | arXiv '26 | - | - |
| `GAV` | [![arXiv](https://img.shields.io/badge/arXiv-2610.30292-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.30292)<br>GAV: A scientific experimentation environment for PDE agents | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/PotatoJnny/PDE-GAV)](https://github.com/PotatoJnny/PDE-GAV) |
||

### Code Correctness and Reproducibility Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `VibeTraining-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.26342-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.26342)<br>VibeTraining-Bench: Data-Trainer-Harness Co-Design for Iterative System Improvement | arXiv '26 | - | - |
| `Auto-MD-bench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.25069-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.25069)<br>Auto-MD-bench: Evaluating Autoresearch Agents for Real-World Medical Tasks | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/Edwin0080/Auto-MD-bench)](https://github.com/Edwin0080/Auto-MD-bench) |
| `Author-in-loop Audit` | [![arXiv](https://img.shields.io/badge/arXiv-2610.22465-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.22465)<br>Author-in-the-loop Agentic Reproducibility Auditing for a Machine Learning Conference | arXiv '26 | - | - |
| `Autonomous Science Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.18449-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.18449)<br>Autonomous Science Bench: Evaluating AI Agents for Autonomous Scientific Discovery | arXiv '26 | [Project](https://yibow.me/autonomous-science-bench) | [![GitHub](https://img.shields.io/github/stars/Yibo-Wen/as-bench)](https://github.com/Yibo-Wen/as-bench) |
| `ST-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.07763-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.07763)<br>ST-Bench: A Spatial-Temporal Benchmark for Multi-Agent System Generation on Scientific Research Tasks | arXiv '26 | - | - |
| `MMPostTrainBench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.05398-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.05398)<br>MMPostTrainBench: Benchmarking Autonomous Research for Multimodal Post-Training | arXiv '26 | - | [Code](https://github.com/sod1010/MMPostTrainBench) |
| `Experimental Fidelity` | [![arXiv](https://img.shields.io/badge/arXiv-2608.26753-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.26753)<br>Beyond Execution: Auditing Experimental Fidelity in LLM-Driven Scientific Research | arXiv '26 | - | - |
| `SciGame` | [![arXiv](https://img.shields.io/badge/arXiv-2610.37919-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.37919)<br>SciGame: Let Agents Play the Scientific Discovery Games in the Real and Counterfactual World | arXiv '26 | - | - |
| `Unsatz` | [![arXiv](https://img.shields.io/badge/arXiv-2611.03713-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.03713)<br>Unsatz: Evaluating Scientific Discovery Without a Given Ansatz | arXiv '26 | - | - |
||
| `DiscoveryBench` | [![arXiv](https://img.shields.io/badge/arXiv-2407.01725-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2407.01725)<br>DiscoveryBench: Towards Data-Driven Discovery with Large Language Models | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/allenai/discoverybench)](https://github.com/allenai/discoverybench) |
| `DiscoveryWorld` | [![arXiv](https://img.shields.io/badge/arXiv-2406.06769-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2406.06769)<br>DiscoveryWorld: A Virtual Environment for Developing and Evaluating Automated Scientific Discovery Agents | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/allenai/discoveryworld)](https://github.com/allenai/discoveryworld) |
| `InfiAgent-DABench` | [![arXiv](https://img.shields.io/badge/arXiv-2401.05507-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2401.05507)<br>InfiAgent-DABench: Evaluating Agents on Data Analysis Tasks | arXiv '24 | - | - |
| `ScienceAgentBench` | [![arXiv](https://img.shields.io/badge/arXiv-2410.05080-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2410.05080)<br>ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery | arXiv '24 | - | - |
| `LAB-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2407.10362-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2407.10362)<br>Lab-Bench: Measuring Capabilities of Language Models for Biology Research | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/Future-House/LAB-Bench)](https://github.com/Future-House/LAB-Bench) |
| `KernelBench` | [![arXiv](https://img.shields.io/badge/arXiv-2502.10517-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.10517)<br>KernelBench: Can LLMs Write Efficient GPU Kernels? | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/ScalingIntelligence/KernelBench)](https://github.com/ScalingIntelligence/KernelBench) |
| `TritonBench` | [![arXiv](https://img.shields.io/badge/arXiv-2502.14752-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.14752)<br>TritonBench: Benchmarking Large Language Model Capabilities for Generating Triton Operators | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/thunlp/TritonBench)](https://github.com/thunlp/TritonBench) |
| `AstaBench` | [![arXiv](https://img.shields.io/badge/arXiv-2510.21652-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.21652)<br>AstaBench: Rigorous Benchmarking of AI Agents with a Scientific Research Suite | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/allenai/asta-bench)](https://github.com/allenai/asta-bench) |
| `ResearchClawBench` | [![arXiv](https://img.shields.io/badge/arXiv-2512.16969-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.16969)<br>Probing Scientific General Intelligence of LLMs with Scientist-Aligned Workflows | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/InternScience/ResearchClawBench)](https://github.com/InternScience/ResearchClawBench) |
| `EXP-Bench` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openreview.net/forum?id=KjgyAm383Z)<br>EXP-Bench: Can AI Conduct AI Research Experiments? | ICLR '26 | - | [![GitHub](https://img.shields.io/github/stars/Just-Curieous/Curie)](https://github.com/Just-Curieous/Curie/tree/main/benchmark/exp_bench) |
| `PostTrainBench` | [![arXiv](https://img.shields.io/badge/arXiv-2603.08640-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.08640)<br>PostTrainBench: Can LLM Agents Automate LLM Post-Training? | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/aisa-group/PostTrainBench)](https://github.com/aisa-group/PostTrainBench) |
| `MLReplicate` | [![arXiv](https://img.shields.io/badge/arXiv-2605.16616-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.16616)<br>MLReplicate: Benchmarking Autonomous Research Systems for Machine Learning Reproducibility | arXiv '26 | - | - |
| `BeyondSWE` | [![arXiv](https://img.shields.io/badge/arXiv-2603.03194-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.03194)<br>BeyondSWE: Can Current Code Agent Survive Beyond Single-Repo Bug Fixing? | arXiv '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aweai-team.github.io/BeyondSWE/) | [![GitHub](https://img.shields.io/github/stars/AweAI-Team/BeyondSWE)](https://github.com/AweAI-Team/BeyondSWE) |
| `NatureBench` | [![arXiv](https://img.shields.io/badge/arXiv-2606.24530-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.24530)<br>NatureBench: Can Coding Agents Match the Published SOTA of Nature-Family Papers? | arXiv '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://frontisai.github.io/NatureBench/) | [![GitHub](https://img.shields.io/github/stars/FrontisAI/NatureBench)](https://github.com/FrontisAI/NatureBench) |
| `SciCoQA` | [![arXiv](https://img.shields.io/badge/arXiv-2601.12910-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.12910)<br>SciCoQA: Quality Assurance for Scientific Paper--Code Alignment | ACL '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ukplab.github.io/scicoqa/) | [![GitHub](https://img.shields.io/github/stars/UKPLab/scicoqa)](https://github.com/UKPLab/scicoqa) |
| `Dude` | [![arXiv](https://img.shields.io/badge/arXiv-2609.03416-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.03416)<br>Dude: A Dual-Detection Multi-Agent System for Paper-Code Discrepancy Detection | EMNLP '26 | - | [![GitHub](https://img.shields.io/github/stars/VinnyLiu0817/Dude)](https://github.com/VinnyLiu0817/Dude) |
| `AgentActionBench` | [![arXiv](https://img.shields.io/badge/arXiv-2609.11117-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.11117)<br>Overview of the NLPCC 2026 Shared Task 11: Agent-Based Experiment Reproduction from Scientific Papers | arXiv '26 | - | - |
| `AutoDataBench` | [![arXiv](https://img.shields.io/badge/arXiv-2609.40097-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.40097)<br>AutoDataBench: A Data-centric Testbed for Accelerating Auto Research | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/AutoDataBench/AutoDataBench)](https://github.com/AutoDataBench/AutoDataBench) |
| `EurekaBench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.00492-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.00492)<br>EurekaBench: Measuring Agentic Ability to Discover New Scientific Insights | arXiv '26 | - | - |
| `Agent4Sci` | [![arXiv](https://img.shields.io/badge/arXiv-2610.28763-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.28763)<br>Automating ML for Science: Can Frontier Agents Climb Scientific Hills in the Wild? | arXiv '26 | [Dataset](https://huggingface.co/datasets/MingZhong/agent4sci) | [![GitHub](https://img.shields.io/github/stars/maszhongming/agent4sci)](https://github.com/maszhongming/agent4sci) |
| `Quant-Arena` | [![arXiv](https://img.shields.io/badge/arXiv-2610.30113-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.30113)<br>Quant-Arena: Benchmarking LLM Agents for Quantitative Trading Research | arXiv '26 | - | - |
| `ARATest` | [![arXiv](https://img.shields.io/badge/arXiv-2610.30495-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.30495)<br>From Prose to Properties: Testing Research Claims with ARATest for Agent-Native Science | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/ARA-Labs/aratest)](https://github.com/ARA-Labs/aratest) |
| `PaperFormalizer` | [![arXiv](https://img.shields.io/badge/arXiv-2610.31810-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.31810)<br>PaperFormalizer: Author-in-the-Loop Autoformalization of Research Papers in Lean | arXiv '26 | [Website](https://paperformalizer.org) | [![GitHub](https://img.shields.io/github/stars/Jiyuan-Tan/PaperFormalizer)](https://github.com/Jiyuan-Tan/PaperFormalizer) |
| `PersonaScienceBench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32106-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32106)<br>PersonaScienceBench: Evaluating Scientific Agents with Diverse Simulated Researchers | arXiv '26 | - | - |
| `Sci-Agent-Exam` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32441-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32441)<br>SCI-AGENT-EXAM: Benchmarking Agents on Scientific Research Tasks | arXiv '26 | - | - |
| `PHYRD` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32575-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32575)<br>PHYRD: A Living Benchmark for Reproducing and Extending Theoretical Physics Research | arXiv '26 | - | - |
||



# 4. Tables & Figures

### Scientific Figure Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `ChartGPT` | [![arXiv](https://img.shields.io/badge/arXiv-2311.01920-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2311.01920)<br>ChartGPT: Leveraging LLMs to Generate Charts from Abstract Natural Language | arXiv '23 | - | - |
| `MatPlotAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2402.11453-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2402.11453)<br>MatPlotAgent: Method and Evaluation for LLM-Based Agentic Scientific Data Visualization | arXiv '24 | - | - |
| `CoDA` | [![arXiv](https://img.shields.io/badge/arXiv-2510.03194-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.03194)<br>CoDA: Agentic Systems for Collaborative Data Visualization | arXiv '25 | - | - |
| `PlotGen` | [![arXiv](https://img.shields.io/badge/arXiv-2502.00988-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.00988)<br>PlotGen: Multi-Agent LLM-based Scientific Data Visualization via Multimodal Feedback | arXiv '25 | - | - |
| `VIS-Shepherd` | [![arXiv](https://img.shields.io/badge/arXiv-2506.13326-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2506.13326)<br>VIS-Shepherd: Constructing Critic for LLM-based Data Visualization Generation | arXiv '25 | - | - |
| `DiagramAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2411.11916-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2411.11916)<br>From Words to Structured Visuals: A Benchmark and Framework for Text-to-Diagram Generation and Editing | CVPR '25 | - | - |
| `StarVector` | [![arXiv](https://img.shields.io/badge/arXiv-2312.11556-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2312.11556)<br>StarVector: Generating Scalable Vector Graphics Code from Images and Text | CVPR '25 | - | - |
| `VisCoder` | [![arXiv](https://img.shields.io/badge/arXiv-2506.03930-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2506.03930)<br>VisCoder: Fine-Tuning LLMs for Executable Python Visualization Code Generation | EMNLP '25 | - | - |
| `AI-Generated Figures` | [![arXiv](https://img.shields.io/badge/arXiv-2603.16159-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.16159)<br>AI-Generated Figures | arXiv '26 | - | - |
| `AutoFigure-Edit` | [![arXiv](https://img.shields.io/badge/arXiv-2603.06674-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.06674)<br>AutoFigure-Edit: Generating Editable Scientific Illustration | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/ResearAI/AutoFigure-Edit)](https://github.com/ResearAI/AutoFigure-Edit) |
| `AutoFigure` | [![arXiv](https://img.shields.io/badge/arXiv-2602.03828-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.03828)<br>AutoFigure-Edit: Generating Editable Scientific Illustration | ICLR '26 | - | [![GitHub](https://img.shields.io/github/stars/ResearAI/AutoFigure)](https://github.com/ResearAI/AutoFigure) |
| `PaperBanana` | [![arXiv](https://img.shields.io/badge/arXiv-2601.23265-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.23265)<br>PaperBanana: Automating Academic Illustration for AI Scientists | ICML '26 (Spotlight) | [Website](https://dwzhu-pku.github.io/PaperBanana/) | [PaperBanana](https://github.com/dwzhu-pku/PaperBanana) / [PaperVizAgent](https://github.com/google-research/papervizagent) |
| `SAIL` | [![arXiv](https://img.shields.io/badge/arXiv-2603.18145-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.18145)<br>Setting SAIL: Leveraging Scientist-AI-Loops for Rigorous Visualization Tools | arXiv '26 | - | [Cosmic Web Explorer](https://github.com/nicosmo/cosmic_web_explorer) / [Gravitational Lensing Visualization](https://github.com/nicosmo/lensing_visualization) |
| `Crafter` | [![arXiv](https://img.shields.io/badge/arXiv-2605.30611-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.30611)<br>Crafter: A Multi-Agent Harness for Editable Scientific Figure Generation from Diverse Inputs | arXiv '26 | - | - |
| `DiagramRAG` | [![arXiv](https://img.shields.io/badge/arXiv-2605.27931-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.27931)<br>DiagramRAG: A Lightweight Framework to Retrieve Scientific Diagram for Figure Generation | arXiv '26 | - | - |
| `GeoSVG-RL` | [![arXiv](https://img.shields.io/badge/arXiv-2605.25447-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.25447)<br>GeoSVG-RL: Geometry-Aware Reinforcement Learning for Layout-Constrained Text-to-SVG Diagram Generation | arXiv '26 | - | - |
| `Can AI Draw Sci.` | [![arXiv](https://img.shields.io/badge/arXiv-2606.28406-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.28406)<br>Can AI Draw Science? A Benchmark for Evaluating Scientific Figure Generation by Text-to-Image and Multimodal Models | arXiv '26 | - | - |
| `SciDiagramEdit` | [![arXiv](https://img.shields.io/badge/arXiv-2607.15272-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.15272)<br>SciDiagramEdit: Learning to Edit Scientific Diagrams from Paper Revisions | arXiv '26 | - | - |
| `GenGA` | [![arXiv](https://img.shields.io/badge/arXiv-2608.05478-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.05478)<br>GenGA: Editable and Data-Grounded Graphical Abstract Generation for Academic Papers | arXiv '26 | - | - |
| `FigTree` | [![arXiv](https://img.shields.io/badge/arXiv-2609.01006-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.01006)<br>Figures as Programs: Recursive Generation of Editable Scientific Figures | arXiv '26 | - | - |
| `EdiTikZ` | [![arXiv](https://img.shields.io/badge/arXiv-2609.01409-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.01409)<br>EdiTikZ: Scientific Figure Editing from Revision Trajectories | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/NL2G/EdiTikZ)](https://github.com/NL2G/EdiTikZ) |
||

### Table Understanding & Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `ArxivDIGESTables` | [![arXiv](https://img.shields.io/badge/arXiv-2410.22360-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2410.22360)<br>ArxivDIGESTables: Synthesizing Scientific Literature into Tables using Language Models | EMNLP '24 | - | - |
| `Chain-of-Table` | [![arXiv](https://img.shields.io/badge/arXiv-2401.04398-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2401.04398)<br>Chain-of-Table: Evolving Tables in Reasoning Chain for Table Understanding | ICLR '24 | - | - |
| `ShowTable` | [![arXiv](https://img.shields.io/badge/arXiv-2512.13303-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.13303)<br>ShowTable: Unlocking Creative Table Visualization with Collaborative Reflection and Refinement | CVPR '26 | - | - |
| `Table2LaTeX-RL` | [![arXiv](https://img.shields.io/badge/arXiv-2509.17589-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.17589)<br>Table2LaTeX-RL: Converting Table Images to High-Fidelity LaTeX Code Using Reinforced Multimodal Language Models | arXiv '25 | - | - |
| `CSPO` | [![arXiv](https://img.shields.io/badge/arXiv-2604.10918-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.10918)<br>CSPO: Alleviating Reward Ambiguity for Structured Table-to-LaTeX Generation | arXiv '26 | - | - |
| `RxnExBench` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32221-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32221)<br>RxnExBench: Benchmarking Vision-Language Models for Structured Chemical Reaction Extraction from Scientific Literature | arXiv '26 | - | - |
||

### Mathematical Formulas & TikZ

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `AutomaTikZ` | [![arXiv](https://img.shields.io/badge/arXiv-2310.00367-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2310.00367)<br>AutomaTikZ: Text-Guided Synthesis of Scientific Vector Graphics with TikZ | ICLR '24 | - | - |
| `DeTikZify` | [![arXiv](https://img.shields.io/badge/arXiv-2405.15306-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2405.15306)<br>DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ | NeurIPS '24 | - | - |
| `TikZilla` | [![arXiv](https://img.shields.io/badge/arXiv-2603.03072-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.03072)<br>TikZilla: Scaling Text-to-TikZ with High-Quality Data and Reinforcement Learning | arXiv '26 | - | - |
| `Edit2TikZ` | [![arXiv](https://img.shields.io/badge/arXiv-2608.13441-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.13441)<br>Edit2TikZ: A Comprehensive and Challenging Benchmark for Scientific Figure Editing with TikZ | arXiv '26 | - | - |
||

### Visual Fidelity and Scientific Accuracy Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `StructEval` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openreview.net/forum?id=buDwV7LUA7)<br>StructEval: Benchmarking LLMs' Capabilities to Generate Structural Outputs | TMLR '25 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://tiger-ai-lab.github.io/StructEval/) | [![GitHub](https://img.shields.io/github/stars/TIGER-AI-Lab/StructEval)](https://github.com/TIGER-AI-Lab/StructEval) |
| `PlotCraft` | [![arXiv](https://img.shields.io/badge/arXiv-2511.00010-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.00010)<br>PlotCraft: Pushing the Limits of LLMs for Complex and Interactive Data Visualization | arXiv '25 | - | - |
| `TeXpert` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.sdp-1.2/)<br>TeXpert: Multi-Level Benchmark for LaTeX Code Generation | SDP '25 | - | - |
| `AbGen` | [![arXiv](https://img.shields.io/badge/arXiv-2507.13300-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2507.13300)<br>AbGen: Evaluating Large Language Models in Ablation Study Design and Evaluation for Scientific Research | ACL '25 | - | - |
| `SciFig` | [![arXiv](https://img.shields.io/badge/arXiv-2601.04390-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.04390)<br>SciFig: Towards Automating Scientific Figure Generation | arXiv '26 | - | - |
| `SciFlow-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2602.09809-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.09809)<br>SciFlow-Bench: Evaluating Structure-Aware Scientific Diagram Generation via Inverse Parsing | arXiv '26 | - | - |
| `FigureBench` | [![arXiv](https://img.shields.io/badge/arXiv-2602.03828-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.03828)<br>AutoFigure: Generating and Refining Publication-Ready Scientific Illustrations | ICLR '26 | - | [![GitHub](https://img.shields.io/github/stars/ResearAI/AutoFigure)](https://github.com/ResearAI/AutoFigure) |
| `SciFigQual-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2607.27084-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.27084)<br>SciFigQual-Bench: A Benchmark for Scientific Figure Quality Assessment with Full-Manuscript Context | arXiv '26 | - | - |
| `SciFigAlign` | [![arXiv](https://img.shields.io/badge/arXiv-2607.27066-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.27066)<br>SciFigAlign: Scoring Scientific Figures by Fine-tuned Alignment of Visuals with Manuscript Evidence | arXiv '26 | - | - |
| `SciFigPlag-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2607.29124-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.29124)<br>SciFigPlag-Bench: A Benchmark for Provenance-Aware Scientific Figure Plagiarism Detection | arXiv '26 | - | - |
| `VLM Blind/Misled` | [![arXiv](https://img.shields.io/badge/arXiv-2608.13267-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.13267)<br>How Do VLMs Behave When Blind or Misled? Behavioral Evaluation of VLMs on Scientific Figures | arXiv '26 | - | - |
| `SciFigure2Code` | [![arXiv](https://img.shields.io/badge/arXiv-2609.08155-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.08155)<br>SciFigure2Code: An AI-Reconstructed Benchmark for Scientific Figure-to-Code | arXiv '26 | - | - |
| `ReFigBench` | [![arXiv](https://img.shields.io/badge/arXiv-2609.18844-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.18844)<br>ReFigBench: Benchmarking Scientific Figure Reconstruction as Editable PowerPoint Artifacts | arXiv '26 | - | - |
||



# 5. Paper Writing

### Semi-Automated Writing Assistance

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `CoAuthor` | [![arXiv](https://img.shields.io/badge/arXiv-2201.06796-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2201.06796)<br>CoAuthor: Human-AI Collaborative Writing with Language Models | arXiv '22 | - | - |
| `AI Writing Study` | [![arXiv](https://img.shields.io/badge/arXiv-2506.20595-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2506.20595)<br>AI Writing Study | AIED '25 | - | - |
| `DraftMarks` | [![arXiv](https://img.shields.io/badge/arXiv-2509.23505-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.23505)<br>DraftMarks: Enhancing Transparency in Human-AI Co-Writing Through Interactive Skeuomorphic Process Traces | arXiv '25 | - | - |
| `PaperDebugger` | [![arXiv](https://img.shields.io/badge/arXiv-2512.02589-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.02589)<br>PaperDebugger: A Plugin-Based Multi-Agent System for In-Editor Academic Writing, Review, and Editing | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/PaperDebugger/PaperDebugger)](https://github.com/PaperDebugger/PaperDebugger) |
| `ScholarCopilot` | [![arXiv](https://img.shields.io/badge/arXiv-2504.00824-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.00824)<br>ScholarCopilot: Training LLMs for Academic Writing with Integrated Citation | arXiv '25 | - | - |
| `XtraGPT` | [![arXiv](https://img.shields.io/badge/arXiv-2505.11336-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.11336)<br>XtraGPT: Context-Aware and Controllable Academic Paper Revision | arXiv '25 | - | - |
| `LimAgents` | [![arXiv](https://img.shields.io/badge/arXiv-2601.11578-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.11578)<br>Multi-Agent LLMs for Generating Research Limitations | arXiv '26 | - | - |
| `PaperMentor` | [![arXiv](https://img.shields.io/badge/arXiv-2606.08857-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.08857)<br>PaperMentor: A Human-Centered Multi-Agent Writing Tutor for AI Research Papers on Overleaf | arXiv '26 | - | - |
| `AutoSupervision` | [![arXiv](https://img.shields.io/badge/arXiv-2607.27845-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.27845)<br>AutoSupervision: Closing the Feedback Loop in Scientific Workflows with Grounded Revision Verification | arXiv '26 | - | - |
| `ReasFlow` | [![arXiv](https://img.shields.io/badge/arXiv-2607.14178-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.14178)<br>ReasFlow: Assisting Reasoning-Centric Scientific Discovery in Applied Mathematics via a Knowledge-Based Multi-Agent System | arXiv '26 | - | - |
||

### Fully Automated Paper Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `CycleResearcher` | [![arXiv](https://img.shields.io/badge/arXiv-2411.00816-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2411.00816)<br>CycleResearcher: Improving Automated Research via Automated Review | ICLR '25 | - | - |
| `Agent Laboratory` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.findings-emnlp.320/)<br>Agent Laboratory: Using LLM Agents as Research Assistants | EMNLP '25 | - | - |
| `FutureGen` | [![arXiv](https://img.shields.io/badge/arXiv-2503.16561-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.16561)<br>FutureGen: A RAG-based Approach to Generate the Future Work of Scientific Article | arXiv '25 | - | - |
| `AI Scientist` | [![arXiv](https://img.shields.io/badge/arXiv-2408.06292-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2408.06292)<br>The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery | Nature '26 | - | [![GitHub](https://img.shields.io/github/stars/SakanaAI/AI-Scientist)](https://github.com/SakanaAI/AI-Scientist) |
| `APRES` | [![arXiv](https://img.shields.io/badge/arXiv-2603.03142-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.03142)<br>APRES: An Agentic Paper Revision and Evaluation System | arXiv '26 | - | - |
| `LECTOR` | [![arXiv](https://img.shields.io/badge/arXiv-2605.25964-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.25964)<br>LECTOR: Joint Optimization of Scientific Reasoning Graphs and Introduction Generation | arXiv '26 | - | - |
| `RWGBench` | [![arXiv](https://img.shields.io/badge/arXiv-2606.24894-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.24894)<br>RWGBench: Evaluating Scholarly Positioning in Related Work Generation | arXiv '26 | - | - |
||

### Societal Analysis

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `AI Writing Adoption` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s41586-025-08681-8)<br>AI Writing Adoption | Nature '26 | - | - |
| `Nature AI Survey` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/d41586-025-04066-5)<br>More than Half of Researchers Now Use AI for Peer Review | Nature '26 | - | - |
| `Denial of Science` | [![arXiv](https://img.shields.io/badge/arXiv-2607.10712-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.10712)<br>Distributed Denial of Science: How Indirect Data Poisoning of AI Systems Can Industrialize Scientific Fraud | arXiv '26 | - | - |
| `AI Slop OSS` | [![arXiv](https://img.shields.io/badge/arXiv-2607.04003-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.04003)<br>"AI Slop is DDoSing Open Source": Understanding the Impact of AI-Generated Contributions on Open Source Sustainability | arXiv '26 | - | - |
||

### Writing Quality and AI Detection Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `Misattributed Numbers` | [![arXiv](https://img.shields.io/badge/arXiv-2610.38691-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.38691)<br>Beyond fabrication: Misattributed numbers in papers written by AI research agents | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/mos3b-faqeeh/agent-integrity-analysis)](https://github.com/mos3b-faqeeh/agent-integrity-analysis) |
||
| `Mapping LLM Use` | [![arXiv](https://img.shields.io/badge/arXiv-2404.01268-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2404.01268)<br>Mapping the Increasing Use of LLMs in Scientific Papers | arXiv '24 | - | - |
| `CycleReviewer` | [![arXiv](https://img.shields.io/badge/arXiv-2411.00816-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2411.00816)<br>CycleResearcher: Improving Automated Research via Automated Review | ICLR '25 | - | - |
| `Stanford Agentic` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://paperreview.ai/tech-overview)<br>Stanford Agentic | Web '25 | - | - |
| `SciIG` | [![arXiv](https://img.shields.io/badge/arXiv-2508.14273-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2508.14273)<br>Let's Use ChatGPT To Write Our Paper! Benchmarking LLMs To Write the Introduction of a Research Paper | arXiv '25 | - | - |
| `Watermarking` | [![arXiv](https://img.shields.io/badge/arXiv-2503.15772-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.15772)<br>Detecting LLM-Generated Peer Reviews | arXiv '25 | - | - |
| `PaperWritingBench` | [![arXiv](https://img.shields.io/badge/arXiv-2604.05018-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.05018)<br>PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing | COLM '26 | [Project](https://yiwen-song.github.io/paper_orchestra/) | [![GitHub](https://img.shields.io/github/stars/google-research/paper-orchestra)](https://github.com/google-research/paper-orchestra) |
| `CiteTracer` | [![arXiv](https://img.shields.io/badge/arXiv-2605.08583-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.08583)<br>Source or It Didn't Happen: A Multi-Agent Framework for Citation Hallucination Detection | arXiv '26 | - | - |
| `Process Eval` | [![arXiv](https://img.shields.io/badge/arXiv-2606.15583-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.15583)<br>Process-Oriented Evaluation of AI-Assisted Scientific Writing | arXiv '26 | - | - |
| `SciSlopBench / SciSlopHarness` | [![arXiv](https://img.shields.io/badge/arXiv-2610.00531-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.00531)<br>Science or Slop?: Benchmarking and Mitigating Scientific Slop in AI-Generated Papers | arXiv '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://yerimoh.github.io/scientific-slop-demo/) | - |
||



# 6. Peer Review

### Automated Review Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `RoundtableReview` | [![arXiv](https://img.shields.io/badge/arXiv-2610.24050-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.24050)<br>Discuss More, Comment Less: Boosting Automated Research via Multi-Perspective Collaborative Review | arXiv '26 | - | - |
||
| `ChatReviewer` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/nishiwen1214/ChatReviewer)<br>ChatReviewer: ChatGPT-based Paper Reviewing and Response Generation | GitHub '23 | - | [![GitHub](https://img.shields.io/github/stars/nishiwen1214/ChatReviewer)](https://github.com/nishiwen1214/ChatReviewer) |
| `AI-Peer-Review` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/poldrack/ai-peer-review)<br>AI-Peer-Review | GitHub '24 | - | [![GitHub](https://img.shields.io/github/stars/poldrack/ai-peer-review)](https://github.com/poldrack/ai-peer-review) |
| `MARG` | [![arXiv](https://img.shields.io/badge/arXiv-2401.04259-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2401.04259)<br>MARG: Multi-Agent Review Generation for Scientific Papers | arXiv '24 | - | - |
| `Reviewer2` | [![arXiv](https://img.shields.io/badge/arXiv-2402.10886-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2402.10886)<br>Reviewer2: Optimizing Review Generation Through Prompt Generation | arXiv '24 | - | - |
| `ReviewRL` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.emnlp-main.857/)<br>ReviewRL: Towards Automated Scientific Review with RL | EMNLP '25 | - | - |
| `DeepReviewer` | [![arXiv](https://img.shields.io/badge/arXiv-2503.08569-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.08569)<br>DeepReview: Improving LLM-based Paper Review with Human-like Deep Thinking Process | arXiv '25 | - | - |
| `OpenReviewer` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.naacl-demo.44/)<br>OpenReviewer: A Specialized Large Language Model for Generating Critical Scientific Paper Reviews | NAACL '25 | - | - |
| `REMOR` | [![arXiv](https://img.shields.io/badge/arXiv-2505.11718-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.11718)<br>REMOR: Automated Peer Review Generation with LLM Reasoning and Multi-Objective Reinforcement Learning | arXiv '25 | - | - |
| `ScholarPeer` | [![arXiv](https://img.shields.io/badge/arXiv-2601.22638-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.22638)<br>ScholarPeer: A Context-Aware Multi-Agent Framework for Automated Peer Review | arXiv '26 | - | - |
| `ProReviewer` | [![arXiv](https://img.shields.io/badge/arXiv-2606.13349-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.13349)<br>From Passive Generation to Investigation: A Proactive Scientific Peer Review Agent | arXiv '26 | - | - |
| `PeerCheck` | [![arXiv](https://img.shields.io/badge/arXiv-2606.20897-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.20897)<br>PeerCheck: Enhancing LLM-Generated Academic Reviews Towards Human-Level Quality | arXiv '26 | - | - |
| `Local Pre-Screening` | [![arXiv](https://img.shields.io/badge/arXiv-2608.14625-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14625)<br>Local AI pre-screening for human triple-blind peer review in health sciences | arXiv '26 | - | - |
| `ReVoicer` | [![arXiv](https://img.shields.io/badge/arXiv-2608.00299-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.00299)<br>ReVoicer: Conversational Voice Annotation for Human-Centered, LLM-Assisted Peer Review | arXiv '26 | - | - |
| `ActReview` | [![arXiv](https://img.shields.io/badge/arXiv-2609.09076-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.09076)<br>ActReview: Rebuttal-Guided Training Data and Rubric Rewards for Actionable Peer Review Generation | arXiv '26 | - | - |
| `PaperDoctor` | [![arXiv](https://img.shields.io/badge/arXiv-2609.16995-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.16995)<br>PaperDoctor: Evidence-Grounded and Actionable Feedback for Scientific Papers in Progress | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/QinghongLin/paperdoctor)](https://github.com/QinghongLin/paperdoctor) |
||

### Meta-Review & Reviewer Matching

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `Metag` | [![arXiv](https://img.shields.io/badge/arXiv-2608.20488-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.20488)<br>Metag: A dataset to build agentic meta-reviewing capabilities | arXiv '26 | - | - |
||
| `AgentReview` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2024.emnlp-main.70/)<br>AgentReview: Exploring Peer Review Dynamics with LLM Agents | EMNLP '24 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://agentreview.github.io/) | [![GitHub](https://img.shields.io/github/stars/Ahren09/AgentReview)](https://github.com/Ahren09/AgentReview) |
| `Meta-Review LLMs` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.naacl-long.395/)<br>Meta-Review LLMs | NAACL '25 | - | - |
| `RATE` | [![arXiv](https://img.shields.io/badge/arXiv-2601.19637-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.19637)<br>RATE: Reviewer Profiling and Annotation-free Training for Expertise Ranking in Peer Review Systems | arXiv '26 | - | - |
| `MERIT` | [![arXiv](https://img.shields.io/badge/arXiv-2605.27865-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.27865)<br>MERIT: Matching Expertise via Rubric-Informed Training for Reviewer Assignment | arXiv '26 | - | - |
||

### Adversarial Attacks & Bias Analysis

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `Raina etal` | [![arXiv](https://img.shields.io/badge/arXiv-2402.14016-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2402.14016)<br>Raina etal | EMNLP '24 | - | - |
| `AI Review Lottery` | [![arXiv](https://img.shields.io/badge/arXiv-2405.02150-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2405.02150)<br>The AI Review Lottery: Widespread AI-Assisted Peer Reviews Boost Paper Scores and Acceptance Rates | arXiv '24 | - | - |
| `Ye etal` | [![arXiv](https://img.shields.io/badge/arXiv-2412.01708-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2412.01708)<br>Ye etal | arXiv '24 | - | - |
| `Breaking the Reviewer` | [![arXiv](https://img.shields.io/badge/arXiv-2506.11113-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2506.11113)<br>Breaking the Reviewer: Assessing the Vulnerability of Large Language Models in Automated Peer Review Under Textual Adversarial Attacks | arXiv '25 | - | - |
| `LLM Reviewer Bias` | [![arXiv](https://img.shields.io/badge/arXiv-2509.09912-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.09912)<br>LLM Reviewer Bias | arXiv '25 | - | - |
| `Prompt Injection` | [![arXiv](https://img.shields.io/badge/arXiv-2509.10248-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.10248)<br>Prompt Injection Attacks on LLM Generated Reviews of Scientific Publications | arXiv '25 | - | - |
| `Sahoo etal` | [![arXiv](https://img.shields.io/badge/arXiv-2512.10449-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.10449)<br>Sahoo etal | arXiv '25 | - | - |
| `Zhou etal` | [![arXiv](https://img.shields.io/badge/arXiv-2511.01287-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.01287)<br>Zhou etal | arXiv '25 | - | - |
| `Presentation Gaming` | [![arXiv](https://img.shields.io/badge/arXiv-2606.13044-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.13044)<br>No Hidden Prompts Needed! You Can Game AI Peer Review with Presentation-Only Revisions | arXiv '26 | - | - |
| `LLMs Favor LLMs?` | [![arXiv](https://img.shields.io/badge/arXiv-2601.20920-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.20920)<br>Do LLMs Favor LLMs? Quantifying Interaction Effects in Peer Review | arXiv '26 | - | - |
| `Gaming AI Reviews` | [![arXiv](https://img.shields.io/badge/arXiv-2606.10159-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.10159)<br>Gaming AI-Assisted Peer Reviews Poses New Risks to the Scientific Community | arXiv '26 | - | - |
| `Phantom Refs` | [![arXiv](https://img.shields.io/badge/arXiv-2607.00738-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.00738)<br>Phantom References: Hallucinated Citations That Survive Peer Review at Top-Tier Conferences | arXiv '26 | - | - |
| `Rhetorical Reward-Hacking` | [![arXiv](https://img.shields.io/badge/arXiv-2608.08975-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.08975)<br>How Can Rhetoric Reward-Hack AI Reviewers? Dissecting Rhetorical Sensitivity in AI-Based Peer Review | arXiv '26 | - | - |
| `SCOPE-Fuzzer` | [![arXiv](https://img.shields.io/badge/arXiv-2609.37097-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.37097)<br>Breaking the Illusion of Review Reliability under Static Evaluation: SCOPE Fuzzing for LLM-based Scientific Reviewers | arXiv '26 | - | - |
||

### Detection & Policy

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `AI Detection` | [![arXiv](https://img.shields.io/badge/arXiv-2502.19614-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.19614)<br>Is Your Paper Being Reviewed by an LLM? Benchmarking AI Text Detection in Peer Review | arXiv '25 | - | - |
| `AI Use Rejects` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/d41586-026-00893-2)<br>Major Conference Catches Illicit AI Use — and Rejects Hundreds of Papers | Nature '26 | - | - |
| `Nature AI Survey` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/d41586-025-04066-5)<br>More than Half of Researchers Now Use AI for Peer Review | Nature '26 | - | - |
| `Policy Enforcement` | [![arXiv](https://img.shields.io/badge/arXiv-2603.20450-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.20450)<br>Policy Enforcement | arXiv '26 | - | - |
| `Reviewer Feedback` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://doi.org/10.1145/3772318.3791431)<br>What Happens When Reviewers Receive AI Feedback in Their Reviews? | CHI '26 | - | - |
| `Let Papers Flow` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://doi.org/10.20944/preprints202604.0797.v1)<br>Let Papers Flow: AI Conferences Should Embrace Submission Explosion via Autonomous Review Pipelines | Preprints '26 | - | - |
| `AAAI-26 Pilot` | [![arXiv](https://img.shields.io/badge/arXiv-2604.13940-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.13940)<br>AI-Assisted Peer Review at Scale: The AAAI-26 AI Review Pilot | arXiv '26 | - | - |
| `Reviewer AI Policies` | [![arXiv](https://img.shields.io/badge/arXiv-2608.03581-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.03581)<br>AI-Assisted Peer Review Across Research Communities: From Reviewer AI Policies to LLM Review Quality | arXiv '26 | - | - |
| `ICML LLM Policy Study` | [![arXiv](https://img.shields.io/badge/arXiv-2609.19420-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.19420)<br>Use and Effects of LLMs in Peer Review: A Randomized Experiment and Survey at ICML 2026 | arXiv '26 | - | - |
||

### Review Consistency and Bias Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `PremiseCheck` | [![arXiv](https://img.shields.io/badge/arXiv-2610.21046-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.21046)<br>PremiseCheck: Efficient Fact-Checking of Human and AI Peer Reviews | arXiv '26 | [Project](https://openlair.github.io/premisecheck/) | [![GitHub](https://img.shields.io/github/stars/OpenLAIR/PremiseCheck)](https://github.com/OpenLAIR/PremiseCheck) |
| `VERA-RL` | [![arXiv](https://img.shields.io/badge/arXiv-2608.26596-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.26596)<br>Not Just Reason, Not Just Scan: Reinforcement Learning for Proactive Scientific Error Verification over Academic Paper | EMNLP '26 | - | - |
| `Skepthical` | [![arXiv](https://img.shields.io/badge/arXiv-2611.17052-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.17052)<br>Auditing AI peer reviewers: a benchmark on real scientific papers | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/inigozubeldia/skepthical-benchmark)](https://github.com/inigozubeldia/skepthical-benchmark) |
||
| `Review Survey` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.sciencedirect.com/science/article/pii/S1566253525004051)<br>More than Half of Researchers Now Use AI for Peer Review — often Against Guidance | IF '25 | - | - |
| `Stanford Agentic` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://paperreview.ai/tech-overview)<br>Stanford Agentic | Web '25 | - | - |
| `ClaimCheck` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.findings-emnlp.1185/)<br>ClaimCheck: How Grounded are LLM Critiques of Scientific Papers? | EMNLP '25 | - | - |
| `REFUTE` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://huggingface.co/datasets/BGPT-OFFICIAL/refute/blob/main/TECHNICAL_REPORT.md)<br>REFUTE: A Benchmark for Scientific Critique and Epistemic Calibration in Language Models | HF '26 | [Website](https://huggingface.co/datasets/BGPT-OFFICIAL/refute) | - |
| `ReViewGraph` | [![arXiv](https://img.shields.io/badge/arXiv-2511.08317-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.08317)<br>Automatic Paper Reviewing with Heterogeneous Graph Reasoning over LLM-Simulated Reviewer-Author Debates | AAAI '26 | - | - |
| `ReviewAgents` | [![arXiv](https://img.shields.io/badge/arXiv-2503.08506-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.08506)<br>ReviewAgents: Bridging the Gap Between Human and AI-Generated Paper Reviews | arXiv '25 | - | - |
| `ICLR 2025 Study` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s42256-026-01188-x)<br>ICLR 2025 Study | NMI '26 | - | - |
| `AI Reviewer Limits` | [![arXiv](https://img.shields.io/badge/arXiv-2605.20668-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.20668)<br>On the limits and opportunities of AI reviewers: Reviewing the reviews of Nature-family papers with 45 expert scientists | arXiv '26 | - | - |
| `PRISM` | [![arXiv](https://img.shields.io/badge/arXiv-2605.26730-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.26730)<br>PRISM: A Multi-Dimensional Benchmark for Evaluating LLM Peer Reviewers | arXiv '26 | - | - |
| `LLM-Human Alignment` | [![arXiv](https://img.shields.io/badge/arXiv-2608.03659-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.03659)<br>How Closely Do LLM Reviews Align with Human Peer Review? | arXiv '26 | - | - |
| `Epistemic Reliability` | [![arXiv](https://img.shields.io/badge/arXiv-2607.10511-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.10511)<br>Articulate Intuition or Genuine Analysis? Benchmarking Epistemic Reliability in LLM-as-a-Judge Peer Reviews | arXiv '26 | - | - |
| `SurveyReview` | [![arXiv](https://img.shields.io/badge/arXiv-2608.07641-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.07641)<br>SurveyReview: A Reviewer-Aligned Benchmark for Survey Evaluators | arXiv '26 | - | - |
| `Peerify` | [![arXiv](https://img.shields.io/badge/arXiv-2609.25046-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.25046)<br>Peerify: Benchmarking Peer-Review Claim Verification | arXiv '26 | - | - |
| `HalluPeer` | [![arXiv](https://img.shields.io/badge/arXiv-2609.03580-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.03580)<br>HalluPeer: A Taxonomy-driven Benchmark for Detecting Hallucinations in Scientific Peer Reviews | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/Lin-TzuLing/HalluPeer)](https://github.com/Lin-TzuLing/HalluPeer) |
| `Judging a Review by its Cover` | [![arXiv](https://img.shields.io/badge/arXiv-2609.23264-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.23264)<br>Judging a Review by its Cover: A Reliability Analysis of LLM-based Peer Review Evaluation Metrics | arXiv '26 | - | - |
| `Major Revision, Minor Accountability` | [![arXiv](https://img.shields.io/badge/arXiv-2610.31414-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.31414)<br>Major Revision, Minor Accountability: LLMs as Reviewers of Published Articles in Top-Tier Journals | arXiv '26 | - | - |
||



# 7. Rebuttal

### Reviewer Comment Analysis

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `ReviewMT` | [![arXiv](https://img.shields.io/badge/arXiv-2406.05688-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2406.05688)<br>Peer Review as A Multi-Turn and Long-Context Dialogue with Role-Based Interactions | arXiv '24 | - | - |
| `ICLR Rebuttal Study` | [![arXiv](https://img.shields.io/badge/arXiv-2511.15462-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.15462)<br>ICLR Rebuttal Study | arXiv '25 | - | - |
| `RbtAct` | [![arXiv](https://img.shields.io/badge/arXiv-2603.09723-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.09723)<br>RbtAct: Rebuttal as Supervision for Actionable Review Feedback Generation | arXiv '26 | - | - |
| `GoodPoint` | [![arXiv](https://img.shields.io/badge/arXiv-2604.11924-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.11924)<br>GoodPoint: Learning Constructive Scientific Paper Feedback from Author Responses | arXiv '26 | - | - |
||

### Automated Rebuttal Generation

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `ReviewerToo` | [![arXiv](https://img.shields.io/badge/arXiv-2510.08867-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.08867)<br>ReviewerToo: Should AI Join The Program Committee? A Look At The Future of Peer Review | arXiv '25 | - | - |
| `RebuttalAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2601.15715-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.15715)<br>RebuttalAgent: Strategic Persuasion in Academic Rebuttal via Theory of Mind | ICLR '26 | - | [![GitHub](https://img.shields.io/github/stars/Zhitao-He/RebuttalAgent)](https://github.com/Zhitao-He/RebuttalAgent) |
| `Author-in-the-Loop` | [![arXiv](https://img.shields.io/badge/arXiv-2602.11173-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.11173)<br>Author-in-the-Loop Response Generation and Evaluation: Integrating Author Expertise and Intent in Responses to Peer Review | ACL '26 | - | - |
| `DRPG` | [![arXiv](https://img.shields.io/badge/arXiv-2601.18081-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.18081)<br>DRPG: An Agentic Framework for Academic Rebuttal | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/ulab-uiuc/DRPG-RebuttalAgent)](https://github.com/ulab-uiuc/DRPG-RebuttalAgent) |
| `Paper2Rebuttal` | [![arXiv](https://img.shields.io/badge/arXiv-2601.14171-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.14171)<br>Paper2Rebuttal: A Multi-Agent Framework for Transparent Author Response Assistance | arXiv '26 | - | - |
| `Defend` | [![arXiv](https://img.shields.io/badge/arXiv-2603.27360-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.27360)<br>Defend: Automated Rebuttals for Peer Review with Minimal Author Guidance | arXiv '26 | - | - |
||

### Rebuttal Effectiveness Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `Re$^2$` | [![arXiv](https://img.shields.io/badge/arXiv-2505.07920-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.07920)<br>Re$^2$ | arXiv '25 | - | - |
| `Commitment Checklist` | [![arXiv](https://img.shields.io/badge/arXiv-2603.00003-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.00003)<br>Commitment Checklist: Auditing Author Commitments in Peer Review | arXiv '26 | - | - |
| `Re$^3$Align` | [![arXiv](https://img.shields.io/badge/arXiv-2602.11173-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.11173)<br>Re$^3$Align | ACL '26 | - | - |
| `Rebuttals Move` | [![arXiv](https://img.shields.io/badge/arXiv-2606.22166-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.22166)<br>Rebuttals Move Peer-Review Scores, but Initial-Review Structure Bounds the Movement | arXiv '26 | - | - |
| `Trust AI Reviews` | [![arXiv](https://img.shields.io/badge/arXiv-2605.16623-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.16623)<br>To Trust or Not to Trust: Authors' Response to AI-based Reviews | arXiv '26 | - | - |
| `AppliedScientist` | [![arXiv](https://img.shields.io/badge/arXiv-2609.14738-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.14738)<br>AppliedScientist: Automated Scientific Revision Through Iterative AI Reviewing | arXiv '26 | - | - |
| `Edit-Inducing Questions` | [![arXiv](https://img.shields.io/badge/arXiv-2609.36617-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.36617)<br>Generating Edit-Inducing Questions for AI Research Manuscripts | arXiv '26 | - | - |
||



# 8. Dissemination (Paper2X)

### Paper2Poster

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `P2P` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openreview.net/forum?id=JojyT9niJL)<br>P2P: Automated Paper-to-Poster Generation and Fine-Grained Benchmark | ICLR '26 | - | - |
| `Paper2Poster` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openreview.net/forum?id=p0E74lpRBD)<br>Paper2Poster: Towards Multimodal Poster Automation from Scientific Papers | NeurIPS '25 | - | [![GitHub](https://img.shields.io/github/stars/Paper2Poster/Paper2Poster)](https://github.com/Paper2Poster/Paper2Poster) |
| `PosterForest` | [![arXiv](https://img.shields.io/badge/arXiv-2508.21720-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2508.21720)<br>PosterForest: Hierarchical Multi-Agent Collaboration for Scientific Poster Generation | arXiv '25 | - | - |
| `PosterGen` | [![arXiv](https://img.shields.io/badge/arXiv-2508.17188-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2508.17188)<br>PosterGen: Aesthetic-Aware Multi-Modal Paper-to-Poster Generation via Multi-Agent LLMs | CVPR Findings '26 | [Website](https://y-research-sbu.github.io/PosterGen/) | [![GitHub](https://img.shields.io/github/stars/Y-Research-SBU/PosterGen)](https://github.com/Y-Research-SBU/PosterGen) |
| `APEX` | [![arXiv](https://img.shields.io/badge/arXiv-2601.04794-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.04794)<br>APEX: Academic Poster Editing Agentic Expert | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/Breesiu/APEX)](https://github.com/Breesiu/APEX) |
| `PosterOmni` | [![arXiv](https://img.shields.io/badge/arXiv-2602.12127-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.12127)<br>PosterOmni: Generalized Artistic Poster Creation via Task Distillation and Unified Reward Feedback | arXiv '26 | - | - |
| `Any2Poster` | [![arXiv](https://img.shields.io/badge/arXiv-2606.02915-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.02915)<br>Any2Poster: Any-Source Poster Generation Across Modalities and Domains | arXiv '26 | - | - |
| `PosterMELD` | [![arXiv](https://img.shields.io/badge/arXiv-2608.02218-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.02218)<br>PosterMELD: Multi-Agent Paper-to-Poster Generation for Controllable Design Diversity with Editable Print-Ready Outputs | arXiv '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://imhaojie.github.io/PosterMELD/) | [![GitHub](https://img.shields.io/github/stars/Shannon4Science/PosterMELD)](https://github.com/Shannon4Science/PosterMELD) |
| `PROS` | [![arXiv](https://img.shields.io/badge/arXiv-2609.01813-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.01813)<br>Beyond Instruction-Driven Editing: Source-Grounded Problem Discovery with User-Governed Repair for Scientific Posters | arXiv '26 | - | - |
| `PosterVisor` | [![arXiv](https://img.shields.io/badge/arXiv-2609.17326-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.17326)<br>From Transient Prompts to Persistent Control: Scientific Poster Generation via Recursive Semantic-Geometric Contracts | arXiv '26 | - | - |
||

### Paper2Slides

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `DOC2PPT` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ojs.aaai.org/index.php/AAAI/article/view/19943)<br>DOC2PPT: Automatic Presentation Slides Generation from Scientific Documents | AAAI '22 | - | - |
| `PPTAgent` | [![arXiv](https://img.shields.io/badge/arXiv-2501.03936-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2501.03936)<br>PPTAgent: Generating and Evaluating Presentations Beyond Text-to-Slides | EMNLP '25 | - | [![GitHub](https://img.shields.io/github/stars/icip-cas/PPTAgent)](https://github.com/icip-cas/PPTAgent) |
| `AutoPresent` | [![arXiv](https://img.shields.io/badge/arXiv-2501.00912-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2501.00912)<br>AutoPresent: Designing Structured Visuals from Scratch | CVPR '25 | - | - |
| `Paper2Slides` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/HKUDS/Paper2Slides)<br>Paper2Slides: From Paper to Presentation in One Click | GitHub '25 | - | [![GitHub](https://img.shields.io/github/stars/HKUDS/Paper2Slides)](https://github.com/HKUDS/Paper2Slides) |
| `Auto-Slides` | [![arXiv](https://img.shields.io/badge/arXiv-2509.11062-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.11062)<br>Auto-Slides: An Interactive Multi-Agent System for Creating and Customizing Research Presentations | arXiv '25 | - | - |
| `PASS` | [![arXiv](https://img.shields.io/badge/arXiv-2501.06497-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2501.06497)<br>PASS: Presentation Automation for Slide Generation and Speech | arXiv '25 | - | - |
| `SlideGen` | [![arXiv](https://img.shields.io/badge/arXiv-2512.04529-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.04529)<br>SlideGen: Collaborative Multimodal Agents for Scientific Slide Generation | arXiv '25 | - | - |
| `Talk to Your Slides` | [![arXiv](https://img.shields.io/badge/arXiv-2505.11604-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.11604)<br>Talk to Your Slides: Efficient Slide Editing Agent | arXiv '25 | - | - |
| `SlideTailor` | [![arXiv](https://img.shields.io/badge/arXiv-2512.20292-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.20292)<br>SlideTailor: Personalized Presentation Slide Generation for Scientific Papers | AAAI '26 | - | [![GitHub](https://img.shields.io/github/stars/nusnlp/SlideTailor)](https://github.com/nusnlp/SlideTailor) |
| `DeepPresenter` | [![arXiv](https://img.shields.io/badge/arXiv-2602.22839-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.22839)<br>DeepPresenter: Environment-Grounded Reflection for Agentic Presentation Generation | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/icip-cas/PPTAgent)](https://github.com/icip-cas/PPTAgent) |
| `Office Raccoon` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.sensetime.com/en/news-detail/51170569)<br>Office Raccoon | Web '26 | - | - |
| `X+Slides` | [![arXiv](https://img.shields.io/badge/arXiv-2606.19256-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.19256)<br>X+Slides: Benchmarking Audience-Conditioned Slide Generation | arXiv '26 | - | - |
| `SeaSlides` | [![arXiv](https://img.shields.io/badge/arXiv-2608.03298-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.03298)<br>SeaSlides: Semantic Abstraction Layer for Agentic Slide Generation | arXiv '26 | - | - |
| `SLIDEFORGE` | [![arXiv](https://img.shields.io/badge/arXiv-2609.03109-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.03109)<br>SLIDEFORGE: An LLM Agent for Controllable Editing of Slides as Structured Artifacts | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/UIUC-MONET/SLIDEFORGE)](https://github.com/UIUC-MONET/SLIDEFORGE) |
| `SlideLab` | [![arXiv](https://img.shields.io/badge/arXiv-2609.30294-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.30294)<br>SlideLab: Audience-Centered Scientific Slide Generation and Evaluation | arXiv '26 | - | - |
||

### Paper2Video

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `Preacher` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/Gen-Verse/Paper2Video)<br>Preacher: Paper-to-Video Agentic System | ICCV '25 | - | [![GitHub](https://img.shields.io/github/stars/Gen-Verse/Paper2Video)](https://github.com/Gen-Verse/Paper2Video) |
| `Paper2Video` | [![arXiv](https://img.shields.io/badge/arXiv-2510.05096-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.05096)<br>Paper2Video: Automatic Video Generation from Scientific Papers | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/showlab/Paper2Video)](https://github.com/showlab/Paper2Video) |
| `PresentAgent` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.emnlp-demos.58/)<br>PresentAgent: Multimodal Agent for Presentation Video Generation | EMNLP '25 | - | [![GitHub](https://img.shields.io/github/stars/AIGeeksGroup/PresentAgent)](https://github.com/AIGeeksGroup/PresentAgent) |
| `SlideTailor` | [![arXiv](https://img.shields.io/badge/arXiv-2512.20292-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.20292)<br>SlideTailor: Personalized Presentation Slide Generation for Scientific Papers | AAAI '26 | - | [![GitHub](https://img.shields.io/github/stars/nusnlp/SlideTailor)](https://github.com/nusnlp/SlideTailor) |
| `PresentAgent-2` | [![arXiv](https://img.shields.io/badge/arXiv-2605.11363-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.11363)<br>PresentAgent-2: Towards Generalist Multimodal Presentation Agents | arXiv '26 | - | - |
| `Paper2Video Talks` | [![arXiv](https://img.shields.io/badge/arXiv-2606.28531-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.28531)<br>A Good Talk Does not Look Like a Summary, It Teaches You! Measuring Takeaways from Paper-to-Video Talks | arXiv '26 | - | - |
||

### Paper2Web & Social Media

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `Paper2Web` | [![arXiv](https://img.shields.io/badge/arXiv-2510.15842-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.15842)<br>Paper2Web: Let's Make Your Paper Alive! | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/YuhangChen1/Paper2All)](https://github.com/YuhangChen1/Paper2All) |
| `ResearchStudio-Reel` | [![arXiv](https://img.shields.io/badge/arXiv-2607.04438-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.04438)<br>ResearchStudio-Reel: Automate the Last Mile of Research from Paper to Poster, Video, and Blog | arXiv '26 | - | - |
| `I-WebGenBench` | [![arXiv](https://img.shields.io/badge/arXiv-2606.00750-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.00750)<br>I-WebGenBench: Evaluating Interactivity in LLM-Generated Scientific Web Applications | arXiv '26 | - | - |
| `SciForge` | [![arXiv](https://img.shields.io/badge/arXiv-2607.16038-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.16038)<br>SciForge: An AI-Native, Multimodal Workbench for Scientific Discovery | arXiv '26 | - | - |
||

### Fidelity and Adoption Assessment

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `PPTEval` | [![arXiv](https://img.shields.io/badge/arXiv-2501.03936-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2501.03936)<br>PPTAgent: Generating and Evaluating Presentations Beyond Text-to-Slides | EMNLP '25 | - | [![GitHub](https://img.shields.io/github/stars/icip-cas/PPTAgent)](https://github.com/icip-cas/PPTAgent) |
| `PresentQuiz` | [![arXiv](https://img.shields.io/badge/arXiv-2510.05096-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.05096)<br>Paper2Video: Automatic Video Generation from Scientific Papers | arXiv '25 | - | [![GitHub](https://img.shields.io/github/stars/showlab/Paper2Video)](https://github.com/showlab/Paper2Video) |
| `PresentEval` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://aclanthology.org/2025.emnlp-demos.58/)<br>PresentAgent: Multimodal Agent for Presentation Video Generation | EMNLP '25 | - | [![GitHub](https://img.shields.io/github/stars/AIGeeksGroup/PresentAgent)](https://github.com/AIGeeksGroup/PresentAgent) |
| `Sci. Comm. Correspondence` | [![arXiv](https://img.shields.io/badge/arXiv-2605.05831-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.05831)<br>Unifying Scientific Communication: Fine-Grained Correspondence Across Scientific Media | arXiv '26 | - | - |
||





# 9. End-to-End Systems

### Fully Automated Research Systems

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `Agentic Scientist` | [![arXiv](https://img.shields.io/badge/arXiv-2610.18933-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.18933)<br>The Agentic Scientist: Orchestrating Coding Agents for Automated Scientific (Co-)Discovery | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/SakanaAI/AI-Scientist-v3)](https://github.com/SakanaAI/AI-Scientist-v3) |
| `Gemini Co-Scientist` | [![arXiv](https://img.shields.io/badge/arXiv-2608.26701-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.26701)<br>Accelerating Scientific Research with Gemini in the Real-World | arXiv 2026 | - | - |
| `AutoResearch` | [![arXiv](https://img.shields.io/badge/arXiv-2608.17906-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.17906)<br>AutoResearch: Insight In, Hallucination Out | arXiv 2026 | - | - |
| `Eureka` | [![arXiv](https://img.shields.io/badge/arXiv-2608.19047-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.19047)<br>Eureka: Task-Conditioned Meta-Agent Orchestration for Scientific Discovery | arXiv 2026 | - | - |
| `AutoResearch Diagnosis` | [![arXiv](https://img.shields.io/badge/arXiv-2608.14905-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14905)<br>How Do Agents Fail on AutoResearch: End-to-End Diagnostic Evaluation on 100 Real-World Frontier Research Tasks | arXiv 2026 | - | - |
| `data-to-paper` | [![arXiv](https://img.shields.io/badge/arXiv-2404.17605-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2404.17605)<br>Autonomous LLM-driven research from data to human-verifiable research papers | arXiv '24 | - | [![GitHub](https://img.shields.io/github/stars/Technion-Kishony-lab/data-to-paper)](https://github.com/Technion-Kishony-lab/data-to-paper) |
| `InternAgent-1.5` | [![arXiv](https://img.shields.io/badge/arXiv-2602.08990-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.08990)<br>InternAgent-1.5: A Unified Agentic Framework for Long-Horizon Autonomous Scientific Discovery | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/InternScience/SageAgent)](https://github.com/InternScience/SageAgent) |
||
| `ResearchTown` | [![arXiv](https://img.shields.io/badge/arXiv-2500.00000-b31b1b?style=flat-square&logo=arxiv)](https://proceedings.mlr.press/v267/yu25a.html)<br>ResearchTown: Simulator of Human Research Community | ICML 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://proceedings.mlr.press/v267/yu25a.html) | [![GitHub](https://img.shields.io/github/stars/ulab-uiuc/research-town)](https://github.com/ulab-uiuc/research-town) |
| `Agent Laboratory` | [![arXiv](https://img.shields.io/badge/arXiv-2501.04227-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2501.04227)<br>Agent Laboratory: Using LLM Agents as Research Assistants | arXiv 2025 | - | - |
| `AgentRxiv` | [![arXiv](https://img.shields.io/badge/arXiv-2503.18102-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2503.18102)<br>AgentRxiv: Towards Collaborative Autonomous Research | arXiv 2025 | - | - |
| `ARIS` | [![arXiv](https://img.shields.io/badge/arXiv-2605.03042-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.03042)<br>ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/wanshuiyin/Auto-claude-code-research-in-sleep)](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) |
| `freephdlabor` | [![arXiv](https://img.shields.io/badge/arXiv-2510.15624-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.15624)<br>Build Your Personalized Research Group: A Multiagent Framework for Continual and Interactive Science Automation | arXiv 2025 | - | - |
| `SciMaster` | [![arXiv](https://img.shields.io/badge/arXiv-2507.05241-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2507.05241)<br>SciMaster: Towards General-Purpose Scientific AI Agents | arXiv 2025 | - | [![GitHub](https://img.shields.io/github/stars/sjtu-sai-agents/X-Master)](https://github.com/sjtu-sai-agents/X-Master) |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.nature.com/articles/s41586-026-08420-7)<br>Towards End-to-End Automation of AI Research | Nature 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s41586-026-08420-7) | [![GitHub](https://img.shields.io/github/stars/SakanaAI/AI-Scientist)](https://github.com/SakanaAI/AI-Scientist) |
| `Idea2Story` | [![arXiv](https://img.shields.io/badge/arXiv-2601.20833-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.20833)<br>Idea2Story: An Automated Pipeline for Transforming Research Concepts into Complete Scientific Narratives | arXiv 2026 | - | - |
| `UniScientist` | - | Web 2026 | - | - |
| `ASI-Evolve` | - | GitHub 2026 | - | [![GitHub](https://img.shields.io/github/stars/GAIR-NLP/ASI-Evolve)](https://github.com/GAIR-NLP/ASI-Evolve) |
| `FARS` | - | Web 2026 | - | - |
| `AutoResearchClaw` | - | GitHub 2026 | - | [![GitHub](https://img.shields.io/github/stars/aiming-lab/AutoResearchClaw)](https://github.com/aiming-lab/AutoResearchClaw) |
| `CORAL` | [![arXiv](https://img.shields.io/badge/arXiv-2604.01658-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.01658)<br>CORAL: Towards Autonomous Multi-Agent Evolution for Open-Ended Discovery | COLM '26 | - | [![GitHub](https://img.shields.io/github/stars/Human-Agent-Society/CORAL)](https://github.com/Human-Agent-Society/CORAL) |
| `AutoSOTA` | [![arXiv](https://img.shields.io/badge/arXiv-2604.05550-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.05550)<br>AutoSOTA: An End-to-End Automated Research System for State-of-the-Art AI Model Discovery | arXiv 2026 | - | [![GitHub](https://img.shields.io/github/stars/tsinghua-fib-lab/AutoSOTA)](https://github.com/tsinghua-fib-lab/AutoSOTA) |
| `AiScientist-LH` | [![arXiv](https://img.shields.io/badge/arXiv-2604.13018-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.13018)<br>Toward Autonomous Long-Horizon Engineering for ML Research | EMNLP '26 | - | [![GitHub](https://img.shields.io/github/stars/AweAI-Team/AiScientist)](https://github.com/AweAI-Team/AiScientist) |
| `OpenResearcher (2026)` | [![arXiv](https://img.shields.io/badge/arXiv-2603.20278-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.20278)<br>OpenResearcher: A Fully Open Pipeline for Long-Horizon Deep Research Trajectory Synthesis | EMNLP '26 | - | [![GitHub](https://img.shields.io/github/stars/TIGER-AI-Lab/OpenResearcher)](https://github.com/TIGER-AI-Lab/OpenResearcher) |
| `Aletheia` | [![arXiv](https://img.shields.io/badge/arXiv-2602.10177-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2602.10177)<br>Towards Autonomous Mathematics Research | arXiv 2026 | - | [![GitHub](https://img.shields.io/github/stars/google-deepmind/superhuman)](https://github.com/google-deepmind/superhuman) |
| `AutoSci` | [![arXiv](https://img.shields.io/badge/arXiv-2605.31468-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.31468)<br>AutoSci: A Memory-Centric Agentic System for the Full Scientific Research Lifecycle | arXiv 2026 | [Live platform](https://autosci.pkudair.site/) · [Documentation](https://docs.autosci.pkudair.site/) | [![GitHub](https://img.shields.io/github/stars/PKU-DAIR/AutoSci)](https://github.com/PKU-DAIR/AutoSci)<br>[Paper snapshot (arxiv-v1)](https://github.com/PKU-DAIR/AutoSci/tree/arxiv-v1) |
| `ScientistOne` | [![arXiv](https://img.shields.io/badge/arXiv-2605.26340-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.26340)<br>ScientistOne: Towards Human-Level Autonomous Research via Chain-of-Evidence | arXiv 2026 | - | - |
| `Arbor` | [![arXiv](https://img.shields.io/badge/arXiv-2606.11926-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.11926)<br>Toward Generalist Autonomous Research via Hypothesis-Tree Refinement | arXiv 2026 | - | - |
| `Agon` | [![arXiv](https://img.shields.io/badge/arXiv-2606.24177-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.24177)<br>Agon: An Autonomous Large-Scale Omnidisciplinary Research System Built on Prompt Economy | arXiv 2026 | - | [![GitHub](https://img.shields.io/github/stars/AutoResearch-Factory/Agon)](https://github.com/AutoResearch-Factory/Agon) |
| `ResearchClawBench` | [![arXiv](https://img.shields.io/badge/arXiv-2606.07591-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.07591)<br>ResearchClawBench: A Benchmark for End-to-End Autonomous Scientific Research | arXiv 2026 | - | - |
| `Act as Real Researcher` | [![arXiv](https://img.shields.io/badge/arXiv-2606.07462-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.07462)<br>Act As a Real Researcher: A Suite of Benchmarks Evaluating Frontier LLMs and Agentic Harnesses in Research Lifecycle | arXiv 2026 | - | - |
| `ResearchArena` | [![arXiv](https://img.shields.io/badge/arXiv-2605.19156-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.19156)<br>How Far Are We From True Auto-Research? | arXiv 2026 | - | - |
| `NVAITC AI Sci.` | [![arXiv](https://img.shields.io/badge/arXiv-2607.11084-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.11084)<br>NVAITC AI Scientist: A Governed End-to-End Research System -- A Hypertension GWAS Case Study | arXiv '26 | - | - |
| `DeepResearch Agent Sys.` | [![arXiv](https://img.shields.io/badge/arXiv-2607.27562-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.27562)<br>DeepResearch Agent System | arXiv '26 | - | - |
| `ScienceFlow` | [![arXiv](https://img.shields.io/badge/arXiv-2608.14354-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14354)<br>ScienceFlow: A long-horizon agent for ML research, scientific discovery and beyond | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/science-learner/ScienceFlow)](https://github.com/science-learner/ScienceFlow) |
| `Spark-to-Paper` | [![arXiv](https://img.shields.io/badge/arXiv-2608.11924-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.11924)<br>Spark-to-Paper: End-to-End Research Paper Generation as a Composable Skill | arXiv '26 | - | - |
| `OmniScientist` | [![arXiv](https://img.shields.io/badge/arXiv-2608.13558-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.13558)<br>OmniScientist: An Omni-Modal Omni-Discipline AI Scientist | arXiv '26 | - | - |
| `ScientistTwo` | [![arXiv](https://img.shields.io/badge/arXiv-2609.19644-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.19644)<br>ScientistTwo: Pioneering the Human Knowledge Frontier with Autonomous AI | arXiv '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://scientist-two.github.io/) | - |
| `YouRA` | [![arXiv](https://img.shields.io/badge/arXiv-2610.01097-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.01097)<br>YouRA: A Persistent-State Architecture for Evidence-Traceable Autonomous Research Agents | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/PrayPrey/Your-Research-Agent)](https://github.com/PrayPrey/Your-Research-Agent) |
| `Station (Open-Ended Research)` | [![arXiv](https://img.shields.io/badge/arXiv-2610.08927-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.08927)<br>Can AI Agents Make Open-Ended Scientific Discovery? Evidence from Station | arXiv 2026 | [Agent records](https://dualverse-ai.github.io/station-open-reseach_data/) | [![GitHub](https://img.shields.io/github/stars/dualverse-ai/station-open-reseach)](https://github.com/dualverse-ai/station-open-reseach) |
| `AI Research Teams` | [![arXiv](https://img.shields.io/badge/arXiv-2610.28887-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.28887)<br>Building AI Research Teams for Autonomous Discovery of Linear Attention Architectures | arXiv '26 | - | - |
||

### Domain-Specific Systems

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `Self-Building Labs` | [![arXiv](https://img.shields.io/badge/arXiv-2610.23826-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.23826)<br>Self-Building Labs | arXiv '26 | [Project](https://self-building-labs.github.io/) | - |
| `EvoCast` | [![arXiv](https://img.shields.io/badge/arXiv-2610.04517-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.04517)<br>EvoCast: Reliable Autonomous Research Agents for Iterative Forecasting Architecture Evolution | arXiv '26 | - | [Code](https://github.com/18e0-x/EvoCast) |
| `AutoSR` | [![arXiv](https://img.shields.io/badge/arXiv-2608.16876-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.16876)<br>AutoSR: Automatic Symbolic Regression by Searching Research States | arXiv 2026 | - | [![GitHub](https://img.shields.io/github/stars/AutoResearch-Factory/AutoSR)](https://github.com/AutoResearch-Factory/AutoSR) |
| `The AI Engineer` | [![arXiv](https://img.shields.io/badge/arXiv-2608.21976-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.21976)<br>Closed-loop AI achieves certifiable engineering design | arXiv 2026 | - | - |
| `LongTails` | [![arXiv](https://img.shields.io/badge/arXiv-2611.13872-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.13872)<br>LongTails: Automated Research in Optimization | arXiv '26 | [Project](https://k3nfalt.github.io/longtails/) | [![GitHub](https://img.shields.io/github/stars/k3nfalt/longtails)](https://github.com/k3nfalt/longtails) |
||
| `AlphaFold 3` | [![arXiv](https://img.shields.io/badge/arXiv-2400.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.nature.com/articles/s41586-024-07487-w)<br>Accurate Structure Prediction of Biomolecular Interactions with AlphaFold 3 | Nature 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s41586-024-07487-w) | - |
| `OptimAI` | [![arXiv](https://img.shields.io/badge/arXiv-2504.16918-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2504.16918)<br>OptimAI: Optimization from Natural Language Using LLM-Powered AI Agents | arXiv '25 | - | - |
| `Medical AI Scientist` | [![arXiv](https://img.shields.io/badge/arXiv-2603.28589-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.28589)<br>Towards a Medical AI Scientist | arXiv 2026 | - | - |
| `Cognitive Scientist` | [![arXiv](https://img.shields.io/badge/arXiv-2606.26448-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.26448)<br>Closing the Loop to Discover Psychological Theories with an Automated Cognitive Scientist | arXiv '26 | - | - |
| `Molecular Closed-Loop` | [![arXiv](https://img.shields.io/badge/arXiv-2606.22731-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.22731)<br>Closed-loop Auto Research for Molecular Property Prediction: Discovering and Certifying Generalizable Improvements | arXiv '26 | - | - |
| `Auto Research (Materials)` | [![arXiv](https://img.shields.io/badge/arXiv-2607.17100-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.17100)<br>Auto Research for Materials: Auditable AI-Scientist Workflows with Held-Out Transfer | arXiv '26 | - | - |
| `OmniQEC` | [![arXiv](https://img.shields.io/badge/arXiv-2607.25865-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.25865)<br>OmniQEC: discovering practical quantum error-correcting codes by an AI scientist | arXiv '26 | - | - |
| `AgonAlpha` | [![arXiv](https://img.shields.io/badge/arXiv-2608.11250-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.11250)<br>AgonAlpha: Autonomous Alpha Discovery via Prompt Economy and Scalable Agentic Search | NeurIPS '26 Workshop | - | [![GitHub](https://img.shields.io/github/stars/AutoResearch-Factory/AgonAlpha)](https://github.com/AutoResearch-Factory/AgonAlpha) |
| `Andy` | [![arXiv](https://img.shields.io/badge/arXiv-2608.15052-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.15052)<br>Andy: A Mathematical Agent for Rigorous Proof and Autonomous Research | arXiv '26 | - | - |
| `BaT` | [![arXiv](https://img.shields.io/badge/arXiv-2608.16211-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.16211)<br>BaT: Towards Self-Evolving Medical Research Agent with Stage Rubrics | arXiv '26 | - | - |
| `Agentic Sci. Community` | [![arXiv](https://img.shields.io/badge/arXiv-2607.12122-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.12122)<br>An Agentic AI Scientific Community for Automated Neural Operator Discovery | arXiv '26 | - | - |
| `WARA` | [![arXiv](https://img.shields.io/badge/arXiv-2608.14573-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14573)<br>[WARA: Toward Automated Wireless Optimization Research with Closed-Loop LLM Agents](https://doi.org/10.1109/OJCOMS.2026.3745043)<br>[Conference version](https://arxiv.org/abs/2607.19822) | IEEE OJ-COMS '26 | - | [![GitHub](https://img.shields.io/github/stars/guoyuan-dotcom/WARA_CUHKSZ)](https://github.com/guoyuan-dotcom/WARA_CUHKSZ) |
| `Trustworthy Wireless AutoResearch` | [![arXiv](https://img.shields.io/badge/arXiv-2609.06174-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.06174)<br>Exploiting LLM Agents for Trustworthy AutoResearch in Wireless Communications | arXiv '26 | - | [Supporting research artifacts](https://github.com/guoyuan-dotcom/TrustworthyWirelessAutoResearch) |
| `Station (Mathematics)` | [![arXiv](https://img.shields.io/badge/arXiv-2608.23691-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.23691)<br>Autonomous Mathematical Discovery in an Open-World Multi-Agent Environment | arXiv 2026 | [Project](https://dualverse.ai/station/) · [Agent records and proofs](https://dualverse-ai.github.io/station_data_v2/) | [![GitHub](https://img.shields.io/github/stars/dualverse-ai/station)](https://github.com/dualverse-ai/station) |
| `DEScover` | [![arXiv](https://img.shields.io/badge/arXiv-2610.29850-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.29850)<br>Automated Discovery of Physically Interpretable Subgrid Length Scales for Detached Eddy Simulation via Agentic AI | arXiv '26 | - | [Implementation artifacts](https://github.com/iDesign-Lab/DEScover) |
| `AI-greement` | [![arXiv](https://img.shields.io/badge/arXiv-2610.30114-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.30114)<br>The End of Consensus Research? | arXiv '26 | - | - |
| `Lehmer Discovery Loop` | [![arXiv](https://img.shields.io/badge/arXiv-2610.30277-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.30277)<br>Breaking the high-degree barrier in Lehmer's problem with a human-AI discovery loop | arXiv '26 | - | - |
| `QuantumMatterExplorer` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32001-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32001)<br>QuantumMatterExplorer: An Autonomous Agent for the Discovery of Quantum Many-Body Phases of Matter | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/jwnys/quantum_matter_explorer)](https://github.com/jwnys/quantum_matter_explorer) |
| `Instrument Tuning Agent` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32370-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32370)<br>Adaptive Control of Scientific Instruments with Nonstationary Responses through Multimodal Agents | arXiv '26 | - | - |
||

### Evolutionary & Self-Improving Systems

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `Epi` | [![arXiv](https://img.shields.io/badge/arXiv-2610.24944-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.24944)<br>Epi: Towards a Persistent, Self-Improving Agent for Autonomous Research | arXiv '26 | [Project](https://bakeai.inc/research/articles/epi/) | [Results](https://github.com/BakeLab/Epi-results) |
| `MELD` | [![arXiv](https://img.shields.io/badge/arXiv-2610.24454-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.24454)<br>MELD: Recursive Self-Improvement via Hierarchical Coordination for Multi-Agent Scientific Discovery | arXiv '26 | - | - |
| `DiscoveryRSI` | [![arXiv](https://img.shields.io/badge/arXiv-2610.23839-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.23839)<br>DiscoveryRSI: Recursively Learning to Discover Valuable Hypotheses | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/Gen-Verse/DiscoveryRSI)](https://github.com/Gen-Verse/DiscoveryRSI) |
| `Scaling Discovery` | [![arXiv](https://img.shields.io/badge/arXiv-2610.20563-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.20563)<br>Scaling Discovery Requires Forgetting | arXiv '26 | - | - |
| `AReaL-RSI` | [![arXiv](https://img.shields.io/badge/arXiv-2610.18083-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.18083)<br>AReaL-RSI: Adaptive Scaling and Coordination of Recursive Self-Improvement | arXiv '26 | - | - |
| `HarnessTTT` | [![arXiv](https://img.shields.io/badge/arXiv-2610.17370-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.17370)<br>HarnessTTT: Learn to Optimize Harness at Test-Time for Scientific Discovery | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/skydiscover-ai/skydiscover)](https://github.com/skydiscover-ai/skydiscover) |
| `Triage-PiEvo` | [![arXiv](https://img.shields.io/badge/arXiv-2610.14683-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.14683)<br>Triage-PiEvo: Evidence Admission for Principle-Evolving Scientific Agents | arXiv '26 | - | - |
| `JANUS` | [![arXiv](https://img.shields.io/badge/arXiv-2610.13194-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.13194)<br>JANUS: Enhancing Long-Horizon Autonomous Research with Co-Evolving World Models | arXiv '26 | [Project](https://github.com/bilemond/JANUS) | - |
| `DeepScientist` | [![arXiv](https://img.shields.io/badge/arXiv-2509.26603-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.26603)<br>DeepScientist: Advancing Frontier-Pushing Scientific Findings Progressively | ICLR '26 | - | [![GitHub](https://img.shields.io/github/stars/ResearAI/DeepScientist)](https://github.com/ResearAI/DeepScientist) |
| `NanoResearch` | [![arXiv](https://img.shields.io/badge/arXiv-2605.10813-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.10813)<br>NanoResearch: Co-Evolving Skills, Memory, and Policy for Personalized Research Automation | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/OpenRaiser/NanoResearch)](https://github.com/OpenRaiser/NanoResearch) |
| `Continual AutoResearch` | [![arXiv](https://img.shields.io/badge/arXiv-2611.05108-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.05108)<br>From AutoResearch to Continual AutoResearch: Do Agents Learn Across Tasks? | arXiv '26 | - | - |
| `SciMARS` | [![arXiv](https://img.shields.io/badge/arXiv-2611.12552-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.12552)<br>SciMARS: Multi-Agent Recursive Self-Improvement for Closed-Loop Scientific Discovery | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/WeiminWu2000/SciMARS)](https://github.com/WeiminWu2000/SciMARS) |
||
| `ShinkaEvolve` | [![arXiv](https://img.shields.io/badge/arXiv-2509.19349-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.19349)<br>ShinkaEvolve: Towards Open-Ended and Sample-Efficient Program Evolution | ICLR '26 | - | [![GitHub](https://img.shields.io/github/stars/SakanaAI/ShinkaEvolve)](https://github.com/SakanaAI/ShinkaEvolve) |
| `Darwin Godel Machine` | [![arXiv](https://img.shields.io/badge/arXiv-2505.22954-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.22954)<br>Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents | arXiv 2025 | - | [![GitHub](https://img.shields.io/github/stars/jennyzzt/dgm)](https://github.com/jennyzzt/dgm) |
| `EvoMaster` | [![arXiv](https://img.shields.io/badge/arXiv-2604.17406-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.17406)<br>EvoMaster: A Foundational Evolving Agent Framework for Agentic Science at Scale | arXiv 2026 | - | - |
| `Self-Driving Lab` | [![arXiv](https://img.shields.io/badge/arXiv-2607.04508-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.04508)<br>Compressing the Validation Bottleneck: An Agentic Self-Driving Lab for Scientific Discovery | arXiv '26 | - | - |
| `Meta-Reflection` | [![arXiv](https://img.shields.io/badge/arXiv-2607.01131-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.01131)<br>Autonomous Scientific Discovery via Iterative Meta-Reflection | arXiv '26 | - | - |
| `Project2Task` | [![arXiv](https://img.shields.io/badge/arXiv-2608.05225-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.05225)<br>Project2Task: Graph-Guided Project-Level Planning for Autonomous Research | arXiv '26 | - | - |
| `Adaptive Inquiry` | [![arXiv](https://img.shields.io/badge/arXiv-2608.02143-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.02143)<br>Beyond Solution-Centric Search: Adaptive Inquiry and Knowledge Revision for Autonomous ML Engineering | arXiv '26 | - | - |
| `CausalSmith` | [![arXiv](https://img.shields.io/badge/arXiv-2607.22511-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.22511)<br>CausalSmith: A Formally Grounded, Self-Improving Agentic Framework for Automated Research in Causal Inference | arXiv '26 | [Website](https://causalsmith.org/)<br>Data: [Hugging Face](https://huggingface.co/datasets/jytan12/causalsmith-runs)<br>Models: [Hugging Face](https://huggingface.co/jytan12/causalean-retrieval) | [![GitHub](https://img.shields.io/github/stars/Jiyuan-Tan/CausalSmith)](https://github.com/Jiyuan-Tan/CausalSmith) |
| `World-Model Scaling` | [![arXiv](https://img.shields.io/badge/arXiv-2608.12564-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.12564)<br>Scaling Automatic Research Agents via World Models | arXiv '26 | - | - |
| `Research Preference Models` | [![arXiv](https://img.shields.io/badge/arXiv-2608.13940-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.13940)<br>AI Research Preference Models | arXiv '26 | - | - |
| `AIDE2` | [![arXiv](https://img.shields.io/badge/arXiv-2609.26457-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.26457)<br>Recursive self-improvement of AI research agents | arXiv '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.weco.ai/blog/first-evidence-of-recursive-self-improvement) | - |
| `RSI-Master` | [![arXiv](https://img.shields.io/badge/arXiv-2609.35561-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.35561)<br>RSI-Master: Structuring Experiments to Guide Autonomous Model Improvement | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/DorothyDUUU/RSI-Master)](https://github.com/DorothyDUUU/RSI-Master) |
| `AIM` | [![arXiv](https://img.shields.io/badge/arXiv-2609.38445-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.38445)<br>AIM: Agentic Idea Management for Automated Research | arXiv '26 | - | - |
| `SpecEvo` | [![arXiv](https://img.shields.io/badge/arXiv-2610.28706-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.28706)<br>SpecEvo: Speculative Evolution with Large Language Models for Cost-Efficient Scientific Discovery | arXiv '26 | [Evaluation details](https://github.com/langkhachhoha/SpecEvo/blob/main/docs/RESULTS.md)<br>[Reproduction guide](https://github.com/langkhachhoha/SpecEvo/blob/main/docs/REPRODUCING.md) | [![GitHub](https://img.shields.io/github/stars/langkhachhoha/SpecEvo)](https://github.com/langkhachhoha/SpecEvo) |
| `ExpEvolve` | [![arXiv](https://img.shields.io/badge/arXiv-2610.29303-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.29303)<br>ExpEvolve: Structuring and Reusing Experience for Open-Ended Discovery | arXiv '26 | - | - |
| `ADAPT for Science` | [![arXiv](https://img.shields.io/badge/arXiv-2610.30851-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.30851)<br>ADAPT for Science: A Multi-Agent System for Self-Evolving Scientific Optimization | arXiv '26 | - | - |
| `TTME` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32046-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32046)<br>Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery? | arXiv '26 | - | [Repository (release unverified)](https://github.com/yepengliu/TTME) |
||

### Research Platforms & Infrastructure

> In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| `Research World Models` | [![arXiv](https://img.shields.io/badge/arXiv-2610.12235-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.12235)<br>Language Models as AI Research World Models | arXiv '26 | - | - |
| `Runtime AI Scientist` | [![arXiv](https://img.shields.io/badge/arXiv-2610.00980-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.00980)<br>Can AI Scientists Coordinate at Runtime? | arXiv '26 | [Project](https://systemind-team.github.io/Runtime-AI-Scientist/) | [Code](https://github.com/systemind-team/Runtime-AI-Scientist) |
| `Symposium` | [![arXiv](https://img.shields.io/badge/arXiv-2608.19511-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.19511)<br>Symposium: Trust via Auditable Records for Communities of AI Scientist Agents | arXiv 2026 | - | - |
| `K-Dense BYOK` | [![arXiv](https://img.shields.io/badge/arXiv-2610.00074-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.00074)<br>K-Dense BYOK: An Open-Source AI Research Assistant That Runs Locally and Keeps a Hash-Chained Lab Notebook | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/K-Dense-AI/k-dense-byok)](https://github.com/K-Dense-AI/k-dense-byok) |
| `Scientist World` | [![arXiv](https://img.shields.io/badge/arXiv-2611.08478-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2611.08478)<br>Scientist World: Grow a Research World for AI-Scientists | arXiv '26 | - | - |
||
| `Towards an AI co-scientist` | [![arXiv](https://img.shields.io/badge/arXiv-2502.18864-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.18864)<br>Towards an AI co-scientist | arXiv 2025 | - | - |
| `PiFlow` | [![arXiv](https://img.shields.io/badge/arXiv-2505.15047-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.15047)<br>PiFlow: Principle-aware Scientific Discovery with Multi-Agent Collaboration | arXiv 2025 | - | - |
| `Station` | [![arXiv](https://img.shields.io/badge/arXiv-2511.06309-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.06309)<br>The Station: An Open-World Environment for AI-Driven Discovery | arXiv 2025 | [Agent records](https://dualverse-ai.github.io/station_data/) | [![GitHub](https://img.shields.io/github/stars/dualverse-ai/station)](https://github.com/dualverse-ai/station) |
| `LabClaw` | - | Web 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.technologyreview.com/2026/03/20/1134438/openai-is-throwing-everything-into-building-a-fully-automated-researcher)<br>OpenAI Is Throwing Everything into Building a Fully Automated Researcher | MIT TR 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.technologyreview.com/2026/03/20/1134438/openai-is-throwing-everything-into-building-a-fully-automated-researcher) | - |
| `XScientist` | [![arXiv](https://img.shields.io/badge/arXiv-2607.12301-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.12301)<br>XScientist: A Git-Like Research Protocol for Long-Running Autonomous Scientific Discovery | arXiv '26 | - | - |
| `Auditable Records` | [![arXiv](https://img.shields.io/badge/arXiv-2608.05235-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.05235)<br>From Trajectories to Evidence: Auditable Experimental Records for Industrial Research Agents | arXiv '26 | - | - |
| `PEARL` | [![arXiv](https://img.shields.io/badge/arXiv-2607.17917-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.17917)<br>PEARL: Auditable Repair for Scientific Reasoning Graph Extraction | arXiv '26 | - | - |
| `IdeaTrail` | [![arXiv](https://img.shields.io/badge/arXiv-2607.10144-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.10144)<br>IdeaTrail: Full-Process Agent Trajectories for Scientific Ideation | arXiv '26 | - | - |
| `EviGraph` | [![arXiv](https://img.shields.io/badge/arXiv-2608.04738-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.04738)<br>EviGraph: Evidence-Guided Autonomous Research Agents | arXiv '26 | - | - |
| `Discovery Environments` | [![arXiv](https://img.shields.io/badge/arXiv-2607.28990-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.28990)<br>Scaling Scientific Discovery Environments for Turn-Level Agentic RL | arXiv '26 | - | - |
| `Quantum Theorem Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2607.21533-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.21533)<br>Benchmarking Agents for Proving Theorems in Quantum Algorithms and Quantum Information | arXiv '26 | - | - |
| `SciDiscovery Readiness` | [![arXiv](https://img.shields.io/badge/arXiv-2607.11079-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.11079)<br>Are LLMs Ready for Scientific Discovery? A Capability-Oriented Benchmark for AI Scientists | arXiv '26 | - | - |
| `ARAC` | [![arXiv](https://img.shields.io/badge/arXiv-2608.12788-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.12788)<br>ARAC: Benchmarking Auto-Research's Alignment and Completeness on End-to-End Researchs | arXiv '26 | - | - |
| `Beyond Final Scores` | [![arXiv](https://img.shields.io/badge/arXiv-2608.13417-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.13417)<br>Beyond Final Scores: A Systematic Evaluation of Agents for Long-Horizon AI Research and Development | arXiv '26 | - | - |
| `Replication Training` | [![arXiv](https://img.shields.io/badge/arXiv-2608.13331-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.13331)<br>Training AI Scientists to Replicate Research | arXiv '26 | - | - |
| `Rubric Meta-Eval` | [![arXiv](https://img.shields.io/badge/arXiv-2607.12835-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.12835)<br>Can LLMs Write Reliable Rubrics? A Meta-Evaluation for Experiment Reproduction | arXiv '26 | - | - |
| `Fast-Moving Domains` | [![arXiv](https://img.shields.io/badge/arXiv-2608.03569-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.03569)<br>Adversarial Fast-Moving Real-World Domains as Test Beds for Benchmarking AI Scientist Capabilities | arXiv '26 | - | - |
| `AutoWorldModel-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2608.11216-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.11216)<br>AutoWorldModel-Bench: A State-Centric Benchmark for Automated World-Model Research | arXiv '26 | - | - |
| `Scientific Memory` | [![arXiv](https://img.shields.io/badge/arXiv-2607.16848-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.16848)<br>Beyond Memory Leaderboards: Evaluating Scientific Memory as Budgeted Context Restoration | arXiv '26 | - | - |
| `SciHazard` | [![arXiv](https://img.shields.io/badge/arXiv-2607.18665-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.18665)<br>SciHazard: A Benchmark for Measuring Scientific Safety Risks with Decomposed Harm Scoring | arXiv '26 | - | - |
| `Science Edge Eval.` | [![arXiv](https://img.shields.io/badge/arXiv-2608.06931-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.06931)<br>Science Edge Evaluation: SEE the Missing Step Toward Real Scientific Discovery | arXiv '26 | - | - |
| `Dr. Claw` | [![arXiv](https://img.shields.io/badge/arXiv-2609.00365-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.00365)<br>Dr. Claw: An AI Scientist Workspace for Vibe Research | EMNLP '26 | [Project](https://openlair.github.io/dr-claw/) | [![GitHub](https://img.shields.io/github/stars/OpenLAIR/dr-claw)](https://github.com/OpenLAIR/dr-claw) |
| `ScienceIDE` | [![arXiv](https://img.shields.io/badge/arXiv-2609.19134-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.19134)<br>ScienceIDE: Turning World's Scientific Codebase into Agent Learnable Environments | arXiv '26 | - | [![GitHub](https://img.shields.io/github/stars/aitofound/ScienceIDE)](https://github.com/aitofound/ScienceIDE) |
| `RIDAR` | [![arXiv](https://img.shields.io/badge/arXiv-2610.31372-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.31372)<br>RIDAR: Safeguarding Research Integrity in Autonomous Research Agents via Automated Detection and Runtime Intervention | arXiv '26 | [Dataset](https://huggingface.co/datasets/THU-KEG/RIDAR) | [![GitHub](https://img.shields.io/github/stars/THU-KEG/RIDAR)](https://github.com/THU-KEG/RIDAR) |
| `POSEIDON` | [![arXiv](https://img.shields.io/badge/arXiv-2610.32448-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.32448)<br>POSEIDON: Scaling Training Environments for Scientific Agents from Code Repositories | arXiv '26 | - | - |
| `OpenScience` | [OpenScience](https://github.com/synthetic-sciences/openscience)<br>Research workbench for planning studies, reviewing literature, running experiments and writing reports | Software | - | [![GitHub](https://img.shields.io/github/stars/synthetic-sciences/openscience)](https://github.com/synthetic-sciences/openscience) |
||


# 10. Societal & Critical Perspectives

> :timer_clock: In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.18508-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.18508)<br>Science Done on a Machine by a Machine: AI Agents in Computational Chemistry | arXiv 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.26016-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.26016)<br>Bayesian Optimization for Self-Driving Materials Laboratories: From Algorithms to Physics-Informed Workflows | arXiv 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.22124-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.22124)<br>LLM assisted writing deserves empirical evaluation | arXiv 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.22133-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.22133)<br>A Metric with Positive Sectional Curvature on $S^2\times S^3$ | arXiv 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.15515-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.15515)<br>Weak-Type Bounds for Convolution on the Boolean Hypercube | arXiv 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.17970-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.17970)<br>Quo Vadis? Scientific Discovery in the Age of Artificial Intelligence | Theory of Science | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.19437-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.19437)<br>Are LLMs becoming similarly creative? Evidence from three years of models | arXiv 2026 | - | - |
||
| - | [![arXiv](https://img.shields.io/badge/arXiv-2500.00000-b31b1b?style=flat-square&logo=arxiv)](https://pubsonline.informs.org/doi/10.1287/orsc.2023.1745)<br>Navigating the Jagged Technological Frontier | Org. Sci. 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://pubsonline.informs.org/doi/10.1287/orsc.2023.1745) | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2500.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.sciencedirect.com/science/article/pii/S2590291124003139)<br>Reassessing Academic Integrity in the Age of AI | SSH Open 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.sciencedirect.com/science/article/pii/S2590291124003139) | - |
| `The AI Deskilling Paradox` | [![arXiv](https://img.shields.io/badge/arXiv-2500.00000-b31b1b?style=flat-square&logo=arxiv)](https://cacm.acm.org/opinion/the-ai-deskilling-paradox/)<br>The AI Deskilling Paradox | CACM 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://cacm.acm.org/opinion/the-ai-deskilling-paradox/) | - |
| `Hidden Pitfalls of AI Scientist Systems` | [![arXiv](https://img.shields.io/badge/arXiv-2509.08713-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2509.08713)<br>The More You Automate, the Less You See: Hidden Pitfalls of AI Scientist Systems | arXiv 2025 | - | - |
| `Rethinking Science in the Age of AI` | [![arXiv](https://img.shields.io/badge/arXiv-2511.10524-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.10524)<br>Rethinking Science in the Age of Artificial Intelligence | arXiv 2025 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2500.00000-b31b1b?style=flat-square&logo=arxiv)](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/)<br>Measuring AI Ability to Complete Long Tasks | METR 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2512.08296-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2512.08296)<br>Towards a Science of Scaling Agent Systems | arXiv 2025 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.nature.com/articles/s41586-025-08681-8)<br>Artificial Intelligence Tools Expand Scientists' Impact but Contract Science's Focus | Nature 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s41586-025-08681-8) | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.cell.com/patterns/fulltext/S2666-3899(25)<br>AI for Scientific Discovery is a Social Problem | Patterns 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.cell.com/patterns/fulltext/S2666-3899(25) | - |
| `Research Integrity in the Age of AI` | [![arXiv](https://img.shields.io/badge/arXiv-2601.05574-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.05574)<br>Research Integrity and Academic Authority in the Age of Artificial Intelligence: From Discovery to Curation? | arXiv 2026 | - | - |
| `SciSciGPT` | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.nature.com/articles/s43588-026-00784-z)<br>SciSciGPT: Advancing Human-AI Collaboration in the Science of Science | Nature CS 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/s43588-026-00784-z) | - |
| `SimStep` | [![arXiv](https://img.shields.io/badge/arXiv-2507.09664-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2507.09664)<br>SimStep: Chain-of-Abstractions for Incremental Specification and Debugging of AI-Generated Interactive Simulations | arXiv 2025 | - | - |
| `ConvoLearn` | [![arXiv](https://img.shields.io/badge/arXiv-2601.08950-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2601.08950)<br>ConvoLearn: A Learning Sciences Grounded Dataset for Fine-Tuning Dialogic AI Tutors | arXiv 2026 | - | - |
| `AFIM: Academic Fraud Inclination Metric` | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.alexalemi.com/arxiv-metric/docs.html)<br>AFIM: Academic Fraud Inclination Metric | Web 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.alexalemi.com/arxiv-metric/docs.html) | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2603.03338-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.03338)<br>AI Researchers' Views on Automating AI R\&D and Intelligence Explosions | arXiv 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.nature.com/articles/d41586-026-01551-x)<br>AI Scientists Are Changing Research | Nature 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.nature.com/articles/d41586-026-01551-x) | - |
| `Learning by Creating (Talk)` | [![arXiv](https://img.shields.io/badge/arXiv-2600.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.youtube.com/watch?v=iOyaj5u0-DY)<br>Learning by Creating: A Human-Centered Vision for AI in Education | Talk 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.youtube.com/watch?v=iOyaj5u0-DY) | - |
| `AI Sci. No Reasoning` | [![arXiv](https://img.shields.io/badge/arXiv-2604.18805-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2604.18805)<br>AI scientists produce results without reasoning scientifically | arXiv 2026 | - | - |
| `Not Built for Autonomy` | [![arXiv](https://img.shields.io/badge/arXiv-2605.08956-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.08956)<br>Agentic AI Scientists Are Not Built For Autonomous Scientific Discovery | arXiv 2026 | - | - |
| `Workflow != Closure` | [![arXiv](https://img.shields.io/badge/arXiv-2605.26200-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.26200)<br>Workflow Closure Is Not Scientific Closure in Auto-Research Systems | arXiv 2026 | - | - |
| `PseudoBench` | [![arXiv](https://img.shields.io/badge/arXiv-2606.18060-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2606.18060)<br>PseudoBench: Measuring How Agentic Auto-Research Fuels Pseudoscience | arXiv 2026 | - | - |
| `SciIntegrity-Bench` | [![arXiv](https://img.shields.io/badge/arXiv-2605.10246-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2605.10246)<br>SciIntegrity-Bench: A Benchmark for Evaluating Academic Integrity in AI Scientist Systems | arXiv 2026 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.02505-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.02505)<br>Abduction Without a Body? Representational Grounding and the Abduction Loop for Scientific Hypothesis Generation | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.04170-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.04170)<br>Visualizing Graph-to-Answer Mechanism Recovery in Materials-Science Hypothesis Generation | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.11121-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.11121)<br>Generative AI use in Statistical Research: A Literature Review and Code Generation Case Study | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2607.25672-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.25672)<br>AI's Capability in Assisting Scientific Research in Physics, Astrophysics, and Cosmology I: Literature Review | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2607.26670-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.26670)<br>Scientific Knowledge Discovery in the Age of Large Language Models | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2607.20891-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.20891)<br>Is Deep Research Reliable? Misleading Knowledge Induces False Conclusions | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.01913-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.01913)<br>Diagnosing Search Behavior and Failure Modes in Long-Horizon Search Agents | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.14075-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14075)<br>A Pathway to General-Purpose Scientific AI: Multimodal Comprehension of Scientific Images | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.14667-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14667)<br>Position: AI Agents in Scientific Teams Should Be Studied as Human-Agent Systems | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.14407-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.14407)<br>The Past and Future of AI Scientists | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2607.24647-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.24647)<br>Efficiency Matters in Autonomous Research | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.09855-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.09855)<br>Agentic Auto-Research is Fuzz Testing | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.12036-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.12036)<br>Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.07542-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.07542)<br>An AI Scientist that Doesn't Drift: Taste, Structure, and Falsifiable Findings in a Quadruped Navigation Research Loop | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2608.01995-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2608.01995)<br>Long-Horizon Autonomous Architecture Research with a Language-Model Agent: A Behavioural Case Study | arXiv '26 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2607.23045-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2607.23045)<br>Stress-testing large language model agents in a robotic chemistry laboratory | arXiv '26 | - | - |
| `Research Agent Reward Hacking` | [![arXiv](https://img.shields.io/badge/arXiv-2609.28614-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.28614)<br>Reward Hacking Challenges Oversight of Autonomous Research Agents | arXiv '26 | - | - |
| `Agentic Economies` | [![arXiv](https://img.shields.io/badge/arXiv-2609.31562-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.31562)<br>Agentic Economies for Autonomous Scientific Discovery | arXiv '26 | - | - |
| `SciΠvot` | [![arXiv](https://img.shields.io/badge/arXiv-2610.21082-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2610.21082)<br>SciΠvot: Benchmarking Principal-Investigator Judgment at Pivotal Moments of Scientific AutoResearch Agents | arXiv '26 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://autoresearch-factory.github.io/SciPIvot/) | [![GitHub](https://img.shields.io/github/stars/AutoResearch-Factory/SciPIvot)](https://github.com/AutoResearch-Factory/SciPIvot) |
||



# 11. Surveys & Curated Lists

> :timer_clock: In chronological order, from the earliest to the latest.

| Model | Paper | Venue | Website | GitHub |
|:-:|:-|:-:|:-:|:-:|
||
| `LLM4SR` | [![arXiv](https://img.shields.io/badge/arXiv-2501.04306-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2501.04306)<br>LLM4SR: A Survey on Large Language Models for Scientific Research | arXiv 2025 | - | - |
| `From Automation to Autonomy` | [![arXiv](https://img.shields.io/badge/arXiv-2505.13259-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2505.13259)<br>From Automation to Autonomy: A Survey on Large Language Models for Scientific Discovery | arXiv 2025 | - | - |
| `AI4Research` | [![arXiv](https://img.shields.io/badge/arXiv-2507.01903-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2507.01903)<br>AI4Research: A Survey of Artificial Intelligence for Scientific Research | arXiv 2025 | - | - |
| `A Survey of AI Scientists` | [![arXiv](https://img.shields.io/badge/arXiv-2510.23045-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2510.23045)<br>A Survey of AI Scientists | arXiv 2025 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2511.07448-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.07448)<br>Large Language Models for Scientific Idea Generation: A Creativity-Centered Survey | arXiv 2025 | - | - |
| - | [![arXiv](https://img.shields.io/badge/arXiv-2500.00000-b31b1b?style=flat-square&logo=arxiv)](https://www.sciencedirect.com/science/article/pii/S1566253524005803)<br>Large Language Models for Automated Scholarly Paper Review: A Survey | Inf. Fusion 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.sciencedirect.com/science/article/pii/S1566253524005803) | - |
| `AutoResearch Survey` | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://haizhaoyang.github.io/research/autoresearch-survey.html)<br>What's Missing in Autonomous Research? A Systematization of Systems, Benchmarks, and Verification | Web 2026 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://haizhaoyang.github.io/research/autoresearch-survey.html) | - |
| `AI-Research Agents in the Wild` | [![arXiv](https://img.shields.io/badge/arXiv-2609.11975-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2609.11975)<br>AI-Research Agents in the Wild. From GitHub and arXiv to Regularities and Gaps | arXiv '26 | - | - |
||



# 12. Tools & GitHub Repos

> Open-source tools, frameworks, and curated resource lists for AI-assisted research (not directly tied to a single paper).


### Curated Lists

| Repository | Stars | Description |
|-----------|-------|-------------|
| [Awesome-Deep-Research](https://github.com/DavidZWZ/Awesome-Deep-Research) | [![GitHub](https://img.shields.io/github/stars/DavidZWZ/Awesome-Deep-Research)](https://github.com/DavidZWZ/Awesome-Deep-Research) | Up-to-date collection of agentic deep research resources |
| [Awesome-Scientific-Language-Models](https://github.com/yuzhimanhua/Awesome-Scientific-Language-Models) | [![GitHub](https://img.shields.io/github/stars/yuzhimanhua/Awesome-Scientific-Language-Models)](https://github.com/yuzhimanhua/Awesome-Scientific-Language-Models) | Survey of scientific LLMs (EMNLP'24) |
| [Awesome-LLM-Scientific-Discovery](https://github.com/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery) | [![GitHub](https://img.shields.io/github/stars/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery)](https://github.com/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery) | Three-level autonomy framework (EMNLP'25) |
| [Awesome-AI-Scientist-Papers](https://github.com/openags/Awesome-AI-Scientist-Papers) | [![GitHub](https://img.shields.io/github/stars/openags/Awesome-AI-Scientist-Papers)](https://github.com/openags/Awesome-AI-Scientist-Papers) | Resources on AI Scientist systems |
| [Awesome-Auto-Research-Tools](https://github.com/handsome-rich/Awesome-Auto-Research-Tools) | [![GitHub](https://img.shields.io/github/stars/handsome-rich/Awesome-Auto-Research-Tools)](https://github.com/handsome-rich/Awesome-Auto-Research-Tools) | Automated research tools catalog |
| [awesome-autoresearch](https://github.com/alvinunreal/awesome-autoresearch) | [![GitHub](https://img.shields.io/github/stars/alvinunreal/awesome-autoresearch)](https://github.com/alvinunreal/awesome-autoresearch) | Autonomous improvement loops and research agents |
| [awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing) | [![GitHub](https://img.shields.io/github/stars/Leey21/awesome-ai-research-writing)](https://github.com/Leey21/awesome-ai-research-writing) | Prompt templates and agent skills for AI-assisted writing |
| [ai-science-tracker](https://github.com/marcello-pichini/ai-science-tracker) | [![GitHub](https://img.shields.io/github/stars/marcello-pichini/ai-science-tracker)](https://github.com/marcello-pichini/ai-science-tracker) | Open catalog of AI-enabled scientific discoveries with source links and evidence annotations; read-only MCP server and JSON API |


### Idea Generation

| Repository | Stars | Description |
|-----------|-------|-------------|
| [Virtual-Scientists](https://github.com/RenqiChen/Virtual-Scientists) | [![GitHub](https://img.shields.io/github/stars/RenqiChen/Virtual-Scientists)](https://github.com/RenqiChen/Virtual-Scientists) | VirSci: multi-agent collaborative idea generation (ACL'25) |
| [ResearchAgent](https://github.com/JinheonBaek/ResearchAgent) | [![GitHub](https://img.shields.io/github/stars/JinheonBaek/ResearchAgent)](https://github.com/JinheonBaek/ResearchAgent) | Iterative idea proposal with reviewing agents |


### Literature Review

| Repository | Stars | Description |
|-----------|-------|-------------|
| [paper-qa](https://github.com/Future-House/paper-qa) | [![GitHub](https://img.shields.io/github/stars/Future-House/paper-qa)](https://github.com/Future-House/paper-qa) | PaperQA2: superhuman RAG for scientific Q&A |
| [local-deep-research](https://github.com/LearningCircuit/local-deep-research) | [![GitHub](https://img.shields.io/github/stars/LearningCircuit/local-deep-research)](https://github.com/LearningCircuit/local-deep-research) | Fully local deep research |
| [researchgpt](https://github.com/mukulpatnaik/researchgpt) | [![GitHub](https://img.shields.io/github/stars/mukulpatnaik/researchgpt)](https://github.com/mukulpatnaik/researchgpt) | Conversational interaction with research papers |
| [gpt-researcher](https://github.com/assafelovic/gpt-researcher) | [![GitHub](https://img.shields.io/github/stars/assafelovic/gpt-researcher)](https://github.com/assafelovic/gpt-researcher) | Autonomous agent for comprehensive online research |
| [AutoSurvey](https://github.com/AutoSurveys/AutoSurvey) | [![GitHub](https://img.shields.io/github/stars/AutoSurveys/AutoSurvey)](https://github.com/AutoSurveys/AutoSurvey) | Automated comprehensive literature surveys |
| [storm](https://github.com/stanford-oval/storm) | [![GitHub](https://img.shields.io/github/stars/stanford-oval/storm)](https://github.com/stanford-oval/storm) | Wikipedia-style article generation (STORM) |
| [lune-mcp-server](https://github.com/RetrogradeLabs/lune-mcp-server) | [![GitHub](https://img.shields.io/github/stars/RetrogradeLabs/lune-mcp-server)](https://github.com/RetrogradeLabs/lune-mcp-server) | MCP client for the hosted Lune Research corpus: paper search, citation traversal, evidence extraction, quote-backed claim verification (API key required) |
| [crossref-doi-scholarly-metadata-mcp](https://github.com/theluckystrike/crossref-doi-scholarly-metadata-mcp) | [![GitHub](https://img.shields.io/github/stars/theluckystrike/crossref-doi-scholarly-metadata-mcp)](https://github.com/theluckystrike/crossref-doi-scholarly-metadata-mcp) | MCP server for Crossref DOI resolution, scholarly work search, journal metadata, and research funder lookups |


### Coding & Experiments

| Repository | Stars | Description |
|-----------|-------|-------------|
| [autoresearch (Karpathy)](https://github.com/karpathy/autoresearch) | [![GitHub](https://img.shields.io/github/stars/karpathy/autoresearch)](https://github.com/karpathy/autoresearch) | Autonomous ML experiments, ~12 exp/hour overnight |
| [Paper2Code](https://github.com/going-doer/Paper2Code) | [![GitHub](https://img.shields.io/github/stars/going-doer/Paper2Code)](https://github.com/going-doer/Paper2Code) | Multi-agent ML paper to code transformation |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | [![GitHub](https://img.shields.io/github/stars/microsoft/RD-Agent)](https://github.com/microsoft/RD-Agent) | Microsoft's LLM framework for autonomous data science |
| [MLAgentBench](https://github.com/snap-stanford/MLAgentBench) | [![GitHub](https://img.shields.io/github/stars/snap-stanford/MLAgentBench)](https://github.com/snap-stanford/MLAgentBench) | 13 end-to-end ML experimentation tasks |
| [SWE-bench](https://github.com/princeton-nlp/SWE-bench) | [![GitHub](https://img.shields.io/github/stars/princeton-nlp/SWE-bench)](https://github.com/princeton-nlp/SWE-bench) | Real-world GitHub issue resolution benchmark |
| [Thoth](https://github.com/SeeleAI/Thoth) | [![GitHub](https://img.shields.io/github/stars/SeeleAI/Thoth)](https://github.com/SeeleAI/Thoth) | Dashboard-first Claude Code and Codex runtime for durable autoresearch runs, work-item locks, ledgers, and reviewable verdicts |
| [TheoremOS](https://github.com/HuggingMath/theorem-os) | [![GitHub](https://img.shields.io/github/stars/HuggingMath/theorem-os)](https://github.com/HuggingMath/theorem-os) | Lean 4 workbench and Linux CLI for coordinating proof tasks, replaying candidate attempts, and verifying the original formal goals |
| [AION](https://github.com/ztxtech/aion) | [![GitHub](https://img.shields.io/github/stars/ztxtech/aion)](https://github.com/ztxtech/aion) | Time-series research harness for agent-led forecasting experiments, with evidence checks, experiment memory, and independent review |
| [Z-Factor](https://github.com/nazeeh111/Z-Factor) | [![GitHub](https://img.shields.io/github/stars/nazeeh111/Z-Factor)](https://github.com/nazeeh111/Z-Factor) | Model-independent Python harness for autonomous scientific discovery that runs independent checkers, saves failed attempts alongside wins, and plans budgeted experiments |
| [scdo-autoresearch-pool](https://github.com/SCDO-MEL/scdo-autoresearch-pool) | [![GitHub](https://img.shields.io/github/stars/SCDO-MEL/scdo-autoresearch-pool)](https://github.com/SCDO-MEL/scdo-autoresearch-pool) | Distributed experiment pool for independent training and verification jobs and collaborative multi-GPU training with DiLoCo. |
| [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve) | [![GitHub](https://img.shields.io/github/stars/algorithmicsuperintelligence/openevolve)](https://github.com/algorithmicsuperintelligence/openevolve) | Evolves programs using language models and a user-defined evaluator for algorithm discovery and code optimization |


### Peer Review

| Repository | Stars | Description |
|-----------|-------|-------------|
| [paper-reviewer](https://github.com/deep-diver/paper-reviewer) | [![GitHub](https://img.shields.io/github/stars/deep-diver/paper-reviewer)](https://github.com/deep-diver/paper-reviewer) | arXiv paper reviews + blog posts |
| [ai-peer-review](https://github.com/poldrack/ai-peer-review) | [![GitHub](https://img.shields.io/github/stars/poldrack/ai-peer-review)](https://github.com/poldrack/ai-peer-review) | Multi-LLM reviews + meta-review synthesis |
| [openreviewer](https://github.com/maxidl/openreviewer) | [![GitHub](https://img.shields.io/github/stars/maxidl/openreviewer)](https://github.com/maxidl/openreviewer) | Llama-8B fine-tuned on 79K expert reviews |
| [research-partner-agent](https://github.com/mhngu23/research-partner-agent) | [![GitHub](https://img.shields.io/github/stars/mhngu23/research-partner-agent)](https://github.com/mhngu23/research-partner-agent) | Self-hosted Discord and Slack bot that reviews a group member's own paper draft, looks up each cited reference in Crossref, DataCite, OpenAlex and arXiv, and re-reviews a new version against its earlier review |
| [the-eye-citation-verifier-space](https://github.com/lewis-hue/the-eye-citation-verifier-space) | [![GitHub](https://img.shields.io/github/stars/lewis-hue/the-eye-citation-verifier-space)](https://github.com/lewis-hue/the-eye-citation-verifier-space) | Gradio app for checking DOIs and retraction flags via Crossref, with OpenAlex as a fallback. |

<div align="center">

**[⬆ Back to Top](#awesome-ai-auto-research)**

*Last updated: 2026-10-11 · Maintained by [WorldBench](https://github.com/worldbench)*

</div>
