
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00D4FF&center=true&vCenter=true&width=820&lines=Who+are+your+mall's+most+valuable+customers%3F;K-Means+%7C+Hierarchical+%7C+DBSCAN;200+customers+%E2%86%92+5+actionable+segments;From+raw+CSV+to+marketing+strategy" alt="Typing animation"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Unsupervised-Learning-ff5c8a?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Completed-06d6a0?style=for-the-badge"/>
</p>

<!-- ═══════════════════════════ BUTTONS ═══════════════════════════ -->
<p align="center">
  <a href="https://github.com/jeelprajapati0606/Customer-Segmentation/blob/main/PR1/UL_PR1.ipynb"><img src="https://img.shields.io/badge/%F0%9F%93%93%20JUPYTER%20NOTEBOOK-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook"/></a>
  <a href="Mall_Customers.csv"><img src="https://img.shields.io/badge/%F0%9F%93%8A%20DATASET-0078D4?style=for-the-badge&logo=databricks&logoColor=white" alt="Dataset"/></a>
  <a href="docs/Project_Question.pdf"><img src="https://img.shields.io/badge/%E2%9D%93%20PROJECT%20QUESTION-ff5c8a?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Project Question"/></a>
  <a href="docs/Theory.pdf"><img src="https://img.shields.io/badge/%F0%9F%93%9A%20THEORY%20PDF-B388FF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Theory PDF"/></a>
  <a href="https://youtu.be/YOUR_VIDEO_ID"><img src="https://img.shields.io/badge/%E2%96%B6%20EXPLANATION%20VIDEO-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Explanation Video"/></a>
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/YOUR_USERNAME/Mall-Customer-Segmentation/blob/main/UL_PR1.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/>
  </a>
</p>

> **Note:** buttons 3, 4 and 5 and the Colab badge use placeholders. Put your PDFs in a `docs/` folder and replace `YOUR_VIDEO_ID` / `YOUR_USERNAME` with your own values.

---

## 📑 Table of Contents

| # | Section | # | Section |
|---|---|---|---|
| 1 | [🎯 Project Overview](#-project-overview) | 9 | [🌲 Task 4 – Hierarchical Clustering](#-task-4--agglomerative-hierarchical-clustering) |
| 2 | [🏆 Key Results at a Glance](#-key-results-at-a-glance) | 10 | [🔵 Task 5 – DBSCAN](#-task-5--dbscan-clustering) |
| 3 | [🗂️ Dataset](#️-dataset) | 11 | [⚖️ Task 6 – Comparison & Metrics](#️-task-6--algorithm-comparison--metrics) |
| 4 | [🧰 Tech Stack](#-tech-stack) | 12 | [💼 Business Insights](#-business-insights) |
| 5 | [🔄 Project Workflow](#-project-workflow) | 13 | [🧪 Extension – 4 Features](#-extension--what-if-we-use-all-4-features) |
| 6 | [🔍 Task 1 – Data Loading & EDA](#-task-1--data-loading--eda) | 14 | [🏁 Final Conclusion](#-final-conclusion) |
| 7 | [⚖️ Task 2 – Scaling & Feature Selection](#️-task-2--feature-scaling--feature-selection) | 15 | [🚀 How to Run](#-how-to-run) |
| 8 | [🟣 Task 3 – K-Means](#-task-3--k-means-clustering) | 16 | [📁 Repository Structure](#-repository-structure) |

---

## 🎯 Project Overview

A shopping mall has data on **200 customers** — their gender, age, yearly income and a *spending score* assigned by the mall. There are **no labels** telling us which customer belongs to which group, so this is a classic **unsupervised learning** problem.

This project answers one business question:

> **"Which natural groups of customers exist in our mall, and what should marketing do for each group?"**

To answer it, three different clustering families are applied, compared with three validation metrics, and the best one is turned into a **marketing playbook**.

| Algorithm | Family | Needs `k`? | Finds outliers? | Used in |
|---|---|:---:|:---:|---|
| **K-Means** | Centroid based | ✅ yes | ❌ no | Task 3 |
| **Agglomerative (Ward)** | Hierarchical / bottom-up | ✅ (cut the tree) | ❌ no | Task 4 |
| **DBSCAN** | Density based | ❌ no | ✅ yes (noise) | Task 5 |

### 🎓 What this project demonstrates

- ✅ Exploratory Data Analysis (histograms, KDE, pairplot, correlation heatmap)
- ✅ Why **feature scaling** matters for distance-based algorithms
- ✅ Picking `k` with the **Elbow method** *and* the **Silhouette score**
- ✅ Reading a **dendrogram** and choosing a cut height
- ✅ Tuning DBSCAN with a **k-distance plot** + **grid search**
- ✅ Comparing algorithms with **Silhouette, Davies-Bouldin, Calinski-Harabasz**
- ✅ Converting clusters into **business decisions**

---

## 🏆 Key Results at a Glance

<table align="center">
  <tr>
    <td align="center"><h1>200</h1>customers analysed</td>
    <td align="center"><h1>5</h1>segments found</td>
    <td align="center"><h1>0.555</h1>best silhouette (K-Means)</td>
    <td align="center"><h1>196/200</h1>K-Means ↔ Hierarchical agreement</td>
    <td align="center"><h1>8</h1>noise points (DBSCAN)</td>
  </tr>
</table>

<p align="center">
  <img src="assets/kmeans_animation.gif" width="48%" alt="K-Means iterations animation"/>
  <img src="assets/dbscan_eps_sweep.gif" width="48%" alt="DBSCAN eps sweep animation"/>
</p>
<p align="center"><i>Left: K-Means centroids moving until convergence on the real (scaled) data. Right: DBSCAN as <code>eps</code> grows from 0.2 → 0.6.</i></p>

---

## 🗂️ Dataset

**File:** [`Mall_Customers.csv`](Mall_Customers.csv)  |  **Shape:** `200 rows × 5 columns`  |  **Missing values:** `0`  |  **Duplicates:** `0`

| Column | Type | Description | Range |
|---|---|---|---|
| `CustomerID` | int | Unique serial number (dropped – not useful) | 1 – 200 |
| `Gender` | category | Female (112) / Male (88) | – |
| `Age` | int | Age of the customer | 18 – 70 (mean 38.85) |
| `Annual Income (k$)` | int | Yearly income in thousand dollars | 15 – 137 (mean 60.56) |
| `Spending Score (1-100)` | int | Score given by the mall based on behaviour & spending | 1 – 99 (mean 50.20) |

<p align="center">
  <img src="assets/02_gender.png" width="40%" alt="Gender split"/>
</p>

---

## 🧰 Tech Stack

| Purpose | Library |
|---|---|
| Data handling | `pandas`, `numpy` |
| Visualisation | `matplotlib`, `seaborn` |
| Preprocessing | `LabelEncoder`, `StandardScaler` |
| Clustering | `KMeans`, `AgglomerativeClustering`, `DBSCAN` |
| Hierarchy tools | `scipy.cluster.hierarchy` (`linkage`, `dendrogram`) |
| Density tuning | `NearestNeighbors` |
| Validation metrics | `silhouette_score`, `davies_bouldin_score`, `calinski_harabasz_score` |

```python
# Import libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.preprocessing import LabelEncoder, StandardScaler
from sklearn.cluster import KMeans, AgglomerativeClustering, DBSCAN
from sklearn.metrics import silhouette_score, davies_bouldin_score, calinski_harabasz_score
from sklearn.neighbors import NearestNeighbors
from scipy.cluster.hierarchy import dendrogram, linkage
```

---

## 🔄 Project Workflow

<p align="center">
  <img src="assets/workflow.png" width="100%" alt="Project workflow"/>
</p>

### 🧭 Detailed pipeline

```mermaid
flowchart TD
    A[("📄 Mall_Customers.csv<br/>200 x 5")] --> B["🔍 Task 1: Load + EDA<br/>nulls, duplicates, plots"]
    B --> C["🧹 Rename columns<br/>drop CustomerID"]
    C --> D["🔢 LabelEncoder<br/>Male=1, Female=0"]
    D --> E["⚖️ Task 2: StandardScaler<br/>Age, Income, Score"]
    E --> F["✂️ Select 2 features<br/>Annual_Income + Spending_Score"]
    F --> G["🟣 Task 3<br/>K-Means"]
    F --> H["🌳 Task 4<br/>Agglomerative Ward"]
    F --> I["🔵 Task 5<br/>DBSCAN"]
    G --> J["📊 Task 6: Metrics<br/>Silhouette / DB / CH"]
    H --> J
    I --> J
    J --> K["🏆 Winner: K-Means"]
    K --> L["💼 5 customer segments<br/>+ marketing actions"]

    classDef data fill:#0d1117,stroke:#00d4ff,color:#fff,stroke-width:2px;
    classDef step fill:#161b22,stroke:#ff5c8a,color:#fff,stroke-width:2px;
    classDef model fill:#161b22,stroke:#b388ff,color:#fff,stroke-width:2px;
    classDef win fill:#06d6a0,stroke:#06d6a0,color:#000,stroke-width:2px;
    class A data;
    class B,C,D,E,F step;
    class G,H,I,J model;
    class K,L win;
```

### 🧠 How to choose the algorithm (decision flow)

```mermaid
flowchart LR
    Q{"Do you know<br/>the number of clusters?"} -- Yes --> K["K-Means"]
    Q -- No --> R{"Are clusters odd-shaped<br/>or do you need outliers?"}
    R -- Yes --> D["DBSCAN"]
    R -- No --> S{"Want to see how groups<br/>merge at every level?"}
    S -- Yes --> H["Hierarchical + Dendrogram"]
    S -- No --> K

    style K fill:#ff5c8a,color:#fff,stroke:#fff
    style D fill:#00d4ff,color:#000,stroke:#fff
    style H fill:#b388ff,color:#fff,stroke:#fff
```

---

## 🔍 Task 1 — Data Loading & EDA

> **Objective:** load the CSV, clean column names, encode Gender, and understand the data through graphs.
> **Expected output:** a DataFrame with 200 rows and 4 columns (`Gender`, `Age`, `Annual_Income`, `Spending_Score`), histograms, a pairplot and a correlation heatmap.

### 1.1 Load the dataset

```python
df = pd.read_csv('Mall_Customers.csv')
df.head()
df.shape        # (200, 5)
df.info()
df.describe()
```

```python
# checking nulls and duplicates
print("null values :")
print(df.isnull().sum())
print()
print("duplicated rows :", df.duplicated().sum())      # 0
```

### 1.2 Rename columns and drop `CustomerID`

`CustomerID` is only a serial number, so it carries no information. The other column names contain spaces and a `$`, so they are renamed.

```python
df = df.rename(columns={'Annual Income (k$)'     : 'Annual_Income',
                        'Spending Score (1-100)' : 'Spending_Score'})

df = df.drop('CustomerID', axis=1)
df.columns.tolist()     # ['Gender', 'Age', 'Annual_Income', 'Spending_Score']
```

### 1.3 Encode Gender

`LabelEncoder` converts `Female → 0` and `Male → 1` so the column can be used by the models.

```python
le = LabelEncoder()
df['Gender'] = le.fit_transform(df['Gender'])

print(le.classes_)      # ['Female' 'Male']
df.head()
```

### 1.4 Univariate distributions (histogram + KDE)

```python
cols = ['Age', 'Annual_Income', 'Spending_Score']

for col in cols:
    plt.figure(figsize=(7,4))
    sns.histplot(df[col], kde=True)
    plt.title('Distribution of ' + col)
    plt.xlabel(col)
    plt.ylabel('Count')
    plt.show()
```

<p align="center"><img src="assets/01_distributions.png" width="100%" alt="Distributions"/></p>

### 1.5 Pairplot & correlation heatmap

```python
sns.pairplot(df)
plt.show()

plt.figure(figsize=(7,5))
sns.heatmap(df.corr(), annot=True, fmt='.2f')
plt.title('Correlation Heatmap')
plt.show()
```

<p align="center">
  <img src="assets/03_pairplot.png" width="52%" alt="Pairplot"/>
  <img src="assets/04_heatmap.png" width="44%" alt="Correlation heatmap"/>
</p>

### 1.6 🔎 What was observed in EDA

| # | Observation | Why it matters |
|---|---|---|
| 1 | Most customers are **25–40 years** old; the age histogram looks almost like a normal curve. | Young adult mall audience. |
| 2 | **Annual_Income** ranges from 15k to 137k, most people sit around 60–70k, slightly right-skewed. | A few very rich customers form a tail. |
| 3 | **Spending_Score** shows two humps – one near 20 and one near 80. | Low and high spenders already exist → perfect for clustering. |
| 4 | In the pairplot, **Income vs Spending Score** shows clearly visible blobs. Age vs Income looks like a random cloud. | This pair carries the segment structure. |
| 5 | Feature correlations are low (Age vs Spending Score is the strongest at **−0.33**; Income vs Spending is **0.01**). | No feature is a copy of another one. |
| 6 | Income vs Spending gives the cleanest groups **and** can be drawn in 2D. | ➜ Use only these two features for all three algorithms. |

---

## ⚖️ Task 2 — Feature Scaling & Feature Selection

> **Objective:** scale numeric columns with `StandardScaler` and keep only 2 features for clustering.
> **Expected output:** `df_scaled` (scaled values) and `df_2f` (Annual_Income + Spending_Score only).

### 2.1 Scale the features

`Gender` is already 0/1, so only `Age`, `Annual_Income` and `Spending_Score` are scaled.

```python
sc = StandardScaler()
num_cols = ['Age', 'Annual_Income', 'Spending_Score']

df_scaled = df.copy()
df_scaled[num_cols] = sc.fit_transform(df[num_cols])
df_scaled.head()
```

### 2.2 Select 2 features for clustering

```python
df_2f = df_scaled[['Annual_Income', 'Spending_Score']]
print(df_2f.shape)      # (200, 2)
df_2f.head()
```

### 2.3 💡 Why scaling is needed

K-Means and DBSCAN work on **Euclidean distance**. If features live on different scales, the feature with larger numbers controls the distance.

| Feature | Raw range | After `StandardScaler` |
|---|---|---|
| Age | 18 – 70 | mean = 0, std = 1 |
| Annual_Income | 15 – 137 | mean = 0, std = 1 |
| Spending_Score | 1 – 99 | mean = 0, std = 1 |

Without scaling, income differences would almost always be larger than spending differences, so the algorithm would effectively cluster on **income only**. After scaling, every feature gets equal importance.

<p align="center"><img src="assets/05_scaling.png" width="90%" alt="Before and after scaling"/></p>

> Using all 4 features is also valid – it is tested in the [Extension](#-extension--what-if-we-use-all-4-features). The main tasks use `df_2f` because two features can be plotted directly (no PCA needed) and the clusters are clearly separable.

---

## 🟣 Task 3 — K-Means Clustering

> **Objective:** find the best `k` with the Elbow method and Silhouette score, fit K-Means, and profile each cluster.
> **Expected output:** elbow plot, silhouette plot, scatter with 5 clusters + centroids, and a cluster profile table.

### 3.1 Elbow method (k = 1 … 10)

```python
inertia = []
k_list = list(range(1, 11))

for k in k_list:
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    km.fit(df_2f)
    inertia.append(km.inertia_)

plt.figure(figsize=(8,4.5))
plt.plot(k_list, inertia, 'o-')
plt.axvline(5, ls='--', color='black')     # elbow looks like it is around 5
plt.title('Elbow Method — Optimal k for K-Means')
plt.xlabel('Number of clusters (k)')
plt.ylabel('Inertia (WCSS)')
plt.xticks(k_list)
plt.show()
```

| k | 1 | 2 | 3 | 4 | **5** | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Inertia | 400.0 | 269.7 | 157.7 | 108.9 | **65.6** | 55.1 | 44.9 | 37.2 | 32.4 | 30.0 |

**What inertia means:** inertia (WCSS) is the total squared distance of every point from its own cluster centre. It always drops as `k` grows, but after the *right* number of clusters the drop becomes slow – that bend is the **elbow**. Here the bend is at **k = 5**.

### 3.2 Silhouette score (k = 2 … 10)

```python
sil = []

for k in range(2, 11):
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    lab = km.fit_predict(df_2f)
    sil.append(silhouette_score(df_2f, lab))

best_k = list(range(2, 11))[np.argmax(sil)]
print("best k by silhouette :", best_k)      # 5
```

<p align="center"><img src="assets/06_elbow_silhouette.png" width="100%" alt="Elbow and silhouette"/></p>

| k | 2 | 3 | 4 | **5** | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| Silhouette | 0.321 | 0.467 | 0.494 | **0.555** | 0.540 | 0.528 | 0.455 | 0.457 | 0.443 |

**Elbow vs Silhouette:** both agree on **k = 5**. The elbow is a visual judgement; silhouette is a calculated number (how close a point is to its own cluster vs the nearest other cluster). When they disagree, silhouette is trusted more – but the scatter plot is still checked for business sense.

### 3.3 Fit the final K-Means model (k = 5)

```python
k = 5
kmeans = KMeans(n_clusters=k, random_state=42, n_init=10)
df['KMeans_Cluster'] = kmeans.fit_predict(df_2f)

df['KMeans_Cluster'].value_counts().sort_index()
```

### 3.4 Visualise the clusters (centroids = ✖)

```python
plt.figure(figsize=(9,5.5))
sns.scatterplot(x='Annual_Income', y='Spending_Score', hue='KMeans_Cluster',
                data=df, palette='Set1', legend='full')
plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1],
            c='black', marker='X', s=200, label='centroid')
plt.title('K-Means Clustering — Annual Income vs Spending Score')
plt.xlabel('Annual Income (k$)')
plt.ylabel('Spending Score (1-100)')
plt.show()
```

<p align="center"><img src="assets/07_kmeans.png" width="75%" alt="K-Means clusters"/></p>

> ℹ️ The notebook plots centroids on top of the original-unit scatter. Because `kmeans.cluster_centers_` lives in **scaled** units, the figure above converts the centroids back to k$ / score units so they sit exactly on the clusters.

### 3.5 Cluster profile table

```python
km_profile = df.groupby('KMeans_Cluster')[['Age', 'Annual_Income', 'Spending_Score']].mean()
km_profile['customers'] = df.groupby('KMeans_Cluster').size()
km_profile.round(2)
```

| Cluster | Avg Age | Avg Income (k$) | Avg Spending | Customers | Segment name |
|:---:|:---:|:---:|:---:|:---:|---|
| **0** | 42.72 | 55.30 | 49.52 | 81 | 🟡 **Sensible middle class** |
| **1** | 32.69 | 86.54 | 82.13 | 39 | 💎 **High income, High spenders** |
| **2** | 25.27 | 25.73 | 79.36 | 22 | 🎓 **Low income, High spenders** |
| **3** | 41.11 | 88.20 | 17.11 | 35 | 🧐 **Careless / wealthy low spenders** |
| **4** | 45.22 | 26.30 | 20.91 | 23 | 🏷️ **Careful / low spenders** |

<p align="center">
  <img src="assets/08_segment_profiles.png" width="100%" alt="Segment profiles"/>
</p>
<p align="center">
  <img src="assets/09_segment_share.png" width="45%" alt="Segment share"/>
</p>

#### 🗺️ Segment map

```mermaid
quadrantChart
    title Customer segments (Income vs Spending)
    x-axis Low Income --> High Income
    y-axis Low Spending --> High Spending
    quadrant-1 VIP Zone
    quadrant-2 Young Spenders
    quadrant-3 Value Seekers
    quadrant-4 Untapped Wealth
    High Income High Spenders: [0.82, 0.85]
    Low Income High Spenders: [0.18, 0.82]
    Sensible Middle Class: [0.50, 0.50]
    Careful Low Spenders: [0.18, 0.18]
    Wealthy Low Spenders: [0.84, 0.16]
```

---

## 🌳 Task 4 — Agglomerative Hierarchical Clustering

> **Objective:** draw a Ward-linkage dendrogram, decide the cut point, fit `AgglomerativeClustering`, and compare with K-Means.
> **Expected output:** dendrogram with cut line, scatter of hierarchical clusters, side-by-side comparison with K-Means, and a profile table.

### 4.1 Dendrogram (Ward linkage)

```python
Z = linkage(df_2f, method='ward')

plt.figure(figsize=(14,6))
dendrogram(Z)

plt.title('Dendrogram - Agglomerative Hierarchical Clustering (Ward Linkage)')
plt.xlabel('Customers')
plt.ylabel('Euclidean Distance')

# Cut line for 5 clusters
cut = (Z[-5, 2] + Z[-4, 2]) / 2
plt.axhline(y=cut, linestyle='--')
plt.text(30, cut + 0.5, f'Cut Height = {cut:.2f}')
plt.show()

print("Cut Height:", round(cut, 2))       # 6.90
```

<p align="center"><img src="assets/10_dendrogram.png" width="100%" alt="Dendrogram"/></p>

**📖 How to read a dendrogram**

- Each leaf at the bottom is **one customer**.
- When two branches join, those groups are merged; the **height** of the join = distance between them.
- Draw a horizontal line through the **longest vertical line that crosses no other merge** – the number of vertical lines it cuts is the number of clusters. Here: **5**, the same as K-Means.

**⚙️ What Ward linkage does:** at every step it merges the two clusters whose merge increases total within-cluster variance the *least*. This is nearly the same objective as K-Means (compact round clusters) but built bottom-up – which is why the two results look so similar.

```mermaid
flowchart LR
    A["Start:<br/>200 clusters<br/>(1 customer each)"] --> B["Find the pair whose merge<br/>adds least variance"]
    B --> C["Merge the pair"]
    C --> D{"Reached<br/>5 clusters?"}
    D -- No --> B
    D -- Yes --> E["✅ Final 5 segments"]
    style A fill:#161b22,stroke:#00d4ff,color:#fff
    style E fill:#06d6a0,stroke:#06d6a0,color:#000
```

### 4.2 Fit `AgglomerativeClustering` (n_clusters = 5)

```python
hier = AgglomerativeClustering(n_clusters=5, linkage='ward')
df['Hier_Cluster'] = hier.fit_predict(df_2f)

df['Hier_Cluster'].value_counts().sort_index()
```

### 4.3 Visualise + 4.4 Compare with K-Means

```python
fig, ax = plt.subplots(1, 2, figsize=(16,5.5))

sns.scatterplot(x='Annual_Income', y='Spending_Score', hue='KMeans_Cluster',
                data=df, palette='Set1', ax=ax[0], legend='full')
ax[0].set_title('K-Means (k=5)')

sns.scatterplot(x='Annual_Income', y='Spending_Score', hue='Hier_Cluster',
                data=df, palette='Set1', ax=ax[1], legend='full')
ax[1].set_title('Hierarchical / Ward (5 clusters)')

for a in ax:
    a.set_xlabel('Annual Income (k$)')
    a.set_ylabel('Spending Score (1-100)')

plt.suptitle('K-Means vs Agglomerative Hierarchical Clustering')
plt.tight_layout()
plt.show()
```

<p align="center"><img src="assets/11_kmeans_vs_hier.png" width="100%" alt="K-Means vs Hierarchical"/></p>

> Cluster **numbers** are arbitrary and differ between algorithms, so labels cannot be compared directly. A **crosstab** shows which group matches which.

```python
pd.crosstab(df['Hier_Cluster'], df['KMeans_Cluster'])
```

<p align="center"><img src="assets/12_crosstab.png" width="45%" alt="Crosstab"/></p>

| Hierarchical cluster | Customers | Matches K-Means cluster | Segment |
|:---:|:---:|:---:|---|
| 0 | 32 | 3 | Wealthy low spenders |
| 1 | 39 | 1 | High income, high spenders |
| 2 | 85 | 0 | Sensible middle class |
| 3 | 21 | 2 | Low income, high spenders |
| 4 | 23 | 4 | Careful low spenders |

**✅ The two methods agree on 196 / 200 customers.** Only **4 border customers** switched sides (visible in the crosstab as the off-diagonal cells).

**Why do border customers move?**

| K-Means | Hierarchical |
|---|---|
| **Centroid based** – keeps re-assigning each point to the nearest centre, so a point exactly between two centres can flip depending on where the centre finally settles. | **Connectivity based** – merges the closest groups step by step and **never undoes** a merge, so a border point lands wherever its nearest neighbour merged first. |

With `single` or `average` linkage the result would differ and look more chain-like.

### 4.5 Hierarchical cluster profile

```python
hier_profile = df.groupby('Hier_Cluster')[['Age', 'Annual_Income', 'Spending_Score']].mean()
hier_profile['customers'] = df.groupby('Hier_Cluster').size()
hier_profile.round(2)
```

| Cluster | Avg Age | Avg Income | Avg Spending | Customers |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 41.00 | 89.41 | 15.59 | 32 |
| 1 | 32.69 | 86.54 | 82.13 | 39 |
| 2 | 42.48 | 55.81 | 49.13 | 85 |
| 3 | 25.33 | 25.10 | 80.05 | 21 |
| 4 | 45.22 | 26.30 | 20.91 | 23 |

The means are almost identical to the K-Means profile, so **the segment definitions are consistent** – good evidence that the 5 segments are *real* structure in the data, not an artefact of one algorithm.

---

## 🔵 Task 5 — DBSCAN Clustering

> **Objective:** choose `eps` with a k-distance plot, run a grid search on `eps` and `min_samples`, fit DBSCAN and show noise points.
> **Expected output:** 4-NN distance plot, grid-search table, DBSCAN scatter with noise marked.

### 5.1 Estimating `eps` with the 4-NN distance plot

```python
nn = NearestNeighbors(n_neighbors=4)
nn.fit(df_2f)

dist, ind = nn.kneighbors(df_2f)
kd = np.sort(dist[:, -1])     # distance of the 4th nearest neighbour

plt.figure(figsize=(8,4.5))
plt.plot(kd)
plt.axhline(0.5, ls='--')
plt.title('4-NN Distance Plot — Estimating DBSCAN eps')
plt.xlabel('Points (sorted)')
plt.ylabel('4th NN distance')
plt.show()
```

<p align="center"><img src="assets/13_kdistance.png" width="65%" alt="k-distance plot"/></p>

The curve is flat at first and then rises sharply – the **knee ≈ 0.5**, so `eps` values around 0.5 go into the grid search.

### 5.2 Grid search on `eps` × `min_samples`

```python
eps_vals = [0.2, 0.3, 0.4, 0.5, 0.6]
ms_vals  = [3, 4, 5, 6]

rows = []
for e in eps_vals:
    for m in ms_vals:
        db = DBSCAN(eps=e, min_samples=m).fit(df_2f)
        lab = db.labels_
        n_clu = len(set(lab)) - (1 if -1 in lab else 0)
        noise = (lab == -1).sum()

        # silhouette only makes sense when there are 2+ clusters and some non-noise points
        mask = lab != -1
        if n_clu > 1 and mask.sum() > n_clu:
            s = silhouette_score(df_2f[mask], lab[mask])
        else:
            s = np.nan

        rows.append({'eps': e, 'min_samples': m, 'clusters': n_clu,
                     'noise': noise, 'silhouette': round(s, 3)})

grid = pd.DataFrame(rows)
grid.sort_values('silhouette', ascending=False)
```

<details>
<summary><b>📋 Click to view the full grid-search results (20 combinations)</b></summary>

| eps | min_samples | Clusters | Noise | Silhouette |
|:---:|:---:|:---:|:---:|:---:|
| 0.2 | 3 | 13 | 44 | 0.470 |
| 0.2 | 4 | 5 | 73 | 0.617 |
| 0.2 | 5 | 7 | 77 | 0.586 |
| 0.2 | 6 | 4 | 95 | 0.614 |
| 0.3 | 3 | 9 | 14 | 0.472 |
| 0.3 | 4 | 8 | 23 | 0.520 |
| 0.3 | 5 | 7 | 35 | 0.524 |
| 0.3 | 6 | 6 | 48 | 0.530 |
| 0.4 | 3 | 4 | 10 | 0.395 |
| 0.4 | 4 | 3 | 14 | 0.458 |
| 0.4 | 5 | 4 | 15 | 0.478 |
| 0.4 | 6 | 4 | 19 | 0.490 |
| 0.5 | 3 | 2 | 7 | 0.389 |
| 0.5 | 4 | 2 | 8 | 0.388 |
| **0.5** | **5** | **2** | **8** | **0.388** ⭐ chosen |
| 0.5 | 6 | 2 | 11 | 0.401 |
| 0.6 | 3 | 1 | 0 | – |
| 0.6 | 4 | 1 | 5 | – |
| 0.6 | 5 | 1 | 5 | – |
| 0.6 | 6 | 1 | 6 | – |

</details>

<p align="center"><img src="assets/14_dbscan_grid.png" width="85%" alt="DBSCAN grid heatmaps"/></p>

**Reading the grid**

- `eps = 0.2` → many clusters but **44–95 customers thrown away as noise** – too strict.
- `eps = 0.6` → everything collapses into **one cluster**, silhouette cannot be computed.
- `eps = 0.5, min_samples = 5` → only **8 noise points**, the cleanest option → **chosen**.

> ⚠️ **Honest observation:** at `eps = 0.5` DBSCAN finds only **2 dense groups**, not the 5 segments of K-Means. Lowering `eps` to 0.3–0.4 gives 4–8 clusters but 15–48 customers become noise. This *clusters-vs-noise trade-off* is DBSCAN's main difficulty – there is no single “correct” `eps`.

### 5.3 Fit the final DBSCAN model

```python
eps = 0.5
min_samples = 5

dbscan = DBSCAN(eps=eps, min_samples=min_samples)
df['DBSCAN_Cluster'] = dbscan.fit_predict(df_2f)

print("clusters found :", len(set(df['DBSCAN_Cluster'])) - (1 if -1 in set(df['DBSCAN_Cluster']) else 0))   # 2
print("noise points   :", (df['DBSCAN_Cluster'] == -1).sum())                                              # 8

df['DBSCAN_Cluster'].value_counts().sort_index()     # -1: 8 | 0: 157 | 1: 35
```

### 5.4 Visualise (noise = ✖)

```python
noise = df['DBSCAN_Cluster'] == -1

plt.figure(figsize=(9,5.5))
sns.scatterplot(x='Annual_Income', y='Spending_Score', hue='DBSCAN_Cluster',
                data=df[~noise], palette='Set1', legend='full')
plt.scatter(df[noise]['Annual_Income'], df[noise]['Spending_Score'],
            c='black', marker='x', s=80, label='noise')
plt.title('DBSCAN Clustering — Annual Income vs Spending Score')
plt.xlabel('Annual Income (k$)')
plt.ylabel('Spending Score (1-100)')
plt.show()
```

<p align="center"><img src="assets/15_dbscan.png" width="75%" alt="DBSCAN result"/></p>

### 🧩 DBSCAN parameters explained

| Parameter | Meaning | Too small | Too large |
|---|---|---|---|
| `eps` | Radius of the circle drawn around each point | many tiny clusters + lots of noise | everything merges into one cluster |
| `min_samples` | Points needed inside that circle to call a point a **core point** | – | stricter density → more noise |
| **Noise (`-1`)** | Points too far from any dense region | – | – |

```mermaid
flowchart TD
    P["Pick an unvisited point"] --> Q{"≥ min_samples points<br/>within eps?"}
    Q -- Yes --> C["Core point → start / grow a cluster<br/>(add all density-reachable neighbours)"]
    Q -- No --> N["Mark as noise (-1)<br/>(may be absorbed later as a border point)"]
    C --> P
    N --> P
    style C fill:#06d6a0,color:#000
    style N fill:#ff5c8a,color:#fff
```

### ⚔️ DBSCAN vs K-Means

1. DBSCAN **does not need `k`** – it finds clusters from density. K-Means needs `k` first (hence the elbow method).
2. DBSCAN finds clusters of **any shape**; K-Means assumes round, similar-sized clusters.
3. DBSCAN labels low-density points as **noise**; K-Means forces *every* point into a cluster.
4. The algorithms **do not fully agree**: K-Means & Hierarchical → 5 segments; DBSCAN (eps 0.5) → 2 dense groups + 8 noise points. Cross-checking against K-Means labels shows that DBSCAN's smaller group (**35 customers**) is exactly the *high-income / high-spending* segment, while the other **157** customers form one big connected blob – the five K-Means segments touch each other too closely for a single `eps` to split them.
5. The most **stable** segments across all algorithms are the **high-income + high-spenders** and **low-income + low-spenders** corners – dense and far from everything else. The middle groups are least stable and are where the methods disagree.

---

## ⚖️ Task 6 — Algorithm Comparison & Metrics

> **Objective:** compare all three algorithms on the same figure and metrics, then write the business report.
> **Expected output:** 1×3 comparison figure and a metrics table (Silhouette, Davies-Bouldin, Calinski-Harabasz).

### 6.1 Three-panel comparison

```python
fig, ax = plt.subplots(1, 3, figsize=(18,5))

titles = ['K-Means', 'Agglomerative Hierarchical', 'DBSCAN']
cols   = ['KMeans_Cluster', 'Hier_Cluster', 'DBSCAN_Cluster']

for i in range(3):
    d = df[df[cols[i]] != -1]
    sns.scatterplot(x='Annual_Income', y='Spending_Score', hue=cols[i],
                    data=d, palette='Set1', ax=ax[i], legend='full')
    n = df[df[cols[i]] == -1]
    if len(n) > 0:
        ax[i].scatter(n['Annual_Income'], n['Spending_Score'],
                      marker='x', s=60, label='noise')
    ax[i].set_title(titles[i])
    ax[i].set_xlabel('Annual Income (k$)')
    ax[i].set_ylabel('Spending Score (1-100)')

plt.suptitle('Clustering Algorithm Comparison — Mall Customer Segmentation', fontsize=15)
plt.tight_layout()
plt.show()
```

<p align="center"><img src="assets/16_comparison.png" width="100%" alt="Algorithm comparison"/></p>

### 6.2 Metrics summary

For DBSCAN, noise points are removed before scoring because noise is not a cluster.

```python
res = []

for name, col in [('K-Means', 'KMeans_Cluster'),
                  ('Hierarchical', 'Hier_Cluster'),
                  ('DBSCAN', 'DBSCAN_Cluster')]:

    x = df_2f[df[col] != -1]
    y = df[col][df[col] != -1]

    res.append({'Algorithm': name,
                'n_clusters': y.nunique(),
                'noise_points': int((df[col] == -1).sum()),
                'Silhouette': round(silhouette_score(x, y), 3)})

metrics = pd.DataFrame(res)
metrics
```

| Algorithm | Clusters | Noise | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|:---:|:---:|:---:|:---:|:---:|
| 🥇 **K-Means** | 5 | 0 | **0.555** | **0.572** | **248.65** |
| 🥈 **Hierarchical (Ward)** | 5 | 0 | 0.554 | 0.578 | 244.41 |
| 🥉 **DBSCAN** | 2 | 8 | 0.388 | 0.789 | 85.39 |

<p align="center"><img src="assets/17_metrics.png" width="90%" alt="Metrics"/></p>

> The notebook's code cell computes Silhouette only; Davies-Bouldin and Calinski-Harabasz (imported at the top) are discussed in its written analysis. The table above reports all three, computed on the same `df_2f` data.

### 🏅 Which algorithm performs best?

- **K-Means and Hierarchical are practically tied** – both build compact, well-separated round groups, and Ward linkage optimises almost the same thing as K-Means.
- **DBSCAN scores clearly lower** because at `eps = 0.5` it reports only 2 clusters. That is not a bug – it tells us the *density* of this data supports only 2 strongly dense regions, and DBSCAN refuses to invent the other 3.
- ✅ For **this dataset** (compact, round groups) → **K-Means is the best practical choice**. Hierarchical is equally good when management wants the dendrogram. DBSCAN wins only for odd-shaped clusters or outlier detection.

---

## 💼 Business Insights

### (a) Customer segments

<p align="center">
  <img src="https://img.shields.io/badge/💎_VIP-High_Income_%2B_High_Spend-ff5c8a?style=flat-square"/>
  <img src="https://img.shields.io/badge/🎓_Young-Low_Income_%2B_High_Spend-00d4ff?style=flat-square"/>
  <img src="https://img.shields.io/badge/🟡_Mass-Middle_Class-ffd166?style=flat-square"/>
  <img src="https://img.shields.io/badge/🧐_Untapped-High_Income_%2B_Low_Spend-06d6a0?style=flat-square"/>
  <img src="https://img.shields.io/badge/🏷️_Price_Sensitive-Low_Income_%2B_Low_Spend-b388ff?style=flat-square"/>
</p>

| Segment | Income | Spending | Who they are |
|---|:---:|:---:|---|
| Careful / low spenders | low | very low | Price-sensitive visitors, mostly older customers (avg. age 45) |
| Sensible middle class | medium | medium | Regular shoppers who buy what they need – the biggest group (81) |
| High income, high spenders | high | very high | Premium customers, biggest revenue source |
| Low income, high spenders | low | high | Very young crowd (avg. age 25) spending aggressively on fashion & food |
| Careless / wealthy low spenders | very high | very low | Rich visitors who come but do not spend |

### (b) One targeted marketing action per segment

| Segment | 🎯 Recommended action |
|---|---|
| 💎 **High income, high spenders** | VIP loyalty card, free parking, early access to premium brand launches, personal shopper |
| 🎓 **Low income, high spenders** | Student-discount days, easy EMI on electronics, heavy Instagram / WhatsApp campaigns |
| 🟡 **Sensible middle class** | Family combo offers, kids zone, festival campaigns to raise visit frequency |
| 🧐 **Wealthy low spenders** | Invitation-only luxury events and exclusive showroom previews – convert income into spend |
| 🏷️ **Careful low spenders** | Weekend discount coupons, “buy 2 get 1” offers to move them from low to medium spend |

```mermaid
mindmap
  root((Mall Marketing Strategy))
    VIP
      Loyalty card
      Free parking
      Premium launches
    Young spenders
      Student days
      EMI offers
      Social media
    Middle class
      Family combos
      Kids zone
      Festival campaigns
    Wealthy low spenders
      Luxury events
      Showroom previews
    Price sensitive
      Discount coupons
      Buy 2 get 1
```

> **Business implication:** the mall should **not** run one common advertisement for everyone. Segments **1 and 2** are the revenue engines, segment **3** is the biggest untapped opportunity (high income but spending score only ~17), and segment **0** is the mass market that needs frequency-based offers.

### (c) Recommended algorithm for deployment → **K-Means**

| Reason | Detail |
|---|---|
| ⚡ Fast | Cheapest of the three to run |
| 🧾 Explainable | Fixed number of segments – easy to present to non-technical managers |
| 🆕 Easy to deploy | A new customer is assigned instantly with the saved centroids |
| 📈 Best metrics | Highest Silhouette (0.555), lowest Davies-Bouldin (0.572) |

- Use **Hierarchical** when management wants a dendrogram to decide between e.g. 3 or 5 segments.
- Use **DBSCAN** when cluster shapes are unknown or finding **outlier customers** (fraud / unusual behaviour) is the main goal.

---

## 🧪 Extension — What if we use all 4 features?

The main tasks used only 2 features. Here K-Means is re-run on all 4 scaled features (`Gender`, `Age`, `Annual_Income`, `Spending_Score`).

```python
df_4f = df_scaled[['Gender', 'Age', 'Annual_Income', 'Spending_Score']]

km4 = KMeans(n_clusters=5, random_state=42, n_init=10)
lab4 = km4.fit_predict(df_4f)

print("silhouette with 2 features :", round(silhouette_score(df_2f, df['KMeans_Cluster']), 3))   # 0.555
print("silhouette with 4 features :", round(silhouette_score(df_4f, lab4), 3))                    # 0.350

pd.DataFrame({'2-feature': df['KMeans_Cluster'], '4-feature': lab4}).head(10)
```

<p align="center"><img src="assets/18_features_2_vs_4.png" width="50%" alt="2 vs 4 features"/></p>

**Result:** silhouette falls from **0.555 → 0.35**. `Gender` and `Age` do not separate the spending groups; they only add dimensions in which customers look alike, diluting the Income/Spending structure. Cluster numbers also change completely, and a 4-D result cannot be drawn on one scatter plot. ✅ Keeping `df_2f` as the primary model was the right decision.

---

## 🏁 Final Conclusion

All three unsupervised algorithms were applied to the Mall Customer dataset using **Annual Income** and **Spending Score**.

| # | Finding |
|:---:|---|
| 1 | **K-Means** and **Agglomerative (Ward)** both produced **5 clean segments** and agreed on **196 / 200** customers. |
| 2 | **DBSCAN** (eps = 0.5, min_samples = 5) reported only **2 dense groups + 8 noise points** – very sensitive to `eps`, better suited for odd shapes / outlier detection. |
| 3 | On metrics, **K-Means was best** (Silhouette 0.555, Davies-Bouldin 0.572) → recommended for deployment. |
| 4 | Adding Gender and Age (4 features) **reduced** quality (0.555 → 0.350). |
| 5 | The 5 segments are **directly usable** by marketing: VIP treatment, student/EMI offers, activation events for wealthy non-spenders, and discount coupons for price-sensitive groups. |

### 🔭 Possible future work

- Add **PCA / t-SNE** to visualise 4-feature clustering
- Try **Gaussian Mixture Models** for soft (probabilistic) segment membership
- Test **other Hierarchical linkages** (`average`, `complete`) and compare with Ward
- Wrap the K-Means model in a small **Streamlit app** that assigns a new customer to a segment
- Validate segments with **real purchase data** (basket size, visit frequency)

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/Mall-Customer-Segmentation.git
cd Mall-Customer-Segmentation

# 2. (optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook UL_PR1.ipynb
```

> Keep `Mall_Customers.csv` in the **same folder** as the notebook – it is read with a relative path.

---

## 📁 Repository Structure

```text
Mall-Customer-Segmentation/
│
├── 📓 UL_PR1.ipynb              # Main notebook (all 6 tasks + extension)
├── 📊 Mall_Customers.csv        # Dataset (200 customers)
├── 📄 README.md                 # You are here
├── 📦 requirements.txt          # Python dependencies
│
├── 📂 docs/
│   ├── Project_Question.pdf     # Original problem statement      (add your file)
│   └── Theory.pdf               # Theory notes                    (add your file)
│
└── 🖼️ assets/                    # Figures, GIFs and workflow used in this README
    ├── banner.png
    ├── workflow.png
    ├── kmeans_animation.gif
    ├── dbscan_eps_sweep.gif
    └── 01_… – 18_… .png
```

---

## 📚 Quick Reference — Metrics Cheat-Sheet

| Metric | Range | Better when | Intuition |
|---|---|:---:|---|
| **Silhouette** | −1 … 1 | higher ↑ | How close a point is to its own cluster vs the nearest other cluster |
| **Davies-Bouldin** | 0 … ∞ | lower ↓ | Average similarity between each cluster and its most similar one |
| **Calinski-Harabasz** | 0 … ∞ | higher ↑ | Ratio of between-cluster spread to within-cluster spread |
| **Inertia (WCSS)** | 0 … ∞ | lower ↓ (but always falls with `k`) | Total squared distance to own centroid – use the elbow, not the minimum |

---

## 👤 Author

<p align="center">
  <b>Your Name</b><br/>
  <a href="https://github.com/YOUR_USERNAME"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/YOUR_PROFILE"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:your.email@example.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

<p align="center">
  ⭐ If this project helped you, consider giving it a star!<br/>
  <img src="https://img.shields.io/badge/Made%20with-Python%20%26%20%E2%9D%A4-ff5c8a?style=flat-square"/>
</p>
