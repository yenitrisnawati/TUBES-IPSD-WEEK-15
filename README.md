# Studi Kasus: Implementasi PySpark – Dataset Abalone (UCI)

Mata kuliah CDK2EAB3 – Minggu 13 & 14 (PySpark & ML Lib)

Kelompok:
- Yeni Trisnawati (108102530001) – Linear Regression
- Putu Wijiati (108102500019) – Decision Tree Classifier
- Naura Alifa Hernawan (108102500013) – Naive Bayes

## Isi folder
```
abalone_pyspark/
├── abalone_pyspark.ipynb   <- notebook utama (sudah berisi hasil run)
├── requirements.txt
├── README.md
├── data/
│   ├── abalone.data        <- dataset (tanpa header)
│   ├── abalone.names       <- deskripsi atribut
│   └── Index
└── output/                 <- grafik (.png) & hasil_evaluasi.json (dibuat otomatis saat notebook dijalankan)
```

## Cara menjalankan di VS Code
1. Install **Java JDK 17 atau 21** (wajib untuk Spark), lalu cek di terminal: `java -version`
   (Windows: pastikan `JAVA_HOME` terisi, lalu restart VS Code).
2. Buka folder `abalone_pyspark` di VS Code (File > Open Folder), supaya path `data/abalone.data` terbaca.
3. Install library (disarankan di virtual environment):
   ```
   python -m venv .venv
   .venv\Scripts\activate        # Windows   (Mac/Linux: source .venv/bin/activate)
   pip install -r requirements.txt
   ```
4. Buka `abalone_pyspark.ipynb`, pilih kernel Python dari `.venv`, lalu **Run All**.
   Waktu eksekusi sekitar 2-3 menit.

## Catatan
- Di Windows mungkin muncul peringatan `winutils.exe` / `HADOOP_HOME`; peringatan ini aman diabaikan
  karena notebook hanya membaca file dan tidak menulis output lewat Spark.
- Peringatan `BrokenPipeError` di log terminal (akibat `take`/`takeSample`) juga tidak berpengaruh pada hasil.
- Hasil dapat berbeda sedikit bila versi Spark berbeda; `seed=42` dipakai agar hasil konsisten.
