# Marketplace Performance Analytics

### E-commerce Operations, Seller Risk & Customer Experience Intelligence

## Project Overview

Marketplace Performance Analytics is an end-to-end data analytics project built using Python, SQL, Excel, and Power BI to evaluate the performance of an e-commerce marketplace.

Using the Brazilian Olist e-commerce dataset, the project analyses sales performance, seller operations, freight costs, delivery efficiency, and customer experience to uncover operational patterns, identify potential risks, and generate actionable business insights.

## Business Objectives

- Evaluate overall marketplace sales and order performance.
- Analyse seller performance and identify high-risk sellers.
- Investigate freight costs and delivery inefficiencies.
- Understand customer experience through review and delivery analysis.
- Identify operational patterns that can support better business decisions.

## Tools & Technologies

| Technology | Application |
|---|---|
| Python | Data cleaning, analysis and statistical testing |
| Pandas & NumPy | Data manipulation and processing |
| Matplotlib & Seaborn | Data visualisation |
| SQL (SQLite) | Data querying, joins, CTEs and window functions |
| Excel | KPI reporting, analysis and business reports |
| Power BI | Interactive dashboards and visual analytics |

## Project Components

1. **Data Inspection & Quality Assessment**
   - Dataset exploration and structural analysis.
   - Missing-value and duplicate checks.
   - Data quality validation.

2. **Sales & Order Analysis**
   - Order volume and sales performance.
   - Order status and delivery trends.
   - Business performance metrics.

3. **Seller Performance Analysis**
   - Seller-level sales and order analysis.
   - Performance ranking using SQL.
   - Seller comparisons and risk indicators.

4. **Freight & Delivery Analysis**
   - Freight cost analysis.
   - Delivery time and delay analysis.
   - Operational efficiency assessment.

5. **Customer Experience Analysis**
   - Customer review analysis.
   - Delivery performance and review patterns.
   - Statistical comparison of customer experience indicators.

6. **Seller Risk Assessment**
   - Identification of sellers with potential operational risks.
   - Risk categorisation and prioritisation for further review.

7. **Business Intelligence & Reporting**
   - Excel-based business performance report.
   - Interactive Power BI dashboard.
   - KPI tracking and visual insights.

## Key Findings

- **99,441** total orders analysed.
- **R$13.59 million** in item sales value.
- **R$2.25 million** in freight charges.
- **12.56 days** average delivery time.
- **7,826** late deliveries, representing approximately 8.1% of orders.
- **96 sellers** flagged for high-priority review.
- **623 sellers** recommended for further review.

*Figures are based on the project's analysis outputs.*

## Dataset

The project uses the Brazilian Olist e-commerce public dataset, which contains information about orders, customers, sellers, products, payments, reviews, and logistics.

The dataset supports analysis of marketplace operations, seller performance, freight costs, delivery efficiency, and customer experience.

**Data limitation:** The dataset does not directly contain purchase orders, supplier invoices, or warehouse stock records. Therefore, this project does not claim to measure actual procurement leakage or inventory losses.

## Business Value

The analysis provides insights that can help marketplace stakeholders:

- Monitor overall business and sales performance.
- Identify sellers requiring operational attention.
- Understand freight cost patterns and delivery inefficiencies.
- Evaluate customer experience indicators.
- Prioritise areas for further investigation and operational improvement.

## Repository Structure

```text
Marketplace-Performance-Analytics/
│
├── outputs/                    # Analysis outputs and reports
├── sheets/                     # Source datasets
├── sql/                        # SQL analysis scripts
├── src/                        # Python analysis scripts
├── Ecommerce_Business_Analytics.pbix
├── README.md
├── requirement.txt
└── .gitignore
```

## How to Run the Project

1. Clone the repository.
2. Install the required Python dependencies.
3. Explore the source datasets.
4. Run the Python scripts in the `src/` directory.
5. Execute the SQL queries in the `sql/` directory.
6. Review the generated outputs and Excel reports.
7. Open the Power BI `.pbix` file to explore the interactive dashboard.

## Author

**Khushi Thakral**

Data Analytics | Python | SQL | Power BI | Excel
