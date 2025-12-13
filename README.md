# 🎓 Prediksi Konsumsi Alkohol dan Performa Akademik Siswa

## 📋 Gambaran Umum Proyek

Proyek penelitian ini bertujuan untuk menganalisis hubungan antara pola konsumsi alkohol dengan performa akademik siswa sekolah menengah di Portugal. Dengan menggunakan teknik *machine learning*, kami memprediksi nilai akhir (regresi) dan mengklasifikasikan siswa ke dalam kategori konsumsi alkohol tinggi/rendah (klasifikasi biner).

## 🎯 Tujuan

1. **Menganalisis** korelasi antara konsumsi alkohol dan performa akademik
2. **Memprediksi** nilai akhir (G3) berdasarkan faktor sosial, gaya hidup, dan kebiasaan belajar
3. **Mengklasifikasikan** siswa ke dalam kategori konsumsi alkohol tinggi vs rendah
4. **Memberikan** rekomendasi berbasis data untuk institusi pendidikan dan orang tua

## 📊 Dataset

**Sumber**: UCI Machine Learning Repository – Student Alcohol Consumption
**Link**: https://www.kaggle.com/datasets/uciml/student-alcohol-consumption

**Dataset**:
- `student-mat.csv`: Performa matematika (395 siswa)
- `student-por.csv`: Performa bahasa Portugis (649 siswa)

**Variabel Penting**:
- **Target (Regresi)**: `G3` - Nilai akhir (skala 0-20)
- **Target (Klasifikasi)**: Keberhasilan Akademik (1 = Lulus/G3 ≥ 10; 0 = Gagal/G3 < 10)
- **Fitur Alkohol**: `Dalc` (konsumsi alkohol hari kerja), `Walc` (konsumsi alkohol akhir pekan)
- **Fitur Prediktor**: Faktor demografi, sosial, keluarga, dan gaya hidup

## 🔍 Insight Analisis Data Eksplorasi (EDA)

### Temuan Utama:
1. **Pola Konsumsi Alkohol**:
   - Konsumsi alkohol akhir pekan umumnya lebih tinggi dibanding hari kerja
   - Mayoritas siswa melaporkan penggunaan alkohol rendah-sedang (skor 1-3 pada skala 1-5)
   - Distribusi miring ke kanan dengan sedikit siswa melaporkan konsumsi tinggi

2. **Korelasi Performa Akademik**:
   - Korelasi positif terkuat dengan G3: `G1` (0.81), `G2` (0.90)
   - Korelasi positif sedang: `studytime` (0.09)
   - Korelasi negatif: `failures` (-0.38), `Walc` (-0.03), `Dalc` (-0.04)
   - Siswa dengan konsumsi alkohol akhir pekan tinggi cenderung memiliki nilai median G3 lebih rendah

### Model Machine Learning yang Diimplementasikan:

#### **Model Regresi (Prediksi G3)**:
- **Random Forest Regressor**: Implementasi kustom dengan 30 pohon, kedalaman maks=8
- **KNN Regressor**: Implementasi kustom dengan k=5 (optimal)
- **Linear Regression**: Model baseline

#### **Model Klasifikasi (Konsumsi Alkohol Tinggi)**:
- **Logistic Regression**: Klasifikasi baseline
- **Decision Tree Classifier**: Untuk pola keputusan yang dapat diinterpretasi
- **Random Forest Classifier**: Untuk akurasi lebih tinggi dan mengurangi overfitting
- **Support Vector Machine (SVM)**: Untuk pemisahan kelas optimal
- **Multi-Layer Perceptron (MLP)**: Implementasi jaringan saraf tiruan

## 📈 Metrik Evaluasi

### **Evaluasi Regresi**:
- **MAE** (Mean Absolute Error): 1.271 (Random Forest), 1.458 (KNN k=5)
- **RMSE** (Root Mean Squared Error): 1.814 (Random Forest), 2.140 (KNN k=5)
- **R² Score**: 0.843 (Random Forest), 0.782 (KNN k=5)

### **Evaluasi Klasifikasi**:
- **Akurasi**: Proporsi prediksi benar terhadap total data
- **Presisi, Recall, F1-Score**: Menilai keseimbangan antara prediksi positif dan negatif
- **Confusion Matrix**: Visualisasi kesalahan dan keberhasilan klasifikasi
- **ROC Curve & AUC**: Mengukur kemampuan model membedakan kelas

## 👥 Anggota Tim
- **Alphantius Vincent** (71230967)
- **Michael Hosea** (71230977)
- **Yohanes Nevan Adventus Wibawa** (71230989)

**Mata Kuliah**: [TI6043] MACHINE LEARNING (GRUP B)
**Dosen Pengampu**: 
- Dr., Ir. Sri Suwarno, M.Eng.
- Gloria Virginia, S.Kom., MAI, Ph.D
- Dr. Phil. Lucia Dwi Krisnawati, SS., M.A.
- Dr. Antonius Rachmat Chrismanto, S.Kom., M.Cs.

