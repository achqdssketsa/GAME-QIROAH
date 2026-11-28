QIRA'AH KIDS - DURUSUL LUGHAH PWA (v3)
======================================
Tampilan baru mengikuti desain "Qira'ah Kids - Durusul Lughah Game UI":
Lobi (pilih game) -> Briefing -> Gameplay (progress bar) -> Layar Kemenangan,
plus Setelan (suara, kecepatan bacaan, bab, lencana, pasang aplikasi, reset).

ISI PAKET
---------
index.html        Seluruh aplikasi dalam SATU file (HTML + CSS + JavaScript + data).
sw.js             Service Worker (mode offline)
manifest.json     Konfigurasi instalasi PWA
icon-*.png        Ikon: biasa (192/512), maskable Android (192/512), iPhone (180)
icon.svg          Ikon vektor

LIMA MODE GAME (satu ronde = beberapa soal; skor +10 per jawaban benar)
-----------------------------------------------------------------------
1. Mufradat      5 soal  : lihat gambar & kata, ucapkan ke mikrofon.
2. Lengkapi      5 soal  : ketuk kata yang tepat (+5 bila benar setelah salah).
3. Baca Kisah    1 teks  : baca kalimat demi kalimat dengan suara.
4. Tebak Gambar  5 soal  : lihat gambar, ketuk kata Arabnya.
5. Kereta Cepat  6 kartu : baca kata Arab dalam 8 detik sebelum kereta lewat.
Bintang tiap mode di lobi (1-3) = nilai terbaik; 90%+ benar = 3 bintang.
Skor ronde baru tersimpan bila ronde diselesaikan (keluar di tengah = tidak disimpan).

PERILAKU PENTING
----------------
- Tombol "Simulasi Suara" hanya muncul bila browser TIDAK mendukung mikrofon atau izin
  mikrofon ditolak. Setelah 2 bacaan salah muncul "Lewati" (tanpa bintang).
- Angka api (streak) di bagian atas = jumlah HARI beruntun bermain.
- Ikon piala = jumlah lencana yang terbuka; ketuk untuk melihat daftarnya.
- Jilid 2 dan 3 ditandai "segera" karena materinya belum ada.
- Pemilihan bab ada di Setelan. Progres versi lama tetap terbaca.
- Tombol Kembali Android saat bermain akan menanyakan konfirmasi keluar.

CARA MENJALANKAN
----------------
1. Unggah SELURUH isi folder ke hosting HTTPS (GitHub Pages, Netlify, Vercel, Firebase).
   Semua file wajib ikut: index.html, sw.js, manifest.json, dan kelima file ikon.
2. Buka URL di Chrome Android atau Edge, lalu pilih menu titik tiga -> "Instal aplikasi".
3. Tampilan (Tailwind) sudah tertanam, tidak perlu internet. Font Google (Fredoka,
   Nunito, Noto Naskh Arabic) dimuat saat online dan disimpan service worker; tanpa itu
   dipakai font sistem.
4. Browser minimal: Chrome/Edge 111+, Safari 16.4+, Firefox 128+.
5. APK: masukkan URL hosting ke https://www.pwabuilder.com lalu pilih Android.

JIKA IKON TERPASANG MASIH LAMA/PUTIH
------------------------------------
Android menyimpan ikon saat pemasangan: hapus aplikasi dari layar utama, muat ulang situs
di Chrome, lalu pasang lagi.

CATATAN MATERI (status verifikasi terhadap PDF)
-----------------------------------------------
Sumber: Lessons in Arabic Language, Book 1 (Syaikh Dr. V. 'Abdur-Raheem), Jilid 1.
Soal pada desain contoh (mis. kata "مِفْتَاحٌ" dan "تُفَّاحٌ") TIDAK dipakai karena belum
terverifikasi; game memakai bank soal dari kitab.
- Terverifikasi: kosakata WORD_BANK (Tebak Gambar & Kereta), 17 latihan Mufradat ber-id
  k1-k17 (Dars 1, 3, 4, 6), teks Dars 11 "بيتي" (kalimat 1-3).
- Pola Dars 13-20 sesuai kitab, tetapi contoh kalimat belum dicocokkan kata demi kata.
- Dars 21-22 dan teks bacaan lain BELUM diperiksa. Periksa ulang sebelum dipakai resmi.
