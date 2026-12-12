# Sistem Manajemen Gudang Sayur

Aplikasi web untuk mengelola penerimaan hasil panen petani, stok, distribusi, penjualan lapak, sisa/waste, pembayaran petani dan laporan operasional.

**Kelompok 1 — Tugas Besar Implementasi Perangkat Lunak, Teknik Informatika**

## Status

Fase 1 — Project Planning & Documentation (draft, menunggu review dan merge). Repository baru; belum ada aplikasi yang dapat dijalankan, database, API atau deployment. Instruksi instalasi aplikasi akan ditambahkan pada Fase 2 dan berikutnya.

## Tim

| Anggota | Tanggung jawab |
|---|---|
| Julius Stefanus Saiban | TBD |
| Maulana Arby Fatsani | TBD |
| Sofyan Hadi Sumarno | TBD |
| Alsa Ilhami Binsar | TBD |
| Fajar Daya Lutfiana | TBD |

Penanggung jawab per tugas ditetapkan oleh kelompok pada `todo.md`.

## Pengguna

Owner, Admin Gudang, Petugas Gudang, Petugas Lapak. Petani adalah pihak eksternal tanpa login.

## Teknologi rencana

React, Tailwind CSS, Node.js, Express.js, MySQL 8.0, JWT, REST API JSON, Docker, Apache reverse proxy. Library tambahan/versi belum dikunci; lihat keputusan desain.

## Modul

1. Manajemen pengguna dan data master.
2. Penerimaan dan bon/rekonsiliasi.
3. Stok dan distribusi.
4. Penjualan lapak dan sisa.
5. Pembayaran petani.
6. Dashboard, laporan dan audit.

## Dokumentasi

- [PRD](PRD.md) — kebutuhan, user stories, acceptance criteria, NFR, roadmap.
- [Todo](todo.md) — pekerjaan, prioritas, status dan dependency.
- [Traceability](docs/requirements/traceability.md) — pemetaan SRS/SDD dan test.
- [Design review](docs/decisions/design-review.md) — temuan REV dan keputusan TBD.
- [Contributing](CONTRIBUTING.md) — branch, commit, PR dan aturan kerja.

Dokumen sumber: SRS & SDD Kelompok 1 (73 halaman PDF) dan Hasil Peninjauan Dokumen SRS dan SDD (3 halaman PDF). Simpan salinan resmi di penyimpanan tim yang berwenang; jangan unggah dokumen dengan data pribadi tanpa izin.

## Mulai berkontribusi

Clone repository (salin URL HTTPS dari GitHub), buka folder melalui VS Code, lalu gunakan branch `develop` dan branch kerja sesuai `CONTRIBUTING.md`. Pada fase dokumentasi tidak ada dependency yang perlu diinstal.

## Lisensi dan akses

Repository tugas akademik; visibilitas dan lisensi ditetapkan tim. Jangan mempublikasikan data nyata petani, bukti transfer, kredensial atau dokumen internal. Jangan mengasumsikan repository memiliki lisensi open source sebelum disetujui.
