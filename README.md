# Replikasi CEGA dan MFO pada Penjadwalan Flow Shop

Proyek UAS Teknik Optimasi, S1 Sains Data, Universitas Negeri Surabaya (2026/2027).
Kelompok 4, kelas 2024D. Anggota: Luthfiana Syakira Eka Ramadani. Aida Zahira. Fauziah Roikhana Wardah

## Deskripsi
Replikasi komputasional dua artikel dengan data ditukar:
- Artikel 1: Paranditus dkk. (2024), *Cross Entropy-Genetic Algorithm (CEGA)* untuk
  makespan flow shop, Jurnal Matematika UNAND 13(1).
- Artikel 2: Amallynda & Hutama (2021), *Moth-Flame Optimization (MFO)* untuk flow shop
  dengan travel time, Jurnal Teknik Industri 22(2).

CEGA dijalankan pada data artikel 2 dan Taillard; MFO dijalankan pada data artikel 1
dan Taillard. Kedua metode juga dijalankan pada data aslinya sebagai validasi.

## Struktur Repositori
| Berkas | Isi |
|---|---|
| `Final_Optimasi.ipynb` | Seluruh kode: pemuatan data, fungsi makespan, CEGA, MFO, eksperimen, perbandingan |
| `data/artikel1.xlsx` | Data CV Bestone (4 job x 5 mesin, detik) |
| `data/artikel2.xlsx` | Data 12 job x 3 mesin dengan waktu angkut dan kembali (menit) |
| `data/tai20_5.txt` | 10 instans Taillard 20 job x 5 mesin |

## Cara Menjalankan
1. Pasang pustaka: `pip install -r requirements.txt`
2. Buka `Final_Optimasi.ipynb` dengan Jupyter atau Colab.
3. Jalankan seluruh sel dari atas ke bawah (Run All).
Seed acak tetap (42, 43, ...) sehingga hasil dapat direproduksi.
Waktu eksekusi total sekitar 5-7 menit.

## Isi Notebook
1. Membaca dan eksplorasi dataset
2. Fungsi makespan (flow shop standar dan dengan travel time) beserta validasinya
3. Implementasi CEGA dan eksperimennya
4. Implementasi MFO dan eksperimennya
5. Perbandingan CEGA vs MFO, uji Wilcoxon, dan grafik konvergensi

## Parameter
| Metode | Konfigurasi | Parameter |
|---|---|---|
| CEGA | Artikel | N=6, rho=0,01, alpha=0,6, Pc awal=1, beta=1e-7 |
| CEGA | Disetel | N=100, rho=0,1, alpha=0,6, Pc awal=1, beta=1e-7 |
| MFO | Artikel | N=50, T=50, b=1 |
| MFO | Disetel | N=100, T=100, b=1 |

## Ringkasan Hasil
- Data artikel 1: kedua metode menemukan optimum 389.052,25 detik (urutan 3-1-4-2 dan 3-4-1-2).
- Data artikel 2: makespan 6530 menit, sama dengan artikel 2; CEGA dengan N=6 hanya
  mencapai 6530 pada 16,7% run, sedangkan N=100 dan MFO mencapai 100%.
- Taillard 20x5 (gap terhadap upper bound): CEGA disetel 1,23%, MFO disetel 1,43%
  (selisih tidak signifikan, Wilcoxon p = 0,375). Dengan parameter bawaan artikel,
  MFO (1,89%) lebih baik dari CEGA (6,28%) dengan p = 0,002.
- Fungsi evaluasi artikel 2 mereproduksi 222 dari 224 nilai Tabel 2-5 artikel;
  dua nilai sisanya adalah salah ketik pada Tabel 4 artikel.

## Catatan
- Model MILP artikel 2 digunakan sebagai acuan formulasi, bukan diselesaikan dengan solver;
  yang diimplementasikan adalah evaluator makespan yang divalidasi terhadap artikel.
- Instans Taillard: Taillard, E. (1993), Benchmarks for basic scheduling problems,
  European Journal of Operational Research 64.

## Referensi
Ahmadizar, F., & Barzinpour, F. (2010). A hybrid algorithm to minimize makespan for the permutation flow shop scheduling problem. International Journal of Computational Intelligence Systems, 3(6), 853–861. https://doi.org/10.2991/ijcis.2010.3.6.15

Amallynda, I., & Hutama, B. (2021). The Moth-Flame Optimization Algorithm for Flow Shop Scheduling Problem with Travel Time. Jurnal Teknik Industri, 22(2), 224–235. https://doi.org/10.22219/JTIUMM.Vol22.No2.224-235 

Gogos, C. (2023). Solving the Distributed Permutation Flow-Shop Scheduling Problem Using Constrained Programming. Applied Sciences, 13(23), 12562. https://doi.org/10.3390/app132312562 

Khatami, M., Salehipour, A., & Cheng, T. C. E. (2023). Flow-shop scheduling with exact delays to minimize makespan. Computers & Industrial Engineering, 183, 109456. https://doi.org/10.1016/j.cie.2023.109456
