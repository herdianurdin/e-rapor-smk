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
