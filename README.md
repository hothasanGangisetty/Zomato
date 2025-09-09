# Zomato Data Analysis (Beginner-Friendly Guide)

Welcome! This project walks you through a real-world Python workflow: loading data, cleaning and preprocessing it, exploring insights, and building a simple interactive dashboard. It’s designed for beginners—every step is explained, including a cell-by-cell guide to the Jupyter Notebook.

## What you’ll learn
- How to load a CSV (even when compressed in a .zip)
- Core pandas cleaning steps (drop columns, handle missing values, rename columns)
- Feature engineering (simplify categories, convert types, create helper flags)
- Quick EDA (summary stats, distributions)
- Plotting with Seaborn and Plotly
- Building a reusable preprocessing pipeline (with scikit-learn)

## Project structure
- `zomato-data-set-analysis-visualization.ipynb` – the main notebook
- `data/zomato.csv.zip` – compressed dataset shipped with the repo (GitHub-friendly)
- `.gitignore` – keeps large raw files (like .csv) out of Git while allowing zipped data
- `requirements.txt` – pinned Python packages

## Prerequisites
- Python 3.10+ (3.12 recommended)
- VS Code or Jupyter to run notebooks

## Setup (Windows PowerShell)
1) Create a virtual environment (optional but recommended):
```pwsh
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2) Install dependencies:
```pwsh
pip install -r requirements.txt
```

3) Open the notebook:
```pwsh
code zomato-data-set-analysis-visualization.ipynb
```

4) In VS Code, run the cells from top to bottom. If you’re using Jupyter Lab/Notebook, use Run All.

## About the data
The original `zomato.csv` can be large, so this repo ships a compressed version at `data/zomato.csv.zip`. The notebook includes a loader that reads the zipped CSV directly. If you put the raw CSV beside the notebook, the loader will fall back to it automatically.

## Cell-by-cell walkthrough
Below is a concise explanation of each notebook cell in order. For cells that create plots or tables, you’ll see visual outputs after running them.

1) Data loader (reads `data/zomato.csv.zip` if present; else uses `zomato.csv`), then previews top rows.
2) Markdown: Project title.
3) Markdown: Banner image.
4) Markdown: “Importing Libraries” section header.
5) Import libraries: pandas, numpy, matplotlib, seaborn; set a dark plotting style.
6) Markdown: “Reading CSV” section header.
7) Legacy read of raw CSV and preview. Note: The top data loader already creates `df`; you can skip this cell in favor of Cell 1.
8) Show `df.shape` (rows, columns).
9) Show `df.columns` (all column names).
10) Drop unused columns like `url`, `address`, `phone`, `menu_item`, `dish_liked`, `reviews_list`.
11) `df.info()` to inspect dtypes and non-null counts.
12) Markdown: “Dropping Duplicates”.
13) `df.drop_duplicates(inplace=True)`, then show new shape.
14) Markdown: “Cleaning Rate Column”.
15) Inspect unique values in `rate` (notice strings like `4.1/5`, `NEW`, `-`).
16) Markdown: Explain cleaning strategy for `rate` (remove `NEW`, `-`, `/5`).
17) Define `handlerate` to convert textual ratings to floats; apply to `df['rate']`.
18) Markdown: Fill missing `rate` values with mean.
19) Fill `rate` NaNs and confirm remaining nulls.
20) Re-check `df.info()`.
21) Markdown: “Dropping Null Values”.
22) Drop remaining nulls and preview `df.head()`.
23) Rename columns: `approx_cost(for two people)` → `Cost2plates`, `listed_in(type)` → `Type`.
24) Inspect unique `location` values.
25) Inspect unique `listed_in(city)` values.
26) Markdown: Keep only one of `listed_in(city)` vs `location`.
27) Drop `listed_in(city)`.
28) Inspect `Cost2plates` unique values (note commas and strings).
29) Markdown: Remove commas from `Cost2plates`.
30) Define `handlecomma` and convert `Cost2plates` to floats.
31) Preview `df.head()`.
32) Markdown: “Cleaning Rest Type Column”.
33) Compute `rest_type` value counts.
34) Identify `rest_type` categories with frequency < 1000.
35) Markdown: Group rare `rest_type` into `others`.
36) Apply `handle_rest_type` and show new counts.
37) Markdown: “Cleaning Location Column”.
38) Group rare `location` entries (< 300) into `others` and review counts.
39) Markdown: “Cleaning Cuisines Column”.
40) Group rare `cuisines` entries (< 100) into `others` and review counts.
41) Preview `df.head()`.
42) Markdown: Data is clean; move to visualization.
43) Markdown: “Count Plot of Various Locations”.
44) Countplot of `location` (rotate xticks for readability).
45) Markdown: “Visualizing Online Order”.
46) Countplot of `online_order`.
47) Markdown: “Visualizing Book Table”.
48) Countplot of `book_table`.
49) Markdown: “Online Order vs Rate”.
50) Boxplot: `rate` by `online_order`.
51) Markdown: “Book Table vs Rate”.
52) Boxplot: `rate` by `book_table`.
53) Markdown: “Online Order Facility, Location Wise”.
54) Groupby `location` × `online_order`, pivot to a table.
55) Plot the pivot as a bar chart.
56) Markdown: “Book Table Facility, Location Wise”.
57) Groupby `location` × `book_table`, pivot to a table.
58) Plot the pivot as a bar chart.
59) Markdown: “Types of Restaurants vs Rate”.
60) Boxplot: `rate` by `Type`.
61) Markdown: “Grouping Types of Restaurants, location wise”.
62) Groupby `location` × `Type`, pivot to a wide table.
63) Plot the pivot as a (wide) bar chart.
64) Markdown: “No. of Votes, Location Wise”.
65) Sum of votes per `location`, sorted.
66) Barplot of votes by `location` (rotate labels).
67) Preview `df.head()`.
68) Markdown: “Visualizing Top Cuisines”.
69) Sum of votes per `cuisines`, sorted.
70) Drop first row (often an aggregate or placeholder); preview.
71) Barplot of votes by `cuisines`.
72) Empty/staging cell.
73) Markdown: “Understanding the data (post-cleaning)”.
74) Quick report: shape, dtypes, null counts, descriptive stats, and top 10 categories for key columns.
75) Extra processing for dashboard: boolean flags, per-location aggregates (`agg_loc`).
76) Markdown: “Simple interactive dashboard (Plotly)”.
77) 2×2 Plotly dashboard:
		- Votes by top-15 locations
		- Donut of facility availability (online order vs book table)
		- Average rating by `Type`
		- Median cost for two by `cuisines` (top 15 by votes)
		Prints overall KPIs to the console.
78) Markdown: “Pre-processing pipeline”.
79) Scikit-learn `ColumnTransformer` pipeline:
		- Numeric (impute + scale)
		- Boolean (cast to 0/1 + impute)
		- Categorical (impute + one-hot)
		Produces `X_pre` (NumPy array) and `feature_names` for modeling.

## Tips and troubleshooting
- If you see a pandas “chained assignment” warning, prefer assignment without `inplace=True`, e.g.:
	- `df['rate'] = df['rate'].fillna(df['rate'].mean())`
- If Plotly color palettes error, use a qualitative palette like `px.colors.qualitative.Safe`.
- If you don’t see the dashboard, ensure all prior cleaning cells ran so `df` is fully prepared.

## Contributing
Feel free to fork and improve: add filters to the dashboard, export cleaned data as Parquet, or wire the preprocessing pipeline into a small model.

## License
MIT (see LICENSE if added).

