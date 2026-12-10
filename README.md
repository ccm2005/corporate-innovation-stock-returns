# Corporate-innovation-stock-returns

**Course:** ACCT 3112 (Group 60)

**Authors:** FU, Chi Ki (3036068785) and Chan Chun Man Jonathan (3036239853)

**Date:** December 10, 2026

## Research Question

This project examines how corporate innovation—measured through patenting activity and patent citations—relates to firm-level and portfolio stock returns, and whether this relationship varies across industries such as pharmaceuticals, semiconductors, and other sectors.

## Data Sources

The analysis combines firm-level patent records, accounting fundamentals, and market return data covering publicly listed U.S. firms from 2011 to 2020:

* **Patent Data:** Patent filings and citation records sourced from Wharton Research Data Services (WRDS) patent datasets (`wrdsapps_patents`), capturing firm patent output and citation impact.
* **Accounting Fundamentals:** Annual financial statement variables retrieved from the Compustat North America fundamentals annual database (`funda`) via WRDS to construct firm financial controls.
* **Stock Return Data:** Monthly and/or market return series obtained from the Center for Research in Security Prices (CRSP) monthly stock and index files (`msf` and `msi`) via WRDS to compute realized stock returns and portfolio performance.

## Methods

The empirical workflow is implemented in R and RStudio, compiling outputs into reproducible reports and visual dashboards/posters:

* **Data Integration & Sample Construction:** Merges WRDS patent metrics with Compustat accounting data and CRSP stock return records over the 2011–2020 sample window, filtering for valid identifiers, non-missing returns, and relevant financial controls.
* **Innovation Measurement & Tercile Sorting:** Constructs corporate innovation proxies (such as patent counts/intensity and citations), evaluates cross-measure correlations, and sorts firms into tercile portfolios to compare return profiles across innovation levels.
* **Portfolio & Spread Analysis:** Tracks portfolio returns and cumulative high–low return spreads between top and bottom innovation groups, alongside portfolio sort tables.
* **Regression & Industry Heterogeneity Analysis:** Estimates regression models controlling for firm characteristics to test the association between corporate innovation and stock returns, and examines industry heterogeneity across Pharmaceuticals, Semiconductors, and Other industries.

## Main Findings

* **Innovation and Return Patterns:** The empirical results evaluate how higher corporate innovation—captured by patenting and citations—aligns with stock return performance and cumulative high–low portfolio spreads across the 2011–2020 period.
* **Control Regressions:** Multivariate regressions assess whether innovation's return association holds after accounting for standard firm-level controls.
* **Industry Heterogeneity:** Subgroup comparisons across Pharmaceuticals, Semiconductors, and Other industries highlight differences in how innovation translates into stock returns across sectors with distinct R&D and patenting dynamics.
