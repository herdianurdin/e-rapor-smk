# Data Master, Input Manual, dan Impor Excel

## 1. Prinsip

Setiap data yang perlu dikelola administrator harus mendukung:
- input manual satu per satu;
- impor massal melalui template Excel;
- pencarian dan pembaruan;
- ekspor data yang relevan.

Impor Excel bukan satu-satunya cara memasukkan data.

## 2. Kelompok data master

1. Identitas sekolah.
2. Guru.
3. Siswa.
4. Bidang/program/konsentrasi keahlian.
5. Rombongan belajar.
6. Keanggotaan siswa per rombel dan periode.
7. Mata pelajaran.
8. Penugasan guru mapel.
9. Penugasan wali kelas.
10. Kegiatan dan pembina ekstrakurikuler.
11. Kegiatan dan penugasan kokurikuler.
12. Mitra/instruktur/kelompok PKL.
13. Tahun ajaran dan semester.

## 3. Data siswa

Identitas siswa disimpan satu kali dan dipertahankan. Keanggotaan rombel harus dicatat per periode agar riwayat perpindahan kelas dapat dilacak.

NIS dan NISN diperlakukan sebagai teks untuk mempertahankan angka nol di depan. Identitas unik dan aturan pencocokan perlu ditetapkan pada desain data.

## 4. Data guru

Satu identitas guru dapat memiliki beberapa penugasan. Perubahan penugasan tidak boleh membuat akun/identitas guru duplikat.

## 5. Alur impor Excel

1. Administrator mengunduh template dari aplikasi.
2. Administrator mengisi data.
3. File diunggah.
4. Sistem memvalidasi struktur kolom, tipe data, kolom wajib, duplikasi, dan referensi hubungan.
5. Sistem menampilkan preview: data baru, data yang akan diperbarui, data dilewati, dan kesalahan.
6. Administrator mengonfirmasi.
7. Sistem memproses secara bertahap agar tidak memerlukan pemrosesan seluruh file dalam satu langkah besar.
8. Sistem menyediakan laporan hasil dan file/daftar kesalahan.

## 6. Aturan impor

- Data yang tidak muncul dalam file baru tidak otomatis dihapus.
- Identitas siswa/guru lama dicocokkan agar tidak duplikat.
- Konflik identitas tidak boleh diselesaikan dengan menimpa data secara diam-diam.
- Data nilai dan rapor tidak dihapus oleh impor master.
- Perubahan penting dicatat.
- Impor harus dapat dibatalkan sebelum transaksi/penyimpanan final jika validasi gagal.
- Format template harus memiliki versi agar perubahan kolom dapat dikelola.

## 7. Tahun ajaran baru

Data akademik tahun ajaran baru dimasukkan kembali secara manual atau melalui impor. Sistem mencocokkan siswa/guru lama terhadap master identitas, tetapi tidak menarik/menyalin otomatis seluruh penempatan akademik tahun lalu.

## 8. Data historis

Nilai dan rapor semester/tahun ajaran lama tetap menjadi arsip. Pengimporan data master tidak boleh mengubah hasil penilaian lama.
