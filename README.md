# anugrahsejahtera.github.io

Halaman unduhan uji coba RANCANG **sudah pindah** ke **https://aplikasirancang.com/unduh/**.

`index.html` di repo ini hanya halaman pengalihan:

- meneruskan query string dan hash apa adanya, termasuk `?t=TOKEN` dari email unduhan yang sudah terkirim dan `?utm_source=...` dari tautan promosi;
- bila pengunjung datang dari situs lain tanpa `utm_source`/`src`, nama situs asal ditambahkan sebagai `src` agar pencatatan sumber pendaftar tetap benar;
- memakai `location.replace` (JavaScript), `meta refresh` (cadangan tanpa JavaScript), tautan manual, `<link rel="canonical">`, dan `noindex`.

Formulir pendaftar (Apps Script "Link Bio - Pendaftar") dan tombol unduhan kini ada di halaman baru. Berkas exe tetap diunduh dari
GitHub Releases `anugrahsejahtera/rancang-unduh`.

Jangan hapus repo ini: tautan lama (bio Instagram, pesan WhatsApp, email yang sudah terkirim) masih mengarah ke sini.
