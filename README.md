# 🐦 LEITM: Lightweight Embedding-Based Incremental Topic Modeling

> Scalable real-time topic modeling and trend analysis of Twitter data using Big Data pipelines.

---

## 📄 Abstract

The exponential growth of social media has generated vast volumes of real-time, unstructured text. Twitter data — short, noisy, and high-velocity — poses significant challenges for traditional topic modeling techniques like LDA. **LEITM** addresses these challenges by combining semantic sentence embeddings with incremental clustering inside a scalable Apache Spark pipeline, enabling real-time topic discovery and trend detection without full retraining.

---

## 🚀 Key Results

| Metric | Value |
|---|---|
| Dataset Size (post-preprocessing) | 1,101,881 tweets |
| Number of Topics | 10 |
| LEITM Cᵥ Coherence Score | **0.5037** |
| LDA Cᵥ Coherence Score (baseline) | 0.3327 |
| Coherence Improvement over LDA | **+51.4%** |
| Total Pipeline Execution Time | **6.3 minutes** |
| MiniBatch K-Means Clustering Time | **5.40 seconds** for 1.1M tweets |
| Macro Precision / Recall / F1 | 0.60 / 0.56 / 0.51 |
| Best Cluster Cᵥ Score | 0.6896 (Cluster 9 — Weather) |
| Best Cluster Purity | 0.7782 (Cluster 3 — Health/Illness) |

---

## 🏗️ System Architecture

The framework follows a layered pipeline:

```
Twitter Stream API
       │
       ▼
┌─────────────────────┐
│   Data Ingestion    │  ← Streaming API (keywords, hashtags, filters)
└─────────────────────┘
       │
       ▼
┌─────────────────────┐
│   Preprocessing     │  ← Remove URLs, emojis, stopwords → Tokenization
└─────────────────────┘
       │
       ▼
┌─────────────────────┐
│  Stream Processing  │  ← Apache Spark MiniBatch processing
└─────────────────────┘
       │
       ▼
┌─────────────────────┐
│ Feature Extraction  │  ← Sentence-BERT / MiniLM-L6-v2 embeddings
└─────────────────────┘
       │
       ▼
┌─────────────────────┐
│  Topic Modeling     │  ← MiniBatch K-Means incremental clustering
└─────────────────────┘
       │
       ▼
┌─────────────────────┐
│  Trend Analysis     │  ← Temporal tracking, growth rate flagging
└─────────────────────┘
       │
       ▼
┌─────────────────────┐
│   Visualization     │  ← Dashboards & reports
└─────────────────────┘
```

---

## ⚙️ Methodology

### 1. Data Collection
Real-time tweets collected via the Twitter Streaming API filtered by keywords, hashtags, or user-defined criteria.

### 2. Preprocessing
- Remove URLs, @mentions, hashtags, punctuation, numerics, and English stopwords
- Lowercase and tokenize
- **Retention rate:** ~68.9% (1,101,881 of 1,600,000 raw tweets retained)

### 3. Feature Extraction
Each tweet is encoded into a **384-dimensional dense semantic vector** using the pre-trained `all-MiniLM-L6-v2` Sentence Transformer model.

### 4. Topic Modeling (LEITM)
- **MiniBatch K-Means** clustering with `k=10` clusters
- Clusters updated incrementally — no full retraining needed
- Topic keywords extracted per cluster via **TF-IDF aggregation**

### 5. Trend Analysis
- Tweet clusters aggregated by date to track daily topic frequency
- Topics with **>40% day-over-day growth** flagged as trending

---

## 📊 Discovered Topics

| Cluster | Top Keywords | Thematic Label | Cᵥ Score |
|---|---|---|---|
| 0 | miss, sad, love, watching, see | Emotions / Longing | 0.4012 |
| 1 | amp, song, im, music, love | Music & Entertainment | 0.4648 |
| 2 | school, exam, work, homework | Education | 0.5060 |
| 3 | twitter, cant, phone, im, get | Tech & Social Media | 0.4583 |
| 4 | sleep, bed, morning, tired, night | Sleep & Routine | 0.5656 |
| 5 | im, feel, sorry, sad, feeling | Mental State | 0.4710 |
| 6 | food, im, eat, eating, lunch | Food & Dining | 0.5575 |
| 7 | thanks, im, know, dont, want | Social Interaction | 0.4012 |
| 8 | day, work, today, tomorrow, im | Work & Daily Life | 0.5212 |
| 9 | rain, weather, raining, sun, day | Weather | **0.6896** |
| | **Overall Average** | | **0.5037** |

---

## ⏱️ Pipeline Execution Time

*(Full dataset: 1,101,881 tweets on T4 GPU)*

| Pipeline Stage | Time (s) | Time (min) | % of Total |
|---|---|---|---|
| Preprocessing | 8.20 | 0.14 | 2.2% |
| Sentence Embedding (MiniLM-L6-v2) | 354.99 | 5.92 | 93.8% |
| MiniBatch K-Means Clustering | 5.40 | 0.09 | 1.4% |
| TF-IDF Keyword Extraction | 9.41 | 0.16 | 2.5% |
| **Total** | **378.00** | **6.30** | **100%** |

> **Note:** Sentence embeddings are a one-time cost — they can be persisted and reused for subsequent runs without re-encoding.

---

## 📦 Tech Stack

| Component | Technology |
|---|---|
| Distributed Processing | Apache Spark |
| Sentence Embeddings | `all-MiniLM-L6-v2` (Sentence Transformers) |
| Clustering | MiniBatch K-Means |
| Keyword Extraction | TF-IDF |
| Runtime Environment | Python 3.12, Google Colab (T4 GPU, 16GB VRAM) |
| Dataset | Sentiment140 (1.6M tweets) |

---

## 🔮 Future Work

- **Distributed Embeddings:** Integrate Apache Spark for parallelized embedding generation
- **Dynamic Topic Modeling:** Capture finer-grained temporal topic evolution
- **Density-Based Clustering:** Explore HDBSCAN to eliminate the need for a predefined `k`
- **Multilingual Support:** Extend to non-English data using models like `LaBSE`

---

## 👥 Authors

**Lakshya Santani, Navya Bhootra**  
Department of Information Technology  
K J Somaiya School of Engineering, Somaiya Vidyavihar University  
Vidyavihar, Mumbai 400077, Maharashtra, India

---

## 📚 Citation

If you use this work, please cite:

```bibtex
@article{santani2024leitm,
  title     = {Scalable Topic Modeling and Real-Time Trend Analysis of Twitter Data Using Big Data Pipelines},
  author    = {Santani, Lakshya and Bhootra, Navya},
  institution = {K J Somaiya School of Engineering, Somaiya Vidyavihar University},
  year      = {2024}
}
```

---

## 🔑 Keywords

`Big Data Analytics` · `Topic Modeling` · `Twitter Data Analysis` · `Real-Time Trend Detection` · `LDA` · `Deep Learning` · `Apache Spark` · `Short Text Mining` · `Social Media Analytics` · `Distributed Computing`
