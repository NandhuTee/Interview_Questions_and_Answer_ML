# Machine Learning Interview -- Day 2: Classification Algorithms

**Level:** Beginner-friendly, with Ph.D. interview preparation\
**Language:** Simple English\
**Topic:** Supervised learning -- classification

------------------------------------------------------------------------

## Q1. What are classification algorithms?

### Definition

A **classification algorithm** is a supervised machine learning method
that learns from labelled examples and predicts which category (class) a
new item belongs to.

### In simple words

We show the computer examples with correct labels. It learns patterns
from those examples. Later, it uses what it learned to choose a label
for new data.

### Example: Email spam detection

1.  Collect emails.
2.  Label each email as **Spam** or **Not Spam**.
3.  Train a classification model using the labelled emails.
4.  Give the model a new email.
5.  The model predicts its class.

**Important terms**

-   **Feature:** An input detail used by the model, such as the number
    of links in an email.
-   **Label / class:** The answer the model should predict, such as
    Spam.
-   **Training data:** Examples used to teach the model.
-   **Prediction:** The model's answer for new data.

### How classification works

1.  Collect labelled examples.
2.  Prepare the features and labels.
3.  Split the data into training and test sets.
4.  Fit preprocessing steps using training data only.
5.  Train the classifier on the training data.
6.  Predict labels for the test data.
7.  Evaluate the predictions using suitable metrics.

------------------------------------------------------------------------

## Q2. What are the types of classification algorithms?

The following are commonly used classification algorithms. Some
algorithms, such as Decision Trees, Random Forests, SVMs and Neural
Networks, can also be adapted for regression.

### 1. Logistic Regression

![Logistic Regression: sigmoid curve and binary
classification](Machine_Learning_Day_2_Classification_Algorithms_images/01_logistic_regression.png)

*Figure 1. Logistic Regression converts a weighted input score into a
probability. A threshold, often 0.5, can turn that probability into a
class prediction.*

**Definition:** Logistic Regression is a supervised algorithm that
estimates the probability that an example belongs to a class.

**Simple explanation:** It calculates a probability between 0 and 1. For
a simple binary classifier, a probability at or above a chosen threshold
may be labelled Class 1; a lower probability may be labelled Class 0.

**How it works**

1.  It receives input features.
2.  It calculates a weighted score from those features.
3.  It passes the score through a sigmoid function for binary
    classification.
4.  It produces a probability.
5.  It applies a decision threshold to choose a class.

**Real-world example:** Predict whether an email is Spam or Not Spam.

**Applications**

-   Spam detection.
-   Customer churn prediction.
-   Basic medical risk classification.
-   Credit-risk classification.

**Advantages**

-   Simple and relatively fast.
-   Gives probability estimates.
-   Often easy to interpret.

**Limitations**

-   A basic version creates a linear decision boundary in the feature
    space.
-   It may not fit complex patterns unless features are transformed or
    interactions are added.
-   It can be affected by strongly correlated features.

**Important terms**

-   **Sigmoid:** A function that maps a score to a value between 0 and
    1.
-   **Probability:** A value representing how likely an event is.
-   **Threshold:** The cut-off used to choose a class.
-   **Decision boundary:** The dividing line or surface between
    predicted classes.

**Beginner example:** If an email receives a spam probability of 0.90
and the threshold is 0.50, the model predicts Spam.

------------------------------------------------------------------------

### 2. Decision Tree

![Decision Tree: decision branches and class
predictions](Machine_Learning_Day_2_Classification_Algorithms_images/02_decision_tree.png)

*Figure 2. A Decision Tree asks questions about features. Each branch
follows an answer, and a leaf gives a prediction.*

**Definition:** A Decision Tree is a supervised algorithm that predicts
a class by following a sequence of feature-based questions.

**Simple explanation:** It works like a flowchart. It asks a question,
follows a branch and continues until it reaches an answer.

**How it works**

1.  The algorithm examines the training examples.
2.  It chooses a feature that separates the classes well.
3.  It splits the data into branches.
4.  It repeats the process on the smaller groups.
5.  A leaf node gives the predicted class.

**Real-world example:** Predict whether a patient may have a disease
using symptoms and test results.

**Applications**

-   Medical decision support.
-   Loan approval support.
-   Customer classification.
-   Quality inspection.

**Advantages**

-   Easy to explain and visualize.
-   Can work with numerical and categorical features.
-   Usually needs little feature scaling.

**Limitations**

-   A deep tree can overfit the training data.
-   Small data changes can produce a different tree.
-   A single tree may be less accurate than an ensemble.

**Important terms**

-   **Root node:** The first decision point.
-   **Decision node:** A point where a feature question is asked.
-   **Branch:** The path followed after an answer.
-   **Leaf node:** The final prediction.
-   **Splitting:** Dividing examples into smaller groups.

**Beginner example:** If a fruit is round and red, a simple tree may
classify it as an apple. Real models use carefully selected features and
training data rather than only one rule.

------------------------------------------------------------------------

### 3. Random Forest

![Random Forest: multiple decision trees
vote](Machine_Learning_Day_2_Classification_Algorithms_images/03_random_forest.png)

*Figure 3. A Random Forest combines predictions from many decision
trees. For classification, the trees commonly vote and the majority
class is selected.*

**Definition:** Random Forest is an ensemble algorithm that combines
many decision trees to make a classification prediction.

**Simple explanation:** Instead of trusting one tree, it asks many
trees. The final answer is usually the class with the most votes.

**How it works**

1.  It creates many training samples by sampling the original training
    data with replacement.
2.  It trains a decision tree on each sample.
3.  Each tree considers a random subset of features when choosing
    splits.
4.  Each tree predicts a class for a new example.
5.  The forest combines the votes, usually by majority vote.

**Real-world example:** Classify a bank transaction as normal or
possibly fraudulent.

**Applications**

-   Fraud detection.
-   Disease classification.
-   Customer behaviour analysis.
-   Remote-sensing image classification.

**Advantages**

-   Often performs well on varied tabular data.
-   Reduces the instability of a single decision tree.
-   Can model non-linear relationships.
-   Provides feature-importance estimates, although these must be
    interpreted carefully.

**Limitations**

-   Uses more memory and computation than one small tree.
-   Harder to explain as a whole.
-   Large forests can take longer to predict.

**Important terms**

-   **Ensemble:** A group of models working together.
-   **Bootstrap sample:** A sample drawn with replacement.
-   **Feature randomness:** Considering a random subset of features at a
    split.
-   **Majority voting:** Choosing the class receiving the most votes.

**Beginner example:** Three trees predict Spam, Not Spam and Spam. The
majority vote is Spam.

------------------------------------------------------------------------

### 4. Support Vector Machine (SVM)

![SVM: separating hyperplane, margin and support
vectors](Machine_Learning_Day_2_Classification_Algorithms_images/04_svm.png)

*Figure 4. SVM looks for a separating boundary with a large margin.
Support vectors are the training points closest to the boundary. The
drawing is illustrative.*

**Definition:** A Support Vector Machine is a supervised algorithm that
finds a decision boundary separating classes, aiming to create a large
margin between them.

**Simple explanation:** Imagine drawing a line between two groups of
points. SVM tries to choose a line that leaves the widest safe gap
between the groups.

**How it works**

1.  Represent each example using its features.
2.  Find a boundary that separates the classes as well as possible.
3.  Identify the closest training points to the boundary.
4.  Use these points, called support vectors, to define the margin.
5.  Use the learned boundary to classify new examples.

**Real-world example:** Classify extracted medical-image features as
tumour or non-tumour.

**Applications**

-   Text classification.
-   Image classification.
-   Bioinformatics.
-   Medical data analysis.

**Advantages**

-   Can work well in high-dimensional feature spaces.
-   Can model non-linear boundaries using kernels.
-   Effective for some small and medium-sized datasets.

**Limitations**

-   Can be slow on very large datasets.
-   Feature scaling is usually important.
-   Choosing the kernel and its settings can be difficult.
-   Probability estimates may require extra calibration.

**Important terms**

-   **Hyperplane:** The decision boundary.
-   **Margin:** The gap between the boundary and the closest points.
-   **Support vectors:** Points closest to the boundary.
-   **Kernel:** A method that helps SVM model non-linear boundaries.

**Beginner example:** If two groups of flower measurements can be
separated by a line, SVM tries to find a boundary with a wide margin.

------------------------------------------------------------------------

### 5. K-Nearest Neighbors (KNN)

![KNN: nearest neighbours vote for a
class](Machine_Learning_Day_2_Classification_Algorithms_images/05_knn.png)

*Figure 5. KNN finds the closest labelled examples to a new point. The
nearest neighbours vote to determine its predicted class.*

**Definition:** K-Nearest Neighbors is a supervised algorithm that
predicts a class using the labels of the closest training examples.

**Simple explanation:** To classify a new item, KNN looks at the most
similar nearby examples and asks which class appears most often.

**How it works**

1.  Store the labelled training examples.
2.  Choose a value for K, the number of neighbours.
3.  Calculate the distance from the new example to the training
    examples.
4.  Select the K closest examples.
5.  Use majority voting to predict the class.

**Real-world example:** Identify a flower species using measurements
similar to known flowers.

**Applications**

-   Pattern recognition.
-   Recommendation prototypes.
-   Medical classification.
-   Simple image or text feature classification.

**Advantages**

-   Easy to understand.
-   Simple to implement.
-   No complex model-fitting stage is needed.
-   Can form non-linear decision boundaries.

**Limitations**

-   Prediction can be slow for large training sets.
-   Results depend on K and the distance measure.
-   Feature scaling is important when features use different units.
-   Irrelevant features can reduce performance.

**Important terms**

-   **K:** Number of neighbours considered.
-   **Distance:** A measure of how close two examples are.
-   **Majority vote:** The most common class among the neighbours.
-   **Lazy learning:** A method that stores examples and does much of
    its work at prediction time.

**Beginner example:** If 5 nearby flowers include 4 roses and 1 tulip,
KNN predicts Rose.

------------------------------------------------------------------------

### 6. Naive Bayes

![Naive Bayes: probability-based
classification](Machine_Learning_Day_2_Classification_Algorithms_images/06_naive_bayes.png)

*Figure 6. Naive Bayes combines prior class probabilities with the
probabilities of observing the input features.*

**Definition:** Naive Bayes is a family of supervised classification
algorithms based on Bayes' theorem and a simplifying
conditional-independence assumption about features.

**Simple explanation:** It calculates how likely the features are under
each possible class, then chooses the class with the highest resulting
probability.

**How it works**

1.  Learn how common each class is in the training data.
2.  Learn how likely each feature is for each class.
3.  For a new example, combine the class probability with the feature
    probabilities.
4.  Compare the class scores.
5.  Predict the class with the highest score.

**Real-world example:** Classify an email as Spam or Not Spam using
words such as "prize", "offer" and "winner".

**Applications**

-   Spam filtering.
-   News and document classification.
-   Sentiment analysis.
-   Some medical classification tasks.

**Advantages**

-   Fast to train and predict.
-   Often effective for text classification.
-   Can work with relatively small training datasets.
-   Supports multi-class classification.

**Limitations**

-   The independence assumption is often unrealistic.
-   Performance can suffer when features strongly depend on each other.
-   Probability estimates may be poorly calibrated.

**Important terms**

-   **Bayes' theorem:** A rule for updating probabilities using
    evidence.
-   **Prior probability:** How common a class is before considering the
    new features.
-   **Likelihood:** How likely the observed features are under a class.
-   **Posterior probability:** The updated probability of a class after
    considering evidence.

**Beginner example:** If an email contains several words commonly found
in spam, Naive Bayes may calculate a higher Spam probability.

------------------------------------------------------------------------

### 7. Gradient Boosting

![Gradient Boosting: sequential trees improve earlier
predictions](Machine_Learning_Day_2_Classification_Algorithms_images/07_gradient_boosting.png)

*Figure 7. Gradient Boosting adds small models in sequence. Each new
tree is trained to improve the current model by fitting errors or loss
gradients.*

**Definition:** Gradient Boosting is an ensemble method that builds
models one after another, with each new model improving the predictions
of the existing group.

**Simple explanation:** The first model makes predictions. The next
model focuses on what the current model is getting wrong. More models
are added to improve the result.

**How it works**

1.  Start with an initial prediction.
2.  Measure the model's errors using a loss function.
3.  Train a small decision tree to fit the negative gradients of the
    loss.
4.  Add the new tree's contribution to the existing model.
5.  Repeat for a chosen number of rounds.
6.  Use the combined model to predict a class.

**Real-world example:** Predict whether a customer may leave a service.

**Applications**

-   Fraud detection.
-   Customer churn prediction.
-   Risk classification.
-   Ranking and structured prediction.

**Advantages**

-   Often gives strong results on structured or tabular data.
-   Can learn complex relationships.
-   Supports different loss functions.
-   Many practical implementations include regularization controls.

**Limitations**

-   Training can take longer because trees are built sequentially.
-   Poor settings can cause overfitting.
-   Requires tuning of learning rate, tree depth and number of trees.
-   Can be sensitive to noisy data.

**Important terms**

-   **Boosting:** Combining models sequentially.
-   **Weak learner:** A simple model, often a small decision tree.
-   **Loss function:** A measure of prediction error.
-   **Gradient:** A direction used to reduce the loss.
-   **Learning rate:** Controls how much each new tree changes the
    model.

**Beginner example:** A first model makes several wrong predictions.
Later trees focus on reducing those errors, and the combined model
becomes better.

------------------------------------------------------------------------

### 8. Neural Networks

![Neural Network: input, hidden and output
layers](Machine_Learning_Day_2_Classification_Algorithms_images/08_neural_network.png)

*Figure 8. A basic neural network passes information from input features
through hidden layers to an output layer that produces class scores.*

**Definition:** A Neural Network is a machine learning model made of
connected units called artificial neurons. It learns patterns by
adjusting the strengths of connections.

**Simple explanation:** It is inspired loosely by the way brain cells
connect. It receives information, processes it through layers and
produces an answer.

**How it works**

1.  The input layer receives features.
2.  Hidden layers process the information.
3.  Each connection has a weight.
4.  Activation functions help the network learn complex patterns.
5.  The output layer produces class scores or probabilities.
6.  During training, backpropagation and an optimizer adjust the weights
    to reduce the loss.

**Real-world example:** Classify a medical image as tumour or
non-tumour.

**Applications**

-   Image classification.
-   Speech recognition.
-   Text classification.
-   Medical image analysis.
-   Handwriting recognition.

**Advantages**

-   Can learn complex patterns.
-   Works well with images, sound and text when designed appropriately.
-   Can learn useful features from raw or lightly processed data.

**Limitations**

-   Often needs substantial data and computing power.
-   Training can take time.
-   Harder to interpret than simple models.
-   Can overfit without suitable regularization and validation.

**Important terms**

-   **Neuron:** A small processing unit.
-   **Weight:** A learned connection strength.
-   **Bias:** A learned value added to a neuron's weighted input.
-   **Activation function:** A function that transforms a neuron's
    output.
-   **Epoch:** One full pass through the training data.
-   **Backpropagation:** The method used to calculate how weights should
    change.

**Beginner example:** A network receives pixel values from an image and
learns to predict whether the image contains a cat or a dog.

------------------------------------------------------------------------

## Q3. What is the classification workflow?

![Classification
workflow](Machine_Learning_Day_2_Classification_Algorithms_images/09_classification_workflow.png)

*Figure 9. A practical classification workflow. Split the data before
fitting preprocessing steps so information from the test set does not
leak into training.*

1.  **Data Collection:** Gather examples and their correct labels.
2.  **Training and Testing Split:** Separate examples for model training
    and final evaluation.
3.  **Data Preprocessing:** Clean data, handle missing values and encode
    features. Fit preprocessing only on the training data, then apply it
    to the test data.
4.  **Model Training:** Train the classifier using the training data.
5.  **Prediction:** Predict classes for unseen test examples.
6.  **Model Evaluation:** Compare predictions with true labels using
    suitable metrics.

**Important:** If a validation set is needed for model selection, keep
it separate from the final test set. Do not repeatedly tune the model
using the test set.

------------------------------------------------------------------------

## Q4. What are classification evaluation metrics?

Evaluation metrics help us understand how well a classifier works.

### Confusion Matrix

![Confusion
Matrix](Machine_Learning_Day_2_Classification_Algorithms_images/10_confusion_matrix.png)

*Figure 10. Example confusion matrix. Rows represent actual classes and
columns represent predicted classes.*

The example contains:

-   **True Positive (TP) = 42:** The actual class is positive and the
    model predicts positive.
-   **False Negative (FN) = 8:** The actual class is positive but the
    model predicts negative.
-   **False Positive (FP) = 5:** The actual class is negative but the
    model predicts positive.
-   **True Negative (TN) = 45:** The actual class is negative and the
    model predicts negative.

### 1. Accuracy

**Meaning:** The percentage of all predictions that are correct.

Formula:

`Accuracy = (TP + TN) / (TP + TN + FP + FN)`

Example:

`Accuracy = (42 + 45) / (42 + 45 + 5 + 8) = 87 / 100 = 87%`

### 2. Precision

**Meaning:** Out of all examples predicted as positive, how many were
actually positive?

Formula:

`Precision = TP / (TP + FP)`

Example:

`Precision = 42 / (42 + 5) = 42 / 47 ≈ 89.36%`

### 3. Recall

**Meaning:** Out of all actual positive examples, how many did the model
correctly identify?

Formula:

`Recall = TP / (TP + FN)`

Example:

`Recall = 42 / (42 + 8) = 42 / 50 = 84%`

### 4. F1-score

**Meaning:** A single score that balances precision and recall using
their harmonic mean.

Formula:

`F1-score = 2 × (Precision × Recall) / (Precision + Recall)`

Example:

Using precision ≈ 0.8936 and recall = 0.84:

`F1-score ≈ 0.866`

### Important note

Accuracy alone can be misleading when classes are imbalanced. For
example, if 95 out of 100 examples are negative, a model that always
predicts negative gets 95% accuracy but detects no positive examples.

Choose metrics based on the problem. In medical screening, missing a
real positive case may be especially serious, so recall can be
important.

------------------------------------------------------------------------

## Q5. Compare the eight classification algorithms

  -----------------------------------------------------------------------------------------
  Algorithm      Main working    Strength           Limitation             Example
                 principle                                                 application
  -------------- --------------- ------------------ ---------------------- ----------------
  Logistic       Estimates class Simple and         Basic form has a       Spam detection
  Regression     probabilities   interpretable      linear boundary        

  Decision Tree  Uses            Easy to explain    Can overfit            Disease
                 feature-based                                             prediction
                 decision rules                                            

  Random Forest  Combines many   Often robust on    Less interpretable and Fraud detection
                 decision trees  tabular data       more                   
                                                    resource-intensive     

  SVM            Finds a         Effective in       Can be slow on large   Text
                 boundary with a high-dimensional   datasets               classification
                 large margin    spaces                                    

  KNN            Uses nearby     Simple and         Prediction can be slow Flower
                 labelled        flexible                                  classification
                 examples                                                  

  Naive Bayes    Applies Bayes'  Fast, useful for   Feature-independence   Spam filtering
                 theorem         text               assumption             

  Gradient       Adds trees      Strong on many     Needs tuning and       Customer churn
  Boosting       sequentially to tabular tasks      sequential training    
                 reduce loss                                               

  Neural Network Learns through  Models complex     Can need large data    Image
                 connected       patterns           and computing          classification
                 layers                                                    
  -----------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Q6. Important Ph.D. interview questions and answers

### 1. What is a classification algorithm?

A classification algorithm is a supervised learning method that learns
from labelled data and predicts a category for new data.

### 2. What is the difference between classification and regression?

Classification predicts categories, while regression predicts continuous
numerical values.

### 3. Why is Logistic Regression used for classification?

It estimates the probability of class membership. A threshold can
convert the probability into a predicted class.

### 4. How does a Decision Tree work?

It asks questions about input features, divides the data into branches
and predicts a class at a leaf.

### 5. What is the difference between a Decision Tree and Random Forest?

A Decision Tree uses one tree. Random Forest combines predictions from
many trees.

### 6. What is the main idea of SVM?

SVM finds a decision boundary that separates classes while aiming for a
large margin.

### 7. How does KNN classify a new example?

It finds the K closest labelled examples and predicts the class that
receives the most votes.

### 8. Why is it called Naive Bayes?

It uses Bayes' theorem with a simplifying assumption that features are
conditionally independent given the class.

### 9. What is the main idea of Gradient Boosting?

It builds models sequentially, with each new model improving the current
model by fitting the loss gradients.

### 10. What is backpropagation?

Backpropagation calculates how the network's loss changes with its
weights so an optimizer can update them.

### 11. What is overfitting?

Overfitting happens when a model learns the training data too closely
and performs poorly on new data.

### 12. Why do we split data into training and testing sets?

Training data teaches the model. Test data provides an estimate of how
well it works on unseen examples.

### 13. What is the difference between precision and recall?

Precision measures how many predicted positives are correct. Recall
measures how many actual positives are found.

### 14. Can a model have high accuracy but poor performance?

Yes. With imbalanced data, a model may predict the majority class most
of the time and still have high accuracy.

### 15. How would you select a classification algorithm for a research problem?

I would consider the dataset size, feature types, class balance,
interpretability, computational resources and evaluation metrics. I
would compare suitable algorithms using the same data splits and a fair
experimental setup.

------------------------------------------------------------------------

## Q7. Quick revision notes

### Important definitions

-   **Classification:** Predicting categories.
-   **Logistic Regression:** Probability-based classification.
-   **Decision Tree:** Classification using questions and branches.
-   **Random Forest:** Many decision trees combined.
-   **SVM:** Classification using a separating boundary.
-   **KNN:** Classification using nearby examples.
-   **Naive Bayes:** Probability-based classification using Bayes'
    theorem.
-   **Gradient Boosting:** Sequentially improving a group of models.
-   **Neural Network:** A model made of connected artificial neurons.
-   **Confusion Matrix:** A table comparing actual and predicted
    classes.

### Common differences

**Decision Tree vs Random Forest**

-   Decision Tree: One tree.
-   Random Forest: Many trees voting together.

**KNN vs SVM**

-   KNN: Uses nearby training examples.
-   SVM: Uses a learned decision boundary.

**Bagging vs Boosting**

-   Bagging: Models are commonly trained independently on bootstrap
    samples and combined.
-   Boosting: Models are trained sequentially to improve the current
    result.

**Precision vs Recall**

-   Precision: How reliable positive predictions are.
-   Recall: How many actual positive cases are found.

------------------------------------------------------------------------

## Q8. Multiple-choice questions

Choose one correct answer for each question.

### Q1. Which algorithm uses Bayes' theorem?

A. KNN\
B. Naive Bayes\
C. SVM\
D. Random Forest

### Q2. Which algorithm combines multiple decision trees?

A. Logistic Regression\
B. KNN\
C. Random Forest\
D. Naive Bayes

### Q3. Which algorithm uses the nearest neighbours?

A. KNN\
B. SVM\
C. Decision Tree\
D. Gradient Boosting

### Q4. Which algorithm finds a separating hyperplane?

A. Naive Bayes\
B. SVM\
C. KNN\
D. Random Forest

### Q5. Which metric combines precision and recall?

A. Accuracy\
B. F1-score\
C. Specificity\
D. Loss

### Q6. Which algorithm builds models sequentially to improve predictions?

A. KNN\
B. Gradient Boosting\
C. Naive Bayes\
D. Logistic Regression

### Q7. Which algorithm is represented by questions and branches?

A. Decision Tree\
B. SVM\
C. KNN\
D. Logistic Regression

### Q8. What does a sigmoid function produce in binary Logistic Regression?

A. A value between 0 and 1\
B. Only negative values\
C. A class name directly\
D. A tree structure

### Q9. What is a false positive?

A. Actual positive, predicted positive\
B. Actual negative, predicted positive\
C. Actual positive, predicted negative\
D. Actual negative, predicted negative

### Q10. What is the main purpose of a test dataset?

A. To memorize training examples\
B. To tune every model repeatedly\
C. To evaluate performance on unseen examples\
D. To create labels automatically

------------------------------------------------------------------------

## Q9. Short-answer questions

1.  Explain Logistic Regression with an example.
2.  What is the difference between Decision Tree and Random Forest?
3.  Explain the role of support vectors in SVM.
4.  Explain precision and recall.
5.  Why can KNN be slow during prediction?

## Q10. Real-world application questions

### Scenario 1: Medical classification

You have labelled medical images containing tumour and non-tumour cases.

-   Which classification algorithms could you try?
-   Which evaluation metrics would you report?
-   Why might recall be important?

### Scenario 2: Email spam detection

You have thousands of labelled emails.

-   How would you prepare the data?
-   Which algorithms would you compare?
-   How would you evaluate false spam predictions?

### Scenario 3: Bank fraud detection

Only a small percentage of transactions are fraudulent.

-   Why can accuracy be misleading?
-   Which metrics would you use?
-   How would you handle class imbalance?

------------------------------------------------------------------------

## Q11. Answer key and explanations

### Multiple-choice answers

  -----------------------------------------------------------------------
  Question                Answer                  Explanation
  ----------------------- ----------------------- -----------------------
  Q1                      B. Naive Bayes          Uses Bayes' theorem.

  Q2                      C. Random Forest        Combines multiple
                                                  decision trees.

  Q3                      A. KNN                  Uses the closest
                                                  labelled examples.

  Q4                      B. SVM                  Learns a separating
                                                  hyperplane.

  Q5                      B. F1-score             Combines precision and
                                                  recall.

  Q6                      B. Gradient Boosting    Builds models
                                                  sequentially.

  Q7                      A. Decision Tree        Uses questions and
                                                  branches.

  Q8                      A. A value between 0    Sigmoid maps scores to
                          and 1                   probabilities.

  Q9                      B. Actual negative,     A negative case is
                          predicted positive      incorrectly predicted
                                                  as positive.

  Q10                     C. Evaluate performance The test set estimates
                          on unseen examples      generalization.
  -----------------------------------------------------------------------

### Short-answer guidance

1.  Logistic Regression estimates the probability of class membership
    and uses a threshold to predict a class.
2.  A Decision Tree uses one tree; Random Forest combines many trees.
3.  Support vectors are the training points closest to the SVM decision
    boundary. They help define the margin.
4.  Precision measures the correctness of positive predictions. Recall
    measures the fraction of actual positives identified.
5.  KNN may be slow because it calculates distances to many stored
    training examples when making a prediction.

### Real-world application guidance

**Scenario 1: Medical classification**

-   Compare suitable models such as Logistic Regression, Random Forest,
    SVM and Neural Networks.
-   Report recall, precision, F1-score and confusion matrix, along with
    accuracy where useful.
-   Recall can be important because missed tumour cases may be serious.

**Scenario 2: Email spam detection**

-   Clean text, convert it into numerical features and split data
    carefully.
-   Compare Naive Bayes, Logistic Regression and other suitable
    classifiers.
-   Examine false positives because genuine emails incorrectly marked as
    spam can be missed by users.

**Scenario 3: Bank fraud detection**

-   Accuracy may look high because most transactions are genuine.
-   Use precision, recall, F1-score, confusion matrix and possibly
    precision-recall AUC.
-   Consider class weighting, careful resampling or threshold
    adjustment. Apply resampling only within the training process, not
    to the test set.

------------------------------------------------------------------------

## Final Day 2 revision checklist

-   [ ] Explain classification in your own words.
-   [ ] Understand all eight classification algorithms.
-   [ ] Explain the working principle of each algorithm.
-   [ ] Understand the difference between Decision Tree and Random
    Forest.
-   [ ] Understand SVM margin and support vectors.
-   [ ] Understand precision, recall and F1-score.
-   [ ] Read and interpret a confusion matrix.
-   [ ] Practise the 15 interview questions.
-   [ ] Complete the 10 MCQs.
-   [ ] Practise the three real-world scenarios.

**Day 2 learning goal:** Understand how classification algorithms work,
when they are useful and how to evaluate their predictions.
