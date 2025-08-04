# cleaned_medical_appointments.csv
Data cleaning and preprocessing project for Elevate Labs Internship using Python and Pandas

# 🩺 Medical Appointments Data Cleaning – Elevate Labs Task 1

This repository contains the cleaned version of the **Medical Appointment No-Show dataset** as part of **Task 1 for the Elevate Labs Data Analytics Internship**. The task involved **cleaning, validating, and preparing** the dataset to ensure it is ready for analysis and modeling.

---

## 📌 Dataset Overview

The dataset includes details of patient appointments in Brazil and whether or not they showed up. Each record contains fields such as:

- `PatientId`, `AppointmentID`
- `Gender`, `Age`
- `ScheduledDay`, `AppointmentDay`
- Medical conditions (e.g. `Hypertension`, `Diabetes`)
- SMS received
- `No-show` (target variable)

---

## 🧹 Tasks Performed

✅ Cleaned and preprocessed the dataset using **Python** and **Pandas**:
- **Fixed invalid `age` values** (negative ages were handled using the median of valid ages)
- **Standardized text fields** (`Gender`, `No-show`, etc.)
- **Formatted date columns** like `ScheduledDay` and `AppointmentDay` to proper datetime objects
- **Removed duplicates** if any were found
- **Renamed columns** for better readability and consistency
- **Handled null or missing values** gracefully

---

## 🗃️ Files Included

| File Name                         | Description                                         |
|----------------------------------|-----------------------------------------------------|
| `data_cleaning.ipynb`            | Jupyter Notebook with the full data cleaning code  |
| `cleaned_medical_appointments.csv` | Final cleaned dataset ready for analysis           |
| `README.md`                      | Project overview and documentation                 |

---

## 🔧 Tools Used

- **Python 3**
- **Pandas**
- **Jupyter Notebook** / VS Code
- Git & GitHub

---

## 📊 Outcome

The resulting dataset is clean, reliable, and ready for further **data analysis**, **visualization**, or **predictive modeling**. This is the first step in turning raw data into insights.

---

## ✍️ Author

**Manya Singhal**  
Data Analyst Intern at Elevate Labs  
🔗 [GitHub](https://github.com/Manya020) • [LinkedIn](https://www.linkedin.com/in/manya-singhal-00672325b/)

