# 🫀 ECG Heartbeat Classification using Machine Learning

## 📌 Introduction

This project applies Machine Learning techniques to classify heartbeats from ECG (Electrocardiogram) signals using the MIT-BIH Arrhythmia Dataset.

The system builds a complete pipeline from raw signal processing → feature extraction → model training → evaluation → visualization.

---

## 🎯 Objectives

* Preprocess ECG signals and remove noise
* Extract meaningful features from ECG signals
* Apply Machine Learning models for classification
* Compare performance of different models
* Build a simple UI for visualization and interaction

---

## 📂 Dataset

* MIT-BIH Arrhythmia Database
* 48 ECG recordings
* Sampling frequency: 360 Hz

### Classes (AAMI Standard)

* **N**: Normal beat
* **S**: Supraventricular beat
* **V**: Ventricular beat
* **F**: Fusion beat
* **Q**: Unknown beat

---

## ⚙️ System Pipeline

### 1. Signal Preprocessing

* High-pass filter (0.5 Hz) → remove baseline wander
* Notch filter (50 Hz) → remove power-line noise
* Low-pass filter (45 Hz) → remove muscle noise
* Z-score normalization

---

### 2. Feature Extraction

* QRS features:

  * Amplitude
  * Width
* RR interval features:

  * RR previous
  * RR next
* Wavelet features:

  * DWT (db6, level 4)
  * Energy, Mean, Std

---

### 3. Feature Selection

* Random Forest Feature Importance
* Select Top-K most important features

---

### 4. Models Used

* K-Nearest Neighbors (KNN)
* Logistic Regression
* Support Vector Machine (SVM)
* Random Forest
* XGBoost

---

## 📊 Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

---

## 🖥️ User Interface

The system includes a UI for:

* ECG signal visualization
* Feature extraction display
* Model training & evaluation results

---

## 🛠️ Technologies Used

* Python
* NumPy, Pandas
* SciPy
* WFDB
* Scikit-learn
* PyWavelets
* Matplotlib
* cuML (optional - GPU acceleration)

---

## 📦 Installation

### 1. Clone repository

```bash
git clone <your-repo-link>
cd your-project
```

### 2. Create virtual environment (recommended)

```bash
python -m venv venv
```

Activate environment:

```bash
# Windows
venv\Scripts\activate

# MacOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 📁 Project Structure

```
├── data/
├── preprocessing/
├── feature_extraction/
├── models/
├── evaluation/
├── ui/
├── features_X.csv
├── features_y.csv
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run

### 1. Preprocessing

```bash
python preprocessing.py
```

### 2. Feature Extraction

```bash
python feature_extraction.py
```

### 3. Train Models

```bash
python train_model.py
```

---

## 📈 Results

The project compares multiple ML models to determine the best performance for ECG classification.

Expected:

* Random Forest performs well due to feature importance handling
* SVM performs well on structured features
* KNN is simple but sensitive to noise

---

## 🔮 Future Work

* Apply Deep Learning (CNN, LSTM)
* Improve real-time ECG processing
* Deploy as a web application
* Integrate with healthcare systems

---

## ⭐ Highlights

* Built full ML pipeline from raw ECG signals
* Applied signal processing + machine learning
* Handled imbalanced dataset
* Feature engineering + selection

---

## 📚 References

* MIT-BIH Arrhythmia Database (PhysioNet)
* Biomedical Signal Processing (Najarian & Splinter)
