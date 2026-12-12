# Product Requirements Document (PRD)
## Sistem Manajemen Gudang Sayur

| Atribut | Nilai |
|---|---|
| Versi | 0.1.0 — draft untuk review |
| Tanggal | 12 Desember 2026 |
| Tim | Kelompok 1 — Implementasi Perangkat Lunak, Teknik Informatika |
| Status | In Progress; belum disetujui stakeholder/tim |
| Target rilis | v1.0.0; tanggal TBD |

> Sumber utama: SRS & SDD Kelompok 1 (73 halaman PDF), dokumen Hasil Peninjauan (3 halaman), dan Master Roadmap Fase 0–16. Nomor halaman di dokumen proyek mengacu pada urutan halaman PDF, bukan angka footer. F01–F10 mempertahankan ID SRS; SUP, AC, US, NFR dan TBD merupakan ID penelusuran proyek. Rekomendasi teknis bukan aturan bisnis resmi. Tidak ada fitur yang diklaim telah diimplementasikan.

## 1. Informasi dan deskripsi produk

Aplikasi web internal yang menyatukan penerimaan hasil panen, stok, distribusi, penjualan lapak, sisa/waste, pembayaran petani dan pelaporan. Petani adalah aktor eksternal, bukan pemilik akun. Produk digunakan dalam operasional gudang dan pasar terkait.

## 2. Latar belakang dan permasalahan

Pencatatan manual menyebabkan kesalahan input, duplikasi, keterlambatan rekap, kesulitan menelusuri transaksi dan menghitung pembayaran petani. Data penerimaan, bon, penjualan dan pembayaran perlu terhubung dalam satu sistem agar transparan.

## 3. Tujuan produk

- Mengotomatisasi pencatatan operasional dan mengurangi kesalahan input.
- Menelusuri asal hasil panen hingga penjualan dan pembayaran.
- Menghasilkan pembayaran yang dapat diperiksa berdasarkan aturan yang disepakati.
- Memberikan monitoring dan laporan yang konsisten bagi pihak berwenang.
- Mencatat perubahan dan persetujuan untuk audit.

## 4. Target pengguna dan karakteristik

Owner memerlukan informasi agregat dan persetujuan; Admin mengerjakan administrasi dan transaksi; Petugas Gudang mengurus proses fisik dan input berat; Petugas Lapak mencatat penerimaan kiriman dan penjualan. Pengguna memakai browser desktop/tablet, keyboard/mouse, printer untuk bon/laporan. Petani menerima bon dan rincian pembayaran tanpa login. Target pelatihan minimal (2 jam) menurut SRS IV.3; metode pengujian usability perlu dirinci.

## 5. User roles dan kebutuhan

| Role | Kewenangan sesuai sumber |
|---|---|
| Owner | Mengelola pengguna, memantau seluruh data transaksi, memeriksa draf dan menyetujui/menolak, melihat dashboard/laporan, riwayat dan audit. Akses baca tidak otomatis memberikan kewenangan menulis semua transaksi. |
| Admin Gudang | Master petani/jenis/pasar; penerimaan dan bon; rekonsiliasi; stok; distribusi; sisa/waste; draf dan pengajuan pembayaran, pencairan, riwayat/laporan. Hak input penjualan aktual perlu konfirmasi TBD-08. |
| Petugas Gudang | Antrean penerimaan, hasil timbang/sortir, cetak bon, stok fisik, persiapan/pencatatan distribusi, barang keluar, informasi pasar, status pengiriman, driver/kendala (TBD-09). |
| Petugas Lapak | Konfirmasi barang datang, penjualan eceran dan harga aktual, stok lapak, omzet, riwayat, sisa/rusak/retur. Penugasan pasar TBD-07. |
| Petani (eksternal) | Menyetorkan sayuran, menerima bon, informasi hasil timbang, rincian pembayaran dan uang tunai/transfer; tidak login. |

Nama identifier usulan: `OWNER`, `ADMIN_GUDANG`, `PETUGAS_GUDANG`, `PETUGAS_LAPAK`. Menu frontend mengikuti role; otorisasi wajib di backend. Matriks izin per aksi dan cakupan data disahkan sebelum Fase 4.

## 6. Product scope dan batasan

**In scope v1:** semua F01–F10 dan kebutuhan pendukung pada bagian 7; dashboard sesuai role, profil, data master, stok operasional (gudang/lapak, bukan rak), cetak/PDF bon, laporan PDF/Excel, audit, backup. Detail yang TBD tidak otomatis dihapus dari scope.

**Out of scope:** aplikasi mobile native, integrasi bank/e-commerce atau pembayaran otomatis, inventori per rak, portal login petani; barcode scanner dan WebSocket opsional/future enhancement sesuai dokumen. Pemesanan/approval penyesuaian stok yang hanya muncul di sequence belum disetujui (TBD-09). SMTP disebut sebagai antarmuka; scope fitur terkait masih TBD-12.

## 7. Fitur utama berdasarkan modul

| Modul | Kebutuhan |
|---|---|
| 1 — Pengguna dan Data Master | F01, SUP-01–05, SUP-11 |
| 2 — Penerimaan | F02–F04 |
| 3 — Stok dan Distribusi | F05 (distribusi), SUP-06, SUP-09 |
| 4 — Penjualan Lapak | F05 (penjualan), F06, SUP-06, SUP-10 |
| 5 — Pembayaran | F07–F09 |
| 6 — Dashboard, Laporan, Audit | F09–F10, SUP-07–08 |

| ID | Fitur | Aktor | Prioritas usulan | Use Case/AD | Fase |
|---|---|---|---|---|---|
| F01 | Login dan autentikasi | Semua role internal | Critical | UC1 | 4 |
| F02 | Penerimaan sayur | Admin, Petugas Gudang | Critical | UC2 | 7 |
| F03 | Bon penerimaan | Admin, Petugas Gudang | High | UC3 | 7 |
| F04 | Rekonsiliasi bon | Admin | Critical | UC4 | 8 |
| F05 | Distribusi dan penjualan | Admin, Petugas Gudang (distribusi); Petugas Lapak (penjualan) | Critical | UC5 | 9–10 |
| F06 | Sisa sayur | Admin, Petugas Lapak | High | UC5; AD3 | 10 |
| F07 | Kalkulasi pembayaran | Admin | Critical | UC6 | 11A |
| F08 | Validasi pembayaran | Owner; Admin (perbaikan) | Critical | UC7 | 11B–11C |
| F09 | Riwayat pembayaran | Admin, Owner | High | UC8 | 11D, 12 |
| F10 | Laporan harian | Admin, Owner | High | UC9 | 12 |
| SUP-01 | Manajemen pengguna | Owner | High | UC1 (pendukung) | 5 |
| SUP-02 | Profil pengguna | Semua role internal | Medium | Pendukung | 5 |
| SUP-03 | Master petani | Admin | High | Pendukung UC2 | 6 |
| SUP-04 | Master jenis sayur | Admin | High | Pendukung UC2/UC5 | 6 |
| SUP-05 | Master pasar | Admin | High | Pendukung UC5 | 6 |
| SUP-06 | Stok gudang dan lapak | Admin, Petugas Gudang, Petugas Lapak (sesuai lingkup) | Critical | UC2/UC4/UC5 | 9–10 |
| SUP-07 | Dashboard dan riwayat operasional | Semua role internal (sesuai lingkup) | High | UC1/UC8/UC9 | 12 |
| SUP-08 | Audit log | Owner (lihat); sistem (catat) | High | AD6 | 4, 8–12 |
| SUP-09 | Operasional pengiriman | Petugas Gudang, Admin (sesuai kewenangan) | Medium | UC5 | 9 |
| SUP-10 | Operasional lapak | Petugas Lapak | High | UC5 | 10 |
| SUP-11 | Notifikasi dan reset password | Pengguna internal | Medium | Belum dirinci | 4/12 |

## 8. User stories

| ID | User story | Kebutuhan |
|---|---|---|
| US-F01 | Sebagai Semua role internal, saya ingin login dan autentikasi agar mengakses fitur sesuai peran. | F01 |
| US-F02 | Sebagai Admin, Petugas Gudang, saya ingin penerimaan sayur agar setoran petani tercatat akurat. | F02 |
| US-F03 | Sebagai Admin, Petugas Gudang, saya ingin bon penerimaan agar petani memperoleh bukti setoran. | F03 |
| US-F04 | Sebagai Admin, saya ingin rekonsiliasi bon agar selisih bon fisik dapat diperbaiki dengan jejak audit. | F04 |
| US-F05 | Sebagai Admin, Petugas Gudang (distribusi); Petugas Lapak (penjualan), saya ingin distribusi dan penjualan agar pengiriman dan hasil jual tercatat hingga sumbernya. | F05 |
| US-F06 | Sebagai Admin, Petugas Lapak, saya ingin sisa sayur agar sisa dan kerusakan diketahui. | F06 |
| US-F07 | Sebagai Admin, saya ingin kalkulasi pembayaran agar nominal yang akan diajukan dapat diperiksa. | F07 |
| US-F08 | Sebagai Owner; Admin (perbaikan), saya ingin validasi pembayaran agar pencairan hanya dilakukan setelah pemeriksaan. | F08 |
| US-F09 | Sebagai Admin, Owner, saya ingin riwayat pembayaran agar pembayaran lama dapat dilacak. | F09 |
| US-F10 | Sebagai Admin, Owner, saya ingin laporan harian agar kinerja operasional dapat diperiksa. | F10 |
| US-SUP-01 | Sebagai Owner, saya ingin manajemen pengguna agar hak akses staf dapat dikendalikan. | SUP-01 |
| US-SUP-02 | Sebagai Semua role internal, saya ingin profil pengguna agar informasi akun sendiri tetap benar. | SUP-02 |
| US-SUP-03 | Sebagai Admin, saya ingin master petani agar setoran dapat dikaitkan dengan petani yang benar. | SUP-03 |
| US-SUP-04 | Sebagai Admin, saya ingin master jenis sayur agar komoditas dapat dipilih secara konsisten. | SUP-04 |
| US-SUP-05 | Sebagai Admin, saya ingin master pasar agar tujuan kiriman dapat dicatat. | SUP-05 |
| US-SUP-06 | Sebagai Admin, Petugas Gudang, Petugas Lapak (sesuai lingkup), saya ingin stok gudang dan lapak agar jumlah yang tersedia dapat diketahui tanpa stok negatif. | SUP-06 |
| US-SUP-07 | Sebagai Semua role internal (sesuai lingkup), saya ingin dashboard dan riwayat operasional agar aktivitas yang menjadi tanggung jawab saya dapat dipantau. | SUP-07 |
| US-SUP-08 | Sebagai Owner (lihat); sistem (catat), saya ingin audit log agar perubahan penting dapat ditelusuri. | SUP-08 |
| US-SUP-09 | Sebagai Petugas Gudang, Admin (sesuai kewenangan), saya ingin operasional pengiriman agar pengiriman dapat disiapkan dan dipantau. | SUP-09 |
| US-SUP-10 | Sebagai Petugas Lapak, saya ingin operasional lapak agar barang datang dan omzet lapak dapat dicatat. | SUP-10 |
| US-SUP-11 | Sebagai Pengguna internal, saya ingin notifikasi dan reset password agar pemulihan akun dan notifikasi dapat dikelola sesuai ruang lingkup. | SUP-11 |

Petani: sebagai pihak eksternal, ingin menerima bon dan rincian pembayaran yang sesuai hasil setoran (F03, F07–F09), tanpa akun login.

## 9. Business rules

Aturan berikut didukung sumber dan instruksi proyek (bukan hasil persetujuan baru):

| ID | Aturan | Sumber |
|---|---|---|
| BR-01 | Empat role internal login dengan username/password; petani tidak login. | F01, II.3 |
| BR-02 | Penerimaan dapat memiliki beberapa detail sayur; data wajib divalidasi dan duplikasi dicegah. | F02, UC2 |
| BR-03 | Penerimaan valid menghasilkan bon unik; satu bon terkait satu penerimaan, tersedia cetak ulang/PDF. | F03, UC3, X.2 |
| BR-04 | Admin merekonsiliasi berdasarkan bon fisik, memberi alasan, menyesuaikan stok dan mencatat audit sebelum/sesudah. Perubahan langsung bila pembayaran sudah disetujui ditolak. | F04, UC4 |
| BR-05 | Distribusi tidak boleh melebihi stok tersedia; kiriman tercatat Dikirim, lalu Diterima saat konfirmasi lapak. | F05, UC5, IX.6 |
| BR-06 | Subtotal penjualan = berat terjual × harga aktual per kg; total merupakan agregat subtotal. Presisi/pembulatan TBD-11. | UC5, X.2 hlm. 63 |
| BR-07 | Sisa dicatat dengan berat, kondisi dan alasan; status stok/waste/retur mengikuti keputusan TBD-04. | F06 |
| BR-08 | Admin membuat draf dari data penerimaan dan harga jual aktual; jika belum tersedia, kalkulasi ditunda. Potongan biaya diperhitungkan; formula final TBD-01/02/05/11. | F07, UC6 |
| BR-09 | Owner yang menyetujui atau menolak draf; Admin memperbaiki dan mengajukan ulang. | F08, UC7 |
| BR-10 | Admin mencatat pencairan tunai/transfer dan mengunggah bukti sesudah persetujuan; status Dibayar setelah realisasi dan bukti tersimpan. | UC7, IX.6 |
| BR-11 | Riwayat pembayaran bisa diperiksa Admin dan Owner; laporan mendukung periode dan filter petani/pasar. | F09–F10, UC8–9 |
| BR-12 | Perubahan transaksi kritis dan persetujuan direkam dengan pelaku, waktu dan data sebelum/sesudah bila relevan. | SRS III.1 audit, IV.2, AD6 |

State pembayaran sumber: Menunggu Validasi → Disetujui → Dibayar; Menunggu Validasi → Pengecekan Ulang → Menunggu Validasi. Prosedur membatalkan approval/reversal Dibayar belum ditentukan (TBD-06). Tidak membuat status tambahan tanpa keputusan.

Usulan integritas teknis (belum implementasi): transaksi atomik, kontrol konkurensi, anti-pembayaran ganda, idempotensi, validasi backend, referensi historis terlindungi, nilai DECIMAL. Detail desain diputuskan Fase 3.

## 10. UI/UX requirements

- React + Tailwind; navigasi/sidebar sesuai role, profil pada header, dashboard cards, tabel, form dan dialog konfirmasi. Login mengambil role dari akun, bukan pilihan role sebagai sumber otorisasi.
- Form jelas, validasi dan pesan error, indikator loading/sukses, empty state, search/filter/pagination, breadcrumb, kontras sesuai WCAG (level TBD), desain responsif desktop/tablet.
- Alur layar utama: login, dashboard, manajemen akun/profil/master, penerimaan/bon/rekonsiliasi, stok/distribusi, lapak/penjualan/waste, pembayaran/validasi, riwayat, laporan, audit.
- Mockup SDD hlm. 68–71 menjadi acuan visual, bukan alasan mengabaikan empat role atau menambah fitur tanpa dasar. Layar yang belum tergambar dirancang pada fase modul terkait.

## 11. Non-functional requirements

| ID | Target SRS | Verifikasi yang direncanakan |
|---|---|---|
| NFR-01 | Rata-rata response request ≤ 2 detik | Load test; definisikan workload dan lingkungan |
| NFR-02 | Halaman awal/login ≤ 3 detik | Ukur browser pada kondisi uji terdokumentasi |
| NFR-03 | Minimal 20 pengguna simultan | Load test 20 pengguna; selaraskan batas 10–20 pada II.5 |
| NFR-04 | Query laporan harian ≤ 5 detik | Dataset representatif dan benchmark query |
| NFR-05 | Uptime ≥ 99% per bulan | Monitoring pascadeploy; tidak diklaim dari demo singkat |
| NFR-06 | Kapasitas ≥ 50 GB untuk 2 tahun | Verifikasi kapasitas deployment; asumsi 1.000 record/hari |
| NFR-07 | Password hashing, RBAC | Uji hash, role, akses objek, akun nonaktif |
| NFR-08 | Enkripsi data sensitif saat transit dan tersimpan, SSL/TLS | Uji HTTPS, konfigurasi penyimpanan/kunci, backup terenkripsi |
| NFR-09 | Timeout otomatis setelah 30 menit idle | Uji sesi idle dan revokasi logout |
| NFR-10 | Audit aktivitas login, perubahan dan validasi | Uji jejak audit dan pembatasan akses |
| NFR-11 | Backup harian | Jadwal, retensi (TBD), uji restore; backup manual juga tersedia sebagai usulan |
| NFR-12 | Usability, reliability, maintainability, scalability, portability | UAT, dokumentasi, CI/test, uji lintas browser; target rinci TBD |
| NFR-13 | Responsif, aksesibilitas dan umpan balik UI | Uji desktop/tablet, keyboard, kontras, loading/error |

## 12. Prioritas fitur

Critical = integritas/keamanan/alur utama; High = fitur utama pendukung; Medium = fungsi penting dengan keputusan/urutan yang dapat ditunda; Low = penyempurnaan yang disetujui. Prioritas setiap fitur tercatat pada tabel bagian 7. Prioritas bukan izin menghapus kebutuhan SRS. Urutan implementasi mengikuti dependency roadmap; audit dimulai pada fase autentikasi.

## 13. Acceptance criteria

| ID | Kebutuhan | Kriteria terima awal (rencana uji, belum lulus) |
|---|---|---|
| AC-F01 | F01 | Login username/password yang valid menuju dashboard role; kredensial salah, akun nonaktif dan sesi tidak sah ditolak; logout dan idle 30 menit berfungsi. |
| AC-F02 | F02 | Penerimaan menyimpan petani, tanggal, satu atau beberapa detail jenis, berat bersih, kondisi dan status; total dihitung server; data tidak lengkap, berat tidak valid dan duplikasi sesuai aturan ditolak. |
| AC-F03 | F03 | Satu bon bernomor unik per penerimaan valid menampilkan identitas petani, tanggal, jenis dan berat; dapat dicetak ulang atau diunduh PDF bila printer tidak tersedia. |
| AC-F04 | F04 | Revisi dengan alasan tercatat sebelum/sesudah, status rekonsiliasi diperbarui, stok konsisten; perubahan langsung pada transaksi terkait pembayaran disetujui ditolak. |
| AC-F05 | F05 | Distribusi merujuk pasar, tanggal, sumber dan berat; stok tidak terlampaui; barang datang dikonfirmasi; realisasi menyimpan berat terjual, harga/kg dan subtotal; asal petani dapat ditelusuri. Hak Admin atas penjualan: TBD-08. |
| AC-F06 | F06 | Catatan sisa memuat item, berat, kondisi, alasan dan tanggal; stok layak jual dibedakan dari waste sesuai keputusan; pengurangan stok tidak ganda. |
| AC-F07 | F07 | Draf hanya dari data penerimaan dan realisasi yang memenuhi aturan; potongan biaya, metode tunai/transfer dan nominal ditampilkan; hasil sesuai formula yang kelak disetujui; data penjualan belum lengkap ditolak. |
| AC-F08 | F08 | Owner menyetujui atau meminta pengecekan ulang; Admin memperbaiki dan mengajukan ulang; pencairan hanya setelah persetujuan, bukti disimpan, status Dibayar; tidak terjadi pembayaran ganda. |
| AC-F09 | F09 | Riwayat menampilkan petani, nominal, tanggal, metode, status dan bukti; filter periode, status dan nomor bon bekerja; hasil kosong ditangani. |
| AC-F10 | F10 | Filter periode/petani/pasar; agregasi penerimaan, distribusi, omzet, waste dan pembayaran sesuai transaksi; periode kosong bernilai nol; ekspor PDF dan Excel sesuai filter. |
| AC-SUP-01 | SUP-01 | Owner dapat membuat, melihat, mengubah, menonaktifkan akun empat role; username unik; akun nonaktif tidak dapat memakai sesi lama. |
| AC-SUP-02 | SUP-02 | Pengguna dapat melihat/memperbarui profil sendiri (nama, email, kontak, foto sesuai desain); akses profil orang lain dibatasi; unggahan aman. |
| AC-SUP-03 | SUP-03 | Tambah, lihat, ubah, nonaktifkan petani; nama/kontak/alamat tersedia sesuai skema; histori transaksi tidak terhapus. |
| AC-SUP-04 | SUP-04 | Jenis sayur dapat dikelola; nama unik; jenis yang direferensikan transaksi terlindungi. |
| AC-SUP-05 | SUP-05 | Pasar dapat dikelola beserta lokasi dan jadwal pengiriman; transaksi lama tetap dapat ditelusuri. |
| AC-SUP-06 | SUP-06 | Stok tampil menurut jenis, asal petani dan lokasi operasional; penerimaan, pengiriman, penjualan, retur/waste/koreksi mengikuti aturan yang disetujui; transaksi bersamaan tidak menghasilkan stok negatif. |
| AC-SUP-07 | SUP-07 | Dashboard menampilkan data aktual yang relevan dengan role: penerimaan/distribusi, stok/pengiriman, omzet lapak, atau ringkasan pembayaran dan laporan Owner; data dibatasi hak akses. |
| AC-SUP-08 | SUP-08 | Login, perubahan penerimaan/harga, draf, approval/penolakan tercatat dengan pelaku dan waktu; sebelum/sesudah untuk revisi; Owner dapat memeriksa; rahasia tidak tercatat. |
| AC-SUP-09 | SUP-09 | Daftar persiapan, pasar tujuan, konfirmasi barang keluar dan status pengiriman dapat dilihat/diperbarui sesuai hak. Detail driver dan kendala mengikuti TBD-09. |
| AC-SUP-10 | SUP-10 | Konfirmasi kiriman, penjualan eceran, stok otomatis, riwayat, omzet harian dan catatan barang rusak/retur tersedia; cakupan pasar mengikuti TBD-07. |
| AC-SUP-11 | SUP-11 | Ruang lingkup SMTP untuk reset dan laporan otomatis dikonfirmasi; jika wajib, implementasi dan pengujian sesuai keputusan TBD-12; WebSocket opsional. |

NFR diterima melalui metode verifikasi bagian 11. Seluruh kriteria terkait TBD harus difinalkan sebelum pengujian fitur; data uji/seed tidak menggantikan database atau aturan bisnis.

## 14. Indikator keberhasilan produk

- Semua F01–F10 dan kebutuhan pendukung wajib memiliki traceability dan uji penerimaan lulus.
- Satu alur lengkap dari setoran sampai laporan dapat dijalankan empat role menggunakan data MySQL, tanpa edit manual database.
- Tidak ada cacat Critical terbuka (mis. stok negatif, pembayaran ganda, akses tanpa hak) pada rilis.
- Target NFR dinilai dengan bukti uji sesuai bagian 11; uptime perlu observasi setelah deployment.
- Pengguna dapat menjalankan tugas utama berdasarkan UAT dan pelatihan; baseline waktu kerja/kesalahan manual serta target pengurangannya masih TBD, tidak mengarang persentase.

## 15. Risiko, asumsi dan ketergantungan

| Risiko/asumsi | Dampak | Mitigasi |
|---|---|---|
| Asal petani hilang saat distribusi | Pembayaran keliru | Relasi sumber/lot; konfirmasi metode alokasi |
| Formula dan periode belum final | Nominal tidak sah | Blokir implementasi final sampai keputusan terdokumentasi |
| Stok, retur dan koreksi tidak konsisten | Stok negatif/duplikat | Ledger atau rancangan setara, transaksi atomik, uji konkurensi |
| Diagram dan role tidak selaras | Akses/scope salah | Review dan revisi terdokumentasi |
| Data sensitif dan bukti bayar | Kebocoran | RBAC, TLS, perlindungan storage, secret di luar Git |
| Infrastruktur, printer, koneksi dan timbangan | Gangguan operasi | PDF bon, backup/restore, uji perangkat; timbangan terkalibrasi |
| Integrasi tim | Konflik Git dan migrasi | PR ke develop, review, lockfile dan migrasi berurutan |

Asumsi SRS II.6: petani dan pasar terdaftar, staf terlatih, proses stabil, internet stabil, data historis tersedia bila migrasi diperlukan, server dan dukungan stakeholder tersedia. Dependensi: Git/GitHub, perangkat dan infrastruktur, keputusan bisnis, persetujuan desain, data uji non-sensitif.

## 16. Roadmap pengembangan

| Fase | Nama | Output utama |
|---|---|---|
| 0 | Requirements & Design Review | Temuan, TBD, roadmap |
| 1 | Project Planning & Documentation | PRD, todo, README, CONTRIBUTING, traceability, keputusan |
| 2 | Project Setup & Development Environment | React/Tailwind, Express, konfigurasi, health check, CI |
| 3 | Database Design & Implementation | ERD final, data dictionary, MySQL, migrasi, seed uji |
| 4 | Authentication & Authorization | JWT, RBAC, sesi, audit login |
| 5 | User Management & Profile | Manajemen akun dan profil |
| 6 | Master Data Management | Petani, jenis sayur, pasar |
| 7 | Penerimaan Sayur & Bon | Header/detail, validasi, cetak/PDF |
| 8 | Rekonsiliasi Penerimaan | Revisi sah, proteksi status, audit |
| 9 | Stock Management & Distribution | Stok, asal barang, distribusi |
| 10 | Penjualan Lapak & Sisa Sayur | Konfirmasi, penjualan, sisa/waste/retur |
| 11 | Farmer Payment Management | 11A kalkulasi, 11B approval, 11C pencairan, 11D riwayat |
| 12 | Dashboard, Reports & Audit | Dashboard, laporan, PDF/Excel, audit |
| 13 | API Integration & UI/UX Finalization | Integrasi end-to-end dan UI |
| 14 | Testing, Security & Bug Fixing | Unit/API/E2E, keamanan, kinerja, UAT |
| 15 | Docker Deployment | Compose, Apache, HTTPS, backup/restore |
| 16 | Final Documentation & Release | Manual, API, ERD, test report, tag v1.0.0 |

Teknologi utama sesuai SDD VII.3 dan IX.7: React, Tailwind CSS, Node.js, Express, MySQL 8.0, JWT, REST/JSON, Docker, Apache reverse proxy. Usulan Prisma ORM, Vite, Zod dan library tambahan akan dievaluasi/pin versi pada fase terkait. Arsitektur client-server berlapis: routes/middleware → controller → service → repository → MySQL. Monorepo diusulkan; belum ada source code.

## 17. Traceability terhadap SRS dan SDD

- [Matriks traceability](docs/requirements/traceability.md): sumber, Use Case, Class/Sequence/Activity/State Diagram, ERD, Physical Design, UI, fase dan rencana pengujian.
- [Keputusan desain](docs/decisions/design-review.md): REV-01–17, TBD, dampak dan status.
- [Todo](todo.md): tugas, penanggung jawab, dependency, acceptance criteria dan status.
- Referensi utama: SRS Bab I–VI (PDF 5–23), SDD Bab VII–XII (PDF 24–73), Hasil Peninjauan PDF 1–3. Dokumen sumber disimpan oleh tim; tidak disalin ke repository publik tanpa persetujuan.

## 18. Open decisions (TBD)

| ID | Keputusan | Alternatif/rekomendasi (belum disetujui) | Gate fase | Status |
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

Setiap keputusan harus mencantumkan jawaban konkret, tanggal, pemberi persetujuan, alasan, dampak SRS/SDD/database/API/UI/test. Checklist konfirmasi saja tidak menjadi bukti isi keputusan. Detail operasional yang belum tersedia tetap Open.

## 19. Revision history

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 0.1.0 | 2026-12-12 | Draft awal Fase 1 berdasarkan SRS/SDD dan roadmap | Menunggu review tim |
