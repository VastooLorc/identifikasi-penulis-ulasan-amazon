# Identifikasi Penulis Ulasan Amazon

Proyek mata kuliah **Pembelajaran Mesin** (Universitas Negeri Surabaya, 2026).
Judul lengkap: *Identifikasi Penulis Ulasan Amazon pada Data Multiclass Berdimensi Tinggi Menggunakan Feature Selection, SVM, Logistic Regression, dan Random Forest*.

Sistem ini menebak penulis sebuah ulasan hanya dari gaya bahasanya (stylometry), tanpa informasi profil akun.

## Dataset
UCI [Amazon Commerce Reviews](https://archive.ics.uci.edu/dataset/215/amazon+commerce+reviews+set) (Liu, 2011, CC BY 4.0): 1500 ulasan, 50 penulis, 30 ulasan per penulis, 10.000 fitur.
File `Amazon_initial_50_30_10000.arff` **tidak disertakan** di repositori ini. Unduh dari UCI lalu sesuaikan variabel `FILE_DATA` di notebook.

## Alur
Load data → Eksplorasi → Pra-pemrosesan (buang fitur duplikat, normalisasi L2) → Split 80:20 (stratify) → Seleksi fitur ANOVA F-test (k = 2000) → Validasi silang 5-fold → Pengujian + confusion matrix → Hasil akhir.

## Hasil (data uji, 300 ulasan)
| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| SVM (linear) | 0,8233 | 0,8536 | 0,8233 | 0,8216 |
| **Logistic Regression** | **0,8467** | **0,8667** | **0,8467** | **0,8439** |
| Random Forest | 0,7700 | 0,7800 | 0,7700 | 0,7586 |

Model terbaik (dipilih dari F1 validasi silang): Logistic Regression.

## Struktur
```
notebook/   Project_ML_Identifikasi_Penulis.ipynb
laporan/    Laporan kemajuan dan laporan akhir (PDF dan DOCX)
gambar/     Grafik hasil
requirements.txt
```

## Cara menjalankan
```bash
pip install -r requirements.txt
jupyter notebook notebook/Project_ML_Identifikasi_Penulis.ipynb
```
Atau buka di Google Colab, unggah file ARFF, lalu jalankan semua sel.

## Anggota
- Raditya Permana Putra (25032014093)
- Ruslan Hafidz Al Izzuddin (25032014008)

Dosen pengampu: Riskyana Dewi Intan Puspitasari, M.Kom.
