# Pertanyaan Terbuka dan Hal yang Perlu Divalidasi

Dokumen ini hanya memuat hal yang benar-benar belum diputuskan atau memerlukan validasi tambahan. Keputusan yang sudah ditutup tetap dicatat pada bagian akhir agar tidak dibuka ulang tanpa alasan.

## Prioritas tinggi — sebelum spesifikasi fungsional dibekukan

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-002 | Bagaimana pembulatan nilai akhir dan presisi penyimpanan untuk nilai rapor mata pelajaran, serta bagaimana membedakannya dari pembulatan dua desimal yang diwajibkan untuk nilai per mata pelajaran pada transkrip? | Konsistensi nilai rapor dan transkrip |
| OQ-003 | Apakah ambang internal semester 1–6 berlaku untuk seluruh mapel, termasuk mapel pilihan/lokal/PKL, atau boleh ada pengecualian? | Analisis kenaikan/kelulusan |
| OQ-004 | Apakah indikator jumlah mapel di bawah ambang dihitung per semester atau dengan agregasi tertentu sepanjang tahun? | Akurasi peringatan kenaikan kelas |
| OQ-005 | Apa syarat, proses tindak lanjut, dan konsekuensi status “naik bersyarat” menurut kebijakan sekolah? | Keputusan kenaikan kelas |
| OQ-006 | Bagaimana nilai transkrip per mata pelajaran ditentukan ketika tersedia nilai dari beberapa semester, dan bagaimana rata-rata nilai peserta didik pada transkrip dihitung agar sama dengan rata-rata yang dicantumkan pada SKL? Ketentuan pembulatan dua desimal tidak dengan sendirinya menetapkan formula agregasi tersebut. | Validitas transkrip dan konsistensi SKL |
| OQ-007 | Bagaimana data mata pelajaran sekolah dipetakan ke daftar mata pelajaran sesuai kurikulum yang berlaku dan format isian transkrip yang ditetapkan Kementerian, terutama jika nama/struktur mata pelajaran berubah antarperiode? | Ketepatan isi transkrip |
| OQ-029 | Bagaimana sistem memperlakukan nilai rapor jika satu atau lebih komponen aktif (RTP, STS, SAS) belum terisi? Kapan nilai boleh ditampilkan sebagai sementara, kapan dianggap lengkap, dan kapan penilaian boleh difinalisasi? | Akurasi nilai rapor, kelengkapan, dan pencegahan nilai semu |
| OQ-030 | Kriteria apa yang menentukan TP/capaian yang dipilih untuk membentuk deskripsi otomatis, termasuk ketika hasil beberapa TP berbeda atau tidak seluruh TP memiliki bukti yang cukup? | Akurasi, keterlacakan, dan kualitas deskripsi capaian |

## Prioritas menengah

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-011 | Daftar predikat ekstrakurikuler final apa yang digunakan sekolah? | Konsistensi rapor |
| OQ-013 | Apakah PDF gabungan per kelas wajib pada MVP atau PDF per siswa cukup untuk tahap awal? | Kebutuhan cetak |
| OQ-014 | Apakah titimangsa rapor berlaku sama untuk seluruh sekolah atau dapat berbeda per rombel? | Pengaturan tanggal rapor |
| OQ-015 | Siapa yang menyetujui koreksi setelah rapor terbit dan kapan versi baru boleh diterbitkan? | Audit dan integritas arsip |
| OQ-016 | Field biodata mana yang boleh diperbarui wali kelas dan mana yang hanya boleh diubah administrator? | Hak akses dan akurasi identitas |
| OQ-018 | Apakah struktur/program empat tahun perlu dipertimbangkan dalam perluasan produk mendatang? | Perluasan cakupan produk |

## Prioritas keamanan dan operasional

| ID | Pertanyaan | Dampak |
|---|---|---|
| OQ-021 | Berapa lama audit log disimpan dan bagaimana aturan penghapusan/retensi sesuai kewajiban hukum? | Audit dan pelindungan data |
| OQ-022 | Bagaimana sekolah menetapkan dasar pemrosesan, pemberitahuan privasi, dan persetujuan yang relevan untuk data siswa/anak? | Kepatuhan UU PDP |
| OQ-023 | Bagaimana pembaruan aplikasi dan migrasi data dilakukan tanpa merusak arsip sekolah? | Pemeliharaan |
| OQ-024 | Bagaimana akses publik, domain, HTTPS, dan Cloudflare Tunnel dikelola dengan aman? | Paparan internet |
| OQ-025 | Apa aturan rinci kata sandi, pembatasan login gagal, dan timeout sesi? | Keamanan akun |

## Bukan pertanyaan yang perlu dibuka ulang kecuali ada alasan baru

- Satu instalasi untuk satu sekolah.
- Dua jenis akun pada MVP: Administrator dan Guru.
- Username sebagai identitas login utama; email opsional; MFA di luar MVP.
- Guru dapat memiliki beberapa penugasan dalam satu akun.
- Hak akses guru mengikuti penugasan aktif.
- Input data master manual dan impor Excel sama-sama tersedia; impor awal tidak mencakup nilai historis.
- Kurikulum produk hanya Kurikulum Merdeka.
- TP mapel reguler dikelola masing-masing guru.
- Formula mapel reguler: jika STS aktif, RTP + STS + SAS; tanpa STS, RTP + SAS. Bobot aktif harus berjumlah 100% pada formula persentase.
- Ambang nilai internal diatur per semester 1–6 dan hanya menjadi indikator, bukan keputusan otomatis.
- Satu semester aktif dalam satu waktu; status Persiapan, Aktif, dan Ditutup.
- Semester berikutnya dapat disiapkan; semester Ditutup hanya dapat dibuka kembali oleh administrator dengan alasan dan audit.
- Audit aktivitas penting tidak dapat diubah/dihapus oleh pengguna biasa; koreksi dicatat sebagai aktivitas baru.
- Notifikasi MVP berada di dalam aplikasi; tidak ada integrasi WhatsApp, email, atau SMS.
- Dashboard dibedakan sesuai peran dan berorientasi pada tugas.
- Arah UI Clean Minimal dengan sentuhan Soft & Friendly; WCAG 2.2 AA menjadi sasaran.
- Penilaian menggunakan tabel seperti spreadsheet, mendukung keyboard dan salin-tempel Excel dengan validasi.
- Akses LAN dan online (hosting/VPS) menjadi sasaran; Cloudflare Tunnel opsi tambahan, bukan dependensi.
- PKL standar kelas XII untuk SMK tiga tahun; asesmen PKL berbasis TP.
- Penilaian instruktur DUDI, laporan, dan presentasi menjadi bukti/instrumen asesmen, bukan tiga angka yang dirata-ratakan.
- Nilai PKL dicatat per TP dengan skala 0–100 dan deskripsi; Rapor PKL juga mencakup catatan dan kehadiran.
- Instruktur DUDI tidak memiliki akun pada MVP; guru pembimbing memasukkan informasi asesmen dari instruktur. Administrator boleh membantu input skor/deskripsi PKL, sedangkan guru pembimbing memvalidasi dan menyelesaikan penilaian; perubahan administrator tercatat dalam audit log.
- Rapor utama menampilkan satu nilai ringkasan PKL yang ditetapkan secara holistik oleh guru pembimbing tanpa perhitungan rata-rata otomatis; Rapor PKL tetap memuat skor dan deskripsi per TP.
- Satu siswa memiliki satu rangkaian/periode PKL dengan satu atau beberapa penempatan. Beberapa penempatan siswa yang sama berlangsung berurutan dan tidak tumpang tindih pada MVP; satu tempat dapat menampung beberapa siswa. Satu guru pembimbing internal yang sama bertanggung jawab atas seluruh penempatan siswa tersebut.
- Bukti asesmen dicatat dengan konteks penempatan dan TP yang relevan; guru pembimbing menetapkan satu skor dan deskripsi final untuk setiap TP berdasarkan keseluruhan bukti dari semua penempatan.
- Kehadiran dicatat per penempatan dan direkap untuk keseluruhan periode PKL.
- Penerbitan rapor dapat dilakukan administrator dan wali kelas sesuai cakupan.
- KHS sementara dikeluarkan dari MVP.
- Kokurikuler memiliki satu koordinator penanggung jawab dan dapat memiliki beberapa fasilitator; koordinator memeriksa/menggabungkan hasil.
- Wizard konfigurasi awal termasuk MVP dan dapat dihentikan/dilanjutkan kembali.

## Keputusan/rekomendasi yang ditutup dengan catatan

| ID | Hasil | Catatan |
|---|---|---|
| OQ-001 | Ditutup | Jika STS aktif, formula memakai RTP, STS, dan SAS. Jika STS tidak aktif, formula hanya RTP dan SAS. Sumber STS dapat berupa rata-rata TP atau input manual; penggunaan bersama RTP merupakan kebijakan rancangan yang diterima. |
| OQ-008 | Ditutup dan keputusan lama digantikan | Nilai DUDI, laporan, dan presentasi bukan tiga komponen nilai akhir yang wajib dihitung rata-rata. Ketiganya merupakan instrumen/bukti asesmen akhir untuk menilai ketercapaian TP berdasarkan keseluruhan bukti. |
| OQ-009 | Ditutup | Penilaian direkam pada tiap TP untuk setiap siswa dengan skor 0–100 dan deskripsi ketercapaian. Nilai per TP ditetapkan berdasarkan bukti asesmen awal, proses, dan akhir; tidak dihitung otomatis dari rata-rata tiga instrumen. |
| OQ-010 | Ditutup | Satu koordinator bertanggung jawab pada kegiatan/kelompok; beberapa fasilitator dapat mencatat pengamatan/penilaian. Koordinator memeriksa, mengoreksi, menggabungkan, dan menyelesaikan deskripsi akhir. |
| OQ-012 | Ditutup | Satu siswa memiliki satu rangkaian/periode PKL dengan satu atau beberapa penempatan. Satu tempat dapat menampung beberapa siswa; kelompok 1–3 siswa merupakan pola umum, bukan batas aplikasi. Beberapa penempatan siswa yang sama berlangsung berurutan dan tidak tumpang tindih pada MVP. Bukti dicatat berdasarkan penempatan dan TP; guru menetapkan satu hasil akhir per TP. Kehadiran dicatat per penempatan dan direkap untuk seluruh periode. Setiap siswa memiliki satu guru pembimbing internal yang sama pada seluruh penempatan dalam periode tersebut. |
| OQ-017 | Ditutup | Hanya satu semester berstatus Aktif pada satu waktu; semester berikutnya dapat disiapkan sebelum diaktifkan. |
| OQ-019 | Ditutup sebagai rekomendasi | Disarankan backup harian otomatis bila server mendukung, serta backup manual kapan saja dan sebelum pembaruan/perubahan besar. Bukan jadwal wajib untuk setiap sekolah. |
| OQ-020 | Ditutup sebagai rekomendasi | Disarankan satu salinan di luar server, enkripsi, pemeriksaan integritas, dan uji restore berkala. Retensi awal 7 harian, 4 mingguan, 3 bulanan hanya titik awal yang dapat disesuaikan. |
| OQ-026 | Ditutup | Wizard konfigurasi awal disetujui sebagai kebutuhan MVP; proses dapat dihentikan dan dilanjutkan kembali. |
| OQ-027 | Ditutup | Rapor utama menampilkan satu nilai ringkasan PKL (0–100) dan deskripsi singkat yang ditetapkan secara holistik oleh guru pembimbing berdasarkan capaian TP serta bukti asesmen. Tidak ada rata-rata otomatis TP atau instrumen. Rapor PKL terperinci tetap menampilkan nilai/deskripsi per TP. Ini kebijakan rancangan produk/sekolah, bukan formula nasional. |
| OQ-028 | Ditutup | Administrator boleh membantu input skor/deskripsi PKL. Guru pembimbing tetap bertanggung jawab atas pemeriksaan bukti, pertimbangan pedagogis, validasi akhir, dan penyelesaian penilaian. Perubahan administrator wajib tercatat dalam audit log; koreksi setelah final melalui prosedur revisi. |

## Catatan acuan untuk keputusan PKL

Panduan PKL Edisi Revisi 2024 memperbolehkan pelaksanaan PKL di lebih dari satu tempat untuk memenuhi lingkup kompetensi. Keputusan produk OQ-012 menetapkan satu periode PKL per siswa dengan beberapa penempatan yang dapat dikelola berurutan; implementasi teknis dan rincian antarmuka dibahas pada tahap desain berikutnya.
