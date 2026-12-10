# Analisis Sentimen dan Pemodelan Topik Ulasan Lawang Sewu (LightGBM + LDA)

Repositori program skripsi **"Analisis Sentimen dan Pemodelan Topik untuk Evaluasi Destinasi Wisata Menggunakan LightGBM dan LDA (Studi Kasus Destinasi Warisan Budaya Lawang Sewu Semarang)"**.

- **Penulis:** Haidar Ali Laudza (NIM 24060123140151), Departemen Informatika, Fakultas Sains dan Matematika, Universitas Diponegoro
- **Pembimbing:** Dr. Eng. Adi Wibowo, S.Si., M.Kom. dan Satriawan Rasyid Purnama, S.Kom., M.Cs.

## Ringkasan

Ulasan Google Maps Lawang Sewu dianotasi oleh lima anotator (positif, netral, negatif). Pipeline pada notebook:

1. Membentuk korpus teks unik dengan label mayoritas dari lima anotator (ambang suara mayoritas).
2. Klasifikasi sentimen: TF-IDF (unigram + bigram) + LightGBM, dengan validasi silang `StratifiedGroupKFold` dan data uji 20%.
3. Pemodelan topik: LDA (gensim), jumlah topik dipilih dari koherensi C_v pada K = 2 sampai 20 dengan lima seed.
4. Memetakan topik dominan tiap ulasan ke sentimennya.

Hasil utama (`results/`): 3.120 ulasan unik berlabel mayoritas (2.236 positif, 487 netral, 397 negatif); akurasi uji 78,53%, Macro-F1 uji 62,27%, Macro-F1 CV 60,43% ± 1,60; LDA terpilih K = 6 (seed 45, C_v rata-rata 0,6762) pada 2.763 dokumen.

## Struktur

```
data/
  LabeledLawangSewu5Annotator.csv   # ulasan + label 5 anotator (A1..A5), pemisah ';'
  unique_labeled_corpus.csv         # korpus unik hasil prapemrosesan + label mayoritas
notebooks/
  lawang-sewu-final-run.ipynb       # pipeline lengkap (prapemrosesan, LightGBM, LDA)
results/
  run_summary.json, run_manifest.json, corpus_summary.json, excluded_ambiguous_groups.json
  klasifikasi/                      # metrik, laporan klasifikasi, prediksi uji, grafik
  lda/                              # koherensi, ringkasan topik-sentimen, topik dominan, grafik
requirements.txt
```

## Cara menjalankan

```bash
pip install -r requirements.txt
jupyter notebook notebooks/lawang-sewu-final-run.ipynb
```

Notebook mendeteksi lingkungan secara otomatis:

- **Kaggle:** unggah dataset dengan slug `labeledlawangsewu`; keluaran ke `/kaggle/working/skripsi_unique_outputs`.
- **Lokal:** notebook membaca berkas dari `D:/KULIAH/SKRIPSI`. Ubah `local_root` pada sel konfigurasi ke folder `data/` repositori ini.

Catatan: sel konfigurasi juga memeriksa berkas `LabeledLawangSewuReviewDataset.xlsx` (pemeriksaan silang label, hasilnya `xlsx_label_match` pada korpus unik). Berkas ini tidak disertakan di repositori; letakkan di folder data yang sama jika ingin menjalankan ulang notebook secara utuh.

Hasil run yang disertakan di `results/` dihasilkan di Kaggle (seed 42, LDA seed 42 sampai 46).

## Format dataset

`LabeledLawangSewu5Annotator.csv` (pemisah `;`): `No`, `Text`, `A1`..`A5` (label tiap anotator: `POSITIF`, `NETRAL`, `NEGATIF`). Berkas ini berisi teks ulasan saja, tanpa nama atau identitas pengulas.

## Sitasi

Laudza, H. A. (2026). *Analisis Sentimen dan Pemodelan Topik untuk Evaluasi Destinasi Wisata Menggunakan LightGBM dan LDA (Studi Kasus Destinasi Warisan Budaya Lawang Sewu Semarang)*. Skripsi, Universitas Diponegoro.
