# COVID-19 Impact on Unemployment in India: Exploratory Data Analysis

An empirical **Exploratory Data Analysis (EDA)** and statistical profiling project examining macroeconomic labour market disruptions across **28 Indian States and Union Territories** from **May 2019 to June 2020** (740 validated monthly observations). Built in Python during a Data Science internship at **CodeAlpha**.

---

## Business Problem & Objectives
Unemployment is a core indicator of macroeconomic health, household purchasing power, and regional credit risk. During the first half of 2020, the COVID-19 pandemic and nationwide lockdown severely disrupted employment across India.

This project uses programmatic data cleaning, time-series segmentation, and statistical visualization to answer five core questions:
1. **Longitudinal Impact:** How did India's national unemployment rate shift from the 2019 pre-COVID baseline to the 2020 lockdown shock?
2. **Regional Vulnerability:** Which states suffer from chronic structural unemployment versus acute lockdown-induced volatility?
3. **Rural vs. Urban Divide:** Did urban service hubs experience sharper joblessness spikes and slower stabilization than rural agrarian regions?
4. **Seasonality vs. Exogenous Shock:** Was the April–May 2020 spike a recurring seasonal cycle or a one-time policy shock?
5. **Indicator Interdependence:** How do unemployment rates correlate with total employed headcount and Labour Participation Rate (LPR)?

---

## Dataset & ETL Data Cleaning Pipeline
* **Source:** Secondary monthly labour market data compiled by the **Centre for Monitoring Indian Economy (CMIE)** via Kaggle (`gokulrajkmv/unemployment-in-india`).
* **Scope:** **740 clean monthly observations** across **28 States/UTs** spanning **May 31, 2019 – June 30, 2020**, segmented by `Rural` (359 records) and `Urban` (381 records) areas.

### Preprocessing & Data Engineering Steps
1. **Dataset Selection Audit:** Evaluated two raw CSV files and selected `Unemployment in India.csv` (`768` raw rows) for its granular `Rural` vs. `Urban` breakdown.
2. **Missing Value & Duplicate Removal:** Dropped `28` blank trailing rows (`dropna`) and verified `0` duplicate records, yielding `740` complete observations.
3. **Header & String Standardization:** Stripped hidden leading whitespace from column headers (`' Date'` -> `'Date'`) and standardized inconsistent frequency labels (`' Monthly'` -> `'Monthly'`).
4. **Temporal & Regime Feature Engineering:** Parsed `Date` into `datetime64`, extracted ordered calendar `Month` categories, and segmented observations into two macroeconomic regimes:
   * **Pre-COVID Baseline:** May 2019 – February 2020
   * **COVID Shock Period:** March 2020 – June 2020

---

## Key Empirical Findings

### 1. Regime Comparison: Pre-COVID vs. COVID Shock

| Macroeconomic Regime | Area Type | Mean Unemployment (%) | Median Unemployment (%) | Std. Deviation (%) | Mean Employed Headcount |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Pre-COVID (May 2019 – Feb 2020)** | Rural | 8.09% | 5.79% | 6.74% | 10,532,843 |
| **Pre-COVID (May 2019 – Feb 2020)** | Urban | 10.84% | 7.88% | 7.68% | 4,576,999 |
| **COVID Shock (Mar 2020 – Jun 2020)** | Rural | 16.18% | 12.50% | 14.15% | 9,299,949 |
| **COVID Shock (Mar 2020 – Jun 2020)** | Urban | 19.28% | 15.22% | 15.74% | 3,893,472 |

### 2. Core Analytical Takeaways
* **National Lockdown Surge:** National unemployment stayed stable between **8.9% and 10.6%** during 2019, then surged **~180%** following the March 2020 lockdown to peak at **24.9% in May 2020** before moderating in June 2020.
* **Chronic Unemployment vs. Shock Volatility:** Combining mean unemployment with the Coefficient of Variation (`CV = Std_Dev / Mean`) separated two distinct state risk profiles:
  * *Chronically High Unemployment:* **Tripura** (`28.35%` mean, `21.38%` CV) and **Haryana** (`26.28%` mean, `29.68%` CV).
  * *Extreme Lockdown Shock & Volatility:* **Puducherry** (`+74.0 pp` March-to-April surge), **Tamil Nadu** (`+43.0 pp`), **Jharkhand** (`20.58%` mean, `70.17%` peak, `81.00%` CV), and **Bihar** (`18.92%` mean, `58.77%` peak, `66.75%` CV).
* **4-Tier Regional Risk Segmentation:** Classifying all 28 states by median unemployment (`9.28%`) and volatility (`64.82%` CV) isolates regions facing dual chronic-and-shock risk (**Tier 1:** Jharkhand, Puducherry, Kerala, Tamil Nadu) from purely structural (**Tier 2**), acute lockdown-shock (**Tier 3**), and resilient (**Tier 4:** Chhattisgarh, West Bengal, Uttarakhand, Assam) markets.
* **Urban Vulnerability:** Urban unemployment peaked at **28.2%** compared to **21.8%** in rural areas (a **6.4 percentage point** gap), reflecting sudden closures in contact-intensive urban services and informal sectors.
* **Exogenous Shock vs. Seasonality:** Separating 2019 baseline months from 2020 lockdown months confirmed that the April–May spike was caused by the pandemic lockdown rather than normal calendar seasonality.
* **Indicator Correlations:** Unemployment rate showed a weak negative correlation with total employed headcount (`r = -0.22`) because raw employment counts vary widely by state population size, and near-zero correlation with the Labour Participation Rate (`r = 0.00`) because strict lockdown curfews and travel halts prevented displaced workers from actively searching for jobs—temporarily excluding them from the active labour force count.

---

## Visualizations & Analytical Outputs Included in the Notebook
1. **National Average Unemployment Over Time:** Longitudinal line chart capturing pre-COVID stability and the May 2020 lockdown peak.
2. **Regional Trajectories (Selected States):** Comparative time-series trends across Tripura, Haryana, Maharashtra, and Tamil Nadu.
3. **Regional Distribution & Outliers (Boxplot):** Interquartile range (IQR) and outlier dispersion across all 28 regions.
4. **Immediate Lockdown Shock (March vs. April 2020):** Ranked bar chart quantifying single-month percentage point surges by state.
5. **Overall Regional Unemployment Ranking:** State-by-state average unemployment hierarchy.
6. **Rural vs. Urban Comparison Over Time:** Dual-line trajectory highlighting higher urban shock sensitivity.
7. **Monthly Unemployment Pattern (Pre-COVID vs. COVID Shock):** Calendar-month comparison separating baseline stability from lockdown distortion.
8. **Correlation Heatmap & State Volatility Matrix:** Pearson correlation matrix (`r`) across labour indicators alongside the Top 10 state volatility (`CV`) table.
9. **4-Tier Regional Vulnerability Matrix:** Rule-based segmentation classifying all 28 States/UTs into four strategic risk tiers using median unemployment and Coefficient of Variation (`CV`) thresholds.

---

## Tech Stack
* **Language:** Python 3 (Google Colab / Jupyter Notebook)
* **Libraries:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `kagglehub`

---

## Policy & Business Recommendations
* **Differentiated Regional Interventions:** Pair rapid MSME liquidity support and payroll relief in shock-hit industrial/service hubs (Puducherry, Tamil Nadu) with long-term skill development and investment incentives in chronically high-unemployment states (Tripura, Haryana).
* **Urban Employment Safety Nets:** Introduce urban public-works programs and portable social security for gig and informal sector workers.
* **Regional Credit & Demand Modeling:** Financial institutions and consumer businesses should factor state-level unemployment volatility (`CV`) and risk tiers into regional credit underwriting and rural-vs-urban inventory allocation.
