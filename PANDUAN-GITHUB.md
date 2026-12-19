# Panduan GitHub (versi mudah)

Isi dua workflow ada di chat dan di file `terbit.yml` serta `apk.yml`. Salin dari chat dengan tombol Salin di kotak kode.

## A. Pasang sekali saja
1. Buka repository `Kirana-berbakti`, ketuk **Add file > Create new file**.
2. Di kolom nama ketik `.github/workflows/terbit.yml`, tempel isi workflow pertama, lalu **Commit changes**.
3. Ulangi dengan nama `.github/workflows/apk.yml` dan isi workflow kedua.
4. Buat file baru bernama `unggah/.gitkeep` (isi kosong), lalu Commit.
5. Buka **Settings > Pages**, pada **Source** pilih **GitHub Actions**.

## B. Unggah game lewat ZIP
1. Buka folder `unggah`, ketuk **Add file > Upload files**.
2. Pilih `kirana-berbakti.zip`, lalu Commit.
3. Buka tab **Actions**, tunggu tanda centang hijau, lalu buka link game.

## C. Bangun APK
1. Tab **Actions**, pilih **Bangun APK**, ketuk **Run workflow**.
2. Tunggu sekitar 5 sampai 10 menit sampai hijau.
3. Buka proses yang selesai, turun ke **Artifacts**, unduh `kirana-berbakti-apk`, ekstrak, lalu pasang APK-nya.

APK ini untuk dipakai sendiri atau keluarga, bukan untuk Play Store. Tombol Unduh di dalam APK mungkin tidak berfungsi; pakai versi web untuk itu.

## D. Menambah gambar
- Termudah: kirim gambar ke saya di chat (tombol + atau klip kertas) beserta judul dan pesan moralnya.
- Dari dalam game: Main Game, pilih mode, ketuk **Tambah Gambar Sendiri**.
- Lewat repository: taruh gambar di folder `gambar/` dan isi `gambar/daftar.json`:
```json
[
  {"file": "nama-gambar.jpg", "name": "Judul Gambar", "msg": "Pesan moral."}
]
```
