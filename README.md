# Electronics Store Sales Analysis: Monthly, City and Product Insights

![Python](https://img.shields.io/badge/Python-3.13-blue)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![License](https://img.shields.io/badge/License-MIT-green)

An exploratory data analysis of **185,652 order lines (178,406 orders)** from a US electronics store in 2019. The project answers five business questions about **monthly sales, city performance, best-selling products, product trends and products bought together**, and ends with a one-page dashboard and practical recommendations.

![Sales Dashboard](visuals/07_dashboard.png)

---

## Business Questions

1. Which month had the best sales?
2. Which city placed the most orders?
3. Which product sold the most, and why?
4. How did the top 5 products trend through the year?
5. Which products are usually bought together?

---

## Dataset

The data comes from a US electronics store and covers 2019 orders in 9 cities (Portland, Oregon and Portland, Maine are kept separate). The data and the project idea come from a Udemy course project by Shan Singh. I rebuilt the whole analysis from scratch, with additional checks and fixes (see "What I did differently" below).

| Column             | Description                                    |
| ------------------ | ---------------------------------------------- |
| `Order ID`         | Order number (one order can have several rows) |
| `Product`          | Product name (19 different products)           |
| `Quantity Ordered` | Number of units ordered                        |
| `Price Each`       | Price of one unit (USD)                        |
| `Order Date`       | Date and time of the order                     |
| `Purchase Address` | Street, city, state and ZIP code               |

File: `data/Sales_data.ftr` (Feather format, about 8 MB)

---

## Data Cleaning

| Step                                            | Rows left | Rows removed |
| ----------------------------------------------- | --------- | ------------ |
| Raw data                                        | 186,850   | 0            |
| Removed completely empty rows                   | 186,305   | 545          |
| Removed repeated header rows hiding in the data | 185,950   | 355          |
| Removed duplicate rows                          | 185,686   | 264          |
| Kept only 2019 orders                           | 185,652   | 34           |

Columns were also converted to proper data types (`int`, `float`, `datetime`), and `City`, `State`, `Month` and `Sales` columns were created.

---

## Key Findings

### 1. December is the best month

- December sales were about **$4.61 million (13.4% of the year)**, while January was the weakest at about **$1.81 million**.
- Total sales for 2019 were about **$34.46 million**.
- The number of orders follows the same pattern, so the peaks come from more customers, not higher prices.

![Monthly Sales](visuals/01_monthly_sales.png)

### 2. San Francisco has the most orders

- San Francisco leads with **42,887 orders (about 24%)**, followed by Los Angeles (28,497) and New York City (23,840).
- The top 3 cities make up about **53% of all orders**.

![Orders by City](visuals/02_orders_by_city.png)

### 3. Cheap products sell the most units, expensive ones earn the most money

- **AAA Batteries (4-pack)** is the best seller by units (30,981).
- The correlation between price and units sold is **-0.60**: the cheaper the product, the more units sold.
- By revenue, the **MacBook Pro** leads with about **$8.03 million (23.3%)** from only 4,724 units. The MacBook Pro, iPhone and ThinkPad bring in about 49% of all revenue.

![Quantity vs Price](visuals/03_quantity_vs_price.png)
![Sales by Product](visuals/04_sales_by_product.png)

### 4. The top 5 products all follow the store's seasonal pattern

- All five peak in **December** and are lowest in **January**, selling about **2.5 to 2.7 times** more in December.
- Each product's monthly units have a correlation of about **1.00** with the store total, so there is no product-specific trend.

![Top 5 Product Trend](visuals/05_top5_product_trend.png)

### 5. Phones are the anchor of product bundles

- 96.1% of orders contain a single item. The most common pairs are **iPhone + Lightning Charging Cable (1,010 orders)** and **Google Phone + USB-C Charging Cable (997 orders)**.
- About 27-30% of phone orders include another product, compared with about 4% for laptop orders.

![Products Sold Together](visuals/06_products_sold_together.png)

---

## Recommendations

1. Prepare stock and marketing ahead of **October to December**, the strongest months.
2. Focus advertising on **San Francisco, Los Angeles and New York City**.
3. Offer **phone + matching cable (+ headphones) bundles** and "customers also bought" suggestions on phone pages.
4. Use cheap accessories to attract customers and expensive devices to earn revenue.

---

## What I Did Differently from the Course Notebook

- Removed **repeated header rows** hidden inside the data before checking for duplicates, so duplicates are counted correctly (264, not 618).
- Removed the **34 orders from January 2020** that would have inflated January 2019.
- Kept the **state** with the city name so the two Portlands are not merged into one.
- Counted **unique orders** instead of rows when ranking cities.
- Added the **revenue view** and a correlation check for the best-selling product question.
- Checked whether the top 5 products behave differently from the store as a whole (they don't).
- Counted **distinct products per order** for the "sold together" analysis, and measured how often phone buyers add accessories.
- Replaced the pie chart with sorted bar charts and added a one-page dashboard.

---

## Tools Used

- **Python 3.13**
- **pandas** and **NumPy** for data cleaning and analysis
- **Matplotlib** and **Seaborn** for charts and the dashboard
- **PyArrow** for reading the Feather file
- **JupyterLab** for the notebook

---

## Project Structure

```
electronics-store-sales-analysis/
├── data/
│   └── Sales_data.ftr
├── notebooks/
│   └── 01_sales_analysis.ipynb
├── visuals/
│   ├── 01_monthly_sales.png
│   ├── 02_orders_by_city.png
│   ├── 03_quantity_vs_price.png
│   ├── 04_sales_by_product.png
│   ├── 05_top5_product_trend.png
│   ├── 06_products_sold_together.png
│   └── 07_dashboard.png
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## How to Run This Project

1. **Clone the repository**

```bash
git clone https://github.com/ualiurrahat/electronics-store-sales-analysis.git
cd electronics-store-sales-analysis
```

2. **Create and activate a virtual environment**

```bash
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

3. **Install the packages**

```bash
pip install -r requirements.txt
```

4. **Start JupyterLab and open the notebook**

```bash
jupyter lab
```

Open `notebooks/01_sales_analysis.ipynb` and choose **Kernel → Restart Kernel and Run All Cells**. All charts and the dashboard are saved in the `visuals` folder.

---

## Limitations

- The data covers **only one year**, so I cannot say if the seasonal pattern repeats every year.
- There is **no customer ID or cost data**, so repeat customers and profit could not be analysed.
- The data does not explain **why** sales rise in December. Holiday shopping is a likely reason, not a proven one.
- The results show relationships, not proof of cause.

---

## Possible Next Steps

- Analyse the **hour of the day** to find the best time to show ads.
- Test whether bundle offers really increase accessory sales.

---

## Author

**Md. Ualiur Rahman Rahat**

- GitHub: [ualiurrahat](https://github.com/ualiurrahat)
- LinkedIn: [Md. Ualiur Rahman Rahat](https://www.linkedin.com/in/ualiurrahat)

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
