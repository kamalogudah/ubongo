---
title: "What Is a Reasoning Model?"
source: "https://www.ibm.com/think/topics/reasoning-model#692473874"
author:
  - "[[Dave Bergmann]]"
published:
created: 2026-06-24
description: "A reasoning model is a large language model (LLM) fine-tuned to break complex problems into smaller chain-of-thought (CoT) steps, often called “reasoning traces,” prior to generating a final output."
tags:
  - "clippings"
---
## What is a reasoning model?

A reasoning model is a [large language model (LLM)](https://www.ibm.com/think/topics/large-language-models) that has been [fine-tuned](https://www.ibm.com/think/topics/fine-tuning) to break complex problems into smaller steps, often called “reasoning traces,” prior to generating a final output. Increasingly sophisticated means of [training models](https://www.ibm.com/think/topics/model-training) to employ chain-of-thought reasoning and other multi-step decision-making strategies have yielded state-of-the-art performance, particularly on benchmarks for logic-driven tasks like math and coding.

Rather than immediately generating a direct response to a user’s input, reasoning models are trained to first generate intermediate “reasoning steps” before arriving at the final answer provided to the user. Some reasoning LLMs show users their reasoning traces, while others only summarize or altogether hide these intermediate outputs.

Simply put, reasoning LLMs are trained to spend more time “thinking” before they respond. The addition of this “reasoning process” has been empirically shown to yield major advancements in LLM performance on complex reasoning tasks. This success has expanded the real-world use cases and domains to which AI models can be applied, marking an important inflection point in the ongoing development of generative AI and AI agents.

It’s worth noting, however, that anthropomorphic terms like a model’s “thought process” are more convenient than literal. Like all [machine learning](https://www.ibm.com/think/topics/machine-learning) models, reasoning models are ultimately just applying sophisticated algorithms to make predictions—like what word should come next—that reflect patterns learned from [training data](https://www.ibm.com/think/topics/training-data). Reasoning LLMs have *not* demonstrated consciousness or other signs of [artificial general intelligence (AGI)](https://www.ibm.com/think/topics/artificial-general-intelligence). AI research published by Apple in June 2025 casts doubt on whether current model reasoning abilities can scale to truly “generalizable” reasoning.<sup>1</sup>

It’s perhaps most accurate to say that reasoning LLMs are trained to “show their work” by generating a sequence of tokens (words) that resembles a human thought process—and that this act of “verbalizing" thoughts seems to unlock latent reasoning capabilities that LLMs implicitly learn from their massive corpus of training data (which contains examples of individuals directly and indirectly articulating their own processes). 

The concept of a “reasoning model” was introduced by OpenAI’s o1-preview (and o1-mini) in September 2024,<sup>2</sup> followed by Alibaba’s “Qwen with Questions” (QwQ-32B-preview) in November and Google’s Gemini 2.0 Flash Experiment in December. A milestone in the development of reasoning LLMs was the January 2025 release of the open source [DeepSeek-R1](https://www.ibm.com/think/topics/deepseek) model. Whereas the training processes used to fine-tune prior reasoning models had been closely guarded secrets, DeepSeek released a detailed technical paper that provided a blueprint for other model developers. [IBM Granite](https://www.ibm.com/granite), Anthropic and Mistral AI, among others, have since released their own reasoning LLMs.

## The latest AI trends, brought to you by experts

Get curated insights on the most important—and intriguing—AI news. Subscribe to our weekly Think newsletter. See the [IBM Privacy Statement](https://www.ibm.com/privacy).

## Thank you! You are subscribed.

\*

First name\*

Field required

\*

Last name\*

Field required

\*

Business email\*

Field required. Must be valid email. example@yourdomain.com

Your subscription will be delivered in English. You will find an unsubscribe link in every newsletter. Refer to our [IBM Privacy Statement](https://www.ibm.com/us-en/privacy) for more information.

Submit

## Why do reasoning models work?

Adding a “thought process” to model outputs mitigates many of the inherent flaws of standard LLM inference by helping the model avoid harmful cognitive shortcuts and surface more potentially relevant knowledge it learned from training data.

In the context of reasoning LLMs, AI research literature often references [“*System 1*” and “*System 2*” thinking](https://thedecisionlab.com/reference-guide/philosophy/system-1-and-system-2-thinking), terms coined by the Nobel Prize-winning behavioral economist Daniel Kahneman’s in his seminal *Thinking, Fast and Slow.* System 1 thinking is fast, unconscious and intuitive, relying on heuristics and entailing little to no effort. System 2 thinking is slow, deliberate and logical, requiring concerted effort. Autoregressive LLMs are, by default, inclined to System 1 thinking.<sup>3</sup>

For some tasks, System 1 thinking is effective and computationally efficient. But for many others, impulsive System 1 thinking falls short. For instance, a 2023 paper from Meta researchers Jason Weston and Sainbayar Sukhbaatar noted how LLMs are easily swayed by the presence of irrelevant context or subjective details in the input prompt.

 ![LLM examples](https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=320&hei=150 640w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=384&hei=181 768w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=512&hei=241 1024w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=640&hei=301 1280w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=768&hei=361 1536w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=960&hei=451 1920w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=1024&hei=481 2048w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=1152&hei=542 2304w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=1280&hei=602 2560w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=1536&hei=722 3072w,https://assets.ibm.com/is/image/ibm/s2a_irrelevant-details?fmt=png-alpha&dpr=on%2C1.25&wid=1584&hei=745) Example of how non-reasoning LLMs are often "distracted" by irrelevant information. Taken from the paper "System 2 Attention (is something you might need too)."

They proposed a class of techniques they dubbed “System 2 Attention” (S2A), in which the model is instructed to first generate a rewritten version of the input prompt stripped of irrelevant context, then answer that rewritten prompt. In experiments, S2A outperformed standard inference on a variety of tasks, increasing accuracy and decreasing sycophancy.

 ![LLM examples](https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=320&hei=203 640w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=384&hei=243 768w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=512&hei=324 1024w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=640&hei=405 1280w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=768&hei=486 1536w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=960&hei=608 1920w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=1024&hei=648 2048w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=1152&hei=729 2304w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=1280&hei=810 2560w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=1536&hei=972 3072w,https://assets.ibm.com/is/image/ibm/s2a_before-after?fmt=png-alpha&dpr=on%2C1.25&wid=1584&hei=1002 "Math problem-solving comparison chart") S2A, an early inference scaling method. By adding steps between input and response—in this case, to rewrite the original prompt—the model improves its final output. Taken from the paper "System 2 Attention (is something you might need too)."

Conceptually speaking, the implicit goal of reasoning approaches could be understood as implementing System 2-like model behavior that explores, evaluates and refines its potential outputs.

As essential step came from early LLM research demonstrating that simply adding the phrase “think step by step”—called [chain of thought prompting](https://www.ibm.com/think/topics/chain-of-thoughts)—significantly improves model outputs.<sup>4,5</sup> A 2024 paper from Google DeepMind made an even broader assertion: scaling up *test-time compute* (the resources used to generate an output) increases model performance as much as scaling up *train-time compute* (the resources used to train a model).<sup>6</sup> CoT prompting is merely 1 of many such [inference scaling](https://research.ibm.com/blog/inference-scaling-reasoning-ai-model) techniques, as is S2A.

Modern reasoning LLMs go further: rather than relying on prompt design, they use novel fine-tuning techniques and sophisticated workflows to *intrinsicall*y increase the amount of compute the model uses at inference time. The optimization of a reasoning model entails both the technical challenge of developing algorithms and training data and the philosophical challenge of designing an ideal “thought process.”

## How reasoning models work

The initial stages of training reasoning LLMs mirror those of conventional LLMs. Like standard LLMs, reasoning models gain their general linguistic facility and world knowledge from large-scale [self-supervised](https://www.ibm.com/think/topics/self-supervised-learning) pretraining, followed by some amount of [supervised](https://www.ibm.com/think/topics/supervised-learning) fine-tuning (SFT) to adapt it to downstream tasks (like conversational chatbot usage). The central innovation is the application of novel *reinforcement learning* (RL) techniques that incentivize the model to generate intermediate “reasoning steps” at inference time before producing a final output.

Years of research and experimentation have yielded an exponentially expanding array of reasoning approaches, but they all share the fundamental goal of *increasing test-time compute.* Other than the base (or [instruction-tuned](https://www.ibm.com/think/topics/instruction-tuning)) LLM serving as their foundation, reasoning models are differentiated by the specific decision-making strategies they’re trained to employ and the specific algorithms used to incentivize that behavior.

Broadly speaking, there are 2 primary methods to increase the compute used at inference time. The aim of fine-tuning a reasoning model is to train it to employ one (or both) of these broad approaches through various learning algorithms.

- **Generate longer outputs:** The model learns to generate longer output sequences through strategies including long chain-of-thought, backtracking and self-refinement.
- **Generate multiple outputs:** Instead of generating a single output in response to a prompt, the model generates multiple iterations of its output and arrives at its final answer through a process of searching, rejecting and aggregating potential outputs.

The nature of the learning paradigms that produce reasoning models typically entails training and evaluation on problems whose solutions are *verifiable* in nature, such as coding tasks or math problems. Benchmark metrics used to evaluate reasoning model performance therefore typically focus on those domains. Considerably less research has been conducted on the impact of reasoning in more subjective domains, such as creative writing.

### Reinforcement fine-tuning

Central to the rise of reasoning LLMs has been the advancement of RL-based fine-tuning, comprising both rules-based RL and deep learning-driven RL (“deep RL”) in LLM contexts. Whereas supervised and self-supervised learning require well-defined, static training tasks, RL is well-suited to the kind of dynamic, open-ended and complex tasks for which multi-step reasoning is most useful.

The use of RL to fine-tune LLMs in a way that imparts abstract qualities is not unique to reasoning models. For instance, the standard training pipeline for an LLM to be used in chatbot settings is as follows:

1. *Self-supervised pretraining*, in which the model learns the linguistic patterns and base knowledge to be applied to downstream tasks.
2. *Supervised fine-tuning (SFT)*, in which the model learns how to properly format its responses to user inputs.
3. *Instruction tuning*, in which the model learns how to follow instructions and perform specific tasks.
4. [*Reinforcement learning from human feedback* (RLHF)](https://www.ibm.com/think/topics/rlhf), in which the model is fine-tuned on human preference data to impart subjective qualities like helpfulness, harmlessness, truthfulness and ideal tone.

Reasoning LLMs typically undergo those same training stages, with the addition (at some point) of a reinforcement learning stage that instills a productive CoT-based reasoning process. This is achieved by defining the goals of this reasoning process—the specific model behaviors to be “rewarded,” such as generating CoT reasoning traces before a final output—and then optimizing model weights in a way that maximizes reward.

Because it’s difficult or even impossible to design an explicit reward *function* for a task as abstract and complex as a reasoning process that will be effective for all complex problem solving, this reward signal often comes from a separate *reward model* used during training*.* In RLHF, this reward model is itself trained on human feedback and learns to predict a numerical score for how much a human would prefer a given response.

In the context of RL for reasoning models, reward signals can be divided into 3 broad categories: *outcome reward models* (ORMs), *process reward models* (PRMs), and rules-based reward systems.

#### Outcome reward models (ORMs)

ORMs, as their name suggests, verify the accuracy of the reasoning model’s final output and provide reward signals that are used to optimize model weights accordingly. This is superficially similar to the role of a [loss function](https://www.ibm.com/think/topics/loss-function) in supervised learning, though the mechanics are often more complex.

Whereas a loss function typically measures the token-by-token divergence between a model output and ground truth, an effective ORM must be able to recognize a correct answer to a math problem even when presented very differently from the available ground truth answer, which is often the case given the high variability of long CoT outputs. Likewise, most real-world coding problems have multiple solutions: holistically evaluating code output typically requires a data pipeline that efficiently executes and verifies the efficacy of code snippets. Other output qualities, such as whether it follows prescribed formatting or instructions, can use a standard LLM as a verifier.

While ORMs are a relatively straightforward and computationally efficient solution, they can potentially reward situations wherein flawed reasoning steps nevertheless lead to a correct final answer, resulting in the model learning sub-optimal reasoning processes.

#### Process reward models (PRMs)

PRMs score and reward (or penalize) each individual reasoning step in isolation, rather than focusing solely on the accuracy of the final answer. This provides more fine-grained reward signals and subsequent model adjustments, yielding models with a more robust and interpretable reasoning process.

PRMs are, however, more costly and time-consuming to train and implement. Influential early approaches to PRMs relied almost entirely on laborious data labeling from human annotators.<sup>7</sup> Other approaches automate this process by inferring the validity of a reasoning step based on how often it results in a correct answer.<sup>8</sup>

#### Rule-based reward systems

To avoid the costs and complications of reward models, some RL-based fine-tuning approaches design training tasks in a way that simplifies the act of evaluating model outputs. For instance, the DeepSeek-R1 and R1-Zero techniques prompt models to format their final answers within a separate box, allowing accuracy to be verified without a specialized reward model that must parse the entire response. Other rule-based reward systems incentivize specific micro-actions, such as adding “*wait*” to the end of a response to encourage more exploration and self-correction, that can be easily verified.<sup>9</sup>

### DeepSeek-R1-Zero: Pure RL

A simple, illustrative and highly influential reinforcement fine-tuning technique was pioneered by DeepSeek in the training of their open source R1-Zero experimental reasoning model.

Using DeepSeek-V3 as a base, DeepSeek went directly from pretraining to an extremely simple rules-based reinforcement learning scheme:

- *Model query*: Ask the model a question. Prompt it to output a *thought process* between “\<think> ” and “\</think> ” tokens, and output its final *answer* between “\<answer> ” and “\</answer> ” tokens.
- *Accuracy rewards:* Reward the model for the quality of its final answer*,* such as how well its generated code runs.
- *Format rewards:* Reward the model for correctly using the “\<think> \</think> ” and “\<answer> \</answer> ” format in responses.

Surprisingly, *without any explicit instruction to do so*, DeepSeek-R1-Zero learned to generate complex chains of thought and employ reasoning strategies that yielded impressive performance on math and reasoning tasks. In other words, given only the mandate to “think” before outputting a final answer and maximize the accuracy of final answers, the model naturally explored and “discovered” optimal reasoning patterns.

Practically speaking, this stripped down approach had important flaws: as the technical paper explains, “DeepSeek-R1-Zero encounters challenges such as endless repetition, poor readability and language mixing.” Nevertheless, this pure RL approach served as the basis of the more refined methodology that yielded the massively popular [DeepSeek-R1 model](https://www.ibm.com/think/topics/deepseek).

### Search and sample-based approaches

Whereas most CoT-based RL paradigms aim to optimize the efficacy of a single model output, other methods generate *multiple* final or intermediate outputs with the goal of identifying and incentivizing the best reasoning steps.

Many such approaches rely on search-based optimization algorithms, such as Monte Carlo tree search (MCTS), to generate and explore multiple potential next reasoning steps and evaluate them based on the quality of the subsequent steps and final answers they might lead to. Reward is then iteratively [backpropagated](https://www.ibm.com/think/topics/backpropagation) through the reasoning paths that led to desirable outcomes, and weights are optimized in a way that increases the likelihood of those reasoning steps. This is particularly useful for reasoning tasks with a very large range of potential decisions or that require extensive long-term planning to have a chance to reach an accurate final answer.

Another approach is *self-consistency,* also called *majority voting.* Each task begins with chain-of-thought prompting. Multiple responses, each with their own reasoning paths, are sampled from the model’s decoder. The final answer that appears most consistently among the sampled outputs is determined to be the optimal answer. This can be used either as an inference-time strategy to minimize randomness and hallucination or as a means of generating high-quality reasoning data for SFT-based methods.

The main downside of such methods is the increased latency and computational overhead they introduce. However, some research indicates that smaller models employing search- or sample-based inference algorithms can offer a superior performance-efficiency tradeoff to larger models used conventionally.<sup>10</sup>

### SFT, knowledge distillation and self-improvement approaches

Among the most conceptually straightforward way to fine-tune models for reasoning is to simply use supervised learning on a dataset comprising challenging input prompts and corresponding CoT-based outputs.

While using conventional methods to assemble a training dataset “by hand” through human-written examples is prohibitively time- and labor-intensive, the proliferation of reasoning models and inference scaling techniques has made it significantly easier to generate suitable [synthetic training data](https://research.ibm.com/blog/what-is-synthetic-data).  Research conducted by Stanford University and the Allen Institute for AI found that after fine-tuning the Qwen2.5-32B-Instruct mode on a curated dataset of only 1,000 pairings of questions and reasoning traces, their “s1” model beat OpenAI’s o1-preview on competition math problems.

[Knowledge distillation](https://www.ibm.com/think/topics/knowledge-distillation) can also be used to teach smaller models to emulate the thought processes of larger reasoning models by fine-tuning them through SFT directly on outputs generated by the larger “teacher” model. DeepSeek used knowledge distillation, with DeepSeek-R1 as teacher, to create reasoning-tuned versions of multiple sizes of Qwen and Llama models.

Other methods aim to bootstrap a dataset of prompts and corresponding long CoT outputs through a process of model “self-improvement.” Self-Taught Reasoner (STaR) provides [few-shot](https://www.ibm.com/think/topics/few-shot-learning) examples of effective reasoning traces, then prompts a model to generate answers and rationales to a larger number of sample questions. The model is then fine-tuned on rationales that ultimately yielded correct answers, after which the process is iteratively repeated.<sup>11</sup> Reinforced Self-Training (ReST) applies a similar conceptual approach to fine-tune the reward signal (or “policy”) used for reinforcement fine-tuning.<sup>12</sup> Both have yielded a number of derivative methodologies.

Think Keynotes

### The power of the ecosystem: Turning AI potential into enterprise‑grade client impact

Learn how IBM Partner Plus uses AI-driven journeys and ecosystem strengths to accelerate growth, boost margins and deliver scalable, enterprise-grade client impact.

[Start your free trial with Bob™](https://bob.ibm.com/trial)

## Challenges of reasoning models

Despite their many strengths and benefits, reasoning LLMs are not without downsides.

### Overthinking

Reasoning models—particularly those with relatively few parameters—are prone to overthinking. One study from Tencent found that reasoning models consume an average of 1,953% more tokens than conventional models to reach the same answer.<sup>13</sup> Another study, conducted by researches across multiple universities, found that in agentic environments, reasoning models have a tendency to engage in extended circular reasoning instead of interacting with external tools and information sources.<sup>14</sup>

### Limitations of inference scaling

Research published by Anthropic in July 2025 asserted that such overthinking is not solely an efficiency concern: their paper explores “cases where longer reasoning *deteriorates* performance, exhibiting *an inverse relationship between test-time compute and accuracy.*” While it has been empirically that increasing test-time compute can often enhance model performance, their research demonstrated multiple scenarios in which longer reasoning amplified model weaknesses and alignment issues, challenging “the assumption that more reasoning universally improves model outputs.”<sup>15</sup>

Related research from Apple earlier in 2025 demonstrated a series of low-complexity tasks where standard models outperformed reasoning models, as well as high-complexity tasks where both model types failed outright. In Apple’s explorations, reasoning models “fail to develop generalizable problem-solving capabilities for planning tasks, with performance collapsing to zero beyond a certain complexity threshold.”<sup>1</sup>

### Degradation in non-reasoning domains

While reasoning fine-tuning generally yields major improvement on complex tasks in logical domains like math and coding, it can also lead to performance dropoffs elsewhere. For instance, compared to their original counterparts, the versions of Llama 3.1 and Qwen2.5 that were fine-tuned through knowledge distillation on DeepSeek-R1 demonstrated regression on [ArenaHard](https://lmsys.org/blog/2024-04-19-arena-hard/) and [Alpaca-Eval-2](https://github.com/tatsu-lab/alpaca_eval?tab=readme-ov-file#overview), popular benchmarks that measure a model’s ability to think their way through difficult instructions. Having said that, more broadly-targeted reasoning techniques, such as the [thought preference optimization (TPO)](https://arxiv.org/abs/2410.10630) used to fine-tune IBM Granite 3.2, significantly *improve* instruction following (albeit without a meaningful impact on math or coding performance).

 ![LLM evaluations](https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=320&hei=320 640w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=384&hei=384 768w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=512&hei=512 1024w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=640&hei=640 1280w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=768&hei=768 1536w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=960&hei=960 1920w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=1024&hei=1024 2048w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=1152&hei=1152 2304w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=1280&hei=1280 2560w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=1536&hei=1536 3072w,https://assets.ibm.com/is/image/ibm/granite-annonuncement-bar-chart-4?fmt=png-alpha&dpr=on%2C1.25&wid=1584&hei=1584) Fine-tuning Llama and Qwen models to emulate DeepSeek-R1's reasoning process increased performance in specific logical domains, but decreased general instruction following.

### Increased cost and latency

Users must pay (and wait) for all the tokens the model generates while “thinking,” and those thinking tokens eat into the available [context window](https://www.ibm.com/think/topics/context-window). Some use cases justify that extra time and compute, but for others it’s a waste of resources. However, constantly switching from a reasoning model to a “standard” model on a task-by-task, prompt-by-prompt basis is usually impractical.

#### Reasoning effort and hybrid reasoning models

One solution is “hybrid reasoning models.” In February 2025, IBM Granite 3.2 became the first LLM to offer a toggleable “thinking” mode, allowing users to leverage reasoning when they need it and prioritize efficiency when they don’t.<sup>16</sup> Anthropic’s Claude 3.7 Sonnet followed suit later that month, adding the ability for [API](https://www.ibm.com/think/topics/api) users to have fine-grained control over *how long* the model “thinks.”<sup>17</sup> Google introduced a similar ability to adjust the “thinking budget” of Gemini models.<sup>18</sup> Likewise, the “reasoning effort” of OpenAI’s o1 and o3 reasoning models can be set to “low,” “medium” or “high.”

### Interpretability

Ostensibly, revealing the model’s chain of thoughts to the user helps provide an understanding of exactly how an LLM arrives at its final answers, providing greater interpretability than usually possible with a standard model. But research from Anthropic suggests that reasoning models don’t always say what they actually think. Across a series of specially designed tasks, researchers discovered that both Claude 3.7 Sonnet and DeepSeek-R1 did not faithfully explain their reasoning: for instance, when provided hints of the correct answer, their responses rarely mentioned those hints when describing their alleged rationale.<sup>19</sup>

Link copied