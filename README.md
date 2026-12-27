# Aerofit Statistical Analysis

A data analysis project that uses SQL data modeling, probability, and hypothesis testing to understand which customers buy which Aerofit treadmill.

## Table of Contents
- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset](#dataset)
- [Data Modeling](#data-modeling)
- [Methodology](#methodology)
- [Hypothesis Testing](#hypothesis-testing)
- [Feature Engineering](#feature-engineering)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Project Limitations](#project-limitations)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)

---

## Project Overview
This project analyzes 180 Aerofit customers and the treadmill each one bought: KP281, KP481, or KP781. The raw file is split into fact and dimension tables in SQL and checked for quality. Probability, confidence intervals, and hypothesis tests are then used to find which customer differences are statistically significant.

---

## Business Problem
Aerofit sells three treadmill models. To recommend the right model to a new customer, the business needs to know how the buyers of each model differ, and whether those differences are real or just due to chance.

---

## Project Objectives
The main objective is to build a customer profile for each treadmill and test the differences statistically.

### Key Questions Answered
- Are the three products equally popular?
- Does the product bought depend on gender or marital status?
- Do male and female customers buy KP781 at different rates?
- Does income differ between male and female customers?
- Does income differ between the buyers of each product?
- Do product and gender affect the miles a customer expects to cover?
- Which customer attributes are related to miles?

---

## Dataset
Each row is one customer who bought one treadmill.

| Column | Meaning |
|---|---|
| `Product` | Treadmill model: KP281, KP481, or KP781 |
| `Age` | Age in years |
| `Gender` | Male / Female |
| `Education` | Years of education |
| `MaritalStatus` | Single / Partnered |
| `Usage` | Times the customer plans to use the treadmill each week |
| `Fitness` | Self-rated fitness, 1 = poor and 5 = excellent |
| `Income` | Annual income in $ |
| `Miles` | Miles the customer expects to walk or run each week |

### Dataset Summary
- **Size:** 180 rows × 9 columns
- **Missing values:** 0
- **Duplicate rows:** 0
- **Customers per product:** KP281 = 80, KP481 = 60, KP781 = 40

![Customer Overview](images/customer_overview.png)

---

## Data Modeling
The original file is one flat table where customer details, product name, and usage numbers all sit in the same row. It was split into a small star schema using SQLite, so that each type of information is stored in one place.

### Fact and Dimension Tables

| Table | One row per | Columns |
|---|---|---|
| `fact_purchase` | purchase | `purchase_id`, `customer_id`, `product_id`, `usage_per_week`, `fitness_score`, `miles_per_week` |
| `dim_customer` | customer | `customer_id`, `age`, `gender`, `education_years`, `marital_status`, `income` |
| `dim_product` | product | `product_id`, `product_name` |

- **`fact_purchase`** is the center of the model. It records which customer bought which product, along with the planned usage, fitness score, and expected miles collected for that purchase.
- **`dim_customer`** describes who the customer is. The raw file has no customer ID, so one was created from the row number.
- **`dim_product`** holds the three treadmill models. The fact table stores only `product_id`, so the product name is not repeated 180 times.

The fact table connects to the dimensions through `customer_id` and `product_id`, which are defined as foreign keys. In this dataset every customer bought exactly one treadmill, so the fact and customer tables both have 180 rows. If a customer bought again, only a new row in the fact table would be needed.

### Data Quality Checks
Nine checks were run after loading the tables. Each one counts problem rows, so the expected answer is always 0. All 9 passed.

| What was checked | Why it matters |
|---|---|
| Fact table has the same number of rows as the raw file | No purchase was lost or repeated while joining |
| No customer has more than one purchase | Confirms one row per customer in this dataset |
| Every purchase has a matching customer | No broken link to `dim_customer` |
| Every purchase has a matching product | No broken link to `dim_product` |
| Total income matches the raw file | Customer values were not changed |
| Total miles matches the raw file | Purchase values were not changed |
| Fitness score is between 1 and 5 | Values follow the rating scale |
| Usage is between 1 and 7 | Treats usage as days in a week |
| Income and miles are above 0 | Zero or negative values would be errors |

### Data Dictionary
The notebook has a data dictionary that lists every table, column, and meaning, so anyone can understand the data without opening the raw file.

### SQL Analysis
- **Customer profile:** the three tables were joined and grouped by product to get the number of customers and the average income, usage, fitness, and miles. A window function was used to calculate each product's share of customers.
- **Top customers by miles:** a CTE with `ROW_NUMBER()` ranked the customers within each product, and the top 3 were selected.

| Product | Customers | Avg income | Avg usage per week | Avg fitness | Avg miles per week |
|---|---|---|---|---|---|
| KP281 | 80 | $46,418 | 3.1 | 3.0 | 82.8 |
| KP481 | 60 | $48,974 | 3.1 | 2.9 | 87.9 |
| KP781 | 40 | $75,442 | 4.8 | 4.6 | 166.9 |

---

## Methodology

### 1. Descriptive Statistics
The first step was to understand the center, spread, and shape of each numerical column.

- **Income:** the mean ($53,720) is higher than the median ($50,597), because a group of high earners pulls the average up. The skewness is 1.29.
- **Miles:** the mean is 103 and the median is 94. The skewness is 1.72, as a few customers expect to cover 200 to 360 miles per week.

Both columns are right-skewed, so the median and non-parametric tests were also used later, and not only the mean.

![Income by Product](images/income_by_product.png)

The boxplot shows that KP281 and KP481 buyers have a similar income range, while KP781 buyers are clearly higher. This difference is tested in the [Hypothesis Testing](#hypothesis-testing) section.

### 2. Probability
A contingency table of gender and product was used to calculate three types of probability:

- **Marginal:** the chance that any customer buys a product. For KP781 it is 22%.
- **Conditional:** the chance of buying a product when the gender is already known. For KP781 it is 32% for men and 9% for women.
- **Bayes' theorem:** used to turn the question around. If a customer bought KP781, the chance that the customer is male is **82.5%**. Counting directly from the data gives the same answer.

| | KP281 | KP481 | KP781 |
|---|---|---|---|
| **Female** | 53% | 38% | 9% |
| **Male** | 38% | 30% | 32% |
| **All customers** | 44% | 33% | 22% |

If gender had no relationship with the product, the female and male rows would look almost the same. They are fairly close for KP481 but far apart for KP781.

### 3. Distributions
Different distributions were compared with the data to see which ones describe it well.

- **Binomial:** used to find how many out of 10 customers would buy KP781. A simulation of 10,000 samples gave almost the same probabilities as the formula. The chance of at least 3 buyers out of 10 is about 39%.
- **Geometric:** used to find how long it takes to get the first KP781 buyer. On average it takes 4.5 customers, and there is a 53% chance that it happens within the first 3.
- **Poisson:** tested on Usage. In a Poisson distribution the mean and variance should be close, but here the mean is 3.46 and the variance is only 1.18. So Poisson is not a good fit.
- **Exponential and log-normal:** both were compared with Miles. The KS statistic, which measures the distance from the data, is 0.32 for exponential and 0.09 for log-normal. Log-normal is much closer, but its p-value is below 0.05, so it is still not a perfect fit.

![Miles Distribution](images/miles_distribution.png)

**Checking normality:** a QQ plot and the Shapiro-Wilk test were used on Income and Miles. Both are not normal. After taking the log of Miles, the points move much closer to the straight line and the Shapiro-Wilk p-value becomes 0.057.

**Using z-scores:** since log(Miles) is close to normal, it was used to estimate how many customers expect to cover more than 150 miles per week. The estimate was 14.7% and the actual value is 15.6%.

### 4. Central Limit Theorem and Confidence Intervals
Income is skewed, but many tests compare averages, so it is important to know how the averages behave. 10,000 samples of size 5, 20, and 100 were taken from Income, and the mean of each sample was plotted.

![Central Limit Theorem](images/central_limit_theorem.png)

With samples of 5 the shape is still slightly skewed. With samples of 100 it looks like a normal curve and is also much narrower. This is why confidence intervals and t-tests can be used on Income, even though Income itself is not normal.

**95% confidence interval of the mean income**

| Product | Mean income | 95% confidence interval |
|---|---|---|
| KP281 | $46,418 | $44,429 to $48,407 |
| KP481 | $48,974 | $46,784 to $51,163 |
| KP781 | $75,442 | $69,707 to $81,176 |

The interval for KP781 is far above the other two, while the intervals for KP281 and KP481 overlap. The KP781 interval is also wider, because it has only 40 customers and their incomes vary more.

**95% confidence interval of the median income using bootstrap**

| Product | Median income | 95% confidence interval |
|---|---|---|
| KP281 | $46,617 | $44,343 to $50,028 |
| KP481 | $49,460 | $45,480 to $51,165 |
| KP781 | $76,569 | $63,496 to $89,019 |

Bootstrap takes repeated samples from the data itself, so it does not need a formula or a normal distribution. It gives the same picture as the means.

### 5. Correlation
Pearson correlation measures a straight-line relationship. Spearman correlation works on ranks, so it is less affected by outliers. Both were used to see how each attribute is related to Miles.

| Attribute | Pearson with Miles | Spearman with Miles | Reading |
|---|---|---|---|
| Fitness | 0.79 | 0.82 | Strong |
| Usage | 0.76 | 0.76 | Strong |
| Income | 0.54 | 0.36 | Moderate, weaker in Spearman |
| Education | 0.31 | 0.30 | Weak |
| Age | 0.04 | 0.03 | None (p = 0.63) |

Income drops from 0.54 to 0.36 in Spearman, which suggests that part of its relationship with Miles comes from a small group of high-income customers who also cover many miles.

![Correlation Heatmap](images/correlation_heatmap.png)

These results show **association, not causation**. For example, a fitter person may run more, or running more may make a person fitter.

---

## Hypothesis Testing
Each test starts with a null hypothesis (Ho) that there is no difference or no relationship. If the p-value is below 0.05, Ho is rejected. If it is above 0.05, there is not enough evidence to reject it, which does not prove that Ho is true.

### Summary of All Tests

| Question | Test | p-value | Result |
|---|---|---|---|
| Is the average of weekly miles different from 100? | One-sample t-test | 0.41 | No significant difference |
| Are 50% of customers male? | One-sample z-proportion test | 0.037 | No, 58% are male |
| Do men and women buy KP781 at different rates? | Two-sample z-proportion test | 0.0003 | Yes, 32% against 9% |
| Is the variance of income the same for men and women? | Levene's test | 0.014 | No, so the t-test uses unequal variances |
| Do men and women have different mean income? | Two-sample t-test | 0.004 | Yes, $56,563 against $49,829 |
| Is the full income distribution different for men and women? | Two-sample KS test | 0.068 | No significant difference |
| Are the products equally popular? | Chi-square goodness of fit | 0.001 | No |
| Does the product depend on gender? | Chi-square test of independence | 0.002 | Yes |
| Does the product depend on marital status? | Chi-square test of independence | 0.96 | No evidence |
| Does mean income differ by product? | One-way ANOVA | < 0.001 | Yes |
| Does the income result hold without assuming normality? | Kruskal-Wallis test | < 0.001 | Yes |
| Which products differ in income? | Games-Howell test | < 0.001 for KP781 pairs | KP781 differs from both; no significant difference between KP281 and KP481 (p = 0.21) |
| Do product and gender affect miles? | Two-way ANOVA | Product < 0.001, Gender 0.45, Interaction 0.27 | Only product does |

### Average Miles
**Ho:** the average miles per week is 100.

The sample average is 103.2 miles, with a 95% confidence interval of 95.6 to 110.8. As 100 is inside the interval, Ho is not rejected. The power of this test was also checked. With 180 customers there is a 73% chance of detecting a real difference of 10 miles, and 214 customers would be needed for 80%.

### Gender and KP781
**Ho:** men and women buy KP781 at the same rate.

33 of 104 men (32%) and 7 of 76 women (9%) bought KP781. The p-value is 0.0003, so Ho is rejected. The 95% confidence interval of the difference is **11 to 33 percentage points**, so even the lowest estimate is a clear gap.

### Gender and Income
**Ho:** men and women have the same mean income.

Levene's test was done first and showed that the variances are different, so the t-test was run without assuming equal variances. Men earn $6,734 more on average, with a 95% confidence interval of **$2,174 to $11,293**, so Ho is rejected. A one-sided test also supports that men earn more (p = 0.002).

- **Box-Cox transformation:** Income is skewed, so the test was repeated after making it close to normal. The result stayed significant (p = 0.017).
- **KS test:** this compares the full distributions and not only the averages. Its p-value is 0.068, so the difference is not significant here. The evidence for a gap in average income is stronger than the evidence for a difference in the whole distribution.

### Product Popularity, Gender, and Marital Status
Chi-square tests were used as these are categorical columns.

- **Popularity:** if all products were equally popular, each would have 60 customers. The actual counts are 80, 60, and 40, which is unlikely to be just chance (p = 0.001).
- **Gender:** the product bought is related to gender (p = 0.002). KP781 is where the difference is largest.
- **Marital status:** single and partnered customers choose the products in almost the same proportions (p = 0.96).

### Product and Income
**Ho:** the mean income is the same for the buyers of all three products.

1. **One-way ANOVA** rejected Ho, so at least one product has buyers with a different mean income.
2. ANOVA assumes equal variances, but Levene's test showed they are not equal. So the **Kruskal-Wallis test**, which uses ranks and does not need normal data, was also run. It gave the same result.
3. Both tests only say that a difference exists, not where it is. The **Games-Howell test** compares each pair and does not need equal variances. KP781 buyers earn about $29,000 more than KP281 buyers and $26,500 more than KP481 buyers. The $2,600 gap between KP281 and KP481 is not significant.

### Product, Gender, and Miles
A **two-way ANOVA** was used to check two factors at the same time, and whether they work together.

- **Product** has a significant effect on Miles
- **Gender** does not have a significant effect once product is considered (p = 0.45)
- **Interaction** is not significant (p = 0.27), so there is no evidence that the effect of product is different for men and women

Only 7 women bought KP781, so the result for that group is less certain.

---

## Feature Engineering

### Binning
- **`Age_group`:** 18-25, 26-35, and 36-50
- **`Income_group`:** Low (up to $45K), Medium ($45K to $60K), and High (above $60K)

Income groups show a clear pattern, but age groups do not. KP781 is bought by 21% to 23% of customers in every age group.

### Product by Income Group
![Product by Income Group](images/product_by_income_group.png)

No customer in the low income group bought KP781. In the medium group it is 12%, and in the high group it is 69%.

### New Features
- **Miles per use** = `Miles / Usage`. KP781 buyers cover about 35 miles each time, against 27 for KP281 and 29 for KP481. So they plan to exercise more often and also go further each time.
- **Heavy user** = customers above the 75th percentile of Miles (more than 114.75 miles per week). 69% of heavy users bought KP781, against 7% of the other customers.

### Outlier Detection
Outliers were checked with two methods:

| Column | IQR method | Z-score method |
|---|---|---|
| Income | 19 | 3 |
| Miles | 13 | 4 |
| Usage | 9 | 2 |
| Age | 5 | 1 |
| Education | 4 | 3 |
| Fitness | 2 | 0 |

The IQR method finds more outliers because the columns are skewed. All 19 income outliers and 11 of the 13 miles outliers are KP781 customers. They look like real customers and not data errors, so they were **kept**.

### Encoding and Scaling
- **One-hot encoding** for `Gender` and `MaritalStatus`, as they have no order
- **Label encoding** for `Age_group` and `Income_group`, as they have a natural order
- **Target encoding** for `Fitness`, which replaces each score with the chance of buying KP781
- **Standardization** and **normalization** for `Income`, to bring it to a common scale

These steps prepare the data for a machine learning model, which is not part of this project.

---

## Key Insights

**Products**
- KP281 is the most popular product (44% of customers), followed by KP481 (33%) and KP781 (22%)
- KP281 and KP481 buyers are very similar in income, usage, fitness, and miles

**KP781 buyers**
- They earn about **$75K** on average, against $46K to $49K for the other two products
- **69%** of customers earning above $60K bought KP781, and no customer earning up to $45K did
- They plan to use the treadmill about 5 times a week, against 3 times for the others
- **90%** of them rate their fitness 4 or 5, against about 14% of KP281 and 13% of KP481 buyers
- They expect to cover about **167 miles** per week, around twice as many as KP281 (83) and KP481 (88) buyers

**Gender, marital status, and age**
- **32%** of male customers bought KP781, against **9%** of female customers
- Marital status shows no relationship with the product bought
- Age does not separate the buyers. The average age is about 29 for all three products

**Miles**
- Fitness (0.79) and Usage (0.76) have the strongest Pearson correlation with Miles, while Age (0.04) has almost none

---

## Business Recommendations
1. **Target KP781 at high-income, active customers**  
   KP781 buyers earn about $75K, plan to exercise about 5 times a week, and mostly rate their fitness 4 or 5. In this data, 26 customers earn above $60K, plan to use the treadmill at least 4 times a week, and rate their fitness 4 or 5, and all 26 bought KP781. Marketing for this model should focus on customers who match both the income and the activity level.

2. **Ask about usage and fitness during the sale**  
   Three simple questions can guide the recommendation: how often the customer plans to exercise, how fit they feel, and how many miles they expect to cover. These separate KP781 buyers from the rest much better than age or marital status.

3. **Make the difference between KP281 and KP481 clearer**  
   Buyers of these two models are almost the same in income, usage, fitness, and miles, so the data does not show a clear reason to choose one over the other. A simple feature comparison could help customers decide and show why KP481 is a separate model.

4. **Study why few women buy KP781**  
   Only 7 of 76 female customers bought it. Income may explain part of this, as women in the data earn less on average, but this was not tested. A short survey can show whether the reason is price, features, or marketing.

5. **Do not segment customers by marital status**  
   Single and partnered customers buy the products in almost the same proportions, so separate campaigns for them are unlikely to help. That budget is better used on income and activity level.

---

## Tech Stack
- **Python**
- **SQL (SQLite)**
- **Pandas**
- **NumPy**
- **SciPy**
- **Statsmodels**
- **Pingouin**
- **Scikit-learn**
- **Category Encoders**
- **Matplotlib**
- **Seaborn**
- **Google Colab**

---

## Project Structure

```bash
aerofit-statistical-analysis/
│
├── images/
│   ├── central_limit_theorem.png
│   ├── correlation_heatmap.png
│   ├── customer_overview.png
│   ├── income_by_product.png
│   ├── miles_distribution.png
│   └── product_by_income_group.png
│
├── notebook/
│   ├── Aerofit_Analysis.ipynb
│   └── aerofit.csv
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/samiajahanilma/aerofit-statistical-analysis.git
```

### 2. Navigate to the project directory
```bash
cd aerofit-statistical-analysis
```

### 3. Install required dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the notebook
Open the notebook below in Jupyter Notebook or Google Colab:

```bash
notebook/Aerofit_Analysis.ipynb
```

Keep `aerofit.csv` in the same folder as the notebook. In Google Colab, upload the file first. Run the cells in order to reproduce the analysis.

---

## Project Limitations
- The dataset has only 180 customers, and only 7 female customers bought KP781, so results for that group are less certain
- All customers in the data bought a treadmill, so it cannot show why other people did not buy
- Customers chose their own product, so the results show **associations**, not causes
- Usage and Miles are what customers expect to do, not what was measured
- Several tests were run on the same data, so results with a p-value close to 0.05 should be read with care

---

## Skills Demonstrated
- Dimensional data modeling with fact and dimension tables
- SQL joins, CTEs, and window functions
- Data quality checks and data dictionary
- Descriptive statistics and probability
- Probability distributions and the Central Limit Theorem
- Confidence intervals and bootstrap
- Hypothesis testing and power analysis
- Correlation analysis
- Outlier detection and feature engineering
- Turning statistical results into business recommendations

---

## Author
**Samia Jahan Ilma**  
Data Analytics & Business Intelligence | Python | SQL | Pandas | Data Visualization  
GitHub: https://github.com/samiajahanilma | LinkedIn: https://www.linkedin.com/in/samia-jahan-ilma/
