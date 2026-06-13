# Superstore Discount & Profitability Analysis (2014–2017)

## Overview

This project analyzes four years of retail order data (2014–2017) to answer one core question: **is the company's discounting strategy helping or hurting overall profitability?**

The business generated **$2.3M in total sales** but only **$286K in profit** — a **12.47% margin**. On the surface, sales look healthy. But a deeper look at discounting, regional performance, and product-category profitability reveals that aggressive discounting is quietly turning several high-selling product lines into loss-makers, and is dragging down one region's performance well below the others.

This repo contains a custom-built Excel dashboard, a documented pivot-table analysis layer, and a written executive summary — structured the way a real analyst would deliver findings to a manager or leadership team.

---

## Business Problem

A manager hands you four years of order-level sales data with no further instructions. Sales totals look fine at a glance. The real question is: **where is the business losing money, why, and what should change?**

Specifically:
- Are discounts driving sales volume, or are they eroding margin to the point of actual losses?
- Which regions and product categories are converting revenue into profit efficiently — and which aren't?
- What three concrete actions would recover the most profit with the least disruption?

---

## Approach

1. **Data preparation** — Raw order-level data (~10,000 rows) converted into a structured Excel Table for consistent referencing.
2. **Pivot analysis** — Four pivot tables built to break down performance by Sub-Category, Region, Delivery/Shipping type, and Units Sold, each extended with calculated fields (Profit Margin %, Profit per Unit) beyond the default Sum/Average aggregations.
3. **Anomaly flagging** — Conditional formatting applied to flag (a) sub-categories operating at an actual loss, and (b) regions that are comparatively weak (high discount, low relative margin) — with both rules explicitly documented so the two types of "red flag" aren't confused.
4. **Dashboard design** — A custom dark-theme dashboard with KPI cards (using defensible, threshold-based conditional formatting — not arbitrary colors), a color-coded discount-vs-profitability chart, and a region-level sales-vs-profit comparison, each paired with a one-line "so what" takeaway.
5. **Executive summary** — A five-section written summary (Overall Performance, What's Working, What's At Risk, Opportunities, Recommendations) translating the analysis into manager-facing language and concrete next steps.

---

## Key Findings

**1. Discounting above ~20% consistently correlates with losses.**
Three sub-categories — Tables (26% avg. discount), Bookcases (21%), and Supplies (7.7%, but still loss-making) — are the only product lines operating at a net loss, together eroding roughly $22.4K from total profit. Tables alone loses $17,725 despite generating $207K in sales.

**2. Central region converts sales to profit far less efficiently than its peers.**
Central has the **highest average discount rate of any region (24%)** and generates solid sales ($501K) — but produces only $39.7K in profit, the lowest of all four regions. By contrast, West runs an 11% average discount and converts $725K in sales into $108K profit — nearly triple Central's profit on similar sales volume.

**3. Profit per unit reveals a hidden split between "premium" and "volume" product lines.**
Copiers generate ~$238 profit per unit on just 234 units sold — a high-margin, low-volume product. Binders and Furnishings sell in much higher volume (5,974 and 3,563 units) but earn only $5.06 and $3.67 per unit respectively — these are volume-driven, not margin-driven, and far more sensitive to discount creep.

**4. Delivery speed has minimal impact on profitability.**
Profit margins across Standard, Second, First Class, and Same Day shipping are all within a narrow 12–14% band. This means faster shipping options can be offered/promoted without a meaningful profitability tradeoff.

---

## Dashboard

![Dashboard](screenshots/dashboard.png)

The dashboard is organized around four KPI cards (Total Sales, Total Profit, Overall Profit Margin, Highest Discount Region — each using threshold-based conditional coloring), a profit-by-sub-category breakdown with loss-making categories flagged in red, a discount-vs-profitability ranking chart, and a sales-vs-profit comparison by region.

---

## Executive Summary

![Executive Summary](screenshots/executive-summary.png)

A five-section narrative summary — overall performance, what's working, what's at risk, opportunities, and recommendations — written for a non-technical management audience.

---

## Supporting Pivot Analysis

![Pivot Analysis](screenshots/pivot-analysis.png)

Four documented pivot tables (Category/Sub-Category, Region, Delivery Type, Units Sold), each with calculated margin/per-unit fields, conditional flagging, and a written insight note — serving as the audit trail behind the dashboard's headline numbers.

---

## Recommendations

1. **Reduce Central region's discount rate from 24% toward West's benchmark of ~11%.** Central's discount is more than double the next-highest region, with no corresponding sales advantage to justify it.
2. **Re-price or restructure discounting on Tables and Bookcases.** Both are currently sold at a net loss; even a modest reduction in discount rate (toward the 10–15% range seen in profitable categories) would likely restore positive margins without significantly impacting sales volume.
3. **Protect and expand Copiers, Paper, and Accessories.** These deliver the strongest per-unit and overall margins at relatively low discount rates — they represent the company's most efficient profit drivers and warrant continued or increased investment.

---

## Tools & Techniques Used

- **Excel** — PivotTables, Calculated Fields (Profit Margin %, Profit per Unit), conditional formatting (threshold-based KPI logic, loss/anomaly flagging), custom dashboard design (dark theme, KPI cards, narrative annotations)
- **Analytical framework** — Business-thinking checklist (best/worst, anomalies, risk, opportunity, recommendation) applied across category, region, and delivery dimensions
- **Communication** — Manager-facing executive summary; chart-level "so what" annotations connecting data points to decisions

---

## Files

- `DONE.xlsx` — full workbook (Dashboard, Executive Summary, Pivot Analysis, raw data)
- `/screenshots` — exported views of each major sheet
