# Akses, Deployment, dan Instalasi Awal

**Status:** kebutuhan akses produk dan wizard konfigurasi awal disepakati; cara teknis pemasangan belum dirancang.

## 1. Prinsip distribusi

Setiap sekolah mempunyai instalasi dan penyimpanan data sendiri. Tidak ada layanan pusat yang menggabungkan data semua sekolah. Aplikasi yang sama harus dapat digunakan pada beberapa model lingkungan pemasangan.

## 2. Mode penggunaan yang ditargetkan

### Server lokal / LAN

Aplikasi dipasang pada server sekolah dan diakses melalui jaringan lokal. Penggunaan di jaringan lokal tidak boleh mensyaratkan koneksi internet untuk operasi inti seperti pengelolaan siswa, penilaian, pemeriksaan, dan pembuatan rapor.

Jika internet atau tunnel terputus, akses dari luar sekolah dapat berhenti, tetapi pengguna yang berada di LAN tetap dapat mengakses aplikasi selama server dan jaringan lokal berfungsi.

### Hosting atau VPS

Aplikasi dapat dipasang pada web hosting/VPS yang memenuhi kebutuhan aplikasi. Akses internet menggunakan domain dan pengamanan koneksi yang sesuai. Detail kompatibilitas hosting, kebutuhan resource, dan prosedur instalasi belum ditentukan.

### Tunnel dari server lokal

Cloudflare Tunnel dapat dipertimbangkan sebagai opsi tambahan untuk membuka akses dari luar ke server lokal tanpa menjadikan tunnel sebagai komponen inti aplikasi. Pengelolaan akun, token, DNS, kebijakan akses, dan biaya layanan menjadi tanggung jawab sekolah/pengelola deployment.

Cloudflare Tunnel bukan autentikasi aplikasi dan tidak menggantikan login, hak akses, perlindungan data, atau pengamanan server. Aplikasi harus tetap dapat digunakan melalui LAN tanpa tunnel. Dokumentasi resmi Cloudflare menjelaskan bahwa koneksi tunnel dimulai dari `cloudflared` di jaringan asal menuju Cloudflare (outbound-only), sehingga layanan di belakang tunnel tidak memerlukan IP publik atau port inbound yang dibuka: [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) dan [Tunnel fundamentals](https://developers.cloudflare.com/tunnel/concepts/). Detail teknis dapat berubah dan harus diperiksa kembali saat deployment.

## 3. Ketentuan umum deployment

- Data sekolah tetap berada pada server/penyimpanan yang dikendalikan sekolah.
- Kredensial deployment dan token tunnel tidak boleh disimpan di repository.
- Penggunaan online harus memiliki HTTPS dan pembatasan akses yang sesuai.
- Akses tunnel hanya menjadi jalur jaringan; izin pengguna ditentukan oleh aplikasi.
- Prosedur backup dan restore harus dapat dilakukan pada setiap mode pemasangan.
- Pembaruan aplikasi tidak boleh menghapus atau mengubah data sekolah tanpa proses migrasi dan backup yang jelas.

## 4. Instalasi dan konfigurasi awal

**Wizard konfigurasi awal merupakan bagian dari MVP.** Wizard membantu administrator menyiapkan instalasi pertama dan boleh dihentikan lalu dilanjutkan kembali. Wizard bukan pengganti pengaturan lanjutan yang tetap tersedia dari menu administrator.

Tahapan awal yang direncanakan:
1. membuat akun administrator pertama;
2. mengisi identitas sekolah;
3. membuat tahun ajaran dan semester awal;
4. mengatur nilai ambang internal semester 1–6;
5. mengimpor data guru, siswa, rombel, mata pelajaran, dan penempatan;
6. memeriksa penugasan guru dan wali kelas;
7. menampilkan checklist kesiapan sebelum semester diaktifkan.

Administrator dapat menyimpan progres dan melanjutkan setup kemudian. Sistem perlu menunjukkan tahapan yang belum selesai serta dampaknya terhadap aktivasi semester.

## 5. Batas dokumen ini

Dokumen ini tidak menetapkan OS, web server, bahasa pemrograman, framework, database, container, layanan hosting, atau topologi jaringan. Pemilihan dan konfigurasi teknis baru dilakukan setelah kebutuhan produk dituntaskan.
