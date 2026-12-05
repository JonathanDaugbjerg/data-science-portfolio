# Jonathan Malte Daugbjerg

I am a data science student interested in using programming and visualization to make datasets easier to explore and understand. I build analyses and interactive applications, with attention to clear methods and careful interpretation.

## Technical skills

Python · pandas · data cleaning · descriptive statistics · Dash · Plotly · data visualization · Git and GitHub

## Project showcase

### Automobile Sales Across Recession Periods and Selected Year Ranges

**Research question:** How do monthly automobile sales differ between recession and non-recession periods, by vehicle type, and across a selected year range (1980–2023)?

> **Data and interpretation:** This is a synthetic course dataset, not real automobile-market data. The comparison is descriptive and does not show that recessions caused sales to fall.

**Key finding:** Mean recorded sales were **2,816.8 in non-recession rows** and **648.5 in recession rows**. The recession-row mean was **77.0% lower than the non-recession mean**. The calculation compares the two group means across 415 non-recession records and 113 recession records.

![Mean recorded sales by recession status](assets/mean_sales_by_recession.svg)

The chart shows the mean for each group and the number of monthly records behind it. These are averages of the dataset rows, not weighted market totals.

![Annual mean recorded automobile sales from 1980 through 2023](assets/annual_mean_sales.svg)

The annual chart shows changes in average monthly recorded sales across the dataset. The key limitation is that the data are synthetic course data, not official automobile-market records; the results cannot be generalized to real-world sales. Some vehicle-type groups during recessions are also very small, making their averages unstable.

**Project repository:** [Automobile Sales project](https://github.com/JonathanDaugbjerg/data-science-project)

**Status:** Ongoing — the analysis and dashboard are prepared; the dashboard’s local browser review remains pending.
