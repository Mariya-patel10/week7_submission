# Week 7 Project Documentation
# Statistical Business Analysis — Complete Guide

**Submitted by:** Mariya Patel
**Date:** 24 May 2026
**Internship Program:** Python Data Analysis — Week 7

---

## Table of Contents

1. Project Overview
2. Setup Instructions
3. Code Structure
4. Technical Details
5. Statistical Analysis Methodology
6. Results & Findings
7. Business Insights & Recommendations
8. Testing Evidence

---

## 1. Project Overview

### Description

This project conducts a comprehensive statistical analysis on business sales and customer churn data. The goal was to move beyond descriptive summaries and apply rigorous inferential statistics — including hypothesis tests, correlation analysis, confidence intervals, and linear regression — to answer real business questions with statistical confidence.

### Objectives

- Calculate all descriptive statistics (mean, median, mode, standard deviation)
- Analyze data distributions using histograms
- Perform 3 hypothesis tests (2 t-tests + 1 ANOVA) plus a bonus churn t-test
- Build a Pearson correlation heatmap across all business metrics
- Calculate 95% confidence intervals for revenue, marketing spend, and profit
- Perform linear regression: marketing spend → total sales
- Translate statistical findings into actionable business recommendations

### Datasets Used

| File | Description | Rows | Columns |
|------|-------------|------|---------|
| business_data.csv | Enriched sales data with marketing & profit | 100 | 10 |
| customer_churn.csv | Customer churn and billing data | 100 | 9 |

**business_data.csv columns:** Date, Product, Region, Quantity, Price, Total_Sales, Marketing_Spend, Profit, Customer_Satisfaction, Discount_Percent

---

## 2. Setup Instructions

### Requirements

- Python 3.x
- VS Code with Jupyter extension
- Libraries: pandas, matplotlib, seaborn, scipy, statsmodels, jupyter

### Installation Steps

**Step 1:** Open the project folder in VS Code:
```
File → Open Folder → select week7_project folder
```

**Step 2:** Open terminal (Ctrl + `) and install libraries:
```
pip install -r requirements.txt
```

**Step 3:** Open `statistical_analysis.ipynb` in VS Code

**Step 4:** Select Python kernel (top right → "Select Kernel" → Python 3.x)

**Step 5:** Click **Run All** (▶▶) to execute all 11 steps

### requirements.txt
```
pandas
matplotlib
seaborn
scipy
statsmodels
jupyter
```

---

## 3. Code Structure

### File Hierarchy

```
week7_project/
├── statistical_analysis.ipynb   ← Main Jupyter Notebook (11 steps)
├── business_data.csv            ← Enriched sales + marketing dataset
├── customer_churn.csv           ← Customer churn and billing data
├── hypothesis_tests_results.txt ← Detailed hypothesis test results
├── requirements.txt             ← Python dependencies
└── screenshot.png               ← Notebook output screenshot
```

### Notebook Structure (11 Steps)

| Step | Title | What it Does |
|------|-------|--------------|
| 1 | Import & Load | Load both CSVs, inspect shape and columns |
| 2 | Descriptive Statistics | Mean, median, mode, std dev for all key metrics |
| 3 | Distribution Histograms | Visualize distribution of sales and monthly charges |
| 4 | Confidence Intervals | 95% CI for Sales, Marketing Spend, Profit |
| 5 | Correlation Heatmap | Pearson correlation matrix with seaborn heatmap |
| 6 | Hypothesis Test 1 | t-test: Laptop vs Phone revenue |
| 7 | Hypothesis Test 2 | t-test: North vs South regional revenue |
| 8 | Hypothesis Test 3 | ANOVA: Revenue across all 5 products |
| 9 | Regression Analysis | Linear regression: Marketing Spend → Total Sales |
| 10 | Churn Analysis | Bonus t-test: Churned vs retained monthly charges |
| 11 | Summary Report | All key statistical results in one output |

---

## 4. Technical Details

### Libraries Used

| Library | Purpose |
|---------|---------|
| pandas | Data loading and manipulation |
| numpy | Numerical operations, regression line generation |
| matplotlib | Histograms, scatter plots, regression chart |
| seaborn | Correlation heatmap |
| scipy.stats | t-tests, ANOVA, Pearson correlation, confidence intervals, linear regression |
| warnings | Suppress non-critical warnings |

### Key Statistical Functions

| Function | From | Used For |
|----------|------|---------|
| `stats.ttest_ind()` | scipy.stats | Compare means of two independent groups |
| `stats.f_oneway()` | scipy.stats | Compare means of 3+ groups (ANOVA) |
| `stats.pearsonr()` | scipy.stats | Pearson correlation + p-value |
| `stats.t.interval()` | scipy.stats | Calculate confidence interval |
| `stats.sem()` | scipy.stats | Standard error of the mean |
| `stats.linregress()` | scipy.stats | Linear regression (slope, intercept, R², p-value) |
| `df.corr()` | pandas | Full correlation matrix |
| `df.describe()` | pandas | Full descriptive statistics summary |
| `sns.heatmap()` | seaborn | Annotated correlation heatmap |

### Confidence Interval Formula

For a 95% CI using t-distribution:

  CI = Mean ± t*(α/2, df=n-1) × (std / √n)

Where t* is the critical t-value for 95% confidence, and SE = std / √n (standard error).

### Regression Model

Model: Total_Sales = slope × Marketing_Spend + intercept

- Slope = 7.7170 → Each Rs.1 increase in marketing spend → Rs.7.72 increase in sales
- R² = 0.8440 → 84.4% of sales variance explained by marketing spend
- p-value = 0.000000 → Highly significant relationship

---

## 5. Statistical Analysis Methodology

### Hypothesis Testing Framework

All 3 hypothesis tests follow this structure:

1. **Formulate H0 and H1** — define the null and alternative hypotheses
2. **Set alpha = 0.05** — 5% significance level (95% confidence)
3. **Run the test** — t-test for 2 groups, ANOVA for 3+ groups
4. **Interpret p-value:**
   - p < 0.05 → Reject H0 → Statistically significant difference
   - p ≥ 0.05 → Fail to reject H0 → No significant difference

### Why These Tests?

| Test | When to Use | Used Here For |
|------|------------|---------------|
| Independent t-test | Compare 2 group means | Product revenue, regional revenue |
| One-way ANOVA | Compare 3+ group means | All 5 products at once |
| Pearson Correlation | Linear relationship between 2 numeric variables | Marketing spend vs sales |
| Linear Regression | Predict one variable from another | Sales from marketing spend |

---

## 6. Results & Findings

### Descriptive Statistics

| Metric | Mean | Median | Std Dev | Min | Max |
|--------|------|--------|---------|-----|-----|
| Total Sales | Rs.1,23,650 | Rs.97,956 | Rs.1,00,161 | Rs.6,540 | Rs.4,81,600 |
| Marketing Spend | Rs.14,699 | Rs.11,793 | Rs.12,134 | Rs.704 | Rs.57,792 |
| Profit | Rs.37,459 | Rs.29,919 | Rs.30,440 | Rs.1,308 | Rs.1,58,928 |
| Customer Satisfaction | 6.62 | 7.0 | 2.22 | 3 | 10 |

### Confidence Intervals (95%)

| Metric | Mean | Margin | Lower | Upper |
|--------|------|--------|-------|-------|
| Total Sales | Rs.1,23,650 | ±Rs.19,874 | Rs.1,03,776 | Rs.1,43,525 |
| Marketing Spend | Rs.14,699 | ±Rs.2,411 | Rs.12,288 | Rs.17,110 |
| Profit | Rs.37,459 | ±Rs.6,039 | Rs.31,420 | Rs.43,498 |

### Correlation Results

| Variable Pair | r (Pearson) | p-value | Interpretation |
|--------------|-------------|---------|----------------|
| Marketing Spend vs Sales | 0.9187 | 0.0000 | Strong positive — SIGNIFICANT |
| Discount % vs Sales | 0.1193 | 0.2371 | Weak — NOT SIGNIFICANT |
| Satisfaction vs Sales | 0.0480 | 0.6351 | Very weak — NOT SIGNIFICANT |

### Hypothesis Test Results

| Test | Groups | t / F | p-value | Result |
|------|--------|-------|---------|--------|
| t-test 1 | Laptop vs Phone | t = 0.5606 | 0.5781 | NOT significant |
| t-test 2 | North vs South | t = 0.1303 | 0.8968 | NOT significant |
| ANOVA | All 5 Products | F = 2.0508 | 0.0934 | NOT significant |
| Bonus t-test | Churned vs Retained (charges) | t = 2.6078 | 0.0105 | ✓ SIGNIFICANT |

### Regression Summary

- **Model:** Total_Sales = 7.717 × Marketing_Spend + 6,706.55
- **R² = 0.844** — marketing spend explains 84.4% of sales variation
- **p-value < 0.001** — highly significant relationship
- **Interpretation:** For every Rs.1 increase in marketing spend, total sales increase by approximately Rs.7.72

---

## 7. Business Insights & Recommendations

**1. Increase Marketing Budget**
Marketing spend has a 0.92 Pearson correlation with sales (R² = 0.844). Every Rs.1 invested in marketing generates Rs.7.72 in sales. This is the single most actionable lever for revenue growth.

**2. No Product or Region Dominates Statistically**
All 3 product/region tests were non-significant (p > 0.05), meaning no single product or region is statistically outperforming others. Focus on even distribution of inventory and resources rather than over-investing in one area.

**3. Reduce Churn Through Pricing Strategy**
Churned customers pay significantly higher monthly charges (p = 0.0105). Consider tiered pricing plans or loyalty discounts for high-billing customers to reduce churn before it happens.

**4. Customer Satisfaction Doesn't Affect Sales Here**
No correlation found between satisfaction scores and sales (r = 0.048). Sales are driven primarily by marketing and pricing, not satisfaction ratings — suggesting the satisfaction scoring mechanism may need review.

---

## 8. Testing Evidence

| Test | What Was Checked | Expected | Actual | Status |
|------|-----------------|----------|--------|--------|
| Load business_data | (100, 10) shape | (100, 10) | (100, 10) | ✅ PASS |
| Load customer_churn | (100, 9) shape | (100, 9) | (100, 9) | ✅ PASS |
| Descriptive stats | Mean sales ~1.23L | ~1.23L | 1,23,650 | ✅ PASS |
| CI calculation | 95% CI for sales | has lower/upper | 1,03,776–1,43,525 | ✅ PASS |
| Correlation (mkt-sales) | r close to 1 | > 0.9 | 0.9187 | ✅ PASS |
| t-test 1 | Laptop vs Phone | p-value returned | 0.5781 | ✅ PASS |
| t-test 2 | North vs South | p-value returned | 0.8968 | ✅ PASS |
| ANOVA | All products | F and p returned | F=2.05, p=0.093 | ✅ PASS |
| Regression R² | High R² expected | > 0.8 | 0.844 | ✅ PASS |
| Churn t-test | Significant diff | p < 0.05 | 0.0105 | ✅ PASS |

---

*Project submitted as part of Python Internship — Week 7 Assignment*
