## Read Data
## Process Data

Mapping Document - Master Data Tables to Dimensions  
* Type 1 Dimension  

| Target Table  |  Target Column  | Source Table |  Source Column  |        Description           |
| ------------- | --------------- | ------------ | --------------  | ---------------------------- | 
| dim_customers |                 | customers    |                 | Get all columns from Source  |
| dim_customers | batch_id        |
| dim_customers | batch_date      |              |                 | Date on which data is loaded |
| dim_products  | product_id      | products     | product_id      |                              |
| dim_products  | product_name    | products     | product_name    |                              |
| dim_products  | product_price   | products     | product_price   |                              |
| dim_products  | category_id     | categories   | category_id     |                              |
| dim_products  | category_name   | categories   | category_name   |                              |
| dim_products  | department_id   | departments  | department_id   |                              |
| dim_products  | department_name |              |                 |                              |
| dim_products  | batch_id        |              |                 |                              |
| dim_products  | batch_name      |              |                 |                              |
 
Mapping Document - Transaction Tables to Facts  

|     Target Table        |    Target Column    | Source Table |  Source Column  |        Description           |
| ----------------------  |-------------------- | ------------ | --------------  | ---------------------------- | 
| fact_product_revnue_dly | outstanding_revenue |              |                 | Just store the date part of ignoring time stamp. (e.g: 20140101) |
| fact_product_revnue_dly | outstanding_revenue |              |                 | Just store the date part of i|