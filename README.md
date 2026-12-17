
# COVID-19 Global Data Analysis and Visualization

<p align="center">
  <strong>Exploratory Data Analysis of Global COVID-19 Statistics Using Python</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook">
</p>

---

## Project Overview

The COVID-19 pandemic generated a significant amount of data worldwide. Analyzing this data helps understand the distribution of cases, compare the impact across countries, and identify patterns in the available statistics.

This project focuses on analyzing and visualizing global COVID-19 data using Python. It involves data cleaning, exploratory data analysis (EDA), statistical analysis, and graphical representations to gain meaningful insights into confirmed cases, deaths, recoveries, and other pandemic-related statistics.

## Objectives

- Analyze global COVID-19 statistics.
- Explore confirmed cases, deaths, recoveries, and active cases.
- Compare COVID-19 statistics across different countries.
- Identify countries with the highest confirmed cases.
- Examine relationships between cases, deaths, and recoveries.
- Create meaningful visualizations to communicate data insights.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive development environment |
| CSV | Dataset format |

## Dataset

The project uses a COVID-19 dataset stored in `covid_19_data.csv`.

**Dataset Information:**
- File Format: CSV
- Records: 209
- Attributes: 17

**Important Attributes:**

| Attribute | Description |
|---|---|
| Country/Region | Name of the country or region |
| Continent | Continent name |
| Population | Country population |
| TotalCases | Total confirmed COVID-19 cases |
| NewCases | Newly reported cases |
| TotalDeaths | Total reported deaths |
| NewDeaths | Newly reported deaths |
| TotalRecovered | Total recovered cases |
| ActiveCases | Currently active cases |
| TotalTests | Total tests conducted |
| WHO Region | WHO geographical region |

The dataset also includes additional statistics such as critical cases and population-normalized measures.

## Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Examined the dataset structure and initial records.

### 2. Data Cleaning and Preprocessing
- Checked for missing values.
- Identified missing data across columns.
- Handled missing values by replacing them with zero for the analysis.

### 3. Exploratory Data Analysis (EDA)
- Explored the overall COVID-19 statistics.
- Analyzed confirmed cases, deaths, and recoveries.
- Grouped data by country.
- Sorted countries based on confirmed cases.
- Identified the top 10 countries with the highest confirmed cases.

### 4. Data Visualization
- Created charts using Matplotlib.
- Used Seaborn for statistical visualizations.
- Compared COVID-19 statistics across countries.
- Presented findings through graphical representations.

### 5. Correlation Analysis
- Examined relationships between total cases, deaths, and recoveries.
- Calculated correlations between selected numerical variables.
- Used a heatmap to visualize the correlation matrix.

flowchart TD
    A([Start]) --> B[Load COVID-19 Dataset]
    B --> C[Data Inspection]
    C --> D[Data Cleaning and Preprocessing]
    D --> E[Exploratory Data Analysis]
    E --> F[Country-wise Analysis]
    F --> G[Statistical and Correlation Analysis]
    G --> H[Data Visualization]
    H --> I[Insights and Interpretation]
    I --> J([End])

    style A fill:#d4edda,stroke:#28a745,color:#000
    style J fill:#d4edda,stroke:#28a745,color:#000
    
## Key Analysis and Visualizations

The project includes the following analyses:

1. **Global COVID-19 Statistics:** Analysis of confirmed cases, deaths, and recoveries.
2. **Country-wise Analysis:** Comparison of COVID-19 statistics across countries.
3. **Top 10 Affected Countries:** Visualization of countries with the highest confirmed cases.
4. **COVID-19 Statistics Visualization:** Line chart based on the observation dates constructed in the notebook.
5. **Correlation Heatmap:** Visualization of relationships between selected numerical variables.
6. **Lockdown Date Reference:** An illustrative lockdown-date marker included in the notebook's constructed date axis.

**Note:** The observation dates used in the notebook are constructed for visualization purposes. They should not be interpreted as actual daily reported COVID-19 records or as evidence of lockdown impact.

## Project Structure

```text
COVID-19-Global-Data-Analysis-and-Visualization/
│
├── covid_19_data.csv
│
├── Final_project(python).ipynb
│
└── README.md
```

## Installation and Setup

Follow these steps to run the project on your local system.

### 1. Clone the Repository

```bash
git clone https://github.com/GokaniRiya/COVID-19-Global-Data-Analysis-and-Visualization.git
```

### 2. Navigate to the Project Directory

```bash
cd COVID-19-Global-Data-Analysis-and-Visualization
```

### 3. Install Required Libraries

```bash
pip install pandas matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

- Open `Final_project(python).ipynb`.
- Ensure that `covid_19_data.csv` is in the same directory.
- Execute the notebook cells sequentially.

## Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Data Manipulation using Pandas
- Exploratory Data Analysis (EDA)
- Data Aggregation and Grouping
- Data Visualization
- Statistical Correlation Analysis
- Jupyter Notebook

## Conclusion

This project demonstrates the use of Python for analyzing and visualizing global COVID-19 statistics. Through data cleaning, exploratory data analysis, country-wise comparisons, and correlation analysis, it provides an organized approach to understanding the available pandemic data.

---

<p align="center">
  <strong>Thank you for visiting this repository!</strong>
</p>
