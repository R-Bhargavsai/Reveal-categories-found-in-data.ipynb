# Reveal-categories-found-in-data.ipynb
An unsupervised NLP pipeline using TF-IDF, K-Means Clustering, and Principal Component Analysis (PCA) to automatically discover and map latent thematic categories in Netflix content descriptions.
# Unsupervised NLP: Netflix Content Thematic Clustering

This repository contains an end-to-end Natural Language Processing (NLP) pipeline designed to discover hidden thematic categories across unstructured Netflix text descriptions. Using unsupervised machine learning techniques, the pipeline parses descriptions, groups them based on semantic similarity, and projects the high-dimensional clusters into a interpretable 2D visual space.

---

## 📊 Pipeline Architecture & Features

The project walks through a rigorous machine learning workflow structured across distinct experimental steps:

1. **Text Tokenization & Vectorization:** Transforms raw text into numerical features using a Term Frequency-Inverse Document Frequency (`TfidfVectorizer`) matrix. It captures both individual words (Unigrams) and word pairs (Bigrams) while stripping out irrelevant English stop words.
2. **Hyperparameter Tuning (The Elbow Method):** Computes the Within-Cluster Sum of Squares (WCSS) across multiple cluster counts ($k \in [2, 10]$) to mathematically determine the optimal density pivot point.
3. **K-Means Clustering Execution:** Segmenting the text dataset into 5 distinct, well-defined content clusters based on localized vector proximity.
4. **Keyword Archetype Extraction:** Isolates the top 5 highest-weighted features closest to each cluster centroid to translate numerical clusters into human-readable themes.
5. **Dimensionality Reduction (PCA):** Compresses the high-dimensional sparse matrix down to 2 principal components to project the document relationships visually.
6. **Data Pipeline Preview:** Generates an interactive DataFrame output directly inside the notebook environment to validate cluster assignments on the fly.

---

## 🔍 Discovered Content Archetypes

The unsupervised model successfully isolated 5 highly distinct thematic categories straight from the text logs without any manual human labeling:

* **Cluster 0 (Nature & Documentaries):** Keywords include *deadly, shark, great, great white, white*
* **Cluster 1 (Anime & Action/Justice):** Keywords include *missing, naruto, father, justice, reality*
* **Cluster 2 (Drama & Coming-of-Age):** Keywords include *friends, life, school, best, loss*
* **Cluster 3 (Fantasy & Adventure):** Keywords include *young, demon, help, world, train*
* **Cluster 4 (Suspense & Thrillers):** Keywords include *unexpected, devious plans, devious, rise ranks, rise*

---
