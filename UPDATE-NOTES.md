# Catatan Paket Revisi Kebutuhan PKL e-Rapor SMK — 14 Desember 2026

Paket ini merupakan **overlay** untuk repository `herdianurdin/e-rapor-smk` branch `main`, berdasarkan baseline paket 0.2.0. Paket ini bukan salinan penuh repository.

## Perubahan utama

1. Mengganti formula rata-rata tiga komponen PKL (DUDI + laporan + presentasi) yang sebelumnya dicatat sebagai keputusan. Formula tersebut tidak digunakan lagi.
2. Menegaskan asesmen PKL berbasis TP, dengan bukti asesmen awal, proses, dan akhir.
3. Menyelaraskan input dengan alur e-Rapor SMK 2025.1: skor 0–100 dan deskripsi per TP, catatan pembimbing/instruktur, serta kehadiran.
4. Menambahkan acuan bahwa siswa dapat melaksanakan PKL di lebih dari satu tempat bila diperlukan untuk pemenuhan kompetensi; detail pencatatannya masih terbuka.
5. Mempertahankan kebutuhan Rapor PKL per siswa. Pemetaan satu nilai numerik ringkas PKL ke rapor semester utama dicatat sebagai pertanyaan terbuka OQ-027.
6. Menutup keputusan kokurikuler tentang koordinator/fasilitator.
7. Memperbarui status wizard konfigurasi awal menjadi disetujui sebagai kebutuhan MVP dan dapat dijeda/dilanjutkan.
8. Menambahkan pertanyaan OQ-028 tentang kewenangan administrator input nilai PKL; panduan e-Rapor SMK 2025.1 memperbolehkan administrator dan guru pembimbing yang ditugaskan menginput nilai.

## File overlay

- `README.md`
- `PACKAGE-MANIFEST.json`
- `docs/pkl.md`
- `docs/product-scope.md`
- `docs/report-card.md`
- `docs/cocurricular.md`
- `docs/deployment-and-installation.md`
- `docs/regulatory-references.md`
- `docs/decision-log.md`
- `docs/OPEN-QUESTIONS.md`
- `backlog/BACKLOG.md`
- `backlog/items/DISC-005-pkl-design.md`
- `backlog/items/DISC-006-cocurricular-roles.md`
- `backlog/items/OPS-005-initial-setup-wizard.md`

Paket memuat 14 file proyek yang diperbarui serta `UPDATE-NOTES.md`; `PACKAGE-MANIFEST.json` mempertahankan daftar 42 file repository.

## Cara menerapkan

1. Unduh dan ekstrak ZIP.
2. Salin file/folder di dalam hasil ekstrak ke root repository lokal, dengan mempertahankan struktur folder dan mengizinkan file yang sama ditimpa.
3. Salin `UPDATE-NOTES.md` sebagai catatan terpisah, jangan menimpakannya ke `README.md` proyek.
4. Periksa `git status` dan `git diff` untuk memastikan hanya file pada daftar overlay yang berubah.
5. Periksa sisa penyebutan formula lama dengan pencarian teks `DUDI +` atau `rata-rata tiga komponen`.
6. Jalankan `git diff --check`.
7. Commit dari repository lokal setelah hasil tinjauan disetujui.

Paket tidak mengubah GitHub secara langsung, tidak mengandung LICENSE baru, dan tidak berisi kode implementasi.

## Commit yang disarankan

`docs: align PKL assessment with official guidance`

## Pembaruan keputusan PKL v0.2.2

**Tanggal:** 14 Desember 2026

Pembaruan ini menyelesaikan dua keputusan produk PKL yang sebelumnya masih terbuka:

1. **OQ-027 ditutup.** Rapor semester utama menampilkan satu nilai ringkasan PKL (skala 0 sampai 100) dan deskripsi singkat. Guru pembimbing menetapkannya secara holistik berdasarkan capaian TP serta keseluruhan bukti asesmen awal, proses, dan akhir. Sistem tidak menghitung rata-rata TP atau rata-rata instrumen secara otomatis. Ini merupakan kebijakan rancangan produk/sekolah, bukan formula nasional.
2. **OQ-028 ditutup.** Administrator boleh membantu input skor/deskripsi PKL. Guru pembimbing tetap bertanggung jawab memeriksa bukti, melakukan pertimbangan pedagogis, memvalidasi, dan memfinalisasi penilaian. Perubahan oleh administrator wajib dicatat dalam audit log; koreksi setelah final dilakukan melalui prosedur revisi yang tercatat.

Keputusan didokumentasikan pada `docs/pkl.md`, `docs/report-card.md`, `docs/decision-log.md`, `docs/OPEN-QUESTIONS.md`, dan `docs/product-scope.md`. Backlog `DISC-005` tetap In Progress karena alur beberapa tempat PKL untuk satu siswa (OQ-012) masih perlu diselesaikan.

## Pembaruan keputusan PKL v0.2.3

**Tanggal:** 14 Desember 2026

OQ-012 ditutup berdasarkan persetujuan pemilik produk. Satu siswa memiliki satu rangkaian/periode PKL yang dapat memuat satu atau beberapa penempatan. Pola satu tempat sampai PKL selesai tetap menjadi pola sederhana/umum; sekolah yang membutuhkan dapat mencatat perpindahan siswa ke tempat lain dalam periode PKL yang sama.

Ketentuan yang disepakati:

1. Satu tempat dapat menampung beberapa siswa. Pola kelompok sekitar 1–3 siswa merupakan praktik umum, bukan batas maksimum yang dikunci aplikasi.
2. Setiap penempatan memuat tempat/alamat, tanggal mulai dan selesai, pekerjaan/proyek, instruktur DUDI, guru pembimbing, dan siswa peserta.
3. Beberapa penempatan untuk siswa yang sama berjalan berurutan; rentang tanggal tidak boleh tumpang tindih pada MVP. Penempatan siswa yang berbeda boleh berlangsung bersamaan.
4. Bukti asesmen dicatat dengan konteks penempatan dan TP yang relevan. Guru pembimbing menetapkan satu skor akhir dan deskripsi untuk setiap TP dari keseluruhan bukti, tanpa rata-rata otomatis antar-tempat.
5. Kehadiran dicatat per penempatan dan direkap untuk keseluruhan periode PKL. Rapor PKL menampilkan seluruh riwayat penempatan serta satu hasil akhir per TP.

Dokumen yang diselaraskan: `README.md`, `PACKAGE-MANIFEST.json`, `docs/pkl.md`, `docs/product-scope.md`, `docs/decision-log.md`, `docs/OPEN-QUESTIONS.md`, `backlog/BACKLOG.md`, dan `backlog/items/DISC-005-pkl-design.md`.

`DISC-005` ditandai **Done (kebutuhan produk)** karena seluruh pertanyaan PKL pada discovery telah diputuskan. Status ini tidak menyatakan bahwa desain teknis, implementasi, atau pengujian telah selesai.

## Petunjuk penerapan v0.2.3

1. Ekstrak ZIP ke folder sementara.
2. Buka PowerShell pada root repository lokal `e-rapor-smk`.
3. Jalankan `apply-update.ps1` dari folder hasil ekstraksi.
4. Tinjau `git diff --check`, `git diff --stat`, dan seluruh `git diff` sebelum commit.
5. Commit secara lokal setelah hasil pemeriksaan disetujui. Paket ini tidak mengubah GitHub secara langsung.

## Commit yang disarankan

`docs: finalize PKL multi-placement requirements v0.2.3`

## Pembaruan keputusan PKL v0.2.4

**Tanggal:** 15 Desember 2026

Setiap siswa hanya memiliki satu guru pembimbing internal untuk seluruh periode PKL. Guru yang sama tetap bertanggung jawab ketika siswa menjalani beberapa penempatan secara berurutan. Instruktur DUDI dapat berbeda pada setiap tempat. Guru pembimbing internal memeriksa bukti dari seluruh penempatan, menetapkan satu skor dan deskripsi akhir per TP, serta memvalidasi dan memfinalisasi penilaian.

Keputusan dicatat sebagai PKL-020 dan diselaraskan pada `README.md`, `PACKAGE-MANIFEST.json`, `backlog/BACKLOG.md`, `docs/pkl.md`, `docs/product-scope.md`, `docs/decision-log.md`, `docs/OPEN-QUESTIONS.md`, dan `backlog/items/DISC-005-pkl-design.md`.

## Pembaruan dokumentasi dan backlog v0.2.5

**Tanggal:** 15 Desember 2026

Paket ini menindaklanjuti audit DISC-009 atas baseline remote v0.2.4 (commit `3131b78233744e1e978f19cc14a399f32ef8e258`).

Perubahan:

1. Mengganti deskripsi dashboard PKL tiga komponen dengan progres penempatan, bukti asesmen per TP, status hasil final TP, dan kehadiran.
2. Menyelaraskan batas akses koordinator/fasilitator kokurikuler dengan keputusan CO-005 dan OQ-010.
3. Menyelaraskan isi Rapor PKL dengan seluruh penempatan dan satu guru pembimbing internal yang sama untuk setiap siswa.
4. Menjaga cakupan titimangsa tetap terbuka sesuai OQ-014, tanpa mengunci per sekolah atau per rombel.
5. Menambahkan OQ-029 (nilai saat komponen aktif belum lengkap) dan OQ-030 (pemilihan TP untuk deskripsi otomatis), lalu menghubungkannya ke DISC-002.
6. Memetakan ketentuan transkrip dan SKL berdasarkan Kepmendikdasmen 177/2026; formula agregasi nilai lintas semester tetap terbuka (OQ-006).
7. Menyelaraskan status DISC-007, DATA-001, dan OPS-001 serta menambahkan detail backlog agar dependensi dapat ditelusuri.
8. Menambahkan DOC-001 untuk remediation dokumentasi dan GOV-001 untuk tindakan manual visibilitas repository/lisensi.

Repository remote masih Public pada saat paket dibuat. GOV-001 tetap Blocked sampai pemilik mengubah visibilitas bila kebijakan proprietary dipertahankan dan mengisi nama pemegang hak cipta yang benar.

Paket memuat overlay untuk file yang tercantum dalam `PATCH-NOTES.md`. Tidak ada source code, pengaturan GitHub, commit, atau push yang dilakukan.

**Commit lokal yang disarankan setelah pemeriksaan:**
`docs: align product requirements and backlog after DISC-009 audit v0.2.5`

## Pembaruan dokumentasi dan backlog v0.2.6

**Tanggal:** 15 Desember 2026

Paket ini menindaklanjuti pemeriksaan sumber asli overlay v0.2.5, hasil `git grep` pada repository lengkap, dan verifikasi ulang ketentuan transkrip/SKL.

Perubahan:

1. Menempatkan OQ-029 dan OQ-030 di bagian prioritas tinggi karena keduanya merupakan dependensi P0 DISC-002.
2. Memperjelas OQ-006: pertanyaan mencakup nilai transkrip per mata pelajaran ketika tersedia nilai beberapa semester serta perhitungan rata-rata peserta didik yang harus sama pada transkrip dan SKL.
3. Menambahkan Permendikbudristek Nomor 21 Tahun 2022 sebagai acuan penulisan nilai pada transkrip, sesuai rujukan eksplisit Kepmendikdasmen 177/2026 Lampiran II huruf B angka 5. Status peraturan tercatat Berlaku pada JDIH BPK saat diperiksa 15 Desember 2026.
4. Melengkapi ketentuan transkrip: foto bersifat opsional; transkrip diserahkan sesuai jadwal satuan pendidikan; salinan digital/soft copy juga diserahkan ketika menggunakan tanda tangan elektronik tersertifikasi; dan pelaksana tugas dapat menandatangani ketika jabatan kepala sekolah definitif kosong sesuai ketentuan.
5. Melengkapi ketentuan SKL bahwa untuk satuan pendidikan berstatus Tidak Terakreditasi, SKL ditandatangani kepala satuan pendidikan asal peserta didik.
6. Menegaskan bahwa penyerahan dokumen merupakan prosedur satuan pendidikan; kebutuhan produk tidak mengasumsikan portal siswa atau distribusi otomatis aplikasi.
7. Mengubah DOC-001 menjadi In Progress karena remediasi dokumentasi masih menunggu verifikasi akhir lintas repository.
8. Memperjelas bahwa dependensi DISC-009 merupakan prasyarat penutupan/finalisasi audit, bukan larangan untuk memulai dan melakukan audit secara bertahap.

Tidak ada formula nilai lintas semester atau formula rata-rata transkrip/SKL yang ditetapkan dalam paket ini. Tidak ada perubahan implementasi, arsitektur, database, framework, API, pengaturan GitHub, commit, atau push.

**Commit lokal yang disarankan setelah seluruh pemeriksaan dan persetujuan:**
`docs: complete transcript requirements and audit remediation v0.2.6`


## Penutupan DOC-001 dan verifikasi dokumentasi v0.2.7

**Tanggal:** 15 Desember 2026

DOC-001 ditutup sebagai `Done (remediasi dokumentasi)` setelah overlay v0.2.6 dan hotfix struktur tabel backlog diterapkan serta diverifikasi pada repository lokal.

Hasil verifikasi yang dicatat:

1. `git diff --check` tidak menemukan trailing whitespace; peringatan LF/CRLF Windows tidak dianggap sebagai kegagalan.
2. Pencarian istilah model PKL lama hanya menemukan catatan historis OQ-008 dan kalimat yang secara eksplisit menolak model tiga nilai akhir pada dashboard.
3. Pemindaian seluruh file Markdown menghasilkan 30 OQ terdaftar dan tidak menemukan referensi OQ yang tidak dikenal.
4. Manifest memuat 46 entri unik; seluruh file ditemukan dan tidak ada entri duplikat.
5. Struktur tabel backlog, status DOC-001, dan status/dependensi item terkait telah diperiksa.
6. README dan manifest diselaraskan pada versi dokumen 0.2.7. File review sementara dipindahkan keluar dari repository.

DISC-009 tetap `In Progress`. Dependensi penyelesaian DISC-009 masih harus dipenuhi sebelum audit kebutuhan dapat ditutup dan baseline kebutuhan disetujui. OQ yang tercatat terbuka tetap terbuka. Tidak ada perubahan source code, arsitektur, database, framework, API, commit, atau push yang dilakukan.

**Commit lokal yang disarankan setelah peninjauan:**
`docs: close documentation remediation DOC-001 v0.2.7`
