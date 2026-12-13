# Hospital_Operations_Dashboard
# Hospital Operations Dashboard | Power BI

An interactive Power BI dashboard designed to analyse hospital operations, patient visits and billing performance. The project uses data analysis and visualisation to present key metrics and help understand hospital activity.

## Project Overview

The Hospital Operations Dashboard provides insights into three major areas:

- Hospital visit trends and operational performance
- Patient demographics and department-level analysis
- Billing activity and financial patterns

The dashboard contains three interactive report pages, each focusing on a different aspect of hospital operations.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualisation
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated columns and measures
- **CSV** – Dataset format

## Dataset

The project uses three datasets:

| Dataset | Description |
|---|---|
| Visits | Hospital visit details, departments, waiting time, visit status and length of stay |
| Patients | Patient demographics, age, gender, city and insurance information |
| Billing | Billing amounts, payment methods, payment status and insurance coverage |

The datasets are stored in the `Data` folder.

## Dashboard Pages

### 1. Hospital Overview
- Total visits and unique patients
- Completed visits and no-show rate
- Monthly visit trends
- Visit status distribution
- Department-wise visits
- Patient age group and gender distribution
- Visit type analysis

### 2. Patient & Operations Analysis
- Total patients
- Average patient age
- Average waiting time
- Average length of stay
- Monthly patient visits
- Patient distribution by age group and gender
- Department-wise waiting time and length of stay

### 3. Billing & Financial Analysis
- Total bills
- Recorded gross amount
- Recorded amount paid
- Recorded insurance coverage
- Billing trends over time
- Department-wise gross amounts
- Payment method and payment status analysis
- Discount range distribution
- Insurance coverage by provider

## Data Preparation

The datasets were cleaned and prepared using Power Query. Key steps included:

- Handling missing and invalid values
- Removing unwanted spaces and standardising text
- Correcting data types
- Identifying invalid dates and negative values
- Creating calculated columns and measures using DAX
- Establishing relationships between the datasets

## Repository Structure

```text
Hospital_Operations_Dashboard/
│
├── Data/
│   ├── Visits - Visits.csv
│   ├── Patients - Patients.csv
│   └── Billing - Billing.csv
│
├── Dashboard_Screenshots/
│   ├── Hospital_Operations_Overview.jpg
│   ├── Patients_Operations_Analysis.jpg
│   └── Billing_Financial_Analysis.jpg
│
├── Hospital_Operations_Dashboard.pbix
├── Hospital_Operations_Dashboard.pdf
└── README.md
```

## How to View the Project

1. Download or clone this repository.
2. Open `Hospital_Operations_Dashboard.pbix` using Power BI Desktop.
3. If prompted, update the CSV file paths to match the location of the `Data` folder.
4. Refresh the data to load the datasets.
5. Explore the three dashboard pages.

You can also view the exported PDF report and dashboard screenshots directly in this repository.

## Project Objective

The objective of this project was to apply data analytics concepts to a hospital operations dataset, identify meaningful patterns and build an interactive dashboard that presents operational, patient and billing insights in an easy-to-understand format.

---

**Created as a Data Analytics Portfolio Project using Power BI.**
