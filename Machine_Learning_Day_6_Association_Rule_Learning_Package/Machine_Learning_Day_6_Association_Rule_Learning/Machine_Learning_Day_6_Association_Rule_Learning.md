# Machine Learning – Day 6: Association Rule Learning

**Ph.D. interview preparation | Board-presentation focused | Simple English**

> **Learning goal:** Explain how association rule learning discovers items or events that frequently occur together. This day focuses on Apriori, FP-Growth and ECLAT.

## 1. Association Rule Learning

### Definition
Association rule learning is an unsupervised learning method that discovers relationships between items in a dataset. It finds patterns such as “when item A occurs, item B often occurs too.”

It is commonly used with **transaction data**, where each row contains a set of items.

### Example
A small shop records these five transactions:

| Transaction | Items purchased |
|---|---|
| T1 | Bread, Milk |
| T2 | Bread, Butter |
| T3 | Bread, Milk, Butter |
| T4 | Milk, Butter |
| T5 | Bread, Milk |

A possible rule is **Bread → Milk**.

### Example explanation
Bread is the antecedent (the IF side). Milk is the consequent (the THEN side). The rule means that bread and milk appear together in some transactions. It does **not** prove that buying bread causes someone to buy milk.

![Market basket transaction data](images/01_market_basket_data.png)

**Board explanation:** “Each row is one shopping basket. We examine many baskets and search for item combinations that occur repeatedly.”

## 2. Important Terms and Measures

- **Item:** One product, such as bread.
- **Itemset:** A group of one or more items, such as {Bread, Milk}.
- **Frequent itemset:** An itemset whose support is at least the chosen minimum support.
- **Antecedent:** The IF side of a rule.
- **Consequent:** The THEN side of a rule.

An association rule has the form \(A \rightarrow B\), where A and B are disjoint itemsets.

![Association rule structure](images/02_rule_structure.png)

### Support
Support tells us how often A and B occur together in all transactions.

\[
Support(A\rightarrow B)=\frac{Count(A\cup B)}{N}
\]

### Confidence
Confidence tells us how often B occurs in transactions that contain A.

\[
Confidence(A\rightarrow B)=\frac{Support(A\cup B)}{Support(A)}
\]

### Lift
Lift compares the rule's confidence with the overall frequency of B.

\[
Lift(A\rightarrow B)=\frac{Confidence(A\rightarrow B)}{Support(B)}
\]

- Lift > 1: positive association.
- Lift = 1: no association beyond independence.
- Lift < 1: negative association.

### Numerical example for the board
Suppose there are 5 transactions:
- Bread occurs in 4 transactions.
- Milk occurs in 4 transactions.
- Bread and Milk occur together in 3 transactions.

Then:

\[
Support(Bread\rightarrow Milk)=3/5=0.60
\]

\[
Confidence(Bread\rightarrow Milk)=3/4=0.75
\]

\[
Lift=0.75/0.80=0.9375
\]

**Interpretation:** 60% of all baskets contain both items. Among baskets containing bread, 75% also contain milk. The lift is below 1, so this example does not show a positive association compared with milk's overall frequency.

![Support confidence and lift](images/04_support_confidence_lift.png)

## 3. Apriori Algorithm

### Definition
Apriori is a frequent-itemset mining algorithm. It finds frequent item combinations by generating candidate itemsets and checking their support.

### Main principle
**Apriori property:** If an itemset is frequent, all its non-empty subsets must also be frequent. Therefore, if a subset is not frequent, a larger itemset containing it cannot be frequent.

### Algorithm
1. Choose a minimum support threshold.
2. Count each individual item's support.
3. Keep items that meet minimum support.
4. Join frequent itemsets to generate larger candidates.
5. Prune candidates whose subsets are not frequent.
6. Scan the transactions and count candidate support.
7. Repeat until no new frequent itemsets are found.
8. Generate association rules and check confidence (and optionally lift).

![Apriori workflow](images/03_apriori_workflow.png)

### Algorithm explanation
For example, if {Bread} and {Milk} are frequent, the algorithm can consider {Bread, Milk}. If {Bread, Milk} does not meet minimum support, it is removed. The algorithm avoids exploring larger combinations that contain an already-infrequent subset.

### Pseudocode
```text
L1 = frequent 1-itemsets
k = 2
while L(k-1) is not empty:
    Ck = generate_candidates(L(k-1))
    remove candidates with infrequent subsets
    count support of candidates in transactions
    Lk = candidates meeting minimum support
    k = k + 1
return all frequent itemsets
```

### Real-time use case
A supermarket can analyse billing records to find product combinations. It may use these patterns to plan shelf placement, product bundles or coupons. The retailer should validate the pattern and business impact before acting on it.

## 4. FP-Growth Algorithm

### Definition
FP-Growth (Frequent Pattern Growth) finds frequent itemsets using a compact data structure called an **FP-tree**. It avoids generating a large set of candidate itemsets like Apriori.

### Algorithm
1. Scan the database and count item frequencies.
2. Remove items below minimum support.
3. Sort the remaining items in each transaction by frequency.
4. Build an FP-tree by sharing common transaction prefixes.
5. Create conditional pattern bases for items.
6. Build conditional FP-trees and mine frequent patterns.

![FP-tree concept](images/05_fpgrowth_tree.png)

### Algorithm explanation
If many transactions begin with the same frequent item, the FP-tree stores that shared prefix once and updates its count. This can reduce repeated storage and database scanning.

### Real-time use case
An online store with millions of baskets can use FP-Growth to discover frequent product combinations when candidate generation in Apriori becomes expensive.

## 5. ECLAT Algorithm

### Definition
ECLAT (Equivalence Class Transformation) mines frequent itemsets using a vertical data format. Instead of storing each transaction as a list of items, it stores the transaction IDs (TIDs) in which each item appears.

### Small example

| Item | Transaction IDs |
|---|---|
| Bread | {T1, T2, T3, T5} |
| Milk | {T1, T3, T4, T5} |
| Butter | {T2, T3, T4} |

To find transactions containing both Bread and Milk, intersect their TID sets:

\[
TID(Bread)\cap TID(Milk)=\{T1,T3,T5\}
\]

The support count for {Bread, Milk} is 3.

### Algorithm
1. Convert transaction data into vertical TID sets.
2. Start with frequent single items.
3. Intersect TID sets to form larger itemsets.
4. Count the IDs in each intersection.
5. Keep itemsets that meet minimum support.
6. Continue recursively until no more frequent itemsets can be formed.

### Algorithm explanation
The intersection gives the transactions that contain every item in the combined itemset. The number of transaction IDs is its support count.

### Real-time use case
ECLAT can be useful for mining transaction datasets when vertical TID-set intersections are efficient for the data's size and density.

## 6. Comparison of Apriori, FP-Growth and ECLAT

![Algorithm comparison](images/06_algorithm_comparison.png)

| Feature | Apriori | FP-Growth | ECLAT |
|---|---|---|---|
| Data representation | Horizontal transactions | FP-tree | Vertical TID sets |
| Candidate generation | Yes | No explicit candidate generation | Uses TID intersections |
| Main operation | Candidate counting | Tree construction and pattern growth | Set intersection |
| Database access | Repeated scans | Usually two main scans before tree mining | Converts data to vertical form, then intersects |
| Useful when | Dataset is small or moderate | Candidate generation is costly | TID intersections are efficient |

**Important:** No algorithm is always fastest. Performance depends on the number of items, transaction density, minimum support and implementation.

## 7. Rule Generation from a Frequent Itemset

A frequent itemset can produce more than one rule. For example, {Bread, Milk, Butter} can produce:
- Bread → {Milk, Butter}
- {Bread, Milk} → Butter
- Butter → {Bread, Milk}

A rule is retained only if it meets the selected confidence threshold. Lift and domain knowledge can help assess whether the rule is useful.

![Rule generation](images/07_rule_generation.png)

## 8. Real-World Applications

![Applications](images/08_real_world_uses.png)

1. **Retail:** Find products often bought together.
2. **Healthcare research:** Explore symptoms or coded events that co-occur. Such patterns are not medical diagnoses or proof of causation.
3. **Web usage mining:** Find pages that users commonly visit in the same session.
4. **Banking:** Explore combinations of services used by customers.
5. **Education analytics:** Discover courses or learning resources commonly selected together.

## 9. Board Presentation Plan

![Board presentation flow](images/09_board_presentation_flow.png)

Draw this sequence:

```text
Transaction data
      |
      v
Find frequent itemsets
      |
      v
Generate rules (A -> B)
      |
      v
Evaluate support, confidence and lift
      |
      v
Take a suitable business action
```

### One-minute explanation
“Association rule learning is an unsupervised technique used to discover items that occur together. For example, a supermarket can analyse customer baskets and discover that bread and milk are often purchased together. We first find frequent itemsets using a minimum support threshold. Then we generate rules and evaluate them using support, confidence and lift. Apriori uses candidate generation and pruning. FP-Growth stores shared transaction prefixes in an FP-tree. ECLAT uses transaction-ID set intersections. These methods help businesses understand purchasing patterns, but association does not mean causation.”

## 10. Ph.D. Interview Questions and Answers

**1. What is association rule learning?**  
It is an unsupervised technique that discovers relationships among items or events in transactional data.

**2. What is a frequent itemset?**  
An itemset whose support is equal to or greater than the minimum support threshold.

**3. What is support?**  
The fraction of all transactions that contain the itemset.

**4. What is confidence?**  
The fraction of transactions containing the antecedent that also contain the consequent.

**5. What is lift?**  
A measure that compares rule confidence with the overall support of the consequent.

**6. What does lift equal to 1 mean?**  
The antecedent and consequent are independent under the support distribution being analysed.

**7. What is the Apriori property?**  
Every non-empty subset of a frequent itemset must also be frequent.

**8. Why can Apriori be expensive?**  
It may generate many candidate itemsets and repeatedly scan the transaction database.

**9. How does FP-Growth differ from Apriori?**  
FP-Growth compresses transactions into an FP-tree and mines patterns without explicit candidate generation.

**10. What is an FP-tree?**  
A compact prefix tree that stores frequent items and their counts from transactions.

**11. What is the main idea of ECLAT?**  
It uses vertical transaction-ID sets and intersects them to obtain support counts.

**12. Does high confidence always mean a useful rule?**  
No. The consequent may be very common. Lift and domain knowledge should also be considered.

**13. Does association imply causation?**  
No. The method finds co-occurrence patterns, not causal relationships.

**14. What is the role of minimum support?**  
It controls which itemsets are considered frequent and helps limit the search.

**15. Can association rules be used outside retail?**  
Yes. They can be used in web usage analysis, healthcare research, banking and education analytics.

## 11. Practice Questions

1. Define association rule learning.
2. Explain antecedent and consequent with an example.
3. Calculate support if 12 out of 100 transactions contain both A and B.
4. If support(A∪B) = 0.30 and support(A) = 0.50, calculate confidence.
5. If confidence(A→B) = 0.60 and support(B) = 0.30, calculate lift.
6. State the Apriori property.
7. Explain why Apriori prunes candidates.
8. Draw and explain an FP-tree.
9. Explain vertical data representation in ECLAT.
10. Compare Apriori, FP-Growth and ECLAT.

## 12. Quick Revision

- Association rules discover co-occurrence patterns.
- An itemset is a set of items.
- Support measures frequency in all transactions.
- Confidence measures conditional frequency.
- Lift compares confidence with the consequent's overall frequency.
- Apriori uses candidate generation and pruning.
- FP-Growth uses an FP-tree.
- ECLAT uses vertical TID sets and intersections.
- Association is not causation.

## 13. What to Practise on the Board

1. Write one small transaction table with 5 rows.
2. Calculate support, confidence and lift for one rule.
3. Draw the Apriori workflow.
4. Draw a simple FP-tree.
5. Show one TID-set intersection for ECLAT.
6. Explain one real-world use case in your own words.

**Study tip:** Practise the numerical support-confidence-lift example first. It gives you a clear way to introduce the topic before explaining the algorithms.
