# 🏥 Healthcare MediFlow Cloud

## 📌 Project Overview

Healthcare MediFlow Cloud is a cloud-based data analytics project designed to analyze hospital readmission patterns using AWS services and Tableau visualization.

The project demonstrates how healthcare data can be processed, queried, and visualized to extract meaningful insights such as patient distribution, disease risk, and readmission trends.

---

## 🚀 Technologies Used

* ☁️ **Amazon S3** – Data storage (CSV dataset)
* 🧠 **Amazon Athena** – SQL-based data analysis
* 📊 **Tableau Public** – Data visualization and dashboards
* 🗃️ **GitHub** – Version control and project hosting

---

## 🏗️ Architecture Workflow

1. Healthcare dataset uploaded to **Amazon S3**
2. Data queried using **Amazon Athena (SQL)**
3. Results exported and connected to **Tableau**
4. Interactive charts created for analysis

---

## 📊 Visualizations Included

The following analysis has been performed using Tableau:

### 1. 👥 Patients by Region

* Shows distribution of patients across regions
* Helps identify high-load regions

### 2. 🦠 Risk by Disease

* Displays average readmission risk for diseases
* Identifies high-risk conditions

### 3. 📈 Readmission Trend

* Shows relationship between previous readmissions and risk score
* Helps in predicting patient readmission probability

### 4. 🎯 Age Group Analysis

* Categorizes patients into:

  * Young
  * Middle-aged
  * Senior
* Shows which age group has higher risk

---

## 📁 Project Structure

```
Healthcare-MediFlow-Cloud/
│
├── healthcare_mediflow.twbx        # Tableau Workbook
├── README.md                       # Project Documentation
│
└── screenshots/
    ├── athena_query_execution.png
    ├── s3_bucket_upload.png
    ├── patients_by_region.png
    ├── disease_risk_analysis.png
    ├── readmission_trend.png
    └── age_group_analysis.png
```

---

## ☁️ AWS Implementation Proof

This project includes screenshots as proof of AWS usage:

* ✅ Data upload to Amazon S3
* ✅ Query execution in Amazon Athena

These screenshots demonstrate real cloud integration, not just local analysis.

---

## 📌 Key Insights

* South region has the highest patient count
* Diseases like Influenza and Appendicitis show higher risk
* Readmission risk increases with previous admissions
* Senior age group shows higher risk compared to others

---

## 🎯 Conclusion

This project successfully demonstrates:

* End-to-end cloud data pipeline
* Real-time query processing using AWS
* Interactive data visualization using Tableau

It highlights how cloud-based analytics can support healthcare decision-making and improve patient management.

---

## 👨‍💻 Author

**Venkatesh P**
MCA Student

---

## ⭐ Project Highlights

✔ Cloud Integration (AWS S3 + Athena)
✔ Data Analysis using SQL
✔ Interactive Visualization using Tableau
✔ Real-world Healthcare Use Case

---
