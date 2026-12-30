# 🚗 Parkirek - Sistem Parkir Digital Telkom University Surabaya

**In English:** Parkirek is a campus parking system for Telkom University Surabaya. Students check in and out and report badly parked vehicles with a photo. Security staff follow up the reports and see all parking records. It is a team project built with Laravel 12, MySQL and Bootstrap, and it runs in Docker. I worked on the database schema, the back end and the Docker setup.

**Parkirek** adalah sistem manajemen parkir berbasis web yang dirancang untuk mendigitalisasi proses parkir di lingkungan kampus IT Telkom Surabaya.

Sistem ini hadir untuk menggantikan pencatatan manual dan konvensional, mendukung visi *Smart Campus*, serta menyelaraskan kebijakan digitalisasi parkir Pemkot Surabaya tahun 2026. Parkirek berfokus pada efisiensi pencatatan waktu dan penanganan ketertiban parkir.

---

## 🌟 Fitur Utama

Sistem ini memfasilitasi dua pengguna utama: **Mahasiswa** dan **Satpam** dengan fitur-fitur berikut:

### 🎓 Mahasiswa (User)
- **Input Jam Masuk & Keluar:** Mencatat waktu kedatangan dan kepulangan kendaraan secara digital (menggantikan sistem booking).
- **Lapor "Parkir Ngawur":** Melaporkan kendaraan yang parkir sembarangan dilengkapi dengan fitur **unggah foto** sebagai bukti.
- **Manajemen Laporan:** Melihat, mengedit, atau menghapus laporan yang telah dibuat (CRUD).
- **Riwayat Parkir:** Memantau status dan histori parkir pribadi.

### 👮 Satpam (Admin)
- **Monitoring Dashboard:** Melihat ringkasan kapasitas dan aktivitas parkir terkini.
- **Manajemen Laporan:** Memverifikasi, menindaklanjuti, dan memperbarui status laporan pelanggaran parkir.
- **Akses Data Penuh:** Melihat seluruh data *parking record* (jam masuk/keluar) mahasiswa.
- **Manajemen User:** Mengelola data pengguna jika diperlukan (misal: reset password).

---

## 🛠️ Teknologi yang Digunakan

Aplikasi ini dibangun menggunakan arsitektur **MVC (Model-View-Controller)** yang handal:

- **Backend Framework:** Laravel (PHP 8.x Full-stack).
- **Frontend Templating:** Laravel Blade.
- **Styling & UI:** Bootstrap v5 (Desain Responsif).
- **Database:** MySQL.
- **Version Control:** Git.

---

## ⚙️ Persyaratan Sistem (Prerequisites)

Sebelum melakukan instalasi, pastikan lingkungan server Anda memiliki:
* PHP 8.x (Web Server Apache/Nginx)
* MySQL Server 8.x (atau MariaDB)
* Composer
* Node.js & NPM (Opsional, untuk build asset)

---

## 🚀 Panduan Instalasi (Installation)

Ikuti langkah-langkah berikut untuk menjalankan proyek di komputer lokal Anda:

1.  **Clone Repository**
    ```bash
    git clone https://github.com/Zhacksdev/parkirrek-website.git
    cd parkirrek-website
    ```

2.  **Install Dependencies**
    Mengunduh library PHP dan aset frontend:
    ```bash
    composer install
    npm install
    ```

3.  **Konfigurasi Environment**
    Salin file contoh konfigurasi dan sesuaikan dengan database lokal Anda:
    ```bash
    cp .env.example .env
    ```
    *Buka file `.env` dan atur `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD`.*

4.  **Generate App Key**
    ```bash
    php artisan key:generate
    ```

5.  **Setup Database**
    Jalankan migrasi tabel dan *seeder* data awal:
    ```bash
    php artisan migrate
    php artisan db:seed
    ```

6.  **Build Assets**
    ```bash
    npm run dev
    ```

7.  **Jalankan Server**
    ```bash
    php artisan serve
    ```
    Akses aplikasi melalui browser di: `http://localhost:8000`

---

## 🐳 Menjalankan dengan Docker (Disarankan)

Aplikasi ini dilengkapi **Dockerfile multi-stage build** dan **`compose.yaml`**
yang berisi 2 service: aplikasi (Nginx + PHP-FPM) dan database MySQL 8.4.

```bash
# 1. Siapkan environment (rahasia disimpan di .env, tidak di-commit)
cp .env.example .env
# Isi APP_KEY, DB_PASSWORD, MYSQL_ROOT_PASSWORD pada .env

# 2. Build image & jalankan seluruh service
docker compose up -d --build

# 3. Isi data demo (opsional)
docker compose exec app php artisan db:seed --force

# 4. Cek status
docker compose ps
```

| Service | Port publik | Jaringan | Volume | Healthcheck |
|---------|-------------|----------|--------|-------------|
| `app` (Laravel + Nginx + PHP-FPM) | `80` | `edge` + `backend` | `parkirek_app_storage` | `/up` |
| `db` (MySQL 8.4) | **tidak ada** | `backend` (internal) | `parkirek_db_data` | `mysqladmin ping` |

* Database tidak membuka port ke publik dan hanya dapat diakses oleh service aplikasi.
* Data MySQL tersimpan di named volume sehingga tidak hilang saat container dihapus/ dijalankan ulang.
* Kedua service memakai `restart: unless-stopped` dan aplikasi bergantung pada
  `service_healthy` milik database.

📖 Panduan lengkap (deploy ke Azure VM, NSG, backup, troubleshooting):
**[`DEPLOYMENT.md`](DEPLOYMENT.md)**

---

## 📖 Cara Penggunaan

1.  **Login:** Masuk menggunakan akun Mahasiswa atau Satpam yang telah didaftarkan.
2.  **Parkir:**
    * Pilih menu **Input Jam Masuk** saat tiba di kampus.
    * Pilih menu **Input Jam Keluar** saat hendak pulang.
3.  **Pelaporan:**
    * Jika menemukan pelanggaran, buka menu **Lapor Parkir Ngawur**, isi deskripsi, dan unggah foto bukti.
    * Satpam akan memverifikasi laporan tersebut melalui dashboard admin.

---

## 🤝 Kontribusi

Jika Anda ingin berkontribusi pada pengembangan fitur:
1.  **Fork** repository ini.
2.  Buat **Branch** baru (`git checkout -b feature/nama-fitur`).
3.  **Commit** perubahan Anda.
4.  **Push** ke branch tersebut.
5.  Buat **Pull Request** baru.

---

## 📄 Lisensi

Proyek ini bersifat **Internal** untuk lingkungan Telkom University dan tidak memiliki lisensi publik.

---
*Dikembangkan oleh Tim Horeee 07 02.*
