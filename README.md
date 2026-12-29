# Final Project Aljabar Linear: Prediksi Nilai Ujian Mahasiswa

Proyek ini menganalisis hubungan kebiasaan belajar dengan nilai ujian mahasiswa, memprediksi nilai dengan regresi linear (bentuk matriks), dan mencari alokasi waktu optimal dengan program linear.

Kelompok 10 - Hayolo Deadline:
- Bulan Septina Fatimahtul Azzahro (5054261011)
- Himmah Muqowamatul Islamiyah (5054261011)
- Zahra Ahsanu Amala (5054261031)

Dosen pengampu: Bu Siska Arifiani

## Dataset

File `student_dataset_10000_rows.csv` berisi 10.000 baris dan 8 kolom, tanpa data kosong.

Sumber: From Source Code Kaggle [https://www.kaggle.com/datasets/shambhurajejagadale/student-performance-prediction-dataset]

| Kolom | Keterangan |
|---|---|
| `study_hours` | Jam belajar |
| `attendance` | Kehadiran (%) |
| `sleep_hours` | Jam tidur |
| `internet_usage` | Jam penggunaan internet |
| `assignments_completed` | Jumlah tugas yang diselesaikan |
| `previous_score` | Nilai sebelumnya |
| `exam_score` | Nilai ujian (target) |
| `placement_status` | Status Placed / Not Placed |

## Isi Analisis

1. Eksplorasi data: statistik ringkas, histogram, scatter plot, dan korelasi.
2. Model awal (baseline) menggunakan pipeline scikit-learn.
3. Regresi linear manual dengan persamaan normal β = (XᵀX)⁻¹XᵀY, lalu dibandingkan dengan scikit-learn.
4. Evaluasi model (MAE, RMSE, R²), pemeriksaan multikolinearitas (VIF), residual, dan dampak nilai yang terpotong di 100.
5. Optimasi jam belajar, tidur, dan internet dengan `scipy.optimize.linprog`.

## Hasil Utama

- Hasil perhitungan matriks manual sama dengan scikit-learn.
- Model final (tanpa `placement_status`), pada data uji: **MAE 6,917**, **RMSE 8,793**, **R² 0,663**.
- Model awal memperoleh R² 0,818, tetapi angka ini tidak dipakai karena `placement_status` membocorkan informasi nilai ujian (Placed bernilai minimal 70, Not Placed maksimal 70).
- `study_hours` adalah faktor yang paling berkaitan dengan nilai ujian (korelasi 0,56).
- Semua VIF sekitar 1,0, sehingga tidak ada masalah multikolinearitas.
- Sebanyak 35,2% mahasiswa bernilai tepat 100. Batas atas ini memengaruhi koefisien model.
- Alokasi optimal: belajar 8 jam, tidur 7 jam, internet 1 jam (prediksi nilai 96,65, dengan fitur lain pada nilai rata-rata).

Batasan optimasi: total ketiga aktivitas maksimal 16 jam, belajar 1–11 jam, tidur 7–9 jam, internet 1–11 jam.

## Struktur Repository

```
.
├── README.md
├── data/
│   └── student_dataset_10000_rows.csv
└── notebooks/
    └── Final_Project_Aljabar_Linear.ipynb
```

## Cara Menjalankan

### Google Colab

1. Buka [Google Colab](https://colab.research.google.com), lalu unggah `notebooks/Final_Project_Aljabar_Linear.ipynb`.
2. Buka panel **Files** di kiri, lalu unggah `data/student_dataset_10000_rows.csv` ke folder `/content`.
3. Pilih **Runtime > Run all**.

### Komputer Lokal

1. Pasang library:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn scipy notebook
   ```
2. Di notebook, ganti path dataset menjadi `../data/student_dataset_10000_rows.csv`.
3. Jalankan `jupyter notebook`, buka file di folder `notebooks`, lalu jalankan semua sel.
