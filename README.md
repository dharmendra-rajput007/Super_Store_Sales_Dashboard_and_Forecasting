# 📊 Super Store Sales Dashboard & 15-Day Forecasting

## **📌 Project Overview**

This project focuses on analyzing Super Store sales data and developing an interactive Power BI dashboard to monitor business performance, identify sales trends, and generate short-term sales forecasts.

The dashboard provides insights into sales, profit, quantity, customer segments, regional performance, product categories, payment methods, and shipping modes. It also includes a 15-day sales forecast to support business planning and decision-making.

## **🎯 Business Objectives**

- Monitor key performance indicators (KPIs), including Sales, Profit, Quantity, and Average Shipping Days.
- Identify top-performing states, regions, categories, and customer segments.
- Analyze sales distribution across different payment and shipping methods.
- Compare monthly sales and profit performance for 2019 and 2020.
- Forecast sales for the next 15 days.
- Identify opportunities to improve business performance.

## **🛠️ Tools & Technologies**

- **Power BI** – Interactive dashboard development and data visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Calculated columns, tables, and business calculations.
- **Microsoft Excel** – Dataset handling and initial data preparation.

## **🧹 Data Cleaning & Preparation**

The original dataset contained **5,901 rows and 23 columns**.

The following data preparation steps were performed:

- Checked duplicate records; no fully duplicated rows were identified.
- Removed two empty columns (`ind1` and `ind2`).
- Converted Order Date and Ship Date into the correct date format.
- Handled blank Returns values by treating them as not returned.
- Corrected the Row ID column header.
- Prepared the dataset for analysis and visualization.

## **📈 Key Performance Indicators (KPIs)**

| KPI | Result |
|---|---:|
| Total Sales | 1.6M |
| Total Quantity | 22K |
| Total Profit | 175K |
| Average Shipping Days | 10 |

## **🧮 DAX Calculations**

**1. Average Delivery Days**

Created a calculated column to measure the number of days between order placement and shipment.

```dax
AvgDelivery =
DATEDIFF(
    'SuperStore_Sales_Dataset'[Order Date],
    'SuperStore_Sales_Dataset'[Ship Date],
    DAY
)
```

**2. Sales Forecast Table**

Created a calculated table to summarize total sales by order date.

```dax
SalesForecast =
SUMMARIZE(
    'SuperStore_Sales_Dataset',
    SuperStore_Sales_Dataset[Order Date],
    "Total Sales",
    SUM(SuperStore_Sales_Dataset[Sales])
)
```

**3. 15-Day Sales Forecast**

Used Power BI's built-in forecasting functionality on a daily sales trend line chart to estimate sales for the next 15 days.

## **🔍 Key Business Insights**

- **Customer Segment:** Consumer is the largest contributor, accounting for approximately 48.09% of sales.
- **Payment Mode:** COD is the most frequently used payment method, contributing approximately 42.62%.
- **Regional Performance:** The West region leads with approximately 33.37% of sales, while the South region contributes the least.
- **Top State:** California is the highest-performing state in terms of sales.
- **Product Category:** Office Supplies is the leading category.
- **Sub-Category:** Phones generate the highest sales among the highlighted sub-categories.
- **Shipping Mode:** Standard Class is the most frequently used shipping method.

## **📊 Dashboard Features**

- Interactive sales and profit KPI cards.
- Region-based filtering (Central, East, South, and West).
- Sales analysis by customer segment and payment mode.
- Regional and state-wise sales performance.
- Category and sub-category analysis.
- Shipping mode distribution.
- Monthly sales and profit comparison.
- 15-day sales forecasting with an uncertainty range.

## **💡 Business Recommendations**

1. Maintain sufficient inventory for high-performing products such as Phones, Chairs, Binders, and Storage.
2. Focus on retaining Consumer customers while exploring opportunities to grow the Home Office segment.
3. Develop targeted sales strategies to improve performance in the South region.
4. Review delivery operations to identify opportunities to reduce shipping time.
5. Use the 15-day sales forecast as a supporting tool for short-term inventory and business planning.

## **🏁 Conclusion**

This project demonstrates how Power BI can transform raw sales data into meaningful business insights through data cleaning, DAX calculations, interactive visualizations, and forecasting.

The dashboard helps identify key business performance indicators, understand customer and regional sales patterns, and support data-driven decision-making.

## **👨‍💻 Author**

**Dharmendra Rajput**

Aspiring Data Analyst | Power BI | SQL | Python | Excel

- **LinkedIn:** [dharmendra-rajput007](https://www.linkedin.com/in/dharmendra-rajput007/)
- **GitHub:** [dharmendra-rajput007](https://github.com/dharmendra-rajput007)
- **Portfolio:** [Visit My Portfolio](https://dharmendra-rajput007.github.io/Portfolio_website/)
