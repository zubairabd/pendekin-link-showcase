# Pendekin Link - SMA Future Gate

Aplikasi penyingkat URL (Shortlink) dan Pengelola Grup Link berbasis web yang dirancang khusus untuk Keluarga Besar SMA Future Gate. Aplikasi ini menyediakan manajemen link yang aman, kustomisasi alias, proteksi kata sandi, hingga analitik statistik klik.

![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=for-the-badge&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?style=for-the-badge&logo=tailwind-css)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma)
![Vercel](https://img.shields.io/badge/Vercel-Deployment-000000?style=for-the-badge&logo=vercel)

**Live Demo:** [https://pendekin-link.vercel.app/](https://pendekin-link.vercel.app/)

## Fitur Utama

- **Manajemen Shortlink (CRUD):** Membuat, melihat, mengedit, dan menghapus link yang dipendekkan.
- **Kustomisasi Alias & Icon:** Menentukan alias URL sesuai keinginan serta menambahkan icon/emoji visual pada link.
- **Pengelompokan Link (Group Manager):** Menggabungkan beberapa link ke dalam satu grup halaman khusus (misal: `/g/pembinaan`).
- **Proteksi Kata Sandi (Password Protection):** Pengamanan akses link atau grup link menggunakan enkripsi password (Bcrypt).
- **Auto Logout On Close:** Pengamanan akses akun di mana sesi login otomatis berakhir (*Session Cookie*) saat jendela browser ditutup.
- **Masa Kedaluwarsa Link (Expiration Date):** Fitur untuk mengatur waktu aktif link atau membuatnya berlaku selamanya.
- **QR Code Generator:** Pembuatan QR code otomatis untuk setiap shortlink yang berhasil dibuat.
- **Analitik Klik (Click Analytics):** Pelacakan total klik, statistik harian, perangkat (device), dan browser yang digunakan pengunjung.
- **Tampilan Dashboard Responsif:** Dilengkapi dengan sistem tab (Daftar Shortlink & Grup Link) serta pengatur jumlah tampilan item (5, 10, 15, 20, atau Semua).

## Teknologi yang Digunakan

- **Framework:** Next.js (App Router)
- **Bahasa Pemrograman:** TypeScript
- **Styling:** Tailwind CSS
- **Database & ORM:** PostgreSQL / MySQL dengan Prisma ORM
- **Autentikasi:** NextAuth.js / Auth.js (Session-based JWT)
- **Enkripsi:** Bcryptjs
- **Iconry:** Lucide React

## Struktur Folder Utama

```text
├── app/
│   ├── actions/          # Server Actions untuk manajemen link & grup
│   ├── g/[alias]/        # Halaman publik untuk Grup Link
│   ├── [alias]/          # Handler pengalihan (redirect) shortlink
│   ├── page.tsx          # Halaman utama (Dashboard)
│   └── layout.tsx        # Layout utama aplikasi
├── components/           # Komponen UI (Form, Table, Tabs, Modal)
├── lib/                  # Konfigurasi Prisma client & utility
└── prisma/               # Skema database (schema.prisma)
```

## Cara Akses & Panduan Git

```bash

# 1. Klon repositori dan masuk ke folder proyek
git clone [https://github.com/USERNAME/NAMA-REPO.git](https://github.com/USERNAME/NAMA-REPO.git)
cd NAMA-REPO

# 2. Instal seluruh dependensi
npm install

# 3. Buat file .env lalu isi variabel berikut:
# DATABASE_URL="postgresql://user:password@localhost:5432/dbname"
# AUTH_SECRET="buat_string_rahasia_bebas_di_sini"
# NEXTAUTH_URL="http://localhost:3000"

# 4. Sinkronisasi database dan jalankan server lokal
npx prisma db push
npm run dev

# ==========================================
# Panduan Git & Deployment
# ==========================================

# 5. Inisialisasi dan unggah pertama kali ke GitHub (Initial Push)
git init
git add .
git commit -m "Initial commit - Pendekin Link SMA Future Gate"
git branch -M main
git remote add origin [https://github.com/USERNAME/NAMA-REPO.git](https://github.com/USERNAME/NAMA-REPO.git)
git push -u origin main

# 6. Perintah untuk memperbarui kode di masa mendatang
git add .
git commit -m "Update konfigurasi session cookie auto logout & UI"
git push
```
