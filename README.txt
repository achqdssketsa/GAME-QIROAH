QIRA'AH KIDS - DURUSUL LUGHAH PWA (v4)
======================================

YANG BARU DI V4
---------------
Tampilan dan alur game dibangun ulang mengikuti berkas desain "Game UI":
- Lobby "Pilih Game": 5 kartu bergambar (#1-#5) dengan lencana bintang terbaik (★ 0/3 - ★ 3/3)
  dan tombol besar START di bawah.
- Layar Briefing sebelum ronde: jumlah soal, waktu, dan hadiah maksimal.
- Ronde bermain dengan bilah progres "Soal x / y" dan skor ronde (+N bintang).
- Layar Kemenangan: 1-3 bintang, ringkasan skor, beruntun, dan lencana baru.
- Tombol keluar (✕) dengan konfirmasi; skor ronde yang belum selesai tidak disimpan.
- Setelan Game (ikon roda gigi): efek suara hidup/mati, kecepatan bacaan Arab
  (Normal / Lambat), pilih Jilid, pilih Bab latihan, Pasang Aplikasi (PWA), Reset.
- Ikon 🏆 di header membuka daftar lencana.
- Semua gaya ditulis sebagai CSS biasa (tanpa Tailwind CDN), jadi tetap jalan offline.

Fitur v2 yang tetap ada: pengenalan suara ar-SA, tombol "Simulasi Suara" untuk
guru/orang tua, pelafalan contoh (TTS), pencocokan ucapan yang diperbaiki, filter bab,
lencana, progres tersimpan di perangkat (progres dari v2 tetap terbaca).

MODE GAME (5 mode, satu ronde per permainan)
--------------------------------------------
1. Mufradat      : 5 soal. Lihat gambar/frasa, ucapkan ke mikrofon (+3 bintang).
2. Lengkapi      : 5 soal. Ketuk kata yang tepat (+2), lalu baca kalimat lengkap (+2 bonus).
                   Bisa juga langsung menjawab dengan suara (+4).
3. Baca Kisah    : satu teks bacaan, kalimat demi kalimat (+3 per kalimat, +5 kalimat terakhir).
                   Tiap ronde berganti ke teks berikutnya.
4. Tebak Gambar  : 5 soal, 15 detik per soal. Pilih kata Arab (+3), lalu baca untuk bonus (+2).
5. Kereta Cepat  : 8 gambar lewat, 8 detik per gambar. Baca kata Arab di gerbong (+2).
                   Benar 5 dari 8 atau lebih = "You Win!" dan bonus +5 bintang.

Bintang di lobby (★ n/3) memakai ketepatan percobaan pertama pada ronde terbaik:
3 bintang = 80% ke atas, 2 bintang = 50% ke atas, 1 bintang = selesai.

CATATAN JILID
-------------
Materi yang tersedia baru Jilid 1. Tombol Jilid 2 dan 3 tampil sesuai desain, tetapi
diberi tanda "segera" dan hanya menampilkan pemberitahuan. Tambahkan datanya
(VOCAB_ITEMS, SENTENCE_ITEMS, READING_PASSAGES, WORD_BANK) jika Jilid 2/3 sudah disiapkan.

ISI PAKET
---------
index.html        Seluruh aplikasi dalam SATU file (HTML + CSS + JavaScript + data).
sw.js             Service Worker untuk mode offline (cache: qiraah-kids-v4)
manifest.json     Konfigurasi instalasi PWA
icon.svg, icon-192.png, icon-512.png, icon-maskable-192.png, icon-maskable-512.png, icon-180.png

PENTING: Ekstrak SELURUH isi zip. Jangan menyalin hanya index.html, karena sw.js,
manifest.json, dan ikon ikut dibutuhkan untuk pasang aplikasi dan mode offline.

CARA MENJALANKAN
----------------
1. Unggah SELURUH isi folder ke hosting HTTPS (GitHub Pages, Netlify, Vercel, Firebase Hosting).
2. Buka URL-nya di Chrome Android atau Edge, lalu pilih "Instal aplikasi"
   (atau Setelan > Pasang Aplikasi).
3. Font Google (Fredoka, Nunito, Noto Naskh Arabic, Amiri, Scheherazade New) dimuat saat
   online dan disimpan service worker; tanpa font itu aplikasi memakai font sistem.
4. Browser minimal: Chrome/Edge 111+, Safari 16.4+, Firefox 128+.

CARA MEMBUAT APK ANDROID
------------------------
Masukkan URL hosting ke https://www.pwabuilder.com lalu pilih "Android".

CATATAN PENTING
---------------
- Pengenalan suara memakai Web Speech API (ar-SA). Paling stabil di Chrome Android dan Edge.
  Di browser yang tidak mendukung, pakai tombol "Simulasi Suara".
- Mikrofon wajib lewat HTTPS (atau localhost) dan hanya aktif setelah tombol mikrofon ditekan.
- Progres (bintang, streak, lencana) disimpan di perangkat (localStorage).
- Jika versi lama masih tampil setelah pembaruan: tutup semua tab, buka lagi, lalu muat ulang
  (tarik ke bawah). Cache lama (v3) dihapus otomatis oleh service worker v4.

CATATAN MATERI (status verifikasi terhadap PDF)
-----------------------------------------------
Sumber: Lessons in Arabic Language, Book 1 (Syaikh Dr. V. 'Abdur-Raheem), Jilid 1.
Pemetaan halaman kitab (nomor halaman tertulis di buku):
- Hlm. 13-14 (Dars 1-3): kosakata WORD_BANK bab1-3 dan kalimat Dars 3 -- terverifikasi.
- Hlm. 21-24 (Dars 4-5): huruf jar tempat (في/على) -- sesuai.
- Hlm. 33-35 (Dars 6): isyarah muannats dan anggota tubuh -- kosakata WORD_BANK bab4-8 terverifikasi.
- Hlm. 38-44 (Dars 7-9): isyarah dan kalimat tanya -- sebagian sesuai.
- Hlm. 62 (Dars 11): teks "بيتي" -- READING_PASSAGES r1 sesuai (kalimat 1-3); kalimat 4 perlu dicek.
- Hlm. 66-80 (Dars 13-20): jamak, mutsanna, dhamir, isyarah jauh/dekat -- pola sesuai,
  contoh kalimat di aplikasi belum dicocokkan kata demi kata.
- Dars 21-22 (teks "مَدْرَسَتِي" dan warna): belum diperiksa (halaman di luar pemeriksaan ini).
- Dars 12, 14, 15 dst. belum ada di aplikasi.
Periksa ulang sebelum dipakai secara resmi, terutama teks bacaan dan kalimat latihan.

CATATAN IKON (jika ikon terpasang masih putih/lama)
---------------------------------------------------
Android menyimpan ikon saat pemasangan. Setelah mengunggah versi baru: HAPUS aplikasi
dari layar utama, buka situs di Chrome, muat ulang (tarik ke bawah), lalu pasang lagi.
Pastikan SEMUA file ikon ikut diunggah di folder yang sama dengan index.html.
