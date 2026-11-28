# Netflix Catalog Clustering

Proyek UAS Mata Kuliah **Data Mining** untuk mengelompokkan (*clustering*) katalog film dan serial televisi Netflix ke dalam segmen konten tematik menggunakan perbandingan algoritma **K-Means** dan **Agglomerative Hierarchical Clustering**.

## Mengapa Nama Proyek Ini Digunakan?
Nama **Netflix Catalog Clustering** dipilih menggantikan *Netflix Content Intelligence* agar fokus proyek selaras langsung dengan ruang lingkup **Data Mining (Clustering)** tanpa melebar ke sistem rekomendasi atau *business intelligence* umum.

Alternatif judul formal untuk sampul laporan atau slide presentasi UAS:
- **Segmentasi Katalog Konten Netflix Menggunakan Perbandingan Algoritma K-Means dan Agglomerative Hierarchical Clustering**
- **Analisis Clustering Katalog Konten Netflix Berbasis Fitur Teks TF-IDF dan TruncatedSVD**

## Struktur Folder
```text
netflix-catalog-clustering/
├── .vscode/
│   └── settings.json                  # Konfigurasi otomatis interpreter .venv di VS Code
├── data/
│   └── netflix_titles.csv             # Dataset Netflix Movies and TV Shows (8.807 baris)
├── netflix_catalog_clustering.ipynb   # Notebook utama berkerangka CRISP-DM
├── requirements.txt                   # Daftar pustaka Python
└── README.md                          # Dokumentasi proyek
```

## Ringkasan Alur Metodologi (CRISP-DM)
1. **Business Understanding:** Merumuskan tujuan segmentasi katalog konten Netflix secara *unsupervised*.
2. **Data Understanding:** Audit tipe data, *missing values*, deteksi 3 baris anomali pada kolom `rating`, serta eksplorasi visual 4 fitur utama.
3. **Data Preparation:** Perbaikan anomali `rating`/`duration`, deduplikasi konten, ekstraksi fitur teks (`rating` + `listed_in` + `description`) dengan `TfidfVectorizer`, dan reduksi dimensi dengan `TruncatedSVD` + `Normalizer`.
4. **Modeling:** Pencarian jumlah cluster optimal (`k`) memakai *Elbow Method*, *Silhouette Score*, dan *Davies-Bouldin Index*, dilengkapi visualisasi *Truncated Dendrogram* (*Ward linkage*).
5. **Evaluation:** Perbandingan kuantitatif **K-Means** vs **Agglomerative Clustering** menggunakan *Silhouette Score*, *Davies-Bouldin Index*, *Calinski-Harabasz Index*, dan *Adjusted Rand Index*.
6. **Cluster Profiling & Insights:** Proyeksi 2D PCA, penamaan segmen cluster otomatis berbasis genre dominan, kata kunci utama TF-IDF, serta kesimpulan analisis.

## Cara Menjalankan di VS Code
1. Buka VS Code, klik **File -> Open Folder**, lalu pilih folder `Downloads/netflix-catalog-clustering`.
2. Pastikan ekstensi **Python** dan **Jupyter** di VS Code sudah aktif.
3. Buka file `netflix_catalog_clustering.ipynb`.
4. Klik pemilih kernel di pojok kanan atas notebook, lalu pilih **Python Environments -> .venv (Python 3.x)**.
5. Klik tombol **Run All** untuk menjalankan seluruh sel dari atas ke bawah.

Jika suatu saat ingin membuat ulang *virtual environment* di perangkat anggota kelompok lain:
```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```
