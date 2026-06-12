# SiswaMon — Sistem Monitoring Kegiatan Siswa

## Deskripsi Project

**SiswaMon** adalah aplikasi berbasis web yang digunakan untuk membantu proses monitoring kegiatan siswa secara terstruktur. Sistem ini menyediakan pengelolaan data siswa, kehadiran, mentoring, kegiatan Binjas, kegiatan Rabuan, operasional, timeline kegiatan, serta manajemen pengguna.

Project ini dibuat sebagai media pembelajaran dan produksi untuk memahami implementasi aplikasi web dengan konsep CRUD, autentikasi pengguna, pengelolaan database, dan pemisahan struktur program yang lebih rapi.

## Tujuan Pembelajaran

Melalui project ini, tujuan yang ingin dicapai:

- Memahami pembuatan aplikasi web berbasis PHP dan MySQL.
- Menerapkan sistem login dan pembagian hak akses pengguna.
- Mengimplementasikan CRUD pada berbagai modul data.
- Memahami hubungan antara frontend, backend, dan database.
- Membuat aplikasi yang memiliki struktur direktori profesional.

---

# Teknologi yang Digunakan

## Backend
- PHP Native
- PHP Version: 8.x (disarankan)
- MySQLi untuk koneksi database

## Frontend
- HTML5
- CSS3
- Responsive layout menggunakan CSS

## Database
- MySQL
- Database: `siswamon`

## Tools
- XAMPP / Laragon
- Visual Studio Code
- Git & GitHub
- phpMyAdmin

---

# Screenshot Aplikasi

Tambahkan screenshot pada folder:

```
docs/screenshots/
```

Contoh:

## Halaman Login

![Login](docs/screenshots/login.png)

## Dashboard

![Dashboard](docs/screenshots/dashboard.png)

## Data Siswa

![Data Siswa](docs/screenshots/siswa.png)

## CRUD Kegiatan

![CRUD](docs/screenshots/crud.png)

---

# Instalasi dan Konfigurasi

## 1. Clone Repository

```bash
git clone https://github.com/username/siswamon.git
```

Masukkan folder project ke:

```
htdocs/
```

jika menggunakan XAMPP.

---

## 2. Buat Database

Buka phpMyAdmin kemudian import:

```
database/siswamon.sql
```

Database akan otomatis membuat:

```
siswamon
```

beserta tabel yang diperlukan.

---

## 3. Konfigurasi Database

Edit file:

```
config/koneksi.php
```

Sesuaikan:

```php
define('DB_HOST','localhost');
define('DB_USER','root');
define('DB_PASS','');
define('DB_NAME','siswamon');
```

---

## 4. Jalankan Aplikasi

Aktifkan:

- Apache
- MySQL

Kemudian buka:

```
http://localhost/siswamon
```

Aplikasi akan mengarahkan pengguna ke halaman login.

---

# Fitur Utama

## Authentication

Sistem memiliki fitur:

- Login pengguna
- Session management
- Logout
- Role pengguna

Role yang tersedia:

- Superadmin
- Admin


## Manajemen Siswa

Superadmin dapat:

- Melihat data siswa
- Menambah data siswa
- Mengubah data siswa
- Menghapus data siswa


## Monitoring Kegiatan

Modul yang tersedia:

- Binjas
- Mentoring
- Rabuan
- Operasional
- Kehadiran
- Timeline kegiatan

---

# Mengapa CRUD Penting Dalam Aplikasi Web?

CRUD merupakan konsep dasar dalam hampir semua aplikasi berbasis database.

CRUD terdiri dari:

| Operasi | Fungsi |
|---|---|
| Create | Membuat data baru |
| Read | Menampilkan data |
| Update | Mengubah data |
| Delete | Menghapus data |

Dalam SiswaMon, CRUD penting karena data siswa dan kegiatan selalu mengalami perubahan. Admin membutuhkan kemampuan untuk menambahkan kegiatan baru, melihat laporan, memperbarui informasi, serta menghapus data yang sudah tidak digunakan.

Tanpa CRUD, aplikasi hanya dapat menampilkan informasi statis dan tidak dapat digunakan sebagai sistem manajemen data.

---

# Pemetaan Rubrik Penilaian

| Rubrik | Implementasi |
|---|---|
| HTML Semantik | Struktur halaman menggunakan elemen HTML yang sesuai |
| Validasi Input | Form melakukan pengecekan data sebelum diproses |
| Responsive Design | CSS dibuat agar tampilan dapat menyesuaikan layar |
| CRUD | Modul siswa dan kegiatan memiliki Create, Read, Update, Delete |
| Authentication | Sistem login menggunakan session |
| Database | Data tersimpan menggunakan MySQL |
| Struktur Program | Folder dipisahkan berdasarkan fungsi |

---

# Struktur Direktori

```
siswamon/
│
├── assets/
│   ├── css/
│   └── uploads/
│
├── auth/
│   ├── login.php
│   └── logout.php
│
├── config/
│   ├── koneksi.php
│   └── drive.php
│
├── database/
│   └── siswamon.sql
│
├── includes/
│   └── sidebar.php
│
├── pages/
│   ├── dashboard/
│   ├── binjas/
│   ├── mentoring/
│   ├── rabuan/
│   ├── operasional/
│   └── timeline/
│
└── superadmin/
    ├── siswa.php
    └── users.php
```

---

# Alur Data Aplikasi

Alur umum aplikasi:

```
User
 |
 | Request melalui browser
 |
 v
PHP Page
 |
 | Validasi dan proses logic
 |
 v
Database MySQL
 |
 | Mengambil / menyimpan data
 |
 v
View HTML
 |
 v
User
```

Contoh proses tambah data kegiatan:

```
Form Input
    ↓
File PHP menerima POST
    ↓
Validasi data
    ↓
Query INSERT ke database
    ↓
Data tersimpan
    ↓
Data ditampilkan kembali
```

---

# Known Issues

Beberapa hal yang masih dapat dikembangkan:

- Password masih menggunakan penyimpanan sederhana dan dapat ditingkatkan menggunakan `password_hash()`.
- Validasi form masih dapat diperkuat.
- Tampilan mobile dapat ditingkatkan.
- Sistem notifikasi belum tersedia.
- Integrasi Google Drive masih membutuhkan konfigurasi tambahan.

---

# Rencana Pengembangan

Fitur yang dapat ditambahkan:

- Dashboard statistik kegiatan siswa.
- Export laporan PDF.
- Sistem notifikasi.
- Upload file lebih aman.
- Penggunaan prepared statement untuk seluruh query.
- API untuk integrasi aplikasi lain.

---

# Checklist Pengujian

## CRUD

✅ Create:
- Data baru berhasil ditambahkan.

✅ Read:
- Data tampil dengan struktur yang rapi.

✅ Update:
- Form edit menampilkan data sebelumnya.

✅ Delete:
- Data dapat dihapus dengan aman.

## Authentication

✅ Login berhasil menggunakan akun valid.

✅ User tanpa akses tidak dapat membuka halaman tertentu.

---

# Catatan Repository

Pastikan repository tidak berisi:

- Password asli
- Token API
- Credential database produksi
- Data pribadi siswa

Gunakan file `.env` atau konfigurasi lokal untuk data sensitif pada pengembangan berikutnya.

---

# Developer

Project dibuat sebagai implementasi pembelajaran pengembangan aplikasi web.# SiswaMon — Sistem Monitoring Kegiatan Siswa

## Deskripsi Project

**SiswaMon** adalah aplikasi berbasis web yang digunakan untuk membantu proses monitoring kegiatan siswa secara terstruktur. Sistem ini menyediakan pengelolaan data siswa, kehadiran, mentoring, kegiatan Binjas, kegiatan Rabuan, operasional, timeline kegiatan, serta manajemen pengguna.

Project ini dibuat sebagai media pembelajaran dan produksi untuk memahami implementasi aplikasi web dengan konsep CRUD, autentikasi pengguna, pengelolaan database, dan pemisahan struktur program yang lebih rapi.

## Tujuan Pembelajaran

Melalui project ini, tujuan yang ingin dicapai:

- Memahami pembuatan aplikasi web berbasis PHP dan MySQL.
- Menerapkan sistem login dan pembagian hak akses pengguna.
- Mengimplementasikan CRUD pada berbagai modul data.
- Memahami hubungan antara frontend, backend, dan database.
- Membuat aplikasi yang memiliki struktur direktori profesional.

---

# Teknologi yang Digunakan

## Backend
- PHP Native
- PHP Version: 8.x (disarankan)
- MySQLi untuk koneksi database

## Frontend
- HTML5
- CSS3
- Responsive layout menggunakan CSS

## Database
- MySQL
- Database: `siswamon`

## Tools
- XAMPP / Laragon
- Visual Studio Code
- Git & GitHub
- phpMyAdmin

---

# Screenshot Aplikasi

Tambahkan screenshot pada folder:

```
docs/screenshots/
```

Contoh:

## Halaman Login

![Login](docs/screenshots/login.png)

## Dashboard

![Dashboard](docs/screenshots/dashboard.png)

## Data Siswa

![Data Siswa](docs/screenshots/siswa.png)

## CRUD Kegiatan

![CRUD](docs/screenshots/crud.png)

---

# Instalasi dan Konfigurasi

## 1. Clone Repository

```bash
git clone https://github.com/username/siswamon.git
```

Masukkan folder project ke:

```
htdocs/
```

jika menggunakan XAMPP.

---

## 2. Buat Database

Buka phpMyAdmin kemudian import:

```
database/siswamon.sql
```

Database akan otomatis membuat:

```
siswamon
```

beserta tabel yang diperlukan.

---

## 3. Konfigurasi Database

Edit file:

```
config/koneksi.php
```

Sesuaikan:

```php
define('DB_HOST','localhost');
define('DB_USER','root');
define('DB_PASS','');
define('DB_NAME','siswamon');
```

---

## 4. Jalankan Aplikasi

Aktifkan:

- Apache
- MySQL

Kemudian buka:

```
http://localhost/siswamon
```

Aplikasi akan mengarahkan pengguna ke halaman login.

---

# Fitur Utama

## Authentication

Sistem memiliki fitur:

- Login pengguna
- Session management
- Logout
- Role pengguna

Role yang tersedia:

- Superadmin
- Admin


## Manajemen Siswa

Superadmin dapat:

- Melihat data siswa
- Menambah data siswa
- Mengubah data siswa
- Menghapus data siswa


## Monitoring Kegiatan

Modul yang tersedia:

- Binjas
- Mentoring
- Rabuan
- Operasional
- Kehadiran
- Timeline kegiatan

---

# Mengapa CRUD Penting Dalam Aplikasi Web?

CRUD merupakan konsep dasar dalam hampir semua aplikasi berbasis database.

CRUD terdiri dari:

| Operasi | Fungsi |
|---|---|
| Create | Membuat data baru |
| Read | Menampilkan data |
| Update | Mengubah data |
| Delete | Menghapus data |

Dalam SiswaMon, CRUD penting karena data siswa dan kegiatan selalu mengalami perubahan. Admin membutuhkan kemampuan untuk menambahkan kegiatan baru, melihat laporan, memperbarui informasi, serta menghapus data yang sudah tidak digunakan.

Tanpa CRUD, aplikasi hanya dapat menampilkan informasi statis dan tidak dapat digunakan sebagai sistem manajemen data.

---

# Pemetaan Rubrik Penilaian

| Rubrik | Implementasi |
|---|---|
| HTML Semantik | Struktur halaman menggunakan elemen HTML yang sesuai |
| Validasi Input | Form melakukan pengecekan data sebelum diproses |
| Responsive Design | CSS dibuat agar tampilan dapat menyesuaikan layar |
| CRUD | Modul siswa dan kegiatan memiliki Create, Read, Update, Delete |
| Authentication | Sistem login menggunakan session |
| Database | Data tersimpan menggunakan MySQL |
| Struktur Program | Folder dipisahkan berdasarkan fungsi |

---

# Struktur Direktori

```
siswamon/
│
├── assets/
│   ├── css/
│   └── uploads/
│
├── auth/
│   ├── login.php
│   └── logout.php
│
├── config/
│   ├── koneksi.php
│   └── drive.php
│
├── database/
│   └── siswamon.sql
│
├── includes/
│   └── sidebar.php
│
├── pages/
│   ├── dashboard/
│   ├── binjas/
│   ├── mentoring/
│   ├── rabuan/
│   ├── operasional/
│   └── timeline/
│
└── superadmin/
    ├── siswa.php
    └── users.php
```

---

# Alur Data Aplikasi

Alur umum aplikasi:

```
User
 |
 | Request melalui browser
 |
 v
PHP Page
 |
 | Validasi dan proses logic
 |
 v
Database MySQL
 |
 | Mengambil / menyimpan data
 |
 v
View HTML
 |
 v
User
```

Contoh proses tambah data kegiatan:

```
Form Input
    ↓
File PHP menerima POST
    ↓
Validasi data
    ↓
Query INSERT ke database
    ↓
Data tersimpan
    ↓
Data ditampilkan kembali
```

---

# Known Issues

Beberapa hal yang masih dapat dikembangkan:

- Password masih menggunakan penyimpanan sederhana dan dapat ditingkatkan menggunakan `password_hash()`.
- Validasi form masih dapat diperkuat.
- Tampilan mobile dapat ditingkatkan.
- Sistem notifikasi belum tersedia.
- Integrasi Google Drive masih membutuhkan konfigurasi tambahan.

---

# Rencana Pengembangan

Fitur yang dapat ditambahkan:

- Dashboard statistik kegiatan siswa.
- Export laporan PDF.
- Sistem notifikasi.
- Upload file lebih aman.
- Penggunaan prepared statement untuk seluruh query.
- API untuk integrasi aplikasi lain.

---

# Checklist Pengujian

## CRUD

✅ Create:
- Data baru berhasil ditambahkan.

✅ Read:
- Data tampil dengan struktur yang rapi.

✅ Update:
- Form edit menampilkan data sebelumnya.

✅ Delete:
- Data dapat dihapus dengan aman.

## Authentication

✅ Login berhasil menggunakan akun valid.

✅ User tanpa akses tidak dapat membuka halaman tertentu.

---

# Catatan Repository

Pastikan repository tidak berisi:

- Password asli
- Token API
- Credential database produksi
- Data pribadi siswa

Gunakan file `.env` atau konfigurasi lokal untuk data sensitif pada pengembangan berikutnya.

---

# Developer

Project dibuat sebagai implementasi pembelajaran pengembangan aplikasi web.
