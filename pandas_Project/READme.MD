Healthcare Dataset Analysis (Pandas)

📌 Project Overview
This project demonstrates how to use Pandas for analyzing a synthetic healthcare dataset.  
The dataset contains information about patients, smoking habits, cancer stage, treatment types, and treatment outcomes.  
The goal is to answer real-world healthcare research questions using Pandas.

--------------------------------------------------------------------------------------------------------------------

📂 Dataset Description
-> Rows: 1000  
-> Columns: 9  

| Column Name            | Description                                                                       |
|-------------------------|----------------------------------------------------------------------------------|
| patient_id             | Unique ID for each patient                                                        |
| age                    | Age of patient (in years)                                                         |
| gender                 | Male / Female                                                                     |
| smoker_status          | Yes / No (whether the patient smokes)                                             |
| years_of_tobacco_use   | Total years of tobacco consumption                                                |
| cancer_stage           | Cancer stage (I, II, III, IV)                                                     |
| medicine_type          | Treatment type (Chemotherapy, Immunotherapy, Targeted Therapy, Experimental Drug) |
| treatment_success      | 1 (successful), 0 (unsuccessful)                                                  |
| cancer_stage_num       | Numeric mapping of cancer stage (I=1, II=2, III=3, IV=4)                          |

--------------------------------------------------------------------------------------------------------------------

🔎 Analysis Questions & Answers

1. What is the average age of patients?

mean_age = data2["age"].mean()

Answer: 54.67 years

--------------------------------------------------------------------------------------------------------------------

2. How many patients are smokers?

smoker_count = data2[data2["smoker_status"] == "Yes"].shape[0]

Answer: 397 patients (39.7%)

Smokers vs Non-Smokers:

Smokers → 397 (39.7%)

Non-Smokers → 603 (60.3%)

--------------------------------------------------------------------------------------------------------------------

3. What is the correlation between years of tobacco use and cancer stage?
stage_mapping = {'I': 1, 'II': 2, 'III': 3, 'IV': 4}
data2['cancer_stage_num'] = data2['cancer_stage'].map(stage_mapping)
correlation = data2['years_of_tobacco_use'].corr(data2['cancer_stage_num'])

Answer: -0.039 (very weak negative correlation)

--------------------------------------------------------------------------------------------------------------------

4. Which treatment type has the highest success rate?
treatment_success_rate = data2.groupby('medicine_type')['treatment_success'].mean()
best_treatment = treatment_success_rate.idxmax()
best_rate = treatment_success_rate.max()

Answer:

Best treatment: Chemotherapy

Success rate: 60.40%

--------------------------------------------------------------------------------------------------------------------

📊 Output File

The final results (with added cancer_stage_num) are saved as:

healthcare_results.xlsx

--------------------------------------------------------------------------------------------------------------------

✅ Key Insights

Average patient age is 55 years.

About 40% of patients are smokers.

Tobacco use shows almost no correlation with cancer stage in this dataset.

Chemotherapy is the most effective treatment with ~60% success rate.

--------------------------------------------------------------------------------------------------------------------