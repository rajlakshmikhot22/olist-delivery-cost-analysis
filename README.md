# Olist Delivery Cost Analysis — Power BI Dashboard

![Olist Delivery Cost Analysis Dashboard](dashboard.png)

## Overview
An executive-level Power BI report built on the Brazilian Olist E-Commerce dataset to evaluate how shipping costs impact overall revenue across product categories and order statuses.

## Key Metrics & Insights
* **Total Revenue:** R$ 13.6M across **96.48K delivered orders**
* **Total Freight Cost:** R$ 2.25M (**16.57% average Freight Share %**)
* **Category Performance:** High-volume categories such as *Bed Bath Table* and *Health & Beauty* maintain lower freight-to-revenue ratios (~14–15%), whereas heavier/bulkier categories push freight share significantly higher—highlighting clear targets for carrier renegotiation or minimum-order thresholds.

## Dashboard Features
* **Executive KPI Cards:** Instant visibility into Total Revenue, Total Freight, Delivered Orders, and Average Freight Share %.
* **Interactive Filter Panel:** Dynamic dropdown slicers for **Order Status** and **Product Category** that cross-filter all visuals simultaneously.
* **Category Breakdown & Data Bars:** Horizontal bar chart and conditional data-bar table comparing Freight Share % and order volume side by side.
* **Order Fulfillment Distribution:** Donut chart tracking order status breakdown.

## Tools & Skills Used
* **Power BI Desktop:** Data modeling, custom layout design, and interactive filtering
* **DAX:** Custom measure creation (`Freight Share %`)
* **Data Modeling:** Multi-table relationships across Orders, Order Items, Products, and English Category Translations
