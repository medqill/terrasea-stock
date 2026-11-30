# DOKUMEN TEKNIS TERRASEA-STOCK
**WebGIS Stok Perikanan Pesisir Banten**  
*Production URL: [terrasea-stock.vercel.app](https://terrasea-stock.vercel.app)*

---

### Tim Pengembang & Pembimbing
**Dosen Pembimbing:** Luthfi Anzani, S.Pd., M.Si  
**Program Studi:** Sistem Informasi Kelautan, Kampus Daerah Serang  
**Institusi:** Universitas Pendidikan Indonesia (UPI)  
**Periode:** November 2026  

| Nama Pengembang | NIM | Peran Utama |
|---|---|---|
| **Aqill Argananta Meidy** | 2405103 | Website Developer (Fullstack & Spatial WebGIS) |
| **Devina Humaira Putri** | 2407471 | Ecosystem Knowledge Management |
| **Najla Syafa Kamila** | 2405934 | Design Graphic & UI/UX Design System |
| **Nazma Zahira Rahma** | 2402025 | Data & Machine Learning Pipeline |

---

## 1. Ringkasan Sistem

**terrasea-stock** adalah platform WebGIS analitik berbasis sains kelautan yang memetakan zona perairan pesisir Banten dan menyajikan estimasi kuota lestari **MSY** (*Maximum Sustainable Yield*) serta anjuran **TAC** (*Total Allowable Catch*) bulanan per zona, indikator kelimpahan untuk tiga kelompok ikan utama (*Pelagis Besar*, *Pelagis Kecil*, dan *Demersal*), fitur penentuan daerah penangkapan ikan (*Fisherman View*), evaluasi kesehatan ekosistem melalui radar multi-parameter, hingga modul pencatatan observasi lapangan.

### Istilah Kunci (Glosarium Konsisten)
| Istilah | Definisi Teknis Operasional |
|---|---|
| **MSY** | Hasil tangkapan maksimum lestari (*ton/bulan*) per kelompok ikan yang diturunkan melalui simulasi *effort sweep* model statistik/ML tanpa ekstrapolasi. |
| **TAC** | Batas tangkap kehati-hatian yang dianjurkan: $\text{TAC} = 0,8 \times \text{MSY}$ (dikonfigurasi pada `ml/config.yaml`). |
| **Hindcast** | Prediksi model pada periode uji historis kronologis (15% data uji) yang tidak dipakai saat pelatihan model, berfungsi sebagai bukti validasi akurasi (*goodness of fit*). |
| **Forecast** | Prakiraan tangkapan untuk bulan berikutnya (misal: November & Desember 2026), dilabeli terpisah dari hindcast. |
| **Zona Pesisir** | Poligon perairan hasil pengelompokan spasial pesisir (Z-01 s.d. Z-06), dengan kriteria ketat luas $\le 350\text{ ha}$ dan wajib bersinggungan dengan garis pantai. |
| **Indeks Kelimpahan** | Kelas relatif berbasis aturan kesesuaian habitat (*Sangat Berlimpah* ▲, *Berlimpah* =, *Kurang Berlimpah* ▼), bukan estimasi jumlah ekor/biomassa absolut. |
| **Fisherman View** | Fitur penandaan titik daerah penangkapan ikan (*fishing ground*) potensial harian yang tersebar dinamis di luar kawasan konservasi dan daratan. |
| **Radar Ekosistem** | Diagram jaring laba-laba 5 sumbu terintegrasi yang menilai kelimpahan stok, kesuburan klorofil, stabilitas suhu, ketenangan arus, dan margin batas kuota TAC. |

### Persona & Peran Pengguna
| Peran Pengguna | Kebutuhan Utama | Fitur / Halaman Utama |
|---|---|---|
| **Pengelola Perikanan (DKP Banten)** | Batas kuota tangkap bulanan per zona, status eksploitasi stok, rekomendasi aksi penangkapan, pemantauan zona konservasi | Marine Stock, Stock Prediction, Download Data |
| **Peneliti & Mahasiswa Kelautan** | Transparansi metrik akurasi model (RMSE, MAE), data oseanografi harian, korelasi parameter lingkungan, audit trail | Stock Prediction, Download Data, About |
| **Nelayan & Koperasi Perikanan** | Panduan fishing ground potensial per kelompok ikan (Fisherman View), arah/kecepatan arus, peringatan wilayah konservasi | Marine Stock (Fisherman View, Windrose) |
| **Administrator Platform** | Verifikasi pengguna, pencatatan data tangkapan & trip bulanan, manajemen API key bot, pemantauan log ingest | Dashboard (/dashboard) |

---

## 2. Diagram Struktur Sistem (UML)

### 2.1 UML Use Case Diagram
Diagram use case memetakan interaksi antara aktor pengguna dengan fungsionalitas utama sistem terrasea-stock:

```mermaid
flowchart LR
  %% Actors
  subgraph Actors [Aktor Pengguna]
    DKP["Pengelola Perikanan\n(DKP Banten)"]
    Peneliti["Peneliti /\nMahasiswa"]
    Nelayan["Nelayan / Pelaku\nUsaha Pesisir"]
    Admin["Administrator"]
    Bot["Bot Sensor /\nML Pipeline"]
  end

  %% System Boundary
  subgraph TerraseaStock ["Sistem WebGIS terrasea-stock"]
    UC1(["Eksplorasi Peta Oseanografi\n(SST, Chl-a, Arus)"])
    UC2(["Kunci Zona & Analisis\nAlokasi MSY / TAC"])
    UC3(["Aktivasi Fisherman View\n(Titik Potensi Fishing Ground)"])
    UC4(["Pantau Batas Wilayah\nKonservasi Ujung Kulon"])
    UC5(["Analisis Prediksi Stok &\nRadar Kesehatan Ekosistem"])
    UC6(["Unduh Laporan Data (.xlsx)"])
    UC7(["Pencatatan Observasi Bulanan\n(Catch & Effort)"])
    UC8(["Manajemen Akun & Kunci API"])
    UC9(["Ingest Data Observasi &\nPublikasi Artefak ML"])
  end

  DKP --> UC1
  DKP --> UC2
  DKP --> UC4
  DKP --> UC5
  DKP --> UC6

  Peneliti --> UC1
  Peneliti --> UC2
  Peneliti --> UC5
  Peneliti --> UC6

  Nelayan --> UC1
  Nelayan --> UC2
  Nelayan --> UC3
  Nelayan --> UC4

  Admin --> UC7
  Admin --> UC8
  Admin --> UC2

  Bot --> UC9
```

---

### 2.2 UML Activity Diagram

#### A. Alur Aktivitas Eksplorasi Marine Stock & Fisherman View
```mermaid
flowchart TD
  Start([Mulai]) --> LoginCheck{Pengguna Sudah Login?}
  LoginCheck -- Belum --> RedirectLogin[Arahkan ke /login]
  RedirectLogin --> LoginSuccess[Pengguna Berhasil Masuk] --> LoadMap
  LoginCheck -- Sudah --> LoadMap[Muat Halaman /marine-stock]

  LoadMap --> RenderBasemap[Tampilkan Peta Basemap & Daratan]
  RenderBasemap --> FetchZones[Ambil Poligon Zona Z-01 s.d Z-06]
  FetchZones --> UserSelectLayer[Pilih Layer Oseanografi: SST / Chl-a / Arus]
  UserSelectLayer --> UserTimeSlider[Geser Slider Rentang Waktu H-3 s.d H+3]
  UserTimeSlider --> ClickZone[Pengguna Mengklik Salah Satu Zona Perairan]

  ClickZone --> LockZone[Kunci Zona & Tampilkan Lockbar]
  LockZone --> ShowZonePinbox[Tampilkan Alokasi MSY/TAC & Ikan Dominan]
  LockZone --> ShowEcoBtn[Tampilkan Tombol Konservasi & Fisherman View]

  ShowEcoBtn --> ClickFisherman{Pengguna Klik\nFisherman View?}
  ClickFisherman -- Tidak --> ClickPoint[Klik Titik Bebas di Peta untuk Bilinear Lookup]
  ClickFisherman -- Ya --> FetchSpots[Panggil /api/fisherman-spots?zone_id&date]
  
  FetchSpots --> CalcFilter[Filter Spasial: Di Luar Daratan & Konservasi, Buffer 5 km]
  CalcFilter --> GreedyDispersion[Sebarkan Titik Potensi Min. Jarak 18 km]
  GreedyDispersion --> RenderPins[Tampilkan Pin: Merah Komposit, Biru Pelagis Besar,\nHijau Pelagis Kecil, Kuning Demersal]
  RenderPins --> ClickPin[Pengguna Klik Pin Fisherman]
  ClickPin --> ShowPinDetail[Tampilkan Ranking Spot, Kategori & Ikan Dominan]
  ShowPinDetail --> Selesai([Selesai])
  ClickPoint --> Selesai
```

#### B. Alur Aktivitas Stock Prediction & Radar Evaluasi
```mermaid
flowchart TD
  StartPred([Mulai]) --> OpenPredPage[Buka Halaman /stock-prediction]
  OpenPredPage --> SelectZoneDropdown[Pilih Zona pada Dropdown]
  SelectZoneDropdown --> FetchForecastAPI[Panggil API /api/forecast/:zoneId]
  FetchForecastAPI --> RenderCatchChart[Gambar Grafik Tangkapan Aktual vs Forecast vs MSY/TAC]
  
  RenderCatchChart --> ComputeMomentum[Hitung Momentum Tren 6 Bulan vs Forecast]
  ComputeMomentum --> RenderSparklines[Render SVG Sparkline & Badge Tren pada Tab Ikan]
  
  RenderSparklines --> ComputeRadarScores[Hitung Skor 5 Sumbu Ekosistem & Stok]
  ComputeRadarScores --> RenderRadar[Gambar Diagram Radar 5 Sumbu di Canvas]
  RenderRadar --> RenderCards[Render 5 Kartu Indikator & Skor Komposit 0-100]

  RenderCards --> SwitchFishTab{Pengguna Klik Tab\nKelompok Ikan Lain?}
  SwitchFishTab -- Ya --> UpdateMainChart[Perbarui Kurva Tangkapan & Sumbu Kuota Radar]
  UpdateMainChart --> RenderCards
  SwitchFishTab -- Tidak --> SwitchParamTab[Eksplorasi Tab Oseanografi Chl/SST/Arus & Windrose]
  SwitchParamTab --> EndPred([Selesai])
```

---

### 2.3 UML Sequence Diagram

#### A. Sequence Diagram: Fitur Fisherman View
```mermaid
sequenceDiagram
  autonumber
  actor User as Pengguna / Nelayan
  participant UI as Browser (map.js)
  participant Router as Express Router (/api/map.js)
  participant SpotEngine as Fisherman Engine (fisherman-spots.js)
  participant Cache as Memory Cache / DB (Turso)

  User->>UI: Klik Tombol "Fisherman View" pada Lockbar
  UI->>Router: GET /api/fisherman-spots?zone_id=Z-02&date=2026-11-20
  
  Router->>Cache: Cek Cache Spot (zone_id, date)
  alt Cache Tersedia (Hit)
    Cache-->>Router: Kembalikan Data Spot dari Cache
  else Cache Kosong (Miss)
    Router->>Cache: Ambil Poligon Zona, Batas Konservasi & Grid Oseanografi
    Cache-->>Router: Data Geometri & Nilai Grid
    Router->>SpotEngine: findFishermanSpots(zone, conservation, land, gridData, date)
    SpotEngine->>SpotEngine: Buat Grid Kandidat Spasial di Dalam Zona
    SpotEngine->>SpotEngine: Evaluasi Point-in-Polygon (Hindari Daratan & Konservasi)
    SpotEngine->>SpotEngine: Hitung Buffer Jarak Minimum (>= 5 km)
    SpotEngine->>SpotEngine: Hitung Skor Potensi & Ranking (Merah, Biru, Hijau, Kuning)
    SpotEngine->>SpotEngine: Terapkan Greedy Distance Separation (Min. 18 km)
    SpotEngine-->>Router: Array Titik Spot [red, blue x3, green x3, yellow x3]
    Router->>Cache: Simpan Hasil ke Memory Cache (TTL 1 Jam)
  end

  Router-->>UI: Response JSON { zone_id, date, spots: [...] }
  UI->>UI: Render Fisherman Markers (Merah, Biru, Hijau, Kuning) pada Pane 'fisherman'
  UI-->>User: Tampilkan Titik Rekomendasi di Atas Peta
  
  User->>UI: Klik Salah Satu Pin Fisherman
  UI-->>User: Tampilkan Pop-up Mini Pin: Ranking, Kategori Ikan & Spesies Dominan
```

#### B. Sequence Diagram: Stock Prediction & Analisis Radar
```mermaid
sequenceDiagram
  autonumber
  actor User as Pengguna / DKP
  participant UI as Browser (charts.js)
  participant Router as Express Router (/api/stock.js)
  participant DB as Turso libSQL (tabel artifacts)

  User->>UI: Pilih Zona "Z-01" pada Dropdown
  UI->>Router: GET /api/forecast/Z-01
  Router->>DB: Query tabel artifacts (name = 'forecast:Z-01')
  DB-->>Router: Data JSON { series, params_daily, params_forecast, metrics, model_version }
  Router-->>UI: Response JSON Forecast Artefak

  par Render Grafik Tangkapan
    UI->>UI: drawMain(): Gambar Tangkapan Aktual, Forecast 2 Bulan, MSY, TAC
  and Render Sparklines & Tren
    UI->>UI: updateFishTabsTrends(): Buat SVG Sparkline & Badge (▲, =, ▼)
  and Render Radar Ekosistem
    UI->>UI: computeEcosystemScores(): Normalisasi 5 Sumbu (Stok, Chl, SST, Arus, Kuota)
    UI->>UI: drawRadar(): Render Chart.js Radar & 5 Kartu Indikator
  and Render Oseanografi Harian
    UI->>UI: drawSub(): Grafik 30 Hari + Proyeksi Harian & SVG Windrose
  end

  UI-->>User: Tampilan Interaktif Siap Digunakan
```

---

## 3. Arsitektur Teknis Sistem

### 3.1 Prinsip Desain
1. **ML Berjalan Offline via GitHub Actions; Web Menyajikan Hasil:** Seluruh pemodelan Random Forest/PLS, klasterisasi zona spasial, kesesuaian habitat, dan interpolasi IDW dikerjakan secara terjadwal. Express murni bertindak sebagai penyaji data berperforma tinggi.
2. **Satu Sumber Kebenaran Angka:** Nilai MSY, TAC, dan kelas kelimpahan bersumber mutlak dari tabel `artifacts` (pipeline `ml/`). Frontend dan route server dilarang keras mengkalkulasi ulang formula stok.
3. **Penyajian Cepat & Hemat Memori:** Menggunakan caching in-memory berlapis (TTL 60 detik untuk artefak, TTL 1 jam untuk titik nelayan) dengan mekanisme *fail-open* pada limiter Upstash Redis.
4. **Isolasi Keamanan:** Seluruh halaman tampilan dinamis ditempatkan di folder `views/` di luar `public/` agar terlindungi dari CDN publik Vercel dan wajib divalidasi oleh middleware `requireAuth`.

### 3.2 Stack Teknologi Terpasang
| Lapisan | Komponen & Versi | Peran Teknis |
|---|---|---|
| **Runtime & Backend** | Node.js 22 LTS, Express 4.x | Web server HTTP, routing domain, session management |
| **Database** | Turso libSQL (`@libsql/client`) | Penyimpanan relational awan (SQLite-compatible) & lokal `file:data/local.db` |
| **Distributed Cache & Limiter** | Upstash Redis (`@upstash/ratelimit`) | Pembatasan laju request (sliding window), proteksi brute force & DDoS |
| **Frontend Framework-less** | Vanilla JavaScript (ES Module native) | Logika interaktif DOM tanpa overhead compiler/bundler |
| **Peta Spasial (WebGIS)** | Leaflet 1.9.4 (Self-hosted) | Manipulasi layer vektor GeoJSON, custom panes, tile layer MapTiler |
| **Visualisasi Statistik** | Chart.js 4.4.1 (Self-hosted UMD) | Rendering grafik garis tangkapan, forecast, radar ekosistem 5 sumbu |
| **Pipeline Data & ML** | Python 3.11 (Scikit-Learn, Pandas, GeoPandas) | Ekstraksi fitur lag, regresi tangkapan, interpolasi spasial IDW |
| **Infrastruktur Deploy** | Vercel Serverless (Region `sin1`), GitHub Actions | Hosting aplikasi web dan automasi sinkronisasi artefak |

### 3.3 Penataan Z-Index Layer Peta (Bawah ke Atas)
Urutan pane peta Leaflet dirancang presisi pada `public/js/mapkit.js` untuk mencegah bentrokan visual antar layer:
```
[Daratan Indonesia (land.geojson)]      <- Pane 'tilePane' / z-index tertinggi (tidak interaktif)
   ▲
[Pinbox Titik Klik Pengguna]           <- Pane 'pin' (z-index: 460)
   ▲
[Fisherman View Spots]                 <- Pane 'fisherman' (z-index: 450, titik tangkap berwarna)
   ▲
[Zona Konservasi Ujung Kulon]          <- Pane 'conservation' (z-index: 445, garis batas terproteksi)
   ▲
[Poligon Zona Pesisir Z-01 s.d Z-06]   <- Pane 'zones' (z-index: 440, interaktif)
   ▲
[Poligon Terumbu Karang & Lamun]       <- Pane 'eco' (z-index: 430)
   ▲
[Grid Interpolasi IDW Oseanografi]     <- Pane 'overlayPane' (z-index: 400, opasitas 0,75)
   ▲
[Basemap MapTiler Dataviz Dark]        <- Pane 'tilePane' (dasar peta)
```

---

## 4. Fitur-Fitur Utama Terkini

### 4.1 Marine Stock & Nelayan (Fisherman View)
* **Kunci Zona & Alokasi Kuota:** Saat pengguna memilih zona di peta pesisir, sidebar terkunci dan menampilkan alokasi MSY, TAC, serta ikan dominan.
* **Kawasan Konservasi Laut (KKP Ujung Kulon):** Menampilkan batas kawasan konservasi laut berbasis MultiPolygon riil (`public/geo/wilayah-konservasi.geojson`). Layer ini dirancang tetap persisten saat zona dikunci agar pengguna/nelayan menyadari wilayah terlarang tangkap.
* **Fisherman View Dinamis:**
  * Tombol sakelar (*toggle*) muncul saat zona dikunci.
  * Menghitung titik potensial secara dinamis mengikuti **tanggal slider harian H-3 s.d H+3** (memanfaatkan data klorofil, suhu, dan arus harian `dgrid`).
  * **Aturan Spasial Bebas Pelanggaran:** Titik dilarang berada di daratan, dilarang berada di kawasan konservasi, wajib berjarak aman minimal 5 km dari garis batas konservasi dan pantai.
  * **Sebaran Spasial Optimal:** Memakai algoritma *greedy separation* dengan jarak pisah minimal **18 km** antar titik agar penanda tidak menumpuk di satu lokasi.
  * **Kode Warna & Hirarki:**
    * **Merah (1 titik):** Potensi kelimpahan maksimal (komposit terbaik seluruh kelompok).
    * **Biru (maks 3 titik):** Potensi terbaik kelompok *Pelagis Besar* (ranking #1, #2, #3).
    * **Hijau (maks 3 titik):** Potensi terbaik kelompok *Pelagis Kecil* (ranking #1, #2, #3).
    * **Kuning (maks 3 titik):** Potensi terbaik kelompok *Demersal* (ranking #1, #2, #3).
  * **Interaksi Mini Pin Body:** Klik pin menampilkan nama ikan dominan, ranking spot, dan deskripsi peruntukan kelompok ikan.

### 4.2 Stock Prediction & Visual Statistik Interaktif
* **Grafik Tangkapan vs Kuota Lestari:** Menampilkan deret waktu 12 bulan terakhir tangkapan aktual, kurva *Hindcast*, proyeksi *Forecast* 2 bulan ke depan (November & Desember 2026), garis batas lestari *MSY*, dan garis batas tangkap anjuran *TAC*.
* **Transparansi Evaluasi Model:** Menampilkan nilai akurasi evaluasi data uji riil berupa **RMSE**, **MAE**, jumlah data uji ($n$), dan versi model (`RF-v1.0`).
* **Sparkline & Momentum Tren Cepat (Fitur 5):**
  * Di samping label tab kelompok ikan (*Pelagis Besar*, *Pelagis Kecil*, *Demersal*), terpasang kurva mini vektor SVG 6 bulan terakhir.
  * Badge tren cepat dengan simbol dan warna: `▲ +X%` (Hijau: naik), `= X%` (Kuning: stabil), `▼ -X%` (Merah: turun).
* **Spider / Radar Chart Kesehatan Ekosistem (Fitur 3):**
  * Evaluasi multi-parameter 5 sumbu (Kelimpahan Stok, Klorofil-a, Stabilitas Suhu SST, Ketenangan Arus, dan Margin Keamanan TAC).
  * Menghasilkan **Skor Komposit Ekosistem (0–100)** beserta *status badge* otomatis (`▲ Kondisi Sangat Baik`, `= Kondisi Moderat`, atau `▼ Perlu Waspada`).
  * Didampingi 5 kartu metrik dengan visual bar progresif yang responsif terhadap perpindahan tab kelompok ikan.
* **Dinamika Oseanografi Harian:** Grafik harian 30 hari observasi + proyeksi 1/3/7 hari untuk klorofil, suhu, dan kecepatan arus, dilengkapi diagram arah arus **Mawar Angin (Windrose)**.

### 4.3 Download Data
* Unduhan file `.xlsx` komprehensif mencakup data deret waktu, lembar alokasi zona, dan lembar metadata resmi (sumber, versi model, penanda limitasi sains).

### 4.4 Dashboard Kendali & Pencatatan Bulanan
* **Monitoring Status Sistem:** Memantau jumlah akun aktif, antrean verifikasi, status artefak aktif, dan riwayat unduhan.
* **Formulir Pencatatan Bulanan (Tangkapan & Effort):**
  * Modul entri data tangkapan basah (*Pelagis Besar*, *Pelagis Kecil*, *Demersal* dalam kg) ke tabel `obs_catch`.
  * Modul entri data upaya penangkapan (*Jumlah Trip* dan *Kategori Alat Tangkap*) ke tabel `obs_effort`.
  * Dilengkapi pill status dinamis yang mendeteksi apakah data bulan dan wilayah yang dipilih sudah tercatat di basis data atau belum.
  * Penataan layout menggunakan `.record-fieldset` yang mencegah *text overflow* pada resolusi layar apa pun.
* **Manajemen Keamanan:** Pembuatan kunci API bot berskala hak akses (*scoped API keys*) dan audit log aktivitas ingest.

---

## 5. Struktur Basis Data (ERD)

Basis data terrasea-stock terdiri atas 14 tabel yang dikelompokkan ke dalam 3 domain utama:

```mermaid
erDiagram
  users ||--o{ sessions : "memiliki"
  users ||--o{ email_tokens : "diberikan"
  users ||--o{ download_log : "merekam"
  
  regions ||--o{ obs_catch : "mencakup"
  regions ||--o{ obs_catch_species : "mencakup"
  regions ||--o{ obs_effort : "mencakup"
  
  stations ||--o{ obs_ocean : "mencatat"
  
  api_keys ||--o{ ingest_log : "mengotorisasi"

  users {
    text id PK
    text name
    text email UK
    text password_hash
    text salt
    text role
    text status
    text created_at
  }

  sessions {
    text id PK
    text user_id FK
    text created_at
    text last_activity
  }

  email_tokens {
    text token_hash PK
    text user_id FK
    text expires_at
    text used_at
  }

  regions {
    text code PK
    text name
  }

  stations {
    text id PK
    real lon
    real lat
  }

  obs_ocean {
    text station_id PK, FK
    text date PK
    real chl
    real sst
    real uo
    real vo
    text api_key_id
  }

  obs_catch {
    text region PK, FK
    text month PK
    text fish_group PK
    real catch_kg
    text api_key_id
  }

  obs_effort {
    text region PK, FK
    text month PK
    text gear PK
    integer trips
    text api_key_id
  }

  artifacts {
    text name PK
    text month
    text model_version
    text generated_at
    integer is_fixture
    text content
    text updated_at
  }

  api_keys {
    text id PK
    text name
    text key_hash UK
    text scopes
    text created_at
    text last_used_at
    text revoked_at
  }
```

---

## 6. Referensi Endpoint API Terkini

Seluruh endpoint berada di bawah prefiks `/api` dan wajib memiliki cookie sesi bertanda tangan (kecuali autentikasi publik):

| Metode | Jalur Endpoint | Akses & Limit | Deskripsi & Fungsi |
|---|---|---|---|
| `POST` | `/api/auth/register` | Publik (5/jam) | Pendaftaran akun baru, pengiriman email aktivasi token |
| `GET` | `/api/auth/verify?token=` | Publik | Verifikasi tautan email dan aktivasi akun pengguna |
| `POST` | `/api/auth/login` | Publik (10/15m) | Masuk sistem, inisialisasi cookie sesi HttpOnly |
| `POST` | `/api/auth/logout` | Sesi aktif | Menghapus sesi aktif dari database dan klien |
| `GET` | `/api/auth/me` | Sesi aktif | Informasi profil sesi aktif & heartbeat sliding expiration |
| `GET` | `/api/zones?month=` | Sesi aktif | GeoJSON poligon zona pesisir Z-01 s.d Z-06 beserta alokasi MSY/TAC |
| `GET` | `/api/ecosystem` | Sesi aktif | GeoJSON poligon sebaran terumbu karang dan padang lamun |
| `GET` | `/api/land` | Sesi aktif | GeoJSON batas daratan pesisir untuk masking |
| `GET` | `/api/grids/:var?month=` | Sesi aktif | Data matriks grid spasial bulanan (SST, Chl-a, Arus) |
| `GET` | `/api/point?lat=&lng=&month=`| Sesi aktif | Interpolasi bilinear nilai oseanografi & kelimpahan titik klik |
| `GET` | `/api/fisherman-spots` | Sesi aktif | **Endpoint Titik Nelayan:** Menghasilkan kandidat fishing ground harian dinamis bebas daratan/konservasi |
| `GET` | `/api/forecast/:zoneId` | Sesi aktif | Deret waktu hindcast/forecast, metrik RMSE/MAE, dan data 30 hari |
| `GET` | `/api/download` | Sesi aktif (20/10m) | Ekspor file laporan tabular format `.xlsx` multi-sheet |
| `GET` | `/api/admin/stats` | Role Admin | Ringkasan statistik akun, model aktif, dan log sistem |
| `GET` | `/api/admin/monthly-record/status` | Role Admin | Cek status ketersediaan data bulanan di tabel `obs_catch` & `obs_effort` |
| `POST`| `/api/admin/monthly-record` | Role Admin | Simpan entri observasi bulanan (catch & trip) ke database |
| `GET` | `/api/admin/api-keys` | Role Admin | Daftar kunci API bot ingest yang aktif dan dicabut |
| `POST`| `/api/admin/api-keys` | Role Admin | Penerbitan kunci API bot baru berawalan `tsk_` |
| `POST`| `/api/ingest/*` | Bearer Token Bot | Endpoint ingest atomik observasi harian/bulanan (maks 500 baris) |
| `PUT` | `/api/ingest/artifacts/:name`| Bearer Token Bot | Publikasi artefak keluaran pipeline ML ke tabel `artifacts` |

---

## 7. Verifikasi Kualitas & Definition of Done

Platform terrasea-stock telah diverifikasi secara ketat melalui rangkaian pengujian otomatis dan audit kepatuhan desain:
1. **Automated Unit & Integration Tests:** 50 dari 50 pengujian lulus (`npm test`) menggunakan basis data lokal sementara (`file:data/local.db`), mencakup validasi isolasi route, sliding session, kalkulasi rumus Haversine, rate limit, dan API contract.
2. **Skema Artefak Valid:** Lulus validasi kontrak data (`npm run validate`) untuk seluruh artefak zona, ekosistem, forecast, dan 66 grid harian.
3. **Audit Desain & Kontras:**
   - 100% menggunakan token CSS semantik dari `public/css/tokens.css` tanpa hardcoded hex di komponen.
   - Status kelimpahan dan tren momentum wajib menyertakan simbol dan warna (`▲`, `=`, `▼`).
   - Bebas dari emoji grafis, tanpa efek glassmorphism, dan tipografi menggunakan keluarga font ilmiah mandiri (*Fraunces*, *IBM Plex Sans*, *IBM Plex Mono*).
4. **Responsivitas Multi-Perangkat:** Tata letak teruji adaptif pada resolusi 360 px (smartphone), 768 px (tablet / bottom-sheet mode), dan 1280 px (desktop layar penuh).

