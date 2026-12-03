# Why COVID Increased Airbnb Hosts in Manchester, but Not Bookings

New Airbnb hosts in Greater Manchester grew sharply after COVID, but they fill fewer nights. I cleaned 6,575 live listings, used multiple linear regression to find out why, then k-means clustering to find the host groups worth targeting. **Key finding:** being responsive (accepting requests and replying quickly) matters far more than having a profile photo.

**Interactive dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/soheil.esteki7110/viz/WhyCOVIDIncreasedAirbnbHostsinManchesterbutNotBookings/Dashboard4)

[![Dashboard preview](dashboard.png)](https://public.tableau.com/app/profile/soheil.esteki7110/viz/WhyCOVIDIncreasedAirbnbHostsinManchesterbutNotBookings/Dashboard4)

**Tools:** Python (pandas, statsmodels, scikit-learn), Excel, Tableau Public, Google Colab

---

## The question

More people started hosting on Airbnb in Greater Manchester after COVID. But did these new hosts get as many bookings as the hosts who were already there? And if not, what separates busy listings from quiet ones?

I focused on things a host can control, such as replying quickly or verifying their ID, because that is where a host could actually change something.

## Key findings

1. **More new hosts, fewer bookings each.** Among hosts still listed in 2025, 41% more joined in 2022 to 2024 than in 2017 to 2019. Listings from post-COVID hosts have occupancy about 6.5 percentage points lower than listings from hosts who joined in 2015 to 2019.
2. **Being responsive matters most.** Holding price, room type, borough and host size equal:
   - Accepting 90%+ of booking requests: **+9.8 points** occupancy
   - Replying to 90%+ of messages: **+6.3 points**
   - Identity verified: **+3.4 points**
   - Usually replying within an hour: **+3.3 points**
   - Writing a host bio: **+2.1 points**
   - Having a profile photo: no clear link (the confidence interval crosses zero)
3. **Price and host type matter too.** A 10% higher price is linked to about 0.8 points lower occupancy. Hosts with 2+ listings have about 6.8 points lower occupancy per listing than single-listing hosts.
4. **The model explains part of the picture.** R² is 0.21, which is normal for this kind of data. Most of the variation comes from things not in the dataset, such as photo quality, exact location and seasonality.

## Data

- **Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), Greater Manchester listings, scraped 26 September 2025
- **Rows:** 7,418 in the file. I kept the 6,575 listings from the latest scrape (`source = "city scrape"`), from 3,215 hosts. The regression uses 6,538 listings after removing rows with missing values and prices over £2,000 a night.
- **Occupancy:** Inside Airbnb's `estimated_occupancy_l365d` (estimated nights booked in the last 12 months, based on reviews), shown as a % of the year. It is capped at 255 nights, so the maximum is 69.9%.
- **Licence:** Inside Airbnb data is shared under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). The file in this repo is an edited version of the original listings file.

## Method

1. **Cleaning (Excel and Python):** kept live listings only, converted response and acceptance rates to numbers, and created occupancy as a percentage.
2. **Trust signals:** six yes/no signals that the host controls: ID verified, profile photo, bio, replies within an hour, response rate 90%+, acceptance rate 90%+. I left out Superhost status and review scores on purpose, because hosts earn them through past bookings, so using them to explain bookings would be circular. The six signals are also added up into a 0 to 6 trust score for the dashboard.
3. **Multiple linear regression (OLS):** occupancy against the six signals, with controls for price (logged), room type, number of guests, years hosting, multi-listing hosts and borough. Standard errors are clustered by host, because one host's listings are not independent of each other.
4. **K-means clustering:** grouped hosts into four segments by occupancy, trust score, number of listings, price and years hosting (silhouette score 0.23, so the groups overlap a fair amount).
5. **Dashboard:** built in Tableau Public to show the change in hosts over time, occupancy by group, and the regression results as a coefficient chart with confidence intervals.

## Limitations

- **This shows association, not cause.** For example, busy hosts may find it easier to accept requests, rather than accepting requests causing more bookings.
- **Occupancy is an estimate** from reviews, not real booking data.
- **Timing effect.** Many post-COVID hosts have not had a full year on the platform yet, which pulls their 12-month occupancy down. Part of the 6.5 point gap comes from this, not from worse performance.
- **One snapshot.** The data only includes hosts still listed in September 2025. Hosts who joined before COVID and later left are not counted, so the growth in new hosts is likely overstated.

## Files

| File | What it is |
|---|---|
| `data/Edited_listings.xlsx` | Cleaned Inside Airbnb listings for Greater Manchester |
| `notebooks/airbnb_regression.ipynb` | Multiple regression in Python, with notes on each step |
| `results/regression_results.xlsx` | Full regression output: model summary and all coefficients |
| `results/coefficients.csv` | Coefficient table used for the Tableau chart |
| `tableau/` | Tableau workbook (.twbx) |
| `images/dashboard.png` | Dashboard screenshot |

## How to run the regression

The easiest way is Google Colab, so nothing needs to be installed.

1. Open [`notebooks/airbnb_multi-regression.ipynb`](notebooks/airbnb_multi-regression.ipynb) and click **Open in Colab**, or upload it at [colab.research.google.com](https://colab.research.google.com).
2. Upload `data/Edited_listings.xlsx` using the folder icon on the left.
3. Click **Runtime > Run all**.

To run it on your own computer instead:

```bash
pip install pandas numpy statsmodels openpyxl jupyter
jupyter notebook notebooks/airbnb_regression.ipynb
```

Put `Edited_listings.xlsx` in the same folder as the notebook, or change the file path in the first code cell.

## About me

I'm Soheil Esteki, a data analyst based in the UK. [LinkedIn](https://www.linkedin.com/in/soheil-esteki-b670901a4/) · [Tableau Public](https://public.tableau.com/app/profile/soheil.esteki7110)

Data credit: [Inside Airbnb](https://insideairbnb.com/)
