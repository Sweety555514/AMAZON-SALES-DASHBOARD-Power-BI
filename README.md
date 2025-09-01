# Amazon Sales Dashboard Project Power BI #

I recently worked on an Amazon Sales Dashboard Project using Power BI, where I transformed raw sales data into meaningful insights. 

 This project was not just about creating visuals—it was about building an end-to-end data story with KPIs, DAX, and time-based analysis.

Key Focus Areas


✨ Tool Used → Power BI (Power Query, Data modeling, DAX, Visualizations)<br/>
✨ Data Cleaning & Modeling → Built relationships between tables, handled missing values, and structured data for analysis.<br/>
✨ Date Table → Created a custom Date Table in Power BI to properly arrange months in ascending order (Jan–Dec), ensuring clean trend analysis.<br/>
✨ KPIs Designed → Total Sales, Total Profit, Total Quantity Sold, Average Order Value, Customer Count.

DAX Measures Implemented


✨ Total Sales = SUM(Sales[Sales Amount])<br/>
✨ Total Profit = SUM(Sales[Profit])<br/>
✨ Average Order Value = DIVIDE([Total Sales], [Customer Count])<br/>
✨ YoY Growth = CALCULATE([Total Sales], DATEADD(Date[Date], -1, YEAR))<br/>
✨ Running Total = CALCULATE([Total Sales], FILTER(ALL(Date), Date[Date] <= MAX(Date[Date])))

What I Explored in the Dashboard


✨ Regional Insights → Compared sales across states & regions.<br/>
✨ Category & Sub-category Breakdown → Identified top-performing products.<br/>
✨ Time Analysis → Used date table + DAX to track sales monthly & yearly.<br/>
✨ Profitability Trends → Checked which categories drive revenue vs profit.<br/>
✨ Customer Insights → Measured repeat orders and customer contribution to sales.

 Key Learnings

 
✨ A well-structured Date Table makes reporting smooth and professional.<br/>
✨ DAX measures add flexibility for advanced KPIs like YoY growth and Running Totals.<br/>
✨ Data visualization is not just about charts—it’s about storytelling for better decisions.

 Why It Matters

✨ This project shows how (Power BI + DAX + Date Table) can transform raw data into actionable insights. Businesses can easily identify sales trends, profitable categories, and customer behavior—helping them take data-driven decisions.
