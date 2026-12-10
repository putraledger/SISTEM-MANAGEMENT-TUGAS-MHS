<div align="center">

<img src="docs/screenshots/02-dashboard.webp" alt="Dashboard mahasiswa SIMATU" width="100%" />

# SIMATU

**Sistem manajemen tugas akademik dengan notifikasi Telegram.**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-087ea4?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Prisma](https://img.shields.io/badge/Prisma-6-2d3748?logo=prisma&logoColor=white)](https://www.prisma.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169e1?logo=postgresql&logoColor=white)](https://supabase.com)

</div>

---

Tugas kuliah tersebar di grup chat, papan tulis, dan pesan pribadi. Mahasiswa
melewatkan tenggat, dosen sulit memeriksa siapa yang sudah mengumpulkan, dan
rekap nilai dikerjakan manual. SIMATU menyatukan seluruh alur itu dalam satu
sistem dengan tiga peran: mahasiswa, dosen, dan admin.

**Demo live:** <https://sistem-management-tugas-mhs.vercel.app>

## Daftar isi

- [Fitur](#fitur)
- [Tangkapan layar](#tangkapan-layar)
- [Teknologi](#teknologi)
- [Menjalankan proyek](#menjalankan-proyek)
- [Akun demo](#akun-demo)
- [Struktur proyek](#struktur-proyek)
- [Catatan](#catatan)

## Fitur

**Mahasiswa**

- Dashboard beban SKS, tugas aktif, dan tenggat terdekat
- Daftar mata kuliah yang diambil
- Pengumpulan tugas beserta lampiran
- Melihat nilai dan evaluasi
- Notifikasi tugas baru dan pengumuman
- Menghubungkan akun ke bot Telegram lewat Chat ID
- Halaman keamanan akun untuk mengganti kata sandi

**Dosen**

- Daftar mata kuliah yang diampu
- Membuat tugas beserta tenggat
- Memeriksa pengumpulan dan memberi nilai
- Menyampaikan pengumuman ke kelas

**Admin**

- Manajemen fakultas, program studi, dan semester
- Manajemen akun mahasiswa, dosen, dan admin
- Penentuan dosen pengampu
- Audit log aktivitas
- Migrasi semester otomatis

## Tangkapan layar

| Login multi-peran | Dashboard mahasiswa |
| :---: | :---: |
| ![Login](docs/screenshots/01-login.webp) | ![Dashboard](docs/screenshots/02-dashboard.webp) |

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Framework | Next.js 16 App Router, React 19, TypeScript |
| Antarmuka | Tailwind CSS v4, shadcn/ui, Recharts |
| Basis data | PostgreSQL (Supabase) dengan Prisma ORM |
| Autentikasi | NextAuth dengan kredensial dan pemilihan peran |
| Berkas | Supabase Storage untuk lampiran tugas |
| Notifikasi | Telegram Bot API |
| Ekspor | Excel (xlsx) dan PDF (@react-pdf/renderer) |
| Deploy | Vercel |

Model data utama: `fakultas`, `prodi`, `semester`, `mahasiswa`, `dosen`,
`admin`, `mata_kuliah`, `dosen_pengampu`, `enrollment`, `tugas`, `submission`,
`nilai`, `pengumuman`, `notifikasi`, `telegram_link`, `audit_log`.

## Menjalankan proyek

**Prasyarat:** Node.js 20+, PostgreSQL atau proyek Supabase, dan bot Telegram
(opsional untuk notifikasi).

1. **Clone dan pasang dependensi**

   ```bash
   git clone https://github.com/putraledger/SISTEM-MANAGEMENT-TUGAS-MHS.git
   cd SISTEM-MANAGEMENT-TUGAS-MHS
   npm install
   ```

2. **Siapkan environment**

   Salin `.env.example` menjadi `.env`, lalu isi:

   ```env
   DATABASE_URL="postgresql://USER:PASSWORD@HOST:6543/postgres?pgbouncer=true"
   DIRECT_URL="postgresql://USER:PASSWORD@HOST:5432/postgres"
   NEXTAUTH_SECRET="string-acak-panjang"
   NEXTAUTH_URL="http://localhost:3000"
   NEXT_PUBLIC_SUPABASE_URL="https://xxxx.supabase.co"
   NEXT_PUBLIC_SUPABASE_ANON_KEY="anon-key"
   TELEGRAM_BOT_TOKEN=""
   ```

   `DATABASE_URL` memakai koneksi pooler Supabase (port 6543), sedangkan
   `DIRECT_URL` dipakai Prisma untuk migrasi (port 5432).

3. **Siapkan database**

   ```bash
   npx prisma generate
   npx prisma migrate deploy
   npx prisma db seed
   ```

   Jika `db seed` gagal karena `ts-node`, jalankan:

   ```bash
   npm install -D ts-node
   npx ts-node --compiler-options "{\"module\":\"CommonJS\"}" prisma/seed.ts
   ```

4. **Jalankan aplikasi**

   ```bash
   npm run dev
   ```

   Buka <http://localhost:3000>.

## Akun demo

Pilih peran yang sesuai di halaman login. Akun dibuat oleh `prisma/seed.ts`.

| Peran | Identifier | Password |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Dosen | `12345678901` (NIDN) | `dosen123` |
| Mahasiswa | `1234567890` (NIM) | `mahasiswa123` |

Data seed mencakup beberapa fakultas, program studi, mata kuliah, dan akun
mahasiswa untuk setiap program studi.

## Struktur proyek

```
prisma/
  schema.prisma      Model dan relasi
  seed.ts            Data awal: admin, dosen, mahasiswa, mata kuliah
src/
  app/
    admin/           Halaman dan aksi admin
    dosen/           Halaman dosen
    mahasiswa/       Halaman mahasiswa
    login/           Login multi-peran
    api/             Route handler
  components/        Komponen antarmuka
  lib/               Prisma, auth, Supabase, Telegram, ekspor
```

## Catatan

- Notifikasi Telegram bersifat opsional. Tanpa `TELEGRAM_BOT_TOKEN`, pesan
  dilewati dan hanya dicatat di database.
- Supabase dipakai untuk database PostgreSQL dan penyimpanan lampiran.
- Demo live memakai data uji, bukan data akademik sebenarnya.

---

Dibuat oleh **Putra Ari Satria** ·
[Portofolio](https://putraari.vercel.app) ·
[GitHub](https://github.com/putraledger)
