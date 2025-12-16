# Startup Search Engine

An interactive command line search tool that helps you explore a 2021 startup funding dataset.  
You can search startups by sector, keyword, or investor, view top funded startups and top sectors, and explore startup connections through shared investors.

## Demo
- Run the notebook and use the on screen menu.
- Optional: add screenshots or a short GIF here so recruiters can see the CLI output quickly.

## Features
- Sector search and investor search with partial string matching
- Top funded startups ranking
- Top sectors summary, table plus bar chart
- Investor network exploration using a graph and depth first search
- Export selected results to CSV

## Tech highlights
- Hash based indexes for fast sector and investor lookups
- Adjacency list graph that connects startups that share an investor
- Stack based DFS traversal to explore connected startups without recursion
- Clean tabular output via `tabulate`, plots via `matplotlib`

## Repository structure
- `startup_search_engine.ipynb` , main notebook with the CLI and analysis
- `docs/Project_Report_PUBLIC.pdf` , short recruiter focused technical report
- `data/` , place the input CSV here (ignored by git)
- `outputs/` , exported CSV files and generated figures (ignored by git)

## Getting started

### 1) Install dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2) Download the dataset
This repository does not include the dataset. Download the CSV from the original source, then place it at:
- `data/startup_funding2021_cleaned.csv`

If your file name is different, update the path in the notebook.

### 3) Run
Open and run the notebook:
- `startup_search_engine.ipynb`

Then use the menu to search and export results.

## Notes
- Partial matching can return unrelated results. A next step would be token based ranking or fuzzy matching.
- If you publish outputs, make sure they do not include any sensitive data.

## Credits
Dataset source: Kaggle, “StartUp Investments (Crunchbase)” by Arindam Ghosh.
