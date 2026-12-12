# LAPORAN PRAKTIKUM MODUL 13
## MEMBANGUN REST API NESTJS UNTUK APLIKASI REACTJS

---

### 1. Halaman Sampul

| Keterangan | Detail |
| :--- | :--- |
| **Judul Praktikum** | Modul 13 – Membangun REST API NestJS untuk Aplikasi ReactJS |
| **Nama Mahasiswa** | Ahmad Haris Dawaa'ul Qulub |
| **NIM** | 707012500121 |
| **Kelas** | *(Isi kelas Anda)* |
| **Mata Kuliah** | Pemrograman Aplikasi Berbasis Web (PABW) |
| **Dosen Pengampu** | *(Isi nama dosen pengampu)* |
| **Program Studi** | D3 Sistem Informasi Kota Cerdas (SIKC) – Telkom University |
| **Tahun Akademik** | 2026/2027 |

---

### 2. Tujuan Praktikum

Setelah menyelesaikan praktikum Modul 13 ini, praktikan mampu:
1. Memahami dan menerapkan arsitektur modular NestJS (`Module`, `Controller`, `Service`, dan *Dependency Injection*) menggunakan JavaScript dan Babel.
2. Menghubungkan backend NestJS ke database MySQL/MariaDB (XAMPP) menggunakan TypeORM dengan relasi antar-entitas (`@OneToMany` dan `@ManyToOne`).
3. Membangun REST API CRUD lengkap dengan validasi data DTO (`class-validator` & `class-transformer`) yang menghasilkan format error HTTP **422** yang kompatibel dengan aplikasi ReactJS Modul 12.
4. Mengimplementasikan autentikasi berbasis **bcrypt** (password hashing) dan **JWT** (`@nestjs/jwt` + `JwtAuthGuard` + mekanisme *token blacklist* untuk logout) serta otorisasi kepemilikan data (**403 Forbidden**).
5. Mengimplementasikan fitur upload, preview, penggantian, dan penghapusan file lampiran menggunakan **Multer** (`FileInterceptor`).
6. Menghubungkan aplikasi frontend ReactJS (`localhost:5173`) ke backend NestJS (`localhost:3000/api`) dengan konfigurasi global prefix `/api` dan CORS.

---

### 3. Alat dan Bahan

| No. | Alat / Bahan | Versi / Keterangan |
| :---: | :--- | :--- |
| 1 | Sistem Operasi | Windows 11 (64-bit) |
| 2 | Node.js | v24.19.0 LTS |
| 3 | NestJS | `@nestjs/core` v12.0.1, `@nestjs/typeorm` v12.0.3, `@nestjs/jwt` v12.0.5 |
| 4 | XAMPP (Apache & MariaDB/MySQL) | MySQL port `3306` + phpMyAdmin |
| 5 | Frontend ReactJS | Vite v8.4.1 + React + Tailwind CSS (`localhost:5173`) |
| 6 | Editor & Pengujian | Visual Studio Code, Postman, Microsoft Edge |

---

### 4. Langkah Praktikum

#### A. Materi Praktikum — Blog NestJS (`praktikum_nest_nim` & `praktikum_react_nim`)
1. **Inisialisasi & Paket**: Membuat proyek NestJS JavaScript, memasang `@nestjs/typeorm`, `typeorm`, `mysql2`, `@nestjs/config`, `class-validator`, `class-transformer`, `bcryptjs`, `@nestjs/jwt`, dan `multer`, lalu menyesuaikan `babel.config.json` agar decorator `@...` terbaca oleh Node.js.
2. **Database & Konfigurasi**: Membuat database `blog_nest` di phpMyAdmin, mengatur `.env`, menambahkan `app.setGlobalPrefix('api')` dan `app.enableCors(...)` pada `src/main.js`, serta menghubungkan TypeORM di `src/app.module.js`.
3. **Entity & Validasi**: Membuat entity `User` dan `Post` (`src/users/user.entity.js`, `src/posts/post.entity.js`), helper `validationPipe()` untuk error 422 (`src/common/validation.pipe.js`), serta `CreatePostDto` dan `UpdatePostDto` (termasuk field `_method` dan `remove_file`).
4. **Autentikasi JWT**: Membangun `UsersModule`, `AuthModule`, `AuthService` (`register`, `login`, `me`, `logout` dengan `bcryptjs` + `revokedTokens`), dan `JwtAuthGuard`.
5. **CRUD Artikel & Upload File**: Mengonfigurasi Multer (`src/posts/upload.config.js`, maks. 5 MB, whitelist ekstensi), `PostsService` (`toResponse()`, `findOwnedPost()`, hapus file lama saat ganti/hapus), dan `PostsController` (termasuk route `POST /api/posts/:id` untuk method spoofing ReactJS).
6. **Integrasi ReactJS Modul 12**: Mengarahkan `VITE_API_URL=http://localhost:3000/api` di `praktikum_react_nim/.env` serta mengganti label `Laravel` menjadi `NestJS` pada `client.js`, `Navbar.jsx`, `PostsPage.jsx`, `RegisterPage.jsx`, dan `PostFormPage.jsx`.

#### B. Tugas Praktikum 1 — SiPustaka NestJS (`sipustaka_nest_707012500121` & `sipustaka_web_707012500121`)
1. Membuat proyek `sipustaka_nest_707012500121` dengan database `sipustaka_nest`.
2. Membuat 3 entity berelasi: `User`, `Book` (`judul`, `penulis`, `penerbit`, `tahun_terbit`, `stok`, `cover_name`, `cover_path`), dan `Loan` (`book_id`, `user_id`, `tanggal_pinjam`, `tanggal_kembali`, `status`).
3. Menerapkan upload sampul buku (`cover`, format `jpg/jpeg/png`, maks. **2 MB**, endpoint publik `GET /api/books/:id/cover`) serta validasi 422 (misal `stok` harus angka bulat).
4. Menerapkan otorisasi peminjaman (`GET /api/loans`, `POST /api/loans`, `PATCH /api/loans/:id`, `DELETE /api/loans/:id`) sehingga pengguna lain ditolak dengan **403 Forbidden**, serta menghubungkannya ke frontend ReactJS `sipustaka_web_707012500121`.

#### C. Tugas Praktikum 2 — Tugas Akhir SmartTraffic Finder (`smarttraffic_nest_707012500121`)
1. Membuat proyek `smarttraffic_nest_707012500121` dengan database `smarttraffic_nest`.
2. Membuat entity `User`, `Jalur` (`nama_jalur`, `lokasi`, `panjang_km`, `status_lalu_lintas`), dan `Insiden` (`jalur_id`, `user_id`, `judul`, `deskripsi`, `tingkat_keparahan`, `status`, `foto_name`, `foto_path`).
3. Menerapkan CRUD penuh, JWT Auth, validasi DTO 422, upload foto insiden (`GET /api/insidens/:id/foto`), dan otorisasi kepemilikan laporan (403 Forbidden).

---

### 5. Hasil dan Dokumentasi

#### A. Hasil Pengujian Blog NestJS (`screenshots/`)

| No. | Skenario Pengujian | Endpoint | Status | Dokumentasi Screenshot |
| :-: | :--- | :--- | :-: | :--- |
| 0 | Collection & Variables Postman | — | — | `screenshots/00_postman_collection_variables.png` |
| 1 | Tabel `users` & `posts` di phpMyAdmin | `blog_nest` | OK | `screenshots/01_phpmyadmin_tables_blog_nest.png` |
| 2 | Hash password bcrypt di tabel `users` | `users` | OK | `screenshots/02_phpmyadmin_users_bcrypt_hash.png` |
| 3 | Registrasi akun Budi | `POST /api/auth/register` | 201 | `screenshots/03_api_register_budi.png` |
| 4 | Registrasi email duplikat | `POST /api/auth/register` | 409 | `screenshots/04_api_register_budi_409.png` |
| 5 | Registrasi akun Andi | `POST /api/auth/register` | 201 | `screenshots/05_api_register_andi.png` |
| 6 | Login Budi (valid) | `POST /api/auth/login` | 200 | `screenshots/06_api_login_budi.png` |
| 7 | Login password salah | `POST /api/auth/login` | 401 | `screenshots/07_api_login_budi_401.png` |
| 8 | Profil pengguna (`/auth/me`) | `GET /api/auth/me` | 200 | `screenshots/09_api_profil_budi.png` |
| 9 | Tambah artikel tanpa token | `POST /api/posts` | 401 | `screenshots/10_api_create_post_401.png` |
| 10 | Tambah artikel + file lampiran (Budi) | `POST /api/posts` | 201 | `screenshots/11_api_create_post_201.png` |
| 11 | Daftar & detail artikel | `GET /api/posts`, `GET /api/posts/1` | 200 | `screenshots/12_api_get_all_posts.png`, `13_api_get_post_detail.png` |
| 12 | Membuka file lampiran | `GET /api/posts/1/file` | 200 | `screenshots/14_api_open_file.png` |
| 13 | Artikel tidak ditemukan | `GET /api/posts/9999` | 404 | `screenshots/15_api_get_post_404.png` |
| 14 | Ubah artikel & ganti file (`_method=PATCH`) | `POST /api/posts/1` | 200 | `screenshots/16_api_update_post_budi.png` |
| 15 | Hapus lampiran (`remove_file=1`) | `POST /api/posts/1` | 200 | `screenshots/17_api_remove_file.png` |
| 16 | Andi ubah / hapus artikel milik Budi | `POST` / `DELETE /api/posts/1` | 403 | `screenshots/18_api_update_post_andi_403.png`, `19_api_delete_post_andi_403.png` |
| 17 | Validasi data kosong & tipe file salah | `POST /api/posts` | 422 | `screenshots/20_api_create_post_invalid_422.png`, `21_api_create_post_file_salah_422.png` |
| 18 | Budi hapus artikelnya sendiri | `DELETE /api/posts/1` | 200 | `screenshots/22_api_delete_post_budi.png` |
| 19 | Logout & akses `/auth/me` setelah logout | `POST /auth/logout`, `GET /auth/me` | 200 / 401 | `screenshots/23_api_logout_budi.png`, `24_api_profil_budi_after_logout_401.png` |
| 20 | ReactJS BlogNestJS (Daftar, Login 401, Detail+File, Form, Register) | `http://localhost:5173` | 200 / 401 | `screenshots/24_react_daftar_artikel_budi.png` s.d. `28_react_register.png` |

#### B. Hasil Pengujian SiPustaka NestJS (`../sipustaka_nest_707012500121/screenshots/`)
- Database `sipustaka_nest` (`01_phpmyadmin_sipustaka_tables.png`): tabel `books`, `loans`, `users` terbentuk otomatis.
- Pengujian API (`03_api_register_budi.png` s.d. `22_api_logout_budi.png`): seluruh skenario lulus termasuk upload cover 201, validasi stok huruf 422, cover format salah (`.pdf`) 422, cover > 2 MB 422, pinjam buku 201, otorisasi Andi kembalikan pinjaman Budi 403, dan kembalikan/hapus oleh Budi 200.
- Integrasi ReactJS (`23_react_sipustaka_katalog.png`, `24_react_sipustaka_peminjaman.png`): katalog buku + sampul dari `GET /api/books/{id}/cover` dan daftar peminjaman berjalan normal.

#### C. Hasil Pengujian Tugas Akhir SmartTraffic NestJS (`../smarttraffic_nest_707012500121/screenshots/`)
- Database `smarttraffic_nest` (`01_phpmyadmin_smarttraffic_tables.png`): tabel `jalurs`, `insidens`, `users` terbentuk otomatis.
- Pengujian API (`02_api_register_budi.png` s.d. `16_api_delete_insiden_budi_200.png`): seluruh skenario CRUD Jalur & Insiden, upload foto insiden, preview foto, validasi 422, 404, 401, dan otorisasi 403 lulus 100%.

---

### 6. Analisis dan Pembahasan

1. **Alur Data `ReactJS → Controller → Service → Database`**:
   - ReactJS mengirim HTTP request (JSON atau `FormData`) ke `http://localhost:3000/api/...` dengan header `Authorization: Bearer <token>`.
   - `JwtAuthGuard` memverifikasi token JWT dan memastikan token tidak ada di `revokedTokens`.
   - `ValidationPipe` kustom memvalidasi payload terhadap DTO (`class-validator`), lalu melempar status **422** berformat `{ message, errors }` jika tidak valid.
   - `Controller` meneruskan data tervalidasi ke `Service` melalui *Dependency Injection* (`@Dependencies(...)`), lalu `Service` berinteraksi dengan MySQL melalui TypeORM Repository dan memformat output lewat `toResponse()`.
2. **Kompatibilitas Kontrak API dengan ReactJS Modul 12**:
   - Karena ReactJS Modul 12 mengirim update artikel memakai `POST /api/posts/:id` dengan field `_method=PATCH`, NestJS menyediakan route `@Post(':id')` di samping `@Patch(':id')` dan mendaftarkan `_method` serta `remove_file` di `UpdatePostDto` agar tidak ditolak oleh `forbidNonWhitelisted: true`.
3. **Kendala yang Ditemui & Solusinya**:
   - **CORS Policy**: Diatasi dengan `app.enableCors({ origin: process.env.FRONTEND_URL || 'http://localhost:5173', ... })` di `src/main.js`.
   - **Error 401 setelah Logout**: Karena JWT bersifat *stateless*, ditambahkan `revokedTokens = new Set()` pada `token-blacklist.js` yang dicek oleh `JwtAuthGuard` agar token yang sudah logout langsung ditolak dengan status 401.

---

### 7. Kesimpulan

Backend REST API berbasis **NestJS** berhasil dibangun dan terbukti dapat menggantikan backend Laravel Modul 11 secara penuh untuk aplikasi frontend ReactJS Modul 12 hanya dengan mengubah `VITE_API_URL=http://localhost:3000/api`. Seluruh fitur—CRUD, relasi database TypeORM, autentikasi JWT + bcrypt, otorisasi kepemilikan (403), validasi DTO (422), serta upload/preview/hapus file Multer—telah lulus pengujian baik pada studi kasus **Blog NestJS**, **SiPustaka NestJS**, maupun proyek Tugas Akhir **SmartTraffic Finder NestJS**.

---

### 8. Lampiran
- Proyek Blog NestJS: `praktikum_nest_nim` & `praktikum_react_nim`
- Collection Postman Blog: `Blog NestJS - 707012500121.postman_collection.json`
- Proyek SiPustaka: `sipustaka_nest_707012500121` & `sipustaka_web_707012500121`
- Collection Postman SiPustaka: `SiPustaka NestJS - 707012500121.postman_collection.json`
- Proyek Tugas Akhir SmartTraffic: `smarttraffic_nest_707012500121`
- Collection Postman SmartTraffic: `SmartTraffic NestJS - 707012500121.postman_collection.json`
- *(Catatan: folder `node_modules/`, `uploads/`, dan berkas `.env` telah diabaikan melalui `.gitignore` sehingga tidak ikut diunggah ke GitHub.)*
