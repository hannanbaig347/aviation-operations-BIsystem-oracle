![Strategic Readiness Overview](Images/StrategicReadinessOverview.png)

<br><br>

# Aviation Operations BI System
### Oracle Analytics Desktop | Machine Learning | Excel | 3 Million Records

---

## Overview

This project is built on Oracle Analytics Desktop (OAD) using a real-world aviation dataset from the U.S. Department of Transportation (2019–2023) containing 3 million flight records.

The framework delivers three dedicated, reporting interfaces:

**Strategic Readiness Overview**: High-level executive KPI scorecard layout and geospatial mapping that tracks system health across 380 unique airports.

**Operational Clustering**: An unsupervised machine learning pipeline executing K-Means++ Clustering to find where the system is breaking down  .

**Trend Monitoring**: A polynomial trend fit was used for visual trend approximation rather than predictive forecasting.

### Key Insight:
#### Over 74% of all delay minutes originate from internal airline operations rather than external factors like weather or security.
---

## The Business Problem

Airlines generate a lot of operational friction. Across 3 million flights:


- **29.58 million minutes** of departure delay accumulated
- **74.39% of all flight delays** trace back to two controllable causes: late aircraft and carrier-side failures — not weather, not government systems
- **79,140 flights** were cancelled (2.64%)
- Late aircraft **(37.7%)** and internal carrier delays **(36.6%)** heavily outweighed weather-related friction **(5.9%)**
- Ground operations (taxi-in and taxi-out), consumed a combined **71 million minutes** of time across the network

The question this system answers: *Where exactly is the network breaking down, who is responsible, and where is it heading?*

---

## Table of Contents


- [Aviation Operations BI System](#aviation-operations-bi-system)
    - [Oracle Analytics Desktop | Machine Learning | Excel | 3 Million Records](#oracle-analytics-desktop--machine-learning--excel--3-million-records)
  - [Overview](#overview)
    - [Key Insight:](#key-insight)
      - [Over 74% of all delay minutes originate from internal airline operations rather than external factors like weather or security.](#over-74-of-all-delay-minutes-originate-from-internal-airline-operations-rather-than-external-factors-like-weather-or-security)
  - [The Business Problem](#the-business-problem)
  - [Table of Contents](#table-of-contents)
  - [Dataset Overview](#dataset-overview)
  - [Operational Highlights](#operational-highlights)
  - [Exploratory Data Analysis](#exploratory-data-analysis)
    - [Excel](#excel)
    - [Python](#python)
  - [Data Engineering \& Preparation (OAD Workflow)](#data-engineering--preparation-oad-workflow)
    - [1. Handling Missing Operational Logic](#1-handling-missing-operational-logic)
    - [2. Feature Selection for ML Layer](#2-feature-selection-for-ml-layer)
  - [Machine Learning Pipeline (Oracle Analytics Desktop)](#machine-learning-pipeline-oracle-analytics-desktop)
    - [1. Overcoming Data Flow Memory Constraints](#1-overcoming-data-flow-memory-constraints)
    - [2. Training (K-Means++ Model)](#2-training-k-means-model)
    - [3. Model Interpretability](#3-model-interpretability)
  - [Technical Architecture](#technical-architecture)
  - [The Three-Tab Dashboard](#the-three-tab-dashboard)
    - [Tab 1: Strategic Readiness Overview](#tab-1-strategic-readiness-overview)
    - [Tab 2: Operational Clustering](#tab-2-operational-clustering)
    - [Tab 3: Trend Monitoring](#tab-3-trend-monitoring)
  - [Key Analytical Findings](#key-analytical-findings)
  - [Business Outcomes](#business-outcomes)
  - [Operational Recommendations](#operational-recommendations)
  - [Tools \& Stack](#tools--stack)
  - [Limitations](#limitations)
  - [How to Run This Project](#how-to-run-this-project)
  - [Future Enhancements](#future-enhancements)
  - [Author](#author)

---

## Dataset Overview

| Attribute | Value |
|---|---|
| Source | U.S. Department of Transportation, Bureau of Transportation Statistics |
| Time Range | January 1, 2019 to August 31, 2023 |
| Total Records | 3,000,000 rows |
| Unique Dates | 1,704 |
| Airlines | 18 |
| Origin Airports | 380 |
| Destination Airports | 380 |
| Unique Flight Numbers | 7,111 |
| Total Columns | 32 |

**Largest carriers by volume:**

Southwest Airlines (576,470 flights), Delta Air Lines (395,239 flights), American Airlines (383,106 flights)

**Busiest hubs:**

Hartsfield-Jackson Atlanta International Airport (ATL): 153,556 origin departures, Dallas Fort Worth International Airport (DFW): 130,334, Chicago O'Hare International Airport (ORD): 122,296

---

## Operational Highlights

- Average flight distance: **809.36 miles**
- Total distance flown: **~2.43 billion miles**
- Average departure delay: **10.12 minutes**
- Average arrival delay: **4.26 minutes**
- Total arrival delay minutes: **12.42 million**
- Cancellation rate: **2.64% (79,140 flights)**

---

## Exploratory Data Analysis

### Excel
1. **Pareto Chart:** Reveals which 20% of airports are handling 80% of flights. Confirmed that ATL, DFW, ORD, DEN, and CLT dominate national volume

![ParetoChart](Images/ParetoChart.png)
<br><br>
2. **Waterfall Chart:** Breakdown of delay friction by cause, showing late aircraft and carrier failures as the dominant contributors at 74.39% combined

![WaterfallChart](Images/WaterfallChart.png)
<br><br>
3. **Stacked Bar Chart:** Count of cancelled flights broken down by cancellation code for the top 5 airlines, exposing which carriers have the worst abort profiles

![StackedBarChart](Images/StackedBarChart.png)
<br><br>

### Python
I used python just for exploratory data analysis before the OAD pipeline was built:
- Distribution checks on nulls, zeros, negatives, and positives across all 32 columns
- Unique value counts for categorical fields (airlines, airports, flight numbers, dates)
- Identification of high-volume origin and destination airports
- Outlier detection on delay and distance fields (e.g., max arrival delay of 2,934 minutes; max departure delay of 2,966 minutes)

---

## Data Engineering & Preparation (OAD Workflow)

This project was built primarily inside **Oracle Analytics Desktop**.

### 1. Handling Missing Operational Logic

A key feature of aviation data:

- Delay reason fields are **only populated when delays exist**
- This creates ~2.4M nulls across the five delay-cause columns

Instead of removing them, I:
- Converted missing delay reasons to **0 during Power Query transformation**
- Preserved business meaning because an on-time flight contributing zero minutes of delay is not missing data, it is accurate data

### 2. Feature Selection for ML Layer

Before clustering, I explicitly controlled feature injection into the model via a Select Columns node placed between the data source and the training node.

Selected numeric operational variables:
- ARR_DELAY
- DEP_DELAY
- DISTANCE
- TAXI_OUT
- TAXI_IN

Removed:
- Identifiers (flight number, airline, date) because text fields break K-Means distance calculations

---

## Machine Learning Pipeline (Oracle Analytics Desktop)

### 1. Overcoming Data Flow Memory Constraints

**The High-Cardinality Trap:**

OAD incorrectly injected categorical identifiers (`Invalid categorical impute method` error) into the clustering pipeline, causing training failures. 

A Select Columns node restricted the model to five standardized numeric operational variables.

### 2. Training (K-Means++ Model)

| Parameter | Configuration / Setting | Rationale |
|---|---|---|
| **Target Clusters** | 4 | Designed to segment flights  |
| **Iterations** | 30 iterations over 10 independent execution runs | Improves clustering stability and convergence consistency across runs |
| **Initialization Method** | K-Means++ | Forces smarter center-point seed selection versus random initialization, accelerating mathematical convergence |
| **Numerical Imputation** | Median | Protects cluster generation from distortion caused by extreme outliers (e.g., 50-hour delay anomalies) |
| 
| **Null Tolerance Threshold** | 99% | Necessary because 82% of rows contain zero delay minutes (on-time flights); a lower threshold would incorrectly drop critical columns |
| **Standardization** | True | Prevents distance-related variables (thousands of miles) from mathematically overpowering delay variables (minutes) in Euclidean distance calculations |

![Kmeans](Images/Kmeans.png)
<br><br>

### 3. Model Interpretability

The K-Means++ clustering model segmented 395,239 Delta Air Lines flights into four operational states using five standardized numerical variables:

- ARR_DELAY  
- DEP_DELAY  
- DISTANCE  
- TAXI_IN  
- TAXI_OUT  

The objective was not predictive classification, but operational segmentation, grouping flights with similar logistical behavior into interpretable operational patterns.

| Cluster | Flights (% Share) | Operational Archetype | Core Operational Signature | DistanceFromCenter<br>(Stability Index) | Centroid Profile<br>(Distance · ArrDelay · DepDelay · TaxiIn · TaxiOut) | Strategic Operational Meaning |
|:--:|:--:|---|---|:--:|---|---|
| 🟢 **C1** | **119,327 (30.2%)** | **Efficient Short-Haul Operations** | Short-distance flights with early arrivals, minimal taxi friction, and low delay propagation | **3.54**<br>Highly Stable | **234.7 · -7.1 · -1.0 · 6.9 · 16.6** | Represents air traffic with predictable execution, rapid turnaround cycles, and strong schedule discipline |
| 🔴 **C2** | **10,105 (2.6%)** | **Severe Disruption / Crisis Operations** | Extreme departure and arrival delays combined with massive taxi congestion  | **16.19**<br>Highly Unstable | **471.5 · 93.6 · 210.3 · 135.4 · 292.3** | Represents operational collapse driven by delays, weather disruption, airport congestion, aircraft rotation failures, and network instability. Although only 2.6% of flights belong here, this cluster likely generates much higher operational and financial disruption costs |
| 🔵 **C3** | **173,304 (43.9%)** | **Efficient Medium-to-Long Haul Operations** | High-distance operations maintaining near on-time performance with tightly clustered operational behavior | **4.73**<br>Strong Consistency | **847.5 · 0.6 · 6.8 · 7.9 · 16.5** | Represents the core operational backbone of the airline network — high-volume medium/long-haul routes operating with strong schedule control, low volatility, and scalable efficiency |
| 🟠 **C4** | **92,503 (23.4%)** | **Long-Haul Moderate-Risk Operations** | Very long-distance flights with elevated taxi exposure and moderate delay accumulation | **9.41**<br>Moderate Variability | **1715.3 · 17.2 · 40.1 · 27.6 · 57.0** | Represents complex and long-haul operations where operational friction naturally increases due to scale, routing complexity, and airport coordination demands, while overall performance remains operationally manageable |


---

## Technical Architecture

```
Raw CSV (3M rows, 32 cols)
        │
        ▼
┌─────────────────────────┐
│   Power Query (Excel)   │  ← Initial ingestion, EDA and null-to-zero
│                         │    imputation on 5 delay columns
└─────────────────────────┘
        │ Raw CSV (3M records, 32 columns)
        ▼
┌─────────────────────────┐
│  Oracle Analytics       │  ← OAD data prep: column type
│  Desktop — Preparation  │    correction (Measure → Attribute
│  Window                 │    for FL_NUMBER, DOT_CODE)
└─────────────────────────┘
        │
        ▼
┌──────────────────────────────────────┐
│  Data Flow 1: Machine Learning Model │  ← Select Columns node (5 numeric
│  K-Means Clustering (K=4)            │    inputs only) → K-Means++
│  Saved Model: Flight_KMeans_Model    │    4 clusters, 10 iterations,
│                                      │    standardization ON,
│                                      │    max null % = 99
└──────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────┐
│  Data Flow 2: Apply_Kmeans_Model     │    K-Means++ clustering model
|                                      |    segmented 395,239 Delta Air Lines
|                                      |      flights in four clusters
│  Apply Model node                    │
│  Output: Scored_Logistics_Data       │    
└──────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────┐
│  OAD Workbook:                       │
│  Logistics_Intelligence_Center       │
│                                      │
│  Tab 1: Strategic Readiness Overview │
│  Tab 2: Operational Clustering       │
│  Tab 3: Trend Monitoring             │
└──────────────────────────────────────┘
```

---

## The Three-Tab Dashboard

### Tab 1: Strategic Readiness Overview

This layer answers: *"Is the airline system healthy overall?"*

Built using KPI performance tiles and geospatial mapping.

Key outputs:
- Total flights: **3,000,000**
- Average arrival delay: **4.26 minutes**
- Cancellation rate: **2.64%**
- Network footprint across 380 airports

Design decisions:
- KPI tiles for quick comprehension
- Map visualization showing airport concentration and traffic volume
- Global AIRLINE slicer that filters all three tiles and the map simultaneously in real time

![Strategic Readiness Overview](Images/StrategicReadinessOverview.png)
<br><br>

### Tab 2: Operational Clustering

This layer answers: *"Where is the system breaking?"*

Built using:
- Scatter plots (Distance vs Arrival Delay)
- Cluster-based coloring (K-Means model output)
- Flight-level table for drill-down analysis

A key engineering challenge here was controlling data grain.

 The scatter plot initially rendered as 4 dots instead of hundreds of thousands of individual flight points. 
 
 The cause: OAD was aggregating all flights per cluster into a single summed dot. Fixing it required:
- Setting grain to **FL_DATE + FL_NUMBER** (one dot = one flight on one specific date)
- Changing ARR_DELAY and DISTANCE aggregation from Sum to **Maximum / None**
- Moving ClusterName from the Category box to the **Color** box for better visually separation of the data

Final output:
- Clear visual separation of normal vs. high-delay flight clusters
- ability to trace anomalies back to flight-level records

![TacticalAnomalies](Images/TactialAnomalies.png)
<br><br>

### Tab 3: Trend Monitoring

This layer answers: *"How are operational patterns evolving over time?"*


- Restricted data to a **12-month window (Aug 2022 – Jul 2023)** 
- Filtered to **Delta Air Lines**, a high-volume carrier
- A high-order Polynomial Trend Regression was mapped over time-series aggregates to provide clean actionable trend.

![PredictiveLogistics](Images/PredictiveLogistics.png)
<br><br>

---

## Key Analytical Findings

**1. Delay Attribution (of 533,863 delayed flights):**

| Cause | Total Minutes Lost | Share of Friction |
|---|---|---|
| Late Aircraft | 13,598,175 | 37.72% |
| Carrier Failure | 13,217,960 | 36.67% |
| NAS / Air Traffic | 7,028,161 | 19.50% |
| Weather | 2,127,583 | 5.90% |
| Security | 77,907 | 0.22% |

**The key finding:** 74.39% of total delay friction is due to internal reasons like airline maintenance scheduling and aircraft turnaround failures. The most common excuse, Weather, accounts for under 6%.

**2. Cancellation breakdown (79,140 flights):**
- Code B (Weather): 28,772
- Code D (Carrier): 24,417
- Code A (Carrier): 19,476
- Code C (NAS): 6,475

**3. Operational reliability is high, but not uniform**
- 97.36% flights operate normally
- but delay concentration is structurally uneven

**4. Network is heavily hub-dependent**
- ATL, DFW, ORD dominate traffic flow
- Indicates strong centralization risk in disruptions 

**5. Taxi time is a hidden operational drain** 
-  ~71 million combined minutes of ground movement 
- averaging 16.64 minutes out and 7.68 minutes in per flight

---

## Business Outcomes

- Identification of High-Cost Disruption Segments
- Improved Operational Visibility
- Root Cause Analysis of Delay 

---

## Operational Recommendations
- Prioritize Cluster 2 Flights for Intervention
- Segment Long-Haul Operations Separately
- Strengthen Hub Congestion Monitoring
- Audit Ground Handling Operations for Cluster 4

---
## Tools & Stack

| Layer | Tool |
|---|---|
| Exploratory Data Analysis | Python (pandas) |
| Data Ingestion  | Microsoft Excel + Power Query |
| Data Modeling | Excel Data Model (Power Pivot / OLAP) |
| Pivot Analysis | Excel PivotTables + PivotCharts |
| Core BI Platform | Oracle Analytics Desktop (OAD) v26.01 |

---

## Limitations

1. **Hardware Constraints:** The OAD embedded Python (DVML) runtime hit its ceiling during ARIMA and ETS forecasting attempts. A cloud or server deployment would remove this ceiling entirely.

2. **No Real-Time Streaming Capability:** The dataset is static. A production deployment would require a live data feed from airline operational systems or APIs to keep KPIs current.

3. **K-Means Feature Scope:** The clustering model uses only five numeric features. A richer model would incorporate categorical context (airline, route, time of year) through proper encoding, potentially identifying carrier-specific or seasonal anomaly patterns that the current model cannot distinguish.

---

## How to Run This Project

**Prerequisites:**
- Oracle Analytics Desktop
- Microsoft Excel
- Source CSV: [Flight Delay and Cancellation Dataset 2019–2023](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023)

**Steps:**
1. Import CSV into Excel Power Query
2. Apply null-to-zero operational transformations
3. Load dataset into Oracle Analytics Desktop
4. Open `Flight_Anomaly_Model.dva` (Data Flow) → Run to train the K-Means model
5. Open `DF_Apply_Anomalies.dva` (Data Flow) → Run to score all 3M rows
6. Open `KPI Scorecards.dva` to explore the KPI cards, map and the polynomial trend line
7. Open `Logistics_Intelligence_Center.dva` for the Scatter plots (Distance vs Arrival Delay) and Cluster-based coloring (K-Means model output)

---

## Future Enhancements

1. Migration to Oracle Analytics Server or Oracle Analytics Cloud to remove local hardware constraints
2. Real-time data streaming integration for live operational monitoring
3. End-to-end SQL warehouse integration (Oracle DB or Snowflake) as a proper data layer beneath OAD
4. Expanded ML feature set incorporating categorical variables (airline, route, seasonality) for richer anomaly segmentation


---

## Author

If you're hiring, or just want to talk data, I'd genuinely love to connect.

Email: [muhammadhannanbaig@gmail.com]

Linkedin: [https://www.linkedin.com/in/hannan-baig/]

Github [https://github.com/hannanbaig347]