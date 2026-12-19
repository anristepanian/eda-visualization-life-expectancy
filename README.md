# Life Expectancy 2000 to 2015: Explorative Data Analysis and Visualizations

Where do people live longest, who gained the most between 2000 and 2015, and what factors are associated with these trends?

## Findings

Between 2000 and 2015, life expectancy converged across countries. The spread between countries (standard deviation) fell from 10.3 to 8.1 years, and countries that started lower gained more (r = -0.66 between starting level and gain). Only 9 of 183 countries ended 2015 with a lower life expectancy than in 2000. The largest gains were in Zimbabwe (+21.0 years), Eritrea (+19.4), Zambia (+18.0), Botswana (+17.9) and Rwanda (+17.8). Despite this convergence, the median gap between Developed and Developing countries barely changed (10.3 to 10.0 years).

Across countries, mean years of schooling and mean life expectancy are strongly related (r = 0.77).

Developing countries: within a country over time, HIV/AIDS has the strongest negative association with life expectancy (about -1.8 years per +1 SD), followed by alcohol (about -0.4 years). In the random forest, evaluated on held-out countries, Adult Mortality, HIV/AIDS and Income composition of resources matter most.

Developed countries: Adult Mortality dominates the random forest, followed by Income composition of resources. Most within-country regression estimates have wide confidence intervals that include zero, so few firm conclusions can be drawn here.

These are associations, not causal effects. Adult Mortality is closely related to life expectancy by construction, so its importance should be read with care. Missing values in several indicators were imputed.

## What the Notebook Does

`main.ipynb` runs top to bottom in four steps.

1. **Setup & data.** Load the Life Expectancy (WHO) dataset (Rajarshi, 2017), tidy column names, check missing values (share missing is plotted).
2. **Cleaning & imputation.** Some cleaning techniques were inspired by Bowman (2019).
   - Drop rows with no life expectancy value (10 rows).
   - Interpolate each indicator within its country across years.
   - Fill leftover gaps in the lower-missingness columns with the median of the country's Status group.
   - Fill any remaining gaps with scikit-learn's `IterativeImputer`.
3. **Exploration & analysis.**
   - Static maps of mean life expectancy and of the 2000 to 2015 change, worldwide and for six regions.
   - Distribution, Developed vs. Developing comparison, yearly trend, animated per-country lines inspired by Kanuri (2022).
   - Spearman correlations of *changes* from 2000 to 2015.
   - Separate analyses for **Developed** and **Developing** countries:
     - correlation decomposition: pooled, between-country, within-country, and time-detrended;
     - scatter plots of the top predictors;
     - a within-country (country fixed effects) regression with country-clustered 95% confidence intervals;
     - a random forest with permutation importance, validated on **held-out countries** (5-fold group split).
4. **Dashboard.** Compare classification schemes for the map (equal interval, quantiles, Fisher-Jenks, and the custom bins used; the custom bins are 55 / 61 / 66 / 71 / 76 / 81), then build and save the Bokeh dashboard (Bokeh Development Team, 2014).

## Installation

```bash
pip install -r requirements.txt
```

## Usage and Setup

To reproduce the analysis in this project, follow these steps to set up the data and run the Jupyter Notebook.

1. Download the dataset using the link in the [Dataset and Attribution](#dataset-and-attribution) section below.
2. Extract the downloaded archive (if zipped), create `dataset/` folder in the root directory and move the files there, so your project structure looks like this:
   ```text
   project-root/
   ├── dataset/
   │   └── Life Expectancy Data.csv
   └── main.ipynb
   ```
3. Download and open `main.ipynb`, then run all cells to execute the workflow.

### Interactive Dashboard

Open `figures/interactive_dashboard.html` in any browser (no server needed). It has four linked views:

| View | What it shows |
|---|---|
| World map | Mean life expectancy per country, seven classes (countries without data stay grey) |
| Ranked bars | Gain in life expectancy 2000 to 2015, one bar per country |
| Scatter | Schooling vs. mean life expectancy, with a trend line |
| Line chart | Selected countries in red against all others in gray, plus the Developed / Developing medians |

**How to use it:** hover for details, click a country (shift + click to add more) or drag a box to select. Every view highlights the same selection.

## Project Structure After the Execution of All Cells

```
.
├── main.ipynb
├── dataset/
│   └── Life Expectancy Data.csv
└── figures/
    ├── interactive_dashboard.html
    ├── life_expectancy_dynamics.html     # animated per-country lines
    ├── continents/                       # regional maps
    ├── correlations/                     # heatmaps
    └── countries/
        ├── developed/                    # decomposition, fixed effects, random forest
        └── developing/
```

## Dataset and Attribution

This project analyzes the **[Life Expectancy (WHO)](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)** dataset, which tracks health, immunization, mortality, and economic factors across 193 countries from 2000 to 2015.

* **Data Compilation:** KumarRajarshi (via Kaggle)
* **Original Data Sources:** World Health Organization (Global Health Observatory) & United Nations
* **Size:** 2,938 rows × 22 columns


### References

* Bokeh Development Team (2014). *Bokeh: Python library for interactive visualization.* https://bokeh.org
* Bowman, P. [@philbowman212]. (2019). *Life expectancy: Exploratory data analysis* [Source code]. Kaggle. https://www.kaggle.com/code/philbowman212/life-expectancy-exploratory-data-analysis
* Dattani, S., Rodés-Guirao, L., Ritchie, H., Ortiz-Ospina, E., & Roser, M. (2023). *Life expectancy*. Our World in Data. Retrieved December 12, 2026, from https://ourworldindata.org/life-expectancy?insight=life-expectancy-has-increased-across-the-world#key-insights
* Kanuri, V. S. [@varunsaikanuri]. (2022). *Life expectancy visualization* [Source code]. Kaggle. https://www.kaggle.com/code/varunsaikanuri/life-expectancy-visualization
* Rajarshi, K. (2017). *Life expectancy (WHO)* [Data set]. Kaggle. https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who

## Authors

The project was developed by [Anri Stepanian](https://github.com/anristepanian)