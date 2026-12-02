<div align="center">
  <img src="frontend/public/logo.png" alt="Logo DataSiswa" width="120" />
  <h1>DataSiswa — Sistem Manajemen Data Siswa</h1>
  <p><strong>Kelola Data Siswa dengan Lebih Mudah dan Terorganisir</strong></p>
  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white" alt="Express 5" />
    <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  </p>
</div>

---

## Tentang Proyek

**DataSiswa** adalah aplikasi web full-stack untuk manajemen data siswa (CRUD) yang dibangun dengan **React + Vite + Tailwind CSS** di sisi frontend dan **Express.js + MySQL** di sisi backend. Aplikasi ini dirancang dengan antarmuka bersih bernuansa *Warm Academic Terracotta* serta alur input yang cepat dan terstruktur.

---

## Fitur Utama

- **CRUD Data Siswa Lengkap** — Tambah, lihat, edit, dan hapus data siswa melalui modal form serta dialog konfirmasi hapus.
- **Kode Siswa Otomatis** — Backend menghasilkan `kode_siswa` berurutan (`001`, `002`, `003`, ...) secara otomatis saat menambah data baru.
- **Pencarian & Filter Jurusan** — Cari siswa secara *real-time* berdasarkan kode, nama, atau jurusan, serta saring daftar berdasarkan jurusan tertentu.
- **Kartu Ringkasan Data** — Menampilkan total data siswa (mengikuti filter aktif) dan jumlah program keahlian/jurusan terdaftar.
- **Preset Jurusan & Format Tanggal Lokal** — Input jurusan dilengkapi pilihan preset (`datalist`) dan tanggal ditampilkan dalam format Indonesia (contoh: `14 Mei 2006`).
- **Auto-Setup Database** — Saat server backend dijalankan, database dan tabel `data_siswa` otomatis dibuat jika belum tersedia.
- **Notifikasi Toast & Error State** — Umpan balik status aksi berhasil/gagal serta pesan diagnostik bila server API atau MySQL belum aktif.

---

## Tech Stack

| Lapisan | Teknologi |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Tailwind CSS 4 (`@tailwindcss/vite`), Oxlint |
| **Backend** | Node.js (ES Modules), Express 5, `mysql2`, `cors`, `dotenv`, `nodemon` |
| **Database** | MySQL (`db_siswa`) |

---

## Struktur Proyek

```text
App-Data-Siswa/
├── backend/
│   ├── database.sql        # Skema database & contoh data awal
│   ├── db.js               # Koneksi pool MySQL & inisialisasi tabel otomatis
│   ├── index.js            # Server Express & endpoint REST API (/api/siswa)
│   ├── package.json
│   └── .env                # Konfigurasi environment lokal (diabaikan oleh Git)
├── frontend/
│   ├── public/
│   │   └── logo.png        # Logo aplikasi DataSiswa
│   ├── src/
│   │   ├── App.jsx         # Komponen utama dashboard, tabel, & modal CRUD
│   │   ├── index.css       # Konfigurasi Tailwind CSS & token tema
│   │   └── main.jsx        # Entry point aplikasi React
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
├── .gitignore
└── README.md
```

---

## Cara Menjalankan Proyek

### 1. Prasyarat

Pastikan perangkat Anda sudah terpasang:
- [Node.js](https://nodejs.org/) (disarankan versi LTS terbaru) & npm
- [MySQL Server](https://www.mysql.com/) dalam keadaan aktif

### 2. Setup Backend

Masuk ke folder `backend` dan instal dependensi:

```bash
cd backend
npm install
```

Buat file `.env` di dalam folder `backend/` dengan konfigurasi berikut (sesuaikan dengan kredensial MySQL lokal Anda):

```env
PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=password_mysql_anda
DB_NAME=db_siswa
```

> **Opsional (Data Contoh):** Jika ingin mengisi data contoh awal (`001`–`003`), impor file [`backend/database.sql`](backend/database.sql) ke MySQL Anda. Jika tidak diimpor, tabel `data_siswa` tetap akan dibuat otomatis saat backend dijalankan.

Jalankan server backend:

```bash
# Mode development (dengan auto-reload nodemon)
npm run dev

# Atau mode standar
npm start
```

Server backend akan berjalan di `http://localhost:5000`.

### 3. Setup Frontend

Buka terminal baru, masuk ke folder `frontend`, lalu instal dependensi dan jalankan server pengembangan:

```bash
cd frontend
npm install
npm run dev
```

Buka URL yang muncul di terminal (umumnya `http://localhost:5173`) pada browser Anda.

> **Catatan:** Secara default, [`frontend/src/App.jsx`](frontend/src/App.jsx) mengakses API di `http://localhost:5000/api/siswa`. Pastikan nilai `PORT` pada backend sesuai.

---

## Script Tersedia

### Backend (`backend/`)
| Script | Perintah | Fungsi |
| :--- | :--- | :--- |
| `npm run dev` | `nodemon index.js` | Menjalankan server backend dengan auto-restart |
| `npm start` | `node index.js` | Menjalankan server backend |

### Frontend (`frontend/`)
| Script | Perintah | Fungsi |
| :--- | :--- | :--- |
| `npm run dev` | `vite` | Menjalankan server development Vite |
| `npm run build` | `vite build` | Build aplikasi untuk produksi ke folder `dist/` |
| `npm run preview` | `vite preview` | Pratinjau hasil build produksi |
| `npm run lint` | `oxlint src` | Memeriksa kualitas kode di folder `src/` |

---

## Dokumentasi API

Base URL: `http://localhost:5000`

| Method | Endpoint | Deskripsi | Body Request (JSON) |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Cek status server API | — |
| `GET` | `/api/siswa` | Ambil semua data siswa | — |
| `GET` | `/api/siswa/:kode` | Ambil satu data siswa berdasarkan `kode_siswa` | — |
| `POST` | `/api/siswa` | Tambah siswa baru (`kode_siswa` otomatis) | `nama_siswa`, `tgl_siswa`, `jurusan_siswa` |
| `PUT` | `/api/siswa/:kode` | Perbarui data siswa berdasarkan `kode_siswa` | `nama_siswa`, `tgl_siswa`, `jurusan_siswa` |
| `DELETE` | `/api/siswa/:kode` | Hapus data siswa berdasarkan `kode_siswa` | — |

---

## Skema Database (`data_siswa`)

| Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `kode_siswa` | `VARCHAR(20)` | Primary Key (otomatis: `001`, `002`, ...) |
| `nama_siswa` | `VARCHAR(100)` | Nama lengkap siswa (`NOT NULL`) |
| `tgl_siswa` | `DATE` | Tanggal siswa (`YYYY-MM-DD`, `NOT NULL`) |
| `jurusan_siswa` | `VARCHAR(100)` | Jurusan / program keahlian (`NOT NULL`) |
