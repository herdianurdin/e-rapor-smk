# DISC-008 — Finalisasi Matriks Hak Akses

- **Prioritas:** P0
- **Status:** Done — kebutuhan produk
- **Dependensi:** —

## Tujuan

Memastikan dua jenis akun utama dan beberapa penugasan guru memiliki batas akses yang jelas.

## Keputusan yang didokumentasikan

- MVP hanya memiliki Administrator dan Guru.
- Satu akun Guru dapat memegang beberapa penugasan.
- Hak akses mengikuti penugasan aktif: guru mapel, wali kelas, pembina ekstrakurikuler, koordinator/fasilitator kokurikuler, atau pembimbing PKL.
- Administrator memiliki pengelolaan lintas kelas dalam satu sekolah.
- Wali kelas hanya menerbitkan rapor rombel binaannya; administrator dapat mengelola seluruh kelas.
- Tidak ada akun siswa, orang tua, atau instruktur DUDI pada MVP.
- Audit log diperlukan untuk perubahan dan tindakan penting.

## Kriteria selesai pada tingkat kebutuhan produk

- Jenis akun dan penugasan dijelaskan pada `docs/accounts-and-access.md`.
- Batas akses guru dan administrator dijelaskan pada `docs/school-and-user-requirements.md`.
- Keputusan dicatat pada `docs/decision-log.md`.

## Batas status

Status Done ini hanya berlaku untuk klarifikasi kebutuhan. Matriks izin teknis, pengujian isolasi akses, dan pengujian keamanan masih menjadi pekerjaan tahap desain/pengembangan.
