# Tugas UAS Machine Learning

## Identitas Mahasiswa
- **Nama:** Alif Wijdan Izzudin At-tamam
- **NIM:** 241011401471
- **Kelas:** 05TPLM001
- **Mata Kuliah:** Machine Learning

## Deskripsi
Repository ini berisi pengerjaan Ujian Akhir Semester (UAS) mata kuliah Machine Learning. Materi yang dikerjakan meliputi K-Means Clustering, Principal Component Analysis (PCA), dan Reinforcement Learning menggunakan algoritma Q-Learning.

## Hasil Pengerjaan

### Bagian A – K-Means Clustering
- Dataset: `Kopi_Data.csv`
- Jumlah cluster terbaik: **K = 4**
- Silhouette Score: **0.6325**
- Cluster yang dihasilkan terdiri dari Rutin Hemat, Aktif Berbelanja Besar, Sesekali, dan Premium.

### Bagian B – PCA + K-Means
- Dataset: `Smartphone_Data.csv`
- Jumlah fitur awal: **7**
- Jumlah komponen PCA untuk visualisasi: **2**
- Explained Variance 2 komponen: **78.95%**
- Jumlah cluster terbaik: **K = 4**
- Silhouette Score: **0.7091**

### Bagian C – Q-Learning
- Dataset: `Maze_Map.csv`
- Algoritma: Q-Learning
- Jumlah episode pelatihan: **500**
- Alpha: **0.1**
- Gamma: **0.9**
- Epsilon awal: **1.0**
- Epsilon decay: **0.99**
- Jalur terbaik yang ditemukan: menghindari lumpur dan mencapai titik tujuan (G).
- Total reward jalur: **11**

### Bagian D – Analisis
Berisi jawaban analisis mengenai konsep dasar Machine Learning, K-Means, PCA, dan Reinforcement Learning.

### Bonus
Perbandingan hasil implementasi manual menggunakan NumPy dengan library Scikit-Learn.

## Struktur Repository
- `tugas_UAS.ipynb` – Notebook pengerjaan UAS.
- `Kopi_Data.csv` – Dataset clustering kopi.
- `Smartphone_Data.csv` – Dataset spesifikasi smartphone.
- `Maze_Map.csv` – Dataset peta untuk Q-Learning.
- `README.md` – Dokumentasi repository.

## Teknologi
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn (Bonus)

## Catatan
Seluruh pengerjaan dilakukan menggunakan Google Colab. Implementasi utama algoritma dibuat menggunakan NumPy sesuai ketentuan soal UAS.
