# Online Retail Sales: Power BI Dashboard

A full BI case study, from raw data to finished report, built on the **UK Online Retail** dataset from Kaggle. I made it as a portfolio project to show how I approach **data cleaning, modeling and dashboard design** in Power BI.

Open `My Project.pbix` in Power BI Desktop to explore the full report.

## Dashboard pages

### Sales Dashboard (landing page)

![Sales Dashboard landing page](images/1_sales_dashboard.png)

*The overview: total sales, invoices, AOV, customers and return rate across the top, with monthly sales, top products, sales by country, return rate by month, and Month, Day and Hour filters.*

### Customer Analysis

![Customer Analysis page](images/2_customer_analysis.png)

*Customers grouped into RFM segments, the customers with the most returns, and customer count by month.*

### Location Analysis

![Location Analysis page](images/3_location_analysis.png)

*AOV by country, a sales heatmap by hour and weekday, and a sales map whose tooltip shows each country's KPIs and RFM mix.*

## How I prepared the data

* **Better data types for a smaller, faster model.** I changed text columns to numeric wherever I could, which cuts model size and speeds up the report.
* **Invoice status split from invoice number.** One column mixed letters and numbers (for example `C12345`), and the letter meant the invoice was cancelled. I moved the letter into its own True/False **IsReturn** flag and turned the rest into a **numeric invoice ID**. The business meaning stays, and the column now works in the model.
* **Missing Customer IDs kept, not deleted.** Many rows had no Customer ID. I **kept these rows** so sales, product and country totals stay accurate. For **customer analysis (RFM and segmentation)** I left them out, so "anonymous" buyers don't bias the segments.

## How I modeled the data and wrote the DAX

* **Star schema.** One main sales fact table, with separate dimensions for **Date, Customer, Product, Time and Location**. The relationships stay simple and the model is easy to grow.
* **RFM calculated in DAX.** Instead of computing RFM once in Power Query, I calculated **Recency, Frequency, Monetary and the RFM scores in DAX**. The segments update on their own when you filter by date, country and so on.
* **Segment labels kept apart from the raw data.** A small **Customer Segmentation table** maps RFM scores to labels such as Champions, Loyal, At Risk and Lost. Slicers look cleaner and the logic is easier to maintain.
* **One measure table for all KPIs.** Total Sales, AOV, Return Rate and the other main metrics live in a single measure table, which keeps the model organized and easy to extend.

## How I designed the report

The report has **three pages**, and each one answers one question.

* **Sales Dashboard (landing page): what is happening in the business?** Headline KPIs (Sales, Invoices, AOV, Customers, Return Rate), monthly sales, top products, sales by country and return rate by month, plus global filters (Month, Day, Hour) and buttons that link to the other pages.
* **Customer Analysis: who are our customers?** An RFM segmentation donut chart, the top returning customers and customer count by month. The aim is to understand customer value and engagement.
* **Location Analysis: where and when do we sell?** AOV by country, an Hour × Day sales heatmap to spot peak times, and an interactive map with a tooltip showing KPIs and the RFM mix for each country.

Across all pages I kept the page flow simple, used a small color palette, and wrote labels in business language instead of technical terms.
