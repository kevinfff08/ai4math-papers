# AI for Math · 论文库 (Paper Library)

AI for Mathematics 方向的精选论文库,按主题分类。覆盖:形式定理证明、自动形式化与忠实性、Agent 框架、检索、推理扩展,以及研究级数学与发现。供共享参考与持续更新。

**收录**:182 篇 · 9 个分类。完整机器可读索引见 [`papers.csv`](papers.csv)。

## 分类目录
1. [综述与领域全景  Surveys & Landscape](#1-01_surveys_and_landscape) — 8 篇
2. [基础与经典  Foundations & Classics](#2-02_foundations_and_classics) — 5 篇
3. [基准评测  Benchmarks](#3-03_benchmarks) — 26 篇
4. [训练模型:Prover / 修复 / 优化  Trained Models](#4-04_provers_and_models) — 24 篇
5. [Agent 系统与框架  Agentic Systems & Frameworks](#5-05_agentic_frameworks_and_systems) — 26 篇
6. [自动形式化与忠实性  Autoformalization & Faithfulness](#6-06_autoformalization_and_faithfulness) — 29 篇
7. [检索与工具  Retrieval & Tools](#7-07_retrieval_and_tools) — 11 篇
8. [推理与测试时扩展  Reasoning & Test-time Scaling](#8-08_reasoning_and_test_time_scaling) — 16 篇
9. [研究级数学与发现  Research-level Math & Discovery](#9-09_research_level_and_discovery) — 37 篇

## Lean 学习资料

| 资料 | 语言 | 链接 |
|---|---|---|
| Theorem Proving in Lean 4(官方教程) | 英文 | [leanprover.github.io](https://leanprover.github.io/theorem_proving_in_lean4/) |
| Lean 4 定理证明(中文版) | 中文 | [leanprover.cn/tp-lean-zh](https://www.leanprover.cn/tp-lean-zh/) |

## 更新批次

- `[stage-1]` = 领域地图打底批。
- `[stage-2]` = 2026 前沿更新批。
- `[stage-3]` = 2026-07 第三批:风向重点补充(autoformalization、research-level 数学研究、informal 解题与验证、人机协作与证明优化)+ 新发现追踪。
- `[stage-4]` = 2026-09 第四批:全 Lean / 全 2026 严选(顶会录用为主 + 硬组 preprint);工具与理论基座、prover 训练与搜索、失败分析、autoformalization、证明验证、agent 系统、证明优化与发现。39 篇 PDF 全部入库(SketchRefine、LoC-Decomp 由 camera-ready 人工补齐)。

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
| 17 | Not All Proofs Are Equal: Evaluating LLM Proof Quality Beyond Correctness (ProofRank) | `stage-3` | [2605.10379](https://arxiv.org/abs/2605.10379) | [PDF](03_benchmarks/S3_38_ProofRank_Not_All_Proofs_Equal.pdf) |
| 18 | Judging What We Cannot Solve: A Consequence-Based Approach for Oracle-Free Evaluation | `stage-3` | [2602.06291](https://arxiv.org/abs/2602.06291) | [PDF](03_benchmarks/S3_39_Judging_What_We_Cannot_Solve.pdf) |
| 19 | AdvancedMathBench: A Benchmark Suite for Advanced Mathematical Proof Generation and Verification | `stage-3` | [2607.11849](https://arxiv.org/abs/2607.11849) | [PDF](03_benchmarks/S3_40_AdvancedMathBench.pdf) |
| 20 | TaoBench: Do Automated Theorem Prover LLMs Generalize Beyond MathLib? | `stage-3` | [2603.12744](https://arxiv.org/abs/2603.12744) | [PDF](03_benchmarks/S3_53_TaoBench_Beyond_Mathlib.pdf) |
| 21 | What are the Right Symmetries for Formal Theorem Proving? | `stage-4` | [2605.22257](https://arxiv.org/abs/2605.22257) | [PDF](03_benchmarks/S4_05_Right_Symmetries_Formal_TP.pdf) |
| 22 | MathAdv: What Theorem Provers Know, Reason, Formalize, and Generalize | `stage-4` | [2608.25449](https://arxiv.org/abs/2608.25449) | [PDF](03_benchmarks/S4_15_MathAdv_Capability_Decomposition.pdf) |
| 23 | FormalML: Formal Subgoal Completion in Machine Learning Theory | `stage-4` | [2510.02335](https://arxiv.org/abs/2510.02335) | [PDF](03_benchmarks/S4_16_FormalML_Subgoal_Completion.pdf) |
| 24 | Lean4PHYS: Comprehensive Reasoning Framework for College-level Physics in Lean4 | `stage-4` | [2510.26094](https://arxiv.org/abs/2510.26094) | [PDF](03_benchmarks/S4_17_Lean4PHYS_Physics_Library_Benchmark.pdf) |
| 25 | The Open Proof Corpus: A Large-Scale Study of LLM-Generated Mathematical Proofs | `stage-4` | [2506.21621](https://arxiv.org/abs/2506.21621) | [PDF](03_benchmarks/S4_27_Open_Proof_Corpus.pdf) |
| 26 | FormalTCS: Benchmarking End-to-End Frontier Formal TCS Research | `stage-4` | [2608.20153](https://arxiv.org/abs/2608.20153) | [PDF](03_benchmarks/S4_39_FormalTCS_Benchmark.pdf) |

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
| 10 | Process-Verified Reinforcement Learning for Theorem Proving via Lean | `stage-3` | [2606.20068](https://arxiv.org/abs/2606.20068) | [PDF](04_provers_and_models/S3_44_Process_Verified_RL_Lean.pdf) |
| 11 | LongCat-Flash-Prover: Advancing Native Formal Reasoning via Agentic Tool-Integrated Reinforcement Learning | `stage-3` | [2603.21065](https://arxiv.org/abs/2603.21065) | [PDF](04_provers_and_models/S3_51_LongCat_Flash_Prover.pdf) |
| 12 | Pythagoras-Prover: Advancing Efficient Formal Proving via Augmented Lean Formalisation | `stage-3` | [2606.12594](https://arxiv.org/abs/2606.12594) | [PDF](04_provers_and_models/S3_52_Pythagoras_Prover_ALF.pdf) |
| 13 | Goedel-Code-Prover: Hierarchical Proof Search for Open State-of-the-Art Code Verification | `stage-3` | [2603.19329](https://arxiv.org/abs/2603.19329) | [PDF](04_provers_and_models/S3_54_Goedel_Code_Prover.pdf) |
| 14 | Leanstral 1.5 Technical Report | `stage-3` | [GitHub](https://github.com/mistralai/LeanstralSafeVerify) | [PDF](04_provers_and_models/S3_55_Leanstral_1.5_Tech_Report.pdf) |
| 15 | A Theoretical Framework for Self-Play Theorem Proving Algorithms | `stage-4` | [2606.01861](https://arxiv.org/abs/2606.01861) | [PDF](04_provers_and_models/S4_04_SelfPlay_TP_Theory.pdf) |
| 16 | Editable Proof Sketch for Automated Theorem Proving (SketchRefine) | `stage-4` | [OpenReview](https://openreview.net/forum?id=mI3K0e1KsN) | [PDF](04_provers_and_models/S4_07_EditableSketch_SketchRefine.pdf) |
| 17 | Reward-Oracle MCTS: Sample-Efficient Search and Kernel-Level Proof Auditing | `stage-4` | [2608.28639](https://arxiv.org/abs/2608.28639) | [PDF](04_provers_and_models/S4_08_Reward_Oracle_MCTS_Kernel_Audit.pdf) |
| 18 | Distilling LLM Feedback for Lean Theorem Proving | `stage-4` | [2605.30861](https://arxiv.org/abs/2605.30861) | [PDF](04_provers_and_models/S4_09_Distilling_LLM_Feedback_Lean.pdf) |
| 19 | GAR: Generative Adversarial Reinforcement Learning for Formal Theorem Proving | `stage-4` | [2510.11769](https://arxiv.org/abs/2510.11769) | [PDF](04_provers_and_models/S4_10_GAR_Adversarial_RL.pdf) |
| 20 | OptProver: Bridging Olympiad and Optimization through Continual Training | `stage-4` | [2604.23712](https://arxiv.org/abs/2604.23712) | [PDF](04_provers_and_models/S4_11_OptProver_Continual_Training.pdf) |
| 21 | Diffusion-Proof: Formal Theorem Proving Beyond Auto-Regressive Generation | `stage-4` | [2606.19315](https://arxiv.org/abs/2606.19315) | [PDF](04_provers_and_models/S4_12_Diffusion_Proof.pdf) |
| 22 | EvolProver: Evolving Formalized Problems via Symmetry and Difficulty | `stage-4` | [2510.00732](https://arxiv.org/abs/2510.00732) | [PDF](04_provers_and_models/S4_13_EvolProver_Problem_Evolution.pdf) |
| 23 | Mathesis: Towards Formal Theorem Proving from Natural Languages | `stage-4` | [2506.07047](https://arxiv.org/abs/2506.07047) | [PDF](04_provers_and_models/S4_14_Mathesis_NL_to_Proof_Pipeline.pdf) |
| 24 | ImProver 2: Iteratively Self-Improving LMs for Neurosymbolic Proof Optimization | `stage-4` | [2605.22885](https://arxiv.org/abs/2605.22885) | [PDF](04_provers_and_models/S4_37_ImProver2_Proof_Optimization.pdf) |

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
| 19 | TheoremForge: Scaling up Formal Data Synthesis with Low-Budget Agentic Workflow | `stage-3` | [2601.17332](https://arxiv.org/abs/2601.17332) | [PDF](05_agentic_frameworks_and_systems/S3_45_TheoremForge_LowBudget_Data_Synthesis.pdf) |
| 20 | VERITAS: Verifier-Guided Proof Search for Zero-Shot Formal Theorem Proving | `stage-3` | [2606.19399](https://arxiv.org/abs/2606.19399) | [PDF](05_agentic_frameworks_and_systems/S3_46_VERITAS_Verifier_Guided_Search.pdf) |
| 21 | Optimizing the Cost-Quality Tradeoff of Agentic Theorem Provers in Lean | `stage-3` | [2606.04883](https://arxiv.org/abs/2606.04883) | [PDF](05_agentic_frameworks_and_systems/S3_47_Cost_Quality_Tradeoff_Agentic_Provers.pdf) |
| 22 | Agentic Proving for Program Verification | `stage-3` | [2605.23772](https://arxiv.org/abs/2605.23772) | [PDF](05_agentic_frameworks_and_systems/S3_48_Agentic_Proving_Program_Verification.pdf) |
| 23 | Why Agentic Theorem Prover Works: A Statistical Provability Theory | `stage-4` | [2602.10538](https://arxiv.org/abs/2602.10538) | [PDF](05_agentic_frameworks_and_systems/S4_03_Why_Agentic_Prover_Works_Theory.pdf) |
| 24 | Discover and Prove: An Open-source Agentic Framework for Hard Mode ATP in Lean 4 | `stage-4` | [2604.15839](https://arxiv.org/abs/2604.15839) | [PDF](05_agentic_frameworks_and_systems/S4_31_DAP_Hard_Mode_Lean4.pdf) |
| 25 | OpenProver: Agentic and Interactive Theorem Proving with Lean 4 | `stage-4` | [2607.09217](https://arxiv.org/abs/2607.09217) | [PDF](05_agentic_frameworks_and_systems/S4_32_OpenProver_Interactive_Agentic.pdf) |
| 26 | Prover Agent: An Agent-Based Framework for Formal Mathematical Proofs | `stage-4` | [2506.19923](https://arxiv.org/abs/2506.19923) | [PDF](05_agentic_frameworks_and_systems/S4_36_Prover_Agent_Lemma_Generation.pdf) |

<a id="6-06_autoformalization_and_faithfulness"></a>
## 6. 自动形式化与忠实性  Autoformalization & Faithfulness

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|-------|-------|------|
| 1 | LeanMarathon: Toward Reliable AI Co-Mathematicians through Long-Horizon Lean Autoformalization | `stage-2` | [2606.05400](https://arxiv.org/abs/2606.05400) | [PDF](06_autoformalization_and_faithfulness/R22_LeanMarathon.pdf) |
| 2 | ReForm: Reflective Autoformalization with Prospective Bounded Sequence Optimization | `stage-2` | [2510.24592](https://arxiv.org/abs/2510.24592) | [PDF](06_autoformalization_and_faithfulness/R23_ReForm.pdf) |
| 3 | ProofFlow: A Dependency Graph Approach to Faithful Proof Autoformalization | `stage-2` | [2510.15981](https://arxiv.org/abs/2510.15981) | [PDF](06_autoformalization_and_faithfulness/R24_ProofFlow.pdf) |
| 4 | Do LLMs Game Formalization? Evaluating Faithfulness in Logical Reasoning | `stage-2` | [2604.19459](https://arxiv.org/abs/2604.19459) | [PDF](06_autoformalization_and_faithfulness/R25_Do_LLMs_Game_Formalization.pdf) |
| 5 | 130k Lines of Formal Topology in Two Weeks: Simple and Cheap Autoformalization for Everyone? | `stage-2` | [2601.03298](https://arxiv.org/abs/2601.03298) | [PDF](06_autoformalization_and_faithfulness/R26_130k_Formal_Topology_Two_Weeks.pdf) |
| 6 | Evaluating the Robustness of Proof Autoformalization in Lean 4 | `stage-2` | [2606.14867](https://arxiv.org/abs/2606.14867) | [PDF](06_autoformalization_and_faithfulness/R39_Robustness_Proof_Autoformalization.pdf) |
| 7 | Theory-Level Autoformalization: From Isolated Statements to Unified Formal Knowledge Bases | `stage-3` | [2607.13292](https://arxiv.org/abs/2607.13292) | [PDF](06_autoformalization_and_faithfulness/S3_03_Theory_Level_Autoformalization.pdf) |
| 8 | Formalizing Mathematics at Scale | `stage-3` | [2605.29955](https://arxiv.org/abs/2605.29955) | [PDF](06_autoformalization_and_faithfulness/S3_04_Formalizing_Mathematics_at_Scale_Meta.pdf) |
| 9 | FormalRx: Rectify and eXamine Semantic Failures in Autoformalization | `stage-3` | [2607.04655](https://arxiv.org/abs/2607.04655) | [PDF](06_autoformalization_and_faithfulness/S3_05_FormalRx_Semantic_Failures.pdf) |
| 10 | Faults in Our Formal Benchmarking: Dataset Defects and Evaluation Failures in Lean Theorem Proving | `stage-3` | [2606.29493](https://arxiv.org/abs/2606.29493) | [PDF](06_autoformalization_and_faithfulness/S3_06_Faults_in_Formal_Benchmarking.pdf) |
| 11 | Beyond Compilation: Evaluating Faithful Natural-Language-to-Lean Statement Formalization | `stage-3` | [2606.31002](https://arxiv.org/abs/2606.31002) | [PDF](06_autoformalization_and_faithfulness/S3_07_Beyond_Compilation_Faithful_Statement_Formalization.pdf) |
| 12 | Faithful Autoformalization via Roundtrip Verification and Repair | `stage-3` | [2604.25031](https://arxiv.org/abs/2604.25031) | [PDF](06_autoformalization_and_faithfulness/S3_08_Faithful_Autoformalization_Roundtrip.pdf) |
| 13 | ProofBridge: Auto-Formalization of Natural Language Proofs in Lean via Joint Embeddings | `stage-3` | [2510.15681](https://arxiv.org/abs/2510.15681) | [PDF](06_autoformalization_and_faithfulness/S3_09_ProofBridge_Joint_Embeddings.pdf) |
| 14 | CriticLean: Critic-Guided Reinforcement Learning for Mathematical Formalization | `stage-3` | [2507.06181](https://arxiv.org/abs/2507.06181) | [PDF](06_autoformalization_and_faithfulness/S3_10_CriticLean_Critic_Guided_RL.pdf) |
| 15 | Divide and Abstract: Autoformalization via Decomposition and Abstraction Learning | `stage-3` | [OpenReview](https://openreview.net/forum?id=NjgaeXNit3) | [PDF](06_autoformalization_and_faithfulness/S3_11_Divide_and_Abstract_ICLR2026.pdf) |
| 16 | Verifiable Auto-Formalization of Mathematics Using a Relaxed Natural Formal Language | `stage-3` | [2606.24443](https://arxiv.org/abs/2606.24443) | [PDF](06_autoformalization_and_faithfulness/S3_12_Relaxed_Natural_Formal_Language.pdf) |
| 17 | Sorries Are Not the Hard Part: An Expert-Review Case Study of a Semi-Autonomous Formalization | `stage-3` | [2606.13925](https://arxiv.org/abs/2606.13925) | [PDF](06_autoformalization_and_faithfulness/S3_13_Sorries_Are_Not_the_Hard_Part.pdf) |
| 18 | LeanArchitect: Automating Blueprint Generation for Humans and AI | `stage-3` | [2601.22554](https://arxiv.org/abs/2601.22554) | [PDF](06_autoformalization_and_faithfulness/S3_14_LeanArchitect_Blueprints.pdf) |
| 19 | Multi-agent Autoformalization of Tensor Network Theory | `stage-3` | [2607.07857](https://arxiv.org/abs/2607.07857) | [PDF](06_autoformalization_and_faithfulness/S3_15_Multiagent_Autoformalization_Tensor_Networks.pdf) |
| 20 | Visored: A Controlled-Natural-Language Prover for LLM-Generated Mathematics | `stage-3` | [2606.17581](https://arxiv.org/abs/2606.17581) | [PDF](06_autoformalization_and_faithfulness/S3_42_Visored_CNL_Prover.pdf) |
| 21 | Decompose, Structure, and Repair: Autoformalization via Operator Trees (DSR) | `stage-4` | [2604.19000](https://arxiv.org/abs/2604.19000) | [PDF](06_autoformalization_and_faithfulness/S4_18_DSR_Operator_Trees.pdf) |
| 22 | DRIFT: Decompose, Retrieve, Illustrate, then Formalize Theorems | `stage-4` | [2510.10815](https://arxiv.org/abs/2510.10815) | [PDF](06_autoformalization_and_faithfulness/S4_19_DRIFT_Decompose_Retrieve_Formalize.pdf) |
| 23 | CRAMF: Automated Formalization via Conceptual Retrieval-Augmented LLMs | `stage-4` | [2508.06931](https://arxiv.org/abs/2508.06931) | [PDF](06_autoformalization_and_faithfulness/S4_20_CRAMF_Conceptual_Retrieval.pdf) |
| 24 | LoC-Decomp: Autoformalization via Logical Concept Decomposition and Iterative Feedback Correction | `stage-4` | [OpenReview](https://openreview.net/forum?id=0KFQ4F9YEH) | [PDF](06_autoformalization_and_faithfulness/S4_21_LoC_Decomp_Concept_Decomposition.pdf) |
| 25 | StepFun-Formalizer: Knowledge-Reasoning Fusion | `stage-4` | [2508.04440](https://arxiv.org/abs/2508.04440) | [PDF](06_autoformalization_and_faithfulness/S4_22_StepFun_Formalizer.pdf) |
| 26 | SITA: A Framework for Structure-to-Instance Theorem Autoformalization | `stage-4` | [2511.10356](https://arxiv.org/abs/2511.10356) | [PDF](06_autoformalization_and_faithfulness/S4_23_SITA_Structure_to_Instance.pdf) |
| 27 | M2F: Automated Formalization of Mathematical Literature at Scale | `stage-4` | [2602.17016](https://arxiv.org/abs/2602.17016) | [PDF](06_autoformalization_and_faithfulness/S4_24_M2F_Literature_Formalization_Scale.pdf) |
| 28 | SHADOWBENCH: Reliable Automatic Evaluation of Semantic Alignment in Autoformalization | `stage-4` | [2608.29270](https://arxiv.org/abs/2608.29270) | [PDF](06_autoformalization_and_faithfulness/S4_25_ShadowBench_Semantic_Alignment.pdf) |
| 29 | Automatic Textbook Formalization | `stage-4` | [2604.03071](https://arxiv.org/abs/2604.03071) | [PDF](06_autoformalization_and_faithfulness/S4_35_Automatic_Textbook_Formalization_Meta.pdf) |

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
| 7 | Tao's Equational Proof Challenge Accepted (Krympa proof minimization) | `stage-3` | [2605.21200](https://arxiv.org/abs/2605.21200) | [PDF](07_retrieval_and_tools/S3_49_Krympa_Proof_Minimization_IJCAR.pdf) |
| 8 | Lean Atlas: An Integrated Proof Environment for Scalable Human-AI Collaborative Formalization | `stage-3` | [2604.16347](https://arxiv.org/abs/2604.16347) | [PDF](07_retrieval_and_tools/S3_50_Lean_Atlas_HumanAI_Environment.pdf) |
| 9 | grind: An SMT-Inspired Tactic for Lean 4 (System Description) | `stage-4` | [DOI](https://doi.org/10.1007/978-3-032-32589-1_7) | [PDF](07_retrieval_and_tools/S4_01_grind_SMT_Tactic_Lean4.pdf) |
| 10 | Premise Selection for a Lean Hammer (LeanHammer) | `stage-4` | [2506.07477](https://arxiv.org/abs/2506.07477) | [PDF](07_retrieval_and_tools/S4_02_LeanHammer_Premise_Selection.pdf) |
| 11 | Keep the Proof State Live: Snapshotting for Efficient Tactic Search in Lean 4 | `stage-4` | [2605.25556](https://arxiv.org/abs/2605.25556) | [PDF](07_retrieval_and_tools/S4_06_Proof_State_Snapshotting.pdf) |

<a id="8-08_reasoning_and_test_time_scaling"></a>
## 8. 推理与测试时扩展  Reasoning & Test-time Scaling

| # | 论文 | 批次 | arXiv | 文件 |
|---|------|------|-------|------|
| 1 | PRISM: Pushing the Frontier of Deep Think via Process Reward Model-Guided Inference | `stage-2` | [2603.02479](https://arxiv.org/abs/2603.02479) | [PDF](08_reasoning_and_test_time_scaling/R29_PRISM_Deep_Think.pdf) |
| 2 | Escaping the Cognitive Well: Efficient Competition Math with Off-the-Shelf Models | `stage-2` | [2602.16793](https://arxiv.org/abs/2602.16793) | [PDF](08_reasoning_and_test_time_scaling/R30_Escaping_Cognitive_Well.pdf) |
| 3 | Understanding and Steering the Cognitive Behaviors of Reasoning Models at Test-Time | `stage-2` | [2512.24574](https://arxiv.org/abs/2512.24574) | [PDF](08_reasoning_and_test_time_scaling/R31_Steering_Cognitive_Behaviors_Reasoning.pdf) |
| 4 | Achieving Gold-Medal-Level Olympiad Reasoning via Simple and Unified Scaling | `stage-3` | [2605.13301](https://arxiv.org/abs/2605.13301) | [PDF](08_reasoning_and_test_time_scaling/S3_31_Gold_Medal_Unified_Scaling.pdf) |
| 5 | Nemotron-Cascade 2: Post-Training LLMs with Cascade RL and Multi-Domain On-Policy Distillation | `stage-3` | [2603.19220](https://arxiv.org/abs/2603.19220) | [PDF](08_reasoning_and_test_time_scaling/S3_32_Nemotron_Cascade2.pdf) |
| 6 | MaxProof: Scaling Mathematical Proof with Generative-Verifier RL and Population-Level Test-Time Search | `stage-3` | [2606.13473](https://arxiv.org/abs/2606.13473) | [PDF](08_reasoning_and_test_time_scaling/S3_33_MaxProof_Generative_Verifier_RL.pdf) |
| 7 | Understanding Performance Gap Between Parallel and Sequential Sampling in Large Reasoning Models | `stage-3` | [2604.05868](https://arxiv.org/abs/2604.05868) | [PDF](08_reasoning_and_test_time_scaling/S3_34_Parallel_vs_Sequential_Sampling_GDM.pdf) |
| 8 | Scaling Generative Verifiers For Natural Language Mathematical Proof Verification And Selection | `stage-3` | [2511.13027](https://arxiv.org/abs/2511.13027) | [PDF](08_reasoning_and_test_time_scaling/S3_35_Scaling_Generative_Verifiers_NL_Proofs.pdf) |
| 9 | Learning to Self-Verify Makes Language Models Better Reasoners | `stage-3` | [2602.07594](https://arxiv.org/abs/2602.07594) | [PDF](08_reasoning_and_test_time_scaling/S3_36_Learning_to_Self_Verify.pdf) |
| 10 | Do We Need Frontier Models to Verify Mathematical Proofs? | `stage-3` | [2604.02450](https://arxiv.org/abs/2604.02450) | [PDF](08_reasoning_and_test_time_scaling/S3_37_Do_We_Need_Frontier_Models_to_Verify.pdf) |
| 11 | Pseudo-Formalization for Automatic Proof Verification | `stage-3` | [2605.20531](https://arxiv.org/abs/2605.20531) | [PDF](08_reasoning_and_test_time_scaling/S3_41_Pseudo_Formalization_Proof_Verification.pdf) |
| 12 | Pushing the Boundaries of Natural Reasoning: Interleaved Bonus from Formal-Logic Verification | `stage-3` | [2601.22642](https://arxiv.org/abs/2601.22642) | [PDF](08_reasoning_and_test_time_scaling/S3_43_Interleaved_Formal_Logic_Verification.pdf) |
| 13 | Reliable Fine-Grained Evaluation of Natural Language Math Proofs (ProofBench/ProofGrader) | `stage-4` | [2510.13888](https://arxiv.org/abs/2510.13888) | [PDF](08_reasoning_and_test_time_scaling/S4_26_ProofBench_ProofGrader.pdf) |
| 14 | Pessimistic Verification for Open Ended Math Questions | `stage-4` | [2511.21522](https://arxiv.org/abs/2511.21522) | [PDF](08_reasoning_and_test_time_scaling/S4_28_Pessimistic_Verification.pdf) |
| 15 | When to Trust the Cheap Check: Weak and Strong Verification for Reasoning | `stage-4` | [2602.17633](https://arxiv.org/abs/2602.17633) | [PDF](08_reasoning_and_test_time_scaling/S4_29_Weak_Strong_Verification_Routing.pdf) |
| 16 | FaithSieve: Fine-Grained Evaluation of Math Proofs with Faithful Formal Evidence | `stage-4` | [2608.26310](https://arxiv.org/abs/2608.26310) | [PDF](08_reasoning_and_test_time_scaling/S4_30_FaithSieve_Formal_Evidence_Grading.pdf) |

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
| 20 | From Solvers to Research: Large Language Model-Driven Formal Mathematics at the Research Frontier | `stage-3` | [2607.07779](https://arxiv.org/abs/2607.07779) | [PDF](09_research_level_and_discovery/S3_16_From_Solvers_to_Research.pdf) |
| 21 | From Meta Idea to Advanced Mathematical Discovery: Human-AI Co-Discovery of Sign-Embedding Quantum Algorithms | `stage-3` | [2606.24899](https://arxiv.org/abs/2606.24899) | [PDF](09_research_level_and_discovery/S3_17_Sign_Embedding_Human_AI_CoDiscovery.pdf) |
| 22 | MechMath Agent Team: LLM Driven Agents for Mathematical Research | `stage-3` | [2607.04394](https://arxiv.org/abs/2607.04394) | [PDF](09_research_level_and_discovery/S3_18_MechMath_Agent_Team.pdf) |
| 23 | QED: An Open-Source Multi-Agent System for Generating Mathematical Proofs on Open Problems | `stage-3` | [2604.24021](https://arxiv.org/abs/2604.24021) | [PDF](09_research_level_and_discovery/S3_19_QED_MultiAgent_Open_Problems.pdf) |
| 24 | HorizonMath: Measuring AI Progress Toward Mathematical Discovery with Automatic Verification | `stage-3` | [2603.15617](https://arxiv.org/abs/2603.15617) | [PDF](09_research_level_and_discovery/S3_20_HorizonMath.pdf) |
| 25 | Soohak: A Mathematician-Curated Benchmark for Evaluating Research-level Math Capabilities | `stage-3` | [2605.09063](https://arxiv.org/abs/2605.09063) | [PDF](09_research_level_and_discovery/S3_21_Soohak_Research_Benchmark.pdf) |
| 26 | Progress in Formalizing Sphere Packing in Dimension 8 | `stage-3` | [2604.23468](https://arxiv.org/abs/2604.23468) | [PDF](09_research_level_and_discovery/S3_22_Sphere_Packing_Dimension8_Formalization.pdf) |
| 27 | Beyond the Library: An Agentic Framework for Autoformalizing Research Mathematics | `stage-3` | [2606.31134](https://arxiv.org/abs/2606.31134) | [PDF](09_research_level_and_discovery/S3_23_Beyond_the_Library_Research_Autoformalization.pdf) |
| 28 | Doubly Saturated Ramsey Graphs: A Case Study in Computer-Assisted Mathematical Discovery | `stage-3` | [2604.21187](https://arxiv.org/abs/2604.21187) | [PDF](09_research_level_and_discovery/S3_24_Doubly_Saturated_Ramsey_Graphs.pdf) |
| 29 | An automated proof that R(B_8,B_10)=37 | `stage-3` | [2606.05629](https://arxiv.org/abs/2606.05629) | [PDF](09_research_level_and_discovery/S3_25_Automated_Proof_R_B8_B10_37.pdf) |
| 30 | ResearchMath-14K: Scaling Research-Level Mathematics via Agents | `stage-3` | [2605.28003](https://arxiv.org/abs/2605.28003) | [PDF](09_research_level_and_discovery/S3_26_ResearchMath_14K.pdf) |
| 31 | The AI Research Assistant: Promise, Peril, and a Proof of Concept | `stage-3` | [2602.22842](https://arxiv.org/abs/2602.22842) | [PDF](09_research_level_and_discovery/S3_27_AI_Research_Assistant_Proof_of_Concept.pdf) |
| 32 | Early Evidence of Vibe-Proving with Consumer LLMs: A Case Study on Spectral Region Characterization | `stage-3` | [2602.18918](https://arxiv.org/abs/2602.18918) | [PDF](09_research_level_and_discovery/S3_28_Vibe_Proving_Case_Study.pdf) |
| 33 | Self-Supervised Theorem Discovery in a Formal Axiomatic System | `stage-3` | [2606.28747](https://arxiv.org/abs/2606.28747) | [PDF](09_research_level_and_discovery/S3_29_Self_Supervised_Theorem_Discovery.pdf) |
| 34 | Evaluating SageMath-Augmented LLM Agents for Computational and Experimental Mathematics | `stage-3` | [2607.06820](https://arxiv.org/abs/2607.06820) | [PDF](09_research_level_and_discovery/S3_30_SageMath_Augmented_Agents.pdf) |
| 35 | The Station: Autonomous Mathematical Discovery in an Open-World Multi-Agent Environment | `stage-4` | [2608.23691](https://arxiv.org/abs/2608.23691) | [PDF](09_research_level_and_discovery/S4_33_Station_OpenWorld_MultiAgent.pdf) |
| 36 | Bolzano: Case Studies in LLM-Assisted Mathematical Research | `stage-4` | [2604.16989](https://arxiv.org/abs/2604.16989) | [PDF](09_research_level_and_discovery/S4_34_Bolzano_LLM_Assisted_Research.pdf) |
| 37 | ShinkaEvolve: Towards Open-Ended and Sample-Efficient Program Evolution | `stage-4` | [2509.19349](https://arxiv.org/abs/2509.19349) | [PDF](09_research_level_and_discovery/S4_38_ShinkaEvolve_Program_Evolution.pdf) |