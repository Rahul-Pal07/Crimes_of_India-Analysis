# Crimes of India Analysis

A comprehensive exploratory data analysis (EDA) project examining crime patterns across major Indian cities from 2020 to 2024. This project provides deep insights into crime trends, victim demographics, weapon usage, and case resolution rates.

## 📊 Project Overview

This project performs an in-depth analysis of a large crime dataset containing **40,160+ crime records** across 29 major Indian cities. Using Python data analysis libraries, we uncover patterns in crime distribution, temporal trends, and demographic factors.

## 🔍 Key Features

### 📈 Crime Distribution Analysis
- **City-wise crime distribution** - Delhi, Mumbai, and Bangalore top the list
- **Yearly crime trends** - Analysis of crime rates from 2020-2024
- **Monthly patterns** - Identification of peak crime months
- **Crime type frequency** - Most common crimes across Indian cities

### 👥 Victim Demographics
- **Age group analysis** - Victims above 40 vs below 40
- **Gender distribution** - Female, Male, and Other categories
- **Age-specific crime patterns** - Most vulnerable age groups

### 🔫 Weapon Analysis
- **Weapon usage patterns** - Firearm, Knife, Poison, Explosives, etc.
- **City-wise weapon preferences** - Most commonly used weapons by city
- **Victim gender vs weapon used** - Correlation analysis

### ⏰ Temporal Analysis
- **Time of occurrence patterns** - Peak crime hours
- **Day vs night crime patterns**
- **Seasonal crime variations**

### ⚖️ Case Resolution
- **Case closure rates** - Solved vs unsolved cases
- **Resolution time analysis**
- **Factors affecting case closure**

## 🛠 Technologies Used

- **Python 3.13.5**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical operations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development

## 📁 Dataset Information

The dataset contains **40,160 rows** and **16 columns** with the following features:

| Column | Description |
|--------|-------------|
| Report Number | Unique case identifier |
| Date Reported | Date when crime was reported |
| Date of Occurrence | Date when crime occurred |
| Time of Occurrence | Time when crime occurred |
| City | City where crime occurred |
| Crime Code | Unique crime identifier code |
| Crime Description | Type of crime (21 categories) |
| Victim Age | Age of the victim |
| Victim Gender | Gender of the victim (F/M/X) |
| Weapon Used | Weapon used in crime |
| Crime Domain | Crime category (Violent/Other/Fire Accident) |
| Police Deployed | Number of police personnel deployed |
| Case Closed | Case resolution status (Yes/No) |
| Date Case Closed | Date when case was closed |
| Months | Month of occurrence |
| Year | Year of occurrence |
| Time | Formatted time (AM/PM) |

## 📊 Key Insights

### 🏙️ City-wise Crime Distribution
- **Top 3 cities by crime count:**
  - Delhi: 5,400 crimes
  - Mumbai: 4,415 crimes  
  - Bangalore: 3,588 crimes

### 📅 Temporal Patterns
- Most crimes occur in **January, March, and May**
- 2020 recorded the highest crime count (8,784 cases)
- Evening and late-night hours show higher crime rates

### 👤 Victim Demographics
- **Gender distribution:** 2,956 Female, 1,858 Male, 586 Other
- **Age groups:** 17,889 victims ≤40 years, 22,271 victims >40 years
- Most vulnerable age groups: 22-35 years

### 🔪 Weapon Statistics
- Most common weapons: Firearm (4,092), Knife (3,935), Blunt Object (3,892)
- Explosives usage: 3,862 cases
- Poison-related crimes: 3,826 cases

### ✅ Case Closure
- **Closed cases:** 2,646 (49%)
- **Open cases:** 2,754 (51%)
- Higher closure rate for cases with stronger evidence

## 📈 Visualizations

The project includes multiple visualizations:

1. **Bar Charts:** City-wise crime distribution
2. **Pie Charts:** Gender distribution of victims
3. **Heatmaps:** Correlation between variables
4. **Line Plots:** Yearly and monthly trends
5. **Box Plots:** Age distribution across crime types
6. **Scatter Plots:** Age vs Year with gender differentiation

## 🔄 Data Preprocessing Steps

1. **Date Conversion:** Converted date columns to datetime format
2. **Feature Extraction:** Extracted year and month from dates
3. **Time Formatting:** Converted time to 12-hour format (AM/PM)
4. **Missing Values:** Handled null values appropriately
5. **Grouping:** Aggregated data for various analyses
6. **Pivot Tables:** Created cross-tabulations for multi-dimensional analysis

## 📝 Conclusions
Key Findings:
Delhi has the highest crime rate among Indian cities

Violent crimes dominate the crime landscape

Firearms are the most commonly used weapon

Evening hours (6 PM - 12 AM) see the highest crime rates

Case closure rates vary significantly by city and crime type

Young adults (20-35 years) are the most vulnerable age group

## Recommendations:
Increase police presence during peak crime hours

Strengthen investigation protocols for high-crime areas

Implement age-specific crime prevention programs

Focus on weapons control in high-risk cities

Improve case investigation techniques for better closure rates

## Contact
For questions, feedback, or collaboration:

LinkedIn: www.linkedin.com/in/rahul-pal-81ab29272

Email: d.sci.rahul@gmail.com
