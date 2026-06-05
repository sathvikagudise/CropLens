# CNN Retraining Guide - Improved EfficientNetB0 Model

## Overview

The old CNN model (`cnn_soil_model.h5`) had a **deserialization error** due to incompatible `batch_shape` configuration in the saved model's InputLayer. This document guides you through retraining with an improved, production-ready model.

## What Changed

### Old Model (MobileNetV2)
- **Architecture**: MobileNetV2 transfer learning (lightweight but limited accuracy)
- **Issue**: InputLayer saved with `batch_shape=[None, 224, 224, 3]` → incompatible with modern TensorFlow
- **Impact**: Model failed to load in the PyQt app; heuristic fallback active

### New Model (EfficientNetB0)
- **Architecture**: EfficientNetB0 transfer learning (better accuracy, more robust)
- **Key Feature**: Input layer defined as `keras.Input(shape=(224, 224, 3))` → no batch_shape issue
- **Improvements**:
  - Better feature extraction for soil type classification
  - Data augmentation (rotation, zoom, brightness, shear)
  - Proper preprocessing with EfficientNet-specific normalization
  - Dropout + BatchNormalization for robustness
  - ReduceLROnPlateau callback for learning rate scheduling
  - Early stopping with patience=5 to prevent overfitting

## File Changes

### Modified Files
1. **`models/train_cnn.py`** - Completely rewritten with:
   - EfficientNetB0 base model instead of MobileNetV2
   - Proper Input layer configuration (shape, not batch_shape)
   - Enhanced data augmentation pipeline
   - Better model architecture with dense layers
   - Comprehensive evaluation and visualization

2. **`models/train_cnn_improved.py`** - Alternative improved training script (same as updated train_cnn.py)

### Removed Files
- **`models/cnn_soil_model.h5`** - Old broken model (deleted)

## Training Instructions

### Prerequisites

```bash
# Ensure your Python environment has required packages
pip install tensorflow keras numpy pandas opencv-python scikit-learn matplotlib seaborn
```

### Dataset Structure

The training script expects images organized as:

```
data/Dataset/
├── Train/
│   ├── Alluvial soil/
│   ├── Black Soil/
│   ├── Clay soil/
│   └── Red soil/
└── test/
    ├── Alluvial soil/
    ├── Black Soil/
    ├── Clay soil/
    └── Red soil/
```

Each folder should contain soil images (JPG/PNG) for that class.

### Run Training

```bash
cd c:\Users\hp\Desktop\project

# Run the improved CNN training
python models/train_cnn.py
```

**Expected Output:**
- Training progress with epoch-by-epoch accuracy/loss
- Early stopping when validation accuracy plateaus
- Confusion matrix and classification report
- Training history plots
- **New model saved**: `models/cnn_soil_model.h5`
- **Class names saved**: `models/cnn_class_names.json`

### Training Time

- **Typical Duration**: 5-15 minutes (GPU) or 20-45 minutes (CPU)
- **Epochs**: Up to 50 (with early stopping, typically 15-25)
- **Batch Size**: 32
- **Image Size**: 224×224

## Configuration Options

Edit the configuration section in `models/train_cnn.py` to customize:

```python
IMG_HEIGHT = 224      # Image height
IMG_WIDTH = 224       # Image width
BATCH_SIZE = 32       # Batch size (reduce if out of memory)
EPOCHS = 50           # Maximum epochs
```

## Model Architecture Summary

```
EfficientNetB0 (ImageNet pretrained, frozen)
    ↓
GlobalAveragePooling2D
    ↓
Dropout(0.3) → Dense(256, relu) → BatchNorm → Dropout(0.3)
    ↓
Dense(128, relu) → BatchNorm → Dropout(0.2)
    ↓
Dense(4, softmax)  [Output: 4 soil classes]
```

**Total Parameters**: ~4.3M (mostly in EfficientNetB0)

## Data Augmentation

Applied to training data only:
- Rotation: ±20°
- Width/Height shift: ±20%
- Shear: ±20%
- Zoom: ±20%
- Horizontal/Vertical flip
- Brightness: ±20%

## Callbacks

1. **EarlyStopping**: Stops training if validation accuracy doesn't improve for 5 epochs
2. **ReduceLROnPlateau**: Reduces learning rate by 50% if validation accuracy plateaus for 2 epochs

## Expected Performance

- **Training Time**: 10-25 minutes (CPU)
- **Accuracy**: 85-95% (depends on image quality/dataset size)
- **Model Size**: ~20-25 MB

## Output Files

After training completes:

```
models/
├── cnn_soil_model.h5                    [NEW trained model]
├── cnn_class_names.json                 [Class names mapping]
└── cnn_plots/
    ├── confusion_matrix.png
    ├── training_history.png
    └── [other evaluation plots]
```

## Integration with PyQt App

Once training is complete:

1. **Verify Model Loads**:
   ```python
   from tensorflow.keras.models import load_model
   model = load_model('models/cnn_soil_model.h5')
   print("✓ Model loaded successfully")
   ```

2. **Run the App**:
   ```bash
   python pyqt_app/user_mode_glassmorphism.py
   ```

3. **Test Workflow**:
   - Upload a soil image
   - Region should NOT auto-select (manual selection required)
   - Click "Generate Metrics"
   - Click "Predict Crop"
   - Verify CNN predicts varied soil types (not always "Black Soil")

## Troubleshooting

### Issue: "No module named 'tensorflow'"
**Solution**: 
```bash
pip install tensorflow --upgrade
```

### Issue: "Expected data at 'data/Dataset/Train' and 'data/Dataset/test'"
**Solution**: 
- Ensure soil image folders exist in `data/Dataset/Train/` and `data/Dataset/test/`
- Each should have subfolders: `Alluvial soil/`, `Black Soil/`, `Clay soil/`, `Red soil/`

### Issue: Out of Memory (OOM) during training
**Solution**: 
- Reduce `BATCH_SIZE` from 32 to 16 in the config
- Reduce `IMG_HEIGHT` and `IMG_WIDTH` from 224 to 192

### Issue: Model still fails to load in app
**Solution**: 
- Verify new model is at `models/cnn_soil_model.h5`
- Check that old broken H5 is completely deleted
- Restart the app and re-run

## Quality Assurance

After training:

1. **Check Confusion Matrix**: Should show high diagonal values (correct predictions)
2. **Check Training History**: Loss should decrease, accuracy should increase
3. **Check Classification Report**: Precision, recall, F1 score should be >0.80 for all classes
4. **Test with Sample Images**: Vary soil images to ensure diverse predictions

## Next Steps

1. ✅ Run `python models/train_cnn.py` to train the new model
2. ✅ Verify plots in `models/cnn_plots/` look good
3. ✅ Run PyQt app and test with various soil images
4. ✅ Confirm CNN predicts different soil types (not all "Black Soil")
5. ✅ Deploy with confidence!

---

**Note**: The new model uses proper Keras/TensorFlow conventions and will load without errors. If you encounter any issues, check the troubleshooting section or review the dataset structure.
