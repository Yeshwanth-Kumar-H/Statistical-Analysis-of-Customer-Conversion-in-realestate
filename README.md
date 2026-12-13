# Predicting Customer Conversion in Real Estate 🏠📊

A 1st-semester MSc Big Data Analytics student project exploring real estate walk-in data using Python and basic statistics.

---

## 1. The Problem
Real estate sales teams talk to many walk-in customers every day, but only some end up buying a property (**24.2%** overall conversion rate in this dataset). Treating every walk-in equally wastes sales time while high-potential buyers may not get enough follow-up.

**Goal:** Analyze **2,066 customer walk-in records** to find out which customer segments and lead sources are most likely to convert.

---

## 2. Approach & Methodology (`Stats_Project_Final_1_code.ipynb`)

### Step 1: Data Cleaning & Setup
* Loaded `Cleaned_Walkins_Report.xlsx` (**2,066 rows × 42 columns**).
* Handled missing values, standardized text labels, and removed unusable columns.
* Created simple analysis flags such as `conversion_target` (Yes/No) and `high_budget` (> ₹2.5 Cr).

### Step 2: Statistical Analysis in Python
* **Descriptive Statistics:** Calculated averages and medians (Average Budget: **₹2.40 Cr**, Median Budget: **₹1.99 Cr**).
* **Conversion Probabilities:** Compared conversion percentages across lead sources, age groups, budgets, and employment types.
* **Hypothesis Testing (`α = 0.05`):** Used **Chi-Square**, **t-test**, and **ANOVA** to test whether differences were statistically significant or just random chance.
* **Correlation Analysis:** Checked the relationship between budget size and conversion (`r = 0.16`).

### Tools Used
* **Python:** `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`
* **Notebook & Slides:** `Stats_Project_Final_1_code.ipynb`, `Predicting Customer Conversion in Real Estate (Stats Project).pptx`

---

## 3. Results & Solution

### Key Findings
* **Referrals Convert Best:** **Referrals** converted at **63.6%**, compared to **15.1%** from Digital Ads and **12.0%** from Hoardings.
* **Higher Budget = Higher Conversion:** Customers with budgets **> ₹2.5 Cr** converted at **38.2%**, compared to **14.7%** for lower budgets.
* **Statistically Significant Factors:** Lead **Source** (`p < 0.05`) and **Budget** (`p < 0.05`) had a statistically significant effect on conversion, whereas Age Group (`p = 0.41`) and Employment Type (`p = 0.67`) were not statistically significant in this dataset.
* **Top Customer Profiles:** Buyers aged **36–45** (**27.1%**), **Professionals** (**26.6%**), and customers looking for **4 BHK** properties showed slightly higher conversion rates.

### Visual Dashboards from the Notebook

**Descriptive Statistics & Overall Conversion**
![Descriptive Statistics Dashboard](assets/descriptive_statistics_dashboard.png)

**Conversion Rates by Segment**
![Probability Analysis Dashboard](assets/probability_analysis_dashboard.png)

### Practical Recommendations
1. Follow up fastest on **Referral** leads since they convert at the highest rate (63.6%).
2. Prioritize walk-ins with budgets **above ₹2.5 Cr**, where conversion jumps to 38.2%.
3. Record lead source and budget consistently in sales logs to help teams focus on serious buyers.
