# Development Task Tracking — Sistem Manajemen Gudang Sayur

Versi 0.1.0 — 12 Desember 2026. Repository baru; paket dokumentasi draft disiapkan, belum diimpor/di-review di GitHub. Status tidak mencerminkan fitur yang telah selesai.

- Not Started: belum dimulai. In Progress: sedang dikerjakan (termasuk draft yang belum direview). Completed: acceptance criteria dan bukti verifikasi terpenuhi; baru centang checklist.
- Penanggung jawab TBD sampai pembagian resmi kelompok; tidak diasumsikan dari nama anggota.
- Dependency menyebut TODO-ID. Tugas bootstrap (TODO-003) dapat berjalan bersama draft dokumentasi. Review keputusan yang memengaruhi skema dapat dilakukan pada Fase 1, tetapi finalisasi Fase 3 memiliki gate tersendiri.
- Prioritas Critical/High/Medium/Low. Jangan hapus tugas selesai; tambahkan bug dengan ID baru. Rujukan: [PRD](PRD.md), [RTM](docs/requirements/traceability.md), [Design review](docs/decisions/design-review.md).
- Setelah tiap subfase, catat hasil aktual, PR/commit, dan bukti uji. Gate merge dapat diverifikasi setelah PR; lakukan update status final melalui commit/PR dokumentasi lanjutan jika perlu.

## Ringkasan status awal

| Fase | Status |
|---|---|
| 0 | In Progress — review awal tersedia; belum disahkan |
| 1 | In Progress — draft dokumentasi tersedia |
| 2–16 | Not Started |

## 0–1. Project Planning & Documentation

- [ ] **TODO-000 — Review SRS dan SDD**
  - Deskripsi: Identifikasi konflik, cakupan dan roadmap.
  - Prioritas: Critical
  - Status: In Progress
  - Penanggung jawab: TBD
  - Dependency: —
  - Referensi: REV-01–17
  - Acceptance criteria: Temuan dan keputusan terbuka terdokumentasi; tim meninjau hasil review.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-001 — Buat PRD.md**
  - Deskripsi: Konsolidasikan kebutuhan produk dan acceptance criteria.
  - Prioritas: Critical
  - Status: In Progress
  - Penanggung jawab: TBD
  - Dependency: TODO-000
  - Referensi: PRD §1–19
  - Acceptance criteria: Seluruh 17 bagian wajib tersedia; TBD ditandai; tim mereview.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-002 — Buat todo.md**
  - Deskripsi: Susun backlog per fase.
  - Prioritas: High
  - Status: In Progress
  - Penanggung jawab: TBD
  - Dependency: TODO-000
  - Referensi: PRD §16
  - Acceptance criteria: ID unik, status, prioritas, penanggung jawab, dependency dan AC lengkap.
  - Bukti/PR: belum tersedia.

- [✓] **TODO-003 — Buat repository baru dan branch**
  - Deskripsi: Inisialisasi GitHub, main, develop dan docs branch.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: —
  - Referensi: DEC-004/005
  - Acceptance criteria: Repo bisa di-clone; main/develop ada; branch docs berasal dari develop.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-004 — Buat README.md**
  - Deskripsi: Dokumentasi produk, status, stack dan tautan.
  - Prioritas: High
  - Status: In Progress
  - Penanggung jawab: TBD
  - Dependency: TODO-000
  - Referensi: PRD §1, 16
  - Acceptance criteria: README merujuk dokumen internal yang tersedia; tidak mengklaim aplikasi berjalan.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-005 — Buat panduan kontribusi dan gitignore**
  - Deskripsi: Dokumentasikan Git, review, dan lindungi secret.
  - Prioritas: High
  - Status: In Progress
  - Penanggung jawab: TBD
  - Dependency: TODO-000
  - Referensi: DEC-004; NFR-07–08
  - Acceptance criteria: CONTRIBUTING dan .gitignore diperiksa; .env diabaikan; migrasi tidak diabaikan.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-006 — Buat register keputusan desain**
  - Deskripsi: Dokumentasikan temuan, alternatif dan dampak.
  - Prioritas: Critical
  - Status: In Progress
  - Penanggung jawab: TBD
  - Dependency: TODO-000
  - Referensi: REV-01–17; TBD-01–12
  - Acceptance criteria: Setiap temuan memiliki sumber, status, dampak dan gate.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-007 — Buat requirements traceability**
  - Deskripsi: Petakan kebutuhan ke diagram/ERD/UI dan test.
  - Prioritas: High
  - Status: In Progress
  - Penanggung jawab: TBD
  - Dependency: TODO-000
  - Referensi: F01–10; SUP; NFR
  - Acceptance criteria: Semua ID terpetakan; gap ditandai review; test belum diklaim lulus.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-008 — Review baseline dokumentasi**
  - Deskripsi: Periksa isi dan minta review tim.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-001, TODO-002, TODO-003, TODO-004, TODO-005, TODO-006, TODO-007
  - Referensi: PRD; RTM; todo
  - Acceptance criteria: Markdown/link konsisten, secret tidak ada, TBD dan pemilik tugas ditinjau.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-009 — Merge dokumentasi awal**
  - Deskripsi: Push dan PR ke develop.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-008
  - Referensi: DEC-004
  - Acceptance criteria: Review disetujui, merge ke develop terverifikasi, status pekerjaan diperbarui berdasarkan bukti.
  - Bukti/PR: belum tersedia.

## 2. Project Setup

- [ ] **TODO-100 — Pilih runtime dan library**
  - Deskripsi: Verifikasi versi kompatibel dan catat keputusan.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-009
  - Referensi: DEC-P01/02
  - Acceptance criteria: Versi Node, React/Tailwind, Express dan tool tercatat dan disepakati.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-101 — Setup frontend**
  - Deskripsi: Inisialisasi React, Vite (jika disetujui), Tailwind.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-100
  - Referensi: SDD VII.3; NFR-13
  - Acceptance criteria: Build dan dev server berjalan; struktur folder terdokumentasi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-102 — Setup backend**
  - Deskripsi: Inisialisasi Express berlapis.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-100
  - Referensi: SDD VII.3
  - Acceptance criteria: Server dan health endpoint berhasil; error handler dasar tersedia.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-103 — Konfigurasi environment dan API**
  - Deskripsi: Buat konfigurasi env, base URL, CORS dev.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-101, TODO-102
  - Referensi: NFR-07/08
  - Acceptance criteria: Contoh env tanpa secret; frontend health check ke backend sukses.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-104 — Lint, format, CI dan smoke test**
  - Deskripsi: Tambahkan checks dan lockfile.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-101, TODO-102, TODO-103
  - Referensi: NFR-12
  - Acceptance criteria: Install bersih, lint/build/test smoke lulus; CI berjalan.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-105 — Dokumentasi setup dan gate**
  - Deskripsi: Perbarui README dan todo.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-104
  - Referensi: PRD §16
  - Acceptance criteria: Anggota lain clone dan jalankan; PR direview dan merge.
  - Bukti/PR: belum tersedia.

## 3. Database Development

- [ ] **TODO-200 — Konfirmasi keputusan skema inti**
  - Deskripsi: Finalisasi asal stok, pembayaran, pasar, retur, koreksi dan presisi yang memengaruhi skema.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-009
  - Referensi: TBD-01/02/03/04/05/06/07/09/11
  - Acceptance criteria: Jawaban konkret dan dampak disetujui; tidak ada keputusan penghambat skema inti.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-201 — Revisi ERD dan desain fisik**
  - Deskripsi: Rancang 14 entitas baseline dan tambahan yang disetujui.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-200
  - Referensi: REV-02/03/05/11/12/16/17; X.1–2
  - Acceptance criteria: ERD, cardinality, constraint, index dan data dictionary direview.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-202 — Setup MySQL dan akses data**
  - Deskripsi: Konfigurasi MySQL 8.0 dan ORM/SQL sesuai keputusan.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-105, TODO-201
  - Referensi: SDD VII.3; DEC-P01
  - Acceptance criteria: Koneksi dan query uji berhasil; user DB terbatas; database test terpisah.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-203 — Implementasi migrasi**
  - Deskripsi: Buat migrasi bertahap.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-202
  - Referensi: SDD X.2; NFR-07/08
  - Acceptance criteria: Migrasi database kosong lulus; FK/unique/check dan presisi sesuai rancangan.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-204 — Seed dan verifikasi integritas**
  - Deskripsi: Seed fixture pengujian non-sensitif.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-203
  - Referensi: F01–10; SUP
  - Acceptance criteria: Seed repeatable sesuai desain; relasi, rollback/restore dan integritas diuji.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-205 — Review database dan gate**
  - Deskripsi: Dokumentasikan revisi dan test.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-204
  - Referensi: RTM; PRD
  - Acceptance criteria: Skema sesuai keputusan; PR review/merge; tidak ada skema inti bergantung TBD.
  - Bukti/PR: belum tersedia.

## 4–5. Authentication, Authorization & User Management

- [ ] **TODO-300 — Matriks izin dan desain sesi**
  - Deskripsi: Tetapkan role/action/object scope dan strategi JWT/idle.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-205
  - Referensi: F01; TBD-07/08/12; REV-13
  - Acceptance criteria: Matriks dan konfigurasi sesi disetujui; reset/SMTP dicatat.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-301 — Login dan password hashing**
  - Deskripsi: Implementasi login, JWT, akun aktif.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-300
  - Referensi: F01; NFR-07
  - Acceptance criteria: TC-001/002/004 lulus; hash tidak disimpan plaintext.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-302 — RBAC dan manajemen sesi**
  - Deskripsi: Middleware role, object access, logout, idle/revocation.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-301
  - Referensi: F01; NFR-09
  - Acceptance criteria: TC-003/021 lulus; akses tanpa sesi ditolak.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-303 — Audit autentikasi**
  - Deskripsi: Catat event login/logout dengan sanitasi.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-302
  - Referensi: SUP-08; REV-14
  - Acceptance criteria: TC-033 bagian autentikasi lulus; log tanpa token/password.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-304 — UI autentikasi dan route guards**
  - Deskripsi: Form login dan layout role.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-302, TODO-101
  - Referensi: F01; UI XI
  - Acceptance criteria: Login empat role melalui API nyata; navigasi sesuai izin.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-305 — Pengujian autentikasi dan gate**
  - Deskripsi: Uji API/UI/sesi dan review.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-303, TODO-304
  - Referensi: AC-F01
  - Acceptance criteria: F01 lulus dan PR merge setelah review.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-310 — API manajemen pengguna**
  - Deskripsi: CRUD akun Owner dan aktivasi/nonaktivasi.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-305
  - Referensi: SUP-01
  - Acceptance criteria: TC-029/004 lulus; role/username valid dan histori terlindungi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-311 — UI manajemen pengguna**
  - Deskripsi: Form dan tabel akun.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-310
  - Referensi: SUP-01
  - Acceptance criteria: Owner mengelola akun melalui API; role lain tidak dapat.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-312 — Profil dan password**
  - Deskripsi: Update profil sendiri dan password; foto aman.
  - Prioritas: Medium
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-305
  - Referensi: SUP-02; REV-17
  - Acceptance criteria: TC-030 lulus; atribut dan upload sesuai desain.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-313 — Reset password/SMTP sesuai keputusan**
  - Deskripsi: Implementasi bila wajib, atau dokumentasikan keputusan scope.
  - Prioritas: Medium
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-300, TODO-305
  - Referensi: SUP-11; TBD-12
  - Acceptance criteria: TC-034 lulus bila wajib; keputusan scope tercatat bila ditunda.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-314 — Review pengguna dan gate**
  - Deskripsi: Uji role dan profil.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-311, TODO-312, TODO-313
  - Referensi: AC-SUP-01/02/11
  - Acceptance criteria: PR direview dan merge; dokumentasi sinkron.
  - Bukti/PR: belum tersedia.

## 6. Master Data

- [ ] **TODO-400 — Master petani API + UI**
  - Deskripsi: CRUD nonaktifkan, pagination dan filter.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-314
  - Referensi: SUP-03
  - Acceptance criteria: TC-031 petani lulus; histori tetap ada.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-401 — Master jenis sayur API + UI**
  - Deskripsi: Kelola komoditas dan validasi unik.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-400
  - Referensi: SUP-04
  - Acceptance criteria: TC-031 jenis lulus; referensi terlindungi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-402 — Master pasar API + UI**
  - Deskripsi: Kelola pasar, lokasi dan jadwal.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-401
  - Referensi: SUP-05
  - Acceptance criteria: TC-031 pasar lulus; referensi terlindungi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-403 — Review master data dan gate**
  - Deskripsi: Uji integrasi ketiga master.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-402
  - Referensi: AC-SUP-03–05
  - Acceptance criteria: CRUD melalui MySQL; PR per master direview; develop stabil.
  - Bukti/PR: belum tersedia.

## 7–8. Penerimaan & Rekonsiliasi

- [ ] **TODO-500 — Konfirmasi aturan duplikasi**
  - Deskripsi: Tentukan setoran sah, idempotensi dan nomor bon.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-403
  - Referensi: TBD-10; F02
  - Acceptance criteria: Keputusan tercatat dan skenario duplikasi tersedia.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-501 — API penerimaan multi-item**
  - Deskripsi: Header/detail, berat/kondisi, validasi dan transaksi atomik.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-500
  - Referensi: F02
  - Acceptance criteria: TC-005–007 lulus; total dihitung backend.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-502 — Bon penerimaan**
  - Deskripsi: Nomor unik, detail cetak, PDF/cetak ulang.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-501
  - Referensi: F03
  - Acceptance criteria: TC-022 lulus; bon konsisten dengan data.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-503 — UI penerimaan dan bon**
  - Deskripsi: Form multi-item, antrean, riwayat dan cetak.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-502
  - Referensi: F02/03
  - Acceptance criteria: Admin/Petugas Gudang dapat mencatat dan mencetak; data nyata.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-504 — Gate penerimaan**
  - Deskripsi: Test penerimaan dan review.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-503
  - Referensi: AC-F02/03
  - Acceptance criteria: Semua kriteria lulus; PR merge.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-510 — API rekonsiliasi**
  - Deskripsi: Revisi beralasan, proteksi approval, stok dan audit.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-504, TODO-200
  - Referensi: F04; TBD-06
  - Acceptance criteria: TC-018/023 lulus sesuai skema; revisi ilegal ditolak.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-511 — UI rekonsiliasi**
  - Deskripsi: Cari bon, revisi dan lihat riwayat.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-510
  - Referensi: F04
  - Acceptance criteria: Admin dapat melakukan alur UC4; role lain ditolak.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-512 — Gate rekonsiliasi**
  - Deskripsi: Uji koreksi dan review.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-511
  - Referensi: AC-F04
  - Acceptance criteria: Kriteria terkait stok diuji lagi setelah fase 9; PR merge setelah test fase lulus.
  - Bukti/PR: belum tersedia.

## 9. Stock & Distribution

- [ ] **TODO-600 — Implementasi mekanisme stok**
  - Deskripsi: Saldo/ledger sesuai keputusan, asal petani dan lokasi.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-512, TODO-205
  - Referensi: SUP-06; TBD-03/04
  - Acceptance criteria: Saldo dari transaksi benar; koreksi konsisten; aturan ketersediaan dapat diuji.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-601 — API distribusi dan status**
  - Deskripsi: Alokasi sumber, validasi stok, barang keluar, status.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-600
  - Referensi: F05; SUP-09
  - Acceptance criteria: TC-008/009/024 bagian distribusi lulus; tidak stok negatif.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-602 — UI stok dan distribusi**
  - Deskripsi: Tabel stok, form distribusi dan pasar tujuan.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-601
  - Referensi: F05; SUP-06/09
  - Acceptance criteria: Stok dan asal terlihat; distribusi melalui API.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-603 — Driver/kendala dan fitur yang disetujui**
  - Deskripsi: Implementasi scope yang disetujui.
  - Prioritas: Medium
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-601, TODO-200
  - Referensi: SUP-09; TBD-09
  - Acceptance criteria: Fitur yang wajib tersedia dan diuji; scope yang ditunda dicatat.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-604 — Gate stok/distribusi**
  - Deskripsi: Uji konkurensi, rekonsiliasi dan review.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-602, TODO-603
  - Referensi: AC-SUP-06; F05
  - Acceptance criteria: TC-009 dan TC-023 regresi lulus; PR merge.
  - Bukti/PR: belum tersedia.

## 10. Penjualan Lapak

- [ ] **TODO-700 — Konfirmasi kiriman dan stok lapak**
  - Deskripsi: Barang datang, cakupan pasar, selisih sesuai keputusan.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-604
  - Referensi: F05; SUP-10; TBD-07
  - Acceptance criteria: TC-011/024 lulus; tidak ada konfirmasi ganda.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-701 — API penjualan aktual**
  - Deskripsi: Berat terjual, harga dan subtotal dari item distribusi.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-700
  - Referensi: F05; BR-06
  - Acceptance criteria: TC-010 lulus; asal petani dan omzet benar.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-702 — API sisa, waste, retur**
  - Deskripsi: Catat berat/kondisi/alasan dan pergerakan.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-701
  - Referensi: F06; TBD-04
  - Acceptance criteria: TC-025 lulus; tidak mengurangi stok dua kali.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-703 — UI operasional lapak**
  - Deskripsi: Konfirmasi, penjualan, stok, omzet, riwayat.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-702
  - Referensi: SUP-10
  - Acceptance criteria: Petugas Lapak menjalankan UC5 tanpa edit database.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-704 — Gate penjualan**
  - Deskripsi: Uji seluruh alur lapak.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-703
  - Referensi: AC-F05/06; SUP-10
  - Acceptance criteria: TC-010/011/024/025 lulus; PR merge.
  - Bukti/PR: belum tersedia.

## 11. Pembayaran

- [ ] **TODO-800 — Sahkan formula dan contoh uji**
  - Deskripsi: Finalisasi formula, periode, potongan, pembulatan dan contoh stakeholder.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-704, TODO-200
  - Referensi: TBD-01/02/05/06/11
  - Acceptance criteria: Nominal referensi disetujui; tidak ada TBD penghambat.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-801 — Kalkulasi dan draf (11A)**
  - Deskripsi: Hitung realisasi dan potongan, snapshot, cegah draf ganda.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-800
  - Referensi: F07
  - Acceptance criteria: TC-012/026 lulus; UI draf berfungsi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-802 — Approval dan pengecekan ulang (11B)**
  - Deskripsi: State transition Owner, revisi dan audit.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-801
  - Referensi: F08
  - Acceptance criteria: TC-013/014/018 lulus; UI validasi berfungsi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-803 — Pencairan dan bukti (11C)**
  - Deskripsi: Catat pencairan, upload aman, anti-duplikasi.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-802
  - Referensi: F08
  - Acceptance criteria: TC-015–017 lulus; UI bukti berfungsi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-804 — Riwayat pembayaran (11D)**
  - Deskripsi: Filter status/tanggal/bon dan akses bukti.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-803
  - Referensi: F09
  - Acceptance criteria: TC-027 lulus; UI riwayat berfungsi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-805 — Gate pembayaran**
  - Deskripsi: Uji hitung, state, hak akses, audit, konkurensi.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-804
  - Referensi: AC-F07–09
  - Acceptance criteria: Seluruh subfase direview/merge berurutan; test lulus.
  - Bukti/PR: belum tersedia.

## 12. Dashboard, Laporan & Audit

- [ ] **TODO-900 — Dashboard empat role**
  - Deskripsi: Agregasi aktual sesuai hak.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-805
  - Referensi: SUP-07
  - Acceptance criteria: TC-032 lulus; tidak ada angka dummy.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-901 — Laporan operasional dan filter**
  - Deskripsi: Agregasi periode, petani, pasar, waste dan pembayaran.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-900
  - Referensi: F10
  - Acceptance criteria: TC-019 lulus; nilai sesuai database dan query efisien.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-902 — Ekspor PDF dan Excel**
  - Deskripsi: Ekspor filter dan cetak.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-901
  - Referensi: F10
  - Acceptance criteria: TC-028 lulus; kedua format sesuai laporan.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-903 — UI audit dan riwayat operasional**
  - Deskripsi: Tampilkan jejak transaksi dan audit Owner.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-902, TODO-303
  - Referensi: SUP-08; F09
  - Acceptance criteria: TC-033 lulus; data sensitif terlindungi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-904 — Gate laporan**
  - Deskripsi: Review laporan dan audit.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-903
  - Referensi: AC-F10; SUP-07/08
  - Acceptance criteria: Kriteria lulus; PR merge.
  - Bukti/PR: belum tersedia.

## 13. API Integration & UI/UX

- [ ] **TODO-1000 — Integrasi end-to-end seluruh modul**
  - Deskripsi: Verifikasi data nyata lintas modul.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-904
  - Referensi: F01–10
  - Acceptance criteria: Alur setoran sampai laporan berjalan tanpa edit DB.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1001 — Finalisasi UI dan aksesibilitas**
  - Deskripsi: Layout, search/filter/pagination, feedback dan responsive.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1000
  - Referensi: NFR-13; SDD XI
  - Acceptance criteria: UI konsisten; keyboard, kontras dan desktop/tablet diuji.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1002 — Kontrak API dan regresi**
  - Deskripsi: Dokumentasikan endpoint dan cek kompatibilitas.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1001
  - Referensi: RTM
  - Acceptance criteria: Kontrak API/RTM terisi; regresi lulus dan PR merge.
  - Bukti/PR: belum tersedia.

## 14. Testing & Bug Fixing

- [ ] **TODO-1100 — Unit/API/integration tests**
  - Deskripsi: Jalankan test otomatis dan rekam hasil.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1002
  - Referensi: TC-001–034
  - Acceptance criteria: Kasus wajib lulus; TBD test bersyarat terdokumentasi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1101 — E2E dan UAT**
  - Deskripsi: Uji empat role dan alur bisnis.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1100
  - Referensi: F01–10; NFR-12
  - Acceptance criteria: UAT memiliki hasil dan persetujuan reviewer.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1102 — Security dan concurrency testing**
  - Deskripsi: Uji bypass, object scope, session, upload, race condition.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1100
  - Referensi: NFR-07–10
  - Acceptance criteria: Tidak ada kelemahan Critical terbuka; hasil tercatat.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1103 — Performance dan portability**
  - Deskripsi: Uji 20 pengguna, login, API, report dan browser.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1100
  - Referensi: NFR-01–04/12/13
  - Acceptance criteria: Target diuji dengan kondisi terdokumentasi; gap dicatat.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1104 — Bug fixing dan release gate**
  - Deskripsi: Buat tugas fix unik dan uji regresi.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1101, TODO-1102, TODO-1103
  - Referensi: PRD §13–14
  - Acceptance criteria: Tidak ada bug Critical; review/merge; report uji tersedia.
  - Bukti/PR: belum tersedia.

## 15. Deployment

- [ ] **TODO-1200 — Dockerfile dan Compose**
  - Deskripsi: Container frontend/backend/MySQL dan volume.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1104
  - Referensi: SDD IX.7
  - Acceptance criteria: Build dan health check berhasil; data bertahan restart.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1201 — Apache, TLS dan konfigurasi production**
  - Deskripsi: Reverse proxy, env aman dan penyimpanan bukti.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1200
  - Referensi: NFR-08; IX.7
  - Acceptance criteria: HTTPS dan routing berfungsi; DB tidak terekspos publik.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1202 — Backup, restore dan monitoring**
  - Deskripsi: Jadwal backup, SOP restore, kapasitas/uptime.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1201
  - Referensi: NFR-05/06/11
  - Acceptance criteria: TC-020 lulus; monitoring tersedia; uptime belum diklaim tanpa observasi.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1203 — Deployment smoke test dan gate**
  - Deskripsi: Uji environment target.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1202
  - Referensi: PRD §16
  - Acceptance criteria: Smoke test, rollback plan, PR dan dokumentasi deployment tersedia.
  - Bukti/PR: belum tersedia.

## 16. Final Documentation & Release

- [ ] **TODO-1300 — Dokumentasi API dan database final**
  - Deskripsi: OpenAPI/Postman, ERD dan data dictionary.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1203
  - Referensi: RTM; X.1–2
  - Acceptance criteria: Sesuai schema/API yang benar-benar dipakai.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1301 — Manual pengguna dan demo**
  - Deskripsi: Panduan empat role dan skenario demo.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1203
  - Referensi: F01–10; SUP
  - Acceptance criteria: Panduan dapat diikuti; data demo non-sensitif.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1302 — Test report, PRD, todo dan changelog**
  - Deskripsi: Sinkronkan keputusan, hasil, status dan revisi.
  - Prioritas: High
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1300, TODO-1301, TODO-1104
  - Referensi: PRD; RTM
  - Acceptance criteria: Bukti uji dan histori tersedia; tidak ada status palsu.
  - Bukti/PR: belum tersedia.

- [ ] **TODO-1303 — Release stabil v1.0.0**
  - Deskripsi: PR develop ke main, review dan tag.
  - Prioritas: Critical
  - Status: Not Started
  - Penanggung jawab: TBD
  - Dependency: TODO-1302
  - Referensi: DEC-004
  - Acceptance criteria: Rilis stabil diuji, disetujui dan ditag; link penyerahan tersedia.
  - Bukti/PR: belum tersedia.

## Riwayat dan aturan pembaruan

- 2026-12-12: baseline draft Fase 0–16 dibuat; tidak ada task berstatus Completed.
- Tambahkan item bug/tugas dengan ID unik yang belum dipakai dalam rentang fase terkait. Jika tugas dibatalkan karena perubahan scope, simpan catatan keputusan dan alasan, jangan menghapus riwayat.
- Perbarui ringkasan fase ketika gate terpenuhi. Untuk review/merge sendiri gunakan bukti PR, jangan mengisi sebelum benar-benar terjadi.
