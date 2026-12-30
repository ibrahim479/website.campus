# PustakaKampus — GitHub Pages + Supabase

Versi publikasi dari prototype PustakaKampus. Antarmuka mempertahankan identitas visual biru-putih, font DM Sans/Manrope, kartu, dashboard, katalog, dan alur kerja dari versi Flask sebelumnya. Backend dipindahkan ke Supabase agar dapat digunakan bersama GitHub Pages.

## Fitur
- Beranda dan katalog publik dengan pencarian judul, penulis, kategori, dan kode.
- Registrasi mahasiswa dan login/logout melalui Supabase Auth.
- Empat peran: mahasiswa, petugas, kepala perpustakaan, dan admin.
- Dashboard ringkasan.
- Pengelolaan buku (tambah, ubah, hapus) oleh petugas/admin.
- Pengelolaan/daftar anggota.
- Pengajuan peminjaman oleh mahasiswa dan riwayat pribadi.
- Persetujuan/penolakan oleh petugas/admin.
- Pengembalian buku dan pembaruan stok otomatis.
- Laporan untuk kepala perpustakaan/admin dan cetak laporan.
- Row Level Security (RLS) dan fungsi database untuk menjaga perubahan stok/transaksi.

## A. Siapkan Supabase
1. Buka https://supabase.com/ dan buat project baru.
2. Simpan password database project dengan aman.
3. Buka **SQL Editor → New query**.
4. Buka file `supabase/schema.sql` di repository ini, salin seluruh isinya, tempel ke SQL Editor, lalu tekan **Run**.
5. Buka **Project Settings → API** (atau **Connect** pada dashboard project). Salin **Project URL** dan **anon/public key**. Jangan pernah menggunakan `service_role` key pada website.
6. Buka **Authentication → URL Configuration**. Isi Site URL dengan alamat GitHub Pages, misalnya `https://USERNAME.github.io/NAMA-REPOSITORY/`. Tambahkan URL yang sama ke Redirect URLs.
7. Untuk percobaan awal, kamu boleh menonaktifkan email confirmation di Authentication → Providers → Email. Untuk penggunaan sungguhan, sebaiknya aktifkan konfirmasi email.

## B. Hubungkan website ke Supabase
1. Buka `assets/js/config.js`.
2. Ganti `ISI_SUPABASE_PROJECT_URL_DI_SINI` dengan Project URL.
3. Ganti `ISI_SUPABASE_ANON_PUBLIC_KEY_DI_SINI` dengan anon/public key.
4. Simpan file. Anon/public key memang boleh digunakan pada browser selama RLS aktif. **Jangan pernah menaruh service_role key atau password database di sini.**

## C. Buat akun dan tetapkan peran
1. Deploy website, buka alamat publiknya, lalu pilih **Masuk → Daftar sebagai mahasiswa** untuk membuat akun pertama.
2. Untuk menjadikan akun pertama sebagai admin, buka Supabase → SQL Editor dan jalankan query berikut, ganti alamat email:

```sql
update public.profiles
set role = 'admin'
where email = 'email-admin-kamu@example.com';
```

3. Buat akun petugas dan kepala melalui formulir pendaftaran (akun baru otomatis menjadi mahasiswa), kemudian ubah perannya melalui SQL:

```sql
update public.profiles set role = 'petugas' where email = 'email-petugas@example.com';
update public.profiles set role = 'kepala' where email = 'email-kepala@example.com';
```

4. Keluar lalu masuk kembali agar peran terbaru terbaca. Akun yang mendaftar dari website hanya dapat menjadi mahasiswa secara default; perubahan peran dilakukan oleh pengelola melalui Supabase.

## D. Publikasikan di GitHub Pages
1. Upload seluruh isi folder proyek ini ke **root** repository GitHub (jangan upload folder pembungkus `PustakaKampus_GitHub` sebagai satu folder).
2. Pastikan `index.html` ada di root repository, sejajar dengan folder `assets` dan `supabase`.
3. Buka repository → **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu tekan **Save**.
6. Tunggu proses deployment. Buka URL GitHub Pages yang diberikan GitHub.

## Struktur folder

```text
PustakaKampus_GitHub/
├── index.html
├── README.md
├── assets/
│   ├── css/style.css
│   └── js/
│       ├── app.js
│       └── config.js
└── supabase/schema.sql
```

## Catatan keamanan dan batasan prototype
- RLS aktif pada tabel `profiles`, `books`, dan `loans`. Pengajuan, persetujuan, penolakan, dan pengembalian dilakukan melalui fungsi database yang memeriksa peran serta mengunci baris terkait.
- Jangan pernah membagikan `service_role` key, password database, atau kredensial admin.
- Akun demo lama (`admin`, `petugas`, `kepala`, `mahasiswa` / `password`) dari versi SQLite **tidak otomatis berpindah**. Buat akun baru melalui Supabase Auth, lalu tetapkan peran melalui SQL.
- Data SQLite lama juga tidak otomatis dipindahkan. Masukkan kembali data buku melalui menu Kelola Buku atau SQL Supabase.
- Batas peminjaman pada prototype adalah tujuh hari. Notifikasi email/WhatsApp dan denda otomatis belum tersedia.
- Sebelum dipakai untuk perpustakaan sungguhan, lakukan pengujian, atur backup Supabase, aktifkan konfirmasi email, dan ganti semua kredensial awal.


## E. Akun demo untuk pengujian
Akun demo **tidak dapat aktif hanya dengan mengunggah ZIP** karena akun dan kata sandi disimpan oleh Supabase Auth milik project kamu. Buat dua akun berikut di Supabase Dashboard → Authentication → Users → Add user. Gunakan password `PustakaDemo!2026` dan aktifkan konfirmasi email untuk akun demo agar dapat langsung masuk:

| Peran | Email | Kata sandi awal |
|---|---|---|
| Mahasiswa | `mahasiswa.demo@pustakakampus.test` | `PustakaDemo!2026` |
| Petugas | `petugas.demo@pustakakampus.test` | `PustakaDemo!2026` |

Setelah kedua user dibuat, jalankan `supabase/demo-accounts.sql` di SQL Editor untuk menetapkan peran. Ganti password demo sebelum website dipakai publik dan jangan gunakan password yang sama dengan akun pribadi. Jika Supabase mewajibkan email yang dapat diverifikasi, gunakan alamat email uji yang kamu kuasai.

## F. Catatan revisi dan pengujian
- Tampilan beranda diperbarui agar mengikuti mockup: hero perpustakaan, statistik, layanan, dan koleksi terbaru; layout menyesuaikan layar HP.
- Kebijakan update buku diselaraskan dengan fitur aplikasi: petugas/admin dapat memperbarui data buku, sedangkan RLS tetap menjadi pemeriksaan utama.
- Akun nonaktif ditolak saat sesi dimuat.
- Login mahasiswa/petugas memakai Supabase Auth yang sama; peran dibaca dari `profiles`, bukan dipilih dari form login.
- Sebelum dinyatakan siap produksi, uji semua alur di project Supabase milikmu: daftar, konfirmasi email, login salah/benar, reset password, hak akses peran, peminjaman bersamaan, persetujuan, pengembalian, dan akun nonaktif. Tanpa Project URL dan anon key project milikmu, koneksi nyata dan kredensial demo tidak bisa diuji dari paket ini.
