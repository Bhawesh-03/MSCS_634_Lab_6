# Association Rule Mining with Apriori and FP-Growth

This lab explores **association rule mining** techniques using the **Apriori** and **FP-Growth** algorithms on a real-world transactional dataset (Online Retail – UCI Machine Learning Repository).

## Objectives

- Load and preprocess transactional data.
- Apply **Apriori** and **FP-Growth** to find frequent itemsets.
- Generate **association rules** with support, confidence, and lift.
- Use **Seaborn** visualizations to:
  - Show the most frequent items.
  - Visualize item co-occurrence patterns.
  - Analyze association rules (confidence vs lift).
- Compare the performance and results of Apriori vs FP-Growth.

## Dataset

- **Name:** Online Retail Dataset (UCI)
- **File used:** `Online Retail.xlsx`
- **Preprocessing steps:**
  - Removed cancelled invoices (IDs starting with `C`).
  - Kept only positive quantities.
  - Dropped missing `InvoiceNo` and `Description`.
  - Restricted analysis to one country (e.g., `United Kingdom`) for better performance.
  - Converted transactions into a binary (1/0) **Invoice × Item** matrix.

## Methods

1. **Frequent Itemset Mining**
   - Used `mlxtend.frequent_patterns.apriori` with a minimum support of `0.02`.
   - Used `mlxtend.frequent_patterns.fpgrowth` with the same minimum support.
   - Compared:
     - Number of frequent itemsets.
     - Runtime for each algorithm.

2. **Association Rules**
   - Generated rules using `mlxtend.frequent_patterns.association_rules`.
   - Metric: `confidence` with `min_threshold = 0.40`.
   - Evaluated rules based on **support**, **confidence**, and **lift**.

3. **Visualizations (Seaborn & Matplotlib)**
   - Barplot of top frequent items.
   - Heatmap of item co-occurrence for top items.
   - Barplots of top frequent itemsets (Apriori & FP-Growth).
   - Scatter plots of **confidence vs lift** for the generated rules.

## Key Insights

- Certain items frequently appear together, indicating **natural bundles** that can be used for:
  - Cross-selling.
  - Recommendation systems.
  - Store layout optimization.
- Association rules with **high confidence** and **lift > 1** represent strong, meaningful patterns in customer behavior.
- **FP-Growth** was (typically) faster than **Apriori** on the cleaned dataset due to its FP-tree–based representation and reduced candidate generation.

## Challenges

- Managing dataset size and memory constraints.
- Choosing meaningful `min_support` and `min_confidence` values.
- Designing visualizations that clearly show patterns and are easy to interpret.

## How to Run

1. Place `Online Retail.xlsx` in the same directory as the notebook.
2. Install required libraries (if needed):

   ```bash
   pip install pandas numpy matplotlib seaborn mlxtend
