# TrackingZoo Country Indices

Nine composite indices ranking up to 187 countries on affordability, living standards and human development, computed by [TrackingZoo](https://trackingzoo.com) from World Bank data. Data release computed 2026-12-25; latest year 2025 (2024 for Work-to-Buy). The CSV contains 1,436 country-index observations.

Methods, charts and the live, updated rankings: https://trackingzoo.com/indices

- [Download the CSV](trackingzoo-indices.csv)
- [Data API documentation](https://trackingzoo.com/api)
- [Live index JSON](https://trackingzoo.com/data/indices/affordability.json) (example; replace `affordability` with an index slug)

The December 25 release retains the same rankings and scores as the December 5 snapshot; country display names now follow TrackingZoo's published entity catalogue.

## Indices

| Index | Countries | What it measures | How to read it |
|---|---|---|---|
| [TrackingZoo Affordability Index (food-cost proxy)](https://trackingzoo.com/indices/affordability) | 163 | How affordable essential consumption is, measured by healthy-diet cost relative to food spending, the share who cannot afford a healthy diet, and the household price level. | 0-100; higher means essentials are more affordable relative to what households spend. |
| [Household Disposable Income Index (consumption proxy)](https://trackingzoo.com/indices/disposable-income) | 151 | Household material living standards from household consumption per person (PPP) and survey mean income, with the food share as a measure of what is left after essentials. | 0-100; higher means more resources per household member beyond food. |
| [Food Burden Index](https://trackingzoo.com/indices/food-burden) | 159 | How heavily food costs weigh on households: food share of spending, healthy-diet affordability and food insecurity. | 0-100; higher means a lighter food burden. |
| [Generational Prosperity Index](https://trackingzoo.com/indices/generational-prosperity) | 184 | Real change over 25 years (one generation) in income per person, consumption per person and life expectancy. | 0-100; higher means today's generation is better off than the one 25 years earlier. |
| [Housing Burden Index (price-level proxy)](https://trackingzoo.com/indices/housing-burden) | 163 | Relative cost and adequacy of housing: the ICP housing and utilities price level, the share of household spending on housing, and slum population. | 0-100; higher means a lighter housing burden. |
| [Human Progress Index](https://trackingzoo.com/indices/human-progress) | 179 | Long-run human development outcomes: life expectancy, child survival, adult literacy, schooling, income and freedom from extreme poverty. | 0-100. Similar in spirit to the UNDP HDI but built from World Bank series with fixed goalposts so it can be computed every year since 1990. |
| [Human Survival Index](https://trackingzoo.com/indices/human-survival) | 184 | Access to the basics of survival: enough food, safe water, sanitation, electricity, clean cooking and survival to age five. | 0-100; 100 means universal access and very low child mortality. |
| [Retirement Purchasing Power Index](https://trackingzoo.com/indices/retirement-power) | 187 | What a fixed US$1,000 monthly pension buys in each country, relative to the United States, from the household price level. | Higher is better. 2,000 means a $1,000 pension buys what $2,000 would in the US. |
| [Work-to-Buy Index (healthy diet)](https://trackingzoo.com/indices/work-to-buy) | 66 | Days of average income per person needed to buy a healthy diet for one person for a month. | Lower is better. 10 means a month's healthy diet costs ten days of the average person's income. |

## Columns

| Column | Meaning |
|---|---|
| index | Index slug (see table above) |
| country_code | ISO 3166-1 alpha-3 code |
| country | Country display name from the TrackingZoo entity catalogue |
| score | Index value for the latest year |
| rank | Rank among countries with a score (1 = best) |
| year | Latest year the score refers to |
| inputs_used | Number of component indicators available for that country |

## Sources

All inputs are World Bank series (World Development Indicators and International Comparison Program), used under CC BY 4.0. Source: World Bank, World Development Indicators.

## License and citation

CC BY 4.0. Please credit "TrackingZoo Country Indices" with a link to https://trackingzoo.com/indices, and the World Bank as the underlying data source.

## Mirrors

- Kaggle: https://www.kaggle.com/datasets/reviewramble/trackingzoo-country-indices-2025-187-countries
- Hugging Face: https://huggingface.co/datasets/reviewramble/trackingzoo-country-indices
- Zenodo: https://zenodo.org/records/24908896 (DOI [10.5281/zenodo.24908896](https://doi.org/10.5281/zenodo.24908896))
- Figshare: https://doi.org/10.6084/m9.figshare.35235901.v1
