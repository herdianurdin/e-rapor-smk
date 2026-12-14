# Backlog Produk

Folder ini memuat daftar pekerjaan dan checkpoint untuk menuntaskan kebutuhan produk sebelum rancangan sistem teknis disusun.

**Penting:** backlog saat ini adalah backlog penemuan kebutuhan, validasi regulasi, dan dokumentasi. Ini belum menjadi backlog coding untuk Codex.

## Dokumen

- [BACKLOG.md](BACKLOG.md) — daftar utama pekerjaan.
- [priorities.md](priorities.md) — urutan dan aturan prioritas.
- [items/](items/) — rincian item pekerjaan.
- [templates/backlog-item-template.md](templates/backlog-item-template.md) — template item baru.

## Cara menggunakan

1. Pilih item berstatus `Ready` dengan prioritas tertinggi.
2. Pastikan dependensi selesai.
3. Selesaikan satu item dalam satu waktu.
4. Perbarui dokumen `docs/` dan item backlog saat ada keputusan.
5. Jangan menutup item jika bukti validasi belum tersedia.
6. Jangan membuat implementasi teknis sebelum tahap spesifikasi dan arsitektur disetujui.

## Status yang digunakan

- `Proposed`: ide pekerjaan, belum siap dikerjakan.
- `Ready`: ruang lingkup dan hasil yang diharapkan cukup jelas.
- `In Progress`: sedang dikerjakan.
- `Blocked`: menunggu keputusan/sumber.
- `Done`: hasil diverifikasi dan dokumentasi diperbarui.
- `Deferred`: sengaja ditunda.
