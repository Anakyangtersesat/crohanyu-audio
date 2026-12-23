# crohanyu-audio

Paket audio untuk aplikasi Crohanyu, diunduh dari dalam aplikasi per level HSK.

- `packs/catalog.json`: daftar paket (id, level, ukuran, SHA-256).
- `packs/hsk<N>.zip`: `official/<key>.ogg` (rekaman resmi buku HSK Standard Course, dipotong per kalimat/kata) dan `tts/<key>.ogg` (suara sintesis untuk teks lain).
  `<key>` = 16 karakter pertama MD5 dari Hanzi + huruf/angka teksnya (lihat `AudioKey` di aplikasi).
