# Analisis Perbandingan Prediksi Inflasi Bulanan Indonesia Menggunakan Backpropagation dan LSTM Berbasis Seleksi Fitur Random Forest

## Deskripsi
Berisi dan memuat kode eksperimen untuk meramalkan laju inflasi bulanan (Month-on-Month / M-to-M) umum di Indonesia menggunakan pembentukan 16 fitur historis (lag dan indikator musiman) dari komponen inflasi. Penelitian ini juga menguji seleksi fitur berbasis Random Forest Feature Importance (memilih 8 fitur paling berpengaruh) serta membandingkan akurasi peramalan (MAE dan RMSE) dan proyeksi 6 bulan ke depan antara model Hybrid Random Forest - Backpropagation, Hybrid Random Forest - LSTM, model tunggal (Backpropagation, LSTM, Random Forest), serta model baseline (Naive Model dan Linear Regression).

## Dataset
Dataset yang digunakan merupakan data sekunder deret waktu bulanan resmi dari Badan Pusat Statistik (BPS) rentang Januari 2009 – September 2026 yang terdiri dari 4 komponen inflasi (M-to-M):
- Sumber Data: Badan Pusat Statistik (BPS) Indonesia
- Komponen Variabel:
  - Inflasi Umum (target peramalan periode $t$, serta fitur umum_lag_1 s.d. umum_lag_6)
  - Inflasi Inti (inti_lag_1 s.d. inti_lag_3)
  - Inflasi Harga Diatur Pemerintah (harga_lag_1 s.d. harga_lag_3)
  - Inflasi Komponen Bergejolak (bergejolak_lag_1 s.d. bergejolak_lag_3)
  - Indikator Musiman (month 1–12)

## Panduan Menjalankan
1. Siapkan Dataset<br>
   Pastikan file dataset inflasi bulanan dari BPS (format .xlsx) telah tersedia di dalam direktori proyek.

2. Install Library<br>
   Pastikan seluruh pustaka Python yang diperlukan sudah terpasang:
   ```bash
   pip install numpy pandas scikit-learn tensorflow openpyxl matplotlib seaborn
