# Machine Learning – Day 7: Ensemble Learning

**Ph.D. interview preparation | Board-presentation focused | Simple English**

> **Learning goal:** Understand how combining several machine learning models can produce a stronger prediction. This lesson focuses on bagging, boosting, voting and stacking. Random Forest and Gradient Boosting appeared earlier; here we focus on their place within ensemble learning.

## 1. Ensemble Learning

### Definition
Ensemble learning combines predictions from multiple machine learning models. Each individual model is called a **base learner**. The combined result is the **ensemble prediction**.

### Example
Three models predict whether an email is spam:
- Model 1: Spam
- Model 2: Not spam
- Model 3: Spam

A majority-voting ensemble predicts **Spam** because two models vote for it.

### Example explanation
Each model gives an opinion. The ensemble combines these opinions. Combining models is most useful when their errors are not exactly the same.

![Ensemble overview](images/01_ensemble_overview.png)

**Board explanation:** “Instead of depending on one learner, we train several learners and combine their predictions.”

## 2. Why Use Ensemble Learning?

An ensemble may:
- Improve prediction accuracy.
- Reduce variance and sensitivity to the training sample.
- Improve robustness when models make different errors.
- Combine strengths of different model types.

### Important terms
- **Base learner:** One model inside the ensemble.
- **Diversity:** Models make different predictions or errors.
- **Aggregation:** Combining model outputs.
- **Bias:** Error caused by overly simple assumptions.
- **Variance:** How much a model changes when its training data changes.

An ensemble does not guarantee better performance. Highly similar models may make the same mistakes. Always compare models using suitable validation and test data.

## 3. Bagging – Bootstrap Aggregating

### Definition
Bagging trains several models independently using different **bootstrap samples**. It then combines their predictions.

Bootstrap sampling selects examples randomly **with replacement**. An example may appear more than once in a sample. Some examples may not be selected.

### Algorithm
1. Start with the training dataset.
2. Create several bootstrap samples.
3. Train one base learner on each sample.
4. Ask each learner to make a prediction.
5. Combine the predictions.
   - Classification: majority vote.
   - Regression: average or weighted average.

![Bagging workflow](images/02_bagging_bootstrap.png)

### Example explanation
Create three bootstrap samples from one dataset. Train one decision tree on each sample. The trees may learn slightly different patterns. Their predictions are combined.

### Real-time use case
A bank may use a bagging ensemble to classify suspicious transactions. Combining models can reduce sensitivity to one particular training sample.

### Important example: Random Forest
Random Forest is a bagging-based ensemble. It trains many decision trees using bootstrap samples and random feature subsets. The trees vote for classification or are averaged for regression.

## 4. Boosting

### Definition
Boosting combines weak learners in a sequence. Each new learner focuses on patterns that earlier learners handled poorly.

A **weak learner** is a model that performs only slightly better than a simple baseline on the task.

### General algorithm
1. Start with training examples.
2. Train the first weak learner.
3. Measure its errors or residuals.
4. Train the next learner to focus on remaining errors.
5. Repeat for several rounds.
6. Combine learner outputs using a weighted sum or vote.

![Boosting sequence](images/03_boosting_sequence.png)

### Example explanation
Suppose the first model misclassifies some training records. The next model gives more attention to those difficult records. Later models continue improving the combined prediction.

### Common boosting algorithms
- **AdaBoost:** Increases the weights of misclassified examples so later learners focus on them.
- **Gradient Boosting:** Adds learners that fit the current loss gradients.
- **XGBoost:** An optimized gradient-boosting implementation with regularization and engineering improvements.
- **LightGBM:** A gradient-boosting framework designed for efficient training.
- **CatBoost:** A gradient-boosting framework with methods designed to handle categorical features.

### Real-time use case
A financial institution may use gradient-boosted trees to classify loan applications using historical application features. It must evaluate fairness, data leakage and changing risk patterns.

## 5. Voting Ensemble

### Definition
Voting combines predictions from multiple models. It is commonly used for classification.

- **Hard voting:** Each model votes for one class. The majority class is selected.
- **Soft voting:** Class probabilities are combined, often using an average or weighted average. The class with the highest combined probability is selected.

![Voting classifier](images/05_voting_classifier.png)

### Example
- Model A predicts Cat.
- Model B predicts Dog.
- Model C predicts Cat.

The majority vote is **Cat**.

### Real-time use case
A monitoring system may combine different classifiers to identify whether a machine is operating normally or showing a fault pattern.

## 6. Averaging for Regression

### Definition
A regression ensemble can combine numerical predictions using an average or weighted average.

### Numerical example
Three models predict a house price in lakhs:
- Model 1: 10
- Model 2: 12
- Model 3: 11

\[
\hat{y}=\frac{10+12+11}{3}=11
\]

The ensemble prediction is **11 lakhs**.

![Regression averaging](images/06_averaging_regression.png)

### Weighted average
If models have different reliability, assign weights:

\[
\hat{y}=w_1\hat{y}_1+w_2\hat{y}_2+\cdots+w_m\hat{y}_m
\]

The weights normally sum to 1. Choose them using validation data, not the final test set.

## 7. Stacking

### Definition
Stacking combines different base models using another model called a **meta-learner**.

The base models make predictions first. The meta-learner learns how to combine those predictions.

### Algorithm
1. Select different base learners.
2. Train them using the training data.
3. Generate out-of-fold predictions using cross-validation.
4. Use these predictions as features for the meta-learner.
5. Train the meta-learner to predict the target.
6. At prediction time, pass base-model predictions to the trained meta-learner.

![Stacking architecture](images/04_stacking_architecture.png)

### Example explanation
Use Logistic Regression, a Decision Tree and an SVM as base learners. Their predictions become inputs to a Logistic Regression meta-learner. The meta-learner learns how to combine their outputs.

### Important caution
Do not train the meta-learner using predictions made on the same records used to fit the base models. This can cause overfitting. Out-of-fold predictions help reduce this risk.

### Real-time use case
A forecasting team can combine predictions from several different models. A meta-learner can learn which model outputs are most useful for different patterns.

## 8. Random Forest as an Ensemble

Random Forest combines many decision trees. It uses two sources of randomness:
1. Bootstrap samples create different training sets for trees.
2. Random feature subsets create differences between trees.

The predictions are combined using voting or averaging.

![Random Forest ensemble](images/07_random_forest_ensemble.png)

**Board explanation:** “Random Forest is a collection of trees. Each tree predicts, and the forest combines their results.”

## 9. Comparison of Ensemble Methods

![Ensemble methods comparison](images/08_ensemble_comparison.png)

| Method | Training style | Output combination | Main idea |
|---|---|---|---|
| Bagging | Independent, often parallel | Vote or average | Reduce variance |
| Boosting | Sequential | Weighted combination | Improve errors step by step |
| Voting | Models trained independently | Hard or soft vote | Combine class predictions |
| Averaging | Models trained independently | Mean or weighted mean | Combine numerical predictions |
| Stacking | Base models, then meta-model | Meta-learner | Learn the combination |

## 10. When Should We Use an Ensemble?

Use an ensemble when:
- One model is not accurate or stable enough.
- Different models capture different patterns.
- You have enough data and computing resources.
- Validation results show a genuine improvement.

Be careful when:
- The dataset is very small.
- Base learners make nearly identical errors.
- The ensemble is too complex to explain or maintain.
- Training and prediction cost is important.

## 11. Ph.D. Interview Questions and Answers

**1. What is ensemble learning?**  
It combines predictions from multiple models to produce one final prediction.

**2. What is a base learner?**  
It is an individual model that contributes to the ensemble.

**3. What is model diversity?**  
It means that base learners make different predictions or errors.

**4. What is bagging?**  
Bagging trains models independently on bootstrap samples and aggregates their predictions.

**5. What does sampling with replacement mean?**  
An example can be selected more than once in the same bootstrap sample.

**6. What is the main purpose of bagging?**  
It often reduces variance and improves stability.

**7. What is boosting?**  
Boosting trains learners sequentially so later learners focus on earlier errors.

**8. What is a weak learner?**  
It is a learner that performs slightly better than a simple baseline.

**9. What is the difference between bagging and boosting?**  
Bagging trains learners independently. Boosting trains learners sequentially.

**10. What is hard voting?**  
Each classifier votes for a class, and the majority class is selected.

**11. What is soft voting?**  
The class probabilities from models are combined to choose the final class.

**12. What is stacking?**  
Stacking uses a meta-learner to combine predictions from base learners.

**13. Why are out-of-fold predictions used in stacking?**  
They help prevent the meta-learner from learning from overly optimistic training predictions.

**14. Is Random Forest a bagging or boosting method?**  
It is a bagging-based ensemble of decision trees with random feature selection.

**15. Does an ensemble always outperform a single model?**  
No. Improvement depends on model quality, diversity, data and evaluation.

## 12. Practice Questions

1. Define ensemble learning.
2. Explain why model diversity matters.
3. What is bootstrap sampling?
4. Draw the bagging workflow.
5. Explain the difference between bagging and boosting.
6. What is a weak learner?
7. Compare hard voting and soft voting.
8. Calculate the average of predictions 15, 18 and 21.
9. Draw the architecture of stacking.
10. Why are out-of-fold predictions important?
11. Explain why Random Forest is an ensemble.
12. Give one real-world use case for boosting.

## 13. Quick Revision

- Ensemble learning combines multiple models.
- Base learners are individual models.
- Diversity helps models contribute different information.
- Bagging uses bootstrap samples and aggregation.
- Boosting trains learners sequentially.
- Voting combines classification predictions.
- Averaging combines regression predictions.
- Stacking uses a meta-learner.
- Random Forest is a bagging-based tree ensemble.
- An ensemble does not guarantee better performance.

## 14. Board Presentation Plan

Draw this summary:

```text
                  ENSEMBLE LEARNING
                         |
        -------------------------------------
        |                 |                 |
      Bagging           Boosting          Stacking
        |                 |                 |
   Parallel models   Sequential models   Meta-learner
        |                 |                 |
   Vote / Average    Weighted output    Learned combination
```

### One-minute explanation
“Ensemble learning combines multiple machine learning models. The individual models are called base learners. Bagging trains models independently using bootstrap samples and combines their predictions. Boosting trains models sequentially, with later models focusing on earlier errors. Voting combines class predictions. Averaging combines numerical predictions. Stacking uses a meta-learner to learn how to combine base-model outputs. Random Forest is a popular bagging-based ensemble. The goal is to improve prediction quality, but we must test the ensemble on unseen data.”

**Study tip:** Practise drawing the bagging, boosting and stacking diagrams. Be ready to explain how they differ in the way models are trained and combined.
## Day 7 – Ensemble Learning Diagram

![Day 7 Ensemble Learning Infographic](Machine_Learning_Day_7_Ensemble_Learning_images/Day_7_Ensemble_Learning_Infographic.png)