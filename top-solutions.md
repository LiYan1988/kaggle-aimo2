# Kaggle AIMO 2: Techniques, Models, and Tricks from Top Solutions

A review of the 1st-place NVIDIA, 2nd-place imagination-research, 5th-place, and 9th-place Fast-Math-R1 approaches.

The central finding: success was not just about having the strongest mathematical reasoning model. It was about maximizing correct answers under a strict inference-time compute budget.

- Reasoning model fine-tuning using high-quality mathematical solutions.

- Test-time scaling through multiple independent attempts.

- Self-consistency voting.

- Tool-integrated reasoning (TIR) with Python.

- Quantization, batching, and faster inference engines.

- Adaptive early stopping.

- Reasoning-length optimization using DPO or GRPO.

The competition required solving 50 mathematical problems within a five-hour inference budget.

# 1. Top solutions compared

| Rank | Model | Main techniques | Private score |
|----|----|----|----|
| 1st | Fine-tuned 14B reasoning model | SFT, TIR, TensorRT-LLM, speculative decoding | 34/50 |
| 2nd | DeepSeek-R1-Distill-Qwen-14B | SFT, DPO, self-consistency, early stopping | 31/50 |
| 5th | DeepSeek-R1-Distill-Qwen-14B-AWQ | lmdeploy, quantization, voting | 29/50 |
| 9th | Fast-Math-R1-14B | SFT, GRPO, shorter reasoning | Not verified |

Important observation: 14B models were particularly competitive. Smaller, faster models can generate more candidate solutions in the available time. Larger models may be more accurate per attempt; smaller models allow more voting;

2\. First place: NVIDIA

Score: 34/50. Winning paper: https://arxiv.org/html/2504.16891v1 \| Code: https://github.com/NVIDIA/NeMo-Skills

The team developed OpenMathReasoning, tool-integrated reasoning, and generative solution selection, alongside substantial inference optimization.

## Trick 1: Generate millions of mathematical reasoning trajectories

| Component                           | Size        |
|-------------------------------------|-------------|
| Unique math problems                | 540,000     |
| Long reasoning solutions            | 3.2 million |
| Tool-integrated reasoning solutions | 1.7 million |

The training data originated largely from mathematical problem-solving communities. DeepSeek-R1 and QwQ-32B generated synthetic reasoning solutions.

- Extract mathematical problems.

- Remove unsuitable questions.

- Extract or verify answers.

- Generate multiple reasoning solutions.

- Filter solutions for quality.

- Fine-tune reasoning models.

Key insight: high-quality reasoning trajectories can transfer mathematical reasoning ability into smaller models.

## Trick 2: Tool-Integrated Reasoning (TIR)

Rather than relying entirely on language-model reasoning, the model can derive a formula, generate Python code, execute it, inspect the result, continue reasoning, and produce an answer. This is useful for combinatorics, number theory, modular arithmetic, exhaustive search, and numerical verification.

The team trained selective tool use by generating tool-using solutions, filtering unnecessary executions, training on successful trajectories, iterating, and limiting code calls. Takeaway: tool use should be learned and optimized, not blindly encouraged.

## Trick 3: Generative Solution Selection

Traditional self-consistency chooses the most frequent answer: if 123 receives 12 votes, 456 gets 8, and 789 gets 4, majority voting selects 123. But correlated incorrect assumptions can mislead voting.

NVIDIA researched GenSelect, in which a model compares candidate solutions and selects the most convincing reasoning. Important distinction: GenSelect was reported in the research paper but was not part of the actual winning Kaggle submission.

## Trick 4: Optimize the inference engine

- TensorRT-LLM and speculative decoding.

- Efficient model serving and GPU memory optimization.

- Time-budget management and Python execution integration.

The goal was to maximize useful reasoning within the competition compute limits.

# 3. Second place: imagination-research

Private score: 31/50; public score: 34/50. Repository: https://github.com/imagination-research/aimo2 \| Kaggle notebook: https://www.kaggle.com/code/youyc22/imagination-research-2nd-place-solution/

## Trick 5: SFT followed by DPO

Base model: DeepSeek-R1-Distill-Qwen-14B. Stage 1 used supervised fine-tuning on difficult mathematics from Light-R1 and LIMO, with DeepSeek-R1-generated reasoning trajectories, for eight epochs. SFT improved accuracy but increased reasoning length.

Stage 2 used direct preference optimization (DPO) to encourage efficient reasoning. If two responses are both correct but one uses 15,000 tokens and the other 6,000, the shorter response may be preferable under a time budget. Key insight: optimize accuracy per unit of inference compute, not only pass@1.

## Trick 6: Early stopping

Sample-level stopping: stop a candidate when it produces a usable final answer, such as a valid boxed answer. Question-level stopping: stop generating additional candidates when answer votes stabilize. For instance, 15 votes for 123 versus 2 for 456 and 1 for 789 may justify spending the remaining budget elsewhere.

# 4. Fifth place: Inference optimization

Private score: 29/50. Kaggle discussion: https://www.kaggle.com/c/ai-mathematical-olympiad-progress-prize-2/discussion/574262

Model: DeepSeek-R1-Distill-Qwen-14B-AWQ. Engine: lmdeploy.

| Engine   | Reported throughput |
|----------|---------------------|
| vLLM     | 238 tokens/s        |
| SGLang   | 263 tokens/s        |
| lmdeploy | 304 tokens/s        |

In this configuration, lmdeploy was approximately 28% faster than vLLM. These are configuration-specific benchmarks, not universal engine rankings. Faster inference can yield more candidate solutions without changing weights.

# 5. Ninth place: Fast-Math-R1

Repository: https://github.com/analokmaus/kaggle-aimo2-fast-math-r1

This solution combined SFT on difficult mathematics with GRPO reinforcement learning and rewards favoring correct, efficient solutions. The team reported shorter inference with little loss of accuracy.

| Model                        | AIME 2025 pass@1 | Mean output tokens |
|------------------------------|------------------|--------------------|
| DeepSeek-R1-Distill-Qwen-14B | 49.9%            | 12,310             |
| Fast-Math-R1-14B             | 49.6%            | 9,663              |

These results use a 32,000-token budget. Saving tokens allows more candidate solutions.

# 6. Most transferable techniques

| Technique                           | Expected value | Difficulty |
|-------------------------------------|----------------|------------|
| Self-consistency voting             | High           | Low        |
| Efficient inference engine          | High           | Medium     |
| AWQ/FP8 quantization                | High           | Medium     |
| Question-level early stopping       | High           | Medium     |
| Answer extraction and normalization | High           | Low        |
| Reasoning-length optimization       | High           | High       |
| SFT on high-quality math traces     | High           | High       |
| Tool-integrated reasoning           | High           | High       |
| Adaptive compute allocation         | Promising      | Medium     |
| Generative solution selection       | Promising      | High       |

The first eight techniques are grounded in reviewed solutions. Adaptive compute allocation is a natural extension of time management and early stopping.

# 7. Ideas to experiment with

## Experiment A: Adaptive test-time compute

- Generate four solutions.

- Measure answer agreement.

- Stop if agreement is high.

- Generate more solutions if agreement is low.

- Stop at sufficient confidence or when the budget runs out.

## Experiment B: Diversity-aware voting

Correlated samples can share mistakes. Generate solutions at different temperatures, vary prompts, mix pure and tool-assisted reasoning, cluster similar trajectories, and downweight redundant solutions.

## Experiment C: Train a lightweight solution verifier

Inputs: original problem, candidate solution, extracted answer, and tool results. Outputs: estimated correctness, error classification, or pairwise preference. This is related to GenSelect.

## Experiment D: Optimize accuracy per GPU-second

Efficiency = correctly solved problems / GPU-seconds. Compare quantization formats, batch sizes, reasoning lengths, sampling temperatures, and candidate counts. A less accurate model per sample may win overall.

## Experiment E: Hybrid reasoning and code execution

Route geometry proofs and symbolic derivations toward pure reasoning, and combinatorial enumeration, modular arithmetic, large calculations, and computational checks toward tool-assisted reasoning. A lightweight router can decide whether Python overhead is worthwhile.

# 8. Best resources to study

- imagination-research AIMO 2 repository (SFT, DPO, voting, inference): https://github.com/imagination-research/aimo2

- NVIDIA winning paper (reasoning-data generation, TIR, selection): https://arxiv.org/html/2504.16891v1

- Fifth-place Kaggle discussion (throughput): https://www.kaggle.com/c/ai-mathematical-olympiad-progress-prize-2/discussion/574262

- Fast-Math-R1 repository (shorter reasoning with SFT and GRPO): https://github.com/analokmaus/kaggle-aimo2-fast-math-r1

- Cross-solution overview: https://compsearch.dev/competition/ai-mathematical-olympiad-progress-prize-2/summary?lang=ja

# My biggest takeaways

- Make inference efficient before increasing model size. The 14B solutions illustrate the importance of throughput, quantization, and batching.

- Optimize the full pipeline, including candidate diversity, voting, stopping rules, and answer extraction.

- Treat reasoning tokens as a limited resource. Shorter reasoning can improve the compute-accuracy tradeoff.

A particularly interesting direction is adaptive test-time scaling combined with learned solution verification: dynamically decide how many solutions to generate, whether to use Python, whether further reasoning is worthwhile, which answer to trust, and when to stop.
