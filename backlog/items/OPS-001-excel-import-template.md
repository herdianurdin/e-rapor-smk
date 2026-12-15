# OPS-001 — Template dan Validasi Impor Excel

- **Prioritas:** P1
- **Status:** Blocked
- **Jenis:** Product / Operations
- **Dependensi:** DATA-001

## Latar belakang

Format template, kolom wajib, serta validasi impor harus mengikuti aturan identitas dan pencocokan yang ditetapkan dalam DATA-001.

## Tujuan

Menetapkan spesifikasi produk untuk template Excel data master dan penempatan sebelum implementasi impor dibuat.

## Cakupan

- Daftar entitas yang dapat diimpor pada MVP.
- Kolom wajib dan opsional per entitas.
- Tipe data, format, dan contoh nilai.
- Penanda versi template.
- Validasi relasi, duplikasi, dan referensi data.
- Pratinjau record baru, diperbarui, dilewati, dan gagal.
- Konfirmasi administrator serta ringkasan hasil impor.

## Di luar cakupan

- Impor nilai rapor historis.
- Desain library/parser atau teknologi pembacaan Excel.
- Implementasi transaksi database dan rollback teknis.

## Kriteria penerimaan

- [ ] Daftar template per kelompok data disepakati.
- [ ] Kolom, format, dan aturan wajib/opsional terdefinisi.
- [ ] Aturan pencocokan mengikuti DATA-001.
- [ ] Pratinjau menunjukkan dampak setiap baris sebelum konfirmasi.
- [ ] Data yang tidak ada di file baru tidak otomatis dihapus.
- [ ] Kegagalan validasi tidak menghasilkan perubahan parsial yang tidak dapat dipahami.
- [ ] `docs/data-management-and-import.md` dan backlog diperbarui.

## Status

Blocked sampai DATA-001 menyelesaikan aturan identitas dan pencocokan. Jangan menetapkan template final sebelum dependensi tersebut diputuskan.
