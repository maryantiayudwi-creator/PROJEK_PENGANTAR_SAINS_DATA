# PROJEK_PENGANTAR_SAINS_DATA_GROUP F

# Penerapan dan Perbandingan Algoritma Klasifikasi (Random Forest dan SVM) dalam Prediksi Kelayakan Air Minum Berdasarkan Parameter Kualitas Air

Proyek mata kuliah **Pengantar Sains Data** [Universitas Jenderal Soedirman, Fakultas MIPA, Program Studi Statistika, Kelas B, Kelompok F].
Dosen pengampu: Lutfiah Maharani Siniwi, S.Stat., M.Stat.

## Deskripsi Singkat

Proyek ini menerapkan tahapan dasar *data science workflow* untuk menyelesaikan permasalahan **klasifikasi biner**, yaitu memprediksi apakah sampel air **layak minum (1)** atau **tidak layak minum (0)** berdasarkan **sembilan parameter kualitas air** pada *Water Potability Dataset* (9.154 observasi). Dua algoritma yang berbeda prinsip kerjanya diterapkan dan dibandingkan, yaitu **Random Forest** (berbasis pohon keputusan) dan **Support Vector Machine/SVM** kernel RBF (berbasis jarak dan margin). Seluruh analisis dikerjakan dengan **Python**.

**Rumusan masalah:**
1. Bagaimana karakteristik dan kualitas data parameter kualitas air pada *Water Potability Dataset* sebelum digunakan dalam pemodelan?
2. Bagaimana penerapan algoritma Random Forest dan SVM untuk memprediksi kelayakan air minum?
3. Bagaimana perbandingan kinerja kedua algoritma berdasarkan accuracy, precision, recall, dan F1-score pada data latih dan data uji?
4. Algoritma mana yang lebih sesuai untuk memprediksi kelayakan air minum, dan apa keterbatasan model yang dihasilkan?

**Algoritma (2):** Random Forest (`RandomForestClassifier(n_estimators=100, random_state=42)`) dan SVM (`SVC(kernel="rbf", random_state=42)`).

**Evaluasi:** accuracy, precision, recall, F1-score (kelas positif = air layak minum), serta confusion matrix pada data uji.

## Anggota Kelompok

| No | Nama | NIM | Bagian Pekerjaan | Akun GitHub |
|----|------|-----|------------------|-------------|
| 1 | Ghaitsa Kamillia Al Muthi'ah | K1D025046 | Membantu mencari dataset, membuat susunan kerangka laporan, dan membuat ppt | ghaitsssaaa |
| 2 | Muhammad Rieva Ahyana | K1D025047 | Mencari kodingan untuk pemodelan algoritma, membuat ppt | [rievarv] |
| 3 | Novia Rizki Awaliyah | K1D025049 | Mencari ppt dan membuat ppt| [Ovinorzk] |
| 4 | Ayu Dwi Maryanti | K1D025085 | Membuat link github, mengisi laporan, membuat ppt, dan kodingan untuk dataset yang digunakan| maryantiayudwi-creator |

Bukti kontribusi masing-masing anggota dapat ditelusuri melalui riwayat commit repositori ini dan dirinci pada Lampiran 3 laporan.

## Dataset

| | Keterangan |
|---|---|
| **Nama dataset** | Water Potability Dataset (`water_potability-updated.csv`) |
| **Sumber** | Kaggle, diunggah oleh Fadikaram |
| **Tautan** | https://www.kaggle.com/datasets/fadikaram/water-potability-detection-dataset |
| **Format dan jenis data** | CSV, data tabular |
| **Jumlah observasi dan variabel** | 9.154 observasi, 10 variabel (9 fitur dan 1 target) |
| **Jenis klasifikasi** | Biner |

**Distribusi target (data awal):** kelas 0 (tidak layak minum) = 5.575 observasi (60,90%); kelas 1 (layak minum) = 3.579 observasi (39,10%).

**Kelas positif dan negatif:** kelas positif adalah **1 (layak minum)** dan kelas negatif adalah **0 (tidak layak minum)**. Precision, recall, dan F1-score dihitung terhadap kelas positif.

### Variabel

| Variabel | Tipe | Keterangan | Peran |
|----------|------|------------|-------|
| `ph` | Numerik kontinu | Tingkat keasaman air | Fitur |
| `Hardness` | Numerik kontinu | Kesadahan air | Fitur |
| `Solids` | Numerik kontinu | Total padatan terlarut | Fitur |
| `Chloramines` | Numerik kontinu | Kandungan kloramin | Fitur |
| `Sulfate` | Numerik kontinu | Kandungan sulfat | Fitur |
| `Conductivity` | Numerik kontinu | Daya hantar listrik | Fitur |
| `Organic_carbon` | Numerik kontinu | Kandungan karbon organik | Fitur |
| `Trihalomethanes` | Numerik kontinu | Kandungan trihalometana | Fitur |
| `Turbidity` | Numerik kontinu | Tingkat kekeruhan air | Fitur |
| `Potability` | Kategorik biner | Status kelayakan air minum (0 = tidak layak, 1 = layak) | Target |

Seluruh fitur bertipe `float64` dan target bertipe `int64`, sehingga tidak diperlukan *encoding*. Tidak ada kolom identitas pada dataset.

## Struktur Repositori

```
.
├── README.md
├── dataset/
│   └── water_potability-updated.csv        # dataset dari Kaggle
├── notebook/
│   └── PROJEK_PSD_GROUP_F.ipynb            # kode, output, visualisasi, pemodelan, evaluasi
├── laporan akhir/
│   └── Laporan_PSD_Kelompok_F.pdf          # laporan akhir (BAB I-V, daftar pustaka, lampiran)
└── slide presentasi/
    └── PROJEK_PSD_GROUP_F.pdf              # slide presentasi (17 slide)
```

## Petunjuk Menjalankan Notebook

**Opsi 1: Google Colab (disarankan)**
1. Buka Google Colab, pilih **File > Upload notebook**, lalu unggah `notebook/PROJEK_PSD_GROUP_F.ipynb`.
2. Pilih **Runtime > Run all** (atau **Restart session and run all**). Sel pertama mengunduh dataset dari Kaggle secara otomatis melalui paket `kagglehub`.
3. Jalankan seluruh sel secara berurutan dari atas sampai bawah.

**Opsi 2: Jupyter Notebook lokal**
1. Pasang paket yang diperlukan:
   ```
   pip install kagglehub numpy pandas matplotlib seaborn scikit-learn graphviz
   ```
2. Jika tidak ingin mengunduh dari Kaggle, ganti pembacaan data pada sel pertama dengan file lokal, misalnya:
   ```python
   df = pd.read_csv("dataset/water_potability-updated.csv")
   ```
3. Jalankan seluruh sel dari atas ke bawah.

**Catatan:** visualisasi pohon keputusan pada sel terakhir memerlukan aplikasi **Graphviz** (tersedia di Colab). Sel tersebut bersifat tambahan dan tidak memengaruhi hasil pemodelan. Semua pengacakan menggunakan `random_state=42` sehingga hasil dapat direproduksi.

## Ringkasan Metodologi

1. **Pengumpulan data:** *Water Potability Dataset* dari Kaggle (9.154 baris, 10 kolom).
2. **Penelaahan data:** dimensi, tipe data, statistik deskriptif, distribusi kelas, dan empat visualisasi (diagram batang kelas target, histogram sembilan fitur, heatmap korelasi Pearson, dan boxplot pH berdasarkan Potability).
3. **Validasi data:** pemeriksaan *missing value* (0), duplikat (519 baris), tipe data, dan nilai pH di luar rentang 0-14 (2 baris).
4. **Pembersihan data:** penghapusan baris duplikat dan baris dengan pH di luar rentang 0-14. Imputasi median disiapkan dengan parameter hanya dari data latih.
5. **Pemilihan fitur:** sembilan parameter kualitas air digunakan, target `Potability` dipisahkan dari fitur untuk mencegah *data leakage*.
6. **Transformasi dan pembagian data:** pembagian 80:20 (`random_state=42`, `stratify`), lalu standardisasi Z-score dengan parameter hanya dari data latih.
7. **Penentuan label:** 0 = tidak layak minum (negatif), 1 = layak minum (positif).
8. **Pemodelan:** Random Forest dan SVM RBF pada data latih dan data uji yang sama.
9. **Evaluasi:** accuracy, precision, recall, F1-score pada data latih dan data uji, confusion matrix, serta analisis *overfitting/underfitting*.

## Hasil Utama

**Kinerja model (kelas positif = layak minum):**

| Model | Data | Accuracy | Precision | Recall | F1-score |
|-------|------|----------|-----------|--------|----------|
| Random Forest | Latih | 1,0000 | 1,0000 | 1,0000 | 1,0000 |
| Random Forest | Uji | 0,9878 | 0,9954 | 0,9733 | 0,9842 |
| SVM (RBF) | Latih | 0,7818 | 0,8729 | 0,5167 | 0,6491 |
| SVM (RBF) | Uji | 0,7452 | 0,7940 | 0,4688 | 0,5896 |

**Confusion matrix (data uji, n = 1.727):**

| Model | TN | FP | FN | TP | Total kesalahan |
|-------|----|----|----|----|-----------------|
| Random Forest | 1.050 | 3 | 18 | 656 | 21 |
| SVM (RBF) | 971 | 82 | 358 | 316 | 440 |

**Temuan singkat:**
- Kelas tidak layak minum lebih banyak daripada kelas layak minum (60,90% : 39,10%), sehingga evaluasi tidak cukup hanya memakai accuracy.
- Korelasi antarvariabel sangat lemah (nilai mutlak terbesar 0,15), dan korelasi setiap fitur dengan Potability mendekati nol (paling besar 0,04). Tidak ada satu fitur yang memiliki hubungan linear kuat dengan kelayakan air.
- Random Forest unggul pada seluruh metrik data uji dan hanya menghasilkan 3 kesalahan FP (air tidak layak diprediksi layak), dibandingkan 82 pada SVM.
- SVM dengan parameter bawaan memiliki recall rendah (46,88%) dan cenderung *underfitting*.
- Kinerja Random Forest perlu ditafsirkan hati-hati: metrik data latih 100% dan 97% data uji memiliki tetangga terdekat pada data latih dengan jarak kurang dari 0,05 (setelah standardisasi).

## Keterbatasan

- Dataset berasal dari Kaggle tanpa keterangan lengkap tentang lokasi, waktu, dan metode pengukuran.
- Nilai `ph` = 7,080795, `Sulfate` = 333,775777, dan `Trihalomethanes` = 66,396293 muncul berulang sangat banyak (sama dengan median), yang mengindikasikan imputasi sebelum dataset dipublikasikan.
- Kemiripan tinggi antara data latih dan data uji dapat membuat hasil Random Forest tampak lebih baik daripada kemampuan generalisasi sebenarnya.
- Distribusi kelas tidak seimbang dan belum ditangani secara khusus.
- Evaluasi memakai satu kali pembagian data tanpa *cross-validation*, dan belum dilakukan *hyperparameter tuning* (terutama `C` dan `gamma` pada SVM).
- Angka pemodelan pada laporan mengikuti keluaran notebook yang tersimpan. Jalankan ulang notebook dari awal agar seluruh sel konsisten dengan penyaringan pH.
- Model hanya alat bantu prediksi dan tidak menggantikan uji laboratorium kualitas air.
