# 📊 Superstore Sales Dashboard 

> An interactive Tableau dashboard analyzing **9,994 orders** across 4 years, 3 product categories, 4 US regions, and 3 customer segments — surfacing revenue trends, profitability gaps, discount risks, and regional performance.

![Dashboard Preview](Sales_Dashbaord.png)

---

## 📁 Repository Structure

```
superstore-sales-dashboard/
│
├── 📊 Dashboard
│   └── Sales_Dashboard.twbx          # Packaged Tableau workbook (open directly)
│
├── 📂 Data/
│   ├── Orders.csv                    # 2014 orders (1,993 rows)
│   ├── Orders_2015.csv               # 2015 orders (2,102 rows)
│   ├── Orders_2016.csv               # 2016 orders (2,587 rows)
│   ├── Order_2017.csv                # 2017 orders (3,312 rows)
│   ├── Returns.csv                   # 296 returned order IDs
│   └── Managers.csv                  # Region → Manager mapping
│
├── 📸 Screenshots/
│   └── Sales_Dashbaord.png           # Full dashboard screenshot
│
├── 📓 Notebooks/
│   └── EDA.ipynb                     # Exploratory analysis (Python/pandas)
│
└── README.md
```

---

## 🔍 Dashboard Overview

The dashboard was built in **Tableau** and contains the following views:

| Panel | What It Shows |
|---|---|
| Classification of Profit/Loss | Order count split into Loss / Neutral / Profit buckets |
| Sales vs Categories | Total revenue by Furniture, Office Supplies, Technology |
| Profit vs Sales (scatter) | Per-order profit plotted against sales — color-coded by customer |
| Profit Bins | Distribution of customer-level profit — reveals outliers |
| Region vs Sub-Categories | Profit heatmap: region × sub-category |
| Revenue vs Segment | Consumer / Corporate / Home Office revenue comparison |
| Product-wise Top Revenue | Top N products by total revenue (N controlled by parameter) |
| Word Cloud – Sub-Categories | Visual weight = sales volume of each sub-category |

**Filters available:** Category, Customer ID, Sub-Category, Profit range, Top-N parameter, Segment parameter.

---

## 📈 Key Insights (2014–2017)

### 1. Revenue & Profit Growth

| Year | Total Sales | Total Profit | Orders | YoY Sales | YoY Profit |
|------|-------------|--------------|--------|-----------|------------|
| 2014 | $484,248 | $49,544 | 969 | — | — |
| 2015 | $470,533 | $61,619 | 1,038 | **−2.8%** | **+24.4%** |
| 2016 | $609,206 | $81,795 | 1,315 | **+29.5%** | **+32.7%** |
| 2017 | $733,215 | $93,439 | 1,687 | **+20.4%** | **+14.2%** |

**Takeaway:** 2015 was the only year revenue dipped — yet profit still jumped 24%. This signals the business was cleaning up its discount and product mix strategy. From 2016 onward, both sales and orders scaled sharply. Over 4 years, total sales grew **+51.4%** and profit grew **+88.6%**.

---

### 2. Category Performance

| Category | Total Sales | Total Profit | Profit Margin |
|---|---|---|---|
| Technology | $855,354 | $145,455 | **17.0%** |
| Office Supplies | $719,047 | $122,491 | 17.0% |
| Furniture | $741,999 | **$18,451** | **2.5%** |

**Furniture is a problem.** Despite being the second-largest revenue category, it generates barely 2.5 cents of profit per dollar sold. Technology and Office Supplies both yield ~17% margin. Furniture profitability was also inconsistent year-over-year (peaked at $6,960 in 2016, collapsed back to $3,018 in 2017).

---

### 3. Sub-Category Deep Dive — Winners & Losers

**Top performers (by profit):**

| Sub-Category | Sales | Profit | Margin |
|---|---|---|---|
| Copiers | $149,528 | $55,618 | **37.2%** |
| Labels | $12,486 | $5,546 | **44.4%** |
| Paper | $78,479 | $34,054 | **43.4%** |
| Envelopes | $16,476 | $6,964 | **42.3%** |
| Accessories | $167,380 | $41,937 | **25.1%** |

**Loss-making sub-categories:**

| Sub-Category | Sales | Profit | Margin |
|---|---|---|---|
| Tables | $206,966 | **−$17,725** | −8.6% |
| Bookcases | $114,880 | **−$3,473** | −3.0% |
| Supplies | $46,674 | **−$1,189** | −2.5% |

**Tables alone destroyed $17,725 in profit** across 4 years. Every dollar sold on Tables cost the business money. Bookcases and Supplies are in the same territory. These three sub-categories are candidates for pricing reviews or discontinuation.

Conversely, Copiers are the star product — $55K profit on $149K sales is exceptional for a physical goods business.

---

### 4. Regional Profitability

| Region | 2014 | 2015 | 2016 | 2017 | Manager |
|---|---|---|---|---|---|
| West | $20,066 | $20,492 | $24,052 | **$43,809** | Anna Andreadi |
| East | $17,060 | $21,091 | $20,142 | **$33,231** | Chuck Magee |
| South | $11,879 | $8,319 | $17,703 | $8,849 | Cassandra Brandow |
| Central | $540 | $11,717 | $19,899 | $7,551 | Kelly Williams |

**West and East are the profit engines.** West's 2017 profit of $43.8K was its best year by a wide margin — nearly double 2016. Central had a breakout 2016 ($19.9K) but fell back sharply in 2017 ($7.5K). South is volatile — strong 2016, weak 2017.

**Central's problem sub-categories:** Furnishings (−$3,906), Tables (−$3,560), Appliances (−$2,639), and Bookcases (−$1,998) all bleed profit in the Central region specifically. Central is dragged down by these four sub-categories every year.

---

### 5. Customer Segment Trends

| Segment | 2014 | 2015 | 2016 | 2017 |
|---|---|---|---|---|
| Consumer | $266,097 | $266,536 | $296,864 | **$331,905** |
| Corporate | $128,435 | $128,757 | **$207,106** | $241,848 |
| Home Office | $89,716 | $75,239 | $105,235 | $159,463 |

**Consumer is the largest and steadiest segment.** Corporate had a sudden acceleration in 2016 (+60.9% YoY) — suggesting a successful push into B2B that year. Home Office doubled from 2015 to 2017, the fastest growth rate of any segment on a percentage basis.

---

### 6. The Discount Problem

Discounting is directly eroding profit:

| Discount Level | Avg Profit per Order | # of Orders |
|---|---|---|
| No discount (0%) | **$66.90** | 4,798 |
| Low (1–20%) | $26.50 | 3,803 |
| Mid (21–40%) | **−$77.86** | 460 |
| High (>40%) | **−$106.71** | 933 |

**1,393 orders (14% of all orders) were placed at discounts above 20% — and every single one was loss-making on average.** The business is actively paying to make sales in these cases. High-discount orders generate an average loss of $107 each. This is the single biggest controllable profit lever in the dataset.

---

### 7. Returns Analysis

- **296 unique orders** were returned
- **800 line items** impacted — $180,504 in returned sales value
- Technology returns by value: **$72,708** (highest, despite fewer returns than Office Supplies)
- Office Supplies returns: 473 items but only $48,577 in value — low-ticket items

Technology returns are high-value events. A single returned Cisco or Xerox unit can wipe out the margin of dozens of other orders.

---

### 8. Seasonality

Sales peak strongly in **Q4** (Nov–Dec) and **Q1 end** (March):

| Month | Total Sales (4-yr) |
|---|---|
| January | $146,367 |
| February | $124,498 |
| March | **$220,954** |
| September | **$264,656** |
| November | **$285,505** |
| December | $252,885 |

November is consistently the biggest sales month. September shows a mid-year spike — likely back-to-school/office procurement cycles. February is the slowest month every year.

---

### 9. Geographic Hotspots & Problem States

**Top 5 states by sales:**
1. California — $457,688
2. New York — $310,876
3. Texas — $170,188
4. Washington — $138,641
5. Pennsylvania — $116,512

**States losing money despite high sales:**

| State | Profit |
|---|---|
| Texas | **−$25,729** |
| Ohio | **−$16,971** |
| Pennsylvania | **−$15,560** |
| Illinois | **−$12,608** |
| North Carolina | **−$7,491** |

Texas is the most alarming case — **third-largest state by sales revenue but the single biggest profit drain**. This points to heavy discounting, high return rates, or poor product mix in the Texas market specifically.

---

### 10. Shipping Mode

| Mode | Orders | Share |
|---|---|---|
| Standard Class | 5,968 | **59.7%** |
| Second Class | 1,945 | 19.5% |
| First Class | 1,538 | 15.4% |
| Same Day | 543 | 5.4% |

Standard Class dominates. Same Day is a small but growing premium offering.

---

## 🚨 Top Actionable Findings

1. **Stop discounting above 20%.** Orders with >20% discount are loss-making on average. This is destroying ~$100K in potential profit annually.
2. **Tables is the biggest single sub-category loss-maker.** −$17,725 over 4 years. Revisit pricing or exit this sub-category.
3. **Texas needs a profitability audit.** High revenue, deeply negative profit — something structural is wrong (product mix, regional reps, returns).
4. **Furniture margin is near zero.** The entire category operates at 2.5% margin vs 17% for Technology. Re-price or deprioritize low-margin Furniture lines.
5. **Central Region needs sub-category management.** Furnishings, Tables, Appliances, and Bookcases all lose money in Central specifically.
6. **Invest more in Copiers, Paper, Labels, Envelopes.** These have 37–44% margins and should be promoted far more aggressively.

---

## 🛠️ Tools & Tech Stack

- **Visualization:** Tableau Desktop
- **Data:** CSV (cleaned, split by year)
- **Analysis:** Python / pandas (EDA notebook)
- **Charts used:** Bar charts, Scatter plot, Heatmap, Histogram (Profit Bins), Word Cloud, Parameter-driven filters

---

## 🗂️ Data Dictionary

| Field | Description |
|---|---|
| Order ID | Unique identifier for each order |
| Order Date | Date order was placed |
| Ship Date | Date order was shipped |
| Ship Mode | Shipping tier: Standard, Second, First, Same Day |
| Customer ID / Name | Customer identifier |
| Segment | Consumer, Corporate, or Home Office |
| Country / City / State / Region | Geographic hierarchy |
| Product ID / Name | Product identifier and full name |
| Category | Furniture, Office Supplies, Technology |
| Sub-Category | 17 sub-categories (e.g., Chairs, Phones, Binders) |
| Sales | Revenue in USD |
| Quantity | Units sold |
| Discount | Discount fraction applied (0.0 to 0.8) |
| Profit | Net profit/loss in USD |

---

## ▶️ How to Open the Dashboard

1. Download and install [Tableau Public](https://public.tableau.com/en-us/s/download) (free)
2. Open `Sales_Dashboard.twbx`
3. All data is embedded — no extra setup needed
4. Use the **Category**, **Sub-Category**, and **Segment** filters in the right panel
5. Adjust the **Top-N** slider to control how many products appear in the product revenue chart


---

## 🛠️ Tools Used

- **Tableau Desktop** — data modeling, visualizations
- **CSV files** — raw data source (no SQL server required)
- Dataset inspired by the MySQL Sample Database (Classic Models)

---

## 📚 Reference

Dashboard layout and visual concepts inspired by a guided Power BI tutorial from WsCube Tech, Youtube.



