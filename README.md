# 🚗 Smart Traffic Accident Detection System

> An intelligent system based on motion sensor data (Accelerometer + Gyroscope) for real-time driving behavior classification and accident detection.

---

## 📊 Data Structure

| Column | Unit | Description |
|--------|------|-------------|
| `timestamp` | seconds | Timestamp at 50 Hz sampling rate |
| `ax, ay, az` | m/s² | Accelerometer readings |
| `gx, gy, gz` | rad/s | Gyroscope readings |
| `label` | — | `NORMAL` / `AGGRESSIVE` / `ACCIDENT` |

### Classes and Characteristics

| Class | Data Source | Typical ax Range | Key Feature |
|-------|------------|------------------|-------------|
| **NORMAL** | Kaggle (SLOW class) | ±3 m/s² | Smooth and stable signal |
| **AGGRESSIVE** | Kaggle (AGGRESSIVE) | ±7 m/s² | Sudden peaks, high fluctuation |
| **ACCIDENT** | Kaggle + impact pulse | ±25 m/s² | High G spike + post-impact oscillations |

---

## 🤖 Models Used

### 1. Random Forest
- **Input**: 55+ statistical, time-domain, and frequency-domain features extracted from each 2-second window
- **Expected Accuracy**: ~100% (clear statistical differences between classes)

### 2. CNN-LSTM
- **Architecture**: Conv1D → MaxPool → LSTM → LSTM → Dense(Softmax)
- **Input**: Raw time sequence (100 × 6) after applying StandardScaler
- **Advantage**: Learns temporal crash patterns automatically

---

## 🗂️ Project Structure

```

project/
│
├── 📓 Model_Training.ipynb       ← model training and saving
├── 📓 accident_detection_usage.ipynb ← real-time inference and reporting
│
├── 📄 test.csv                     ← demo file for supervisor (15 mixed windows)
├── 📄 Test_data.csv                ← full test dataset
│
├── 📁 data/
│   └── sensor_data.csv             ← training data (300,000 records)
│
├── 📁 models/
│   ├── accident_lstm.keras         ← CNN-LSTM model
│   ├── lstm_scaler.pkl             ← scaler (required for inference!)
│   ├── accident_rf_model.pkl       ← Random Forest model
│   ├── rf_meta.json                ← shared metadata
│   └── accident_lstm.tflite        ← embedded version
│
└── 📁 dataset from kaggle/
├── train_motion_data.csv
└── test_motion_data.csv

```

---

## 🚀 Execution Flow

2️⃣  Model_Training.ipynb
        ↓
    Produces: models/accident_lstm.keras
              models/lstm_scaler.pkl   
              models/accident_rf_model.pkl
              models/rf_meta.json

3️⃣  accident_detection_usage.ipynb
        ↓
    Reads: test.csv (demo) or Test_data.csv (full)
    Outputs: real-time classification + statistical report + visualizations

---

## ⚠️ Important Technical Note

> **Reason for the issue "everything is classified as accidents":**
>
> The LSTM model requires applying **StandardScaler** before inference.
> If the scaler is skipped, raw acceleration values (e.g., `az ≈ 9.8 m/s²`)
> are interpreted by the model as impact forces.
>
> **Solution**: `lstm_scaler.pkl` is automatically applied in `accident_detection_usage.ipynb`

---

## 📝 Technical Specifications

| Parameter                 | Value                                       |
| ------------------------- | ------------------------------------------- |
| Sampling rate             | 50 Hz                                       |
| Window duration           | 2 seconds (100 samples)                     |
| Window overlap (training) | 50%                                         |
| Training data size        | 300,000 records (1,000 windows × 3 classes) |
| Test data size            | 90,000 records (300 windows × 3 classes)    |
| Split ratio               | 80% training / 20% testing (clean split)    |

