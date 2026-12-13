# Simulasi Peretasan Mobil

Visualisasi 3D interaktif yang menjelaskan **bagaimana sebuah mobil modern bisa diretas** dan **bagaimana pertahanannya bekerja** — untuk tujuan edukasi dan pertahanan (defensive security), tanpa kode eksploit.

**Demo langsung:** https://naufallbib.github.io/simulasi-peretasan-mobil/

> Materi ini hanya menjelaskan mekanisme secara konseptual. Tidak ada payload, kode serangan, atau instruksi eksploitasi.

---

## Ringkasan

Mobil modern adalah jaringan komputer di atas roda: puluhan ECU (Electronic Control Unit) saling berkomunikasi lewat **CAN bus**, dan beberapa di antaranya terhubung ke internet, Bluetooth, serta kunci nirkabel. Halaman ini memetakan titik masuk, jalur pivoting penyerang, komponen yang terdampak, dan titik-titik yang bisa menahan serangan.

Visualisasi berupa SUV holografik (terinspirasi Jeep Cherokee) yang bisa diputar dan di-zoom. Setiap komponen digambarkan dengan bentuk yang sesuai fungsinya:

| Komponen | Bentuk 3D |
|---|---|
| Kunci (FOB) | Kunci fisik: cincin gagang + bilah + gigi |
| Internet (NET) | Globe dengan garis lintang/bujur |
| Bluetooth (BT) | Ikon gelombang radio |
| TCU | Modem + antena |
| Head unit | Layar + bezel |
| Gateway | Router: kotak, port, dua antena |
| BCM | Papan PCB + chip + pin |
| Receiver keyless (RKE) | Kotak receiver + antena + sinyal |
| ECM mesin | Blok mesin 4 silinder |
| Rem & setir (EPS) | Cakram rem + kaliper |
| Port OBD-II | Konektor trapesium + pin |

Komponen yang di kehidupan nyata berada di dalam mobil (ECM, rem & setir, BCM, head unit, gateway, TCU, receiver keyless, port OBD-II) ditempatkan di posisi yang mendekati aslinya: ruang mesin, bawah dashboard, tengah dashboard, dan seterusnya.

## Fitur

- **Scene 3D interaktif** — drag untuk memutar, scroll untuk zoom.
- **Empat skenario serangan** dengan simulasi langkah demi langkah:
  1. **Jarak jauh lewat seluler** — TCU/internet → head unit → gateway → ECU mesin & rem.
  2. **Relay keyless** — dua penyerang memperpanjang sinyal kunci.
  3. **Colokan OBD-II** — akses fisik langsung ke CAN bus.
  4. **Bluetooth / head unit** — permukaan serang terluas di kabin.
- **Efek fokus saat simulasi** — kamera zoom ringan ke komponen langkah aktif; komponen di luar jalur serangan diredupkan/disembunyikan agar fokus ke komponen dan jalurnya.
- **Mode pertahanan** — menampilkan shield di tiap komponen dan barrier di gateway.
- **Inspeksi komponen** — klik komponen untuk melihat peran, tingkat paparan, dan alasan ia menarik bagi penyerang.
- **Panel skenario** — langkah, log, dan daftar mitigasi tiap skenario.
- **Penjelasan CAN bus** — kenapa bus ini mudah disalahgunakan (broadcast, tanpa autentikasi, arbitrase berbasis ID).
- **Pertahanan berlapis** — segmentasi & gateway, autentikasi pesan, deteksi anomali, secure boot & OTA, least privilege, proses & regulasi.

## Cara Menjalankan

### Online (paling mudah)
Buka demo GitHub Pages: https://naufallbib.github.io/simulasi-peretasan-mobil/

### Lokal
1. Unduh/clone repo ini.
2. Buka `index.html` di browser modern (Chrome/Edge/Firefox/Safari).
3. Scene 3D membutuhkan koneksi internet karena library Three.js dimuat dari CDN.

Atau jalankan server statis lokal:

```bash
python -m http.server 8000
```

lalu buka `http://localhost:8000/`.

`versi-2d.html` berisi versi diagram 2D sebelumnya sebagai alternatif.

## Teknologi

- HTML, CSS, dan JavaScript murni (tanpa build step).
- [Three.js](https://threejs.org/) r0.170.0 via CDN (import map) + `OrbitControls`.
- Label HTML dan garis penunjuk SVG di atas canvas WebGL.
- Tanpa backend; seluruh logika berjalan di browser.

## Struktur Repo

```
index.html       # Versi 3D (aplikasi utama)
versi-2d.html    # Versi diagram 2D (arsip)
README.md
```

## Konteks & Referensi

Konteks nyata: pada 2015, Charlie Miller dan Chris Valasek mendemonstrasikan bahwa Jeep Cherokee dapat dikendalikan dari jarak jauh, lalu mempublikasikan temuannya agar bisa diperbaiki.

- Miller & Valasek, *Remote Exploitation of an Unaltered Passenger Vehicle* (2015)
- Riset relay attack pada Passive Keyless Entry (PKE)
- ISO/SAE 21434 — Cybersecurity engineering untuk kendaraan
- UN R155 / R156 — Regulasi keamanan siber dan update perangkat lunak kendaraan

## Catatan Etika

Halaman ini dibuat untuk belajar dan membangun pertahanan. Gunakan pengetahuan ini untuk:
- memahami permukaan serang kendaraan,
- merancang segmentasi dan autentikasi pesan,
- melakukan threat modeling dan pengujian pertahanan pada kendaraan yang Anda berhak uji.

Jangan menggunakan materi ini untuk mengakses kendaraan tanpa izin.
