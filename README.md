# Active-Product-Sales-Analysis

# Analisis Penjualan per Jam (Hourly Sales Analysis)

Repositori ini berisi *notebook* Python untuk menganalisis pola jumlah pembelian berdasarkan jam dalam sehari menggunakan data transaksi dari `Order_details(masked).csv`.

## Ringkasan Analisis
* **Ekstraksi Waktu:** Kolom `Transaction Date` dikonversi menjadi format *datetime* untuk mengambil nilai jam (`Hour`, 0–23)[cite: 1].
* **Peringkat Jam Tersibuk:** Menghitung frekuensi transaksi per jam (`value_counts()`) untuk melihat jam dengan jumlah pembelian kumulatif terbanyak[cite: 1].
* **Visualisasi Tren:** Menampilkan grafik garis (*line plot*) penjualan per jam menggunakan `matplotlib`[cite: 1].

## Temuan Utama (Berdasarkan Output Notebook)
* Jam dengan jumlah pembelian kumulatif tertinggi pada output yang tampil adalah **jam 23** dan **jam 12** (masing-masing **51** pembelian), diikuti **jam 22** (**45** pembelian) dan **jam 19** (**42** pembelian)[cite: 1].
* Aktivitas pembelian terendah pada data tersebut berada pada dini hari, seperti **jam 3** (**1** pembelian) dan **jam 6** (**2** pembelian)[cite: 1].

> **Catatan:** Pada sel visualisasi, `timemost1` dibuat dengan `range(0, 23)` (23 elemen) sedangkan `timemost2` memuat hasil `value_counts().sort_index()`[cite: 1]. Jika terjadi ketidaksamaan panjang data saat menjalankan ulang, pastikan kedua variabel memiliki panjang yang sama (misalnya `range(0, 24)` atau indeks dari `timemost2`).

## Dependensi
* `numpy`
* `pandas`
* `matplotlib`

## Cara Menggunakan
1. Pastikan file `Order_details(masked).csv` berada di direktori yang sama dengan *notebook* (atau sesuaikan *path* pada `pd.read_csv`)[cite: 1].
2. Buka *notebook* di Jupyter Notebook atau Google Colab[cite: 1].
3. Jalankan setiap sel secara berurutan dari atas ke bawah.
