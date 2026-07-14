# Sistem Optimasi Rute Dinamis untuk Pengiriman Paket

Sistem optimasi rute pengiriman berbasis algoritma ACO (Ant Colony Optimization) dengan visualisasi peta interaktif untuk wilayah Kabupaten Gresik, Jawa Timur.

## Fitur Utama

- ✅ Optimasi rute menggunakan algoritma ACO (MealPy)
- 🗺️ Visualisasi peta interaktif berbasis Folium
- 🛣️ Perhitungan jarak berbasis jaringan jalan nyata (OSRM API)
- ⏰ Mendukung constraint time window dan prioritas paket
- 🚫 Penanganan penutupan jalan dinamis
- 📊 Analisis konvergensi dan perbandingan dengan baseline
- 💾 Penyimpanan histori optimasi ke database SQLite

## Instalasi

1. Clone repository ini
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Jalankan aplikasi:
   ```bash
   streamlit run app.py
   ```

## Struktur Proyek

```
optimasi-rute-gresik/
├── app.py                      # Entry point Streamlit
├── requirements.txt            # Daftar dependensi
├── .env                        # Konfigurasi environment
├── core/                       # Modul inti
├── visualization/              # Modul visualisasi
├── database/                   # Modul database
├── data/                       # Dataset
└── output/                     # Hasil ekspor
```

## Teknologi

- **Framework**: Streamlit
- **Algoritma AI**: MealPy (ACO-Original)
- **Routing**: OSRM API
- **Map Sampling**: OSMnx
- **Visualization**: Folium
- **Database**: SQLite

## Parameter ACO

- Jumlah semut (n_ants): 20
- Iterasi maksimum: 200
- Alpha (α): 1.0
- Beta (β): 2.0
- Rho (ρ): 0.5
- Q: 100

## Kontributor

Sistem ini dikembangkan sebagai bagian dari penelitian optimasi rute pengiriman paket last-mile di Kabupaten Gresik.
# UAS-MachineLearning
