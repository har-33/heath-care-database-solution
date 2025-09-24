🧮 Healthcare Dataset Analysis with NumPy

This project demonstrates how to analyze a **synthetic healthcare dataset** using **NumPy** only.  
We replicate real-world style questions such as patient age, smoking status, and correlation analysis.

--------------------------------------------------------------------------------------------------------------------
 
📂 Dataset Information
The dataset (`healthcare_dataset_csv.csv`) contains **1000 rows × 8 columns**.

Columns:
- **patient_id** → Unique ID for each patient  
- **age** → Age of patient (in years)  
- **gender** → Male / Female  
- **smoker_status** → Yes / No  
- **years_of_tobacco_use** → Number of years of tobacco consumption  
- **cancer_stage** → Cancer stage (I, II, III, IV)  
- **medicine_type** → Treatment type (Chemotherapy, Immunotherapy, Targeted Therapy, Experimental Drug)  
- **treatment_success** → 1 (successful), 0 (unsuccessful)  

--------------------------------------------------------------------------------------------------------------------

🔎 Real-World Questions & Answers

|                  Question                   |            NumPy Command            |             Answer           |
|---------------------------------------------|-------------------------------------|------------------------------|
| **1. What is the average age of patients?** | `np.mean(Data['age'])`              | **54.66 years** |
| **2. How many patients are smokers?**       | `np.sum(Data['smoker_status'] == "Yes")` | **397 patients** |
| **2a. How many are non-smokers?**           | `np.sum(Data['smoker_status'] == "No")` | **602 patients** |
|

Question :

**3.What is the correlation between years of tobacco use and age?**| 

NumPy Command :

| `np.corrcoef(Data['age'], Data['years_of_tobacco_use'])[0, 1]` |

Answer :

|**0.069 (weak positive correlation)**|

--------------------------------------------------------------------------------------------------------------------

📊 Interpretation of Results
- The **average patient age** is about **55 years**.  
- About **40% of patients are smokers** (397 out of 1000).  
- The **correlation between years of tobacco use and age** is only **0.069**, meaning **older patients in this dataset do not necessarily have more years of tobacco use**.  

--------------------------------------------------------------------------------------------------------------------

🚀 Tools Used
- **NumPy** → Array operations, correlation, statistical analysis  
- **CSV file** → Data loaded with `np.genfromtxt()`  

--------------------------------------------------------------------------------------------------------------------

✅ Key Insights
- NumPy is powerful for **numeric operations** and quick analysis.  
- Compared to Pandas, NumPy requires **manual indexing** for categorical data.  
- For statistical correlation, NumPy provides `np.corrcoef()` which works on arrays directly.  

--------------------------------------------------------------------------------------------------------------------
