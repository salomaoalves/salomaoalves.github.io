## Spoken languages

- **Portuguese:** native
- **English:** professional working proficiency
- **Spanish:** basic

## Programming languages

I work mainly with **Python**, **SQL** and **ECL** (the language of HPCC Systems), and I am familiar with **R**.

## Study notes

The rest of this page is a guide to my [Languages repo on GitHub](https://github.com/salomaoalves/Languages), where I keep study notes on the programming languages I have learned or explored.

The repo is a work in progress, and some notes go deeper than others depending on the goal of the study. Julia, Python and R have their own folders and the most detailed notes.

The root also has two short files with the basics of [**GoLang**](https://github.com/salomaoalves/Languages/blob/main/GoLang.md) and [**Octave**](https://github.com/salomaoalves/Languages/blob/main/Octave.md). Both are interesting, but they are not widely used in data work, so I only covered the first steps. A `test.mojo` file has early notes on **Mojo**, a newer language.

Besides the language folders, `img` holds the images used in some files, and `Human` has notes on spoken languages: grammar and tricky words in [**English**](https://github.com/salomaoalves/Languages/blob/main/Human/english.md) and [**Spanish**](https://github.com/salomaoalves/Languages/blob/main/Human/espanol.md).

## [Julia](https://github.com/salomaoalves/Languages/tree/main/Julia)
> A high-level, general-purpose dynamic programming language, most commonly used for numerical analysis and computational science.

Julia aims for the speed of C with features borrowed from Lisp, Python, Ruby, R and Matlab. It compiles programs to machine code through LLVM.

The notes are Jupyter notebooks (`.ipynb`); the `data` folder holds the datasets they use.

[**AI_ML.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Julia/AI_ML.ipynb)\
How to run AI and machine learning methods: dimensionality reduction, label encoding, AUC and confusion matrix, clustering, classification and regression.

[**Base.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Julia/Base.ipynb)\
The basics, a starting point for beginners: operators, installing and using packages, data types, data structures, loops, functions, constructors and macros. Enough to build small applications and solve computing problems.

[**Dataframe.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Julia/Dataframe.ipynb)\
Functions, methods and tricks for working with DataFrames: reading them in more than one way, filtering, selecting rows, joining, renaming columns and rows, inspecting the data, transforming and grouping, sorting and handling missing values. In short, what you need to process and clean data.

[**LoadData.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Julia/LoadData.ipynb)\
Reading and writing data in many formats, including Arrow, TXT, delimited files, CSV, XLSX, JLD, NPZ, RDA and MAT.

[**Math.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Julia/Math.ipynb)\
More math: statistical distributions and linear algebra.

[**Visualization.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Julia/Visualization.ipynb)\
How to plot data.


## [Python](https://github.com/salomaoalves/Languages/tree/main/Python)
> A high-level, general-purpose programming language. Its design philosophy emphasizes code readability with the use of significant indentation.

Python is dynamically typed, interpreted and garbage-collected, and it supports procedural, object-oriented and functional programming.

The notes are Jupyter notebooks (`.ipynb`); the `data` folder holds the datasets used in the code examples.

[**Base.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/Base.ipynb)\
The basics, a starting point for beginners: variables, operators, data types, collections (lists, dicts, sets), control flow (if, loops, error handling), functions, object-oriented programming and reading and editing files.

[**CustomFunc.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/CustomFunc.ipynb)\
Functions I wrote myself for reuse in future projects, such as sending an email or an SMS.

[**Database.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/Database.ipynb)\
Working with data means working with databases. This notebook shows how to connect to SQLite, MySQL, PostgreSQL, AWS RDS, BigQuery, MongoDB and Neo4j, run queries and more.

[**DataScienceCode.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/DataScienceCode.ipynb)\
Reusable code for data science projects: preprocessing (removing outliers and missing values, label encoding) and exploration (distributions, pivot tables, data summaries). The *Free Code* section has snippets for everyday tasks such as handling dates and filters.

[**libsPython.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/libsPython.ipynb)\
One of Python's strengths is its libraries. This notebook covers several of them, with a list at the top of every library it includes.

[**ML&AI.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/ML%26AI.ipynb)\
Machine learning and AI methods: handling under- and oversampling of the target, feature engineering and selection, algorithms (association rules, classification and regression, model interpretation) and neural networks.

[**Others.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/Others.ipynb)\
Topics still in an early stage. When a topic grows, it moves to its own notebook.

[**Statistics.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/Statistics.ipynb)\
Statistical functions and methods: qualitative and quantitative data, correlation and association, sampling, statistical tests, and common distributions with examples.

[**Visualization.ipynb**](https://github.com/salomaoalves/Languages/blob/main/Python/Visualization.ipynb)\
Plotting with Matplotlib, Seaborn and Plotly, building a dashboard with Plotly, and helper functions to set up the plotting environment.


## [R](https://github.com/salomaoalves/Languages/tree/main/R)
> An open-source programming language for statistical computing and graphics, supported by the R Core Team and the R Foundation for Statistical Computing.

The folder starts with two cheat sheets (PDF) for the [*dplyr*](https://github.com/salomaoalves/Languages/blob/main/R/R-Dplyr-CheatSheet.pdf) and [*ggplot2*](https://github.com/salomaoalves/Languages/blob/main/R/R-GGPlot2-CheatSheet.pdf) packages, followed by three Markdown files with the notes.

[**R.md**](https://github.com/salomaoalves/Languages/blob/main/R/R.md)\
The basics, a starting point for beginners: R Markdown, built-in functions, data types, operators, object-oriented programming, data structures, packages (dplyr, tidyr and others) and plotting.

[**RDataScience.md**](https://github.com/salomaoalves/Languages/blob/main/R/RDataScience.md)\
Steps of a data science project with data in a data frame: cleaning, correlation, feature selection, train/test split and machine learning.

[**RStatistics.md**](https://github.com/salomaoalves/Languages/blob/main/R/RStatistics.md)\
Statistical functions and methods: qualitative and quantitative data, correlation, combinatorics and sampling, common distributions with examples, statistical tests and multivariate analysis.
