# beauty-wellness-eda-week4

**Submitted By:** Vaibhav Pratap Singh  
**Institution:** Institute of Engineering and Technology (IET), Dr. RML Avadh University, Ayodhya  
**Track:** Data Science Internship — Beauty & Wellness Track (Week 4)  
**Google Colab Notebook:** [Open in Google Colab](PASTE_YOUR_COLAB_LINK_HERE)

## Project Overview
Continuing from the Week 3 cleaned D2C skincare dataset (**2,500 transactions**, **37.68%** overall 90-day retention rate), this project performs a four-layer Exploratory Data Analysis (EDA), formal hypothesis testing with `SciPy`, and domain-driven feature engineering to uncover hidden customer retention drivers and improve predictive modeling accuracy.

## Key EDA Findings (Verified with SciPy)
* **Fragrance × Sensitive Skin Subgroup Paradox:** At the aggregate level, fragrance appears to have no effect on retention (**37.6%** fragrance-free vs. **37.8%** fragranced, *p* = 0.9739). Stratifying by skin type exposes a severe hidden drop: while non-sensitive buyers slightly favor fragranced SKUs (**37.3% → 41.6%**), Sensitive-skin retention collapses from **39.8% down to 7.1%** (χ² = 33.42, *p* = 7.41e-9).
* **Product Rating Signal:** Retained buyers average **4.32 stars** vs. **3.99 stars** for churned buyers (Mann-Whitney U *p* = 2.81e-24).
* **Onboarding Quiz Intent:** Shoppers who completed the skin-type quiz retain at **38.5%** compared to **30.0%** for those who skipped it (*p* = 0.012).
* **Category Stickiness:** Treatment categories lead retention (**Serum: 41.0%**, **Sunscreen: 40.2%**) over commodity steps (**Cleanser: 33.3%**, **Toner: 33.2%**).

## Engineered Domain Features
1. `fragrance_x_sensitive` — Flags high irritation-churn risk for Sensitive-skin buyers purchasing fragranced products.
2. `replenishment_urgency_ratio` & `in_replenish_window` — Estimates bottle consumption timing (`days_since_first_order / expected_lifespan_days`); buyers inside the **0.75–1.35** window retain at **49.5%** vs. **31.6%** outside.
3. `engagement_score` — Composite 0–3 loyalty index (quiz completion + review + rating ≥ 4) producing a monotonic **6.5× lift** (**7.1%** at Score 0 → **46.5%** at Score 3).
4. `price_per_ml_rel_z`, `active_low_rating_risk`, cyclical `month_sin` / `month_cos`, `order_value_log`, and `is_minimalist_formula`.

## Model Performance Lift (500 Unseen Test Buyers)

| Model | Feature Set | Accuracy | F1-Score | ROC-AUC |
| :--- | :--- | :---: | :---: | :---: |
| **Logistic Regression** | Baseline (13 raw cols) | 66.80% | 0.4503 | 0.6701 |
| **Logistic Regression** | **With Engineered Features** | **67.20% (+0.4%)** | **0.4843 (+7.6%)** | **0.6808 (+0.011)** |
| **Gradient Boosting** | Baseline (13 raw cols) | 63.60% | 0.3851 | 0.6545 |
| **Gradient Boosting** | **With Engineered Features** | **66.20% (+2.6%)** | **0.4702 (+22.1%)** | **0.6646 (+0.010)** |

## Business Impact Scenario
* **Personalized Bottle-Lifespan Reminders:** Triggering reorder nudges at `replenishment_urgency_ratio = 0.75` instead of generic Day-30 blasts can generate ~**₹32.4 Lakhs/year** in incremental repeat revenue for a 5,000-buyer/month D2C brand.
* **Sensitive-Skin Ingredient Guardrail:** Warning Sensitive-skin shoppers away from fragranced SKUs protects **35–40 high-LTV buyers/month** and reduces 1-star irritation reviews.

## Repository Contents
* `Week4_Beauty_Wellness_EDA_Feature_Engineering.pdf` / `.docx` — Complete report with submission page, 4-layer EDA plan, SciPy tests, 8 engineered features, 3 visual figures, and 90-day roadmap.
* `Week4_Beauty_Wellness_EDA_Feature_Engineering.ipynb` — Runnable Google Colab notebook.
