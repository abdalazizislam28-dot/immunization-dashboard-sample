# Immunisation coverage and child survival: dashboard sample

**Practice sample.** A one-page dashboard built from public World Bank data, kept by Abdelaziz Elagmy as a work sample to show how he works. It is not client work and contains no private or client data.

`Dashboard-Sample.pdf` and `Dashboard-Sample.png` are the same dashboard. It asks whether countries that vaccinate fewer children also lose more of them, and where the gap sits.

It was produced with Python and Matplotlib. It is a static dashboard export, not a Power BI report.

**Source:** World Bank World Development Indicators, accessed December 2026. Indicators `SH.IMM.IDPT` (DTP3, three doses of diphtheria-tetanus-pertussis vaccine), `SH.IMM.MEAS` (MCV1, first dose of measles vaccine), `SH.DYN.MORT` (under-5 mortality per 1,000 live births).

## The four headline figures

| Figure | What it measures |
|---|---|
| **86.6%** | Average DTP3 coverage in 2024, across the 192 countries with data |
| **15.4** | Median under-5 mortality in 2024, deaths per 1,000 live births |
| **3.1x** | How much higher median under-5 mortality is in countries where DTP3 coverage is below 90% |
| **-2.0 pts** | DTP3 coverage in 2024 against 2019, on the same 192 countries in both years |

## The honest finding

**Coverage rose for two decades and has not recovered from the pandemic.** Average DTP3 coverage across countries climbed from 81.7% in 2000 to 86.6% in 2024, but it is still 2.0 points below its 2019 level on a like-for-like country panel. The COVID-19 interruption is visible in the trend line and has not been reversed.

**The coverage gap is a survival gap.** Countries at or above 90% DTP3 coverage in 2024 had a median under-5 mortality of 9.5 per 1,000 live births; countries below 90% had 29.4, which is 3.1 times higher.

**One region is behind on both measures.** Median DTP3 coverage in Africa is 84% with median under-5 mortality of 48.5 per 1,000, against 94% and 3.7 in Europe.

## Method

- Panel of 195 countries, 2000-2024, one row per country-year.
- Country coverage values are WHO/UNICEF coverage estimates; mortality values are UN IGME estimates, both as published through the World Development Indicators.
- Averages are unweighted across countries with data for the year shown. World Bank regional and income aggregates are excluded, so these averages differ from the World Bank's published global aggregates.
- Regions follow the UN M49 classification. The scatter plot puts under-5 mortality on a log scale, and each dot is one country in 2024.

## The caveat that belongs with this chart

**These figures describe association, not causation.** Income, health-system capacity, conflict and geography shape both vaccination coverage and child mortality, and none of them is controlled for here. A country with high coverage and low mortality is not evidence that the vaccine alone produced the difference. The dashboard is a description of how two indicators move together across countries, not an estimate of the effect of vaccination on survival.

## Notes

- This is a practice sample, not an official World Bank product, and it is not affiliated with or endorsed by the World Bank, WHO or UNICEF.
- The correlation shown in the scatter plot (r = -0.51) is a simple linear correlation on the 2024 cross-section, computed on log mortality.
