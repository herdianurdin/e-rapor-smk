# DEP-001 — Kebutuhan Mode Akses dan Deployment

- **Prioritas:** P0
- **Status:** Done — kebutuhan produk
- **Dependensi:** —

## Tujuan

Memastikan aplikasi dapat digunakan pada kondisi infrastruktur sekolah yang berbeda tanpa mengunci teknologi.

## Keputusan

- Akses lokal melalui LAN menjadi sasaran MVP.
- Akses online melalui hosting/VPS juga menjadi sasaran MVP.
- Server lokal dapat diakses dari luar menggunakan tunnel sebagai opsi tambahan.
- Cloudflare Tunnel boleh dipertimbangkan sebagai paket/panduan opsional, bukan dependensi aplikasi.
- Kegagalan internet/tunnel tidak boleh menghalangi penggunaan LAN jika server dan jaringan lokal berjalan.
- Data setiap sekolah tetap berada pada instalasi/penyimpanan sekolah tersebut.

## Kriteria selesai

- Kebutuhan mode akses dan batas tunnel didokumentasikan di `docs/deployment-and-installation.md`.
- Tidak ada teknologi server/database/framework yang dikunci.
- Keputusan dicatat pada `docs/decision-log.md`.

## Batas status

Status Done berlaku pada tingkat kebutuhan. Uji kompatibilitas hosting, panduan pemasangan teknis, konfigurasi HTTPS, dan packaging Cloudflare Tunnel belum dikerjakan.
