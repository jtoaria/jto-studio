CARA PASANG JTO MUSIC STUDIO SEBAGAI PWA (GitHub Pages)

1. Buat akun di github.com (gratis), lalu klik "New repository".
   - Nama: jto-studio (bebas)
   - Pilih Public, klik "Create repository".
2. Klik "uploading an existing file", lalu seret SEMUA isi folder ini:
   index.html, manifest.webmanifest, sw.js, dan folder icons/
   (Upload isinya, bukan file zip-nya.) Klik "Commit changes".
3. Buka Settings > Pages. Pada "Branch" pilih main dan folder / (root), klik Save.
4. Tunggu 1-2 menit. Alamatnya: https://USERNAME.github.io/jto-studio/
5. Buka alamat itu di Chrome HP, tekan menu titik tiga > "Instal aplikasi"
   (atau "Tambahkan ke layar utama").

CATATAN
- Setelah mengubah index.html, naikkan VERSION di sw.js (mis. v1 -> v2) agar HP memakai versi baru.
- API key diisi sendiri di menu Engine Settings dan tersimpan di HP Anda, bukan di GitHub.
- Repository Public berarti kode HTML bisa dilihat orang lain. Jangan menulis API key di dalam file.
