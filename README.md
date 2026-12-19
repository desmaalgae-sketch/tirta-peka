# TIRTA-PEKA

Prototipe web untuk menjelajahi kehilangan air (*non-revenue water*, NRW) 398 BUMD Air Minum Indonesia tahun buku 2019–2022, dengan simulator untuk Perumda Tirtayasa Kota Pekalongan.

## Isi

- `index.html`: seluruh tampilan, tanpa pustaka luar
- `data/data.js`: data ringkas dan model XGBoost untuk simulator
- `data/panel_bumd.csv`: panel hasil ekstraksi

Unduh repositori lalu buka `index.html` untuk menjalankannya tanpa internet.

## Batasan

Data berhenti di 2022. Model hanya menjelaskan sekitar 24% variasi NRW (R² 0,237, validasi per BUMD) dan menunjukkan asosiasi, bukan sebab-akibat. Ini bukan pemantau kebocoran langsung.

## Sumber

Olahan dari Buku Kinerja BUMD Air Minum edisi 2022 dan 2023, Kementerian PU ([data.pu.go.id](https://data.pu.go.id)). Bukan situs resmi Kementerian PU atau Perumda Tirtayasa.

Kode dan halaman ini disusun dengan bantuan AI (Claude).
