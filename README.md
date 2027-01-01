# Nitro Kota — Box Skill

Game balap **mobil** 3D landscape untuk HP, gaya balap arcade konsol lawas
(orisinal, tanpa aset/nama game lain), dimainkan langsung di browser dari
`index.html` (mesin Three.js lokal di `assets/three.min.js`, tekstur
prosedural, tanpa file gambar).

## Isi game

- **Balapan 2 lap lawan 5 mobil AI** (Raka, Dimas, Bagas, Fajar, Yoga)
  di sirkuit **panjang 1.511–1.660 m** dengan jalan **super lebar 28 m**
  dan tikungan landai, tidak terlalu berkelok-kelok.
- **Sirkuit seru**: tanjakan & turunan nyata (mobil melambat di tanjakan,
  meluncur di turunan, bodi miring mengikuti kemiringan), **jembatan**
  berpagar + pilar di atas air, **terowongan** menembus bukit dengan lampu
  di dalam, rintangan ringan di tepi jalan (pembatas garis merah-putih,
  tumpukan ban, kerucut — nabrak bikin kecepatan turun), dan dekorasi
  hidup per map: bianglala berputar + billboard (kota), pinus + batu +
  papan kayu (hutan), kontainer bertumpuk + crane berayun + kapal
  bergoyang + mercusuar (pelabuhan).
- **Box cahaya skill** (jarang, 9 baris per lap, lama muncul lagi setelah
  diambil): lewati box biru bercahaya "?" di jalan untuk dapat
  **skill random** — 🚀 **Roket** (mengejar musuh di depan), 🛢️ **Minyak**
  (tumpahkan di belakang, musuh kepleset), ⚡ **Petir** (sambar musuh di
  depan), 🔥 **Turbo** (api biru + ngebut), 🛡️ **Perisai** (menahan satu
  serangan). Makin belakang posisimu, makin ganas skill dari box.
  AI juga mengambil box dan menyerang balik!
- **Tombol SKILL** besar menyala saat skill siap; slot skill di HUD
  menunjukkan isi senjata. Roket/petir tidak hangus kalau tidak ada musuh
  di depan.
- **5 pilihan mobil beda bentuk nyata** (bukan cuma beda warna), di garasi
  maupun balapan: **#07 Biru GT Coupe** (coupe rendah lebar, spoiler besar),
  **#23 Merah Rally** (sedan boxy, pod 4 lampu sorot, scoop atap, mudflap),
  **#11 Putih Hatch** (hatchback pendek tinggi), **#42 Abu Pickup**
  (pickup bak terbuka + roll bar, roda raksasa), **#88 Kuning F1**
  (formula open-wheel, hidung runcing, halo, roda terbuka). Bodi, spoiler,
  roda/velg, dan knalpot tiap mobil berbeda; statistiknya juga beda.
  Mobil AI pun beda-beda bentuknya.
- **Mode Pagi / Malam**: pagi matahari terbit; malam bintang, bulan,
  jendela gedung menyala, lampu jalan, lampu mobil menyorot aspal.
- **Suara mesin** synth seperti mesin beneran: RPM naik per gigi lalu
  jatuh saat pindah gigi, desis knalpot, angin kecepatan, decit ban saat
  belok keras, lewat kompresor biar tidak kasar di speaker HP + efek
  roket/ledakan/petir/turbo. **Asap knalpot** saat geber start,
  akselerasi, dan drift.
- **Belok natural**: setir masuk/keluar halus, mobil hanya berpindah
  lajur kalau bergerak (tidak geser menyamping saat diam), hidung mobil
  menunjuk arah gerak, kamera mengikuti belokan. Tap panah = geser
  lajur kecil, tahan = belok penuh terkendali.
- **Grafik tidak kotak-kotak**: bodi mobil profil sudut membulat +
  bevel halus, sayap airfoil, lampu/roda/spion membulat, cat mengkilap
  kena cahaya matahari; pohon tajuk organik bertekstur daun +
  cabang + bayangan, gedung fasad tajam berjendela kaca dengan atap
  bertingkat dan unit AC, aspal 1024 detail (agregat, tambalan, bekas
  ban, retak, kerb), terrain transisi halus.
- **Menu garasi** seperti contoh: 5 mobil berjajar di garasi 3D, kartu
  mobil di bawah (#07 #23 #11 #42 #88) dengan siluet sesuai bentuknya,
  statistik SPEED/ACCEL/HANDLING/BRAKING, kartu map di kanan atas.
- **Pilih map**: 3 sirkuit panjang (Kota Senja 1.511 m, Hutan Kota,
  Pelabuhan — paling panjang) dengan peta mini, panjang, dan kesulitan;
  tiap map punya jembatan, terowongan, tanjakan, dan dekorasi khasnya.
- **Kontrol HP landscape**: tombol panah ◀ ▶ belok kiri/kanan, tombol GAS,
  REM, SKILL. Keyboard: A/D setir, W gas, S rem, Spasi skill, C kamera,
  P jeda.
- **Kualitas**: Lancar (default, ramah Redmi 8, resolusi dinamis turun
  otomatis kalau HP berat), HD (bayangan hidup).

## Cara main

Buka `index.html` di browser HP, putar HP jadi **landscape**, pilih mobil
di garasi, pilih map, mode pagi/malam, tekan **MULAI BALAPAN**. Kamu start
paling belakang: salip 5 AI, sambar box cahaya, tembak musuh pakai skill,
lewati jembatan & terowongan, finis 2 lap duluan!
