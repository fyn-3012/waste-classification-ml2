# Klasifikasi Sampah Organik dan Anorganik dengan CNN dan Transfer Learning

Final Project Pembelajaran Mesin 2 — Alfian Reggy Wicahyanto (452024611035), Teknik Informatika.

Repository ini berisi kode, hasil eksperimen, dan paper untuk penelitian klasifikasi citra
sampah organik vs. anorganik (recyclable) menggunakan tiga konfigurasi model:

- **E1** — CNN baseline (dilatih dari awal, tanpa augmentasi)
- **E2** — CNN baseline yang sama + data augmentation
- **E3** — Transfer learning dengan EfficientNetB0 (feature extraction + fine-tuning)

## Dataset

[Waste Classification Data](https://www.kaggle.com/datasets/techsash/waste-classification-data)
(Sashaank Sekar, Kaggle) — 25.077 gambar, 2 kelas (Organic, Recyclable).

## Ringkasan Hasil

| Eksperimen | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| E1 — Baseline | 0.908 | 0.924 | 0.862 | 0.892 |
| E2 — Baseline + Augmentasi | 0.879 | 0.919 | 0.798 | 0.854 |
| E3 — Transfer Learning (EfficientNetB0) | 0.889 | 0.965 | 0.776 | 0.860 |

Baseline sederhana (E1) mencapai accuracy dan F1 tertinggi pada test set, mengungguli
konfigurasi augmentasi maupun transfer learning — temuan yang dibahas lebih detail di
paper. Pola lain yang konsisten di ketiga model: kelas *Recyclable* jauh lebih sering
salah diklasifikasikan sebagai *Organic* dibanding sebaliknya.

## Struktur Repository

```
.
├── notebooks/
│   └── waste_classification_full.ipynb   # EDA, preprocessing, training E1/E2/E3, evaluasi
├── paper/
│   ├── paper.tex                          # source LaTeX (format IEEE Conference)
│   └── paper.pdf                          # paper hasil compile
├── results/
│   ├── 01_jumlah_data_per_kelas.csv
│   ├── 02_distribusi_kelas.png
│   ├── 03_rasio_kelas.txt
│   ├── 04_contoh_gambar_per_kelas.png
│   ├── 05_statistik_ukuran_gambar.csv
│   ├── 06_sebaran_ukuran_gambar.png
│   ├── 07_history_E1.png / .json
│   ├── 08_history_E2.png / .json
│   ├── 09_history_E3_feature_extraction.png / .json
│   ├── 10_history_E3_finetuning.png / .json
│   ├── 11_perbandingan_eksperimen.csv
│   ├── 12_confusion_matrix.png
│   ├── 13_error_analysis.png
│   └── 14_ringkasan_error_analysis.txt
└── README.md
```

## Cara Menjalankan Ulang

1. Buka `notebooks/waste_classification_full.ipynb` di [Google Colab](https://colab.research.google.com/).
2. Aktifkan GPU (Runtime > Change runtime type > GPU).
3. Siapkan `kaggle.json` (Kaggle → Account → Create New API Token), lalu jalankan cell
   download dataset di bagian **## 2. Download Dataset**.
4. Runtime > Run all. Semua tabel dan grafik di folder `results/` otomatis dihasilkan
   ulang ke folder `hasil_eksperimen/` dan bisa didownload sebagai zip di cell terakhir.

## Paper

Paper lengkap (format IEEE Conference, Bahasa Indonesia) ada di [`paper/paper.pdf`](paper/paper.pdf).
