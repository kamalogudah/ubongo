# Feature Engineering

**Sources:** Murel, J. & Kavlakoglu, E. (2026). *What is Feature Engineering?* IBM Think. | Winland, V. (2026). *What Is Feature Extraction?* IBM Think. | Belcic, I. & Stryker, C. (2026). *What is Feature Selection?* IBM Think.

Feature engineering is the process of transforming raw data into the numerical representations that [[machine-learning]] algorithms can use. A model is only as good as the data it trains on; feature engineering is the pipeline that shapes that data.

> "Feature engineering is the process of transforming raw data into relevant information for use by machine learning models... it requires selecting the most relevant aspects of raw training data for both the predictive task and model type under consideration." — Murel & Kavlakoglu, 2026

## The Three Subcomponents

Feature engineering is an umbrella for three related processes:

### 1. Feature Extraction
Reduces or transforms raw data into a more structured, lower-dimensional form. Techniques include [[pca|PCA]], [[lda|LDA]], t-SNE, TF-IDF (for text), and CNNs (for images). Feature extraction often yields entirely new variables constructed from originals.

**Deep learning automates much of this:** instead of manually engineering features, deep networks learn to extract features directly from raw inputs. This is a key reason deep learning scaled where traditional ML did not.

### 2. Feature Selection
Selects the *subset* of existing features most predictive of the target variable, discarding redundant or irrelevant ones. Three families of methods:

- **Filter methods:** Score each feature independently against the target (correlation, mutual information, chi-square tests). Fast, but blind to feature interactions.
- **Wrapper methods:** Train the model on different subsets and compare performance. Computationally expensive but model-aware.
- **Embedded methods:** Feature selection is folded into training itself. LASSO regression (L1 regularization) drives irrelevant feature coefficients to zero; random forest importance scores rank features.

### 3. Feature Transformation
Converts features between types or scales:
- **Binning:** Continuous values → discrete categories (e.g., ages → age groups).
- **One-hot encoding:** Categorical variables → binary indicator vectors. Standard for nominal categories (spam classification, product types).
- **Min-max scaling / Z-score normalization:** Rescales numerical features to a common range. Required for distance-sensitive algorithms (KNN, SVM, gradient descent).

## Why It Matters

Raw datasets are rarely ML-ready:
- Categorical data must be numerically encoded.
- Features at vastly different scales bias gradient descent.
- High-dimensional data suffers the curse of dimensionality — too many features relative to samples.
- Correlated features introduce multicollinearity, destabilizing regression coefficients.

Feature engineering addresses all of these. Even with modern deep learning, tabular data applications (finance, healthcare records, e-commerce) still benefit heavily from manual feature engineering.

## Relationship

- [[machine-learning]] — feature engineering is the data preprocessing backbone of every ML pipeline.
- [[dimensionality-reduction]] — the subcomponent of feature engineering concerned with compressing feature space.
- [[pca]] and [[lda]] — canonical feature extraction techniques.
- [[bias-variance-tradeoff]] — poor feature engineering is a primary cause of both overfitting (too many correlated features) and underfitting (relevant information lost in transformation).
- [[data-leakage]] — feature engineering errors (e.g., scaling on the full dataset before splitting train/test) are a major source of leakage.
- [[class-imbalance]] — resampling (downsampling / upsampling) is a data-level preprocessing step applied during feature engineering pipelines.
