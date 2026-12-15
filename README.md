# Peramalan Jumlah Kunjungan Pasien: SARIMA vs LSTM

Tugas Analisis Deret Waktu (ADW), Semester 5. Membandingkan SARIMA dan LSTM pada data
harian jumlah kunjungan pasien rumah sakit (1 Januari 2023 – 12 Oktober 2026, 1.381 hari).

## Struktur

```
.
├── notebooks/
│   ├── 01_eksplorasi_stasioneritas.ipynb # statistik deskriptif, Gambar 1-3, ADF/KPSS
│   ├── 02_sarima.ipynb                   # pencarian orde AIC, diagnostik, ramalan 56 hari, seasonal naive
│   ├── 03_lstm.ipynb                     # LSTM 2 lapis, 5 seed, ramalan rekursif 56 hari
│   └── 04_perbandingan.ipynb             # tabel MAE/RMSE/MASE, Gambar 4-5
├── requirements.txt
└── README.md
```

## Daftar Pustaka
Indrasetianingsih, A., Fitriani, F., Rochmanto, H. B., Adawiyah, R., Utami, D. A. T., Faramaysty, L. S., & Geong, M. K. L. (2026). Perbandingan metode SARIMA dan LSTM dalam peramalan curah hujan per jam dengan karakteristik zero-inflated di Surabaya. Jurnal Riset dan Aplikasi Matematika, 10(2), 320–332. https://doi.org/10.26740/jram.v10n2.p320-332

Juliana, & Husein, I. (2026). Perbandingan akurasi prediksi penjualan energi listrik rumah tangga di Kota Medan menggunakan metode SARIMA dan LSTM. JISTech (Journal of Islamic Science and Technology), 11(2), 150–157.

Riza, N., Wardana, A. R., Ramadhani, F. U., Rahayu, W. I., & Maresti, F. A. (2025). Optimalisasi pengadaan tenaga medis dokter di Klinik Rahmani menggunakan metode SARIMA dan ABK-Kes. Jurnal Teknik Informatika, 17(2), 76–83.

Supriyanto, H. (2022). Perbandingan metode supervised learning untuk peramalan time series pada kunjungan pasien rawat jalan. Jurnal SimanteC, 10(2), 67–76.

## Cara menjalankan

1. `pip install -r requirements.txt`
2. Buat folder `data/` lalu taruh file `jk_pasien.xlsx`.
3. Jalankan notebook berurutan (01 → 04). Hasil dan gambar disimpan ke `data/hasil/` (ikut ter-ignore git).
   Notebook 03 butuh sekitar 5 menit di CPU; angka LSTM bisa sedikit berbeda pada versi TensorFlow lain (dijalankan dengan 2.21.0).

## Rancangan dan hasil

- Latih: 1 Jan 2023 – 17 Agu 2026 (1.325 hari). Uji: 18 Agu – 12 Okt 2026 (56 hari), diramal sekaligus dari akhir data latih.
- SARIMA(0,0,2)(0,1,1)7 terpilih dengan AIC; residual lolos Ljung-Box lag 14 (p = 0,52).
- LSTM: 2 × LSTM(64) + dropout 0,2, jendela 28 hari, Adam 0,001, batch 32, penghentian dini (patience 10) pada 56 hari terakhir data latih, 5 seed.

| Model | MAE | RMSE | MASE |
|---|---|---|---|
| Seasonal naive | 249,2 | 447,1 | 1,51 |
| SARIMA | 150,5 | 206,5 | 0,91 |
| LSTM (rerata 5 seed) | 182,7 ± 19,3 | 232,7 ± 18,0 | 1,11 ± 0,12 |
