# PhonePe Pulse – Data Visualization and Exploration

An animated, interactive **Power BI geo dashboard** and **Python EDA** of India's digital payments, built on PhonePe Pulse data from 2018 Q1 to 2022 Q4. The data covers **36 states/UTs** and **700+ districts**.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-EDA-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Fintech-5F259F)

---

## Dashboard Preview

<img width="926" height="507" alt="image" src="https://github.com/user-attachments/assets/8943ae46-d4a2-4ce0-a3b4-f6dda773d3d1" />


---

## Problem Statement
India's digital payments have grown at record speed, but the growth is uneven across states, districts, payment types and user groups. PhonePe Pulse publishes this data as raw quarterly files. This project cleans and merges those files, explores them, and turns them into an interactive dashboard that shows where, how and why digital payments are growing.

---

## Dashboard Pages

| Page | What it shows |
|---|---|
| **India Overview** | Animated India bubble map (press Play to watch 2018 to 2022), KPIs, quarterly trend, region and payment-type split |
| **Transaction Analysis** | Top N states, amount by year and payment type, average ticket size trend, state summary |
| **User Analysis** | Animated user map, mobile brand share, user growth, top districts by users |
| **District Insights** | Rank districts by amount, transactions or users, with a district drill-down |
| **Growth and KPIs** | Animated Growth Race bubble chart, YoY / QoQ / CAGR for any metric |
| **Key Insights** | 10 data-backed insights and business recommendations |

**Highlights**
- **Animated visuals:** Play-axis map and growth race, plus a moving header, pulse logo and shimmer accents
- **12 dropdown filters:** Year, Quarter, Region, State/UT, State, District, Transaction Type, Mobile Brand, Show Metric, Top N, Growth Type, Rank Districts By
- **48 DAX measures:** YoY, QoQ, CAGR, dynamic metric switching and Top N ranking
- **Custom dark theme:** designed backgrounds and page navigation buttons

---

## Key Insights
- Transaction value grew about **40x**, from ₹1.62 to ₹64.27 lakh crore (CAGR ~151%).
- Registered users grew from **10.2 Cr to 43.4 Cr**. Transactions per user rose from about 11 to about 91 a year.
- **Merchant payments** rose from 10% to **53%** of all transactions, so average ticket size fell to ₹1,635.
- **Telangana, Maharashtra and Karnataka** produce 38% of value. The top 10 states produce 80%.
- **Telangana** is the fastest-growing state (amount CAGR ~198%).
- Uttar Pradesh is **#2 by users but #6 by value**, a large engagement gap.
- The **North-East** produces only 1.3% of value, the biggest untapped market.
- About 75% of users are on budget Android phones (Xiaomi, Vivo, Samsung, Oppo). Apple has under 3%.

---

## Tech Stack
- **Python:** pandas, numpy, matplotlib, seaborn (cleaning, merging, EDA with 23 charts)
- **Power BI:** star-schema data model, DAX, Play-axis animations, custom theme
- **Data:** PhonePe Pulse (6 files: aggregated, map and top, for transactions and users)

---

## Repository Structure
```
├── Data/
│   ├── Raw/                         # 6 original PhonePe Pulse files
│   └── Cleaned/                     # cleaned tables + PhonePe Merged Data.csv
├── PhonePe Pulse Dashboard Final.pbix
├── PhonePe Pulse EDA.ipynb
├── PhonePe Pulse Insights Report.pdf
├── PhonePe Pulse Insights Report.docx
└── README.md
```

---

## How to Run
1. **Dashboard:** download `PhonePe Pulse Dashboard Final.pbix` and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. **Notebook:** keep it next to the `Data` folder, then run:
```bash
   pip install pandas numpy matplotlib seaborn jupyter
```
   Open `PhonePe Pulse EDA.ipynb` and click **Run All**.

---

## Business Recommendations
1. Scale merchant QR acceptance in the East and North-East.
2. Activate high-user, low-value states (UP, West Bengal) with targeted offers.
3. Cross-sell insurance, mutual funds and credit to the 43 Cr user base.
4. Run the biggest campaigns in the festive Q3/Q4 season, and focus on retention in Q1.

---

Data source: [PhonePe Pulse](https://www.phonepe.com/pulse/)
