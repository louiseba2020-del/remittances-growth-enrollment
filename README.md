# Remittances, GDP Growth, and School Enrollment in Six African Countries

Do years with higher remittances (% of GDP) look different in terms of GDP growth and primary school enrollment? This project uses time series data and builds a country-year panel from World Bank data and tests that question several ways, with attention to how much the answer depends on the method.

## Data
- **Source:** World Bank World Development Indicators, downloaded through the World Bank API
- **Countries:** Senegal, Côte d'Ivoire, Ghana, Kenya, Mali, The Gambia
- **Years:** 1960-2025 (66 years per country; 396 country-years in total)
- **Indicators:**
  - Personal remittances received, % of GDP (`BX.TRF.PWKR.DT.GD.ZS`)
  - GDP growth, annual % (`NY.GDP.MKTP.KD.ZG`)
  - School enrollment, primary, % gross (`SE.PRM.ENRR`)
- **Coverage:** Remittance data start between 1970 and 1979 depending on the country, and The Gambia's series has gaps. 282 country-years have both remittances and GDP growth, and 260 have all three variables.

## Methods
- Pulled each indicator through the API with a reusable Python function and merged them into one panel (pandas)
- Stored the panel in a SQLite database and used SQL queries to check coverage and gaps by country
- Compared average outcomes in high- vs. low-remittance years, defined relative to each country's own median
- Estimated OLS regressions with country fixed effects (statsmodels), with common and country-specific time trends, year fixed effects, and first differences
- Checked robustness by dropping Kenya and the five largest year-to-year enrollment swings, and by using autocorrelation-robust standard errors

## Findings
**GDP growth.** Growth was higher in high-remittance years (4.27% vs. 3.54%), but "high-remittance" mostly means "recent": the share of high years rises from about 4% in the 1980s to about 94% in the 2020s. In regressions, the remittances coefficient is 0.10 (p = 0.09) without a time trend and 0.03 (p = 0.73) with one. There is no robust association once time is accounted for.

**Primary enrollment.** In levels, remittances and enrollment are positively related, but the estimate shrinks as trends are handled more carefully:

| Model | Coefficient on remittances |
|---|---|
| Year fixed effects | 1.70 |
| Common linear trend | 1.25 |
| Country-specific trends | 0.37 (SE 0.19, p = 0.052 with autocorrelation-robust SEs) |
| First differences | 0.10 (p = 0.28) |

The first-difference result is similar when dropping Kenya (0.12) or the five largest enrollment swings (0.08). The levels models have strongly autocorrelated residuals (Durbin-Watson 0.18-0.34), so their standard errors are too small; the first-difference model does not have this problem (Durbin-Watson 1.99).

## Limitations
- Six countries and annual data, so estimates are imprecise
- Associations only; no causal identification, and remittances may respond to economic conditions
- Country-level averages cannot speak to household-level effects
- Gross enrollment can exceed 100% and may reflect policy changes or measurement breaks (for example, some very large year-to-year swings in Kenya)
- The Gambia's remittance series has gaps

## How to run
1. Install the packages: `pip install requests pandas statsmodels matplotlib jupyter`
2. Open `remit_growth_enrollment.ipynb` in Jupyter and choose Kernel, then Restart & Run All. An internet connection is needed to download the data, and the notebook creates the SQLite database file when it runs.
