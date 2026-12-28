# StudyWise

StudyWise memprediksi risiko tugas dikumpulkan terlambat atau tidak dikumpulkan dari data aktivitas mahasiswa tujuh hari sebelum tenggat (H-7). Model yang diuji adalah Gaussian Naive Bayes dan K-Nearest Neighbors (KNN), dengan dan tanpa penyetelan parameter memakai algoritma genetika.

## Menjalankan program

Siapkan Python 3 dan instal dependensi dari direktori repositori.

```bash
python -m pip install jupyterlab numpy pandas matplotlib
python -m jupyterlab
```

Buka setiap notebook di JupyterLab dan jalankan semua sel sesuai urutan berikut.

| No. | Berkas | Hasil |
| --- | --- | --- |
| 0 | [0_Seleksi_Fitur.ipynb](0_Seleksi_Fitur.ipynb) | Membaca tabel H-7 dan menulis `Data_bersih.csv`. |
| 1 | [1_Pengolahan_Data.ipynb](1_Pengolahan_Data.ipynb) | Membagi dan menstandardisasi data, lalu menulis data validasi dan uji ke `data_olahan/`. |
| 2 | [2_Training.ipynb](2_Training.ipynb) | Membandingkan konfigurasi awal dengan hasil penyetelan menggunakan Macro-F1 validasi dan menulis `data_olahan/parameter_terbaik.json`. |
| 3 | [3_Pengujian.ipynb](3_Pengujian.ipynb) | Melatih ulang model dengan parameter pilihan, mengevaluasinya pada data uji, dan menampilkan prioritas pengingat. |

## Tabel H-7

Tabel siap pakai tersedia di [StudyWise_OULAD_Modeling_7_Hari.csv](StudyWise_OULAD_Modeling_7_Hari.csv). Tabel berisi 172.426 baris. Urutan baris mengikuti pembagian data yang digunakan notebook 1.

Untuk membentuk ulang tabel, ekstrak arsip OULAD hingga `assessments.csv`, `studentAssessment.csv`, `studentRegistration.csv`, dan `studentVle.csv` tersedia dalam satu direktori. Jalankan [buat_tabel_h7.py](buat_tabel_h7.py) dengan direktori tersebut sebagai argumen.

```bash
python buat_tabel_h7.py /path/ke/oulad -o StudyWise_OULAD_Modeling_7_Hari.csv
```

Sumber data adalah *Open University Learning Analytics Dataset* (OULAD) karya Jakub Kuzilek, Martin Hlosta, dan Zdenek Zdrahal, dengan lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). StudyWise mengolah data tugas, pengumpulan, dan aktivitas pembelajaran daring menjadi tabel fitur dan label H-7. [OULAD di UCI Machine Learning Repository](https://doi.org/10.24432/C5KK69)
