# DATA-ANALYST-INTERNSHIP-TASK-5
# Titanic Dataset - Exploratory Data Analysis (EDA)

## Project Overview
This project performs **Exploratory Data Analysis (EDA)** on the Titanic dataset using Python libraries like **Pandas, Matplotlib, and Seaborn**.  
The goal is to extract insights, identify trends, patterns, and anomalies in the data, and summarize the findings in a structured report.

---

## Dataset
- **Source:** Seaborn's built-in Titanic dataset (`sns.load_dataset('titanic')`)  
- **Description:** The dataset contains information about Titanic passengers:
  - `survived` – Survival status (0 = No, 1 = Yes)  
  - `pclass` – Passenger class (1 = 1st, 2 = 2nd, 3 = 3rd)  
  - `sex` – Gender  
  - `age` – Age of passenger  
  - `fare` – Ticket price  
  - `embarked` – Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)  
  - `sibsp` – Number of siblings/spouses aboard  
  - `parch` – Number of parents/children aboard  

---

## Tools Used
- **Python 3.x**  
- **Pandas** – Data manipulation  
- **NumPy** – Numerical operations  
- **Matplotlib** – Basic plotting  
- **Seaborn** – Advanced visualizations  

---

## Steps Performed

1. **Data Loading & Exploration**
   - Load dataset using Pandas or Seaborn  
   - Check basic info, data types, and missing values  
   - Display first few rows (`df.head()`)

2. **Statistical Summary**
   - `df.describe()` for numerical features  
   - `df.info()` for data types and non-null counts  
   - `df.isnull().sum()` to check missing values  

3. **Value Counts**
   - Distribution of categorical variables like `sex`, `pclass`, `survived`  

4. **Visual Exploratory Data Analysis**
   - **Histograms:** Age distribution by survival  
   - **Boxplots:** Fare distribution by class / survival  
   - **Scatterplots:** Age vs Fare colored by survival  
   - **Barplots:** Sex vs Survival, Class vs Survival, Family size vs Survival, Embarkation port vs Survival  
   - **Pairplot:** Relationships among age, fare, and survival  
   - **Heatmap:** Correlation matrix of numerical features  

5. **Observations**
   - Gender strongly influenced survival: Females survived more than males  
   - 1st class passengers had higher survival than 2nd and 3rd class  
   - Young children survived more, elderly had lower survival  
   - Higher fares correlated with better survival chances  
   - Small families (2–4 members) survived better than solo or very large families  
   - Embarkation port correlated with survival, likely due to class distribution  
   - Female 1st class survival ≈ 97%; Male 3rd class survival ≈ 13%  

6. **Summary of Findings**
   - Survival was influenced by a combination of **gender, age, class, fare, family size, and port of boarding**  
   - Wealth, gender, and age were the strongest predictors of survival  
   - Outliers exist (e.g., low-class passengers who paid high fares)  

---
