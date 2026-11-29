# amazon-india-dashboard
Interactive Amazon India sales dashboard with KPIs, charts, filters and insights.

Amazon India Dashboard

An interactive, single-page sales dashboard built for a management audience. It gives a non-technical manager a clear view of sales, profit, products, order status, payments, fulfilment and state-wise performance in one place.

Internship project · Sapphire IQ

Dashboard screenshot

Business question

How is the business performing, which products and states drive it, and how many orders are being lost to returns and cancellations?

What the dashboard shows
Section	What it covers
1. Overall Performance	Total sales, profit, orders, units sold, average order value, profit margin %, monthly sales and profit trend
2. Categories & Products	Sales, profit and units by category, top 10 products by sales
3. Order Status & Loss	Delivered, shipped, returned and cancelled orders, return rate %, cancellation rate %, sales value lost, returns and cancellations by category
4. Payment, Fulfilment & States	Sales and profit by payment method and by fulfilment method, state-wise sales, profit and orders

Every section has a Key insights box that rewrites itself in plain English when the filters change.

Features
Filters for date range, category, state, payment method, fulfilment method and order status
Option to leave cancelled and returned orders out of the sales figures
Light and dark mode that follow your device
Works on desktop and mobile
One HTML file, with no installation needed
How to use
Download index.html (or Amazon_India_Dashboard.html).
Open it in any web browser (an internet connection is needed to load the charting library).
Use the tabs to switch sections and the filters to explore the data.
Dataset
10,000 order records, January 2024 to August 2026
Fields: order date, category, product, quantity, sales (INR), profit (INR), payment method, fulfilment method, order status, ship state
5 categories, 10 states, 4 order statuses
Key definitions
Orders: one row of data is counted as one order
Average order value: total sales ÷ total orders
Profit margin %: total profit ÷ total sales
Return rate % / Cancellation rate %: returned (or cancelled) orders ÷ total orders
Cancelled and returned orders carry ₹0 profit in the data. By default their sales value is included in total sales, and the checkbox filter removes them
Built with

HTML, CSS, JavaScript and Chart.js

Author

THARIZ HAMZA - inkedin.com/in/thariz-hamza-596987375/

