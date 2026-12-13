# Kopi Senja Sales Analysis

Analisis data penjualan UMKM coffee shop selama satu tahun penuh, mengungkap pola musiman, jam operasional ramai, performa produk, dan perilaku pelanggan — lengkap dengan rekomendasi bisnis yang dapat ditindaklanjuti.

## Tampilan

<p align="center">
  <img src="docs/screenshots/kopi-senja-sales-analysis-1.webp" width="100%" alt="Kopi Senja Sales Analysis" />
</p>
<p align="center">
  <img src="docs/screenshots/kopi-senja-sales-analysis-2.webp" width="49%" alt="Kopi Senja Sales Analysis" />
  <img src="docs/screenshots/kopi-senja-sales-analysis-3.webp" width="49%" alt="Kopi Senja Sales Analysis" />
</p>

## Tentang Project

"Kopi Senja" adalah studi kasus coffee shop (data simulasi) dengan 28.468 baris transaksi dari 15.738 nota penjualan, mencakup periode Juli 2025 hingga Juni 2026. Project ini dibuat untuk melatih kerangka berpikir Data Analyst dalam membaca data bisnis dari berbagai sudut pandang: waktu, produk, dan perilaku pelanggan.

Analisis dilakukan secara berlapis, mengikuti alur:
1. **Overview** — gambaran umum performa bisnis
2. **Waktu** — pola musiman (bulan), mingguan (hari), dan harian (jam)
3. **Produk** — performa menu dan kategori
4. **Perilaku Pelanggan** — metode pembayaran dan pola belanja
5. **Insight Gabungan** — rekomendasi bisnis menyeluruh

## Temuan Utama

**Omset tahunan mencapai Rp 550,9 juta** dari 15.738 transaksi, dengan rata-rata Rp 35.002 per kunjungan dan 1,81 item per nota.

**Pola musiman jelas dan dapat diprediksi** — omset memuncak di Desember (libur akhir tahun) serta Mei-Juni (Lebaran dan libur sekolah), sementara Januari-Februari menjadi titik terendah, sekitar 45% lebih rendah dibanding bulan puncak.

**Weekend mendominasi performa harian** — Sabtu dan Minggu menyumbang omset ~50% lebih tinggi dibanding hari kerja, sementara Senin-Jumat relatif merata tanpa hari yang menonjol sepi.

**Pola jam berbentuk bimodal** — dua puncak keramaian terjadi di pagi (07.00-10.00) dan sore (15.00-18.00), dengan jam 11.00-14.00 sebagai periode paling sepi.

**Es Kopi Susu adalah produk andalan**, unggul baik dari jumlah terjual (5.093 cup) maupun kontribusi omset (Rp 91 juta). Kategori Kopi secara keseluruhan menyumbang 44% dari total omset. Menariknya, Nasi Goreng meski jarang dipesan tetap masuk peringkat atas kontribusi omset karena harga jualnya tinggi — contoh produk "low frequency, high value".

**QRIS mendominasi metode pembayaran** (55% dari total transaksi dan omset), mengindikasikan kesiapan UMKM ini menghadapi tren cashless di Indonesia.

**Terdapat peluang upselling signifikan** — 45% transaksi hanya berisi satu item, membuka peluang strategi bundling untuk meningkatkan rata-rata item per nota.

## Tools & Library

- Python
- Pandas — manipulasi, agregasi, dan analisis data time-series
- Matplotlib & Seaborn — visualisasi data

## Struktur Project

```
kopi-senja-sales-analysis/
├── kopi_senja_transaksi.csv     # dataset transaksi
├── analisis_penjualan.ipynb     # notebook analisis lengkap
└── README.md
```

## Cara Menjalankan

1. Clone repository ini
2. Install dependencies: `pip install pandas matplotlib seaborn jupyter`
3. Buka `analisis_penjualan.ipynb` di Jupyter Notebook atau VS Code
4. Jalankan sel secara berurutan dari atas ke bawah

## Catatan

Dataset bersifat simulasi (synthetic data) yang dirancang menyerupai pola transaksi UMKM F&B di Indonesia secara realistis, dibuat untuk tujuan pembelajaran sebagai bagian dari proses transisi dari latar belakang Software Engineering menuju Data Analyst.
# kopi-senja-sales-analysis
