# Requirements Traceability Matrix (RTM)

Versi 0.1.0 — draft. Halaman PDF (bukan footer). Semua fitur berstatus **Planned / Not tested**; belum ada endpoint, file aplikasi atau hasil uji. F01–F10 = ID SRS; SUP = ID proyek untuk kebutuhan tambahan; AC = kriteria penerimaan di [PRD](../../PRD.md). NFR juga merujuk PRD.

Peta sumber: Class Diagram IX.3 (39–41), Sequence IX.4 (42–47), Activity IX.5 (48–55), State IX.6 (56), Deployment IX.7 (57), ERD X.1 (58–59), Physical X.2 (60–66), UI XI (67–71). Kolom entitas merujuk Class Diagram dan ERD dengan nama yang sama jika tersedia; tambahan desain hanya usulan. “Review” = belum ada pemetaan tervalidasi/diagram memerlukan koreksi, bukan klaim diagram tersedia. “—” = tidak berlaku atau tidak dirinci pada sumber.

## Kebutuhan fungsional dan pendukung

| ID | SRS bab/hlm | Use Case Scenario | Class/ERD entity (39–41; 58–59) | Sequence | Activity | State (56) | Physical Design (hlm) | UI (XI) | Fase | AC & test rencana |
|---|---|---|---|---|---|---|---|---|---|---|
| F01 | III.1, 12 | UC1, 29–30 | Pengguna, 40 | IX.4 42–47: review mapping | — | Pengguna | Pengguna (60) | Login 68; dashboard 69 | 4 | AC-F01; TC-001–004; TC-021 |
| F02 | III.1, 12 | UC2, 30–31 | Penerimaan, DetailPenerimaan, Petani, JenisSayur | IX.4 42–47: REV-09 | AD1 (50) | Penerimaan | Penerimaan, DetailPenerimaan (61) | Penerimaan; XI 67–71; detail layar review | 7 | AC-F02; TC-005–007 |
| F03 | III.1, 12 | UC3, 31–32 | BonPenerimaan | IX.4 42–47: review | AD1 (50) | Penerimaan/bon | BonPenerimaan (62) | Cetak/PDF; layout bon perlu review | 7 | AC-F03; TC-022 |
| F04 | III.1, 12 | UC4, 32–33 | Penerimaan, AuditLog | IX.4 42–47: review | AD1 (50) | Penerimaan; Pembayaran | Penerimaan (61), AuditLog (66) | Rekonsiliasi; layar perlu review | 8 | AC-F04; TC-018, TC-023 |
| F05 | III.1, 12–13 | UC5, 33–35 | Distribusi, DetailDistribusi, Penjualan, DetailPenjualan | IX.4 42–47: REV-09 | AD2 (51), AD3 (52) | Distribusi/penjualan | Distribusi/detail (62), Penjualan/detail (63) | Stok 70; distribusi/penjualan layar review | 9–10 | AC-F05; TC-008–011, TC-024 |
| F06 | III.1, 13 | UC5, 33–35 | SisaSayur | IX.4 42–47: review | AD3 (52) | Distribusi/penjualan | SisaSayur (64) | Sisa/waste; layar review | 10 | AC-F06; TC-025 |
| F07 | III.1, 13 | UC6, 35–36 | Pembayaran | IX.4 42–47: review | AD4 (53) | Pembayaran | Pembayaran (65), revisi REV-03 | Draf pembayaran; layar review | 11A | AC-F07; TC-012, TC-026 |
| F08 | III.1, 13 | UC7, 36–37 | Pembayaran, AuditLog | IX.4 42–47: review | AD4 (53) | Pembayaran | Pembayaran (65), AuditLog (66) | Validasi/pencairan; layar review | 11B–11C | AC-F08; TC-013–017 |
| F09 | III.1, 13–14 | UC8, 37–38 | Pembayaran | IX.4 42–47: review | AD5 (54) | Pembayaran | Pembayaran (65) | Riwayat; layar review | 11D, 12 | AC-F09; TC-027 |
| F10 | III.1, 14 | UC9, 38–39 | LaporanHarian (agregasi) | IX.4 42–47: review | AD5 (54) | — | Agregasi tabel 61–65 | Dashboard 69; laporan layar review | 12 | AC-F10; TC-019, TC-028 |
| SUP-01 | II.3, 7–8; V.1, 20 | UC1 pendukung | Pengguna | Belum dipetakan | — | Pengguna | Pengguna (60) | Manajemen pengguna; XI 67–71 review | 5 | AC-SUP-01; TC-004, TC-029 |
| SUP-02 | V.1, 20 | Pendukung | Pengguna | Belum dipetakan | — | Pengguna | Pengguna (60), REV-17 | Profil 71 | 5 | AC-SUP-02; TC-030 |
| SUP-03 | III.1, 14 | UC2 pendukung | Petani | Belum dipetakan | AD1 (50) | — | Petani (60) | Master petani; layar review | 6 | AC-SUP-03; TC-031 |
| SUP-04 | III.1, 14 | UC2/5 pendukung | JenisSayur | Belum dipetakan | AD1/2 (50–51) | — | JenisSayur (60) | Master jenis; layar review | 6 | AC-SUP-04; TC-031 |
| SUP-05 | III.1, 14 | UC5 pendukung | Pasar | Belum dipetakan | AD2 (51) | — | Pasar (61) | Master pasar; layar review | 6 | AC-SUP-05; TC-031 |
| SUP-06 | III.1, 14–16 | UC2/4/5 | DetailPenerimaan, DetailDistribusi, DetailPenjualan, SisaSayur | IX.4 42–47: REV-05/09 | AD1–3 (50–52) | Penerimaan/distribusi | 61–64; usulan StockMovement | Stok 70 | 9–10 | AC-SUP-06; TC-008–010, TC-025 |
| SUP-07 | I.3, 6; III.1, 14–16; V.2, 20–21 | UC1/8/9 | LaporanHarian; agregasi transaksi | Belum dipetakan | AD5 (54) | — | Agregasi 61–65 | Dashboard 69 | 12 | AC-SUP-07; TC-032 |
| SUP-08 | III.1, 16; IV.2, 17 | Pendukung | AuditLog | Belum dipetakan | AD6 (55) | Pengguna/pembayaran | AuditLog (66), REV-14 | Audit; layar review | 4, 8–12 | AC-SUP-08; TC-023, TC-033 |
| SUP-09 | III.1, 15 | UC5 | Distribusi | IX.4 42–47: review | AD2 (51) | Distribusi | Distribusi (62), REV-06 | Distribusi; layar review | 9 | AC-SUP-09; TC-024 |
| SUP-10 | III.1, 16 | UC5 | Distribusi, Penjualan, SisaSayur | IX.4 42–47: review | AD3 (52) | Distribusi/penjualan | 62–64; REV-11/16 | Lapak; layar review | 10 | AC-SUP-10; TC-010–011, TC-025 |
| SUP-11 | VI.4, 23; SDD XII.4, 73 | Belum dirinci | Pengguna | Belum dipetakan | — | Pengguna | Desain TBD-12 | Reset/notifikasi; layar TBD | 4/12 | AC-SUP-11; TC-034 |

## NFR traceability

| ID | Sumber | Fase implementasi/verifikasi | Bukti yang diperlukan |
|---|---|---|---|
| NFR-01–04 | IV.1, 17 | 2–14 | Benchmark API/login/query dan load test 20 pengguna |
| NFR-05–06 | IV.1, 17; II.6, 10 | 15–16 | Monitoring uptime bulanan dan kapasitas |
| NFR-07–09 | IV.2, 17; IX.6, 56; IX.7, 57 | 3–5, 14–15 | Hash, role/object access, idle/revocation, HTTPS dan enkripsi storage |
| NFR-10 | III.1, 16; IV.2, 17; AD6, 55 | 4, 8–12, 14 | Audit log pelaku/waktu/revisi tanpa secret |
| NFR-11 | II.5, 10; IV.2, 17; IX.7, 57 | 15 | Jadwal backup dan uji restore |
| NFR-12 | IV.3, 18 | 2–16 | CI, UAT, lintas browser, dokumentasi |
| NFR-13 | VI.1, 22; XI, 67; XII.1, 72 | 4–14 | Uji responsif, aksesibilitas, loading/error |

## Register test case awal

Semua status Not Run. Data contoh hanya fixture pada database pengujian, bukan data operasional/dummy pengganti implementasi.

| ID | Skenario dan hasil yang diharapkan |
|---|---|
| TC-001 | Login valid → dashboard role |
| TC-002 | Password salah → ditolak |
| TC-003 | Petugas akses API Owner → 403 |
| TC-004 | Akun nonaktif → login/sesi ditolak |
| TC-005 | Berat negatif → ditolak |
| TC-006 | Penerimaan multi-item → total benar |
| TC-007 | Request berulang → tidak membuat transaksi ganda sesuai TBD-10 |
| TC-008 | Distribusi melebihi stok → ditolak |
| TC-009 | Dua distribusi bersamaan → stok tidak negatif |
| TC-010 | Penjualan melebihi stok lapak → ditolak |
| TC-011 | Akses pasar lain → ditolak sesuai TBD-07 |
| TC-012 | Harga jual belum lengkap → draf ditolak |
| TC-013 | Admin approve sendiri → ditolak |
| TC-014 | Owner meminta pengecekan ulang → status berubah, dapat diajukan ulang |
| TC-015 | Pencairan sebelum approval → ditolak |
| TC-016 | Pencairan valid dengan bukti → Dibayar |
| TC-017 | Pembayaran berulang → tidak dibayar ganda |
| TC-018 | Rekonsiliasi transaksi terkunci → ditolak |
| TC-019 | Periode kosong → rekap nol |
| TC-020 | Backup restore → data dipulihkan |
| TC-021 | Idle 30 menit/logout → sesi ditolak |
| TC-022 | Bon unik, cetak ulang/PDF → data benar |
| TC-023 | Revisi sah → stok dan audit sebelum/sesudah konsisten |
| TC-024 | Barang keluar dan konfirmasi lapak → status dan asal barang konsisten |
| TC-025 | Sisa layak/waste/retur → tidak double-count, mengikuti TBD-04 |
| TC-026 | Kalkulasi multi transaksi → sesuai formula/biaya/pembulatan disepakati |
| TC-027 | Filter riwayat/bukti pembayaran → benar dan terbatas role |
| TC-028 | Ekspor PDF/XLSX → angka sama dengan filter laporan |
| TC-029 | Pengelolaan akun Owner → role tepat dan username unik |
| TC-030 | Profil sendiri dan unggah → valid, akses orang lain ditolak |
| TC-031 | Master CRUD → histori transaksi terlindungi |
| TC-032 | Dashboard tiap role → data aktual dan izin tepat |
| TC-033 | Audit autentikasi/approval → tanpa token/password, Owner dapat baca |
| TC-034 | Reset/notifikasi → diuji jika ditetapkan wajib pada TBD-12 |

## Sinkronisasi selama implementasi

Tambahkan untuk setiap ID: endpoint/method, lokasi file frontend/backend/migrasi, ID test otomatis/manual, status Planned/In Progress/Implemented/Verified, PR/commit dan bukti uji. Jika TBD berdampak pada diagram, tautkan DEC dan versi diagram yang direvisi; jangan menganggap kolom review sudah selesai. UI mockup tidak dianggap lengkap jika layar belum tergambar.
