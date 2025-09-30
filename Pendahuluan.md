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
| aws/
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
### 