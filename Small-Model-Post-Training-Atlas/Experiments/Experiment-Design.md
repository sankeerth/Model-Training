# Design a small-model experiment

## Choose the minimum useful model

For a score or label, compare a conventional classifier or encoder, a compact distilled ranker, and a small decoder restricted to the label space. For structured generation, start with a capable 1–4B instruction model and compare with a 7–8B control. Move to 14–32B or 70–72B if a well-labeled slice exposes a capability gap and the larger baseline closes it. This is a proposed test order, not a scientific scaling threshold. [A01](https://airbnb.tech/ai-ml/frontier-quality-at-1-of-the-cost-a-production-benchmark-of-llm-classifiers/) [A02](https://www.linkedin.com/blog/engineering/infrastructure/the-training-infrastructure-behind-ai-powered-job-search-eight-x-faster-multi-teacher-distillation) [A04](https://www.salesforce.com/blog/xlam-large-action-models-v2/) [B02](https://arxiv.org/abs/2505.09388)

## Example experiment: a finance specialist

**Contract.** Input is a dated filing excerpt and a question. Output is a JSON object containing value, unit, period, cited evidence and an abstention flag. A correct number with a wrong period fails. Keep the retrieval context fixed across the first experiments. Examples without adequate evidence have a separate expected abstention outcome. [A07](https://arxiv.org/abs/2503.16252) [A08](https://arxiv.org/abs/2609.10113)

| Arm | What changes | What its comparison answers |
|---|---|---|
| 0. Baselines | Deterministic extraction where applicable, prompted 1–4B, prompted 7–8B, and a strong teacher on the same held-out inputs | Which failures come from parsing, retrieval, model ability or unclear labels? |
| 1. Supervised student | Use a training split with source-grounded gold outputs. Start with LoRA and log trainable parameters and peak memory. | Does training capture the task better than a prompt? |
| 2. Offline distillation | Same base and prompt pool; generate several teacher answers, verify evidence and arithmetic, then train on accepted outputs. | Does scalable supervision help at fixed student tokens? How much does teacher generation add? |
| 3. Preferences | From the same candidate pool, build paired answers differing in one meaningful error. Train with DPO from arm 1 or 2. | Do preferences resolve ambiguity beyond demonstrations? |
| 4. Outcome RL | From the same chosen starting checkpoint as the comparator, sample student answers and grade value, period, units and evidence. Record degenerate groups. | Does exploration help beyond equal-budget additional SFT or verified rejection sampling? |
| 5. Rich feedback | On failed answers feed the teacher view the exact mismatch; distill corrections on student prefixes. | Does a dense signal help more per GPU-hour than a scalar reward? |
| 6. Efficiency | On the best correct model compare direct answer, trained token budgets, and deployment precision. | What is the cheapest configuration that still meets the quality and p95 requirements? |

Freeze the test set first. Use validation to select thresholds, hyperparameters, model sizes and stopping points. Report paired uncertainty on common questions, with resampling clustered by filing or issuer where appropriate. A question sampled 32 times supplies 32 attempts on one question; those attempts are not 32 independent questions. Hold test prompts and all paraphrased siblings out of teacher generation and tuning. Keep some hard cases as a permanent regression suite.

## What to record per run

| Dimension | Minimum useful record |
|---|---|
| Provenance | Student and teacher revision, data snapshot and license, prompt/template, grader version, train/validation/test split rule and overlap audit |
| Training | Full or adapter update, adapter rank and layers, precision, context length, learning rate, seed, training tokens, GPU type/count, peak memory, GPU-hours |
| Generation during training | Number of prompts, samples per prompt, generated tokens including discarded samples, teacher calls, verifier cost, acceptance rate, wall time |
| Quality | Main metric, per-slice errors, calibrated operating point, abstention coverage, general-skill retention and strongest comparator |
| Inference | Input, reasoning and answer tokens; complete-response p50/p95/p99; throughput at target concurrency; tool calls, retries and escalations |
| Economics | Cost per 1,000 requests and per successful task at matched quality, including GPU idle time, API fees, retries, review and amortized training |

**Break-even example (illustrative).** With $3,000 incremental labeling and training cost, a hosted baseline at $0.012 per request and a specialist at $0.002 per request yields 300,000 requests to recover the upfront cost. This assumes both satisfy the quality target and the specialist’s per-request cost already allocates infrastructure at the forecast load. If instead paying a fixed monthly GPU bill, compute monthly savings as volume × (API price minus variable specialist price) minus monthly fixed cost. Only positive monthly savings recover the upfront cost. Do not charge for the same GPU in both terms. [A01](https://airbnb.tech/ai-ml/frontier-quality-at-1-of-the-cost-a-production-benchmark-of-llm-classifiers/)

**Decision rule.** Select the least expensive candidate meeting the predeclared quality, critical-slice and latency thresholds. If no candidate clears them, inspect the shared failures. Missing evidence suggests retrieval or input repair; systematic calculation errors suggest tools or verified training; choosing the wrong final action despite a good plan suggests supervised action or trajectory feedback. If the small model already clears the thresholds, ending the experiment there is a valid result.

