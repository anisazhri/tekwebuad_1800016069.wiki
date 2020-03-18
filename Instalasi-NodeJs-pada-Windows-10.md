# **Instalasi NodeJS pada Windows 10**
***
## A. Teknologi Node.js
Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript.

Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. 

Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. 
Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.

Untuk mengeksekusi Javascript sebagai bahasa server diperlukan engine yang cepat dan mempunyai performansi yang bagus. Engine Javascript dari Google bernama V8-lah yang dipakai oleh Node.js yang juga merupakan engine yang dipakai oleh browser Google Chrome.

### Fitur dari Node.js

Berikut ini adalah beberapa fitur penting yang menjadikan Node.js pilihan pertama arsitek perangkat lunak.

* **Asynchronous and Event Driven:** Semua API perpustakaan Node.js asinkron, yaitu non-pemblokiran. Ini pada dasarnya berarti server berbasis Node.js tidak pernah menunggu API untuk mengembalikan data. Server pindah ke API berikutnya setelah memanggilnya dan mekanisme pemberitahuan Acara Node.js membantu server untuk mendapatkan respons dari panggilan API sebelumnya.

* **Very Fast:** Dibangun di V8 JavaScript Engine Google Chrome, perpustakaan Node.js sangat cepat dalam eksekusi kode.

* **Single Threaded but Highly Scalable:** Node.js menggunakan model single threaded dengan event looping. _Event mechanism_ membantu server untuk merespons dengan cara yang tidak menghalangi dan membuat server sangat skalabel dibandingkan dengan _traditional servers_ yang membuat _limited threads_ untuk menangani permintaan. Node.js menggunakan _single threaded program_ dan program yang sama dapat menyediakan layanan untuk jumlah permintaan yang jauh lebih besar daripada _traditional servers_ seperti Apache HTTP Server.

* **No Buffering:** Aplikasi Node.js tidak pernah buffer data apa pun. Aplikasi ini hanya menampilkan data dalam potongan.

* **License:** Node.js dirilis di bawah MIT license

## B. Ekosistem Sistem Operasi yang dipakai
Ekosistem sistem operasi yang dipakai adalah **Windows 10 Edition Home Single Edition, Versi 1903 (OS Build 18362.535) 64-bit** 

## C. Langkah-langkah instalasi Node.js

### 1. Download Node JS Installer pada website resminya

Pilih yang sesuai dengan sistem operasi anda, disini saya pilih yang windows installer 64-bit dengan ekstensi _.msi_. Sebaiknya pilih yang **LTS**.

![step1](https://user-images.githubusercontent.com/62317084/76925362-c17d6a00-690b-11ea-9798-e7c058352643.jpg)

Tunggu sampai proses download selesai.
### 2. Jalankan File yang sudah didownload
Jalankan file dengan cara klik kanan lalu pilih **install**.

![step 2](https://user-images.githubusercontent.com/62317084/76926172-4bc6cd80-690e-11ea-8a84-66565e266f8b.jpg)
### 3. Ikuti alur instalasi
Ikuti petunjuk dan User agreement. Dan Tunggu saja sampai proses instalasi selesai.

![step 3](https://user-images.githubusercontent.com/62317084/76926305-a19b7580-690e-11ea-8b47-99a9dd023396.jpg)

![step 4](https://user-images.githubusercontent.com/62317084/76926976-5eda9d00-6910-11ea-9858-cb05560faa96.jpg)

![step 5](https://user-images.githubusercontent.com/62317084/76926983-6306ba80-6910-11ea-8fb7-c5952c80888b.jpg)

![step 6](https://user-images.githubusercontent.com/62317084/76926988-669a4180-6910-11ea-9f27-86862d5c1d84.jpg)

![step 7](https://user-images.githubusercontent.com/62317084/76926994-6a2dc880-6910-11ea-8781-9800bedd8629.jpg)

![step 8](https://user-images.githubusercontent.com/62317084/76927007-731e9a00-6910-11ea-90d7-156f33174f7e.jpg)

![step 9](https://user-images.githubusercontent.com/62317084/76927013-77e34e00-6910-11ea-8e63-eb39840c6e9f.jpg)

Nahh.. Jika sudah mengikuti tahap-tahap diatas, maka NodeJS sudah berhasil diinstall.

### 4. Mengecek NodeJs dan NPM
Jika teman-teman ingin mengetahuinya bisa buka command prompt, dan ketikan kode berikut

Untuk melihat versi Node JS yang terinstall

![step 11](https://user-images.githubusercontent.com/62317084/76927577-ef65ad00-6911-11ea-9e3b-f5a5f46d84f2.jpg)

Untuk melihat versi NPM yang terinstall

![step 12](https://user-images.githubusercontent.com/62317084/76927582-f391ca80-6911-11ea-9477-ec8c29fe5da1.jpg)


Baik mungkin itu saja yang bisa disampaikan pada artikel kali, semoga bermanfaat!