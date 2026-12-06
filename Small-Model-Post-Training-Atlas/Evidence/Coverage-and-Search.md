# Coverage and search record

**Window:** December 5, 2024 through December 5, 2026. The scope is publicly documented language-model specialization and adjacent methods that materially affect small-model efficiency. The primary search used web-indexed arXiv, conference proceedings and author/company sites. It included targeted searches of ACL Anthology and OpenReview, technical reports, model cards and training repositories. A separate full-text literature search returned no usable result. No count of all papers in the archives was obtained.

**Selection.** Included records contribute a distinct method, a measured domain application, an implementable recipe, a counterexample or an important disclosure boundary. Search results were screened for a primary source; conference and preprint versions of the same work normally count once. Product cards and technical reports can both be useful but do not constitute independent replication. The CSV uses the source's publication month when identifiable, otherwise a release year, version note or year of documentation relevance. The seven records marked “Foundation outside window” are earlier origin papers. Numerical figures are taken from the named sources, without independent reproduction. Explanatory cautions and proposed experiments are synthesis.

**Coverage limitations.** This is a curated evidence map. Ranked search, English-language discovery and accessible public disclosures limit coverage. It does not enumerate every 2024–26 preprint, Chinese-language paper, corporate experiment or unpublished negative result. A public report may describe a flagship pipeline without disclosing which stages a small student actually received. A new version of a paper or model card can change its claims. Record the model and document revision when implementing. Test-specific quality, percent versus percentage points, parameter accounting, inference and training compute are kept distinct.

## Search log

Representative literal queries from the discovery runs are listed below so a later researcher can rerun or extend them. Search ranking changes over time. Company names, domains, algorithm names, parameter counts and recent publication months were varied across runs.

- site:linkedin.com/blog/engineering multi teacher distillation small language model job search ranking 2026 model parameters
- site:ai.meta.com Llama 4 post training lightweight SFT online RL DPO Llama 2025
- site:openai.com reinforcement fine tuning grader small models o4-mini customers finance accuracy 2025
- site:anthropic.com research distill small models introspection distillation constitutional classifiers synthetic data 2025 2026
- site:deepmind.google Gemma 3 technical report distillation reinforcement learning post training Gemma 4 2026
- site:microsoft.com Phi-4 mini reasoning training distillation 3.8B reinforcement learning
- site:allenai.org Olmo 3 Think Instruct 7B DPO RLVR Dolci 2025
- site:huggingface.co/spaces/HuggingFaceTB smol3 SmolLM3 mid training post training 3B
- arxiv 2025 2026 finance financial reasoning small language models reinforcement learning Fin-R1 Fin-o1 FinQA 7B
- arxiv medical reasoning small models MedReason OpenMedReasoning 8B verifiable reinforcement learning 2025
- arxiv SWE-smith SWE-Gym 7B 32B openhands agent fine tuning resolved 2025
- arxiv XiYan SQL OmniSQL 7B synthetic data execution reinforcement learning text to SQL 2025
- site:thinkingmachines.ai on policy distillation student rollouts reverse KL 2025
- arxiv self-distillation policy optimization SDPO rich feedback 2026 token level
- arxiv DAPO open source LLM reinforcement learning at scale 32B clip higher dynamic sampling
- arxiv Group Sequence Policy Optimization Qwen MoE sequence level 2025
- arxiv Understanding R1-Zero-Like Training A Critical Perspective Dr GRPO length bias
- arxiv Training Language Models to Reason Efficiently ThinkPrune 1.5B 7B token reduction
- arxiv L1 controlling how long a reasoning model thinks length controlled policy optimization 2025
- arxiv Huginn Scaling up Test-Time Compute with Latent Reasoning recurrent depth 3.5B Huginn post training
- arxiv DeepSeek V2 Lite 16B GLM 4.7 Flash 30B A3B technical report Z.ai flash model card
- site:moonshotai.github.io Kimi Linear 48B 3B reinforcement learning training report
- MiniMax M1 456B total lightning attention CISPO arxiv
- site:arxiv.org GLM-Z1-9B GLM-4-32B-0414 technical report GLM-4.5 Air total parameters
- arxiv Seed1.5-Thinking ByteDance 20B active total reinforcement learning
- site:github.com PaddlePaddle ERNIE 4.5 21B A3B post training SFT DPO
- site:huggingface.co tencent Hunyuan A13B 80B post training fast slow thinking
- site:mistral.ai Magistral small 24B reinforcement learning reasoning 2025
- site:machinelearning.apple.com Apple Intelligence foundation language models 2025 3B post training rejection sampling reinforcement learning
- IBM Granite 4.0 H small 32B 9B post training instruction tuning model card
- Amazon Nova Micro distillation Amazon Bedrock model distillation Amazon Science small model reasoning post training Nova 2025 2026
- DeepSeek-R1 Incentivizing Reasoning Capability LLMs via Reinforcement Learning arxiv 2501.12948
- site:openai.com introducing gpt-oss 20b 3.6b active post training reinforcement learning
- Gemma 4 technical report post-training distillation Gemma 4 E2B total parameters embeddings arxiv
- 2026 November arxiv small language models post-training domain specialization distillation token efficiency October 2026 4B reinforcement learning
- 2025 2026 survey post training large language models reinforcement learning preference alignment distillation survey arxiv taxonomy
- 2025 arxiv preference optimization small language models SimPO DPO ORPO KTO comparison preference alignment length controlled dataset
- Lessons of Developing Process Reward Models in Mathematical Reasoning arxiv Qwen 2025 PRM
- Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model arxiv pass k 2025
- Salesforce xLAM 2 3B 1B blog multi turn function calling data generation APIGen-MT 2025
- Search-R1 training LLMs to reason and leverage search engines reinforcement learning arxiv 3B 7B
- 2025 arxiv domain adaptive continued pretraining small language models financial legal domain catastrophic forgetting instruction tuning
- LoRA without regret thinking machines rank reinforcement learning full fine tuning 2025
- SaulLM 2025 2026 small legal language model 7B legal reinforcement learning arxiv LegalReasoner
- looped transformer post training convert pretrained LLM looping layers fine tuning LoopLM Mixture of Recursions 2025 arxiv
- LLaDA 8B supervised fine tuning masked diffusion language model arxiv post training reinforcement learning d1
- 2026 post-training Qwen3.5 small model on-policy distillation Qwen3.5 4B 2026 Alibaba official blog
- site:nvidia.com Nemotron 3 Nano 30B 3B multi environment reinforcement learning post training
- site:aclanthology.org 2025 2026 small language models distillation task specific cost reasoning tokens domain
- site:openreview.net 2026 reinforcement learning small language models reasoning token efficiency distillation conference
- 2025 2026 small language models classification 135M few shot distillation SetFit ModernBERT company classification model Distil Labs arxiv model2vec
- s1 simple test time scaling 1000 samples 32B arxiv
- DeepScaleR 1.5B preview 17K AIME 43.1 SkyThought 2025 original blog
- 2025 arxiv Qwen3 embedding reranker multi stage contrastive learning model merging 0.6B
- NVIDIA Minitron pruning distillation 2025 Nemotron H width depth pruning distillation arxiv 8B
- site:cohere.com/blog command a small model translation aya expanse 8B 2025 tiny aya 3.35B 2026 post training
- site:x.ai grok 3 reinforcement learning technical reasoning small model mini training disclosure
- DeepSeek V4 Flash total active parameters official technical report Hugging Face
- site:anthropic.com research reward hacking reinforcement learning sycophancy 2025 training environments
- 2025 reinforcement learning from AI feedback rubrics general domain rubric rewards small models arxiv rubrics as rewards
- Absolute Zero Reinforced Self-play Reasoner arxiv 7B propose solve code execution
- arxiv model merging domain specialization 2025 2026 small language models domain experts merge post training
- 2025 2026 context distillation retrieval augmented fine tuning small language models long document citation arxiv domain contextual distillation
- site:arxiv.org knowledge in the harness reliability in the weights Gemma 12B
- site:arxiv.org December 2026 December 1 2026 post-training small language model reinforcement learning distillation 4B before:2026-12-06
- December 2024 post-training small language model alignment iterative DPO 7B December 2024 arxiv iterative preference SimPO self reward SPIN
- 2025 arxiv REINFORCE++ RLOO REBEL critic free PPO RLHF LLM efficient reinforcement learning
- 2025 iterative preference optimization self reward online DPO small models Meta iterative preference learning arxiv
- 2025 Gemma 3 quantization aware training QAT Google 4 bit post training int4 fine tune
- 2025 enterprise small language model distillation Intuit transaction categorization fine tuning Intuit financial LLM GenOS engineering proprietary benchmarks
- Airbnb CASTLE training natural language search before the first real query synthetic relevance Airbnb blog
- 2026 self-distillation enables continual learning in language models SDFT arxiv Qwen 8B
- Direct Preference Optimization Your Language Model is Secretly a Reward Model arxiv LoRA QLoRA original papers
- 2025 arxiv PaddleOCR-VL 0.9B document parsing post training SFT reinforcement learning Baidu
- Magistral arxiv Mistral Small 24B distillation RL from Magistral Medium publicly available pipeline
- legal reasoning reinforcement learning 2025 2026 7B LexR1 legal outcome verification arxiv Legal-R1 small language model legal reasoning
- QLoRA efficient finetuning of quantized LLMs arxiv 2305.14314 4-bit low rank
- KTO model alignment as prospect theoretic optimization ORPO monolithic preference optimization 2024 arxiv
- 2026 december 2025 small model enterprise RAG retrieval augmented fine-tuning RAFT adapting language model domain specific RAG arxiv
- Back to Basics Revisiting REINFORCE Style Optimization for Learning from Human Feedback in LLMs RLOO 2024 arxiv
- 2025 2026 learning to defer small language models train router cascade large model on demand RouteLLM cascade cost FrugalGPT small large language models

## How to extend the register

Give each new source a stable ID. Capture the student, architecture, total/active parameter counts if known, training stages, type of feedback, comparator, task, metrics, and evidence status. For a production claim, record actual traffic, latency percentile, hardware, numerical precision and the denominator in its cost estimate when available. For a new algorithm, compare with the baselines from the same paper before comparing across papers. Keep novel negative results even when they do not add a model to the shortlist.

