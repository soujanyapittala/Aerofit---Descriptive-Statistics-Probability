# Aerofit---Descriptive-Statistics-Probability
Data-driven analysis of Aerofit customers to understand treadmill purchase behavior. Applied EDA, contingency tables, and probability concepts to identify target segments and generate actionable recommendations for product positioning.

🎯 Business Objective

Aerofit aims to understand how customer attributes influence the purchase of different treadmill models (KP281, KP481, KP781).

This analysis helps:

Build customer profiles for each product

Identify key factors influencing purchase decisions

Support data-driven marketing and product strategies

📂 Dataset Description

The dataset contains customer data for treadmill purchases over the last three months.

Key Features:

Product Purchased (KP281, KP481, KP781)

Age

Gender

Education (years)

Marital Status

Usage (times per week)

Income

Fitness Level (1–5)

Miles (weekly expected usage)

🔍 Analysis Performed

1. Data Exploration
 
Checked dataset structure and data types

Summary statistics using .describe()

Identified unique values and distributions

2. Data Cleaning

Checked missing values

Detected outliers using boxplots and statistical comparison (mean vs median)

3. Univariate Analysis
   
Distribution of age, income, fitness, and usage

Count plots for categorical variables

4. Bivariate Analysis
   
Relationship between product and:

Age

Income

Fitness

Usage

Boxplots and histograms to identify patterns

5. Correlation Analysis

Heatmaps and pairplots to understand relationships between numerical features

6. Probability Analysis

Marginal probabilities (product distribution)

Conditional probabilities (e.g., likelihood of purchase based on gender, income, etc.)

Two-way contingency tables using pandas.crosstab()

📊 Key Insights

Entry-level treadmill (KP281) attracts lower income and moderate usage customers

Premium model (KP781) is preferred by high-income and high-fitness individuals

Usage and fitness level strongly influence product selection

Clear segmentation exists across customer groups

💡 Recommendations

Target KP281 towards budget-conscious beginners

Position KP481 as a balanced option for moderate users

Market KP781 to high-income, fitness-focused customers

Personalize recommendations based on usage and fitness levels

🛠️ Tools & Technologies

Python
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook
