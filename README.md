# Production-Analysis-Dashboard
An interactive Power BI dashboard built with real-world manufacturing data to analyze production performance, plan attainment, machine efficiency, downtime, bottlenecks, and workforce productivity.
# Production Analysis Dashboard | Power BI

## Overview

An interactive Power BI dashboard developed using real-world manufacturing data to analyze production performance, machine efficiency, downtime, bottlenecks, and workforce productivity.

The dashboard provides insights into production plan attainment, actual production output, machine performance, downtime patterns, and operator productivity. It enables users to explore operational data through interactive visualizations and filters, supporting data-driven decision-making and performance monitoring in a manufacturing environment.

## Data Source

This project uses **real operational data from a manufacturing factory**.

The data represents production activities and related operational information, including production quantities, machine operations, downtime records, and workforce activities.

The project is shared with permission. The factory's name is not disclosed.

## Data Model

The data model is organized around a central fact table and several dimension tables to support analysis across different operational perspectives.

### Fact Table
- `Fact_Production`

### Dimension Tables
- `Dim_Date`
- `Dim_Machine`
- `Dim_Operation`
- `Dim_Operator`
- `Dim_Part`
- `Dim_Program`
- `Dim_WorkType`

These tables provide the data structure for analyzing production activities by date, machine, operation, operator, part, program, and work type.

## Data Preparation & Transformation

**Power Query** was used for data preparation and transformation as part of the development process.

## DAX & Calculations

**DAX (Data Analysis Expressions)** was used to create calculations and analytical metrics required for the dashboard.

Key performance indicators include:
- Total Planned Quantity
- Total Actual Quantity
- Plan Attainment Rate
- Total Labour Hours
- Total Downtime Hours
- Downtime Ratio
- Production Rate Per Hour
- Labour Productivity

These metrics support the evaluation of production performance, machine efficiency, downtime, and workforce productivity.

## Dashboard Pages

The report consists of **5 interactive pages**:

### 1. HOME
The main landing page providing access to the different sections of the report.

### 2. Overview
Provides a high-level view of production performance, including:
- Actual vs. planned production quantities
- Plan attainment rate
- Total production output
- Total labour hours
- Production trends by month
- Processed quantities by work type

### 3. Downtime & Bottleneck Analysis
Focuses on identifying and analyzing production downtime and potential bottlenecks through:
- Total downtime hours
- Downtime ratio
- Downtime distribution by machine
- Downtime reasons and their impact
- Monthly downtime trends
- Machine and work type filtering

### 4. Machine Performance
Evaluates machine-level operational performance using:
- Actual production quantity by machine
- Machine operating hours
- Production rate per hour
- Total downtime hours
- Production variance by machine
- Comparison of machine performance indicators

### 5. Workforce Productivity
Analyzes workforce performance and operator productivity through:
- Total number of operators
- Total labour hours
- Labour productivity
- Output per hour by operator
- Production contribution by operator
- Production distribution across weekdays

## Key Analytical Areas

- Production performance monitoring
- Actual vs. planned production analysis
- Production plan attainment
- Machine performance evaluation
- Downtime and bottleneck analysis
- Downtime reason analysis
- Production rate and efficiency
- Workforce and operator productivity
- Labour hour analysis
- Production trends and operational comparisons

## Interactive Features

- Year and month filters
- Machine-level filtering
- Work type filtering
- Operator-level filtering
- Interactive visualizations and cross-filtering
- Clear-all-slicers functionality

## Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualization
- **Power Query** – Data preparation and transformation
- **DAX** – KPI calculations and analytical metrics

## Project Objective

The objective of this project is to provide a comprehensive view of manufacturing operations by transforming real production data into actionable insights.



PowerBI-Production-Analysis-Dashboard/
│
├── README.md
│
├── Dashboard/
│   └── Production_Dashboard.pbix
│
└── Excel/
    

The dashboard helps monitor production performance, identify downtime patterns and potential bottlenecks, compare machine efficiency, and evaluate workforce productivity to support better operational analysis and management decisions.
