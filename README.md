# ⚡ PLN Mobile — AntreEV 2.0 & Admin Command Center SPKLU

Prototipe interaktif terintegrasi untuk ekosistem pengisian kendaraan listrik (**SPKLU PLN**), menghubungkan **Aplikasi Pengguna (PLN Mobile — AntreEV 2.0)** dengan **Dasbor Operator Admin SPKLU** secara *real-time* dalam satu aplikasi web mandiri (*single-file architecture*).

## ✨ Fitur Utama

### 1. Aplikasi Pengguna (PLN Mobile — AntreEV 2.0)
- **Beranda Interaktif**: Carousel riwayat pengecasan, status saldo PLN Wallet, poin, voucher, dan menu layanan 3D PLN Mobile.
- **Pencarian & Filter SPKLU**: Pencarian lokasi *Charging Hub* terdekat dengan filter jenis konektor (`CCS2`, `CHAdeMO`, `Type 2 AC`, dan `Ultra Fast ≥100kW`).
- **Smart Queue Pass & Live En-Route Map**: Pengambilan nomor antrean virtual dengan animasi peta perjalanan menuju SPKLU serta hitung mundur panggilan slot.
- **QR Pod Scanner & Live Charging Telemetry**: Simulasi pemindaian QR *Charger Pod*, pemantauan persentase baterai (*SoC*), daya masuk (*kW*), biaya berjalan, serta pengaturan kecepatan simulasi (`1x`, `10x`, `50x`).
- **Garasi EV & Struk Digital**: Manajemen banyak kendaraan listrik milik pengguna dan struk transaksi digital otomatis.

### 2. Dasbor Admin Command Center SPKLU
- **Navigasi Per Stasiun Ringkas**: Perpindahan cepat antar-hub SPKLU menggunakan tombol panah (`‹` / `›`), indikator titik, dan dropdown status.
- **Telemetry Charger Pod Real-Time**: Pemantauan status setiap *charging bay* (`Tersedia`, `Sedang Mengisi`, `Gangguan`), tombol simulasi progres baterai, maupun *force-stop* operator.
- **Simulasi Antrean Dinamis**: Penambahan nomor antrean pengemudi EV secara otomatis seiring waktu maupun simulasi instan & *Walk-In Quick Charge*.

## 🚀 Cara Menjalankan
1. Unduh atau *clone* repositori ini:
   ```bash
   git clone https://github.com/adhiyasaa/antre_ev2.0.git
   ```
2. Buka file `index.html` langsung menggunakan peramban (*browser*) modern (Chrome, Edge, Safari, atau Firefox) tanpa memerlukan instalasi server tambahan.

## 🛠️ Teknologi yang Digunakan
- **HTML5 & Vanilla JavaScript (ES6+)** — Manajemen *state* reaktif tersinkronisasi melalui `localStorage`.
- **Tailwind CSS (CDN)** — Antarmuka responsif bergaya modern *mobile-first* & dasbor operator.
- **Custom SVG & CSS Animations** — Visualisasi peta rute *en-route*, radar geofence, dan laser pemindai QR.

---
Dikembangkan sebagai prototipe simulasi **AntreEV 2.0** oleh **Adhiyasa Satya**.