# Sales Analysis

## Overview

This project of mine analyzes a company’s sales data to identify its best-selling products, understand its customer demographics, and explore ways to better serve customers across age groups.

## Key Analitical Questions

- When do sales and profits peak for each product?
- Which customer age groups does each sales representative serve?
- How are sales distributed across payment methods?
- Which product categories does each agent focus on, and how do they perform?


## Breaking down

The [first notebook](1cleanup.ipynb) covers the initial data exploration and cleaning. The general analysis notebook then examines peak sales periods for each product category.

![Visualisation](images/periods.png)

The third notebook builds on this analysis with two heatmaps: one showing which product categories each sales representative handles, and another showing the age groups they serve. These visualizations help identify categories and customer groups receiving less attention and where to focus future sales efforts.

![Visualisation](images/categories.png)
![Visualisation](images/ages.png)


The final chart of this notebook examines payment methods and shows how their use is distributed across sales representatives.

![Visualisation](images/results.png)


Visit my [sql analysis](4sql_analysis.sql) for full sales breakdown for each month of each year, high revenue products with low profit margins and a lot more.
