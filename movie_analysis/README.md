# TOP movie analysis

## Overview

This project of mine explores the IMDb Top 1000 dataset to understand how release decades, box office gross, and director influence relate to movie ratings. Python notebooks clean and prepare the data, categorizing films into revenue tiers and decade groups. Visualizations and decade-by-decade breakdowns extend the analysis by comparing average ratings, tracking box office growth, and identifying the highest-grossing films of each era.

## Key Analitical Questions

- How have average IMDb ratings evolved across different release decades?
- How has box office gross revenue changed from the 1920s to the 2010s?
- Which films and directors achieved the highest box office gross in each decade?
- How are top-rated movies distributed across different box office revenue tiers (Low, Moderate, High, Blockbuster)?
- Is there a relationship between a film's box office earnings and its critical rating?


## Breaking down

First, I cleaned the dataset in [the first file](1cleanup.ipynb). The general analysis file shows that average movie ratings stayed close to 8.0 out of 10, while box-office revenue continued to rise. This may suggest growing audience interest in movies over time.

![Visualisation](images/ratings.png)
![Visualisation](images/boxoffice.png)

To analyze genre distribution in the 3rd file, multi-genre strings were separated using .str.split(", ") and expanded into individual rows via .explode(). The resulting counts were aggregated to isolate the top 10 genres—grouping the remainder into an "Others" category—and rendered as a proportional treemap using squarify.plot() with calculated percentage labels.

![Visualisation](images/genres.png)

The charts in the 4th - directors file illustrate the financial relationship between director earnings and top-grossing films. The first chart shows the top 10 directors by total earnings, led by Christopher Nolan with $217M across 8 films and Steven Spielberg with $181M across 13 films. The second chart compares the top 5 highest-grossing films with the personal earnings their directors received.

![Visualisation](images/dirs.png)
![Visualisation](images/movies.png)

A film’s box-office performance may also depend on its lead actor. Using the actor and movie data, I, in the 5th file, compared the ten featured actors by counting how many of their films were box-office hits and how many were flops.

![Visualisation](images/actors.png)

You can find more insights in my [SQL analysis](6_sql_analysis.sql). It explores whether higher ratings are associated with greater box-office revenue, which genres generate the most profit, and more.

![Visuals](images/sql.png)

