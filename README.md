# Total Unemployment – Monthly, Quarterly & Demographic Analysis

### 📌 Project Overview
Total Unemployment Analysis is a Tableau-based data analytics project designed to explore unemployment patterns across different genders, age groups, months, and quarters.

The project uses multiple visualizations to examine unemployment measures for men and women, compare demographic groups, and understand monthly and quarterly changes.

### 🎯 Project Objectives
- Analyze unemployment measures for men and women.
- Explore monthly unemployment patterns.
- Compare unemployment across age groups.
- Examine quarter-wise total unemployment.
- Identify the highest unemployment year and month for men.
- Create a calculated field to combine men's and women's measures.

### 📊 Visualizations Created
1. **Highest Unemployment Year & Month for Men:** Bar chart highlighting the highest unemployment measure for men.
2. **Men – Each Month + Age Group:** Monthly analysis of men's unemployment by age group.
3. **Total Unemployment – Quarter-wise:** Displays total unemployment across quarters.
4. **Unemployed Men:** Focuses on the unemployment measure for men.
5. **Unemployed Women:** Line chart showing women's unemployment trends.
6. **Women – Month + Age Group:** Area chart comparing women's unemployment by month and age group.

### 🧮 Calculated Field

**Total Unemployement**

```tableau
SUM([Men]) + SUM([Women])
```

Combines the aggregated unemployment measures for men and women to calculate total unemployment.

### 🛠️ Tools & Technologies
- Tableau
- Data Analytics
- Data Visualization
- Calculated Fields
- Bar Charts
- Line Charts
- Area Charts

### 🔍 Key Analysis Areas
- Gender-wise unemployment comparison.
- Monthly unemployment patterns.
- Age-group analysis.
- Quarterly unemployment trends.
- Highest unemployment period analysis.

### 💡 Key Learning Outcomes
- Working with demographic data.
- Creating time-based visualizations.
- Comparing measures across categories.
- Using calculated fields.
- Understanding unemployment patterns through Tableau.

### Tableau Workbook
- Tableau Public Workbook: https://public.tableau.com/app/profile/miruthala.m.k/viz/TABLEAUPRACTICESET1-MiruthalaMK/TotalUnemploymentQuarter-wise 

### 📁 Project Files
- Tableau packaged workbook (`.twbx`)
- Project documentation (`.docx`)

### 👩‍💻 Author
**Miruthala M K**

### 🏷️ Tags
`#Tableau` `#UnemploymentAnalysis` `#DataAnalytics` `#DataVisualization` `#EmploymentTrends`
