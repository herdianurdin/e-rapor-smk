# Keamanan, Pelindungan Data, Backup, dan Restore

**Status:** persyaratan produk dan rekomendasi operasional awal; desain keamanan teknis belum dibuat.

## 1. Konteks dan prinsip pelindungan data

Aplikasi menyimpan data pribadi siswa/guru, identitas orang tua/wali yang relevan, kehadiran, nilai, deskripsi perkembangan, dokumen PKL, rapor, SKL, transkrip, dan arsip alumni. Pelindungan data harus menjadi kebutuhan sejak awal.

Acuan hukum utama yang perlu ditinjau adalah UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi serta peraturan terkait penyelenggaraan sistem elektronik. Rincian peran sekolah, dasar pemrosesan, pemberitahuan privasi, persetujuan yang relevan, retensi, dan penanganan insiden masih perlu divalidasi bersama pihak yang memahami kewajiban hukum sekolah. Lihat `regulatory-references.md`.

## 2. Akses dan akun

- MVP hanya memiliki akun Administrator dan Guru.
- Akses guru dibatasi berdasarkan penugasan aktif.
- Tidak ada akun siswa, orang tua, atau instruktur DUDI pada MVP.
- Username menjadi identitas login; email opsional.
- MFA tidak termasuk MVP.
- Reset kata sandi dilakukan melalui administrator; kata sandi lama tidak dapat dilihat.
- Login perlu memiliki pembatasan percobaan gagal dan sesi yang berakhir setelah tidak aktif; nilai ambang teknis belum ditentukan.
- Akses rapor, leger, dan file siswa tidak boleh publik.
- Akses online/tunnel tidak menggantikan autentikasi aplikasi.

## 3. Audit log

Aktivitas penting yang dicatat minimal meliputi:
- perubahan nilai TP, STS, SAS, nilai PKL, dan hasil kegiatan siswa;
- perubahan biodata siswa/guru;
- perubahan penugasan dan anggota rombel;
- impor data beserta ringkasan hasilnya;
- penerbitan, koreksi, dan penerbitan ulang rapor;
- pembukaan/penutupan semester;
- perubahan formula dan ambang internal;
- tindakan backup dan restore.

Catatan minimal memuat pengguna, waktu, jenis aktivitas, objek yang berubah, nilai sebelum/sesudah bila relevan, dan alasan untuk tindakan yang mensyaratkan alasan.

Riwayat tidak dapat diubah atau dihapus oleh guru maupun administrator biasa. Koreksi direkam sebagai aktivitas baru. Jangka retensi, kebutuhan penghapusan karena kewajiban hukum, dan perlindungan dari administrator sistem/infrastruktur masih perlu dirancang.

## 4. Backup

Backup sekurang-kurangnya perlu mencakup:
- database;
- file upload dan lampiran;
- template rapor serta dokumen sekolah yang dibutuhkan;
- konfigurasi sekolah yang diperlukan untuk pemulihan.

### Rekomendasi operasional awal

Ini merupakan rekomendasi, bukan aturan yang dipaksakan pada setiap sekolah:
1. backup otomatis harian jika server mendukung penjadwalan;
2. backup manual kapan saja, khususnya sebelum pembaruan aplikasi atau perubahan besar;
3. setidaknya satu salinan berada di luar server aplikasi;
4. file backup dienkripsi dan akses dibatasi;
5. integritas backup diperiksa;
6. restore diuji berkala;
7. retensi awal yang dapat dijadikan titik mulai: 7 backup harian, 4 mingguan, dan 3 bulanan.

Sekolah dapat menyesuaikan retensi dan lokasi backup berdasarkan kapasitas, kebutuhan, kebijakan, serta risiko operasionalnya.

## 5. Restore dan pemulihan

Proses restore perlu:
- memvalidasi arsip dan integritas backup;
- memastikan kompatibilitas versi aplikasi/data;
- memberi peringatan bahwa pemulihan dapat mengganti data berjalan;
- meminta konfirmasi administrator yang berwenang;
- mencatat pelaksana, waktu, sumber backup, dan hasil;
- menyediakan panduan pemulihan sebelum sistem digunakan kembali.

## 6. Keamanan aplikasi dan file

Pada tahap desain teknis, risiko web umum perlu ditangani, termasuk akses tidak sah, injeksi, CSRF, XSS, pemalsuan/penyalahgunaan upload, kebocoran file, paparan kredensial, dan konfigurasi HTTPS. Dokumen ini belum memilih teknologi mitigasi tertentu.

## 7. Hal yang masih terbuka

- Jangka retensi audit log dan data akademik.
- Dasar pemrosesan dan tata cara pemberitahuan/persetujuan yang tepat untuk tiap kategori data, khususnya data anak.
- Prosedur pembaruan aplikasi dan migrasi data yang aman.
- Prosedur keamanan akses publik, domain, HTTPS, dan tunnel.
- Pengujian keamanan, penanganan insiden, serta tanggung jawab sekolah/pengelola server.
- Detail kebijakan kata sandi, batas percobaan login, dan timeout sesi.

Tidak ada framework, database, algoritme hashing, layanan backup, atau topologi server yang dikunci dalam dokumen ini.
