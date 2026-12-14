# Catatan Keputusan Produk

Dokumen ini menjadi referensi keputusan. Status harus diperbarui ketika pengguna mengubah atau menyetujui keputusan baru.

## Status

- **Disepakati:** keputusan diterima secara eksplisit.
- **Acuan:** tuntutan/referensi regulasi atau panduan.
- **Usulan:** rekomendasi belum disahkan.
- **Terbuka:** perlu keputusan tambahan.

## A. Produk dan distribusi

| ID | Keputusan | Status |
|---|---|---|
| PROD-001 | Aplikasi mandiri, satu instalasi untuk satu sekolah | Disepakati |
| PROD-002 | Dapat diakses LAN maupun online melalui hosting/VPS/tunnel | Disepakati sebagai kebutuhan deployment |
| PROD-003 | Tidak mewajibkan integrasi Dapodik | Disepakati |
| PROD-004 | Target awal SMK swasta | Disepakati |
| PROD-005 | Kurikulum Merdeka saja; K13 tidak menjadi cakupan aktif | Disepakati |
| PROD-006 | Skenario awal 9 rombel × 30 siswa, kelas X–XII, contoh Farmasi/RPL | Disepakati sebagai baseline, bukan batas produk |
| PROD-007 | Ringan, responsif, dan sanggup menangani pertumbuhan data | Disepakati sebagai prinsip |

## B. Pengguna dan master data

| ID | Keputusan | Status |
|---|---|---|
| USER-001 | Dua jenis akun utama: administrator dan guru | Disepakati |
| USER-002 | Guru dapat memiliki beberapa penugasan/jabatan dalam satu akun | Disepakati |
| DATA-001 | Data master dapat dimasukkan manual dan melalui Excel | Disepakati |
| DATA-002 | Import harus divalidasi dan memiliki preview | Disepakati sebagai kebutuhan |
| DATA-003 | Identitas siswa/guru dipertahankan lintas periode | Disepakati |
| DATA-004 | Keanggotaan rombel dan penugasan dicatat per periode | Disepakati sebagai kebutuhan |

## C. Akademik dan penilaian

| ID | Keputusan | Status |
|---|---|---|
| ACAD-001 | Aplikasi mendukung struktur Kurikulum Merdeka | Disepakati |
| ACAD-002 | Pelaksanaan operasional dapat disesuaikan KSP sekolah | Disepakati |
| ACAD-003 | Struktur mapel berbeda sesuai tingkat/rombel dan KSP | Disepakati |
| ACAD-004 | TP mapel dikelola masing-masing guru per penugasan | Disepakati |
| ACAD-005 | Guru mengisi nilai berdasarkan TP | Disepakati |
| ACAD-006 | STS bersifat opsional | Disepakati |
| ACAD-007 | Sumber STS dapat rata-rata TP atau input manual | Disepakati |
| ACAD-008 | SAS diinput guru | Disepakati |
| ACAD-009 | Formula nilai rapor rata-rata atau persentase | Disepakati |
| ACAD-010 | Formula ditetapkan administrator dan seragam untuk semua mapel pada satu semester | Disepakati |
| ACAD-011 | Jika STS aktif, komponen formula RTP + STS + SAS; jika tidak, RTP + SAS | Disepakati |
| ACAD-012 | Komponen yang tidak digunakan tidak dihitung sebagai nol | Disepakati |
| ACAD-013 | Deskripsi digenerate dari TP/capaian dan dapat diedit guru | Disepakati |
| ACAD-014 | Ambang nilai internal ditetapkan per semester 1–6 | Disepakati |
| ACAD-015 | Indikator jumlah mapel di bawah ambang dapat dikonfigurasi, contoh 3 mapel | Disepakati sebagai indikator internal |
| ACAD-016 | Ambang internal bukan KKM nasional dan bukan pengganti KKTP | Acuan/terminologi wajib |

## D. Wali kelas dan rapor

| ID | Keputusan | Status |
|---|---|---|
| HOM-001 | Wali kelas memperbarui data pelengkap peserta didik | Disepakati |
| HOM-002 | Wali kelas mengelola rekap kehadiran sakit/izin/tanpa keterangan | Disepakati |
| HOM-003 | Wali kelas mengisi catatan perkembangan | Disepakati |
| HOM-004 | Wali kelas memeriksa nilai, kokurikuler, ekstrakurikuler, dan kelengkapan rapor | Disepakati |
| HOM-005 | Rapor mencakup cover, biodata, isi, dan pengesahan | Disepakati sebagai kebutuhan dokumen |
| HOM-006 | KHS sementara dikeluarkan dari MVP | Disepakati |
| REPORT-001 | Administrator mengatur template, identitas, tempat/tanggal rapor | Disepakati |
| REPORT-002 | Titimangsa dapat berubah sesuai jadwal sekolah | Disepakati |
| REPORT-003 | Waktu penerbitan berbeda dari tanggal yang tercetak pada rapor | Disepakati |
| REPORT-004 | Administrator dan wali kelas boleh menerbitkan rapor sesuai cakupan akses | Disepakati |
| REPORT-005 | Wali kelas hanya menerbitkan rapor rombel binaannya | Disepakati |
| REPORT-006 | Penerbitan ulang/koreksi harus memiliki riwayat | Disepakati sebagai prinsip |

## E. Ekstrakurikuler dan kokurikuler

| ID | Keputusan | Status |
|---|---|---|
| EX-001 | Administrator membuat kegiatan dan menunjuk pembina | Disepakati sebagai rancangan |
| EX-002 | Satu siswa dapat mengikuti beberapa kegiatan | Disepakati |
| EX-003 | Penilaian ekstrakurikuler wajib memiliki predikat dan deskripsi | Disepakati |
| EX-004 | Nilai angka/rata-rata tidak diperlukan untuk ekstrakurikuler | Disepakati |
| EX-005 | Daftar predikat dapat dikonfigurasi; contoh SB/B/C/K belum dikunci | Usulan |
| CO-001 | Mendukung bentuk kokurikuler sesuai kebijakan 2025 | Acuan |
| CO-002 | Menggunakan delapan dimensi profil lulusan | Acuan |
| CO-003 | Data kegiatan dan asesmen disimpan per kegiatan | Disepakati sebagai rancangan |
| CO-004 | Rapor memuat satu deskripsi gabungan per siswa per semester | Acuan |
| CO-005 | Model koordinator dan fasilitator | Usulan; perlu konfirmasi akhir |

## F. PKL

| ID | Keputusan | Status |
|---|---|---|
| PKL-001 | Gunakan istilah Praktik Kerja Lapangan (PKL), bukan Prakerin | Disepakati |
| PKL-002 | PKL menjadi mata pelajaran dan memiliki Rapor PKL terperinci | Acuan |
| PKL-003 | Untuk SMK program 3 tahun, pengaturan standar kelas XII | Disepakati berdasarkan struktur |
| PKL-004 | Kelas XI bukan pilihan standar; pengecualian memerlukan dasar dan verifikasi | Disepakati sebagai pengaman |
| PKL-005 | TP PKL dikelola administrator berdasarkan acuan CP/elemen dan penyusunan sekolah-DUDI | Disepakati |
| PKL-006 | Penilaian meliputi DUDI, laporan, dan presentasi/sidang | Disepakati sebagai rancangan |
| PKL-007 | Nilai akhir rata-rata otomatis dari tiga komponen | Disepakati sebagai kebijakan rancangan sekolah |
| PKL-008 | Instruktur DUDI tidak memerlukan akun aplikasi untuk MVP | Disepakati sebagai batas MVP |
| PKL-009 | Portal DUDI, GPS, portal siswa, dan jurnal digital kompleks di luar MVP | Disepakati sebagai batas MVP |

## G. Periode, kenaikan, kelulusan, dan transkrip

| ID | Keputusan | Status |
|---|---|---|
| PERIOD-001 | Satu tahun ajaran terdiri dari semester ganjil dan genap | Disepakati |
| PERIOD-002 | Ganjil ke genap pada tahun ajaran yang sama dapat menarik data semester sebelumnya dan disesuaikan | Disepakati |
| PERIOD-003 | Nilai/rapor semester lama tidak disalin ke semester baru | Disepakati |
| PERIOD-004 | Tahun ajaran baru melakukan input/import kembali, tanpa tarik seluruh data otomatis lintas tahun | Disepakati |
| PERIOD-005 | Identitas lama dicocokkan agar tidak duplikat | Disepakati |
| PERIOD-006 | Siswa lulus tidak dimasukkan sebagai aktif; tidak naik tetap pada tingkatnya | Disepakati |
| PERIOD-007 | Menu kenaikan kelas hanya tersedia semester genap | Disepakati |
| GRAD-001 | Keputusan kenaikan/kelulusan tidak ditentukan otomatis oleh sistem | Disepakati |
| GRAD-002 | Administrator mengatur kriteria/indikator internal kenaikan dan kelulusan | Disepakati |
| GRAD-003 | Status dapat mencakup naik, naik bersyarat, tidak naik, belum ditetapkan | Disepakati sebagai rancangan sekolah |
| GRAD-004 | Ambang internal ditetapkan per semester 1–6 | Disepakati |
| GRAD-005 | Keputusan akhir tetap melalui rapat/ketetapan sekolah | Acuan |
| TRANS-001 | Transkrip mengisi otomatis dari riwayat nilai jika tersedia dan lengkap | Disepakati |
| TRANS-002 | Data transkrip yang tidak lengkap dapat diisi manual | Disepakati |
| TRANS-003 | Transkrip harus diverifikasi dan mengikuti format resmi yang berlaku | Acuan |
| ALUM-001 | Siswa lulus dipindahkan status menjadi alumni tanpa menghapus riwayat | Disepakati |

## H. Lisensi dan repository

| ID | Keputusan | Status |
|---|---|---|
| LIC-001 | Penggunaan, perubahan, publikasi, distribusi, dan publikasi ulang memerlukan izin tertulis terlebih dahulu | Disepakati |
| LIC-002 | Lisensi khusus bukan lisensi open-source | Disepakati |
| LIC-003 | Repository GitHub harus Private selama izin tertulis wajib dipertahankan | Rekomendasi berdasarkan GitHub ToS |

## I. Keputusan yang belum final

Lihat [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md). Jangan mengubah status usulan menjadi disepakati tanpa konfirmasi eksplisit.
