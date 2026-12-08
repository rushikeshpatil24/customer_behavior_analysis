# 📊 Customer Shopping Behavior Analysis

An end-to-end data analytics project using **Python, MySQL and Power BI**. It studies 3,900 customer purchases to understand what people buy, how much they spend and who subscribes.

## 📌 Overview

This project follows a complete analytics workflow: loading and cleaning the data in Python, answering 10 business questions with SQL, building an interactive Power BI dashboard, and writing a report with findings and recommendations.

The main objective is to turn raw data into insights that support better business decisions.

## 📂 Dataset

- **Dataset Name:** Customer Shopping Behavior
- **File Format:** CSV (`customer_shopping_behavior.csv`)
- **Size:** 3,900 rows and 18 columns
- **Description:** Customer purchase records with customer details (age, gender, location, subscription status), purchase details (item, category, amount, season, size, color) and shopping behavior (discount applied, previous purchases, purchase frequency, review rating, shipping type).
- **Data issue:** 37 missing values in `Review Rating`

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python (Pandas) | Data loading, cleaning and feature engineering |
| SQLAlchemy + PyMySQL | Loading the cleaned data into MySQL |
| MySQL | Business analysis with SQL queries |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Python development and analysis |

## 🔄 Project Workflow

### 1. Data Loading
- Imported the dataset into Python using Pandas.
- Checked the structure using `info()` and `describe()`.

### 2. Data Cleaning & Feature Engineering
- Filled the 37 missing ratings with the median rating of each product category.
- Renamed columns to snake_case.
- Created `age_group` (Young Adult, Adult, Middle-aged, Senior) from customer ages.
- Created `purchase_frequency_days` from the purchase frequency.
- Dropped `promo_code_used` because it was identical to `discount_applied`.

### 3. SQL Analysis
- Loaded the cleaned data into a MySQL table named `customer`.
- Answered 10 business questions using aggregate functions, grouping, subqueries, `CASE` statements, CTEs and window functions.

### 4. Power BI Dashboard
- Connected the data to Power BI.
- Built KPI cards, charts and slicers for interactive analysis.

### 5. Report & Presentation
- Documented the process, results and recommendations in a project report.
- Summarized the project in a PowerPoint presentation.

## 📈 Dashboard

**Key features:**
- KPI cards: number of customers, average purchase amount, average review rating
- Donut chart: customers by subscription status
- Revenue and sales by category
- Revenue and sales by age group
- Slicers for subscription status, gender, category and shipping type

## 🎯 Results & Key Insights

- Male customers bring about 2x more revenue than female customers ($157,890 vs $75,191).
- Only 27% of customers subscribe, and subscribers spend about the same per purchase ($59.49 vs $59.87).
- Clothing earns about 45% of total revenue.
- Most customers (3,116) are Loyal; only 83 are New.
- Express shipping users spend slightly more than Standard ($60.48 vs $58.46).
- Young Adults bring the most revenue ($62,143), but all age groups are close.
- Gloves are the top-rated product (3.86).

**Recommendations:** boost subscriptions with special benefits, reward repeat buyers, review discount policy, promote top products, and target Young Adults and Express shipping users.

## ▶️ How to Run

**1. Clone the repository**

```bash
git clone https://github.com/rushikeshpatil24/customer_behavior_analysis.git
cd customer_behavior_analysis
```

**2. Install the Python libraries**

```bash
pip install pandas pymysql sqlalchemy cryptography jupyter
```

**3. Run the notebook**
- Open `customer_behavior_Behavior_Analysis.ipynb` in Jupyter.
- Enter your own MySQL username, password and host in the connection cell.
- Run all cells. This cleans the data and creates the `customer` table in a database named `customer_behavior`.

**4. Run the SQL queries**
- Open `customer_behavior_sql_queries.sql` in MySQL Workbench and run the queries.

**5. Open the dashboard**
- Open `customer_behavior_dashboard.pbix` in Power BI Desktop.
- Update the data source to your MySQL `customer` table if asked, then refresh.

## 📁 Project Structure

```text
customer_behavior_analysis/
│
├── .gitignore                                  # Files Git should ignore
├── Business Problem Document.pdf               # Business problem statement
├── Customer Shopping Behavior Analysis.pdf     # Project report
├── Customer-Shopping-Behavior-Analysis.pptx    # Presentation slides
├── LICENSE                                     # MIT license
├── README.md                                   # Project overview
├── customer_behavior_Behavior_Analysis.ipynb   # Python data cleaning and analysis
├── customer_behavior_dashboard.pbix            # Power BI dashboard
├── customer_behavior_sql_queries.sql           # SQL business questions
└── customer_shopping_behavior.csv              # Raw dataset (3,900 rows)
```

## 🚀 Conclusion

This project shows the full process of turning raw data into business insights using Python, SQL and Power BI, from data cleaning to dashboard and recommendations.

## 👨‍💻 Author

- **GitHub:** [rushikeshpatil24](https://github.com/rushikeshpatil24)
- **LinkedIn:** [rushikesh-patil](https://www.linkedin.com/in/rushikesh-patil-59790b427)
- **Email:** [rushikeshpatil1417@gmail.com](mailto:rushikeshpatil1417@gmail.com)
