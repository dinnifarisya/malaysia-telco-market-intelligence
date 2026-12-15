
# Malaysia Telco Market Intelligence

## Project Overview

An interactive Power BI report analysing telecommunications pricing, competitive positioning, customer preferences and switching behaviour in Malaysia.

This portfolio project extends a university group assignment into a more structured business intelligence case study, with additional data validation, product segmentation, DAX calculations and report development.

## My Contributions

For this portfolio extension, I focused on:

- Reviewing and validating the existing datasets.
- Refining product classification and pricing comparisons.
- Applying additional Power Query transformations.
- Developing DAX measures and interactive Power BI visuals.
- Analysing customer preferences and switching intentions.
- Formulating business recommendations and documenting analytical limitations.

## Business Objectives

- Analyse competitive pricing across telecommunications providers.
- Compare mobile plans based on affordability and data allowances.
- Identify customer preferences and satisfaction levels.
- Explore potential customer switching behaviour.
- Develop data-driven recommendations for customer acquisition and retention.

## Dataset

The analysis uses a historical market snapshot collected in May 2026.

| Dataset | Records |
|---|---:|
| Telecommunications products | 92 |
| Telecommunications providers | 4 |
| Customer survey responses | 35 |
| Customer feature ratings | 277 |

The four providers analysed are CelcomDigi, Maxis (including Hotlink), U Mobile and YES.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query (M)
- Data Analysis Expressions (DAX)
- Microsoft Excel
- Data modelling and relational relationships
- Data cleaning and validation

## Data Preparation and Methodology

1. Combined telecommunications records from four providers.
2. Standardised provider names, prices, data allowances and validity periods.
3. Normalised advertised plan prices into 30-day equivalents.
4. Validated raw and cleaned records for completeness and duplicates.
5. Classified products into eight segments to support fairer pricing comparisons.
6. Unpivoted eight customer feature importance columns for comparative analysis.
7. Established relationships between plan, provider, survey and preference tables.
8. Developed dynamic DAX measures and interactive report visuals.

## Report Pages

### 1. Market Overview

Provides an overview of product availability, provider comparisons, 5G-enabled plan share and advertised pricing.

![Market Overview](01_market_overview.png)

### 2. Pricing & Value Analysis

Compares advertised prices, data quota categories and cost per GB for eligible capped plans.

![Pricing and Value Analysis](02_pricing_value_analysis.png)

### 3. Customer Insights

Explores customer satisfaction, monthly budgets, feature preferences and switching intentions using survey data.

![Customer Insights](03_customer_insights.png)

### 4. Individual Prepaid Analysis

Demonstrates how product segmentation improves the interpretation of pricing data.

![Individual Prepaid Analysis](04_individual_prepaid_analysis.png)

## Key Findings

### Pricing and Product Segmentation

The initial average 30-day equivalent price across all 92 products was RM81.78.

Further investigation identified differences between individual mobile subscriptions, broadband, bundled services, supplementary plans and short-term passes.

After product segmentation:

- Individual monthly mobile plans averaged RM72.35.
- Individual monthly prepaid plans averaged RM41.50.
- Individual monthly postpaid plans averaged RM94.97.

This highlights the importance of comparing equivalent products rather than relying solely on an overall average.

### Customer Preferences

The highest-rated features among survey respondents were:

| Feature | Average importance (out of 5) |
|---|---:|
| Data allowance | 4.4 |
| Price | 4.3 |
| Hotspot | 4.3 |
| 5G access | 4.2 |

### Customer Switching Behaviour

- Average customer satisfaction: 3.83 out of 5.
- Definite switching intention: 14.29%.
- Potential switchers (Yes or Maybe): 37.14%.
- Potential switching intention among students: 50%.

Among the 12 student respondents, 10 reported monthly mobile budgets between RM30 and RM79.

## Business Recommendations

- Prioritise affordable mobile plans with competitive data allowances and hotspot benefits.
- Explore student-focused prepaid offerings within the RM30–RM50 budget range.
- Test targeted retention campaigns for customers considering switching providers.
- Compare pricing within equivalent product segments to improve competitive benchmarking.

## Data Validation and Quality Improvements

During development, an unexpectedly high average advertised price prompted further investigation into product classification.

Bundled services, supplementary subscriptions and short-term passes were separated from individual monthly mobile plans using product segmentation.

All 92 original records were retained. No records were removed solely to reduce the average price.

## Limitations

- The telecommunications dataset represents a historical snapshot from May 2026, not current market prices.
- The four providers and collected products do not represent the entire Malaysian market.
- Advertised prices are not weighted by subscriber numbers or actual customer spending.
- Product classifications are based on recorded plan descriptions and require review when new products are introduced.
- Cost-per-GB comparisons exclude unlimited or otherwise ineligible data allowances.
- Survey findings are exploratory, based on a small sample of 35 respondents, and are not nationally representative.
- Switching intentions do not necessarily predict actual switching behaviour.

## Author

Dinni Farisya Ismail

Bachelor of Computer Science (Hons), specialising in Data Science  
Multimedia University (MMU), Malaysia

[LinkedIn](https://www.linkedin.com/in/dinnifarisya) | [GitHub](https://github.com/dinnifarisya)
