Instacart Market Basket Warehouse

CS 7050 Data Warehousing and Data Mining, Kennesaw State University Anoushka Ali

I built a PostgreSQL data warehouse from the public Instacart 2017 grocery dataset, ran OLAP queries on it, mined association rules with FP-Growth, and grouped customers with k-means. The project tries to answer two questions: which products do people buy together, and what kinds of shoppers show up in the data?

Data

The Instacart Online Grocery Shopping Dataset 2017, from the Instacart Market Basket Analysis dataset on Kaggle. It is not included in this repo. The notebook downloads it with kagglehub.

3,421,083 orders from 206,209 customers (4 to 100 orders each)
32,434,489 prior and 1,384,617 train order-product rows
49,688 products, 134 aisles, 21 departments
How to run

Open instacart_warehouse.ipynb in Google Colab and run the cells in order. The notebook installs PostgreSQL inside the Colab runtime. I used a High-RAM CPU runtime (54.8 GB). A standard runtime may run out of memory at the basket-matrix step.

Repo layout
instacart_warehouse.ipynb   all code, in run order
sql/                        every SQL script the notebook runs (schema, ETL, views, OLAP, features)
results/                    association rules, cluster profiles, k selection tables
figures/                    charts used in the report and slides
What's in it

Warehouse. Raw CSVs load into a raw schema with COPY, then SQL builds a star schema in dw: one fact row per product per order (33,819,106 rows) with product, customer, and order-time dimensions. A snowflake version of the product hierarchy sits next to it for comparison. Checks: fact rows match the source files exactly, and no foreign key points to a missing dimension row.

OLAP. Roll-up, drill-down, slice, dice, and a CUBE pivot, plus three materialized views. The same query took 8.95 s on raw joins, 5.77 s on the star schema, 6.66 s on the snowflake, and under 0.01 s on a materialized view (median of 3 runs). All four returned identical results.

Association rules. FP-Growth on prior orders at the aisle level (978 rules) and the product level for the top 1,000 products (3,042 rules), keeping only rules with lift above 1. I used PyFIM's FP-Growth because mlxtend was too slow on 3.2 million baskets. On a 50,000-order sample both libraries found the same 699 itemsets. Every aisle rule and 95% of product rules kept their confidence on the held-out train orders.

Clustering. K-means on 15 customer features built from the warehouse. I chose k = 3 using the elbow method and silhouette. Silhouette stays low (about 0.1), so the segments have fuzzy edges, but they come out nearly the same across random seeds (ARI 0.99 or higher).

Notes
Instacart doesn't document which number is which weekday. I treated days 0 and 1 as the weekend because they have the most orders. That's an assumption, not a fact.
Instacart says the dataset is a biased sample of its data, so these results describe this sample, not all Instacart shoppers.
