Market Basket Analysis using Apriori Algorithm
Project Overview
This project analyzes customer purchasing behavior using Market Basket Analysis (MBA) to discover relationships between products frequently bought together.

Using the Apriori Algorithm, we identify association rules between products and evaluate them using Support, Confidence, and Lift metrics.

The goal is to help businesses:

Understand customer purchasing patterns
Improve cross-selling strategies
Design product bundles
Increase revenue through data-driven decisions
Dataset
The dataset used in this project is the Online Retail Dataset, which contains transactional data from an online retail store.

Main columns include:

InvoiceNo
StockCode
Description
Quantity
InvoiceDate
UnitPrice
CustomerID
Country
Project Workflow
1. Data Cleaning
Removed cancelled transactions
Removed missing customer IDs
Filtered positive quantities
Prepared data for transaction analysis
2. Basket Matrix Creation
Converted transactional data into a basket matrix where:

Rows represent invoices
Columns represent products
Values indicate whether a product was purchased
3. Market Basket Analysis
Applied the Apriori algorithm to extract frequent itemsets and generate association rules.

Metrics used:

Support

Frequency of the itemset in the dataset.

Confidence

Probability that a product is purchased when another product is purchased.

Lift

Measures how much more likely products are bought together compared to random chance.

Visualization of Association Rules
Association Rules Scatter Plot
This visualization shows the relationship between support, confidence, and lift.



Interpretation:

Larger bubbles represent higher lift
Higher confidence indicates stronger rules
Higher support means the rule occurs frequently
Product Relationship Network
A network graph representing relationships between products frequently bought together.



This graph helps identify:

Strong product combinations
Central products in purchasing behavior
Opportunities for product bundling
Key Insights
The analysis revealed strong associations among Regency Teacup products, including:

Regency Teacup and Saucer (Pink)
Regency Teacup and Saucer (Green)
Regency Teacup and Saucer (Blue)
These products are frequently purchased together, indicating strong complementary demand.

Business Recommendations
Based on the analysis:

Create bundle offers for frequently purchased products
Place associated items close together in online stores
Use cross-selling strategies in marketing campaigns
Recommend related products during checkout
Tools & Libraries
Python
Pandas
NumPy
Matplotlib
mlxtend
NetworkX
Project Structure
project-folder

│

├── market_basket_analysis.ipynb

├── association_rules_scatter.png

├── product_network_graph.png

├── README.md

Author
Fati

Data Analysis Project – Market Basket Analysis