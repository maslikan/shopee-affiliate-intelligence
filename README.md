# Shopee Affiliate Intelligence

Dashboard pribadi untuk mengimpor dan menganalisis laporan Shopee Affiliate.

## MVP saat ini
- Login dan pendaftaran email/password melalui Supabase Auth.
- Impor CSV, XLSX, dan XLS.
- Pemetaan kolom laporan secara manual sebelum impor.
- Ringkasan klik, pesanan, penjualan, komisi, rasio klik-ke-pesanan.
- Riwayat impor.
- Tampilan responsif untuk ponsel dan desktop.

## Arsitektur
- Frontend: HTML, CSS, JavaScript statis (dapat di-host di GitHub Pages).
- Database dan autentikasi: Supabase.
- Akses data: Supabase publishable key di browser + Row Level Security (RLS).
- Tidak menyimpan password Shopee, OTP, cookie, atau melakukan transaksi Shopee.

## Menjalankan
Buka repository Settings → Pages → Deploy from a branch → pilih `main` dan folder `/ (root)`. Tunggu deployment, lalu buka URL GitHub Pages.

## Penting
1. Aktifkan/atur konfirmasi email Supabase Auth sesuai kebutuhan.
2. Tambahkan URL GitHub Pages ke Authentication → URL Configuration → Site URL dan Redirect URLs.
3. Jangan pernah menaruh service_role key atau secret Supabase di file frontend/repository.
4. Repository saat ini harus dianggap kode publik jika visibility GitHub menunjukkan Public. Jangan masukkan data laporan pribadi atau secret ke repository.
5. Pemetaan kolom perlu diperiksa sebelum impor. File yang berbeda format/struktur bisa memerlukan penyesuaian.

## Skema database
- `affiliate_accounts`
- `report_imports`
- `daily_metrics`
- `affiliate_products`
- `content_performance`
