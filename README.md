# Unit Converter — Aplikasi Konversi Satuan Berbasis Laravel

Aplikasi web konversi satuan untuk kategori **Panjang (Length)**, **Berat (Weight)**, dan **Suhu (Temperature)** yang dibangun menggunakan framework Laravel dengan pemrosesan sisi server (*server-side processing*), arsitektur berlapis (*Route-Controller-Service-Blade*), validasi fisika ketat, serta pengujian otomatis.

## Instalasi & Menjalankan Lokal
1. `composer install && npm install`
2. `Copy-Item .env.example .env && php artisan key:generate`
3. Pastikan pada `.env` diatur: `SESSION_DRIVER=file` dan `CACHE_STORE=file`
4. `npm run build`
5. `php artisan serve` (buka `http://127.0.0.1:8000`)

## Menjalankan Automated Test
```bash
php artisan test
```
