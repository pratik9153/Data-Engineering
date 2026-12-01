# Airline Flight Delay Analysis – IBM Cognos Analytics

## Project Overview

The **Airline Flight Delay Analysis** project focuses on analyzing airline flight data to identify delay patterns, evaluate airline performance, and understand flight cancellations.

The project uses **IBM Cognos Analytics** to transform flight data into meaningful visualizations and interactive dashboards. It helps users understand how flight delays vary across airlines, months, and airports.

## Project Objectives

- Analyze overall airline flight performance.
- Identify airlines with the highest flight delays.
- Examine monthly flight delay trends.
- Analyze departure and arrival delays.
- Understand flight cancellation patterns.
- Compare flight activity across different origin and destination airports.
- Present insights through an interactive dashboard.

## Dataset Information

The project uses a flight dataset containing information about airline operations from January to December 2023.

| Attribute | Details |
|---|---|
| Dataset | flight-delays.csv |
| Total Records | 8,000 |
| Total Columns | 10 |
| Time Period | January–December 2023 |
| Number of Airlines | 6 |
| Origin/Destination Locations | 14 |
| Cancelled Flights | 167 |
| Missing Delay Values | 167 |
| Duplicate Records | 0 |

**Data Quality:** Missing delay values were identified in cancelled flight records. Duplicate records were not found during data inspection.

## Tools and Technologies

- **IBM Cognos Analytics** – Dashboard development and data visualization.
- **CSV** – Dataset format.
- **Data Analytics** – Data exploration and performance analysis.

## Dashboard Components

### 1. Key Performance Indicators (KPIs)

- Total Flights
- Delayed Flights
- Cancelled Flights
- Average Departure Delay

### 2. Visualizations

- Airline-wise flight delay comparison
- Monthly flight delay trends
- Flights by origin airport
- Flight cancellation distribution
- Departure and arrival delay analysis

### 3. Interactive Filters

The dashboard includes interactive filters to explore flight performance based on:

- Airline
- Origin Airport
- Destination Airport
- Date

## Key Business Questions

The dashboard is designed to answer the following questions:

1. Which airlines experience the highest number of flight delays?
2. Which months have the highest flight delays?
3. What is the average departure delay?
4. How frequently are flights cancelled?
5. Which origin airports have higher flight activity?
6. How do departure delays compare with arrival delays?

## Project Structure

```text
Airline-Flight-Delay-Analysis/
│
├── dataset/
│   └── flight-delays.csv
│
├── dashboard/
│   └── IBM-Cognos-Dashboard.pdf
│
└── README.md
```

*Note: Adjust the folder and file names according to your actual GitHub repository.*

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world structured flight data.
- Understanding data quality issues.
- Building interactive dashboards using IBM Cognos Analytics.
- Creating KPIs and meaningful visualizations.
- Analyzing trends and comparing business performance.
- Communicating data-driven insights through visual storytelling.

## Conclusion

The Airline Flight Delay Analysis project demonstrates how business intelligence tools can be used to analyze operational data and identify meaningful patterns.

The interactive IBM Cognos dashboard provides a clear overview of airline performance, flight delays, and cancellations, helping users explore flight operations and understand potential areas for improvement.

---

**Project Category:** Data Analytics | Business Intelligence

**Tool:** IBM Cognos Analytics

**Dataset Period:** January–December 2023
