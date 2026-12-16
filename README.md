# KCIC Elevator & Escalator Asset Management

Dashboard web statis untuk GitHub Pages. Data spesifikasi diimpor dari `List Elevator & Escalator.xlsx` (sheet HLM, KRW, PDG, TGR).

## Isi aplikasi
- Dashboard ringkasan aset dan distribusi per stasiun.
- Asset register dengan pencarian dan filter stasiun/jenis/status.
- Detail spesifikasi teknis sesuai data sumber.
- Input status operasional, catatan kondisi, maintenance log, dan data sertifikasi.
- Ekspor CSV dan backup/restore JSON.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `kcic-elevator-escalator-asset`.
2. Unggah `index.html`, `assets.js`, dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment. GitHub akan menampilkan alamat website Pages pada halaman Settings → Pages.

## Catatan penting
- Aplikasi ini tidak memerlukan server atau database backend untuk mulai digunakan.
- Perubahan status, catatan maintenance, dan sertifikasi tersimpan di `localStorage` browser/perangkat yang digunakan. Data tersebut **tidak otomatis tersinkron antar pengguna/perangkat**.
- Gunakan menu **Backup Data** secara berkala. File backup dapat dipindahkan dan dimuat kembali melalui **Restore Backup**.
- Untuk penggunaan multi-user dan penyimpanan terpusat, aplikasi perlu dikembangkan lebih lanjut dengan backend/database serta autentikasi.
- Status operasional dan data sertifikasi tidak diisi secara asumtif; default status adalah “Belum diinput”.
