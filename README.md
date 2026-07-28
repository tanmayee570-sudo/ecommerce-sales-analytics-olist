# E-Commerce Sales Analytics — Olist Brazilian E-Commerce Dataset

## Overview
Analysis of 100,000+ orders from the Olist Brazilian e-commerce platform to identify 
revenue opportunities and risk factors in customer behavior. Combined data from 
multiple tables into a single clean dataset, then used RFM segmentation and 
correlation analysis to surface actionable business insights.

## Tools Used
Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly), SQL

## Key Findings
- Identified a ~R$723K revenue opportunity from repeat customers using RFM 
  (Recency, Frequency, Monetary) segmentation
- Flagged R$480K+ in revenue at risk from unhappy/at-risk customers
- Found a clear link between longer delivery times and lower customer satisfaction

## Process
1. Combined and cleaned data from multiple source tables (orders, customers, 
   payments, reviews, delivery)
2. Performed exploratory data analysis to understand delivery times, order 
   patterns, and review scores
3. Applied RFM segmentation to categorize customers by value and risk
4. Built visual summaries (bar charts, trend lines, correlation heatmaps) to 
   communicate findings

## Sample Visuals
![Delivery time vs satisfaction](images/delivery_vs_satisfaction.png)
![Revenue by RFM segment](images/rfm_segments.png)

## Data Source
[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/olistbr/brazilian-ecommerce) (Kaggle)
