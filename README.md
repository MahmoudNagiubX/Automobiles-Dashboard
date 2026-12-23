<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="Automobiles Dashboard: 205 cars on one Power BI page, covering price, power and fuel" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/tool-Power%20BI-B45309?style=flat-square" alt="tool: Power BI" />
  <img src="https://img.shields.io/badge/data-205%20cars-B45309?style=flat-square" alt="data: 205 cars" />
  <img src="https://img.shields.io/badge/format-.pbix-B45309?style=flat-square" alt="format: .pbix" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#findings"><b>Findings</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a> &nbsp;•&nbsp; <a href="#limitations"><b>Limitations</b></a>
</p>

<p align="center">
  <img src="docs/images/dashboard.webp" alt="Power BI dashboard with charts for price by aspiration, fuel type, horsepower, body style and drive wheels" width="100%" />
</p>

## Overview

An interactive Power BI page for exploring what drives the price of 205 cars. Click any bar or slice and the rest of the page follows.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/animated/filter-dark.svg" />
    <img src="docs/animated/filter-light.svg" alt="A cursor clicks the turbo filter and the average price bars change." width="100%" />
  </picture>
</p>

The same data is explored with SQL in [Automobiles Analysis](https://github.com/MahmoudNagiubX/Automobiles-Analysis).

## Findings

| Question | Answer in the data |
| :--- | :--- |
| Which body style is most common? | Sedans, 96 of the 205 cars, then 70 hatchbacks |
| How many cars run on diesel? | 20. They average 15,838, against 13,000 for petrol |
| Does a turbo cost more? | Yes, on average: 16,298 against 12,611 |
| Which drive wheels cost most? | Rear-wheel drive, at 19,911 on average |

The averages come straight from [`automobiles_data.csv`](automobiles_data.csv).

## Built with

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-B45309?style=for-the-badge" alt="Power BI" />
  <img src="https://img.shields.io/badge/Power%20Query-B45309?style=for-the-badge" alt="Power Query" />
  <img src="https://img.shields.io/badge/DAX-B45309?style=for-the-badge" alt="DAX" />
</p>

## Getting started

1. Download [`Automobiles Dashboard.pbix`](Automobiles%20Dashboard.pbix).
2. Open it in Power BI Desktop, which is free and runs on Windows.
3. Click any bar or slice to filter the rest of the page.

## Limitations

- The picture here was taken before a correction. Its "Average Car Price" card shows 3M, the total price of all the cars. The file now shows the average, about 13,277.
- Most charts add prices up, so groups with more cars look bigger. Use the averages above to compare groups.

## Data

The data comes from the [Kaggle automobile dataset](https://www.kaggle.com/datasets/mrushan3/automobile-dataset).

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
