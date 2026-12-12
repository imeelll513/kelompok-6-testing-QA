# Hasil Konsultasi QA — Bagian 3: Teknik Pengujian dan Performa

**Anggota:** mohfaisalramadhan26-creator
**Sumber:** review praktisi QA atas dokumen *Alur & Metode Pengujian QA (Web SKY HOUSE)*, 11 Desember 2026
**Web target:** https://apartemen.free.nf

## Ringkasan

Reviewer menilai pemilihan teknik sudah cocok untuk web statis (jawaban: **sebagian**). BVA dari breakpoint CSS dan skenario CDN gagal disebut sebagai hal yang jarang dipikirkan penguji pemula. Yang perlu dilengkapi: V(G) total white box, metrik Core Web Vitals, istilah smoke test beban, uji lintas browser, dan exploratory testing.

## Masukan reviewer (pertanyaan 2 dan 5d)

| No | Masukan |
| --- | --- |
| 2a | White box: selain V(G) = 2 per percabangan, tulis V(G) total untuk script burger menu dan daftar jalur independennya, supaya angka 4/4 jalur bisa ditelusuri pembaca. |
| 2b | Performance: angka Slow 4G berasal dari simulasi lab. Lengkapi dengan Lighthouse (LCP, CLS, TBT) karena metrik Core Web Vitals itulah yang biasa dipakai di industri. Uji 5 user × 4 request sebaiknya disebut **smoke test beban**, belum load test. |
| 2d | Cross-browser belum ada. Jalankan suite Playwright yang sama di Firefox dan WebKit (pengganti Safari), apalagi galeri memakai gambar AVIF. |
| 5d | Sisihkan 30 sampai 60 menit untuk exploratory testing tiap rilis. Sebagian besar temuan tambahan reviewer (R-01 sampai R-07) didapat lewat eksplorasi semacam itu. |

## Bahan untuk poin 2a: V(G) total script burger menu

Script di `index.html` baris 531–545 berisi 4 fungsi. V(G) total program = jumlah V(G) tiap fungsi.

| Fungsi | Percabangan | V(G) | Jalur independen | Diuji oleh |
| --- | --- | --- | --- | --- |
| `setOpen(open)` | tidak ada | 1 | dipanggil dengan true / false | TC-UI02, TC-UI03 |
| handler klik burger | tidak ada | 1 | toggle buka/tutup | TC-UI02, TC-UI03 |
| handler klik menu (D1) | `if (e.target.tagName === 'A')` | 2 | WB-01 (link), WB-02 (bukan link) | TC-UI04, uji cabang tambahan |
| handler klik dokumen (D2) | `if (!menu.contains(e.target))` | 2 | WB-03 (di luar), WB-04 (di dalam) | TC-UI05, TC-UI04 |
| **Total** | 2 | **6** | 6 jalur | 6/6 lulus |

Angka "4/4 jalur" di laporan adalah jalur pada dua fungsi yang bercabang (D1 dan D2). Jika semua fungsi dihitung, totalnya 6 jalur dan keenamnya sudah teruji.

## Data performa yang sudah ada

| Pengukuran | Hasil |
| --- | --- |
| Simulasi Slow 4G (RTT 150 ms, 1,6 Mbps), mobile 375 px | Load 8.125 ms di versi asli; 3.907 ms setelah optimasi (salinan uji) |
| Web live, 11 Des 2026, koneksi penguji | TTFB 204 ms, load 2.146 ms, 16 request, 1,63 MB |
| Web live, catatan reviewer | TTFB 204 ms, load 856 ms dari koneksi reviewer |
| Smoke test beban: 10 request berurutan (1 user) | rata-rata 194 ms, P95 202 ms, error 0% |
| Smoke test beban: 20 request bersamaan (5 user × 4) | rata-rata 196 ms, P95 206 ms, error 0% |

## Tindak lanjut

- [ ] Tambahkan tabel V(G) total di atas ke LAPORAN TESTING Pertemuan 3.
- [ ] Jalankan Lighthouse (Chrome DevTools → tab Lighthouse → mode Mobile) di web live, lalu catat LCP, CLS, dan TBT.
- [ ] Ganti istilah "uji beban" untuk 5 user × 4 request menjadi "smoke test beban".
- [ ] Jalankan suite Playwright di Firefox dan WebKit, lalu catat perbedaannya (terutama gambar `2.avif`).
- [ ] Jadwalkan 30–60 menit exploratory testing setelah perbaikan diunggah.
