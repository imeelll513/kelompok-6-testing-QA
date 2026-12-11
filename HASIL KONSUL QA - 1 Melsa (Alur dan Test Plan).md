# Hasil Konsultasi QA — Bagian 1: Alur Pengujian dan Test Plan

**Anggota:** Melsa Sentia Asta (imeelll513)
**Sumber:** review praktisi QA atas dokumen *Alur & Metode Pengujian QA (Web SKY HOUSE)*, 11 Desember 2026
**Web target:** https://apartemen.free.nf

## Ringkasan

Reviewer menyatakan alur pengujian kami sudah mengikuti siklus STLC dan menyetujui kesimpulan bahwa web live **belum siap rilis**. Yang perlu dilengkapi di test plan: entry dan exit criteria, keterangan API testing sebagai N/A, batasan lingkungan uji, dan tahap retest di web live.

## Masukan reviewer

| No | Pertanyaan | Jawaban | Masukan |
| --- | --- | --- | --- |
| 1 | Apakah urutan kerja dari Test Plan sampai Test Report sudah pas dengan alur QA di dunia kerja? | Ya, dengan catatan | Urutan sudah mengikuti STLC, tetapi entry dan exit criteria tiap tahap belum tertulis. Tahap retest di web live setelah perbaikan diunggah juga belum ada. |
| 3 | Apakah wajar API testing dicatat "tidak berlaku"? | Ya | Wajar, asal ditulis "N/A" beserta alasannya di bagian *out of scope* test plan. Pemeriksaan deep link wa.me lebih tepat diberi label *integration test ke layanan pihak ketiga*. |
| 2e | (Batasan lingkungan) | — | Hosting gratis memakai cookie challenge (parameter `?i=1`). Alat yang tidak menjalankan JavaScript (crawler, pengambil pratinjau tautan) hanya menerima halaman verifikasi. Catat sebagai batasan lingkungan uji. |
| 5b | (Kebiasaan QA) | — | Status "Fixed" baru berlaku setelah diverifikasi di lingkungan target. Lulus di salinan uji belum berarti lulus di production. |

Catatan reviewer saat mengecek web live: header `Last-Modified` halaman masih 29 November 2026 dan typo "Facilites" masih tampil, jadi web live memang masih versi asli.

Hasil cek reviewer untuk deep link WhatsApp: nomor 6285779879785 sama dengan nomor kontak 0857-7987-9785, teks pesan ter-encode dengan benar, dan kedua tautan WhatsApp memakai `rel="noopener noreferrer"`.

## Penilaian akhir reviewer

Kesimpulan "belum siap rilis" disetujui. Sebelum rilis, minimal Bug 1 (waktu muat), Bug 2 (alt teks), R-01 (cache HTML 30 hari), dan R-03 (lang, meta description, favicon) harus ditutup. Setelah itu perbaikan diunggah, dan regression dijalankan ulang langsung di web live serta di dua browser selain Chrome. Cara pengujian dinilai sudah matang untuk web statis. Yang paling perlu dibenahi adalah format laporan bug dan verifikasi di lingkungan production.

## Tindak lanjut

- [ ] Tambahkan entry criteria di test plan, misalnya build sudah terpasang di lingkungan uji.
- [ ] Tambahkan exit criteria, misalnya 0 bug Major terbuka dan regression lulus 100% di web live.
- [ ] Tulis API testing sebagai "N/A" beserta alasannya di bagian *out of scope*.
- [ ] Ubah label pemeriksaan wa.me menjadi *integration test ke layanan pihak ketiga*.
- [ ] Catat cookie challenge hosting (`?i=1`) sebagai batasan lingkungan uji.
- [ ] Tambahkan tahap retest di web live setelah perbaikan diunggah ke hosting.
