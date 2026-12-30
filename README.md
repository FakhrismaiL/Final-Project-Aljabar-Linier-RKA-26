# Analisis Faktor Keberhasilan Kerja Lulusan Internasional

Final Project Aljabar Linear (N): menganalisis faktor yang berkaitan dengan status pekerjaan dan gaji lulusan internasional, serta peran aljabar linear di balik modelnya.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FakhrismaiL/Final-Project-Aljabar-Linier-RKA-26/blob/main/international_graduates_employment_workbook_fixed.ipynb)

## Kelompok When Yh
| NRP | Nama |
|---|---|
| 5054261012 | Jason Wijaya |
| 5054261016 | Faturrahman Syarif |
| 5054261024 | M. Nadhif Taufik |
| 5054261030 | Fakhri Ismail Rayhannuha |

## Studi Kasus
1. Memprediksi status pekerjaan lulusan.
2. Mengestimasi gaji lulusan yang bekerja.
3. Menganalisis hubungan karakteristik lulusan dengan keberhasilan memperoleh pekerjaan.

## Sumber
- **Dataset:** [International Graduates Employment Dataset](https://www.kaggle.com/datasets/quackquackrp/international-graduates-employment-dataset) oleh quackquackrp (Kaggle). 300.000 baris (299.997 tanpa duplikat), 15 kolom.
- **Notebook:** *International Graduates Employment Workbook* oleh shubhankarmisra (Kaggle), dengan perbaikan di bawah.

## Perbaikan dari Notebook Asli
| Masalah | Perbaikan |
|---|---|
| Prediksi status memakai `Employment_Status_Unemployed` dan `Job_Sector`, yang membocorkan target | Fitur tersebut dihapus sebelum training |
| Prediksi gaji memakai `Salary_BoxCox`, hasil transformasi dari target `Salary` | Kolom tersebut dihapus |
| Sel grafik memanggil variabel yang belum dibuat (`NameError`) | Variabel didefinisikan lebih dulu |

## Alur Notebook
1. Muat data.
2. Bersihkan data: duplikat, *outlier*, *encoding*, dan *scaling*.
3. Pilih fitur (RFE) dan bagi data.
4. Klasifikasi status kerja, regresi gaji, dan analisis faktor.

## Peran Aljabar Linear
| Konsep | Penerapan |
|---|---|
| Matriks dan vektor | Data disusun sebagai matriks fitur X, tiap lulusan satu vektor baris |
| Perkalian matriks | Prediksi regresi linear ŷ = Xβ |
| Norma vektor | Meminimalkan ‖y − Xβ‖² |
| Persamaan normal | β = (XᵀX)⁻¹Xᵀy, jika XᵀX dapat diinvers |
| Norma L1 dan L2 | Regularisasi Lasso dan Ridge |

## Hasil
| Klasifikasi status kerja | Akurasi |
|---|---|
| Logistic Regression | 79,79% |
| Random Forest | 85,72% |
| XGBoost | 85,75% |

| Regresi gaji | R² |
|---|---|
| Linear Regression | 0,914 |
| Random Forest | 0,923 |

Kelompok S2 + bahasa *fluent* + visa *post-study* + magang memiliki tingkat bekerja **92,36%**.

## Keterbatasan
- Hasil menunjukkan hubungan, belum tentu sebab-akibat.
- GPA pada data mencapai 4,92, di atas skala 4,0 yang umum.

## Struktur Repository
```
├── data/
│   └── dataset.csv
├── international_graduates_employment_workbook_fixed.ipynb
└── README.md
```

## Cara Menjalankan
1. Klik tombol **Open In Colab** di atas.
2. Pilih **Runtime → Run all**. Dataset dimuat otomatis dari repository ini.
