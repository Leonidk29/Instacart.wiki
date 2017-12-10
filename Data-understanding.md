#  Gathering data
## Outline data requirements
We need data about customers purchase history. Minimal data that we need to make predictions is to know for every customer which products they have previously purchased.
## Verify data availability
The data is available at https://www.kaggle.com/c/instacart-market-basket-analysis/data.
## Define selection criteria
We will be using files provided here: https://www.kaggle.com/c/instacart-market-basket-analysis/data. The dataset is a relational set of files describing customers’ orders over time. Most relevant to this project is probably file order_products_*.csv which specifies which products were purchased in each order. The file contains fields order_id, product_id, add_to_card_order, reordered. Last field shows whether the customer has a previous order that contains this products.
## Describing data
The dataset consists of 6 csv file:  
aisles.csv – has two fields – aisle_id, aisle  
departments.csv – has two fields – department_id, department  
order_products_prior.csv – contains fields order_id, product_id, add_to_card_order, reordered, specifies which products were purchased in each order, contains previous order content for all customers.  
order_products_train.csv – same fields as in previous file but contains train set orders only.  
Orders.csv – tells to which set (prior, train, test) an order belongs.  
Products.csv – product_id, products_name, aisle_id, department_id  
Description of fields:  
order_id = order identifier, nominal  
user_id = customer identifier, nominal  
eval_set = which evaluation set this order belongs in, nominal  
order_number = the order sequence number for this user (1 = first, n = nth), ordinal  
order_dow = the day of the week the order was placed on, ordinal  
order_hour_of_day = the hour of the day the order was placed on, ordinal  
days_since_prior_order = days since the last order, capped at 30 (with NAs for order_number = 1), ratio  
product_id = product identifier, nominal  
add_to_cart_order = order in which each product was added to cart, ordinal  
reordered = 1 if this product has been ordered by this user in the past, 0 otherwise, nominal  
product_name = name of the product, nominal  
aisle_id = aisle identifier, nominal  
department_id = department identifier, nominal  
aisle = the name of the aisle, nominal  
department = the name of the department, nominal  
## Exploring data
Number of different users (in orders.csv): 206209  
Average number of orders made by a customer: 16.59037  
Max order size made by a customer: 100  
Min order size made by a customer: 4  
Number of products: 49688  
Number of departments: 21  
Number of aisles: 134  
Number of products never reordered (in order_products_train): 8947  
Average number of times a product was reordered (by different customers): 21.18508  
Maximum number of times a product was reordered (by different customers): 16557 (Banana)  
## Verifying data quality
Couldn’t find any signs that would indicate data quality problems.