QIRA'AH KIDS - MADARIJUD DURUS PWA (v6)
=======================================

YANG BARU DI V6: PETA PETUALANGAN (VERSI UJI COBA, WILAYAH 1)
------------------------------------------------------------
Kartu "Peta Petualangan" di lobby membuka peta Wilayah 1 "Lembah Kitab" (Dars 1-6):
- 6 pos (satu per Dars) + 1 bos wilayah (Penjaga Lembah Kitab).
- Tiap pos terdiri dari 3 tahap: Kenalan (ucapkan frasa), Latihan (ketuk jawaban), dan
  Bos kecil (3 soal ketuk dengan 3 nyawa). Nyawa habis = ulang pos; bintang yang sudah
  dikumpulkan tetap tersimpan.
- Bintang 1-3 per pos dari ketepatan percobaan pertama. Bos wilayah terbuka bila terkumpul
  minimal 11 dari 18 bintang pos (60%). Menang melawan bos memberi potongan sampul Madarij (1/6).
- Pos terbuka berurutan, tetapi pos yang sudah dicoba dan belum berhasil boleh dilewati
  (tombol "Lewati pos ini"), supaya anak tidak macet.
- Pemandu: Ahmad dan Hamid (tokoh percakapan Dars 6 di kitab).
- Setelan > Mode Guru membuka semua pos dan bos (untuk kelas atau pengujian).
- Wilayah 2 dst. baru tanda "segera hadir". Progres peta tersimpan di perangkat.
- Butir soal tambahan Dars 1-6 mengikuti pola kalimat kitab dan ikut dipakai mode biasa
  (Mufradat kini 71 frasa, Lengkapi 52 kalimat).
Catatan: Dars 1-6 hanya memuat 3 kata benda (kitab, buku tulis, pena), jadi soal antar-pos
sengaja banyak berulang sebagai latihan; isi akan lebih beragam di wilayah berikutnya.

YANG BARU DI V5 (dibawa ke v6): MATERI MENGACU KE KITAB MADARIJUD DURUS JILID 1
-----------------------------------------------------------------
Seluruh materi game kini bersumber dari kitab "مَدَارِجُ الدُّرُوسِ الْعَرَبِيَّةِ" Jilid 1
karya Al-Hajj Muhammad Shabri 'Alawi (cetakan ke-38, 2004), berdasarkan berkas
transkripsi madarij-durus-arabiyah-jilid1.txt (46 halaman). Materi lama dari kitab
Durusul Lughah sudah diganti seluruhnya.

Pilihan bab (Setelan > Pilih Bab (Dars)) mengikuti urutan Dars di kitab. Kitab memakai
judul "الدَّرْسُ ..." (Dars 1-34) tanpa nama bab, jadi kelompoknya dibuat per rentang Dars:
  Dars 1-6   : هَذَا، مَا، هَلْ، نَعَمْ، لَا، أَيْنَ، عَلَى، تَحْتَ (kitab, buku tulis, pena, bangku)
  Dars 7-9   : هَذِهِ، فِي (penggaris, penghapus, tas, tempat tinta, almari)
  Dars 10-14 : warna dan penggunaan أَلْ
  Dars 15-20 : أَنَا/أَنْتَ/هُوَ + fi'il, مَاذَا، مَنْ، بِمَاذَا، بَلْ، أَمَامَ/وَرَاءَ
  Dars 21-26 : عِنْدِي/عِنْدَكَ/عِنْدَهُ، جَانِبَ، مِنْ/إِلَى، يَذْهَبُ/يَرْجِعُ/يَدْخُلُ/يَخْرُجُ
  Dars 27-34 : يَأْخُذُ/يَضَعُ/يَمْسَحُ، يُعَلِّمُ/يَتَعَلَّمُ، يَفْتَحُ/يُغْلِقُ/يَكْنُسُ, perintah, نَحْنُ

Isi data (semua dari teks kitab):
- Mufradat   : 66 frasa dari contoh kalimat tiap Dars (gambar berupa emoji).
- Lengkapi   : 38 kalimat. Satu jawaban benar; pengecoh memakai bentuk yang salah jenis/orang.
- Baca Kisah : 8 percakapan (Dars 6, 9, 20, 22, 24, 26, 28, 30), cuplikan 8-10 kalimat.
                Dars 10-14 dan 27-34 yang tidak memuat percakapan mengambil teks dari Dars lain;
                aplikasi memberi pemberitahuan di layar Briefing.
- Tebak Gambar & Kereta Cepat : 36 kata benda dan warna dari daftar kosa kata kitab (hal. 81-83),
                dikelompokkan menurut Dars tempat kata itu pertama muncul.
Bab dengan kosa kata sedikit (misalnya Dars 1-6 hanya 3 kata) menghasilkan ronde yang lebih
pendek; syarat menang Kereta Cepat menyesuaikan (sekitar 5 dari 8, atau 5/8 dari jumlah gambar).

PERLU DICEK
-----------
Transkripsi kitab memuat tanda [?] pada bagian scan yang kurang jelas dan harakat kadang
kurang pasti. Cuplikan percakapan sengaja dipilih dari bagian yang terbaca jelas. Mohon cocokkan
dengan buku asli sebelum dipakai resmi. Terjemahan Indonesia pada percakapan ditulis ulang
mengikuti arti pada kosa kata kitab. Pilihan emoji hanyalah ilustrasi pengganti gambar kitab.

TAMPILAN (DIBAWA DARI V4)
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
sw.js             Service Worker untuk mode offline (cache: qiraah-kids-v5)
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
  (tarik ke bawah). Cache lama (v5) dihapus otomatis oleh service worker v6.

CATATAN IKON (jika ikon terpasang masih putih/lama)
---------------------------------------------------
Android menyimpan ikon saat pemasangan. Setelah mengunggah versi baru: HAPUS aplikasi
dari layar utama, buka situs di Chrome, muat ulang (tarik ke bawah), lalu pasang lagi.
Pastikan SEMUA file ikon ikut diunggah di folder yang sama dengan index.html.
