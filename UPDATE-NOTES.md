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
