# Where U.S. Counties Invent: Technology Clusters, Drivers and Diffusion

**70 years of U.S. patents (1940–2009) analysed to answer one question: where should an R&D manager build, hire and partner?**

---

## At a glance

| | |
|---|---|
| **Data** | HistPat inventor locations + USPTO CPC classes (4.9M patents), U.S. Census 2000–2009, county shapefiles |
| **Methods** | Location quotients, PCA, K-means and Ward clustering, regression and classification (linear, decision tree, random forest, gradient boosting), SHAP, spatial statistics (Moran's I, LISA) |
| **Tools** | Python: pandas, scikit-learn, geopandas, PySAL (libpysal, esda), SHAP, matplotlib |
| **Context** | Final group assignment, Module 1 (Data Handling, Exploration & Applied ML), MSc Business Data Science, Aalborg University, 2026 |

## The questions and what we found

### 1. What technology types exist, and where are they?
- Built a specialisation profile (location quotient) for **674 counties × 38 technology classes**, keeping only counties with ≥ 200 patents and classes with ≥ 0.5% of U.S. patents, so that small samples don't create noisy profiles.
- Reduced the profiles with **PCA** (5 components) and clustered them with **K-means** into **5 types**: Electronics & ICT, Life sciences & chemistry, Automotive & engineering, Materials & plastics, Consumer & industrial goods.
- Chose k with the elbow, the silhouette score *and* whether each cluster is interpretable. Checked robustness against Ward hierarchical clustering (ARI 0.47), 10 random seeds (ARI 0.92) and clustering without PCA (ARI 0.82).
- Profiles are sticky: **74%** of counties kept the same type from the 1990s to the 2000s.

### 2. What predicts how much a county invents?
- Target: patents per 1,000 inhabitants (2000–2009, log-transformed). Predictors are measured in 2000, before the outcome window: % of adults with a degree, graduate students per 1,000 and manufacturing share of firms.
- Compared a ladder of models with 5-fold cross-validation and a held-out test set. The **random forest** reached **R² = 0.48** (linear regression 0.45). As a top-quartile classifier: **AUC 0.88**, accuracy 0.84 vs 0.75 for the naive baseline.
- **SHAP**: education explains 61% of the model's predictive power, manufacturing 33% and graduate students only 6%.
- Mapped the residuals (Moran's I = 0.24) to find **"untapped" counties**, with strong fundamentals but far fewer patents than predicted.

### 3. How does a technology spread?
- Tracked computing (CPC G06) across seven decades: it is now in the **early-majority** stage (29% of inventive counties) and still accelerating.
- Spatial clustering grows as the technology spreads (Moran's I 0.33 → 0.59, correlation 0.82 with the diffusion stage). New capability appears **next to existing hubs**. The results hold under three different spatial weight matrices.

### 4. Communicating it
A one-page A4 infographic for non-technical decision-makers. It is generated directly from the analysis, so it updates when the results change.

## My contribution
<!-- Write only what you can explain line by line in an interview. -->
Group project with Ariel Hernan Martinelli, Pablo Michel Piccioni and Miguel Angel Saravia Jimenez. I was responsible for **[e.g. the clustering pipeline in Part 1 and the infographic]**, and contributed to **[...]**.

## Transferable to football recruitment
The same pipeline maps directly onto player analysis:

| In this project | In recruitment |
|---|---|
| Minimum 200 patents per county | Minimum minutes played before a metric is trusted |
| Location quotient (share relative to the national average) | Per-90 stats adjusted for league and team context |
| PCA + K-means technology types | Player role clustering |
| Distance to cluster centre | Player similarity / unique profiles |
| "Untapped" counties (residuals) | Undervalued players: strong underlying numbers, low output or profile |

## Reproducing
The raw data (≈ 1.4 GB) is not included in this repo. To run the notebook, place the course files in `Module assignment data/` next to it:
- `USPTO_Masterfile_Inventors_1836_2010_V2.csv` (HistPat)
- `uspto_cpc3digit_masterfile_1836_2016.csv`
- `shp/cb_2018_us_county_20m.*` ([U.S. Census cartographic boundaries](https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html))

The notebook downloads the Census population, education and business-patterns files automatically on its first run.
