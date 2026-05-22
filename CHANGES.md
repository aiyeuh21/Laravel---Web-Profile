# Changelog 🎉

> Ringkasan perubahan utama dan panduan singkat untuk versi ini.

**Versi**: 1.0 — **Tanggal**: 2026-05-21

## Daftar Isi

- [Sorotan](#sorotan)
- [Perubahan (Kategori)](#perubahan-kategori)
- [Cara Pakai](#cara-pakai)
- [Setup Database](#setup-database)
- [Rekomendasi Keamanan](#rekomendasi-keamanan)
- [File yang Diubah](#file-yang-diubah)

---

## Sorotan

- ✨ Role-based auth: Tambah kolom `role` (admin & user)
- 🛠️ Admin dapat melakukan CRUD untuk `Jasa`/`Services`
- 📱 Order via WhatsApp untuk pengguna biasa (pre-fill pesan)
- 🎨 Perbaikan UI: hero image, overlay, dan tombol yang konsisten

## Perubahan (Kategori)

<details>
<summary><strong>Added</strong> — fitur baru</summary>

- `role` pada tabel `users` (default: `user`)
- Seeder akun `admin` dan `test` untuk pengujian cepat
</details>

<details>
<summary><strong>Changed</strong> — perbaikan & refactor</summary>

- Tambahkan `role` ke `app/Models/User.php` dan default attribute
- Atur register flow agar user baru mendapat `role: user`
- UI: perbaikan hero, overlay, dan tombol pada halaman depan
- Tampilan `services/index` dan `services/show` menyesuaikan role
</details>

<details>
<summary><strong>Fixed</strong> — bug kecil & akses</summary>

- Proteksi route/controller untuk tindakan admin (403 untuk non-admin)
- Hapus duplikasi HTML pada halaman kontak
</details>

## Cara Pakai

**Untuk Admin**

1. Login:
   - Email: `admin@example.com`
   - Password: `secret123`

2. Masuk ke menu _Jasa_ untuk membuat/edit/hapus layanan.

**Untuk Pengguna Biasa**

1. Daftar akun baru (otomatis mendapat `role: user`).
2. Buka menu _Jasa_, klik _Pesan_ untuk menghubungi via WhatsApp.

Pesan yang terbuka di WhatsApp otomatis berisi: "saya tertarik menggunakan jasa {service_name}"

## Setup Database

Jalankan perintah berikut setelah deploy:

```bash
php artisan migrate
php artisan db:seed
```

Ini akan menambahkan kolom `role` dan membuat akun test/admin.

## Rekomendasi Keamanan

- Ganti password admin segera setelah login pertama.
- Terapkan middleware berbasis role pada route untuk proteksi ekstra.
- Tambahkan policy/authorization untuk operasi pada `Service`.
- Pertimbangkan integrasi resmi WhatsApp API jika ingin otomatisasi pesan.

## File yang Diubah

- database/migrations/2026_05_21_000005_add_role_to_users_table.php (NEW)
- app/Models/User.php
- app/Http/Controllers/Auth/RegisterController.php
- app/Http/Controllers/ServiceController.php
- database/seeders/DatabaseSeeder.php
- resources/views/services/index.blade.php
- resources/views/services/show.blade.php
- resources/views/index.blade.php
- resources/views/contact.blade.php
- public/css/style.css

---

Jika Anda mau, saya bisa:

- Menambahkan badge versi/ci otomatis di atas
- Mengubah gaya penulisan menjadi bahasa Inggris
- Menyusun release notes terpisah per fitur

Lihat file di [CHANGES.md](CHANGES.md)
