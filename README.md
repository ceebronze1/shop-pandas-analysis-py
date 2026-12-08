# Shop Sales Analysis with Pandas

I built this project to practise data analysis with Python and pandas. It uses sales data from a Ghana phone and accessories shop. I had already answered the same questions in SQL (see my project `shop-sales-sql-analysis`), so this time I used pandas to see if I could get the same answers. I did, and every result matches my SQL work.

Author: Cindy Afia Frimpong

## The data

There are three related tables:

- sales.csv has 150 sales. Each row records the date, the customer, the product, the quantity, the payment method and the discount.
- customers.csv has 30 customers, with their name, region and customer type.
- products.csv has 12 products, with their name, category and unit price.

The tables are linked by customer_id and product_id.

## What I did

The whole analysis is in `shop_analysis.ipynb`, with a short explanation before every step. In the notebook I:

- loaded the three CSV files and checked their size, column types and missing values
- converted the sale dates from text into real dates so I could work with months
- filtered the sales to find the ones paid with Mobile Money
- counted how often each payment method was used
- found the products that sold the most units
- merged the tables to work out revenue by category, by region and by customer
- found the best-selling product in January
- counted how many customers came back to buy more than once
- labelled every sale as Small, Medium or Big

## What I found

- Mobile Money is the most popular way to pay, used in 81 of the 150 sales.
- Phones brought in 178,450 and accessories 24,515, so phones make most of the money.
- Ashanti is the top region, with 93,160 in revenue.
- The top customer is Emmanuel Baidoo, who spent 47,625.
- Tecno Spark 20 made the most money in January, with 11,900.
- 19 of the 21 customers who bought something are repeat buyers.
- Most sales are Small (77) or Medium (71). Only 2 sales are Big.

## What I learned

The biggest lesson was how SQL and pandas relate. Filtering is the pandas version of WHERE, groupby is GROUP BY, merge is JOIN, and pd.cut does the job of CASE WHEN. I also learned that the order of the steps matters: you have to merge the tables first, and only then can you work out revenue or group by category.

## Files

- shop_analysis.ipynb is the full notebook.
- sales.csv, customers.csv and products.csv are the data files.
