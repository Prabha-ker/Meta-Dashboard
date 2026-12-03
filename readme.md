# 📊 Meta Ad Performance Analysis Dashboard | Power BI

## 📌 Project Overview

This project is an end-to-end **Meta Ad Performance Analysis Dashboard** built in **Microsoft Power BI**. Designed for marketing teams and business stakeholders, the report provides full-funnel visibility across **Facebook** and **Instagram** ad campaigns—tracking reach, engagement, conversions, and budget utilization to optimize ad spend, creative formats, scheduling, and audience targeting.

## 🖼️ Dashboard Previews

### 1. Facebook Campaign Performance View

![Facebook Dashboard](screenshots/facebook_dashboard.jpg)

*Displays platform-level KPIs (339.8K Impressions, 40.1K Clicks, 11.79% CTR, \$2.54M Total Budget), demographic splits, country-level distribution, calendar heatmaps, and ad-type benchmarking.*

### 2. Instagram Campaign Performance View

![Instagram Dashboard](screenshots/instagram_dashboard.jpg)

*Tracks Instagram campaign metrics (123.8K Impressions, 14.7K Clicks, 11.86% CTR, 4.82% Conversion Rate) with dynamic measure switching (`Select Dynamic Measure`) across time-series and demographic visuals.*

*(Note: Update the image paths above if you use different filenames in your `screenshots/` folder.)*

## 🎯 Business Objective

Marketing teams often struggle to connect top-of-funnel engagement metrics (impressions and clicks) with bottom-of-funnel revenue outcomes (purchases). The goal of this dashboard is to answer five core business questions in seconds:

1. **Funnel Efficiency:** Where are users dropping off between ad impression and final purchase?
2. **Platform Comparison:** How do Facebook and Instagram compare in reach, engagement, and conversion efficiency?
3. **Audience & Geography:** Which age groups, genders, and countries drive the highest engagement vs. purchasing value?
4. **Creative Format ROI:** Which ad types (`Video`, `Stories`, `Carousel`, `Image`) deliver the best return per dollar spent?
5. **Ad Scheduling & Seasonality:** Which hours of the day and days of the month generate peak user activity?

## 🏗️ Data Modeling & Technical Architecture

* **Star Schema Design:** Built a scalable data model connecting central event/campaign Fact tables with Dimension tables (`Campaigns`, `Ads`, `Users`, `Date/Time`).
* **Custom DAX Measures:** Engineered core marketing KPIs including:
  * **CTR (Click-Through Rate):** `Clicks / Impressions`
  * **Engagement Rate (ER):** `Engagements / Impressions`
  * **Conversion Rate (CR):** `Purchases / Clicks`
  * **Purchase Rate (PR):** `Purchases / Impressions`
  * **Budget Metrics:** `Total Budget` (\$2.54M) and `Average Budget per Campaign` (\$50.72K)
* **Dynamic KPI Switching (Field Parameters):** Implemented a `Select Dynamic Measure` parameter allowing users to toggle metrics (e.g., *Impressions*, *Clicks*, *Engagements*, *Purchases*) dynamically across demographic, geographic, and trend visuals.
* **Cross-Platform Navigation:** Built custom page navigation buttons with platform logos (`Facebook` and `Instagram`) alongside global slicers for `Campaign Name` and `Target Interests`.

## 📈 Dashboard Features & Visual Breakdown

* **Executive KPI Cards:** Instant visibility into 12 core funnel and budget metrics (`Impressions`, `Clicks`, `Shares`, `Comments`, `Purchases`, `Engagements`, `CTR`, `Engagement Rate`, `Conversion Rate`, `Purchase Rate`, `Total Budget`, `Avg Budget per Campaign`).
* **Demographic Segmentation:**
  * *Donut Chart:* Performance breakdown by Target Gender (`Female`, `Male`, `All`).
  * *Column Chart:* Granular distribution across Target Age Groups (`18–50`).
* **Geographic Map:** Interactive country-level bubble map highlighting regional reach and engagement volume.
* **Time & Seasonality Intelligence:**
  * *Calendar Heatmap (`Analysis by Month`):* Tracks daily engagement intensity across the month with a month slicer (`May`, `Jul`, etc.).
  * *Weekly Trend Stacked Bar Chart:* Tracks weekly volume split across ad types.
  * *Hourly Trend Area Chart:* Identifies peak engagement windows across a 24-hour cycle.
* **Ad Type Performance Matrix:** Conditional-formatted matrix comparing `Image`, `Carousel`, `Stories`, and `Video` across `IMPR`, `CLKS`, `CTR`, `PR`, `ER`, and `CR`.

## 🔍 Key Analytical Insights

1. **Strong Top-of-Funnel, Leaky Checkout Funnel:**
   * Across platforms, ads achieve strong awareness and interaction (**11.79%–11.86% CTR** and **13.58%–13.60% Engagement Rate**), well above industry benchmarks.
   * However, click-to-purchase conversion drops to **\~4.82%–5.07%** (and **\~0.57%–0.60%** purchase rate from impressions), signaling friction at the landing page, offer, or retargeting stage.

2. **Ad Format Performance:**
   * **Video Ads** consistently achieve the highest **CTR (up to 12.63%)** and **Engagement Rate (up to 14.46%)**, proving highly effective at capturing attention.
   * **Story Ads** generate the highest overall impression volume and strong conversion efficiency (**5.19% CR** on Facebook).

3. **Core Audience & Geographic Split:**
   * **Females (41%–43% share)** and users aged **18–30** represent the most responsive demographic segment.
   * High-volume engagement markets (such as **India** and **Brazil**) contrast with higher-purchasing-power regions (**Germany**, **UK**, **North America**), warranting segmented campaign strategies.

4. **Peak Timing & Event Spikes:**
   * Engagement peaks during **afternoon and evening hours**, and calendar heatmaps reveal concentrated activity spikes around mid-to-late month promotional windows (`19th–21st` and `25th–27th`).

## 💡 Strategic Recommendations

* **Reallocate Ad Spend:** Shift budget toward **Video** and **Story** formats to maximize engagement and conversion efficiency.
* **Optimize Post-Click Experience:** Audit landing page UX and launch dynamic **retargeting campaigns** to capture users who engage with ads but drop off before purchasing.
* **Dayparting & Budget Weighting:** Schedule higher ad bids during **afternoon and evening peak hours** and align promotional pushes with high-activity calendar windows.
* **Geo-Segmented Campaigns:** Run volume/awareness campaigns in high-engagement regions while tailoring conversion-focused offers for high-purchasing-power markets.

## 🛠️ Tools & Technologies

* **Power BI Desktop** (Data Modeling, Power Query, DAX, Field Parameters, Interactive Visuals)
* **Data Visualization & UX Design** (Custom Navigation Buttons, Conditional Formatting, Dynamic Titles)

## 📂 Repository Structure

```text
├── Meta_Ad_Performance_Dashboard.pbix   # Main Power BI report file
├── raw_data/                            # Raw source datasets (Campaigns, Ads, Users, Events)
├── screenshots/                         # Dashboard preview images
│   ├── facebook_dashboard.jpg
│   └── instagram_dashboard.jpg
└── README.md                            # Project documentation
```

## 🚀 How to Use This Project

1. Clone or download this repository to your local machine.
2. Open `Meta_Ad_Performance_Dashboard.pbix` using **Microsoft Power BI Desktop**.
3. If you wish to refresh or modify the data source paths, go to **Transform data → Data source settings** and point the queries to your local `raw_data/` folder.

## 📬 Contact

* **Connect with me on LinkedIn:** [Prabhaker Suresh](https://www.linkedin.com/in/prabhaker-suresh-2011131a1/)