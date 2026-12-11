# Collaborative Inference in the Era of Large Language Models: Methods, Applications, and Challenges

<p align="center">
  <img alt="Paper entries: 150" src="https://img.shields.io/badge/Paper%20entries-150-2563EB?style=flat-square">
  <img alt="Research areas: 6" src="https://img.shields.io/badge/Research%20areas-6-0F766E?style=flat-square">
  <img alt="Coverage: 2021–2026" src="https://img.shields.io/badge/Coverage-2021--2026-64748B?style=flat-square">
</p>

A companion bibliography for the survey on collaborative inference with large language models. It covers four levels of information sharing, applications in robotics, software development, scientific discovery, and healthcare, and methods for efficiency, privacy, and safety.

## Contents

| Research area | Paper entries | Coverage |
| :--- | ---: | :---: |
| [Collaboration via Input Sharing](#collaboration-via-input-sharing) | 23 | 2023–2026 |
| [Collaboration via Hidden Representation Sharing](#collaboration-via-hidden-representation-sharing) | 4 | 2025–2026 |
| [Collaboration via Logit Sharing](#collaboration-via-logit-sharing) | 29 | 2021–2026 |
| [Collaboration via Output Sharing](#collaboration-via-output-sharing) | 55 | 2021–2026 |
| [Applications](#applications) | 35 | 2023–2026 |
| [Efficiency, Privacy and Safety](#efficiency-privacy-and-safety) | 25 | 2021–2026 |

> Papers are listed by publication year, newest first within each topic. The overall count uses distinct papers. A paper can appear in multiple sections when it is relevant to each.

---

## Collaboration via Input Sharing

**23 paper entries** · 2023–2026

### Input Routing

**13 paper entries** · 2024–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **S-DAG** | S-DAG: A Subject-Based Directed Acyclic Graph for Multi-Agent Heterogeneous Reasoning | AAAI 2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i35.40180) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **PickLLM** | PickLLM: Context-Aware RL-Assisted Large Language Model Routing | AAAI SEAS Workshop 2025 | [**Paper**](https://link.springer.com/chapter/10.1007/978-981-96-8912-5_11) |
| **GraphRouter** | GraphRouter: A Graph-based Router for LLM Selections | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/41b6674c28a9b93ec8d22a53ca25bc3b-Abstract-Conference.html) · [**Code**](https://github.com/ulab-uiuc/GraphRouter) |
| **CSCR** | Cost-Aware Contrastive Routing for LLMs | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-5202) |
| **RadialRouter** | RadialRouter: Structured Representation for Efficient and Robust Large Language Models Routing | Findings of EMNLP 2025 | [**Paper**](https://aclanthology.org/2025.findings-emnlp.787/) |
| **EmbedLLM** | EmbedLLM: Learning Compact Representations of Large Language Models | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bf5e4b85d203481d6e37bd32d9600162-Abstract-Conference.html) |
| **RouteLLM** | RouteLLM: Learning to Route LLMs from Preference Data | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5503a7c69d48a2f86fc00b3dc09de686-Abstract-Conference.html) · [**Code**](https://github.com/lm-sys/RouteLLM) |
| **Division-of-Thoughts (DoT)** | Division-of-Thoughts: Harnessing Hybrid Language Model Synergy for Efficient On-Device Agents | WWW 2025 | [**Paper**](https://doi.org/10.1145/3696410.3714765) |
| **Lookahead Routing** | Lookahead Routing for Large Language Models | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-1976) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Hybrid LLM** | Hybrid LLM: Cost-Efficient and Quality-Aware Query Routing | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/b47d93c99fa22ac0b377578af0a1f63a-Abstract-Conference.html) |
| **TensorOpera Router** | TensorOpera Router: A Multi-Model Router for Efficient LLM Inference | EMNLP Industry Track 2024 | [**Paper**](https://aclanthology.org/2024.emnlp-industry.34/) |
| **OrchestraLLM** | OrchestraLLM: Efficient Orchestration of Language Models for Dialogue State Tracking | NAACL 2024 | [**Paper**](https://aclanthology.org/2024.naacl-long.79/) |
| **RouterDC** | RouterDC: Query-Based Router by Dual Contrastive Learning for Assembling Large Language Models | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7a641b8ec86162fc875fb9f6456a542f-Abstract-Conference.html) |

### Cascading

**10 paper entries** · 2023–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Privacy-Preserved LLM Cascade via CoT-Enhanced Policy Learning | WSDM 2026 | [**Paper**](https://doi.org/10.1145/3773966.3777920) |
| **ModelSwitch** | Do We Truly Need So Many Samples? Multi-LLM Repeated Sampling Efficiently Scales Test-Time Compute | AAAI 2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i24.39094) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **C3PO** | C3PO: Optimized Large Language Model Cascades with Probabilistic Cost Constraints for Reasoning | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-2832) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **FrugalGPT** | FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance | TMLR 2024 | [**Paper**](https://openreview.net/forum?id=cSimKw5p6R) · [**Code**](https://github.com/stanford-futuredata/FrugalGPT) |
| **Mixture of Thought (MoT)** | Large Language Model Cascades with Mixture of Thought Representations for Cost-Efficient Reasoning | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5de11e930c1bbfda5d4fc9d2b0924032-Abstract-Conference.html) |
| **TREACLE** | Efficient Contextual LLM Cascades through Budget-Constrained Policy Learning | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a6deba3b2408af45b3f9994c2152b862-Abstract-Conference.html) |
| **AutoMix** | AutoMix: Automatically Mixing Language Models | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ecda225cb187b40ea8edc1f46b03ffda-Abstract-Conference.html) |
| **EcoAssistant** | EcoAssistant: Using LLM Assistants More Affordably and Accurately | ICLR Workshop on LLM Agents 2024 | [**Paper**](https://openreview.net/forum?id=JCpHCecgqf) |
| **Chow-Quantile** | Language Model Cascades: Token-Level Uncertainty And Beyond | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/11f5520daf9132775e8604e89f53925a-Abstract-Conference.html) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | When Does Confidence-Based Cascade Deferral Suffice? | NeurIPS 2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1f09e1ee5035a4c3fe38a5681cae5815-Abstract-Conference.html) |

---

## Collaboration via Hidden Representation Sharing

**4 paper entries** · 2025–2026

### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Command-V** | Command-V: Training-Free Representation Finetuning Transfer | ICLR 2026 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b5dd2fb3542ebe92d448aaa93cf73d23-Abstract-Conference.html) |
| **Interlat** | Enabling Agents to Communicate Entirely in Latent Space | ACL 2026 | [**Paper**](https://aclanthology.org/2026.acl-long.1248/) |

### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Communicating Activations Between Language Model Agents | ICML 2025 | [**Paper**](https://proceedings.mlr.press/v267/ramesh25a.html) |
| - | Activation Space Interventions Can Be Transferred Between Large Language Models | ICML 2025 | [**Paper**](https://proceedings.mlr.press/v267/oozeer25a.html) |

---

## Collaboration via Logit Sharing

**29 paper entries** · 2021–2026

### Model-Heterogeneous Methods

**12 paper entries** · 2021–2025

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Induce-then-Contrast Decoding (ICD)** | Alleviating Hallucinations of Large Language Models through Induced Hallucinations | Findings of NAACL 2025 | [**Paper**](https://aclanthology.org/2025.findings-naacl.459/) |
| **CoLD** | Enhancing Learned Knowledge in LoRA Adapters through Efficient Contrastive Decoding on Ascend NPUs | KDD 2025 | [**Paper**](https://doi.org/10.1145/3711896.3737215) |
| **MACD** | Multi-Amateur Contrastive Decoding for Text Generation | I2ITCON 2025 | [**Paper**](https://doi.org/10.1109/i2itcon65200.2025.11210654) |
| **DCD** | Decoupling Contrastive Decoding: Robust Hallucination Mitigation in Multimodal Large Language Models | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-5559) |
| **Uncertainty-Aware Contrastive Decoding** | Uncertainty-Aware Contrastive Decoding | Findings of ACL 2025 | [**Paper**](https://aclanthology.org/2025.findings-acl.1352/) |
| **TokenSwap** | TokenSwap: A Lightweight Method to Disrupt Memorized Sequences in LLMs | NeurIPS 2025 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2025/hash/89ebd3f15652b172085e28732aa6b9ec-Abstract-Conference.html) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Decoding with Limited Teacher Supervision Requires Understanding When to Trust the Teacher | EMNLP 2024 | [**Paper**](https://aclanthology.org/2024.emnlp-main.693/) |
| **Cross-Model Control (CMC)** | Cross-model Control: Improving Multiple Large Language Models in One-time Training | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9856b5d30ac61ab744fdab6f67d874e4-Abstract-Conference.html) |
| **Proxy Tuning** | Tuning Language Models by Proxy | COLM 2024 | [**Paper**](https://proceedings.colm.cc/paper_files/paper/2024/hash/507b4aacefe5325908e24f042617b741-Abstract-Conference.html) · [**Code**](https://github.com/alisawuffles/proxy-tuning) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Contrastive Decoding (CD)** | Contrastive Decoding: Open-ended Text Generation as Optimization | ACL 2023 | [**Paper**](https://aclanthology.org/2023.acl-long.687/) · [**Code**](https://github.com/XiangLi1999/ContrastiveDecoding) |
| **Contrastive Decoding (CD)** | Contrastive Decoding Improves Reasoning in Large Language Models | arXiv, 2023 | [**Paper**](https://arxiv.org/abs/2309.09117) |

#### 2021

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DExperts** | DExperts: Decoding-Time Controlled Text Generation with Experts and Anti-Experts | ACL 2021 | [**Paper**](https://aclanthology.org/2021.acl-long.522/) · [**Code**](https://github.com/alisawuffles/DExperts) |

### Representation-Heterogeneous Methods

**17 paper entries** · 2022–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ACD** | Safety Alignment of Large Language Models via Contrasting Safe and Harmful Distributions | AAAI 2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i41.40785) |
| **ASCD** | ASCD: Attention-Steerable Contrastive Decoding for Reducing Hallucination in MLLM | AAAI 2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i12.38000) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CLeHe** | Entropy-Based Decoding for Retrieval-Augmented Large Language Models | NAACL 2025 | [**Paper**](https://aclanthology.org/2025.naacl-long.236/) |
| **Octopus** | Octopus: Alleviating Hallucination via Dynamic Contrastive Decoding | CVPR 2025 | [**Paper**](https://openaccess.thecvf.com/content/CVPR2025/papers/Suo_Octopus_Alleviating_Hallucination_via_Dynamic_Contrastive_Decoding_CVPR_2025_paper.pdf) |
| **Ensemble Decoding (ED)** | Do You Keep an Eye on What I Ask? Mitigating Multimodal Hallucination via Attention-Guided Ensemble Decoding | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/637b275a6e65924719198188fc939632-Abstract-Conference.html) |
| **ConVis** | ConVis: Contrastive Decoding with Hallucination Visualization for Mitigating Hallucinations in Multimodal Large Language Models | AAAI 2025 | [**Paper**](https://doi.org/10.1609/aaai.v39i6.32689) |
| **CoCI** | Making LVLMs Look Twice: Contrastive Decoding with Contrast Images | MAGMaR Workshop 2025 | [**Paper**](https://aclanthology.org/2025.magmar-1.6/) |
| **PCD** | Mitigating Posterior Salience Attenuation in Long-Context LLMs with Positional Contrastive Decoding | ACL 2025 | [**Paper**](https://aclanthology.org/2025.acl-short.58/) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ROSE** | ROSE Doesn't Do That: Boosting the Safety of Instruction-Tuned Large Language Models with Reverse Prompt Contrastive Decoding | Findings of ACL 2024 | [**Paper**](https://aclanthology.org/2024.findings-acl.814/) |
| **Source- and Language-Contrastive Decoding** | Mitigating Hallucinations and Off-target Machine Translation with Source-Contrastive and Language-Contrastive Decoding | EACL 2024 | [**Paper**](https://aclanthology.org/2024.eacl-short.4/) |
| **CAD** | Trusting Your Evidence: Hallucinate Less with Context-aware Decoding | NAACL 2024 | [**Paper**](https://aclanthology.org/2024.naacl-short.69/) |
| - | Enhancing Contextual Understanding in Large Language Models through Contrastive Decoding | NAACL 2024 | [**Paper**](https://aclanthology.org/2024.naacl-long.237/) |
| **VCD** | Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding | CVPR 2024 | [**Paper**](https://openaccess.thecvf.com/content/CVPR2024/papers/Leng_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_through_Visual_Contrastive_CVPR_2024_paper.pdf) · [**Code**](https://github.com/DAMO-NLP-SG/VCD) |
| **CRG** | Contrastive Region Guidance: Improving Grounding in Vision-Language Models without Training | ECCV 2024 | [**Paper**](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/10172.pdf) |
| **PAI** | Paying More Attention to Image: A Training-Free Method for Alleviating Hallucination in LVLMs | ECCV 2024 | [**Paper**](https://doi.org/10.1007/978-3-031-73010-8_8) |
| **M3ID** | Multi-Modal Hallucination Control by Visual Information Grounding | CVPR 2024 | [**Paper**](https://openaccess.thecvf.com/content/CVPR2024/papers/Favero_Multi-Modal_Hallucination_Control_by_Visual_Information_Grounding_CVPR_2024_paper.pdf) |

#### 2022

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Coherence Boosting** | Coherence boosting: When your pretrained language model is not paying enough attention | ACL 2022 | [**Paper**](https://aclanthology.org/2022.acl-long.565/) |

---

## Collaboration via Output Sharing

**55 paper entries** · 2021–2026

### Speculative Decoding

**19 paper entries** · 2023–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DFlash** | DFlash: Block Diffusion for Flash Speculative Decoding | ICML 2026 | [**Paper**](https://proceedings.mlr.press/v306/chen26bv.html) · [**Code**](https://github.com/z-lab/dflash) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **SpecEdge** | SpecEdge: Scalable Edge-Assisted Serving Framework for Interactive LLMs | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-3101) |
| **EdgeLLM** | EdgeLLM: Fast On-Device LLM Inference with Speculative Decoding | IEEE Transactions on Mobile Computing, 2025 | [**Paper**](https://doi.org/10.1109/tmc.2024.3513457) |
| **PEARL** | PEARL: Parallel Speculative Decoding with Adaptive Draft Length | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/03b1043052700b1a471996b0baf309d4-Abstract-Conference.html) |
| **Block Verification** | Block Verification Accelerates Speculative Decoding | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3e710b42b1a9ed898f607ec0f4fcc971-Abstract-Conference.html) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Medusa** | Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads | ICML 2024 | [**Paper**](https://proceedings.mlr.press/v235/cai24b.html) · [**Code**](https://github.com/FasterDecoding/Medusa) |
| **Hydra** | Hydra: Sequentially-Dependent Draft Heads for Medusa Decoding | COLM 2024 | [**Paper**](https://proceedings.colm.cc/paper_files/paper/2024/hash/af9c083d5d6bf8b860dbe57051c65984-Abstract-Conference.html) |
| **Lookahead Decoding** | Break the Sequential Dependency of LLM Inference Using Lookahead Decoding | ICML 2024 | [**Paper**](https://proceedings.mlr.press/v235/fu24a.html) · [**Code**](https://github.com/hao-ai-lab/LookaheadDecoding) |
| **Draft &amp; Verify** | Draft &amp; Verify: Lossless Large Language Model Acceleration via Self-Speculative Decoding | ACL 2024 | [**Paper**](https://aclanthology.org/2024.acl-long.607/) |
| **REST** | REST: Retrieval-Based Speculative Decoding | NAACL 2024 | [**Paper**](https://aclanthology.org/2024.naacl-long.88/) |
| **N-Grammys** | The N-Grammys: Accelerating Autoregressive Inference with Learning-Free Batched Speculation | NeurIPS ENLSP Workshop 2024 | [**Paper**](https://proceedings.mlr.press/v262/stewart24a.html) |
| **EAGLE** | EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty | ICML 2024 | [**Paper**](https://proceedings.mlr.press/v235/li24bt.html) · [**Code**](https://github.com/SafeAILab/EAGLE) |
| **SpecInfer** | SpecInfer: Accelerating Large Language Model Serving with Tree-Based Speculative Inference and Verification | ASPLOS 2024 | [**Paper**](https://doi.org/10.1145/3620666.3651335) |
| **Sequoia** | Sequoia: Scalable and Robust Speculative Decoding | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ea1f5f0878d43ff4fb8bf64ef4a2326c-Abstract-Conference.html) · [**Code**](https://github.com/Infini-AI-Lab/Sequoia) |
| **DistillSpec** | DistillSpec: Improving Speculative Decoding via Knowledge Distillation | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8766fbc68e1ed1cdef712ce273e0a363-Abstract-Conference.html) |
| **GliDe with a CaPE** | GliDe with a CaPE: A Low-Hassle Method to Accelerate Speculative Decoding | ICML 2024 | [**Paper**](https://proceedings.mlr.press/v235/du24c.html) |
| **CS Drafting** | Cascade Speculative Drafting for Even Faster LLM Inference | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9cb5b083ba4f5ca6bd05dd307a2fb354-Abstract-Conference.html) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Speculative Decoding** | Fast Inference from Transformers via Speculative Decoding | ICML 2023 | [**Paper**](https://proceedings.mlr.press/v202/leviathan23a.html) |
| **SpecTr** | SpecTr: Fast Speculative Decoding via Optimal Transport | NeurIPS 2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/6034a661584af6c28fd97a6f23e56c0a-Abstract-Conference.html) |

### Token-Level Routing

**5 paper entries** · 2024–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **FusionRoute** | Token-Level LLM Collaboration via FusionRoute | ICML 2026 | [**Paper**](https://proceedings.mlr.press/v306/xiong26p.html) |
| **AlphaRouter** | AlphaRouter: Token-level Routing Between SLM and LLM with Reinforcement Learning and Tree Search | ICML 2026 | [**Paper**](https://proceedings.mlr.press/v306/liao26c.html) · [**Code**](https://github.com/StripeLife0217/AlphaRouter) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **R2R** | R2R: Efficiently Navigating Divergent Reasoning Paths with Small-Large Model Token Routing | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-4135) |
| **CITER** | CITER: Collaborative Inference for Efficient Large Language Model Decoding with Token-Level Routing | COLM 2025 | [**Paper**](https://proceedings.colm.cc/paper_files/paper/2025/hash/4290cccf23be59e42a575d026ccbeeb8-Abstract-Conference.html) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Co-LLM** | Learning to Decode Collaboratively with Multiple Language Models | ACL 2024 | [**Paper**](https://aclanthology.org/2024.acl-long.701/) |

### Self-Refinement

**4 paper entries** · 2023–2024

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Self-Debugging** | Teaching Large Language Models to Self-Debug | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/2460396f2d0d421885997dd1612ac56b-Abstract-Conference.html) |
| **CRITIC** | CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/fef126561bbf9d4467dbb8d27334b8fe-Abstract-Conference.html) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Self-Refine** | Self-Refine: Iterative Refinement with Self-Feedback | NeurIPS 2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91edff07232fb1b55a505a9e9f6c0ff3-Abstract-Conference.html) · [**Code**](https://github.com/madaan/self-refine) |
| **RCI** | Language Models can Solve Computer Tasks | NeurIPS 2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/7cc1005ec73cfbaac9fa21192b622507-Abstract-Conference.html) |

### Self-Consistency

**8 paper entries** · 2021–2025

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Reward-Model-Weighted Voting** | Inference Scaling Laws: An Empirical Analysis of Compute-Optimal Inference for LLM Problem-Solving | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8c3caae2f725c8e2a55ecd600563d172-Abstract-Conference.html) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Agent Forest** | More Agents Is All You Need | TMLR 2024 | [**Paper**](https://openreview.net/forum?id=bgzUSZ8aeg) |
| **Self-Agreement** | Just Ask One More Time! Self-Agreement Improves Reasoning of Language Models in (Almost) All Scenarios | Findings of ACL 2024 | [**Paper**](https://aclanthology.org/2024.findings-acl.230/) |
| - | Large Language Monkeys: Scaling Inference Compute with Repeated Sampling | arXiv, 2024 | [**Paper**](https://arxiv.org/abs/2407.21787) · [**Code**](https://github.com/ScalingIntelligence/large_language_monkeys) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Self-Consistency** | Self-Consistency Improves Chain of Thought Reasoning in Language Models | ICLR 2023 | [**Paper**](https://openreview.net/forum?id=1PL1NIMMrw) |
| **Complexity-Based Consistency** | Complexity-Based Prompting for Multi-Step Reasoning | ICLR 2023 | [**Paper**](https://openreview.net/forum?id=yf1icZHC-l9) |
| **DiVeRSe** | Making Language Models Better Reasoners with Step-Aware Verifier | ACL 2023 | [**Paper**](https://aclanthology.org/2023.acl-long.291/) |

#### 2021

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Training Verifiers to Solve Math Word Problems | arXiv, 2021 | [**Paper**](https://arxiv.org/abs/2110.14168) |

### Multi-Agent Collaboration

**19 paper entries** · 2023–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **GroupDebate** | GroupDebate: Enhancing the Efficiency of Multi-Agent Debate Using Group Discussion | AAMAS 2026 | [**Paper**](https://ifaamas.org/Proceedings/aamas2026/pdfs/DSDX8860.pdf) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **AgentPrune** | Cut the Crap: An Economical Communication Pipeline for LLM-based Multi-Agent Systems | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbc461518c59a2a8d64e70e2c38c4a0e-Abstract-Conference.html) |
| **AgentDropout** | AgentDropout: Dynamic Agent Elimination for Token-Efficient and High-Performance LLM-Based Multi-Agent Collaboration | ACL 2025 | [**Paper**](https://aclanthology.org/2025.acl-long.1170/) |
| - | Mindstorms in Natural Language-Based Societies of Mind | Computational Visual Media, 2025 | [**Paper**](https://doi.org/10.26599/cvm.2025.9450460) |
| **EAG** | Explain-Analyze-Generate: A Sequential Multi-Agent Collaboration Method for Complex Reasoning | COLING 2025 | [**Paper**](https://aclanthology.org/2025.coling-main.475/) |
| - | Multi-Agent Collaboration via Evolving Orchestration | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-5502) |
| **Mixture-of-Agents (MoA)** | Mixture-of-Agents Enhances Large Language Model Capabilities | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5434be94e82c54327bb9dcaf7fca52b6-Abstract-Conference.html) |
| - | Learning to Be a Doctor: Searching for Effective Medical Agent Architectures | ACM Multimedia 2025 | [**Paper**](https://doi.org/10.1145/3746027.3755559) |
| **ChatLLM Network** | ChatLLM Network: More Brains, More Intelligence | AI Open, 2025 | [**Paper**](https://doi.org/10.1016/j.aiopen.2025.01.001) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ChatEval** | ChatEval: Towards Better LLM-based Evaluators through Multi-Agent Debate | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25cc3adf8c85f7c70989cb8a97a691a7-Abstract-Conference.html) · [**Code**](https://github.com/thunlp/ChatEval) |
| **Multiagent Debate** | Improving Factuality and Reasoning in Language Models through Multiagent Debate | ICML 2024 | [**Paper**](https://proceedings.mlr.press/v235/du24e.html) |
| **ReConcile** | ReConcile: Round-Table Conference Improves Reasoning via Consensus among Diverse LLMs | ACL 2024 | [**Paper**](https://aclanthology.org/2024.acl-long.381/) |
| **MetaGPT** | MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) · [**Code**](https://github.com/FoundationAgents/MetaGPT) |
| **ChatDev** | ChatDev: Communicative Agents for Software Development | ACL 2024 | [**Paper**](https://aclanthology.org/2024.acl-long.810/) · [**Code**](https://github.com/OpenBMB/ChatDev/tree/chatdev1.0) |
| **MAD** | Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate | EMNLP 2024 | [**Paper**](https://aclanthology.org/2024.emnlp-main.992/) |
| **DyLAN** | A Dynamic LLM-Powered Agent Network for Task-Oriented Agent Collaboration | COLM 2024 | [**Paper**](https://proceedings.colm.cc/paper_files/paper/2024/hash/20c66fe874a5271f3275fb1b58448b23-Abstract-Conference.html) |
| **REFINER** | REFINER: Reasoning Feedback on Intermediate Representations | EACL 2024 | [**Paper**](https://aclanthology.org/2024.eacl-long.67/) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Reflexion** | Reflexion: language agents with verbal reinforcement learning | NeurIPS 2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html) · [**Code**](https://github.com/noahshinn/reflexion) |
| **LLM-Blender** | LLM-Blender: Ensembling Large Language Models with Pairwise Ranking and Generative Fusion | ACL 2023 | [**Paper**](https://aclanthology.org/2023.acl-long.792/) · [**Code**](https://github.com/yuchenlin/LLM-Blender) |

---

## Applications

**35 paper entries** · 2023–2026

### Robotics

**9 paper entries** · 2023–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **HybridVLA** | HybridVLA: Collaborative Diffusion and Autoregression in a Unified Vision-Language-Action Model | ICLR 2026 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/82ad13ec01f9fe44c01cb91814fd7b8c-Abstract-Conference.html) |
| - | Hierarchical Language Models for Semantic Navigation and Manipulation in an Aerial-Ground Robotic System | Advanced Intelligent Systems, 2026 | [**Paper**](https://doi.org/10.1002/aisy.202500640) |
| - | Embodied LLM Agents Learn to Cooperate in Organized Teams | IEEE Transactions on Computational Social Systems, 2026 | [**Paper**](https://doi.org/10.1109/tcss.2025.3637527) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Long-VLA** | Long-VLA: Unleashing Long-Horizon Capability of Vision Language Action Model for Robot Manipulation | CoRL 2025 | [**Paper**](https://proceedings.mlr.press/v305/fan25a.html) |
| **Hi Robot** | Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models | ICML 2025 | [**Paper**](https://proceedings.mlr.press/v267/shi25d.html) |
| **Fast-in-Slow** | Fast-in-Slow: A Dual-System VLA Model Unifying Fast Manipulation within Slow Reasoning | NeurIPS 2025 | [**Paper**](https://papers.neurips.cc/paper_files/paper/2025/hash/8cf3760422b9d4505589a97c8f9569e7-Abstract-Conference.html) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CoELA** | Building Cooperative Embodied Agents Modularly with Large Language Models | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/54b8b4e0b4ba4aad112e84f32e3b5dbb-Abstract-Conference.html) |
| **RoCo** | RoCo: Dialectic Multi-Robot Collaboration with Large Language Models | ICRA 2024 | [**Paper**](https://doi.org/10.1109/icra57147.2024.10610855) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Inner Monologue** | Inner Monologue: Embodied Reasoning through Planning with Language Models | CoRL 2023 | [**Paper**](https://proceedings.mlr.press/v205/huang23c.html) |

### Software Development

**5 paper entries** · 2024–2025

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Croto** | Multi-Agent Collaboration via Cross-Team Orchestration | Findings of ACL 2025 | [**Paper**](https://aclanthology.org/2025.findings-acl.541/) |
| **EvoMAC** | Self-Evolving Multi-Agent Collaboration Networks for Software Development | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/39af4f2f9399122a14ccf95e2d2e7122-Abstract-Conference.html) |
| **EvoScale** | Satori-SWE: Evolutionary Test-Time Scaling for Sample-Efficient Software Engineering | arXiv, 2025 | [**Paper**](https://arxiv.org/abs/2505.23604) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **MetaGPT** | MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) · [**Code**](https://github.com/FoundationAgents/MetaGPT) |
| **ChatDev** | ChatDev: Communicative Agents for Software Development | ACL 2024 | [**Paper**](https://aclanthology.org/2024.acl-long.810/) · [**Code**](https://github.com/OpenBMB/ChatDev/tree/chatdev1.0) |

### Scientific Discovery

**10 paper entries** · 2024–2025

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **The AI Scientist-v2** | The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search | arXiv, 2025 | [**Paper**](https://arxiv.org/abs/2504.08066) · [**Code**](https://github.com/SakanaAI/AI-Scientist-v2) |
| - | Automated Literature Research and Review-Generation Method Based on Large Language Models | National Science Review, 2025 | [**Paper**](https://pmc.ncbi.nlm.nih.gov/articles/PMC12125968/) |
| **CKMAs** | Mixture of Knowledge Minigraph Agents for Literature Review Generation | AAAI 2025 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/34796) |
| **VIRSCI** | Many Heads Are Better Than One: Improved Scientific Idea Generation by A LLM-Based Multi-Agent System | ACL 2025 | [**Paper**](https://aclanthology.org/2025.acl-long.1368/) |
| **ResearchAgent** | ResearchAgent: Iterative Research Idea Generation over Scientific Literature with Large Language Models | NAACL 2025 | [**Paper**](https://aclanthology.org/2025.naacl-long.342/) |
| **SciAgents** | SciAgents: Automating Scientific Discovery through Bioinspired Multi-Agent Intelligent Graph Reasoning | Advanced Materials, 2025 | [**Paper**](https://pmc.ncbi.nlm.nih.gov/articles/PMC12138853/) · [**Code**](https://github.com/lamm-mit/SciAgentsDiscovery) |
| **CycleResearcher** | CycleResearcher: Improving Automated Research via Automated Review | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/0a48036026dc7946ef6033ae14719cc5-Abstract-Conference.html) |
| - | From Replication to Redesign: Exploring Pairwise Comparisons for LLM-Based Peer Review | NeurIPS 2025 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2025/hash/112b00f7916e5e6d27d16927ab9fa0a2-Abstract-Conference.html) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **The AI Scientist** | The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery | arXiv, 2024 | [**Paper**](https://arxiv.org/abs/2408.06292) · [**Code**](https://github.com/SakanaAI/AI-Scientist) |
| **AgentReview** | AgentReview: Exploring Peer Review Dynamics with LLM Agents | EMNLP 2024 | [**Paper**](https://aclanthology.org/2024.emnlp-main.70/) |

### Healthcare

**11 paper entries** · 2024–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CCD** | CCD: Mitigating Hallucinations in Radiology MLLMs via Clinical Contrastive Decoding | Findings of ACL 2026 | [**Paper**](https://aclanthology.org/2026.findings-acl.1755/) |
| **MedAgent-Pro** | MedAgent-Pro: Towards Evidence-based Multi-modal Medical Diagnosis via Reasoning Agentic Workflow | ICLR 2026 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ba1c5356d9164bb64c446a4b690226b0-Abstract-Conference.html) |
| **MedLA** | MedLA: A Logic-Driven Multi-Agent Framework for Complex Medical Reasoning with Large Language Models | AAAI 2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i2.37052) |
| **DynamiCare** | DynamiCare: A Dynamic Multi-Agent Framework for Interactive and Open-Ended Medical Decision-Making | AMIA Joint Summits on Translational Science Proceedings, 2026 | [**Paper**](https://pmc.ncbi.nlm.nih.gov/articles/PMC13274293/) · [**Code**](https://github.com/THEGREATICE/DynamiCare) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Enhancing Diagnostic Capability with Multi-Agents Conversational Large Language Models | npj Digital Medicine, 2025 | [**Paper**](https://doi.org/10.1038/s41746-025-01550-0) |
| - | Enhancing Medical Lung X-Ray Diagnosis through Multi-Agent Vision-Language Model Collaboration | CAIBDA 2025 | [**Paper**](https://doi.org/10.1109/caibda65784.2025.11182822) |
| **KG4Diagnosis** | KG4Diagnosis: A Hierarchical Multi-Agent LLM Framework with Knowledge Graph Enhancement for Medical Diagnosis | AAAI Bridge on AI for Medicine and Healthcare 2025 | [**Paper**](https://proceedings.mlr.press/v281/zuo25a.html) |
| **DDO** | DDO: Dual-Decision Optimization for LLM-Based Medical Consultation via Multi-Agent Collaboration | EMNLP 2025 | [**Paper**](https://aclanthology.org/2025.emnlp-main.1340/) |
| **Tree-of-Reasoning (ToR)** | Tree-of-Reasoning: Towards Complex Medical Diagnosis via Multi-Agent Reasoning with Evidence Tree | ACM Multimedia 2025 | [**Paper**](https://doi.org/10.1145/3746027.3755418) |
| - | Learning to Be a Doctor: Searching for Effective Medical Agent Architectures | ACM Multimedia 2025 | [**Paper**](https://doi.org/10.1145/3746027.3755559) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ALCD** | Mitigating Hallucinations of Large Language Models in Medical Information Extraction via Contrastive Decoding | Findings of EMNLP 2024 | [**Paper**](https://aclanthology.org/2024.findings-emnlp.456/) |

---

## Efficiency, Privacy and Safety

**25 paper entries** · 2021–2026

### Efficiency-Oriented Methods

**11 paper entries** · 2023–2025

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **C3PO** | C3PO: Optimized Large Language Model Cascades with Probabilistic Cost Constraints for Reasoning | NeurIPS 2025 | [**Paper**](https://doi.org/10.52202/085713-2832) |
| **RouteLLM** | RouteLLM: Learning to Route LLMs from Preference Data | ICLR 2025 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5503a7c69d48a2f86fc00b3dc09de686-Abstract-Conference.html) · [**Code**](https://github.com/lm-sys/RouteLLM) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **FrugalGPT** | FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance | TMLR 2024 | [**Paper**](https://openreview.net/forum?id=cSimKw5p6R) · [**Code**](https://github.com/stanford-futuredata/FrugalGPT) |
| **TREACLE** | Efficient Contextual LLM Cascades through Budget-Constrained Policy Learning | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a6deba3b2408af45b3f9994c2152b862-Abstract-Conference.html) |
| **Hybrid LLM** | Hybrid LLM: Cost-Efficient and Quality-Aware Query Routing | ICLR 2024 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/b47d93c99fa22ac0b377578af0a1f63a-Abstract-Conference.html) |
| **SpecInfer** | SpecInfer: Accelerating Large Language Model Serving with Tree-Based Speculative Inference and Verification | ASPLOS 2024 | [**Paper**](https://doi.org/10.1145/3620666.3651335) |
| **GliDe with a CaPE** | GliDe with a CaPE: A Low-Hassle Method to Accelerate Speculative Decoding | ICML 2024 | [**Paper**](https://proceedings.mlr.press/v235/du24c.html) |
| **CS Drafting** | Cascade Speculative Drafting for Even Faster LLM Inference | NeurIPS 2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9cb5b083ba4f5ca6bd05dd307a2fb354-Abstract-Conference.html) |
| **Lookahead Decoding** | Break the Sequential Dependency of LLM Inference Using Lookahead Decoding | ICML 2024 | [**Paper**](https://proceedings.mlr.press/v235/fu24a.html) · [**Code**](https://github.com/hao-ai-lab/LookaheadDecoding) |
| **REST** | REST: Retrieval-Based Speculative Decoding | NAACL 2024 | [**Paper**](https://aclanthology.org/2024.naacl-long.88/) |

#### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Speculative Decoding** | Fast Inference from Transformers via Speculative Decoding | ICML 2023 | [**Paper**](https://proceedings.mlr.press/v202/leviathan23a.html) |

### Privacy-Oriented Methods

**5 paper entries** · 2024–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Collaborative LLM Numerical Reasoning with Local Data Protection | AAAI 2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i41.40779) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **LSRP** | LSRP: A Leader-Subordinate Retrieval Framework for Privacy-Preserving Cloud-Device Collaboration | KDD 2025 | [**Paper**](https://doi.org/10.1145/3711896.3737036) |
| **Con-ReCall** | Con-ReCall: Detecting Pre-training Data in LLMs via Contrastive Decoding | COLING 2025 | [**Paper**](https://aclanthology.org/2025.coling-main.68/) |
| **TokenSwap** | TokenSwap: A Lightweight Method to Disrupt Memorized Sequences in LLMs | NeurIPS 2025 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2025/hash/89ebd3f15652b172085e28732aa6b9ec-Abstract-Conference.html) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CoGenesis** | CoGenesis: A Framework Collaborating Large and Small Language Models for Secure Context-Aware Instruction Following | ACL 2024 | [**Paper**](https://aclanthology.org/2024.acl-long.235/) |

### Safety-Oriented Methods

**9 paper entries** · 2021–2026

#### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ACD** | Safety Alignment of Large Language Models via Contrasting Safe and Harmful Distributions | AAAI 2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i41.40785) |
| **Command-V** | Command-V: Training-Free Representation Finetuning Transfer | ICLR 2026 | [**Paper**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b5dd2fb3542ebe92d448aaa93cf73d23-Abstract-Conference.html) |
| **RedDebate** | RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates | ICML 2026 | [**Paper**](https://proceedings.mlr.press/v306/asad26a.html) |

#### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Activation Space Interventions Can Be Transferred Between Large Language Models | ICML 2025 | [**Paper**](https://proceedings.mlr.press/v267/oozeer25a.html) |
| **PickLLM** | PickLLM: Context-Aware RL-Assisted Large Language Model Routing | AAAI SEAS Workshop 2025 | [**Paper**](https://link.springer.com/chapter/10.1007/978-981-96-8912-5_11) |
| **Nudging** | Nudging: Inference-time Alignment of LLMs via Guided Decoding | ACL 2025 | [**Paper**](https://aclanthology.org/2025.acl-long.623/) |

#### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DETOXIGEN** | Parameter-Efficient Detoxification with Contrastive Decoding | Human-Centered LLM Workshop 2024 | [**Paper**](https://aclanthology.org/2024.hucllm-1.3/) |
| **ROSE** | ROSE Doesn't Do That: Boosting the Safety of Instruction-Tuned Large Language Models with Reverse Prompt Contrastive Decoding | Findings of ACL 2024 | [**Paper**](https://aclanthology.org/2024.findings-acl.814/) |

#### 2021

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DExperts** | DExperts: Decoding-Time Controlled Text Generation with Experts and Anti-Experts | ACL 2021 | [**Paper**](https://aclanthology.org/2021.acl-long.522/) · [**Code**](https://github.com/alisawuffles/DExperts) |
