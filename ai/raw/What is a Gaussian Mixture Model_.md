---
title: "What is a Gaussian Mixture Model?"
source: "https://www.ibm.com/think/topics/gaussian-mixture-model#2014952962"
author:
  - "[[Joshua Noble]]"
published:
created: 2026-06-24
description: "A Gaussian mixture model (GMM) is a probabilistic model that represents data as a combination of several Gaussian distributions, each with its own mean and variance, weighted by a mixing coefficient."
tags:
  - "clippings"
---
## Gaussian mixture models, defined

A Gaussian mixture model (GMM) is a probabilistic model that represents data as a combination of several Gaussian distributions, each with its own mean and variance, weighted by a mixing coefficient. GMMs are commonly used for clustering and density estimation, since they can capture complex, multimodal distributions where data points may naturally group around different centers rather than a single mean.

A single Gaussian distribution, also called a “normal distribution,” describes many kinds of natural phenomena. The distribution of students’ heights in a classroom, newborn infants’ weights and mechanical parts’ operational lifespans are often Gaussian distributions.

However, a single Gaussian distribution isn’t suitable for modeling datasets with multiple clusters of data or those with a significant skew or heavy tails. In these cases, a GMM might be more appropriate.

A GMM uses [unsupervised learning](https://www.ibm.com/think/topics/unsupervised-learning) to generate a probabilistic model that assumes data is generated from a combination of several Gaussian distributions. Instead of assuming all data comes from a single normal distribution (one Gaussian model), a GMM assumes there are multiple normal distributions, each representing a different “[cluster](https://www.ibm.com/think/topics/clustering)” or “subpopulation” in the [dataset](https://www.ibm.com/think/topics/dataset), and each of which has its own mean and variance.

In the case of students, imagine heights with a bimodal distribution, but the students’ gender identity is unknown. In the case of machine parts, imagine that parts may have come from two different suppliers, one of which makes higher quality parts than the other. In both cases, it could be useful to calculate which sub-population a data point belongs to and the characteristics of that sub-population.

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

## How Gaussian mixture models work 

GMMs have many real-world applications beyond clustering: segmentation, density estimation, [anomaly detection](https://www.ibm.com/think/topics/machine-learning-for-anomaly-detection) and pattern recognition all can be approximated by a GMM.

Here is a challenging distribution that is clearly not Gaussian:

     ![A non-Gaussian distribution ](https://assets.ibm.com/is/image/ibm/image-2025-09-22-06-54-36-286:16x9?fmt=png-alpha&dpr=on%2C1.25&wid=320&hei=180 "Non-Gaussian Distribution Curve Visualization") A non-Gaussian distribution

One could attempt to find the equation of this curve using polynomial fitting or trigonometric approximation but GMMs offer a robust alternative that can be less computationally demanding. This distribution is actually three different Gaussian distributions combined:

     ![The previous distribution decomposed into three Gaussian distributions](https://assets.ibm.com/is/image/ibm/image-2025-09-22-06-54-36-268:16x9?fmt=png-alpha&dpr=on%2C1.25&wid=320&hei=180 "Graph of Normal Distribution Curves") The previous distribution decomposed into three Gaussian distributions

A GMM would decompose the above distribution into three different Gaussian distributions and calculate the parameters for each one. The distributions shown above have a single dimension, but a GMM works for higher dimensional distributions as well. A 2D mixture of two Gaussians can be decomposed into two different distributions.

     ![A 2 dimensional Gaussian plotted using a Contour Plot](https://assets.ibm.com/is/image/ibm/image-2025-09-22-06-54-36-212:16x9?fmt=png-alpha&dpr=on%2C1.25&wid=320&hei=180 "2D Gaussian Contour Plot with Density Scale") A 2 dimensional Gaussian plotted using a Contour Plot

When used as a clustering algorithm, each Gaussian in the mixture model has three key parameters:

- **Mean vector (μ)**: the center of the cluster. In a 1D distribution this will be a single valued vector. In an n-dimensional distribution, this will be a n-valued vector.
- **Covariance matrix (Σ)**: this is the spread/shape of the Gaussian itself. In a 1D distribution this will be a single value, in an n-dimensional distribution, this will be an n x n matrix.
- **Mixing weight (π)**: this is the probability that a randomly chosen data point was generated by component. It’s not actually a feature of the Gaussian distribution itself, but instead of the model, as it combines different Gaussian distributions to represent the data it’s fitting.

Mixture of Experts | 19 June, episode 112

### Listen for weekly AI news & analysis

Hear from industry experts on the latest in AI news, listen to Mixture of Experts podcast. New episodes on Fridays at 6am EST.

[Go to episodes](https://www.ibm.com/think/podcasts/mixture-of-experts)

## Fitting a GMM

The goal of a GMM is to estimate both the parameters of each Gaussian distribution in the model and which of those Gaussians each data point belongs to. The latent variable, often referred to as z , is which Gaussian component, out of all components identified in the model, generated a given data point. This variable is “latent” because it’s a hidden (or unobserved) variable that can be learned from the model.

For each point xn , there is a  $z_{n}$  (where n is the number of components) that is the Gaussian which generated  $x_{i}$  ( i in this case is the number of data points).  $z_{n}$  is never observed in the data, only point  $x_{i}$ . Additionally, the Gaussian component which produced  $x_{i}$ , cannot be observed. Instead, the model’s expectation-maximization algorithm infers a distribution of possible z values.

Each Gaussian component is weighted by a mixing coefficient, which represents an estimation of how much each distribution affects the location of that specific datapoint. In a clustering scenario, the mixing weight reflects the relative size of each cluster. The GMM states: to find the probability of x , imagine that first one randomly chooses one Gaussian according to  $\pi_{k}$ , then draws x from that Gaussian. So  $p \left(x\right)$ is a mixture of the component densities. If x is close to multiple means  $\mu_{k}$ , several Gaussians may assign it a high probability, and their contributions add up. The full model is the weighted sum of these Gaussian probability distributions.

Mathematically, the probability density function of a data point  $x$  under a GMM with K components is:

 
$$
p \left(x\right) = \sum_{k = 1}^{K} \pi_{k} N \left(x \mid \mu_{k} , \Sigma_{k}\right)
$$

To break this down:

 $\pi_{k}$  : this is the mixing weight for mixture component k, which an estimation of how much Gaussian k contributes to the data point.

 $N \left(x \mid \mu_{k} , \Sigma_{k}\right)$ : is the the Gaussian distribution with:

- $\mu_{k}$  the mean vector, which can be thought of as the center of Gaussian  $k$
- $\Sigma_{k}$ covariance matrix, which represents the “spread and orientation” of Gaussian  $k$

The total probability density at  $x$  is  $p \left(x\right)$  which is a weighted sum of all Gaussians.

## Expectation maximization

A GMM is most often fitted using the expectation-maximization (EM) algorithm, which iteratively assigns probabilities belonging to each Gaussian, called the E-step, and updates the parameters of each Gaussian, called the M-step.

EM is a powerful way to estimate parameters when algorithms like maximum likelihood estimation (MLE) are difficult to use, for instance, in the case of a GMM. In GMM, the model is almost always fit using a log-likelihood function. That log-likelihood is non-linear and difficult to maximize analytically, which means that MLE can’t maximize directly. Additionally, a GMM has latent variables (the mixture weights), which are not directly observable in the data and MLE won’t discover these when permuting labels.

Another approach, stochastic gradient descent (SGD), requires that the underlying objective function be differentiable, which may not always be the case. Additionally, unlike EM, SGD can’t be easily parallelized and requires significant compute resources for large data. Parallelizing EM using an approach like map-reduce is a powerful optimization.

EM consists of four steps:

###  1. Initialization

The EM algorithm starts with randomized initial parameter values and assumes the observed data comes from a model that can be estimated. Many implementations of GMM will allow practitioners to pick from a variety of initializations like setting initial responsibilities using K-means, random values or sampling from the training data.

### 2\. E-Step (expectation step)

We compute the posterior probability, which is a “soft assignment” of data points to components. This asks, in effect, given the current guesses of parameters, “how much does each Gaussian ‘own’ each data point?”

First, the posterior probability of each latent variable is calculated based on the observed data. The probability that  zi=k , i.e., that  xi  belongs to the k-th component, can be computed using Bayes’ rule:

 
$$
P \left(Z_{i} = k \mid x_{i} ; \theta\right) = \frac{p \left(x_{i} \mid Z_{i} = k ; \theta\right) P \left(Z_{i} = k ; \theta\right)}{p \left(x_{i} ; \theta\right)}
$$

Next, the log-likelihood of the observed data is computed using the current parameter estimates. The expected log-likelihood with respect to the distribution of the latent variables can now be written as follows:

 
$$
Q \left(\theta , \theta^{o l d}\right) = \sum_{i = 1}^{n} \sum_{k = 1}^{K} \gamma \left(z_{i k}\right) log \left[w_{k} N \left(x_{i} ; \mu_{k} , \Sigma_{k}\right)\right]
$$

The function Q is a weighted sum of the log-likelihoods of all the data points under each Gaussian component, with the weights being the responsibilities. The log likelihood is calculating how likely it is, with the estimated values for of each Gaussian component, that the data point could arise from that distribution. This is different from the likelihood of the observed data under the mixture model as a whole. Instead, this Q-function represents an expected log-likelihood over both the observed data and the estimated latent variable distributions.

### 3\. M-step (maximization step)

The M-Step updates three distinct values for each Gaussian distribution:

- Mean update typically represented as  $\mu_{k^{n e w}}$
- Updating the covariance matrix, typically represented as  $\Sigma_{k^{n e w}}$
- Updating the mixture weight, typically represented as  $w_{k^{n e w}}$

The next step is updating the model parameters by maximizing the log-likelihood of the model producing the data. The better the model, the higher this value will be.

 
$$
\mu_{k^{n e w}} = \frac{\sum_{i = 1}^{n} \gamma \left(z_{i k}\right) x_{i}}{\sum_{i = 1}^{n} \gamma \left(z_{i k}\right)}
$$

That is, the new mean of the $k$ -th component is a weighted average of all the data points, with the weights being the probabilities that these points belong to component $k$ .

 
$$
\Sigma_{k^{n e w}} = \frac{\sum_{i = 1}^{n} \gamma \left(z_{i k}\right) \left(x_{i} - \mu_{k^{n e w}}\right) \left(x_{i} - \mu_{k^{n e w}}\right)^{\top}}{\sum_{i = 1}^{n} \gamma \left(z_{i k}\right)}
$$

This represents how the new covariance of component  $k$  is a weighted average of the squared deviations of each data point from the component’s mean, where the weights are the probabilities of the points assigned to that component.

Finally, the M-Step updates the mixture weights:

 
$$
w_{k^{n e w}} = \frac{1}{n} \sum_{i = 1}^{n} \gamma \left(z_{i k}\right)
$$

The new weight of the $k$ -th component is the total probability of the points belonging to this component, normalized by the number of points $n$ .

### 4\. Convergence

Finally, EM checks that model parameters are stable and converging. If the changes in log-likelihood or parameters are below a set threshold, then the algorithm stops. If not, then EM repeatsiterations of steps 2 and 3 until convergence is reached.

In short, the EM algorithm consists of two steps iteratively repeated. First, the E-step computes the mixture weights of all the Gaussians for each data point. Then the M-step uses those updated mixture weights to re-estimate parameters for each Gaussian. EM then compares the change in log-likelihood and if it’s below a set threshold, assumes convergence and stops iterating.

## Comparing GMMs

GMMs are powerful but they rely on Gaussian assumptions. For GMMs to represent data well the clusters need to be elliptical and the densities across the clusters smooth. Clusters with non-elliptical shapes or data with highly dense and sparse sections might not be represented well by a GMM.

When used for clustering, GMMs are similar to [k-means clustering](https://www.ibm.com/think/topics/k-means-clustering) but have several key differences. First, unlike k-means, which assigns each point to one cluster, GMMs give probabilities of belonging to each cluster. This is called “soft clustering.” Since clusters can be both elliptical and overlapping, GMMs are often more flexible and allow for more uncertainty in cluster boundaries.

For binary or categorical data, GMMs do not work well, but a similar approach using Bernoulli distributions or multinomial distributions can fit data well. Conversely, those types of models will not fit data that consists of continuous variables where a GMM often will fit the data well.

Since GMMs try to estimate the parameters of Gaussian distributions, some data will be better modeled using a nonparametric method like kernel density estimation (KDE). A KDE doesn’t make any assumptions about the distributions of clusters or sub-populations, instead it estimates density over small, local kernels on each data point. This approach is useful when your data consists of complex distributions without assuming any particular shape.

An extension of GMM is the variational [autoencoder](https://www.ibm.com/think/topics/autoencoder) (VAE), which is a generative model that learns flexible latent distributions. In a VAE, the overall goal is the same, but a VAE doesn’t use EM. A VAE uses a probabilistic [encoder-decoder](https://www.ibm.com/think/topics/encoder-decoder-model) framework to learn latent representations in the same way that a GMM assigns mixture weights for each data point. The primary difference is that EM requires that the posterior probability can be calculated, whereas in a VAE that is not the case, making it far more flexible. The tradeoff is that a VAE is often more complex and time-consuming to train.  
 

## GMM use cases

This explainer has focused extensively on clustering since it provides an intuitive introduction to GMMs, but there are other scenarios in which GMMs can be helpful. Feature engineering, anomaly detection and density estimation are all common tasks in which GMMs can be powerful.

**Feature engineering**: while some [machine learning algorithms](https://www.ibm.com/think/topics/machine-learning-algorithms) like [XGBoost](https://www.ibm.com/think/topics/xgboost) can enable a model to learn a variety of input feature distributions, others are stricter in their requirements. [Linear](https://www.ibm.com/think/topics/linear-regression) and logistic regression, [linear discriminant analysis](https://www.ibm.com/think/topics/linear-discriminant-analysis) (LDA), and multivariate Gaussian distribution typically expect features to be normally distributed and may not function well if the data is multimodal. There are other analytical and visual reasons useful for dealing with multimodality and GMM can help.

**Unsupervised classification**: GMM works similarly to the K-means algorithm but allows probabilistic determination of class belonging, unlike K-means, where the output is a binary metric. This can be especially beneficial to use cases that require custom thresholds for categorization or that require a probabilistic output.

**Anomaly detection**: A multivariate Gaussian distribution can be used to identify data points that have low probability of following one or more Gaussian distributions. In this way, a GMM can help in finding two types of anomalous data: anomalies which are outliers of a population (for example, a mistake in data entry) and anomalies which form their own group (such as credit card fraud behavior).

The GMM is a model suitable for a wide variety of tasks that can be trained quickly and optimized easily. Though it has some limitations in terms of the types of data that it is well-suited to deal with, it can be valuable in a wide variety of [machine learning](https://www.ibm.com/think/topics/machine-learning) and [data science](https://www.ibm.com/think/topics/data-science) tasks.  

## Implementing GMMs

In Python, one can use the [scikit-learn](https://www.ibm.com/think/topics/scikit-learn) library to quickly create a GMM:

from sklearn.datasets import make\_blobs from sklearn.mixture import GaussianMixture from sklearn.metrics import accuracy\_score # create some clusters X, y = make\_blobs(n\_samples=400, centers=3, cluster\_std=0.75, random\_state=0) # fit the GMM gmm = GaussianMixture(n\_components=3).fit(X)

Explain Code Close Explanation

Powered by Granite

Generating explanation

Was this helpful? Yes No

Visualizing the results of GMMs clustering:

\# predict the labels themselves labels = gmm.predict(X) # print the accuracy print(f" Accuracy is {accuracy\_score(y, labels)}") # scatterplot the X values plt.scatter(X\[:, 0\], X\[:, 1\], c=labels, s=40, cmap='viridis')

Explain Code Close Explanation

Powered by Granite

Generating explanation

Was this helpful? Yes No

In R a package called mclust, which stands for model-based clustering, can be used to create GMMs.

\# Install and load the 'mclust' package library(mclust) # create a matrix of data from normal distributions data <- rbind(matrix(c(rnorm(50, mean = 0, sd = 1), rnorm(50, mean = 1, sd = 1.25)), ncol=2), matrix(c(rnorm(50, mean = 4, sd = 1), rnorm(50, mean = 2, sd = 1.25)), ncol = 2), matrix(c(rnorm(50, mean = 8, sd = 1.25), rnorm(50, mean = 4, sd = 0.75)), ncol = 2)) # Perform GMM clustering, G represents the number of expected clusters gmm\_model <- Mclust(data, G = 3) # Get the cluster assignments cluster\_assignments <- predict(gmm\_model)$classification # Visualize the results plot(data, col = cluster\_assignments, main = "GMM Clustering Results") points(gmm\_model$parameters$mean, col = 1:3)

Explain Code Close Explanation

Powered by Granite

Generating explanation

Was this helpful? Yes No

In both Python and R, the developer needs to set the hyperparameter that specifies the number of clusters as a parameter for the GMM. As with [KNN](https://www.ibm.com/think/topics/knn), a commonly used strategy for selecting this number of clusters is to train models for different numbers of clusters and compare each one. The most used metrics to compare models are:  
  
**Silhouette coefficient**: This is defined for each sample and is composed of two scores: the mean distance between a sample and all other points in the same cluster, and the mean distance between a sample and all other points in the next nearest cluster.  
  
**Jensen-Shannon**: This measures the divergence between distributions and is most often calculated by first calculating the Kullback–Leibler divergence, the average of the log-likelihood ratios over the samples and then averaging the two resulting KL divergence values. The  concept of distribution similarity is represented by the Jensen-Shannon (JS) metric. The smaller the JS-distance between the two GMMs, the more those GMMs agree on how to fit the data.  
  
**Bayesian information criterion (BIC)**: this gives an estimation of how well the model predicts the data balanced by the number of parameters that the model contains. If K is too small, then the log-likelihood of the model will be low and the BIC value large. If K is too large, then the likelihood may be high but the penalty against larger values (and thus [overfitting](https://www.ibm.com/think/topics/overfitting)) will also create a larger BIC value.**  
  
Akaike information criterion (AIC)**: this works very similarly to BIC but calculates a smaller penalty for the number of parameters.