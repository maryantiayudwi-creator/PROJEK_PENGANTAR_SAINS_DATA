# PROJEK_PENGANTAR_SAINS_DATA_GROUP F

*Klasifikasi Kelayakan Air Minum (Water Potability)*
1. Deskripsi Singkat Proyek
   Proyek ini bertujuan membangun model klasifikasi untuk memprediksi kelayakan air minum berdasarkan karakteristik fisik dan
   kimia air. Dataset yang digunakan adalah Water Potability, yang bersumber dari Kaggle. Variabel target pada proyek ini
   adalah
   Potability, dengan dua kelas:
   - 0: air tidak layak minum
   - 1: air layak minum
   Variabel prediktor yang digunakan terdiri dari sembilan karakteristik kualitas air, yaitu ph, Hardness, Solids,
Chloramines, Sulfate, Conductivity, Organic_carbon, Trihalomethanes, dan Turbidity. Tahapan proyek meliputi perumusan tujuan
dan pengumpulan data, pemahaman data, validasi data, pembersihan data, pemilihan fitur, transformasi data, penentuan label,
pemodelan, serta evaluasi. Dua algoritma yang dibandingkan adalah Random Forest Classifier dan Support Vector Machine (SVM)
dengan kernel RBF. Evaluasi dilakukan menggunakan accuracy, precision, recall, F1-score, dan confusion matrix.

3. Anggota Kelompok
   - Ghaitsa Kamlillia Al-Muthi'ah    (K1D025046)
   - Muhammad Rieva Ahyana            (K1D025047)
   - Novia Rizki Awaliyah             (K1D025049)
   - Ayu Dwi Maryanti                 (K1D025085)
  
4. Struktur Repositori
   - README.md: dokumentasi singkat proyek dan petunjuk menjalankan notebook.
   - PROJEK_PSD_GROUP_F.ipynb: notebook yang berisi tahapan pengolahan data,
     pemodelan, visualisasi, dan evaluasi.
   - water_potability-updated.csv: dataset yang digunakan dalam proyek.

5. Petunjuk Menjalankan Notebook
   - Unggah file PROJEK_PSD_GROUP_F.ipynb ke Google Colab.
   - Pastikan notebook dapat mengakses internet apabila ingin mengunduh dataset
     langsung dari Kaggle menggunakan kagglehub.
   - Jalankan setiap sel secara berurutan dari bagian pertama sampai bagian
     terakhir.
