# Panduan Kontribusi Kelompok 1

## Branch

- `main`: stabil; hanya perubahan rilis yang sudah diperiksa.
- `develop`: integrasi.
- `feature/nama-fitur`: pengembangan.
- `fix/nama-bug`: perbaikan.
- `docs/nama-dokumentasi`: dokumentasi.
- `test/nama-pengujian` dan `release/vX.Y.Z`: usulan tambahan untuk pengujian/rilis; gunakan setelah tim setuju.

Mulai pekerjaan dengan working tree bersih:

```sh
git switch develop
git pull --ff-only origin develop
git switch -c feature/nama-fitur
```

Gunakan `docs/project-planning` untuk Fase 1. Jangan bekerja langsung di main/develop. Hindari force push pada branch bersama. Jika konflik muncul, koordinasikan dengan anggota, jangan menghapus pekerjaan orang lain.

## Commit dan PR

- Satu commit untuk satu perubahan logis. Periksa `git diff` dan `git diff --staged`. Stage file yang relevan saja.
- Format Conventional Commits: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `build:`, `ci:`.
- Contoh: `docs: create initial product requirements document`.
- Push `git push -u origin nama-branch`. Buat PR dari branch kerja ke develop; main menerima PR rilis dari develop setelah review.
- Rekomendasi minimal satu reviewer selain pembuat. Aktifkan aturan branch/required checks jika tersedia pada konfigurasi GitHub; jika tidak, terapkan melalui kesepakatan tim.
- Jangan menyetujui PR sendiri sebagai pengganti review tim. Gunakan merge commit jika ingin mempertahankan riwayat commit granular. Hapus branch kerja hanya sesudah merge dan verifikasi.

## Template PR

```markdown
## Ringkasan
## ID TODO / requirement / keputusan terkait
## File yang diubah
## Cara menguji dan hasil aktual
## Risiko / TBD / perubahan desain
## Checklist
- [ ] Scope sesuai PRD/SRS/SDD
- [ ] Tidak ada rahasia atau data pribadi
- [ ] Test relevan lulus atau N/A dengan alasan
- [ ] PRD/todo/RTM diperbarui jika diperlukan
- [ ] Review diminta ke anggota lain
```

## Definition of Done

Fitur: acceptance criteria terpenuhi; code modular; database nyata; validation/error/security sesuai modul; test aktual lulus; tidak ada bug Critical; dokumentasi sinkron; commit/push/review. Dokumentasi-only: tidak perlu aplikasi/database/test runtime; cek Markdown, link internal, konsistensi ID, scope/TBD dan review. Jangan tandai Completed sebelum bukti yang relevan ada. Setelah merge, sinkronkan develop lokal dan lanjut fase berikutnya hanya setelah gate terpenuhi.

## Perubahan kebutuhan dan status

Catat keputusan pada design-review.md (jawaban, pemberi persetujuan, bukti, dampak), perbarui PRD/RTM/todo dan SRS/SDD tim jika perlu; commit terpisah. Todo memakai Not Started/In Progress/Completed, checklist hanya dicentang ketika selesai. Tambahkan bug/tugas baru dengan ID unik, jangan hapus riwayat. Penanggung jawab yang belum ditetapkan tetap TBD.

## Keamanan

Jangan commit `.env`, token, password, upload, dump DB, data riil, bukti transfer, atau dependency/build. `.env.example` hanya placeholder aman. Gunakan database terpisah untuk test. Jika rahasia telanjur masuk Git, cabut/rotasi segera; `.gitignore` saja tidak menghapus histori.
