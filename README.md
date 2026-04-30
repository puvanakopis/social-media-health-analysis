# Social Media Impact on Life – Exploratory Data Analysis

This project analyzes a dataset of student responses to understand how social media usage affects academic performance, sleep quality, mental health, and overall well-being. The analysis includes data cleaning, feature engineering, and several visualizations to uncover patterns and correlations.

## 📌 Project Overview

The goal is to answer questions such as:
- Does daily social media usage correlate with negative overall impact?
- How does usage affect sleep hours and mental health scores?
- Which platforms are associated with positive/negative outcomes?
- Are there differences by gender, academic level, or country?

The analysis uses Python with `pandas`, `matplotlib`, and `seaborn` to process and visualize the data.

## 📊 Dataset Description

The dataset contains **1000+ responses** (original file: `Social_media_impact_on_life.csv`). Key columns after cleaning:

| Column | Description |
|--------|-------------|
| `Usage_Hours` | Avg daily hours on social media |
| `Platform` | Most used platform (e.g., Instagram, TikTok) |
| `Academic_Impact` | Whether social media affects academic performance (Yes/No → 1/0) |
| `Sleep_Hours` | Hours of sleep per night |
| `Mental_Health` | Self‑reported mental health score (0-10) |
| `Overall_Impact` | Perceived overall impact: Negative, Neutral, Positive (mapped to -1, 0, 1) |
| `Gender`, `Age`, `Academic_Level`, `Country` | Demographics |

Derived features:
- `Usage_Category`: Low (<2h), Moderate (2-4h), High (4-6h), Very_High (>6h)
- `Sleep_Category`: Poor (<5h), Average (5-7h), Good (7-9h), Excellent (>9h)
- `Mental_Category`: Low (0-5), Medium (5-7), High (7-10)

## 🛠️ Methodology

1. **Data Loading & Cleaning**
   - Mount Google Drive (if using Colab) and load CSV.
   - Rename columns for clarity.
   - Map categorical variables to numeric forms.
   - Check for missing values (none found).

2. **Feature Engineering**
   - Create bins for usage, sleep, and mental health to form ordered categories.

3. **Visualization**
   - Correlation heatmap
   - Bar plots of impact distribution
   - Boxplots to compare numeric features across impact categories
   - Crosstab bar charts for categorical variables (gender, platform, academic level, categories)

All visualizations are generated automatically by running the script.

## 📈 Key Visualizations (from code)

- **Correlation Heatmap** – Shows relationships between numeric variables.
- **Overall Impact Distribution** – Counts of Negative, Neutral, Positive.
- **Usage Hours vs Impact** – Boxplot: higher usage tends to be associated with negative impact.
- **Sleep Hours vs Impact** – Positive impact correlated with more sleep.
- **Mental Health vs Impact** – Clear separation: positive impact ↔ higher mental health scores.
- **Gender vs Impact** – Bar plot of counts per gender.
- **Platform vs Impact** – Which platforms show more negative/positive responses.
- **Usage / Sleep / Mental Category vs Impact** – Binned comparisons.

## 🔍 Results Summary (Illustrative)

> *Actual results depend on the full dataset, but typical patterns:*
> - **High usage (>6h)** is often linked to **Negative** overall impact, lower mental health scores, and less sleep.
> - **Positive impact** respondents report lower usage, more sleep, and higher mental health scores.
> - Platforms like **Instagram** and **TikTok** tend to show more “Negative” responses, while **LinkedIn** and **YouTube** sometimes show more “Neutral/Positive”.
> - **Gender** and **Academic Level** differences are visible but less pronounced.


## 👤 Author

**Name:** Puvanakopis  
**GitHub:** [@puvanakopis](https://github.com/puvanakopis)  
**LinkedIn:** [Puvanakopis](https://www.linkedin.com/in/puvanakopis/)  
**Email:** puvanakopis@gamil.com
