# 🚀 Tech Stack

## Node.js ⚡️

### ❓ Apa itu Node.js?
> Node.js adalah sebuah **runtime environment** yang memungkinkan kita menjalankan kode JavaScript di luar browser, tepatnya di sisi server. Node.js dibangun di atas *V8 Engine* milik Google Chrome, sehingga kode JavaScript bisa dijalankan dengan sangat cepat.

### ✨ Karakteristik Utama
* **Event-driven**: Bekerja dengan pola *event* (kejadian), cocok untuk aplikasi real-time.
* **Non-blocking I/O**: Tidak perlu menunggu satu proses selesai untuk mengerjakan yang lain, sehingga sangat efisien.
* **Single-threaded**: Menggunakan satu utas utama, namun mampu menangani banyak koneksi secara bersamaan.

### 🤔 Mengapa menggunakan Node.js?
* **Satu Bahasa 🧑‍💻**: Cukup kuasai JavaScript untuk front-end dan back-end.
* **Performa Tinggi 🚀**: Ideal untuk API, server web, dan aplikasi real-time seperti chat.
* **Ekosistem Luas 📦**: Jutaan paket di **NPM** (Node Package Manager) siap pakai untuk mempercepat pengembangan.
* **Komunitas Besar 🌍**: Dokumentasi, tutorial, dan forum dukungan yang sangat melimpah.

### 🔧 Instalasi
1.  Buka [link instalasi](https://nodejs.org/id/download) dan pilih installer sesuai OS Anda. Untuk Windows dapat menggunakan file installer yang sudah disediakan Node.
2. Ikuti instruksi instalasi hingga selesai.
3.  Untuk cek instalasi, buka Command Prompt dan ketik: `node -v`.

---

## MongoDB 💾

### ❓ Apa itu MongoDB?
> MongoDB adalah sistem database **NoSQL**. Berbeda dengan database relasional (seperti MySQL) yang datanya berbentuk tabel, MongoDB menyimpan data dalam bentuk dokumen **JSON** (BSON), membuatnya lebih fleksibel.

### ✨ Karakteristik Utama
* **Dokumen Fleksibel 📄**: Setiap record bisa punya struktur yang berbeda-beda.
* **Tanpa Skema Kaku 🤸**: Cocok untuk data yang strukturnya sering berubah.
* **Skalabilitas Tinggi 📈**: Mudah diatur untuk berjalan di banyak server sekaligus (*scaling out*).

### 🤔 Mengapa menggunakan MongoDB?
* **Mudah Dipahami ✅**: Format data JSON sangat familiar bagi developer JavaScript.
* **Integrasi Cepat 🔗**: Sangat cocok dipasangkan dengan Node.js.
* **Lebih Fleksibel 🤸**: Tidak terikat oleh struktur tabel yang kaku.

### ☁️ Opsi Deploy
* **MongoDB Atlas (Cloud)**: Layanan cloud resmi dari MongoDB. Mudah, bisa diakses dari mana saja, dan ada *free tier*. Sangat direkomendasikan untuk pemula.
* **MongoDB Community (Lokal)**: Versi gratis untuk di-install di komputer sendiri. Penuh kontrol dan tidak butuh internet.
* **MongoDB via Docker**: Menjalankan MongoDB di dalam container. Lingkungan pengembangan jadi konsisten dan mudah diatur.

### 🔧 Instalasi (MongoDB Atlas)
1.  **Registrasi** di [account.mongodb.com/account/register](https://account.mongodb.com/account/register).
2.  **Login** ke akun Anda.
3.  **Buat Database User Baru**:
    a. Buka `Database Access` dari panel navigasi.
    b. Klik `Add New Database User`.
    c. Gunakan metode otentikasi *password*.
    d. Buat *username* dan *password*.
    e. Pilih role `Read and write to any database`.
4.  **Dapatkan Connection String**:
    a. Di halaman utama, klik `Connect` pada cluster Anda.
    b. Pilih `Drivers` dan ikuti instruksi untuk menyalin *connection string*.
5.  **Hubungkan ke Kode**:
    a. Ganti *connection string* di file `.env` dengan milik Anda. Jangan lupa ganti `<password>` dengan password yang tadi dibuat.
    b. Jalankan `npm start` untuk tes koneksi.

# 🏗️ Code Structure
```
root /
| .github/workflows/
| app/
|-- [action]
|-- api/
|-- components/
|-- libs
|-- models/
|-- favicon.ico
|-- globals.css
|-- layout.js
|-- page.js
| public/
| .env
| .eslintrc.json
| .gitignore
| .terraform.lock.hcl
| README.md
| docker-compose.yml
| jsonconfig.json
| main.tf
| next.config.js
| package-lock.js
| package.json

```
### 📂 `.github/workflows/`
Folder ini berisi konfigurasi untuk GitHub Actions. Gunanya untuk otomatisasi, seperti menjalankan testing atau melakukan deployment (CI/CD) secara otomatis setiap kali ada perubahan kode di repositori.

### 📂 `app/`
Ini adalah folder inti dari aplikasi Next.js. Semua halaman, rute (URL), dan komponen utama diletakkan di sini.

### --> 📂 `app/[action]/`
Folder dengan kurung siku seperti ini menandakan rute dinamis. Artinya, URL-nya bisa berubah-ubah. Contohnya, bisa digunakan untuk halaman seperti `/edit` atau `/delete`

### --> 📂 `app/api/`
Sebagai folder untuk backend dari aplikasi. Setiap file di dalam folder ini akan menjadi sebuah endpoint API yang bisa diakses oleh frontend. Misalnya, `app/api/users/route.js` akan menangani permintaan ke URL `/api/users`.

### --> 📂 `app/components/`
Berisi komponen UI yang dapat digunakan kembali, seperti tombol, header, atau formulir. Tujuannya agar kode tidak berulang dan lebih mudah dikelola.

### --> 📂 `app/libs/`
Folder untuk menyimpan library atau kode bantuan (helper functions). Contohnya adalah file untuk konfigurasi koneksi ke database MongoDB.

### --> 📂 `app/models/`
Berisi skema atau model data untuk MongoDB. File di sini mendefinisikan struktur data yang akan disimpan di database, misalnya struktur data untuk seorang pengguna (user) yang memiliki username, email, dan password.

### --> 📄 `app/favicon.ico`
Ikon untuk tab browser.

### --> 📄 `app/globals.css`
File untuk konfigurasi style CSS yang berlaku di seluruh halaman aplikasi.

### --> 📄 `app/layout.js`
File khusus Next.js yang mendefinisikan tata letak utama (template) untuk semua halaman, seperti menambahkan navigasi atau footer yang sama di mana-mana.

### --> 📄 `app/globals.css`
Merupakan halaman utama atau homepage dari aplikasi Anda (URL "/").

### 📂 `public/`
Folder untuk menyimpan aset statis seperti gambar, ikon, atau font. File di sini bisa diakses langsung melalui URL.

### 📄 `.env.sample`
File untuk menyimpan variabel lingkungan atau rahasia, seperti connection string ke MongoDB, API keys, dll. File ini tidak diunggah ke GitHub karena berisi informasi sensitif, maka dari itu yang ada di repository hanya samplenya saja.

### 📄 `.eslintrc.json`
File konfigurasi untuk ESLint, sebuah tool untuk menjaga konsistensi dan kualitas kode JavaScript.

### 📄 `.gitignore`
Berisi daftar file atau folder yang akan diabaikan oleh Git (sistem version control), misalnya folder `node_modules` dan `file .env`.

### 📄 `.terraform.lock.hcl` dan `main.tf`
Ini adalah file konfigurasi untuk Terraform, sebuah tool Infrastructure as Code (IaC). Gunanya untuk mengelola infrastruktur di cloud (seperti server atau database) melalui kode.

### 📄 `README.md`
Dokumentasi proyek. Menjelaskan tentang proyek, cara instalasi, dan cara menjalankannya.

### 📄 `docker-compose.yml`
File konfigurasi untuk Docker Compose. Digunakan untuk menjalankan aplikasi dalam beberapa kontainer Docker secara bersamaan, misalnya satu kontainer untuk aplikasi Node.js dan satu lagi untuk database MongoDB.

### 📄 `.gitignore`
Berisi daftar file atau folder yang akan diabaikan oleh Git (sistem version control), misalnya folder `node_modules` dan `file .env`.

### 📄 `jsconfig.json`
File konfigurasi untuk proyek JavaScript yang membantu editor kode (seperti VS Code) memberikan fitur autocompletion dan navigasi kode yang lebih baik.

### 📄 `next.config.js`
File untuk melakukan konfigurasi lanjutan pada Next.js.

### 📄 `package.json` dan `package-lock.json`
Kedua file ini mengelola dependensi proyek. `package.json` berisi daftar paket yang dibutuhkan, sedangkan `package-lock.json` mencatat versi pasti dari setiap paket yang terinstal untuk memastikan konsistensi.

# 🔄 Cara Kerja Aplikasi
Aplikasi ini menggunakan Next.js yang merupakan framework full-stack. Artinya, kode untuk frontend (tampilan) dan backend (logika server) berada dalam satu proyek yang sama.

### Frontend (Sisi Klien) 🖥️
* **Apa itu?** Bagian yang dilihat dan berinteraksi langsung dengan pengguna di browser. <br>
* **Di mana kodenya?** Terletak di dalam folder `app/`, terutama file seperti `page.js`, `layout.js`, dan semua yang ada di dalam `app/components/`. <br>
* **Bagaimana cara kerjanya?** <br>
&nbsp;&nbsp; 1. Frontend dibangun menggunakan React. Komponen-komponen di `app/components/` digabungkan untuk membentuk halaman yang ditampilkan di `page.js`. <br>
&nbsp;&nbsp; 2. Ketika pengguna melakukan sesuatu (misalnya, mengisi form lalu klik tombol "Simpan"), kode JavaScript di frontend akan berjalan.<br>
&nbsp;&nbsp; 3. Untuk mengambil atau mengirim data, frontend akan membuat permintaan (request) ke endpoint API yang ada di backend. Contoh: mengirim data form ke `/api/products` dengan metode `POST`.<br>

### Backend (Sisi Server) ⚙️
* **Apa itu?** Bagian yang berjalan di server. Bertugas mengelola logika bisnis, memproses data, dan berkomunikasi dengan database. Pengguna tidak melihat bagian ini secara langsung.<br>
* **Di mana kodenya?** Terletak di dalam folder `app/api/`. Setiap file di sini adalah sebuah endpoint API.<br>
* **Bagaimana cara kerjanya?** <br>
&nbsp;&nbsp; 1. Backend ini berjalan di lingkungan Node.js.<br>
&nbsp;&nbsp; 2. Ketika frontend mengirim permintaan ke `/api/products`, Next.js akan meneruskannya ke file yang sesuai di dalam folder `app/api/`.<br>
&nbsp;&nbsp; 3. Kode di dalam file API tersebut akan berjalan di server. Kode ini yang akan terhubung ke MongoDB menggunakan connection string dari file `.env`.<br>
&nbsp;&nbsp; 4. Dengan bantuan model dari folder `app/models/`, backend akan melakukan operasi ke database (misalnya, menyimpan, membaca, atau menghapus data).<br>
&nbsp;&nbsp; 5. Setelah selesai, backend akan mengirimkan respons kembali ke frontend, biasanya dalam format JSON.<br>