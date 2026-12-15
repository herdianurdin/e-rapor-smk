# Rancangan e-Rapor SMK

> **Status proyek:** Product Discovery & Requirements — kebutuhan produk sedang dituntaskan
> **Versi dokumen:** 0.2.7
> **Tanggal pembaruan:** 15 Desember 2026
> **Kurikulum sasaran:** Kurikulum Merdeka
> **Status implementasi:** belum dimulai

## Tentang proyek

Proyek ini merancang aplikasi e-Rapor SMK yang sederhana, ringan, responsif, dan dapat digunakan oleh banyak SMK swasta. Setiap sekolah menggunakan **satu instalasi mandiri dengan penyimpanan data sekolahnya sendiri**.

Aplikasi direncanakan sebagai aplikasi web yang dapat dijalankan pada server lokal sekolah (LAN), hosting/VPS, atau server lokal yang diakses dari internet melalui opsi tunnel. Aplikasi tidak mewajibkan integrasi atau sinkronisasi Dapodik. Data master sekolah dapat dimasukkan secara manual atau melalui impor Excel.

Skenario uji awal menggunakan 9 rombongan belajar, sekitar 30 siswa per rombel (sekitar 270 siswa), tingkat X–XII, dan contoh program/konsentrasi Farmasi serta RPL. Angka ini adalah baseline kebutuhan, bukan batas kapasitas produk.

## Prinsip produk

1. Sederhana bagi administrator dan guru; satu akun guru dapat memegang beberapa penugasan.
2. Satu instalasi digunakan satu sekolah dan tidak menggabungkan data antarsekolah.
3. Mendukung akses LAN dan online; Cloudflare Tunnel merupakan opsi tambahan, bukan dependensi aplikasi.
4. Tidak mewajibkan Dapodik.
5. Data master dapat diinput manual atau diimpor dari Excel dengan validasi dan pratinjau.
6. Data, penempatan rombel, penugasan, penilaian, dan rapor memiliki konteks periode serta riwayat yang jelas.
7. Mengikuti Kurikulum Merdeka dengan ruang konfigurasi sesuai KSP sekolah.
8. Kenaikan kelas dan kelulusan tetap merupakan keputusan sekolah, bukan keputusan otomatis sistem.
9. Mengutamakan pelindungan data, hak akses sesuai penugasan, audit aktivitas, dan backup yang dapat dipulihkan.
10. Antarmuka berorientasi pada pekerjaan pengguna, mudah dibaca, dan nyaman digunakan pada desktop maupun ponsel.

## Pengguna dan akun

MVP memiliki dua jenis akun: **Administrator** dan **Guru**. Administrator membuat serta mengelola akun guru; pendaftaran mandiri tidak disediakan. Guru dapat memegang beberapa penugasan seperti guru mata pelajaran, wali kelas, pembina ekstrakurikuler, koordinator/fasilitator kokurikuler, dan pembimbing PKL. Hak akses guru mengikuti penugasan yang aktif.

Login menggunakan username; email bersifat opsional. MFA tidak menjadi kebutuhan MVP. Belum ada akun siswa, orang tua, atau instruktur DUDI.

## Kebutuhan produk yang telah dibahas

- Data master sekolah, guru, siswa, program/konsentrasi, rombel, mata pelajaran, dan penugasan.
- Impor Excel khusus data master dan penempatan; impor nilai historis tidak termasuk MVP.
- Wizard konfigurasi awal saat instalasi untuk membantu administrator menyiapkan sekolah; wizard dapat dihentikan dan dilanjutkan kembali.
- Pengelolaan tahun ajaran dan semester dengan status Persiapan, Aktif, dan Ditutup; hanya satu semester Aktif pada satu waktu.
- Penilaian mata pelajaran berbasis TP, STS opsional, SAS, formula nilai rapor, dan deskripsi capaian yang dapat diedit.
- Pengisian nilai berbentuk tabel seperti spreadsheet serta dukungan salin-tempel dari Excel dengan validasi.
- Modul wali kelas, ekstrakurikuler, kokurikuler, dan PKL.
- Satu periode PKL per siswa dapat berisi satu atau beberapa penempatan. Satu tempat dapat menampung beberapa siswa; penempatan siswa yang sama berurutan dan tidak tumpang tindih pada MVP. Setiap siswa memiliki satu guru pembimbing internal yang tetap sama pada seluruh penempatan dalam periode tersebut.
- Bukti asesmen PKL dicatat berdasarkan tempat penempatan dan TP yang relevan; guru menetapkan satu skor akhir dan deskripsi per TP dari keseluruhan bukti, tanpa rata-rata otomatis antar-tempat atau instrumen.
- Asesmen PKL berbasis TP dengan skor dan deskripsi per TP; instrumen DUDI, laporan, dan presentasi menjadi bukti asesmen, bukan tiga angka yang dirata-ratakan.
- Rapor utama menampilkan nilai ringkasan PKL yang ditetapkan secara holistik oleh guru pembimbing tanpa rata-rata otomatis; Rapor PKL terperinci menampilkan seluruh riwayat penempatan dan capaian akhir per TP.
- Administrator boleh membantu input nilai PKL, sedangkan satu guru pembimbing internal per siswa memvalidasi dan menyelesaikan penilaian seluruh periode; perubahan administrator dicatat dalam audit log.
- Rapor PKL terperinci, catatan pembimbing/instruktur, serta rekap kehadiran per penempatan dan total periode.
- Penerbitan rapor, koreksi berversi, PDF per siswa, dan kebutuhan PDF gabungan kelas yang masih perlu dipastikan.
- Kenaikan kelas, kelulusan, SKL, transkrip, dan alumni dengan keputusan akhir oleh sekolah.
- Transkrip mengikuti Kepmendikdasmen 177/2026 dan rujukan penulisan nilai Permendikbudristek 21/2022: daftar mata pelajaran sesuai kurikulum, nilai tiap mata pelajaran pada skala 0–100 dengan pembulatan dua angka desimal, serta ketentuan administrasi penerbitan. Formula nilai lintas semester dan rata-rata pada transkrip/SKL tetap perlu diputuskan.
- Audit log, notifikasi dalam aplikasi, dashboard berbasis tugas, serta rekomendasi backup/restore.
- Akses LAN, hosting/VPS, dan Cloudflare Tunnel sebagai opsi tambahan.

## Arah UI yang disepakati

Clean Minimal dengan sentuhan Soft & Friendly. Dashboard berbeda sesuai peran, berorientasi pada pekerjaan dan kelengkapan data. Visualisasi dipakai untuk membaca progres, distribusi, serta anomali; tabel tetap menjadi pilihan utama untuk detail dan koreksi data. WCAG 2.2 Level AA menjadi sasaran aksesibilitas desain dan pengujian, bukan klaim kepatuhan yang sudah teruji.

## Yang belum menjadi rancangan teknis

Belum ada keputusan final tentang arsitektur sistem, skema/database, framework, bahasa pemrograman, API, mekanisme autentikasi teknis, desain deployment terperinci, atau skills/instruksi AI agent. Dokumen saat ini menjelaskan kebutuhan produk dan batas perilaku yang diharapkan, bukan cara teknis membangunnya.

Keputusan kebutuhan produk untuk modul PKL, termasuk beberapa penempatan dalam satu periode dan penggabungan bukti per TP, telah ditetapkan. Detail format PDF dan titimangsa rapor masih mengikuti pertanyaan terbuka terkait rapor. Lihat `docs/OPEN-QUESTIONS.md`.

## Struktur repository

```text
.
├── README.md
├── LICENSE
├── PACKAGE-MANIFEST.json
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
│   ├── accounts-and-access.md
│   ├── ui-ux-and-dashboards.md
│   ├── deployment-and-installation.md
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
2. Baca `docs/regulatory-references.md` untuk acuan pendidikan dan pelindungan data.
3. Baca dokumen modul sesuai pekerjaan yang sedang ditinjau.
4. Gunakan `docs/decision-log.md` untuk keputusan yang sudah disetujui.
5. Periksa `docs/OPEN-QUESTIONS.md` sebelum membuat asumsi atau menyusun spesifikasi lebih lanjut.
6. Gunakan `backlog/BACKLOG.md` sebagai urutan pekerjaan penuntasan kebutuhan.

## Status backlog

Backlog saat ini berisi discovery, validasi regulasi, dan dokumentasi kebutuhan. **Backlog implementasi teknis belum dibuat.** Arsitektur, basis data, framework, API, strategi testing teknis, dan skills AI agent baru dibahas setelah kebutuhan produk disepakati dan diaudit.

## Lisensi dan kerahasiaan

Proyek menggunakan ketentuan **Proprietary — Prior Written Permission Required**. Penggunaan, penyalinan, modifikasi, pengembangan turunan, pemasangan, distribusi, publikasi, dan publikasi ulang memerlukan izin tertulis terlebih dahulu dari pemegang hak cipta. Lihat [LICENSE](LICENSE).

Selama ketentuan tersebut dipertahankan, repository harus berstatus **Private**. Periksa dan ubah visibilitas repository secara manual bila masih Public. Pastikan placeholder pemegang hak cipta pada `LICENSE` telah diganti dengan nama yang benar sebelum distribusi. Dokumen ini bukan nasihat hukum.

## Catatan penting

Dokumen ini adalah rancangan kebutuhan produk, bukan pernyataan bahwa aplikasi sudah dibangun atau telah memenuhi seluruh regulasi. Ketentuan pendidikan dan pelindungan data harus diverifikasi kembali terhadap sumber resmi yang berlaku pada saat implementasi dan penggunaan.
