Social Media Engagement Analytics Using Python


Project Overview

This project analyzes social media engagement metrics—including likes, comments, shares, impressions, and watch time—using Python. The objective is to clean raw platform data, engineer meaningful engagement metrics, perform statistical analysis, and visualize behavioral trends across content formats, user demographics, devices, and sentiment categories.

Dataset Description

• File Name: social_media_engagement_5000.csv
• Key Features:
	• User Demographics: user_id, age, gender, country, follower_count, is_verified, device_type
	• Post Metadata: post_id, post_type (reel, video, image, text), post_category (fitness, food, tech, travel, fashion, lifestyle, education, music), posted_at, hashtags, sentiment
	• Engagement Metrics: likes, comments, shares, watch_time_sec, impression_count, engagement_rate

Project Workflow & Tasks


1. Data Import & Setup

• Imported the dataset using Pandas and inspected column data types.
• Converted posted_at strings (DD-MM-YYYY) into proper datetime objects.
• Executed baseline array computations (total likes, mean impressions, maximum likes) using NumPy.

2. Data Cleaning & Preprocessing

• Missing Value Imputation: Filled missing numerical values (likes, comments, shares, watch_time_sec, impression_count, follower_count) using column medians and imputed missing categorical fields (gender, sentiment) using modes/placeholders.
• Deduplication & Formatting: Identified and removed duplicate entries, standardized text casing across categorical labels, and clipped negative/unrealistic engagement values.
• Feature Extraction: Parsed the hashtags column to generate a numeric hashtag_count feature.

3. Exploratory Data Analysis (EDA)

• Inspected dataset dimensions, summary statistics (describe()), and unique value counts (value_counts()).
• Built a correlation matrix across numerical columns and summarized average engagement metrics grouped by post_type and country.

4. Data Wrangling & Feature Engineering

• Created total_interactions (likes + comments + shares) and a weighted engagement_score (likes * 1 + comments * 2 + shares * 3).
• Recalculated clean engagement rates (calc_engagement_rate) and applied log-transformations (log_impressions) to account for skew.
• Merged country-level records with a regional lookup table and generated multi-dimensional group summaries.

5. Statistical Analysis

• Calculated central tendency (mean, median, mode), dispersion (standard deviation, variance), distribution shape (skewness, kurtosis), and key percentiles (25th, 75th, 90th) across core metrics.

6. Data Visualization

Created 13 visualizations across three libraries (exceeding the minimum 8-plot requirement):
• Matplotlib (6 plots): Likes vs. Impressions scatter plot, monthly engagement trend line chart, posts by category bar chart, gender distribution pie chart, user age histogram, and engagement rate box plot.
• Seaborn (6 plots): Post type count plot, average likes by category bar plot, followers vs. sentiment violin plot, correlation heatmap, engagement vs. device swarm plot, and multi-feature pair plot.
• Plotly (1 interactive plot): Interactive bubble chart mapping impressions against likes, sized by shares and colored by post category.

Key Analytical Areas Covered

• Content Performance: Comparison of engagement rates across post formats (reel, video, image, text), content categories, and countries.
• User Trends: Evaluation of age distribution impacts and performance differences between verified (TRUE) and unverified (FALSE) accounts.
• Behavioral Insights: Assessment of device type (mobile, tablet, desktop) on average watch_time_sec and temporal posting patterns.
• Sentiment Analysis: Breakdown of interaction behavior across positive, neutral, and negative posts.

Tech Stack & Dependencies

• Language: Python 3.x
• Libraries: pandas, numpy, matplotlib, seaborn, plotly, scipy
• Environment: Jupyter Notebook / Google Colab

How to Run

1. Clone this repository or download the project files.
2. Place social_media_engagement_5000.csv in the same directory as the notebook.
3. Install the required packages:bash
pip install pandas numpy matplotlib seaborn plotly scipy
Use code with caution.
4. Open the notebook in Jupyter Notebook or Google Colab and run all cells sequentially.
