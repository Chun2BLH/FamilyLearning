# Family Learning Challenge

Dashboard keluarga untuk program belajar liburan sekolah, 28 Desember 2026–10 Januari 2027.

## Fitur
- Profil bersama untuk Anak 1, Anak 2, Ayah, dan Ibu pada satu laptop.
- Misi harian, laporan belajar, validasi orang tua, poin, reward individu, dan Grand Prize keluarga.
- Data aplikasi disimpan di backend Supabase.

## Publikasi dengan GitHub Pages
1. Buka **Settings → Pages** pada repository ini.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch **main** dan folder **/ (root)**, lalu klik **Save**.
4. Tunggu proses publikasi selesai. Alamat situs biasanya menjadi:
   https://chun2blh.github.io/FamilyLearning/

## Catatan penggunaan
- Buka situs dari browser Chrome, Edge, atau Firefox modern.
- Semua anggota keluarga menggunakan situs yang sama dari laptop keluarga; tidak ada akun anak terpisah.
- Untuk laporan dan poin, koneksi internet diperlukan karena data tersimpan pada Supabase.
- Orang tua mengatur PIN melalui menu **Akses orang tua**. Pada penggunaan pertama, aplikasi meminta kode setup satu kali, lalu orang tua membuat PIN 6 digit.
- Jangan memasukkan kode setup atau PIN orang tua ke file repository atau membagikannya kepada orang lain.

## Backend
Aplikasi menggunakan Supabase Edge Function `family-api`. Publishable key yang tertanam pada halaman web memang digunakan sebagai kunci klien publik; akses administratif tetap dilindungi oleh validasi sesi orang tua di backend. Jangan pernah menaruh service-role key atau rahasia server di file frontend.

## Status
Versi awal untuk uji coba keluarga. Sebelum dipakai rutin, lakukan uji alur: buka dashboard, kirim laporan contoh, masuk sebagai orang tua, validasi laporan, lalu periksa poin dan reward.
