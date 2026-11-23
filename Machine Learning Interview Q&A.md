
# Machine Learning Interview – Day 1

## Q1. What is Machine Learning?

### Answer

Machine Learning is a part of Artificial Intelligence. It helps computers learn from data and make predictions without direct programming.

### Simple Example

An email system learns from previous emails. It identifies whether new emails are spam or genuine.

### Key Points

- ML stands for Machine Learning.
- It learns from data.
- It identifies patterns.
- It makes predictions.

### Interview Tip

Remember that Machine Learning helps computers learn from data without explicit programming.

**Example: Email Spam Detection**

1. We provide 1,000 emails to the ML model.
2. Some emails are spam. Others are genuine.
3. The model learns patterns from these emails.
4. When a new email arrives, the model predicts whether it is spam.

### In Simple Words

We teach computers using data instead of writing instructions for every situation.

---

## Q2. What are the different types of Machine Learning?

Machine Learning is a part of Artificial Intelligence. It helps computers learn from data and make decisions or predictions.

There are three main types of Machine Learning:

1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement Learning

---

## Q3. What is Supervised Learning? Explain its tasks, types and examples.

### Definition

Supervised Learning is a type of Machine Learning in which a computer learns using labelled data.

Labelled data means the data already has correct answers.

### Example: Email Spam Detection

1. We provide 1,000 emails to the computer.
2. Some emails are labelled Spam.
3. Other emails are labelled Not Spam.
4. The computer learns from these examples.
5. It predicts whether a new email is Spam or Not Spam.

### Main Tasks of Supervised Learning

There are two main tasks:

### 1. Classification

Classification predicts a category or group.

**Example:** Identifying whether an email is Spam or Not Spam.

#### Types of Classification

- **Binary Classification**
  - Explanation: Predicts one of two classes.
  - Example: Spam / Not Spam.

- **Multiclass Classification**
  - Explanation: Predicts one class from many classes.
  - Example: Cat / Dog / Bird.

- **Multilabel Classification**
  - Explanation: Predicts multiple labels for one input.
  - Example: An image containing Tumour and Infection.

- **Ordinal Classification**
  - Explanation: Predicts categories in a particular order.
  - Example: Mild / Moderate / Severe.

- **Hierarchical Classification**
  - Explanation: Predicts categories arranged in levels.
  - Example: Animal → Mammal → Dog.

### 2. Regression

Regression predicts a numerical value.

**Example:** Predicting the price of a house.

#### Types of Regression

1. **Simple Linear Regression**
   - Explanation: Uses one input feature.
   - Example: Predicting salary based on experience.

2. **Multiple Linear Regression**
   - Explanation: Uses multiple input features.
   - Example: Predicting house price based on area and number of rooms.

3. **Polynomial Regression**
   - Explanation: Learns curved relationships between variables.
   - Example: Predicting plant growth.

4. **Decision Tree Regression**
   - Explanation: Uses decision rules to predict numerical values.
   - Example: Predicting crop yield.

5. **Random Forest Regression**
   - Explanation: Uses multiple decision trees to predict numerical values.
   - Example: Predicting house prices.

### Other Supervised Learning Tasks

1. **Ranking**
   - Explanation: Arranges items in order based on relevance.
   - Example: Ordering search engine results.

2. **Forecasting**
   - Explanation: Predicts future values using past data.
   - Example: Predicting tomorrow's temperature.

3. **Sequence Labeling**
   - Explanation: Assigns labels to individual words or elements in a sequence.
   - Example: Identifying nouns and verbs in a sentence.

4. **Object Detection**
   - Explanation: Finds objects and identifies their locations.
   - Example: Finding a tumour in an MRI image.

5. **Semantic Segmentation**
   - Explanation: Identifies the category of every pixel in an image.
   - Example: Finding tumour boundaries in a medical image.

6. **Multi-task Learning**
   - Explanation: Trains a model to learn multiple related tasks together.
   - Example: Tumour classification and segmentation.

### Remember

- Classification → Predicts categories.
- Regression → Predicts numbers.
- Ranking → Arranges items.
- Forecasting → Predicts future values.
- Object Detection → Finds objects.
- Segmentation → Identifies regions.

---

## Q4. What is Unsupervised Learning? Explain its tasks, types and examples.

### Definition

Unsupervised Learning is a type of Machine Learning in which a computer learns from unlabelled data.

Unlabelled data means the data does not have predefined correct answers.

### Example: Customer Grouping

1. We provide customer purchasing information.
2. The data does not contain customer groups.
3. The computer finds similarities.
4. It automatically groups similar customers.

### Main Tasks of Unsupervised Learning

### 1. Clustering

Clustering groups similar data together.

**Example:** Grouping customers based on their purchasing habits.

#### Types of Clustering

1. **K-Means**
   - Explanation: Divides data into a selected number of groups.
   - Example: Customer grouping.

2. **Hierarchical Clustering**
   - Explanation: Creates groups in a tree structure.
   - Example: Grouping similar documents.

3. **DBSCAN**
   - Explanation: Groups nearby data points and identifies unusual points.
   - Example: Detecting unusual locations.

4. **Gaussian Mixture Model (GMM)**
   - Explanation: Groups data using probability.
   - Example: Grouping people by behaviour.

### 2. Association Rule Learning

Finds relationships between items.

**Example:** Customers who buy bread may also buy butter.

#### Types

1. **Apriori**
   - Explanation: Finds frequently occurring item combinations.
   - Example: Bread and Butter.

2. **FP-Growth**
   - Explanation: Finds frequent item combinations efficiently.
   - Example: Shopping basket analysis.

### 3. Dimensionality Reduction

Reduces the number of features while keeping important information.

**Example:** Reducing 100 features into 10 important features.

#### Types

1. **PCA (Principal Component Analysis)**
   - Explanation: Reduces features while preserving important variation.
   - Example: Image data reduction.

2. **t-SNE**
   - Explanation: Helps display complex data in 2D or 3D.
   - Example: Visualizing image groups.

3. **UMAP**
   - Explanation: Reduces dimensions while preserving important structures.
   - Example: Visualizing high-dimensional data.

### Remember

- Clustering → Groups similar data.
- Association → Finds relationships.
- Dimensionality Reduction → Reduces features.

---

## Q5. What is Reinforcement Learning? Explain its tasks, types and examples.

### Definition

Reinforcement Learning is a type of Machine Learning in which a computer learns by performing actions and receiving rewards or penalties.

It learns through trial and error.

### Example: Robot Navigation

1. A robot moves inside a room.
2. It tries different paths.
3. It receives a reward when it reaches the destination.
4. It receives a penalty when it hits an obstacle.
5. It learns to select better paths.

### Main Elements of Reinforcement Learning

- **Agent**
  - Meaning: The learner.
  - Example: Robot.

- **Environment**
  - Meaning: Where the agent works.
  - Example: Room.

- **State**
  - Meaning: Current situation.
  - Example: Robot's position.

- **Action**
  - Meaning: What the agent does.
  - Example: Move left or right.

- **Reward**
  - Meaning: Feedback received.
  - Example: +10 points.

- **Policy**
  - Meaning: Strategy for choosing actions.
  - Example: Choosing the safest path.

### Main Tasks of Reinforcement Learning

#### 1. Policy Learning

- Explanation: Learns which action to take in a situation.
- Example: A robot learns which direction to move.

#### 2. Value Function Learning

- Explanation: Learns how good a particular state or action is in terms of future rewards.
- Example: A robot learns which positions help it reach the destination.

#### 3. Reward Maximization

- Explanation: Tries to obtain the highest total reward over time.
- Example: A computer learns to win a game with the highest score.

### Types of Reinforcement Learning

1. **Positive Reinforcement**
   - Explanation: Gives a reward for a good action.
   - Example: Robot reaches destination and gets +10.

2. **Negative Reinforcement**
   - Explanation: Removes an unwanted condition when a desired action occurs.
   - Example: Robot takes a safe route and an alarm stops.

3. **Model-Based Learning**
   - Explanation: Uses a model of the environment to plan actions.
   - Example: Robot plans a route using a map.

4. **Model-Free Learning**
   - Explanation: Learns from experience without an explicit environment model.
   - Example: Game-playing agent learns through repeated play.

### Popular Reinforcement Learning Algorithms

1. **Q-Learning**
   - Explanation: Learns the value of actions.

2. **SARSA**
   - Explanation: Learns using the current policy.

3. **Deep Q-Network (DQN)**
   - Explanation: Uses deep neural networks for Q-learning.

4. **Policy Gradient**
   - Explanation: Learns a policy directly.

### Remember

- Agent → Learner.
- Environment → Surroundings.
- Action → What the agent does.
- Reward → Feedback.
- Policy → Strategy.

---

## Q6. Comparison of Three Types of Machine Learning

| Feature | Supervised Learning | Unsupervised Learning | Reinforcement Learning |
|---|---|---|---|
| Data | Labelled | Unlabelled | Interaction with environment |
| Learning | From correct answers | From hidden patterns | From rewards and penalties |
| Main Tasks | Classification, Regression | Clustering, Association, Dimensionality Reduction | Policy Learning, Value Learning |
| Example | Spam Detection | Customer Grouping | Robot Navigation |

---

## Q7. Important Interview Revision

### Questions and Short Answers

1. **What is Classification?**
   - Predicting categories.

2. **What is Regression?**
   - Predicting numerical values.

3. **What is Clustering?**
   - Grouping similar data.

4. **What is Association?**
   - Finding relationships.

5. **What is PCA?**
   - Reducing dimensions.

6. **What is Reinforcement Learning?**
   - Learning through rewards.

7. **What is Q-Learning?**
   - Learning action values.

8. **What is Object Detection?**
   - Finding objects and their locations.

9. **What is Segmentation?**
   - Dividing an image into meaningful regions.
