# Palmer Penguins Analysis

This project analyzes body measurements of 333 penguins from three species (Adelie, Chinstrap, and Gentoo) to find out how much males and females differ in body mass. This analysis is for anyone interested in how body mass differs between the sexes and how that difference varies across species. The analysis is done in a JupyterLab notebook using Python, pandas, matplotlib, and seaborn.

## Analysis Question

How much does body mass differ between male and female penguins, and is that difference consistent across the three species?

## Data Sources

* **Palmer Penguins**: Horst AM, Hill AP, Gorman KB (2020). palmerpenguins: Palmer Archipelago (Antarctica) penguin data. R package version 0.1.0. https://allisonhorst.github.io/palmerpenguins/. doi: 10.5281/zenodo.3960218., accessed 12/6/2026. License: The data is available for reuse by CC-0 license.

See `data/README.md` for the full data description and its limits.

## How to Run This Project

1. Clone or download this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in JupyterLab.
4. Choose **Kernel > Restart Kernel and Run All Cells**.

## Key Findings

* Males are heavier than females in all three species, averaging 674.7g more for Adelie (4,043.5g vs. 3,368.8g), 411.8g more for Chinstrap (3,939.0g vs. 3,527.2g), and 805.1g more for Gentoo (5,484.8g vs. 4,679.7g).
* Relative to body size, the gap is largest for Adelie (20.0% of female mass), then Gentoo (17.2%), and then Chinstrap (11.7%), so the difference is not consistent across species.
* The Gentoo penguins have the largest gap by grams at 805.1 grams. However, the Adelie penguins have the largest gap by percent of female mass at 20%, meaning Adelie males are about 20% heavier than Adelie females.

## Limitations and Future Work

* The dataset only covers three species on three islands in the Palmer Archipelago, Antarctica from 2007-2009, and may not represent other penguin populations.
* With more time, I would test whether the gaps are statistically significant and examine other measurements, such as flipper length and bill size, to see whether they show the same differences.

## Project Structure

```
portfolio-project/
├── data/
│   ├── raw/              # Original data, never edited
│   └── README.md         # Data sources and limits
├── notebooks/
│   └── analysis.ipynb    # The full analysis
├── output/
│   └── figures/          # Saved charts
├── requirements.txt
└── README.md
```

## Author

Edward Dominguez, December 2026. Built for CIS215 Foundations of Data
Analytics at Phoenix College.

## AI Usage

Anthropic, Claude Sonnet 5.5, Medium effort level, helped me create my charts and summarize_by_group() function.