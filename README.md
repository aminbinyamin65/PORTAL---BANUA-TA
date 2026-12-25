# Portal Masyarakat Kebudayaan BANUA’TA

Paket staging untuk publikasi statis melalui GitHub Pages.

## Isi
- `index.html` — Portal publik BANUA’TA (file HTML mandiri dengan aset gambar tertanam).
- `.nojekyll` — menonaktifkan pemrosesan Jekyll untuk file statis.

## Konfigurasi API
Portal menggunakan Google Apps Script Web App aktif yang ditetapkan pengelola:
`https://script.google.com/macros/s/AKfycbxZngvwJbcHww5gbBugc9ESebWXi7tmEjFAeLA2TS_2AGEMHnQKmZHHushnVvcEKzqm6g/exec`

Sebelum dipublikasikan, pastikan deployment tersebut memiliki seluruh endpoint Portal, termasuk endpoint `bantuan_layanan` setelah backend CMS Bantuan Layanan disetujui dan dipasang.

## Publikasi
1. Buat repositori publik khusus, misalnya `portal-banuata`.
2. Unggah `index.html`, `.nojekyll`, dan `README.md` ke root branch `main`.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu simpan.
6. Tunggu proses build/deploy selesai dan gunakan URL `https://<username>.github.io/portal-banuata/`.

Jangan mengunggah Code.gs, Dashboard Admin, kredensial, atau data internal ke repositori publik. GitHub Pages hanya meng-host file statis; backend tetap berada di Google Apps Script.
