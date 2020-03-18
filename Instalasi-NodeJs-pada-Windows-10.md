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
ekosistem sistem operasi yang dipakai adalah **Windows 10 Edition Home Single Edition, Versi 1903 (OS Build 18362.535) 64-bit** 

## C. Langkah-langkah instalasi Node.js

1. ![alt="teks alt gambar"/>](<img src="/link/url/step1.jpg" )