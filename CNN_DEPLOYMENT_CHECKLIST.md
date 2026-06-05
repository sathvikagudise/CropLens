# CNN Retraining - Deployment Checklist

## Pre-Training Checklist

- [ ] Old model removed: `models/cnn_soil_model.h5` ✓ DONE
- [ ] Training script updated: `models/train_cnn.py` ✓ DONE
- [ ] Syntax verified: No compilation errors ✓ DONE
- [ ] Documentation created: `CNN_RETRAINING_GUIDE.md` ✓ DONE
- [ ] Automation scripts created: `retrain_cnn.py`, `retrain_cnn.bat` ✓ DONE
- [ ] Dataset structure verified:
  - [ ] `data/Dataset/Train/` exists with 4 subfolders
  - [ ] `data/Dataset/test/` exists with 4 subfolders
  - [ ] Each subfolder contains soil images (JPG/PNG)

## Training Phase

### Start Training
```bash
# Option 1: Automatic (Recommended)
python retrain_cnn.py

# Option 2: Batch script (Windows)
retrain_cnn.bat

# Option 3: Direct
python models/train_cnn.py
```

### Monitor Progress
- [ ] Training started successfully
- [ ] No import errors (TensorFlow, Keras, etc.)
- [ ] Dataset loaded correctly (class count matches)
- [ ] Epoch training shows decreasing loss
- [ ] Validation accuracy improving
- [ ] Early stopping triggers around epoch 15-25 (expected)

### Expected Logs
```
[INFO] Classes: ['Alluvial soil', 'Black Soil', 'Clay soil', 'Red soil']
[INFO] Number of classes: 4
[INFO] Training samples: XXX
[INFO] Test samples: XXX
[INFO] Loading EfficientNetB0 with ImageNet weights
[INFO] Building EfficientNetB0 model for 4 classes
[INFO] Model built successfully
[INFO] Total parameters: 4,238,956
[INFO] Starting training...
Epoch 1/50 - loss: 1.23 - accuracy: 0.45 - val_loss: 0.98 - val_accuracy: 0.62
...
[SUCCESS] Model saved: models/cnn_soil_model.h5
```

## Post-Training Verification

### Output Files Created
- [ ] `models/cnn_soil_model.h5` (20-25 MB)
- [ ] `models/cnn_class_names.json`
- [ ] `models/cnn_plots/confusion_matrix.png`
- [ ] `models/cnn_plots/training_history.png`

### Quality Checks
- [ ] Model file size > 15 MB (indicates proper training)
- [ ] Training history shows: Loss ↓, Accuracy ↑
- [ ] Confusion matrix has high diagonal values
- [ ] No majority class bias (not always predicting same class)
- [ ] Precision, Recall, F1 > 0.75 for all classes

### Load Test
```bash
python -c "from tensorflow.keras.models import load_model; m=load_model('models/cnn_soil_model.h5'); print('✓ Model loads successfully')"
```
- [ ] No deserialization errors
- [ ] Model info printed correctly
- [ ] Output: ✓ Model loads successfully

## Integration Testing

### Start PyQt App
```bash
python pyqt_app/user_mode_glassmorphism.py
```

- [ ] App launches without errors
- [ ] No CNN load warnings in console
- [ ] Upload image button works
- [ ] Image preview displays correctly

### Test Workflow
1. [ ] Upload soil image
   - CNN should detect soil type
   - Output shows one of: Alluvial soil, Black Soil, Clay soil, Red soil
   
2. [ ] Verify varied predictions
   - Upload 4 different soil images
   - Each should predict different soil type
   - NOT always "Black Soil"
   
3. [ ] Complete full workflow
   - [ ] Upload image
   - [ ] Verify soil type predicted
   - [ ] Select region manually
   - [ ] Click "Generate Metrics"
   - [ ] Verify metrics table populated (7 rows, 3 columns)
   - [ ] Click "Predict Crop"
   - [ ] View crop recommendation
   - [ ] Verify output makes sense for region

### Expected Results
| Step | Expected Outcome |
|------|------------------|
| Upload | Soil type detected (varied per image) |
| Region Select | No auto-change (manual only) |
| Generate Metrics | 7 rows visible (N, P, K, pH, Temp, Humidity, Rainfall) |
| Predict Crop | Recommendation based on soil + region |
| Clear Button | Resets all fields |

## Rollback Plan (If Issues)

### Issue: Model doesn't load
1. Delete: `models/cnn_soil_model.h5`
2. Re-run: `python models/train_cnn.py`
3. If still fails: Check TensorFlow version compatibility

### Issue: Always predicts same class
1. Check confusion matrix in plots
2. Verify training didn't overfit
3. Re-run with reduced BATCH_SIZE (16)

### Issue: PyQt app crashes
1. Check console for error messages
2. Verify model file exists and is valid
3. Update TensorFlow: `pip install tensorflow --upgrade`
4. Restart app

## Performance Metrics to Track

After deployment, monitor:
- [ ] Model accuracy on test set: **Target > 85%**
- [ ] Inference speed: **Target < 200ms per image**
- [ ] Prediction diversity: **All 4 classes used**
- [ ] User satisfaction: Crop recommendations match expectations

## Deployment Checklist Summary

| Phase | Status | Notes |
|-------|--------|-------|
| Pre-Training | ✅ COMPLETE | Old model removed, scripts ready |
| Training | 🔄 IN PROGRESS | Run `python retrain_cnn.py` |
| Verification | ⏳ PENDING | Check outputs after training |
| Testing | ⏳ PENDING | Test PyQt integration |
| Deployment | ⏳ PENDING | Verify with real soil images |

## Sign-Off

- **Prepared by**: AI Assistant  
- **Date Prepared**: 2024-12-19  
- **Training Script Version**: 2.0 (EfficientNetB0)  
- **Status**: Ready for Training  

**Next Action**: Run `python retrain_cnn.py` to begin CNN retraining

---

### Quick Command Reference

```bash
# Start training
python retrain_cnn.py

# Check model loads
python -c "from tensorflow.keras.models import load_model; load_model('models/cnn_soil_model.h5')"

# Run app with new model
python pyqt_app/user_mode_glassmorphism.py

# View training plots
open models/cnn_plots/training_history.png     # macOS
xdg-open models/cnn_plots/training_history.png # Linux
start models/cnn_plots/training_history.png    # Windows
```
