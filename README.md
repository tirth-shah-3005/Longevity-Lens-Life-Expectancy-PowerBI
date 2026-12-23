# 🌍 Longevity Lens: Decoding Life Expectancy Trends Worldwide

<p align="center">

**An Interactive Power BI Dashboard for Exploring Global Life Expectancy, Health, Mortality and Socio-Economic Trends**

</p>

---

## 📌 Project Overview

**Longevity Lens** is an interactive data visualization project developed using **Microsoft Power BI** to analyze global life expectancy trends across countries and years.

The project explores how factors such as **GDP, mortality rates, health indicators, disease prevalence, population, BMI and immunization-related factors** relate to life expectancy.

The dashboard transforms raw global health data into interactive visual insights using KPI cards, charts, slicers, maps and tables.

---

## 🎯 Objectives

- Analyze global life expectancy trends across countries and years.
- Compare developed and developing countries.
- Explore relationships between economic and health indicators.
- Analyze infant and adult mortality patterns.
- Examine disease-related indicators across countries.
- Build an interactive and user-friendly Power BI dashboard.

---

## 📊 Dataset

The project uses the **Life Expectancy WHO dataset** obtained from Kaggle.

The dataset contains **2,900+ records** covering multiple countries and years.

### Key Variables

- Country
- Year
- Life Expectancy
- GDP
- Population
- BMI
- Adult Mortality
- Infant Deaths
- Alcohol Consumption
- Health Expenditure
- Status
- Immunization Indicators
- Disease-related indicators

### Dataset Source

[Kaggle – Life Expectancy WHO Dataset](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development |
| Power Query | Data cleaning and preprocessing |
| DAX | Data analysis and measures |
| CSV | Dataset |
| GitHub | Project documentation and version control |

---

## 🔄 Data Processing

The dataset was prepared before visualization using Power Query and data inspection techniques.

### Main preprocessing steps

1. Inspected the dataset for missing values.
2. Standardized column names.
3. Corrected data types.
4. Handled missing/null values.
5. Converted the Year field to an appropriate date format.
6. Prepared the cleaned data for visualization.

The project documentation describes the use of Pandas for initial inspection and Power Query for cleaning and transformation.

---

## 📈 Dashboard Features

### 1. Life Expectancy Analysis

The first dashboard focuses on global life expectancy.

Key elements include:

- Average Life Expectancy
- Minimum Life Expectancy
- Maximum Life Expectancy
- Average BMI
- Minimum BMI
- Maximum BMI
- Average Thinness
- Country count
- Year slicer
- Country comparison chart

### 2. Infant & Adult Mortality

This section analyzes:

- Infant deaths by country
- Developed vs Developing countries
- Adult mortality rates
- Country-level mortality comparison

### 3. Disease Rate Analysis

This dashboard provides:

- Country-based filtering
- Disease-rate distribution
- Country comparison
- Interactive visual analysis

### 4. Other Health Indicators

The dashboard also explores relationships between life expectancy and broader health and socio-economic indicators.

---

## 📊 Visualizations Used

The project uses several Power BI visualizations:

- 📌 KPI Cards
- 📊 Bar Charts
- 📈 Line Charts
- 🔄 Combo Charts
- 🍩 Donut/Pie Charts
- 🗺️ Map Visualizations
- 🎚️ Slicers
- 📋 Tables/Matrices

The dashboard allows users to dynamically filter the analysis by **year and country**.

---

## 🖼️ Dashboard Preview

### Life Expectancy Analysis

![Life Expectancy Analysis](Screenshots/life_expectancy_analysis.png)

### Mortality Analysis

![Mortality Analysis](Screenshots/mortality_analysis.png)

### Disease Rate Analysis

![Disease Analysis](Screenshots/disease_analysis.png)

### Health Indicators

![Health Indicators](Screenshots/health_indicators.png)

---

## 💡 Key Insights

The dashboard enables users to investigate questions such as:

- How does life expectancy vary across countries?
- How do developed and developing countries differ?
- What patterns can be observed in infant and adult mortality?
- How are GDP and life expectancy related?
- How do health indicators vary across countries?
- How do these indicators change over time?

---

## 📂 Repository Structure

```text
Longevity-Lens-Life-Expectancy-PowerBI/
│
├── 📁 PowerBI/
│   └── Longevity_Lens.pbix
│
├── 📁 Dataset/
│   └── Life Expectancy Data.csv
│
├── 📁 Report/
│   └── Longevity_Lens_Project_Report.pdf
│
├── 📁 Screenshots/
│   ├── life_expectancy_analysis.png
<img width="1792" height="1006" alt="image" src="https://github.com/user-attachments/assets/89322368-b1c1-4fae-8248-16986a58e6c5" />

│   ├── mortality_analysis.png
<img width="1738" height="1004" alt="image" src="https://github.com/user-attachments/assets/5ac4baf7-55d2-4155-a272-766f808e00c3" />

│   ├── disease_analysis.png
<img width="1782" height="1004" alt="image" src="https://github.com/user-attachments/assets/db9a0fcb-efa3-41be-a921-12fe178310d9" />

│   └── health_indicators.png
<img width="1778" height="1012" alt="image" src="https://github.com/user-attachments/assets/c4feb890-4401-4b0a-9a5e-28d45379e0f4" />

├── 📄 README.md
└── 📄 LICENSE
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `PowerBI/Longevity_Lens.pbix` using Microsoft Power BI Desktop.
3. Explore the dashboard pages.
4. Use the year and country slicers to interact with the analysis.
5. Refer to the project report for methodology and detailed documentation.

---

## 📚 Project Documentation

The complete academic project report is available here:

`Report/Longevity_Lens_Project_Report.pdf`

It includes the project introduction, problem statement, objectives, dataset description, preprocessing methodology, dashboard features and visualization explanations.

---

## 👨‍💻 Author

**Tirth Shah**

AIML – Tinker and IDEA Lab

Symbiosis Institute of Technology, Pune

---

## ⭐ Project Highlights

**Power BI Dashboard | Data Cleaning | Data Visualization | Exploratory Data Analysis | Global Health Analytics | Interactive Reporting**

---

If you found this project useful, consider giving the repository a ⭐.
