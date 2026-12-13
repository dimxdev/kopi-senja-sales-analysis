**English** | [Bahasa Indonesia](README.id.md)

# Kopi Senja Sales Analysis

An analysis of one full year of sales data from a small coffee shop (an SME, or UMKM in Indonesian), "Kopi Senja". The work is done in a Jupyter Notebook with Python and Pandas and looks at seasonal patterns, busy hours, product performance, and customer behavior, then ends with business recommendations.

The data is simulated. It was made to resemble the transaction pattern of a small food and beverage business in Indonesia, and it covers 28,468 transaction rows from 15,738 receipts between July 2025 and June 2026. The project is a practice exercise in how a Data Analyst reads business data from several angles: time, product, and customer.

## Screenshots

<p align="center">
  <img src="docs/screenshots/kopi-senja-sales-analysis-1.webp" width="100%" alt="Kopi Senja Sales Analysis" />
</p>
<p align="center">
  <img src="docs/screenshots/kopi-senja-sales-analysis-2.webp" width="49%" alt="Kopi Senja Sales Analysis" />
  <img src="docs/screenshots/kopi-senja-sales-analysis-3.webp" width="49%" alt="Kopi Senja Sales Analysis" />
</p>

## Dataset

`kopi_senja_transaksi.csv` has one row per item on a receipt, with these columns: `transaksi_id`, `tanggal` (date), `waktu` (time), `hari` (day name), `menu`, `kategori` (category), `qty`, `harga_satuan` (unit price), `subtotal`, `metode_bayar` (payment method), and `promo`.

- 12 menu items in three categories: Kopi (coffee), Non-Kopi, and Makanan (food).
- Payment methods: QRIS, Tunai (cash), and Debit.
- Dates from 1 July 2025 to 30 June 2026.

## Analysis flow

The notebook `analisis_kopi_senja.ipynb` works in layers:

1. Overview: total revenue, number of receipts, and average spend per visit.
2. Time patterns: revenue per month, per day of the week, and per hour.
3. Products: best sellers by quantity and by revenue, and performance per category.
4. Customer behavior: payment methods and the number of items per receipt.
5. Combined insights and an executive summary with business recommendations.

## Key findings

- Annual revenue is Rp 550.9 million from 15,738 receipts, an average of Rp 35,002 per visit and 1.81 items per receipt.
- Revenue peaks in December and in May to June, and is lowest in January and February, roughly 45% below the peak months.
- Saturday and Sunday bring about 50% more revenue than a weekday, while Monday to Friday are fairly even.
- Hourly sales are bimodal: busy at 07.00 to 10.00 and 15.00 to 18.00, quietest at 11.00 to 14.00.
- Es Kopi Susu is the best seller by both quantity (5,093 cups) and revenue (Rp 91 million). The Kopi category makes up about 44% of revenue.
- Nasi Goreng is ordered rarely but ranks high in revenue because of its price, a "low frequency, high value" item.
- QRIS is the most used payment method, at about 55% of receipts and of revenue.
- 45% of receipts contain only one item, which points to an opportunity for bundling and upselling.

## Tech stack

- Python
- Pandas for data manipulation and time-series aggregation
- Matplotlib and Seaborn for charts
- Jupyter Notebook

## Project structure

```
kopi-senja-sales-analysis/
├── kopi_senja_transaksi.csv    # simulated transaction dataset
├── analisis_kopi_senja.ipynb   # full analysis notebook
└── docs/screenshots/           # images used in this README
```

## Getting started

```bash
git clone https://github.com/dimxdev/kopi-senja-sales-analysis.git
cd kopi-senja-sales-analysis
pip install pandas matplotlib seaborn jupyter
jupyter notebook analisis_kopi_senja.ipynb
```

You can also open the notebook in VS Code. Run the cells in order from top to bottom. The notebook reads the CSV from the same folder, so start it from the repository root.

## Context

Personal learning project, made as part of a transition from a Software Engineering background toward Data Analyst work. The notebook commentary is written in Indonesian.
