HR Analytics — Predict Employee Attrition
📌 Project Overview

This project analyzes HR data to understand why employees leave and builds a simple, explainable machine-learning model to predict attrition.

The goal was NOT complexity — but clarity, business relevance, and interview-ready explanations.

🎯 Business Problem

Employee attrition increases:

Hiring & training costs

Productivity loss

Team disruption

HR leaders need to answer:

Why are employees leaving?

Who is at high risk of leaving next?

What actions can reduce attrition?

🧠 Project Objectives

✔ Clean the dataset and prepare it for analysis
✔ Perform EDA to uncover key attrition drivers
✔ Build an explainable classification model
✔ Evaluate model performance using relevant metrics
✔ Use SHAP to explain model behavior
✔ Design Power BI dashboards for HR
✔ Provide data-backed retention recommendations

🛠️ Tools & Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-Learn

SHAP

Power BI

Interactive dashboards

Page navigation

KPI cards

📂 Dataset

Used only the provided HR dataset.
No external datasets. No assumptions.

Target variable:

Attrition (Yes / No)

🔧 Data Preparation

Removed irrelevant/constant columns

Checked duplicates & missing values

Encoded categorical variables

Applied StandardScaler to stabilize model training

Created final ML-ready dataset

🔍 Exploratory Data Analysis — Key Insights

Employees are more likely to leave when:

They work frequent overtime

They have lower salary ranges

They are in early career stage (low tenure)

Work-life balance ratings are low

Certain departments/roles have higher stress patterns

These insights guided feature selection and recommendations.

🤖 Model — Logistic Regression

Chosen because it’s:

Simple

Transparent

Trusted in HR analytics

Easy to explain in interviews

📊 Model Evaluation

Metrics used:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

Recall was emphasized, because missing employees who leave is costlier than flagging extra ones.

🧩 SHAP Explainability

SHAP helped show:

Which features most influenced attrition predictions

Direction of effect (increasing/decreasing risk)

Presented in plain HR language.

📈 Power BI Dashboard (4 Pages)

1️⃣ Home — Navigation & KPIs
2️⃣ Department & Role Analysis
3️⃣ Salary & Compensation
4️⃣ Work Environment & Satisfaction

Includes slicers, KPIs, and actionable visuals.

📄 Attrition Prevention Strategy (PDF)

Final recommendations include:

Work-life balance initiatives

Fair compensation adjustments

Early-tenure onboarding support

Targeted retention programs in high-risk roles

Monitoring overtime & burnout indicators

All backed by data — not assumptions.

🗂️ Repository Structure
├── dataset/
├── script/
├── powerbi/
├── reports/
├── dashboard_design/
├── screenshort/
├── README.md

🚀 How to Run
1️⃣ Install dependencies
pip install -r requirements.txt

2️⃣ Run Notebook

Open Jupyter Notebook:

jupyter notebook


Run cells in order.

3️⃣ Open Dashboard

Open the .pbix file in Power BI Desktop.

🏁 Conclusion

The project successfully delivered:

✔ A clean dataset
✔ Meaningful analytics
✔ An interpretable prediction model
✔ HR-ready dashboards
✔ Practical retention strategies

Helping HR teams move from reactive to proactive attrition management.

🙌 Credits

Project created by: Swaraj Gavali (Data Analytics Intern)