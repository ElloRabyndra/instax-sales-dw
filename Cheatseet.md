## Persiapan UAS — Panduan Lengkap
---

### Bagian 1: Demo Pentaho — Yang Perlu Kamu Kuasai

#### Struktur file proyek kamu (3 file `.ktr`)

Pastikan kamu bisa menjelaskan ini dengan lancar tanpa lihat catatan:

**`etl_dimensi.ktr`** — tugasnya mengisi 4 tabel dimensi. Logikanya sederhana: ambil semua baris dari CSV, sortir berdasarkan kolom yang relevan, buang baris duplikat dengan Unique Rows, lalu masukkan ke tabel dimensi. Hasilnya: `dim_produk` isi 10 baris, `dim_toko` 5 baris, `dim_pembayaran` 4 baris, `dim_waktu` 1.096 baris.

**`etl_fakta_penjualan.ktr`** — tugasnya mengisi tabel fakta. Prosesnya lebih panjang karena harus mencari surrogate key dari 4 tabel dimensi dulu sebelum data bisa masuk ke `fakta_penjualan`.

**Urutan run yang wajib benar:** `etl_dimensi.ktr` harus jalan dulu. Kalau `etl_fakta_penjualan.ktr` dijalankan sebelum dimensi terisi, semua Database Lookup akan gagal menemukan match dan tidak ada satu baris pun yang masuk ke tabel fakta.

---

#### Pertanyaan yang kemungkinan besar muncul saat demo Pentaho

**"Coba jalankan transformasinya"** Jalankan `etl_dimensi.ktr` dulu, tunggu selesai, baru `etl_fakta_penjualan.ktr`. Tunjukkan log eksekusi dan pastikan kolom `E (Errors) = 0` di semua step.

**"Kenapa ada dua file transformation, bukan satu?"** Karena ada ketergantungan data. `fakta_penjualan` butuh surrogate key dari tabel dimensi. Kalau semua dijadikan satu transformation, tabel dimensi dan fakta akan diisi bersamaan, dan saat Database Lookup mencari `waktu_id` atau `produk_id`, tabel dimensinya belum tentu sudah terisi. Memisahkan menjadi dua file menjamin dimensi selalu siap sebelum fakta diproses.

**"Step Database Lookup itu ngapain?"** Tugasnya menukar nilai teks dari CSV menjadi angka ID (surrogate key) yang ada di tabel dimensi. Misalnya, di CSV ada teks `"Shopee Mall"` — Database Lookup mencari nilai itu di kolom `lokasi_toko` pada tabel `dim_toko`, lalu mengembalikan `toko_id`-nya (misalnya angka `3`). Angka inilah yang kemudian disimpan di `fakta_penjualan`.

**"Kenapa ada step Select Values sebelum Table Output?"** Karena setelah semua Database Lookup selesai, stream data sudah membawa banyak kolom: semua kolom asli dari CSV (Tanggal, Kategori, Nama_Produk, dll.) plus 4 surrogate key baru. Tabel `fakta_penjualan` di MySQL hanya punya 8 kolom — 4 surrogate key dan 4 measures. Kalau kolom teks ikut dikirim ke Table Output, MySQL akan error karena mencoba memasukkan String ke kolom INT. Select Values bertugas membuang semua kolom yang tidak diperlukan.

**"Kenapa Lazy Conversion harus dimatikan?"** Lazy Conversion menunda parsing tipe data sampai nanti dibutuhkan. Masalahnya, saat Database Lookup mencoba mencocokkan nilai `Tanggal` (yang seharusnya tipe Date) dengan kolom `tanggal` di `dim_waktu` (yang di MySQL bertipe DATE), kalau tipe datanya belum di-parse, perbandingan nilainya bisa gagal dan lookup mengembalikan null. Mematikan Lazy Conversion memaksa Pentaho melakukan parsing tipe data segera saat CSV dibaca.

**"Step If Field Value is Null itu untuk apa?"** Untuk menangani kemungkinan kolom `Diskon_IDR` kosong. Kalau ada baris yang tidak punya diskon dan nilainya NULL, step ini menggantinya dengan angka 0 sebelum data masuk ke tabel fakta, sesuai dengan definisi kolom `diskon_idr INT NOT NULL DEFAULT 0`.

---

### Bagian 2: "Kok dari 1 CSV bisa jadi banyak tabel?"

Ini pertanyaan konseptual yang paling penting. Kuasai penjelasan berikut:

CSV itu adalah data mentah dalam format **flat** — semua informasi ada dalam satu baris yang sama, termasuk detail produk, toko, waktu, dan transaksinya. Banyak nilai yang berulang ribuan kali. Misalnya, nama `"Shopee Mall"` muncul di ribuan baris, padahal itu satu entitas yang sama.

Proses memecah ini disebut **Dimensional Modeling**. Logikanya:

- Pertanyaan pertama: _apa yang diukur?_ Jawabannya adalah transaksi penjualan — harga, qty, diskon, total. Ini menjadi **tabel fakta**.
- Pertanyaan kedua: _dari sudut pandang apa kita menganalisis pengukuran itu?_ Jawabannya: dari sisi waktu, produk, toko, dan pembayaran. Ini menjadi **tabel dimensi**.

Kolom-kolom di CSV kemudian dipisah: kolom yang menggambarkan _konteks_ transaksi (Kategori, Nama_Produk, Lokasi_Toko, Metode_Bayar, Tanggal) masuk ke tabel dimensi. Kolom yang merupakan _nilai_ transaksi (Harga_Satuan, Qty, Diskon, Total) masuk ke tabel fakta. Tabel fakta kemudian dihubungkan ke dimensi melalui surrogate key (ID angka) sebagai pengganti nilai teks yang panjang.

Hasilnya: data tidak berulang (efisien), dan query analitik bisa berjalan jauh lebih cepat karena struktur sudah dioptimalkan untuk agregasi.

---

### Bagian 3: Kumpulan Query yang Mungkin Ditanyakan Dosen

Saya susun dari paling mudah ke menengah, sesuai prediksi kamu. Pelajari cara berpikirnya, bukan hafal syntaxnya.

---

#### Level Mudah — Pasti Bisa Dijawab Di Tempat

**"Tampilkan semua data produk"**

sql

```sql
SELECT * FROM dim_produk;
```

**"Berapa total transaksi yang ada?"**

sql

```sql
SELECT COUNT(*) FROM fakta_penjualan;
```

**"Tampilkan semua lokasi toko yang ada"**

sql

```sql
SELECT * FROM dim_toko;
```

**"Tampilkan semua metode pembayaran"**

sql

```sql
SELECT * FROM dim_pembayaran;
```

**"Berapa total pendapatan keseluruhan?"**

sql

```sql
SELECT SUM(total_penjualan) AS total_pendapatan FROM fakta_penjualan;
```

**"Berapa total unit produk yang terjual?"**

sql

```sql
SELECT SUM(qty) AS total_unit FROM fakta_penjualan;
```

---

#### Level Mudah-Menengah — Sudah Pakai JOIN

**"Tampilkan semua transaksi beserta nama produknya"**

sql

```sql
SELECT fp.penjualan_id, dp.nama_produk, fp.qty, fp.total_penjualan
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
LIMIT 20;
```

**"Berapa total penjualan per kategori produk?"**

sql

```sql
SELECT dp.kategori, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
GROUP BY dp.kategori;
```

**"Berapa total penjualan per lokasi toko?"**

sql

```sql
SELECT dt.lokasi_toko, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_toko dt ON fp.toko_id = dt.toko_id
GROUP BY dt.lokasi_toko
ORDER BY total_pendapatan DESC;
```

**"Berapa jumlah transaksi per metode pembayaran?"**

sql

```sql
SELECT dp.metode_bayar, COUNT(*) AS jumlah_transaksi
FROM fakta_penjualan fp
JOIN dim_pembayaran dp ON fp.pembayaran_id = dp.pembayaran_id
GROUP BY dp.metode_bayar
ORDER BY jumlah_transaksi DESC;
```

**"Tampilkan total penjualan per tahun"**

sql

```sql
SELECT dw.tahun, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
GROUP BY dw.tahun
ORDER BY dw.tahun;
```

**"Tampilkan total penjualan per bulan di tahun 2024"**

sql

```sql
SELECT dw.bulan, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
WHERE dw.tahun = 2024
GROUP BY dw.bulan
ORDER BY dw.bulan;
```

---

#### Level Menengah — Filter + GROUP BY + ORDER BY

**"Produk mana yang penjualannya paling tinggi?"**

sql

```sql
SELECT dp.nama_produk, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
GROUP BY dp.nama_produk
ORDER BY total_pendapatan DESC
LIMIT 1;
```

**"Tampilkan penjualan khusus kategori Kamera saja"**

sql

```sql
SELECT dp.nama_produk, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
WHERE dp.kategori = 'Kamera'
GROUP BY dp.nama_produk
ORDER BY total_pendapatan DESC;
```

**"Berapa rata-rata harga satuan per kategori?"**

sql

```sql
SELECT dp.kategori, ROUND(AVG(fp.harga_satuan), 0) AS rata_harga
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
GROUP BY dp.kategori;
```

**"Toko mana yang paling banyak transaksinya?"**

sql

```sql
SELECT dt.lokasi_toko, COUNT(*) AS jumlah_transaksi
FROM fakta_penjualan fp
JOIN dim_toko dt ON fp.toko_id = dt.toko_id
GROUP BY dt.lokasi_toko
ORDER BY jumlah_transaksi DESC
LIMIT 1;
```

**"Tampilkan penjualan di Shopee Mall selama tahun 2023"**

sql

```sql
SELECT dw.bulan, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_toko dt ON fp.toko_id = dt.toko_id
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
WHERE dt.lokasi_toko = 'Shopee Mall'
  AND dw.tahun = 2023
GROUP BY dw.bulan
ORDER BY dw.bulan;
```

**"Berapa total diskon yang sudah diberikan?"**

sql

```sql
SELECT SUM(diskon_idr) AS total_diskon FROM fakta_penjualan;
```

**"Tampilkan transaksi dengan nilai penjualan di atas 1 juta"**

sql

```sql
SELECT fp.penjualan_id, dp.nama_produk, fp.total_penjualan
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
WHERE fp.total_penjualan > 1000000
ORDER BY fp.total_penjualan DESC;
```

**"Berapa penjualan produk Film di setiap toko?"**

sql

```sql
SELECT dt.lokasi_toko, SUM(fp.total_penjualan) AS total_pendapatan
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
JOIN dim_toko dt ON fp.toko_id = dt.toko_id
WHERE dp.kategori = 'Film'
GROUP BY dt.lokasi_toko
ORDER BY total_pendapatan DESC;
```

---

### Bagian 4: Hal Lain yang Mungkin Tidak Kamu Pikirkan

#### Pertanyaan konsep yang bisa muncul tiba-tiba

**"Apa bedanya OLTP dan Data Warehouse?"** OLTP dirancang untuk transaksi harian — cepat dalam INSERT/UPDATE, terstruktur agar tidak ada data ganda. Data Warehouse dirancang untuk analisis — cepat dalam SELECT dan agregasi, boleh denormalisasi data demi performa query.

**"Kenapa pakai Star Schema, bukan Snowflake Schema?"** Star Schema lebih sederhana dan lebih cepat untuk query analitik karena tabel dimensi langsung terhubung ke fakta tanpa sub-dimensi. Snowflake Schema lebih hemat ruang tapi butuh lebih banyak JOIN, yang memperlambat query. Untuk kebutuhan OLAP, Star Schema adalah pilihan yang lebih umum dan praktis.

**"Apa itu surrogate key? Kenapa tidak pakai nilai aslinya saja?"** Surrogate key adalah ID angka buatan yang dibuat khusus untuk keperluan Data Warehouse, tidak diambil dari data asli. Alasannya: nilai teks seperti `"Shopee Mall"` panjang dan boros memori kalau disimpan berulang-ulang di jutaan baris fakta. Angka seperti `3` jauh lebih efisien. Selain itu, surrogate key melindungi DW dari perubahan nilai di sistem sumber — kalau nama toko berubah di sistem aslinya, fakta lama tetap valid karena merujuk ke ID, bukan ke nama.

**"Berapa baris yang berhasil masuk ke tabel fakta?"** 12.334 baris. Pastikan kamu ingat angka ini dan bisa verifikasi dengan `SELECT COUNT(*) FROM fakta_penjualan;` di depan dosen.

**"Kenapa dim_waktu punya 1.096 baris, bukan 12.334?"** Karena 1.096 adalah jumlah _hari unik_ dalam dataset. Banyak tanggal yang sama muncul di ratusan transaksi berbeda — misalnya tanggal 2023-01-15 bisa ada di 30 transaksi sekaligus, tapi di `dim_waktu` hanya disimpan satu kali.