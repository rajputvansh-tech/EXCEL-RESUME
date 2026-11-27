# 📦 Procurement & Delivery Analysis Dashboard
### End-to-End Data Project | Excel (Data Cleaning) + Power BI (DAX & Dashboard)

> A complete analytics workflow: raw procurement data → cleaned in Excel → modelled with DAX → turned into an interactive Power BI dashboard that answers real supply-chain questions.



---

## 🎯 Project Objective

Procurement and logistics teams need quick answers to questions like:

- How much are we spending, and where?
- Which shipment modes drive freight cost?
- Which manufacturing sites and vendors matter most?
- Are deliveries arriving on time?

This project turns messy raw shipment data into a clean, filterable dashboard that answers these questions in seconds.

---

## 📊 Key Metrics (KPIs)

| KPI | Value |
|---|---|
| **Total Line Item Value** | 73.76M |
| **Total Freight Cost** | 4.22M |
| **On-Time Delivery (OTD) Rate** | 84.79% |
| **Total Quantity** | 14M |

---

## 🔍 Dashboard Visuals

| Visual | What it shows |
|---|---|
| **Map: Top 5 Countries by Value** | Geographic concentration of procurement value |
| **Donut: Freight Share by Shipment Mode** | Freight cost split across Air, Ocean, Air Charter, Truck and Unknown |
| **Bar: Top 5 Manufacturing Sites by Shipment Value** | Highest-value manufacturing sites (e.g. Alere Medical, Aurobindo Unit III, Mylan Nashik) |
| **Slicer: Shipment Mode** | Filter the whole report by transport mode |
| **Slicer: Product Group** | Filter by product group (ACT, ANTM, ARV, HRDT, MRDT) |
| **Slicer: Vendor** | Drill down to any individual vendor |

All visuals are **cross-filtered**, so clicking any bar, slice or slicer value updates the entire dashboard.

---

## 🛠️ Tools & Skills Used

- **Microsoft Excel**: data cleaning and preparation
- **Power BI Desktop**: data modelling, visualisation, interactivity
- **DAX (Data Analysis Expressions)**: custom measures and KPIs
- **Data Visualisation & Dashboard Design**: layout, slicers, filter control

---

## 🔄 Project Workflow

### Step 1: Data Cleaning in Excel
Raw data is rarely analysis-ready, so I cleaned it thoroughly before touching Power BI:
- ✅ Removed **extra / unnecessary columns** to keep only analysis-relevant fields
- ✅ Removed **duplicate records** to avoid double counting
- ✅ Handled **null / missing values** so measures and charts stay accurate
- ✅ Standardised and validated the final dataset

### Step 2: Data Modelling & DAX in Power BI
- Imported the cleaned Excel data into Power BI
- Wrote **DAX measures** for the KPIs: total value, total freight cost, total quantity and OTD rate
- Built calculations that respond dynamically to filters and slicers

### Step 3: Dashboard Design
- Planned which filter should control which part of the report
- Placed **slicers** (Shipment Mode, Product Group, Vendor) so users can get the exact information they need
- Used a clear layout: KPI cards on top, charts in the middle, slicers on the side
- Made every visual interactive and cross-filtered

### Step 4: Final Output
A clean, professional, fully interactive dashboard ready for business users.

---

## 💡 Key Insights

*(Update these based on your final findings)*

- Overall OTD rate is **84.79%**, which leaves room to improve delivery performance.
- Freight cost is **concentrated in a few shipment modes**, which points to cost-optimisation opportunities.
- A **small group of manufacturing sites** accounts for a large share of total shipment value.
- Vendor and product-group slicers make it easy to isolate underperforming areas.

---

## 📁 Repository Structure

```
├── data/
│   ├── raw_data.xlsx          # Original dataset
│   └── cleaned_data.xlsx      # Cleaned dataset (after Excel processing)
├── dashboard/
│   └── Procurement_Delivery_Analysis.pbix
├── images/
│   └── dashboard.png          # Dashboard screenshot
└── README.md
```

---

## 🚀 How to Use

1. Clone this repository
2. Open `Procurement_Delivery_Analysis.pbix` in **Power BI Desktop**
3. Use the slicers (Shipment Mode, Product Group, Vendor) to explore the data
4. Click any chart element to cross-filter the full dashboard

---

## 🧠 What I Learned

- Clean data is the foundation of every reliable dashboard
- DAX makes KPIs dynamic and reusable
- Good slicer and filter planning makes a dashboard useful, not just pretty
- Excel and Power BI work best together: Excel to prepare, Power BI to present

---

## 👤 Author

**[VANSH RAJPUT]**
📧 [rajputvanshajay@gmail.com]
🔗 [LinkedIn Profile](https://www.linkedin.com/in/rajputvansh/)

---

⭐ *If you found this project useful, consider giving it a star!*
