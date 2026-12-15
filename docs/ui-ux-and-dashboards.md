# UI/UX, Dashboard, dan Visualisasi

**Status:** arah visual dan kebutuhan interaksi MVP disepakati; detail komponen akan dirinci pada tahap desain UI.

## 1. Arah visual

Gaya utama: **Clean Minimal dengan sentuhan Soft & Friendly**.

Tujuan desain adalah membuat data akademik mudah dibaca, pekerjaan mudah ditemukan, dan kesalahan input mudah dikenali. Antarmuka tidak boleh mengorbankan fungsi hanya demi dekorasi.

Arahan visual:
- latar dan permukaan dominan netral/terang;
- warna utama bernuansa biru/navy yang tenang;
- warna status digunakan konsisten: hijau untuk selesai, kuning/amber untuk perhatian, merah untuk masalah;
- kartu sederhana, batas halus, radius secukupnya, dan ruang antarbagian yang cukup;
- tipografi sans-serif yang jelas dan ukuran teks nyaman dibaca;
- animasi seperlunya untuk umpan balik interaksi;
- satu sistem komponen konsisten di seluruh modul.

Kode warna, font, skala spacing, ukuran komponen, dan token desain belum dikunci.

## 2. Prinsip pengalaman pengguna

- Dashboard berbasis peran dan pekerjaan, bukan statistik dekoratif.
- Prioritaskan tindakan yang perlu diselesaikan dan informasi yang memengaruhi pekerjaan berikutnya.
- Informasi rinci yang dapat ditelusuri lebih tepat ditampilkan dalam tabel.
- Sediakan pencarian, filter, pengurutan, pagination, dan indikator status pada daftar panjang.
- Grafik harus memiliki judul, label, satuan, dan konteks yang jelas.
- Status tidak boleh dibedakan hanya menggunakan warna; sertakan teks atau simbol.
- Tampilan responsif untuk desktop, tablet, dan ponsel. Desktop menjadi target utama pekerjaan massal; pemeriksaan dan tugas penting tetap nyaman di ponsel.

## 3. Dashboard administrator

Rekomendasi visualisasi dan ringkasan:
- kartu jumlah siswa, guru, rombel, dan mapel;
- progres penyelesaian rapor per rombel menggunakan batang progres;
- matriks kelengkapan mapel × rombel;
- ringkasan data master/penugasan yang belum lengkap;
- status penerbitan rapor;
- ringkasan notifikasi dan aktivitas penting terbaru.

Dashboard tidak perlu menampilkan seluruh data rinci. Setiap indikator idealnya dapat dibuka ke daftar data yang menjadi sumbernya.

## 4. Dashboard guru mata pelajaran

- daftar penugasan mapel dan rombel;
- progres pengisian TP, STS, dan SAS;
- jumlah siswa dengan nilai yang belum terisi per komponen;
- distribusi nilai sebagai alat tinjauan sebaran dan anomali, bukan pemeringkatan guru;
- tautan ke tabel penilaian yang memerlukan tindakan.

## 5. Dashboard wali kelas

- matriks kelengkapan rapor per siswa dan per komponen;
- status nilai dari setiap mapel;
- kelengkapan kehadiran, kokurikuler, ekstrakurikuler, catatan wali kelas, dan halaman rapor;
- daftar siswa/komponen yang masih perlu dilengkapi;
- status preview dan penerbitan rapor.

## 6. Dashboard tugas tambahan

Pembina ekstrakurikuler melihat progres kelengkapan predikat dan deskripsi peserta. Koordinator kokurikuler melihat progres kelompok, kegiatan, dimensi profil lulusan, serta masukan fasilitator yang belum diperiksa. Fasilitator melihat kegiatan dan peserta yang ditugaskan serta status pengiriman pengamatan/penilaiannya. Pembimbing PKL melihat progres penempatan, bukti asesmen per TP, status finalisasi tiap TP, serta kehadiran per penempatan dan total periode.

## 7. Visualisasi lintas modul

| Modul | Visualisasi yang berguna | Tampilan detail utama |
|---|---|---|
| Data sekolah | Ringkasan jumlah dan status kelengkapan | Tabel master |
| Impor Excel | Berhasil, diperbarui, dilewati, gagal | Tabel baris bermasalah |
| Penilaian mapel | Progres komponen dan distribusi nilai | Tabel siswa × komponen |
| Wali kelas | Matriks kelengkapan rapor | Tabel siswa × bagian rapor |
| Ekstrakurikuler | Progres peserta yang sudah dinilai | Daftar peserta dan hasil |
| Kokurikuler | Progres asesmen per kelompok/dimensi | Tabel kelompok dan catatan |
| PKL | Progres penempatan dan kelengkapan bukti asesmen per TP | Daftar siswa, penempatan, bukti per TP, hasil final, dan kehadiran |
| Kenaikan kelas | Indikator jumlah mapel di bawah ambang | Daftar siswa untuk rapat; bukan keputusan otomatis |
| Penerbitan rapor | Siap, terbit, perlu koreksi | Daftar versi rapor |

Dashboard PKL tidak membandingkan nilai DUDI, laporan, dan presentasi sebagai tiga komponen nilai akhir. Ketiganya merupakan jenis bukti/instrumen yang dapat ditelusuri untuk menilai ketercapaian TP.

Data kehadiran MVP adalah rekap total sakit/izin/alpa per semester; karena itu jangan membuat grafik tren harian/bulanan yang tidak didukung data.

## 8. Pengisian nilai seperti spreadsheet

Tabel penilaian mendukung input banyak siswa, navigasi keyboard antarsel, dan salin-tempel rentang dari Excel. Nilai divalidasi 0–100. Sel kosong tetap berarti belum dinilai.

Saat menempelkan data dari Excel, aplikasi perlu memeriksa ukuran rentang, posisi kolom/baris, identitas siswa, dan validitas nilai. Tampilkan pratinjau/hasil validasi sebelum menerapkan perubahan. Tampilkan indikator perubahan belum tersimpan, tombol Simpan, serta peringatan sebelum meninggalkan halaman jika masih ada perubahan.

## 9. Aksesibilitas

WCAG 2.2 Level AA menjadi **sasaran desain dan pengujian**, bukan klaim bahwa aplikasi telah tersertifikasi atau memenuhi seluruh kriteria. Perhatian minimal:
- kontras teks dan kontrol yang memadai;
- status tidak mengandalkan warna saja;
- kontrol dapat digunakan dengan keyboard;
- fokus keyboard terlihat;
- label dan pesan kesalahan jelas;
- ukuran teks dapat diperbesar tanpa merusak tata letak;
- area sentuh nyaman, khususnya pada perangkat mobile.

## 10. Notifikasi

MVP menggunakan notifikasi di dalam aplikasi dan ringkasan tugas pada dashboard. Integrasi WhatsApp, email, SMS, dan notifikasi eksternal tidak termasuk MVP. Notifikasi mengarahkan pengguna ke pekerjaan yang masih perlu diselesaikan.
