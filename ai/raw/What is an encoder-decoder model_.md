---
title: "What is an encoder-decoder model?"
source: "https://www.ibm.com/think/topics/encoder-decoder-model#741977108"
author:
  - "[[Jacob Murel Ph.D.]]"
  - "[[Joshua Noble]]"
published:
created: 2026-06-24
description: "Learn about the encoder-decoder model architecture and its various use cases."
tags:
  - "clippings"
---
Encoder-decoder is a type of neural network architecture used for sequential data processing and generation.

In [deep learning](https://www.ibm.com/think/topics/deep-learning), the encoder-decoder architecture is a type of [neural network](https://www.ibm.com/think/topics/neural-networks) most widely associated with the [transformer architecture](https://www.ibm.com/think/topics/transformer-model) and used in sequence-to-sequence learning. Literature thus refers to encoder-decoders at times as a form of sequence-to-sequence model ([seq2seq model](https://arxiv.org/abs/1409.3215)). Much [machine learning](https://www.ibm.com/think/topics/machine-learning) research focuses on encoder-decoder models for [natural language processing (NLP)](https://www.ibm.com/think/topics/natural-language-processing) tasks involving [large language models (LLMs).](https://www.ibm.com/think/topics/large-language-models)

Encoder-decoder models are used to handle sequential data, specifically mapping input sequences to output sequences of different lengths, such as neural machine translation, [text summarization](https://www.ibm.com/think/topics/text-summarization), image captioning and [speech recognition](https://www.ibm.com/think/topics/speech-recognition). In such tasks, mapping a token in the input to one in the output is often indirect. For example, take machine translation: in some languages, the verb appears near the beginning of the sentence (as in English), in others at the end (such as German) and in some, the location of the verb may be more variable (for example, Latin). An encoder-decoder network generates variable length yet contextually appropriate output sequences to correspond to a given input sequence.<sup><a href="#F1">1</a></sup>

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

## The encoder-decoder architecture

As may be inferred from their respective names, the encoder encodes a given input into a vector representation, and the decoder decodes this vector into the same data type as the original input dataset.

Both the encoder and decoder are separate, fully connected neural networks. They may be [recurrent neural networks (RNNs)](https://www.ibm.com/think/topics/recurrent-neural-networks)—plus its variants long-short term memory (LSTM), gated recurrent units (GRUs)—and [convolutional neural networks (CNNs)](https://www.ibm.com/think/topics/convolutional-neural-networks), as well as transformer models. An encoder-decoder model typically contains several encoders and several decoders.

     ![Diagram of encoder-decoder architecture ](https://assets.ibm.com/is/image/ibm/trans-architecture-image:16x9?dpr=on%2C1.25&wid=320&hei=180)

Each encoder consists of two layers: the self-attention layer (or self-attention mechanism) and the feed-forward neural network. The first layer guides the encoder in surveying and focusing on other related words in a given input as it encodes one specific word therein. The feed-forward neural network further processes encodings so they are acceptable for subsequent encoder or decoder layers.

The decoder part also consists of a self-attention layer and feed-forward neural network, as well as an additional third layer: the encoder-decoder attention layer. This layer focuses network attention on specific parts of the output of the encoder. The multi-head attention layer thereby maps tokens from two different sequences.<sup><a href="#F2">2</a></sup>     ![Diagram of parts of encoder and decoder stacks](https://assets.ibm.com/is/image/ibm/encoder-decoder-image:16x9?dpr=on%2C1.25&wid=320&hei=180)

## How encoder-decoder models work

Literature widely presents encoder-decoder models as consisting of three components: the encoder, the context vector, and the decoder.<sup><a href="#F3">3</a></sup>### Encoder

The principal component of the encoder is the self-attention mechanism. The self-attention mechanism determines token weights in a text input to reflect inter-token relationships. In contrast to a traditional word embedding that ignores word order, self-attention processes the whole input text sequence to compute each token’s weighted average embedding that takes into account that token’s distance from all of the other tokens in the text sequence. It computes this average embedding as a linear combination of all embeddings for the input sequence according to following formula:

     ![Encoder input mathematical sequence formula despicting x prime sub i equals the sum from j equals 1 to n of w sub j i times x sub j](https://assets.ibm.com/is/image/ibm/input-sequence-linear-combination-formula:16x9?dpr=on%2C1.25&wid=320&hei=180)

Here, *x<sub>j</sub>* is a given input token at the j-th position in the input text string and *x<sub>i</sub>* is the corresponding output token at the i-th position in the input text string. The coefficient *w<sub>ij</sub>* is the attention weight, which is computed using what is called the softmax function and represents how important is that token in the output text to the corresponding source sequence. In other words, this coefficient signals how much attention the encoder should give to each token in the output text with respect to original token’s importance in the source text.<sup><a href="#F4">4</a></sup>     ![Diagram showing word embeddings combined with positional encoding to create embeddings with time signal for three words: Alas, poor, Yorick](https://assets.ibm.com/is/image/ibm/tokenization-diagram-image:16x9?dpr=on%2C1.25&wid=320&hei=180)

The encoder passes this token embedding to the feed-forward layer which adds a positional encoding (or, positional embedding) to the token embedding. This positional encoding accounts for the order of tokens in a text, specifically the distance between tokens. Together, this token embedding and positional embedding comprise the hidden state passed on to the decoder.<sup><a href="#F5">5</a></sup>### Context vector

Literature widely calls the encoder’s final hidden state the *context vector*. It is a condensed, numerical representation of the encoder’s initial input text. More simply, it is the embedding and positional encoding produced by the encoder for every word in the input sequence.

Literature often defines the context vector using the following function, in which the context vector X is defined as each token (*x*) at the *i*\-th position in the input sequence:<sup><a href="#F6">6</a></sup>     ![Context vector function formula showing C equals a sequence of x values from 1 to n sub x](https://assets.ibm.com/is/image/ibm/context-vector-function:16x9?dpr=on%2C1.25&wid=320&hei=180)

### Decoder

Much like the encoder, the decoder is comprised of a self-attention layer and feed-forward network. Between these, the decoder contains a multi-head attention masking layer. This marks the difference between the encoder and decoder. Whereas the encoder generates contextualized token embeddings simultaneously, the decoder’s multi-head attention layer utilizes autoregressive masking.

First, the decoder receives the context vector from the encoder. The decoder uses these positional embeddings to calculate attention scores for each token. These attention scores determine to what degree each token from the input sequence will affect later tokens therein; in other words, the scores determine how much weight each token has in other tokens’ determinations when generating output sequences.

One important feature of this, however, is that the decoder will not use future tokens to determine preceding tokens in that same sequence. Each token’s generated output depends only on the preceding tokens; in other words, when generating a token’s output, the decoder does not consider the next words or tokens after the current one. As is the case with many [artificial intelligence](https://www.ibm.com/think/topics/artificial-intelligence) techniques, this aims to mimic conventional understandings of how humans process information, specifically language. This approach to information processing is called autoregressive.<sup><a href="#F7">7</a></sup>     ![Diagram of autoregressive masking of Hamlet quotation](https://assets.ibm.com/is/image/ibm/autoregressive-image:16x9?dpr=on%2C1.25&wid=320&hei=180)

## Why use encoder-decoder models in NLP?

One of the foremost advantages of encoder-decoder models for downstream NLP tasks like [sentiment analysis](https://www.ibm.com/think/topics/sentiment-analysis) or masked language modeling is its production of contextualized embeddings. These embeddings are distinct from fixed word embeddings used in [bag of words](https://www.ibm.com/think/topics/bag-of-words) models.

First, fixed embeddings do not account for word order. They thereby ignore relationships between tokens in a text sequence. Contextualized embeddings, however, account for word order via positional encodings. Moreover, contextualized embeddings attempt to capture the relationship between tokens through the attention mechanism that considers the distance between tokens in a given sequence when producing the embeddings.

Fixed embeddings generate one embedding for a given token, conflating all instances of that token. Encoder-decoder models produce contextualized embeddings for each token instance of a token. As a result, contextualized embeddings more adeptly handle polysemous words—that is, words with multiple meanings. For example, *flies* may signify an action or an insect. A fixed word embedding collapses this word’s multiple significations by creating a single embedding for the token or word. But an encoder-decoder model generates individual contextualized embeddings for every occurrence of the word *flies*, and so captures is myriad significations through multiple distinct embeddings.<sup><a href="#F8">8</a></sup>Mixture of Experts | 19 June, episode 112

### Listen for weekly AI news & analysis

Hear from industry experts on the latest in AI news, listen to Mixture of Experts podcast. New episodes on Fridays at 6am EST.

[Go to episodes](https://www.ibm.com/think/podcasts/mixture-of-experts)

## Types of encoder-decoder variants

As may be expected, the encoder-decoder architecture has many variants, each with their own primary use cases in [data science](https://www.ibm.com/think/topics/data-science) and machine learning.

**Encoder-only.** These models (also described as auto-encoders) use only the encoder stack, eschewing decoders. Such models thus lack autoregressive masked modeling and have access to all the tokens in the initial input text. As such, these models are described as bi-directional, as they use all the surrounding tokens–both preceding and succeeding—to make predictions for a given token. Well-known encoder models are the BERT family of models, such as BERT,<sup><a href="#F9">9</a></sup> RoBERTa,<sup><a href="#F10">10</a></sup> and ELECTRA,<sup><a href="#F11">11</a></sup> as well as the [IBM Slate models.](https://www.ibm.com/products/watsonx-ai/foundation-models) Encoder-only models are often utilized for tasks that necessitate understanding a whole text input, such as text classification or [named entity recognition](https://www.ibm.com/think/topics/named-entity-recognition).

**Decoder-only.** These models (also called autoregressive models) use only the decoder stack, foregoing any encoders. Thus, when making token predictions, the model’s attention layers can only access those tokens preceding the token under consideration. Decoder-only models are often used for text generation tasks like question answering, code writing, or chatbots such as ChatGPT. An example of a decoder-only model is the [IBM granite family](https://huggingface.co/ibm-granite) of foundational models.<sup><a href="#F12">12</a></sup>Link copied