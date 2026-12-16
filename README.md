<div align="center">

# 🩺 Diabetes Prediction App

**A Streamlit web app that estimates diabetes risk from eight key health metrics using Logistic Regression.**
<p align="center"> <a href="https://diabetes-predection-app.streamlit.app/"><strong>🚀 Launch App</strong></a></p>
</div>

---

## 📖 Overview

Early screening can make a real difference in managing diabetes. This project wraps a pre-trained **Logistic Regression** model, built on the **PIMA Indians Diabetes Dataset**, in a clean web interface so anyone can enter a few health measurements and get an instant **High Risk / Low Risk** result.

## ✨ Features

- **Instant predictions** – results appear as soon as you click *Predict*.
- **Simple, clean UI** – built entirely in Streamlit, no setup needed for end users.
- **Input validation** – every field has sensible minimum and maximum limits.
- **Consistent preprocessing** – inputs are standardised with the same `StandardScaler` fitted during training.
- **Lightweight** – the model and scaler are saved with Joblib, so the app starts fast with no retraining.


## 📸 Screenshots

| Low Risk Result |
| :---: |
| <img width="1620" height="1363" alt="Diabetes_Prediction01" src="https://github.com/user-attachments/assets/93a8e3d6-cedb-4567-ab7c-a177c507cb8e" /> |
| High Risk Result |
| <img width="1531" height="1351" alt="Diabetes_Prediction02" src="https://github.com/user-attachments/assets/64b375a9-12bc-428b-afdd-5e74aa589e19" /> |

---

## 🧬 Input Features

The model uses the eight features from the PIMA dataset:

| Feature | Description | Allowed range in app |
| :--- | :--- | :---: |
| Pregnancies | Number of times pregnant | 0 – 20 |
| Glucose | Plasma glucose concentration | 0 – 300 |
| Blood Pressure | Diastolic blood pressure (mm Hg) | 0 – 150 |
| Skin Thickness | Triceps skin fold thickness (mm) | 0 – 100 |
| Insulin | 2-hour serum insulin (mu U/ml) | 0 – 900 |
| BMI | Body mass index | 0 – 70 |
| Diabetes Pedigree Function | Genetic risk score based on family history | 0 – 3 |
| Age | Age in years | 1 – 120 |

---

## 🔮 How It Works

```mermaid
flowchart LR
    A[User enters<br/>8 health metrics] --> B[Pandas DataFrame]
    B --> C[StandardScaler<br/>scaler.pkl]
    C --> D[Logistic Regression<br/>diabetes_model.pkl]
    D --> E{Prediction}
    E -- 1 --> F[❌ High Risk]
    E -- 0 --> G[✅ Low Risk]
```

1. The user fills in the eight health parameters in the web form.
2. The values are placed in a DataFrame with the same column names used during training.
3. The pre-fitted `StandardScaler` standardises the input.
4. The Logistic Regression model predicts **1 (High Risk)** or **0 (Low Risk)**.
5. The result is shown on screen with a clear colour-coded message.

### 🔎 What drives the prediction?

The trained model's coefficients (on standardised inputs) show which features push the prediction the most. **Glucose** has by far the strongest effect, followed by **BMI**, **Age** and **Diabetes Pedigree Function**. Blood pressure and insulin carry small negative weights in this model.

---

## ⚡ Quick Start

**Prerequisites:** Python 3.9 or newer.

```bash
# 1. Clone the repository
git clone https://github.com/Abhiggh/Diabetes_predection_app.git
cd Diabetes_predection_app

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
streamlit run app.py
```

The app opens at `http://localhost:8501`.

---

## 🗂️ Project Structure

```text
Diabetes_predection_app/
├── app.py                # Streamlit interface and prediction logic
├── diabetes_model.pkl    # Trained Logistic Regression model (Joblib)
├── scaler.pkl            # Fitted StandardScaler (Joblib)
├── requirements.txt      # Python dependencies
└── README.md
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
| :--- | :--- |
| **Python** | Core language |
| **Streamlit** | Web interface and deployment |
| **Scikit-learn** | Logistic Regression model and StandardScaler |
| **Pandas / NumPy** | Data handling |
| **Joblib** | Saving and loading the trained model |

---

<div align="center">

If you found this project useful, consider giving it a ⭐

</div>
