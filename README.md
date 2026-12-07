# QIRA'ATI (قِرَاءَتِي)

Website latihan Maharah Qira'ah dengan antarmuka berbahasa Indonesia dan materi bacaan serta soal pilihan ganda dalam bahasa Arab.

## Isi project
- `index.html` — struktur halaman website.
- `styles.css` — desain dominan pink, responsif, dan font Times New Roman.
- `app.js` — 20 bacaan (7 pemula, 7 menengah, 6 lanjutan), masing-masing dengan 5 soal pilihan ganda, penilaian otomatis, kosakata, dan riwayat Local Storage.
- `vercel.json` — konfigurasi ringan untuk deployment Vercel.

## Menjalankan di komputer
Buka `index.html` di browser, atau buka folder project di VS Code dan jalankan dengan ekstensi Live Server.

## Upload ke GitHub
1. Buat repository baru di GitHub, misalnya `qiraati`.
2. Ekstrak ZIP project ini.
3. Masuk ke folder hasil ekstrak.
4. Upload **isi folder ini** ke halaman utama repository GitHub. Pastikan `index.html`, `styles.css`, `app.js`, `vercel.json`, dan `README.md` terlihat langsung di halaman utama repository (bukan berada di dalam folder tambahan).
5. Klik **Commit changes**.

## Deploy ke Vercel
1. Buka https://vercel.com dan masuk menggunakan akun GitHub.
2. Klik **Add New → Project**.
3. Pilih repository `qiraati`, lalu klik **Import**.
4. Pada Framework Preset, pilih **Other**.
5. Biarkan **Build Command** dan **Output Directory** kosong/default. Karena ini website HTML, CSS, dan JavaScript statis, tidak perlu menjalankan build.
6. Pastikan **Root Directory** adalah `./` (folder utama repository), lalu klik **Deploy**.
7. Setelah deployment selesai, buka alamat website yang diberikan Vercel.

## Jika website belum menampilkan perubahan
- Pastikan file `index.html`, `styles.css`, dan `app.js` yang baru sudah masuk ke repository GitHub.
- Di Vercel, buka project → **Deployments**. Pastikan deployment terbaru berstatus **Ready**.
- Buka alamat website lalu lakukan hard refresh dengan `Ctrl + Shift + R`.

## Catatan
Riwayat latihan disimpan di Local Storage browser masing-masing pengguna. Data tidak otomatis tersinkron antarperangkat atau antarbrowser.
