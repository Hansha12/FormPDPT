# Formulir PDPT dengan login karyawan

## Google Sheet
1. Buat Google Sheet, buka **Ekstensi > Apps Script**, tempel `Code.gs`, simpan.
2. Pilih fungsi `siapkan`, klik **Jalankan**, lalu izinkan akses.
3. Isi sheet **Karyawan**, satu baris per orang. Login hanya memakai No Karyawan (NIK); kolom PIN boleh dikosongkan.
4. **Deploy > Deployment baru > Aplikasi web**. Jalankan sebagai **Saya**, akses **Siapa saja**.
5. Salin URL yang berakhiran `/exec`.

## GitHub Pages
1. Di `index.html`, ganti `TEMPEL_URL_WEB_APP_DI_SINI` dengan URL tadi.
2. Unggah file ke repository. Untuk logo, unggah juga gambar bernama `logo.png`.
3. **Settings > Pages > Deploy from a branch**, pilih `main` dan `/ (root)`.

Jika `Code.gs` diubah, buat versi baru lewat **Kelola deployment**.
Jangan mengunggah data karyawan ke repository.
