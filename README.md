# The Changing Face of HIV in California

**An interactive dashboard on who is diagnosed with, living with, and dying with HIV in California, 2010–2023.**

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/gaayathrimathuria/hiv-aids-in-california/HEAD?urlpath=voila/render/dashboard.ipynb)

**[▶ Launch the live dashboard](https://mybinder.org/v2/gh/gaayathrimathuria/hiv-aids-in-california/HEAD?urlpath=voila/render/dashboard.ipynb)**. Binder builds the environment on demand, so the first launch can take a few minutes.

## A quick snapshot of charts

![Race breakdown of diagnoses](assets/screenshot.png)

## Linda's infographic

![Infographic displaying key takeaways from dashboard](assets/infographic.png)

## Key findings

- **More Californians are living with HIV every year.** The number grew from about 115,600 in 2010 to 143,300 in 2023, even though new diagnoses fell over the same period (5,358 in 2010 vs. 4,948 in 2023).
- **The burden falls unevenly across racial groups.** In 2023, Latine Californians accounted for 57% of new diagnoses but about 39% of the state population. Black Californians accounted for 15% of new diagnoses but about 5% of the population.
- **People living with HIV are getting older.** The share aged 55 and over rose from 20% in 2010 to 44% in 2023. This reflects how effective treatment has turned HIV into a long-term condition.
- **Women with HIV died at a higher rate than men in most years**, even though men make up 86% of people living with HIV. The gap largely tracks transmission method: injection drug use has the highest death rate, and a larger share of women were infected that way.
- **COVID-19 left a visible mark.** New diagnoses dropped to 4,174 in 2020, likely reflecting reduced testing rather than less transmission, and deaths among people with HIV rose sharply from 2020 onward.

## What's in the dashboard

| Section | What it shows |
|---|---|
| **A Deeper Look at Diagnoses** | Incidence and prevalence rates over time, broken down by race, plus an icon array comparing each group's share of the population to its share of new diagnoses |
| **A Generation of Living Cases** | How the age makeup of people living with, newly diagnosed with, or dying with HIV has shifted |
| **A Deeper Look at Deaths** | Death rates by gender and transmission method, with a toggle to compare against all Californians |
| **A Disparity in Death Risk** | Deaths per 1,000 people living with HIV for each demographic group, over time |

Every panel is interactive (dropdowns, toggles, and hover detail), and the COVID-19 period is highlighted throughout.

## Tools

**Python, Jupyter Notebook**

**pandas** for cleaning, joining, and rate calculations 
**plotly** for charts 
**ipywidgets** for interactivity 
**Voilà** to serve the notebook as a web app 
**Binder** for free hosting

## Data

- **HIV surveillance data:** [California Department of Public Health, *HIV/AIDS Cases*](https://catalog.data.gov/dataset/hiv-aids-cases-5805c). Three tables (persons living with HIV, persons newly diagnosed, and deaths of persons diagnosed with HIV), each with one row per year × category × group.
- **Population estimates:** California population by county, age, sex, and race/ethnicity, used to calculate rates per 100,000. The 117 MB source file is reduced to `data/pop_by_group.csv` by [`scripts/build_pop_by_group.py`](scripts/build_pop_by_group.py).

**Caveats:** Deaths are from all causes, not only HIV. Age and location are recorded at different moments in each table (year end, diagnosis, or death). Groups with very small counts are left out of rate charts because their rates are unstable. "Multiple races" is excluded because changes in how race is recorded make its trends unreliable.

## Run it locally

```bash
git clone https://github.com/gaayathrimathuria/hiv-aids-in-california.git
cd hiv-aids-in-california
pip install -r requirements.txt
voila dashboard.ipynb
```

## Project structure

```
dashboard.ipynb                  # the final dashboard (served by Voilà)
data/                            # CDPH HIV tables + precomputed population totals
scripts/build_pop_by_group.py    # builds data/pop_by_group.csv from the raw population file
notebooks/exploration/
  01_data_cleaning.ipynb         # missing-value checks and joining the three tables
  02_exploratory_analysis.ipynb  # rates, merges, and first-pass charts
  03_chart_prototypes.ipynb      # early versions of the dashboard charts
  04_age_and_fatality_prototypes.ipynb
```

## Team

| | Contributions |
|---|---|
| **Gaayathri Mathuria** | Turned the team's exploratory analysis into the dashboard and built its first version, including the incidence-by-race chart, race icon array, and gender and transmission death-rate panels. Redesigned the incidence/prevalence and age charts as interactive Plotly visuals, and led the color scheme and visual design. |
| **Katya Pribram** | Created the original age stacked area chart, the *Disparity in Death Risk* panel, the research-question cards, and the transmission donut chart, and refined the dashboard's formatting. |
| **Leah Ye** | Created the original incidence and prevalence chart, the research-question cards, and the transmission donut chart, and refined the dashboard's formatting. |
| **Linda Le** | Designed the project infographic. |

Built for Project 2 of DS 2023 at the University of Virginia.

<details>
<summary><b>Original research questions</b></summary>

1. How prevalent have HIV and AIDS been in California over time (since 2010)?
   1. What is the relationship between the number of new cases and time?
      1. What is the total number of new diagnoses each year?
   2. What is the relationship between the number of existing cases and time?
      1. What is the total number of persons living with HIV/AIDS in each year?
   3. Do certain districts have greater numbers of new and existing cases?
      1. What are the total new and living cases for each county across 2010-2023?
2. Does HIV (and AIDS) have a greater impact on certain demographics (age, race, gender, etc.) than others?
   1. Are there any demographics that have consistently higher counts of new and existing cases across the several years?
      1. What are the new and living counts for each group within age, race/ethnicity, and current gender each year?
   2. Are certain transmission methods more prevalent among certain demographics?
      1. What is the count for each transmission method within each gender category as well as for children?
3. Do certain demographics have a higher risk of dying from HIV and/or AIDS?
   1. Do certain demographics have higher death counts across several years?
      1. What is the death count for each group within age, race/ethnicity, and current gender in each year?
   2. Do certain demographics have higher death counts relative to overall cases within that demographic across several years?
      1. What is the ratio of deaths to living cases for each group in each year?
4. How have deaths from HIV and AIDS in California changed over time (since 2010)?
   1. Have deaths increased or decreased each year?
      1. What is the total number of deaths in each year?
   2. How have deaths changed relative to the number of overall cases?
      1. What is the ratio of deaths to new and living cases each year?

</details>
