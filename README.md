# Coffee-Sales-EDA-project
## Project Overview
A comprehensive exploratory data analysis (EDA) of coffee shop sales data covering payment methods, customer behavior, product performance, and temporal trends. This project consolidates two datasets and performs both univariate and bivariate analysis to extract actionable business insights.

## Dataset
### Resource: https://www.kaggle.com/datasets/ihelon/coffee-sales/data
### Key Features:
Transaction timestamp (date, hour)\
Payment information (cash_type, card ID)\
Product details (coffee_name, price/money)\
Customer identifier (card for repeat tracking)

## Project Workflow
### Phase 1: Data Preparation & Cleaning

#### Data Loading & Inspection

Imported two independent CSV datasets\
Examined shape, data types, and first 5 rows for each dataset\
Checked for null values and duplicate records

#### Data Quality Checks

df1: Identified NULL values in `'card'` column
Analysis: NULL card values correlated with cash payments
Decision: Retained `NULL` values (classified as `"No_Card"`) since they represent valid cash transactions
df2: Detected duplicate rows
Removed duplicates keeping first occurrence

#### Data Integration

Concatenated df1 and df2 into unified dataset
Cross-checked for duplicates between datasets using key columns: `date`, `datetime`, `cash_type`, `money`, `coffee_name`
Final cleaned dataset ready for analysis
### Phase 2: Feature Engineering

#### Temporal Feature Extraction

Converted datetime column to proper datetime format
Engineered new features:
year, month, day, hour\
day_name (Monday-Sunday)\
is_weekend (True/False)\
week (ISO calendar week number)\
day_of_week (0-6)\
quarter (Q1-Q4)\
time_period

#### Column Classification

Categorized columns by type for targeted EDA:\
Numerical: money, hour, day, month, etc.\
Categorical: coffee_name, cash_type, day_name, card\
Temporal: year, month, week, quarter, day_of_week
### Phase 3: Exploratory Data Analysis (EDA)
#### Univariate Analysis

- 1. Payment Method Analysis (cash_type)

Distribution of payment types (Cash vs Card)\
Finding: Card payments dominate at 95.71%, cash only 4.29%\
Visualization: Pie chart\
Business Impact: Affirms credit card infrastructure readiness

- 2. Repeat Customer Analysis (card column)

Identified unique card holders (regular customers)
Calculated repeat purchase rate:\
Customers with ≥2 transactions: 41.41% of customer base\
Transactions from repeat customers: 78.26% of total volume\
Key Insight: Regular customers drive majority of revenue despite being minority of customer base\
Business Action: Retention programs critical for revenue stability

- 3. Coffee Type Popularity Analysis

Ranked all 25+ coffee types by sales frequency\
Top Performer: Americano with Milk\
Low Performers: Caramel, Caramel Whiskey, and 15+ niche items (<5 units/day)\
Visualization: Pie chart (major items >5%, others grouped as "Other")\
Business Implication: Inventory optimization opportunity

- 4. Outlier Detection & Price Consistency

Applied IQR (Interquartile Range) method on sales amount\
Money Outliers: Identified extreme transactions\
Price Consistency Check: Verified if each coffee type has consistent pricing\
Some products show price variation across dates\
Tea Product Finding: Priced at 15 TL, below lower bound 16.16 TL\
Decision: Retained as valid data (intentional pricing strategy, not data error)\
Visualization: Box plots

- 5. Revenue Analysis by Coffee Type

Aggregated total revenue by coffee type\
Visualization: Bar chart ranking top 10 revenue generators\
Finding: Top products (Americano variants) generate disproportionate revenue

- 6. Statistical Summary

Calculated descriptive statistics for sales amount:\
Mean, Median, Min, Max, Standard Deviation\
Histograms with KDE (Kernel Density Estimation) for distribution visualization

- 7. Date-Based Trend Analysis

Daily Trend: Frequency of sales by calendar date\
Weekly Trend: Aggregated sales by week (52 weeks in year)\
Monthly Trend: Aggregated sales by month (12 months)\
Visualizations: Line plots and histograms\
Findings: Seasonal patterns and consistent sales rhythm

#### Bivariate Analysis

- 1. Money vs Hour (Temporal-Behavioral Analysis)

Questions Asked:\
What time do people shop the most?\
What time do people spend the most money?\
Finding: Afternoon period shows peak activity (both transaction count and revenue)\
Visualization: Aggregated sales by hour, visualized with line plots

- 2. Coffee Type vs Day of Week (Product-Temporal Analysis)

Cross-tabulation: 25+ coffee types × 7 days of week
Key Findings:
Americano with Milk: Consistent strong sales across entire workweek\
Weekday Concentration: Monday and Tuesday drive highest transaction volume\
Day Pattern: Weekend (Friday-Sunday) show increased sales vs weekdays (Mon-Thu)\
Niche Products: Low-volume items show minimal variation across days\
Visualization: Heatmap (color intensity represents sales frequency)\
Business Application: Guides staffing schedules and inventory procurement timing
