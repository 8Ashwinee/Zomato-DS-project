<div align="center">

# 🍽️ Zomato Data Analysis

### Exploring restaurant trends, customer ratings, votes, and ordering behaviour with Python

<br/>

![Python](https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-11557C?style=for-the-badge)

<br/>

*A beginner-friendly exploratory data analysis project using a Zomato restaurant dataset.*

</div>

---

## 📌 Project Overview

This project explores a Zomato restaurant dataset to understand restaurant categories, customer engagement, ratings, approximate spending, and online-order behaviour.

Using **Python**, **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**, the notebook cleans the rating column, examines the data, and creates visualizations to identify patterns in the available records.

> **Dataset snapshot:** The notebook displays 148 restaurant records and 7 columns.

## 🎯 Objectives

- Understand the distribution of restaurants across categories.
- Compare customer votes across restaurant types.
- Examine how restaurant ratings are distributed.
- Explore the approximate cost for two people.
- Compare ratings for restaurants that accept online orders with those that do not.
- Explore the relationship between restaurant type and online-order availability.

## 🧰 Tools & Libraries

| Tool | Purpose |
| --- | --- |
| Python | Main programming language |
| Pandas | Loading, cleaning, and analysing tabular data |
| NumPy | Numerical computing |
| Matplotlib | Plotting and chart customization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis environment |

## 📂 Project Structure

```text
zomato-data-analysis/
│
├── Zomato data analysis.ipynb   # Main analysis notebook
├── Zomato data  (1).csv         # Dataset (required)
└── README.md                    # Project documentation
```

*The filenames above describe the files expected by the notebook. Keep the CSV filename exactly as used in the notebook, or update the `pd.read_csv()` path if you rename it.*

## 📊 Dataset Description

The notebook loads the CSV file using:

```python
dataframe = pd.read_csv("Zomato data  (1).csv")
```

The displayed dataset contains **148 rows and 7 columns**:

| Column | Description |
| --- | --- |
| `name` | Restaurant name |
| `online_order` | Whether online ordering is available (`Yes` / `No`) |
| `book_table` | Whether table booking is available (`Yes` / `No`) |
| `rate` | Restaurant rating, initially represented in a format such as `4.1/5` |
| `votes` | Number of votes received |
| `approx_cost(for two people)` | Approximate cost for two people |
| `listed_in(type)` | Restaurant category/type |

## ⚙️ Analysis Workflow

### 1. Import the libraries

The notebook imports Pandas, NumPy, Matplotlib, and Seaborn for data handling and visualization.

### 2. Load the dataset

The CSV file is read into a Pandas DataFrame.

### 3. Clean the rating column

Ratings are initially stored as strings containing a value and a denominator (for example, `4.1/5`). The notebook extracts the value before `/` and converts it to a float.

```python
def handleRate(value):
    value = str(value).split('/')
    value = value[0]
    return float(value)

dataframe['rate'] = dataframe['rate'].apply(handleRate)
```

### 4. Inspect the data

`head()` is used to preview records, while `info()` displays column types and non-null counts.

### 5. Explore restaurant categories

A Seaborn count plot visualizes the number of records in each restaurant category.

### 6. Compare votes by restaurant type

The notebook groups records by `listed_in(type)`, sums the `votes` column, and plots the totals.

### 7. Examine rating distribution

A histogram with four bins is used to view how ratings are distributed.

### 8. Explore approximate spending

A count plot is created for `approx_cost(for two people)` to examine the frequency of cost values.

### 9. Compare ratings by online-order availability

A box plot compares the `rate` distribution for `online_order` values (`Yes` and `No`).

### 10. Compare category and online-order availability

A pivot table counts records by restaurant category and online-order availability. A heatmap displays those counts.

## 🔍 Key Findings

The following are the conclusions recorded in the analysis notebook:

| Area | Finding recorded in the notebook |
| --- | --- |
| Restaurant categories | The majority of restaurants fall in the dining category. |
| Customer votes | Dining restaurants received the maximum number of votes. |
| Rating distribution | Most restaurants received ratings between 3.5 and 4.5. |
| Approximate spending | The notebook identifies approximately ₹300 as the most common cost for two people. |
| Online vs. offline ratings | The notebook reports lower ratings for offline-order restaurants compared with online-order restaurants. |
| Category vs. online orders | Dining restaurants primarily accept offline orders, while cafes primarily receive online orders. |

**Interpretation note:** These are observations from the dataset and visualizations in this notebook. They describe the records analysed; they do not establish that ordering method causes a change in ratings or customer preferences.

## 📈 Visualizations

The notebook creates the following charts:

1. **Restaurant type count plot** — number of restaurants in each category.
2. **Votes by restaurant type** — total votes grouped by category.
3. **Rating distribution histogram** — frequency of restaurant ratings.
4. **Approximate cost count plot** — frequency of cost values for two people.
5. **Online-order rating box plot** — rating comparison between online-order groups.
6. **Restaurant type vs. online-order heatmap** — count of restaurants by category and online-order availability.

## 🚀 Getting Started

### Prerequisites

- Python installed on your system.
- Jupyter Notebook or JupyterLab.
- The dataset file `Zomato data  (1).csv`.

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd zomato-data-analysis
```

Replace `<your-repository-url>` with your actual Git repository URL.

### 2. Install the dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Add the dataset

Place `Zomato data  (1).csv` in the same directory as the notebook.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the analysis notebook and run the cells from top to bottom.

## 💡 Possible Improvements

The current notebook focuses on introductory exploratory analysis. It could be extended by:

- Handling missing values and inconsistent records explicitly.
- Checking for duplicate restaurant entries.
- Improving chart titles, axis labels, and formatting.
- Calculating summary statistics such as mean and median ratings.
- Comparing average ratings and vote counts across categories.
- Adding more detailed analysis of table-booking availability.
- Building an interactive dashboard to explore the findings.

These are suggested next steps, not features currently implemented in the notebook.

## ⚠️ Notes & Limitations

- Results depend on the contents and quality of the supplied CSV file.
- The notebook expects the CSV file to be available at the specified relative path.
- The rating-cleaning function assumes values can be converted to a float after splitting on `/`; unexpected or missing values may need additional handling.
- The analysis is descriptive. It does not prove causation.
- No machine-learning model or predictive system is implemented in this project.

## 👤 Author

**Shailendra Kushwaha**

---

<div align="center">

**If you found this project useful, consider giving the repository a ⭐**

*Made with Python and curiosity.*

</div>
