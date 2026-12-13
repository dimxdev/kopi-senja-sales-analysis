[English](README.md) | **Bahasa Indonesia**

# Kopi Senja Sales Analysis

Analisis data penjualan selama satu tahun penuh dari sebuah kedai kopi skala UMKM bernama "Kopi Senja". Pekerjaan dilakukan di Jupyter Notebook dengan Python dan Pandas, dengan fokus pada pola musiman, jam ramai, performa produk, dan perilaku pelanggan, lalu ditutup dengan rekomendasi bisnis.

Datanya adalah data simulasi. Data ini dirancang menyerupai pola transaksi UMKM makanan dan minuman di Indonesia, mencakup 28.468 baris transaksi dari 15.738 nota pada periode Juli 2025 sampai Juni 2026. Proyek ini merupakan latihan cara seorang Data Analyst membaca data bisnis dari beberapa sudut pandang: waktu, produk, dan pelanggan.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/kopi-senja-sales-analysis-1.webp" width="100%" alt="Kopi Senja Sales Analysis" />
</p>
<p align="center">
  <img src="docs/screenshots/kopi-senja-sales-analysis-2.webp" width="49%" alt="Kopi Senja Sales Analysis" />
  <img src="docs/screenshots/kopi-senja-sales-analysis-3.webp" width="49%" alt="Kopi Senja Sales Analysis" />
</p>

## Dataset

`kopi_senja_transaksi.csv` berisi satu baris untuk setiap item pada nota, dengan kolom: `transaksi_id`, `tanggal`, `waktu`, `hari`, `menu`, `kategori`, `qty`, `harga_satuan`, `subtotal`, `metode_bayar`, dan `promo`.

- 12 menu dalam tiga kategori: Kopi, Non-Kopi, dan Makanan.
- Metode pembayaran: QRIS, Tunai, dan Debit.
- Tanggal dari 1 Juli 2025 sampai 30 Juni 2026.

## Alur analisis

Notebook `analisis_kopi_senja.ipynb` bekerja secara berlapis:

1. Gambaran umum: total omset, jumlah nota, dan rata-rata belanja per kunjungan.
2. Pola waktu: omset per bulan, per hari dalam seminggu, dan per jam.
3. Produk: produk terlaris berdasarkan jumlah dan omset, serta performa per kategori.
4. Perilaku pelanggan: metode pembayaran dan jumlah item per nota.
5. Insight gabungan dan ringkasan eksekutif beserta rekomendasi bisnis.

## Temuan utama

- Omset tahunan Rp 550,9 juta dari 15.738 nota, rata-rata Rp 35.002 per kunjungan dan 1,81 item per nota.
- Omset memuncak pada Desember serta Mei sampai Juni, dan terendah pada Januari dan Februari, sekitar 45% di bawah bulan puncak.
- Sabtu dan Minggu menghasilkan omset sekitar 50% lebih tinggi daripada hari kerja, sedangkan Senin sampai Jumat relatif merata.
- Penjualan per jam berpola bimodal: ramai pukul 07.00 sampai 10.00 dan 15.00 sampai 18.00, paling sepi pukul 11.00 sampai 14.00.
- Es Kopi Susu adalah produk terlaris, baik dari jumlah terjual (5.093 cup) maupun omset (Rp 91 juta). Kategori Kopi menyumbang sekitar 44% omset.
- Nasi Goreng jarang dipesan tetapi berada di peringkat atas omset karena harganya, contoh produk "frekuensi rendah, nilai tinggi".
- QRIS adalah metode pembayaran yang paling banyak dipakai, sekitar 55% dari nota maupun omset.
- 45% nota hanya berisi satu item, yang menunjukkan peluang bundling dan upselling.

## Teknologi

- Python
- Pandas untuk manipulasi data dan agregasi deret waktu
- Matplotlib dan Seaborn untuk grafik
- Jupyter Notebook

## Struktur proyek

```
kopi-senja-sales-analysis/
├── kopi_senja_transaksi.csv    # dataset transaksi simulasi
├── analisis_kopi_senja.ipynb   # notebook analisis lengkap
└── docs/screenshots/           # gambar yang dipakai di README ini
```

## Memulai

```bash
git clone https://github.com/dimxdev/kopi-senja-sales-analysis.git
cd kopi-senja-sales-analysis
pip install pandas matplotlib seaborn jupyter
jupyter notebook analisis_kopi_senja.ipynb
```

Notebook juga dapat dibuka di VS Code. Jalankan sel secara berurutan dari atas ke bawah. Notebook membaca berkas CSV dari folder yang sama, jadi jalankan dari direktori utama repositori.

## Konteks

Proyek belajar pribadi, dibuat sebagai bagian dari transisi dari latar belakang Software Engineering menuju Data Analyst. Komentar di dalam notebook ditulis dalam bahasa Indonesia.
