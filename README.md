# KIRANA Anak yang Berbakti

Game edukasi berbasis web tentang berbakti kepada orang tua. Dibuat oleh **KIRANA CANTIK**.

Mainkan: https://princess-kirana.github.io/Kirana-berbakti/

## Isi game
- 14 mode: puzzle (geser, tukar, seret, putar, gelap), pasangkan kartu, tebak gambar, cari beda, benar atau salah, kuis tema, tangkap kebaikan, jalan cerita, susun kata, urutkan kegiatan, tantangan keluarga, tantangan harian.
- Belajar: cara berbakti, doa untuk orang tua, doa harian, berbakti kepada orang tua yang telah wafat, hadis, kisah teladan.
- Berbuat baik: amalan harian, kirim doa, pesan orang tua (tulis dan rekam suara), kartu ucapan, jurnal keluarga, catatan.
- Profil, lencana, toko poin, kalender kebaikan, papan skor, mode orang tua (PIN).
- Bisa dipasang di HP dan dibuka tanpa internet.

## Daftar file
| File | Fungsi |
|---|---|
| `index.html` | Seluruh game (gambar sudah tertanam) |
| `sw.js` | Service worker agar bisa dibuka tanpa internet |
| `manifest.json` | Data aplikasi untuk dipasang di HP |
| `icon-192.png`, `logo.png` | Ikon dan logo |
| `gambar/daftar.json` | Daftar gambar puzzle tambahan (opsional) |
| `audio/<kode>.mp3` | Audio bacaan doa (opsional) |

## Cara unggah
1. Buka repository `Kirana-berbakti` di GitHub.
2. Unggah (timpa) semua file di atas.
3. Pastikan Settings > Pages memakai branch `main` dan folder `/ (root)`.
4. Tunggu beberapa menit, lalu buka link game. Bila tampilan lama masih muncul, tutup dan buka lagi, atau hapus data situs di browser.

## Unggah otomatis dan APK
Lihat `PANDUAN-GITHUB.md` untuk workflow ekstrak ZIP, penerbitan otomatis, dan pembuatan APK Android.

## Menambah gambar puzzle
1. Taruh gambar JPG, PNG, atau WebP di folder `gambar/`.
2. Isi `gambar/daftar.json`:
```json
[
  {"file": "nama-gambar.jpg", "name": "Judul Gambar", "msg": "Pesan moral setelah puzzle selesai."}
]
```

## Audio bacaan doa (opsional)
Taruh file di folder `audio/` dengan nama sesuai kode doa: `ampun`, `isra`, `ibrahim`, `ahqaf`, `nuh`, `sapu`, `jm`, `jf`, `fatihah`, `bangun`, `tidur`, `makan`, `selesaimakan`, `keluar`, `kendaraan`. Contoh: `audio/isra.mp3`. Gunakan rekaman yang boleh dipakai dan benar bacaannya.

## Sinkron GitHub
Catatan, skor, nama, pesan tertulis, dan data amalan disimpan ke `data/kirana-data.json` lewat token GitHub (fine-grained, hanya repository ini, izin Contents: Read and write, masa berlaku singkat). Repository publik dapat dibaca siapa saja, jadi jangan menulis rahasia di catatan. Rekaman suara dan foto jurnal tidak diunggah.

## Papan skor online (opsional)
Memakai Firebase Realtime Database milik sendiri. Petunjuk dan aturan database ada di menu Pengaturan di dalam game. Gunakan nama panggilan saja.

## Catatan penting
- Doa, hadis, dan kisah di game perlu ditinjau oleh ustaz atau guru agama sebelum disebarkan luas. Gunakan menu Tentang > Peninjauan Konten.
- Data pemain tersimpan di browser masing-masing. Gunakan Ekspor Cadangan di Pengaturan sebelum mengganti perangkat.

## Kritik dan saran
WhatsApp: 0856-0498-7866 (atau lewat menu Tentang & Saran di dalam game).
