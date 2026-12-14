# Kebutuhan Sekolah dan Pengguna

## 1. Model penggunaan

- Aplikasi bersifat mandiri/self-hosted.
- Satu instalasi untuk satu sekolah.
- Data satu sekolah tidak digabung dengan data sekolah lain.
- Aplikasi mendukung akses melalui jaringan lokal (LAN) dan akses online sesuai lingkungan hosting/server sekolah.
- Integrasi atau sinkronisasi Dapodik tidak diwajibkan.
- Sekolah mengelola akun, data, konfigurasi, dan dokumennya sendiri.

## 2. Kondisi dokumen KSP sekolah contoh

Belum ada dokumen KSP/KOSP sekolah contoh yang menjadi sumber konfigurasi. Aplikasi tidak boleh mengarang struktur kurikulum sekolah. Struktur referensi nasional dapat menjadi titik awal, sedangkan sekolah menetapkan KSP dan administrator mengonfigurasi data akademik sesuai dokumen sekolah yang sah.

## 3. Profil skenario awal

| Elemen | Skenario |
|---|---|
| Jenjang | SMK swasta |
| Tingkat | X, XI, XII |
| Rombel | 9 |
| Siswa per rombel | Sekitar 30 |
| Total siswa | Sekitar 270 |
| Program contoh | Farmasi dan RPL |
| Kurikulum produk | Kurikulum Merdeka |

Profil ini merupakan contoh uji kebutuhan, bukan batas kapasitas atau konfigurasi wajib.

## 4. Jenis akun

### Administrator

Mengelola identitas sekolah, tahun ajaran/semester, master data, impor Excel, struktur program/rombel/mapel, penugasan, formula dan ambang internal, template rapor, backup/restore, akun guru, serta penerbitan dan administrasi akademik lintas kelas.

### Guru

Satu akun dapat memegang beberapa penugasan: guru mapel, wali kelas, pembina ekstrakurikuler, koordinator/fasilitator kokurikuler, pembimbing PKL, atau penilai sesuai tugas. Menu dan kewenangan muncul mengikuti penugasan aktif.

## 5. Batas akses

- Guru mapel hanya mengelola TP dan penilaian pada mapel/rombel yang ditugaskan.
- Guru tidak mengubah formula umum atau bobot semester yang ditetapkan administrator.
- Wali kelas mengelola tugas administrasi, kelengkapan rapor, dan penerbitan untuk rombel binaannya.
- Wali kelas tidak mengubah nilai akademik yang menjadi tanggung jawab guru mapel.
- Pembina ekstrakurikuler hanya mengelola kegiatan yang ditugaskan.
- Guru kokurikuler mengakses kegiatan/kelompok sesuai penugasan.
- Pembimbing PKL mengakses kelompok dan siswa bimbingannya.
- Administrator memiliki akses lintas kelas untuk pengelolaan sekolah.
- Hak akses digabung berdasarkan beberapa penugasan guru; adanya satu penugasan tidak otomatis memberi akses ke semua modul.

## 6. Pengguna eksternal

Untuk MVP tidak disediakan akun siswa, orang tua, instruktur DUDI, atau portal perusahaan. Dokumen/hasil dari pihak eksternal dimasukkan oleh guru atau administrator sesuai tanggung jawabnya.

## 7. Pengalaman pengguna

- Dashboard berbeda berdasarkan peran, tetapi menggunakan pola UI yang konsisten.
- Menu mengikuti pekerjaan dan penugasan pengguna.
- Guru tidak ditampilkan menu yang tidak relevan.
- Daftar siswa/nilai mendukung pencarian, filter, pengurutan, dan pagination.
- Status pekerjaan dan kekurangan data terlihat jelas.
- Pengisian massal dan input satu per satu sama-sama tersedia.
- Guru tidak perlu memahami konfigurasi teknis sistem.
- Detail style dan visualisasi diatur pada `ui-ux-and-dashboards.md`.

## 8. Performa pada tingkat kebutuhan produk

Aplikasi perlu menangani siswa, kelas, mapel, TP, nilai, dan riwayat semester tanpa memuat seluruh data ke satu tampilan sekaligus. Angka 270 siswa menjadi baseline awal; kapasitas lebih tinggi perlu diuji pada fase desain dan pengembangan.
