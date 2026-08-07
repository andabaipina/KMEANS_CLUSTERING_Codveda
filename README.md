# Data Analysis Projects

This folder contains two separate analyses: a synthetic SaaS churn workflow (EDA →
clustering) and a K-Means clustering notebook on a real social media sentiment dataset.

---

## 1. Social Media Sentiment Dataset (real data)

| File | Description |
|---|---|
| `Sentiment_Dataset_KMeans_Clustering.ipynb` | Step-by-step K-Means clustering notebook on the uploaded sentiment dataset. Requires uploading `3__Sentiment_dataset.csv` in Colab (real data can't be regenerated). |

**Dataset:** 732 social media posts (`3__Sentiment_dataset.csv`) with text, a
fine-grained sentiment label (279 distinct emotion tags), platform (Twitter/Instagram/
Facebook), country, engagement metrics (retweets, likes), and posting time. Required
cleaning: whitespace stripped from every string column, two redundant index columns
dropped.

**Clustering approach:** engineered numeric features from the raw data —
`text_length`, `word_count`, `hashtag_count` — combined with `Retweets`, `Likes`, and
`Hour`. `Sentiment` was withheld from clustering and used only afterward to sanity-check
the segments found.

**Key findings (k=3):**
- Post length and engagement (likes/retweets) are the main axes separating clusters —
  posting hour and hashtag count barely vary between them.
- Silhouette score technically peaks at k=2 (0.289), but k=3 (0.278) was chosen as a more
  interpretable compromise — a deliberate tradeoff, not an automatic pick.
- One cluster (40% of posts) is short, high-frequency posts dominated by the generic
  "Positive" tag; another (24%) gets meaningfully more engagement despite similar length,
  suggesting a genuine "higher engagement" segment distinct from raw post length alone.
- PCA plot captures 81.2% of variance — reliable to interpret directly, unlike the churn
  clustering plot above.

**Caveat:** at only 732 rows and mostly count-based features, this is a thinner basis for
clustering than the churn dataset — cluster boundaries here are suggestive, not firm.

---

## How to run any notebook

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. File → Upload notebook → select the `.ipynb` file
3. Runtime → Run all
4. For `Sentiment_Dataset_KMeans_Clustering.ipynb` only: upload
   `3__Sentiment_dataset.csv` when prompted in Step 1.

No dependencies beyond what Colab ships with (`pandas`, `numpy`, `matplotlib`,
`seaborn`, `scikit-learn`).

## General caveats across all analyses

- Correlation and clustering here capture linear/geometric structure — they don't
  establish causation, and features that "matter" in one lens (e.g. correlation) can
  look different under another (e.g. feature importance).
- Sparsely-populated bins or categories (e.g. rare values in a bar chart) can look
  dramatic but reflect small sample sizes — always check counts before trusting a
  visual pattern.
- The churn dataset is synthetic with known ground truth; the sentiment dataset is real
  but small. Neither result should be treated as production-ready without validation on
  more/held-out data.
