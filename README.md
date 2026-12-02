# Starbucks Beverage Analysis Dashboard (Power BI)

An interactive Power BI dashboard that analyses Starbucks beverage nutrition (calories, sugar, caffeine, protein) across 9 menu categories and 33 beverages, built from 242 menu records. It also shows where Starbucks operates, using store data for 25,600 locations in 73 countries.

![Dashboard Preview](Images/Dashboard_preview.png)

## Project Overview

Starbucks offers a wide menu, but calories, sugar and caffeine vary sharply between categories. This dashboard summarises those differences so that a user can quickly see which drinks are high in calories or sugar, which deliver the most caffeine, and how the menu is distributed across categories. A global view shows the countries with the most stores. Users can filter the nutrition visuals by protein range and beverage preparation type.

## Objectives

- Compare average calories, sugar and caffeine across beverage categories
- Identify the highest-caffeine beverages
- Show how the menu is distributed across categories
- Show where Starbucks has the most stores worldwide
- Allow filtering by protein range and beverage preparation (size or milk type)

## Dataset

| File | Description | Size |
|---|---|---|
| `Dataset/starbucks.csv` | Nutrition facts per beverage and preparation | 242 rows, 18 columns |
| `Dataset/directory.csv` | Starbucks store locations worldwide | 25,600 rows, 13 columns |


**Key columns (starbucks.csv):** Beverage_category, Beverage, Beverage_prep, Calories, Total Fat, Sugars, Protein, Sodium, Caffeine (mg), and others.

**Data cleaning notes:**
- Caffeine (mg) was stored as text and contained 22 "varies" entries and 1 blank (23 of 242 records). These were converted to blank values, so they are excluded from averages instead of being counted as 0 or deleted. The average caffeine is 89.5 mg.
- Total Fat (g) had one malformed value ("3 2"), corrected to 3.2.
- Column headers contained leading and trailing spaces, which were trimmed.
- From `directory.csv`, only the Country and Store Number columns are used. Country codes were replaced with full names for the top countries.

## Tools Used

- Power BI Desktop (visuals, slicers, custom theme)
- DAX (measures and Top 5 ranking)
- Power Query (data cleaning and type conversion)

## Dashboard Features

- **KPI cards:** Total Beverages (33), Average Sugar (32.96 g), Average Calories (193.87 kcal), Average Caffeine (89.5 mg)
- **Column chart:** Average calories by beverage category
- **Column chart:** Starbucks global presence, the top 7 countries by store count (from `directory.csv`)
- **Donut chart:** Beverage category distribution (number of beverages per category)
- **Bar chart:** Average caffeine by category
- **Top 5 caffeine cards:** The five beverages with the highest average caffeine, ranked with DAX
- **Slicers:** Protein range and beverage preparation

## Key Insights

1. **Calories vary enormously by category.** Smoothies average 282 kcal and Frappuccino Blended Coffee 277 kcal, while plain brewed Coffee averages just 4 kcal.
2. **Calories track sugar closely.** Across all 242 records the correlation between calories and sugar is 0.91, so sugar is the main driver of calorie load.
3. **Caffeine is independent of calories.** The correlation between calories and caffeine is -0.05. High-calorie drinks are not necessarily high in caffeine.
4. **Brewed Coffee delivers the most caffeine.** It averages 293.75 mg, about 3.3 times the menu average of 89.5 mg. Caffe Americano (187.5 mg) and Iced Brewed Coffee (173.3 mg) follow.
5. **Many drinks are very high in sugar.** 47 of 242 records (19%) contain 50 g of sugar or more. Java Chip has the highest average at 62.4 g, while Brewed Coffee, Caffe Americano, Espresso and Tazo Tea contain none.
6. **Caffeine-free options exist outside tea.** Frappuccino Blended Creme contains 0 mg caffeine and Smoothies about 5.6 mg, though both average above 230 kcal.
7. **Classic Espresso Drinks have the widest range.** With 7 distinct beverages, this is the largest category on the menu.
8. **Starbucks is concentrated in a few countries.** The United States holds 13,608 of the 25,600 stores (53%), followed by China (2,734). The top five countries (US, China, Canada, Japan, South Korea) account for 78% of all locations. By ownership, 47% are company-owned, 37% licensed and 16% joint venture.

## DAX Measures Used

```
Avg Caffeine = AVERAGE(starbucks[Caffeine (mg)])

Total Beverages = DISTINCTCOUNT(starbucks[Beverage])

Value N =
VAR T =
    ADDCOLUMNS(
        ALL(starbucks[Beverage]),
        "@v", CALCULATE(
            AVERAGE(starbucks[Caffeine (mg)]),
            ALLEXCEPT(starbucks, starbucks[Beverage])
        )
    )
VAR R =
    TOPN(1, TOPN(N, T, [@v], DESC), [@v], ASC)
RETURN
    MAXX(R, [@v])
```

`Avg Calories` and `Avg Sugar` use the same `AVERAGE` pattern on the Calories and Sugars columns.

`Value N` returns the Nth highest average caffeine across individual beverages (replace N with 1 to 5). The ranking ignores the slicers, so the Top 5 cards always match their labels and images:

| Rank | Beverage | Average caffeine (mg) |
|---|---|---|
| 1 | Brewed Coffee | 293.75 |
| 2 | Caffe Americano | 187.50 |
| 3 | Iced Brewed Coffee (With Classic Syrup) | 173.33 |
| 4 | Shaken Iced Tazo Tea (With Classic Syrup) | 170.00 |
| 5 | Caffe Mocha | 133.75 |

## Notes and Limitations

- Nutrition values are recorded per preparation (size or milk type), so category averages weight each preparation equally.
- 23 records have no caffeine value, so caffeine averages use the remaining 219 records.
- The store data (`directory.csv`) is separate from the nutrition data, so the slicers do not affect the Global Presence chart.
- One beverage named "Coffee" appears under two categories, so the donut slices add up to 34 while the Total Beverages card shows 33 distinct beverages.
- The beverage images in the Top 5 section are illustrative.

## Project Structure

```
Starbucks-PowerBI-Dashboard/
├── Dataset/
│   ├── starbucks.csv
│   └── directory.csv
├── Images/
│   └── (logos, beverage images, Dashboard_preview.png)
├── Starbucks-analysis.pbix
└── README.md
```

## How to Use

1. Download or clone this repository
2. Open `Starbucks-analysis.pbix` in Power BI Desktop
3. If prompted, update the data source paths to the local `Dataset/starbucks.csv` and `Dataset/directory.csv`
4. Use the Protein Range and Beverage Prep slicers to explore the nutrition data

## Inspiration

The visual layout was inspired by a reference dashboard design. The data preparation, DAX measures, chart configuration and analysis were done by me.
