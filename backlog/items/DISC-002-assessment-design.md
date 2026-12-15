# DISC-002 — Finalisasi Penilaian Mata Pelajaran

- **Prioritas:** P0
- **Status:** Blocked
- **Dependensi:** OQ-002, OQ-029, OQ-030

## Tujuan

Menyelesaikan aturan final TP, nilai per TP, STS, SAS, formula nilai rapor, pembulatan, status kelengkapan, dan deskripsi.

## Keputusan yang sudah ada

- TP mata pelajaran dikelola masing-masing guru per penugasan.
- STS opsional; sumbernya dapat berupa rata-rata TP atau input manual.
- SAS diinput guru.
- Formula rata-rata atau persentase ditetapkan administrator dan berlaku sama untuk semua mapel pada semester yang sama.
- Dengan STS: RTP + STS + SAS; tanpa STS: RTP + SAS.
- Jika STS digunakan, STS tetap dihitung sebagai komponen aktif terpisah meskipun sumbernya rata-rata TP; perilaku ini merupakan kebijakan rancangan yang sudah diterima.
- Deskripsi dibuat otomatis dan dapat diedit.

## Kriteria selesai

- Aturan pembulatan dan presisi nilai rapor diputuskan (OQ-002).
- Perilaku nilai ketika komponen aktif belum terisi, termasuk status sementara/lengkap dan syarat finalisasi, diputuskan (OQ-029).
- Kriteria pemilihan TP/capaian untuk deskripsi otomatis diputuskan (OQ-030).
- Contoh perhitungan untuk formula rata-rata dan bobot tervalidasi, termasuk STS manual dan STS yang bersumber dari rata-rata TP.
- Tidak ada nilai kosong yang diam-diam diperlakukan sebagai nol.
- `docs/assessment-and-grading.md`, `docs/teacher-workflow.md`, `docs/OPEN-QUESTIONS.md`, dan decision log diperbarui.

## Verifikasi yang direncanakan

- Contoh hitung dengan STS aktif dan tidak aktif.
- Contoh nilai kosong pada setiap komponen aktif.
- Contoh deskripsi untuk TP dengan capaian berbeda.
- Pemeriksaan bahwa perubahan formula tidak mengubah arsip rapor yang sudah diterbitkan.
