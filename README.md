# Analisis Klasifikasi Penyakit Daun Tomat Menggunakan Dataset Publik untuk Mendukung Identifikasi Awal pada Sektor Agritech

## Deskripsi Proyek

Proyek ini bertujuan melakukan Exploratory Data Analysis (EDA) terhadap dataset citra daun tomat dari PlantVillage. Analisis dilakukan untuk memahami karakteristik data, distribusi kelas, kualitas gambar, ukuran file, karakteristik nilai piksel, serta mendeteksi data duplikat dan kandidat outlier.

Hasil analisis diharapkan dapat mendukung proses identifikasi awal penyakit daun tomat pada sektor Agritech.

## Dataset

Dataset bersumber dari PlantVillage:

https://github.com/spMohanty/PlantVillage-Dataset

Penelitian ini menggunakan empat kelas citra daun tomat:

| Kelas                 | Jumlah Gambar |
| --------------------- | ------------: |
| Tomato_Bacterial_spot |         2.127 |
| Tomato_Early_blight   |         1.000 |
| Tomato_Late_blight    |         1.909 |
| Tomato_healthy        |         1.591 |
| **Total**             |     **6.627** |

Dataset berupa citra RGB berformat JPEG dengan resolusi 256 × 256 piksel.

Catatan: Dataset asli tidak disertakan dalam repository karena ukuran file yang besar. Pengguna perlu mengunduh dataset dari sumber resmi.

## Ruang Lingkup Analisis

Analisis dilakukan berdasarkan sembilan tahapan:

1. Understanding the Problem
2. Understanding the Data
3. Importing and Inspecting the Data
4. Handling Missing Data
5. Exploring Data Characteristics
6. Performing Data Transformation
7. Visualizing Relationship of Data
8. Handling Outliers
9. Conclusion & Findings

## Hasil Pemeriksaan Kualitas Data

- Total gambar: 6.627
- Jumlah kelas: 4
- Gambar rusak: 0
- Folder kelas kosong: 0
- Ekstensi tidak valid: 0
- Kelompok duplikat: 14
- Kandidat outlier berdasarkan metode IQR: 199

Kandidat outlier tidak langsung dihapus karena perlu pemeriksaan lebih lanjut untuk memastikan apakah gambar tersebut benar-benar bermasalah.

## Visualisasi

Hasil visualisasi disimpan pada folder `reports/figures/`, meliputi:

- Distribusi kelas
- Distribusi ukuran file
- Distribusi nilai piksel
- Hubungan nilai piksel
- Deteksi outlier

## Struktur Proyek

```text
analisis-penyakit-daun-tomat/
├── data/
├── notebooks/
│   └── 01_Exploratory_Data_Analysis.ipynb
├── reports/
│   └── figures/
├── README.md
├── requirements.txt
└── .gitignore
```

## Instalasi

Clone repository:

```bash
git clone URL_REPOSITORY
```

Masuk ke folder proyek:

```bash
cd analisis-penyakit-daun-tomat
```

Buat virtual environment:

```bash
python -m venv venv
```

Aktifkan virtual environment di Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Instal library:

```bash
pip install -r requirements.txt
```

Jalankan Jupyter Notebook:

```bash
jupyter notebook
```

## Teknologi

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Pillow
- OpenCV
- Scikit-learn
- Jupyter Notebook

## Batasan Analisis

Dataset yang digunakan hanya mencakup empat kategori daun tomat dari PlantVillage. Karakteristik citra pada dataset publik belum tentu sepenuhnya mewakili kondisi tanaman di lapangan.

Analisis ini merupakan eksplorasi data citra dan bukan diagnosis penyakit tanaman secara langsung.
