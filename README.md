# Nulis — Enam Bulan untuk Cinta

Situs statis: HTML, CSS, dan Markdown dibaca oleh JavaScript di browser. Tidak ada build.

Nama situs: **Nulis**.

## Tautan publik

- GitHub Pages: https://andyeap.github.io/nulis/
- Vercel: https://nulis-one.vercel.app/ (project `nulis`; `nulis.vercel.app` sudah dipakai orang lain, jadi Vercel menamai domain `nulis-one`)
- Repositori: https://github.com/andYeap/nulis

## Koleksi

Halaman `koleksi.html` adalah daftar karya: 3 novel, 4 novella, 20 cerita pendek, 15 puisi, dan 14 esej, total 56 karya. **Pasar Malam** (8 bab + 4 antologi), **Kota yang Berhenti** (6 bab), dan **Rumah untuk Bertahan** (6 bab) adalah novel; **Enam Bulan untuk Cinta** (6 bab), **Yang Pulang di Pulangan** (4 bab), **Ponsel di Bawah Taman** (4 bab), dan **Teman Lama, Hati Baru** (4 bab) adalah novella. Karya baru yang memakai pembaca `baca.html?work=...` tersimpan di `works/`. Ada juga halaman **Kutipan** berisi kutipan-kutipan singkat asli. Daftar lengkap karya ada di halaman Koleksi. Setiap karya punya halaman sendiri. Untuk menambah karya baru, buat halaman HTML di folder ini, tambah entri di `koleksi.html`, dan hubungkan ke halaman baca karya. Tautan **Koleksi** ada di halaman utama.

## Menaruh di GitHub Pages

1. Kirim isi folder ini ke branch `main`.
2. Di repositori: **Settings → Pages → Build and deployment**.
3. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Simpan. GitHub Pages akan membangun situs setelah beberapa detik.

## Menaruh di Vercel

1. Impor repositori `andYeap/nulis`.
2. Framework preset: **Other**. Build command: kosong. Output directory: `.`.
3. Deploy. Project `nulis` sudah tersimpan di Vercel.
4. Jika muncul halaman login Vercel, matikan **Deployment Protection** di **Settings → Deployment Protection** lalu redeploy.

## Catatan

- Halaman memuat `chapters/bab-1.md` sampai `chapters/bab-6.md` lewat `fetch`. Itu bekerja saat di-deploy; jika dibuka langsung lewat `file://`, browser dapat memblokir fetch. Untuk melihat lokal, jalankan `python3 -m http.server 8000` di folder `site`, lalu buka `http://localhost:8000`.
- Naskah lengkap 6 bab tersedia. Untuk versi lebih lanjut, tambahkan file `chapters/bab-7.md`, daftarkan di `index.html`, lalu ulang deploy.
- Nama project/URL: `nulis` (dipilih agar sesuai nama website).
- URL lama `andyeap.github.io/six-month-contract` dan project Vercel `six-month-contract` tidak lagi dipakai.