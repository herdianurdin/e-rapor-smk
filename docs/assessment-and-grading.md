# Penilaian dan Pengolahan Nilai

## 1. Prinsip

Aplikasi mendukung kebijakan penilaian sekolah dengan memperhatikan Kurikulum Merdeka, panduan asesmen yang berlaku, dan KSP masing-masing sekolah.

Asesmen formatif dan sumatif harus dibedakan. Asesmen formatif memberi umpan balik dan memantau perkembangan. Hasil rapor ditetapkan melalui kebijakan pengolahan hasil asesmen sumatif sekolah.

## 2. Alur nilai mata pelajaran

1. Guru memilih penugasan mapel dan kelas.
2. Guru membuat TP untuk penugasan tersebut.
3. Guru memasukkan nilai berdasarkan TP untuk setiap siswa.
4. Sistem menghitung rata-rata nilai TP (RTP).
5. Jika STS digunakan, guru mengisi STS secara manual atau menggunakan sumber rata-rata TP sesuai konfigurasi sekolah.
6. Guru mengisi SAS.
7. Sistem menghitung nilai rapor berdasarkan formula semester.
8. Sistem membuat draf deskripsi capaian berdasarkan TP/capaian yang relevan.
9. Guru memeriksa dan dapat mengedit deskripsi.
10. Guru menyelesaikan penilaian kelas/penugasan.

## 3. Kepemilikan TP

TP mata pelajaran dikelola masing-masing guru sesuai penugasan. Guru yang mengajar mapel sama di rombel berbeda boleh memiliki TP berbeda. TP PKL merupakan pengecualian: referensinya dikelola administrator berdasarkan CP/elemen dan penyusunan sekolah bersama dunia kerja.

## 4. STS dan SAS

- STS bersifat opsional sesuai kebijakan sekolah pada semester tersebut.
- Sumber nilai STS dapat berasal dari rata-rata TP atau input manual guru.
- SAS diisi oleh guru.
- Komponen yang tidak digunakan tidak dihitung sebagai nol dan tidak masuk formula.
- Data komponen yang masih kosong berstatus belum dinilai/belum lengkap.

## 5. Formula nilai rapor

Administrator memilih satu metode yang berlaku seragam untuk seluruh mata pelajaran pada semester yang sama.

### Jika STS digunakan

Komponen aktif adalah RTP, STS, dan SAS.

Rata-rata sederhana:

`NR = (RTP + STS + SAS) / 3`

Metode persentase:

`NR = (RTP × bRTP) + (STS × bSTS) + (SAS × bSAS)`

Jumlah bobot komponen aktif harus 100%.

### Jika STS tidak digunakan

Komponen aktif adalah RTP dan SAS.

Rata-rata sederhana:

`NR = (RTP + SAS) / 2`

Metode persentase:

`NR = (RTP × bRTP) + (SAS × bSAS)`

Jumlah bobot komponen aktif harus 100%.

**Keputusan:** jika STS digunakan, ketiga komponen tetap dihitung sesuai formula yang dipilih, termasuk ketika sumber STS berasal dari rata-rata TP. Sekolah menerima perilaku tersebut sebagai kebijakan pengolahan nilai yang dirancang. Tidak ada STS berarti formula hanya memakai RTP dan SAS. Contoh bobot bukan ketentuan regulasi dan belum menjadi nilai default final.

## 6. Pengisian nilai berbasis tabel

Pengisian nilai dilakukan melalui tabel seperti spreadsheet agar guru dapat memproses satu rombel secara efisien.

Kebutuhan interaksi:
- pengisian banyak siswa pada satu tampilan;
- perpindahan sel menggunakan keyboard;
- salin-tempel rentang sel dari Excel;
- validasi nilai pada rentang 0–100;
- sel kosong tetap berarti belum dinilai, bukan nol;
- data yang ditempelkan diperiksa melalui pratinjau/validasi sebelum diterapkan;
- perubahan yang belum disimpan terlihat jelas;
- tersedia tindakan Simpan dan peringatan sebelum meninggalkan halaman saat ada perubahan belum tersimpan.

Kemampuan salin-tempel dari Excel pada tabel penilaian **bukan** fitur impor nilai historis. Impor Excel untuk data awal dibatasi pada data master dan penempatan; lihat `data-management-and-import.md`.

## 7. Konfigurasi formula

- Formula diatur administrator.
- Formula yang sama berlaku untuk semua mapel pada semester itu.
- Konfigurasi menjadi bagian dari periode akademik.
- Formula periode berikutnya dapat berbeda.
- Perubahan setelah rapor terbit tidak boleh mengubah arsip lama tanpa proses koreksi dan riwayat.
- Nilai kosong/tidak lengkap tidak otomatis diubah menjadi nol.

## 8. Deskripsi capaian

Deskripsi dibuat sistem dari TP/capaian yang relevan dan disajikan sebagai kalimat yang dapat dibaca. Guru wajib memeriksa konteks dan dapat mengedit hasilnya sebelum penilaian diselesaikan. Sistem tidak boleh membuat klaim capaian yang tidak didukung data.

## 9. Ambang nilai internal semester 1–6

Administrator mengatur satu nilai ambang internal sekolah untuk masing-masing semester 1–6. Nilai dapat berbeda antarsemester dan digunakan sebagai indikator pemeriksaan lintas mata pelajaran.

| Semester | Tingkat | Periode |
|---:|---|---|
| 1 | X | Ganjil |
| 2 | X | Genap |
| 3 | XI | Ganjil |
| 4 | XI | Genap |
| 5 | XII | Ganjil |
| 6 | XII | Genap |

Administrator juga dapat menentukan jumlah mapel di bawah ambang yang memicu indikator perhatian, misalnya tiga mapel. Indikator tersebut hanya membantu rapat kenaikan kelas/kelulusan dan tidak memutuskan hasil secara otomatis.

**Terminologi:** meskipun pengguna mungkin menyebutnya KKM, dokumentasi menggunakan istilah **ambang nilai internal sekolah**. Ambang angka bukan KKM nasional Kurikulum Merdeka dan bukan pengganti KKTP per TP.

## 10. Hal yang masih terbuka

- **OQ-002:** aturan pembulatan dan presisi nilai akhir serta presisi penyimpanan.
- **OQ-029:** perilaku nilai rapor ketika satu atau lebih komponen aktif RTP, STS, atau SAS belum memiliki nilai, termasuk syarat status lengkap dan finalisasi.
- **OQ-030:** kriteria pemilihan TP/capaian untuk membentuk deskripsi otomatis, termasuk kondisi beberapa TP memiliki capaian berbeda.
- **OQ-003:** apakah ambang internal diterapkan pada seluruh mapel atau ada pengecualian yang dibutuhkan sekolah.
