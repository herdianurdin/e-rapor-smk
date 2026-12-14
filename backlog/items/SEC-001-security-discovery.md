# SEC-001 — Discovery Keamanan dan Pelindungan Data

- **Prioritas:** P1
- **Status:** In Progress

## Tujuan

Menetapkan persyaratan keamanan dan pelindungan data sebelum arsitektur teknis dipilih.

## Progres keputusan kebutuhan

- Dua jenis akun dan pembatasan akses berdasarkan penugasan telah disepakati.
- Username sebagai login utama, email opsional, dan tanpa MFA pada MVP telah disepakati.
- Reset kata sandi dilakukan melalui administrator.
- Audit log perubahan/tindakan penting telah disepakati.
- Akses LAN, hosting/VPS, dan Cloudflare Tunnel sebagai opsi telah dibahas.
- Rekomendasi dasar backup/restore telah dicatat.

## Pekerjaan tersisa

- Inventaris dan klasifikasi data pribadi.
- Validasi dasar pemrosesan, pemberitahuan privasi, dan persetujuan yang relevan berdasarkan UU PDP.
- Menetapkan retensi audit log dan data akademik.
- Menetapkan prosedur insiden dan pemulihan.
- Menetapkan kebijakan update/migrasi aplikasi yang aman.
- Meninjau risiko akses publik, HTTPS, domain, dan tunnel.
- Menetapkan detail aturan kata sandi, batas percobaan login, dan timeout sesi.

## Kriteria selesai

- Persyaratan perlindungan data terdokumentasi dan ditinjau.
- Risiko serta mitigasi pada tingkat kebutuhan diidentifikasi.
- Backup/restore dan retensi memiliki rekomendasi/keputusan yang jelas.
- Tidak ada framework atau implementasi teknis yang diputuskan sebelum tahap desain.
