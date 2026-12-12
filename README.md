# Analisis Penerapan Genetic Algorithm dan Particle Swarm Optimization dalam Optimasi Rute Pengiriman Barang dengan Kendala Kapasitas Kendaraan (CVRP)

Repositori ini berisi implementasi, pengujian, dan analisis komparatif antara **Genetic Algorithm (GA)** dan **Particle Swarm Optimization (PSO)** dalam menyelesaikan **Capacitated Vehicle Routing Problem (CVRP)** menggunakan Python, lengkap dengan pembanding **OR-Tools** dan nilai solusi acuan *benchmark*.

## Anggota Kelompok
- **Alya Nabila Tamam** (NIM: `24031554099`)
- **Oktavia M. Lumban Batu** (NIM: `24031554147`)
- **Nurlaila Lutfi Azizah** (NIM: `24031554205`)

**Program Studi:** S1 Sains Data, FMIPA, Universitas Negeri Surabaya (2026)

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

## Pembahasan Hasil Akhir

### 1. Perbandingan Kualitas Solusi dan GAP terhadap Nilai Acuan
Berdasarkan pengujian 10 *run* per *instance* (populasi/swarm `50`, `200` generasi/iterasi, kapasitas kendaraan `Q = 100`), **Genetic Algorithm (GA)** konsisten menghasilkan jarak tempuh terbaik yang lebih pendek dan *GAP* terhadap nilai acuan yang lebih kecil dibandingkan **Particle Swarm Optimization (PSO)** pada seluruh *instance*:
- **B-n31-k5 (acuan `672`):** GA mencapai jarak terbaik `681.0` (*GAP* `1.34%`), mengungguli PSO terbaik `703.0` (*GAP* `4.61%`), sementara OR-Tools mencapai `672` (*GAP* `0.00%`).
- **B-n34-k5 (acuan `788`):** GA mencapai `868.0` (*GAP* `10.15%`) dibanding PSO `924.0` (*GAP* `17.26%`), sedangkan OR-Tools mencapai `788` (*GAP* `0.00%`).
- **B-n35-k5 (acuan `955`):** GA mencapai `1029.0` (*GAP* `7.75%`) dibanding PSO `1100.0` (*GAP* `15.18%`), sedangkan OR-Tools mencapai `955` (*GAP* `0.00%`).
- **B-n38-k6 (acuan `805`):** GA mencapai `844.0` (*GAP* `4.84%`) dibanding PSO `981.0` (*GAP* `21.86%`), sedangkan OR-Tools mencapai `807` (*GAP* `0.25%`).

Perbedaan ini terjadi karena representasi permutasi langsung pada GA dipadukan dengan *Order Crossover (OX)* dan *swap mutation* lebih adaptif mempertahankan urutan pelanggan yang baik pada ruang solusi diskret CVRP, sedangkan PSO bekerja pada ruang kontinu *random-key* sehingga pemetaan posisi ke urutan pelanggan melalui *sorting* lebih mudah mengalami pergeseran urutan saat partikel tertarik menuju *pbest* dan *gbest*. Sementara itu, *solver* **OR-Tools** dengan *Guided Local Search* mencapai solusi paling mendekati/sama dengan nilai acuan pada keempat *instance*, tetapi dengan waktu batas pencarian yang jauh lebih lama (`30` detik per *instance*).

### 2. Kelayakan Rute dan Stabilitas Multi-Run
Seluruh solusi yang dihasilkan oleh GA maupun PSO pada pengujian 10 *run* memenuhi seluruh batasan kelayakan CVRP (`100%` *feasible*): setiap pelanggan dikunjungi tepat satu kali, depot tidak muncul di tengah rute, jumlah rute tidak melebihi batas kendaraan `K`, dan total muatan tiap rute tidak melampaui kapasitas `100`.

Dari sisi kestabilan hasil pada 10 *run*:
- **GA** memiliki rata-rata jarak (`Average`) dan standar deviasi (`Std_Dev`) yang lebih baik dan lebih stabil daripada PSO di semua *instance* (misalnya pada `B-n31-k5`: rata-rata `719.8` dengan `Std_Dev` `25.280` pada GA vs. rata-rata `761.1` dengan `Std_Dev` `45.931` pada PSO; pada `B-n38-k6`: rata-rata `904.5` dengan `Std_Dev` `33.281` pada GA vs. rata-rata `1076.2` dengan `Std_Dev` `86.869` pada PSO)[cite: 2.2].
- Variasi antar-*seed* pada kedua algoritma tetap ada karena sifat stokastik pencarian metaheuristik, namun penyebaran hasil PSO cenderung lebih lebar terutama pada *instance* berukuran lebih besar (`B-n35-k5` dan `B-n38-k6`)[cite: 2.2].

### 3. Efisiensi Waktu Komputasi dan Sensitivitas Parameter
- **Waktu komputasi:** GA jauh lebih cepat dibandingkan PSO pada seluruh *instance* (rata-rata sekitar `2.99–4.76` detik pada GA vs. `13.41–18.53` detik pada PSO pada rekap 10 *run*)[cite: 2.2]. Selain pemanfaatan *cache* evaluasi kromosom berulang pada GA, pembaruan posisi kontinu dan evaluasi penuh per partikel pada PSO menambah beban komputasi.
- **Sensitivitas parameter:**
  - Pada **GA** (`B-n31-k5`), ukuran populasi yang lebih besar (`50` dibanding `30`) dengan *crossover rate* tinggi (`0.9`) dan mutasi moderat (`0.1`) memberikan rata-rata jarak yang lebih rendah (`694.333`) serta deviasi yang lebih kecil (`11.060`), menunjukkan keseimbangan eksplorasi dan eksploitasi yang lebih baik[cite: 2.2].
  - Pada **PSO** (`B-n31-k5`), performa sangat dipengaruhi oleh ukuran *swarm*, bobot inersia (`w`), serta keseimbangan faktor kognitif (`c1`) dan sosial (`c2`), dengan kombinasi `Swarm Size = 40, w = 0.7, c1 = 2.0, c2 = 1.0` menghasilkan rata-rata terendah (`799.333`) dan solusi terbaik (`713.0`) pada uji sensitivitas tersebut[cite: 2.2].

### 4. Implikasi Praktis
Untuk kebutuhan optimasi rute CVRP dengan waktu komputasi singkat dan kualitas solusi metaheuristik yang lebih konsisten, **GA** lebih unggul dibanding **PSO** pada dataset uji yang digunakan. Apabila waktu komputasi lebih longgar dan prioritas utamanya adalah kualitas solusi paling dekat dengan nilai optimal, **OR-Tools** menjadi acuan pembanding yang sangat kuat, atau dapat dikombinasikan dengan *local search* lanjutan pada metaheuristik untuk memperkecil *GAP* lebih jauh.
