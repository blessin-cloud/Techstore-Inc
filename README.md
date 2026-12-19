### Project overview
  - [data source](data-source)
  - [tools](tools)
  - [data cleaning and preparation](data-cleaning-and-preparation)
  - [exploratory data analysis](exploratory-data-analysis)
  - [data analysis](data-analysis)
  - [results](results)
    

## Data source
   The primary dataset used for this analysis is from AWE 
      - [Download here](https://drive.google.com/file/d/1TFyN9xFnEOKFB-lSsMKdWz9N9jGd4o9N/view?usp=drive_link)
      - [2](https://drive.google.com/file/d/1TFyN9xFnEOKFB-lSsMKdWz9N9jGd4o9N/view?usp=drive_link)
      - [3](https://drive.google.com/file/d/1AerrVsJbKieqZ4bj1X4x778nVQk3iyHd/view?usp=drive_link)
      - [4](https://drive.google.com/file/d/1yIXMooVDB5JqaDtNAF6FYggU4ekdPTL9/view?usp=drive_link)
## Tools
MYSQL
## Data cleaning and preparation
 1. No duplicate values
 2. No missing values
 3. The date format was standardized
## Exploratory data analysis
it aims at the following;
1. to improve sales performance
2. optimize inventories
3. understand customer behaviour
## Data analysis
      select c.customername,p.productname, o.quantity,(o.quantity * p.price) as totalamount  from customers as cross join products as p
      inner join orders as o on c.customerid=o.customerid
## results
1. john smith is the highest customer by sales
2. USA is the region with the highest sales by $29,420
3. laptop pro 14 generates the highest revenue by $37k
4. smartphone x are the most ordered products by 110 quantities
   
