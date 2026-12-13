# Predicting Customer Conversion in Real Estate 🏠📊

A 1st-semester MSc Big Data Analytics student project exploring real estate walk-in data using Python and basic statistics.

---

## 📌 About This Project
Real estate sales teams talk to many walk-in customers every day, but only some of them actually end up buying a property. In this project, I analyzed a dataset of **2,066 customer walk-ins** (where **24.2%** of customers converted) to understand which customer groups are more likely to buy and why.

The goal was simple: practice data cleaning, exploratory data analysis, probability, hypothesis testing, and correlation in Python using a real business problem.

---

## 🎯 Questions I Wanted to Answer
1. What is the overall conversion rate and average customer budget?
2. Which lead sources (Referrals, Channel Partners, Digital Ads, etc.) convert the best?
3. Does age, employment type, or budget actually make a statistically significant difference, or could it just be chance?

---

## 📂 Dataset & Steps Taken (`Stats_Project_Final_1_code.ipynb`)
* **Dataset Size:** 2,066 rows × 42 columns (`Cleaned_Walkins_Report.xlsx`)
* **Overall Conversion Rate:** **24.2%**

### Step 1: Data Cleaning
* Handled missing values and cleaned inconsistent text labels.
* Removed columns that were empty or not useful for analysis.
* Created simple helper flags like `conversion_target` (Yes/No) and `high_budget` (> ₹2.5 Cr).

### Step 2: Statistical Analysis in Python
* **Descriptive Statistics:** Checked averages and medians (for example, Average Budget: **₹2.40 Cr**, Median Budget: **₹1.99 Cr**).
* **Conversion Percentages (Probability):** Compared conversion rates across lead sources, age groups, budgets, and job types.
* **Hypothesis Testing (p-value < 0.05):** Used **Chi-Square**, **t-test**, and **ANOVA** to check which factors actually mattered vs. random noise.
* **Correlation:** Checked the relationship between customer budget and buying conversion (`r = 0.16`).

---

## 💡 What I Found

* **Referrals Convert Best:** Customers who came through **Referrals** converted at **63.6%**, compared to only **15.1%** from Digital Ads and **12.0%** from Hoardings.
* **Higher Budget = Higher Conversion:** High-budget customers (**> ₹2.5 Cr**) converted at **38.2%**, while lower-budget walk-ins converted at **14.7%**.
* **Hypothesis Test Result:** Lead **Source** (`p < 0.05`) and **Budget** (`p < 0.05`) had a statistically significant impact on conversion, whereas Age Group (`p = 0.41`) and Employment Type (`p = 0.67`) did not show a strong statistical difference in this sample.
* **Customer Segments:** Buyers aged **36–45** (**27.1%**), **Professionals** (**26.6%**), and customers looking for **4 BHK** properties had slightly higher conversion rates than average.

---

## 📈 Charts from the Notebook

### Descriptive Statistics & Overall Conversion
![Descriptive Statistics Dashboard](assets/descriptive_statistics_dashboard.png)

### Conversion Rates by Segment
![Probability Analysis Dashboard](assets/probability_analysis_dashboard.png)

---

## ✅ Simple Takeaways for a Sales Team
1. Encourage and follow up fastest on **Referral** leads since they convert at the highest rate (63.6%).
2. Pay extra attention to customers with budgets **above ₹2.5 Cr**, as they are much more likely to close.
3. Track lead source and budget clearly in sales logs instead of treating every walk-in equally.

---

## 🛠️ Tools Used
* **Python** (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`)
* **Jupyter Notebook** (`Stats_Project_Final_1_code.ipynb`)
* **PowerPoint** (`Predicting Customer Conversion in Real Estate (Stats Project).pptx`)
