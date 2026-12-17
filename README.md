# Investigating Netflix Movies and Guest Stars in The Office

Exploratory data analysis in Python to test a simple claim: **are Netflix movies getting shorter over time?**

> Based on the DataCamp guided project _"Investigating Netflix Movies and Guest Stars in The Office"_. Dataset and project outline are from DataCamp; the code in this repo is my own implementation.

## Problem

A friend noticed that the average movie duration on Netflix fell from 103 minutes in 2011 to 90 minutes in 2020 and believed movies are getting shorter. This project checks that claim against the full dataset.

## Approach

1. Built a DataFrame from the friend's yearly averages and plotted the trend (line plot).
2. Loaded the full Netflix CSV and filtered to `type == "Movie"`.
3. Kept only `title`, `country`, `genre`, `release_year`, and `duration`.
4. Plotted every movie's duration against release year (scatter plot).
5. Isolated movies under 60 minutes to see what was pulling the average down.
6. Colour-coded non-feature genres (Children, Documentaries, Stand-Up) to check whether they explain the drop.

## Key Findings

- The yearly averages show a clear decline, but they hide the individual movies behind them.
- The scatter plot shows many short films released in the last two decades.
- Most movies under 60 minutes belong to Children, Documentaries, and Stand-Up. These genres cluster at the bottom of the plot.
- **Conclusion:** the evidence does not support the claim that movies are simply getting shorter. Newer releases are overrepresented on the platform, and short non-feature genres pull the average down.

## Tech Stack

- Python 3
- pandas
- matplotlib
- Jupyter Notebook

## Repository Structure

```
.
├── notebook.ipynb        # full analysis
├── datasets/
│   └── netflix_data.csv  # source data
└── README.md
```

## How to Run

```bash
git clone https://github.com/ShahriyarBhutto/Investigating-Netflix-Movies-and-Guest-Stars-in-The-Office.git
cd Investigating-Netflix-Movies-and-Guest-Stars-in-The-Office
pip install pandas matplotlib jupyter
jupyter notebook notebook.ipynb
```

## Limitations and Next Steps

- The conclusion is based on visual inspection only, with no statistical test.
- Next: compare average duration per genre per year, exclude non-feature genres and re-check the trend, and test the trend with a regression.

## Credits

Project outline and dataset: [DataCamp](https://www.datacamp.com/).
