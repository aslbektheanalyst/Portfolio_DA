# Washington House Sales Analysis

## Overview

This project of mine explores Washington home sales to understand how location, size, condition, age, and property features relate to home prices. Python notebooks clean and prepare the data, then use charts to compare prices across cities and property types. SQL queries extend the analysis by comparing price per square foot, estimating feature premiums, and finding homes priced below their city averages.

## Key Questions

- Which cities offer the best value based on average price per square foot?
- Which homes are priced at least 20% below their city's average price per square foot?
- How do living space and home condition relate to sale prices?
- Do renovated homes and homes with waterfront access or a view sell at a premium?
- How does home age relate to median sale price?


## Breaking down

In general analysis file the chart shows a clear relationship between home size and sale price: larger homes generally sell for more.
Waterfront homes tend to appear among the higher-priced properties.
The highlighted range focuses the comparison on the middle 80% of home sizes.

![Visualisation](images/general.png)

This basically shows most homes in this area sold for under $5 million.


The third notebook compares median home prices across cities to help buyers find locations within their budget. Medina has the highest median price, while Skykomish has the lowest.

![Visualisation2](images\price_cities.png)


The fourth notebook helps explain price differences across the market by comparing home prices based on features such as waterfront access, views, renovations, basements, and property age.

![Visualisation3](images\fts.png)

This visualisation shows renovated houses are usually cheaper than the others. You can see the stats clearly on the 4th sql code of [this file](5_sql_analysis.sql) in this project. Result: 
![result](images\result_sql.png)


