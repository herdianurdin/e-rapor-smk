# DOC-001 — Penyelarasan Dokumentasi Hasil Audit

- **Prioritas:** P1
- **Status:** Done (remediasi dokumentasi)
- **Jenis:** Documentation
- **Dependensi:** —

## Latar belakang

Audit DISC-009 menemukan beberapa dokumen yang belum mengikuti keputusan produk terbaru atau belum tersambung dengan pertanyaan terbuka dan backlog yang tepat.

## Tujuan

Menghilangkan kontradiksi yang dapat menyebabkan kebutuhan produk ditafsirkan berbeda saat spesifikasi teknis disusun.

## Cakupan

- Mengganti model dashboard PKL tiga komponen dengan progres penempatan, bukti asesmen per TP, status final TP, dan kehadiran.
- Menyelaraskan hak akses koordinator/fasilitator kokurikuler dengan keputusan CO-005/OQ-010.
- Menyelaraskan isi Rapor PKL dengan model beberapa penempatan dan satu pembimbing internal per siswa.
- Menjaga cakupan titimangsa tetap terbuka sesuai OQ-014.
- Menambahkan pertanyaan tentang komponen nilai yang belum lengkap dan pemilihan TP untuk deskripsi otomatis.
- Memetakan ketentuan Kepmendikdasmen 177/2026 dan rujukan Permendikbudristek 21/2022 ke dokumen transkrip/SKL tanpa mengarang formula agregasi.
- Mencatat ketentuan foto transkrip yang opsional, jadwal penyerahan transkrip, salinan digital saat tanda tangan elektronik tersertifikasi digunakan, penanganan kekosongan jabatan kepala sekolah definitif, dan penandatangan SKL untuk sekolah berstatus Tidak Terakreditasi.
- Memperjelas bahwa penyerahan dokumen adalah prosedur satuan pendidikan, bukan asumsi adanya portal siswa atau distribusi otomatis aplikasi.
- Menyelaraskan prioritas OQ-029/OQ-030 dengan dependensinya pada DISC-002 dan memperjelas OQ-006 mengenai nilai per mapel serta rata-rata transkrip/SKL.
- Menyelaraskan status dan dependensi DISC-002, DISC-007, OPS-001, DATA-001, DOC-001, serta semantik dependensi penyelesaian DISC-009.

## Di luar cakupan

- Perubahan implementasi aplikasi.
- Pemilihan database, framework, API, atau arsitektur.
- Penetapan kebijakan sekolah yang masih memerlukan persetujuan pemilik produk.

## Kriteria penerimaan

- [x] Tidak ada dashboard PKL yang menggambarkan DUDI, laporan, dan presentasi sebagai tiga nilai akhir.
- [x] Hak koordinator/fasilitator kokurikuler konsisten di seluruh dokumen.
- [x] Rapor PKL menggambarkan seluruh penempatan, satu guru pembimbing internal per siswa, hasil akhir per TP, dan kehadiran.
- [x] OQ-014 tetap menjadi sumber kebenaran untuk cakupan titimangsa.
- [x] OQ-029 dan OQ-030 tercatat dan menjadi dependensi DISC-002.
- [x] Aturan transkrip Kepmendikdasmen 177/2026 dan rujukan Permendikbudristek 21/2022 dicantumkan; formula nilai lintas semester dan rata-rata tidak diasumsikan.
- [x] Ketentuan foto opsional, penyerahan sesuai jadwal, salinan digital untuk tanda tangan elektronik tersertifikasi, penanganan kepala sekolah definitif yang kosong, dan pengecualian penandatangan SKL untuk satuan pendidikan Tidak Terakreditasi terdokumentasi secara tepat.
- [x] Batas antara dukungan aplikasi dan prosedur manual satuan pendidikan jelas.
- [x] OQ-029/OQ-030 ditempatkan pada prioritas tinggi sesuai dampaknya pada DISC-002; OQ-006 mencakup rata-rata transkrip/SKL.
- [x] Status backlog utama konsisten dengan file detail, dan makna dependensi penyelesaian DISC-009 jelas.
- [x] README, manifest, dan daftar file selaras.
- [x] `git diff --check` dan pemeriksaan referensi silang lulus.

## Hasil verifikasi penutupan — 15 Desember 2026

- `git diff --check` lulus tanpa trailing whitespace. Peringatan LF/CRLF dari konfigurasi Git Windows bersifat informasional.
- Pencarian frasa model lama PKL hanya menemukan catatan keputusan historis OQ-008 dan penegasan dashboard bahwa instrumen DUDI/laporan/presentasi bukan tiga nilai akhir.
- Pemindaian referensi OQ pada seluruh file Markdown: 30 OQ terdaftar dan 0 referensi ke OQ yang tidak dikenal.
- Validasi manifest: 46 file terdaftar, 0 file hilang, dan 0 entri duplikat.
- `BACKLOG.md` dan detail DOC-001 sinkron; struktur tabel P0 telah diperiksa setelah hotfix.
- Versi README dan manifest telah diselaraskan pada 0.2.7. File review sementara telah dipindahkan keluar dari repository.

Penutupan ini hanya mencakup remediasi konsistensi dokumentasi. Tidak menyatakan DISC-009 selesai, tidak menutup OQ yang masih terbuka, dan tidak berarti desain teknis atau implementasi aplikasi telah dimulai.

## Verifikasi

- Cari istilah lama terkait "tiga komponen nilai akhir" di seluruh Markdown.
- Cocokkan OQ dalam setiap dokumen modul dengan `docs/OPEN-QUESTIONS.md`.
- Periksa status/dependensi di `backlog/BACKLOG.md` dan item detail.
- Validasi `PACKAGE-MANIFEST.json` sebagai JSON dan cocokkan `file_count`.

## Catatan

Status `Done (remediasi dokumentasi)` berarti seluruh kriteria DOC-001 telah diverifikasi pada repository lokal berdasarkan pemeriksaan yang dicatat di atas. Status ini tidak menutup DISC-009 atau menyatakan baseline kebutuhan telah disetujui untuk masuk ke desain sistem. Commit lokal tetap dilakukan oleh pemilik repository setelah meninjau overlay penutupan.
