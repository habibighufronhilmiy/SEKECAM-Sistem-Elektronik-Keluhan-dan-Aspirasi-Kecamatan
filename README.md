# SEKECAM (SIPEKA) — Sistem Elektronik Keluhan dan Aspirasi Kecamatan

Aplikasi web untuk menampung, memverifikasi, dan menindaklanjuti pengaduan, keluhan, serta aspirasi masyarakat tingkat kecamatan. Masyarakat mengirim laporan, petugas menangani, admin mengelola dan memantau laporan.

![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Pest](https://img.shields.io/badge/Pest-4-FF6B6B)
![AI](https://img.shields.io/badge/AI-Groq-F55036)

## Fitur

### Publik (tanpa login)

- Landing page informasi layanan
- Lacak status pengaduan dengan kode unik
- Lihat pengumuman, hasil voting, FAQ, dan halaman tentang

### Masyarakat

- Registrasi, login, login Google, dan reset password via email
- Buat, lihat, edit, dan kirim pengaduan (draft) dengan upload foto
- Pantau riwayat status dan tanggapan petugas
- Tambahkan tanggapan sendiri pada pengaduan
- Rating layanan setelah pengaduan selesai
- Unduh pengaduan dalam PDF
- Voting, notifikasi in-app, dan kritik & saran
- Kelola profil dan ganti password

### Petugas

- Daftar pengaduan yang ditugaskan
- Verifikasi, proses, dan selesaikan pengaduan
- Beri tanggapan dan kelola kritik & saran
- Buat pengumuman dan voting

### Admin

- Dashboard statistik per role
- Manajemen user (CRUD + role) dan kategori pengaduan
- Lihat semua pengaduan, tugaskan petugas, dan hapus data
- Laporan pengaduan + export PDF
- Audit trail aktivitas admin
- Kelola pengumuman, voting, dan kritik & saran

### Pendukung

- Verifikasi teks & foto pengaduan otomatis via Groq API (fallback ke verifikasi manual)
- Notifikasi email (welcome, pengaduan dibuat, pengumuman) via Brevo
- Dark mode dan layout responsif

## Integrasi AI

SEKECAM memakai AI untuk memverifikasi pengaduan sebelum diproses petugas:

```
Pengaduan (teks + foto)
        │
        ▼
GeminiService ──► Groq API
        │         ├── llama-3.3-70b-versatile  (teks)
        │         └── llama-4-scout            (teks + foto)
        ▼
Status verifikasi + alasan
```

- Teks dan foto diperiksa apakah relevan dengan pengaduan masyarakat.
- Ada retry dan fallback manual: jika API gagal/kuota habis, pengaduan tetap bisa diverifikasi petugas.
- API key hanya dibaca dari environment (`GROQ_API_KEY`), tidak pernah ditulis di kode atau repo.
- Fitur AI otomatis nonaktif jika `GROQ_API_KEY` kosong.

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Backend | Laravel 13, PHP 8.3 |
| Database | MySQL 8 (produksi) / SQLite (default & testing) |
| Frontend | Blade, Tailwind CSS 4, Vite 8, JavaScript vanilla |
| Auth | Session, role-based (masyarakat/petugas/admin), Google OAuth via Socialite |
| Email | Brevo API (Symfony Brevo Mailer) |
| AI verifikasi | Groq API (`llama-3.3-70b-versatile`, `llama-4-scout` untuk foto) |
| PDF | barryvdh/laravel-dompdf |
| Testing | Pest 4 + PHPUnit 12 |
| Deployment | Docker / Railway |

## Kebutuhan

- PHP 8.3+ (BCMath, Ctype, Fileinfo, JSON, Mbstring, OpenSSL, PDO, Tokenizer, XML, cURL, GD, Exif, ZIP)
- Composer 2
- Node.js 20+ dan npm
- MySQL 8 (opsional; default SQLite)

## Instalasi

```bash
# 1. Dependensi
composer install
npm install

# 2. Environment
cp .env.example .env
php artisan key:generate

# 3. Database — pilih salah satu
# Opsi A: SQLite (paling cepat)
touch database/database.sqlite

# Opsi B: MySQL (ubah DB_* di .env)
# DB_CONNECTION=mysql
# DB_DATABASE=sekecam
# DB_USERNAME=root
# DB_PASSWORD=

# 4. Migrasi, data demo, dan storage
php artisan migrate --seed
php artisan storage:link

# 5. Build asset & jalankan
npm run build
php artisan serve
```

Atau jalankan setup dependensi dan build sekaligus:

```bash
composer setup
php artisan migrate --seed
```

Development dengan server, queue, log, dan Vite sekaligus:

```bash
composer dev
```

## Akun Demo

Dibuat oleh `php artisan migrate --seed` (password: `password`):

| Role | Email |
| --- | --- |
| Admin | `admin@sekecam.test` |
| Petugas | `petugas1@sekecam.test` |
| Masyarakat | `masyarakat1@sekecam.test` |

## Environment Penting

```env
# AI verifikasi pengaduan
GROQ_API_KEY=

# Email (Brevo)
MAIL_MAILER=brevo
MAIL_FROM_ADDRESS=
BREVO_API_KEY=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=${APP_URL}/auth/google/callback
```

Jika kunci AI/email kosong, fitur verifikasi otomatis dan pengiriman email tidak aktif; pengaduan tetap bisa diproses manual.

## Struktur Proyek

```
app/
├── Http/
│   ├── Controllers/    # Auth, pengaduan, voting, laporan, dll.
│   └── Middleware/     # Role & akses
├── Models/             # Pengaduan, Tanggapan, Voting, Notifikasi, dll.
├── Services/           # Verifikasi AI (Groq) dan layanan pendukung
├── Mail/               # Email notifikasi
└── View/               # Blade component layout
database/
├── migrations/         # Skema database
└── seeders/            # Akun & data demo
resources/views/        # Blade: landing, dashboard, pengaduan, admin
routes/web.php          # Seluruh route web
docs/                   # Laporan teknis (Markdown & PDF)
docker/                 # Konfigurasi container
```

## Testing

```bash
php artisan test
# atau
composer test
```

## Deployment

Repo menyertakan `Dockerfile` dan konfigurasi `docker/` untuk deploy di Railway atau host Docker lain.

1. Set environment produksi (`APP_ENV=production`, `APP_DEBUG=false`, `APP_KEY`, kredensial database, `GROQ_API_KEY`, `BREVO_API_KEY`).
2. Jalankan migrasi saat deploy: `php artisan migrate --force`.
3. Jalankan `php artisan storage:link` dan `php artisan config:cache`.
4. Arahkan document root ke `public/`.

Catatan: penyimpanan file memakai disk lokal, sehingga pada platform dengan filesystem ephemeral (mis. Railway) upload bisa hilang saat redeploy. Gunakan object storage untuk produksi jangka panjang.

## Keamanan

- `.env` tidak di-commit; repo hanya menyertakan `.env.example` berisi placeholder.
- API key Groq, Brevo, dan Google hanya dibaca dari environment.
- Contoh konfigurasi di `docs/` memakai nilai tersamar (`gsk_...`, `xkeysib-...`), bukan kunci asli.
- Jangan pernah menaruh kunci asli di README, issue, atau screenshot.

## Dokumentasi Tambahan

- [docs/laporan-teknis-sekeam.md](docs/laporan-teknis-sekeam.md) — laporan teknis lengkap
- [docs/laporan-teknis-sekeam.pdf](docs/laporan-teknis-sekeam.pdf) — versi PDF

## Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan portofolio.
