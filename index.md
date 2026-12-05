# Jonathan Malte Daugbjerg

I am a data science student interested in using programming and visualization to make datasets easier to explore and understand. I build analyses and interactive applications, with attention to clear methods and careful interpretation.

## Technical skills

Python · pandas · data cleaning · descriptive statistics · Dash · Plotly · data visualization · Git and GitHub

## Project showcase

### Automobile Sales Across Recession Periods and Selected Year Ranges

**Research question:** How do monthly automobile sales differ between recession and non-recession periods, by vehicle type, and across a selected year range (1980–2023)?

The project uses a synthetic automobile-sales course dataset. Across its 528 monthly records, mean recorded sales are 2,816.8 in non-recession rows and 648.5 in recession rows, a 77.0% lower mean in the recession rows. This is a descriptive difference in the dataset; it does not show that recession conditions caused the difference.

![Mean recorded sales by recession status](assets/mean_sales_by_recession.svg)

This chart compares the arithmetic mean for each recession status and shows the number of monthly records supporting each mean. The group sizes differ (415 non-recession rows and 113 recession rows), so the means summarize the records rather than represent weighted market totals.

![Annual mean recorded automobile sales from 1980 through 2023](assets/annual_mean_sales.svg)

The annual chart shows changes in average monthly recorded sales across the dataset. The key limitation is that the data are synthetic course data, not official automobile-market records; the results cannot be generalized to real-world sales. Some vehicle-type groups during recessions are also very small, making their averages unstable.

**Project repository:** [Automobile Sales project](https://github.com/JonathanDaugbjerg/data-science-project)

**Status:** Ongoing — the analysis and dashboard are prepared; the dashboard’s local browser review and peer feedback are still pending.
