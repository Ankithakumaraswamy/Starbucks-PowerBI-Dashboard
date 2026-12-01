# Starbucks Beverage Analysis Dashboard (Power BI)

An interactive Power BI dashboard that analyses Starbucks beverage nutrition (calories, sugar, caffeine, protein) across 9 menu categories and 33 beverages, built from 242 menu records.

![Dashboard Preview](<img width="1147" height="642" alt="Dashboard_preview" src="https://github.com/user-attachments/assets/b79e0902-c414-4aee-a4e0-b4f67d5a8ac7" />
)

## Project Overview

Starbucks offers a wide menu but calories, sugar and caffeine vary sharply between categories. This dashboard summarises those differences so that a user can quickly see which drinks are high in calories or sugar, which deliver the most caffeine, and how the menu is distributed across categories. Users can filter by protein range and beverage preparation type.

## Objectives

- Compare average calories, sugar and caffeine across beverage categories
- Identify the highest-caffeine and highest-calorie beverages
- Show how the menu is distributed across categories
- Allow filtering by protein range and beverage preparation (size or milk type)

## Dataset

| File | Description | Size |
|---|---|---|
| `data/starbucks.csv` | Nutrition facts per beverage and preparation | 242 rows, 18 columns |
| `data/directory.csv` | Starbucks store locations worldwide | 25,600 rows, 13 columns |


**Key columns (starbucks.csv):** Beverage_category, Beverage, Beverage_prep, Calories, Total Fat, Sugars, Protein, Sodium, Caffeine (mg), and others.

**Data cleaning notes:**
- Caffeine (mg) was stored as text and contained 22 "varies" entries and 1 blank (23 of 242 records). These are counted as 0 in the Average Caffeine KPI (81 mg). Excluding them, the average is 89.5 mg.
- Total Fat (g) had one malformed value ("3 2") that required correction.
- Column headers contained leading and trailing spaces, which were trimmed.
- `directory.csv` was explored for store distribution but is not used in the dashboard visuals.

## Tools Used

- Power BI Desktop (visuals, slicers, custom theme)
- DAX (measures and dynamic Top 5 ranking)
- Power Query (data cleaning and type conversion)

## Dashboard Features

- **KPI cards:** Total Beverages (33), Average Sugar (33.02 g), Average Calories (194.30 kcal), Average Caffeine (81 mg)
- **Area chart:** Average calories by beverage category
- **Column chart:** Top beverages by average calories
- **Donut chart:** Beverage category distribution
- **Bar chart:** Average caffeine by category
- **Top 5 caffeine cards:** Dynamic DAX values ranked across categories
- **Slicers:** Protein range and beverage preparation

## Key Insights

1. **Calories vary enormously by category.** Smoothies average 282 kcal and Frappuccino Blended Coffee 277 kcal, while plain brewed Coffee averages just 4 kcal.
2. **Calories track sugar closely.** Across all 242 records the correlation between calories and sugar is 0.91, so sugar is the main driver of calorie load.
3. **Caffeine is independent of calories.** The correlation between calories and caffeine is -0.05. High-calorie drinks are not necessarily high in caffeine.
4. **Brewed Coffee delivers the most caffeine.** It averages 293.75 mg, about 3.6 times the menu average of 81 mg. Caffe Americano (187.5 mg) and Iced Brewed Coffee (173.3 mg) follow.
5. **Many drinks are very high in sugar.** 47 of 242 records (19%) contain 50 g of sugar or more. Java Chip has the highest average at 62.4 g, while Brewed Coffee, Caffe Americano, Espresso and Tazo Tea contain none.
6. **Caffeine-free options exist outside tea.** Frappuccino Blended Creme contains 0 mg caffeine and Smoothies about 5 mg, though both average above 230 kcal.
7. **Classic Espresso Drinks have the widest range.** With 7 distinct beverages, this is the largest category on the menu.

**Supplementary store data (directory.csv):** 25,600 locations across 73 countries. The United States holds 13,608 stores (53%), and the top five countries (US, China, Canada, Japan, South Korea) account for 78% of all locations. By ownership, 47% are company-owned, 37% licensed and 16% joint venture.

## DAX Measures Used

```
Avg Calories = AVERAGE(starbucks[Calories])

Total Beverages = DISTINCTCOUNT(starbucks[Beverage])

Value N =
VAR T =
    ADDCOLUMNS(
        ALLSELECTED(starbucks[Beverage Category]),
        "@v", [Avg Caffeine]
    )
VAR R =
    TOPN(1, TOPN(N, T, [@v], DESC), [@v], ASC)
RETURN
    MAXX(R, [@v])
```

`Value N` returns the Nth highest average caffeine across categories (replace N with 1 to 5). Similar `AVERAGE` measures are used for sugar and caffeine.

## Project Structure

```
Starbucks-PowerBI-Dashboard/
├── data/
│   ├── starbucks.csv
│   └── directory.csv
├── images/
│   └── (logos, beverage images, dashboard_preview.png)
├── Starbucks-analysis.pbix
└── README.md
```

## How to Use

1. Download or clone this repository
2. Open `Starbucks-analysis.pbix` in Power BI Desktop
3. If prompted, update the data source path to the local `data/starbucks.csv`
4. Use the Protein Range and Beverage Prep slicers to explore the data

## Inspiration

The visual layout was inspired by a reference dashboard design. The data preparation, DAX measures, chart configuration and analysis were done by me.

## Author

**Ankitha**
LinkedIn: www.linkedin.com/in/ankitha15
GitHub: https://github.com/Ankithakumaraswamy
