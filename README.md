# Sunset Catch

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/gatotz/sunset-catch-game/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/gatotz/sunset-catch-game/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Sembilan puluh detik, satu dermaga kayu, dan matahari yang pelan-pelan turun
ke laut. Sunset Catch adalah game mancing kecil yang saya buat untuk bounty
fishing game di make.fun: lempar umpan sejauh yang kamu berani, tunggu
sentakannya, lalu gulung ikanmu pulang sebelum senja habis. Tidak ada musuh,
tidak ada darah — yang dilawan cuma waktu dan refleksmu sendiri.

Di balik layarnya, airnya hidup: ikan berenang bolak-balik di bawah
permukaan, riak menyebar dari pelampung, cipratan beterbangan waktu kail
menyentak, dan ikan yang lagi digulung meronta di ujung senar. Semua digambar
langsung di canvas dalam satu berkas HTML, jadi game ini jalan offline tanpa
unduhan apa pun.

## Cara main

1. **Lempar umpan** — klik di permukaan air. Makin jauh lemparannya, makin
   besar peluang ikan langka yang menyambar, tapi makin lama juga nunggunya.
2. **Tunggu tanda seru** — begitu muncul **!** di atas pelampung, klik cepat
   untuk menyentak kail. Kelamaan mikir, ikannya kabur dan combo putus.
3. **Gulung di zona hijau** — penanda gulungan bergerak bolak-balik; klik
   waktu dia lewat di zona hijau untuk mendaratkan ikan. Tepat di tengah
   berarti PERFECT dan poinnya digandakan.
4. **Ulangi sampai waktu habis** — satu sesi berlangsung 90 detik.

Tombol **Space** bisa menggantikan semua klik (lempar, sentak, gulung),
dan **R** memulai sesi baru kapan pun.

Ada enam spesies yang bisa naik ke dermaga, dari Sardine mungil sampai
Golden Koi yang jadi incaran semua orang. Tiap ikan datang dengan beratnya
sendiri, dan berat itu penting: di samping air ada **catch log** yang
mencatat tangkapanmu per spesies, plus **harbour market** yang membeli hasil
tangkapanmu per kilo. Total koin dari penjualan itulah **day's worth**-mu —
hasil kerja satu senja penuh. Menangkap ikan berturut-turut tanpa lepas
membangun **combo** yang melipatgandakan poin sampai x8, jadi satu ikan yang
lepas di tengah rentetan terasa sakitnya dobel.

## Menjalankan game

Buka `game/index.html` langsung di browser desktop. Selesai — tidak ada
proses build, tidak ada server yang wajib nyala, tidak ada koneksi internet
yang dibutuhkan.

Untuk mengemas entry make.fun-nya, jalankan entrypoint-nya:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/sunset-out node main.ts
```

Perintah itu menyalin `game/` dan `screenshots/` ke folder output, menulis
`dossier.json` untuk juri, dan mencetak ringkasan Sunset Catch termasuk
berapa screenshot yang ikut terkirim.

## Isi repo

- `game/index.html` — seluruh game-nya: satu berkas, canvas, tanpa library.
- `screenshots/` — empat tangkapan layar asli dari sesi bermain; yang pertama
  menurut urutan nama jadi sampulnya.
- `main.ts` — entrypoint pengemasan make.fun, dengan header dan log ringkasan
  khas Sunset Catch di dalamnya.
- `vendor/makefun-game.ts` — pembangun dossier dari kit make.fun, dipakai apa
  adanya.
- `LICENSE` — teks lisensinya.

## Lisensi

MIT. Pakai, ubah, dan sebarkan sesukamu; lihat berkas `LICENSE` untuk
rincian resminya.
