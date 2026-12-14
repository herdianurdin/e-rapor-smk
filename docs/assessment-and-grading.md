# Penilaian dan Pengolahan Nilai

## 1. Prinsip

Aplikasi mendukung kebijakan penilaian sekolah dengan tetap memperhatikan Kurikulum Merdeka, Panduan Pembelajaran dan Asesmen, serta KSP masing-masing sekolah.

Asesmen formatif dan sumatif harus dibedakan. Asesmen formatif berfungsi memberi umpan balik dan memantau perkembangan. Hasil rapor ditetapkan melalui kebijakan pengolahan hasil asesmen sumatif sekolah. Jangan menganggap semua kegiatan harian otomatis menjadi komponen nilai rapor.

## 2. Alur nilai mata pelajaran

1. Guru memilih penugasan mapel dan kelas.
2. Guru membuat TP untuk penugasan tersebut.
3. Guru memasukkan nilai berdasarkan TP untuk setiap siswa.
4. Sistem menghitung rata-rata nilai TP.
5. Jika STS digunakan, guru mengisi STS secara manual atau memakai sumber rata-rata TP sesuai konfigurasi.
6. Guru mengisi SAS.
7. Sistem menghitung nilai rapor berdasarkan formula semester.
8. Sistem membuat draf deskripsi capaian berdasarkan TP/capaian yang relevan.
9. Guru memeriksa dan dapat mengedit deskripsi.
10. Guru menyelesaikan penilaian kelas/penugasan.

## 3. Kepemilikan TP

TP mata pelajaran dikelola oleh guru masing-masing. Contoh: Guru A mengajar Matematika X Farmasi dan Guru B mengajar Matematika X RPL; keduanya boleh memiliki TP berbeda. Tidak ada kewajiban menyamakan daftar TP antar-guru hanya karena nama mapelnya sama.

TP PKL merupakan pengecualian: referensi TP PKL dikelola administrator berdasarkan acuan CP/elemen dan penyusunan sekolah bersama dunia kerja.

## 4. STS dan SAS

- STS bersifat opsional sesuai kebijakan sekolah untuk semester tersebut.
- Sumber nilai STS dapat berasal dari perhitungan rata-rata TP atau input manual guru.
- SAS diisi oleh guru.
- Komponen yang tidak digunakan tidak dihitung sebagai nol dan tidak masuk formula.

## 5. Formula nilai rapor

Administrator memilih satu metode yang berlaku seragam untuk seluruh mata pelajaran pada semester yang sama.

### Jika STS digunakan

Komponen aktif:
- rata-rata TP (RTP);
- STS;
- SAS.

Metode rata-rata sederhana:

`NR = (RTP + STS + SAS) / 3`

Metode persentase:

`NR = (RTP × bRTP) + (STS × bSTS) + (SAS × bSAS)`

Jumlah bobot komponen aktif harus 100%.

### Jika STS tidak digunakan

Komponen aktif:
- rata-rata TP (RTP);
- SAS.

Metode rata-rata sederhana:

`NR = (RTP + SAS) / 2`

Metode persentase:

`NR = (RTP × bRTP) + (SAS × bSAS)`

Jumlah bobot komponen aktif harus 100%.

Bobot contoh seperti 40%/30%/30% atau 60%/40% bukan ketentuan regulasi dan bukan nilai default final sebelum dikonfirmasi.

### Catatan potensi tumpang tindih

Jika STS diambil dari rata-rata TP, RTP tetap merupakan komponen terpisah dalam formula sesuai keputusan yang dibahas. Sebelum implementasi, perlu dipastikan apakah sekolah memang menghendaki pengaruh kedua komponen tersebut atau menghendaki perlakuan lain agar tidak terjadi pembobotan ganda yang tidak disengaja.

## 6. Konfigurasi formula

- Formula diatur administrator.
- Formula yang sama berlaku untuk semua mapel pada semester itu.
- Konfigurasi disimpan sebagai bagian dari periode akademik.
- Formula periode berikutnya dapat berbeda.
- Perubahan setelah rapor diterbitkan tidak boleh mengubah arsip lama.
- Nilai kosong/tidak lengkap harus berstatus belum lengkap, bukan otomatis nol.

## 7. Deskripsi capaian

Deskripsi dibuat sistem dengan merangkai TP/capaian yang relevan menjadi satu atau beberapa kalimat yang dapat dibaca. Guru wajib memeriksa konteks dan dapat mengedit hasilnya sebelum diselesaikan.

Sistem tidak boleh membuat klaim capaian yang tidak didukung data. Mekanisme tepat memilih TP yang dikuasai/perlu ditingkatkan masih perlu ditetapkan.

## 8. Ambang nilai internal semester 1–6

Administrator dapat mengatur nilai ambang internal sekolah untuk setiap semester dalam jenjang tiga tahun:

| Semester | Tingkat | Periode |
|---:|---|---|
| 1 | X | Ganjil |
| 2 | X | Genap |
| 3 | XI | Ganjil |
| 4 | XI | Genap |
| 5 | XII | Ganjil |
| 6 | XII | Genap |

Ambang digunakan untuk analisis internal terhadap nilai rapor mata pelajaran. Nilai dapat berbeda tiap semester. Dalam rancangan yang dibahas, satu ambang semester menjadi acuan pemeriksaan lintas mata pelajaran.

**Terminologi:** pengguna mungkin menyebutnya KKM, tetapi dokumentasi aplikasi harus menggunakan istilah **ambang nilai internal sekolah**. Jangan menyatakan ambang angka tersebut sebagai KKM nasional Kurikulum Merdeka atau pengganti KKTP per TP.

Administrator juga dapat menentukan jumlah mata pelajaran di bawah ambang yang memicu indikator perhatian, misalnya tiga mapel. Indikator hanya membantu rapat kenaikan kelas/kelulusan, bukan memutuskan otomatis.

## 9. Hal yang belum diputuskan

- Aturan pembulatan dan presisi nilai.
- Penanganan siswa tanpa nilai pada salah satu komponen aktif.
- Apakah STS dari rata-rata TP tetap dimasukkan bersama RTP tanpa penyesuaian.
- Mekanisme pemilihan TP untuk deskripsi otomatis.
- Apakah nilai ambang internal diterapkan pada semua mapel atau dapat dikecualikan untuk mapel tertentu.
