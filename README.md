# Analisis Penerapan Genetic Algorithm dan Particle Swarm Optimization dalam Optimasi Rute Pengiriman Barang dengan Kendala Kapasitas Kendaraan (CVRP)

Repositori ini berisi implementasi, pengujian, dan analisis komparatif antara **Genetic Algorithm (GA)** dan **Particle Swarm Optimization (PSO)** dalam menyelesaikan **Capacitated Vehicle Routing Problem (CVRP)** menggunakan Python, lengkap dengan pembanding **OR-Tools** dan nilai solusi acuan *benchmark*.

## Anggota Kelompok
- **Alya Nabila Tamam** (NIM: `24031554099`)
- **Oktavia M. Lumban Batu** (NIM: `24031554147`)
- **Nurlaila Lutfi Azizah** (NIM: `24031554205`)

**Program Studi:** S1 Sains Data, FMIPA, Universitas Negeri Surabaya (2026)

## Pembagian Kontribusi
- **Laila:** Pengumpulan & *preprocessing* dataset CVRPLIB, pembentukan matriks jarak `EUC_2D`, fungsi *decoder* rute & perhitungan jarak, validasi solusi/kapasitas/kelayakan, serta rekap hasil eksperimen.
- **Okta:** Representasi kromosom GA, inisialisasi populasi, fungsi *fitness*, *tournament selection*, *Order Crossover (OX)*, *swap mutation*, *elitism*, pengujian GA, serta *tuning* & analisis sensitivitas parameter GA.
- **Alya:** Representasi partikel PSO, inisialisasi posisi & kecepatan, *random-key decoding*, fungsi *fitness*, pembaruan `Pbest`/`Gbest`/kecepatan/posisi, pengujian PSO, serta *tuning* & analisis sensitivitas parameter PSO.
- **Pengerjaan Bersama:** Integrasi *pipeline* GA & PSO, pengujian kelayakan solusi, eksperimen 10 *run* per *instance*, perbandingan kualitas solusi & waktu komputasi (termasuk OR-Tools), grafik konvergensi, visualisasi rute terbaik, penyusunan laporan, dan finalisasi repositori.

## Dataset Uji (Augerat Set B)
Pengujian dilakukan pada 4 *instance* *benchmark* (`EUC_2D`, kapasitas kendaraan `Q = 100`):
- `B-n31-k5`: 30 pelanggan, 5 kendaraan, nilai acuan `672`
- `B-n34-k5`: 33 pelanggan, 5 kendaraan, nilai acuan `788`
- `B-n35-k5`: 34 pelanggan, 5 kendaraan, nilai acuan `955`
- `B-n38-k6`: 37 pelanggan, 6 kendaraan, nilai acuan `805`

## Struktur Utama Notebook
1. **Preprocessing Dataset CVRP:** *parsing* file `.vrp`, validasi metadata/depot/*demand*, pembentukan matriks jarak bulat `floor(d + 0.5)`, dan ekspor `dataset_summary.csv` serta matriks jarak tiap *instance*.
2. **Fungsi Dasar CVRP:** perhitungan jarak rute/total, perhitungan *gap*, `validate_solution`, `evaluate_solution`, `split_decoder` (DP), dan `random_key_to_order`.
3. **Implementasi & Eksperimen GA:** konfigurasi (`pop=50`, `gen=200`, `cr=0.9`, `mr=0.15`, `elitism=2`, `seed=42`), pengujian tunggal & 10 *run*, sensitivitas parameter, visualisasi rute/konvergensi, serta pembanding OR-Tools.
4. **Implementasi & Eksperimen PSO:** konfigurasi (`swarm=50`, `iter=200`, `w=0.7`, `c1=1.5`, `c2=1.5`, `vmax=0.2`, `seed=42`), pengujian tunggal & 10 *run*, sensitivitas parameter, dan visualisasi rute/konvergensi.
5. **Benchmarking & Analisis Kompleksitas:** perbandingan performa GA, PSO, dan OR-Tools, evaluasi kecepatan konvergensi serta waktu komputasi, analisis kompleksitas waktu & ruang (Big-O), dan penyimpanan file CSV hasil eksperimen.

## Cara Menjalankan
1. Buka *notebook* di Google Colab atau lingkungan Python 3 dengan pustaka `numpy`, `pandas`, `matplotlib`, dan `ortools`.
2. Pastikan folder `Dataset/` berisi file `.vrp` (`B-n31-k5.vrp`, `B-n34-k5.vrp`, `B-n35-k5.vrp`, `B-n38-k6.vrp`) dan path direktori sudah sesuai.
3. Jalankan *cell* secara berurutan dari bagian *preprocessing* hingga bagian *benchmarking* dan ekspor hasil.
