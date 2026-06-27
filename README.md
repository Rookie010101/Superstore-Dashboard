# 🛒 Superstore Sales Dashboard

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![CSV Data](https://img.shields.io/badge/Dataset-9%2C994%20Records-6929C4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

**An interactive Power BI dashboard providing end-to-end visibility into Superstore sales, profitability, and regional performance across the United States.**

</div>

---

## 📸 Dashboard Preview

### Page 1 — Sales Overview
![Superstore Sales Overview](Screenshots/ss_pg1.png)

### Page 2 — Order Details
![Order Details](Screenshots/ss_pg2.png)

---

## 📊 Key Metrics at a Glance

| Metric | Value |
|---|---|
| 💰 **Total Sales** | $1,497K |
| 📈 **Total Profit** | $178.6K |
| 📦 **Total Quantity Sold** | 25K units |
| 🏷️ **Average Discount** | 16% |

---

## 🗂️ Dataset Overview

**File:** `Superstore_Dataset.csv`
**Records:** 9,994 orders
**Scope:** United States · Multi-year · Consumer & Corporate segments

### Columns

| Column | Description |
|---|---|
| `Order ID` | Unique identifier for each order |
| `Order Date` / `Ship Date` | Transaction and fulfilment dates |
| `Ship Mode` | Standard Class · Second Class · First Class · Same Day |
| `Customer Name` / `Segment` | Customer details and segment (Consumer / Corporate / Home Office) |
| `Region` / `State` / `City` | Geographic breakdown across 4 US regions |
| `Category` / `Sub-Category` | Product hierarchy (Furniture · Office Supplies · Technology) |
| `Product Name` | Individual product name |
| `Sales` | Revenue per line item |
| `Quantity` | Units sold |
| `Discount` | Discount rate applied |
| `Profit` | Net profit per line item |

---

## 📈 Dashboard Features

### 🔍 Page 1 — Sales Overview

- **Region Filter** — Slice all visuals by Central · East · South · West
- **Category Filter** — Drill into Furniture · Office Supplies · Technology
- **KPI Cards** — At-a-glance totals for Sales, Profit, Quantity, and Average Discount
- **Top Revenue by Product Sub-Category** — Ranked horizontal bar chart highlighting top performers (Chairs $216K, Phones $209K, Storage $152K, Tables $144K, Binders $139K)
- **Profit by Region** — Comparative bar chart showing West leads with $66K profit, followed by East ($50K), South ($38K), and Central ($25K)

### 🧾 Page 2 — Order Details

- **Searchable & sortable transaction table** with all order-level fields
- Columns: Order ID · Customer Name · Category · City · Year · Month · Day · Sub-Category · State · Region · Ship Mode · Product Name · Total Quantity · Total Sales
- Enables granular drill-down from summary insights to individual orders

---

## 🏆 Top Insights

- 🥇 **West region** is the most profitable at **$66K**, driven by high-volume California orders
- 🪑 **Chairs** lead all sub-categories at **$216K** in revenue
- 📱 **Phones** are a close second at **$209K**, reflecting strong Technology category performance
- 📉 **Central region** lags in profitability at **$25K** — a potential area for strategic focus
- 🗃️ **Office Supplies** (Binders, Storage) appear in 3 of the top 5 revenue sub-categories

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free) or Power BI Service

### Steps

```bash
# 1. Clone or download this repository
git clone https://github.com/your-username/superstore-dashboard.git

# 2. Open the dataset
#    Superstore_Dataset.csv is ready to import into Power BI

# 3. Open the dashboard PDF for a static preview
#    Superstore_dashboard.pdf
```

1. Launch **Power BI Desktop**
2. Go to **Home → Get Data → Text/CSV** and load `Superstore_Dataset.csv`
3. Use **Transform Data** to verify column types (dates, decimals)
4. Recreate or explore the visuals using the screenshots as reference

---

## 📁 Repository Structure

```
superstore-dashboard/
│
├── 📄 README.md                   ← You are here
├── 📊 Superstore_Dataset.csv      ← Raw dataset (9,994 records)
├── 📑 Superstore_dashboard.pdf    ← Static dashboard export
├── 🖼️ ss_pg1.png                  ← Sales Overview screenshot
└── 🖼️ ss_pg2.png                  ← Order Details screenshot
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Microsoft Power BI** | Dashboard creation & interactivity |
| **CSV / Excel** | Source data storage |
| **DAX** | Calculated measures (Total Sales, Profit, Avg Discount) |

---

## 📬 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to open an issue or submit a pull request.

---

<div align="center">

Made with ❤️ by **CHIRAG MODI** using Power BI &nbsp;·&nbsp; Data: US Superstore Sales

</div>
