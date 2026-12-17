# Marketing A/B Test Analysis: Ad vs. PSA

## Project Overview
This project evaluates whether an online ad campaign actually causes more people to buy.
Most users were shown a real **ad**, while a control group was shown a **public service announcement (PSA)** in the same ad slots. Comparing the two groups shows the ad's true effect on conversions.

- **Goal:** Measure the ad's impact on conversion rate and find when the ad works best.
- **Data:** Marketing A/B testing dataset ([Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing), 588,101 records × 7 features).
- **Tools & Libraries:** Python (pandas, seaborn, matplotlib, scipy, statsmodels), Jupyter Notebook.

---

## Analysis Workflow

### 1. Data Import & Overview
- Loaded dataset with features: user id, test group (ad / psa), converted, total ads, most ads day, most ads hour.
- Confirmed no missing values and no duplicate users.
- Split: **96% ad group (564,577 users)** vs **4% PSA group (23,524 users)**.
- Both groups saw a similar number of ads (about 25 on average), so the groups are comparable.

### 2. Exploratory Data Analysis (EDA)
- **Conversion Rate by Test Group:**
  Compared the overall conversion rate of the ad and PSA groups.
- **Conversion by Number of Ads Seen:**
  Analyzed how conversion changes as users see more ads, and where the gap between groups is largest.
- **Conversion by Day and Hour:**
  Compared ad vs PSA performance across days of the week and hours of the day.

### 3. Statistical Validation
- **Z-test (one-sided):** The ad group converts significantly better than the PSA group (z = 7.37, **p < 0.0001**).
- **Chi-Square Test:** Gives the same result (χ² = 54.0, **p < 0.0001**).
- **Lift & Confidence Interval:**
  - Ad: **2.55%** vs PSA: **1.79%**
  - Absolute lift: **+0.77 percentage points** (95% CI: 0.59 to 0.94)
  - Relative lift: **+43%**

➡️ **The ad has a real, statistically significant positive effect on conversions.**

### 4. Business Impact
- **Extra conversions caused by the ad:** about **4,343**
- **Conversions that would have happened anyway:** about **10,080**
- Only about **30%** of the ad group's 14,423 conversions were caused by the ad.

---

## Key Insights
- **Ad Effectiveness:** The ad lifts conversions by **43%** compared to the PSA.
- **Incremental Impact:** Most ad-group conversions (about 70%) would have happened without the ad, so campaigns should be judged by **extra conversions**, not total conversions.
- **Ad Frequency:** There's almost no lift for users who saw 20 or fewer ads. The biggest lift is at **50-200 ads**, and the gap closes above 200 ads (the PSA sample there is small, so this needs further testing).
- **Timing:** The ad's advantage is largest on **Monday and Tuesday** and smallest on Thursday. Conversions peak around **4 PM and 8 PM**.

---

## Recommendation
Keep running the ad campaign, but spend smarter:
- Focus on highly engaged users, where the ad shows the biggest lift.
- Test a frequency cap of about 200 ads per user to cut impressions that may not add conversions.
- Test shifting more budget toward Monday and Tuesday.
- Measure success by incremental (extra) conversions, not total conversions.

> Note: ad exposure, day and hour were not randomly assigned, so these patterns should be confirmed with follow-up A/B tests before changing the budget.

---

## Key Visualizations

### Ad Effectiveness
<img src="./images/conversion_rate_by_group.png" width="48%"> <img src="./images/conversion_by_ads_seen.png" width="48%">

### Timing
<img src="./images/conversion_by_day.png" width="48%"> <img src="./images/conversion_by_hour.png" width="48%">

---
