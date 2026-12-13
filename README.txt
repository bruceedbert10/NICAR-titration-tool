NICAR TITRATION TOOLS (aplikasi PWA)
=====================================

Isi folder (semua file di satu tingkat, JANGAN dibuat subfolder):
  index.html, manifest.webmanifest, sw.js,
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png

1. UNGGAH KE GITHUB PAGES
  a. github.com -> New repository -> nama: NICAR-titration-tool -> Public -> Create.
  b. Add file -> Upload files -> seret SEMUA file di atas sekaligus -> Commit changes.
  c. Settings -> Pages -> Source: Deploy from a branch -> Branch: main, folder: / (root) -> Save.
  d. Tunggu 1-2 menit. Alamat aplikasi:
       https://bruceedbert10.github.io/NICAR-titration-tool/

2. PASANG SEBAGAI APLIKASI (harus dari alamat https di atas)
  Windows - Edge   : ... -> Aplikasi -> Instal situs ini sebagai aplikasi
                     -> centang "Buat pintasan desktop".
  Windows - Chrome : ikon Instal di address bar, atau tombol "Pasang aplikasi"
                     di header, atau menu -> Transmisikan, simpan, dan bagikan
                     -> Instal halaman sebagai aplikasi.
                     Ikon desktop: buka chrome://apps -> klik kanan -> Buat pintasan -> Desktop.
  Android - Chrome : menu titik tiga -> Instal aplikasi / Tambahkan ke layar utama -> Instal.

  Setelah dibuka sekali saat online, aplikasi tetap jalan tanpa internet.

3. CARA MEMPERBARUI
  a. Ganti index.html (dan file lain yang berubah) di repo -> Commit.
  b. Buka sw.js, naikkan versi cache: nicardipine-v4 -> nicardipine-v5 -> Commit.
  c. Buka aplikasi 1-2 kali saat online; versi baru akan termuat.
     Bila belum berubah: tekan Ctrl+Shift+R di browser.

4. CATATAN DATA
  Log titrasi hanya ada di layar dan hilang saat aplikasi ditutup/dimuat ulang.
  Tidak ada data pasien yang disimpan atau dikirim ke server.
  Gunakan tombol "Copy log" untuk menempelkan log ke rekam medis.
