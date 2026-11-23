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
Example: Email Spam Detection

We provide 1,000 emails to the ML model.

Some emails are spam. Others are genuine.

The model learns patterns from these emails.

When a new email arrives, the model predicts whether it is spam.

In Simple Words

We teach computers using data instead of writing instructions for every situation.

## Q2. What are the different types of Machine Learning?
- Machine Learning is a part of Artificial Intelligence. It helps computers learn from data and make decisions or predictions.

- There are three main types of Machine Learning:
    1. Supervised Learning
    2. Unsupervised Learning
    3. Reinforcement Learning

## Q3. What is Supervised Learning? Explain its tasks, types and examples.
**Definition**
- Supervised Learning is a type of Machine Learning in which a computer learns using labelled data.

- Labelled data means the data already has correct answers.

**Example: Email Spam Detection**
- We provide 1,000 emails to the computer.
- Some emails are labelled Spam.
- Other emails are labelled Not Spam.
- The computer learns from these examples.
- It predicts whether a new email is Spam or Not Spam.
Main tasks of Supervised Learning
There are two main tasks:

**1. Classification**

- Classification predicts a category or group.

- Example: Identifying whether an email is Spam or Not Spam.

**Types of Classification:**
Type	Explanation	Example
Binary Classification	Predicts one of two classes	Spam / Not Spam
Multiclass Classification	Predicts one class from many classes	Cat / Dog / Bird
Multilabel Classification	Predicts multiple labels for one input	Image with Tumour and Infection
Ordinal Classification	Predicts categories in a particular order	Mild / Moderate / Severe
Hierarchical Classification	Predicts categories arranged in levels	Animal → Mammal → Dog

**2. Regression**

-Regression predicts a numerical value.

-Example: Predicting the price of a house.

### Types of Regression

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

---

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

**Remember:**
- Classification → Predicts categories.
- Regression → Predicts numbers.
- Ranking → Arranges items.
- Forecasting → Predicts future values.
- Object Detection → Finds objects.
- Segmentation → Identifies regions.

## Q4. What is Unsupervised Learning? Explain its tasks, types and examples.
**Definition**
- Unsupervised Learning is a type of Machine Learning in which a computer learns from unlabelled data.

- Unlabelled data means the data does not have predefined correct answers.

**Example: Customer Grouping**
- We provide customer purchasing information.
- The data does not contain customer groups.
- The computer finds similarities.
- It automatically groups similar customers.
**Main tasks of Unsupervised Learning**
**1. Clustering**

-Clustering groups similar data together.

-Example: Grouping customers based on their purchasing habits.

**Types of Clustering:**
-Type	Explanation	Example
  -K-Means	Divides data into a selected number of groups	Customer grouping
  -Hierarchical Clustering	Creates groups in a tree structure	Grouping similar documents
  -DBSCAN	Groups nearby data points and identifies unusual points	Detecting unusual locations
  -Gaussian Mixture Model	Groups data using probability	Grouping people by behaviour

**2. Association Rule Learning**
-Finds relationships between items.

-Example: Customers who buy bread may also buy butter.

**Types:**
**-Type	Explanation	Example**
-Apriori	Finds frequently occurring item combinations	Bread and Butter
-FP-Growth	Finds frequent item combinations efficiently	Shopping basket analysis

**3. Dimensionality Reduction**

-Reduces the number of features while keeping important information.

-Example: Reducing 100 features into 10 important features.

**Types:**
**Type	Explanation	Example**
-PCA	Reduces features while preserving important variation	Image data reduction
-t-SNE	Helps display complex data in 2D or 3D	Visualizing image groups
-UMAP	Reduces dimensions while preserving important structures	Visualizing high-dimensional data

**Remember:**
- Clustering → Groups similar data.
- Association → Finds relationships.
- Dimensionality Reduction → Reduces features.

## Q5. What is Reinforcement Learning? Explain its tasks, types and examples.
**Definition**
-Reinforcement Learning is a type of Machine Learning in which a computer learns by performing actions and receiving rewards or penalties.

-It learns through trial and error.

**Example:** Robot Navigation
- A robot moves inside a room.
- It tries different paths.
- It receives a reward when it reaches the destination.
- It receives a penalty when it hits an obstacle.
- It learns to select better paths.
**Main elements of Reinforcement Learning**
  -Element	Meaning	Example
  -Agent	The learner	Robot
  -Environment	Where the agent works	Room
  -State	Current situation	Robot's position
  -Action	What the agent does	Move left or right
  -Reward	Feedback received	+10 points
  -Policy	Strategy for choosing actions	Choosing the safest path

**Main tasks of Reinforcement Learning**
**1. Policy Learning**

-Learns which action to take in a situation.

-Example: A robot learns which direction to move.

**2. Value Function Learning**

-Learns how good a particular state or action is in terms of future rewards.

-Example: A robot learns which positions help it reach the destination.

**3. Reward Maximization**

-Tries to obtain the highest total reward over time.

**Example: A computer learns to win a game with the highest score.**
-Types of Reinforcement Learning
-Type	Explanation	Example
-Positive Reinforcement	Gives a reward for a good action	Robot reaches destination and gets +10
-Negative Reinforcement	Removes an unwanted condition when a desired action occurs	Robot takes a safe route and an alarm stops
-Model-Based Learning	Uses a model of the environment to plan actions	Robot plans a route using a map
-Model-Free Learning	Learns from experience without an explicit environment model	Game-playing agent learns through repeated play

**Popular Reinforcement Learning algorithms**
*Algorithm	Explanation*
-Q-Learning	Learns the value of actions
-SARSA	Learns using the current policy
-Deep Q-Network (DQN)	Uses deep neural networks for Q-learning
-Policy Gradient	Learns a policy directly

Remember:
- Agent → Learner.
- Environment → Surroundings.
- Action → What the agent does.
- Reward → Feedback.
- Policy → Strategy.

**6. Comparison of Three Machine Learning Types**
## Comparison of Three Types of Machine Learning

| Feature | Supervised Learning | Unsupervised Learning | Reinforcement Learning |
|---|---|---|---|
| Data | Labelled | Unlabelled | Interaction with environment |
| Learning | From correct answers | From hidden patterns | From rewards and penalties |
| Main Tasks | Classification, Regression | Clustering, Association, Dimensionality Reduction | Policy Learning, Value Learning |
| Example | Spam Detection | Customer Grouping | Robot Navigation |

**7. Important interview revision**
*Question	Short answer*
-What is Classification?	Predicting categories
-What is Regression?	Predicting numerical values
-What is Clustering?	Grouping similar data
-What is Association?	Finding relationships
-What is PCA?	Reducing dimensions
-What is Reinforcement Learning?	Learning through rewards
-What is Q-Learning?	Learning action values
-What is Object Detection?	Finding objects and their locations
-What is Segmentation?	Dividing an image into meaningful regions
