# 📊 Walmart Sales Data Analysis

An exploratory data analysis project focused on **cleaning, preprocessing, and analyzing Walmart weekly sales data** using Python.

The project combines multiple Walmart datasets into a unified dataset, prepares the data for analysis, and explores the factors that may influence weekly sales performance.

## 🎯 Project Objectives

* Clean and preprocess raw Walmart sales data
* Merge multiple datasets into a unified dataset
* Handle missing and inconsistent values
* Convert and validate data types
* Analyze weekly sales trends
* Investigate the relationship between sales and holidays
* Explore the impact of temperature and fuel prices on sales
* Analyze the relationship between store size and weekly sales
* Create visualizations to communicate analytical findings

## 🗂 Dataset

The analysis uses Walmart weekly sales data containing information related to:

* `Weekly_Sales`
* `Date`
* `IsHoliday`
* `Temperature`
* `Fuel_Price`
* `Store`
* `Size`
* `MarkDown` features

The datasets are processed and combined before the exploratory analysis stage.

## 🔄 Data Analysis Workflow

```text
Raw Walmart Datasets
        │
        ▼
┌─────────────────────┐
│   Data Integration  │
│   & Dataset Merge   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Data Cleaning     │
│ Missing / Invalid   │
│ Values & Data Types │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Data Transformation │
│ Grouping &          │
│ Aggregation         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Exploratory Data    │
│      Analysis       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Visualization &     │
│ Analytical Insights │
└─────────────────────┘
```

## 🔍 Analysis Performed

### 📅 Sales Trends

Analysis of Walmart's weekly sales over time to identify changes and patterns in sales performance.

### 🎄 Holiday Impact

Comparison of weekly sales between holiday and non-holiday periods to explore how holidays relate to sales performance.

### 🌡️ Temperature Analysis

Temperature values are grouped into categories such as:

* Cold
* Medium
* Hot

The analysis then compares sales performance across these groups.

### ⛽ Fuel Price Analysis

Exploration of the relationship between fuel prices and weekly sales.

### 🏬 Store Size Analysis

Investigation of how store size relates to weekly sales performance.

## 🧹 Data Preprocessing

The data preparation process includes:

1. Merging the available Walmart datasets
2. Handling missing values
3. Removing invalid or inconsistent records
4. Converting columns to appropriate data types
5. Grouping and aggregating data for analysis
6. Preparing the cleaned data for visualization

## 🛠️ Technologies

| Technology       | Purpose                        |
| ---------------- | ------------------------------ |
| Python           | Data analysis and processing   |
| Pandas           | Data manipulation and cleaning |
| NumPy            | Numerical operations           |
| Matplotlib       | Data visualization             |
| Seaborn          | Statistical visualization      |
| Jupyter Notebook | Interactive analysis           |

## 📁 Project Structure

```text
Walmart-Sales-Data-Analysis/
│
├── data/              # Walmart datasets
├── src/               # Analysis / processing source files
├── requirements.txt   # Python dependencies
├── README.md
├── LICENSE
└── .gitattributes
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/mohamad-karimi/Walmart-Sales-Data-Analysis.git
cd Walmart-Sales-Data-Analysis
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the analysis

Open the project's Jupyter Notebook and execute the analysis cells sequentially.

```bash
jupyter notebook
```

## 📈 Project Output

The project produces:

* A cleaned and prepared dataset
* Exploratory analysis of Walmart weekly sales
* Comparative analysis of different sales factors
* Data visualizations
* Analytical findings related to sales performance

## 💡 Key Areas of Investigation

This project focuses on understanding how different factors are associated with Walmart's weekly sales, including:

```text
Holiday Status
      │
      ├── Weekly Sales
      │
Temperature ──┤
      │        │
Fuel Price ────┤
      │        │
Store Size ────┘
```

The analysis is intended to provide a structured view of retail sales data and demonstrate a practical **data cleaning → exploration → visualization** workflow.

## 📌 Purpose

This project was developed as a **data analysis and portfolio project** to demonstrate practical experience with Python-based data preparation, exploratory analysis, and visualization.

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Mohamad Karimi**

Python Developer | Data Analyst

GitHub: [@mohamad-karimi](https://github.com/mohamad-karimi)
