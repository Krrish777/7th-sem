---
type: "topic"
subject: "Data Science"
unit: 4
syllabus_topics:
  - "clustering"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Clustering Techniques and Applications

> [!question] Asked: GU paper T-11718, Q9(a), 7 marks
> "Write a short note on Clustering techniques and their applications."
>
> **For 7 marks write:** sections 2, 4 (types with the table), 5 and 8. **For 14 marks** add the worked example (6), the dendrogram, DBSCAN detail and evaluation (7).

> [!info] Source
> Built from the syllabus and standard references [outside prof's notes]; the professor's PDFs were empty. Follows Han, Kamber & Pei, *Data Mining: Concepts and Techniques* (3rd ed., Ch. 10) and Leskovec et al., *Mining of Massive Datasets* Ch. 7 (a syllabus textbook). The k-means numbers were computed in code. The same answer, sized for the paper, is in [[GU T-11718 Q9 Solutions]].

## 1. Introduction
Much real data has no labels: customer records, documents, pixels, gene readings. **Clustering** finds natural groups in such data without being told what the groups are. It is the main technique of **unsupervised learning** and is often the first step of data exploration: the groups are found first, and analysts name and use them afterwards.

## 2. Definition
> [!note] Definition: Clustering
> **Clustering** (cluster analysis) is the process of partitioning a set of data objects into subsets (**clusters**) so that objects in the same cluster are **similar** to one another and **dissimilar** to objects in other clusters. Similarity is measured by a distance function on the attributes. Because no class labels are used, clustering is **unsupervised** ("learning by observation"). (Han, Kamber & Pei)

**Good clustering:** high **intra-cluster** similarity (tight clusters) and low **inter-cluster** similarity (well separated).

> [!example] Draw this (Diagram 1: the example data before and after clustering)
~~~
   5 ┤                    F
   4 ┤                D   E
   3 ┤            G
   2 ┤    C
   1 ┤    A   B
     └────┬───┬───┬───┬───┬─── x
          1   2   3   4   5

   AFTER k-means (k = 2):  cluster 1 = {A, B, C}, centroid ✚ (1.33, 1.33)
                           cluster 2 = {D, E, F, G}, centroid ✚ (4.25, 4)
   draw a loop around each group and mark ✚ at each centroid
~~~

## 3. Distance (similarity) measures
For points p = (p₁ … pₙ) and q = (q₁ … qₙ):
- **Euclidean:** d(p, q) = √Σ(pᵢ − qᵢ)² (the usual choice; used below).
- **Manhattan:** d(p, q) = Σ|pᵢ − qᵢ|.
- **Cosine similarity** for text vectors: cos θ = p·q / (‖p‖‖q‖).
Attributes on different scales must be **normalised** first, or the attribute with the largest range dominates the distance.

## 4. Types of clustering techniques
1. **Partitioning methods:** divide n objects into k groups, then improve the groups by moving objects. **k-means** represents each cluster by its mean (centroid); **k-medoids (PAM)** uses an actual object, which is less affected by outliers.
2. **Hierarchical methods:** build a tree of clusters (a **dendrogram**). **Agglomerative** (bottom-up, AGNES) starts with each object alone and merges the two closest clusters at each step; **divisive** (top-down, DIANA) starts with one cluster and splits. Closeness of clusters: single link (closest pair), complete link (farthest pair), average link.
3. **Density-based methods:** a cluster is a dense region separated by sparse regions. **DBSCAN** uses a radius ε and a minimum count MinPts: core points have at least MinPts neighbours within ε; clusters grow from core points; isolated points are labelled **noise**. Finds clusters of any shape.
4. **Grid-based methods:** quantise the space into cells and cluster the cells (**STING**, **CLIQUE**); very fast on large data.
5. **Model-based methods:** assume the data come from a mixture of distributions and fit it, e.g. **Gaussian mixture with the EM algorithm**; gives each point a probability of belonging to each cluster (soft clustering).

> [!example] Draw this (Diagram 2: dendrogram, agglomerative clustering of 5 points)
~~~
   height = distance at which clusters merge
       ┤        ┌──────────────┐     ← cut below this level → 2 clusters
       │        │              │       {P, Q, R} and {S, T}
       ┤    ┌───┴──┐        ┌──┴──┐
       ┤  ┌─┴─┐    │        │     │
       │  P   Q    R        S     T
   merge order: (P,Q) → (PQ,R) → (S,T) → all (schematic)
~~~

| Basis | Partitioning (k-means) | Hierarchical | Density-based (DBSCAN) |
|---|---|---|---|
| Needs k in advance? | Yes | No (cut the tree) | No (needs ε, MinPts) |
| Cluster shape | Roughly spherical | Depends on linkage | Any shape |
| Outliers / noise | Sensitive | Sensitive (single link chains) | Labelled as noise |
| Cost | Fast, O(nkt) | Slow, O(n²) or more | Moderate with an index |
| Output | k flat clusters | Tree of nested clusters | Clusters + noise points |

## 5. k-means algorithm
1. Choose k and pick k initial centroids (e.g. k objects).
2. **Assign** each object to the nearest centroid.
3. **Update** each centroid as the mean of its objects.
4. Repeat 2–3 until the assignments (centroids) stop changing.
It minimises the **sum of squared errors SSE = Σ over clusters Σ over points ‖p − cᵢ‖²**.

## 6. Worked example (computed in Python)
**Data:** A(1, 1), B(2, 1), C(1, 2), D(4, 4), E(5, 4), F(5, 5), G(3, 3). k = 2; initial centroids c₁ = A(1, 1), c₂ = B(2, 1). One substitution: d(G, c₁) = √((3 − 1)² + (3 − 1)²) = √8 = 2.8284; d(G, c₂) = √(1 + 4) = 2.2361, so G → C2.

| Iteration | Centroids used | Cluster 1 | Cluster 2 | New centroids | SSE (new) |
|---|---|---|---|---|---|
| 1 | (1, 1), (2, 1) | A, C | B, D, E, F, G | (1, 1.5), (3.8, 3.4) | 16.5 |
| 2 | (1, 1.5), (3.8, 3.4) | A, B, C | D, E, F, G | (1.3333, 1.3333), (4.25, 4) | 6.0833 |
| 3 | (1.3333, 1.3333), (4.25, 4) | A, B, C | D, E, F, G | unchanged | 6.0833 |

> [!success] Result
> Converged after 3 iterations: **C1 = {A, B, C}, centroid (1.3333, 1.3333); C2 = {D, E, F, G}, centroid (4.25, 4)**; SSE fell from 16.5 to 6.0833. In iteration 2, B moved from C2 to C1 (distance 1.118 to (1, 1.5) vs 3 to (3.8, 3.4)): the poor start was corrected.

## 7. Evaluating clusters
- **SSE / within-cluster variance:** lower is tighter; the **elbow method** plots SSE against k and picks the bend.
- **Silhouette coefficient** (−1 to 1): compares a point's distance to its own cluster with the nearest other cluster; near 1 is good.
- **External check:** if some labels exist, compare clusters with them (purity).

## 8. Applications

| Field | Use of clustering |
|---|---|
| Marketing | Customer segmentation for targeted offers |
| Information retrieval | Grouping documents and search results by topic |
| Image processing | Image segmentation, colour quantisation |
| Fraud and security | Outlier (anomaly) detection: points far from every cluster |
| Biology and medicine | Grouping genes with similar expression; patient subgroups |
| City planning, insurance | Grouping houses by type, value and location; policy-holder groups |

| Advantages | Limitations |
|---|---|
| No labelled data needed | Result depends on distance measure and scaling |
| Reveals hidden structure; good first look at data | k-means needs k and is sensitive to start and outliers |
| Reduces large data to a few representatives | Clusters still need a human to interpret them |

## 9. k-means vs hierarchical vs DBSCAN: when to use which
```mermaid
flowchart TD
  Q["Do you know how many clusters?"] -->|"yes"| KM["k-means or k-medoids"]
  Q -->|"no"| S["Are clusters odd shapes or is there noise?"]
  S -->|"yes"| DB["DBSCAN"]
  S -->|"no, want a hierarchy"| HC["Hierarchical: cut the dendrogram"]
```
*Example:* a shop that wants exactly 4 customer segments uses k-means; a city mapping irregular crime hotspots uses DBSCAN; a biologist building a family tree of species uses hierarchical clustering.

## 10. Conclusion
Clustering groups unlabelled data by similarity so that clusters are internally tight and well separated. The main techniques are partitioning (k-means, k-medoids), hierarchical (agglomerative and divisive), density-based (DBSCAN), grid-based and model-based (EM). In the worked example, k-means split seven points into two clusters in three iterations and cut SSE from 16.5 to 6.08. Applications range from customer segmentation and document grouping to image segmentation and fraud detection.

> [!tip] Remember
> - Clustering = unsupervised; high intra-cluster, low inter-cluster similarity.
> - Distances: Euclidean, Manhattan, cosine; normalise attributes first.
> - Five families: partitioning, hierarchical, density, grid, model-based.
> - k-means: choose k → assign → update → repeat; minimises SSE.
> - DBSCAN: ε and MinPts, any shape, marks noise.
> - Evaluate with SSE/elbow and silhouette.

Previous: [[DS-U4-02 Recommendations and Business Analytics]] · Next: [[DS-U4-04 Text Analytics]] · [[DS - Home]]
