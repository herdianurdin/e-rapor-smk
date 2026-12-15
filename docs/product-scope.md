# Cakupan Produk Awal

**Status:** rancangan cakupan MVP
**Versi dokumen:** 0.2.5
**Pembaruan:** 15 Desember 2026

## 1. Dalam cakupan MVP

### A. Fondasi sekolah dan periode
- Identitas sekolah dan pengaturan dokumen.
- Tahun ajaran, semester ganjil/genap, dan status Persiapan/Aktif/Ditutup.
- Maksimal satu semester Aktif dalam satu waktu.
- Data guru, siswa, program/konsentrasi, rombel, keanggotaan rombel, mata pelajaran, dan penugasan.
- Input manual serta impor Excel data master/penempatan dengan validasi, pratinjau, dan konfirmasi.
- Akun Administrator dan Guru; satu guru dapat memiliki banyak penugasan.
- Wizard konfigurasi awal saat instalasi: dapat dihentikan dan dilanjutkan kembali.

### B. Penilaian intrakurikuler
- CP sebagai referensi nasional yang relevan.
- ATP/TP dikelola masing-masing guru per penugasan mapel/rombel.
- KKTP/kriteria ketercapaian dikelola sesuai kebutuhan pembelajaran.
- Nilai TP, STS opsional, SAS, formula nilai rapor, dan deskripsi yang dapat diedit.
- Pengisian nilai menggunakan tabel seperti spreadsheet, navigasi keyboard, salin-tempel Excel dengan validasi, dan penyimpanan yang jelas.
- Ambang nilai internal semester 1–6 sebagai indikator, bukan keputusan otomatis.

### C. Modul laporan dan kegiatan
- Rapor intrakurikuler, kokurikuler, ekstrakurikuler, kehadiran, dan catatan wali kelas.
- Preview, pengecekan kelengkapan, dan penerbitan rapor oleh administrator/wali kelas sesuai cakupan akses.
- Riwayat versi untuk penerbitan dan koreksi rapor.
- PDF per siswa; PDF gabungan per kelas masih perlu keputusan final.
- Ekstrakurikuler dengan predikat dan deskripsi.
- Kokurikuler dengan delapan dimensi profil lulusan dan satu deskripsi gabungan per siswa per semester.
- PKL sebagai mata pelajaran dengan satu rangkaian/periode per siswa dan satu atau beberapa penempatan; satu tempat dapat menampung beberapa siswa.
- Penempatan PKL mencatat tempat, tanggal, pekerjaan/proyek, instruktur DUDI, guru pembimbing, dan siswa peserta. Beberapa penempatan siswa yang sama berjalan berurutan dan tidak tumpang tindih pada MVP. Setiap siswa hanya memiliki satu guru pembimbing internal yang sama untuk seluruh periode dan semua penempatannya.
- Bukti asesmen dicatat dengan konteks tempat penempatan dan TP yang relevan. Guru menetapkan satu skor akhir 0–100 dan deskripsi untuk setiap TP berdasarkan keseluruhan bukti dari semua penempatan; tidak ada rata-rata otomatis antar-tempat atau instrumen.
- Rapor PKL terperinci menampilkan seluruh penempatan secara berurutan, hasil akhir per TP, catatan pembimbing/instruktur, serta rekap kehadiran per penempatan dan total periode.
- Rapor semester utama menampilkan satu nilai ringkas PKL yang ditetapkan secara holistik oleh guru pembimbing, bukan hasil rata-rata otomatis.
- Administrator boleh membantu input skor/deskripsi PKL, tetapi guru pembimbing bertanggung jawab memeriksa bukti dan melakukan validasi akhir. Perubahan administrator dicatat pada audit log.

### D. Akhir tahun dan kelulusan
- Indikator kenaikan kelas dan keputusan sekolah.
- Penetapan kelulusan kelas XII oleh sekolah.
- SKL dan transkrip mengikuti pedoman resmi; transkrip mencantumkan daftar mata pelajaran sesuai kurikulum dan nilai tiap mapel pada skala 0–100 dengan pembulatan dua desimal.
- Prapengisian data transkrip dari riwayat nilai dan pelengkapan manual dengan jejak sumber.
- Data alumni dan riwayat akademik.

### E. Operasional dan akses
- Dashboard berbasis peran dan pekerjaan.
- Visualisasi progres/kelengkapan dan tabel pemeriksaan.
- Notifikasi di dalam aplikasi; tidak ada integrasi WhatsApp/email/SMS pada MVP.
- Audit log aktivitas penting.
- Backup dan restore dengan rekomendasi operasional yang dapat disesuaikan sekolah.
- Akses LAN dan online melalui hosting/VPS; Cloudflare Tunnel menjadi opsi deployment tambahan.
- Antarmuka Clean Minimal + Soft & Friendly, responsif, dengan WCAG 2.2 AA sebagai target aksesibilitas.

## 2. Di luar MVP atau belum diputuskan

- Integrasi dan sinkronisasi Dapodik.
- Impor nilai rapor historis dari Excel. (Salin-tempel Excel saat input nilai tetap didukung.)
- Portal orang tua atau siswa.
- Portal instruktur DUDI/perusahaan.
- Pelacakan GPS PKL dan jurnal digital kompleks oleh siswa.
- Pengelolaan kerja sama industri secara menyeluruh.
- Skill Passport dan UKK terintegrasi; perlu peninjauan lanjutan.
- Sistem penerbitan ijazah nasional.
- KHS sementara.
- Portal alumni dan tracer study.
- Otomasi keputusan naik kelas/kelulusan.
- MFA dan Single Sign-On.
- Integrasi notifikasi eksternal.
- Arsitektur, pilihan teknologi, database, API, dan skills/instruksi AI agent.

## 3. Batas tanggung jawab aplikasi

Aplikasi membantu pencatatan, pemeriksaan, pengolahan, dan penerbitan dokumen internal. Aplikasi tidak menentukan sendiri kenaikan kelas atau kelulusan, tidak menerbitkan ijazah nasional, dan tidak menggantikan kewajiban pelaporan sekolah melalui sistem pemerintah yang berlaku.

## 4. Prinsip perubahan cakupan

Penambahan fitur harus didahului alasan kebutuhan, pemeriksaan regulasi, analisis dampak, prioritas, serta pembaruan dokumen dan backlog sebelum implementasi. Rancangan teknis tidak boleh diputuskan sebelum kebutuhan produk selesai dan disetujui.
