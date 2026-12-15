# Akun, Login, dan Hak Akses

**Status:** kebutuhan produk MVP; detail implementasi keamanan belum dirancang.

## 1. Jenis akun

MVP hanya memiliki dua jenis akun:
- **Administrator** — mengelola sekolah, data master, periode, konfigurasi, penugasan, pengguna guru, dan administrasi lintas kelas.
- **Guru** — menjalankan tugas berdasarkan penugasan aktif.

Tidak ada pendaftaran mandiri. Administrator membuat akun guru. Satu guru hanya membutuhkan satu akun meskipun memiliki beberapa peran/penugasan.

## 2. Identitas login

- Username menjadi identitas login utama.
- Email bersifat opsional dan dapat dipakai sebagai informasi kontak bila tersedia.
- Login menggunakan username dan kata sandi biasa.
- MFA tidak menjadi kebutuhan MVP.
- Administrator tidak boleh dapat melihat kata sandi lama pengguna.
- Akun guru dapat dinonaktifkan oleh administrator.

Kebijakan kata sandi terperinci (panjang minimum, daftar kata sandi lemah/bocor, dan aturan perubahan) perlu dirumuskan pada spesifikasi keamanan; jangan mengunci angka atau algoritme dari dokumen kebutuhan ini.

## 3. Reset kata sandi

Guru yang kehilangan akses meminta bantuan administrator sekolah. Administrator memulai proses reset; administrator tidak mengetahui atau menampilkan kata sandi lama. Pengguna menetapkan kata sandi baru saat proses pemulihan. Reset dan tindakan administratif terkait dicatat dalam audit log.

## 4. Sesi dan perlindungan login

Kebutuhan produk:
- pengguna dapat logout secara manual;
- sesi berakhir setelah periode tidak aktif;
- percobaan login gagal dibatasi untuk mengurangi penyalahgunaan;
- administrator dapat menonaktifkan akun dan mengakhiri sesi akun yang bermasalah;
- perubahan kata sandi sebaiknya membatalkan sesi lain yang aktif.

Nilai waktu timeout, batas percobaan, dan detail pengelolaan sesi belum ditetapkan; hal itu masuk spesifikasi keamanan/teknis nanti.

## 5. Prinsip hak akses

Hak akses mengikuti penugasan dan tanggung jawab, bukan hanya label “Guru”. Contoh:

| Penugasan | Batas akses utama |
|---|---|
| Guru mata pelajaran | TP dan nilai mapel/rombel yang ditugaskan |
| Wali kelas | Data administrasi, kehadiran, kelengkapan rapor, penerbitan rapor rombel binaan |
| Pembina ekstrakurikuler | Kegiatan dan peserta yang ditugaskan |
| Koordinator kokurikuler | Satu kegiatan/kelompok yang menjadi tanggung jawabnya; memeriksa, mengoreksi, menggabungkan, dan menyelesaikan hasil akhir |
| Fasilitator kokurikuler | Kegiatan/kelompok dan peserta yang ditugaskan; mencatat pengamatan/penilaian sebagai masukan kepada koordinator |
| Pembimbing PKL | Siswa yang ditugaskan kepadanya sepanjang seluruh periode dan semua penempatan PKL siswa tersebut |
| Administrator | Pengelolaan lintas kelas pada sekolah yang sama |

Satu guru dapat memiliki gabungan akses dari beberapa penugasan. Akses tidak boleh melebar ke seluruh kelas atau modul hanya karena pengguna adalah guru. Satu siswa hanya memiliki satu guru pembimbing internal untuk seluruh periode PKL, termasuk bila periode tersebut mencakup beberapa penempatan.

## 6. Aktivitas penting

Perubahan nilai, data identitas, penugasan, impor, konfigurasi, status semester, penerbitan/koreksi rapor, backup, dan restore dicatat. Guru maupun administrator biasa tidak dapat mengubah atau menghapus riwayat aktivitas; koreksi dicatat sebagai aktivitas baru. Retensi dan penghapusan sesuai kewajiban hukum masih perlu ditetapkan.

## 7. Di luar MVP

- Akun siswa.
- Akun orang tua/wali.
- Akun instruktur DUDI.
- Pendaftaran mandiri.
- MFA.
- Single sign-on pihak ketiga.
