# GOV-001 — Penyelarasan Visibilitas Repository dan Lisensi

- **Prioritas:** P1
- **Status:** Blocked
- **Jenis:** Governance / Repository
- **Dependensi:** Tindakan manual pemilik repository

## Latar belakang

Audit metadata GitHub pada 15 Desember 2026 menunjukkan repository `herdianurdin/e-rapor-smk` masih berstatus Public. LICENSE bagian 7 menyatakan repository harus tetap Private selama persyaratan izin tertulis dipertahankan. LICENSE juga masih berisi placeholder `[NAMA PEMEGANG HAK CIPTA]`.

## Tujuan

Menyelaraskan visibilitas repository dan identitas pemegang hak cipta dengan kebijakan yang tertulis.

## Tindakan yang diperlukan

1. Pemilik repository memutuskan dan mengubah visibilitas GitHub menjadi Private bila persyaratan izin tertulis tetap dipertahankan.
2. Pemilik hak cipta mengganti placeholder dengan nama yang benar.
3. Tinjau LICENSE secara hukum sebelum dipakai sebagai instrumen final.
4. Periksa ulang metadata repository setelah perubahan.

## Batasan

Perubahan visibilitas dan pengisian nama pemegang hak cipta membutuhkan tindakan/keputusan pemilik. Item ini tidak boleh ditutup berdasarkan perubahan dokumentasi saja.

## Kriteria penerimaan

- [ ] Repository GitHub berstatus Private.
- [ ] Placeholder pemegang hak cipta sudah diganti setelah nama dikonfirmasi.
- [ ] LICENSE dan README konsisten.
- [ ] Status remote diverifikasi setelah tindakan dilakukan.

## Risiko bila ditunda

Materi proyek tetap dapat diakses publik meskipun ketentuan lisensi meminta repository Private. Repository publik juga memberi pengguna GitHub hak tertentu untuk melihat dan melakukan fork melalui layanan GitHub.
