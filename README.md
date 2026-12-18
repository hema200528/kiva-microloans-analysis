# Kiva Crowdfunding Microloans Analysis (2026)

**Course:** Z3003 Data Mining: Scaling to Large Data · **Faculty:** Dr. Innocent Nyalala · IIT Madras – Zanzibar

Which Kiva microloans fail to get fully funded, and who is left behind? An end-to-end data-mining study of 671,205 Kiva loans (2014–2017): data understanding, exploratory analysis, preprocessing, a decision-tree classifier evaluated on a time-based split, and a fairness check.

## Key findings
- About 1 in 14 loans (7.2%) is not fully funded.
- Funding risk can be predicted on the day a loan is posted: the tuned tree catches 42% of failing loans while flagging only 5% of all loans.
- Large, long-term loans are the main risk: ~40% of loans but almost 9 in 10 failures.
- Men's loans fail 2.5–3.5× more often than women's loans of the same size.

## Methods
χ² and Spearman tests, Gower distance, robust scaling, entropy-based discretization, stratified sampling, decision tree with GridSearchCV, stability check over 5 random halves, per-group fairness evaluation, and a plan for scaling to ~670M loans (Spark, approximate quantiles, histogram trees, LSH).

## Files
| Path | What it is |
|---|---|
| `kiva_microloans_analysis.ipynb` | Full analysis notebook (with outputs) |
| `report/project_summary.pdf` | Project summary |
| `data/kiva_mpi_region_locations.csv` | Region / MPI lookup table |

## Data
The main file `kiva_loans.csv` (~196 MB) is too large for GitHub. The notebook downloads it automatically with `kagglehub`, or get it from Kaggle: [Data Science for Good: Kiva Crowdfunding](https://www.kaggle.com/datasets/kiva/data-science-for-good-kiva-crowdfunding) (CC0) and place it next to the notebook.

## Run
Open the notebook in Google Colab or Jupyter (Python 3, pandas, NumPy, SciPy, scikit-learn, Matplotlib) and run all cells.
