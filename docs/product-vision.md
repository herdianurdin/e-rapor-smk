# Visi Produk e-Rapor SMK

**Status:** rancangan konsep  
**Versi:** 0.1.0  
**Terakhir diperbarui:** 14 Desember 2026

## 1. Latar belakang

Sekolah membutuhkan sarana pengelolaan hasil belajar dan penerbitan rapor yang lebih sederhana, mudah dipahami, dan dapat dikelola secara mandiri. Aplikasi e-Rapor SMK resmi menjadi referensi proses dan kebutuhan akademik, tetapi produk yang dirancang di sini bukan salinan aplikasi resmi dan tidak menggantikan kewajiban pelaporan pemerintah.

Produk ini dirancang sebagai aplikasi e-Rapor internal yang berdiri sendiri, tidak mewajibkan koneksi Dapodik, dan mengurangi kerumitan operasional yang tidak diperlukan oleh sekolah sasaran.

## 2. Visi

Menyediakan aplikasi web e-Rapor SMK yang ringan, responsif, mudah dioperasikan, dapat menangani pertumbuhan data akademik sekolah, dan mendukung administrasi rapor dari persiapan semester sampai penerbitan.

## 3. Sasaran pengguna dan distribusi

- Sasaran awal: SMK swasta.
- Satu instalasi aplikasi untuk satu sekolah.
- Setiap sekolah mengelola database dan dokumennya sendiri.
- Aplikasi dapat dijalankan pada lingkungan web server umum.
- Akses dapat dilakukan melalui LAN, hosting online, VPS, atau tunnel menuju server sekolah.
- Aplikasi inti tidak boleh bergantung pada layanan cloud terpusat atau integrasi Dapodik.

## 4. Skenario awal

- 9 rombongan belajar.
- Sekitar 30 siswa setiap rombel.
- Sekitar 270 siswa.
- Kelas X, XI, dan XII.
- Contoh bidang/program sekolah: Farmasi dan RPL.

Skenario ini merupakan baseline validasi kebutuhan. Bukan batas maksimum produk dan bukan ketetapan struktur untuk semua SMK.

## 5. Prinsip produk

1. **Sederhana:** alur kerja dibuat sesuai tugas nyata pengguna.
2. **Mandiri:** data sekolah dikelola pada instalasi masing-masing.
3. **Fleksibel:** pengaturan sekolah dapat menyesuaikan KSP dan kebijakan operasional yang sah.
4. **Akurat:** perhitungan dan pelaporan harus dapat ditelusuri.
5. **Riwayat terjaga:** perubahan semester/tahun ajaran tidak menghapus riwayat nilai dan rapor.
6. **Berbasis penugasan:** akun guru tunggal dapat memiliki beberapa jabatan/penugasan.
7. **Ramah perangkat:** daftar dan data besar tidak boleh membebani tampilan pengguna secara berlebihan.
8. **Aman:** akses data dibatasi berdasarkan peran, penugasan, dan kelas.
9. **Dapat dipulihkan:** sekolah harus dapat mencadangkan dan memulihkan data.
10. **Tidak menggantikan sistem resmi:** aplikasi berfungsi untuk administrasi internal dan tidak mengklaim menggantikan pelaporan resmi pemerintah.

## 6. Definisi keberhasilan produk

Produk dianggap memenuhi tujuan awal apabila sekolah dapat:

- mengatur data sekolah dan periode akademik;
- memasukkan data manual maupun massal melalui Excel;
- mengatur penugasan guru dan wali kelas;
- menjalankan pengisian nilai dan deskripsi;
- mengelola ekstrakurikuler, kokurikuler, dan PKL;
- memeriksa kelengkapan rapor;
- menerbitkan dan mencetak rapor;
- menyimpan riwayat akademik dan alumni;
- melakukan backup dan restore secara dapat diandalkan.

## 7. Batas visi

Dokumen ini belum menentukan cara teknis mencapai tujuan tersebut. Arsitektur, database, framework, API, desain antarmuka, dan strategi implementasi akan dibahas setelah kebutuhan produk divalidasi dan disahkan.
