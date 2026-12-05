# Supply-Chain-and-Inventory-Ops
# Supply Chain Intelligence | Inventory & Operations Analytics

### End-to-End Data Analytics Project Using Python, Power BI & DAX

## Executive Summary

An end-to-end data analytics and business intelligence project designed to evaluate supply chain efficiency within the fashion and beauty industry.

The project combines exploratory data analysis, inventory optimization techniques, supplier performance evaluation and logistics cost analysis to develop an interactive decision-support dashboard for operations management.

## Project Objectives

- Transform raw supply chain data into meaningful operational metrics.
- Identify inventory risks through demand estimation and stock coverage analysis.
- Develop replenishment strategies using reorder point calculations.
- Evaluate supplier efficiency using weighted performance indicators.
- Compare logistics alternatives based on cost and delivery performance.
- Develop an interactive Power BI dashboard for business decision-making.

## Technology Stack

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Business Intelligence:** Microsoft Power BI
- **Data Modeling & Calculations:** DAX
- **Development Environment:** Google Colab
- **Version Control:** GitHub

## Dataset Information

| Attribute | Description |
|---|---|
| Dataset | Supply Chain Analysis |
| Source | Kaggle |
| Records | 100 |
| Original Features | 24 |
| Industry | Beauty and Fashion |
| Data Granularity | SKU Level |
| Product Categories | Haircare, Skincare, Cosmetics |


## Analytical Workflow

### 1. Data Cleaning & Preprocessing

- Standardized column names using snake_case.
- Inspected missing values and duplicate records.
- Validated numerical attributes and defect rate ranges.
- Standardized categorical variables.
- Documented assumptions for ambiguous dataset attributes.

### 2. Exploratory Data Analysis

- Analyzed revenue and sales distribution across product categories.
- Evaluated inventory availability and product demand.
- Investigated supplier lead times and manufacturing expenses.
- Compared shipping costs and transportation performance.

### 3. Feature Engineering

Developed calculated features to support inventory and profitability analysis.

| Feature | Calculation |
|---|---|
| Daily Demand | Products Sold / 30 |
| Days of Stock | Stock Levels / Daily Demand |
| Safety Stock | Daily Demand × 5 Days |
| Reorder Point | Daily Demand × Lead Time + Safety Stock |
| Reorder Gap | Maximum of (Reorder Point − Current Stock) and 0 |
| Manufacturing Expense | Manufacturing Cost × Production Volume |
| Estimated Profit | Revenue − Manufacturing Expense − Shipping Cost |
| Estimated Profit Margin | Estimated Profit / Revenue × 100 |

Inventory was classified into Stock-out Risk, Healthy Stock, Overstock and No Demand categories.

### 4. Supplier Performance Evaluation

Developed a weighted supplier ranking methodology using the following performance indicators:

| Performance Indicator | Weight |
|---|---:|
| Average Lead Time | 40% |
| Average Defect Rate | 40% |
| Failed Inspection Rate | 20% |

The ranking framework identifies suppliers requiring operational review based on delivery efficiency and product quality.

### 5. Logistics Performance Analysis

- Carrier-level shipping cost analysis
- Average delivery time comparison
- Transportation mode and route evaluation
- Cost versus delivery time scatter analysis
- Identification of potentially efficient shipping alternatives

### 6. Sensitivity Analysis

Evaluated inventory risk under three alternative demand-period assumptions:

- 7-day demand scenario
- 30-day baseline scenario
- 90-day demand scenario

This analysis evaluates how changes in demand assumptions affect stock-out risk, overstock classification and replenishment requirements.

## Key Performance Indicators

| KPI | Business Purpose |
|---|---|
| Total Revenue | Measures overall revenue performance |
| Total SKUs | Measures product assortment |
| Average Lead Time | Evaluates supplier delivery efficiency |
| Average Defect Rate | Measures product quality |
| Stock-out Risk SKUs | Identifies potential inventory shortages |
| Overstock SKUs | Identifies excessive inventory |
| Reorder Now SKUs | Supports replenishment planning |
| Average Shipping Cost | Evaluates logistics expenses |
| Estimated Profit | Evaluates scenario-based profitability |

## Interactive Power BI Dashboard

The dashboard integrates inventory, supplier, logistics and profitability metrics into a unified analytical interface.

### Dashboard Features

- Dynamic KPI cards
- Inventory health donut chart
- Product category revenue analysis
- Supplier lead time comparison
- Supplier performance matrix
- Shipping cost versus delivery time scatter plot
- Estimated profitability analysis
- Conditional formatting for inventory alerts
- Interactive slicers and cross-filtering


## Business Impact

The analytical framework supports:

- Proactive inventory replenishment planning.
- Identification of excess inventory and blocked working capital.
- Data-driven supplier performance evaluation.
- Improved visibility into logistics costs and delivery efficiency.
- Identification of potential operational cost-saving opportunities.

## Assumptions & Limitations

The dataset does not explicitly define the sales period, lead-time semantics or all cost units. Therefore, a 30-day demand period, five-day safety buffer and per-unit manufacturing cost assumption were adopted for the analysis.

Supplier ranking weights and overstock thresholds are analytical assumptions rather than established business standards. Profitability calculations are scenario-based estimates, and additional historical data would be required to validate operational recommendations.

## Skills Demonstrated

- Data Cleaning & Transformation
- Exploratory Data Analysis
- Feature Engineering
- Inventory Management Analytics
- Supply Chain Analytics
- Supplier Performance Evaluation
- Cost Optimization Analysis
- DAX & Business Intelligence
- Interactive Dashboard Development
- Data Storytelling
- Business Problem Solving

## Future Enhancements

- Demand forecasting using machine learning.
- Predictive inventory replenishment.
- Late delivery prediction using the DataCo Smart Supply Chain dataset.
- Supplier risk prediction.
- Automated inventory monitoring and reporting.

## Conclusion

This project demonstrates the practical application of data analytics and business intelligence to supply chain operations. It combines analytical techniques, business logic and interactive visualization to support inventory optimization, supplier management and logistics decision-making.
