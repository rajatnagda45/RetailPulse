# RetailPulse — Supply Chain Analytics Dashboard

**End-to-End BI Case Study: Turning Retail Inventory Data into Executive Action**

RetailPulse is a full-stack business intelligence project built for a mid-size omnichannel retailer. It transforms raw sales, inventory, and movement data into a Power BI executive dashboard, a Kimball-style analytical model, and a leadership-ready findings deck — all from scratch.

The key finding: the business did **not** have a stockout problem. It had an **overstock problem**.

- **24 of 40 SKUs** were overstocked above 90 days of cover
- **~$95K** of working capital was trapped in slow-moving inventory
- Only **1 SKU** was at genuine stockout risk
- Recommended action: pause excess replenishment, mark down slow movers, protect fast movers, and audit adjustment events

---

## Executive Snapshot

| Area | Result |
|---|---|
| Business Problem | Operations suspected stockouts; Finance suspected overbuying |
| Main Finding | Overstock was the dominant risk, not stockout |
| Inventory Exposure | ~$95K working capital trapped in slow-moving SKUs |
| Stock Risk | 24 of 40 SKUs over 90 days cover; only 1 SKU at genuine stockout risk |
| Recommended Plan | 90-day inventory rebalancing program |
| Estimated Recovery | $50K–$70K directional recovery opportunity |
| Tools Used | Python, DuckDB, Parquet, SQL, Power BI, DAX, PowerPoint |

---

## Dashboard Preview

| Executive Overview | Sales Analysis |
|---|---|
| ![](screenshots/01-executive-overview.png) | ![](screenshots/02-sales-overview.png) |

| Inventory Analysis | Movements Analysis |
|---|---|
| ![](screenshots/03-inventory-overview.png) | ![](screenshots/04-movements-overview.png) |

---

## Business Problem

A mid-size omnichannel retailer had a cross-functional disagreement:

- **Operations** saw occasional empty shelves and believed stockouts were costing sales.
- **Finance** saw inventory value rising faster than revenue and suspected overbuying.
- **Merchandising** wanted broader SKU coverage, while **Logistics** wanted fewer slow-moving items.
- **Leadership** needed a single analytical baseline to settle the debate.

RetailPulse was built to answer four questions:

1. Where is demand actually concentrated?
2. Where is inventory under-positioned or over-positioned?
3. Are replenishment flows aligned with sell-through?
4. Where is working capital trapped, and what action should be taken?

Full business context: [`docs/01-business-context.md`](docs/01-business-context.md)

---

## Key Findings

### 1. Demand is concentrated, not collapsing

Total sales reached **$715K**, down **-11.3% YoY**. Electronics generated **42% of total revenue** (~$304K), creating single-category dependency risk. The concern was not a demand collapse — it was that revenue leaned heavily on one category while secondary categories lacked the depth to absorb a slowdown.

---

### 2. Inventory is over-positioned across the network

RetailPulse surfaced an average of **161 days of supply** — well above a healthy operating range. The original logic flagged many SKUs as low-stock, but cross-checking inventory levels against sales velocity revealed the opposite: **24 of 40 SKUs were overstocked above 90 days of cover**.

This shifted the business conversation from:

> "What should we reorder?"

to:

> "Where is cash trapped, and what should we stop buying?"

---

### 3. Movement flows are functional, but data quality needs monitoring

The network processed approximately **64K inventory movement events** across replenishments, sales, and adjustments.

- Replenished units: approximately **112K**
- Sold units: approximately **111K**
- Net inventory change: **+826 units**

However, **145 adjustment events** were flagged for audit — an early data quality signal worth monitoring before it compounds into a larger inventory accuracy problem.

---

### 4. The business reframe: overstock, not stockout

The original dashboard direction focused on **reorder priorities**, implying the business needed to buy more inventory. After comparing stock levels against sales velocity, the analysis reversed that conclusion:

- Only **1 SKU** was at genuine stockout risk
- **24 SKUs** were overstocked
- The stronger action was to recover trapped capital, not increase replenishment

The dashboard was reframed from **Top 10 Reorder Priorities** to **Top 10 Overstock Risks** — the defining decision-support insight of the project.

---

## Recommended Actions

| Condition | Recommended Action | Business Purpose |
|---|---|---|
| DoS > 180 days | Liquidate / Discontinue | Remove deeply overstocked SKUs |
| DoS 90–180 days with low velocity | Markdown / Promo Clearance | Convert slow-moving stock into cash |
| DoS 60–90 days | Pause Replenishment | Prevent additional overbuying |
| DoS < 14 days | Expedite Replenishment | Protect service levels on fast movers |
| Repeat manual adjustments | Cycle Count Audit | Improve inventory accuracy |

The dashboard redirects the conversation from **ordering more inventory** to **recovering trapped capital while protecting high-velocity SKUs**.

---

## Solution Architecture

RetailPulse follows a four-layer medallion BI architecture:

```text
Raw Sources
→ Bronze : raw ingest, minimal transformation
→ Silver : cleaned and validated data
→ Gold   : Kimball-style dimensional model, exported as Parquet
→ Power BI: semantic layer, DAX measures, dashboard, executive briefing
```

### Pipeline Overview

| Layer | Purpose |
|---|---|
| Raw Sources | Sales transactions, inventory snapshots, movement events, product master, location master |
| Bronze | Raw landing zone with schema enforcement and minimal transformation |
| Silver | Date parsing, referential integrity checks, and movement-type normalization |
| Gold | Business-ready star schema exported as Parquet for Power BI |
| Power BI | Semantic layer, 101 DAX measures, 4 dashboard pages, executive storytelling |

Full architecture documentation: [`docs/02-architecture.md`](docs/02-architecture.md)

---

## Data Model

The RetailPulse Power BI model uses shared `dim_product`, `dim_date`, and `dim_location` dimensions across four fact tables covering sales, inventory snapshots, movement events, and inventory exposure.

![Power BI Data Model](screenshots/05-data-model.png)

| Table Type | Tables |
|---|---|
| Dimensions | `dim_product`, `dim_date`, `dim_location` |
| Facts | `fact_sales`, `fact_inventory_snapshots`, `fact_inventory_movements`, `fact_inventory_exposure` |
| Helper / Semantic | `_Measures`, `Risk Summary`, `Stock Tier Categories` |

The model supports sales analysis, inventory health monitoring, movement flow analysis, Days of Supply calculations, and SKU-level action recommendations.

Full data model documentation: [`docs/03-data-model.md`](docs/03-data-model.md)

---

## Power BI Dashboard Pages

| Page | Audience | Primary Question |
|---|---|---|
| Executive Overview | Leadership / Weekly Review | What is the overall business risk? |
| Sales Analysis | Commercial / Merchandising | Which products and categories drive revenue? |
| Inventory Analysis | Inventory Planning / Finance | Where is working capital trapped? |
| Movements Analysis | Operations / Logistics | Is replenishment aligned with demand? |

Each page follows a consistent layout:

```text
Filters
→ Narrative band   (filter-aware executive summary)
→ KPI strip
→ Primary analysis visuals
→ SKU-level or action-level detail table
```

The narrative and action bands update dynamically based on the selected year, month, category, or region.

---

## Technical Highlights

- Medallion pipeline (Bronze → Silver → Gold) built entirely in Python and DuckDB
- Kimball-style star schema with shared conformed dimensions
- Power BI semantic layer: **14 tables**, **109 columns**, **101 DAX measures**
- Measures organized into business-friendly display folders
- Filter-aware narrative measures for executive summaries and action prompts
- Days of Supply logic driven by trailing sales velocity
- SKU-level action rules for markdown, liquidation, replenishment pause, and cycle count audit
- Packaged into both a technical case study deck and an executive briefing deck

DAX examples: [`docs/04-dax-highlights.md`](docs/04-dax-highlights.md)

---

## Repository Structure

```text
RetailPulse/
│
├── README.md
├── LICENSE
├── requirements.txt
│
├── docs/
│   ├── 01-business-context.md
│   ├── 02-architecture.md
│   ├── 03-data-model.md
│   └── 04-dax-highlights.md
│
├── pipeline/
│   ├── README.md
│   ├── bronze/          ← raw ingestion scripts (5 sources)
│   ├── silver/          ← cleaning & validation scripts (5 sources)
│   └── gold/            ← dimensional model + Parquet export
│
├── data/
│   └── README.md        ← data dictionary & schema reference
│
├── pbix/
│   └── supply_chain_analytics.pbix
│
├── screenshots/
│   ├── 01-executive-overview.png
│   ├── 02-sales-overview.png
│   ├── 03-inventory-overview.png
│   ├── 04-movements-overview.png
│   └── 05-data-model.png
│
└── reports/
    ├── case-study-deck.pptx
    └── executive-briefing.pptx
```

---

## How to Review This Project

1. Read the executive snapshot at the top of this README.
2. View the dashboard screenshots in [`screenshots/`](screenshots/).
3. Open the Power BI file in [`pbix/`](pbix/).
4. Review the case study deck in [`reports/case-study-deck.pptx`](reports/case-study-deck.pptx).
5. Review the executive briefing in [`reports/executive-briefing.pptx`](reports/executive-briefing.pptx).
6. Read the architecture and data model docs in [`docs/`](docs/).
7. Inspect the pipeline scripts in [`pipeline/`](pipeline/).

---

## Project Outputs

| Output | Location | Audience |
|---|---|---|
| Power BI dashboard | `pbix/` and `screenshots/` | Operations, Inventory Planning, Finance |
| Case study deck | `reports/case-study-deck.pptx` | Technical reviewers |
| Executive briefing deck | `reports/executive-briefing.pptx` | Leadership and business stakeholders |
| Data model documentation | `docs/03-data-model.md` | Senior analysts and BI developers |
| DAX highlights | `docs/04-dax-highlights.md` | Power BI reviewers |
| Pipeline scripts | `pipeline/` | Technical reviewers |

---

## Tech Stack

| Layer | Tools |
|---|---|
| Storage | DuckDB, Parquet |
| Pipeline | Python, pandas, pyarrow, SQL |
| Data Modeling | Kimball star schema |
| Semantic Layer | Power BI Desktop, DAX |
| Visualization | Power BI |
| Reporting | PowerPoint |
| Version Control | Git, GitHub |

---

## About the Dataset

RetailPulse uses a synthetic but representative retail supply chain dataset — built to mirror the structure, scale, and messiness of real omnichannel operations, including demand seasonality, adjustment events, and category-level performance variation.

**Coverage: December 2025 – May 2027 (~18 months)**

| Element | Volume |
|---|---|
| Sales transactions | ~57,000 |
| Inventory snapshots | ~17,000 |
| Inventory movement events | ~64,000 |
| SKUs | 40 |
| Categories | Electronics, Grocery, Household, Personal Care |
| Locations | 5 (stores, distribution centres, web channel) |

---

## Assumptions & Limitations

- Financial impact values are directional estimates, not audited financial results.
- The 60-day coverage benchmark is used as the default planning assumption.
- The $50K–$70K recovery estimate assumes 50–70% monetization of excess inventory through markdowns and replenishment avoidance.
- A production deployment would add live warehouse refresh, row-level security, automated alerts, and category-specific inventory targets.
- Holding costs, recovery rates, and replenishment targets should be validated with Finance, Merchandising, and Inventory Planning before production use.

---

## What RetailPulse Demonstrates

- Translating a cross-functional business disagreement into measurable analytical questions
- Building a structured medallion BI pipeline from raw files to reporting-ready outputs
- Designing a dimensional model for sales, inventory, and movement analysis
- Creating Power BI dashboards that drive operational decisions, not just reporting
- Writing DAX measures for KPIs, narratives, Days of Supply, and action logic
- Communicating findings through both technical documentation and executive storytelling

---

*RetailPulse was built as a standalone portfolio case demonstrating end-to-end supply chain analytics capability — from business framing and data engineering to Power BI dashboarding, DAX, executive storytelling, and inventory action planning.*
