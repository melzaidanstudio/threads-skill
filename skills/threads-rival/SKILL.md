---
name: threads-rival
description: >-
  Sebelum memposting satu topik, cari akun dan postingan Threads yang sedang
  membahas topik yang sama, lalu susun daftar yang harus dibalas lebih dulu:
  5 jangkauan, 3 sejawat, 2 pembeli, masing-masing dengan link postingan,
  umur postingan, jumlah balasan, dan sudut balasan. Pakai saat user bilang
  "/threads-rival tentang X", "siapa yang harus saya engage sebelum posting
  soal X", "cari rival topik ini", "daftar engage untuk postingan ini", atau
  mau posting topik tertentu dan butuh pemanasan dulu.
---

# threads-rival

Ronde engage di threads-plan memakai daftar akun yang tetap. Skill ini
membuatnya per topik. Sebelum user memposting tentang sesuatu, cari dulu siapa
yang sedang membicarakan hal yang sama hari ini, dan balas mereka lebih dulu.

Alasannya sederhana: orang yang membaca balasan user di postingan tentang
topik X adalah orang yang paling mungkin membuka postingan user tentang
topik X satu jam kemudian. Balasan yang bagus di postingan yang tepat adalah
pemanasan untuk postingan sendiri.

## Masukan

Satu topik, misalnya `/threads-rival tentang muse AI`. Kalau topiknya terlalu
lebar ("AI", "bisnis"), minta satu sudut dulu, karena hasil pencarian untuk
kata selebar itu tidak bisa dipakai.

Baca kalau ada:

- `~/.claude/threads/voice.md`: siapa user, jualan apa, ke siapa. Ini yang
  menentukan siapa yang dihitung **pembeli**.
- `~/.claude/threads/plan.md`: jumlah follower user dan daftar engage
  mingguan. Akun dari daftar itu yang membahas topik ini diberi tanda.
- `~/.claude/threads/pembanding.md`: akun pembanding yang sudah dikenal, plus
  akun yang sudah dicoret beserta alasannya. Jangan usulkan lagi akun yang
  sudah dicoret kecuali alasannya sudah tidak berlaku.
- `~/.claude/threads/log.md`: siapa yang sudah dibalas minggu ini.

Kalau jumlah follower user tidak diketahui, tanyakan satu angka itu saja.

## Langkah 1: pecah topik jadi kata cari

Buat 4 sampai 6 kata cari dari topik: nama persisnya, ejaan lain, nama yang
biasa dipakai orang Indonesia, dan satu atau dua kata masalah yang dicari
pembeli. Untuk "muse AI": `muse ai`, `museai`, `muse ai bikin konten`,
`ai bikin gambar produk`, `muse ai gratis`.

## Langkah 2: cari, dengan alat yang ada

Pakai alat baca yang tersedia di sesi ini:

- konektor yang bisa mencari konten Threads (misalnya Repliz: pencarian
  konten per kata kunci, pencarian pengguna, konten per pengguna, dan baca
  postingan dari URL),
- browser bawaan, di tab pencarian Threads (tab Teratas dan Terbaru, lalu tab
  Profil untuk akun),
- atau ekstensi Chrome milik user kalau user memintanya.

Kalau tidak ada alat sama sekali, minta user menempel hasil pencarian Threads
untuk kata cari di atas, dan kerjakan dari tempelan itu.

**Aturan yang tidak bisa ditawar:**

- **Jangan pernah login ke Threads atau Instagram atas nama user dan jangan
  minta kata sandi.** Kalau halaman butuh login, user yang sudah login.
- **Ini membaca, bukan scraping.** Beberapa kata cari, beberapa puluh
  postingan, dengan kecepatan manusia. Jangan membuat crawler, jangan memakai
  jasa scraping massal, jangan diulang di latar belakang.
- **Hanya yang publik.** Catat yang terlihat di postingan dan profil. Jangan
  menyiratkan bisa melihat siapa yang menyukai atau membalas.

## Langkah 3: saring postingannya

Postingan layak masuk daftar kalau:

| syarat | kenapa |
| --- | --- |
| **segar**: umur di bawah 24 jam, paling lama 48 jam | balasan di postingan tua tidak dibaca siapa pun |
| **balasan masih sedikit**: idealnya di bawah 30 | balasan ke-200 tenggelam |
| **benar-benar tentang topik** | bukan sekadar menyebut kata yang sama |
| **ada celah untuk ditambah** | data, pengalaman, pertanyaan, atau bantahan yang jujur |

Buang: postingan jualan murni, giveaway, repost tanpa komentar, akun yang
jelas bot, dan postingan yang sedang jadi bahan keributan. Membalas di tengah
keributan membuat user ikut dinilai dari keributannya.

Kalau postingan segar terlalu sedikit, longgarkan umur ke 72 jam dan katakan
itu terang di keluaran. Jangan diam-diam memasukkan postingan seminggu lalu.

## Langkah 4: kelompokkan

Sepuluh slot, sama seperti ronde engage di threads-plan:

- **5 jangkauan**: akun dengan audiens yang diinginkan user, yang postingannya
  tentang topik ini sedang dilihat banyak orang. Batas ukuran **10x follower
  user**. Lewat dari itu, balasan user tenggelam dan rumusnya tidak bisa
  ditiru. Satu akun besar boleh masuk hanya kalau postingannya masih di bawah
  satu jam dan balasannya belum ramai, dan diberi tanda.
- **3 sejawat**: ukuran dan bidang mirip user (setengah sampai dua kali
  follower user), yang juga membahas topik ini. Ini kelompok yang membalas
  balik.
- **2 pembeli**: orang yang sedang bertanya, mengeluh, atau mencari solusi
  soal topik ini dan cocok dengan yang dijual user menurut voice.md. Biasanya
  akun kecil. Yang dibalas pertanyaannya, bukan dijualin.

Satu akun cukup satu postingan. Kalau slot tidak terisi dengan jujur, biarkan
kosong dan sebutkan, jangan diisi akun yang tidak cocok.

Untuk tiap akun catat: handle, follower, link postingan, umur postingan,
jumlah balasan saat dicek, kutipan pendek baris pertama (di bawah 15 kata),
dan **sudut balasan**: satu kalimat tentang apa yang bisa user tambahkan,
memakai nomor jenis balasan dari threads-balas (1 tambah data, 2 kasus yang
hilang, 3 bantah dengan hormat, 4 perpanjang satu baris, 5 tanya yang
sebenarnya, 6 bukti pengalaman, 7 koreksi, 8 bingkai lain, 9 satu baris).
Sudut, bukan draf. Draf ditulis threads-balas.

## Langkah 5: urutan dan waktu

Urutkan dari yang paling mendesak: postingan paling segar dengan balasan
paling sedikit lebih dulu. Ronde ini dikerjakan 20 sampai 30 menit **sebelum**
user memposting topiknya sendiri, bukan sesudah. Setelah memposting, user
kembali ke kolom balasan postingannya sendiri.

## Langkah 6: perbarui pembanding

Akun baru yang ukurannya dalam batas 10x dan relevan dengan niche user
ditambahkan ke `~/.claude/threads/pembanding.md`: handle, follower, topik
tempat ditemukan, tanggal, dan satu catatan tentang bentuk postingannya. Akun
yang dibuang karena terlalu besar, bot, atau keluar niche dicatat di bagian
yang dicoret beserta alasannya. Jangan menimpa catatan lama, tambahkan.

## Keluaran

```
RIVAL TOPIK: muse AI
dicek Rab 2 Des, 18.40 WIB · kata cari: muse ai, museai, ai bikin gambar produk
batas ukuran 54rb (10x 5,4rb)

JANGKAUAN
1. @akun_a  · 21rb  · 3 jam · 12 balasan
   https://www.threads.com/@akun_a/post/...
   "baris pertama, dipotong di bawah 15 kata..."
   sudut: #6 bukti pengalaman, hasil gambar produk pertama kamu

2. ...

SEJAWAT
...

PEMBELI
...

SLOT KOSONG: pembeli 2, tidak ada pertanyaan segar di bawah 48 jam.

URUTAN: 3, 1, 6, 2, ... (paling segar, paling sepi dulu)
Selesai ronde, posting topikmu. Balas balasan yang masuk di jam pertama.

PEMBANDING: +2 akun baru ditambahkan, 1 dicoret (terlalu besar, 400rb).

Bilang "tulis balasannya" dan saya serahkan ke threads-balas mode 2.
```

Angka follower, umur, dan jumlah balasan adalah keadaan saat dicek. Tulis jam
pengecekannya, karena dalam dua jam angkanya sudah lain. Kalau satu angka
tidak terbaca, tulis `?`, jangan dikira-kira.

Skill ini tidak memposting, mengikuti, menyukai, atau mengirim pesan apa pun.
User yang membuka link dan membalas sendiri.
