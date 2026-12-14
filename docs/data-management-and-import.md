# Data Master, Input Manual, dan Impor Excel

## 1. Prinsip

Setiap data master yang dikelola administrator mendukung input manual dan, jika sesuai, impor massal melalui template Excel. Impor bukan satu-satunya cara memasukkan data. Data penting harus dapat dicari, diperiksa, dan diperbarui.

## 2. Kelompok data yang dapat diimpor pada MVP

- Identitas sekolah yang relevan.
- Guru dan identitas terkait.
- Siswa dan biodata dasar.
- Program/konsentrasi keahlian.
- Rombongan belajar.
- Keanggotaan siswa ke rombel per periode.
- Mata pelajaran.
- Penugasan guru mata pelajaran.
- Penugasan wali kelas.
- Kegiatan dan pembina ekstrakurikuler.
- Kegiatan serta penugasan kokurikuler.
- Data kelompok/penempatan PKL yang diperlukan.
- Tahun ajaran dan semester.

Data yang tidak dibutuhkan sebagai master boleh dimasukkan melalui modul terkait secara manual.

## 3. Batas impor MVP

Impor Excel versi awal hanya untuk **data master dan penempatan/penugasan**. Impor nilai rapor historis dari file sekolah tidak termasuk MVP.

Nilai TP, STS, SAS, PKL, hasil ekstrakurikuler, dan hasil kokurikuler dimasukkan melalui modul penilaian masing-masing. Modul penilaian tetap mendukung salin-tempel rentang sel dari Excel sebagai alat input massal; tindakan itu berbeda dari proses impor nilai historis.

## 4. Data siswa dan guru

Identitas siswa disimpan satu kali dan dipertahankan. Keanggotaan rombel dicatat per periode agar perpindahan kelas dapat dilacak. NIS dan NISN diperlakukan sebagai teks agar angka nol di depan tidak hilang.

Satu identitas guru dapat memiliki beberapa penugasan dan satu akun. Perubahan penugasan tidak membuat identitas atau akun guru duplikat.

## 5. Alur impor Excel

1. Administrator mengunduh template dari aplikasi.
2. Administrator mengisi data sesuai kolom dan format template.
3. File diunggah.
4. Sistem memvalidasi struktur kolom, tipe data, kolom wajib, duplikasi, serta referensi hubungan antar-data.
5. Sistem menampilkan pratinjau berisi data baru, data yang akan diperbarui, data yang dilewati, dan kesalahan.
6. Administrator memeriksa hasil dan mengonfirmasi proses.
7. Sistem memproses data secara bertahap.
8. Sistem menampilkan ringkasan hasil serta rincian kesalahan yang dapat diperbaiki.

File tidak langsung mengubah data saat baru diunggah. Konfirmasi administrator diperlukan setelah validasi dan pratinjau.

## 6. Aturan impor

- Data yang tidak ada di file baru tidak otomatis dihapus.
- Identitas siswa/guru lama dicocokkan agar tidak duplikat.
- Konflik identitas tidak diselesaikan dengan menimpa data secara diam-diam.
- Impor data master tidak mengubah nilai dan rapor lama.
- Proses dan hasil impor dicatat dalam riwayat aktivitas.
- Kegagalan validasi harus mencegah perubahan parsial yang tidak dapat dipahami administrator; mekanisme transaksi/pembatalan dirinci pada desain sistem.
- Template memiliki penanda versi agar perubahan kolom dapat dikelola.

## 7. Tahun ajaran baru

Data akademik tahun ajaran baru diinput kembali secara manual atau melalui impor. Sistem mencocokkan siswa/guru dengan master identitas yang sudah ada, tetapi tidak menarik seluruh penempatan akademik tahun lalu secara otomatis.

## 8. Data historis

Nilai dan rapor lama tetap menjadi arsip. Pengimporan data master tidak boleh mengubah hasil penilaian semester/tahun ajaran sebelumnya.
