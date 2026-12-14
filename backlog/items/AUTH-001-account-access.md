# AUTH-001 — Baseline Akun dan Akses

- **Prioritas:** P0
- **Status:** Done — kebutuhan produk

## Tujuan

Menetapkan model akun dan perilaku login tingkat produk sebelum autentikasi dirancang secara teknis.

## Keputusan

- Hanya Administrator dan Guru pada MVP.
- Administrator membuat akun Guru; tidak ada pendaftaran mandiri.
- Guru dapat memiliki beberapa penugasan dalam satu akun.
- Username adalah identitas login; email opsional.
- Kata sandi biasa; MFA tidak termasuk MVP.
- Reset kata sandi melalui administrator; administrator tidak dapat melihat kata sandi lama.
- Akses menu/data guru mengikuti penugasan aktif.
- Perlu pembatasan percobaan login dan sesi yang berakhir setelah tidak aktif.

## Kriteria selesai

- Kebutuhan akun dan akses terdokumentasi di `docs/accounts-and-access.md`.
- Batas peran dan pengguna eksternal tercermin di `docs/product-scope.md`.
- Keputusan dicatat pada `docs/decision-log.md`.

## Batas status

Status Done hanya untuk kebutuhan produk. Algoritme hashing, kebijakan kata sandi final, timeout, implementasi session, dan pengujian keamanan masih terbuka.
