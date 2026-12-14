# Tahun Ajaran dan Semester

## 1. Struktur periode dan status

Satu tahun ajaran memiliki semester ganjil dan genap. Administrator mengatur identitas periode, tanggal mulai/selesai, dan status operasional.

Status semester yang disepakati:
- **Persiapan:** administrator menyiapkan data dan konfigurasi; pengisian penilaian resmi belum dibuka.
- **Aktif:** proses akademik dan pengisian data semester berjalan.
- **Ditutup:** data semester dikunci dari perubahan biasa.

Hanya **satu semester** yang boleh berstatus Aktif pada satu waktu. Semester berikutnya boleh disiapkan sebelum diaktifkan. Tidak digunakan status semester tambahan “Diarsipkan” sebagai status operasional; arsip merupakan kondisi penyimpanan riwayat setelah periode ditutup.

Semester Ditutup hanya dapat dibuka kembali oleh administrator melalui prosedur khusus. Pembukaan kembali harus mencatat alasan, pengguna, dan waktu. Sesudah perubahan diselesaikan, semester dapat ditutup kembali.

## 2. Ganjil ke genap dalam tahun ajaran yang sama

Administrator dapat menggunakan data semester sebelumnya sebagai bahan persiapan semester berikutnya. Data yang relevan dapat ditarik dan disesuaikan, misalnya struktur rombel, anggota rombel, daftar mata pelajaran, penugasan guru, wali kelas, pembina kegiatan, dan konfigurasi yang relevan.

Nilai dan rapor semester sebelumnya tidak disalin menjadi nilai semester baru. Data lama tetap menjadi arsip. TP lama dapat dijadikan referensi, tetapi tidak otomatis dianggap sebagai TP baru tanpa tindakan guru.

## 3. Pergantian tahun ajaran

Pada MVP tidak ada penarikan otomatis seluruh data akademik tahun ajaran sebelumnya. Administrator menginput/mengimpor kembali data aktif untuk tahun ajaran baru: guru, siswa aktif, program/konsentrasi, rombel, anggota rombel, mata pelajaran, penugasan guru, wali kelas, dan pembina kegiatan.

Identitas siswa dan guru lama dicocokkan dengan master yang sudah ada agar tidak terjadi duplikasi. Keanggotaan rombel dan penugasan dibuat untuk periode baru.

Penanganan siswa:
- naik kelas: ditempatkan pada tingkat berikutnya;
- tidak naik kelas: ditempatkan kembali pada tingkat yang sama;
- lulus: tidak dimasukkan sebagai siswa aktif dan dicatat sebagai alumni setelah keputusan disahkan;
- pindah/keluar: tidak dimasukkan sebagai anggota rombel aktif;
- siswa baru: identitas dibuat setelah validasi.

## 4. Riwayat

Identitas siswa dan guru tidak dibuat ulang setiap semester/tahun. Penempatan kelas dan penugasan dicatat berdasarkan periode. Riwayat rombel, nilai, deskripsi, rapor, dan status siswa dipertahankan.

## 5. Kenaikan kelas

Menu kenaikan kelas hanya tersedia pada semester genap. Penempatan kelas untuk tahun ajaran berikutnya dilakukan berdasarkan keputusan sekolah dan input/import data tahun ajaran baru, bukan duplikasi otomatis lintas tahun ajaran.

## 6. Titimangsa rapor

Tempat dan tanggal rapor ditentukan administrator untuk periode terkait. Tanggal yang tercetak pada dokumen dibedakan dari waktu pembuatan/penerbitan file. Perubahan setelah rapor terbit tidak boleh mengubah versi lama secara diam-diam; koreksi menghasilkan riwayat/versi baru.
