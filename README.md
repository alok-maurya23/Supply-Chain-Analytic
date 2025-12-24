## Amazon NOC–Aligned Supply Chain Analytics 

## Project Overview

This project is an **end-to-end supply chain analytics case study** that I independently completed to simulate a **real-world Network Operations Center (NOC)** environment similar to large-scale e-commerce logistics operations.

The objective of this project is to **analyze shipment delays, inventory inefficiencies, and fulfillment challenges**, identify root causes using data, and propose **actionable, operations-focused improvements** that directly impact customer delivery promises and business performance.

The project closely mirrors responsibilities handled by a **Transportation Specialist / NOC Analyst**, including shipment monitoring, SLA breach analysis, exception trend identification, and process improvement recommendations.

---

## Business Context

The company follows a **Just-In-Time (JIT)** operating model, where inventory availability, supplier reliability, and transportation performance are critical to maintaining revenue and customer trust.

As the data analyst responsible for supply chain operations, my role was to:

* Monitor **on-time vs delayed shipments**
* Identify **structural issues** in inventory and fulfillment
* Analyze **customer demand and product performance**
* Support **decision-making with dashboards and insights**
* Recommend **operational improvements** to reduce late deliveries


## Tools & Technologies Used

* **Python**: Data cleaning, preprocessing, feature engineering, exploratory analysis
* **Excel**: KPI calculation, SLA tracking, shipment performance analysis
* **Power BI**: Interactive dashboards for business stakeholders
* **SQL-style logic**: Aggregations and operational metrics


## Methodology

### Type of Analysis

* Descriptive analysis
* Exploratory data analysis (EDA)
* Diagnostic analysis
* Operations-focused root cause analysis

### Stakeholder-Oriented Dashboards

To simulate real operational roles, the analysis was structured around three key functions:

#### 1. Sales / Demand Monitoring

* Revenue, profit, orders, customers
* Product-level and category-level performance
* Sales and demand trends over time

#### 2. Inventory Management

* Warehouse inventory levels
* Storage costs and inventory distribution
* Order fulfillment efficiency
* Overstocking and understocking risks

#### 3. Transportation & Shipping Operations (Core NOC Focus)

* Shipment modes and delivery timelines
* Late shipment rates (LSR)
* Shipping delays by region, product, and market
* SLA breach identification and trends


## Data Description

The analysis is based on **three operational datasets**:

1. **Orders & Shipments**

   * Order dates, shipment dates, delivery modes
   * Shipping delays and late deliveries

2. **Fulfillment Data**

   * Warehouse operations
   * Order fulfillment volumes and performance

3. **Inventory Data**

   * Monthly inventory levels
   * Storage costs
   * Product availability

Together, these datasets allow a **full end-to-end view** of the supply chain from supplier → warehouse → customer.


## Data Preparation & Feature Engineering

### Key Cleaning Steps

* Removed unnecessary identifiers and timestamp noise
* Standardized data types and date formats
* Handled missing and duplicate records
* Resolved inconsistencies across tables
* Filtered unrealistic shipping time values based on industry benchmarks

### Derived Operational Features

* **Shipping Time** = Shipment Date − Order Date
* **Late Shipment Flag** (On-Time / Late)
* **Late Shipment Rate (LSR)**
* **Net Sales, Unit Price, Profit Margin**
* **Inventory Storage Cost**

These features are directly aligned with **NOC operational metrics**.


## Exploratory Data Analysis (Key Questions)

### Business Performance

* Revenue and profit trends over time
* Order volume fluctuations
* Product contribution to sales decline

### Inventory & Fulfillment

* Overstocking vs actual demand
* Storage cost concentration
* Fulfillment order variability

### Transportation & Shipping (Critical Insight Area)

* Shipment modes vs actual delivery time
* Late shipment rate by product and geography
* Persistent SLA breaches across markets
* Delay patterns unrelated to fulfillment time


## Key Findings (Operations & NOC Perspective)

1. The company showed **strong historical performance**, followed by a sharp decline starting Q4 2017.
2. Revenue decline was driven primarily by **supply-side disruptions**, not customer demand.
3. Best-selling products disappeared abruptly, indicating **supplier or logistics failure**.
4. Inventory remained high despite falling demand, causing **inefficient storage costs**.
5. Late shipment rate remained **consistently high (~40%)**, regardless of geography.
6. Fast shipping modes frequently failed to meet promised delivery timelines.
7. Shipping delays were more strongly linked to **transportation execution** than order fulfillment speed.


## Root Cause Analysis (Hypothesis Framework)

The supply chain was analyzed across three components:

### Suppliers

* Inconsistent delivery and potential supplier disruptions

### Internal Operations

* Inventory planning inefficiencies
* Transportation execution gaps

### Customers

* Demand patterns remained relatively stable

**Conclusion:**
The primary root cause was identified as **supply chain disruption combined with transportation inefficiencies**, rather than customer behavior.


## Inventory Segmentation (ABC–XYZ Analysis)

To prioritize operational focus, inventory was segmented using **ABC–XYZ methodology**:

* **ABC**: Based on revenue contribution
* **XYZ**: Based on demand volatility

This segmentation enabled:

* Focus on high-value, stable-demand products
* Reduction of low-impact, high-cost inventory
* More informed replenishment and storage decisions


## Recommendations (Action-Oriented)

### Restore Core Revenue

* Rebuild supplier network for high-value products
* Diversify sourcing to reduce single-point failures

### Improve Inventory Planning

* Introduce demand forecasting
* Define reorder points and safety stock levels
* Reduce excess inventory in low-performing segments

### Reduce Late Shipment Rate (NOC Focus)

* Redesign transportation routes
* Collaborate with regional logistics partners
* Consider strategic warehouse placement for global markets
* Implement SLA-based shipment monitoring


## Why This Project Matters for Transportation / NOC Roles

This project demonstrates my ability to:

* Monitor **shipment SLAs and delivery performance**
* Analyze **transportation exceptions**
* Identify **systemic logistics issues**
* Translate data into **operational decisions**
* Propose **scalable, process-level improvements**

It closely simulates the analytical and problem-solving responsibilities of a **Transportation Specialist – Network Operations Center (NOC)** role.

