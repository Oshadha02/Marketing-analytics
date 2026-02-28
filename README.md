# Marketing Analytics — ShopEasy Case Study (SQL + Python + Power BI)

This project analyzes ShopEasy’s marketing performance to understand why **customer engagement** and **conversion rates** declined despite higher marketing spend, and to provide actionable recommendations.

---

## Business Problem

ShopEasy is facing:
- Reduced customer engagement with marketing content
- Decreased conversion rates (fewer visitors become customers)
- Higher marketing expenses with lower ROI
- A need to understand customer feedback (reviews/sentiment) to improve the experience

### KPIs (Target Metrics)
- **Conversion Rate**: % of visitors who purchase  
- **Customer Engagement Rate**: interactions with content (views/clicks/likes/comments)  
- **Average Order Value (AOV)**: average spend per transaction  
- **Customer Feedback Score**: average review rating  

---

## What I Built (Deliverables)

- **SQL analysis & data preparation** (queries + cleaning + joins)
- **Python sentiment enrichment (VADER)** for customer reviews
- **Power BI dashboard** (KPIs + trends + breakdowns)
- **Final presentation** summarizing insights and recommendations

---

## Tools & Technologies

- **SQL Server** (data storage + analysis)
- **Python**: pandas, nltk (VADER), pyodbc, sqlalchemy
- **Power BI** (dashboard)
- **Jupyter Notebook**

---

## Dataset & Sources

This case uses multiple data sources (in SQL Server):
- `customers` + `geography` (customer demographics + location)
- `products` (product details)
- `engagement_data` (views/clicks/likes, content type, campaign info)
- `customer_journey` (funnel stages)
- `customer_reviews` (ratings + review text)

### Customer Reviews + Sentiment (Generated Feature Table)
Using VADER sentiment analysis, I created a sentiment-enriched dataset:

- File: `fact_customer_reviews_with_sentiment.csv`
- Rows: **1,363 reviews**
- Date range: **2023-01-01 → 2025-12-31**
- Avg rating: **3.69 / 5**

**Rating distribution**
- 1★: 80 | 2★: 153 | 3★: 290 | 4★: 431 | 5★: 409

**Sentiment category distribution**
- Positive: 840 (61.63%)
- Negative: 226 (16.58%)
- Mixed Negative: 196 (14.38%)
- Mixed Positive: 86 (6.31%)
- Neutral: 15 (1.10%)

---

## Analysis Workflow

### 1) SQL: Data Exploration + Cleaning + Modeling
File: `MA_analysis.sql`

Key work includes:
- Product price categorization (Low/Medium/High)
- Customer + geography enrichment (joins)
- Review text cleanup (standardizing whitespace)
- Engagement data normalization (content type cleanup, split views/clicks)
- Customer journey duplicate checks (CTE-based)

### 2) Python: Sentiment Enrichment (VADER)
File: `MA_nb.ipynb`

Steps:
- Connect to SQL Server (`PortfolioProject_MarketingAnalytics`)
- Load `customer_reviews`
- Compute **SentimentScore** (compound score)
- Create **SentimentCategory** using *both* score and rating
- Create **SentimentBucket** ranges
- Export final dataset → `fact_customer_reviews_with_sentiment.csv`

### 3) Power BI Dashboard
File: `ma.pbix`

Dashboard includes:
- Conversion performance trends
- Engagement trends (views/clicks/likes + CTR)
- Ratings + sentiment overview
- Breakdowns by content type / product / time

---

## Key Findings (From Dashboard & Presentation)

- **Conversion rate rebounded in December (10.3%)**, after dipping to **5.1% in October**
- **Engagement declined over time** (views drop in later months), while **CTR stayed at ~15.37%**
- **Average rating stayed ~3.7**, but below the target of 4.0 → quality improvements needed

---

## Recommendations

- **Boost conversions**
  - Focus campaigns on high-performing products and seasonal peaks
- **Improve engagement**
  - Refresh content formats (interactive video, user-generated content)
  - Stronger CTA placement (especially Sep–Dec)
- **Raise customer feedback score**
  - Analyze mixed/negative reviews, fix recurring issues, close the loop with customers

---

## Repository Structure

```text
Marketing Analytics/
├─ MA_nb.ipynb                          # Python: sentiment enrichment (VADER)
├─ MA_analysis.sql                      # SQL: cleaning + analysis queries
├─ MarketingAnalytics_bak.bak                      # bak file
├─ fact_customer_reviews_with_sentiment.csv   # Output dataset with sentiment features
├─ ma.pbix                              # Power BI dashboard
├─ Presentation.pptx                    # Final insights + recommendations
└─ README.md

---

## How to Run (Quick Start)

Option A — View Dashboard
1. Open ma.pbix in Power BI Desktop.

Option B — Recreate Sentiment Dataset (Python)
1. Open MA_nb.ipynb
2. Install dependencies: pip install pandas nltk pyodbc sqlalchemy
3. Make sure SQL Server is running and database name matches: PortfolioProject_MarketingAnalytics

Option C — Run SQL Analysis
1. Open MA_analysis.sql in SSMS (SQL Server Management Studio)
2. Run queries section-by-section.

---

## Author
- Oshadha

