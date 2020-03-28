Pada kesempatan kali ini akan menulis mengenai cara instalasi angular serta mengunggah file ke github.

# A. Instalasi Angular
untuk menginstall Angular, kita harus memastikan bahwa NodeJs dan npm telah terinstall di device kita masing-masing dengan cara berikut.

![26](https://user-images.githubusercontent.com/62317084/77817362-edaf9c80-70fc-11ea-9218-0c325b716d8e.JPG)

jika sudah, maka kita dapat memulai instalasi angular.
### 1. Install Angular CLI dengan perintah berikut

![1](https://user-images.githubusercontent.com/62317084/77817367-f2745080-70fc-11ea-9b14-45e6872983ec.JPG)

ketik **N**
![2](https://user-images.githubusercontent.com/62317084/77817369-f607d780-70fc-11ea-9399-8474abfc35cb.JPG)

lalu ketik perintah ng version untuk melihat apakah angular CLI sudah berhasil terinstall atau belum.

![3](https://user-images.githubusercontent.com/62317084/77817450-71698900-70fd-11ea-8d2f-be10b85aebc0.JPG)

### 2. tentukan tempat penyimpanan untuk membuat project baru. saya memilih folder project di local disk D

![27](https://user-images.githubusercontent.com/62317084/77817503-da510100-70fd-11ea-931e-e20034de5fcb.JPG)

### 3. buat project baru dengan perintah-perintah berikut

![4 1](https://user-images.githubusercontent.com/62317084/77817517-02406480-70fe-11ea-8770-a64e60831566.JPG)

tunggu sampai selesai, biasanya akan memakan waktu beberapa menit tergantung dengan koneksi internet anda.

![5](https://user-images.githubusercontent.com/62317084/77817545-40d61f00-70fe-11ea-91c2-8a8787f5d81c.JPG)

jika sudah, maka project baru yang dibuat tadi akan muncul di tempat penyimpanan yang telah dipilih.

![6](https://user-images.githubusercontent.com/62317084/77817568-6f53fa00-70fe-11ea-96de-03b99ff5e105.JPG)

### 4. menjalankan project dengan perintah ng serve

![7](https://user-images.githubusercontent.com/62317084/77817607-b641ef80-70fe-11ea-832d-ff6b8d66f831.JPG)
![8](https://user-images.githubusercontent.com/62317084/77817628-dc678f80-70fe-11ea-9e8d-b7bc2ccf299d.JPG)

### 5. lalu masuk ke localhost:4200, maka tampilannya akan seperti ini

![10](https://user-images.githubusercontent.com/62317084/77817646-1c2e7700-70ff-11ea-8c9c-4ce870fc208e.jpg)

### 6. untuk membuat file baru maka kita masuk ke folder project yang telah dibuat, lalu buka subfolder src, lalu di dalamnya terdapat subfolder app. folder app dibuka di sublime atau text editor apapun. setelah terbuka, klik kanan pada app dan pilih new file

![11](https://user-images.githubusercontent.com/62317084/77817760-2c932180-7100-11ea-8298-fb678c8995c6.jpg)

### 7. simpan file dengan nama halaman-utama.html

![12](https://user-images.githubusercontent.com/62317084/77817780-459bd280-7100-11ea-9430-4bc0ba821669.JPG)

### 8. buatlah isi file html tersebut seperti gambar di bawah

![28](https://user-images.githubusercontent.com/62317084/77817805-7419ad80-7100-11ea-8b36-7cba23c46763.jpg)

### 9. jangan lupa pada file app.component.ts pada template URL diganti dengan file yang sudah dibuat tadi

![14](https://user-images.githubusercontent.com/62317084/77817836-9f040180-7100-11ea-9c22-b7ccfad07aad.JPG)

### 10. maka pada localhost:4200 akan otomatis terload dan menampilkan hasilnya

![15](https://user-images.githubusercontent.com/62317084/77817884-d5da1780-7100-11ea-8c55-0f7e05931f5b.jpg)

### 11. jika ingin menambahkan style pada file html tersebut dapat dibuat dibuat di app.component.css

![16](https://user-images.githubusercontent.com/62317084/77817946-32d5cd80-7101-11ea-9ab3-00a44128c53b.jpg)

dan begini hasilnya. setiap perubahan yang dibuat akan otomatis terload di localhost.

![17](https://user-images.githubusercontent.com/62317084/77817964-6284d580-7101-11ea-8b9a-e01df4addedf.jpg)

# B. Upload File ke Github

### 1. masuk ke situs github.com

![29](https://user-images.githubusercontent.com/62317084/77818111-7a108e00-7102-11ea-9e27-4f6ab562b437.jpg)

### 2. karena sebelumnya kita telah memiliki akun github, maka langsung sign in saja dan masuk ke repositori yang telah dibuat

![30](https://user-images.githubusercontent.com/62317084/77818136-acba8680-7102-11ea-8d1a-7ea6acc94160.jpg)

### 3. Langkah berikutnya silahkan menuju file project yang telah dibuat, dan buka terminal arahkan ke penyimpan file yang akan di upload.

![18](https://user-images.githubusercontent.com/62317084/77818173-f0ad8b80-7102-11ea-9ff9-bfe28653159c.jpg)

### 4. ketikkan git init, git add ., git commit -m "bebas", git status, git remote add origin diikuti url repo github, dan git push -u origin master

![19](https://user-images.githubusercontent.com/62317084/77818221-513cc880-7103-11ea-96eb-868f845a16a2.JPG)

![20](https://user-images.githubusercontent.com/62317084/77818222-539f2280-7103-11ea-8e6d-85b241700527.JPG)

![21](https://user-images.githubusercontent.com/62317084/77818223-54d04f80-7103-11ea-8e30-5128d4d89e28.JPG)

### 5. lalu setelah itu akan ada perintah untuk memasukkan username dan password

![23](https://user-images.githubusercontent.com/62317084/77818250-9234dd00-7103-11ea-80cc-c9826f828a6b.JPG)

![24](https://user-images.githubusercontent.com/62317084/77818252-93fea080-7103-11ea-8180-4d770e98d082.JPG)

![25](https://user-images.githubusercontent.com/62317084/77818282-d627e200-7103-11ea-8abc-c652bd4c3ae8.JPG)

### 6. Apabila proses di atas sudah dilakukan maka file project yang ada di penyimpanan komputer terintegrasi memanfaatkan repo di github. 

![31](https://user-images.githubusercontent.com/62317084/77818329-1dae6e00-7104-11ea-8323-cf97949e7fb7.jpg)

![32](https://user-images.githubusercontent.com/62317084/77818348-3ae33c80-7104-11ea-91c6-488287fa9571.jpg)

baik mungkin sampai disini saja, semoga bermanfaat!