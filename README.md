# International Graduates Employment Analysis & Modeling

Proyek akhir ini menganalisis faktor-faktor yang memengaruhi status pekerjaan dan estimasi gaji lulusan internasional menggunakan dataset *International Graduates Employment*.

## Ringkasan Analisis & Model
- **Data Cleaning & EDA:** Penanganan duplikasi, pemeriksaan nilai kosong (terutama `Job_Sector` pada lulusan yang tidak bekerja / *continuing education*), analisis distribusi & *skewness*, serta deteksi *outlier*.
- **Klasifikasi Status Kerja:** Membangun dan mengevaluasi model klasifikasi (seperti Logistic Regression, Random Forest, dan XGBoost) menggunakan *feature selection*, *cross-validation*, *tuning*, serta metrik ROC-AUC.
- **Estimasi Gaji:** Melatih model regresi pada lulusan yang bekerja untuk memprediksi `Salary` serta menganalisis residual dan signifikansi fitur.
- **Analisis Sosiodemografis & Fitur:** Membandingkan tingkat pekerjaan berdasarkan tingkat pendidikan, bidang studi, kemampuan bahasa, jenis visa, peringkat universitas, wilayah studi, IPK, dan pengalaman magang.

## Struktur Repository
- `data/dataset.csv` — Dataset yang dianalisis.
- `international_graduates_employment_workbook_fixed.ipynb` — Notebook yang telah dianalisis + diperbaiki.
- `README.md` — Penjelasan pemakaian repository.

## Cara Menjalankan
1. Buka Google Collab, **Select File > Open Notebook > GitHub**.
2. Paste `https://github.com/FakhrismaiL/Final-Project-Aljabar-Linier-RKA-26`
3. Select Notebook dan Run
