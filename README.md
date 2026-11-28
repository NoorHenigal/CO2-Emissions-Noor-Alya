# Can We Grow Without Polluting? CO2 Emissions & Economic Growth (2000–2022)

**By:** Noor Mohamed & Alya Awachi

## Problem Statement

As countries' economies grow, their CO2 emissions usually grow too. Some countries, however, managed to grow their economy while cutting CO2 ("decoupling"). This project finds which countries decoupled between 2000 and 2022 and what they have in common.

## Executive Summary

We explored a CO2 emissions dataset of 43,746 rows and 80 columns (1850–2023). We cleaned it by keeping only country rows, keeping only 2000–2022 (older years are mostly empty and GDP stops at 2022), and keeping the 11 columns our question needs. Blank coal, gas and cement values were imputed with 0 after proving with code that they mean the country did not use that fuel. 35 countries with no GDP were dropped, leaving 163 countries with no missing values.

We compared each country in 2000 and 2022. Only **39 of 163 countries (24%)** grew their GDP while cutting CO2. Overall, GDP grew about **118%** while CO2 grew about **47%**, and GDP growth and CO2 growth have a **moderate link (Spearman 0.67)**. Decoupled countries **cut their coal share by a median of 7.2 points** (others: no change), and in 2000 they were already **about 5 times richer** and **7 times bigger polluters per person**.

Decoupling is possible but still rare. It is linked to moving away from coal, and it mostly happened in rich, high-emitting countries.

## File Directory

| File | Description |
|---|---|
| `Data/Data.csv` | Original dataset |
| `Data/Dataset Guide.xlsx` | Column explanations and units |
| `Data/co2_clean.csv` | Cleaned dataset |
| `Code/01_Data_Collection.ipynb` | First look at the data and choice of years |
| `Code/02_Data_Cleaning.ipynb` | Filtering, missing values, imputation, new columns |
| `Code/03_EDA.ipynb` | Analysis, conclusions and recommendations |
| `Presentation/CO2_Growth_Presentation.pdf` | Presentation slides |
| `Scratch/Draft_Notes.pdf` | Exploration notes (not for evaluation) |

## Data

The dataset was provided by the **DSB4 bootcamp at General Assembly (GA) Bahrain**. It is based on the CO2 and Greenhouse Gas Emissions dataset by Our World in Data.

GDP is in **2011 international dollars** (adjusted for inflation and price differences). The Dataset Guide notes that changes to this edition of the data are undocumented.

### Data Dictionary (`co2_clean.csv`)

| Column | Description | Unit |
|---|---|---|
| `Name` | Country name | – |
| `year` | Year (2000–2022) | year |
| `population` | Population | people |
| `gdp` | Gross domestic product | 2011 international $ |
| `co2` | Annual CO2 emissions (excluding land use) | million tonnes |
| `co2_per_capita` | CO2 per person | tonnes |
| `coal_co2` | CO2 from coal | million tonnes |
| `oil_co2` | CO2 from oil | million tonnes |
| `gas_co2` | CO2 from gas | million tonnes |
| `cement_co2` | CO2 from cement | million tonnes |
| `flaring_co2` | CO2 from gas flaring | million tonnes |
| `gdp_per_capita` | **Engineered:** gdp ÷ population | 2011 international $ |
| `coal_share` | **Engineered:** coal_co2 ÷ co2 × 100 | % |

**Engineered in 03_EDA (one row per country):** `gdp_change_%` and `co2_change_%` (% change 2000→2022), `coal_change` (change in coal share), `decoupled` (True if GDP went up and CO2 went down).

## Conclusions

- Only 39 of 163 countries (24%) grew their economy while cutting CO2.
- CO2 is rising more slowly than GDP (+47% vs +118%), but it is still rising.
- Countries that grew more tended to pollute more (Spearman 0.67).
- Decoupled countries cut their coal share by a median of 7.2 points; others did not change.
- Decoupled countries were already about 5 times richer and 7 times bigger polluters per person in 2000.

## Recommendations

- **Reduce reliance on coal:** decoupling is linked to moving away from coal.
- **Rich, high-emitting countries should lead:** they have the most room and resources to cut.
- **Support poorer countries:** they are still growing their economy and CO2 together.

## Limitations and Further Research

- 35 countries with no GDP were dropped, so results lean towards larger countries.
- Blank coal, gas and cement values were imputed with 0. We proved the other fuels add up to total CO2, but this is still an assumption.
- We only compared 2000 and 2022, so an unusual start or end year could affect a country's result.
- Every country counts equally in "39 of 163", whatever its size.
- Some countries may have cut CO2 because of economic problems or conflict (e.g. Ukraine), not cleaner energy.
- CO2 is counted where goods are made, so countries could "cut" CO2 by importing goods.
- Results show links, not proof of cause.
- **Further research:** check consumption-based CO2, find out what replaced coal, and follow yearly trends instead of only 2000 vs 2022.

## Sources

- Dataset provided by the DSB4 bootcamp, General Assembly Bahrain
- Our World in Data, CO2 and Greenhouse Gas Emissions: https://github.com/owid/co2-data
