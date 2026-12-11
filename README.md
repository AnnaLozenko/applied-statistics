# Applied Statistics

This repository contains my coursework for the **Applied Statistics** module, completed as part of the Higher Diploma in Computing in Data Analytics.

The project explores statistical concepts and methods through practical data analysis using Python and Jupyter Notebook.

## Project Overview

The analysis uses the **Iris dataset** (150 flowers across three species: *Iris setosa*, *Iris versicolor*, and *Iris virginica*) and is structured into four problems in `problems.ipynb`:

1. **Exploring Petal Length:** Evaluates the overall and species-specific distributions of `petal_length` using descriptive statistics, density histograms with superimposed normal curves, and formal Shapiro–Wilk normality tests.  

2. **Correlation Between Petal Length and Petal Width:** Quantifies the linear relationship between `petal_length` and `petal_width` across all flowers and within each species using Pearson's *r* and scatter plots with least-squares regression lines, highlighting subgroup aggregation bias.  

3. **Comparing Species Using t-Tests:** Performs pairwise two-sided Welch's independent-samples *t*-tests across all species pairs for both `petal_length` and `petal_width` at α = 0.05.  

4. **Comparing Species Using ANOVA:** Tests mean differences across all three species simultaneously using one-way ANOVA, examines how multiple pairwise tests inflate the family-wise Type I error rate, and validates test assumptions with Levene's test and a non-parametric Kruskal–Wallis robustness check.

Each problem includes Python code, visualisations, statistical results, and interpretations.

## Key Findings

- **Distributions:** Combined petal length is bimodal and non-normal, whereas each species individually is reasonably approximated by a normal distribution with markedly different spreads.
- **Correlation & Aggregation Bias:** Across all 150 flowers, petal length and petal width are strongly correlated, but the correlation drops sharply within *setosa* and *virginica* while remaining strong in *versicolor*.
- **Species Differences:** Both Welch's pairwise *t*-tests and one-way ANOVA—corroborated by Levene's test for unequal variances and a non-parametric Kruskal–Wallis check—provide evidence that all three species differ in mean petal length and petal width.
- **Practical Takeaway:** Petal measurements cleanly separate *setosa* from the other two species and strongly distinguish *versicolor* and *virginica* on average, though slight edge overlap means individual flowers cannot always be classified from petal size alone.

## Technologies Used

- **Python**: core programming language used for all data processing and statistical analysis.
- **Jupyter Notebook**: interactive notebook environment combining narrative explanations, executable Python code, and inline plots.
- **NumPy**: fast numerical array operations and mathematical utilities.
- **pandas**: tabular data loading, filtering, grouping, and summary tables.
- **Matplotlib**: low-level plotting library used to build histograms, normal curves, and figure layouts.
- **SciPy(`scipy.stats`)**:  probability distributions and statistical tests.
- **Seaborn**: statistical visualisation library built on Matplotlib for scatter plots and linear regression fits.


## Repository Structure

```text
applied-statistics/
├── data/
│   └── iris.csv        # Local copy of the Iris dataset (150 rows)
├── problems.ipynb      # Main analysis notebook (Problems 1–4)
├── requirements.txt    # Pinned Python package dependencies
├── AGENTS.md           # Assessment AI usage guidelines
├── .gitignore          # Files excluded from version control
└── README.md           # Project documentation and setup guide
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AnnaLozenko/applied-statistics.git
cd applied-statistics
```

### 2. Install dependencies

Ensure Python and pip are installed, then run:

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook problems.ipynb
```

Once the notebook opens in your browser, select **Kernel → Restart Kernel and Run All Cells** to reproduce all outputs cleanly in sequential order. The full notebook runs from top to bottom in under 10 seconds on a standard machine.

## Dataset

The **Iris dataset** contains 150 observations (50 flowers per species: *setosa*, *versicolor*, and *virginica*), originally collected by botanist **Edgar Anderson (1935)** on the Gaspé Peninsula, Canada, and popularized by statistician **Ronald Fisher (1936)**. Each observation records four numerical measurements in centimetres:

- Sepal length (`sepal_length`)
- Sepal width (`sepal_width`)
- Petal length (`petal_length`)
- Petal width (`petal_width`)

A local copy (~4 KB) is stored in `data/iris.csv` so the notebook executes reliably offline without requiring additional downloads. It is sourced directly from the [Seaborn Data repository](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv).





