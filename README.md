# Housing Prices and Crime in Chicago

**CS 418 Final Project | Fall 2026**  
**Team Lorentz Factor**

**Team Members:** Simon Temirgali, Anthony Martinez, Joonho Ma, Ajani Lazo, Hector Castro

## Question

For this project, we wanted to see whether Chicago neighborhoods with higher home prices tend to have lower crime rates, and whether housing data can help predict how much crime an area has.

We looked at all 77 Chicago community areas using crime reports, residential property sales, population data, and income data from 2021 onward.

## Key Findings

- When we first compared housing prices with raw crime counts, there was almost no relationship between the two (Pearson −0.03, Spearman −0.12). This is mostly because larger community areas tend to have more reported crime simply because more people live there.
- After adjusting crime by population, the relationship became much stronger. The Spearman correlation was −0.63 for overall crime and −0.69 for violent crime, with both results having p < 0.001.
- Our machine learning models also performed better than simple baseline predictions:
  - **Violent share of crime:** Linear regression had an MAE of 3.27 compared with 4.66 for the baseline, with R² = 0.46.
  - **High vs. low violent-share areas:** Logistic regression reached 75.5% accuracy with an AUC of 0.845, compared with a 50.7% majority-class baseline.
  - **Crime rate per 1,000 residents:** Ridge regression reached R² = 0.50 using housing-price features and R² = 0.55 after adding income data, compared with a baseline R² of −0.09.
- These results show a relationship between housing prices and crime, but they do not prove that one directly causes the other. Other neighborhood factors, such as income, likely affect both.

## Repository Contents

| File | Description |
| --- | --- |
| `CS418Final.ipynb` | Final notebook with data cleaning, EDA, statistical analysis, machine learning, maps, and discussion |
| `ProgressReport.ipynb` | Progress report notebook from earlier in the semester |
| `community_area_table.csv` | Cleaned dataset with one row for each Chicago community area |
| `requirements.txt` | Python packages needed to run the project |
| `README.md` | Project overview and setup instructions |

## Data

The original datasets are too large to store directly in this repository. Raw data files should be downloaded separately and placed inside a local `data/` folder at the root of the project.

The filenames should match the configuration cell in `CS418Final.ipynb`. If your downloaded files have different names, update the paths in that configuration cell.

| Dataset | Source | Expected Filename |
| --- | --- | --- |
| Crimes, 2001 to Present | City of Chicago Data Portal | `Crimes_-_2001_to_Present_20261031.csv` |
| Assessor Parcel Sales | Cook County Data Portal | `Assessor_-_Parcel_Sales_20261031.csv` |
| Assessor Parcel Universe (Current) | Cook County Data Portal | `Assessor_-_Parcel_Universe_(Current)_20261101.csv` |
| ACS 5-Year Data by Community Area (2023) | City of Chicago Data Portal | `ACS_5_Year.csv` |
| Community Area Boundaries | City of Chicago Data Portal | `community_areas.geojson` |

## How to Run

Clone the repository:

```bash
git clone https://github.com/VeritasiumS/Housing_Crime.git
cd Housing_Crime
```

Create a virtual environment:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Create a `data` folder:

```bash
mkdir data
```

Place the raw datasets listed in the **Data** section inside the `data` folder.

Then start Jupyter:

```bash
jupyter lab
```

Open `CS418Final.ipynb` and run all cells from top to bottom.

## Methods

- **Statistical analysis:** Pearson correlation, Spearman rank correlation, and housing-price quartile comparisons.
- **Machine learning:** Linear regression, ridge regression, random forest, logistic regression, and SVM.
- **Evaluation:** We compared the models against simple baselines using repeated 5-fold cross-validation across the 77 community areas.
- **Visualizations:** Histograms, scatter plots with fitted trends, quartile comparisons, and choropleth maps.

## Limitations

There are a few limitations to keep in mind:

- We only have 77 community areas, so the sample size is relatively small.
- The ACS population and income data is from 2023, while the crime and housing data covers 2021–2026.
- Housing prices are not adjusted for inflation.
- Condos and single-family homes are grouped together.
- Areas like Fuller Park and the Loop can have unstable crime-per-resident rates because of small residential populations or large daytime populations.
- Reported crime does not always perfectly represent the actual amount of crime taking place.

## Credits

Presentation template by Slidesgo, with icons by Flaticon and graphics by Freepik.