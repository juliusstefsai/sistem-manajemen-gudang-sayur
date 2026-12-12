# Design review & decision log

Versi 0.1.0 — 2026-12-12 — draft. Sumber: SRS/SDD Kelompok 1; Hasil Peninjauan; Master Roadmap. Halaman adalah nomor PDF. Tidak ada perubahan skema atau dokumen SRS/SDD asli pada tahap ini.

Status: Open = belum ada keputusan; Proposed = rekomendasi teknis menunggu review; Confirmed by project instruction = eksplisit ditetapkan dalam prompt, tetap perlu sinkronisasi dokumen tim. Approved hanya setelah persetujuan tercatat. Checkbox tidak membuktikan isi keputusan.

## Temuan desain

| ID | Prioritas | Temuan | Sumber | Alternatif/rekomendasi | Dampak | Status | Keputusan terkait |
|---|---|---|---|---|---|---|---|
| REV-01 | High | Jumlah role | SRS II.3 (7–9), F01 (12), SDD IX.1 (28), review 2 | Standarkan empat role; petani eksternal. | Klarifikasi redaksi SRS, use case, UI dan enum role. | Confirmed by project instruction; dokumentasi belum disahkan tim | — |
| REV-02 | Critical | Asal distribusi | SDD X.2 (61–63), review 2 | FK detail penerimaan per detail distribusi atau tabel alokasi; rekomendasi FK per baris. | ERD, class, migrasi, query stok dan kalkulasi. | Open | TBD-03 |
| REV-03 | Critical | Relasi pembayaran | SDD UC6 (35–36), X.2 (65), review 2 | Header-detail vs satu pembayaran per penjualan; pilih setelah periode diketahui. | ERD, FK, alokasi dan unique constraint. | Open | TBD-02 |
| REV-04 | Critical | Formula pembayaran | SRS F07 (13), SDD UC6 (35–36), review 2 | Konfirmasi berat acuan, waste, harga, biaya; jangan tetapkan formula bersih sendiri. | Service, snapshot nominal, test perhitungan. | Open | TBD-01/02/05/11 |
| REV-05 | Critical | Stok | SRS III.1 (14–16), SDD X.2 (60–66), UI (70), review 3 | Query transaksi vs saldo vs ledger; rekomendasi ledger bila perlu retur/koreksi. | ERD, transaksi, lock, laporan. | Open | TBD-03/04 |
| REV-06 | Medium | Driver/kendala | SRS III.1 (15), SDD X.2 (62), review 3 | Atribut sederhana vs entitas driver; konfirmasi cakupan. | Distribusi, form, status. | Open | TBD-09 |
| REV-07 | High | Backup | SRS II.5 (10), IV.2 (17), review 3 | Backup harian terjadwal + manual; uji restore, retensi TBD. | Deployment, SOP, penyimpanan aman. | Proposed | — |
| REV-08 | Medium | Arsitektur | SDD VII.3 (24–25), IX.7 (57), review 3 | Client-server berlapis, pertahankan teknologi. | Diagram, struktur repository, service/repository. | Proposed | — |
| REV-09 | High | Sequence tidak selaras | SDD IX.4 (42–47), IX.1–2 (28–39) | Review portal petani/pemesanan/approval penyesuaian vs use case. Jangan menambah scope diam-diam. | Sequence, scope, test. | Open | TBD-09 |
| REV-10 | High | Mockup role | SDD XI (68–71), F01 | Role dari akun; dashboard/menu empat role. | UI dan otorisasi. | Proposed | — |
| REV-11 | High | Penugasan pasar | SRS II.3 (8–9), III.1 (16), SDD X.2 (60–63) | Satu pasar via FK vs banyak via tabel PenggunaPasar. | ERD, scope akses dan uji objek. | Open | TBD-07 |
| REV-12 | Critical | Koreksi status | SDD UC4 (32–33), UC7 (36–37), IX.6 (56) | Tolak revisi langsung setelah approval; definisikan pembukaan kembali/reversal. | State, transaksi, audit dan laporan. | Open | TBD-06 |
| REV-13 | High | Idle JWT | SRS IV.2 (17), SDD IX.6 (56) | JWT + sesi dapat dicabut, last activity; detail cookie/token TBD teknis. | Tabel sesi, middleware, logout. | Proposed | — |
| REV-14 | High | Audit login | SRS III.1 (16), IV.2 (17), SDD X.2 (66) | Adaptasi audit untuk event autentikasi tanpa secret; kegagalan login tidak selalu punya id pengguna. | Schema audit, sanitasi, retensi. | Proposed | — |
| REV-15 | High | Duplikasi | SRS F02 (12), SDD UC2 (30–31), X.2 (62) | Bon unik + idempotensi; definisi bisnis duplikat perlu disepakati. | Constraint, API, test replay. | Open | TBD-10 |
| REV-16 | Critical | Sisa/retur/selisih | SRS F06 (13), aktor (14–16), SDD UC5 (33–35), X.2 (64) | Bedakan sisa layak dengan waste; catat retur dan selisih sesuai aturan. | Ledger, lokasi, pembayaran, laporan. | Open | TBD-04/01 |
| REV-17 | Medium | Profil/laporan | SRS V.1 (19–20), SDD IX.3 (40–41), X.2 (60–66) | Foto profil perlu metadata aman; LaporanHarian sebagai agregat, bukan tabel wajib. | Schema profil, storage, query laporan. | Proposed | — |

## Register keputusan terbuka

| ID | Keputusan | Alternatif/rekomendasi | Gate | Status |
|---|---|---|---|---|
| TBD-01 | Dasar pembayaran dan penanggung risiko kerusakan | Berat terjual vs berat diterima; rekomendasi mengikuti realisasi penjualan bila stakeholder setuju; tentukan harga lintas pasar dan syarat kesiapan data. | 3/11A | Open |
| TBD-02 | Satuan dan periode pembayaran | Per bon vs per petani/periode; pembayaran sebagian, cakupan beberapa penjualan, dan anti-duplikasi. Usulan header-detail. | 3 | Open |
| TBD-03 | Pemilihan asal stok | Manual, FIFO atau alokasi lain; rekomendasi referensi detail penerimaan per baris distribusi, tanpa mengasumsikan FIFO. | 3 | Open |
| TBD-04 | Retur, waste, sortir dan penyesuaian | Pisahkan stok layak, sisa, rusak, transit dan retur; konfirmasi titik pengurangan, selisih timbang dan jenis gerakan. Usulan ledger. | 3 | Open |
| TBD-05 | Potongan biaya | Biaya angkut/operasional per bon, per pengiriman atau proporsional; aturan biaya melebihi omzet dan persetujuan. | 11A (struktur di 3) | Open |
| TBD-06 | Koreksi setelah persetujuan/pencairan | UC4 melarang revisi langsung; tentukan aktor pembukaan kembali sebelum cair serta koreksi/reversal setelah Dibayar. | 3 | Open |
| TBD-07 | Penugasan Petugas Lapak | Satu atau banyak pasar; usulan PenggunaPasar bila diperlukan; tentukan batas baca/tulis. | 3/4 | Open |
| TBD-08 | Hak Admin mencatat penjualan | SRS aktor mengizinkan, UC5 menekankan Petugas Lapak; konfirmasi matriks izin dan pencatat. | 4 | Open |
| TBD-09 | Driver, kendala pengiriman, pesanan, persetujuan stok | Driver/kendala tercantum pada SRS aktor; pesanan dan persetujuan penyesuaian muncul di sequence; konfirmasi cakupan, jangan menambah tanpa persetujuan. | 3 | Open |
| TBD-10 | Definisi duplikat penerimaan | Nomor bon unik dan idempotensi teknis disarankan; definisi bisnis setoran identik/sah harus ditetapkan. | 7 | Open |
| TBD-11 | Presisi dan pembulatan | Skema DECIMAL(10,2) kg, DECIMAL(12,2) rupiah; tentukan aturan pembulatan per detail/total, batas nilai, dan pembulatan final. | 3/11A | Open |
| TBD-12 | SMTP, reset password, laporan otomatis | SMTP disebut SRS VI.4/SDD XII.4; tetapkan apakah wajib v1 dan alur reset; WebSocket opsional. | 4 | Open |

## Keputusan baseline yang eksplisit

| ID | Keputusan | Dasar | Dampak |
|---|---|---|---|
| DEC-001 | Empat role internal; petani eksternal | Prompt utama, F01 dan II.3 | RBAC, UI, use case |
| DEC-002 | React, Tailwind, Node, Express, MySQL 8.0, JWT, REST/JSON, Docker | Prompt utama dan SDD VII.3 | Setup dan deployment; Apache tetap sesuai IX.7 |
| DEC-003 | Implementasi bertahap; satu fase/subfase pada satu waktu | Prompt utama | Gate todo, review dan PR |
| DEC-004 | main stabil, develop integrasi; feature/fix/docs branches | Prompt utama | CONTRIBUTING |
| DEC-005 | Repository baru, belum ada proyek | Instruksi Fase 1 | Bootstrap repository |

## Usulan teknis untuk review (belum approved)

- DEC-P01: monorepo, arsitektur berlapis, Prisma ORM; alternatif mysql2 dan SQL migration tool. Prisma mempermudah schema/migrasi/transaksi; cek kompatibilitas MySQL 8.0 dan runtime, tim masih perlu memilih.
- DEC-P02: Vite, React Router, Axios/TanStack Query, Zod, bcrypt, jsonwebtoken, Helmet, rate limiting, Multer, PDFKit, ExcelJS, Vitest/Supertest/Playwright sesuai kebutuhan. Pilih/pin versi di fase pemasangan; tidak dipasang sekarang.
- DEC-P03: audit, transaksi atomik, decimal arithmetic, idempotensi, concurrency control; rancangan rinci di Fase 3/4 dan masing-masing modul.
- DEC-P04: target 20 pengguna simultan mengacu IV.1; selaraskan dengan batas II.5; target uptime 99% diukur bulanan, bukan klaim demo.

## Template keputusan yang akan disetujui

Salin blok berikut untuk tiap keputusan. Jangan mengubah status sebelum jawabannya jelas.

```markdown
### DEC-XXX — Judul keputusan
- Terkait: REV-XX / TBD-XX / FXX
- Status: Proposed / Approved / Rejected / Superseded
- Tanggal keputusan:
- Pemberi persetujuan:
- Bukti/sumber konfirmasi:
- Jawaban bisnis konkret:
- Alternatif yang dipertimbangkan:
- Alasan pilihan:
- Dampak SRS:
- Dampak SDD (diagram/ERD/physical/UI):
- Dampak database/API/frontend/test:
- Tugas tindak lanjut (TODO-ID):
- Dokumen/commit terkait:
```

## Gate

Fase 1 dapat ditutup setelah review dokumentasi meskipun TBD yang belum menghambat fase 2 masih terbuka. Fase 3 tidak boleh mengunci skema yang bergantung pada aturan stok, alokasi, pembayaran atau koreksi yang belum jelas; fase fitur terkait tidak boleh dinyatakan selesai jika kriterianya masih TBD. Perubahan yang disetujui harus direfleksikan di PRD, todo, traceability, SRS/SDD versi tim, dan PR GitHub.
