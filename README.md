# Presensi Sholat Siswa — Template Multi-Sekolah

Paket ini adalah salinan template agar sekolah lain dapat memakai aplikasi dengan akun Google, spreadsheet, folder foto, identitas, dan logo sekolah masing-masing. Setiap sekolah memiliki backend dan data sendiri.

## Isi paket
- `index.html` — halaman aplikasi (kamera, login, presensi).
- `config.js` — nama sekolah, logo, warna, dan URL Apps Script.
- `logo-sekolah.png` — logo awal; ganti dengan logo sekolah baru memakai nama file yang sama.
- `Code.gs` — backend Google Apps Script.

## A. Persiapan Google milik sekolah baru
1. Dengan akun Google sekolah, buat Google Spreadsheet baru.
2. Buat sheet `Siswa` dengan kolom baris pertama: `NIS | Nama | Password | Kelas | Status`. Isi data siswa; status akun harus `Aktif`.
3. Buat folder Google Drive baru untuk foto presensi.
4. Salin ID Spreadsheet dari bagian `/d/ID_SPREADSHEET/edit` pada URL. Salin ID folder dari URL folder Drive.

## B. Pasang backend
1. Buka https://script.google.com/ menggunakan akun Google sekolah.
2. Buat project baru, lalu tempel seluruh isi `Code.gs`.
3. Pada bagian paling atas `Code.gs`, ganti `SPREADSHEET_ID` dan `DRIVE_FOLDER_ID` dengan ID milik sekolah. Jangan mengirim password akun Google kepada siapa pun.
4. Simpan, lalu jalankan fungsi `doGet` hanya untuk memastikan project tersimpan (deployment akan meminta otorisasi saat pertama kali).
5. Pilih **Deploy → New deployment → Web app**. Atur **Execute as: Me**. Pilih akses yang sesuai kebijakan sekolah (misalnya Anyone jika siswa tidak diwajibkan login Google). Klik Deploy dan berikan izin yang diminta.
6. Salin URL Web App yang berakhiran `/exec`.

## C. Atur identitas frontend
1. Buka `config.js` dengan editor teks.
2. Ubah `schoolName` menjadi nama sekolah.
3. Ubah `apiUrl` menjadi URL `/exec` hasil deployment sekolah tersebut.
4. Ganti file `logo-sekolah.png` dengan logo sekolah. Pertahankan nama file tersebut.
5. Sesuaikan `themeColor` bila diperlukan (format hex, misalnya `#e51d2a`).
6. Upload `index.html`, `config.js`, dan `logo-sekolah.png` ke satu hosting HTTPS yang sama (GitHub Pages, Netlify, atau hosting sekolah).

## D. Uji sebelum dipakai
- Buka URL hosting di HP dan laptop.
- Pastikan nama dan logo sekolah sudah benar.
- Login dengan satu akun siswa uji.
- Pastikan kamera meminta izin dan foto dapat diambil.
- Kirim satu presensi uji, lalu periksa baris baru di sheet `Presensi` dan file foto di folder Drive.
- Uji bahwa presensi ganda pada sholat dan tanggal yang sama ditolak.

## Catatan penting
- Frontend dan backend berjalan di tempat berbeda, sehingga konfigurasi memang terdiri dari `config.js` (identitas dan URL aplikasi) serta dua ID pada bagian pengaturan `Code.gs` (database dan folder foto). Ini mencegah frontend harus diberi akses langsung ke data Google.
- Jangan menggunakan Spreadsheet atau folder foto sekolah lain. Setiap sekolah wajib membuat dan menggunakan miliknya sendiri.
- Jangan membagikan file `Code.gs` yang berisi ID database internal ke publik bila tidak diperlukan. ID bukan password, tetapi sebaiknya tetap dikelola dengan tertib.
- Backend mengikuti aturan waktu presensi WIB dan pencegahan presensi ganda dari versi asal.
- Jika mengubah `Code.gs` setelah deployment: **Deploy → Manage deployments → Edit → New version → Deploy**. URL `/exec` biasanya tetap sama.
- Hosting frontend harus HTTPS agar kamera dapat digunakan.
