# E-commerce Customer Behaviour Analysis

## Project Overview

This project explores customer behaviour on an e-commerce platform using event-level data. The objective is to understand how customers interact with products, identify patterns in the purchasing journey, and discover factors associated with customer purchase behaviour.

The analysis focuses on three major customer interactions:

- **View:** A customer views a product.
- **Cart:** A customer adds a product to their cart.
- **Purchase:** A customer completes a purchase.

Beyond basic exploratory data analysis, the project examines product categories, brands, prices, time-based patterns, customer segments, and statistical associations.

## Objectives

1. Understand the overall distribution of customer interactions.
2. Examine the customer purchasing journey from product view to purchase.
3. Identify product categories and brands with different engagement and conversion patterns.
4. Analyse how product prices relate to customer interactions.
5. Investigate monthly and hourly purchasing patterns.
6. Segment customers based on their observed behaviour.
7. Apply statistical methods to investigate relationships between product characteristics and customer interactions.

## Dataset

The dataset contains e-commerce event records with information about customer interactions, products, brands, categories, prices, timestamps, and sessions.

**Dataset size after cleaning:** 885,129 records  
**Number of columns:** 13

### Event Distribution

| Event Type | Number of Events |
|---|---:|
| View | 793,748 |
| Cart | 54,035 |
| Purchase | 37,346 |

The dataset contains three types of customer interactions: views, cart additions, and purchases.

**Dataset source:** https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store?resource=download

*Note: The raw dataset is not included in this repository. Please obtain it from the original source and place the required CSV file (`events.csv`) in the project directory.*

## Tools and Technologies

- **Python** – Main programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **SciPy** – Statistical hypothesis testing
- **Jupyter Notebook** – Analysis environment

## Project Workflow

### 1. Data Loading and Cleaning
- Inspected dataset structure and data types.
- Examined missing values and duplicate records.
- Checked event timestamps and price information.
- Prepared data for further analysis.

### 2. Overall Event Analysis
- Analysed the distribution of views, cart additions, and purchases.
- Examined unique customers and sessions across event types.
- Investigated customer and session-level purchasing journeys.
- Examined the progression from product views to purchases.

### 3. Product Category Analysis
- Identified the most frequently viewed categories.
- Compared views, cart additions, and purchases across categories.
- Calculated category-level cart and purchase conversion measures.
- Used visualisations to identify differences in category performance.

### 4. Brand Analysis
- Compared customer engagement across brands.
- Examined brand-level cart and purchase rates.
- Identified brands with relatively strong purchase performance while applying minimum activity thresholds.

### 5. Price Analysis
- Examined the distribution of product prices.
- Compared average and median prices across event types.
- Divided products into four price groups using quartiles.
- Investigated the relationship between price groups and customer interactions.

### 6. Time-Based Analysis
- Examined customer activity across months.
- Compared monthly cart and purchase conversion rates.
- Investigated hourly purchasing patterns.
- Identified periods with relatively higher purchase conversion.

### 7. Customer Segmentation
Customers were grouped into three behavioural segments:

- **Purchasers:** Customers with at least one recorded purchase.
- **Cart Abandoners:** Customers who added products to their carts but had no recorded purchase.
- **Browsers:** Customers who viewed products but had no recorded cart addition or purchase.

The segments were compared using customer activity, sessions, unique products viewed, and purchase value.

### 8. Statistical Analysis
The project used:

- Chi-square test of independence
- Cramér's V effect size
- Spearman rank correlation

These methods were used to investigate associations between product categories, price groups, event types, and customer purchasing behaviour.

## Key Findings

### 1. Product Category and Customer Interactions

The chi-square test identified a statistically significant association between product category and customer interactions.

- Chi-square statistic: 5906.53
- Degrees of freedom: 107
- P-value: p < 0.001
- Cramér's V: 0.0843

Although the association was statistically significant, its effect size was weak.

### 2. Price Category and Customer Interactions

The analysis also identified a statistically significant association between price category and event type.

However, Cramér's V was approximately 0.03, indicating a very weak association.

### 3. Monthly Purchase Conversion

The monthly analysis showed an increasing purchase conversion rate across the observed period, rising from approximately 3.92% in September 2020 to 5.17% in February 2021.

This suggests an improvement in the proportion of product views resulting in purchases during the observed period.

### 4. Hourly Purchase Conversion

Purchase conversion varied across hours of the day. The highest observed rate occurred around 10 AM, while lower rates were observed during some late-night and afternoon hours.

These patterns may help identify periods worth investigating for marketing and promotional activities.

*The findings describe associations and patterns in the observed dataset. They do not establish causal relationships.*

## Repository Structure

```text
Ecommerce-Data-Analysis/
│
├── Project 1.ipynb
├── README.md
├── requirements.txt
│
├── tables/
│   ├── category_analysis.csv
│   ├── brand_analysis.csv
│   ├── price_analysis.csv
│   ├── monthly_analysis.csv
│   ├── hourly_analysis.csv
│   ├── customer_segment_comparison.csv
│   └── customer_segment_counts.csv
│
└── images/
    └── [Selected project visualisations]
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

3. Download the original dataset and place `events.csv` in the project directory.
4. Open the notebook:

```bash
jupyter notebook
```

5. Open `Project 1.ipynb` and run the cells sequentially.

## Future Scope

Potential extensions to this project include:

- Developing a predictive model for purchase conversion.
- Identifying factors associated with cart abandonment.
- Building customer-level purchase propensity models.
- Analysing customer retention and repeat purchasing behaviour.
- Developing business recommendations supported by further statistical analysis.

## Conclusion

This project demonstrates an end-to-end exploratory analysis of e-commerce customer behaviour, combining data cleaning, exploratory data analysis, customer segmentation, visualisation, and statistical testing.

The objective is not only to describe customer activity but also to identify meaningful patterns that can support better understanding of e-commerce purchasing behaviour.
