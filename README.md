
## 📌 Project Overview

This project focuses on analyzing the Chipotle dataset using Python and Pandas. The main objective is to understand how to filter and sort data, perform calculations, and extract meaningful information from a real-world food ordering dataset.

In this project, I worked with the `chipotle.tsv` dataset to explore product prices, item quantities, and customer ordering patterns.

## 🎯 Objectives

- Learn how to import and explore datasets using Pandas.
- Convert price columns into numeric data types.
- Filter products based on their prices.
- Calculate the price of individual items.
- Sort products alphabetically.
- Identify the most expensive item.
- Analyze the ordering frequency of specific products.
- Filter orders based on quantity.

## 🛠️ Technologies Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Google Colab / Jupyter Notebook** – Development environment.

## 📂 Dataset Information

The project uses the `chipotle.tsv` dataset, which contains information about food orders from Chipotle.

Important columns include:

| Column | Description |
|---|---|
| order_id | Unique order identification |
| quantity | Number of items ordered |
| item_name | Name of the food product |
| choice_description | Additional product details |
| item_price | Price of the ordered item |

## 📊 Tasks Performed

### 1. Importing Libraries
Imported Pandas and NumPy for data analysis.

### 2. Loading the Dataset
Loaded the TSV file using Pandas `read_csv()` with tab separation.

### 3. Data Cleaning
Removed the dollar ($) symbol from the `item_price` column and converted it into a numeric data type using `astype(float)`.

### 4. Filtering Products
Prepared the data to identify products costing more than $10.

### 5. Calculating Individual Item Prices
Created a new column called `each_items_price` by dividing the total item price by the quantity.

### 6. Sorting Data
Sorted the dataset alphabetically using the `item_name` column.

### 7. Finding the Most Expensive Item
Used the `max()` function and filtering conditions to identify the highest individual item price and its quantity.

### 8. Counting Veggie Salad Bowl Orders
Used `value_counts()` and Boolean filtering to calculate how many times Veggie Salad Bowl was ordered.

### 9. Filtering Canned Soda Orders
Identified how many times customers ordered more than one Canned Soda using filtering conditions.

## 💡 Key Pandas Functions Learned

- `pd.read_csv()`
- `head()`
- `astype()`
- `str.replace()`
- `sort_values()`
- `max()`
- `value_counts()`
- `sum()`
- `shape`
- Boolean Filtering

## 📚 Learning Outcomes

Through this project, I learned how to:

- Work with TSV datasets.
- Clean and transform data.
- Apply filtering and sorting techniques.
- Perform calculations using Pandas.
- Use conditional statements for data analysis.
- Extract useful insights from datasets.

## 🚀 Conclusion

This project helped me improve my practical understanding of Python and Pandas. It provided hands-on experience in data cleaning, filtering, sorting, and analyzing real-world datasets.

It is a beginner-level project and an important step in my journey toward becoming a Data Analyst.

---

**#Python #Pandas #NumPy #DataAnalysis #DataAnalytics #GitHub #BeginnerProject**
