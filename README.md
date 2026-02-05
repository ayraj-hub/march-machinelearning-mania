# March Madness EDA: Structured Risk, Not Chaos

Exploratory Data Analysis of NCAA March Madness showing that tournament outcomes are driven by **structured risk**, not randomness.

> *March Madness isn’t chaos — it’s risk management.*

---

## 📌 Project Overview

This project analyzes historical NCAA Men’s Basketball data to understand **what increases a team’s probability of reaching the NCAA Semi-Finals**.

Instead of predicting individual games, the focus is on identifying **repeatable structural patterns** across seasons — such as seeding, venue dependence, upset dynamics, and roster stability.

The analysis is inspired by the **Kaggle March Machine Learning Mania** dataset and framed as an EDA storytelling project.

**Author:** Ayush Raj

---

## 🎯 Problem Statement

**Can we identify the key factors that determine whether a team reaches the NCAA Semi-Finals?**

Key questions explored:
- Why do top seeds consistently advance deeper?
- Does home dominance translate to neutral-site success?
- Which seeds generate the most upsets — and why?
- How do injuries and roster turnover disrupt elite teams?

---

## 📊 Dataset

**Source:** Kaggle – March Machine Learning Mania

The dataset includes:
- Team win rates across seasons  
- Tournament seedings  
- Game locations (Home / Away / Neutral)  
- Upset outcomes by seed matchups  
- Team-level shooting tendencies (3PT reliance)  
- Season-level contextual information (injuries, roster changes)

---

## 🔍 Key Insights

- **Seeds 1–3 dominate** due to accumulated season-long strength  
- **Neutral-site performance** is a stronger indicator than home wins  
- **Most upsets come from Seeds 9–11**, not extreme underdogs  
- **Three-point heavy teams** introduce high variance (upset-capable but inconsistent)  
- **Seeds 5–8 face a middle-seed trap** with elevated upset risk  
- **Injuries and roster instability** can override historical strength  

➡️ Reaching the semi-finals is less about avoiding risk and more about **managing it better than others**.

---

## 📁 Project Structure

├── dataset_preprocessing.ipynb
│ └── Data cleaning, feature engineering, and preparation
│
├── data_visualization.ipynb
│ └── Exploratory analysis and visualization of key tournament factors
│
├── March_Madness_EDA_Final.pdf
│ └── Final EDA storytelling report
│
└── README.md