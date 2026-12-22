<div align="center">

<img src="docs/images/banner.webp" alt="Automobiles Dashboard: 205 cars on one Power BI page, covering price, power and fuel" width="100%" />

**An interactive Power BI page for exploring what drives the price of 205 cars.**

<img src="https://img.shields.io/badge/Power%20BI-B45309?style=for-the-badge" alt="Power BI" />
<img src="https://img.shields.io/badge/Power%20Query-B45309?style=for-the-badge" alt="Power Query" />
<img src="https://img.shields.io/badge/DAX-B45309?style=for-the-badge" alt="DAX" />

</div>

<img src="docs/images/dashboard.webp" alt="Power BI dashboard with charts for price by aspiration, fuel type, horsepower, body style and drive wheels" width="100%" />

## What it shows

| Question | Answer in the data |
|---|---|
| Which body style is most common? | Sedans, 96 of the 205 cars, then 70 hatchbacks |
| How many cars run on diesel? | 20. They average 15,838, against 13,000 for petrol |
| Does a turbo cost more? | Yes, on average: 16,298 against 12,611 |
| Which drive wheels cost most? | Rear-wheel drive, at 19,911 on average |

The averages come straight from [`automobiles_data.csv`](automobiles_data.csv).

## Open it

1. Download [`Automobiles Dashboard.pbix`](Automobiles%20Dashboard.pbix).
2. Open it in Power BI Desktop, which is free and runs on Windows.
3. Click any bar or slice to filter the rest of the page.

## Limitations

- The card labelled "Average Car Price" shows 3M, which is the **total** price of all the cars. The real average is about 13,277.
- Most charts add prices up, so groups with more cars look bigger. Use the averages above to compare groups.

## Related

The same data, explored with SQL: [Automobiles Analysis](https://github.com/MahmoudNagiubX/Automobiles-Analysis).

## Data

[Kaggle automobile dataset](https://www.kaggle.com/datasets/mrushan3/automobile-dataset)

## Author

Built by **Mahmoud Nagiub**, Software Engineering student at the Egyptian Chinese University. More projects on [my GitHub profile](https://github.com/MahmoudNagiubX).
