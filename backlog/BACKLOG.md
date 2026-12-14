# Backlog Utama

**Baseline:** kebutuhan produk per 14 Desember 2026  
**Fase saat ini:** Product Discovery & Requirements  
**Coding:** belum dimulai

## P0 — Menuntaskan kebutuhan inti

| ID | Item | Prioritas | Status | Dependensi |
|---|---|---:|---|---|
| DISC-001 | Audit dan verifikasi regulasi pendidikan yang menjadi acuan | P0 | Ready | — |
| DISC-002 | Finalisasi penilaian mapel, STS, SAS, formula, deskripsi | P0 | Blocked | OQ-001, OQ-002 |
| DISC-003 | Finalisasi ambang internal dan indikator kenaikan kelas | P0 | Blocked | OQ-003, OQ-004, OQ-005 |
| DISC-004 | Finalisasi kelulusan, SKL, dan transkrip | P0 | Blocked | OQ-006, OQ-007 |
| DISC-005 | Finalisasi PKL termasuk rubrik dan hubungan nilai TP | P0 | Blocked | OQ-008, OQ-009 |
| DISC-006 | Finalisasi kokurikuler dan hak koordinator/fasilitator | P0 | Blocked | OQ-010 |
| DISC-007 | Finalisasi siklus operasional sekolah dari awal tahun sampai arsip | P0 | Proposed | DISC-002 sampai DISC-006 |
| DISC-008 | Finalisasi hak akses dan batas kewenangan dua jenis akun | P0 | Proposed | DISC-007 |
| DISC-009 | Audit kelengkapan dan konsistensi seluruh dokumen kebutuhan | P0 | Proposed | DISC-001 sampai DISC-008 |

## P1 — Detail operasional dan perlindungan data

| ID | Item | Prioritas | Status | Dependensi |
|---|---|---:|---|
| OPS-001 | Menetapkan alur input manual dan template Excel tiap data | P1 | Proposed | DISC-007 |
| OPS-002 | Menetapkan status periode, penutupan, koreksi, dan arsip | P1 | Proposed | DISC-007 |
| OPS-003 | Finalisasi template rapor dan halaman pelengkap | P1 | Proposed | OQ-013, OQ-014 |
| OPS-004 | Finalisasi backup, restore, retensi, dan pemulihan | P1 | Proposed | OQ-019 sampai OQ-023 |
| SEC-001 | Analisis hak akses, perlindungan data siswa, dan keamanan akses publik | P1 | Proposed | OQ-022, OQ-024 |
| DATA-001 | Menetapkan aturan identitas unik dan pencocokan impor | P1 | Proposed | OPS-001 |
| REG-002 | Memeriksa ulang referensi CP, KSP, kokurikuler, PKL, dan transkrip sebelum spesifikasi dibekukan | P1 | Proposed | DISC-001 |

## P2 — Cakupan lanjutan

| ID | Item | Prioritas | Status | Catatan |
|---|---|---:|---|
| FUT-001 | Menilai kebutuhan UKK terintegrasi | P2 | Deferred | Di luar MVP saat ini |
| FUT-002 | Menilai kebutuhan portofolio kompetensi SMK | P2 | Deferred | Perlu verifikasi kebijakan |
| FUT-003 | Menilai portal siswa/orang tua | P2 | Deferred | Tidak masuk MVP |
| FUT-004 | Menilai portal instruktur DUDI | P2 | Deferred | Tidak masuk MVP |
| FUT-005 | Menilai alumni/tracer study | P2 | Deferred | Tidak masuk MVP |

## Fase setelah discovery

Item berikut belum dibuat karena arsitektur dan teknologi belum dibahas:
- perancangan sistem;
- perancangan database;
- pemilihan stack/framework;
- spesifikasi API;
- rancangan UI/UX;
- strategi deployment;
- strategi testing teknis;
- skills dan instruksi AI agent;
- backlog implementasi per fitur.

Item-item tersebut baru boleh disusun setelah `DISC-009` selesai dan kebutuhan produk disetujui.
