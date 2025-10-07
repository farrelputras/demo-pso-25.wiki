# Tech Stack

## Node.js

### Apa itu Node.js?
Node.js adalah sebuah runtime environment yang memungkinkan kita menjalankan kode JavaScript di luar browser, tepatnya di sisi server. Sebelum adanya Node.js, JavaScript umumnya hanya digunakan di browser (front‑end). Node.js dibangun di atas V8 Engine milik Google Chrome, sehingga kode JavaScript bisa dijalankan dengan sangat cepat.

### Karakteristik utama Node.js:
* **Event-driven**: bekerja dengan pola event (kejadian), sehingga cocok untuk aplikasi real-time.
* **Non-blocking I/O**: ketika ada permintaan ke server (misalnya membaca file atau query database), Node.js tidak akan menunggu proses itu selesai. Ia bisa melanjutkan proses lain sambil menunggu hasil.
* **Single-threaded**: hanya ada satu utas utama, namun mampu menangani banyak koneksi bersamaan secara efisien.

### Mengapa menggunakan Node.js?
* Satu bahasa untuk front‑end dan back‑end: memudahkan pengembang karena cukup menguasai JavaScript.
* Performa tinggi: cocok untuk aplikasi API, server web, maupun aplikasi real-time seperti chat.
* Ekosistem luas: tersedia lebih dari 1 juta paket di NPM (Node Package Manager) yang bisa mempercepat pengembangan.
* Komunitas besar: dokumentasi, tutorial, dan forum sangat banyak untuk pemula maupun tingkat lanjut.

### Instalasi
1. Buka [link instalasi](https://nodejs.org/id/download), pilih metode instalasi sesuai dengan OS yang digunakan. Untuk Windows dapat menggunakan installer.
2. Untuk memastikan apakah Node.js sudah terinstall, buka Command Prompt dan ketik perintah `node -v` untuk melihat versi Node.js.

## Mongo DB

### Apa itu MongoDB?
MongoDB adalah sistem database NoSQL. Berbeda dengan database relasional (misalnya MySQL/PostgreSQL) yang menyimpan data dalam bentuk tabel, MongoDB menyimpan data dalam bentuk dokumen JSON (tepatnya BSON – Binary JSON). Hal ini membuat struktur data lebih fleksibel dan mudah beradaptasi.

### Karakteristik utama MongoDB:
* **Dokumen fleksibel**: setiap record bisa punya struktur berbeda.
* **Tidak memerlukan skema kaku**: cocok untuk aplikasi yang datanya sering berubah.
* **Skalabilitas tinggi**: bisa diatur agar berjalan pada banyak server sekaligus.

### Mengapa menggunakan MongoDB?
* Mudah dipahami untuk pemula karena format data mirip JSON yang umum digunakan di JavaScript.
* Integrasi cepat dengan aplikasi Node.js karena struktur data JSON langsung bisa dikirim/diterima.
* Lebih fleksibel daripada database relational.

### Opsi Deploy MongoDB:
* MongoDB Atlas (Cloud)Layanan resmi berbasis cloud dari MongoDB. <br>
  &nbsp;&nbsp; → Kelebihannya: mudah dibuat, bisa diakses dari mana saja, ada free tier untuk belajar. Cocok bagi pemula karena tidak perlu repot instalasi.
* MongoDB Community (Local/On‑prem)Versi gratis untuk dipasang di komputer masing-masing. <br>
  &nbsp; → Kelebihannya: tidak bergantung pada internet, kontrol penuh. Cocok untuk latihan offline.
* MongoDB via Docker. Jalankan MongoDB dalam container. <br>
  &nbsp; → Kelebihannya: mudah dihapus dan dibuat ulang, lingkungan konsisten antar pengguna.

### Instalasi
**MongoDB Atlas (Cloud)**
1. Registrasi melalui https://account.mongodb.com/account/register
2. [Login](https://account.mongodb.com/account/login) ke akun yang sudah dibuat.
3. Tambahkan database user baru. <br>
&nbsp; a) Buka halaman Database Access dari panel navigasi di bagian kiri. <br>
&nbsp; b) Klik tombol "Add new database user" untuk menambahkan user baru. <br>
&nbsp; c) Gunakan metode password untuk autentikasi (default). <br>
&nbsp; d) Buat username dan password. <br>
&nbsp; e) Tambahkan deskripsi user jika perlu. <br>
&nbsp; f) Tambahkan built-in role "Read and write to any database". <br>
4. Untuk menyambungkan dengan kode, pada halaman utama Atlas, klik "Connect" pada cluster yang digunakan.
5. Pilih opsi "Drivers" atau "Mongo DB for VS Code".
6. Ikuti instruksi yang ada dan copy connection string yang disediakan.
7. Ganti connection string yang ada di `.env` ke connection milik pribadi, jangan lupa ganti passwordnya.
8. Jalankan `npm start` untuk melihat apakah berhasil tersambung ke Mongo DB.

# Code Structure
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

# Cara Kerja Aplikasi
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