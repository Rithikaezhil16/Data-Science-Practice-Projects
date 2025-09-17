# Titanic EDA Project

## 📌 Overview
This project explores the **Titanic** dataset to uncover key insights about passenger survival patterns using **Exploratory Data Analysis (EDA)** techniques.  
The goal is to understand which factors—such as age, gender, class, and embarkation port—played the most significant roles in survival outcomes.

## 📂 Dataset
The dataset is fetched from the [21-Days-21-Projects-Dataset](https://github.com/GeeksforgeeksDS/21-Days-21-Projects-Dataset) repository.  
It contains passenger information such as:
- **PassengerId** – Unique ID
- **Survived** – Survival status (0 = No, 1 = Yes)
- **Pclass** – Ticket class (1, 2, 3)
- **Name, Sex, Age**
- **SibSp** – Number of siblings/spouses aboard
- **Parch** – Number of parents/children aboard
- **Ticket, Fare, Cabin**
- **Embarked** – Port of embarkation (C, Q, S)

## 🛠️ Tools & Technologies
- **Programming Language:** Python 3.x  
- **Libraries:**  
  - `pandas` for data manipulation  
  - `numpy` for numerical operations  
  - `matplotlib` & `seaborn` for data visualization  
  - `missingno` for missing value visualization (optional)

## 🔍 Steps Performed
1. **Data Loading**  
   - Imported the dataset using `pandas.read_csv()`.
2. **Data Cleaning & Preprocessing**  
   - Checked for missing values and handled them (imputation/removal).
   - Converted categorical columns to appropriate types.
3. **Univariate Analysis**  
   - Distribution plots of age, fare, and survival.
4. **Bivariate/Multivariate Analysis**  
   - Survival rate by gender, class, and embarkation port.
   - Correlation heatmap of numerical features.
5. **Key Insights**  
   - Women and children had higher survival rates.
   - Passengers in 1st class were more likely to survive.
   - Embarkation point influenced survival chances slightly.

## 📊 Visualizations
- Countplots of survivors vs. non-survivors by gender and class.
- Age distribution histograms.
- Heatmaps showing correlations.

## 📈 Results & Insights
- **Gender:** Female passengers had ~74% survival rate compared to ~19% for males.
- **Class:** 1st-class passengers had significantly higher chances of survival than 3rd-class.
- **Age:** Younger passengers (especially children) had better survival odds.

## 🚀 Future Work
- Build predictive models (Logistic Regression, Random Forest) to predict survival.
- Perform feature engineering for better prediction accuracy.
