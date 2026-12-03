# ADA — Lecture 11: Handling Text Data (Part 2)

**Applied Data Analysis (CS-401), EPFL**  
**Lecture date:** 25 November 2026  
**Material:** Slides 43–75 of [*Lectures 10+11: Handling text data*](https://docs.google.com/presentation/d/1HSD1G4IbYVUg2b0zfb7iteG52raURpXZigVamX7LU7c/edit), including relevant speaker notes.

> **Core idea:** Once text has been converted into numerical vectors, we can retrieve documents, classify them, estimate sentiment, and discover topics. Dense embeddings then improve on traditional bag-of-words representations by capturing more semantic information and, in modern models, context.

## 1. From text to a feature matrix: quick recap

Lecture 10 introduced **bag-of-words (BoW)** and **TF-IDF**. For a collection of $D$ documents and a vocabulary of $W$ words, construct a **document–term matrix** $T \in \mathbb{R}^{D\times W}$:

$$
T_{dw}=\operatorname{tf}(d,w)\,\operatorname{idf}(w)
$$

- Each **row** represents one document as a fixed-length feature vector.
- Each **column** represents a word across all documents.
- TF gives more weight to words frequent *within* a document; IDF reduces the influence of words common *across* documents.

This representation connects text to the machine-learning methods from earlier ADA lectures. However, BoW largely ignores **word order, syntax, and context**.

## 2. Document retrieval: ranking relevant texts

**Goal:** Given a query $q$, rank documents by similarity to that query. This resembles nearest-neighbor search (kNN).

1. Encode the query with the **same vocabulary and TF-IDF weighting** as the document collection.
2. Compare its vector to each document vector $t_d$.
3. Return the closest documents, sorted by similarity.

The most common comparison is **cosine similarity**:

$$
\operatorname{cos}(q,t_d)=
\frac{q^\top t_d}{\lVert q\rVert_2\,\lVert t_d\rVert_2}
$$

$$
\operatorname{cosine\ distance}(q,t_d)=1-\operatorname{cos}(q,t_d)
$$

**Why cosine rather than ordinary Euclidean distance?** Cosine mainly measures the *direction* of vectors, reducing the influence of document length. A long document and a short one can be considered similar when they use words in similar proportions.

If vectors have been normalized to unit length, cosine similarity is simply their dot product. For normalized vectors $\hat q$ and $\hat t_d$:

$$
\lVert\hat q-\hat t_d\rVert_2^2=2\bigl(1-\operatorname{cos}(q,t_d)\bigr)
$$

**Practical detail:** Comparing a query against millions of documents is expensive. Traditional search first uses a **full-text index** to find documents containing query words, then ranks a smaller candidate set. Modern semantic search can also retrieve relevant documents **without exact word overlap**, using learned embeddings. Real search engines consider other signals, such as link-based importance, freshness, and context.

## 3. Document classification and sentiment analysis

### Document classification

**Goal:** Assign a label to a document, such as *sports*, *technology*, or *politics*.

Use the TF-IDF matrix as a supervised-learning feature matrix:

$$
X=T,\qquad y_d=\text{class label of document }d
$$

Possible models include logistic regression, decision trees, random forests, and other supervised classifiers.

**Main challenge:** The vocabulary can be much larger than the training set ($W\gg D$). A sufficiently flexible model may fit the training documents very well while performing badly on new documents. This is **overfitting (high variance)**. From a linear-algebra perspective, the model may be underdetermined: many parameter sets can explain the observed training data.

Typical remedies:

- Gather more **labeled** documents.
- Select useful words or otherwise reduce the number of features.
- Use **regularization** or dimensionality reduction.
- Consider ensemble models when appropriate.

### Sentiment analysis

The same pipeline can estimate how positive or negative a review is:

- **Classification:** positive / neutral / negative, or discrete star categories.
- **Regression:** predict a continuous sentiment score or rating.

**Example:** Train on product reviews with known ratings; use the fitted model to estimate the sentiment of new, unrated reviews.

## 4. Regularization: preventing extreme coefficients

Imagine a rare word that appears in only two training reviews, both rated five stars. A linear model might assign that word an enormous positive coefficient because it appears to predict a high rating perfectly. The relationship may disappear on unseen reviews.

Regularization discourages unnecessarily large weights. With **L2 regularization (ridge)**:

$$
\hat\beta=\underset{\beta}{\arg\min}\left[
\sum_{i=1}^{D}(y_i-x_i^\top\beta)^2
+\lambda\lVert\beta\rVert_2^2
\right]
$$

- The first term measures **training error**.
- The penalty $\lambda\lVert\beta\rVert_2^2$ favors **smaller coefficients**.
- $\lambda$ controls the trade-off: larger values impose stronger regularization, but excessively large values may **underfit**.

**Intuition from the lecture notes:** If many complex curves explain the training points equally well, regularization favors a simpler solution that may generalize better. It is therefore a way to control model capacity.

*Related idea:* L1 regularization uses $\lambda\lVert\beta\rVert_1$ and can set some word coefficients exactly to zero, effectively selecting features.

## 5. Topic detection: finding structure without labels

**Goal:** Find recurring themes in a document collection and determine which themes appear in each document.

One approach is to **cluster the rows of the TF-IDF matrix**, for example with k-means. Inspect representative documents or cluster centers and give each cluster a descriptive label.

But there is a difficulty: documents occupy a very high-dimensional word space, usually with many zeros. Similarity and clustering can become unreliable or noisy in this setting (the **curse of dimensionality**).

The lecture introduces two alternatives: **LSA** and **LDA**.

## 6. Latent Semantic Analysis (LSA): matrix factorization

**Idea:** Represent documents and words in a much smaller **latent topic space**.

Approximate the original TF-IDF matrix by two smaller matrices:

$$
\underbrace{T}_{D\times W}
\approx
\underbrace{A}_{D\times K}
\underbrace{B}_{K\times W},
\qquad K\ll W
$$

- $A$: **document–topic representation**. Row $A_d$ describes document $d$ in the latent space.
- $B$: **topic–word representation**. Column $B_w$ describes word $w$ in that same space.
- $K$: selected number of latent dimensions, much smaller than the vocabulary.

An original TF-IDF entry is approximated by the dot product of the corresponding document and word vectors:

$$
T_{dw}\approx A_d^\top B_w
$$

LSA seeks a low-rank approximation that minimizes reconstruction error:

$$
\min_{A,B}\lVert T-AB\rVert_F^2
$$

where $\lVert\cdot\rVert_F$ is the **Frobenius norm** (the square root of the sum of squared matrix entries).

### Singular-value decomposition (SVD)

Compute:

$$
T=U\Sigma V^\top
$$

To retain only the $K$ strongest latent dimensions, keep the first $K$ singular values and the corresponding singular vectors:

$$
T_K=U_K\Sigma_K V_K^\top
$$

For example, choose:

$$
A=U_K\Sigma_K,\qquad B=V_K^\top
$$

Larger singular values correspond to directions explaining more variation in the corpus. The singular vectors are orthogonal, which helps them capture **nonredundant** patterns.

**Why it matters:** Instead of clustering or classifying in a space with thousands of words, we can use the **$K$ features in $A$**. The columns of $B$ also give dense representations of words.

> **Important distinction:** LSA produces numerical latent coordinates. Their values can be negative and are **not probabilities**. A latent dimension may also mix several human-interpretable themes.

## 7. Latent Dirichlet Allocation (LDA): probabilistic topics

LDA stands for **Latent Dirichlet Allocation** (not Linear Discriminant Analysis).

It models:

- Each **topic** as a probability distribution over words. A sports topic might assign high probability to *match*, *goal*, and *team*.
- Each **document** as a probability distribution over topics. A news article could be 70% sports, 20% politics, and 10% technology.

### The generative story

To describe a hypothetical way of generating a document:

1. Draw the document's **topic mixture** $\theta_d$ from a Dirichlet distribution.
2. For each word position, sample a topic $z$ from $\theta_d$.
3. Sample a word from that topic's **word distribution** $\phi_z$.

Therefore, for a word $w$ in document $d$:

$$
P(w\mid d)=\sum_{k=1}^{K}
P(k\mid d)\,P(w\mid k)
$$

**In practice:** We observe the documents, choose the number of topics $K$, and infer the hidden topic–word distributions and document–topic mixtures that plausibly explain the observed words.

The **generative story is a mathematical model**, not a claim about how humans literally write. Like BoW, standard LDA does **not model word order**.

### LSA vs. LDA

| Aspect | LSA | LDA |
| --- | --- | --- |
| Main idea | Low-rank matrix approximation | Probabilistic mixture of topics |
| Typical method | Truncated SVD | Statistical inference in a generative model |
| Document representation | Continuous latent vector | Probability distribution over topics |
| Topic representation | Signed numerical word weights | Probability distribution over words |
| Useful for | Compact features, similarity, clustering | Discovering interpretable topic mixtures |

## 8. Word vectors: from sparse words to dense embeddings

The document–term matrix also lets us compare **words**: compare its **columns** rather than its rows. But sparse vectors can be misleading.

Example from the lecture:

> “Do you love men?” and “Adorest thou the likes of Adam?”

These sentences express similar ideas but can share almost no literal words. Their BoW cosine similarity may be zero. Related words may similarly never appear together in the same documents.

**Dense word vectors** address part of this problem. LSA provides one option: use each column of $B$ as a word embedding. Related words can then lie near each other in latent space even without exact overlap.

### Local context and word2vec

However, treating each *whole document* as one bag of words loses information about **which words appear close together**.

Instead, examine **local context windows**, for example three words before and after a target word. Build a word–context association matrix. One way to measure the association between word $w$ and context $c$ is **pointwise mutual information (PMI)**:

$$
\operatorname{PMI}(w,c)=
\log\frac{P(w,c)}{P(w)P(c)}
$$

- **Positive PMI:** word and context co-occur more often than expected under independence.
- **Zero PMI:** their association matches independence.
- **Negative PMI:** they co-occur less often than expected.

The lecture connects **word2vec** to factorizing word–context association information. More precisely, predictive word2vec training can be understood as **implicitly factorizing a shifted PMI-like matrix**; it is not necessarily implemented by explicitly computing an SVD.

**Takeaway:** Word embeddings replace sparse, literal word indicators with compact vectors informed by the contexts in which words occur.

## 9. From word embeddings to contextual text representations

### Representing a sentence or document

A simple document embedding is the average of its word vectors:

$$
v_d=\frac{1}{n_d}\sum_{i=1}^{n_d}v(w_i)
$$

This is easy and often useful, but averaging still discards much of the **word order**. In fact, summing **one-hot word vectors** gives a basic BoW count vector.

More advanced approaches learn text representations with neural networks, including recurrent architectures and **Transformers**.

### Static vs. contextual embeddings

Traditional word2vec assigns **one fixed vector to each word**, regardless of its meaning in a sentence.

Consider the word *ass*:

- “My ass likes carrots.” (animal)
- “He’s such an ass.” (insult)

A static embedding uses the **same word vector** in both sentences. **BERT** instead computes a **contextualized vector** for each occurrence, using the surrounding text. Thus, the two instances can have different representations. A special sequence-level representation can also be used as a text vector.

**Key progression:** BoW $\rightarrow$ dense word vectors $\rightarrow$ contextualized token and text embeddings.

## 10. The NLP pipeline and modern language models

Traditional natural language processing often divides text analysis into stages:

| Stage | Question it answers |
| --- | --- |
| Tokenization / sentence splitting | Where do words and sentences begin and end? |
| Part-of-speech (POS) tagging | Is a token a noun, verb, adjective, etc.? |
| Named-entity recognition (NER) | Which spans denote people, places, or organizations? |
| Coreference resolution | Do two mentions refer to the same entity (e.g., “Ada” and “she”)? |
| Parsing | How are words grammatically related? (constituency or dependency structure) |

A sequential pipeline has an important weakness: **early errors propagate**. For instance, a tokenization mistake can affect POS tags, which can then affect parsing. Jointly trained approaches can share information across tasks.

The lecture ends with **generative language models**, including GPT-style systems. Many tasks can be phrased as **text input $\rightarrow$ text output**: classification, extraction, summarization, and question answering through suitable prompts. This offers a more flexible interface, though predictions still need evaluation for accuracy and reliability.

## 11. What to remember for exercises and exams

1. **TF-IDF:** rows are documents, columns are words. It is the bridge from raw text to classical ML.
2. **Retrieval:** rank using cosine similarity; understand what normalization changes and why inverted indexes help efficiency.
3. **Supervised text learning:** high vocabulary dimension can cause overfitting. Regularization penalizes extreme coefficients.
4. **LSA:** $T\approx AB$ via truncated SVD. Learn what $A$, $B$, $K$, and singular values represent.
5. **LDA:** each document has a distribution over topics; each topic has a distribution over words. Know the generative story.
6. **Embeddings:** dense vectors capture latent similarity; local word contexts carry information lost by whole-document BoW.
7. **Context matters:** static word2vec cannot distinguish senses of a word; contextual models such as BERT can.
8. **NLP pipelines and LLMs:** know the main traditional stages, error propagation, and the text-to-text approach of generative models.

### Quick self-check

- Why can cosine similarity rank two documents similarly even if one is much longer?
- What happens to training error and generalization when a model has many more word features than labeled documents?
- In $T\approx AB$, which matrix would you feed to a downstream classifier, and why?
- How does LDA's document–topic distribution differ from LSA's topic-space vector?
- Why might two semantically similar sentences have zero BoW cosine similarity?
- How can BERT assign different vectors to the same written word?

---

**Source:** Robert West, *ADA Lectures 10+11: Handling Text Data* (EPFL, 2026), **Week 11: slides 43–75**, including lecturer speaker notes. This summary focuses on the conceptual material rather than lecture administration or polling slides.
