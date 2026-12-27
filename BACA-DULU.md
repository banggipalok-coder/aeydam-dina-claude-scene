# Wolf Boy: Dina Sanichar (stickman 2D di dunia 3D, three.js)

1080x1920, 30 fps, 1737 frame = 57,9 detik (selesai 12 frame setelah kata terakhir). 31 shot, 6 set.

## Jalankan
- GitHub Actions: workflow `render-dina`. Urutannya: `check.mjs` (gerbang standar) -> 30 pekerjaan x 58 frame -> digabung. Hasil: artifact `dina-mp4`.
- Lokal: `npm install`, `export CHROME=/usr/bin/google-chrome`, `node render.mjs frames 0-1736`, `bash gabung.sh`.
- Pratinjau: `python3 -m http.server` dari folder `web/`, atau `npm i` lalu `node buat-satu-file.mjs` dan klik dua kali `dina-satu-file.html`.
- Still: `VW=540 node render.mjs uji 10,60,200,400,490,700,745,1000,1230,1325,1480,1665,1736`. `CEPAT=1` untuk draf, `RESUME=1` melanjutkan render terputus. Tanpa argumen, `render.mjs` merender seluruh video.

## Gerbang standar
`node check.mjs` memeriksa 44 butir (potongan keras, whip pan, ekor penutup, shot berdiri sejajar, efek tanpa penyebab di gambar, kaki meluncur termasuk kaki serigala dan Dina yang merangkak, wajah terpotong, subtitle menimpa wajah, watermark tetap, benda menembus, sebelas teknik render, kenyaringan, dst.) dan keluar dengan kode 1 bila satu saja gagal. `buat-suara.mjs` juga menolak hasil di luar batas.

## Pemeriksaan tabrakan
`node tabrakan.mjs [langkah]` membangun scene asli tanpa GPU, lalu di setiap frame menguji siluet tiap tokoh (kepala, rambut, sorban, badan, pakaian, lengan, tangan, kaki, alat yang dipegang), Dina yang merangkak, serigala, benda bergerak, dan tangan makro terhadap semua permukaan set, properti, dan tokoh lain. Laporannya menyebut shot, bagian tubuh, kedalaman, dan detiknya. Dipanggil otomatis oleh `check.mjs` pada semua frame, termasuk frame ganda saat transisi. Toleransinya 1 cm. Sentuhan yang disengaja (tangan menggenggam benda, gigi menggigit tulang) dan benda yang memang tertanam di tanah tidak dihitung.

## Cerita di gambar
Dina mengalami semuanya: berebut tulang dengan serigala, diasapi keluar dari gua, ditangkap, diberi nama, belajar berjalan tegak, gagal bicara, lalu berdiri di antara hutan dan gerbang panti. Objek kunci adalah tulang, artinya berubah: makanan serigala -> kebiasaan di panti -> tanda ia tidak pernah jadi manusia seutuhnya.

## Sebelas teknik render
| Teknik | Letak dan pemakaian |
|---|---|
| Procedural Noise, Bump Mapping, Roughness Map | `kilap.js` -> `tambal()`: batu gua, tanah hutan, batu pasir merah, ubin, kayu, plester |
| Subsurface Scattering | `kilap.js`: daun, rumput, kain (tembus cahaya semu) |
| Planar Reflection | `kilap.js` -> `buatCermin()`: hanya genangan di dalam gua, kolam panti, dan lantai ubin. Hutan kering, jadi tanpa genangan |
| Fresnel Rim | `kilap.js`: semua bahan, warnanya per suasana (`rim`) |
| Ambient Occlusion, Emissive Bloom, ACES Tone Mapping | `pasca.js`; bloom terasa di api, bulan, dan jendela |
| Directional Shadow | `langit.js` |
| Distance Fog | `main.js`, per suasana (`kabutDekat`, `kabutJauh`): tebal di hutan pagi, tipis di halaman panti |

## Subtitle dan watermark
`node buat-subtitle.mjs`. Tinggi subtitle (`Y`) dan watermark (`YW`) tetap sepanjang video, watermark tepat di bawah subtitle. Naskah melaporkan bila teks menyentuh wajah atau badan.

## Suara
- `campuran.wav` = narator + musik + efek, dipakai `gabung.sh`. `dina-suara.mp3` = salinan ringannya, hanya untuk didengarkan. `musik.wav` dan `sfx.wav` = lapisan terpisah. `suara.wav` = narator asli (hanya header berkasnya diperbaiki, sampel suara tidak diubah).
- `node buat-suara.mjs` membuat ulang semuanya; volume musik dan efek ada di baris `MUSIK` dan `EFEK`. Semua bunyi disintesis di kode, tanpa sampel.
- Waktu efek hanya ada di `web/peristiwa.js`, dipakai bersama oleh gambar, suara, dan pemeriksaan. Ubah di sana, lalu jalankan `buat-suara.mjs`, `buat-subtitle.mjs`, `check.mjs`.

## Isi `web/`
| Berkas | Isi |
|---|---|
| animasi.js | 31 shot: kamera, transisi masuk, pose, ekspresi, suasana, letak panggung (`tata`) |
| kamera.js | interpolasi kamera dan aturan sambungan (whip, larut, tembus, potong) |
| peristiwa.js | daftar waktu kejadian dan efek suara |
| hutan.js | lokasi utama: hutan India utara, jalan setapak, mulut gua, gerbang |
| tempat.js | dalam gua, panti, ruang kelas, asrama, perpustakaan |
| properti.js | tulang, api unggun, sabak, kalender, papan tulis, buku pop-up, nisan, bulan, gerobak, spanduk |
| uap.js, pohon.js | asap, api, debu; pohon dan semak |
| kilap.js | teknik permukaan dan pantulan |
| tangan.js, karakter.js | tangan makro dan moncong serigala; tokoh 2D: Dina (4 usia, tegak dan merangkak), serigala, hero, pemburu, misionaris, anak panti |
| pasca.js | AO, bloom, ACES, fokus, lintasan transisi |
| main, langit, bahan, bangunan, tekstur, efek, util | dasar yang sama seperti video sebelumnya |

## Pustaka & aset
three.js r160 (disertakan), font Anton, dan dua foto tekstur lama. Tidak ada pustaka, model, atau sampel suara baru.

## Catatan isi
Dina Sanichar tokoh nyata, tetapi wajah dan adegannya rekaan. Hero, para pemburu, misionaris, dan anak panti juga rekaan. Bentuk panti dan gua disederhanakan. Nisan, buku pop-up, dan adegan gerbang adalah kiasan. Kaitan dengan Mowgli hanya dugaan; naskah pun menyebut "some believe".
