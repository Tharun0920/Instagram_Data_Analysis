# 📱 Instagram Engagement & Interaction Analysis

## 📊 Project Overview
This project analyzes Instagram user interactions, follower network behaviors, and hashtag effectiveness to identify key engagement signals. The primary goal is to extract actionable insights from user data to formulate a data-driven social media strategy and content plan for **Alfido Tech**. 

*(Note: To focus strictly on user interaction behaviors, this specific analysis was performed using interaction metadata, excluding original photo post timestamps.)*

## 🎯 Key Objectives
* **Interaction Timing:** Analyze exact timestamps of likes and comments to determine when the audience is most active online.
* **Follower Network Signals:** Evaluate follower activity statuses and public/private account preferences to understand network growth.
* **Engagement Quality:** Differentiate between interactions from followers vs. non-followers and analyze the usage of emojis and specific reaction types.
* **Hashtag Effectiveness:** Map hashtags to interaction volumes to identify which tags accumulate the highest engagement.
* **Strategic Recommendations:** Deliver a structured 5-point strategy document and optimal posting framework for Alfido Tech.

## 📁 Dataset Details
The data is sourced from the [Kaggle Instagram Dataset by Bhanupratapbiswas](https://www.kaggle.com/datasets/bhanupratapbiswas/instgram). 

The analysis utilizes the following 6 relational files:
* `users.csv`: User profile information and post counts.
* `follows.csv`: Follower-followee mapping and activity status.
* `likes.csv`: Records of likes, timestamps, and reaction types.
* `comments.csv`: Comment text, timestamps, and emoji usage data.
* `tags.csv`: Dictionary of hashtags.
* `photo_tags.csv`: Mapping of hashtags to specific photos.

## 🛠️ Tech Stack & Tools
* **Environment:** Jupyter Notebook
* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
