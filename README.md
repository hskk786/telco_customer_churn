# Telco Customer Churn Prediction

This project analyzes and predicts customer churn using multiple machine learning models. The dataset contains customer demographics, account information, and service usage data. The goal is to identify customers likely to leave the service and understand key influencing factors.

---

## 📊 Project Overview

- **Dataset**: Telco Customer Churn  
- **Goal**: Predict whether a customer will churn (`Yes`/`No`)  
- **Target Variable**: `Churn`  
- **Tech Stack**: Python, Scikit-learn, Pandas, Matplotlib, Seaborn  
- **Environment**: Jupyter Notebook  

---

## 🧠 Models Used

1. **Logistic Regression**
   - Accuracy: **0.81**
   - Precision (Churn): 0.66 | Recall (Churn): 0.56

2. **Decision Tree (Default)**
   - Accuracy: **0.73**
   - Precision (Churn): 0.49 | Recall (Churn): 0.48

3. **Decision Tree (Tuned)**
   - Accuracy: **0.80**
   - Best Params: `max_depth=5`, `min_samples_split=20`, `min_samples_leaf=10`

4. **Decision Tree (Grid Search)**
   - Accuracy: **0.80**
   - Best Params: `criterion='entropy'`, `max_depth=7`, `min_samples_leaf=20`, `min_samples_split=2`

5. **Random Forest (Default)**
   - Accuracy: **0.78**

6. **Random Forest (Grid Search)**
   - Accuracy: **0.81**
   - Best Params: `criterion='entropy'`, `max_depth=10`, `min_samples_leaf=2`, `min_samples_split=5`, `n_estimators=300`

---

## ⚙️ Workflow

1. **Data Preprocessing**
   - Handled missing values  
   - Converted categorical variables using `get_dummies()`  
   - Scaled numerical features  

2. **Model Training & Evaluation**
   - Split data into train/test sets (80/20)
   - Trained models with cross-validation
   - Evaluated using accuracy, precision, recall, and F1-score  

3. **Hyperparameter Tuning**
   - Used `GridSearchCV` for optimal Decision Tree and Random Forest parameters  

---

## 📈 Key Insights

- Logistic Regression and Random Forest (tuned) performed best with ~81% accuracy.  
- Random Forest showed better generalization and stability across folds.  
- Important churn factors included **tenure**, **monthly charges**, and **contract type**.

---

## 🧩 How to Run

```bash
# Clone the repository
git clone https://github.com/<your-username>/telco-customer-churn.git
cd telco-customer-churn

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter lab
```

---

## 📚 Files in This Repository

| File | Description |
|------|--------------|
| `telco_churn_analysis.ipynb` | Main analysis and model training notebook |
| `requirements.txt` | Project dependencies |
| `README.md` | Project overview and instructions |

---

## 🏁 Results Summary

| Model | Accuracy | F1 (Churn) | Notes |
|--------|-----------|-------------|--------|
| Logistic Regression | 0.81 | 0.61 | Best baseline |
| Decision Tree (Tuned) | 0.80 | 0.59 | Simpler model |
| Random Forest (Tuned) | 0.81 | 0.59 | Best performer |

---

## 👨‍💻 Author

**Syed Abdullah**  
Engineer & AI/ML Enthusiast  
🚀 Part of the *Engineer-to-AI Creator* learning journey.
