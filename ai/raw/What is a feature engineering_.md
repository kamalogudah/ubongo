---
title: "What is a feature engineering?"
source: "https://www.ibm.com/think/topics/feature-engineering#1003835715"
author:
  - "[[Jacob Murel Ph.D.]]"
  - "[[ Eda Kavlakoglu]]"
published:
created: 2026-06-24
description: "What is feature engineering? Learn the methods and processes for transforming raw data into machine-readable variables"
tags:
  - "clippings"
---
## What is feature engineering?

Feature engineering preprocesses raw data into a machine-readable format. It optimizes ML model performance by transforming and selecting relevant features.

Feature engineering is the process of transforming raw data into relevant information for use by [machine learning](https://www.ibm.com/topics/machine-learning) models. In other words, feature engineering is the process of creating predictive model features. A feature—also called a dimension—is an input variable used to generate model predictions. Because model performance largely rests on the quality of data used during training, feature engineering is a crucial preprocessing technique that requires selecting the most relevant aspects of raw training data for both the predictive task and model type under consideration.<sup>1</sup>

Before proceeding, a quick note on terminology. Many sources use *feature engineering* and *feature extraction* interchangeably to denote the processing of creating model variables.<sup>2</sup> At times, sources also use *feature extraction* to refer to remapping an original feature space onto a lower-dimensional feature space.<sup>3</sup> *Feature selection*, by contrast, is a form of [dimensionality reduction](https://www.ibm.com/topics/dimensionality-reduction). Specifically, it is the processing of selecting a subset of variables in order to create a new model with the purpose of reducing [multicollinearity](https://www.ibm.com/topics/multicollinearity), and so maximize model generalizability and optimization.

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

## Feature engineering process

Given a model is only as good as the data on which it is based, data scientists spend a large portion of time on data preparation and feature creation in order to create high-quality models. Depending on the complexity of one’s raw data and the desired predictive model, feature engineering can require much trial and error.

A handful of sources and online tutorials break feature engineering down into discrete steps, the number and names of which typically vary. These steps can include feature understanding, structuring or construction, transformation, evaluation, optimization and the list goes on.<sup>4</sup> While such stratification can be useful for providing a general overview of the tasks involved in featuring engineering, it suggests that feature engineering is a linear process. In actual fact, feature engineering is an iterative process.

Feature engineering is context-dependent. It requires substantial data analysis and domain knowledge. This is because effective encoding for features can be determined by the type of model used, the relationship between predictors and output, as well as the problem a model is intended to address.<sup>5</sup> This is coupled by the fact that different kinds of datasets—for example text versus images—may be better suited for different feature engineering techniques.<sup>6</sup> Thus, it can be difficult to make specific remarks on how to best implement feature engineering within a given machine learning algorithms.

Mixture of Experts | 19 June, episode 112

### Listen for weekly AI news & analysis

Hear from industry experts on the latest in AI news, listen to Mixture of Experts podcast. New episodes on Fridays at 6am EST.

[Go to episodes](https://www.ibm.com/think/podcasts/mixture-of-experts)

## Feature engineering techniques

Although there is no universally preferred feature engineering method or pipeline, there are a handful of common tasks used to create features from different data types for different models. Before implementing any of these techniques, however, one must remember to conduct a thorough data analysis to determine both the relevant features and appropriate number of features for addressing a given problem. Additionally, it is best to implement various data cleaning and preprocessing techniques, such as imputation for missing data or missing values, while also addressing outliers that can negatively impact model predictions.

### Feature transformation

Feature transformation is the process of converting one feature type into another, more readable form for a particular model. This consists of transforming continuous into categorical data, or vice-versa.

**Binning.** This technique essentially transforms continuous, numerical values into categorical features. Specifically, binning compares each value to the neighborhood of values surrounding it and then sorts data points into a number of bins. A rudimentary example of binning is age demographics, in which continuous ages are divided into age groups, for example 18-25, 25-30, and so on. Once values have been placed into bins, one can further smooth the bins by means, medians or boundaries. Smoothing bins replaces a bin’s contained values with bin-derived values. For instance, if we smooth a bin containing age values between 18-25 by the mean, we replace each value in that bin with the mean of that bin’s values. Binning creates categorical values from continuous ones. Smoothing bins is a form of local smoothing meant to reduce noise in input data.<sup>7</sup>

**One-hot encoding.** This is the inverse of binning; it creates numerical features from categorical variables. One-hot encoding maps categorical features to binary representations, which are used to map the feature in a matrix or vector space. Literature often refers to this binary representation as a *dummy variable*. Because one-hot encoding ignores order, it is best used for nominal categories. [Bag of words models](https://www.ibm.com/topics/bag-of-words) are an example of one-hot encoding frequently used in [natural language processing](https://www.ibm.com/topics/natural-language-processing) tasks. Another example of one-hot encoding is [spam filtering classification](https://developer.ibm.com/tutorials/awb-classifying-data-multinomial-naive-bayes-algorithm/) in which the categories *spam* and *not spam* are converted to 1 and 0 respectively.<sup>8</sup>

     ![Table illustrating one-hot encoding for spam classification](https://assets.ibm.com/is/image/ibm/screen3:16x9?dpr=on%2C1.25&wid=320&hei=180)

### Feature extraction and selection

Feature extraction is a technique for creating a new dimensional space for a model by combining variables into new, surrogate variables or in order to reduce dimensions of the model’s feature space.<sup>9</sup> By comparison, feature selection denotes techniques for selecting a subset of the most relevant features to represent a model. Both feature extraction and selection are forms of dimensionality reduction, and so suitable for regression problems with a large number of features and limited available data samples.

**Principal component analysis.** [Principal component analysis](https://www.ibm.com/topics/principal-component-analysis) (PCA) is a common feature extraction method that combines and transforms a dataset’s original features to produce new features, called *principal components*. PCA selects a subset of variables from a model that together comprise the majority or all of the variance present in the model’s original set of variables. PCA then projects data onto a new space defined by this subset of variables.<sup>10</sup>

**Linear discriminant analysis.** [Linear discriminant analysis](https://www.ibm.com/topics/linear-discriminant-analysis) (LDA) is ostensibly similar to PCA in that it projects model data onto a new, lower dimensional space. As in PCA, this model space’s dimensions (or features) are derived from the initial model’s features. LDA differs from PCA, however, in its concern for retaining classification labels in the original dataset. While PCA produces new component variables meant to maximize data variance, LDA produces component variables primarily intended to maximize class difference in the data.<sup>11</sup>

### Feature scaling

Certain features have upper and lower bounds intrinsic to data that limits possible feature values, such as time-series data or age. But in many cases, model features may not have a limitation on possible values, and such large feature scales (being the difference between a features lowest and highest values) can negatively affect certain models. Feature scaling (sometimes called *feature normalization*) is a standardization technique to rescale features and limit the impact of large scales on models.<sup>12</sup> While feature transformation transforms data from one type to another, feature scaling transforms data in terms of range and distribution, maintaining its original data type.<sup>13</sup>

**Min-max scaling.** Min-max scaling rescales all values for a given feature so that they fall between specified minimum and maximum values, often 0 and 1. Each data point’s value for the selected feature (represented by *x*) is computed against the decided minimum and maximum feature values, *min(x)* and *max(x)* respectively, which produces the new feature value for that data point (represented by *x̃* ). Min-max scaling is calculated using the formula:<sup>14</sup>

     ![Min-max equation](https://assets.ibm.com/is/image/ibm/screen2:16x9?dpr=on%2C1.25&wid=320&hei=180)

**Z-score scaling.** Literature also refers to this as *standardization* and *variance scaling*. Whereas min-max scaling scales feature values to fit within designated minimum and maximum values, z-score scaling rescales features so that they have a shared standard deviation of 1 with a mean of 0. Z-score scaling is represented by the formula:

     ![Z-score equation](https://assets.ibm.com/is/image/ibm/screen1:16x9?dpr=on%2C1.25&wid=320&hei=180)

Here, a given feature value (*x*) is computed against the rescaled feature’s mean and divided by the standardized standard deviation (represented as *sqrt(var(x))*). Z-score scaling can be useful when implementing feature extraction methods like PCA and LDA, as these two methods require features to share the same scale.<sup>15</sup>

## Recent research

**Automation.** Automated feature engineering, admittedly, has been an ongoing area of research for a few decades.<sup>16</sup> Python libraries such as "tsflex" and "featuretools" help automate feature extraction and transformation for time series data. Developers continue to provide new packages and algorithms to automate feature engineering for linear regression models and other data types that increase model accuracy.<sup>17</sup> More recently, automated feature engineering has figured as one part of larger endeavors to build [automated machine learning](https://www.ibm.com/topics/automl) (AutoML) systems, which aim to make machine learning more accessible to non-experts.<sup>18</sup>

**Deep learning.** Feature engineering can be a laborious and time-consuming process, involving a significant amount of trial and error. [Deep learning](https://www.ibm.com/topics/deep-learning) allows the user to specify a small set of basic features that the neural network architecture aggregates into higher-level features, also called *representations*.<sup>19</sup> One such example is [computer vision](https://www.ibm.com/topics/computer-vision) image processing and pattern recognition, in which a model learns to [identify semantically meaningful objects](https://www.ibm.com/topics/object-detection) (for example cars, people, and so on) in terms of simple concepts (for example edges, contours, and so on) by concatenating feature maps.<sup>20</sup> Recent studies, however, have combined feature engineering with [neural networks](https://www.ibm.com/topics/neural-networks) and other deep learning techniques classification tasks, such as fraud detection, with promising results.<sup>21</sup>

Link copied