# Small-model post-training atlas

**Research cutoff · December 5, 2026.** This catalog is for choosing how to specialize a language model below 90B total parameters. The strongest starting point is the task’s output. A policy score, a ranked list, a financial calculation and a working code change call for different targets, different graders and different measurements of success.

## Three results worth reading first

| Problem | What the team changed | What the evidence supports |
|---|---|---|
| Airbnb needed to decide whether content violates a policy before publication | Fine-tuned Gemma 4 E2B on hundreds of thousands of domain examples and used label scores to set a decision threshold | Max F1 rose from 0.563 to 0.902. About 35 ms median and 85 ms p99. At its traffic, a single RTX Pro 6000 cost roughly 1% of selected frontier API alternatives. [A01](https://airbnb.tech/ai-ml/frontier-quality-at-1-of-the-cost-a-production-benchmark-of-llm-classifiers/) [B12](https://arxiv.org/abs/2607.02770) |
| LinkedIn needed to rank many jobs for each search | Distilled relevance, engagement and representation signals into one 0.6B student | Near-teacher quality and about 22,000 scoring requests/s/GPU. Reusing teacher outputs cut a training iteration from about 45 hours to under five. [A02](https://www.linkedin.com/blog/engineering/infrastructure/the-training-infrastructure-behind-ai-powered-job-search-eight-x-faster-multi-teacher-distillation) |
| A finance team wanted better reasoning without losing what the base already knew | Compared ordinary SFT, self-distilled SFT, weight interpolation and GRPO against the starting checkpoint | Ordinary SFT lost 3.2–4.0 aggregate FINESSE points in the selected comparisons. On Qwen3.5-4B, self-distillation gained 2.8 points over the start. [A08](https://arxiv.org/abs/2609.10113) |

## Choose a reading path

| If you want to… | Read |
|---|---|
| Choose the next training experiment | [Training methods](Methods/Training-Methods.md), then [Experiment design](Experiments/Experiment-Design.md) |
| Understand RL, reward models, GRPO and distillation | [Reinforcement learning and feedback](Methods/Reinforcement-Learning.md) |
| Choose between a dense, sparse, looping or Flash model | [Architectures and efficiency](Methods/Architectures-and-Efficiency.md) |
| See what worked in finance, health, software, legal or ranking | [Domain case studies](Evidence/Domain-Case-Studies.md) |
| Compare what individual labs disclosed | [Company training recipes](Evidence/Company-Recipes.md) |
| Filter sources by method, name or model size | Open Atlas.html or the [CSV register](Evidence/Source-Register.csv) |
| Understand the search and its limits | [Coverage and search log](Evidence/Coverage-and-Search.md) |

**Scope.** The register has 79 source records: 16 application studies, 24 lab or release records and 39 methods or foundations. Seven earlier works explain origins. Other records include research from the two-year window and living documentation for relevant releases. Some records concern the same model or dataset. These counts describe the curated register, not the number of independent experiments. Proprietary and oversized models appear where their public documentation informs a method comparison. Measurements are author-reported. No model was trained or benchmarked for this atlas.

