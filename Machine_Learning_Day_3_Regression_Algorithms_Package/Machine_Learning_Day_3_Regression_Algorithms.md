# Machine Learning Interview – Day 3: Regression Algorithms

**Level:** Beginner-friendly | **Goal:** SASTRA Ph.D. Computer Science interview preparation

## Q1. What is Regression?

Regression is a type of **supervised learning**. It learns from labelled data and predicts a numerical value.

Examples:
- Predicting house prices.
- Predicting temperature.
- Predicting monthly sales.
- Predicting examination marks.

**Remember:** Classification predicts a category; regression predicts a number.

## Q2. How Does Regression Work?

1. Collect labelled data.
2. Identify input features and the target value.
3. Clean and prepare the data.
4. Split data into training and testing sets.
5. Train a regression model.
6. Predict values for test data.
7. Evaluate the predictions.

| Term | Meaning |
|---|---|
| Feature | Input variable |
| Target | Value to predict |
| Training data | Data used to train the model |
| Testing data | Data used to evaluate the model |
| Prediction | Estimated value |
| Residual | Actual value minus predicted value |

## Q3. Main Regression Algorithms

### 1. Simple Linear Regression

**Definition:** Predicts a numerical target using one input feature. It models the relationship using a straight line.

**Example:** Predicting an electricity bill using the number of units consumed.

**Equation:**

\\[
y = mx + c
\\]

- \(y\): predicted value
- \(x\): input feature
- \(m\): slope
- \(c\): intercept

**How it works:** The model finds a line that best represents the relationship between the input and target, then uses it to predict new values.

**Advantages:** Easy to understand, fast to train, useful for approximately linear relationships.

**Limitations:** Not suitable for every non-linear relationship; sensitive to outliers.

**Interview point:** Simple Linear Regression uses one input feature.

### 2. Multiple Linear Regression

**Definition:** Predicts a numerical target using two or more input features.

**Example:** Predicting a house price using house size, number of bedrooms, building age, and location.

**Equation:**

\\[
y = b_0 + b_1x_1 + b_2x_2 + \\cdots + b_nx_n
\\]

**How it works:** It learns a coefficient for each feature and combines the features to predict the target.

**Advantages:** Uses several features; relatively easy to interpret.

**Limitations:** Multicollinearity can affect coefficient estimates; outliers can influence the model; basic linear form may not capture complex non-linear patterns.

**Interview point:** Simple Linear Regression uses one feature; Multiple Linear Regression uses two or more.

### 3. Polynomial Regression

**Definition:** Models a curved relationship by adding powers of input features.

**Example:** Predicting plant growth over time when growth changes at a non-constant rate.

**Example equation:**

\\[
y = b_0 + b_1x + b_2x^2
\\]

**How it works:** It creates terms such as \(x^2\) or \(x^3\), then learns their coefficients.

**Advantages:** Can model curved relationships.

**Limitations:** A high polynomial degree may overfit; predictions outside the training range may be unreliable.

**Interview point:** Polynomial Regression can model non-linear relationships while remaining linear in its coefficients.

### 4. Decision Tree Regression

**Definition:** Predicts a numerical value by splitting data using feature-based questions.

**Example:** Predicting house prices by asking whether the house is larger than 1,000 sq. ft. or older than 10 years.

**How it works:**
1. Finds possible feature-based splits.
2. Chooses splits that reduce prediction error.
3. Repeats to form branches.
4. A leaf produces a numerical prediction, often the average target value of training examples in that leaf.

**Advantages:** Easy to visualize; can model non-linear patterns.

**Limitations:** Deep trees can overfit; small data changes can produce a different tree.

**Interview point:** A regression tree predicts a number, not a class.

### 5. Random Forest Regression

**Definition:** Combines predictions from many decision trees, usually by averaging them.

**Example:** Predicting house prices using a collection of decision trees.

**How it works:**
1. Creates bootstrap samples from training data.
2. Trains a tree on each sample, using random feature subsets.
3. Gets a prediction from each tree.
4. Averages the predictions.

**Advantages:** Often more stable than a single tree; models complex patterns.

**Limitations:** Uses more memory and computation; harder to interpret than one tree.

**Interview point:** Random Forest is an ensemble method. Its regression predictions are usually averaged.

### 6. Support Vector Regression (SVR)

**Definition:** The regression version of Support Vector Machines. It fits a function while allowing errors within a specified tolerance.

**Example:** Predicting electricity demand using weather and historical usage.

**Important term:** Epsilon (\(\\epsilon\)) defines a margin around the prediction function. In standard epsilon-insensitive loss, errors inside this margin are not penalized.

**Advantages:** Kernel functions can model non-linear relationships; can work well on some small and medium datasets.

**Limitations:** Feature scaling is important; parameter selection can be difficult; training may be slow on large datasets.

**Interview point:** SVM is commonly used for classification; SVR is used for regression.

### 7. Gradient Boosting Regression

**Definition:** Builds models sequentially. Each new model tries to reduce the errors of the combined earlier models.

**Example:** Predicting customer spending from customer and purchase information.

**How it works:**
1. Starts with an initial prediction.
2. Calculates errors or loss-related gradients.
3. Trains a small model, often a decision tree, to improve predictions.
4. Adds its contribution.
5. Repeats for several stages.

**Advantages:** Can model complex relationships and often performs well on structured data.

**Limitations:** Needs careful tuning; sequential training can take time; may overfit.

**Interview point:** Boosting builds models sequentially. Random Forest generally builds trees independently and combines their predictions.

### 8. K-Nearest Neighbors Regression (KNN Regression)

**Definition:** Predicts a value using the target values of the nearest training examples.

**Example:** Predicting a house price by finding similar houses.

**How it works:**
1. Select \(K\), the number of neighbors.
2. Calculate distances to training examples.
3. Select the \(K\) nearest examples.
4. Average their target values. A distance-weighted average may also be used.

**Advantages:** Easy to understand; can model non-linear patterns.

**Limitations:** Prediction can be slow on large datasets; sensitive to feature scaling and the choice of \(K\).

**Interview point:** KNN Regression predicts a number; KNN Classification predicts a class.

## Q4. Classification vs Regression

| Feature | Classification | Regression |
|---|---|---|
| Output | Category or class | Numerical value |
| Example | Spam or not spam | House price |
| Algorithms | Logistic Regression, SVM Classifier, Decision Tree Classifier | Linear Regression, SVR, Decision Tree Regressor |
| Metrics | Accuracy, Precision, Recall, F1-score | MAE, MSE, RMSE, \(R^2\) |

**Important:** Logistic Regression is used for classification, despite its name.

## Q5. Regression Evaluation Metrics

Let \(y_i\) be the actual value, \(\hat y_i\) the predicted value, and \(n\) the number of observations.

### 1. Mean Absolute Error (MAE)

\\[
MAE = \\frac{1}{n}\\sum_{i=1}^{n}|y_i-\\hat{y}_i|
\\]

The average absolute difference between actual and predicted values. Lower is better.

### 2. Mean Squared Error (MSE)

\\[
MSE = \\frac{1}{n}\\sum_{i=1}^{n}(y_i-\\hat{y}_i)^2
\\]

The average squared prediction error. Large errors receive more weight. Lower is better.

### 3. Root Mean Squared Error (RMSE)

\\[
RMSE = \\sqrt{\\frac{1}{n}\\sum_{i=1}^{n}(y_i-\\hat{y}_i)^2}
\\]

The square root of MSE. It is expressed in the same unit as the target. Lower is better.

### 4. R-squared (\(R^2\))

\\[
R^2 = 1-\\frac{\\sum_{i=1}^{n}(y_i-\\hat{y}_i)^2}{\\sum_{i=1}^{n}(y_i-\\bar{y})^2}
\\]

It compares the model with a baseline that predicts the mean target value.

- \(R^2=1\): perfect predictions.
- \(R^2=0\): no improvement over predicting the mean.
- \(R^2<0\): worse than predicting the mean on that evaluation set.

A high \(R^2\) does not automatically mean a model is suitable. Also check test-set errors and the problem context.

## Q6. Small MAE Example

Actual house prices (in lakh rupees): `[20, 30, 40]`

Predicted prices: `[22, 28, 39]`

Absolute errors are 2, 2, and 1.

\\[
MAE = \\frac{2+2+1}{3} = 1.67
\\]

The average absolute prediction error is approximately ₹1.67 lakh.

## Q7. Overfitting and Underfitting

**Overfitting:** The model learns training data too closely, including noise, and performs poorly on new data.

Ways to reduce it:
- Use cross-validation.
- Limit tree depth.
- Use regularization where suitable.
- Collect more representative data.
- Evaluate on unseen test data.

**Underfitting:** The model is too simple to learn important patterns.

Ways to reduce it:
- Choose a more suitable model.
- Add useful features.
- Allow a more flexible model.
- Reduce excessive regularization.

## Q8. Regression Algorithms Comparison

| Algorithm | Main idea | Example |
|---|---|---|
| Simple Linear Regression | Straight line, one feature | Bill prediction |
| Multiple Linear Regression | Linear model, multiple features | House price |
| Polynomial Regression | Curved relationship | Growth prediction |
| Decision Tree Regression | Feature-based splits | Price prediction |
| Random Forest Regression | Combines many trees | Sales prediction |
| SVR | Function with error margin | Demand prediction |
| Gradient Boosting Regression | Sequential error improvement | Spending prediction |
| KNN Regression | Uses nearby examples | Similar-house price |

## Q9. Common Interview Questions and Answers

1. **What is regression?** A supervised learning task that predicts numerical values from input features.
2. **Give two examples.** House price prediction and temperature prediction.
3. **Simple vs Multiple Linear Regression?** Simple uses one feature; Multiple uses two or more.
4. **What is a residual?** Actual value minus predicted value.
5. **What is Polynomial Regression?** A model that uses polynomial terms to represent curved relationships.
6. **What is Decision Tree Regression?** A model that predicts numbers using feature-based splits.
7. **What is Random Forest Regression?** An ensemble of decision trees whose predictions are usually averaged.
8. **What is SVR?** A regression method that uses an epsilon-insensitive margin.
9. **What is Gradient Boosting?** A sequential ensemble method in which new models improve earlier predictions.
10. **What is KNN Regression?** A method that predicts using the target values of nearby training examples.
11. **What is MAE?** The average absolute prediction error.
12. **What is MSE?** The average squared prediction error.
13. **What is RMSE?** The square root of MSE.
14. **What is \(R^2\)?** A measure comparing model performance with a mean-prediction baseline.
15. **Can ordinary regression solve classification?** Ordinary regression predicts numbers. Classification predicts classes; they are different tasks.

## Q10. Multiple-Choice Questions

**1. Regression belongs to which learning type?**

A. Unsupervised  B. Supervised  C. Reinforcement  D. None

**2. What does regression predict?**

A. Categories  B. Numerical values  C. Only images  D. Only text

**3. Which basic algorithm uses one input feature?**

A. Simple Linear Regression  B. Multiple Linear Regression  C. Random Forest  D. K-Means

**4. Which method can model a curve using powers of an input?**

A. Logistic Regression  B. Polynomial Regression  C. K-Means  D. Naive Bayes

**5. Random Forest Regression combines predictions from:**

A. Multiple decision trees  B. Clusters  C. Association rules  D. One line

**6. Which metric averages absolute errors?**

A. Accuracy  B. Precision  C. MAE  D. Recall

**7. Which metric is the square root of MSE?**

A. RMSE  B. MAE  C. F1-score  D. Accuracy

**8. Which algorithm builds models sequentially to improve predictions?**

A. KNN  B. Gradient Boosting  C. PCA  D. K-Means

**9. Which is a regression problem?**

A. Spam detection  B. Customer grouping  C. House price prediction  D. Flower category prediction

**10. What does a negative \(R^2\) on a test set indicate?**

A. Perfect prediction  B. Worse than predicting the test target mean  C. Always zero error  D. Classification

### Answer key

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | B | Regression learns from labelled data. |
| 2 | B | It predicts numerical values. |
| 3 | A | Simple Linear Regression uses one feature. |
| 4 | B | Polynomial Regression adds powers of features. |
| 5 | A | Random Forest combines decision trees. |
| 6 | C | MAE averages absolute errors. |
| 7 | A | RMSE is the square root of MSE. |
| 8 | B | Gradient Boosting builds models sequentially. |
| 9 | C | House price is a numerical target. |
| 10 | B | The model performs worse than the mean baseline. |

## Q11. Short Practice Questions

Try answering without looking at the notes.

1. Explain regression with a real-world example.
2. Differentiate classification and regression.
3. Explain Simple Linear Regression and its equation.
4. Compare Decision Tree Regression and Random Forest Regression.
5. Explain MAE and RMSE.
6. What is overfitting?
7. Why is feature scaling important for KNN Regression and SVR?
8. What does a negative \(R^2\) value indicate on a test set?

## Quick Revision

- Regression is supervised learning.
- Regression predicts numerical values.
- Classification predicts categories.
- Simple Linear Regression uses one feature.
- Multiple Linear Regression uses two or more features.
- Polynomial Regression can model curved relationships.
- Decision Tree Regression uses feature-based splits.
- Random Forest Regression combines many trees.
- SVR uses an epsilon-insensitive margin.
- Gradient Boosting builds models sequentially.
- KNN Regression uses nearby examples.
- MAE, MSE, RMSE, and \(R^2\) are common regression metrics.
- Overfitting means learning training data too closely.
- Underfitting means failing to learn important patterns.

**Day 3 key interview sentence:**

“Regression is a supervised machine learning task used to predict numerical values. Common algorithms include Linear Regression, Polynomial Regression, Decision Tree Regression, Random Forest Regression, Support Vector Regression, Gradient Boosting Regression, and KNN Regression.”
