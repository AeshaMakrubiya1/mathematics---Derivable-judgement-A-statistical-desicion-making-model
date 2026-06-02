# 📊 Derivable Judgement: A Statistical Decision-Making Model

> 🧠 Mathematics & Advanced Statistics Project  
> 📍 Public Health Research Analysis  
> 🕒 Duration: 6 Hours  
> 💻 Tools: Python (NumPy, Pandas, SciPy, Statsmodels, Matplotlib)

---

## 🎯 Project Objective

This project applies **Inferential Statistics** to evaluate multiple hypotheses using a simulated public health dataset.  

The goal is to derive meaningful statistical judgments about factors affecting disease occurrence such as:

- Age  
- BMI  
- Smoking Status  
- Exercise Frequency  
- Blood Pressure  
- Cholesterol & Glucose Levels  
- Diabetes & Hypertension  

---

## 🏥 Project Scenario

You are working as a **Data Analyst** in a public health research organization.  

You are given a dataset containing:

- Demographic details
- Lifestyle habits
- Medical indicators
- Diagnosed diseases

Your task is to use statistical techniques to determine **significant relationships and decision-based conclusions**.

---
## 🎯 Business / Research Objective

To determine **significant health risk factors** affecting:

- Diabetes  
- Hypertension  
- BMI Levels  
- Blood Pressure  

Using rigorous statistical testing and interpretation.

---

## 🗂️ Dataset Structure

| Column Name        | Data Type | Description |
|--------------------|----------|------------|
| record_id          | String   | Unique health record ID |
| age_group          | String   | Age category |
| age                | Integer  | Age of individual |
| weight             | Integer  | Weight |
| gender             | String   | Male/Female/Other |
| region             | String   | Geographic region |
| smoking_status     | String   | Smoker / Non-Smoker |
| exercise_frequency | String   | Daily / Weekly / Rarely |
| bmi                | Float    | Body Mass Index |
| blood_pressure     | Float    | Systolic BP (mmHg) |
| diabetes           | Boolean  | True / False |
| hypertension       | Boolean  | True / False |
| cholesterol_level  | Float    | mg/dL |
| glucose_level      | Float    | mg/dL |
| visit_date         | Date     | Health visit date |

---

## 🧪 Statistical Methods Used

### 📌 1. Hypothesis Testing
- Formulated Null (H₀) and Alternative (H₁) hypotheses
- Calculated test statistics
- Compared p-values with significance level (α = 0.05)

### 📌 2. Confidence Intervals
- Estimated 95% CI for:
  - Age
  - Weight
  - BMI

### 📌 3. Z-Test & T-Test
- Compared group means
- Determined statistical significance

### 📌 4. Chi-Square Test
- Tested independence between:
  - Smoking Status & Diabetes
  - Exercise Frequency & Hypertension

### 📌 5. ANOVA Test
- Checked whether age groups differ significantly in disease rate

### 📌 6. Covariance & Correlation
- Analyzed relationships between:
  - Age & BMI
  - BMI & Blood Pressure

---
---

# 📸 Visualization 

## 📊 Scatter Plot: Age vs BMI

<p align="center">
  <img src="age_vs_bmi.png" width="750" alt="Scatter Plot of Age vs BMI">
</p>

### 🔎 Interpretation

- The scatter plot shows the relationship between **Age** and **BMI**.
- The data points are moderately dispersed.
- There appears to be a **weak positive relationship**.
- No strong linear trend is clearly visible.
- Outliers are minimal and distribution is fairly uniform.

This visualization supports the correlation analysis performed in the statistical testing section.

---

## 📊 Key Findings (Example Interpretation)

- Smoking shows statistically significant association with Diabetes (p < 0.05).
- BMI has positive correlation with Blood Pressure.
- Age groups show significant variation in disease prevalence (ANOVA test).
- Exercise frequency negatively correlates with hypertension risk.

---

## 🧠 Theoretical Concepts Covered

- Inferential Statistics  
- Hypothesis Testing  
- Confidence Interval  
- P-Value  
- Type I & Type II Errors  
- Z-Test & T-Test  
- Chi-Square Test  
- ANOVA  
- Covariance  
- Correlation  

---

## 🛠️ Technologies Used

```bash
Python 3.x
NumPy
Pandas
SciPy
Statsmodels
Matplotlib
Jupyter Notebook
```

---

# 👨‍💻 Author

<div align="center">

## Aesha
### AI/ML & Data Science Enthusiast  

💡 Passionate about Data-Driven Decision Making  
📊 Skilled in Statistical Analysis & Visualization  
🐍 Python | 📈 Excel | 📊 Power BI  

</div>

---

# 🎓 Academic Integrity

This project has been developed strictly for **academic and educational purposes**.  
The dataset used is simulated, and all statistical interpretations are performed as part of a learning exercise in inferential statistics and hypothesis testing.

All analysis, conclusions, and interpretations are based on structured statistical methodology.

---

# 💭 Closing Thought

<div align="center">

> ### "Data becomes powerful when statistical thinking meets decision-making."

</div>

---
