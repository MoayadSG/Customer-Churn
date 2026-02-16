# 📊 Telco Customer Churn Analysis

##  Dataset
This project uses the **WA_Fn-UseC_-Telco-Customer-Churn** dataset, which contains customer demographic, account, and service details along with churn labels.

- **Source:** [Telco Customer Churn Dataset on Kaggle](https://www.kaggle.com/datasets/palashfendarkar/wa-fnusec-telcocustomerchurn/data)  

- **Files:**
  - `WA_Fn-UseC_-Telco-Customer-Churn.csv` → Original dataset
  - `cleaned_dataset.csv` → Cleaned and preprocessed dataset generated in this project

---

## How to Run the Notebook
The analysis is implemented in an `.ipynb` Jupyter Notebook and works with both the **original dataset** and the **cleaned dataset**.

### 1️⃣ Clone or Download the Repository
```bash
git clone <repository-link>
cd <repository-folder>
```

### 2️⃣ Install Dependencies
Make sure you have Python 3.x installed, then install the required libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3️⃣ Run the Notebook
Open the Jupyter Notebook:
```bash
jupyter notebook assignment.ipynb
```
- **Option 1:** Load and run with the original dataset (`WA_Fn-UseC_-Telco-Customer-Churn.csv`) to perform cleaning and analysis.  
- **Option 2:** Load the already cleaned dataset (`cleaned_dataset.csv`) to skip preprocessing and directly explore results.

---

## Output
Running the notebook will:
- Clean and preprocess the raw dataset
- Save the cleaned dataset as `cleaned_dataset.csv`
- Generate visualizations for churn patterns
- Train and evaluate machine learning models for churn prediction

---

## Author
Prepared by **Moaiad Abdelmolla**
