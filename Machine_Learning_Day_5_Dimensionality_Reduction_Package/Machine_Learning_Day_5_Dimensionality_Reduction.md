# Machine Learning Interview – Day 5: Dimensionality Reduction

**Purpose:** Ph.D. Computer Science interview preparation and board presentation.  
**Language:** Simple English. Each topic has a definition, example, picture explanation, algorithm, equations where relevant, and a real-world use case.

> This day introduces dimensionality reduction. It does not repeat the earlier lessons on classification, regression or clustering.

## 1. Dimensionality Reduction

**Definition:** Dimensionality reduction reduces the number of input features while trying to keep useful information.

**Example:** A medical dataset has 100 numerical features for each patient. A dimensionality-reduction method may represent it using a smaller number of new features.

**Board sentence:** “Dimensionality reduction reduces the number of features while preserving useful information.”

![PCA projection](Machine_Learning_Day_5_Dimensionality_Reduction_images/01_pca_projection.png)

**Picture explanation:** The dots show observations in two dimensions. The dashed line shows a direction with high variation. The projected points represent the observations along that direction.

## 2. Principal Component Analysis (PCA)

**Definition:** PCA is an unsupervised method that transforms correlated features into fewer new variables called principal components. The first components capture the largest possible variance.

**Example:** Mathematics, Physics and Chemistry marks may be related. PCA can represent these three features using fewer components.

**Picture explanation:** Each dot is an observation. The line is the first principal component. Projecting points onto it converts the 2D data into one dimension.

**Algorithm:**
1. Arrange observations in rows and features in columns.
2. Centre the features; standardize them when scales differ.
3. Calculate the covariance matrix.
4. Find eigenvalues and eigenvectors.
5. Sort them by decreasing eigenvalue.
6. Select the leading components.
7. Project the data onto those components.

**Equations**

\[
C=\frac{1}{n-1}X_c^T X_c
\]

\[
Cv=\lambda v
\]

\[
Z=X_cW
\]

Here, \(X_c\) is centred data, \(C\) is the covariance matrix, \(v\) is an eigenvector, \(\lambda\) is its eigenvalue, \(W\) contains selected eigenvectors, and \(Z\) is the reduced data.

**Example with values**

\[
C=\begin{bmatrix}2&0\\0&1\end{bmatrix}
\]

The eigenvalues are 2 and 1. The first component is along the first feature because it has the larger eigenvalue.

\[
\text{Explained variance ratio}=\frac{2}{2+1}=0.667=66.7\%
\]

So the first component explains 66.7% of the variance in this example.

**Real-world use case:** In medical imaging, PCA can reduce a large set of extracted image features before visualization or another prediction model. PCA does not itself diagnose a disease.

**Board sentence:** “PCA finds directions of maximum variance and projects data onto the selected directions.”

## 3. Linear Discriminant Analysis (LDA)

**Definition:** LDA is a supervised method used for classification and dimensionality reduction. It finds directions that separate known classes.

**Example:** Patient records are labelled as Class A or Class B. LDA finds a projection that aims to separate these two groups.

![LDA separation](Machine_Learning_Day_5_Dimensionality_Reduction_images/02_lda_separation.png)

**Picture explanation:** Blue and orange points are two known classes. The arrow shows an illustrative direction that aims to separate their centres while keeping points within each class close.

**Algorithm:**
1. Use labelled training data.
2. Calculate the mean of each class.
3. Calculate within-class scatter.
4. Calculate between-class scatter.
5. Find directions that maximize between-class separation relative to within-class spread.
6. Project the observations onto selected directions.

**Objective**

\[
J(w)=\frac{w^T S_B w}{w^T S_W w}
\]

\(S_B\) is the between-class scatter matrix, \(S_W\) is the within-class scatter matrix, and \(w\) is the projection direction.

For \(C\) classes, standard LDA can produce at most \(C-1\) discriminant dimensions.

**Real-world use case:** Face-recognition systems can use LDA to find feature directions that separate known identities.

**Board sentence:** “LDA uses class labels and finds directions that separate the classes.”

## 4. t-Distributed Stochastic Neighbor Embedding (t-SNE)

**Definition:** t-SNE is a non-linear dimensionality-reduction method mainly used to visualize high-dimensional data in two or three dimensions.

**Example:** A researcher has image representations with hundreds of features. t-SNE can create a 2D map to inspect whether similar images appear close together.

![t-SNE visualization](Machine_Learning_Day_5_Dimensionality_Reduction_images/03_tsne_visualization.png)

**Picture explanation:** The left panel represents the original feature space conceptually. The right panel illustrates a 2D map. t-SNE tries to preserve local neighbourhood similarities. This drawing is conceptual, not an experimental result.

**Algorithm:**
1. Calculate similarities between points in the original space.
2. Convert similarities into probability values.
3. Place points in a low-dimensional space.
4. Calculate low-dimensional similarities using a Student t-distribution.
5. Minimize the difference between the two similarity distributions.
6. Repeat the optimization.

**Objective function**

\[
KL(P\|Q)=\sum_{i\ne j}p_{ij}\log\frac{p_{ij}}{q_{ij}}
\]

\(p_{ij}\) is the high-dimensional similarity probability and \(q_{ij}\) is the low-dimensional similarity probability.

**Real-world use case:** Researchers use t-SNE to explore high-dimensional gene-expression profiles or image embeddings.

**Limitation:** t-SNE is mainly for visualization. Distances between separate groups and apparent group sizes should not automatically be treated as reliable global measurements.

**Board sentence:** “t-SNE creates a 2D or 3D map that tries to preserve local neighbourhood relationships.”

## 5. Uniform Manifold Approximation and Projection (UMAP)

**Definition:** UMAP is a non-linear dimensionality-reduction method. It builds a representation of neighbourhood relationships and maps the data into fewer dimensions.

**Example:** A researcher has many medical-image feature vectors. UMAP can create a 2D map for exploring local structure.

![UMAP map](Machine_Learning_Day_5_Dimensionality_Reduction_images/04_umap_map.png)

**Picture explanation:** The panels show a conceptual input structure and an illustrative lower-dimensional map. They are not outputs from a fitted UMAP experiment.

**Algorithm:**
1. Find nearest neighbours for each observation.
2. Build a weighted neighbourhood graph.
3. Create a low-dimensional representation.
4. Optimize the map to preserve important neighbourhood relationships.

**Important parameters:**
- `n_neighbors`: controls neighbourhood size and the balance between local and broader structure.
- `min_dist`: influences how tightly points can be packed.
- `n_components`: number of output dimensions.

**Real-world use case:** UMAP is used to visualize high-dimensional gene-expression data and explore possible cell populations.

**Limitation:** A 2D UMAP plot is a map of neighbourhood structure. Interpret distances between far-apart groups carefully.

**Board sentence:** “UMAP builds a neighbourhood graph and maps it into fewer dimensions.”

## 6. Singular Value Decomposition (SVD)

**Definition:** SVD is a matrix factorization method. It represents a matrix as the product of three matrices.

**Equation**

\[
A=U\Sigma V^T
\]

- \(A\): original matrix.
- \(U\): left singular vectors.
- \(\Sigma\): diagonal matrix of singular values.
- \(V^T\): transpose of the right singular-vector matrix.

![SVD factorization](Machine_Learning_Day_5_Dimensionality_Reduction_images/05_svd_factorization.png)

**Picture explanation:** The original matrix is decomposed into three parts. Singular values are ordered from largest to smallest. Keeping only the largest values and matching vectors gives a lower-rank approximation.

**Algorithm:**
1. Start with a data matrix \(A\).
2. Compute its SVD.
3. Sort singular values from largest to smallest.
4. Keep the top \(k\) values and corresponding vectors.
5. Reconstruct an approximation using those components.

**Low-rank approximation**

\[
A_k=U_k\Sigma_kV_k^T
\]

**Numerical example**

\[
A=\begin{bmatrix}3&0\\0&1\end{bmatrix}
\]

Its singular values are 3 and 1. Keeping only the largest gives:

\[
A_1=\begin{bmatrix}3&0\\0&0\end{bmatrix}
\]

This rank-1 approximation keeps the strongest component and drops the smaller one.

**Real-world use case:** Recommendation systems can use matrix factorization to represent user-item rating data with a smaller number of latent factors.

**Board sentence:** “SVD decomposes a matrix into three matrices and can produce a compact low-rank approximation.”

## 7. Comparison of the Five Methods

| Method | Uses class labels? | Main purpose | Typical output |
|---|---|---|---|
| PCA | No | Preserve high-variance directions | Principal components |
| LDA | Yes | Separate known classes | Discriminant components |
| t-SNE | No | Visualize local similarities | 2D or 3D map |
| UMAP | No | Map neighbourhood structure | Lower-dimensional embedding |
| SVD | Not inherently | Factorize a matrix | Singular vectors and values |

**Important distinction:** PCA, t-SNE and UMAP are commonly used for unsupervised dimensionality reduction. LDA uses class labels. SVD is a general matrix factorization method that can support dimensionality reduction.

## 8. Board Presentation – One-Minute Explanation

“Dimensionality reduction is useful when a dataset contains too many features. It reduces the number of features while trying to retain useful information.

PCA finds directions with maximum variance. LDA uses class labels and finds directions that separate classes. t-SNE creates a low-dimensional visualization that preserves local similarities. UMAP builds a neighbourhood graph and maps the data into fewer dimensions. SVD decomposes a matrix into three matrices and can create a compact approximation.

These methods are useful in medical imaging, face recognition, gene-expression analysis and recommendation systems.”

## 9. Interview Questions and Answers

1. **What is dimensionality reduction?** Reducing the number of features while preserving useful information.
2. **What is PCA?** A method that transforms features into principal components ordered by explained variance.
3. **Does standard PCA use class labels?** No.
4. **What is a principal component?** A direction formed as a linear combination of original features.
5. **What does an eigenvalue represent in PCA?** The variance captured along its eigenvector.
6. **What is LDA?** A supervised method that finds projections to separate labelled classes.
7. **PCA vs LDA?** PCA focuses on variance; LDA focuses on class separation.
8. **What is t-SNE used for?** Visualizing high-dimensional data in two or three dimensions.
9. **What is UMAP?** A non-linear method that builds and preserves neighbourhood structure in a lower-dimensional map.
10. **What is SVD?** Matrix factorization into \(U\), \(\Sigma\) and \(V^T\).
11. **What is low-rank approximation?** An approximation that retains a smaller number of important singular components.
12. **Can a t-SNE plot prove that clusters exist?** No. A visualization alone does not prove meaningful clusters.

## 10. Practice Questions

1. Explain dimensionality reduction with a practical example.
2. Draw and explain the PCA projection diagram.
3. What is the role of eigenvalues and eigenvectors in PCA?
4. Explain the difference between PCA and LDA.
5. Why is t-SNE mainly used for visualization?
6. Explain the main idea behind UMAP.
7. Write the SVD equation and define its matrices.
8. Give one real-world use case for each method.

## Quick Revision

- Dimensionality reduction reduces the number of features.
- PCA preserves directions with high variance.
- LDA uses class labels to find separating directions.
- t-SNE visualizes local neighbourhood relationships.
- UMAP builds a neighbourhood graph and creates a lower-dimensional map.
- SVD factorizes a matrix into \(U\), \(\Sigma\) and \(V^T\).
- A visualization helps exploration but is not, by itself, proof of a scientific finding.

**Day 5 key interview sentence:**

“Dimensionality reduction converts high-dimensional data into a smaller representation while preserving useful structure. Important methods include PCA, LDA, t-SNE, UMAP and SVD.”
