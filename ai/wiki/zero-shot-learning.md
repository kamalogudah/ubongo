# Zero-Shot Learning

**Source:** Radford, A., Wu, J., Child, R., Luan, D., Amodei, D., & Sutskever, I. (2019). *Language Models are Unsupervised Multitask Learners.* OpenAI; Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020.

Zero-shot learning is the ability of a model to perform a task it was not explicitly trained on, without any task-specific fine-tuning. The model generalizes from its pre-training to new tasks based on natural language descriptions, prompts, or other forms of task specification.

## Zero-Shot in Language Models

GPT-2 (Radford et al., 2019) demonstrated that a language model trained on WebText could perform a range of NLP tasks without any supervised fine-tuning. The model was simply prompted with the task description and input:

- **Translation:** prompt with English text and "French:"
- **Summarization:** prompt with "TL;DR:"
- **Question answering:** prompt with a document and question
- **Reading comprehension:** prompt with a passage and query

GPT-2 achieved competitive or state-of-the-art zero-shot results on several benchmarks, though it still underfit WebText — meaning larger models and more data could improve further. GPT-3 later scaled this idea to few-shot in-context learning.

## Zero-Shot in Vision-Language Models

[[clip|CLIP]] extended zero-shot learning to computer vision. It is trained on 400 million (image, text) pairs to predict which caption matches which image. At test time, the names or descriptions of target classes are embedded with the text encoder, and each image is classified by comparing its embedding to the class text embeddings.

This allows CLIP to classify images into categories it was never explicitly trained on, as long as the category can be described in natural language.

## Zero-Shot vs. Few-Shot vs. Fine-Tuning

| Setting | Task-specific training data | Model changes |
|---|---|---|
| **Fine-tuning** | Thousands of labeled examples | Gradient updates to all or many parameters |
| **Few-shot** | 10–100 examples in the prompt | None; task specified in context |
| **Zero-shot** | None | None; task specified by prompt or class label text |

## Relationship

- Zero-shot learning is a form of [[transfer-learning|transfer learning]] where the model transfers to a new task without any parameter updates.
- It is the mechanism behind [[in-context-learning|in-context learning]] in large language models.
- [[clip|CLIP]] showed that zero-shot transfer works across modalities when a model is trained on aligned image-text data.
- Zero-shot capabilities are a key example of [[emergence|emergent behavior]]: they appear unpredictably as models scale.
- In [[ai-agentic-programming|AI agentic programming]], zero-shot instruction following lets agents attempt new tools and tasks without retraining.
