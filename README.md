# 🛒 E-Commerce Sales Analysis Dashboard — US Superstore (2011–2014)

> **Excel · Power Query · Pivot Tables · Data Visualization | E-Commerce Analytics**

An end-to-end sales analytics project on a US-based e-commerce superstore covering **4 years (2011–2014)** of transactional data. Analyzed **9,994 orders** across 3 product categories, 4 regions, and 3 customer segments to uncover revenue drivers, profit leakage, and growth opportunities — built into a fully interactive Excel dashboard.

---

## 📥 Download Dataset

> The Excel file exceeds GitHub's 25MB limit and is hosted on Google Drive.

| File | Description | Link |
|---|---|---|
| 📊 **Ecommerce_Sales_Analysis.xlsx** | Full dataset + Dashboard | [Open / Download](YOUR_GOOGLE_DRIVE_LINK_HERE) |

---

## 📊 Dashboard

> *(Add your dashboard screenshot here after uploading to GitHub)*
> `![Dashboard](images/dashboard.png)`

---

## 📁 Project Structure

```
ecommerce-sales-analysis/
│
├── images/
│   └── bg.jpg
└── README.md

> 📌 Ecommerce_Sales_Analysis.xlsx is hosted on Google Drive (see Download link above)
```

### Sheets Inside the Workbook

| Sheet | Description |
|---|---|
| `Data` | Raw transactional data (9,994 rows × 22 columns) |
| `DASHBOARD` | Final interactive Excel dashboard |
| `KPI` | Monthly KPI aggregations |
| `KPI YOY` | Year-over-year KPI comparisons |
| `combo_chart` | Sales & Profit combo chart data |
| `waterfall` | Profit waterfall chart data |
| `pie` | Segment/category pie chart data |
| `Map` | Geographic sales data |
| `Top 5` | Top 5 sub-categories analysis |
| `layout` | Dashboard layout grid |

---

## 🗃️ Dataset Overview

| Attribute | Detail |
|---|---|
| **Period** | 2011 – 2014 |
| **Total Records** | 9,994 orders |
| **Country** | United States |
| **Columns** | 22 fields per record |

### Key Columns

| Column | Description |
|---|---|
| `Order ID` | Unique order identifier |
| `Order Date / Ship Date` | Transaction and shipping dates |
| `Ship Mode` | Standard / Second / First Class / Same Day |
| `Customer Name / Segment` | Consumer, Corporate, Home Office |
| `Region / State / City` | Geographic breakdown |
| `Category / Sub-Category` | Product hierarchy |
| `Sales` | Revenue per line item |
| `Quantity` | Units sold |
| `Discount` | Discount applied (0–1) |
| `Profit` | Profit per line item |

---

## 📈 Key KPIs — Overall (2011–2014)

| KPI | Value |
|---|---|
| **Total Sales** | **$2,297,201** |
| **Total Profit** | **$286,397** |
| **Profit Margin** | **12.5%** |
| **Total Orders** | **9,994** |
| **Total Quantity Sold** | **37,873 units** |

---

## 📅 Year-over-Year Performance

| Year | Sales | Profit | Growth (Sales) |
|---|---|---|---|
| 2011 | $484,247 | $49,544 | — |
| 2012 | $470,533 | $61,619 | -2.8% |
| 2013 | $608,474 | $81,727 | +29.3% |
| **2014** | **$733,947** | **$93,508** | **+20.6%** |

> Sales grew **51.6% from 2011 to 2014**. Profit nearly doubled (+88.8%) over the same period.

---

## 🗂️ Sales & Profit by Category

| Category | Sales | Profit | Margin % |
|---|---|---|---|
| **Technology** | **$836,154** | **$145,455** | **17.4%** ✅ |
| Office Supplies | $719,047 | $122,491 | 17.0% ✅ |
| Furniture | $742,000 | $18,451 | **2.5% ❌** |

> **Furniture generates high revenue but razor-thin margins (2.5%)** — dragged down heavily by Tables and Bookcases losses.

---

## 📦 Top Sub-Categories by Sales

| Sub-Category | Sales | Profit |
|---|---|---|
| **Phones** | **$330,007** | $44,516 |
| Chairs | $328,449 | $26,590 |
| Storage | $223,844 | $21,279 |
| Tables | $206,966 | **-$17,725 ❌** |
| Binders | $203,413 | $30,222 |
| Machines | $189,239 | $3,385 |
| Accessories | $167,380 | $41,937 |
| Copiers | $149,528 | $55,618 |

**Most Profitable Sub-Categories:**

| Sub-Category | Profit |
|---|---|
| 🥇 Copiers | $55,618 |
| 🥈 Phones | $44,516 |
| 🥉 Accessories | $41,937 |

**Loss-Making Sub-Categories:**

| Sub-Category | Profit |
|---|---|
| ❌ Tables | -$17,725 |
| ❌ Bookcases | -$3,473 |
| ❌ Supplies | -$1,189 |

---

## 👥 Sales by Customer Segment

| Segment | Sales | Profit | Profit % |
|---|---|---|---|
| **Consumer** | **$1,161,401** | **$134,119** | **46.8%** |
| Corporate | $706,146 | $91,979 | 30.8% |
| Home Office | $429,653 | $60,299 | 22.4% |

> **Consumers are the dominant segment** — nearly half of all sales and profit.

---

## 🌎 Sales by Region

| Region | Sales | Profit |
|---|---|---|
| **West** | **$725,458** | **$108,418** ✅ |
| East | $678,781 | $91,523 |
| Central | $501,240 | $39,706 |
| South | $391,722 | $46,749 |

> **West is the most profitable region**; Central has the weakest margin despite decent sales volume.

**Top 5 States by Sales:**

| State | Sales |
|---|---|
| California | $457,688 |
| New York | $310,876 |
| Texas | $170,188 |
| Washington | $138,641 |
| Pennsylvania | $116,512 |

---

## 🚚 Orders by Ship Mode

| Ship Mode | Orders |
|---|---|
| **Standard Class** | **5,968 (59.7%)** |
| Second Class | 1,945 (19.5%) |
| First Class | 1,538 (15.4%) |
| Same Day | 543 (5.4%) |

---

## 📅 Monthly Sales Trend (2014)

| Month | Sales | Notes |
|---|---|---|
| Jan | $44,703 | |
| Feb | $20,284 | 🔻 Lowest |
| Mar | $53,909 | |
| Sep | $90,489 | |
| Oct | $77,794 | |
| **Nov** | **$112,326** | 🔺 Peak |
| Dec | $90,475 | |

> **November is consistently the peak month** (holiday/Black Friday effect). **February is the weakest** month.

**Overall Monthly Pattern (all years):**

| Month | Total Sales |
|---|---|
| Nov | $349,120 🔺 |
| Dec | $332,177 |
| Sep | $309,770 |
| Feb | $60,173 🔻 |

---

## 💸 Discount Impact on Profit

| Discount Range | Total Profit |
|---|---|
| **0%** | **+$320,988** ✅ |
| 1–20% | +$100,785 |
| 21–40% | **-$35,817** ❌ |
| 41–60% | **-$28,944** ❌ |
| 61–100% | **-$70,614** ❌ |

> **Discounts above 20% destroy profit** — orders with discounts above 20% collectively lost $135,375. This is the single biggest lever for margin improvement.

---

## 🔑 Key Business Insights

1. **Sales grew 51.6%** over 4 years — healthy growth trajectory
2. **Technology is the star category** — highest sales AND best margin (17.4%)
3. **Furniture is a value trap** — $742K in sales but only 2.5% margin; Tables alone lost $17,725
4. **Discounts above 20% are profit killers** — collectively cost $135,375 in losses
5. **West region leads profitability**; Central underperforms on margin
6. **Copiers have the best profit efficiency** — $55K profit on $149K sales (37% margin)
7. **Consumer segment drives 47% of all profit** — highest priority for retention
8. **November is peak month** every year — Q4 (Sep–Nov) is make-or-break for annual targets
9. **California + New York = 33% of total revenue** — top 2 states dominate
10. **Standard Class shipping = 60% of orders** — logistics cost optimization opportunity

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| **Microsoft Excel** | Dashboard, KPI cards, interactive charts |
| **Power Query** | Data cleaning, type casting, transformations |
| **Pivot Tables** | Sales/profit aggregation by category, region, segment |
| **Combo Chart** | Sales + Profit monthly trend (bar + line) |
| **Waterfall Chart** | Profit breakdown by sub-category |
| **Map Chart** | Geographic sales distribution |
| **Slicers** | Filter by Year, Region, Segment, Category |

---

## ⚙️ Data Processing Steps

1. Loaded 9,994-row raw dataset into Power Query
2. Standardized date formats, extracted Year and Month columns
3. Calculated `Profit Margin %` = Profit ÷ Sales
4. Created discount buckets for discount impact analysis
5. Built Pivot Tables for each dashboard visual
6. Connected all charts to unified slicer panel (Year + Category + Segment)
7. Designed KPI cards with YoY comparison indicators

---

## 🚀 How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/Swaroop0724/Ecommerce-Sales-Analysis.git
   ```
2. Download **`Ecommerce_Sales_Analysis.xlsx`** from the Google Drive link above
3. Open in **Microsoft Excel 2019 or later**
4. Go to the **`DASHBOARD`** sheet
5. Use slicers to filter by **Year**, **Region**, **Segment**, or **Category**
6. All charts and KPIs update dynamically

---

## 🤝 Acknowledgements

- Dataset based on the popular **Sample Superstore** dataset
- Project inspired by [Codebasics](https://codebasics.io/) Excel Analytics course

---

## 📬 Contact

**Jyothi Swaroop Ganapavarapu**  
MS Data Science | University of North Texas  
🔗 [LinkedIn](https://linkedin.com/in/ganapavarapu-jyothi-swaroop) · [GitHub](https://github.com/Swaroop0724)
