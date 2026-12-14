# Pertanyaan Terbuka dan Hal yang Perlu Divalidasi

Dokumen ini hanya memuat hal yang benar-benar belum diputuskan atau memerlukan validasi tambahan. Keputusan yang sudah ditutup tetap dicatat pada bagian akhir agar tidak dibuka ulang tanpa alasan.

## Prioritas tinggi — sebelum spesifikasi fungsional dibekukan

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-002 | Bagaimana pembulatan nilai akhir dan presisi penyimpanan? | Konsistensi nilai rapor dan transkrip |
| OQ-003 | Apakah ambang internal semester 1–6 berlaku untuk seluruh mapel, termasuk mapel pilihan/lokal/PKL, atau boleh ada pengecualian? | Analisis kenaikan/kelulusan |
| OQ-004 | Apakah indikator jumlah mapel di bawah ambang dihitung per semester atau dengan agregasi tertentu sepanjang tahun? | Akurasi peringatan kenaikan kelas |
| OQ-005 | Apa syarat, proses tindak lanjut, dan konsekuensi status “naik bersyarat” menurut kebijakan sekolah? | Keputusan kenaikan kelas |
| OQ-006 | Bagaimana rumus nilai transkrip untuk setiap mapel jika terdapat beberapa nilai semester? | Validitas transkrip |
| OQ-007 | Bagaimana format transkrip resmi yang berlaku diterapkan untuk SMK dan kurikulum sasaran? | Dokumen kelulusan |
| OQ-008 | Apakah nilai DUDI, laporan PKL, dan presentasi/sidang berupa tiga nilai komponen tunggal atau diturunkan dari beberapa indikator/rubrik? | Nilai akhir PKL |
| OQ-009 | Bagaimana TP/nilai per TP PKL dihubungkan dengan tiga komponen nilai akhir PKL? | Konsistensi Rapor PKL |
| OQ-010 | Apakah guru koordinator kokurikuler menjadi satu-satunya pengisi hasil akhir, atau fasilitator juga dapat mengisi bagian asesmen? | Hak akses kokurikuler |

## Prioritas menengah

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-011 | Daftar predikat ekstrakurikuler final apa yang digunakan sekolah? | Konsistensi rapor |
| OQ-012 | Apakah penempatan siswa PKL dapat terdiri dari beberapa mitra dalam satu periode? | Struktur kelompok dan nilai PKL |
| OQ-013 | Apakah PDF gabungan per kelas wajib pada MVP atau PDF per siswa cukup untuk tahap awal? | Kebutuhan cetak |
| OQ-014 | Apakah titimangsa rapor berlaku sama untuk seluruh sekolah atau dapat berbeda per rombel? | Pengaturan tanggal rapor |
| OQ-015 | Siapa yang menyetujui koreksi setelah rapor terbit dan kapan versi baru boleh diterbitkan? | Audit dan integritas arsip |
| OQ-016 | Field biodata mana yang boleh diperbarui wali kelas dan mana yang hanya boleh diubah administrator? | Hak akses dan akurasi identitas |
| OQ-018 | Apakah struktur/program empat tahun perlu dipertimbangkan dalam perluasan produk mendatang? | Perluasan cakupan produk |

## Prioritas keamanan dan operasional

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-021 | Berapa lama audit log disimpan dan bagaimana aturan penghapusan/retensi sesuai kewajiban hukum? | Audit dan pelindungan data |
| OQ-022 | Bagaimana sekolah menetapkan dasar pemrosesan, pemberitahuan privasi, dan persetujuan yang relevan untuk data siswa/anak? | Kepatuhan UU PDP |
| OQ-023 | Bagaimana pembaruan aplikasi dan migrasi data dilakukan tanpa merusak arsip sekolah? | Pemeliharaan |
| OQ-024 | Bagaimana akses publik, domain, HTTPS, dan Cloudflare Tunnel dikelola dengan aman? | Paparan internet |
| OQ-025 | Apa aturan rinci kata sandi, pembatasan login gagal, dan timeout sesi? | Keamanan akun |
| OQ-026 | Apakah wizard konfigurasi awal perlu menjadi bagian MVP atau cukup menggunakan panduan konfigurasi manual? | Pengalaman instalasi |

## Bukan pertanyaan yang perlu dibuka ulang kecuali ada alasan baru

- Satu instalasi untuk satu sekolah.
- Dua jenis akun pada MVP: Administrator dan Guru.
- Username sebagai identitas login utama; email opsional; MFA di luar MVP.
- Guru dapat memiliki beberapa penugasan dalam satu akun.
- Hak akses guru mengikuti penugasan aktif.
- Input data master manual dan impor Excel sama-sama tersedia; impor awal tidak mencakup nilai historis.
- Kurikulum produk hanya Kurikulum Merdeka.
- TP mapel dikelola masing-masing guru.
- Formula mapel: jika STS aktif, RTP + STS + SAS; tanpa STS, RTP + SAS. Bobot aktif harus berjumlah 100% pada formula persentase.
- Ambang nilai internal diatur per semester 1–6 dan hanya menjadi indikator, bukan keputusan otomatis.
- Satu semester aktif dalam satu waktu; status Persiapan, Aktif, dan Ditutup.
- Semester berikutnya dapat disiapkan; semester Ditutup hanya dapat dibuka kembali oleh administrator dengan alasan dan audit.
- Audit aktivitas penting tidak dapat diubah/dihapus oleh pengguna biasa; koreksi dicatat sebagai aktivitas baru.
- Notifikasi MVP berada di dalam aplikasi; tidak ada integrasi WhatsApp, email, atau SMS.
- Dashboard dibedakan sesuai peran dan berorientasi pada tugas.
- Arah UI Clean Minimal dengan sentuhan Soft & Friendly; WCAG 2.2 AA menjadi sasaran.
- Penilaian menggunakan tabel seperti spreadsheet, mendukung keyboard dan salin-tempel Excel dengan validasi.
- Akses LAN dan online (hosting/VPS) menjadi sasaran; Cloudflare Tunnel opsi tambahan, bukan dependensi.
- PKL standar kelas XII untuk SMK tiga tahun.
- Penerbitan rapor dapat dilakukan administrator dan wali kelas sesuai cakupan.
- KHS sementara dikeluarkan dari MVP.

## Keputusan/rekomendasi yang ditutup dengan catatan

| ID | Hasil | Catatan |
|---|---|---|
| OQ-001 | Ditutup | Jika STS aktif, formula memakai RTP, STS, dan SAS. Jika STS tidak aktif, formula hanya RTP dan SAS. Sumber STS dapat berupa rata-rata TP atau input manual; penggunaan bersama RTP merupakan kebijakan yang diterima dalam rancangan. |
| OQ-017 | Ditutup | Hanya satu semester berstatus Aktif pada satu waktu; semester berikutnya dapat disiapkan sebelum diaktifkan. |
| OQ-019 | Ditutup sebagai rekomendasi | Disarankan backup harian otomatis bila server mendukung, serta backup manual kapan saja dan sebelum pembaruan/perubahan besar. Bukan jadwal wajib untuk setiap sekolah. |
| OQ-020 | Ditutup sebagai rekomendasi | Disarankan satu salinan di luar server, enkripsi, pemeriksaan integritas, dan uji restore berkala. Retensi awal 7 harian, 4 mingguan, 3 bulanan hanya titik awal yang dapat disesuaikan. |
