# Kebutuhan Sekolah dan Pengguna

## 1. Model penggunaan

- Aplikasi bersifat self-hosted/mandiri.
- Satu instalasi untuk satu sekolah.
- Tidak ada pusat data yang menggabungkan banyak sekolah.
- Aplikasi dapat diakses melalui LAN atau internet sesuai konfigurasi hosting/server sekolah.
- Tidak ada ketergantungan wajib pada Dapodik.
- Satu sekolah mengelola akun, data, konfigurasi, dan dokumen sendiri.

## 2. Kondisi dokumen KSP sekolah contoh

Belum ada dokumen KSP/KOSP dari sekolah contoh yang disediakan dalam diskusi. Karena itu, rancangan aplikasi tidak boleh mengarang struktur kurikulum sekolah. Struktur referensi nasional disediakan sebagai titik awal; sekolah tetap perlu menetapkan KSP dan administrator mengonfigurasi data akademik sesuai dokumen sekolah yang sah.

## 3. Profil skenario awal

| Elemen | Skenario |
|---|---|
| Jenjang | SMK swasta |
| Tingkat | X, XI, XII |
| Rombel | 9 |
| Siswa per rombel | Sekitar 30 |
| Total siswa | Sekitar 270 |
| Program contoh | Farmasi dan RPL |
| Kurikulum produk | Kurikulum Merdeka |

Profil ini adalah contoh uji kebutuhan, bukan batas kapasitas atau konfigurasi wajib.

## 4. Jenis akun

### Administrator

Mengelola:
- identitas sekolah;
- tahun ajaran dan semester;
- data master sekolah;
- input manual dan impor Excel;
- struktur program/konsentrasi, rombel, dan mata pelajaran;
- penugasan guru;
- pengaturan penilaian dan ambang internal sekolah;
- template rapor dan titimangsa;
- penerbitan rapor lintas kelas;
- kenaikan kelas dan kelulusan;
- SKL, transkrip, alumni;
- pengelolaan backup, restore, dan audit setelah dirancang.

### Guru

Satu akun guru dapat memegang beberapa penugasan:
- guru mata pelajaran;
- wali kelas;
- pembina ekstrakurikuler;
- koordinator/fasilitator kokurikuler;
- guru pembimbing PKL;
- penilai/penguji jika ditugaskan.

Menu dan kewenangan guru ditentukan oleh penugasan aktif, bukan dengan membuat akun berbeda untuk setiap jabatan.

## 5. Batas akses

- Guru mata pelajaran hanya mengelola penilaian pada penugasan mata pelajaran dan kelas yang menjadi tanggung jawabnya.
- Guru tidak mengubah formula umum atau bobot penilaian yang ditetapkan administrator.
- Wali kelas hanya mengelola data administrasi dan penerbitan untuk rombel binaannya.
- Wali kelas tidak mengubah nilai akademik yang menjadi tanggung jawab guru mapel.
- Pembina hanya mengelola kegiatan ekstrakurikuler yang ditugaskan.
- Guru kokurikuler hanya mengakses kegiatan/kelompok yang ditugaskan.
- Guru pembimbing PKL mengakses kelompok dan siswa bimbingannya.
- Administrator mempunyai akses lintas kelas untuk pengelolaan sekolah.

## 6. Pengguna eksternal

Untuk MVP:
- tidak perlu akun siswa;
- tidak perlu akun orang tua;
- tidak perlu akun instruktur DUDI;
- tidak perlu portal perusahaan.

Dokumen atau hasil penilaian dari pihak eksternal dapat dimasukkan oleh guru/administrator sesuai tanggung jawabnya.

## 7. Prinsip UI/UX yang disepakati

- Antarmuka sederhana dan responsif.
- Menu mengikuti pekerjaan pengguna.
- Guru tidak melihat menu yang tidak relevan dengan penugasannya.
- Daftar siswa/nilai harus dapat dicari dan difilter.
- Status pekerjaan dan kekurangan data terlihat jelas.
- Proses input massal dan input satu per satu sama-sama tersedia.
- Jangan meminta guru memahami konfigurasi teknis sistem.

## 8. Kebutuhan performa pada tingkat produk

Aplikasi harus dirancang untuk memproses data siswa, kelas, mapel, TP, nilai, dan riwayat semester tanpa memuat seluruh data ke satu tampilan sekaligus. Angka 270 siswa menjadi baseline awal, tetapi kapasitas lebih tinggi harus diuji pada fase desain dan pengembangan.
