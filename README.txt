# 📊 Maternal Health Risk Prediction

## 📖 Deskripsi Proyek

Proyek ini bertujuan untuk memprediksi tingkat risiko kesehatan ibu hamil berdasarkan data klinis menggunakan metode **Machine Learning**. Dataset yang digunakan adalah **Maternal Health Risk Data Set** yang berisi informasi mengenai parameter kesehatan ibu hamil dan tingkat risiko yang terkait.

---

## 🎯 Tujuan

- Menganalisis faktor-faktor yang mempengaruhi risiko kehamilan
- Membangun model prediksi risiko (low, mid, high)
- Membandingkan performa model **Logistic Regression** dan **Random Forest**

---

## 📁 Dataset

**Sumber:** Maternal Health Risk Data Set

**Jumlah sampel:** 1.014 (setelah preprocessing)  
**Jumlah fitur:** 6 fitur numerik + 1 target

### Fitur:

| Fitur | Deskripsi |
|-------|-----------|
| `Age` | Usia ibu |
| `SystolicBP` | Tekanan darah sistolik |
| `DiastolicBP` | Tekanan darah diastolik |
| `BS` | Kadar gula darah (Blood Sugar) |
| `BodyTemp (F)` | Suhu tubuh dalam Fahrenheit |
| `HeartRate` | Denyut jantung per menit |
| `RiskLevel` | Tingkat risiko: *low risk*, *mid risk*, *high risk* |

---

## 🧹 Preprocessing

- **Penghapusan duplikat** (562 data duplikat dihapus)
- **Capping outlier** menggunakan metode IQR
- **Encoding target** dengan ordinal encoding:
  - `low risk` → 0
  - `mid risk` → 1
  - `high risk` → 2
- **Penghapusan fitur berkorelasi tinggi** (multikolinearitas) menggunakan VIF > 10
- **Normalisasi fitur** menggunakan `StandardScaler`

---

## 📊 Exploratory Data Analysis (EDA)

- Distribusi target tidak seimbang:
  - *low risk*: 51.8%
  - *high risk*: 24.8%
  - *mid risk*: 23.5%
- Fitur `BS` memiliki outlier terbanyak (15.7%)
- Fitur `BodyTemp (F)` dihapus karena tidak berkorelasi dengan target
- Uji normalitas (D'Agostino) menunjukkan semua fitur **tidak berdistribusi normal**

### Korelasi dengan Target (Kendall's Tau)

| Fitur | Korelasi |
|-------|----------|
| `BS` | 0.49 |
| `Age` | 0.31 |
| `SystolicBP` | 0.25 |
| `DiastolicBP` | 0.22 |
| `HeartRate` | 0.11 |

---

## 🧩 Struktur Pembangunan Model

Pembangunan model dilakukan dengan alur sebagai berikut:

1. **Split Data**  
   Data dibagi menjadi **training set (70%)** dan **test set (30%)** menggunakan `train_test_split` dengan `random_state=42` untuk reproduksibilitas.

2. **Feature Scaling**  
   Karena fitur numerik memiliki skala yang berbeda (misal: Age 10–70, HeartRate 7–90), dilakukan **standardisasi** menggunakan `StandardScaler` agar model berbasis jarak (seperti Logistic Regression) bekerja lebih optimal.

3. **Model Baseline (Logistic Regression)**  
   - Algoritma: `LogisticRegression` dengan `max_iter=1000` dan `class_weight='balanced'` untuk menangani ketidakseimbangan kelas.  
   - Tujuan: memberikan performa dasar sebagai pembanding.

4. **Model Lanjutan (Random Forest)**  
   - Algoritma: `RandomForestClassifier` dengan `class_weight='balanced'`.  
   - Keunggulan: mampu menangani hubungan non-linear dan interaksi antar fitur tanpa perlu scaling.

5. **Hyperparameter Tuning (GridSearchCV)**  
   - Dilakukan **hanya pada Random Forest** untuk mencari kombinasi parameter terbaik.  
   - Parameter yang diuji:
     - `n_estimators`: [100, 200, 300]
     - `max_features`: ['sqrt', 'log2']
     - `max_depth`: [None, 10, 20]
     - `min_samples_leaf`: [1, 2, 4]
   - Metrik evaluasi: **F1-weighted** (karena ketidakseimbangan kelas).
   - Cross-validation: **5-fold**.
   - Hasil terbaik digunakan sebagai model final.

6. **Evaluasi Model**  
   - Metrik: **akurasi**, **classification report** (precision, recall, f1-score), dan **confusion matrix**.  
   - Perbandingan performa antar model dilakukan untuk memilih model terbaik.

---

## 🤖 Model yang Digunakan

### 1. Logistic Regression
- **Akurasi:** ~73%
- **F1-score (high risk):** 0.78
- **F1-score (mid risk):** 0.27 (rendah)

### 2. Random Forest (Default)
- **Akurasi:** ~75%
- **F1-score (high risk):** 0.82
- **F1-score (mid risk):** 0.42

### 3. Random Forest (Hyperparameter Tuning dengan GridSearchCV)
- **Parameter terbaik:**
  - `max_depth`: 10
  - `max_features`: 'sqrt'
  - `min_samples_leaf`: 2
  - `n_estimators`: 200
- **Akurasi:** 78%
- **F1-score (high risk):** 0.84
- **F1-score (mid risk):** 0.46

---

## 📈 Hasil Evaluasi

| Model | Akurasi | F1 (high) | F1 (mid) |
|-------|---------|-----------|----------|
| Logistic Regression | 73% | 0.78 | 0.27 |
| Random Forest (default) | 75% | 0.82 | 0.42 |
| Random Forest (tuned) | 78% | 0.84 | 0.46 |

---

## 🧠 Kesimpulan

- **Fitur paling berpengaruh** terhadap risiko tinggi adalah **kadar gula darah (BS)**.
- Model **Random Forest dengan tuning** memberikan performa terbaik secara keseluruhan.
- Tantangan utama: **membedakan antara low risk dan mid risk** karena perbedaan data yang tipis.
- Model ini sudah cukup baik untuk memprediksi **risiko tinggi**, tetapi masih perlu perbaikan untuk kelas *mid risk*.

---

## 🛠️ Teknologi yang Digunakan

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- SciPy
- Statsmodels