# 🌾 Smart Soil-Based Crop Recommendation System
## Final PyQt User Mode - Glassmorphism UI Implementation

---

## 📋 Overview

This is a **professional, production-grade PyQt5 application** featuring:

✅ **Glassmorphism UI Design** - Semi-transparent glass panels with blur effects  
✅ **CNN Soil Classification** - Automatic soil type detection from images  
✅ **Region-Based Recommendations** - Gujarat dataset + ML model for other regions  
✅ **Automatic Soil Metrics** - No user input required; auto-fetched from datasets  
✅ **Clean Output** - No confidence scores; only final crop name  
✅ **Professional Styling** - Gradient backgrounds, smooth animations, color-coded status  

---

## 🚀 Quick Start

### Installation

```bash
# Install dependencies
pip install -r requirements.txt

# Navigate to project directory
cd c:\Users\hp\Desktop\project
```

### Running the Application

```bash
# Run the PyQt application
python pyqt_app/user_mode_glassmorphism.py
```

---

## 🎯 Application Flow

### Step 1: Open Application
- Beautiful glassmorphism interface appears
- Centered glass panel with all controls
- Background gradient for professional look

### Step 2: Upload Soil Image
- Click **"📁 Upload Soil Image"** button
- Select a soil image (PNG, JPG, JPEG, BMP)
- Image preview displays in the upload card
- CNN automatically processes the image

### Step 3: CNN Detection (Automatic)
- CNN predicts soil type from image
- Result: `Alluvial soil`, `Black Soil`, `Clay soil`, or `Red soil`
- Soil type displays in dedicated card (no confidence shown)

### Step 4: Select Region (Auto-Enabled)
- Region dropdown becomes enabled after soil detection
- Choose from:
  - **Gujarat** (uses lab dataset directly)
  - Maharashtra, Karnataka, Telangana, Andhra Pradesh, Rajasthan, Madhya Pradesh, Others

### Step 5: Auto-Fetch Soil Metrics
- Upon region selection, metrics are automatically fetched
- **For Gujarat**: Uses `DATA_SET_WITH_CROP_TYPE.xlsx`
- **For Others**: Uses generated baseline metrics
- Metrics displayed in 7-row table:
  - N (Nitrogen)
  - P (Phosphorus)
  - K (Potassium)
  - pH
  - Temperature (°C)
  - Humidity (%)
  - Rainfall (mm)

### Step 6: Status Interpretation
Each metric has a status badge:
- 🔴 **Red** = Low
- 🟡 **Yellow** = Medium/High
- 🟢 **Green** = Normal/Good

### Step 7: Predict Crop
- Click **"🎯 Predict Crop"** button
- **For Gujarat**: Direct lookup from dataset
- **For Other Regions**: CatBoost ML model prediction
- Result shows only crop name (e.g., `Cotton`, `Groundnut`, `Rice`)

### Step 8: View Results
- Recommended crop displays prominently
- Success message with all details

### Step 9: Clear & Repeat
- Click **"🔄 Clear"** to reset all fields
- Upload another image and repeat

### Step 10: Exit
- Click **"❌ Exit"** to close application

---

## 🎨 UI Components

### Main Window (1200×800)
- **Background**: Gradient from dark blue to darker blue
- **Central Panel**: Glassmorphic container (1000×700)
  - Background: `rgba(255, 255, 255, 0.15)`
  - Border radius: 25px
  - Blur effect: 18px
  - Border: Semi-transparent white

### Glass Cards (Content Containers)
- Background: `rgba(255, 255, 255, 0.12)`
- Border radius: 15px
- Each section separated for clarity

### Glass Buttons
- Background: `rgba(255, 255, 255, 0.15)`
- Hover effect: Increased opacity
- Click effect: Further opacity increase
- Border radius: 12px

### Metrics Table
- 7 rows × 3 columns
- Columns: Parameter | Value | Status
- Color-coded rows for easy interpretation
- Alternating row backgrounds for readability

---

## 📊 Data Sources

### 1. CNN Model
**File**: `models/cnn_soil_model.h5`
- Trained on soil dataset (4 classes)
- Classes: Alluvial soil, Black Soil, Clay soil, Red soil
- Input: 224×224 RGB images
- Output: Soil type prediction

### 2. Gujarat Lab Dataset
**File**: `data/DATA_SET_WITH_CROP_TYPE.xlsx`
- 120 samples with complete metrics
- Columns: N, P, K, pH, Temperature, Humidity, Rainfall, Crop_Type
- Contains actual lab measurements
- Used for Gujarat region directly

### 3. CatBoost ML Model
**File**: `models/catboost_crop_model.pkl`
- Trained on Kaggle Crop Recommendation Dataset
- Features: N, P, K, pH, Temperature, Humidity, Rainfall
- Used for non-Gujarat regions
- 22+ crop classes

### 4. Crop Recommendation Dataset
**File**: `data/Crop_recommendation.csv`
- 2200+ samples
- All major Indian crops
- Features: N, P, K, Temperature, Humidity, pH, Rainfall

---

## ⚙️ Configuration

### Region List (Customizable)
Edit `REGIONS` variable to add/remove regions:

```python
REGIONS = [
    "Gujarat",
    "Maharashtra",
    "Karnataka",
    "Telangana",
    "Andhra Pradesh",
    "Rajasthan",
    "Madhya Pradesh",
    "Others"
]
```

### Soil Classes (Fixed)
From CNN training:
```python
SOIL_CLASSES = ["Alluvial soil", "Black Soil", "Clay soil", "Red soil"]
```

### Model Paths
Change these if models stored elsewhere:
```python
CNN_MODEL = PROJECT_ROOT / "models" / "cnn_soil_model.h5"
CATBOOST_MODEL = PROJECT_ROOT / "models" / "catboost_crop_model.pkl"
CROP_CSV = PROJECT_ROOT / "data" / "Crop_recommendation.csv"
GUJARAT_DATASET = PROJECT_ROOT / "data" / "DATA_SET_WITH_CROP_TYPE.xlsx"
```

---

## 🔧 Advanced Features

### Automatic Region Unlock
- Region dropdown starts **disabled**
- Enables only after CNN detects soil type
- Prevents incomplete predictions

### Smart Metrics Fetching
- **Gujarat**: Fetches from lab dataset (real measurements)
- **Others**: Uses statistical baselines
- No user input required

### Crop Selection Logic

#### Gujarat:
1. Filter Gujarat dataset by selected region
2. Find closest matching row using Euclidean distance
3. Return Crop_Type directly

#### Other Regions:
1. Prepare feature vector from metrics
2. Feed to CatBoost model
3. Return predicted crop name

### Status Color Coding
- **Red** (#ff6b6b): Low values
- **Yellow** (#ffd93d): High values
- **Green** (#6bcf7f): Normal/Medium values

---

## 🐛 Troubleshooting

### Issue: Models not found
**Solution**: Ensure models exist in `models/` directory
```bash
ls models/cnn_soil_model.h5
ls models/catboost_crop_model.pkl
```

### Issue: Gujarat dataset not loading
**Solution**: Check Excel file exists
```bash
ls data/DATA_SET_WITH_CROP_TYPE.xlsx
```

### Issue: Image not displaying
**Solution**: Ensure image format is PNG, JPG, JPEG, or BMP

### Issue: Region dropdown disabled
**Solution**: Upload image first to trigger CNN detection

### Issue: CatBoost fails to predict
**Solution**: Check model pickle file integrity
```bash
python -c "import joblib; print(joblib.load('models/catboost_crop_model.pkl'))"
```

---

## 📱 UI Styling Details

### Colors
- **Primary Background**: #1a1a2e (Dark blue)
- **Gradient Start**: #0f3460 (Darker blue)
- **Gradient End**: #16213e (Very dark blue)
- **Glass Panel**: rgba(255, 255, 255, 0.15)
- **Accent Color**: #4ecdc4 (Cyan)
- **Success Color**: #95e1d3 (Light cyan)

### Typography
- **Header**: 28px, Semi-bold, White with shadow
- **Section Titles**: 14px, Bold, White
- **Crop Output**: 24px, Bold, Cyan
- **Table Text**: 11px, White

### Animations
- Button hover: Increased opacity
- Button pressed: Further opacity increase
- All transitions smooth

---

## 🎯 Key Features Summary

| Feature | Status | Details |
|---------|--------|---------|
| Glassmorphism UI | ✅ | Complete with blur & transparency |
| Image Upload | ✅ | PNG, JPG, JPEG, BMP supported |
| CNN Detection | ✅ | 4 soil classes recognized |
| Region Selection | ✅ | 8 regions with auto-enable |
| Metrics Display | ✅ | 7 parameters with status badges |
| Gujarat Dataset | ✅ | Direct crop lookup |
| ML Recommendations | ✅ | CatBoost for other regions |
| Color Coding | ✅ | Red/Yellow/Green status |
| No Confidence | ✅ | Clean output only |
| Professional UI | ✅ | Gradients, shadows, animations |

---

## 📝 File Structure

```
project/
├── pyqt_app/
│   ├── gui.py (original basic version)
│   ├── user_mode_glassmorphism.py (NEW - Complete implementation)
│   └── faculty_mode.py
├── models/
│   ├── cnn_soil_model.h5
│   └── catboost_crop_model.pkl
├── data/
│   ├── Crop_recommendation.csv
│   └── DATA_SET_WITH_CROP_TYPE.xlsx
├── utils/
│   ├── preprocessing.py
│   └── ...
└── requirements.txt
```

---

## 🚀 Deployment Tips

1. **Freeze dependencies**:
   ```bash
   pip freeze > requirements.txt
   ```

2. **Create executable** (Windows):
   ```bash
   pip install pyinstaller
   pyinstaller --onefile --icon=app.ico pyqt_app/user_mode_glassmorphism.py
   ```

3. **Test on clean machine** before distribution

4. **Include data files** with executable

---

## 📧 Support

For issues or questions:
1. Check data files exist in correct locations
2. Verify all dependencies installed
3. Check console output for error messages
4. Ensure Python 3.8+ installed

---

## 📄 License

This project is for agricultural recommendation purposes. Use freely for non-commercial applications.

---

**Last Updated**: December 21, 2025  
**Version**: 1.0 - Final Implementation  
**Status**: Production Ready ✅
