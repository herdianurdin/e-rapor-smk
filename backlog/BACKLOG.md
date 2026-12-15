# Backlog Utama

**Baseline kebutuhan:** 15 Desember 2026
**Fase saat ini:** Product Discovery & Requirements
**Coding:** belum dimulai

Status `Done` pada item discovery berarti kebutuhan produk telah dibahas, didokumentasikan, dan disetujui. Status tersebut tidak berarti implementasi atau pengujian teknis telah dilakukan.

Catatan DISC-009: dependensi pada item audit merupakan prasyarat untuk penutupan/finalisasi audit, bukan larangan memulai pemeriksaan secara bertahap.

## P0 — Menuntaskan kebutuhan inti

| ID | Item | Prioritas | Status | Dependensi |
|---|---|---:|---|---|
| DISC-001 | Audit dan verifikasi regulasi pendidikan yang menjadi acuan | P0 | Ready | — |
| DISC-002 | Finalisasi penilaian mapel, STS, SAS, formula, deskripsi, dan pembulatan | P0 | Blocked | OQ-002, OQ-029, OQ-030 |
| DISC-003 | Finalisasi ambang internal dan indikator kenaikan kelas | P0 | Blocked | OQ-003, OQ-004, OQ-005 |
| DISC-004 | Finalisasi kelulusan, SKL, dan transkrip | P0 | Blocked | OQ-006, OQ-007 |
| DISC-005 | Finalisasi kebutuhan PKL: periode, penempatan, asesmen, dan keluaran rapor | P0 | Done (kebutuhan produk) | — |
| DISC-006 | Finalisasi kokurikuler dan hak koordinator/fasilitator | P0 | Done (kebutuhan produk) | — |
| DISC-007 | Finalisasi siklus operasional sekolah dari awal tahun sampai arsip | P0 | Blocked | DISC-002 sampai DISC-005; OQ-015, OQ-016 |
| DISC-008 | Finalisasi matriks hak akses dua jenis akun dan penugasan guru | P0 | Done (kebutuhan produk) | — |
| UX-001 | Finalisasi arah UI/UX, dashboard, visualisasi, dan aksesibilitas | P0 | Done (kebutuhan produk) | — |
| AUTH-001 | Finalisasi model akun, login, dan hak akses pada tingkat produk | P0 | Done (kebutuhan produk) | DISC-008 |
| DEP-001 | Finalisasi kebutuhan mode akses LAN, hosting/VPS, dan tunnel | P0 | Done (kebutuhan produk) | — |
| DISC-009 | Audit kelengkapan dan konsistensi seluruh dokumen kebutuhan | P0 | In Progress | DISC-001 sampai DISC-008, UX-001, AUTH-001, DEP-001, DOC-001 |

## P1 — Detail operasional, tata kelola, dan perlindungan data

| ID | Item | Prioritas | Status | Dependensi |
|---|---|---:|---|---|
| GOV-001 | Menyelaraskan visibilitas repository dan identitas pemegang hak cipta dengan kebijakan lisensi | P1 | Blocked | Tindakan manual pemilik repository |
| DOC-001 | Menyelaraskan dokumen yang belum mengikuti keputusan terbaru dan hasil audit | P1 | Done (remediasi dokumentasi) | — |
| DATA-001 | Menetapkan aturan identitas unik dan pencocokan impor | P1 | Ready | — |
| OPS-001 | Menetapkan format template Excel, kolom wajib, dan aturan validasi impor | P1 | Blocked | DATA-001 |
| OPS-002 | Mendokumentasikan status periode, penguncian, pembukaan kembali, dan arsip | P1 | Done (kebutuhan produk) | DISC-007 |
| OPS-003 | Finalisasi template rapor, halaman pelengkap, dan PDF gabungan kelas | P1 | Proposed | OQ-013, OQ-014, OQ-015 |
| OPS-004 | Finalisasi rekomendasi backup/restore dan kebutuhan pemulihan | P1 | In Progress | SEC-001, OQ-021, OQ-023 |
| OPS-005 | Wizard konfigurasi awal saat instalasi, dapat dijeda dan dilanjutkan | P1 | Done (kebutuhan produk) | — |
| SEC-001 | Analisis hak akses, pelindungan data siswa, keamanan akses publik, dan backup | P1 | In Progress | OQ-021 sampai OQ-025 |
| REG-002 | Memeriksa ulang referensi CP, KSP, kokurikuler, PKL, dan transkrip sebelum spesifikasi dibekukan | P1 | Proposed | DISC-001 |

## P2 — Cakupan lanjutan

| ID | Item | Prioritas | Status | Catatan |
|---|---|---:|---|---|
| FUT-001 | Menilai kebutuhan UKK terintegrasi | P2 | Deferred | Di luar MVP saat ini |
| FUT-002 | Menilai kebutuhan portofolio kompetensi SMK | P2 | Deferred | Perlu verifikasi kebijakan |
| FUT-003 | Menilai portal siswa/orang tua | P2 | Deferred | Tidak masuk MVP |
| FUT-004 | Menilai portal instruktur DUDI | P2 | Deferred | Tidak masuk MVP |
| FUT-005 | Menilai alumni/tracer study | P2 | Deferred | Tidak masuk MVP |

## Fase setelah discovery

Item berikut belum dibuat karena kebutuhan produk belum dibekukan dan arsitektur belum dibahas:
- perancangan sistem dan arsitektur;
- perancangan database;
- pemilihan stack/framework;
- spesifikasi API;
- desain komponen UI terperinci/design system;
- strategi deployment teknis;
- strategi testing teknis dan acceptance test;
- skills serta instruksi AI agent/Codex;
- backlog implementasi per fitur.

Item teknis baru disusun setelah `DISC-009` selesai dan pemilik produk menyetujui baseline kebutuhan.
