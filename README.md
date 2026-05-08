Superstore Data Analysis & Visualization
This repository contains a three-part data analysis project utilizing the Superstore Dataset. The project focuses on transforming raw transactional data into actionable business insights using Python's data science ecosystem.

Project Overview
The goal of this analysis is to evaluate retail performance through three distinct lenses:
- Project 1: Time Series & Category Trends – Visualizing sales growth and market share.

- Project 2: Statistical Distributions – Analyzing the "shape" of the data and identifying outliers.

- Project 3: Correlation Analysis – Discovering how different business metrics relate to one another.

🛠️ Tech Stack
Language: Python 3.x

Libraries: * Pandas: Data cleaning and manipulation

Matplotlib: Base plotting and figure customization

Seaborn: Advanced statistical visualization

NumPy: Mathematical operations

Analysis Breakdown
1. Time Series & Category Analysis
Sales Trend: A monthly line chart showing the seasonal nature of retail sales.
Product Performance: Bar and Pie charts identifying the most revenue-generating categories.

2. Statistical Distributions
Data Skewness: Using Histograms and KDE plots to show that most transactions are low-value, creating a "Right Skew."
Outlier Detection: Boxplots categorized by Region to find "Extreme" sales transactions.

3. Correlation & Relationships
Heatmap: A masked correlation matrix showing how variables like Sales and Geography interact.
Pairplots: Scatter matrices used to visualize relationships between multiple numerical features at once.

Key Insights
Seasonality: Sales significantly increase in the final quarter (Q4) of the year, likely due to holiday demand.
Top Category: 'Technology' consistently holds the highest market share by revenue.
Outliers: Every geographical region contains high-value outliers, indicating that "whale" clients are distributed globally rather than in one specific city.

Repository Structure
Analysis_Notebook.ipynb: The primary file containing all code and visualizations.
superstore.csv: The dataset used for the analysis.
images/: Exported PNG files for documentation.

Submitted by: [Angel Okoye]
Program: Data Science Mentorship – Syntecxhub# Syntecxhub_Superstore_Analysis_TASK2
