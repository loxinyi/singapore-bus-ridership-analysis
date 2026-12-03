# Singapore Bus Ridership & Business Opportunity Analysis

**Python | Pandas | Tableau | Data Analytics | Business Intelligence**

## Project Overview

This project analyses Singapore's public bus ridership, commuter travel patterns and existing bus service availability to identify potential business opportunities for a private bus operator.

The objective is to transform raw transport data into meaningful visualisations and actionable business insights through data wrangling, exploratory data analysis and interactive dashboard development.

## Business Objectives

- Identify locations with high commuter demand.
- Understand weekday and weekend travel patterns.
- Analyse historical public transport ridership trends.
- Evaluate existing bus services against commuter demand.
- Identify potential opportunities for private express bus services.
- Support business decision-making through interactive dashboards.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning and transformation |
| Jupyter Notebook | Exploratory data analysis |
| Tableau Desktop | Interactive dashboards and data storytelling |
| LTA DataMall API | Transport data acquisition |
| Data.gov.sg | Historical public transport statistics |

## Data Sources

- [LTA DataMall](https://datamall.lta.gov.sg/) — Bus stops, bus services, bus routes, passenger volumes and origin–destination data.
- [Data.gov.sg](https://data.gov.sg/) — Historical public transport operation and ridership statistics.

The analysis focuses on October 2026 passenger demand and historical annual ridership trends from 2015 to 2025.

## Analytical Workflow

1. **Data Acquisition** — Retrieved transport datasets through APIs and publicly available government data sources.
2. **Data Cleaning** — Handled missing values, checked duplicates and standardised bus stop identifiers.
3. **Data Transformation** — Merged datasets, aggregated passenger volumes and calculated average daily demand.
4. **Exploratory Data Analysis** — Investigated geographical demand, hourly travel patterns and origin–destination corridors.
5. **Opportunity Analysis** — Evaluated potential express bus corridors using passenger demand and existing bus service characteristics.
6. **Data Visualisation** — Developed six visualisations, two interactive dashboards and a Tableau storyboard.
7. **Business Recommendations** — Translated analytical findings into potential business opportunities.

## Dashboard 1 — Understanding Commuter Demand

![Dashboard 1](screenshots/dashboard_1_ridership.png)

This dashboard provides an overview of Singapore's public transport demand and commuter travel behaviour.

The visualisations help identify busy bus stops, understand hourly demand patterns and explore historical public transport trends.

**Business Value:** Understanding where and when commuters travel can help transport operators make more informed decisions about service planning and resource allocation.

## Dashboard 2 — Identifying Business Opportunities

![Dashboard 2](screenshots/dashboard_2_opportunities.png)

This dashboard explores potential express bus service opportunities by comparing commuter demand with existing bus route characteristics.

Interactive filters and parameters allow users to explore potential corridors and prioritise opportunities based on selected criteria.

**Business Value:** The dashboard supports the preliminary identification of high-demand corridors that may benefit from further evaluation of express bus services.

## Opportunity Scoring Methodology

A weighted scoring approach was developed to prioritise potential express bus corridors.

| Scoring Criteria | Weight |
|---|---:|
| Passenger demand | 50% |
| Morning peak demand share | 30% |
| Number of intermediate stops | 20% |

These criteria help identify corridors where an express service could potentially offer value to commuters.

The scoring model is an exploratory prioritisation tool rather than a prediction of commercial profitability.

## Key Analytical Findings

| Metric | Result |
|---|---:|
| Passenger volume records analysed | 203,649 |
| Potential express bus corridors identified | 102 |
| Unmatched boardings during geographic data integration | 0.0573% |
| Duplicate candidate corridors | 0 |

The analysis highlights the importance of evaluating both passenger demand and existing service characteristics when identifying potential transport business opportunities.

Historical ridership analysis also showed that between 2019 and 2025, average daily bus ridership decreased by 6.29%, while MRT ridership increased by 3.13%.

## Business Recommendations

- Prioritise high-demand corridors for further feasibility studies.
- Consider commuter travel patterns when planning potential service schedules.
- Evaluate opportunities where existing bus journeys involve numerous intermediate stops.
- Conduct further market research, operating cost analysis and customer demand validation before introducing new services.

## Project Limitations

The detailed passenger demand analysis focuses on a single month of data.

Factors such as operating costs, commuter willingness to pay, traffic conditions and regulatory requirements would need to be considered before determining the commercial feasibility of any proposed service.

## Data Availability

The raw datasets, processed datasets, API credentials, source notebook and Tableau workbook are not included in this repository as a precaution regarding data-sharing and academic requirements.

This portfolio focuses on the analytical methodology, dashboard development and business insights derived from the project.

## Personal Reflection

This project strengthened my interest in data analytics and business intelligence, particularly in transforming raw data into meaningful visualisations.

What I enjoyed most was not simply creating charts, but discovering the patterns behind the data and understanding how these findings could support business decisions.

Through this experience, I developed a greater appreciation for data quality, dashboard usability and the importance of communicating insights clearly to different audiences.

## Author

**Lo Xin Yi**

Diploma in Applied AI & Analytics  
Singapore Polytechnic

[LinkedIn](https://linkedin.com/in/loxinyi) | [GitHub](https://github.com/loxinyi)
