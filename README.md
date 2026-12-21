# E-Commerce Agency KPI & Client Retention Command Center

An executive-ready, two-page Power BI dashboard designed for paid-media agencies and Shopify brands managing multi-channel acquisition across **Meta Ads** and **Google Ads**.

> **Live Demo:** [Watch the 75-Second Walkthrough](https://drive.google.com/file/d/1PGqsaFDPEsm9rWqXth7HZVf4-CmGzoHp/view?usp=drive_link)  
> *Note: Figures reflect a synthetic Q4 2026 portfolio dataset standardized in USD.*

---

## Business Problem
Agencies and e-commerce founders routinely lose hours reconciling Meta Ads Manager, Google Ads, and Shopify exports in spreadsheets—making it easy to miss two expensive problems:
1. **Silent client churn:** Accounts drifting below target ROAS or dropping sharply week-over-week before the next review call.
2. **Misleading attribution & hidden margins:** Platform-reported revenue failing to match actual net Shopify revenue or true gross profit after COGS and ad spend.

### Before: Disconnected Raw CSV Exports
![Before - Raw CSV Mess](05_screenshots/01_before_raw_csv_mess.png)

---

## Dashboard Overview

### Page 1 — Executive Health & Client Retention
![Page 1 Executive Health](05_screenshots/page1-executive-health.png)
* **Headline KPIs:** Total Ad Spend (**$802,246**), Net Shopify Revenue (**$3,743,104**), Blended ROAS (**3.83x**), MER (**4.67x**), and Gross Profit After Ad Spend (**$1,581,923**).
* **Weekly Performance & Spending Efficiency Trends:** Combo chart comparing weekly Meta Ads and Google Ads spend against Blended ROAS on an honest secondary axis (`2.0x` floor so small fluctuations aren't visually exaggerated; net revenue displayed in tooltips).
* **Client Retention Watchlist:** Sorted ascending by **Week-over-Week ROAS Change** so at-risk accounts surface immediately, paired with a dynamic DAX `Client Status` badge (`Critical Risk`, `Watchlist`, `Healthy`).

### Page 2 — Channel, Campaign & Profit Deep Dive
![Page 2 Channel and Profit Deep Dive](05_screenshots/page2-channel-profit.png)
* **Unit Economics KPIs:** Net Shopify Revenue (**$3,743,104**), Gross Profit After Ad Spend (**$1,581,923**), Gross Margin % (**42.3%**), and Cost Per Order (**$18.39**).
* **Platform Ad Spend vs. Attributed Revenue:** Compares **Meta Ads** (`$465,479` spend / `$1,713,769` attributed revenue) against **Google Ads** (`$336,767` spend / `$1,355,766` attributed revenue).
* **Profitability by Client Vertical:** Gross profit after ad spend vs. ad spend across 8 verticals (led by **Activewear** at `$290K` gross profit).
* **Campaign Efficiency Breakdown:** Granular view across all 8 Meta Ads and Google Ads campaigns showing spend, attributed revenue, ROAS, conversions, and clicks—without duplicating order-level grand totals across campaign rows.

---

## Key Insights (Sample Q4 2026 Portfolio)
* **Immediate Retention Risks:** **Kova Athletics** (`-35.2%` WoW) and **Northshore Grooming** (`-28.4%` WoW) triggered `Critical Risk` flags following a late-December dip in portfolio ROAS.
* **Efficiency Spread Across Campaigns:** `Brand_Search_Exact` led efficiency at **5.54x ROAS** (`$74,003` spend), while `Prospecting_Broad_ABO` absorbed the highest spend (**$163,067** at **3.44x ROAS**).
* **Cross-Page Reconciliation:** Meta (`$465,479`) + Google (`$336,767`) = **$802,246** total ad spend; Gross Profit / Net Revenue = **42.3%** margin; Net Revenue / Total Ad Spend = **4.67x** MER.

---

## Repository Structure
```text
ecommerce-agency-command-center/
├── 01_raw_data/        # Raw sample CSV exports (Meta, Google Ads, Shopify)
├── 02_power_bi/        # Power BI report file (.pbix) / project assets
├── 05_screenshots/     # Before/after and final dashboard page captures
└── README.md           # Project overview, metrics, and DAX highlights

```

## Data Model & Key Design Decisions
Built with a relational star-schema layout separating fact and dimension tables (`Fact_AdSpend`, `Fact_Orders`, `Dim_Clients`, `Dim_Date`, and a dedicated `_Measures` table):
* **No misleading grain mixing:** `Fact_Orders` measures (Net Shopify Revenue, Gross Profit, Margin %) are intentionally excluded from campaign-level tables where campaign IDs do not filter Shopify orders, preventing repeated grand totals.
* **Synced navigation:** Built-in Page Navigator pills paired with synced slicers (`Month`, `Client`, `Vertical`, `Account Manager`) allow seamless executive filtering across both pages.

---

## Featured DAX Measures

### True Week-over-Week ROAS Change (Handles Full-Quarter Filters)
Compares the latest 7-day window inside the active filter context against the immediately preceding 7 days—avoiding overlapping-window averaging toward `0%` when `Month = All`:

```dax
WoW ROAS Change % =
VAR MaxDate =
    CALCULATE(
        MAX( Fact_AdSpend[Date] ),
        ALLSELECTED( Dim_Date )
    )
VAR CurrentWeekROAS =
    CALCULATE(
        [Blended ROAS],
        DATESBETWEEN( Dim_Date[Date], MaxDate - 6, MaxDate )
    )
VAR PrevWeekROAS =
    CALCULATE(
        [Blended ROAS],
        DATESBETWEEN( Dim_Date[Date], MaxDate - 13, MaxDate - 7 )
    )
RETURN
    DIVIDE( CurrentWeekROAS - PrevWeekROAS, PrevWeekROAS, BLANK() )

    ### Dynamic Client Health Status Badge
Evaluates both target ROAS variance and WoW momentum row-by-row:

```dax
Client Status =
VAR ActualROAS = [Blended ROAS]
VAR TargetROAS = SELECTEDVALUE( Dim_Clients[target_roas] )
VAR WoWChange  = [WoW ROAS Change %]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK( ActualROAS ), BLANK(),
        NOT ISBLANK( TargetROAS ) && ActualROAS < TargetROAS * 0.90
            || WoWChange <= -0.05, "Critical Risk",
        NOT ISBLANK( TargetROAS ) && ActualROAS < TargetROAS
            || WoWChange < 0, "Watchlist",
        "Healthy"
    )
```

---

## Tools Used
* Power BI Desktop (Data Modeling, DAX, Conditional Formatting, Page Navigation)
* Relational Star-Schema Design & KPI Standardization

---

## Author

**Sheriff Balogun** — Data Analyst (ALX Data Science Fellow)  
[LinkedIn](https://www.linkedin.com/in/sheriff-o-balogun)
