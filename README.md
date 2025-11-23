# SQL_Proj_Consumer_goods
Problem Statement
Atliq Hardwares, a leading computer hardware manufacturer based in India with a global presence, is seeking to enhance its data analytics capabilities. The management has observed a lack of sufficient insights for making swift, data-driven decisions. To address this, they plan to expand their data analytics team by recruiting several junior data analysts. Tony Sharma, the Data Analytics Director, aims to find candidates proficient in both technical and interpersonal skills. To evaluate these abilities, he has organized a SQL challenge.

1. ASK
Director: Mr. Tony Sharma

Questions:
Provide the list of markets in which customer "Atliq Exclusive" operates its business in the APAC region.
What is the percentage of unique product increase in 2021 vs. 2020? The final output contains these fields : unique_products_2020, unique_products_2021 & percentage_chg.
Provide a report with all the unique product counts for each segment and sort them in descending order of product counts? The final output contains 2 fields: segment & product_count.
Follow-up: Which segment had the most increase in unique products in 2021 vs 2020? The final output contains these fields: segment, product_count_2020, product_count_2021 & difference.
Get the products that have the highest and lowest manufacturing costs? The final output should contain these fields: product_code, product & manufacturing_cost.
Generate a report which contains the top 5 customers who received an average high pre_invoice_discount_pct for the fiscal year 2021 and in the Indian market. The final output contains these fields: customer_code, customer & average_discount_percentage.
Get the complete report of the Gross sales amount for the customer “Atliq Exclusive” for each month. This analysis helps to get an idea of low and high-performing months and take strategic decisions. The final report contains these columns: Month, Year & Gross sales Amount.
In which quarter of 2020, got the maximum total_sold_quantity? The final output contains these fields sorted by the total_sold_quantity, Quarter & total_sold_quantity.
Which channel helped to bring more gross sales in the fiscal year 2021 and the percentage of contribution? The final output contains these fields: channel, gross_sales_mln & percentage.
Get the Top 3 products in each division that have a high total_sold_quantity in the fiscal_year 2021? The final output contains these fields: division, product_code, product, total_sold_quantity & rank_order.
2. PREPARE
Data Storage:
[Resume Project Challenge 04] The public dataset is completely available on the Code basis website platform where it stores and consolidates all available datasets for analysis. The specific individual datasets at hand can be obtained at this link below: https://codebasics.io/challenge/codebasics-resume-project-challenge

Data Organized:
The dataset is taken from the AtliQ. Thanks to the AtliQ for providing datasets for public access which is a great learning asset - feel free to explore them here. This dataset contains only gdb023' (atliq_hardware_db) database and 1 text file (meta_data)

3. PROCESS
Tools Used:
MySQL
Power BI
Data Used:
dim_customers, dim_product, fact_gross_price, fact_manufacturing_cost, fact_pre_invoice_deductions, fact_sales_monthly

About Data:
This file provides a comprehensive overview of the tables found in the 'gdb023' (atliq_hardware_db) database. It includes information for six main tables:

dim_customer: contains customer-related data
dim_product: contains product-related data
fact_gross_price: contains gross price information for each product
fact_manufacturing_cost: contains the cost incurred in the production of each product
fact_pre_invoice_deductions: contains pre-invoice deductions information for each product
fact_sales_monthly: contains monthly sales data for each product.
Column Description for dim_customer table:

customer_code: The 'customer_code' column features unique identification codes for every customer in the dataset. These codes can be used to track a customer's sales history, demographic information, and other relevant details. For example, the codes could look like '70002017', '90005160', and '80007195' respectively.
customer: The 'customer' column lists the names of customers, for example 'Atliq Exclusive', 'Flipkart', and 'Surface Stores' etc.
platform: The 'platform' column identifies the means by which a company's products or services are sold. "Brick & Mortar" represents the physical store/location, and "E-Commerce" represents online platforms.
channel: The 'channel' column reflects the distribution methods used to sell a product. These methods include "Retailers", "Direct", and "Distributors". Retailers refer to physical or online stores that sell products to consumers. Direct sales refer to sales made directly to consumers through a company's website or other direct means, and distributors refer to intermediaries or middlemen between the manufacturer and retailer or end consumers.
market: The 'market' column lists the countries in which the customer is located.
region: The 'region' column categorizes countries according to their geographic location, including "APAC" (Asia Pacific), "EU" (Europe), "NA" (North America), and "LATAM" (Latin America).
sub_zone: "The 'sub_zone' column further breaks down the regions into sub-regions, such as "India", "ROA" (Rest of Asia), "ANZ" (Australia and New Zealand), "SE" Southeast Asia), "NE" (Northeast Asia), "NA" (North America), and "LATAM" (Latin America)."
Column Description for dim_product table:

product_code: The 'product_code' column features unique identification codes for each product, serving as a means to track and distinguish individual products within a database or system.
division: The 'division' column categorizes products into groups such as "P & A" (Peripherals and Accessories), "N & S" (Network and Storage) and "PC" (Personal Computer).
segment: The 'segment' column categorizes products further within the division, such as "Peripherals" (keyboard, mouse, monitor, etc.), "Accessories" (cases, cooling solutions, power supplies), "Notebook" (laptops), "Desktop" (desktops, all-in-one PCs, etc), "Storage" (hard disks, SSDs, external storage), and "Networking" (routers, switches, modems, etc.).
category: The 'category' column classifies products into specific subcategories within the segment.
product: The 'product' column lists the names of individual products, corresponding to the unique identification codes found in the 'product_code' column.
variant: The "variant" column classifies products according to their features, prices, and other characteristics. The column includes variants such as "Standard", "Plus", "Premium" that represent different versions of the same product.
Column Description for fact_gross_price table:

product_code: The 'product_code' column features unique identification codes for each product.
fiscal_year: The 'fiscal_year' column contains the fiscal period in which the product sale was recorded. A fiscal year is a 12-month period that is used for accounting purposes and often differs from the calendar year. For Atliq Hardware, the fiscal year starts in September. The data available in this column covers the fiscal years 2020 and 2021.
gross_price: The 'gross_price' column holds the initial price of a product, prior to any reductions or taxes. It is the original selling price of the product.
Column Description for fact_manufacturing_cost:

product_code: The 'product_code' column features unique identification codes for each product
cost_year: The "cost_year" column contains the fiscal year in which the product was manufactured.
manufacturing_cost: The "manufacturing_cost" column contains the total cost incurred for the production of a product. This cost includes direct costs like raw materials, labor, and overhead expenses that are directly associated with the production process.
Column Description for fact_pre_invoice_deductions:

customer_code: The 'customer_code' column features unique identification codes for every customer in the dataset. These codes can be used to track a customer's sales history, demographic information, and other relevant details. For example, the codes could look like '70002017', '90005160', and '80007195' respectively.
fiscal_year: The "fiscal_year" column holds the fiscal period when the sale of a product occurred.
pre_invoice_discount_pct: The "pre_invoice_discount_pct" column contains the percentage of pre-invoice deductions for each product. Pre-invoice deductions are discounts that are applied to the gross price of a product before the invoice is generated, and typically applied to large orders or long-term contracts.
Column Description for fact_sales_monthly:

date: The "date" column contains the date when the sale of a product was made, in a monthly format for 2020 and 2021 fiscal years. This information can be used to understand the sales performance of products over time.
product_code: The "product_code" column contains a unique identification code for each product. This code is used to track and differentiate individual products within a database or system.
customer_code: The 'customer_code' column features unique identification codes for every customer in the dataset. These codes can be used to track a customer's sales history, demographic information, and other relevant details. For example, the codes could look like '70002017', '90005160', and '80007195' respectively.
sold_quantity: The "sold_quantity" column contains the number of units of a product that were sold. This information can be used to understand the sales volume ofproducts and to compare the sales volume of different products or variants.
fiscal_year: The "fiscal_year" column holds the fiscal period when the sale of a product occurred.
Data Cleaning & Transformation:
In PowerBI, Replace Newzealand with New Zealand.
Performing data validation of all the datasets.
4. ANALYZE
Prob 1:

SELECT  distinct market from dim_customer
where customer = 'Atliq Exclusive' and
region = 'APAC'


prob 2:
with unique_products as(
select fiscal_year,count(distinct product_code) as unique_products 
from fact_sales_monthly
group by fiscal_year)
select uq_2020.unique_products as unique_products_2020,
 uq_2021.unique_products as unique_products_2021 ,
 round(((uq_2021.unique_products_2021 - uq_2020.unique_products_2020)
 *100/uq_2020.unique_products_2020),2) as percentage_chg
 from unique_products uq_2020
 join unique_products uq_2021
 where uq_2020.fiscal_year=2020 and
 uq_2021.fiscal_year =2021
 

 prob 3 :

SELECT segment,
count(distinct product_code) as product_count 
from dim_product
group by segment
order by product_count desc

prob 4 :

with product_count as (
select  p.segment,count(distinct p.product_code) as product_count,
fs.fiscal_year
from dim_product p
join fact_sales_monthly fs
on p.product_code = fs.product_code
where fs.fiscal_year in (2020,2021)
group by p.segment,fs.fiscal_year)
select
p_2020.segment, p_2020.product_count as product_count_2020,
p_2021.product_count as product_count_2021,
(p_2021.product_count - p_2020.product_count) as difference
from product_count p_2020
join product_count p_2021
on p_2020.segment = p_2021.segment
where p_2020.fiscal_year =2020 and
p_2021.fiscal_year = 2021
order by difference desc

prob 5 :

SELECT mc.product_code,mc.manufacturing_cost,p.product from
fact_manufacturing_cost mc join
dim_product p on
mc.product_code = p.product_code
  where mc.manufacturing_cost = (select max(manufacturing_cost) 
  from fact_manufacturing_cost) or mc.manufacturing_cost =
  (select min(manufacturing_cost) 
  from fact_manufacturing_cost);

prob 6 :

select pd.customer_code,d.customer,round(avg(pd.pre_invoice_discount_pct),2)*100
 as Average_discount_pct
from fact_pre_invoice_deductions pd
join dim_customer d on
d.customer_code = pd.customer_code 
where pd.fiscal_year = 2021 and d.market = "India"
group by d.customer_code,d.customer
order by Average_discount_pct desc
limit 5;

prob 7 :

 with joint_table as (
 SELECT fm.product_code,monthname(fm.date) as month ,fm.sold_quantity,fm.fiscal_year as year
from fact_sales_monthly fm join
dim_customer dc on
dc.customer_code = fm.customer_code 
where customer =  "Atliq Exclusive")
select month, year ,round((jt.sold_quantity * fg.gross_price),2) as gross_sales_amount
from joint_table jt join
fact_gross_price fg on
jt.product_code = fg.product_code

prob 8 :

with cte as (select fiscal_year,date,month(date) as month_no,
case
when month(date) in (9,10,11) then 'Q1'
when month (date) in (12,1,2) then 'Q2'
when month (date) in (3,4,5) then 'Q3'
ELSE 'Q4' END AS Quarter,
sum(sold_quantity) as Total_Sold_quantity
from fact_sales_monthly 
where fiscal_year = '2020'
 group by quarter)
SELECT Quarter, Total_Sold_quantity from cte
 ORDER BY Total_Sold_Quantity desc;


prob 9 :

with cte1 as ( select s.customer_code,s.fiscal_year, s.sold_quantity*g.gross_price as gross_sales_mln,c.channel
from fact_sales_monthly s
join fact_gross_price g on
s.product_code = g.product_code and
s.fiscal_year  = g.fiscal_year  
join dim_customer c on
s.customer_code = c.customer_code
where s.fiscal_year = '2021'),
cte2 as ( select channel, round(sum(gross_sales_mln),2) as gross_sales_mln
from cte1 group by channel)
select channel,gross_sales_mln,
round(gross_sales_mln/sum(gross_sales_mln)over()*100,2)as percentage from cte2
order by percentage desc
limit 1

prob 10 :

with cte1 as( select p.division, p.product_code,p.product ,s.sold_quantity,s.fiscal_year
from dim_product p join fact_sales_monthly s on
p.product_code = s.product_code
where s.fiscal_year = '2021'),
cte2 as( select division, product_code,product ,
sum(sold_quantity) as Total_Sold_Quantity from cte1 
group by division,product_code,product),
cte3 as ( select division, product_code,product ,Total_Sold_Quantity,rank()
 over(partition by division order by Total_Sold_Quantity desc) as RNK from cte2)
 select * from cte3 where rnk <='3'
 order by division , rnk;

