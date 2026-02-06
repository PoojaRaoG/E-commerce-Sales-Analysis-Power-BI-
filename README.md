# 🛒 E-commerce_Sales_Analysis(Power-BI)
## To transform raw e-commerce transaction data into an interactive **Power BI dashboard** by building a robust **data model**, implementing **DAX measures**, and designing visuals to track revenue, order fulfillment, and customer trends.

## Project Overview
This project analyzes sales data from an e-commerce store using two main tables: **Orders** and **Details**. I built an interactive Power BI dashboard that tracks key numbers like **Total Sales** and **Profit**. The dashboard allows users to filter data by location and category to see exactly how the business is performing in different areas.

## 🛠 Technical Workflow
- **Data Transformation (Power Query)**: Used Power Query to ingest two datasets (**Orders** and **Order Details**). Standardized **Date** data types, renamed columns for clarity, and cleaned entries to ensure data integrity.
- **Data Modeling**: Established a relationship between two tables (Orders and Details) using the **Order ID** column as the common link. This allows you to filter a chart in one table and have the other table instantly update, ensuring all data responds correctly to the slicers.
- **Visualization & Interaction**: Designed a single-page interactive dashboard using dynamic **KPI Cards**, **Slicers**, and **Charts**.

## 📊 Dashboard Features
- **Dynamic KPI Cards**: Instant visibility into core business metrics that respond to the filters.
- **Interactive Controls**: Includes **Slicers** (filters) and **Tooltips** that allow users to hover over any bar or chart to see exact data points instantly.
- **Financial Performance**: Tracks **Profit by Month** to identify seasonal trends and **Profit by Customer** to identify top-buyers.
- **Sales & Operations**: Analyzes the order volume by **Category** and **Sub-category** to see which products are moving the fastest.
- **Geographic Analysis**: A visual breakdown of **Revenue by State** to identify the most profitable regions.

  ![ecommerce_Dashboard](https://github.com/user-attachments/assets/04af30b0-ef80-40c2-b222-973040bcb7a6)


## 💡 Key Insights
- **Top Profitable Regions**: The store has its strongest market presence in **Maharashtra**, **Madhya Pradesh**, and **Uttar Pradesh**, which emerged as the top three revenue-generating regions.
- **Preferred Payment Method**: **Cash on Delivery (COD)** is the dominant payment choice, accounting for **44%** of total orders, suggesting a strong customer preference for offline payments.
- **Category Performance**: **Clothing** is the most profitable category, significantly outperforming both Electronics and Furniture.

## ✔ Strategic Recommendations
- **Regional Focus**: Based on the data, the store should prioritize its marketing in **Maharashtra**, **Madhya Pradesh**, and **Uttar Pradesh**, as these regions drive the highest profitability.
- **Seasonal Strategy**: Since **November** is the peak sales month, a major promotional push should be planned for the fourth quarter, specifically focusing on the **Clothing** category and top-selling products like **Sarees**, **Printers**, and **Bookcases**.
- **Improve COD Efficiency**: Since nearly half of your customers (**44%**) choose **Cash on Delivery (COD)**, the store should improve its cash collection and shipping in top states to make deliveries faster and reduce return orders.

## Conclusion
This project successfully transformed raw e-commerce data into a functional business tool. By connecting multiple tables and creating interactive visuals, I provided a clear view of how different states, payment methods, and product categories impact the store's bottom line. It proves that using **Power BI** can turn thousands of rows of data into simple, actionable insights for any business.
