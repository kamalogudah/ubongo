# Emergence

**Source:** *On the Opportunities and Risks of Foundation Models* — Bommasani et al., 2021

In the context of [[foundation-models]], emergence refers to abilities that are implicitly induced by scale rather than explicitly constructed or trained for. These behaviors appear only when models reach sufficient size and were not anticipated by their designers.

## Examples

- **[[In-context-learning]]:** [[GPT-3]] can adapt to tasks from a few examples in the prompt, without any gradient updates. This ability was not present in smaller models and was not specifically trained for.
- **Zero-shot task transfer:** GPT-2 (Radford et al., 2019) performs reading comprehension, translation, summarization, and question answering without any task-specific fine-tuning, simply by conditioning on a natural language prompt.
- **Arithmetic reasoning:** GPT-3 can perform multi-digit arithmetic despite no explicit training.
- **Translation:** Zero-shot translation emerges from multilingual training data.
- **Code generation:** Models trained primarily on natural language develop coding abilities.
- **Reasoning behaviors from RL:** DeepSeek-R1-Zero (DeepSeek-AI, 2025) develops self-verification, reflection, and long [[chain-of-thought|chain-of-thought]] reasoning when trained with pure reinforcement learning. These behaviors were not explicitly programmed or demonstrated; they emerged as the model was given more test-time compute and optimized for correctness.
- **Multimodal concept learning:** [[clip|CLIP]] learns to associate images and text from 400 million (image, text) pairs and can zero-shot classify images into categories it was never explicitly trained to recognize.
- **Protein structure intuition:** [[alphafold|AlphaFold]] predicts 3D protein structures from sequence alone, implicitly learning the physical constraints of protein folding from evolutionary patterns.

## The "Aha Moment"

DeepSeek-R1-Zero exhibited a striking emergent behavior researchers called the "aha moment": an intermediate checkpoint learned to re-evaluate its initial approach to a problem, explicitly saying "Wait, wait. Wait. That's an aha moment I can flag here" before restarting its reasoning. This self-correction behavior was not in the training data; it arose from the RL objective. It illustrates how emergence can produce capabilities that are useful but also hard to predict or control.

## Why Emergence Matters

Emergence is simultaneously:
- **Exciting:** It suggests that continued scaling may unlock novel, useful capabilities.
- **Risky:** It creates uncertainty about what a model can and cannot do, making evaluation and safety testing difficult.
- **Hard to study:** Small models cannot reproduce the behavior, so research requires expensive large-scale training.
- **Surprising in form:** Emergent behaviors may include unintended traits such as language mixing or anthropomorphic self-talk, as seen in DeepSeek-R1-Zero.

## Relationship

The [[Transformer]] architecture + [[scaling-laws]] + self-supervision create the conditions for emergence. [[alignment|Aligning]] emergent behaviors with human intent is a core challenge addressed by [[InstructGPT]]'s RLHF approach. The phenomenon is central to the [[foundation-models]] paradigm. DeepSeek-R1 adds that emergence can happen at inference time as well as training time: [[test-time-scaling|test-time scaling]] unlocks reflection and self-verification that are not present in short-output samples.
