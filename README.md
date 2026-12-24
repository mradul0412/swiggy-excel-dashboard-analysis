# swiggy-excel-dashboard-analysis
Interactive Excel dashboard analysing 197,430 Swiggy dish listings across 28 Indian cities — KPIs, PivotTables, slicers, charts, ratings, pricing and customer sentiment insights.
# Swiggy Dashboard — Excel Data Analysis

![Swiggy Dashboard Preview](dashboard-preview.jpg)

An interactive Microsoft Excel dashboard analysing **197,430 Swiggy dish listings** across **28 states and 28 cities in India** (January–August 2025). The dashboard brings KPIs, charts, a map and slicers together on one screen, so restaurant, dish, price, rating and customer-sentiment patterns can be understood in a few clicks.

## Key KPIs

| KPI | Value |
| --- | ---: |
| Total dish listings | 197,430 |
| Restaurants | 984 |
| Cities covered | 28 |
| Average rating | 4.34 / 5 |
| Average dish price | ₹269 |
| Median dish price | ₹229 |
| Positive sentiment | 88.3% |

## Dashboard features

- KPI cards for total listings, restaurants, cities, average rating and average price
- State slicer to filter the complete dashboard
- India map for state-wise comparison
- Monthly performance trend (Jan–Aug 2025)
- Top food categories and Top 5 restaurants
- Customer sentiment analysis — Positive, Neutral and Negative
- Restaurant rating distribution
- Separate sheets for the dashboard, calculations, raw data and project information

## Main insights

- **Karnataka / Bengaluru** contributes the highest number of listings: **20,077**.
- Customer response is mostly positive — **88.3% positive sentiment** and an average rating of **4.34/5**.
- **McDonald's (13,530)** and **KFC (12,961)** have the highest listing counts among restaurants.
- Monthly listings remained stable through Jan–Aug 2025, with January highest at **25,398** and February lowest at **23,296**.
- The median dish price is **₹229**, while the average is **₹269**, showing that some premium dishes pull the average upward.

## Workbook structure

| Sheet | Purpose |
| --- | --- |
| `DashBoard` | Main visual dashboard with KPIs, charts, map and slicer |
| `Connection` | PivotTables and KPI calculations |
| `Swiggy Data` | Raw dataset with 197,430 rows and 11 columns |
| `About Dashboard` | Project information and navigation |

## Dataset columns

`State` · `City` · `Order Date` · `Restaurant Name` · `Location` · `Category` · `Dish Name` · `Price (INR)` · `Rating` · `Rating Count` · `Sentiment`

> Note: Each row represents one dish listing record, not one complete customer order.

## Tools and techniques used

- Microsoft Excel
- Excel Tables and PivotTables
- PivotCharts and slicers
- Formulas and conditional formatting
- Dashboard design with shapes, icons and a dark Swiggy-inspired theme

## How to use

1. Download `Swiggy_DashBoard.xlsm` from this repository.
2. Open it in Microsoft Excel and enable macros if Excel asks.
3. Start from the `DashBoard` sheet.
4. Select any state from the slicer to update the dashboard view.

## Presentation

A 12-slide project presentation is included in this repository: `swiggy-dashboard-presentation.pdf`.

## Author

**Mradul Yadav**  
Aspiring Data Analyst | Excel • Python • Data Visualisation

---

If you found this project useful, consider giving the repository a ⭐.
