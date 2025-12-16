# Startup Search Engine

A command line search tool for exploring startup funding, sector trends, and investor networks from a 2021 startup funding dataset.

**Author:** Hill Zhang  

**Note on data:** The dataset is not included in this repository. This report documents the system design and how to reproduce results once the CSV is downloaded from the original source.

## Summary
This project builds a lightweight, interactive search engine over a startup funding dataset. The core goal is fast exploration of three questions: which startups match a keyword or sector, which investors have exposure to those startups, and which startups are connected through shared investors. The implementation focuses on explicit data structures and predictable runtime behavior.

- **Fast lookup** for sectors and investors via hash based indexing  
- **Investor network exploration** with an adjacency list graph and an explicit stack DFS traversal  
- **Analytics** for top funded startups and top sectors, plus CSV export and a simple bar chart view  

## Problem and product goals
Startup and investor data is large and messy. A normal spreadsheet filter can answer simple queries, but it does not make it easy to discover investor connections or quickly compare sectors. This tool provides a repeatable, menu driven workflow that supports exploratory search and quick sanity checks.

- Search startups by sector, keyword, or investor, including partial string matches  
- Rank startups by funding amount and summarize sector counts  
- Traverse related startups by shared investors to surface competitor and peer sets  

## Dataset and preprocessing
Input is a cleaned CSV derived from a 2021 startup funding dataset. Preprocessing normalizes missing values and converts the funding amount field into numeric form by removing formatting characters and casting to integers. This avoids runtime errors during ranking and makes outputs consistent.

## System design
### Indexing
- **Sector index:** sector string to list of startups in that sector  
- **Investor index:** investor string to list of startups in that investor portfolio  

### Graph representation
- Build an **adjacency list** where each startup is a node, and an undirected edge connects two startups if they share at least one investor  
- Use a **visited** set and an explicit **stack** to run DFS without recursion  

### CLI workflow
- A loop driven menu exposes search, ranking, graph traversal, plotting, and export actions in one place  
- Outputs use tabular formatting for readability, and charts are generated with matplotlib  

## Complexity, at a high level
The main cost is building indexes and the investor share graph. Once built, interactive queries are fast. Sector and investor lookups are constant time on average for the hash table access, plus the cost to scan matched records. DFS runtime is linear in the size of the explored subgraph.

## Validation
Correctness was validated through repeatable CLI driven manual tests that cover both typical queries and edge cases. Tests include substring queries for keywords and investors, DFS starting from multiple companies, and verification of exported CSV formatting.

## Limitations and next steps
- Partial string matching can return unrelated results. Next step is token based matching or a simple scoring function to rank matches.  
- The CLI is functional but minimal. A web interface would improve discoverability and usability.  
- Adding unit tests would make refactors safer, especially for the indexing and DFS logic.  

## Reproducibility
Dependencies: pandas, matplotlib, tabulate. Run the notebook from top to bottom, then use the on screen menu. Place the CSV in the expected local path as described in the repository README.

## References
Dataset source: Kaggle, "StartUp Investments (Crunchbase)" by Arindam Ghosh.
