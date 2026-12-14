# Pertanyaan Terbuka dan Hal yang Perlu Divalidasi

Dokumen ini mencegah asumsi yang belum disepakati masuk ke spesifikasi final.

## Prioritas tinggi — sebelum spesifikasi fungsional dibekukan

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-001 | Jika STS diambil dari rata-rata TP, apakah RTP tetap dihitung terpisah dalam formula nilai rapor? | Mencegah bobot ganda yang tidak disengaja |
| OQ-002 | Bagaimana pembulatan nilai akhir dan presisi penyimpanan? | Konsistensi nilai rapor dan transkrip |
| OQ-003 | Apakah ambang internal semester 1–6 berlaku pada semua mapel, termasuk mapel pilihan/lokal/PKL? | Analisis kenaikan/kelulusan |
| OQ-004 | Apakah jumlah mapel di bawah ambang menghitung mata pelajaran unik sepanjang tahun atau indikator per semester? | Akurasi peringatan kenaikan kelas |
| OQ-005 | Apa syarat dan konsekuensi status "naik bersyarat" menurut kebijakan sekolah? | Keputusan kenaikan kelas |
| OQ-006 | Bagaimana rumus nilai transkrip untuk setiap mapel jika terdapat beberapa nilai semester? | Validitas transkrip |
| OQ-007 | Bagaimana format transkrip resmi Kepmen 177/2026 diterapkan untuk SMK dan kurikulum yang digunakan? | Dokumen kelulusan |
| OQ-008 | Apakah nilai DUDI, laporan, dan sidang menjadi tiga nilai komponen tunggal atau diturunkan dari beberapa indikator/rubrik? | Nilai akhir PKL |
| OQ-009 | Bagaimana TP/nilai per TP PKL dihubungkan dengan tiga komponen nilai akhir PKL? | Konsistensi Rapor PKL |
| OQ-010 | Apakah guru koordinator kokurikuler menjadi satu-satunya pengisi hasil akhir, atau fasilitator juga dapat mengisi bagian asesmen? | Hak akses kokurikuler |

## Prioritas menengah

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-011 | Daftar predikat ekstrakurikuler final apa yang digunakan sekolah? | Konsistensi rapor |
| OQ-012 | Apakah penempatan siswa PKL dapat terdiri dari beberapa mitra dalam satu periode? | Struktur kelompok dan nilai PKL |
| OQ-013 | Apakah PDF gabungan per kelas wajib pada MVP atau PDF per siswa cukup? | Kebutuhan cetak |
| OQ-014 | Apakah tanggal rapor sama untuk seluruh sekolah atau dapat berbeda per rombel? | Titimangsa |
| OQ-015 | Bagaimana ketentuan koreksi setelah rapor diterbitkan dan siapa yang menyetujui? | Audit dan integritas arsip |
| OQ-016 | Data biodata mana yang boleh diubah wali kelas dan mana yang hanya boleh diubah administrator? | Hak akses dan akurasi identitas |
| OQ-017 | Apakah satu semester aktif saja atau semester berikutnya boleh disiapkan sebelum diaktifkan? | Siklus akademik |
| OQ-018 | Apakah daftar sekolah memerlukan data program 4 tahun di masa depan? | Perluasan cakupan produk |

## Prioritas keamanan/operasional

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-019 | Frekuensi dan retensi backup? | Perlindungan data |
| OQ-020 | Lokasi backup, enkripsi, dan pemulihan? | Kontinuitas operasi |
| OQ-021 | Berapa lama log aktivitas disimpan? | Audit |
| OQ-022 | Bagaimana persetujuan dan informasi pemrosesan data siswa/orang tua dikelola sekolah? | UU PDP |
| OQ-023 | Bagaimana update aplikasi dilakukan tanpa merusak data sekolah? | Pemeliharaan |
| OQ-024 | Bagaimana keamanan akses publik/tunnel dan sertifikat HTTPS dikelola? | Paparan internet |

## Bukan pertanyaan yang perlu dibuka ulang kecuali ada alasan baru

- Satu instalasi untuk satu sekolah.
- Dua tipe akun utama: administrator dan guru.
- Input manual dan Excel sama-sama tersedia.
- Kurikulum produk hanya Kurikulum Merdeka.
- TP mapel dikelola masing-masing guru.
- Penerbitan rapor dapat dilakukan administrator dan wali kelas sesuai cakupan.
- PKL standar kelas XII untuk SMK tiga tahun.
- Tahun ajaran baru tidak menarik seluruh data tahun sebelumnya secara otomatis.
- KHS sementara dikeluarkan dari MVP.
