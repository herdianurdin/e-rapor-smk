# Catatan Keputusan Produk

Dokumen ini menjadi referensi utama keputusan. Status diperbarui saat pengguna menyetujui atau mengubah kebutuhan.

## Status

- **Disepakati:** keputusan diterima secara eksplisit dalam diskusi.
- **Acuan:** regulasi/panduan yang perlu diterapkan dan diverifikasi.
- **Usulan:** rekomendasi yang belum disahkan.
- **Terbuka:** memerlukan keputusan tambahan.
- **Di luar MVP:** belum menjadi kebutuhan versi pertama.
- **Digantikan:** keputusan sebelumnya tidak lagi berlaku; lihat keputusan penggantinya.

## A. Produk dan distribusi

| ID | Keputusan | Status |
|---|---|---|
| PROD-001 | Aplikasi mandiri, satu instalasi untuk satu sekolah | Disepakati |
| PROD-002 | Akses LAN dan online melalui hosting/VPS; tunnel menjadi opsi tambahan | Disepakati |
| PROD-003 | Tidak mewajibkan integrasi Dapodik | Disepakati |
| PROD-004 | Target awal SMK swasta | Disepakati |
| PROD-005 | Kurikulum Merdeka saja; K13 tidak menjadi cakupan aktif | Disepakati |
| PROD-006 | Baseline 9 rombel × sekitar 30 siswa, kelas X–XII, contoh Farmasi/RPL | Disepakati sebagai skenario awal, bukan batas produk |
| PROD-007 | Ringan, responsif, dan dapat menangani pertumbuhan data | Disepakati sebagai prinsip |
| PROD-008 | Cloudflare Tunnel dapat dipaketkan/didokumentasikan sebagai opsi akses jarak jauh | Disepakati sebagai opsi, bukan dependensi |

## B. Pengguna, akun, dan master data

| ID | Keputusan | Status |
|---|---|---|
| USER-001 | Dua jenis akun utama: administrator dan guru | Disepakati |
| USER-002 | Guru dapat memiliki beberapa penugasan/jabatan dalam satu akun | Disepakati |
| USER-003 | Tidak ada pendaftaran akun mandiri; administrator membuat akun guru | Disepakati |
| USER-004 | Username menjadi identitas login; email opsional | Disepakati |
| USER-005 | Login kata sandi biasa; MFA tidak menjadi kebutuhan MVP | Disepakati |
| USER-006 | Reset kata sandi melalui administrator; administrator tidak melihat kata sandi lama | Disepakati |
| USER-007 | Akun siswa, orang tua, instruktur DUDI, dan portal eksternal di luar MVP | Disepakati |
| DATA-001 | Data master dapat dimasukkan manual dan melalui Excel | Disepakati |
| DATA-002 | Impor harus divalidasi dan memiliki pratinjau sebelum konfirmasi | Disepakati |
| DATA-003 | Impor MVP hanya untuk master data dan penempatan; tidak untuk nilai historis | Disepakati |
| DATA-004 | Identitas siswa/guru dipertahankan lintas periode | Disepakati |
| DATA-005 | Keanggotaan rombel dan penugasan dicatat per periode | Disepakati |

## C. Akademik dan penilaian

| ID | Keputusan | Status |
|---|---|---|
| ACAD-001 | Aplikasi mendukung struktur Kurikulum Merdeka | Disepakati |
| ACAD-002 | Pelaksanaan operasional dapat disesuaikan KSP sekolah | Disepakati |
| ACAD-003 | Struktur mapel dapat berbeda sesuai tingkat/rombel dan KSP | Disepakati |
| ACAD-004 | TP mapel dikelola masing-masing guru per penugasan | Disepakati |
| ACAD-005 | Guru mengisi nilai berdasarkan TP | Disepakati |
| ACAD-006 | STS bersifat opsional | Disepakati |
| ACAD-007 | Sumber STS dapat berupa rata-rata TP atau input manual | Disepakati |
| ACAD-008 | SAS diinput guru | Disepakati |
| ACAD-009 | Formula nilai rapor dapat berupa rata-rata atau bobot persentase | Disepakati |
| ACAD-010 | Formula ditetapkan administrator dan seragam untuk semua mapel pada satu semester | Disepakati |
| ACAD-011 | Jika STS aktif, komponen formula RTP + STS + SAS; jika tidak, RTP + SAS | Disepakati |
| ACAD-012 | Komponen yang tidak digunakan tidak dihitung sebagai nol | Disepakati |
| ACAD-013 | Deskripsi dibuat sistem dari TP/capaian dan dapat diedit guru | Disepakati |
| ACAD-014 | Ambang nilai internal ditetapkan per semester 1–6 | Disepakati |
| ACAD-015 | Jumlah mapel di bawah ambang dapat menjadi indikator perhatian yang dikonfigurasi | Disepakati sebagai indikator internal |
| ACAD-016 | Ambang internal bukan KKM nasional dan bukan pengganti KKTP | Acuan terminologi |
| ACAD-017 | Pengisian nilai berbentuk tabel seperti spreadsheet, dengan navigasi keyboard dan salin-tempel Excel | Disepakati |
| ACAD-018 | Tempelan Excel untuk nilai harus divalidasi/pratinjau sebelum diterapkan | Disepakati sebagai kebutuhan interaksi |
| ACAD-019 | Nilai kosong tetap belum dinilai; validasi nilai 0–100 | Disepakati |

## D. Wali kelas dan rapor

| ID | Keputusan | Status |
|---|---|---|
| HOM-001 | Wali kelas memperbarui data pelengkap peserta didik | Disepakati |
| HOM-002 | Wali kelas mengelola rekap kehadiran sakit/izin/tanpa keterangan | Disepakati |
| HOM-003 | Wali kelas mengisi catatan perkembangan | Disepakati |
| HOM-004 | Wali kelas memeriksa nilai, kokurikuler, ekstrakurikuler, dan kelengkapan rapor | Disepakati |
| HOM-005 | Rapor mencakup cover, biodata, isi, dan pengesahan | Disepakati sebagai kebutuhan dokumen |
| HOM-006 | KHS sementara dikeluarkan dari MVP | Disepakati |
| REPORT-001 | Administrator mengatur template, identitas sekolah, dan titimangsa | Disepakati |
| REPORT-002 | Titimangsa dapat diatur sesuai jadwal sekolah | Disepakati |
| REPORT-003 | Waktu pembuatan/penerbitan file berbeda dari tanggal yang tercetak | Disepakati |
| REPORT-004 | Administrator dan wali kelas boleh menerbitkan rapor sesuai cakupan akses | Disepakati |
| REPORT-005 | Wali kelas hanya menerbitkan rapor rombel binaannya | Disepakati |
| REPORT-006 | Penerbitan ulang/koreksi harus memiliki riwayat dan versi | Disepakati sebagai prinsip |

## E. Ekstrakurikuler dan kokurikuler

| ID | Keputusan | Status |
|---|---|---|
| EX-001 | Administrator membuat kegiatan dan menunjuk pembina | Disepakati sebagai rancangan |
| EX-002 | Satu siswa dapat mengikuti beberapa kegiatan | Disepakati |
| EX-003 | Hasil ekstrakurikuler wajib memiliki predikat dan deskripsi | Disepakati |
| EX-004 | Nilai angka/rata-rata tidak diperlukan untuk ekstrakurikuler | Disepakati |
| EX-005 | Daftar predikat dapat dikonfigurasi; kosakata final sekolah belum dikunci | Terbuka |
| CO-001 | Mendukung bentuk kokurikuler sesuai acuan kebijakan 2025 | Acuan |
| CO-002 | Menggunakan delapan dimensi profil lulusan | Acuan |
| CO-003 | Data kegiatan dan asesmen disimpan per kegiatan | Disepakati sebagai rancangan |
| CO-004 | Rapor memuat satu deskripsi gabungan per siswa per semester | Disepakati sebagai rancangan |
| CO-005 | Setiap kegiatan/kelompok memiliki satu koordinator; dapat memiliki beberapa fasilitator. Fasilitator mengisi pengamatan/penilaian; koordinator memeriksa, menggabungkan, dan menyelesaikan deskripsi akhir. Koordinator dapat bekerja sendiri bila tidak ada fasilitator. | Disepakati |

## F. PKL

| ID | Keputusan | Status |
|---|---|---|
| PKL-001 | Gunakan istilah Praktik Kerja Lapangan (PKL), bukan Prakerin | Disepakati |
| PKL-002 | PKL merupakan mata pelajaran intrakurikuler SMK dan memiliki Rapor PKL terperinci | Acuan |
| PKL-003 | Untuk SMK program 3 tahun, pengaturan standar kelas XII; minimal satu semester/16 minggu efektif sesuai struktur yang berlaku | Disepakati berdasarkan struktur |
| PKL-004 | Kelas XI bukan pilihan standar; pengecualian memerlukan dasar dan verifikasi | Disepakati sebagai pengaman |
| PKL-005 | TP/ATP disusun sekolah bersama dunia kerja berdasarkan CP, elemen, kompetensi, dan pekerjaan; administrator memelihara referensinya | Disepakati sebagai kebutuhan produk dan acuan |
| PKL-006 | Asesmen PKL berbasis TP, menggunakan bukti asesmen awal, proses, dan akhir. Asesmen akhir melibatkan instruktur dan guru pembimbing; penilaian instruktur, laporan, dan presentasi adalah instrumen/bukti asesmen. | Disepakati berdasarkan panduan |
| PKL-007 | Formula lama rata-rata `(DUDI + laporan + presentasi) / 3` **dibatalkan/digantikan**. Asesmen akhir merupakan akumulasi kecenderungan berbagai instrumen, bukan rata-rata angka kegiatan. | Disepakati; menggantikan keputusan sebelumnya |
| PKL-008 | Instruktur DUDI tidak memerlukan akun aplikasi untuk MVP; guru memasukkan hasil dan catatan yang diterima dari instruktur | Disepakati sebagai batas MVP |
| PKL-009 | Portal DUDI, GPS, portal siswa, dan jurnal digital kompleks di luar MVP | Disepakati sebagai batas MVP |
| PKL-010 | Skor diinput per siswa untuk setiap TP dengan skala 0–100, dilengkapi deskripsi ketercapaian per TP | Acuan e-Rapor SMK 2025.1 |
| PKL-011 | Rapor PKL memuat identitas, tempat/periode, instruktur/pembimbing, skor dan deskripsi per TP, catatan proses, rekap kehadiran, dan pengesahan | Acuan Panduan PKL 2024/e-Rapor SMK |
| PKL-012 | Satu peserta didik dapat melaksanakan PKL di lebih dari satu tempat untuk memenuhi lingkup kompetensi; seluruh penempatan berada dalam satu rangkaian/periode PKL siswa | Acuan Panduan PKL 2024; aturan pengelolaan disepakati pada PKL-016 s.d. PKL-020 |
| PKL-013 | Panduan e-Rapor SMK 2025.1 mengizinkan administrator dan guru pembimbing yang ditugaskan melakukan input nilai PKL | Acuan panduan |
| PKL-014 | Rapor utama menampilkan satu nilai numerik ringkas PKL (0–100) dan deskripsi singkat; guru pembimbing menetapkannya secara holistik berdasarkan capaian TP dan keseluruhan bukti asesmen, tanpa rata-rata otomatis | Disepakati sebagai kebijakan rancangan produk/sekolah; bukan formula nasional |
| PKL-015 | Administrator boleh membantu input skor/deskripsi PKL; guru pembimbing tetap bertanggung jawab atas pemeriksaan bukti, pertimbangan pedagogis, validasi akhir, dan penyelesaian penilaian. Perubahan oleh administrator wajib tercatat pada audit log; koreksi setelah final melalui prosedur revisi | Disepakati |
| PKL-016 | Setiap siswa memiliki satu rangkaian/periode PKL yang dapat berisi satu atau beberapa penempatan. Satu tempat dapat menampung beberapa siswa; jumlah 1–3 siswa merupakan pola umum, bukan batas maksimum aplikasi. Setiap penempatan mencatat tempat/alamat, tanggal, pekerjaan/proyek, instruktur DUDI, guru pembimbing, dan siswa peserta. | Disepakati |
| PKL-017 | Beberapa penempatan seorang siswa dalam satu periode PKL dijalankan berurutan; rentang tanggal penempatan untuk siswa yang sama tidak boleh tumpang tindih pada MVP. Penempatan siswa lain dapat berlangsung bersamaan. | Disepakati |
| PKL-018 | Bukti asesmen disimpan dengan konteks penempatan dan TP yang relevan. Guru pembimbing menetapkan satu skor akhir (0–100) dan deskripsi untuk setiap TP per siswa berdasarkan keseluruhan bukti dari seluruh penempatan; sistem tidak menghitung rata-rata antar-tempat secara otomatis. | Disepakati |
| PKL-019 | Kehadiran dicatat per penempatan dan direkap untuk keseluruhan periode PKL siswa. Rapor PKL menampilkan seluruh penempatan secara berurutan serta satu hasil akhir per TP. | Disepakati |
| PKL-020 | Setiap siswa hanya memiliki satu guru pembimbing internal untuk seluruh periode PKL. Guru yang sama tetap bertanggung jawab pada semua penempatan siswa tersebut, memeriksa bukti lintas tempat, menetapkan hasil akhir per TP, dan memfinalisasi penilaian. | Disepakati |

## G. Periode, kenaikan, kelulusan, dan transkrip

| ID | Keputusan | Status |
|---|---|---|
| PERIOD-001 | Satu tahun ajaran terdiri dari semester ganjil dan genap | Disepakati |
| PERIOD-002 | Ganjil ke genap dalam tahun ajaran sama dapat menarik data periode sebelumnya dan disesuaikan | Disepakati |
| PERIOD-003 | Nilai/rapor semester lama tidak disalin ke semester baru | Disepakati |
| PERIOD-004 | Tahun ajaran baru input/import ulang tanpa tarik semua data otomatis | Disepakati |
| PERIOD-005 | Identitas lama dicocokkan agar tidak duplikat | Disepakati |
| PERIOD-006 | Siswa lulus tidak dimasukkan sebagai aktif; siswa tidak naik tetap pada tingkatnya | Disepakati |
| PERIOD-007 | Menu kenaikan kelas hanya tersedia semester genap | Disepakati |
| PERIOD-008 | Status semester Persiapan, Aktif, dan Ditutup | Disepakati |
| PERIOD-009 | Hanya satu semester Aktif pada satu waktu; semester berikutnya boleh disiapkan | Disepakati |
| PERIOD-010 | Semester Ditutup hanya dibuka kembali oleh administrator dengan alasan dan audit | Disepakati |
| GRAD-001 | Kenaikan/kelulusan tidak ditentukan otomatis oleh sistem | Disepakati |
| GRAD-002 | Administrator mengatur indikator internal kenaikan dan kelulusan | Disepakati |
| GRAD-003 | Status dapat mencakup naik, naik bersyarat, tidak naik, dan belum ditetapkan sesuai kebijakan sekolah | Disepakati sebagai rancangan |
| GRAD-004 | Ambang internal ditetapkan per semester 1–6 | Disepakati |
| GRAD-005 | Keputusan akhir melalui rapat/ketetapan sekolah | Acuan |
| TRANS-001 | Transkrip diprefill dari riwayat nilai bila tersedia dan lengkap | Disepakati |
| TRANS-002 | Data transkrip tidak lengkap dapat diisi manual | Disepakati |
| TRANS-003 | Format transkrip mengikuti ketentuan resmi yang berlaku setelah divalidasi | Acuan |
| ALUM-001 | Siswa lulus menjadi alumni tanpa menghapus riwayat | Disepakati |

## H. Keamanan, audit, notifikasi, dan backup

| ID | Keputusan | Status |
|---|---|---|
| SEC-DEC-001 | Hak akses mengikuti penugasan dan cakupan sekolah; file rapor/leger tidak publik | Disepakati sebagai kebutuhan |
| SEC-DEC-002 | Aktivitas penting dicatat dengan pengguna, waktu, objek, dan perubahan yang relevan | Disepakati |
| SEC-DEC-003 | Guru/admin biasa tidak dapat mengubah atau menghapus audit log; koreksi dicatat sebagai peristiwa baru | Disepakati |
| SEC-DEC-004 | Batas percobaan login dan sesi berakhir setelah tidak aktif | Disepakati sebagai kebutuhan; parameter teknis terbuka |
| NOTIF-DEC-001 | Notifikasi MVP berada di dalam aplikasi dan dashboard tugas | Disepakati |
| NOTIF-DEC-002 | Integrasi WhatsApp, email, SMS, dan notifikasi eksternal di luar MVP | Disepakati |
| BACKUP-DEC-001 | Rekomendasi backup harian bila dapat dijadwalkan, manual kapan saja/sebelum perubahan besar | Disepakati sebagai rekomendasi, bukan kewajiban universal |
| BACKUP-DEC-002 | Rekomendasi salinan di luar server, enkripsi, pemeriksaan integritas, dan uji restore berkala | Disepakati sebagai rekomendasi |
| BACKUP-DEC-003 | Retensi awal 7 harian, 4 mingguan, 3 bulanan sebagai titik awal yang dapat disesuaikan | Disepakati sebagai rekomendasi |

## I. UI/UX dan interaksi

| ID | Keputusan | Status |
|---|---|---|
| UI-DEC-001 | Dashboard berbeda berdasarkan peran dan berorientasi pada pekerjaan | Disepakati |
| UI-DEC-002 | Visualisasi progres, matriks kelengkapan, distribusi, dan status digunakan jika membantu pemeriksaan | Disepakati sebagai arah desain |
| UI-DEC-003 | Tabel dengan pencarian/filter lebih utama untuk detail dan koreksi data | Disepakati sebagai prinsip |
| UI-DEC-004 | Style Clean Minimal dengan sentuhan Soft & Friendly | Disepakati |
| UI-DEC-005 | Tampilan responsif desktop/tablet/ponsel | Disepakati |
| UI-DEC-006 | WCAG 2.2 Level AA sebagai sasaran desain dan pengujian, bukan klaim kepatuhan yang telah diverifikasi | Disepakati |
| UI-DEC-007 | Tabel penilaian menyerupai spreadsheet dengan keyboard dan paste Excel tervalidasi | Disepakati |
| UI-DEC-008 | Dashboard menampilkan notifikasi dan tugas sesuai penugasan | Disepakati |

## J. Setup awal, autentikasi, dan deployment

| ID | Keputusan | Status |
|---|---|---|
| INIT-DEC-001 | Wizard konfigurasi awal menjadi bagian MVP: akun administrator pertama, identitas sekolah, tahun ajaran/semester, ambang internal, impor master, pemeriksaan penugasan, dan checklist kesiapan. Dapat dihentikan dan dilanjutkan kembali. | Disepakati |
| AUTH-DEC-001 | Detail panjang kata sandi, pembatasan login gagal, timeout, dan mekanisme reset dijabarkan pada spesifikasi keamanan berikutnya | Terbuka untuk detail produk/teknis |
| DEP-DEC-001 | Mode LAN, hosting/VPS, dan tunnel didukung sebagai pilihan deployment; aplikasi tetap dapat diakses via LAN tanpa tunnel/internet | Disepakati pada level kebutuhan; teknis terbuka |

## K. Lisensi dan repository

| ID | Keputusan | Status |
|---|---|---|
| LIC-001 | Penggunaan, perubahan, publikasi, distribusi, dan publikasi ulang memerlukan izin tertulis sebelumnya | Disepakati |
| LIC-002 | Lisensi khusus bukan lisensi open-source | Disepakati |
| LIC-003 | Repository GitHub sebaiknya Private selama izin tertulis wajib dipertahankan | Rekomendasi berdasarkan ketentuan GitHub; visibilitas harus diperiksa manual |

## L. Catatan keputusan yang masih terbuka

Lihat `OPEN-QUESTIONS.md`. Jangan mengubah status usulan/terbuka menjadi disepakati tanpa konfirmasi eksplisit. Keputusan yang ditandai digantikan tidak boleh digunakan kembali tanpa keputusan baru.
