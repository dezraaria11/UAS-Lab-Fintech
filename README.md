# Dashboard Prediksi Nasabah Bank yang Berhenti (Customer Churn)

Proyek Ujian Akhir Semester Mata Kuliah Lab Fintech, disusun oleh **Muhammad Dezra Aria (NIM 12010223140038)**, kelas Lab. Fintech.
Program Studi Bisnis Digital, Fakultas Ekonomika dan Bisnis, Universitas Diponegoro.

Dashboard interaktif berbasis **Gradio** untuk memprediksi apakah seorang nasabah bank akan **menutup rekening (churn)** atau tetap. Metode utama adalah **K-Nearest Neighbors (KNN)**: nasabah baru dibandingkan dengan 17 nasabah lama yang paling mirip, lalu diprediksi mengikuti suara mayoritas.

- **Jalankan di Google Colab (demo):** https://colab.research.google.com/github/dezraaria11/UAS-Lab-Fintech/blob/main/dashboard_churn_knn.ipynb
- **Laporan lengkap:** [`laporan/Laporan_UAS_Lab_Fintech_Muhammad_Dezra_Aria.pdf`](laporan/Laporan_UAS_Lab_Fintech_Muhammad_Dezra_Aria.pdf)

![Tampilan dashboard](gambar/03_prediksi_satu.png)

## Isi repositori

| Berkas / folder | Keterangan |
|---|---|
| `dashboard_churn_knn.ipynb` | Notebook utama: memuat data, pra-pemrosesan, pelatihan KNN, evaluasi, pembanding, dashboard Gradio |
| `Churn_Modelling.csv` | Dataset Bank Customer Churn, 10.000 nasabah |
| `contoh_nasabah.csv` | 20 nasabah dari data uji, contoh berkas untuk tab *Prediksi Banyak Nasabah* |
| `requirements.txt` | Daftar library untuk menjalankan secara lokal |
| `gambar/` | Screenshot tiap tab dashboard, diagram alur kerja, dan diagram arsitektur |
| `laporan/` | Laporan UAS (PDF dan DOCX) |

## Cara menjalankan

**Google Colab (disarankan)**
1. Buka tautan Colab di atas.
2. Pilih **Runtime → Run all**. Data diunduh otomatis dari repositori ini.
3. Dashboard muncul di bawah sel terakhir, beserta tautan publik `*.gradio.live` jika berhasil dibuat.

**Komputer lokal**
```bash
git clone https://github.com/dezraaria11/UAS-Lab-Fintech.git
cd UAS-Lab-Fintech
pip install -r requirements.txt jupyter
jupyter notebook dashboard_churn_knn.ipynb
```
Dashboard terbuka di http://127.0.0.1:7860.

## Data dan metode

- **Data:** dataset publik *Bank Customer Churn* (`Churn_Modelling.csv`), 10.000 nasabah bank di Prancis, Jerman, dan Spanyol; 2.037 nasabah (20,4%) menutup rekening. Dataset ini berasal dari materi kursus *Deep Learning A–Z* dan tersedia di [Kaggle](https://www.kaggle.com/datasets/filippoo/deep-learning-az-ann).
- **Fitur (6):** usia, jenis kelamin, negara, saldo, jumlah produk bank, nasabah aktif. Skor kredit, gaji, lama menjadi nasabah, dan kepemilikan kartu kredit tidak dipakai karena hampir tidak membedakan nasabah berhenti.
- **Pra-pemrosesan:** buang kolom identitas, encoding jenis kelamin dan one-hot encoding negara, standardisasi (StandardScaler).
- **Pembagian data:** 80% latih (8.000) dan 20% uji (2.000), stratified. Nilai K dipilih dengan 5-fold cross validation → **K = 17**.

## Hasil pada data uji

| Model | Akurasi | Presisi | Recall | F1-score |
|---|---|---|---|---|
| KNN (K = 17) – metode utama | 86,0% | 75,4% | 45,9% | 57,1% |
| Random Forest (100 pohon) | 84,0% | 63,5% | 50,4% | 56,2% |
| Logistic Regression | 81,0% | 60,9% | 19,2% | 29,2% |
| Pembanding: tebak semua 'tetap' | 79,7% | 0,0% | 0,0% | 0,0% |

Faktor yang paling membedakan nasabah berhenti adalah **jumlah produk bank** (2 produk: 7,6% berhenti; 4 produk: 100%) dan **usia** (18–30 tahun: 7,5%; 51–60 tahun: 56,2%).

## Tampilan dashboard

| Tentang | Eksplorasi Data |
|---|---|
| ![](gambar/01_tentang.png) | ![](gambar/02_eksplorasi.png) |
| **Prediksi Banyak Nasabah (CSV)** | **Kinerja Model** |
| ![](gambar/04_prediksi_csv.png) | ![](gambar/05_kinerja.png) |

![Arsitektur sistem](gambar/arsitektur_sistem.png)

> Proyek ini dibuat untuk keperluan akademik. Prediksi model merupakan alat bantu, bukan keputusan akhir.
