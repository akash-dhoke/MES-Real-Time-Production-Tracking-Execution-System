# Manufacturing Dispatch Prioritization & Production Tracking System

## Overview

The Manufacturing Dispatch Prioritization & Production Tracking System is an industry-focused application designed to support production planners, supervisors, and manufacturing managers in making daily dispatch and scheduling decisions.

The system analyzes manufacturing orders, pending operations, dispatch schedules, machine availability, quality issues, and production status to generate prioritized worklists and identify orders that may be at risk of delayed dispatch.

This project combines Manufacturing Domain Knowledge, Data Analytics, Machine Learning, and Interactive Dashboards into a single production planning solution.

---

## Business Problem

In many manufacturing companies, production priorities are determined manually using:

* ERP/SAP reports
* Excel sheets
* Daily review meetings
* Planner experience

This process is often:

* Time-consuming
* Error-prone
* Difficult to standardize
* Dependent on individual decision making

The objective of this project is to automate production prioritization and improve dispatch planning using data-driven decision making.

---

## Features

### Production Planning

* Prioritize manufacturing orders
* Generate daily production worklists
* Rank jobs based on urgency
* Monitor pending operations

### Dispatch Monitoring

* Track dispatch schedules
* Monitor orders approaching due dates
* Identify urgent orders

### Delay Risk Analysis

* Predict potential dispatch delays
* Highlight high-risk orders
* Support proactive planning

### Dashboard & Reporting

* Interactive KPI dashboard
* Production status monitoring
* Downloadable reports
* Dynamic filtering

### Data Management

* Upload CSV files
* Upload Excel files
* Dynamic column handling
* Missing value validation

---

## Technology Stack

### Programming

* Python

### Data Processing

* Pandas
* NumPy

### Machine Learning

* Scikit-Learn
* Random Forest

### Dashboard

* Streamlit

### Visualization

* Matplotlib

### Database (Future Enhancement)

* MySQL
* PostgreSQL
* SQL Server

---

## Dataset

The project uses a large-scale manufacturing dataset containing:

* Order Information
* Part Information
* Customer Information
* Machine Information
* Production Status
* Quality Metrics
* Dispatch Information

Example fields:

* Order_ID
* Part_Name
* Customer_Name
* Current_Operation
* Remaining_Operations
* Pending_Qty
* Planned_Dispatch_Date
* Days_Left
* Machine_Downtime_Hrs
* Defect_Count
* Rework_Qty

---

## Project Workflow

Manufacturing Data

↓

Data Cleaning & Validation

↓

Production Planning Logic

↓

Machine Learning Model

↓

Delay Risk Prediction

↓

Priority Worklist Generation

↓

Interactive Dashboard

---

## Dashboard Modules

### Dashboard

* Total Orders
* Due Orders
* Pending Quantity
* Production KPIs

### Production Planning

* Priority Ranking
* Order Scheduling
* Worklist Generation

### Today's Worklist

* Urgent Jobs
* Dispatch-Critical Orders

### Dispatch Monitoring

* Dispatch Tracking
* Due Date Monitoring

### Delay Risk Analysis

* ML-Based Predictions
* Risk Classification

### Reports

* CSV Export
* Production Reports

---

## Machine Learning

### Model Used

Random Forest Classifier

### Objective

Predict dispatch delay risk based on manufacturing conditions.

### Input Features

* Days_Left
* Remaining_Operations
* Pending_Qty
* Machine_Downtime_Hrs
* Rework_Qty
* Defect_Count

### Output

* High Risk
* Medium Risk
* Low Risk

---

## How to Run

### Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib streamlit openpyxl
```

### Run Application

```bash
streamlit run app.py
```

### Upload Dataset

* CSV File
* Excel File (.xlsx)

The dashboard will automatically load and process the data.

---

## Future Enhancements

* SAP Integration
* ERP Integration
* Real-Time Production Monitoring
* Predictive Maintenance
* Production Scheduling Optimization
* Power BI Integration
* Role-Based User Access

---

## Project Outcome

This project demonstrates practical implementation of:

* Manufacturing Operations Management
* Production Planning
* Dispatch Scheduling
* Data Analytics
* Machine Learning
* Dashboard Development

This project demonstrates production planning, dispatch prioritization, production tracking, and delay-risk analysis concepts used in modern manufacturing environments. It provides a practical example of how data analytics and machine learning can support production decision-making.
