#  Customer Churn Prediction using Deep Learning

![Python](https://img.shields.io/badge/Python-3.x-blue) ![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange) ![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red) ![Status](https://img.shields.io/badge/Status-Completed-green)

##  Problem Statement
Customer churn is one of the biggest challenges in the telecom industry. Losing a customer costs significantly more than retaining one. This project builds and compares multiple Deep Learning models to predict whether a customer is likely to churn, enabling proactive retention strategies.

---

##  Dataset
- **Name:** Telco Customer Churn Dataset
- **Source:** [IBM Sample Dataset / Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Size:** 7,043 customers, 21 features
- **Target Variable:** `Churn` (Yes / No)

### Key Features:
| Feature | Description |
|--------|-------------|
| `tenure` | Number of months the customer has stayed |
| `MonthlyCharges` | Monthly billing amount |
| `TotalCharges` | Total amount charged |
| `Contract` | Month-to-month, one year, two year |
| `InternetService` | DSL, Fiber optic, No |
| `PaymentMethod` | Payment type used |

---

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| TensorFlow / Keras | Deep Learning model building |
| Scikit-learn | Preprocessing & evaluation |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |

---

## ⚙️ Project Pipeline
### 1️⃣ Data Preprocessing
- Converted `TotalCharges` to numeric and filled missing values with median
- Encoded binary columns (Yes/No → 1/0)
- Applied One-Hot Encoding for multi-category features
- Removed `customerID` (irrelevant column)

### 2️⃣ Feature Engineering
- Created `AvgCharges = TotalCharges / (tenure + 1)` to capture spending rate
- Created `TenureGroup` to bin customers into tenure categories

### 3️⃣ Handling Class Imbalance
- Used `compute_class_weight` from Scikit-learn to handle imbalanced churn labels

### 4️⃣ Scaling
- Applied `StandardScaler` to normalize all features before model training

---

## 🤖 Models Built

### Model 1 — Perceptron
- Single Dense layer with Sigmoid activation
- Baseline model for comparison

### Model 2 — MLP (Multi-Layer Perceptron)
- 2 hidden layers (64 → 32 neurons)
- ReLU activation, Adam optimizer

### Model 3 — Optimized ANN ⭐
- 3 hidden layers (128 → 64 → 32 neurons)
- **BatchNormalization** to stabilize training
- **Dropout (0.2)** to prevent overfitting
- **EarlyStopping** with patience=5 to avoid overtraining
- Custom learning rate with Adam optimizer

---

## 📊 Results

| Model | Accuracy | F1 Score |
|-------|----------|----------|
| Perceptron | ~78% | - |
| MLP | ~79% | - |
| **Optimized ANN** | **~81%** | **Best** |

> ✅ Optimized ANN performed best due to regularization techniques like Dropout and BatchNormalization.

---

## 📈 Visualizations
- Training vs Validation Accuracy curve
- Training vs Validation Loss curve
- Confusion Matrix for all 3 models (side by side)

---

## 🚀 How to Run

1. Clone the repo:
```bash
git clone https://github.com/vedanshgupta06/Customer-Churn-Prediction.git
```

2. Open the notebook in Google Colab or Jupyter

3. Upload the dataset:
4. Run all cells sequentially

---



## 🎓 About
This project was developed as part of a Deep Learning lab assignment.

**Author:** Vedansh Gupta
**GitHub:** [@vedanshgupta06](https://github.com/vedanshgupta06)

---

⭐ If you found this helpful, consider starring the repo!
