# Keamanan, Backup, dan Restore — Ruang Lingkup Awal

**Status:** belum dirancang secara rinci; dicatat agar tidak terlupakan.

## 1. Konteks data

Aplikasi akan menyimpan data pribadi siswa dan guru, identitas orang tua/wali, data kehadiran, nilai, deskripsi perkembangan, dokumen PKL, rapor, SKL, transkrip, dan arsip alumni. Karena itu, keamanan dan pelindungan data merupakan kebutuhan utama, bukan pekerjaan tambahan setelah aplikasi selesai.

Acuan awal pelindungan data adalah UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi. Kepatuhan rinci dan peran sekolah sebagai pengendali/pemroses data harus dianalisis lebih lanjut.

## 2. Kebutuhan yang harus dirancang

- Autentikasi yang aman.
- Hak akses administrator dan guru berdasarkan penugasan.
- Pembatasan akses wali kelas ke rombel binaannya.
- Pencatatan perubahan nilai, rapor, penugasan, dan keputusan penting.
- Pengamanan file upload dan dokumen hasil cetak.
- Perlindungan kredensial dan sesi pengguna.
- Perlindungan terhadap akses tidak sah, injeksi, CSRF, XSS, dan risiko web umum lainnya.
- Pengelolaan HTTPS saat aplikasi diakses dari jaringan publik.
- Kebijakan akun nonaktif dan penggantian kata sandi.
- Kebijakan retensi dan penghapusan data.
- Penanganan insiden dan pemulihan layanan.

## 3. Backup

Aplikasi perlu mendukung pencadangan setidaknya terhadap:
- database;
- file upload dan lampiran;
- template rapor dan dokumen penting;
- konfigurasi sekolah yang diperlukan untuk pemulihan.

Backup harus dapat diunduh/disimpan oleh sekolah dan tidak hanya berada pada server yang sama.

## 4. Restore

Proses pemulihan perlu:
- memvalidasi arsip backup;
- memastikan versi aplikasi/data kompatibel;
- memberi peringatan bahwa restore dapat mengganti data berjalan;
- meminta konfirmasi administrator;
- mencatat pelaksana dan waktu;
- menyediakan panduan pemulihan sebelum sistem dioperasikan kembali.

## 5. Hal yang belum diputuskan

- Frekuensi backup otomatis/manual.
- Retensi backup.
- Enkripsi backup.
- Lokasi penyimpanan backup.
- Apakah backup dapat dijadwalkan.
- Prosedur pemulihan setelah kerusakan server.
- Prosedur migrasi versi aplikasi.
- Audit keamanan dan pengujian penetrasi.
- Persetujuan dan dasar pemrosesan data siswa/orang tua.

Tidak ada teknologi atau mekanisme implementasi yang dikunci dalam dokumen ini.
