# KCIC Elevator & Escalator Asset Management — Version 1.1

Dashboard web statis untuk GitHub Pages, dengan data spesifikasi dari `List Elevator & Escalator.xlsx` (sheet HLM, KRW, PDG, TGR).

## Fitur
- Dashboard ringkasan aset dan distribusi per stasiun.
- Asset register, pencarian, filter, dan detail spesifikasi sumber.
- Update status operasional dan catatan aset.
- Maintenance log: preventive/corrective, uraian pekerjaan, vendor/teknisi, dan foto bukti.
- Laporan gangguan: tanggal, aset, kategori, gejala, pelapor/PIC, status penanganan, tindakan, waktu normal kembali, downtime, dan foto kondisi.
- Inspection & certification monitoring.
- Ekspor CSV dan backup/restore JSON.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Unggah seluruh isi folder ini ke root repository (`index.html`, `assets.js`, `assets.json`, `README.md`).
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.

## Catatan penyimpanan dan akses
Versi 1.1 adalah prototipe front-end. Data, termasuk foto yang sudah dikompres, disimpan di `localStorage` browser/perangkat. Artinya data tidak otomatis tersinkron antar pengguna/perangkat, dan foto ikut ukuran backup JSON. Gunakan backup berkala dan hindari menghapus data browser sebelum backup.

GitHub Pages hanya meng-host file statis; ia bukan database atau sistem login. Agar Manager, Deputy Manager, Engineer, dan Team Leader dari empat stasiun dapat login dan melihat/memperbarui data yang sama, tahap berikutnya harus menghubungkan aplikasi ke backend/database terpusat (misalnya Supabase atau Firebase), termasuk autentikasi, role-based access, database, dan cloud storage untuk foto. Jangan menaruh service-role key atau password database di file JavaScript publik. Backend perlu menerapkan aturan akses per role/stasiun.

Status operasional, riwayat gangguan, jadwal pemeliharaan, dan sertifikasi tidak diasumsikan dari workbook sumber; lengkapi berdasarkan data aktual.
