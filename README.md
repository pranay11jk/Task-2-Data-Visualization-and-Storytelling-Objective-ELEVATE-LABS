Dataset Information

Dataset Name: Superstore Sales Dataset
Source: Kaggle / Sample Superstore Dataset
File Format: .csv

🧮 Columns Used:
Column Name	Description
Order ID	Unique identifier for each order
Order Date	Date when the order was placed
Ship Date	Date when the order was shipped
Ship Mode	Shipping type (Standard, Second Class, First Class, Same Day)
Customer ID	Unique ID of the customer
Customer Name	Name of the customer
Segment	Customer segment (Consumer, Corporate, Home Office)
Country	Country of the sale
City	City where the order was placed
State	State where the order was placed
Postal Code	Postal code of the customer
Region	Sales region (East, West, Central, South)
Product ID	Unique identifier for each product
Category	Category of the product (Furniture, Office Supplies, Technology)
Sub-Category	Sub-category of the product (e.g., Chairs, Phones, Binders)
Product Name	Name of the product
Sales	Sales revenue from the product
Quantity	Number of units sold
Discount	Discount applied to the product
Profit	Profit earned from the sale
⚙️ Data Transformation (Power Query Steps)

Loaded data into Power BI.

Changed data types:

Dates: Order Date, Ship Date → Date

Numerical columns: Sales, Quantity, Discount, Profit → Decimal Number

Removed unnecessary columns like Row ID.

Handled null values (removed or replaced where necessary).

Created calculated columns:

Profit Margin = Profit / Sales

Days to Ship = Ship Date - Order Date

📈 Visualizations Created
1. Sales by Category

Chart Type: Bar Chart

Description: Displays total sales across Furniture, Office Supplies, and Technology.

Insight: Technology contributes the highest sales among all categories.

2. Profit by Category

Chart Type: Column Chart

Description: Shows profitability of each category.

Insight: Technology has the highest profit, while Furniture shows the least.

3. Sales by Ship Mode

Chart Type: Pie Chart

Description: Visualizes total sales distributed across shipping modes.

Insight: Standard Class accounts for the majority of orders.

4. Top Customers by Sales

Chart Type: Bar Chart

Description: Displays top customers contributing most to total sales.

Insight: A small group of customers generate a significant portion of revenue.

5. Quantity by Segment

Chart Type: Area Chart

Description: Compares total quantities purchased by Consumer, Corporate, and Home Office segments.

Insight: Consumer segment leads in total quantity purchased.

6. Profit and Sales by Region

Chart Type: Map

Description: Geographic visualization showing profit and sales across U.S. regions.

Insight: Western and Eastern regions show higher profitability.

7. Profit by Sub-Category

Chart Type: Horizontal Bar Chart

Description: Displays profit distribution among product sub-categories.

Insight: Phones and Copiers are top profit-generating sub-categories.

8. Sales and Profit Trend Over Years

Chart Type: Line Chart

Description: Tracks sales and profit from 2014 to 2017.

Insight: Both sales and profit show steady growth year over year.

9. Discount vs Profit Scatter Plot

Chart Type: Scatter Chart

Description: Relationship between discount levels and profit margins.

Insight: High discounts negatively impact profits.

10. Sales by Category and City

Chart Type: Clustered Column Chart

Description: Displays the count of postal codes across cities for each category.

Insight: Certain cities dominate sales within each product category.

📊 Dashboard Features

✅ Dynamic filters for Year, Region, Ship Mode, and Category.
✅ Multiple visual interactions for comparative analysis.
✅ KPI visuals showing Total Sales, Total Profit, and Total Quantity Sold.
✅ Geographic insights with Power BI Map visuals.

🎯 Key Insights

Technology category leads in both sales and profit.

Standard Class shipping is most frequently used.

Consumer segment contributes the highest order volume.

High discounts significantly reduce profits.

West region performs best overall in sales and profit.

🧠 Tools & Technologies

Power BI Desktop

Power Query Editor

DAX (Data Analysis Expressions)

Dataset: Superstore Sales CSV
