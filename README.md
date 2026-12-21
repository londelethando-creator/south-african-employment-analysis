# South African Employment and Unemployment Analysis – Q2 2026

**Author:** Londele Gobingca  
**Field:** Data Science 
**Tools:** Python, Pandas, NumPy, Matplotlib and Google Colab

## 1. Project Overview

This project analyses employment and unemployment patterns in South Africa using data from the Quarterly Labour Force Survey (QLFS), Quarter 2 of 2026.

The aim is to explore labour market trends and identify differences in unemployment based on age, gender, education level and province.

## 2. Project Objectives

- Analyse employment and unemployment patterns in South Africa.
- Calculate weighted and unweighted unemployment rates.
- Investigate unemployment across different age groups.
- Compare unemployment rates between males and females.
- Explore the relationship between educational attainment and unemployment.
- Examine provincial employment and unemployment differences.
- Validate selected calculated indicators against official Stats SA results.

## 3. Dataset

The project uses the QLFS Q2 2026 dataset.

The original dataset contains:
- 61,977 records.
- 201 columns.
- Demographic and labour market information.
- Survey weights for population-level estimates.

The analysis focuses on the working-age population aged 15–64.

## 4. Tools and Technologies

- **Python:** Data analysis and calculations.
- **Pandas:** Data cleaning and manipulation.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualisation.
- **Google Colab:** Development environment.

## 5. Methodology

1. Data loading and inspection.
2. Data quality assessment.
3. Data cleaning and preparation.
4. Age, gender, education and province analysis.
5. Weighted and unweighted statistical calculations.
6. Data visualisation.
7. Validation against selected official Stats SA indicators.

Survey weights were applied to produce population-representative estimates.

## 6. Key Findings

### National Labour Market
- Weighted unemployment rate: **33.63%**
- Labour force participation rate: **59.61%**
- Employment-to-population ratio: **39.56%**

### Unemployment by Age
- Ages 15–24: 62.81%
- Ages 25–34: 41.76%
- Ages 35–44: 29.20%
- Ages 45–54: 20.49%
- Ages 55–64: 12.80%

### Unemployment by Gender
- Male: 30.31%
- Female: 37.48%

### Provincial Analysis
- Eastern Cape recorded the highest calculated unemployment rate at 47.51%.
- Western Cape recorded the lowest at 19.45%.

### Education Analysis
The analysis identified differences in unemployment across educational attainment categories, with several higher education categories recording lower unemployment rates.

## 7. Validation

Selected national indicators were compared with rounded official Stats SA figures.

The calculated national unemployment rate, labour force participation rate and employment-to-population ratio were closely aligned with the official published figures.

Provincial employment-to-population ratios were also compared with official provincial figures.

## 8. Limitations

- The analysis focuses on the working-age population aged 15–64.
- Survey weights were applied, but the full complex survey design was not incorporated into standard errors or confidence intervals.
- Some education categories have small sample sizes, which may affect the reliability of individual estimates.
- The findings describe the Q2 2026 survey period and should not automatically be interpreted as long-term trends.

## 9. Conclusion

This project demonstrates the use of Python for cleaning, analysing and visualising real-world labour market data.

It highlights differences in unemployment across age groups, gender, educational attainment and provinces in South Africa.

The project also demonstrates practical data science skills, including data preparation, statistical analysis, data visualisation and validation of results.

## 10. Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Data manipulation using Pandas
- Statistical calculations
- Survey-weighted analysis
- Data visualisation
- Analytical thinking
- Interpretation of findings
## Project Visualisations

### Unemployment by Age Group

![Unemployment by Age Group](unemployment-by-age-group.png)
## Project Visualisations

### Unemployment by Age Group

![Unemployment by Age Group](unemployment-by-age-group.png)

### Unemployment by Gender

![Unemployment by Gender](unemployment-by-gender.png)
