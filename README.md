# Housing Prices and Crime in Chicago

CS 418 Final Project | Fall 2026
Team Lorentz Factor

Team Members: Simon Temirgali, Anthony Martinez, Joonho Ma, Ajani Lazo, Hector Castro

## Question
For this project, we wanted to see whether Chicago neighborhoods with higher home prices tend to have lower crime rates, and whether housing data can help predict how much crime an area has.

We looked at all 77 Chicago community areas using crime reports, residential property sales, population data, and income data from 2021 onward.

## Key Findings

- When we first compared housing prices with raw crime counts, there was almost no relationship between the two (Pearson −0.03, Spearman −0.12). This is mostly because larger community areas tend to have more reported crime simply because more people live there.
- After adjusting crime by population, the relationship became much stronger. The Spearman correlation was −0.63 for overall crime and −0.69 for violent crime, with both results having p < 0.001.
- Our machine learning models also performed better than simple baseline predictions:
  - Violent share of crime: Linear regression had an MAE of 3.27 compared with 4.66 for the baseline, with R² = 0.46.
  - High vs. low violent-share areas: Logistic regression reached 75.5% accuracy with an AUC of 0.845, compared with a 50.7% majority-class baseline.
  - Crime rate per 1,000 residents: Ridge regression reached R² = 0.50 using housing-price features and R² = 0.55 after adding income data, compared with a baseline R² of −0.09.
- These results show a relationship between housing prices and crime, but they do not prove that one directly causes the other. Other neighborhood factors, such as income, likely affect both.

## Repository Contents

| File | Description |
| --- | --- |
| `CS418Final.ipynb` | Final notebook with data cleaning, EDA, statistical analysis, machine learning, maps, and discussion |
| `ProgressReport.ipynb` | Progress report notebook from earlier in the semester |
| `community_area_table.csv` | Cleaned dataset with one row for each Chicago community area |
| `requirements.txt` | Python packages needed to run the project |
| `README.md` | Project overview and setup instructions |



