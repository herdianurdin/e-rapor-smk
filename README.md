# Rancangan e-Rapor SMK

> **Status proyek:** tahap penemuan kebutuhan dan perancangan konsep produk  
> **Versi dokumen:** 0.1.0  
> **Tanggal paket:** 14 Desember 2026  
> **Kurikulum sasaran:** Kurikulum Merdeka  
> **Status implementasi:** belum dimulai

## Tentang proyek

Proyek ini merancang aplikasi e-Rapor SMK yang lebih sederhana dan mudah digunakan untuk kebutuhan pengelolaan hasil belajar dan penerbitan rapor internal sekolah. Aplikasi ditujukan untuk digunakan oleh banyak SMK swasta melalui **satu instalasi untuk satu sekolah**.

Aplikasi dirancang sebagai aplikasi web mandiri yang dapat ditempatkan pada server lokal sekolah, web hosting umum, VPS, atau server lokal yang diakses melalui tunnel. Aplikasi tidak bergantung pada integrasi Dapodik. Data sekolah dapat dimasukkan secara manual maupun melalui file Excel.

Rancangan awal menggunakan skenario sekolah dengan 9 rombongan belajar, masing-masing sekitar 30 siswa (sekitar 270 siswa), tingkat X–XII, dan contoh program/keahlian Farmasi serta RPL. Angka ini adalah skenario awal untuk menguji kebutuhan, bukan batas kapasitas produk.

## Prinsip produk

1. Sederhana bagi administrator, guru, dan wali kelas.
2. Satu instalasi digunakan oleh satu sekolah; data sekolah tidak digabung dengan sekolah lain.
3. Mendukung akses LAN maupun online sesuai lingkungan hosting sekolah.
4. Tidak mewajibkan integrasi atau sinkronisasi Dapodik.
5. Data master dapat dimasukkan manual maupun diimpor dari Excel.
6. Menjaga riwayat siswa, nilai, dan rapor lintas semester serta tahun ajaran.
7. Mengikuti Kurikulum Merdeka dan mengakomodasi kebijakan operasional Kurikulum Satuan Pendidikan (KSP) masing-masing sekolah.
8. Keputusan akademik seperti kenaikan kelas dan kelulusan tetap menjadi kewenangan sekolah; aplikasi hanya membantu pemeriksaan dan dokumentasi.
9. Mengutamakan data yang akurat, akses yang sesuai tugas, dan kemudahan pencadangan/pemulihan.

## Pengguna utama

- **Administrator:** menyiapkan identitas sekolah, periode akademik, data master, penugasan, pengaturan nilai, format rapor, dan pengelolaan sistem.
- **Guru:** satu akun dapat memiliki beberapa penugasan, misalnya guru mata pelajaran, wali kelas, pembina ekstrakurikuler, koordinator/fasilitator kokurikuler, atau pembimbing PKL. Menu tersedia berdasarkan penugasan.

Tidak dirancang akun terpisah untuk setiap jabatan guru. Instruktur DUDI dan orang tua belum menjadi pengguna aplikasi pada cakupan awal.

## Status ruang lingkup

### Sudah dibahas sebagai kebutuhan produk

- Data master sekolah, guru, siswa, program/konsentrasi keahlian, rombel, mata pelajaran, dan penugasan.
- Input manual dan impor Excel.
- Manajemen tahun ajaran dan semester.
- Penilaian mata pelajaran berbasis TP, STS opsional, SAS, formula nilai rapor, serta deskripsi yang dapat diedit.
- Modul wali kelas dan kelengkapan dokumen rapor.
- Ekstrakurikuler dengan predikat dan deskripsi.
- Kokurikuler dengan delapan dimensi profil lulusan dan satu deskripsi gabungan per siswa per semester.
- PKL sebagai mata pelajaran khusus SMK dan dokumen Rapor PKL.
- Kenaikan kelas, kelulusan, SKL, transkrip, dan alumni.
- Hak penerbitan rapor oleh administrator dan wali kelas sesuai cakupan kelas.

### Belum dibahas sampai tuntas

- Detail backup, restore, keamanan, retensi, dan perlindungan data.
- Detail format resmi transkrip dan pemetaan nilai historis ke transkrip.
- Detail KSP, daftar mapel, serta struktur program/konsentrasi per sekolah.
- Rubrik terperinci untuk PKL dan kokurikuler.
- Ketentuan final deskripsi otomatis dan pembulatan nilai.
- Arsitektur sistem, desain basis data, framework, API, desain UI/UX, dan instruksi/skills AI agent.

Lihat [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md) dan [backlog/BACKLOG.md](backlog/BACKLOG.md).

## Struktur repository

```text
.
├── README.md
├── LICENSE
├── docs/
│   ├── README.md
│   ├── product-vision.md
│   ├── product-scope.md
│   ├── regulatory-references.md
│   ├── school-and-user-requirements.md
│   ├── academic-structure.md
│   ├── assessment-and-grading.md
│   ├── teacher-workflow.md
│   ├── homeroom-workflow.md
│   ├── extracurricular.md
│   ├── cocurricular.md
│   ├── pkl.md
│   ├── report-card.md
│   ├── promotion-graduation-alumni.md
│   ├── academic-periods.md
│   ├── data-management-and-import.md
│   ├── security-backup-restore.md
│   ├── decision-log.md
│   └── OPEN-QUESTIONS.md
└── backlog/
    ├── README.md
    ├── BACKLOG.md
    ├── priorities.md
    ├── items/
    └── templates/
```

## Cara membaca dokumen

1. Mulai dari `docs/product-vision.md` dan `docs/product-scope.md`.
2. Baca `docs/regulatory-references.md` sebelum mengubah keputusan yang terkait ketentuan pendidikan.
3. Baca dokumen modul untuk memahami kebutuhan per peran.
4. Periksa `docs/decision-log.md` untuk membedakan keputusan yang sudah disepakati dan usulan.
5. Periksa `docs/OPEN-QUESTIONS.md` dan `backlog/BACKLOG.md` sebelum memulai tahap berikutnya.

## Status backlog

Backlog awal hanya berisi pekerjaan penuntasan kebutuhan, validasi regulasi, dan dokumentasi produk. **Backlog implementasi teknis belum dibuat** karena arsitektur dan pilihan teknologi belum dibahas.

## Lisensi dan kerahasiaan

Proyek ini menggunakan ketentuan **Proprietary — Prior Written Permission Required**. Penggunaan, penyalinan, modifikasi, pengembangan turunan, pemasangan, distribusi, publikasi, dan publikasi ulang memerlukan izin tertulis terlebih dahulu dari pemegang hak cipta. Lihat [LICENSE](LICENSE).

**Penting untuk GitHub:** selama syarat izin tertulis tersebut dipertahankan, repository harus menggunakan visibilitas **Private**. Menurut GitHub Terms of Service yang berlaku sejak 27 April 2026, repository publik memberi pengguna GitHub hak untuk melihat dan melakukan fork melalui layanan GitHub. Ketentuan platform tersebut tidak dapat dihapus hanya dengan menambahkan lisensi khusus. Referensi: [GitHub Terms of Service, bagian D.5](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) dan [GitHub — Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).

Sebelum repository dibuat atau dipublikasikan, ganti placeholder pemegang hak cipta di `LICENSE` dengan nama pemegang hak yang benar. Dokumen ini bukan nasihat hukum; pemegang hak dapat meminta pemeriksaan hukum sebelum distribusi komersial atau penegakan lisensi.

## Catatan penting

Dokumen ini adalah rancangan kebutuhan produk, bukan pernyataan bahwa aplikasi sudah sesuai seluruh regulasi atau siap digunakan sekolah. Setiap ketentuan pendidikan harus diverifikasi kembali terhadap regulasi dan panduan resmi yang berlaku pada saat implementasi dan penggunaan.
