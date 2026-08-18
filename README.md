# 🏥 Hospital Patient Analysis Dashboard using Microsoft Power BI

An interactive **Business Intelligence dashboard developed using Microsoft Power BI** to analyse hospital patient data and transform raw records into meaningful visual insights.

## 📌 Project Overview

The **Hospital Patient Analysis Dashboard** is a healthcare analytics project developed using **Microsoft Power BI**. The project focuses on analysing patient volume, waiting time, patient satisfaction, department referrals, demographics, and admission status.

The project follows a Business Intelligence workflow involving **data preparation, cleaning, transformation, DAX calculations, visualization, and interactive reporting**.

## 🎯 Objectives

* Analyse hospital patient data using Microsoft Power BI.
* Clean and transform the dataset using Power Query.
* Create meaningful Key Performance Indicators (KPIs).
* Analyse patient volume by admission date.
* Analyse department referral patterns.
* Study patient distribution by race and gender.
* Compare admitted and not-admitted patients.
* Analyse patient waiting time and satisfaction.
* Provide interactive filtering using Power BI slicers.
* Transform raw patient data into useful analytical insights.

## 🛠️ Tools & Technologies

* **Microsoft Power BI Desktop**
* **Power Query**
* **DAX (Data Analysis Expressions)**
* **CSV Dataset**
* **Data Visualization**
* **Business Intelligence**

## 📊 Dataset

The Hospital Patient Analysis Dataset contains patient-related information used for analysis.

### Key Features

| Feature                    | Description                             |
| -------------------------- | --------------------------------------- |
| Patient ID                 | Unique identifier for each patient      |
| Patient Admission Date     | Date of patient admission               |
| Patient Gender             | Gender of the patient                   |
| Patient Age                | Age of the patient                      |
| Patient Race               | Race category                           |
| Department Referral        | Department referred to                  |
| Patient Admission Flag     | Admission status                        |
| Patient Satisfaction Score | Patient satisfaction rating             |
| Patient Waittime           | Patient waiting time                    |
| Patients CM                | Patient-related categorical information |

## 🧹 Data Preparation

The dataset was imported into **Microsoft Power BI** and prepared using **Power Query Editor**.

The preparation process included:

* Reviewing the dataset structure
* Checking data types
* Preparing date fields
* Preparing numerical fields
* Preparing categorical fields
* Preparing admission-status information
* Structuring the data for analysis and visualization

## 📐 DAX Measures

The following DAX measures were created for the dashboard:

```DAX
No of Patients =
COUNT('Hospital ER_Data'[Patient Id])

Avg Wait Time =
AVERAGE('Hospital ER_Data'[Patient Waittime])

Patient Satisfaction Score =
AVERAGE('Hospital ER_Data'[Patient Satisfaction Score])

No of Patients Referred =
CALCULATE(
    COUNTROWS('Hospital ER_Data'),
    NOT ISBLANK('Hospital ER_Data'[Department Referral])
)

Admitted Patients =
CALCULATE(
    COUNTROWS('Hospital ER_Data'),
    'Hospital ER_Data'[Patient Admission Flag] = TRUE()
)

Not Admitted Patients =
CALCULATE(
    COUNTROWS('Hospital ER_Data'),
    'Hospital ER_Data'[Patient Admission Flag] = FALSE()
)
```

## 📈 Dashboard Visualizations

### KPI Cards

* Number of Patients
* Average Wait Time
* Patient Satisfaction Score
* Number of Patients Referred

### Line Chart

Used to analyse **patient count by admission date**.

### Combo Chart

Used to compare **patient count and average waiting time by department referral**.

### Bar Chart

Used to analyse **patient distribution by race**.

### Donut Charts

Used to analyse:

* Patient satisfaction by gender
* Patient admission status

### Slicers

Interactive filtering is available for:

* Year
* Month Name
* Department Referral
* Admission Status

## 📊 Key Dashboard Insights

Under the displayed **January filter context**:

| KPI                        |           Result |
| -------------------------- | ---------------: |
| Total Patients             |          **513** |
| Average Wait Time          | **36.3 minutes** |
| Patient Satisfaction Score |         **4.96** |
| Patients Referred          |          **214** |
| Admitted Patients          | **269 (52.44%)** |
| Not Admitted Patients      | **244 (47.56%)** |

### Additional Insights

* Highest daily patient count: **25 patients on January 14**
* Lowest daily patient count: **10 patients on January 19**
* General Practice had **103 patients**
* Orthopedics had **65 patients**
* Female satisfaction score: **4.97**
* Male satisfaction score: **4.95**

## 💡 Key Features

* 📊 Interactive healthcare dashboard
* 📌 KPI-based analysis
* 📅 Date-wise patient analysis
* 🏥 Department referral analysis
* ⏱️ Waiting-time analysis
* ⭐ Patient satisfaction analysis
* 👥 Demographic analysis
* ✅ Admission-status analysis
* 🔎 Interactive filtering
* 📈 Business Intelligence reporting

## 🔄 Project Workflow

```text
Raw Hospital Patient Data
          ↓
      Data Import
          ↓
   Power Query Cleaning
          ↓
  Data Transformation
          ↓
     Data Modelling
          ↓
      DAX Measures
          ↓
 Power BI Visualizations
          ↓
 Interactive Dashboard
          ↓
     Data Insights
```

## 🚀 Future Scope

The project can be further enhanced by adding:

* Real-time hospital data integration
* Automated data refresh
* Machine Learning for patient-volume forecasting
* Waiting-time prediction
* Peak-hour analysis
* Patient-flow analysis
* Department-level drill-through reports
* Mobile-friendly dashboards
* Automated alerts
* AI-based healthcare analytics

## 📁 Repository Structure

```text
Hospital-Patient-Analysis-PowerBI/
│
├── README.md
├── Hospital_Patient_Analysis_Dashboard.pbix
├── Hospital_ER_Data.csv
├── Dashboard_Screenshot.png
└── DAX_Measures.txt
```

## ⭐ Conclusion

This project demonstrates how **Microsoft Power BI can transform raw hospital patient data into an interactive Business Intelligence solution**. The dashboard provides a structured view of patient activity and enables users to explore operational and patient-related patterns through interactive visualizations and filters.

---

⭐ **If you find this project useful, feel free to explore the repository and dashboard files.**
