# Zomato Bangalore Restaurant Rating Drivers

An exploratory data analysis of 51,660 restaurant listings across 93 Bangalore localities, examining which factors are associated with higher Zomato ratings. Useful for restaurant owners, the Zomato platform, and investors.

![EDA overview](eda_overview.png)

## Business Problem

Which factors (price, popularity, cuisine, location, table booking, online ordering) are associated with a restaurant getting better ratings on Zomato?

## Dataset

- **Source:** Zomato Bangalore restaurant listings (scraped; 51,717 raw rows, 17 fields)
- **Size after cleaning:** 51,660 restaurant listings
- **Coverage:** 93 localities across Bangalore
- **Ratings:** about 41,600 listings (80.6%) have a numeric rating; the rest are new or unrated. All rating analysis uses only these.

## Tools Used

`Python` `Pandas` `Matplotlib` `Seaborn` `Jupyter Notebook`

## Data Cleaning

- Ratings were stored as strings like `"4.1/5"` and parsed into numeric values
- Price fields contained comma separators (e.g., `"1,200"`) and were converted to numeric values
- Inconsistent categorical labels and missing values were standardized, and duplicates were removed
- Derived features: primary cuisine, cuisine count, review count, and restaurant format

## Approach

Ran univariate, bivariate, and correlation analysis across price, popularity (vote count), cuisine, location, and table-booking/online-ordering availability against restaurant rating, using descriptive statistics and visualizations.

## Key Findings

**Ratings cluster around 3.7** (mean and median 3.7; most listings fall between 3.3 and 4.2)

![Rating distribution](Rating_Distribution.png)

- **Table booking goes with higher ratings:** restaurants that allow table booking average **4.14** vs. **3.62** for those that don't (only 12.5% offer it). This is a correlation, and table booking likely marks upscale formats.
- **Online ordering barely matters:** **3.72** vs. **3.66**.

![Rating by online order](rating_by_online_order.png)

- **Popularity and price show moderate links to rating: votes vs. rating r = 0.434; cost vs. rating r = 0.399. Votes and ratings likely reinforce each other, since well-loved restaurants accumulate votes over time. Table booking shows the largest gap among service features (see above), but a group gap and a correlation aren't directly comparable, so no single "strongest" driver is claimed.
- **Supply is spread across 93 localities:** BTM is the largest with 5,114 listings (about 9.9% of the total).

![Top locations by number of listings](Locations_by_Number_of_Listings.png)

- "North Indian is the most common primary cuisine", and the average rating rises with the number of cuisines offered. Few restaurants offer many cuisines, so treat that pattern as indicative.

![Top 10 cuisines](Top_10_Cuisines.png)

- **Quick bites dominate the format mix.**

![Restaurant type share](Restaurant_Type_Share.png)

## Recommendations

- **Restaurant owners:** treat online ordering as a baseline; consider table booking if it fits your format (booking-enabled restaurants rate higher, though this may reflect upscale formats); favor several complementary cuisines; consider high-rated, lower-density localities for expansion
- **Zomato / platforms:** weight vote count in ranking algorithms, flag low-review restaurants for rating confidence, and support differentiation in saturated hubs
- **Investors:** these are rating patterns only. The data has no revenue or profit, so validate with financial data before investing

## Limitations & Next Steps

- **Snapshot data:** a scraped listing snapshot with no revenue, profit, or dates. About 19% of listings (new or unrated) are excluded from rating analysis.
- **Correlation, not causation:** table booking and price likely reflect restaurant format.
- **Next:** add rank correlations (Spearman) for skewed variables, show sample sizes per group, and join revenue or review-date data to test business impact.

## Repository Structure

```
Restaurant_Rating_Drivers/
├── README.md
├── zomato_bangalore_eda.ipynb
├── requirements.txt
├── zomato_analysis_report.docx
├── Zomato_Analysis_Presentation.pptx
└── images
```

## How to Run

```bash
git clone https://github.com/AkhilKataru/Restaurant_Rating_Drivers.git
cd Restaurant_Rating_Drivers
pip install -r requirements.txt
jupyter notebook zomato_bangalore_eda.ipynb
```

## Data

The raw restaurant data is not included in this repository. It is the publicly available Zomato Bangalore restaurants dataset (51,717 rows, 17 fields). Download it, place the CSV in a `data/` folder, and run the notebook.
