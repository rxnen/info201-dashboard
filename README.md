# info201-dashboard

## Project Overview

Our group is interested in exploring the relationship between sleep quality and graduation rate, including analyzing patterns across US states as a whole.

## Data Documentation

Official column information is available for both sources:

-   CDC PLACES measure definitions and methods: <https://www.cdc.gov/places>
-   CDC PLACES data set page with column descriptions: <https://data.cdc.gov/d/swc5-untb>
-   College Scorecard data dictionary and technical documentation: <https://collegescorecard.ed.gov/data/documentation/>

The most important variables for our project are:

-   `short_sleep_pct`: average percent of adults sleeping under 7 hours across a state's counties, which is our measure for sleep.
-   `avg_grad_rate`: average 6 year graduation rate for colleges in each state that are focused on bachelors degrees. This is how we measure college success.
-   `num_counties` and `num_colleges`: how many counties and colleges were counted between both datasets, which helps indicate how trustworthy each state's figures are.

## Potential Biases and Human Rights Principles

Our combined data is missing several things. First, our sleep numbers cover all adults, not college students. States also have differences in income, health, and age in ways we do cannot measure, which may have a higher impact on graduation rate than sleep. Additionally, these graduation rates leave out part-time and transfer students, who are more often lower-income or older.

Regarding privacy, both sources release only grouped numbers, so de-anonymization is very unlikely. On transparency, explainability, and accountability, both are datasets published by the federal government for the public, with published methods. Fairness and non-discrimination is definitely a concern, because state averages could be used to label whole regions unfairly. This is especially the case when few schools are counted in a given state. Safety and security risk is low since nothing is personal. For human control of technology, our analysis only describes patterns and makes no decisions. Professional responsibility means we must state our limits and avoid claiming cause and effect. For promotion of human values, the project aims to support student well-being, not rank or blame states.
