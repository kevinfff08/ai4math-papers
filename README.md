# AI for Math · 论文库 (Paper Library)

AI for Mathematics 方向的精选论文库,按主题分类。覆盖:形式定理证明、自动形式化与忠实性、Agent 框架、检索、推理扩展,以及研究级数学与发现。供共享参考与持续更新。

**收录**:90 篇 · 9 个分类。完整机器可读索引见 [`papers.csv`](papers.csv)。

## 分类目录
1. [综述与领域全景  Surveys & Landscape](#1-01_surveys_and_landscape) — 8 篇
2. [基础与经典  Foundations & Classics](#2-02_foundations_and_classics) — 5 篇
3. [基准评测  Benchmarks](#3-03_benchmarks) — 16 篇
4. [训练模型:Prover / 修复 / 优化  Trained Models](#4-04_provers_and_models) — 9 篇
5. [Agent 系统与框架  Agentic Systems & Frameworks](#5-05_agentic_frameworks_and_systems) — 18 篇
6. [自动形式化与忠实性  Autoformalization & Faithfulness](#6-06_autoformalization_and_faithfulness) — 6 篇
7. [检索与工具  Retrieval & Tools](#7-07_retrieval_and_tools) — 6 篇
8. [推理与测试时扩展  Reasoning & Test-time Scaling](#8-08_reasoning_and_test_time_scaling) — 3 篇
9. [研究级数学与发现  Research-level Math & Discovery](#9-09_research_level_and_discovery) — 19 篇

## Lean 学习资料

| 资料 | 语言 | 链接 |
|---|---|---|
| Theorem Proving in Lean 4(官方教程) | 英文 | [leanprover.github.io](https://leanprover.github.io/theorem_proving_in_lean4/) |
| Lean 4 定理证明(中文版) | 中文 | [leanprover.cn/tp-lean-zh](https://www.leanprover.cn/tp-lean-zh/) |

## 更新批次

- `[stage-1]` = 领域地图打底批。
- `[stage-2]` = 2026 前沿更新批。
- `[stage-3]` = 新发现补充。

---

<a id="1-01_surveys_and_landscape"></a>
## 1. 综述与领域全景  Surveys & Landscape

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | AI for Mathematics: Progress, Challenges, and Prospects | `stage-1` | [2601.13209](https://arxiv.org/abs/2601.13209) | [PDF](01_surveys_and_landscape/01_AI_for_Mathematics_Progress_Challenges_and_Prospects.pdf) |
| 2 | Mathematical Reasoning in Large Language Models | `stage-1` | [2605.19723](https://arxiv.org/abs/2605.19723) | [PDF](01_surveys_and_landscape/02_Mathematical_Reasoning_in_LLMs.pdf) |
| 3 | A Survey on Large Language Models for Mathematical Reasoning | `stage-1` | [2506.08446](https://arxiv.org/abs/2506.08446) | [PDF](01_surveys_and_landscape/03_LLMs_for_Mathematical_Reasoning_Survey.pdf) |
| 4 | A Survey on LLMs in Automated Theorem Proving | `stage-1` | — | [PDF](01_surveys_and_landscape/04_LLMs_in_Automated_Theorem_Proving_Survey.pdf) |
| 5 | A Survey on LLM Symbolic Reasoning | `stage-1` | — | [PDF](01_surveys_and_landscape/05_LLM_Symbolic_Reasoning_Survey.pdf) |
| 6 | Mathematical Methods and Human Thought in the Age of AI | `stage-1` | [2603.26524](https://arxiv.org/abs/2603.26524) | [PDF](01_surveys_and_landscape/06_Mathematical_Methods_and_Human_Thought_in_AI_Age.pdf) |
| 7 | Shaping the Future of Mathematics with AI | `stage-1` | [2603.24914](https://arxiv.org/abs/2603.24914) | [PDF](01_surveys_and_landscape/07_Shaping_the_Future_of_Mathematics_with_AI.pdf) |
| 8 | Thinking Machines: Mathematical Reasoning in the Age of LLMs | `stage-2` | [2508.00459](https://arxiv.org/abs/2508.00459) | [PDF](01_surveys_and_landscape/R01_Thinking_Machines_Math_Reasoning_LLMs.pdf) |

<a id="2-02_foundations_and_classics"></a>
## 2. 基础与经典  Foundations & Classics

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | Formal Mathematical Reasoning: A New Frontier in AI | `stage-1` | [2412.16075](https://arxiv.org/abs/2412.16075) | [PDF](02_foundations_and_classics/F1_Formal_Mathematical_Reasoning_New_Frontier.pdf) |
| 2 | Generative Language Modeling for Automated Theorem Proving (GPT-f) | `stage-1` | [2009.03393](https://arxiv.org/abs/2009.03393) | [PDF](02_foundations_and_classics/F2_GPT-f_Generative_LM_for_ATP.pdf) |
| 3 | Solving Quantitative Reasoning Problems with Language Models (Minerva) | `stage-1` | [2206.14858](https://arxiv.org/abs/2206.14858) | [PDF](02_foundations_and_classics/F3_Minerva_Quantitative_Reasoning.pdf) |
| 4 | Draft, Sketch, and Prove: Guiding Formal Theorem Provers with Informal Proofs | `stage-1` | [2210.12283](https://arxiv.org/abs/2210.12283) | [PDF](02_foundations_and_classics/F4_Draft_Sketch_and_Prove.pdf) |
| 5 | Llemma: An Open Language Model for Mathematics | `stage-1` | [2310.10631](https://arxiv.org/abs/2310.10631) | [PDF](02_foundations_and_classics/F5_Llemma_Open_LM_for_Mathematics.pdf) |

<a id="3-03_benchmarks"></a>
## 3. 基准评测  Benchmarks

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | Beyond Benchmarks: MathArena as an Evaluation Platform for Mathematics with LLMs | `stage-1` | [2505.23281](https://arxiv.org/abs/2505.23281) | [PDF](03_benchmarks/08_MathArena.pdf) |
| 2 | FrontierMath: A Benchmark for Evaluating Advanced Mathematical Reasoning in AI | `stage-1` | [2411.04872](https://arxiv.org/abs/2411.04872) | [PDF](03_benchmarks/09_FrontierMath.pdf) |
| 3 | FirstProof Benchmark | `stage-1` | — | [PDF](03_benchmarks/10_FirstProof_Benchmark.pdf) |
| 4 | FirstProof Solutions and Comments | `stage-1` | — | [PDF](03_benchmarks/11_FirstProof_Solutions_Comments.pdf) |
| 5 | PutnamBench | `stage-1` | [2407.11214](https://arxiv.org/abs/2407.11214) | [PDF](03_benchmarks/12_PutnamBench.pdf) |
| 6 | SorryDB: Can AI Provers Complete Real-World Lean Theorems? | `stage-1` | [2603.02668](https://arxiv.org/abs/2603.02668) | [PDF](03_benchmarks/13_SorryDB.pdf) |
| 7 | FormalProofBench | `stage-1` | [2603.26996](https://arxiv.org/abs/2603.26996) | [PDF](03_benchmarks/14_FormalProofBench.pdf) |
| 8 | Live Mathematician Bench | `stage-1` | [2604.01754](https://arxiv.org/abs/2604.01754) | [PDF](03_benchmarks/15_Live_Mathematician_Bench.pdf) |
| 9 | miniF2F: a cross-system benchmark for formal Olympiad-level mathematics | `stage-1` | [2109.00110](https://arxiv.org/abs/2109.00110) | [PDF](03_benchmarks/39_miniF2F.pdf) |
| 10 | ProofNet: Autoformalizing and Formally Proving Undergraduate-Level Mathematics | `stage-1` | [2302.12433](https://arxiv.org/abs/2302.12433) | [PDF](03_benchmarks/40_ProofNet.pdf) |
| 11 | Formal Conjectures: An Open and Evolving Benchmark for Verified Discovery in Mathematics | `stage-2` | [2605.13171](https://arxiv.org/abs/2605.13171) | [PDF](03_benchmarks/R06_Formal_Conjectures.pdf) |
| 12 | LemmaBench: A Live, Research-Level Benchmark to Evaluate LLM Capabilities in Mathematics | `stage-2` | [2602.24173](https://arxiv.org/abs/2602.24173) | [PDF](03_benchmarks/R07_LemmaBench.pdf) |
| 13 | FATE: A Formal Benchmark Series for Frontier Algebra of Multiple Difficulty Levels | `stage-2` | [2511.02872](https://arxiv.org/abs/2511.02872) | [PDF](03_benchmarks/R08_FATE_Formal_Algebra_Benchmark.pdf) |
| 14 | MathAtlas: A Benchmark for Autoformalization in the Wild | `stage-2` | [2605.14061](https://arxiv.org/abs/2605.14061) | [PDF](03_benchmarks/R09_MathAtlas.pdf) |
| 15 | Towards Robust Mathematical Reasoning (IMO-Bench / IMO-ProofBench) | `stage-2` | [2511.01846](https://arxiv.org/abs/2511.01846) | [PDF](03_benchmarks/R10_IMO_Bench_Robust_Reasoning.pdf) |
| 16 | CombiBench: Benchmarking LLM Capability for Combinatorial Mathematics | `stage-2` | [2505.03171](https://arxiv.org/abs/2505.03171) | [PDF](03_benchmarks/R11_CombiBench.pdf) |

<a id="4-04_provers_and_models"></a>
## 4. 训练模型:Prover / 修复 / 优化  Trained Models

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | DeepSeek-Prover-V2 | `stage-1` | [2504.21801](https://arxiv.org/abs/2504.21801) | [PDF](04_provers_and_models/16_DeepSeek_Prover_V2.pdf) |
| 2 | Goedel-Prover-V2 | `stage-1` | [2508.03613](https://arxiv.org/abs/2508.03613) | [PDF](04_provers_and_models/17_Goedel_Prover_V2.pdf) |
| 3 | OProver | `stage-1` | [2605.17283](https://arxiv.org/abs/2605.17283) | [PDF](04_provers_and_models/18_OProver.pdf) |
| 4 | DeepSeek-Prover-V1.5: Proof Assistant Feedback for RL and MCTS | `stage-1` | [2408.08152](https://arxiv.org/abs/2408.08152) | [PDF](04_provers_and_models/41_DeepSeek_Prover_V1.5.pdf) |
| 5 | Seed-Prover: Deep and Broad Reasoning for Automated Theorem Proving | `stage-1` | [2507.23726](https://arxiv.org/abs/2507.23726) | [PDF](04_provers_and_models/42_Seed_Prover.pdf) |
| 6 | Seed-Prover 1.5: Mastering Undergraduate-Level Theorem Proving via Learning from Experience | `stage-2` | [2512.17260](https://arxiv.org/abs/2512.17260) | [PDF](04_provers_and_models/R12_Seed_Prover_1.5.pdf) |
| 7 | DeepSeekMath-V2: Towards Self-Verifiable Mathematical Reasoning | `stage-2` | [2511.22570](https://arxiv.org/abs/2511.22570) | [PDF](04_provers_and_models/R14_DeepSeekMath_V2.pdf) |
| 8 | APRIL: Learning to Repair Lean Proofs from Compiler Feedback | `stage-2` | [2602.02990](https://arxiv.org/abs/2602.02990) | [PDF](04_provers_and_models/R36_APRIL_Lean_Proof_Repair.pdf) |
| 9 | ProofOptimizer: Training Language Models to Simplify Proofs without Human Demonstrations | `stage-2` | [2510.15700](https://arxiv.org/abs/2510.15700) | [PDF](04_provers_and_models/R37_ProofOptimizer.pdf) |

<a id="5-05_agentic_frameworks_and_systems"></a>
## 5. Agent 系统与框架  Agentic Systems & Frameworks

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | Advancing Mathematics Research with AI-Driven Formal Proof Search | `stage-1` | [2605.22763](https://arxiv.org/abs/2605.22763) | [PDF](05_agentic_frameworks_and_systems/20_AI_Driven_Formal_Proof_Search.pdf) |
| 2 | Hilbert | `stage-1` | [2509.22819](https://arxiv.org/abs/2509.22819) | [PDF](05_agentic_frameworks_and_systems/21_Hilbert.pdf) |
| 3 | AI co-mathematician | `stage-1` | — | [PDF](05_agentic_frameworks_and_systems/29_AI_Co_Mathematician.pdf) |
| 4 | Towards Autonomous Mathematics Research | `stage-1` | [2602.10177](https://arxiv.org/abs/2602.10177) | [PDF](05_agentic_frameworks_and_systems/30_Aletheia_Towards_Autonomous_Mathematics_Research.pdf) |
| 5 | Aletheia tackles FirstProof autonomously | `stage-1` | [2602.21201](https://arxiv.org/abs/2602.21201) | [PDF](05_agentic_frameworks_and_systems/31_Aletheia_FirstProof.pdf) |
| 6 | OpenAI FirstProof Submissions | `stage-1` | — | [PDF](05_agentic_frameworks_and_systems/32_OpenAI_FirstProof.pdf) |
| 7 | RMA: an Agentic System for Research-Level Mathematical Problems | `stage-1` | — | [PDF](05_agentic_frameworks_and_systems/33_RMA.pdf) |
| 8 | Aristotle: IMO-level Automated Theorem Proving | `stage-2` | [2510.01346](https://arxiv.org/abs/2510.01346) | [PDF](05_agentic_frameworks_and_systems/R13_Aristotle_Harmonic.pdf) |
| 9 | Goedel-Architect: Streamlining Formal Theorem Proving with Blueprint Generation and Refinement | `stage-2` | [2606.06468](https://arxiv.org/abs/2606.06468) | [PDF](05_agentic_frameworks_and_systems/R15_Goedel_Architect.pdf) |
| 10 | LEAP: Supercharging LLMs for Formal Mathematics with Agentic Frameworks | `stage-2` | [2606.03303](https://arxiv.org/abs/2606.03303) | [PDF](05_agentic_frameworks_and_systems/R16_LEAP_Agentic_Formal_Math.pdf) |
| 11 | Numina-Lean-Agent: An Open and General Agentic Reasoning System for Formal Mathematics | `stage-2` | [2601.14027](https://arxiv.org/abs/2601.14027) | [PDF](05_agentic_frameworks_and_systems/R17_Numina_Lean_Agent.pdf) |
| 12 | A Minimal Agent for Automated Theorem Proving (AxProverBase) | `stage-2` | [2602.24273](https://arxiv.org/abs/2602.24273) | [PDF](05_agentic_frameworks_and_systems/R18_Minimal_Agent_ATP.pdf) |
| 13 | Ax-Prover: A Deep Reasoning Agentic Framework for Theorem Proving in Mathematics and Quantum Physics | `stage-2` | [2510.12787](https://arxiv.org/abs/2510.12787) | [PDF](05_agentic_frameworks_and_systems/R19_Ax_Prover.pdf) |
| 14 | Mechanic: Sorrifier-Driven Formal Decomposition Workflow for Automated Theorem Proving | `stage-2` | [2603.24465](https://arxiv.org/abs/2603.24465) | [PDF](05_agentic_frameworks_and_systems/R20_Mechanic.pdf) |
| 15 | HERMES: Towards Efficient and Verifiable Mathematical Reasoning in LLMs | `stage-2` | [2511.18760](https://arxiv.org/abs/2511.18760) | [PDF](05_agentic_frameworks_and_systems/R21_HERMES.pdf) |
| 16 | LeanAgent: Lifelong Learning for Formal Theorem Proving | `stage-2` | [2410.06209](https://arxiv.org/abs/2410.06209) | [PDF](05_agentic_frameworks_and_systems/R34_LeanAgent.pdf) |
| 17 | DreamProver: Evolving Transferable Lemma Libraries via a Wake-Sleep Theorem-Proving Agent | `stage-2` | [2604.26311](https://arxiv.org/abs/2604.26311) | [PDF](05_agentic_frameworks_and_systems/R35_DreamProver.pdf) |
| 18 | Lean Refactor: Multi-Objective Controllable Proof Optimization via Agentic Strategy Search | `stage-2` | [2605.20244](https://arxiv.org/abs/2605.20244) | [PDF](05_agentic_frameworks_and_systems/R38_Lean_Refactor.pdf) |

<a id="6-06_autoformalization_and_faithfulness"></a>
## 6. 自动形式化与忠实性  Autoformalization & Faithfulness

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | LeanMarathon: Toward Reliable AI Co-Mathematicians through Long-Horizon Lean Autoformalization | `stage-2` | [2606.05400](https://arxiv.org/abs/2606.05400) | [PDF](06_autoformalization_and_faithfulness/R22_LeanMarathon.pdf) |
| 2 | ReForm: Reflective Autoformalization with Prospective Bounded Sequence Optimization | `stage-2` | [2510.24592](https://arxiv.org/abs/2510.24592) | [PDF](06_autoformalization_and_faithfulness/R23_ReForm.pdf) |
| 3 | ProofFlow: A Dependency Graph Approach to Faithful Proof Autoformalization | `stage-2` | [2510.15981](https://arxiv.org/abs/2510.15981) | [PDF](06_autoformalization_and_faithfulness/R24_ProofFlow.pdf) |
| 4 | Do LLMs Game Formalization? Evaluating Faithfulness in Logical Reasoning | `stage-2` | [2604.19459](https://arxiv.org/abs/2604.19459) | [PDF](06_autoformalization_and_faithfulness/R25_Do_LLMs_Game_Formalization.pdf) |
| 5 | 130k Lines of Formal Topology in Two Weeks: Simple and Cheap Autoformalization for Everyone? | `stage-2` | [2601.03298](https://arxiv.org/abs/2601.03298) | [PDF](06_autoformalization_and_faithfulness/R26_130k_Formal_Topology_Two_Weeks.pdf) |
| 6 | Evaluating the Robustness of Proof Autoformalization in Lean 4 | `stage-2` | [2606.14867](https://arxiv.org/abs/2606.14867) | [PDF](06_autoformalization_and_faithfulness/R39_Robustness_Proof_Autoformalization.pdf) |

<a id="7-07_retrieval_and_tools"></a>
## 7. 检索与工具  Retrieval & Tools

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | LeanDojo / ReProver | `stage-1` | [2306.15626](https://arxiv.org/abs/2306.15626) | [PDF](07_retrieval_and_tools/23_LeanDojo_ReProver.pdf) |
| 2 | Lean Copilot | `stage-1` | [2404.12534](https://arxiv.org/abs/2404.12534) | [PDF](07_retrieval_and_tools/24_Lean_Copilot.pdf) |
| 3 | Semantic Search over 9 Million Mathematical Theorems | `stage-1` | [2602.05216](https://arxiv.org/abs/2602.05216) | [PDF](07_retrieval_and_tools/25_TheoremSearch.pdf) |
| 4 | LeanSearch V2: Semantic Search Engine for Lean / Mathlib | `stage-1` | — | [PDF](07_retrieval_and_tools/44_LeanSearch_V2.pdf) |
| 5 | Lean Finder: Semantic Search for Mathlib That Understands User Intents | `stage-2` | [2510.15940](https://arxiv.org/abs/2510.15940) | [PDF](07_retrieval_and_tools/R27_Lean_Finder.pdf) |
| 6 | Combining Textual and Structural Information for Premise Selection in Lean | `stage-2` | [2510.23637](https://arxiv.org/abs/2510.23637) | [PDF](07_retrieval_and_tools/R28_Premise_Selection_Textual_Structural.pdf) |

<a id="8-08_reasoning_and_test_time_scaling"></a>
## 8. 推理与测试时扩展  Reasoning & Test-time Scaling

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | PRISM: Pushing the Frontier of Deep Think via Process Reward Model-Guided Inference | `stage-2` | [2603.02479](https://arxiv.org/abs/2603.02479) | [PDF](08_reasoning_and_test_time_scaling/R29_PRISM_Deep_Think.pdf) |
| 2 | Escaping the Cognitive Well: Efficient Competition Math with Off-the-Shelf Models | `stage-2` | [2602.16793](https://arxiv.org/abs/2602.16793) | [PDF](08_reasoning_and_test_time_scaling/R30_Escaping_Cognitive_Well.pdf) |
| 3 | Understanding and Steering the Cognitive Behaviors of Reasoning Models at Test-Time | `stage-2` | [2512.24574](https://arxiv.org/abs/2512.24574) | [PDF](08_reasoning_and_test_time_scaling/R31_Steering_Cognitive_Behaviors_Reasoning.pdf) |

<a id="9-09_research_level_and_discovery"></a>
## 9. 研究级数学与发现  Research-level Math & Discovery

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | Discover and Prove | `stage-1` | [2509.14274](https://arxiv.org/abs/2509.14274) | [PDF](09_research_level_and_discovery/19_Discover_and_Prove.pdf) |
| 2 | LeanConjecturer | `stage-1` | [2506.22005](https://arxiv.org/abs/2506.22005) | [PDF](09_research_level_and_discovery/22_LeanConjecturer.pdf) |
| 3 | AlphaEvolve: A Coding Agent for Scientific and Algorithmic Discovery | `stage-1` | — | [PDF](09_research_level_and_discovery/26_AlphaEvolve.pdf) |
| 4 | Mathematical Exploration and Discovery at Scale | `stage-1` | [2511.02864](https://arxiv.org/abs/2511.02864) | [PDF](09_research_level_and_discovery/27_Mathematical_Exploration_and_Discovery_at_Scale.pdf) |
| 5 | AlphaGeometry2 | `stage-1` | [2502.03544](https://arxiv.org/abs/2502.03544) | [PDF](09_research_level_and_discovery/28_AlphaGeometry2.pdf) |
| 6 | OpenAI Erdos Unit Distance Thinking Log | `stage-1` | — | [PDF](09_research_level_and_discovery/34_OpenAI_Erdos_Unit_Distance_Thinking_Log.pdf) |
| 7 | OpenAI Erdos Unit Distance Companion Remarks | `stage-1` | — | [PDF](09_research_level_and_discovery/35_OpenAI_Erdos_Unit_Distance_Companion_Remarks.pdf) |
| 8 | OpenAI AI-Written Proof for Unit Distance | `stage-1` | — | [PDF](09_research_level_and_discovery/36_OpenAI_Erdos_Unit_Distance_AI_Written_Proof.pdf) |
| 9 | Remarks on the Disproof of the Unit Distance Conjecture | `stage-1` | — | [PDF](09_research_level_and_discovery/37_Remarks_on_Disproof_of_Unit_Distance_Conjecture.pdf) |
| 10 | Sawin paper related to unit distance context | `stage-1` | — | [PDF](09_research_level_and_discovery/38_Sawin_Unit_Distance_Context.pdf) |
| 11 | Semi-Autonomous Mathematics Discovery with Gemini: A Case Study on the Erdős Problems | `stage-1` | [2601.22401](https://arxiv.org/abs/2601.22401) | [PDF](09_research_level_and_discovery/43_Semi_Autonomous_Math_Discovery_Gemini_Erdos.pdf) |
| 12 | The Agentic Researcher: A Practical Guide to AI-Assisted Research in Mathematics and Machine Learning | `stage-2` | [2603.15914](https://arxiv.org/abs/2603.15914) | [PDF](09_research_level_and_discovery/R02_The_Agentic_Researcher.pdf) |
| 13 | Artificial Intelligence and the Structure of Mathematics | `stage-2` | [2604.06107](https://arxiv.org/abs/2604.06107) | [PDF](09_research_level_and_discovery/R03_AI_and_Structure_of_Mathematics.pdf) |
| 14 | k-server-bench: Automating Potential Discovery for the k-Server Conjecture | `stage-2` | [2604.07240](https://arxiv.org/abs/2604.07240) | [PDF](09_research_level_and_discovery/R04_k_server_bench.pdf) |
| 15 | Aria: An Agent for Retrieval and Iterative Auto-Formalization via Dependency Graph | `stage-2` | [2510.04520](https://arxiv.org/abs/2510.04520) | [PDF](09_research_level_and_discovery/R05_Aria_Conjecture_Formalization.pdf) |
| 16 | Learning to Disprove: Formal Counterexample Generation with Large Language Models | `stage-2` | [2603.19514](https://arxiv.org/abs/2603.19514) | [PDF](09_research_level_and_discovery/R32_Learning_to_Disprove.pdf) |
| 17 | Automated Conjecture Resolution with Formal Verification | `stage-2` | [2604.03789](https://arxiv.org/abs/2604.03789) | [PDF](09_research_level_and_discovery/R33_Automated_Conjecture_Resolution.pdf) |
| 18 | A Proof of the Cycle Double Cover Conjecture (OpenAI, GPT-5.6 Sol Ultra) | `stage-3` | [OpenAI CDN](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_proof.pdf) | [PDF](09_research_level_and_discovery/S3_01_OpenAI_CycleDoubleCover_Proof.pdf) |
| 19 | Prompt Used for "A Proof of the Cycle Double Cover Conjecture" (OpenAI) | `stage-3` | [OpenAI CDN](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_prompt.pdf) | [PDF](09_research_level_and_discovery/S3_02_OpenAI_CycleDoubleCover_Prompt.pdf) |