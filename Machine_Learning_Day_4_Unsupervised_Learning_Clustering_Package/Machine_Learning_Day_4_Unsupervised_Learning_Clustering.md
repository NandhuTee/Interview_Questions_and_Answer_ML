# Machine Learning Interview – Day 4: Unsupervised Learning and Clustering Algorithms

**Level:** Beginner-friendly with postgraduate and Ph.D. interview preparation  
**Goal:** Understand unsupervised learning, clustering algorithms, equations, numerical examples and interview questions.

## Q1. What is Unsupervised Learning?

**Definition:** Unsupervised learning is a type of Machine Learning in which an algorithm discovers patterns or structure from data without supplied target labels.

**Example:** A shop has customer purchase records but no customer-group labels. A clustering algorithm can group customers with similar buying behaviour.

**Main tasks**
1. **Clustering:** Groups similar data points. Examples: K-Means, Hierarchical Clustering, DBSCAN and Gaussian Mixture Models.
2. **Dimensionality reduction:** Represents data with fewer variables while preserving useful information. Examples: PCA, t-SNE and UMAP.
3. **Association rule learning:** Finds items that frequently occur together. Examples: Apriori, FP-Growth and ECLAT.

## Q2. What is Clustering?

**Definition:** Clustering groups data points so that points in the same cluster are more similar under a selected measure than points in different clusters.

**Example:** Grouping customers by annual income and spending score.

**Diagram explanation:** In a clustering plot, each dot represents one data point. Dots with the same colour belong to the same cluster. The algorithm creates groups; a researcher interprets what each group means.

## Q3. K-Means Clustering

**Definition:** K-Means partitions data into a selected number, K, of clusters. It assigns each point to its nearest centroid and repeatedly updates the centroids.

**Important terms**
- K: number of clusters.
- Centroid: mean position of the points in a cluster.
- Inertia: sum of squared distances from points to their assigned centroids.

**Steps**
1. Choose K.
2. Initialize K centroids.
3. Calculate distances from each point to each centroid.
4. Assign each point to its nearest centroid.
5. Recalculate each centroid using the mean of its assigned points.
6. Repeat until assignments or centroids stabilize, or a stopping condition is reached.

**Objective function**

\[
J = \sum_{i=1}^{K}\sum_{x\in C_i}\|x-\mu_i\|^2
\]

Here, C_i is cluster i, x is a data point, and μ_i is its centroid. K-Means minimizes the within-cluster sum of squared distances.

**Numerical example**

Data points: 2, 4, 10, 12. Choose K=2 and initial centroids 2 and 10.

| Point | Distance to 2 | Distance to 10 | Cluster |
|---:|---:|---:|---|
| 2 | 0 | 8 | 1 |
| 4 | 2 | 6 | 1 |
| 10 | 8 | 0 | 2 |
| 12 | 10 | 2 | 2 |

Updated centroids:

\[
\mu_1=(2+4)/2=3
\]
\[
\mu_2=(10+12)/2=11
\]

Final clusters: {2, 4}, centroid 3; and {10, 12}, centroid 11.

**Diagram explanation:** Show the data points, initial centroids, nearest-centroid assignments, updated centroids and final groups.

**Advantages:** Simple, relatively fast, easy to implement.

**Limitations:** Requires K in advance; sensitive to initialization, outliers and feature scaling; may perform poorly on irregularly shaped or differently dense clusters.

**Interview point:** K-Means is centroid-based and requires the number of clusters.

## Q4. Hierarchical Clustering

**Definition:** Builds a hierarchy of clusters, commonly displayed as a tree called a dendrogram.

**Types**
- **Agglomerative (bottom-up):** Starts with each point as its own cluster and repeatedly merges clusters.
- **Divisive (top-down):** Starts with all points in one cluster and repeatedly divides it.

**Linkage methods**
- Single: minimum distance between points in two clusters.
- Complete: maximum distance between points in two clusters.
- Average: average pairwise distance.
- Ward: merges clusters based on the increase in within-cluster variance.

**Numerical example**

Points A=1, B=2, C=8.

\[
d(A,B)=|1-2|=1
\]
\[
d(A,C)=|1-8|=7
\]
\[
d(B,C)=|2-8|=6
\]

Agglomerative single linkage first merges A and B at distance 1. The distance from {A,B} to C is min(7,6)=6.

**Diagram explanation:** A dendrogram shows individual points at the bottom and merges as branches. The merge height indicates the distance at which clusters join. Cutting the tree at a selected height gives clusters.

**Advantages:** Shows nested groups; final cluster count can be selected by cutting the dendrogram.

**Limitations:** Can be expensive for large datasets; early merge decisions are generally not undone; depends on distance and linkage choices.

## Q5. DBSCAN

**Definition:** DBSCAN means Density-Based Spatial Clustering of Applications with Noise. It forms clusters in dense regions and can mark isolated points as noise.

**Parameters**
- Epsilon (ε): neighbourhood radius.
- MinPts: minimum number of points in the epsilon-neighbourhood for a point to be a core point. The point itself is counted in the standard definition.

**Point types**
1. Core point: has at least MinPts points in its epsilon-neighbourhood.
2. Border point: is within the neighbourhood of a core point but does not itself have enough neighbours to be core.
3. Noise point: is neither a core point nor a border point of a cluster.

**Steps:** Select an unvisited point, find its neighbourhood, expand a cluster from a core point, include density-reachable points, and identify remaining points as noise.

**Example:** GPS locations may form dense groups around busy areas, while isolated locations are marked as noise.

**Diagram explanation:** Label core points, border points, noise points and an epsilon-radius circle.

**Advantages:** Does not require the number of clusters; can find irregular shapes; identifies noise.

**Limitations:** Choosing ε and MinPts can be difficult; struggles with clusters of very different densities and high-dimensional data.

## Q6. Gaussian Mixture Model (GMM)

**Definition:** GMM represents data as a mixture of Gaussian probability distributions. It can estimate the probability that each point belongs to each component.

**Equation**

\[
p(x)=\sum_{k=1}^{K}\pi_k\mathcal{N}(x\mid\mu_k,\Sigma_k)
\]

- K: number of Gaussian components.
- π_k: mixing weight, with all weights summing to 1.
- μ_k: mean of component k.
- Σ_k: covariance matrix.
- N: Gaussian probability density.

**How it works – Expectation-Maximization (EM)**
1. Initialize component parameters.
2. E-step: estimate each component's responsibility for each data point.
3. M-step: update means, covariance matrices and mixing weights.
4. Repeat until convergence or a stopping condition.

**Example:** Student marks may come from two overlapping populations. GMM can estimate each student's probability of belonging to each group.

**Diagram explanation:** Show data points, overlapping bell-shaped Gaussian components, their means and spreads, and soft membership probabilities.

**Advantages:** Supports soft clustering; can represent elliptical clusters; provides a probability model.

**Limitations:** Component count and initialization matter; assumes a Gaussian-mixture representation is suitable.

## Q7. Compare the Four Clustering Algorithms

| Feature | K-Means | Hierarchical | DBSCAN | GMM |
|---|---|---|---|---|
| Main idea | Centroids | Cluster hierarchy | Density | Gaussian mixture |
| Choose cluster count? | Yes | Can cut dendrogram | No | Usually choose components |
| Shape | Best for compact groups | Depends on linkage | Irregular shapes possible | Gaussian-shaped components |
| Noise detection | Not explicit | Not explicit | Yes | Not specifically |
| Membership | Hard | Usually hard after cutting | Hard | Can be soft |

## Q8. Clustering Evaluation Metrics

Internal metrics evaluate cluster structure without requiring reference labels. External metrics compare clusters with known labels.

### 1. Silhouette Score

For a point, a is its average distance to points in its own cluster; b is the smallest average distance to another cluster.

\[
s=\frac{b-a}{\max(a,b)}
\]

Range: -1 to 1.
- Near 1: well matched to its cluster.
- Near 0: near a boundary.
- Below 0: may be assigned to an unsuitable cluster.

### 2. Davies-Bouldin Index
Compares within-cluster scatter with separation between clusters. Lower is generally better.

### 3. Adjusted Rand Index (ARI)
Compares predicted clusters with known reference labels while adjusting for chance. A value of 1 indicates perfect agreement.

**Important:** Accuracy is not a default clustering metric when ground-truth labels are unavailable.

## Q9. Common Interview Questions and Answers

1. **What is unsupervised learning?** It discovers patterns from data without supplied target labels.
2. **What is clustering?** Grouping similar data points using a chosen similarity or distance measure.
3. **Give a clustering example.** Customer segmentation by purchasing behaviour.
4. **What is K-Means?** A centroid-based method that partitions data into K clusters.
5. **What is a centroid?** The mean position of points assigned to a cluster.
6. **Why scale features for K-Means?** Large-range features can dominate distance calculations.
7. **What is inertia?** The sum of squared distances from points to their assigned centroids.
8. **What is a dendrogram?** A tree diagram showing hierarchical cluster merges or divisions.
9. **Agglomerative vs divisive?** Agglomerative is bottom-up; divisive is top-down.
10. **What is DBSCAN?** A density-based algorithm that can identify noise points.
11. **What are ε and MinPts?** Neighbourhood radius and minimum neighbour count in DBSCAN.
12. **What is a core point?** A point with enough observations in its epsilon-neighbourhood.
13. **What is a noise point?** A point not assigned to a DBSCAN cluster.
14. **What is GMM?** A probabilistic model representing data as Gaussian components.
15. **What is soft clustering?** Assigning membership probabilities to multiple clusters.
16. **K-Means vs GMM?** K-Means makes nearest-centroid hard assignments; GMM can give probabilistic soft assignments.
17. **What is silhouette score?** A measure comparing within-cluster closeness with separation from other clusters.
18. **Do clusters always represent true categories?** No. Results depend on data, features, distance and algorithm settings and need interpretation.

## Q10. Multiple-Choice Questions

**1. Unsupervised learning generally uses:**  
A. Supplied target labels  B. Data without supplied target labels  C. Only rewards  D. Only images

**2. Which algorithm uses centroids?**  
A. K-Means  B. DBSCAN  C. Apriori  D. Q-Learning

**3. K represents:**  
A. Features  B. Number of clusters  C. Labels  D. Epochs

**4. Which diagram is used for hierarchical clustering?**  
A. Confusion matrix  B. Dendrogram  C. ROC curve  D. Neural network

**5. Which algorithm can identify noise using density?**  
A. Linear Regression  B. DBSCAN  C. Logistic Regression  D. PCA

**6. Epsilon in DBSCAN is:**  
A. Cluster count  B. Neighbourhood radius  C. Learning rate  D. Feature count

**7. Which method can provide probabilistic cluster membership?**  
A. GMM  B. Basic K-Means  C. Linear Regression  D. Apriori

**8. Which is a dimensionality-reduction method?**  
A. PCA  B. DBSCAN  C. K-Means  D. Apriori

**9. Which is an internal clustering metric?**  
A. Accuracy  B. Silhouette Score  C. Recall  D. F1-score

**10. Which method finds frequent item relationships?**  
A. Apriori  B. SVR  C. KNN Regression  D. Linear Regression

### Answer key

| Q | Answer | Explanation |
|---:|:---:|---|
| 1 | B | Unsupervised learning uses data without supplied target labels. |
| 2 | A | K-Means updates centroids. |
| 3 | B | K is the selected cluster count. |
| 4 | B | A dendrogram shows a hierarchy. |
| 5 | B | DBSCAN can mark low-density points as noise. |
| 6 | B | Epsilon is the neighbourhood radius. |
| 7 | A | GMM estimates component membership probabilities. |
| 8 | A | PCA reduces dimensionality. |
| 9 | B | Silhouette Score is an internal metric. |
| 10 | A | Apriori discovers frequent itemsets and rules. |

## Q11. Short Practice Questions

1. Define unsupervised learning and give two applications.
2. Explain clustering with an example.
3. Describe K-Means step by step.
4. Calculate the updated centroids for 2, 4, 10, 12 when K=2 and initial centroids are 2 and 10.
5. Differentiate agglomerative and divisive clustering.
6. Explain core, border and noise points in DBSCAN.
7. Explain the E-step and M-step in GMM.
8. Compare K-Means and GMM.
9. What does a silhouette score close to -1 suggest?
10. Why should clustering results be interpreted carefully?

## Quick Revision

- Unsupervised learning discovers patterns without supplied target labels.
- Clustering groups similar data points.
- Dimensionality reduction uses fewer variables.
- Association rules find items that occur together.
- K-Means uses centroids and requires K.
- Hierarchical clustering produces a dendrogram.
- Agglomerative is bottom-up; divisive is top-down.
- DBSCAN uses density and can identify noise.
- GMM models data as a mixture of Gaussian distributions.
- GMM can provide soft membership probabilities.
- Silhouette Score is an internal clustering metric.
- Clustering outputs need interpretation.

**Day 4 key interview sentence:**

“Unsupervised learning discovers patterns in data without supplied target labels. Its common tasks include clustering, dimensionality reduction and association rule learning. Important clustering algorithms include K-Means, Hierarchical Clustering, DBSCAN and Gaussian Mixture Models.”


---

# Illustrated Diagram Guide – Day 4

The following ten diagrams support the topics in these notes. Each image is a teaching illustration; plotted points and values are illustrative, not experimental data.

## Unsupervised Learning Workflow

![Unsupervised Learning Workflow](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/01_unsupervised_learning_workflow.png)

**Diagram explanation:** Data without supplied target labels is prepared, a suitable method is selected, patterns are discovered, the structure is evaluated, and the results are interpreted.

## Clustering Concept

![Clustering Concept](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/02_clustering_concept.png)

**Diagram explanation:** Each dot is one observation described by two features. Colours show illustrative groups assigned by a clustering method. The colours are not labels supplied to an unsupervised algorithm.

## K-Means Assignment and Centroid Update

![K-Means Assignment and Centroid Update](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/03_kmeans_steps.png)

**Diagram explanation:** Points are assigned to the nearest initial centroid. The centroid of each group is then recalculated as the mean of its points. The arrows show the centroid updates for this illustrative dataset.

## Hierarchical Clustering Dendrogram

![Hierarchical Clustering Dendrogram](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/04_hierarchical_dendrogram.png)

**Diagram explanation:** A and B merge first, and C and D merge next. The two groups merge at a larger distance. A horizontal cut between the two merge heights produces two clusters.

## DBSCAN Point Types

![DBSCAN Point Types](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/05_dbscan_point_types.png)

**Diagram explanation:** Blue circles illustrate core points, orange squares illustrate border points, and red crosses illustrate noise. The dashed circle represents an example epsilon neighbourhood.

## Gaussian Mixture Model Components

![Gaussian Mixture Model Components](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/06_gmm_components.png)

**Diagram explanation:** The two component curves are weighted Gaussian densities. Their sum is the mixture density. Overlap means a point can have non-zero membership probability for more than one component.

## Clustering Algorithm Comparison

![Clustering Algorithm Comparison](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/07_clustering_comparison.png)

**Diagram explanation:** This table contrasts the main idea, cluster-count selection, typical use and membership style of four clustering algorithms. Actual performance depends on the dataset and settings.

## Silhouette Score

![Silhouette Score](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/08_silhouette_score.png)

**Diagram explanation:** The within-cluster distance a is compared with the nearest-other-cluster distance b. A larger b relative to a gives a higher silhouette score.

## Association Rule Learning

![Association Rule Learning](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/09_association_rule_learning.png)

**Diagram explanation:** Transaction records are examined for frequent itemsets, which can be used to form rules such as Bread → Butter. Support, confidence and lift measure different properties of a rule.

## Dimensionality Reduction

![Dimensionality Reduction](Machine_Learning_Day_4_Unsupervised_Learning_Clustering_images/10_dimensionality_reduction.png)

**Diagram explanation:** The original observations have two features. The principal direction indicates a one-dimensional projection that captures a large part of the variation in this illustrative dataset.

