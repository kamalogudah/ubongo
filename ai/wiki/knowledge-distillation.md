# Knowledge Distillation

**Source:** Hinton, G., Vinyals, O., & Dean, J. (2015). *Distilling the Knowledge in a Neural Network.* arXiv:1503.02531v1 [stat.ML], 9 Mar 2015; DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025.

Knowledge distillation is the process of transferring the behavior or capabilities of a large, capable "teacher" model into a smaller, cheaper "student" model. The student is trained to mimic the teacher's outputs — often the soft probability distribution over classes rather than hard labels — allowing the student to learn the teacher's generalization patterns.

## Hinton's Original Formulation

Hinton et al. (2015) introduced distillation as a compression technique. Instead of training the student on one-hot ground-truth labels, the student is trained on the **soft targets** produced by the teacher's softmax layer:

$$q_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}$$

where $T$ is a temperature parameter. Raising $T$ softens the distribution, preserving the relative probabilities of incorrect classes. These relative probabilities encode the teacher's implicit similarity structure — for example, that a BMW is more likely to be confused with a garbage truck than with a carrot.

Key insights from the original paper:

- Soft targets carry more information per example than hard labels.
- The student can be trained on less data and with a higher learning rate.
- Matching logits is a special case of distillation in the high-temperature limit.
- Distillation can transfer knowledge even from an ensemble of specialists.
- A model can learn to recognize digit classes it never saw during training if the teacher's soft targets preserve enough structure.

## Distillation in DeepSeek-R1

DeepSeek-R1 uses distillation to make reasoning capability available in small, efficient models. The pipeline:

1. Train a large reasoning model (DeepSeek-R1, 671B MoE).
2. Use it to generate ~800k high-quality reasoning and non-reasoning training examples.
3. Supervised-fine-tune small dense base models (Qwen2.5 and Llama3 series) on those examples.
4. Do **not** run additional RL on the small models.

The result: small dense models with surprisingly strong reasoning performance.

## Results

| Model | Size | AIME 2024 (pass@1) | MATH-500 (pass@1) |
|---|---|---|---|
| DeepSeek-R1-Distill-Qwen-1.5B | 1.5B | 28.9% | 83.9% |
| DeepSeek-R1-Distill-Qwen-7B | 7B | 55.5% | 92.8% |
| DeepSeek-R1-Distill-Qwen-14B | 14B | 69.7% | 93.9% |
| DeepSeek-R1-Distill-Qwen-32B | 32B | 72.6% | 94.3% |
| DeepSeek-R1-Distill-Llama-70B | 70B | 70.0% | 94.5% |

Notably, DeepSeek-R1-Distill-Qwen-7B outperforms the much larger QwQ-32B-Preview on AIME 2024, and DeepSeek-R1-Distill-Qwen-32B approaches o1-mini.

## Distillation vs. Reinforcement Learning

DeepSeek-R1 explicitly compares distillation against training a small model with the same large-scale RL recipe:

| Approach | AIME 2024 (pass@1) | Notes |
|---|---|---|
| DeepSeek-R1-Zero-Qwen-32B (RL only) | 47.0% | Expensive, discovers reasoning from scratch |
| DeepSeek-R1-Distill-Qwen-32B (distillation) | 72.6% | Cheaper, learns from teacher's reasoning patterns |

Conclusion: for small models, distilling from a powerful teacher is more efficient and more effective than rediscovering the same capability through RL.

## Limitations

- The student cannot exceed the teacher's reasoning ceiling.
- Distillation inherits the teacher's failure modes and biases.
- It requires a capable teacher and a high-quality synthetic dataset.
- It does not teach the student how to discover new reasoning strategies beyond what the teacher demonstrated.

## Relationship

- Distillation is a technique for compressing [[foundation-models|foundation-model]] capabilities into smaller deployable models.
- It is one way to make [[reasoning-model|reasoning-model]] capabilities practical for resource-constrained environments.
- It contrasts with [[rlhf|RLHF]] and rule-based RL: distillation uses supervised learning on teacher outputs, while RL optimizes against a reward signal.
- In [[ai-agentic-programming|AI agentic programming]], distillation could be used to create fast, cheap specialist agents from a powerful but expensive reasoning teacher.
- The original Hinton formulation used softmax temperature to preserve class similarities; modern reasoning-model distillation instead preserves chain-of-thought reasoning traces as training data.
