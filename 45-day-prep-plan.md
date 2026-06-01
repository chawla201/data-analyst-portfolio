# 45-Day Interview Prep Plan
**Parth Chawla | June 1 – July 15, 2026**
**Target Role:** Mid / Senior Data Analyst — Marketing & Customer Analytics, Bangalore

---

## How to Use This Plan

- **Weekdays (Mon–Fri):** 2 hours of focused study per day
- **Weekends (Sat–Sun):** 4 hours per day
- **Total budget:** 18 hours/week × 6 weeks + 6 hours final 3 days = **114 hours**
- Each week has **one dedicated SQL day** (Wednesday by default) — a full 2-hour block on SQL and BigQuery only
- Keep a **learning log** after every session: 3 bullets — what you learned, what confused you, what to revisit
- Build on GitHub from Day 1 — every notebook, project, and write-up counts as portfolio evidence

---

## Weekly Schedule Pattern

| Day | Hours | Focus |
|-----|-------|-------|
| Monday | 2h | Primary topic |
| Tuesday | 2h | Primary topic |
| **Wednesday** | **2h** | **Dedicated SQL + BigQuery** |
| Thursday | 2h | Primary topic |
| Friday | 2h | Primary topic |
| Saturday | 4h | EDA exercise or project work |
| Sunday | 4h | Weekly review + extended SQL practice or project |

---

## Overview Timeline

| Week | Dates | Theme |
|------|-------|-------|
| Week 1 | Jun 1–7 | NumPy + Descriptive Statistics + Matplotlib + BigQuery Setup |
| Week 2 | Jun 8–14 | Seaborn + Plotly + Probability + SQL: Window Functions + CTEs |
| Week 3 | Jun 15–21 | Pandas Mastery + AI for Data Analysis + SQL: Advanced Patterns |
| Week 4 | Jun 22–28 | Hypothesis Testing + Regression + statsmodels + SQL: Practice |
| Week 5 | Jun 29–Jul 5 | Time-Series + Machine Learning + Causal Inference + Marketing Domain |
| Week 6 | Jul 6–12 | Portfolio Polish + Interview Prep + STAR Stories |
| Days 43–45 | Jul 13–15 | Mock Interviews + Final Polish |

---

## Environment Setup (Complete Before June 1)

```bash
conda create -n analytics python=3.11
conda activate analytics

pip install numpy pandas scipy statsmodels scikit-learn xgboost lightgbm shap
pip install matplotlib seaborn plotly
pip install jupyterlab notebook ipywidgets
pip install google-cloud-bigquery pyarrow db-dtypes
pip install missingno sweetviz ydata-profiling
```

- Sign up for **Google Cloud** (free $300 trial) and create a BigQuery project
- Load `bigquery-public-data.thelook_ecommerce` as your primary SQL dataset (e-commerce orders, users, products)
- Create a GitHub repository: `data-analyst-portfolio`
- Create `learning-log.md` in the repo

---
---

## Week 1: June 1–7
### Theme: NumPy + Descriptive Statistics + Matplotlib + BigQuery Setup

**Total hours this week: 18**
**SQL this week:** Wednesday (2h) — BigQuery setup + basic queries + window functions Part 1

---

### Monday, June 1 — NumPy Foundations *(2 hours)*

**Hour 1 — The NumPy array**
- Why NumPy: vectorised C operations vs. Python loops — the performance difference is 10–100×
- `np.array()`, `np.zeros()`, `np.ones()`, `np.arange()`, `np.linspace()`
- Array shapes: `ndarray.shape`, `reshape()`, `.T` (transpose)
- dtypes: `int32`, `float64`, `bool` — why they matter for memory

**Hour 2 — Indexing, slicing, and operations**
- 1D and 2D indexing; boolean indexing: `arr[arr > 5]`
- `np.where(condition, val_if_true, val_if_false)` — the NumPy IF statement; memorise this
- Arithmetic: element-wise `+`, `-`, `*`, `/`, `**`; broadcasting rules
- Practice: create a 100×4 matrix of random integers. Normalise each column to 0–1 range using broadcasting alone (no loops).

**Resource:** numpy.org/doc/stable/user/quickstart.html

---

### Tuesday, June 2 — NumPy Statistical Functions + Random *(2 hours)*

**Hour 1 — Statistical functions**
- `np.mean()`, `np.median()`, `np.std()`, `np.var()` — note the `ddof` parameter (use `ddof=1` for sample std)
- `np.percentile()`, `np.quantile()` — computing quartiles
- `np.corrcoef()` — Pearson correlation matrix
- `np.sort()`, `np.argsort()` — sorting and rank ordering
- `np.cumsum()`, `np.diff()` — for running totals and period changes

**Hour 2 — Random module + simulation**
- `np.random.seed()` — why reproducibility matters
- `np.random.normal()`, `np.random.uniform()`, `np.random.binomial()`, `np.random.poisson()`
- Simulation exercise: generate 10,000 samples from N(50, 10). Verify the empirical rule — compute what % of values fall within 1, 2, and 3 standard deviations of the mean. Should be ~68%, ~95%, ~99.7%.
- Brief intro to linear algebra relevance: β = (XᵀX)⁻¹Xᵀy — this is what OLS regression is doing under the hood; `np.linalg.inv()`, `np.dot()` exist for this purpose (no need to practice now, just be aware)

---

### Wednesday, June 3 — SQL Day: BigQuery Setup + Basic Queries + Window Functions Part 1 *(2 hours)*

**Hour 1 — BigQuery setup and basic SQL**
- Sign in to console.cloud.google.com → BigQuery → Add Data → Public Datasets → search "thelook_ecommerce"
- Explore the dataset: `orders`, `order_items`, `users`, `products`, `inventory_items` tables
- Run the following 5 queries and understand each result:
  ```sql
  -- 1. Total orders by status
  SELECT status, COUNT(*) AS order_count
  FROM `bigquery-public-data.thelook_ecommerce.orders`
  GROUP BY status ORDER BY order_count DESC;

  -- 2. Monthly revenue trend
  SELECT DATE_TRUNC(created_at, MONTH) AS month,
         ROUND(SUM(sale_price), 2) AS revenue
  FROM `bigquery-public-data.thelook_ecommerce.order_items`
  GROUP BY month ORDER BY month;

  -- 3. Top 10 products by revenue
  SELECT p.name, ROUND(SUM(oi.sale_price), 2) AS revenue
  FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
  JOIN `bigquery-public-data.thelook_ecommerce.products` p ON oi.product_id = p.id
  GROUP BY p.name ORDER BY revenue DESC LIMIT 10;

  -- 4. Average order value by user gender
  SELECT u.gender, ROUND(AVG(o.num_of_item * oi.sale_price), 2) AS avg_order_value
  FROM `bigquery-public-data.thelook_ecommerce.orders` o
  JOIN `bigquery-public-data.thelook_ecommerce.order_items` oi ON o.order_id = oi.order_id
  JOIN `bigquery-public-data.thelook_ecommerce.users` u ON o.user_id = u.id
  GROUP BY u.gender;

  -- 5. Customer purchase frequency distribution
  SELECT num_orders, COUNT(*) AS customer_count
  FROM (SELECT user_id, COUNT(DISTINCT order_id) AS num_orders
        FROM `bigquery-public-data.thelook_ecommerce.orders` GROUP BY user_id)
  GROUP BY num_orders ORDER BY num_orders;
  ```

**Hour 2 — Window Functions Part 1: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD**
- Understand the `OVER (PARTITION BY ... ORDER BY ...)` syntax — this is the key pattern
- `ROW_NUMBER()`: assigns a unique sequential number within each partition
- `RANK()` vs `DENSE_RANK()`: how they differ when values tie
- `LAG(col, n)` and `LEAD(col, n)`: access previous/next row values — critical for period-over-period calculations
- Practice queries:
  ```sql
  -- Rank products by revenue within each category
  SELECT category, name, revenue,
         RANK() OVER (PARTITION BY category ORDER BY revenue DESC) AS rank_in_category
  FROM (SELECT p.category, p.name, SUM(oi.sale_price) AS revenue
        FROM ... GROUP BY p.category, p.name);

  -- Month-over-month revenue change using LAG
  SELECT month, revenue,
         LAG(revenue) OVER (ORDER BY month) AS prev_month_revenue,
         ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) /
               LAG(revenue) OVER (ORDER BY month) * 100, 1) AS pct_change
  FROM (SELECT DATE_TRUNC(created_at, MONTH) AS month, SUM(sale_price) AS revenue
        FROM ... GROUP BY month);
  ```

---

### Thursday, June 4 — Descriptive Statistics *(2 hours)*

**Hour 1 — Measures of central tendency and spread**
- Mean, median, mode — when to use each; why mean alone is misleading for skewed data
- Variance, standard deviation, IQR — know the formulas and compute in NumPy
- MAD (Median Absolute Deviation) — most robust measure of spread
- Range (fragile) vs. IQR (robust to outliers)
- `np.mean()`, `np.median()`, `np.std(ddof=1)`, `np.percentile(arr, [25, 50, 75])`

**Hour 2 — Shape and outliers**
- Skewness: right-skewed (mean > median, long right tail), left-skewed (mean < median). Compute with `scipy.stats.skew()`
- Kurtosis: heavy tails (leptokurtic) vs. light tails (platykurtic). `scipy.stats.kurtosis()`
- Why shape matters: most statistical tests assume normality — skewness tells you whether those tests are valid
- Outlier detection:
  - Z-score method: flag values more than 3 std devs from mean
  - IQR method: flag values below Q1 − 1.5×IQR or above Q3 + 1.5×IQR
  - Both in NumPy/Pandas; IQR method is more robust
- Practice: load the Online Retail II dataset (Kaggle). For the `Quantity` and `Price` columns, compute all descriptive statistics and flag outliers using both methods.

---

### Friday, June 5 — Matplotlib Foundations *(2 hours)*

**Hour 1 — The Object-Oriented API (the right way to use Matplotlib)**
- Always use `fig, ax = plt.subplots()` — never `plt.plot()` alone on production code
- `Figure`: the entire canvas. `Axes`: a single plot. One figure can have many axes.
- `ax.set_title()`, `ax.set_xlabel()`, `ax.set_ylabel()`, `ax.legend()`, `ax.set_xlim()`, `ax.set_ylim()`
- `fig.savefig('chart.png', dpi=150, bbox_inches='tight')`
- `plt.style.use('seaborn-v0_8')` — set a clean default style
- Build from scratch: `ax.plot()` (line), `ax.bar()` (bar), `ax.scatter()` (scatter) — each with proper labels

**Hour 2 — Histograms, boxplots, and subplots**
- `ax.hist(data, bins=30, density=False, cumulative=False)` — understand what each parameter does
- `ax.boxplot(data)` — know what median line, IQR box, whiskers, and outlier dots each represent
- `plt.subplots(2, 2)` — 2×2 grid; `plt.tight_layout()` to prevent overlap
- `ax.twinx()` — dual y-axis (e.g., revenue bars + growth rate line)
- Practice: 2×2 subplot figure showing (1) daily revenue line chart, (2) revenue by category bar chart, (3) scatter of revenue vs. orders, (4) histogram of order values. Use Online Retail II data.

---

### Saturday, June 6 — Matplotlib Advanced + Visual Polishing *(4 hours)*

**Hours 1–2: Advanced Matplotlib**
- Colour maps: `viridis`, `coolwarm`, `RdYlGn` — sequential vs. diverging; when to use each
- Date formatting: `matplotlib.dates.DateFormatter('%b %Y')`, `AutoDateLocator`
- Annotations: `ax.annotate('Peak', xy=(date, value), xytext=(...), arrowprops=dict(...))`
- Reference lines: `ax.axhline(y=mean_val, linestyle='--', color='red', label='Mean')`
- `ax.fill_between()` for shaded regions (confidence bands, ranges)
- Log scale: `ax.set_yscale('log')` — when data spans several orders of magnitude

**Hours 3–4: Visualisation practice project**
- Using the Online Retail II dataset, build a 4-chart analysis figure:
  1. Daily revenue line chart with 7-day rolling average overlay
  2. Top 10 countries by revenue — horizontal bar chart
  3. Revenue distribution — histogram with KDE overlay using `ax.hist(density=True)` + `scipy.stats.norm.pdf()`
  4. Revenue heatmap by day-of-week × hour-of-day (use `np.histogram2d` + `ax.imshow`)
- Each chart: title, axis labels, annotation of the key insight
- Save as PNG + commit to GitHub

---

### Sunday, June 7 — Weekly Review + SQL: Window Functions Part 2 *(4 hours)*

**Hours 1–2: SQL — Window Functions Part 2 + Running Totals**
- `SUM() OVER (ORDER BY date)` — running total / cumulative sum
- `AVG() OVER (PARTITION BY category ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)` — rolling window average
- `NTILE(4) OVER (ORDER BY revenue)` — divide into quartiles/buckets
- `FIRST_VALUE()`, `LAST_VALUE()` — first/last value in a partition
- Practice:
  ```sql
  -- Cumulative revenue by month
  SELECT month, revenue,
         SUM(revenue) OVER (ORDER BY month) AS cumulative_revenue
  FROM monthly_revenue_cte;

  -- 3-month rolling average revenue
  SELECT month, revenue,
         AVG(revenue) OVER (ORDER BY month
                            ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS rolling_3m_avg
  FROM monthly_revenue_cte;

  -- Rank customers into LTV quartiles
  SELECT user_id, total_revenue,
         NTILE(4) OVER (ORDER BY total_revenue) AS ltv_quartile
  FROM customer_ltv_cte;
  ```

**Hours 3–4: Weekly review**
- [ ] Can you create, index, and operate on NumPy arrays without notes?
- [ ] Can you compute mean, median, std, IQR, skewness, kurtosis in Python?
- [ ] Can you detect outliers using both Z-score and IQR methods?
- [ ] Can you build any core Matplotlib chart using the OO API?
- [ ] Can you write ROW_NUMBER, RANK, LAG, LEAD window functions in BigQuery?
- [ ] Can you write running totals and rolling averages with window functions?
- Revisit anything flagged as confusing in your learning log

---

### Week 1 Milestone
> ✅ NumPy foundations and statistical functions solid. Descriptive statistics vocabulary complete. Matplotlib OO API understood and practised. BigQuery environment live. Window functions Part 1 and Part 2 written from scratch.

---
---

## Week 2: June 8–14
### Theme: Seaborn + Plotly + Probability + SQL: CTEs + Date Functions + Funnel Analysis

**Total hours this week: 18**
**SQL this week:** Wednesday (2h) + Sunday (part of 4h) — CTEs, date functions, funnel analysis, cohort queries, StrataScratch

---

### Monday, June 8 — Seaborn: Distribution + Relational Plots *(2 hours)*

**Hour 1 — Seaborn's data model + distribution plots**
- `sns.set_theme()`, `sns.set_palette()`, `sns.set_context('talk')` — global styling
- `hue`, `size`, `style` parameters — mapping variables to visual attributes
- `sns.histplot(df, x='col', hue='segment', kde=True, bins=30)` — more powerful than matplotlib's hist
- `sns.kdeplot(df, x='col', fill=True)` — kernel density estimate
- `sns.ecdfplot()` — empirical CDF; excellent for comparing two distributions head to head
- Exercise: plot the distribution of order revenue for two customer segments on the same chart using histplot with `hue`. Write one sentence interpreting the overlap.

**Hour 2 — Relational and regression plots**
- `sns.scatterplot(data, x, y, hue, size)` — multi-dimensional scatter
- `sns.lineplot()` — automatically computes confidence intervals across repeated measurements
- `sns.regplot()` — scatter + regression line + confidence band in one call
- `sns.residplot()` — plots regression residuals (you'll use this in Week 4 for diagnostics)
- Exercise: scatter of customer total spend vs. purchase frequency; add regression line via regplot; note whether the relationship looks linear

---

### Tuesday, June 9 — Seaborn: Categorical Plots + Heatmaps + FacetGrid *(2 hours)*

**Hour 1 — Categorical plots**
- `sns.barplot()` — shows mean with 95% CI; use for comparing group averages
- `sns.boxplot()` — distributions across categories; identifies category-level outliers
- `sns.violinplot()` — boxplot + KDE; shows full distribution shape per group (use when n is large enough)
- `sns.countplot()` — frequency of each category level
- When to use which: box for comparing medians and spread; violin for full distribution; bar for comparing means with uncertainty

**Hour 2 — Heatmaps, pairplots, FacetGrid**
- `sns.heatmap(corr, annot=True, cmap='coolwarm', mask=np.triu(np.ones_like(corr, dtype=bool)))` — correlation matrix (lower triangle only)
- `sns.pairplot(df, hue='segment', diag_kind='kde')` — scatter matrix; colour by a variable
- `sns.FacetGrid(df, col='country', col_wrap=4)` — small multiples; same chart for each data subset
  - `.map(sns.histplot, 'revenue')` — apply a chart type to each facet
- Exercise: pairplot of RFM features (Recency, Frequency, Monetary) coloured by customer segment; correlation heatmap of all numeric features in the marketing dataset

---

### Wednesday, June 10 — SQL Day: CTEs + Date Functions + Funnel Analysis *(2 hours)*

**Hour 1 — CTEs (Common Table Expressions)**
- `WITH cte_name AS (SELECT ...)` — the syntax and when to use it vs. subqueries
- Chaining multiple CTEs: `WITH cte1 AS (...), cte2 AS (...) SELECT * FROM cte2`
- Why CTEs: readability, reusability within a query, easier debugging
- Practice:
  ```sql
  -- Find customers who ordered in Q1 but NOT Q2 (basic retention/lapse query)
  WITH q1_customers AS (
    SELECT DISTINCT user_id
    FROM `bigquery-public-data.thelook_ecommerce.orders`
    WHERE DATE_TRUNC(created_at, QUARTER) = '2023-01-01'
  ),
  q2_customers AS (
    SELECT DISTINCT user_id
    FROM `bigquery-public-data.thelook_ecommerce.orders`
    WHERE DATE_TRUNC(created_at, QUARTER) = '2023-04-01'
  )
  SELECT q1.user_id
  FROM q1_customers q1
  LEFT JOIN q2_customers q2 ON q1.user_id = q2.user_id
  WHERE q2.user_id IS NULL;
  ```

**Hour 2 — Date Functions in BigQuery + Funnel Analysis**
- Key BigQuery date functions: `DATE_TRUNC()`, `DATE_DIFF()`, `EXTRACT()`, `DATE_ADD()`, `DATE_SUB()`
- Funnel analysis query — calculate conversion rate at each step:
  ```sql
  -- Given a user_events table (user_id, event_name, event_date)
  SELECT
    COUNT(DISTINCT CASE WHEN event_name = 'home_page' THEN user_id END) AS step1_home,
    COUNT(DISTINCT CASE WHEN event_name = 'product_view' THEN user_id END) AS step2_product,
    COUNT(DISTINCT CASE WHEN event_name = 'add_to_cart' THEN user_id END) AS step3_cart,
    COUNT(DISTINCT CASE WHEN event_name = 'purchase' THEN user_id END) AS step4_purchase,
    ROUND(COUNT(DISTINCT CASE WHEN event_name = 'product_view' THEN user_id END) /
          COUNT(DISTINCT CASE WHEN event_name = 'home_page' THEN user_id END) * 100, 1)
          AS step1_to_2_pct
  FROM user_events_table;
  ```
- Note: this CASE WHEN inside COUNT DISTINCT pattern is one of the most important SQL patterns for marketing analytics — memorise it

---

### Thursday, June 11 — Plotly: Interactive Visualisation *(2 hours)*

**Hour 1 — Plotly Express**
- Why Plotly: hover tooltips, zoom, filter — far more useful for stakeholder presentations than static charts
- `px.line()`, `px.bar()`, `px.scatter()`, `px.histogram()`, `px.box()`, `px.violin()`
- Key parameters: `color`, `size`, `facet_col`, `facet_row`, `hover_data`
- `px.sunburst()` — hierarchical breakdown (category → sub-category → product)
- `px.treemap()` — same use as sunburst, different layout; good for revenue concentration
- `fig.write_html('chart.html')` — save as shareable standalone HTML file
- Exercise: rebuild your Week 1 four-chart analysis using Plotly Express. Observe how hover tooltips add information for free.

**Hour 2 — Plotly Graph Objects + when to use what**
- `go.Figure()`, `go.Scatter()`, `go.Bar()`, `go.Heatmap()`
- `fig.add_trace()` — adding multiple traces on one chart
- `fig.update_layout()`: titles, fonts, margins, legend position
- Dual y-axis: `specs=[[{'secondary_y': True}]]` in `make_subplots()`
- When to use which library:
  - **Matplotlib**: static charts for reports, papers, final presentations
  - **Seaborn**: statistical visualisation during EDA and analysis
  - **Plotly**: any chart the stakeholder will interact with; dashboards; exploratory browsing of data

---

### Friday, June 12 — Probability Foundations *(2 hours)*

**Hour 1 — Bayes, conditional probability, and distributions**
- Conditional probability: P(A|B) = P(A ∩ B) / P(B) — foundational for Bayesian reasoning and model evaluation
- Bayes' theorem: P(A|B) = P(B|A) × P(A) / P(B)
  - Business example: "Given a customer clicked the email (B), what's the probability they purchase (A)?"
  - Practice: 10,000 customers. 20% open email. Of openers, 15% purchase. Of non-openers, 3% purchase. What is P(opened | purchased)?
- Key discrete distributions:
  - **Binomial B(n,p)**: n independent yes/no trials — "How many of 1,000 customers will convert at rate p?"
  - **Poisson(λ)**: count of events in a fixed time window — "How many orders per hour?"
- Key continuous distributions:
  - **Normal N(μ,σ)**: the most important; bell curve
  - **Exponential**: time between events — "Time between purchases"

**Hour 2 — The Normal distribution, CLT, and confidence intervals**
- Z-score: z = (x − μ) / σ. Empirical rule: 68%/95%/99.7% within ±1/2/3σ
- `scipy.stats.norm`: `.pdf()`, `.cdf()`, `.ppf()` (inverse CDF), `.sf()` (survival function)
- **Central Limit Theorem (CLT)**: as sample size increases, the distribution of sample means approaches normal — regardless of the population distribution. This is why t-tests and z-tests work.
- Standard error = σ / √n — the spread of the sampling distribution shrinks as n grows
- Confidence intervals: x̄ ± t × (s/√n). Use `scipy.stats.t.interval(confidence, df, loc, scale)`
- Practice: daily sales have mean ₹45,000 and std ₹8,000. (1) What's the probability of a day exceeding ₹60,000? (2) What daily revenue level is exceeded only 5% of the time?

---

### Saturday, June 13 — EDA Exercise #1: Online Retail II *(4 hours)*

**Dataset:** Online Retail II (Kaggle) — UK-based online retailer, 2009–2011 transactions

**Analytical question: "Who are our customers and what drives their purchase behaviour?"**

**Hour 1 — Data quality audit + descriptive statistics**
- Shape, dtypes, missing value counts and %
- Suspicious values: negative quantities (returns), zero prices, unknown customers — decide how to handle each and document the decision
- Compute descriptive statistics for `Quantity`, `Price`, `Revenue` (Quantity × Price)
- Flag outliers using IQR method — what % of transactions are outliers?

**Hour 2 — Distribution analysis (Matplotlib + Seaborn)**
- `sns.histplot` with KDE for Revenue distribution — is it normal? Compute skewness and kurtosis
- `sns.boxplot` of Revenue by Country (top 10 countries)
- Monthly revenue line chart with 7-day rolling average (Matplotlib OO API)
- Day-of-week revenue bar chart: "Which day generates most revenue?"

**Hour 3 — Customer segmentation (RFM)**
- Calculate Recency (days since last purchase), Frequency (order count), Monetary (total spend) per customer
- Score each 1–5 using `pd.qcut()`
- Seaborn heatmap: count of customers per RFM segment (pivot the RFM scores)
- Plotly scatter: Recency vs. Frequency, sized by Monetary

**Hour 4 — Write-up and commit**
- Write 5 numbered insight statements, each in the format: "Finding: [observation]. Business implication: [what to do]."
- Example: "Finding: 68% of revenue comes from 15% of customers (top Monetary quartile). Implication: retention campaigns should disproportionately target this segment."
- Clean notebook, add README, commit to GitHub

---

### Sunday, June 14 — Weekly Review + SQL: Cohort Retention + StrataScratch *(4 hours)*

**Hours 1–2: SQL — Cohort Retention Query + Complex Queries**
- Cohort retention: for each customer's first-purchase month (cohort), calculate % still active in each subsequent month
  ```sql
  WITH first_purchase AS (
    SELECT user_id, DATE_TRUNC(MIN(created_at), MONTH) AS cohort_month
    FROM `bigquery-public-data.thelook_ecommerce.orders`
    GROUP BY user_id
  ),
  cohort_activity AS (
    SELECT fp.user_id, fp.cohort_month,
           DATE_TRUNC(o.created_at, MONTH) AS activity_month,
           DATE_DIFF(DATE_TRUNC(o.created_at, MONTH), fp.cohort_month, MONTH) AS months_since_acquisition
    FROM first_purchase fp
    JOIN `bigquery-public-data.thelook_ecommerce.orders` o ON fp.user_id = o.user_id
  )
  SELECT cohort_month, months_since_acquisition,
         COUNT(DISTINCT user_id) AS active_users
  FROM cohort_activity
  GROUP BY cohort_month, months_since_acquisition
  ORDER BY cohort_month, months_since_acquisition;
  ```
- 3-month rolling average of daily orders:
  ```sql
  SELECT order_date, daily_orders,
         AVG(daily_orders) OVER (ORDER BY order_date
                                  ROWS BETWEEN 89 PRECEDING AND CURRENT ROW) AS rolling_90d_avg
  FROM daily_order_counts;
  ```

**Hours 3–4: StrataScratch + Weekly review**
- Solve 10 SQL problems on StrataScratch (stratascratch.com) — focus on: GROUP BY + HAVING, window functions, date manipulation
- After each problem, write one line: what SQL pattern does this exercise?
- Weekly review checklist:
  - [ ] Can you build FacetGrid small multiples in Seaborn?
  - [ ] Can you create an interactive Plotly chart and save as HTML?
  - [ ] Can you explain CLT and compute a confidence interval in Python?
  - [ ] Can you write a funnel analysis query using conditional COUNT DISTINCT?
  - [ ] Can you write a cohort retention query using CTEs + DATE_DIFF?
  - [ ] Have you solved 10 StrataScratch problems?

---

### Week 2 Milestone
> ✅ Seaborn and Plotly fluency established. Probability and CLT foundations solid. EDA Exercise #1 published to GitHub. CTEs, date functions, funnel analysis, and cohort queries written in BigQuery. 10 StrataScratch problems solved.

---
---

## Week 3: June 15–21
### Theme: Pandas Mastery + AI for Data Analysis + SQL: Advanced Patterns

**Total hours this week: 18**
**SQL this week:** Wednesday (2h) — advanced joins + the 10 SQL interview patterns; Sunday (part of 4h) — StrataScratch blitz

---

### Monday, June 15 — Pandas: GroupBy + Aggregation *(2 hours)*

**Hour 1 — GroupBy mechanics**
- Split-apply-combine: `df.groupby('col').agg()`
- Multiple aggregations: `df.groupby('col').agg({'revenue': 'sum', 'orders': 'count', 'aov': 'mean'})`
- Named aggregations: `df.groupby('col').agg(total_rev=('price', 'sum'), order_cnt=('order_id', 'count'))`
- `.transform()` vs `.agg()`: `agg` reduces to one row per group; `transform` returns same shape as input
  - Use `transform` to add a group-level stat back to the original DataFrame (e.g., add "category average revenue" as a column alongside each row)

**Hour 2 — Pivot tables + vectorised operations**
- `pd.pivot_table(df, values='revenue', index='country', columns='category', aggfunc='sum', fill_value=0)`
- `pd.crosstab(df['segment'], df['channel'], normalize='index')` — row percentages
- Vectorised operations — hierarchy from fastest to slowest: NumPy ops → Pandas built-ins → `.apply()` → loops
- `np.where(condition, val_true, val_false)`, `np.select([c1, c2], [v1, v2], default=v0)`, `pd.cut()`, `pd.qcut()`
- Practice: create a customer tier column (Platinum/Gold/Silver/Bronze) using `pd.qcut()` on LTV quartiles. Add a "VIP flag" using `np.where()`. No loops.

---

### Tuesday, June 16 — Pandas: Merges + Time-Series Operations *(2 hours)*

**Hour 1 — Merge and join operations**
- `pd.merge(left, right, how='left', on='key')` — inner, left, right, outer; draw a Venn diagram for each
- `merge_asof()` — time-based nearest-match join (e.g., match a transaction to the most recent campaign that preceded it)
- `pd.concat([df1, df2], axis=0)` — stacking rows; `axis=1` for adding columns side by side
- Common pitfall: merge producing unexpected duplicate rows — always check `.shape` before and after
- Practice: simulate a scenario — merge a `customers` table with an `orders` table; find customers with no orders in the last 6 months using a LEFT JOIN + filter

**Hour 2 — Time-series operations**
- `pd.to_datetime()` — parse diverse date formats including ISO, DD/MM/YYYY, epoch
- `.resample('ME').sum()` — monthly totals; `'W'` weekly, `'QE'` quarterly
- `.rolling(window=7).mean()` — 7-day rolling average
- `.shift(1)` — lag by 1 period; essential for MoM / WoW calculations
- `.pct_change()` — period-over-period % change in one call
- Practice: from daily revenue data, compute: 7-day rolling average, 28-day rolling average, MoM % change, and plot all three on one chart

---

### Wednesday, June 18 — SQL Day: Advanced Joins + 10 SQL Interview Patterns *(2 hours)*

**Hour 1 — Advanced joins**
- `SELF JOIN` — joining a table to itself (e.g., find pairs of users who ordered the same product)
- Non-equi joins — `ON a.order_date BETWEEN b.start_date AND b.end_date`
- Anti-join pattern using `LEFT JOIN ... WHERE right.key IS NULL`
- Practice:
  ```sql
  -- Find customers whose most recent order was more than 90 days after their first order
  SELECT user_id,
         MIN(created_at) AS first_order,
         MAX(created_at) AS last_order,
         DATE_DIFF(MAX(created_at), MIN(created_at), DAY) AS days_between
  FROM `bigquery-public-data.thelook_ecommerce.orders`
  GROUP BY user_id
  HAVING DATE_DIFF(MAX(created_at), MIN(created_at), DAY) > 90;
  ```

**Hour 2 — The 10 SQL interview patterns (write each from scratch)**
Write each query in BigQuery. Don't look at solutions until you've tried for at least 5 minutes.
1. **Top N per group** — Top 3 products by revenue within each category (ROW_NUMBER + CTE)
2. **MoM change** — Revenue this month vs. last month using LAG()
3. **Running total** — Cumulative revenue over time using SUM() OVER (ORDER BY date)
4. **Retention query** — Users active in month M who were also active in M-1
5. **Funnel analysis** — Conversion rate at each step (CASE WHEN inside COUNT DISTINCT)
6. **Median** — `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY value)` in BigQuery
7. **Date gaps** — Customers with a gap of >90 days between consecutive orders (LAG + DATE_DIFF)
8. **Duplicate detection** — Rows where [customer_id, date] appears more than once
9. **CASE WHEN segmentation** — Bucket customers into tiers inside a single SELECT
10. **Second purchase date** — For each user, find their 2nd purchase and product (ROW_NUMBER + filter on rank=2)

---

### Thursday, June 18 — AI for Data Analysis *(2 hours)*

**Hour 1 — The right mental model + prompt patterns**
- AI adds value in: code generation, hypothesis generation, interpreting statistical output, writing insight narratives, reviewing code
- AI fails on: knowing your business context, understanding data quality issues in your specific dataset, statistical reasoning (can hallucinate)

Practice these 4 prompt patterns on a real dataset:

1. **Code generation:** "I have a Pandas DataFrame with columns [list columns and dtypes]. Write Python code to [specific transformation]. Use vectorised operations, no loops."
2. **Statistical interpretation:** "I ran an OLS regression in statsmodels. Here is the output: [paste]. Explain the key findings in plain English, including which coefficients are significant and what the R² means."
3. **Hypothesis generation:** "I'm analysing customer churn. I have: days since last order, total orders, AOV, acquisition channel, customer age. What are the 5 most likely predictors of churn based on domain knowledge?"
4. **Insight narrative:** "Here are the results of a customer segmentation [paste cluster means]. Write a 3-paragraph business narrative describing each segment and what marketing action it requires."

**Hour 2 — AI tools for EDA**
- **ydata-profiling**: `ProfileReport(df, title='Report').to_notebook_iframe()` — automated EDA in one line. Run it; read the output; note 5 things you'd have missed manually.
- **Julius AI** (julius.ai): upload a CSV and ask questions in natural language. Try: "What are the top factors correlated with customer revenue?" Compare to your manual findings.
- **AI for SQL**: give Claude a business question and ask it to write BigQuery SQL. Check the output — where does it get the table structure wrong? This builds the habit of validating AI output.

---

### Friday, June 19 — Pandas: String Operations + Categorical Data + Apply *(2 hours)*

**Hour 1 — String operations and categorical data**
- `df[col].str.lower()`, `.str.strip()`, `.str.contains('pattern', regex=True)`, `.str.extract(r'(\d+)')`
- `pd.Categorical` — why categoricals save memory (stores codes internally, not strings)
- `.value_counts(normalize=True)` — frequency table with proportions
- `.cat.codes` — encode categories as integers without `LabelEncoder`
- Practice: in the Online Retail II dataset, clean the `Description` column (lowercase, strip whitespace, remove special characters); convert `Country` to Categorical and check memory before/after

**Hour 2 — Apply and when to use it**
- `.apply(func, axis=0)` on a DataFrame — applies function column-wise; `axis=1` for row-wise
- Use `apply` only when vectorised alternatives don't exist — it's a Python loop under the hood
- Lambda functions with apply: `df.apply(lambda row: row['a'] * row['b'] if row['c'] > 0 else 0, axis=1)`
- Better: replace with `np.where(df['c'] > 0, df['a'] * df['b'], 0)` — 10× faster
- Exercise: profile the runtime of both approaches on 100,000 rows using `%%timeit`. The gap will convince you to avoid `.apply()` on large DataFrames.

---

### Saturday, June 20 — EDA Exercise #2: Marketing Campaign Dataset *(4 hours)*

**Dataset:** Bank Marketing Campaign dataset (UCI / Kaggle) — customer demographics + campaign outcome (did they subscribe?)

**Analytical question: "What customer characteristics predict campaign subscription?"**

**Hour 1 — Data overview + class balance**
- Full data quality audit using ydata-profiling (30 min automated) — read the report, note 3 surprises
- Target variable: `y` (subscribed yes/no) — check class balance (expect ~11% positive — highly imbalanced)
- Compute subscription rate by each categorical feature (job, marital, education, contact method)
- `sns.barplot` of subscription rate by job category — which jobs have highest response?

**Hour 2 — Distribution comparison**
- For each numerical feature (age, balance, duration, campaign, pdays): `sns.histplot(hue='y')` — do distributions differ between subscribers and non-subscribers?
- `sns.violinplot(x='y', y='age')` — compare age distributions
- Point-biserial correlation: `scipy.stats.pointbiserialr(df['age'], df['y_binary'])` — which numeric feature most correlates with subscription?

**Hour 3 — Plotly interactive analysis**
- Plotly scatter: age vs. account balance, coloured by subscription outcome — hover shows job and education
- Plotly sunburst: job → marital → subscribed (hierarchical breakdown of subscriber segments)
- Rebuild the subscription rate by job chart as an interactive Plotly bar chart

**Hour 4 — AI-assisted insight + write-up**
- Prompt Claude with your 5 strongest findings: "Convert these into 5 clear insight statements for a marketing manager. Format: 'Customers who [characteristic] are X% more likely to [outcome]. This means [marketing implication].'"
- Edit and refine the output — make it yours
- Clean the notebook, write the README, commit to GitHub

---

### Sunday, June 21 — Weekly Review + SQL StrataScratch Blitz *(4 hours)*

**Hours 1–2.5: StrataScratch SQL Blitz**
- Solve 15 SQL problems, filtering by: difficulty = Medium, company = Amazon / Google / Walmart / Facebook
- Focus on: window functions, GROUP BY + HAVING, date manipulation, CTE chains
- After each problem: write the SQL pattern in one line (e.g., "MoM change = LAG + window function")
- Target: 12/15 correct without hints

**Hours 2.5–4: Weekly review**
- [ ] Can you write GroupBy + named aggregations and add group-level stats back with `transform`?
- [ ] Can you build a time-series rolling average and MoM % change in Pandas?
- [ ] Have you practised all 4 AI prompt patterns on a real dataset?
- [ ] Can you write all 10 SQL interview patterns from scratch in BigQuery?
- [ ] Have you published EDA Exercise #2 to GitHub?
- [ ] Have you solved 25+ total StrataScratch problems?

---

### Week 3 Milestone
> ✅ Pandas mastery complete (GroupBy, merges, time-series, vectorised operations). AI-assisted analysis workflow established. All 10 SQL interview patterns written in BigQuery. Two EDA notebooks published to GitHub. 25+ StrataScratch problems solved.

---
---

## Week 4: June 22–28
### Theme: Hypothesis Testing + Regression + statsmodels + SQL Practice

**Total hours this week: 18**
**SQL this week:** Wednesday (2h) — complex business queries + StrataScratch; Sunday (part of 4h) — revision and advanced practice

---

### Monday, June 22 — Hypothesis Testing Foundations + t-tests *(2 hours)*

**Hour 1 — The statistical testing framework**
- H₀ (null) vs. H₁ (alternative hypothesis)
- Type I error (α): rejecting a true H₀ — the false positive rate; you control this with α = 0.05
- Type II error (β): failing to reject a false H₀ — the false negative rate
- Statistical power (1 − β): probability of detecting a real effect; target ≥ 80%
- p-value: the probability of observing a result at least as extreme as yours, **assuming H₀ is true**
  - It is NOT the probability that H₀ is true — this is the most common misunderstanding
- Effect size: how large is the effect, regardless of p-value? (Cohen's d) — always report both

**Hour 2 — t-tests in Python**
- One-sample t-test: is our mean different from a known baseline? `scipy.stats.ttest_1samp(data, popmean)`
- Two-sample independent t-test (Welch's): do two groups have different means? `ttest_ind(a, b, equal_var=False)` — always use `equal_var=False` unless you can prove equal variances
- Paired t-test: before/after on the same subjects. `ttest_rel(before, after)`
- Normality check before any t-test: `scipy.stats.shapiro(data)` — if p < 0.05, distribution is non-normal; use non-parametric alternative
- Practice: from the marketing campaign dataset, test whether the account balance of subscribers is significantly different from non-subscribers. Report: t-statistic, p-value, Cohen's d, and one-sentence conclusion.

---

### Tuesday, June 23 — More Hypothesis Tests + statsmodels Intro *(2 hours)*

**Hour 1 — Chi-square + ANOVA + non-parametric**
- Chi-square test of independence: tests association between two categorical variables. `scipy.stats.chi2_contingency(contingency_table)`. Assumption: expected cell frequency ≥ 5.
  - Effect size: Cramér's V = sqrt(χ²/n × min(r,c)−1)
- One-way ANOVA: comparing means across 3+ groups (t-test generalised). `scipy.stats.f_oneway(g1, g2, g3)`
  - Post-hoc: Tukey HSD — `statsmodels.stats.multicomp.pairwise_tukeyhsd()`
- Mann-Whitney U: non-parametric alternative to 2-sample t-test. Use when data is non-normal. `scipy.stats.mannwhitneyu(a, b, alternative='two-sided')`
- Kruskal-Wallis: non-parametric alternative to ANOVA. `scipy.stats.kruskal(g1, g2, g3)`

**Hour 2 — statsmodels introduction**
- `import statsmodels.api as sm` and `import statsmodels.formula.api as smf`
- `sm.stats.proportion_ztest([successes1, successes2], [n1, n2])` — two-proportion z-test for A/B test conversion rates
- `statsmodels.stats.multicomp.multipletests(pvals, method='bonferroni')` — correcting for multiple testing
- Multiple testing problem: if you test 20 metrics, at least one will appear significant by chance at α=0.05. Bonferroni correction: divide α by number of tests.
- Practice: for the marketing dataset, test whether subscription rate differs across 5 job categories using chi-square. If significant, apply Bonferroni correction for the 10 pairwise follow-up tests.

---

### Wednesday, June 24 — SQL Day: Complex Business Queries + StrataScratch *(2 hours)*

**Hour 1 — Complex business SQL queries**
Write each of these in BigQuery (thelook_ecommerce dataset):
1. Find customers who made at least 3 orders, each at least 7 days apart
2. For each user, find their second purchase date and the product they bought (ROW_NUMBER, filter rank=2)
3. Calculate customer LTV as sum of order values, then bucket into LTV quartiles using NTILE(4)
4. Find the top-selling product per category for each calendar month

**Hour 2 — StrataScratch + revision**
- Solve 10 problems on StrataScratch, targeting the patterns you found hardest in Week 3
- Specifically practice: "Find users who did X but not Y" (anti-join pattern) and "calculate a running metric across a time series" (window + CTE combination)

---

### Thursday, June 25 — A/B Testing Design and Analysis *(2 hours)*

**Hour 1 — A/B test design**
- Define: unit of randomisation (user, session, device?), primary metric, guardrail metrics
- Sample size formula: `n = 2 × (z_α/2 + z_β)² × p(1−p) / δ²` for proportions
- Write a Python function:
  ```python
  from scipy.stats import norm
  def required_sample_size(baseline_rate, mde, alpha=0.05, power=0.80):
      z_alpha = norm.ppf(1 - alpha/2)
      z_beta  = norm.ppf(power)
      p1, p2  = baseline_rate, baseline_rate + mde
      p_avg   = (p1 + p2) / 2
      n = (z_alpha + z_beta)**2 * 2 * p_avg*(1-p_avg) / mde**2
      return int(np.ceil(n))
  ```
- Test duration: n_required / daily_traffic_per_variant — always run for full weeks (novelty effect)

**Hour 2 — Running and interpreting the test**
- Download "E-Commerce A/B Test" dataset from Kaggle
- Check for sample ratio mismatch (are groups equally sized?); remove contaminated users
- `sm.stats.proportion_ztest()` — test conversion rate difference
- `scipy.stats.ttest_ind()` — test revenue per user difference
- Report: absolute lift, relative lift (%), 95% CI on the lift, and power check post-hoc
- Critical pitfalls: peeking (checking before required n), multiple metrics without Bonferroni, novelty effect
- Write a one-paragraph recommendation: "Should we ship this change?"

---

### Friday, June 26 — Linear Regression with statsmodels *(2 hours)*

**Hour 1 — OLS regression: fitting and reading the output**
- `smf.ols('revenue ~ marketing_spend', data=df).fit()`
- Every row of the summary table — know what it means:
  - `coef`: "a 1-unit increase in X is associated with a β₁-unit change in Y (holding all else constant)"
  - `std err`, `t`, `P>|t|`: is this coefficient statistically different from zero?
  - `R-squared`: proportion of variance in Y explained by the model
  - `Adj. R-squared`: R² penalised for number of predictors — use this for multiple regression
  - `AIC`, `BIC`: model comparison criteria (lower = better)

**Hour 2 — Regression assumptions + diagnostics**
- 4 key assumptions (remember as LINE): **L**inearity, **I**ndependence of errors, **N**ormality of residuals, **E**qual variance (homoscedasticity)
- Diagnostic plots:
  - Residuals vs. fitted: should show random scatter, no pattern (tests homoscedasticity + linearity)
  - QQ plot: `scipy.stats.probplot(residuals, plot=plt)` — residuals should lie on the diagonal (tests normality)
  - Scale-location plot: sqrt(|residuals|) vs. fitted — should be flat (tests homoscedasticity)
- `statsmodels.stats.outliers_influence.variance_inflation_factor()` — VIF for multicollinearity in multiple regression (VIF > 5 is a warning; VIF > 10 is a problem)

---

### Saturday, June 27 — EDA Exercise #3: Regression-Driven Customer Analysis *(4 hours)*

**Dataset:** Customer Personality Analysis (Kaggle) — customer demographics + spending across product categories

**Analytical question: "What customer characteristics most strongly predict spending on premium products?"**

**Hour 1 — Exploratory analysis**
- Full descriptive statistics: distributions of all numeric features
- Outlier detection and treatment: use IQR method; winsorise or log-transform heavily skewed features
- Correlation heatmap (Seaborn) — identify top correlated pairs; flag multicollinearity risks

**Hour 2 — Simple and multiple linear regression (statsmodels)**
- Simple: income vs. total spend — scatter with regplot, then run OLS; interpret R², coefficient, p-value
- Multiple: predict total spend from income, age, tenure, number of children, education (`C(education)` for categorical)
- Diagnose assumptions: residuals vs. fitted, QQ plot, compute VIF
- Interpret: "Holding all other factors constant, each additional year of tenure is associated with X units higher spend"

**Hour 3 — Logistic regression**
- Binary target: did the customer respond to the last campaign? (`Response` column)
- `smf.logit('Response ~ Income + Recency + C(Education) + Kidhome', data=df).fit()`
- Interpret odds ratios: `np.exp(result.params)` — "customers in Education group X are Y× more likely to respond"
- Report: pseudo-R² (McFadden's), top 3 predictors by odds ratio, confusion matrix

**Hour 4 — AI-assisted synthesis + commit**
- Paste regression output into Claude: "Interpret this logistic regression for a marketing manager. What 3 customer segments should we prioritise for the next campaign, and why?"
- Write 5 insight statements; clean the notebook; commit to GitHub

---

### Sunday, June 28 — Multiple Regression + A/B Test Analysis + Weekly Review *(4 hours)*

**Hour 1 — Multiple regression depth + logistic regression revision**
- Interaction terms: `smf.ols('revenue ~ spend + C(channel) + spend:C(channel)')` — does the effect of spend differ by channel?
- Standardised coefficients: standardise all predictors first; enables comparing effect sizes across variables on different scales
- Run your A/B test analysis from Thursday on the dataset; ensure you can reproduce all outputs from memory

**Hour 2 — StrataScratch SQL**
- Solve 10 more problems, specifically targeting: JOIN-heavy queries, subqueries inside aggregations, HAVING clause patterns

**Hours 3–4 — Weekly review**
- [ ] Can you explain p-value, Type I/II errors, and statistical power without notes?
- [ ] Can you choose the right test (t-test, Mann-Whitney, chi-square, ANOVA) for a given scenario?
- [ ] Can you read every row of a statsmodels OLS output?
- [ ] Can you run all 4 regression diagnostics and say what each checks?
- [ ] Can you design an A/B test and calculate required sample size in Python?
- [ ] Have you published EDA Exercise #3 to GitHub?
- [ ] Total StrataScratch problems: should be 45+ by end of this week

---

### Week 4 Milestone
> ✅ Full hypothesis testing toolkit (parametric + non-parametric + multiple testing correction). Linear and logistic regression in statsmodels with diagnostics. A/B testing designed and analysed. EDA Exercise #3 on GitHub. 45+ SQL problems solved.

---
---

## Week 5: June 29 – July 5
### Theme: Time-Series Analysis + Machine Learning + Causal Inference + Marketing Domain

**Total hours this week: 18**
**SQL this week:** Wednesday (2h) — final SQL revision + StrataScratch targeting weak areas

---

### Monday, June 29 — Time-Series Foundations *(2 hours)*

**Hour 1 — Components and decomposition**
- 4 components: Trend, Seasonality, Cyclicality, Residual/Noise
- Additive vs. multiplicative decomposition: additive when seasonality is constant in magnitude; multiplicative when it grows with the trend
- `statsmodels.tsa.seasonal.seasonal_decompose(series, model='additive', period=12)`
- Plot the decomposition; interpret each component
- Practice: decompose monthly revenue from the Online Retail II dataset. Is it additive or multiplicative? What does the trend look like?

**Hour 2 — Stationarity + autocorrelation**
- Stationarity: mean, variance, and autocorrelation structure are constant over time — required by most models
- Visual check: plot the series; look for trend, changing variance, structural breaks
- **ADF (Augmented Dickey-Fuller) test**: `statsmodels.tsa.stattools.adfuller(series)`. H₀: non-stationary. If p < 0.05 → stationary.
- Making non-stationary series stationary: `series.diff()` removes trend; `np.log(series)` stabilises variance
- ACF: `statsmodels.graphics.tsaplots.plot_acf(series, lags=40)` — correlation with past lags; spikes at lag 12 = annual seasonality
- PACF: `statsmodels.graphics.tsaplots.plot_pacf(series, lags=40)` — correlation with past lags after removing shorter-lag effects; used to choose AR order

---

### Tuesday, June 30 — ARIMA and SARIMA *(2 hours)*

**Hour 1 — ARIMA**
- ARIMA(p, d, q): p = AR order (from PACF), d = differencing needed for stationarity (from ADF), q = MA order (from ACF)
- `statsmodels.tsa.arima.model.ARIMA(series, order=(p,d,q)).fit()`
- Reading ARIMA output: AIC (lower = better), log-likelihood, residual diagnostics
- Residual check: `plot_acf(result.resid)` — residuals should look like white noise (no pattern)

**Hour 2 — SARIMA + forecast evaluation**
- SARIMA(p,d,q)(P,D,Q,s): adds seasonal components. For monthly data: `seasonal_order=(P,D,Q,12)`
- `statsmodels.tsa.statespace.sarimax.SARIMAX(series, order=(...), seasonal_order=(...)).fit()`
- Plot forecast with confidence intervals: `result.get_forecast(steps=3).summary_frame()`
- Forecast evaluation — always use a temporal train/test split (last N months as test, never random split):
  - MAE, RMSE, MAPE — compute in Python
  - Naïve baseline: same period last year — always benchmark against this first
- Practice: fit SARIMA on monthly revenue, forecast next 3 months, compute MAPE vs. naïve baseline

---

### Wednesday, July 1 — SQL Day: Final Revision + Weak Area Practice *(2 hours)*

**Hour 1 — Targeted revision**
- Review your learning log from Weeks 1–4. Which SQL patterns still feel uncertain?
- Rewrite those patterns from scratch without looking at your notes
- Common weak areas: the anti-join pattern (LEFT JOIN + WHERE IS NULL), running the 10 interview patterns end-to-end

**Hour 2 — StrataScratch**
- Solve 10 more problems, targeting the company tags most relevant to your job search (Walmart, Amazon, Flipkart if available)
- After each problem, label whether it used: window function / CTE / JOIN / aggregation / date math
- Running total: should be at 55+ problems solved

---

### Thursday, July 2 — Machine Learning: Scikit-learn + XGBoost + SHAP *(2 hours)*

**Hour 1 — The Scikit-learn pipeline**
- `Pipeline([('pre', ColumnTransformer([...])), ('model', XGBClassifier())])`
- `ColumnTransformer`: `StandardScaler()` for numerics, `OneHotEncoder(drop='first')` for categoricals, `SimpleImputer` for missing values — all inside the pipeline to prevent data leakage during CV
- `cross_val_score(pipeline, X, y, cv=StratifiedKFold(5), scoring='roc_auc')` — the right way to evaluate
- Key metrics: ROC-AUC for balanced classes; PR-AUC for imbalanced (marketing churn is almost always imbalanced)
- `RandomizedSearchCV(pipeline, param_grid, n_iter=20, cv=5)` — hyperparameter tuning

**Hour 2 — XGBoost + SHAP**
- Train on the churn dataset; evaluate with cross-validated ROC-AUC and PR-AUC
- `import shap; explainer = shap.TreeExplainer(model); shap_values = explainer(X_test)`
- `shap.summary_plot(shap_values, X_test)` — global feature importance ranked by average |SHAP|
- `shap.waterfall_plot(shap_values[0])` — explain a single prediction
- Business translation practice: "The top driver of churn is days since last purchase. Customers with 60+ days since their last order have a 3× higher churn probability. Marketing should trigger a re-engagement campaign at day 45."

---

### Friday, July 3 — Causal Inference + Marketing Domain KPIs *(2 hours)*

**Hour 1 — Causal inference (Difference-in-Differences)**
- Why correlation ≠ causation: selection bias, confounding — review quickly (15 min)
- DiD: use when a policy/campaign was applied to some units but not others at a point in time
  - Key assumption: parallel trends
  - Estimator: (Post_treatment − Pre_treatment) − (Post_control − Pre_control)
  ```python
  df['treated_post'] = df['treated'] * df['post']
  model = smf.ols('outcome ~ treated + post + treated_post', data=df).fit()
  # coefficient on treated_post is the causal estimate
  ```
- Propensity Score Matching (conceptual only — 15 min): match treated and control units on observable characteristics to approximate a randomised experiment from observational data

**Hour 2 — Marketing domain KPIs (memorise all of these)**
- **Acquisition:** CAC = total spend / new customers. ROAS = revenue / ad spend. CPC, CPM.
- **Retention:** Churn rate = lost / start. Retention rate = 1 − churn. Day-1/7/30 cohort retention.
- **Revenue:** AOV = revenue / orders. GMV = total transaction value. LTV = total customer revenue over lifetime. LTV:CAC ratio (healthy ≥ 3:1). MRR/ARR for subscriptions.
- **Funnel:** Impression → Click (CTR) → Session → Add-to-cart → Purchase. Compute drop-off at each step.
- **Attribution:** First-touch (overstates acquisition), last-touch (overstates bottom-funnel), linear, time-decay, data-driven. Know the trade-offs.
- Practice: for each metric, write one sentence mapping it to your ANZ experience. Example: "CLV at ANZ is analogous to LTV in e-commerce — I built and validated the CLV framework, so I can apply the same construct in a marketing context."

---

### Saturday, July 4 — CLV Prediction Project: Main Portfolio Piece *(4 hours)*

**Dataset:** Online Retail II (last 90 days as holdout; train on the rest)

**Hour 1 — Feature engineering**
- RFM: recency, frequency, monetary value per customer
- Additional features: tenure (days since first purchase), avg basket size, purchase frequency in last 30 vs. 90 days, % of high-value items
- Target variable: revenue in the next 90 days
- Distribution check: log-transform target if skewed; check correlations between features and target

**Hour 2 — Modelling**
- XGBoost regressor in a sklearn Pipeline with preprocessing
- 5-fold CV; report RMSE, MAE, MAPE
- Naïve baseline: predict mean LTV for all customers — beat this by at least 20% before claiming the model is useful
- Tune: `n_estimators`, `max_depth`, `learning_rate` using RandomizedSearchCV

**Hour 3 — Interpretation and business output**
- SHAP summary plot: top drivers of predicted CLV
- For the top 3 SHAP features: write a one-paragraph business interpretation
- Segment customers: Predicted LTV quartiles (VIP / High / Medium / Low)
- For each tier: average predicted CLV, count, % of total predicted revenue contribution

**Hour 4 — Write-up and commit**
- Business recommendation (3 sentences): "The top 25% of customers (VIP tier) contribute X% of predicted revenue. Marketing should invest disproportionately in retention for this group, particularly those with [feature] above [threshold]. A re-engagement trigger at [day X] would intercept customers trending toward the At-Risk tier."
- Clean notebook, full README, commit to GitHub

---

### Sunday, July 5 — A/B Test Analysis Project + Weekly Review *(4 hours)*

**Hours 1–2: A/B test analysis (complete project)**
- Using the E-Commerce A/B Test dataset from Kaggle
- Run the full analysis: data cleaning → SRM check → proportion z-test → t-test on revenue per user → lift calculation → CI → recommendation
- Add to GitHub as a standalone notebook with a clear README

**Hours 3–4: Weekly review**
- [ ] Can you decompose a time series, test for stationarity (ADF), and read ACF/PACF plots?
- [ ] Can you fit a SARIMA model in statsmodels and compute MAPE vs. a naïve baseline?
- [ ] Can you build an XGBoost pipeline with cross-validation and explain predictions with SHAP?
- [ ] Can you implement DiD in statsmodels and interpret the treatment coefficient?
- [ ] Can you define and calculate LTV:CAC, ROAS, cohort retention, and attribution models from memory?
- [ ] Is the CLV prediction project on GitHub with a clean README?
- [ ] Total StrataScratch problems: should be 55+ by end of this week

---

### Week 5 Milestone
> ✅ Time-series (decomposition, SARIMA, ADF) mastered. ML pipeline with XGBoost + SHAP built and interpreted. CLV prediction project and A/B test analysis both on GitHub. Marketing KPI vocabulary complete. Causal inference (DiD) understood and coded.

---
---

## Week 6: July 6–12
### Theme: Portfolio Polish + Interview Prep + STAR Stories

**Total hours this week: 18**
**No dedicated SQL day** this week — SQL is embedded in mock technical interview on Saturday

---

### Monday, July 6 — Resume + LinkedIn Refresh *(2 hours)*

**Hour 1 — Resume**
- Update Technical Skills:
  - **Languages:** Python (Pandas, NumPy, Scikit-learn, XGBoost, SciPy, Statsmodels, Matplotlib, Seaborn, Plotly), SQL (BigQuery)
  - **Analytics:** Descriptive Statistics, Hypothesis Testing (t-test, chi-square, ANOVA), Regression Analysis, Time-Series Analysis (SARIMA), A/B Testing, Customer Segmentation, CLV Modelling, Cohort Analysis, Causal Inference
  - **AI Tools:** LLM-assisted analysis (Claude, ChatGPT), automated EDA (ydata-profiling), prompt engineering for data workflows
- Rewrite 3–4 resume bullet points to use marketing analytics language:
  - "Contributed to CLV logic development" → "Co-developed and validated a Customer Lifetime Value model that became the analytical foundation for customer tier segmentation and long-term revenue forecasting strategy"
  - "Automated weekly sales performance reports" → "Engineered automated reporting pipelines delivering KPI dashboards to 2,000+ stakeholders, saving 400 man-hours annually and reducing reporting latency from 3 days to same-day"
  - "Optimised remote customer identification by 52%" → keep the number front and centre; lead with the impact

**Hour 2 — LinkedIn**
- Add GitHub portfolio link to profile header
- Update Skills: all new tools added; endorse yourself from your new skill set
- Update ISB AMPBA entry — add 2 sentences on the agentic AI capstone
- Write or update the "About" section — position yourself as a marketing/customer analytics specialist with a banking foundation: "5+ years translating complex business problems into actionable analytics at a global bank. Now bringing that analytical rigour into marketing and customer analytics in India's tech sector."

---

### Tuesday, July 7 — STAR Stories: Part 1 (Stories 1–5) *(2 hours)*

Write in full, then reduce to recall bullets. Target: 90–120 seconds spoken. Every story needs a number.

1. **Biggest quantified impact** — The remote customer identification optimisation (52% improvement). Walk through your specific analytical choices.
2. **Translating ambiguous data into strategy** — CLV framework: how you framed the problem, what you built, how leadership used it.
3. **Handling an unclear or ambiguous problem** — Affluent customer identification from mesh-block residential data. How do you approach a problem with no defined answer?
4. **Difficult stakeholder management** — A specific example from your 100+ engagements where someone pushed back on your findings. How did you handle it?
5. **Cross-functional collaboration** — Home Loans operations pipeline. How you coordinated engineers, analysts, and business stakeholders to deliver.

---

### Wednesday, July 8 — STAR Stories: Part 2 (Stories 6–10) *(2 hours)*

6. **Mentoring and growing others** — Onboarding time reduction (25%). What specifically did you do?
7. **Building something with no precedent** — First data stream onboarded to the enterprise DWH. What challenges arose?
8. **Using data to challenge an assumption** — A time when the data contradicted what the business believed. What did you do with that finding?
9. **Delivering under pressure** — Regulatory reporting with a hard compliance deadline. How did you ensure accuracy?
10. **Learning from a mistake** — Something that didn't work as planned. Show self-awareness. Show what changed.

After writing all 10: record yourself saying each one. Review. Where do you hesitate? What's unclear? Fix those.

---

### Thursday, July 9 — Case Interview Frameworks *(2 hours)*

**Hour 1 — Framework 1: Metric Deep-Dive**
Step 1: Validate the data — is this a real drop or a tracking/pipeline issue?
Step 2: Segment the drop — which dimension is driving it? (geography, channel, product, user segment, time)
Step 3: Check external factors — seasonality, competitor, market event
Step 4: Check internal factors — product change, campaign pause, pricing change
Step 5: Form a specific hypothesis with evidence
Step 6: Recommend next steps — what data would you pull to confirm?

Practice: "Our marketplace conversion rate dropped 18% last week. Walk me through your approach." (Time yourself — target 8–10 minutes)

**Hour 2 — Framework 2: Experiment Design + Framework 3: Strategic Recommendation**
- Experiment design: unit of randomisation → success metric + guardrail metrics → sample size → risks (novelty, interference, multiple testing) → stopping rules
- Practice: "Design an A/B test to determine whether adding seller ratings increases conversion rate."
- Strategic recommendation: clarify the goal → what data you'd analyse → what analysis you'd run → risks and assumptions → decision criteria
- Practice: "Should we launch a paid loyalty programme for high-value sellers?"

---

### Friday, July 10 — GitHub Portfolio Review *(2 hours)*

**For every project, check:**
- [ ] README: business question, dataset source, methods used, key findings, how to run
- [ ] Every chart has: title, axis labels, 1-sentence insight below it
- [ ] Insight statements follow: "Finding: [observation]. Business implication: [action]."
- [ ] No dead notebook cells; code is readable with meaningful variable names

**Final portfolio:**

| # | Project | Skills demonstrated |
|---|---------|---------------------|
| 1 | EDA: Online Retail II | Descriptive stats, Matplotlib, Seaborn, RFM segmentation |
| 2 | EDA: Marketing Campaign | Plotly, Seaborn, AI-assisted insight generation |
| 3 | EDA: Customer Personality Analysis | statsmodels OLS + logistic regression |
| 4 | CLV Prediction Model | ML pipeline, XGBoost, SHAP, feature engineering |
| 5 | A/B Test Analysis | Hypothesis testing, sample size calculation, business recommendation |

Add a pinned README to your GitHub profile that includes: a 3-sentence bio, link to each project with one-line description, and a note on your AI-assisted analytics workflow.

---

### Saturday, July 11 — Technical Interview Simulation *(4 hours)*

**Simulate a full 75-minute technical interview** (ask a peer or record yourself on Loom):

- 5 min: "Walk me through your background and why you're making this move"
- 25 min: Two SQL problems — pick medium-difficulty problems from StrataScratch you haven't seen before
  - Expect: window functions, funnel analysis, cohort query, or complex aggregation
- 20 min: Statistics + Python — sample questions:
  - "Explain the difference between correlation and regression"
  - "What would you do if your regression residuals showed a pattern (heteroscedasticity)?"
  - "You ran an A/B test and got p=0.04 — should you ship the change?"
  - "What is the Central Limit Theorem and why does it matter for A/B testing?"
- 20 min: Case question — metric deep-dive or A/B test design
- 5 min: "Questions for us"

**Debrief:** List 3 things that went well. List 3 to fix. Fix them before tomorrow.

---

### Sunday, July 12 — Mock Interview #2 + Company Research + Weekly Review *(4 hours)*

**Hours 1–1.5: Company-specific prep**
For each target company, note: core analytics challenges, tech stack (from JDs + blogs), one specific analytical problem you could discuss, one thoughtful question to ask.
Key companies: Walmart Global Tech, Flipkart, Amazon India, PhonePe, Swiggy, Razorpay, Myntra — pick your top 5.
Prepare: "Why are you moving from banking analytics to [e-commerce / fintech]?" — have a crisp 3-sentence answer.

**Hours 1.5–3: Mock Interview #2 (behavioural + case)**
- "Tell me about yourself" — rehearse a 90-second version: background + what you built + why this move + why this role
- 3 STAR stories (pick the ones you felt weakest on)
- 1 case: strategic recommendation

**Hours 3–4: Weekly review**
- [ ] Are all 5 portfolio projects live on GitHub with clean READMEs?
- [ ] Are all 10 STAR stories written and under 2 minutes when spoken?
- [ ] Can you walk through all 3 case frameworks without notes?
- [ ] Is your resume updated with new skills and GitHub links?
- [ ] Have you completed 2 mock technical interviews?

---

### Week 6 Milestone
> ✅ Complete portfolio live on GitHub. Resume and LinkedIn updated. 10 STAR stories written and rehearsed. Three case interview frameworks practised. Two full mock interviews completed.

---
---

## Days 43–45: July 13–15 — Final Sprint

### Monday, July 13 — Final SQL + Python Revision *(2 hours)*
- Review your SQL learning log: which patterns still feel uncertain? Rewrite them cold.
- Solve 5 StrataScratch problems you haven't seen before — timed (15 minutes per problem max)
- Python speed run: write a GroupBy aggregation, a rolling average, an OLS regression, and a t-test from memory with no external references. This is your personal readiness check.

---

### Tuesday, July 14 — Final Mock + Application Review *(2 hours)*
- Do one more mock "Tell me about yourself" + 2 STAR stories + 1 case — timed
- Final application check: all target roles submitted or in progress?
- Confirm: GitHub polished, LinkedIn updated, resume finalised

---

### Wednesday, July 15 — Reflect + Go Live *(2 hours)*

Read your learning log from Day 1. Note how far you've come.

Re-read the Skills Gap Analysis in context.md. Tick off what's been addressed.

**Your 45-day summary statement** — write this in your log and be ready to say it in interviews:

> "Over the past 45 days, I built end-to-end Python analytics capability — NumPy, Pandas, and statistical visualisation using Matplotlib, Seaborn, and Plotly. I deepened my statistical foundations through hypothesis testing, regression, and time-series analysis using statsmodels, and I applied these in 3 structured EDA exercises and 2 portfolio projects. On the SQL side, I worked through all core patterns — window functions, CTEs, funnel and cohort queries, and 60+ StrataScratch problems in BigQuery. I've also built a systematic AI-assisted analytics workflow. Layered on my 5+ years at ANZ and my ISB AMPBA, I can hit the ground running in a senior marketing analytics role."

**Mindset:** Interviewers want structured thinking, intellectual honesty, and the ability to learn — not omniscience. Your ANZ experience is a genuine differentiator. The ISB AMPBA is rare. Lead with what's strong.

---
---

## Full 45-Day Summary

| Week | Theme | Key outputs |
|------|-------|-------------|
| Week 1 | NumPy + Stats + Matplotlib + BigQuery setup | Matplotlib visualisation project on GitHub; window functions Part 1 + 2 in BigQuery |
| Week 2 | Seaborn + Plotly + Probability + CTEs + Funnel SQL | EDA #1 published; CTEs, date functions, funnel + cohort queries; 10 StrataScratch solved |
| Week 3 | Pandas + AI for Analytics + Advanced SQL | EDA #2 published; 10 SQL interview patterns; AI prompt workflow; 25+ StrataScratch |
| Week 4 | Hypothesis testing + Regression + statsmodels + SQL practice | EDA #3 published; A/B test analysis; OLS + logistic regression; 45+ StrataScratch |
| Week 5 | Time-series + ML + Causal inference + Marketing domain | CLV prediction model + A/B project on GitHub; SARIMA; XGBoost + SHAP; 55+ StrataScratch |
| Week 6 | Portfolio polish + Interview prep | All 5 projects finalised; 10 STAR stories; 2 mock interviews; resume updated |
| Days 43–45 | Final sprint | SQL + Python readiness checks; final applications |

---

## Total Study Hours

| Period | Weekdays | Weekend | Total |
|--------|----------|---------|-------|
| Weeks 1–6 (42 days) | 30 days × 2h = 60h | 12 days × 4h = 48h | 108h |
| Days 43–45 (3 days) | 3 days × 2h = 6h | — | 6h |
| **Grand total** | | | **114 hours** |

---

## Resources Reference

| Topic | Resource | Where |
|-------|----------|--------|
| NumPy | Official quickstart | numpy.org/doc/stable/user/quickstart.html |
| Matplotlib | Official tutorials | matplotlib.org/stable/tutorials |
| Seaborn | Tutorial + gallery | seaborn.pydata.org/tutorial.html |
| Plotly | Plotly Express docs | plotly.com/python/plotly-express |
| statsmodels | User guide | statsmodels.org/stable/user-guide |
| Hypothesis testing | scipy.stats docs | docs.scipy.org/doc/scipy/reference/stats |
| A/B testing | Evan Miller calculator | evanmiller.org/ab-testing/sample-size.html |
| Causal inference | Causal Inference: The Mixtape (free) | mixtape.scunning.com |
| Time-series | statsmodels TSA | statsmodels.org/stable/tsa.html |
| ML + SHAP | SHAP docs | shap.readthedocs.io |
| SQL practice | StrataScratch | stratascratch.com |
| BigQuery | Public datasets | console.cloud.google.com → BigQuery |
| Datasets | Kaggle | kaggle.com/datasets |
| AI for analytics | Julius AI | julius.ai |
| Automated EDA | ydata-profiling | github.com/ydataai/ydata-profiling |
| Mock interviews | Pramp | pramp.com |
| Portfolio | GitHub | github.com |

---

## Daily Non-Negotiables

1. **Learning log entry** after every session — 3 bullets: learned / confused / revisit
2. **Commit to GitHub** — even a WIP notebook counts as progress
3. **One SQL problem** on StrataScratch every weekday (15 minutes; fits within the 2h block)
4. **One AI-assisted task** 3× per week — code generation, interpretation, or narrative prompting
5. **Read one industry article** 3× per week — Flipkart/Swiggy/Walmart tech blogs, Towards Data Science, or a LinkedIn post from a data leader at a target company
