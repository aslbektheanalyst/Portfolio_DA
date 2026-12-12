# Exams Analysis

## Overview

This project compares students’ current results with their previous results, provides a definitive analysis, and identifies what they should focus on moving forward.

## Key Analitical Questions

- How do students’ results differ between the two exams?
- Do parental background and family income affect students’ results?
- How do stress levels and sleep schedules affect students’ studies?
- Which student habits are linked to academic performance? (Analyzed using SQL)


## Breaking down

The first notebook, 1cleanup.ipynb, covers the initial data exploration and cleaning. The general analysis charts directly compare the results.

![Visualisation](images/comparison1.png)
![Visualisation](images/comparison2.png)

3rd notebook explains how family background impacts students academic behaviours.

![Visualisation](images/family.png)

The chart in the fourth notebook consists of two equally sized smaller charts: one analyzing sleep schedule differences and the other analyzing stress levels.

![Visualisation](images/sleepxstress.png)


In my [sql analysis file](5_sql_analysis.sql), you’ll find analyses of student performance by study hours and consistency, the helpfulness of practice tests, and many other interesting findings.

![visualizer](images/sql.png)

