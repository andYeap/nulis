# Cara menaruh situs ini di Vercel

Situs ini statis: HTML, CSS, dan Markdown dibaca oleh JavaScript di browser. Tidak ada build.

## Prasyarat

- Akun Vercel (gratis) atau repositori GitHub.
- Jika memakai CLI, pasang Vercel CLI: `npm install -g vercel`.

## Opsi 1: GitHub

1. Buat repositori baru dan kirim isi folder `site` ke repositori itu.
2. Di Vercel, pilih **Add New → Project**, impor repositori.
3. Framework preset: **Other**. Build command: kosong. Output directory: `.`.
4. Deploy. Vercel akan memberi URL seperti `project-nama.vercel.app`.

## Opsi 2: CLI

Dari folder `site`:

```bash
npx vercel login
npx vercel
npx vercel --prod
```

Ikuti pertanyaan CLI. Untuk deploy produksi, pilih team/scope yang sesuai.

## Catatan

- Halaman memuat `chapters/bab-1.md` sampai `chapters/bab-6.md` lewat `fetch`. Itu bekerja saat di-deploy; jika dibuka langsung lewat `file://`, browser dapat memblokir fetch. Untuk melihat lokal, jalankan `python3 -m http.server 8000` di folder `site`, lalu buka `http://localhost:8000`.
- Saya tidak bisa men-deploy untuk kamu karena CLI Vercel belum terpasang dan tidak ada login di perangkat ini. Butuh akun Vercel kamu atau GitHub yang kamu tunjukkan.
- Naskah lengkap 6 bab tersedia. Untuk versi lebih lanjut, tambahkan file `chapters/bab-7.md`, daftarkan di `index.html`, lalu ulang deploy.
