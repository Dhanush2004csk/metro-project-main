# 🚇 Metro Flow Prediction – Hyderabad Metro

This project predicts **real-time metro passenger flow** using a hybrid **LSTM–MGCN model with external attention**, integrating both **spatial-temporal dependencies** and **external factors** like weather, events, and time.  
It also includes a **Django-based web platform** for data visualization, model training, and prediction.

---

## 🧠 Project Overview

The **Metro Flow Prediction System** helps forecast passenger traffic for each metro station and route.  
It assists metro authorities in:
- Optimizing train schedules  
- Managing crowd congestion  
- Improving passenger experience  

---

## ⚙️ Tech Stack

| Category | Technologies Used |
|-----------|-------------------|
| **Frontend** | HTML, CSS, JavaScript, Bootstrap |
| **Backend** | Django (Python) |
| **Database** | SQLite |
| **ML Frameworks** | TensorFlow / Keras, LightGBM, XGBoost |
| **Model Type** | LSTM-MGCN (Multi-Graph Convolutional Network) |
| **Other Tools** | Pandas, NumPy, Matplotlib, scikit-learn |

---

## 🗂️ Project Structure

```
metro-project-main/
│
├── metro_project/              # Django project configuration
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── predictor/                  # Core prediction app
│   ├── models/                 # Trained ML models (.pkl, .h5)
│   ├── templates/predictor/    # HTML templates
│   ├── static/predictor/       # CSS, JS, images
│   ├── train_model.py          # Model training script
│   ├── views.py                # Django view logic
│   ├── urls.py
│   └── utils.py
│
├── data/                       # Datasets
│   ├── hyderabad_metro.csv
│   └── views copy.py
│
├── db.sqlite3                  # Local Django database
├── manage.py                   # Django management script
├── runWebServer.bat            # Batch file to run the app on Windows
└── README.md                   # (This file)
```

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Dhanush2004csk/metro-project-main.git
cd metro-project-main
```

### 2️⃣ Create a Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate   # For Windows
```

### 3️⃣ Install Dependencies

```bash
pip install django tensorflow keras numpy pandas scikit-learn lightgbm xgboost matplotlib
```

### 4️⃣ Run Database Migrations
```bash
python manage.py migrate
```

### 5️⃣ Start the Django Server
```bash
python manage.py runserver
```

### 6️⃣ Open in Browser
```
http://127.0.0.1:8000/
```

---

## 📊 Features

✅ Predict passenger flow for metro stations  
✅ Real-time data input (weather, time, events)  
✅ Data visualization dashboard  
✅ Admin authentication & session management  
✅ Model retraining through the web interface  
✅ Supports multiple ML models (LSTM, LightGBM, XGBoost)

---

## 🧩 Machine Learning Workflow

1. **Data Preprocessing**  
   Cleans and encodes features like weather, event type, time slots, and station IDs.

2. **Model Training**  
   Uses a hybrid **LSTM-MGCN with External Attention** to capture both spatial and temporal dependencies.

3. **Evaluation**  
   Calculates metrics (MAE, RMSE, R²) stored in `/predictor/models/trained/metrics.csv`.

4. **Prediction Interface**  
   Users can input conditions and view predicted metro flow directly on the dashboard.

---

## 📈 Sample Outputs

- Model Accuracy Metrics (from `metrics.csv`)  
- Passenger Flow Graphs  
- Comparison Between Actual vs Predicted Data  

---

## 📚 Future Enhancements

- Integration with live metro data APIs  
- Deployment on AWS or Azure  
- Addition of real-time heatmaps using Leaflet.js  
- Support for other cities (Delhi, Chennai, Mumbai)

---

## 👨‍💻 Author

**Dhanush Kumar**  
📧 Email: *kapakayaladhanush2004@gmail.com*  
🔗 GitHub: [Dhanush2004csk](https://github.com/Dhanush2004csk)

---

## 🏁 Acknowledgements

Special thanks to:
- Hyderabad Metro Rail Limited (HMRL) for data support  
- TensorFlow & Django communities for open-source frameworks

---


## 🧾 Citation

If you use this project or model, please cite:
> Dhanush Narayan, *"Metro Flow Prediction using LSTM-MGCN with External Attention"*, 2025.

---

## 🌐 Keywords
`LSTM` · `MGCN` · `External Attention` · `Metro Flow Forecasting` · `Hyderabad Metro` · `Django` · `Machine Learning`
