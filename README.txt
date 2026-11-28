QIRA'AH KIDS - DURUSUL LUGHAH PWA (v3)
======================================

ISI PAKET
---------
index.html        Seluruh aplikasi dalam SATU file (HTML + CSS + JavaScript + data).
                  Cukup buka dua kali, atau unggah file ini ke hosting.
sw.js             Service Worker untuk mode offline
manifest.json     Konfigurasi instalasi PWA
icon.svg          Ikon sumber (vektor)
icon-192.png / icon-512.png                 Ikon biasa (sudut membulat)
icon-maskable-192.png / icon-maskable-512.png  Ikon Android penuh sampai tepi (dipotong launcher)
icon-180.png                                Ikon iPhone/iPad (tanpa transparansi)

PENTING: Jika membuka dari dalam zip, EKSTRAK dulu seluruh isinya. Jangan
menyalin hanya index.html ke tempat lain, karena sw.js dan ikon ikut dibutuhkan
untuk pasang aplikasi dan mode offline.

PERUBAHAN v3 (HANYA TAMPILAN)
-----------------------------
Tampilan mengikuti berkas "Qira'ah Kids - Durusul Lughah Game UI":
- Layar berbentuk kolom ponsel: HUD atas (bintang, streak, lencana, setelan),
  Lobby "Pilih Game" dengan kartu 5 mode, tombol START besar, layar briefing
  ("AYO MULAI!"), lalu layar bermain dengan tombol keluar (konfirmasi).
- Tombol 3D, warna, ikon SVG, dan font mengikuti desain UI.
- Pilih Bab kini ada di menu Pengaturan (ikon gerigi), bukan di Lobby.
- Logika game, materi, pengenalan suara, skor, lencana, filter bab, dan
  penyimpanan progres TIDAK diubah. Pilihan bab tetap ada di Lobby.
- Cache offline dinaikkan ke qiraah-kids-v4 agar tampilan baru langsung dipakai.

MODE GAME (5 mode)
------------------
1. Mufradat & Gambar     : lihat gambar/kata, ucapkan frasa Arab ke mikrofon.
2. Lengkapi Kalimat      : pilih kata yang tepat lalu baca kalimat lengkapnya.
3. Baca Kisah Nyaring    : baca teks cerita kalimat demi kalimat.
4. Tebak Gambar          : gambar muncul dengan hitung mundur 15 detik; pilih kata
                           Arab yang tepat. Jawaban benar boleh dilanjutkan dengan
                           membaca kata itu untuk bonus +2 bintang.
5. Kereta Cepat (Baca Gambar Lewat): gambar lewat satu per satu (8 gambar). Baca kata Arab di
                           kartu sebelum waktu 8 detik habis. Benar 5 dari 8 atau
                           lebih = "You Win!" dan bonus +5 bintang.

CARA MENJALANKAN
----------------
1. Unggah SELURUH isi folder ini ke hosting HTTPS (GitHub Pages, Netlify, Vercel,
   atau Firebase Hosting). Unggah juga sw.js, manifest.json, dan ketiga ikon.
2. Buka URL-nya di Chrome Android atau Edge, lalu pilih "Instal aplikasi".
3. Tampilan (Tailwind) sudah tertanam di index.html, jadi tidak butuh internet.
   Font Google (Fredoka, Nunito, Noto Naskh Arabic, Amiri) dimuat saat online dan disimpan oleh
   service worker; tanpa font itu aplikasi memakai font sistem (tetap terbaca).
4. Browser minimal: Chrome/Edge 111+, Safari 16.4+, Firefox 128+.

CARA MEMBUAT APK ANDROID
------------------------
Masukkan URL hosting ke https://www.pwabuilder.com lalu pilih "Android" untuk
mengunduh file APK/AAB. Ikon PNG sudah disediakan agar proses ini lancar.

CATATAN PENTING
---------------
- Pengenalan suara memakai Web Speech API (ar-SA). Paling stabil di Chrome Android
  dan Edge. Di browser yang tidak mendukung, gunakan tombol "Simulasi Suara" (untuk
  guru/orang tua).
- Mikrofon hanya bisa dipakai setelah pengguna menekan tombol mikrofon, dan wajib
  lewat HTTPS (atau localhost saat pengembangan).
- Progres (bintang, streak, lencana) disimpan di perangkat masing-masing (localStorage).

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
