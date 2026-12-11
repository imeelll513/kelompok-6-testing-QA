# Hasil Konsultasi QA — Bagian 2: Laporan Bug

**Anggota:** Muhamad Reza Nur Ihsan
**Sumber:** review praktisi QA atas dokumen *Alur & Metode Pengujian QA (Web SKY HOUSE)*, 11 Desember 2026
**Web target:** https://apartemen.free.nf

## Ringkasan

Reviewer menilai bukti per run (screenshot, log, junit.xml, report HTML) sudah setara praktik kantor. Yang perlu dilengkapi adalah format laporan bug: ID, langkah reproduksi, expected/actual result, environment, status, serta pemisahan severity dan priority.

## Masukan reviewer (pertanyaan 4 dan 5a)

| No | Masukan |
| --- | --- |
| 4a | Pisahkan **severity** (dampak teknis) dan **priority** (urutan perbaikan). Contoh: Bug 2 (alt teks) severity Minor, tetapi priority bisa naik jika klien mensyaratkan aksesibilitas. |
| 4b | Beri tiap bug ID (misalnya SKY-001), langkah reproduksi, expected result, actual result, environment (browser, versi, resolusi, jaringan), dan status (Open, Fixed, Verified). |
| 4c | Cek ulang angka Bug 5. Reviewer mengunduh `hotel3.jpg` dari web live dan ukurannya 407.539 byte (sekitar 408 KB atau 398 KiB), sedangkan laporan menulis 351 KB. |
| 4d | Untuk Bug 1, sertakan LCP selain event load, karena LCP lebih dekat dengan yang dirasakan pengunjung. |
| 5a | Simpan bug di tracker (GitHub Issues sudah cukup) dan hubungkan tiap test case ke requirement lewat traceability matrix. |

## Hasil cek ulang Bug 5 (11 Desember 2026)

| File yang diperiksa | Ukuran | Keterangan |
| --- | --- | --- |
| `hotel3.jpg` dari zip source code yang diuji | 359.591 byte (351 KiB) | Sumber angka "351 KB" di laporan |
| `hotel3.jpg` di web live | 407.539 byte (398 KiB) | Sama dengan temuan reviewer; Last-Modified 29 November 2026 |

Kesimpulan: kedua angka benar untuk file masing-masing. File di hosting berbeda dengan source code yang kami terima. Bug 5 tetap berlaku karena keduanya di atas batas 300 KB. Laporan perlu menyebut file mana yang diukur dan memakai satuan yang konsisten (KiB = 1.024 byte, KB = 1.000 byte).

## Daftar bug dalam format yang disarankan

Status ditulis untuk web live, yang masih versi asli. Kolom priority diisi kelompok.

| ID | Judul | Severity | Priority | Status di web live | Test case |
| --- | --- | --- | --- | --- | --- |
| SKY-001 | Waktu muat 8.125 ms di Slow 4G (target ≤ 5.000 ms) | Major | | Open (fix lulus di salinan uji) | TC-P01 |
| SKY-002 | 5 gambar tanpa alt (4 carousel + ornamen SVG) | Minor | | Open (fix lulus di salinan uji) | TC-IC01 |
| SKY-003 | Tag `</div>` berlebih di baris 463 | Minor | | Open (fix lulus di salinan uji) | TC-R01 |
| SKY-004 | Gambar galeri berformat AVIF (`2.avif`) | Minor | | Open (fix lulus di salinan uji) | TC-C01 |
| SKY-005 | `hotel3.jpg` di atas 300 KB (zip 351 KiB, live 398 KiB) | Minor | | Open (fix lulus di salinan uji) | TC-P02 |
| SKY-006 | Typo menu "Facilites" | Trivial | | Open (fix lulus di salinan uji) | TC-IC02 |
| SKY-007 | Folder "room sky house" mengandung spasi | Trivial | | Open (fix lulus di salinan uji) | TC-FX01 |
| SKY-008 | Aturan CSS `#secondsection` ditulis dua kali | Trivial | | Open (fix lulus di salinan uji) | TC-M01 |

Contoh satu laporan bug lengkap:

- **ID:** SKY-006
- **Judul:** Typo label menu "Facilites"
- **Langkah reproduksi:** 1) Buka https://apartemen.free.nf di Chrome. 2) Lihat menu navigasi di bagian atas.
- **Expected result:** Menu tertulis "Facilities".
- **Actual result:** Menu tertulis "Facilites".
- **Environment:** Google Chrome, desktop 1280 px dan mobile 375 px, web live 11 Desember 2026
- **Severity / Priority:** Trivial / (diisi kelompok)
- **Status:** Open

## Tindak lanjut

- [ ] Pindahkan SKY-001 sampai SKY-008 ke GitHub Issues dengan format di atas.
- [ ] Tentukan priority tiap bug.
- [ ] Perbaiki angka Bug 5 di laporan: sebutkan file yang diukur dan satuannya.
- [ ] Tambahkan LCP ke laporan Bug 1 setelah pengukuran Lighthouse (bagian 3).
- [ ] Ubah status menjadi Fixed atau Verified hanya setelah perbaikan dicek di web live.
