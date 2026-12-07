JAYA BERKAT MOBIL SURABAYA - CARA DEPLOY
==========================================
Website: Company Profile Jaya Berkat Mobil Surabaya (versi VoltDrive, v4)
Isi zip: index.html (seluruh website dalam 1 file, gambar sudah inline)
         README-DEPLOY.txt (file ini)

CARA DEPLOY (pilih salah satu):
1. Netlify Drop (paling gampang, gratis, tanpa daftar ribet):
   - Buka https://app.netlify.com/drop
   - Drag & drop folder hasil extract zip ini (atau file index.html)
   - Dapat alamat .netlify.app, bisa ganti domain sendiri nanti.
2. Vercel / GitHub Pages:
   - Upload index.html sebagai file utama (root), deploy seperti biasa.
3. Hosting cPanel / Hostinger / Niagahoster:
   - Extract zip, upload index.html ke public_html/
   - Buka domain kamu, website langsung tampil.
4. Coba lokal dulu:
   - Extract zip, double-click index.html, buka di Chrome/Safari.

CATATAN PENTING:
- Website ini statis, tanpa database, tanpa login.
- Animasi GSAP / Lenis dan font dimuat dari CDN, jadi pengunjung
  perlu internet supaya animasi dan font tampil penuh.
  Tanpa internet pun konten, foto, harga, dan tombol WhatsApp tetap tampil.
- Semua link WhatsApp (0812346579101), alamat Jl. Raya Menganti
  Babatan 700, Wiyung, Surabaya, dan rute Google Maps sudah di dalam file.
- Kalau ada revisi desain/harga, minta file zip baru — jangan edit
  file hasil export langsung, karena revisi dibuat dari artifact aslinya.
