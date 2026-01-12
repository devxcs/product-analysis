
📦 Amazon Product Data Analysis (EDA)
📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on an Amazon product dataset to understand product distribution, pricing patterns, ratings, and customer engagement.

The dataset contains product-level information only (not sales or transaction data).
Therefore, the analysis is centered around pricing, ratings, categories, and reviews, rather than revenue or sales performance.

This is a beginner-level Data Science project created as part of my learning journey.

📂 Dataset Information

Dataset Type: Amazon Product Listing Data

Format: CSV

Description:
The dataset includes information about Amazon products such as product name, category, price, ratings, and number of reviews. It does not include order-level or sales data.

🛠️ Tools & Libraries Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

🧹 Data Cleaning

Checked for missing values across all columns

Removed rows with missing values in critical columns (such as price, where applicable)

Retained non-critical missing values to avoid unnecessary data loss

Ensured correct data types for numerical and categorical columns

📊 Exploratory Data Analysis Performed

The following analyses were conducted:

Distribution of product prices

Average price by product category

Distribution of product ratings

Relationship between price and rating

Identification of products with the highest number of reviews

Each visualization is accompanied by short insights explaining the observed trends.

🔍 Key Insights

Most Amazon products fall within a lower to mid price range, indicating competitive pricing.

Certain categories have significantly higher average prices compared to others.

The majority of products receive ratings between 4 and 5.

Higher-priced products do not always have higher ratings.

Products with moderate pricing often receive the highest number of reviews.

(Insights are based on exploratory analysis and may vary depending on dataset updates.)

🚀 Learning Outcome

Through this project, I learned:

How to explore and understand product-level datasets

How to clean real-world data responsibly

How to visualize patterns using Python

How to extract meaningful insights without sales data

How to structure a beginner Data Science project professionally

📌 Future Improvements

Category-wise comparison with advanced visualizations

Price segmentation (budget vs premium products)

Interactive dashboard using Streamlit or Plotly

🙌 Acknowledgment

This project was created for learning purposes using publicly available Amazon product data.