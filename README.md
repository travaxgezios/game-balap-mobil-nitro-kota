# Trail Kota Senja

Game balapan motor trail 3D landscape untuk HP, dimainkan langsung di
browser dari `index.html` (mesin Three.js lokal di `assets/three.min.js`,
tekstur prosedural, tanpa file gambar).

## Isi game

- **Balapan 3 lap lawan 5 pembalap AI** (Raka, Dimas, Bagas, Fajar, Yoga)
  di sirkuit **aspal kota**: gedung-gedung, trotoar, lampu jalan, taman,
  ramp kota, berm tikungan, gerbang start/finish, ban pembatas, banner,
  minimap. Jalan aspal bergaris lajur, grip enak dan kencang.
- **Gas responsif**: tombol GAS/REM mengunci sentuhan (pointer capture),
  jadi gas tetap jalan walau jari bergeser keluar tombol atau jari lain
  menyentuh analog — gas hanya lepas saat jari benar-benar diangkat.
  Akselerasi dan top speed dinaikkan khas aspal kota.
- **HUD balapan**: posisi, lap, waktu balapan, waktu lap + lap terbaik,
  daftar posisi 6 pembalap, kecepatan, indikator aspal/trotoar,
  peringatan arah salah.
- **4 pilihan motor trail** beda warna dan statistik: Trail Api 250
  (seimbang), Trail Petir 450 (paling kencang di aspal), Trail Hutan 200
  (grip terbaik), Trail Badai 350 (tenaga besar).
- Keluar aspal ke trotoar bikin motor melambat; balik ke aspal biar kencang.
- **Mode Pagi / Malam** bisa dipilih: pagi matahari terbit; malam ada
  bintang, bulan, jendela gedung menyala, lampu jalan kota, dan lampu
  motor menyorot aspal.
- **Suara motor trail synth**: raungan knalpot naik-turun mengikuti
  gas/RPM, idle bergetar, crackle saat lepas gas (deselerasi), angin
  aspal. **Asap knalpot** mengepul saat start dan gas dibetot, mengikuti
  RPM, plus debu tipis dari roda belakang.
- **Kontrol HP landscape**: analog kiri untuk belok (atas/bawah = lean
  saat melompat), tombol GAS dan REM besar. Keyboard: WASD/panah, Spasi
  gas, C kamera, R balik ke trek, P jeda.
- **Kualitas**: Lancar (default, ramah Redmi 8, resolusi adaptif),
  HD (bayangan hidup), 4K Ultra.

## Cara main

Buka `index.html` di browser HP, putar HP jadi **landscape**, pilih mode
pagi/malam dan motor, tekan **MULAI BALAPAN**. Tahan GAS saat lampu hijau,
salip 5 pembalap AI, hati-hati tikungan dan trotoar, finis 3 lap duluan!
