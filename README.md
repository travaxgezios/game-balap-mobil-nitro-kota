# Nitro Kota — Box Skill

Game balap **mobil** 3D landscape untuk HP, gaya balap arcade konsol lawas
(orisinal, tanpa aset/nama game lain), dimainkan langsung di browser dari
`index.html` (mesin Three.js lokal di `assets/three.min.js`, tekstur
prosedural, tanpa file gambar).

## Isi game

- **Balapan 3 lap lawan 5 mobil AI** (Raka, Dimas, Bagas, Fajar, Yoga)
  di sirkuit **aspal kota** yang lebar (20 m) dan tikungannya landai, tidak terlalu berkelok-kelok: gedung-gedung, trotoar, lampu jalan, taman,
  gerbang start/finish, ban pembatas, banner, minimap + posisi box.
- **Box cahaya skill** (jarang, 6 baris per lap, lama muncul lagi setelah diambil): lewati box biru bercahaya "?" di jalan untuk dapat
  **skill random** — 🚀 **Roket** (mengejar musuh di depan), 🛢️ **Minyak**
  (tumpahkan di belakang, musuh kepleset), ⚡ **Petir** (sambar musuh di
  depan), 🔥 **Turbo** (api biru + ngebut), 🛡️ **Perisai** (menahan satu
  serangan). Makin belakang posisimu, makin ganas skill dari box.
  AI juga mengambil box dan menyerang balik!
- **Tombol SKILL** besar menyala saat skill siap; slot skill di HUD
  menunjukkan isi senjata. Roket/petir tidak hangus kalau tidak ada musuh
  di depan.
- **4 pilihan mobil** beda warna & statistik: Api GT (seimbang),
  Petir R (paling kencang), Rimba S (setir nurut), Badai X (tenaga besar).
  Mobil detail: spoiler, garis balap, lampu, spion, knalpot ganda.
- **Mode Pagi / Malam**: pagi matahari terbit; malam bintang, bulan,
  jendela gedung menyala, lampu jalan, lampu mobil menyorot aspal.
- **Suara mesin** synth mengikuti kecepatan + efek roket/ledakan/petir/
  turbo. **Asap knalpot** saat geber start, akselerasi, dan drift.
- **Menu garasi** seperti contoh: 5 mobil berjajar di garasi 3D, kartu mobil di bawah (#07 #23 #11 #42 #88), statistik SPEED/ACCEL/HANDLING/BRAKING, kartu map di kanan atas.
- **Pilih map**: 3 sirkuit (Kota Senja, Hutan Kota, Pelabuhan) dengan peta mini, panjang, dan kesulitan; tema pohon/gedung beda tiap map, jalan tetap lebar 20 m dan tikungan landai.
- **Grafik detail tajam**: mobil bernomor balap, velg jari-jari, grill, diffuser, kerb merah-putih, aspal/fasad gedung/pohon tajuk berlapis bertekstur detail, tribun penonton, kerucut tikungan.
- **Kontrol HP landscape**: tombol panah ◀ ▶ belok kiri/kanan, tombol GAS, REM, SKILL.
  Keyboard: A/D setir, W gas, S rem, Spasi skill, C kamera, P jeda.
- **Kualitas**: Lancar (default, ramah Redmi 8, resolusi dinamis turun
  otomatis kalau HP berat), HD (bayangan hidup).

## Cara main

Buka `index.html` di browser HP, putar HP jadi **landscape**, pilih mobil di garasi, pilih map, mode pagi/malam, tekan **MULAI BALAPAN**. Kamu start paling belakang:
salip 5 AI, sambar box cahaya, tembak musuh pakai skill, finis 3 lap
duluan!
