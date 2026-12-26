# Page View Time Series Visualizer

freeCodeCamp **Data Analysis with Python** Certification — Project 4.

## Description

Visualize daily page views on the freeCodeCamp.org forum from 2016-05-09 to 2019-12-03 (`fcc-forum-pageviews.csv`) using pandas, matplotlib, and seaborn — a line chart, a monthly bar chart grouped by year, and year-wise/month-wise box plots — to understand patterns and yearly/monthly growth.

## What was done

- Imported the data with `parse_dates` and set the `date` column as the index
- Cleaned the data by filtering out days in the top and bottom 2.5% of page views (1,238 days remain)
- Line plot (`line_plot.png`): daily page views over time
- Bar plot (`bar_plot.png`): average daily page views per month, grouped by year, with a Months legend
- Box plots (`box_plot.png`): Year-wise Box Plot (Trend) and Month-wise Box Plot (Seasonality), with months ordered Jan–Dec

## Run

```bash
pip install -r requirements.txt
python main.py
```

`main.py` generates `line_plot.png`, `bar_plot.png`, and `box_plot.png`, and runs the unit tests in `test_module.py` automatically.
