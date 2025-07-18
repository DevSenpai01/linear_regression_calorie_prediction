# 🔢 Linear Regression Calorie Prediction Module

This module predicts the number of calories burned based on user activity data using a **Linear Regression model**. Designed as a core component of a larger health & fitness app, it helps users estimate their energy expenditure from basic activity parameters.

---

## 📌 Overview

This module takes inputs like **age**, **height**, **weight**, **duration**, **heart rate**, and **body temperature**, and predicts the number of **calories burned** using a trained **linear regression model**.

Perfect for integration into health tracking applications, fitness dashboards, or calorie monitoring tools.

---

## 🧠 Core Features

- 📈 Implements linear regression from `scikit-learn`
- 📊 Trained on real-world physiological and activity data
- 🔢 Predicts calories based on simple numeric features
- 💾 Supports saving and loading the model using `joblib`
- 🧩 Modular — ready to be plugged into larger health apps or APIs

---

## 🗂️ Input Features

| Feature          | Description                      |
|------------------|----------------------------------|
| Age              | Age in years                     |
| Height           | Height in centimeters            |
| Weight           | Weight in kilograms              |
| Duration         | Duration of activity (minutes)   |
| Heart Rate       | Average heart rate during activity |
| Body Temperature | Average body temperature (°C)    |

---

## ⚙️ Installation

```bash
# Clone this module (or copy into your project)
git clone https://github.com/yourusername/linear_regression_calorie_prediction.git
cd linear_regression_calorie_prediction

# Install dependencies
pip install numpy pandas scikit-learn joblib matplotlib
```

---

## 🚀 Usage

```python
from calorie_model import train_model, predict_calories, save_model, load_model

# Train model using your CSV data
model = train_model('calories.csv')

# Predict calories for new data (example)
features = [[25, 175, 70, 30, 110, 37.5]]  # Example feature set
calories = predict_calories(model, features)
print("Predicted calories burned:", calories)

# Save model for reuse
save_model(model, 'calorie_model.pkl')

# Later or in production
model = load_model('calorie_model.pkl')
```

---

## 📊 Sample Output

```
Input: [25 yrs, 175 cm, 70 kg, 30 min, 110 bpm, 37.5°C]
Output: 🔥 Predicted Calories Burned = 305.28
```

---

## 📉 Training Details

- Model: Linear Regression (`scikit-learn`)
- Evaluation: R² Score, MAE, MSE
- Tools: Pandas, NumPy, Matplotlib

---

## 🧠 Key Learnings

- Linear regression performs well for continuous calorie prediction tasks.
- Real-world physiological inputs significantly affect caloric output.
- Model accuracy improves with clean, normalized, and diverse training data.

---

## 📲 Integration Ideas

- 🔁 Combine with step trackers or fitness wearables
- 📱 Integrate into mobile fitness apps (Kotlin/Flutter frontends)
- 📡 Connect via a backend REST API for real-time calorie predictions

---

## 🤝 Contribution

Contributions, bug reports, and feature suggestions are welcome.  
Feel free to fork and improve this module for your own health tracking systems.

---

## 📄 License

MIT License – free to use and modify.

