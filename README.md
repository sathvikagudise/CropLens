# 🚀 CropLens

> AI-powered soil classification and crop recommendation system using CNN and ML.

---

## 📌 Overview

CropLens helps farmers and agronomists make data-driven crop decisions by classifying soil types from images using a CNN (EfficientNetB0) and recommending optimal crops via ML models (XGBoost/CatBoost). It uses region-aware soil metrics — Gujarat-specific lab data and general India-wide datasets — to deliver accurate recommendations.

---

## ✨ Features

- Soil type classification from images using CNN
- Region-aware crop recommendation (Gujarat / Others)
- Nearest-neighbor lookup for Gujarat lab data
- ML-based prediction for India-wide crops (22 crop types)
- Step-by-step guided desktop workflow
- Faculty analytics dashboard with 8 visualization pages

---

## 🛠️ Tech Stack

### Frontend
- PyQt5 (Desktop App)
- Streamlit (Analytics Dashboard)

### Backend / ML
- TensorFlow / Keras (CNN - EfficientNetB0)
- Scikit-Learn, XGBoost, CatBoost, LightGBM
- Pandas, NumPy, Matplotlib, Seaborn

### Data
- Soil Image Dataset (4 classes, 1500+ images)
- Gujarat Lab Dataset (120 samples, 7 features)
- Kaggle Crop Recommendation Dataset (2200+ samples, 22 crops)

---

## 📂 Folder Structure

```bash
CropLens/
│
├── pyqt_app/
│   └── app_modern.py              # Main desktop GUI
│
├── streamlit_app/
│   └── faculty_mode.py            # Analytics dashboard
│
├── models/
│   ├── cnn_soil_model.h5          # Trained CNN
│   ├── catboost_crop_model.pkl    # XGBoost model bundle
│   ├── crop_ml_model.pkl          # CatBoost model bundle
│   └── cnn_class_names.json       # Soil class labels
│
├── data/
│   ├── DATA_SET_WITH_CROP_TYPE.xlsx
│   ├── Crop_recommendation.csv
│   └── Dataset/                   # Soil training images
│
├── utils/
│   ├── preprocessing.py
│   ├── metrics_loader.py
│   └── advanced_metrics.py
│
├── tools/
│   └── test_crop_reco.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation Guide

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/sathvikagudise/CropLens.git
```

### 2️⃣ Navigate to Project Directory

```bash
cd CropLens
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run Desktop App

```bash
python pyqt_app/app_modern.py
```

### 5️⃣ Run Analytics Dashboard

```bash
streamlit run streamlit_app/faculty_mode.py
```

---

## 🌐 Environment Variables

Create a `.env` file in the root directory if needed (optional):

```env
TF_CPP_MIN_LOG_LEVEL=2
```

---

## 🚀 Deployment

### Streamlit Cloud (free)

1. Push code to GitHub
2. Go to https://share.streamlit.io
3. Connect your repo and select `streamlit_app/faculty_mode.py`
4. Use a web-only `requirements.txt` (exclude PyQt5, TensorFlow)

---

## 🧪 Testing

```bash
python test_metrics.py
python validate_cnn.py
python tools/test_crop_reco.py
```

---

## 📖 API Workflow

```
Upload Image → CNN Soil Classification → Select Region 
→ Auto-Generate Soil Metrics → Predict Crop (ML/Lookup)
```

### Decision Logic

| Region | Method | Dataset |
|--------|--------|---------|
| Gujarat | Nearest-neighbor (Euclidean) | Gujarat Lab XLSX |
| Others | ML Model Prediction | Kaggle CSV + CatBoost/XGBoost |

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Create a Pull Request

---

## 🔒 Security

- No external network calls — runs fully offline
- No user data collected or transmitted
- Models run locally

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

### Gudise Sathvika

- GitHub: https://github.com/sathvikagudise
- LinkedIn: https://linkedin.com/in/sathvikayadav
- Email: sathvikayadav3@gmail.com

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub.
