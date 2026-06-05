# Documentation Q&A (Soil-Based Crop Recommendation)

> Source basis: current repository files, scripts, metrics artifacts, and dataset folders as of 2026-02-21.
> Any item not verifiable from available files is marked **Not available in current repository**.

---

## SECTION A: SOIL IMAGE DATASET DETAILS

### A1. Basic Statistics

| # | Question | Your Answer |
|---|---|---|
| A1.1 | Total number of soil images in your dataset? | **1553** (Train: 1214, Test: 339) |
| A1.2 | How many soil classes/types? | **4** |
| A1.3 | List all soil types (e.g., Black, Red, Sandy, Clay, Loamy) | **Alluvial soil, Black Soil, Clay soil, Red soil** |
| A1.4 | Number of images per soil class? | **Train:** Alluvial 525, Black 228, Clay 199, Red 262. **Test:** Alluvial 53, Black 116, Clay 65, Red 105. **Total:** Alluvial 578, Black 344, Clay 264, Red 367. |
| A1.5 | What is the original image size (height × width)? | **Mixed/variable** (not a single fixed size). Sample observed sizes include 1500×1018, 1125×1500, 667×1000, 600×800, 683×1024, etc. |
| A1.6 | What image format? (JPG/PNG/other) | **JPG/JPEG/PNG** (counts: .jpg=1424, .jpeg=122, .png=7) |
| A1.7 | Were images captured by you or from public source? | **Public source** (project documentation states Kaggle/public datasets). |
| A1.8 | If public source, provide dataset name/URL | **Names mentioned:** soil image datasets + crop Kaggle datasets. **Exact soil image URL: Not available in current repository.** |
| A1.9 | If self-collected, in which regions of India? | **Not applicable/Not available in current repository.** |
| A1.10 | What cameras/devices were used? (Smartphone/DSLR/other) | **Not available in current repository.** |
| A1.11 | Were images captured in controlled or natural lighting? | **Not available in current repository.** |
| A1.12 | Time of capture? (Morning/Afternoon/Various) | **Not available in current repository.** |
| A1.13 | Were there any moisture conditions recorded? | **Not available in current repository.** |

### A2. Data Split

| # | Question | Your Answer |
|---|---|---|
| A2.1 | Number of images in TRAINING set? | **1214** |
| A2.2 | Number of images in VALIDATION set? | **339** (in current CNN script, validation data is mapped to `test` directory during training) |
| A2.3 | Number of images in TEST set? | **339** |
| A2.4 | Was split stratified by class? (Yes/No) | **Yes (class-wise folder split present in both Train/Test).** |

### A3. Preprocessing

| # | Question | Your Answer |
|---|---|---|
| A3.1 | Final image size after resizing? (You mentioned 128×128) | **224×224** (current training scripts) |
| A3.2 | What augmentation techniques used? (Check all that apply) | **[x] Rotation [x] Flipping [x] Brightness [x] Zoom [x] Shear [x] Other:** width/height shift, nearest fill mode |
| A3.3 | Normalization range? [0,1] or [-1,1] or other? | **Rescale 1/255 → [0,1]** (plus EfficientNet preprocessing in model pipeline) |

---

## SECTION B: CNN MODEL ARCHITECTURE

### B1. Network Architecture

| # | Question | Your Answer |
|---|---|---|
| B1.1 | Total number of convolutional layers? | **Backbone is EfficientNetB0 (many internal conv layers, transfer learning).** Not a manually defined 6-layer CNN. |
| B1.2 | For EACH layer, specify: | **Current implementation uses EfficientNetB0 backbone + custom dense head. Manual Layer1..Layer6 conv blocks are not explicitly defined in code.** |
|  | Layer 1: filters=, kernel size=, padding=____ | **Not explicitly defined (inside EfficientNetB0).** |
|  | Layer 2: filters=, kernel size=, padding=____ | **Not explicitly defined (inside EfficientNetB0).** |
|  | Layer 3: filters=, kernel size=, padding=____ | **Not explicitly defined (inside EfficientNetB0).** |
|  | Layer 4: filters=, kernel size=, padding=____ | **Not explicitly defined (inside EfficientNetB0).** |
|  | Layer 5: filters=, kernel size=, padding=____ | **Not explicitly defined (inside EfficientNetB0).** |
|  | Layer 6: filters=, kernel size=, padding=____ | **Not explicitly defined (inside EfficientNetB0).** |
| B1.3 | Pooling layers type? (Max/Average) | **GlobalAveragePooling2D** |
| B1.4 | Pooling size? (e.g., 2×2) | **Not fixed-size pooling window (global average pooling over full spatial map).** |
| B1.5 | Number of fully connected layers? | **3 Dense layers** in head: 256, 128, and output(4) |
| B1.6 | Dropout rate used? | **0.3, 0.3, 0.2** |
| B1.7 | Activation function in hidden layers? (ReLU/other) | **ReLU** |
| B1.8 | Output activation? (Softmax) | **Softmax** |

### B2. Training Hyperparameters

| # | Question | Your Answer |
|---|---|---|
| B2.1 | Batch size? | **32** |
| B2.2 | Learning rate? | **0.001** |
| B2.3 | Optimizer? (Adam/SGD/other) | **Adam** |
| B2.4 | Loss function? (Categorical cross-entropy) | **Categorical cross-entropy** |
| B2.5 | Number of epochs trained? | **Configured max: 50; reported run: 13 epochs (early stopped).** |
| B2.6 | Early stopping used? (Yes/No) | **Yes** |
| B2.7 | If yes, patience value? | **5** |
| B2.8 | Weight initialization method? | **EfficientNetB0 ImageNet pre-trained weights (backbone frozen).** |

---

## SECTION C: CNN PERFORMANCE RESULTS

### C1. Overall Metrics

| # | Question | Your Answer |
|---|---|---|
| C1.1 | Final training accuracy? | **Not available in current repository as final numeric value (plot exists).** |
| C1.2 | Final validation accuracy? | **Not available in current repository as final numeric value (plot exists).** |
| C1.3 | Final test accuracy? | **34.51%** |
| C1.4 | Training loss? | **Not available in current repository as final numeric value (plot exists).** |
| C1.5 | Validation loss? | **Not available in current repository as final numeric value (plot exists).** |
| C1.6 | Test loss? | **Not available in current repository.** |

### C2. Per-Class Performance (on Test Set)

| Soil Type | Precision | Recall | F1-Score | Support (# images) |
|---|---:|---:|---:|---:|
| Black Soil | 0.09 | 0.01 | 0.02 | 116 |
| Red Soil | 0.49 | 0.94 | 0.64 | 105 |
| Sandy Soil | Not available (class not in this dataset) | Not available | Not available | 0 |
| Clay Soil | 0.00 | 0.00 | 0.00 | 65 |
| Loamy Soil | Not available (class not in this dataset) | Not available | Not available | 0 |
| Any other: Alluvial soil | 0.14 | 0.32 | 0.19 | 53 |
| Any other: — | — | — | — | — |

### C3. Confusion Matrix

Please provide the ACTUAL confusion matrix numbers:

| Actual \ Predicted | Black | Red | Sandy | Clay | Loamy | Total |
|---|---:|---:|---:|---:|---:|---:|
| Black Soil | Not available in current repository | Not available | Not available | Not available | Not available | 116 |
| Red Soil | Not available in current repository | Not available | Not available | Not available | Not available | 105 |
| Sandy Soil | Not applicable (no Sandy class in this CNN dataset) | — | — | — | — | 0 |
| Clay Soil | Not available in current repository | Not available | Not available | Not available | Not available | 65 |
| Loamy Soil | Not applicable (no Loamy class in this CNN dataset) | — | — | — | — | 0 |

### C4. Misclassification Analysis

| # | Question | Your Answer |
|---|---|---|
| C4.1 | Which classes are most confused? | **Black Soil and Clay Soil are most problematic** (very low recall). |
| C4.2 | What are possible reasons? | Class imbalance, inter-class visual similarity, heterogeneous image quality/lighting, and mixed source image conditions. |
| C4.3 | How many total misclassifications? | Approx. **222** (from 339 test samples at 34.51% accuracy). |

---

## SECTION D: GUJARAT LAB DATASET

### D1. Dataset Overview

| # | Question | Your Answer |
|---|---|---|
| D1.1 | Total number of samples in Gujarat dataset? | **120** (documented in project docs; file present at `data/DATA_SET_WITH_CROP_TYPE.xlsx`). |
| D1.2 | Is this YOUR collected data? | **Documented as Gujarat lab/provided data; direct ownership not explicitly stated.** |
| D1.3 | If yes, from which districts/cities? | **Not available in current repository.** |
| D1.4 | Time period of collection? | **Not available in current repository.** |
| D1.5 | If secondary source, provide reference | **Gujarat lab dataset Excel file (`data/DATA_SET_WITH_CROP_TYPE.xlsx`), exact external citation not provided.** |

### D2. Feature Details

| # | Question | Your Answer |
|---|---|---|
| D2.1 | List ALL features/columns in dataset | From documentation: **Soil_Type, N, P, K, pH, Temperature, Humidity, Rainfall, Crop_Type** |
| D2.2 | Units for Nitrogen (N)? (kg/ha, ppm, etc.) | **Not explicitly documented.** |
| D2.3 | Units for Phosphorus (P)? | **Not explicitly documented.** |
| D2.4 | Units for Potassium (K)? | **Not explicitly documented.** |
| D2.5 | pH scale range? (0-14 or other) | **pH conceptually 0–14**; dataset-specific stated range not documented. |
| D2.6 | Temperature units? (°C/°F) | **Likely °C by convention; not explicitly documented.** |
| D2.7 | Humidity units? (%/RH/other) | **Likely %RH by convention; not explicitly documented.** |
| D2.8 | Rainfall units? (mm/cm/inches) | **Likely mm by convention; not explicitly documented.** |

### D3. Statistical Summary for Gujarat Dataset

| Feature | Min | Max | Mean | Median | Std Dev | Count |
|---|---:|---:|---:|---:|---:|---:|
| Nitrogen (N) | Not available in current repository | Not available | Not available | Not available | Not available | Not available |
| Phosphorus (P) | Not available in current repository | Not available | Not available | Not available | Not available | Not available |
| Potassium (K) | Not available in current repository | Not available | Not available | Not available | Not available | Not available |
| pH | Not available in current repository | Not available | Not available | Not available | Not available | Not available |
| Temperature | Not available in current repository | Not available | Not available | Not available | Not available | Not available |
| Humidity | Not available in current repository | Not available | Not available | Not available | Not available | Not available |
| Rainfall | Not available in current repository | Not available | Not available | Not available | Not available | Not available |

### D4. Soil Type Distribution in Gujarat Dataset

| Soil Type | Number of Samples | Percentage |
|---|---:|---:|
| Black Soil | Not available in current repository | Not available |
| Red Soil | Not available in current repository | Not available |
| Sandy Soil | Not available in current repository | Not available |
| Clay Soil | Not available in current repository | Not available |
| Loamy Soil | Not available in current repository | Not available |
| Other: Alluvial/others | Not available in current repository | Not available |

---

## SECTION E: KAGGLE GENERAL DATASET

### E1. Dataset Identification

| # | Question | Your Answer |
|---|---|---|
| E1.1 | Exact Kaggle dataset name? | **Crop Recommendation Dataset** (`Crop_recommendation.csv`) |
| E1.2 | Provide URL | **Not available in current repository.** |
| E1.3 | Total number of samples? | **2200** |
| E1.4 | What geographical regions covered? | **All-India style general agronomic dataset** (exact region metadata not included in file). |
| E1.5 | Time period of data? | **Not available in current repository.** |

### E2. Feature Compatibility

| # | Question | Your Answer |
|---|---|---|
| E2.1 | List ALL features in Kaggle dataset | **N, P, K, temperature, humidity, ph, rainfall, label** |
| E2.2 | Do features match Gujarat dataset exactly? | **Core agronomic features match (N/P/K/pH/temp/humidity/rainfall), but target/extra columns differ.** |
| E2.3 | If mismatch, what are differences? | Gujarat file includes region-specific columns like **Soil_Type, Crop_Type** (per docs), while Kaggle uses **label** as target and no explicit soil-type column. |
| E2.4 | How do you handle missing features? | Code standardizes available columns and uses fallback means/defaults; for Gujarat route uses nearest-row lookup, for Others route uses CatBoost model. |

### E3. Soil Type Distribution in Kaggle Dataset

| Soil Type | Number of Samples | Percentage |
|---|---:|---:|
| Black Soil | Not available (soil type not present in `Crop_recommendation.csv`) | Not available |
| Red Soil | Not available | Not available |
| Sandy Soil | Not available | Not available |
| Clay Soil | Not available | Not available |
| Loamy Soil | Not available | Not available |
| Other: — | — | — |

---

## SECTION F: REGION DECISION MODULE

### F1. Region Input Method

| # | Question | Your Answer |
|---|---|---|
| F1.1 | How is region determined in your system? | **[x] Manual user input** (dropdown) **[ ] GPS [ ] IP geolocation [ ] Other** |
| F1.2 | If GPS, what precision? | **Not applicable.** |
| F1.3 | List all supported regions | Current app code: **Gujarat, Others** |
| F1.4 | What happens if region is "Other" (not Gujarat)? | System uses non-Gujarat path: compute metrics from crop CSV and predict with CatBoost model. |
| F1.5 | Fallback strategy if region not in Kaggle dataset? | Fallback defaults in code return crop defaults (e.g., region fallback to Wheat/Rice when model/data unavailable). |

---

## SECTION G: CROP RECOMMENDATION DATASET & CatBoost

### G1. Crop Dataset Details

| # | Question | Your Answer |
|---|---|---|
| G1.1 | Total number of crop classes? | **22** |
| G1.2 | List ALL crop types | **apple, banana, blackgram, chickpea, coconut, coffee, cotton, grapes, jute, kidneybeans, lentil, maize, mango, mothbeans, mungbean, muskmelon, orange, papaya, pigeonpeas, pomegranate, rice, watermelon** |
| G1.3 | Total number of samples in crop dataset? | **2200** |
| G1.4 | Source of crop dataset? | **Kaggle Crop Recommendation dataset** (`data/Crop_recommendation.csv`) |
| G1.5 | Train/test split for CatBoost? | **80/20 stratified** |
| G1.6 | Number of training samples? | **1760** |
| G1.7 | Number of test samples? | **440** |

### G2. CatBoost Model Details

| # | Question | Your Answer |
|---|---|---|
| G2.1 | Number of trees (T)? (You mentioned 100) | **300** (from trained artifact metadata: `catboost_training.json`) |
| G2.2 | Learning rate? | **0.1** |
| G2.3 | Max depth of trees? | **6** |
| G2.4 | Loss function? | **MultiClass** |
| G2.5 | Other hyperparameters? | **random_state=42, verbose=False** (from training scripts) |

### G3. CatBoost Performance

| # | Question | Your Answer |
|---|---|---|
| G3.1 | Crop recommendation accuracy? | **0.9977272727** (~99.77%) |
| G3.2 | Precision (macro avg)? | **Not explicitly stored as macro in current CSV; weighted precision=0.9978354978** |
| G3.3 | Recall (macro avg)? | **Not explicitly stored as macro in current CSV; weighted recall=0.9977272727** |
| G3.4 | F1-score (macro avg)? | **Not explicitly stored as macro in current CSV; weighted F1=0.9977258514** |
| G3.5 | Provide per-class metrics for crops: | **Not available in current repository (per-class crop classification report not persisted).** |

| Crop Type | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| All 22 crops | Not available in current repository | Not available | Not available | Not available |

### G4. Feature Importance from CatBoost

| Feature | Importance Score | Percentage |
|---|---:|---:|
| Temperature | Not available in current repository | Not available |
| Humidity | Not available in current repository | Not available |
| Nitrogen (N) | Not available in current repository | Not available |
| Rainfall | Not available in current repository | Not available |
| Potassium (K) | Not available in current repository | Not available |
| pH | Not available in current repository | Not available |
| Phosphorus (P) | Not available in current repository | Not available |
| Other: — | — | — |
| TOTAL | 1.0 | 100% |

---

## SECTION H: END-TO-END SYSTEM EVALUATION

### H1. Complete Pipeline Testing

| # | Question | Your Answer |
|---|---|---|
| H1.1 | Number of end-to-end test cases? | **8 scripted combinations** in `tools/test_crop_reco.py` (2 regions × 4 soils). |
| H1.2 | Overall system accuracy? | **Not available in current repository as end-to-end metric.** |
| H1.3 | Average response time per image? | **Not available in current repository.** |
| H1.4 | Deployment platform? (Web/Mobile/Other) | **Desktop app (PyQt) + Web dashboard (Streamlit)** |
| H1.5 | Any field testing done? | **Not available/documented in current repository.** |

---

## SECTION I: GRAD-CAM VISUALIZATIONS

### I1. Explainability

| # | Question | Your Answer |
|---|---|---|
| I1.1 | Did you generate Grad-CAM images? | **Not available in current repository (no Grad-CAM artifacts found).** |
| I1.2 | How many sample images? | **0 documented** |
| I1.3 | Can you share these images? | **Not available.** |
| I1.4 | What do heatmaps reveal about model focus? | **Not available (Grad-CAM not present).** |

---

## SECTION J: COMPARISON WITH BASELINES

### J1. Comparative Analysis

| # | Question | Your Answer |
|---|---|---|
| J1.1 | Did you compare with other models? | **Yes for crop recommendation (LogisticRegression, RandomForest, XGBoost, LightGBM, CatBoost).** |
| J1.2 | If yes, fill comparison table: | See table below. |

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Your CNN | 0.3451 | Not available | Not available | Not available |
| ResNet50 | Not available in current repository | Not available | Not available | Not available |
| VGG16 | Not available in current repository | Not available | Not available | Not available |
| SVM | Not available in current repository | Not available | Not available | Not available |
| Random Forest | 0.9954545455 *(crop ML)* | 0.9956709957 *(weighted)* | 0.9954545455 *(weighted)* | 0.9954517028 *(weighted)* |
| Other: CatBoost | 0.9977272727 *(crop ML)* | 0.9978354978 *(weighted)* | 0.9977272727 *(weighted)* | 0.9977258514 *(weighted)* |

---

## SECTION K: PRACTICAL DEPLOYMENT

### K1. Implementation Details

| # | Question | Your Answer |
|---|---|---|
| K1.1 | What framework? (TensorFlow/PyTorch/Keras) | **TensorFlow + Keras** for CNN; **scikit-learn/CatBoost/XGBoost/LightGBM** for crop ML |
| K1.2 | What programming language? | **Python** |
| K1.3 | Deployment environment? | **Local Windows environment** (PyQt desktop + Streamlit web dashboard) |
| K1.4 | Mobile app developed? | **No mobile app found in current repository.** |
| K1.5 | API developed? | **No dedicated API layer found in current repository.** |
| K1.6 | Is code publicly available? (GitHub link) | **GitHub link not provided in current repository.** |

---

## SECTION L: AUTHOR INFORMATION

### L1. For Correspondence

| # | Question | Your Answer |
|---|---|---|
| L1.1 | Corresponding author email? | **Not available in current repository.** |
| L1.2 | Affiliations complete? | **Not available in current repository.** |
| L1.3 | ORCID IDs available? | **Not available in current repository.** |

---

## 📌 SUMMARY CHECKLIST

| Section | I Can Provide | Need Help With | No Data |
|---|:---:|:---:|:---:|
| A. Soil Image Dataset | ☑ | ☐ | ☐ |
| B. CNN Architecture | ☑ | ☐ | ☐ |
| C. CNN Results | ☑ | ☑ (full confusion matrix numeric cells) | ☐ |
| D. Gujarat Dataset | ☑ | ☑ (full descriptive stats/distribution details) | ☐ |
| E. Kaggle Dataset | ☑ | ☑ (official URL/metadata) | ☐ |
| F. Region Module | ☑ | ☐ | ☐ |
| G. CatBoost Details | ☑ | ☑ (per-class crop metrics + exact feature importance table) | ☐ |
| H. End-to-End Testing | ☑ | ☑ (response-time + field metrics) | ☐ |
| I. Grad-CAM | ☐ | ☐ | ☑ |
| J. Baseline Comparison | ☑ | ☑ (CNN baselines like ResNet/VGG/SVM not present) | ☐ |
| K. Deployment | ☑ | ☐ | ☐ |
