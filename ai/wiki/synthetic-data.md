# Synthetic Data

**Source:** Caballar, R.D. (2026). *What Is Synthetic Data?* IBM Think.

Synthetic data is artificially generated data designed to mimic real-world data — retaining its statistical properties and structure — without containing actual real-world records. Despite being artificial, synthetic data can supplement or replace real datasets for training [[machine-learning]] models.

> "Synthetic data is artificial data designed to mimic real-world data. It's generated through statistical methods or using AI techniques like deep learning and generative AI." — Caballar, 2026

## Why It Matters

[[machine-learning]] is data-hungry. Real-world data collection is often:
- **Expensive or slow** (medical imaging, crash data, rare events)
- **Privacy-constrained** (PII, medical records, financial transactions)
- **Imbalanced** (fraud detection: only ~0.1% of transactions are fraudulent)
- **Insufficient for edge cases** (autonomous vehicle rare scenarios)

Synthetic data addresses all of these. Gartner (2026) predicted 75% of businesses will use generative AI to create synthetic customer data.

## Types of Synthetic Data

**By coverage:**
- **Fully synthetic:** No real records. Generated entirely from learned or specified statistical distributions.
- **Partially synthetic:** Real data with sensitive fields replaced by synthetic values (data anonymization).
- **Hybrid:** Real and synthetic records combined to boost diversity.

**By format:** Tabular, text (for NLP), multimedia (images, video for computer vision).

## Generation Techniques

| Technique | Description | Best for |
|---|---|---|
| **Statistical methods** | Sample from known distributions or interpolate | Well-characterized tabular data |
| **GANs** | Generator + discriminator adversarial training | Images, high-fidelity data |
| **VAEs** | Encode to latent distribution, sample to decode | Images, structured variation |
| **Transformer models (GPT, etc.)** | Autoregressive generation | Text, synthetic tabular data |
| **Agent-based modeling** | Simulate individual agents + their interactions | Epidemiology, traffic, social systems |

## Key Challenges

- **Bias propagation:** Synthetic data generated from biased real data inherits those biases.
- **Model collapse:** Repeatedly training on AI-generated data degrades model quality over generations — an increasingly serious concern as the internet fills with synthetic text.
- **Privacy-accuracy tradeoff:** More realistic synthetic data may inadvertently encode real individuals; more privacy-preserving generation reduces realism.
- **Verification overhead:** Synthetic data requires validation to confirm it faithfully represents the real distribution.

## Relationship

- [[machine-learning]] — synthetic data directly addresses the data bottleneck in ML training pipelines.
- [[foundation-models]] — pre-training on large corpora increasingly mixes real and synthetic data; model collapse is a risk when synthetic text dominates.
- [[rlhf]] — synthetic preference data (AI-generated comparisons) supplements expensive human annotation in RLHF pipelines.
- [[data-leakage]] — synthetic data used naively (e.g., generated from the full dataset including test points) can introduce leakage.
- [[latent-space]] — VAEs and GANs generate synthetic data by sampling from the model's learned latent space.
