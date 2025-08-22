# 💼 HR Salary Prediction using Lasso Regression

## 📌 Overview
This project predicts **employee salaries (in thousands)** using HR-related features such as **experience, education level, certifications, skills, and communication**.  

The HR team suspects that **not all factors significantly affect salaries**.  
To address this, we apply **Lasso Regression with Cross-Validation**, which can automatically remove unimportant features by shrinking their coefficients to **zero**.

---

## 📂 Dataset
- **Source:** [Google Drive Dataset](https://drive.google.com/file/d/1DudFEqkFrGKYw0oaMjM2vdJbICvSniC3/view?usp=sharing)  
- **Features (X):**
  - `experience`
  - `education_level`
  - `certifications`
  - `skills_score`
  - `projects_handled`
  - `leadership_score`
  - `communication_score`
  - `location_index`
  - `department_index`
- **Target (y):**
  - `salary_k` (Employee Salary in thousands)

---

## 🚀 Usage
1. Clone the repo or download the notebook `hr_salary_lasso.ipynb`.  
2. Open it in **Jupyter Notebook / JupyterLab**.  
3. Run the cells step by step:
   - 📂 Load dataset  
   - 🔄 Split into **Train/Test** sets  
   - 🧮 Train **Lasso Regression with CV**  
   - 📊 Check selected features (non-zero coefficients)  
   - 📉 Calculate RMSE for model evaluation  

---

## 📊 Results

### 🔹 Selected Features (Non-Zero Coefficients)
Example output:
Lasso Coefficients:
experience             4.52
education_level        2.13
certifications         0.00
skills_score           1.75
projects_handled       3.40
leadership_score       0.00
communication_score    0.98
location_index         0.00
department_index       0.00
## ✅ Conclusion
- Lasso regression is **very useful in HR analytics**:  
  - It automatically **selects the most important salary predictors**.  
  - It eliminates irrelevant features, making the model **simpler and interpretable**.  
- For HR teams, this means **focusing on key drivers of salary** like **experience, education, and skills**, while ignoring less relevant ones.  
- The model achieves **reasonable accuracy** while being **easy to explain** to non-technical HR managers
