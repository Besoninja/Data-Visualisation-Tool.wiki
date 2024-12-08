# Welcome
Welcome to the Data Visualisation Tool documentation! This tool helps you analyse and visualise your data through an interactive web interface.

## Quick Start Guide
**1. Installation**
   ```bash
   pip install -r requirements.txt
   streamlit run datavisualisationtool.streamlit.app.py

**2. Basic Usage**

* Upload your data file using the sidebar
* Select columns for analysis
* Choose visualisation types from the available tabs
* Export your results



## Features
### Data Import

**Supported formats:**

* CSV
* Excel (XLSX)
* JSON
* Parquet
* SQLite databases



## Data Cleaning

**Handle missing values:**

* Drop rows
* Fill with mean
* Fill with median
* Fill with mode


> Remove outliers
> Remove duplicate rows

## Visualisation Types

1. Time Series Analysis

* Line Charts
* Area Charts
* Best used for: temporal data, trends over time


2. Relationship Analysis

* Scatter Plots
* Correlation Matrices
* Box Plots
* Violin Plots
* Best used for: exploring relationships between variables


3. Distribution Analysis

* Histograms
* Bar Charts
* Best used for: understanding data distributions



## Statistical Tests

**Two-Variable Analysis**

* Pearson Correlation
* Independent T-test
* Normality Test (Shapiro-Wilk)
* Chi-square test for categorical data



## Customisation Options

* Chart titles
* Colour themes:

1. * Viridis
1. * Plasma
1. * Inferno
1. * Magma


* Legend visibility
* Dark/Light mode

## Export Options

* CSV
* Excel
* JSON
* Parquet

## Troubleshooting
### Common Issues

**1. Memory Usage**

If you see a memory warning, try:

* Using a smaller dataset
* Using the sampling option
* Reducing the number of columns




**2. Visualisation Errors**

* Ensure selected columns match the visualisation type
* Check for missing values in selected columns
* Verify data types are appropriate for the chosen visualisation



## Performance Tips

* Start with a sample of large datasets
* Clean data before creating complex visualisations
* Use appropriate visualisation types for your data size
