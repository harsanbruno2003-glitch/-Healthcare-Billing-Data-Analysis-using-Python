# 🏥 Healthcare Billing Data Analysis using Python

An exploratory data analysis of hospital billing records, uncovering how patient demographics, medical conditions, and admission type drive billing amounts.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

## 📌 Overview
Hospital billing data is messy, high-volume, and full of confounding factors. This project cleans and analyzes ~52,000 patient billing records to find patterns and correlations behind billing amounts — which conditions cost the most, how age and urgency relate to cost, and where demographic patterns show up in treatment and outcomes.

## 📊 Dataset
- **Size:** 52,568 patient records, 15 fields
- **Key fields:** Age, Gender, Blood Type, Medical Condition, Admission/Discharge Date, Doctor, Hospital, Insurance Provider, Billing Amount, Room Number, Admission Type, Medication, Test Results

## 🛠️ Tools & Technologies
Python, pandas, NumPy, matplotlib/seaborn

## 🔍 Approach
1. **Cleaning:** standardised text fields (names, doctors, hospitals), converted admission/discharge dates to datetime, checked for nulls and duplicates
2. **Outlier detection:** applied Z-score method to flag anomalous billing amounts
3. **EDA:** visualised medical condition frequency (pie chart), billing amount by condition (boxplot), age vs. billing amount, urgent admissions by condition, gender/blood-group/test-result breakdowns
4. **Encoding:** label-encoded categorical columns to enable correlation analysis
5. **Correlation analysis:** heatmap across billing amount, age, room number, and insurance provider

## 📈 Key Insights
- Billing amount varies meaningfully by medical condition and admission urgency
- Age shows a relationship with treatment cost
- Gender and blood-type distributions across conditions and test outcomes were examined for demographic patterns

## 📁 Repository Contents
| File | Description |
|---|---|
| `Ca2_40_python_programming.ipynb` | Full cleaning + EDA notebook |
| `healthcare dataset.csv` | Dataset (52,568 records) |
| `report final ca2 python.pdf` | Full report |
| `Healthcare Analysis_Presentation final ppt.pptx` | Presentation deck |

## 👤 Author
**Harsanbruno Maria Joseph Esuraj** — MSc Data Analytics, Dublin Business School
[LinkedIn](https://linkedin.com/in/harsanbruno) · [GitHub](https://github.com/harsanbruno2003-glitch)
