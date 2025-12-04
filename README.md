
---


# 🏠 HR Data Analysis and Time Series Assignment

### 📂 Folder Structure
The base folder contains the following files:
- `Turnover_KohPeeSimv1.6.Rmd` – R Markdown program for data cleaning, exploratory data analysis (EDA), and model training  
- `Turnover_shiny_KohPeeSim_v1.1_tabItems.R` – R Shiny program for interactive data visualization  
- `Assignment3C_ts_KohPeeSim V1.2.Rmd` – R Markdown program for time series forecasting assignment  
- `turnover_balance.csv` – Dataset of HR historical records  
- `groceries TS.csv` – Dataset for time series assignment  
- `README.md` – Project documentation  

---

## 🔄 Logical Steps / Pipeline Flow
The workflow is designed to follow these steps:

### 1. **Main Program**
**a. Data Cleaning & Preprocessing**  
- Automatically identify categorical data  
- Perform basic checks (null values, duplicates, outliers, data errors, etc.)  
- Apply feature engineering and data wrangling  
- Remove irrelevant or noisy data  

**b. Exploratory Data Analysis (EDA)**  
- Conduct visual exploration (see **Enquiry Tool** below)  
- Gain insights into data distribution and relationships  

**c. Model Training**  
- Train multiple models: Logistic Regression, KNN  
- Apply cross-validation for robust evaluation  
- Perform feature selection  
- Automate KNN to select the best value of *k* and optimal number of features  
- Evaluate models using **Accuracy**  

---

### 2. **Enquiry Tool**
- Run `Turnover_shiny_KohPeeSim_v1.1_tabItems.R` for interactive visualization via R Shiny  
- **Input:** Select plot type (Point, Histogram, Boxplot, Pie) and variables  
- **Output:** Display the chosen plot for user analysis  

---

### 3. **Time Series Assignment**
- Run `Assignment3C_ts_KohPeeSim V1.2.Rmd` to automate model selection and parameter tuning  
- Automatically identify the best forecasting model and alpha values using **ETS**  

---

### ✅ Notes
- The HR project automates selection of categorical fields and optimal *k* with feature selection in the KNN model.  
- The enquiry tool enables interactive exploration of HR data.  
- The time series program automates selection of the best ETS model and alpha parameters for forecasting.

---

<!-- CONTACT -->
## Contact

Koh Pee Sim - kohps2014@gmail.com

---


 