# Rancangan Star Schema

```
                    ┌──────────────────┐
                    │   dim_waktu      │
                    │──────────────────│
                    │ PK waktu_id      │
                    │    tanggal       │
                    │    tahun         │
                    │    bulan         │
                    │    hari          │
                    └────────┬─────────┘
                             │
┌──────────────────┐         │         ┌──────────────────┐
│   dim_produk     │         │         │   dim_toko       │
│──────────────────│         │         │──────────────────│
│ PK produk_id     │         │         │ PK toko_id       │
│    kategori      │         │         │    lokasi_toko   │
│    nama_produk   │         │         └────────┬─────────┘
└────────┬─────────┘         │                  │
         │          ┌────────┴──────────┐        │
         │          │  fakta_penjualan  │        │
         └──────────│───────────────────│────────┘
                    │ PK penjualan_id   │
                    │ FK produk_id      │
                    │ FK toko_id        │
                    │ FK pembayaran_id  │
                    │ FK waktu_id       │
                    │    harga_satuan   │
                    │    qty            │
                    │    diskon_idr     │
                    │    total_penjualan│
                    └────────┬──────────┘
                             │
                    ┌────────┴──────────┐
                    │  dim_pembayaran   │
                    │───────────────────│
                    │ PK pembayaran_id  │
                    │    metode_bayar   │
                    └───────────────────┘
```

---

# Gambaran Umum Alur Transformation

```
[CSV File Input]
      │
      ▼
[If field value is null → Replace with 0]  ← (untuk Diskon_IDR)
      │
      ▼
[Database Lookup → dim_waktu]
      │
      ▼
[Database Lookup → dim_produk]
      │
      ▼
[Database Lookup → dim_toko]
      │
      ▼
[Database Lookup → dim_pembayaran]
      │
      ▼
[Select Values]  ← buang semua kolom teks mentah
      │
      ▼
[Table Output → fakta_penjualan]
```

---

# Query Analisis Bisnis & Operasi OLAP

## Data Warehouse Penjualan Fujifilm Instax — `dw_instax`

> **Database:** MySQL 8.0 · **Skema:** Star Schema  
> **Tabel:** `fakta_penjualan` + 4 dimensi (`dim_produk`, `dim_toko`, `dim_pembayaran`, `dim_waktu`)  
> **Rentang Data:** Mei 2022 – Februari 2025 (1.096 hari unik, 12.334 transaksi)

---

## Query Analisis Bisnis

---

### Query 1 — Top 5 Produk Terlaris Berdasarkan Total Pendapatan

```sql
SELECT
    dp.nama_produk,
    dp.kategori,
    SUM(fp.total_penjualan)  AS total_pendapatan,
    SUM(fp.qty)              AS total_unit_terjual,
    COUNT(fp.penjualan_id)   AS jumlah_transaksi
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
GROUP BY dp.produk_id, dp.nama_produk, dp.kategori
ORDER BY total_pendapatan DESC
LIMIT 5;
```

Query ini menjumlahkan `total_penjualan` seluruh transaksi per produk menggunakan `GROUP BY`, lalu mengurutkan hasilnya dari nilai tertinggi ke terendah dengan `ORDER BY ... DESC` dan membatasi output hanya 5 baris teratas menggunakan `LIMIT 5`.

---

### Query 2 — Tren Pendapatan Bulanan Tahun 2023

```sql
SELECT
    dw.bulan,
    CASE dw.bulan
        WHEN 1  THEN 'Januari'   WHEN 2  THEN 'Februari'
        WHEN 3  THEN 'Maret'     WHEN 4  THEN 'April'
        WHEN 5  THEN 'Mei'       WHEN 6  THEN 'Juni'
        WHEN 7  THEN 'Juli'      WHEN 8  THEN 'Agustus'
        WHEN 9  THEN 'September' WHEN 10 THEN 'Oktober'
        WHEN 11 THEN 'November'  WHEN 12 THEN 'Desember'
    END                              AS nama_bulan,
    SUM(fp.total_penjualan)          AS total_pendapatan,
    COUNT(fp.penjualan_id)           AS jumlah_transaksi,
    ROUND(AVG(fp.total_penjualan),0) AS rata_rata_per_transaksi
FROM fakta_penjualan fp
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
WHERE dw.tahun = 2023
GROUP BY dw.bulan
ORDER BY dw.bulan ASC;
```

Klausa `WHERE dw.tahun = 2023` memfilter data hanya untuk tahun 2023, kemudian `GROUP BY dw.bulan` mengagregasi semua transaksi per bulan. Ekspresi `CASE` digunakan untuk mengubah angka bulan menjadi nama bulan agar lebih mudah dibaca dalam laporan.

---

### Query 3 — Perbandingan Total Penjualan: Online vs Offline

```sql
SELECT
    CASE
        WHEN dt.lokasi_toko IN ('Shopee Mall', 'Tokopedia Official', 'Website')
            THEN 'Online'
        ELSE 'Offline'
    END                          AS saluran_penjualan,
    dt.lokasi_toko,
    SUM(fp.total_penjualan)      AS total_pendapatan,
    COUNT(fp.penjualan_id)       AS jumlah_transaksi,
    ROUND(
        SUM(fp.total_penjualan) * 100.0 /
        SUM(SUM(fp.total_penjualan)) OVER (), 2
    )                            AS persentase_pendapatan
FROM fakta_penjualan fp
JOIN dim_toko dt ON fp.toko_id = dt.toko_id
GROUP BY dt.toko_id, dt.lokasi_toko
ORDER BY saluran_penjualan, total_pendapatan DESC;
```

Ekspresi `CASE` mengklasifikasikan setiap toko ke dalam kategori Online atau Offline berdasarkan nama lokasinya. Window function `SUM(...) OVER ()` menghitung total keseluruhan sebagai pembagi untuk mendapatkan persentase kontribusi masing-masing toko tanpa subquery tambahan.

---

### Query 4 — Metode Pembayaran Terfavorit Berdasarkan Jumlah Unit Terjual

```sql
SELECT
    dp.metode_bayar,
    SUM(fp.qty)             AS total_unit_terjual,
    COUNT(fp.penjualan_id)  AS jumlah_transaksi,
    SUM(fp.total_penjualan) AS total_pendapatan,
    ROUND(
        SUM(fp.qty) * 100.0 / SUM(SUM(fp.qty)) OVER (), 2
    )                       AS persentase_qty
FROM fakta_penjualan fp
JOIN dim_pembayaran dp ON fp.pembayaran_id = dp.pembayaran_id
GROUP BY dp.pembayaran_id, dp.metode_bayar
ORDER BY total_unit_terjual DESC;
```

Query mengagregasi `SUM(qty)` per metode pembayaran untuk melihat metode mana yang digunakan pada volume pembelian unit terbanyak. Window function `OVER ()` dipakai untuk menghitung persentase setiap metode terhadap total unit secara keseluruhan.

---

### Query 5 — Kategori Produk dengan Rata-rata Diskon Terbesar

```sql
SELECT
    dp.kategori,
    COUNT(fp.penjualan_id)                            AS jumlah_transaksi,
    SUM(fp.diskon_idr)                                AS total_diskon,
    ROUND(AVG(fp.diskon_idr), 0)                      AS rata_rata_diskon,
    ROUND(
        SUM(fp.diskon_idr) * 100.0 /
        NULLIF(SUM(fp.harga_satuan * fp.qty), 0), 2
    )                                                 AS persentase_diskon_dari_gross,
    COUNT(CASE WHEN fp.diskon_idr > 0 THEN 1 END)    AS transaksi_dapat_diskon
FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
GROUP BY dp.kategori
ORDER BY rata_rata_diskon DESC;
```

`AVG(fp.diskon_idr)` menghitung rata-rata nominal diskon per kategori, sementara kolom `persentase_diskon_dari_gross` menunjukkan seberapa besar diskon yang diberikan relatif terhadap harga kotor (`harga_satuan × qty`). `NULLIF(..., 0)` digunakan untuk mencegah error pembagian dengan nol.

---

## Operasi OLAP

---

### OLAP 1 — SLICE

**Definisi:** Slice memotong kubus data pada **satu dimensi** dengan satu nilai tetap, menghasilkan irisan dua dimensi dari keseluruhan data.

```sql
-- Slice: Ambil HANYA penjualan di tahun 2024
SELECT
    dp.nama_produk,
    dp.kategori,
    dt.lokasi_toko,
    dw.bulan,
    SUM(fp.total_penjualan) AS total_pendapatan,
    SUM(fp.qty)             AS total_unit
FROM fakta_penjualan fp
JOIN dim_waktu    dw ON fp.waktu_id     = dw.waktu_id
JOIN dim_produk   dp ON fp.produk_id   = dp.produk_id
JOIN dim_toko     dt ON fp.toko_id     = dt.toko_id
WHERE dw.tahun = 2024
GROUP BY dp.nama_produk, dp.kategori, dt.lokasi_toko, dw.bulan
ORDER BY dw.bulan, total_pendapatan DESC;
```

Klausa `WHERE dw.tahun = 2024` adalah operasi Slice — hanya satu nilai dipilih pada dimensi waktu (`tahun`), sehingga seluruh analisis berikutnya hanya berlaku pada irisan data tahun 2024 saja.

---

### OLAP 2 — DICE

**Definisi:** Dice memotong kubus data pada **beberapa dimensi sekaligus** dengan beberapa nilai, menghasilkan sub-kubus yang lebih kecil.

```sql
-- Dice: Penjualan kategori 'Kamera' DI 'Shopee Mall' PADA Q1 (bulan 1-3) tahun 2023
SELECT
    dw.tahun,
    dw.bulan,
    dp.nama_produk,
    dt.lokasi_toko,
    dpb.metode_bayar,
    SUM(fp.total_penjualan) AS total_pendapatan,
    SUM(fp.qty)             AS total_unit
FROM fakta_penjualan fp
JOIN dim_waktu      dw  ON fp.waktu_id     = dw.waktu_id
JOIN dim_produk     dp  ON fp.produk_id   = dp.produk_id
JOIN dim_toko       dt  ON fp.toko_id     = dt.toko_id
JOIN dim_pembayaran dpb ON fp.pembayaran_id = dpb.pembayaran_id
WHERE dp.kategori    = 'Kamera'
  AND dt.lokasi_toko = 'Shopee Mall'
  AND dw.tahun       = 2023
  AND dw.bulan       BETWEEN 1 AND 3
GROUP BY dw.tahun, dw.bulan, dp.nama_produk, dt.lokasi_toko, dpb.metode_bayar
ORDER BY dw.bulan, total_pendapatan DESC;
```

Klausa `WHERE` dengan **tiga kondisi sekaligus** pada tiga dimensi berbeda (produk, toko, waktu) itulah yang membentuk operasi Dice — data dipotong dari berbagai arah sehingga tersisa sub-kubus yang jauh lebih kecil dan spesifik.

---

### OLAP 3 — DRILL DOWN

**Definisi:** Drill Down bergerak dari level agregasi **tinggi ke rendah** (umum → detail), membuka lapisan granularitas data yang lebih dalam.

```sql
-- Drill Down: Tahun → Bulan → Hari dalam seminggu
(SELECT
    dw.tahun                    AS level_agregasi,
    'Per Tahun'                 AS granularitas,
    SUM(fp.total_penjualan)     AS total_pendapatan,
    COUNT(fp.penjualan_id)      AS jumlah_transaksi
FROM fakta_penjualan fp
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
GROUP BY dw.tahun
ORDER BY dw.tahun)

UNION ALL

(SELECT
    CONCAT(dw.tahun, '-', LPAD(dw.bulan, 2, '0')) AS level_agregasi,
    'Per Bulan'                                   AS granularitas,
    SUM(fp.total_penjualan)                       AS total_pendapatan,
    COUNT(fp.penjualan_id)                        AS jumlah_transaksi
FROM fakta_penjualan fp
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
WHERE dw.tahun = 2023
GROUP BY dw.tahun, dw.bulan
ORDER BY dw.tahun, dw.bulan)

UNION ALL

(SELECT
    dw.hari                     AS level_agregasi,
    'Per Hari'                  AS granularitas,
    SUM(fp.total_penjualan)     AS total_pendapatan,
    COUNT(fp.penjualan_id)      AS jumlah_transaksi
FROM fakta_penjualan fp
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
WHERE dw.tahun = 2023
GROUP BY dw.hari
ORDER BY total_pendapatan DESC);
```

Tiga blok `SELECT` yang digabung dengan `UNION ALL` merepresentasikan tiga level granularitas secara berurutan. Setiap blok berikutnya memecah agregasi menjadi lebih detail — dari Tahun → Bulan → Hari — itulah esensi Drill Down.

---

### OLAP 4 — ROLL UP

**Definisi:** Roll Up adalah kebalikan Drill Down — bergerak dari level **rendah ke tinggi** (detail → ringkasan), mengagregasi data ke level yang lebih umum.

```sql
-- Roll Up: Hari → Bulan → Tahun (menggunakan ROLLUP MySQL)
SELECT
    dw.tahun,
    dw.bulan,
    SUM(fp.total_penjualan) AS total_pendapatan,
    COUNT(fp.penjualan_id)  AS jumlah_transaksi,
    CASE
        WHEN dw.tahun IS NULL                  THEN '>>> GRAND TOTAL'
        WHEN dw.bulan IS NULL                  THEN '>>> Subtotal Tahun'
        ELSE                                        'Detail Bulan'
    END AS keterangan_level
FROM fakta_penjualan fp
JOIN dim_waktu dw ON fp.waktu_id = dw.waktu_id
GROUP BY dw.tahun, dw.bulan WITH ROLLUP
ORDER BY dw.tahun, dw.bulan;
```

Klausa `WITH ROLLUP` adalah fitur native MySQL yang secara otomatis menghasilkan baris subtotal di setiap pergantian nilai `GROUP BY`. Baris dengan `bulan = NULL` adalah subtotal per tahun, dan baris dengan `tahun = NULL` adalah Grand Total keseluruhan — inilah mekanisme Roll Up dari level detail ke level ringkasan.

---

### OLAP 5 — PIVOT (Rotate)

**Definisi:** Pivot memutar orientasi data — mengubah nilai dari **baris menjadi kolom** — sehingga tabel dapat dibaca dengan perspektif yang berbeda.

```sql
-- Pivot: Total Pendapatan per Kategori Produk (baris) × per Tahun (kolom)
SELECT
    dp.kategori,

    SUM(CASE WHEN dw.tahun = 2022 THEN fp.total_penjualan ELSE 0 END) AS tahun_2022,
    SUM(CASE WHEN dw.tahun = 2023 THEN fp.total_penjualan ELSE 0 END) AS tahun_2023,
    SUM(CASE WHEN dw.tahun = 2024 THEN fp.total_penjualan ELSE 0 END) AS tahun_2024,
    SUM(CASE WHEN dw.tahun = 2025 THEN fp.total_penjualan ELSE 0 END) AS tahun_2025,

    SUM(fp.total_penjualan)                                            AS grand_total,

    CONCAT(
        ROUND(
            (SUM(CASE WHEN dw.tahun = 2023 THEN fp.total_penjualan ELSE 0 END) -
             SUM(CASE WHEN dw.tahun = 2022 THEN fp.total_penjualan ELSE 0 END))
            * 100.0 /
            NULLIF(SUM(CASE WHEN dw.tahun = 2022 THEN fp.total_penjualan ELSE 0 END), 0),
        1), '%'
    )                                                                  AS growth_2022_ke_2023

FROM fakta_penjualan fp
JOIN dim_produk dp ON fp.produk_id = dp.produk_id
JOIN dim_waktu  dw ON fp.waktu_id  = dw.waktu_id
GROUP BY dp.kategori
ORDER BY grand_total DESC;
```

Karena MySQL tidak memiliki operator `PIVOT` bawaan, teknik `SUM(CASE WHEN dw.tahun = XXXX THEN nilai ELSE 0 END)` digunakan untuk setiap tahun — masing-masing `CASE` menghasilkan satu kolom baru. Hasilnya adalah tabel silang (cross-tabulation) di mana baris adalah kategori produk dan kolom adalah tahun, memungkinkan perbandingan antar tahun dalam satu pandangan.

---
