# 🚗 Tesla Social Media Analytics for Strategic Branding

## 📌 Project Overview

This project focuses on analyzing Tesla's social media marketing data to evaluate content performance, audience engagement, follower growth, campaign effectiveness, and platform-level performance.

The project uses Microsoft Excel to transform raw Tesla social media data into meaningful business insights that can support data-driven digital marketing decisions.

The analysis covers platforms such as Twitter (X), Instagram, YouTube, and LinkedIn.

---

## 🎯 Project Objective

The objective of this project is to build a Social Media Intelligence Solution in Excel that helps answer key business questions:

- Which content resonates most with Tesla's audience?
- Which platforms generate the highest engagement?
- How do campaigns influence follower growth?
- Which hashtags and content types perform best?
- How effective is advertising spend?
- Which strategies can improve customer engagement and loyalty?

---

## 📂 Datasets

The project consists of three main datasets:

### 1. Posts Dataset

Contains individual Tesla social media posts across different platforms.

Key fields include:

- PostID
- Platform
- Date
- ContentType
- Hashtags
- Likes
- Shares
- Comments
- Clicks
- Impressions

### 2. Engagement Summary Dataset

Contains weekly platform-level performance data.

Key fields include:

- Week
- Platform
- Followers_Gained
- Ad_Spend
- Total_Engagement

### 3. Campaign Metadata Dataset

Contains information about Tesla marketing campaigns, including:

- Campaign name
- Campaign objective
- Campaign spend
- Impressions
- Engagement uplift

---

## 🧹 Task 1: Data Preprocessing & Cleaning

The raw datasets were prepared for analysis by performing data cleaning activities such as:

- Removing duplicate Tesla posts
- Standardizing date formats
- Standardizing platform names
- Formatting numeric columns
- Preparing Likes, Reach, Impressions and Ad Spend for analysis
- Splitting hashtags into individual tags

---

## 📊 Task 2: Engagement Analysis

Engagement performance was analyzed across different platforms and content types.

### Engagement Rate

The engagement rate was calculated using:

```text
Engagement Rate =
(Likes + Shares + Comments) / Impressions
