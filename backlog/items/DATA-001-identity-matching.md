# DATA-001 — Aturan Identitas Unik dan Pencocokan Impor

- **Prioritas:** P1
- **Status:** Ready
- **Jenis:** Product / Data
- **Dependensi:** —

## Latar belakang

Impor Excel membutuhkan aturan pencocokan agar identitas guru/siswa yang sudah ada dapat digunakan kembali tanpa membuat duplikasi atau menimpa data yang berbeda secara diam-diam.

## Tujuan

Menetapkan aturan produk untuk mengidentifikasi record yang sama dan menangani konflik saat impor data master/penempatan.

## Cakupan

- Identitas siswa dan guru.
- Keanggotaan rombel dan penugasan berdasarkan periode.
- Program/konsentrasi, rombel, mata pelajaran, serta referensi terkait.
- Pencocokan record ketika file diimpor ulang.
- Konflik, duplikasi, data tidak lengkap, dan data yang tidak ada pada file baru.

## Hal yang harus diputuskan

- Field identitas yang menjadi kunci pencocokan untuk setiap entitas.
- Prioritas pencocokan jika lebih dari satu field kandidat tersedia.
- Perlakuan ketika kunci kosong, duplikat, atau bertentangan.
- Perbedaan antara membuat record baru, memperbarui record yang ada, melewati record, dan meminta koreksi manual.
- Bagaimana menghindari perubahan identitas utama secara diam-diam.

## Kriteria penerimaan

- [ ] Kunci pencocokan ditentukan per jenis entitas.
- [ ] Contoh konflik dan duplikasi disepakati.
- [ ] Data yang hilang dari file baru tidak otomatis dihapus.
- [ ] Identitas siswa/guru tetap stabil lintas periode.
- [ ] Hasil pencocokan dapat ditampilkan pada pratinjau impor.
- [ ] Keputusan dicatat pada `docs/data-management-and-import.md` dan decision log.

## Verifikasi yang direncanakan

Susun contoh file dengan record baru, record cocok, data duplikat, kunci kosong, dan konflik identitas. Hasil pratinjau harus dapat dijelaskan sebelum administrator mengonfirmasi impor.
