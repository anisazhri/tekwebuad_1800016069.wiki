# Membuat Navigasi Halaman dengan Angular

## A. Navigasi Halaman 
untuk membuat navigasi halaman, kita harus menjalankan project terlebih dahulu dengan perintah ng serve pada cmd, setelah itu baru membuka localhost.

1. Membuat pages baru dengan perintah ng generate pada git bash

![2](https://user-images.githubusercontent.com/62317084/78133876-6c803e80-7449-11ea-8850-92073c25396f.JPG)

2. jika berhasil, maka pada folder app akan terbuat folder pages yang berisi pages yang kita buat

![16](https://user-images.githubusercontent.com/62317084/78134362-355e5d00-744a-11ea-81b1-d5a6d6571da3.JPG)

3. buka folder dengan text editor

![17](https://user-images.githubusercontent.com/62317084/78134846-f977c780-744a-11ea-98f0-51616347db66.jpg)

4. pada file .html yang sudah dibuat kita beri isi

![4](https://user-images.githubusercontent.com/62317084/78134020-a3eeeb00-7449-11ea-90fd-307cdef99aca.JPG)

5. selanjutnya adalah mengecek file app.module.ts, file praktikum3 sudah terimport secara otomatis

![6](https://user-images.githubusercontent.com/62317084/78135806-ac94f080-744c-11ea-9477-e5a4c327aa7e.JPG)

6. pada file app-routing.module.ts ditambahkan routes yang diblok seperti pada gambar di bawah

![7](https://user-images.githubusercontent.com/62317084/78135845-bfa7c080-744c-11ea-868f-701201ba5841.JPG)

7. pada file utama ditambahkan syntax <a href yang berfungsi untuk me-link-kan tulisan yang dituju

![5](https://user-images.githubusercontent.com/62317084/78136210-6db36a80-744d-11ea-8502-0a0aab83cb9d.JPG)

8. maka hasilnya akan seperti ini

![8](https://user-images.githubusercontent.com/62317084/78136357-a7847100-744d-11ea-9b02-e518df4350d6.JPG)

9. menambahkan routerLink="/...." untuk mengarahkan isi ke halamannya masing-masing.

![9](https://user-images.githubusercontent.com/62317084/78136520-f5997480-744d-11ea-8808-ca757057da7f.JPG)

10. maka hasilnya seperti ini

![18](https://user-images.githubusercontent.com/62317084/78136860-83755f80-744e-11ea-8e15-7f016cd5357a.JPG)

11. membuat page baru yakni praktikum 4 sampai dengan 10

![10](https://user-images.githubusercontent.com/62317084/78136988-b61f5800-744e-11ea-8529-3bab68afba06.JPG)

12. setelah semua dibuat, cek kembali app.module.ts untuk memastikan bahwa semua file sudah terimport secara otomatis

![11](https://user-images.githubusercontent.com/62317084/78137234-2a59fb80-744f-11ea-80b0-88f53971926d.JPG)

13. lalu pada file app-routing.module.ts ditambahkan routes untuk file praktikum4 sampai praktikum10

![12](https://user-images.githubusercontent.com/62317084/78137347-57a6a980-744f-11ea-92e9-69ed444584c7.JPG)

14. menambahkan routerLink="/...." untuk mengarahkan isi ke halamannya masing-masing.

![13](https://user-images.githubusercontent.com/62317084/78137404-760ca500-744f-11ea-9675-e21b12f712b7.JPG)

15. maka hasilnya seperti ini. ketika linknya ditambahkan /nama masing-masing pages, maka akan memunculkan isi dari pages tersebut

![15](https://user-images.githubusercontent.com/62317084/78137475-976d9100-744f-11ea-8799-f3cb59b49f19.jpg)

![19](https://user-images.githubusercontent.com/62317084/78137777-11057f00-7450-11ea-8bdc-47f3cdcda35d.jpg)

## B. Push File ke Github

1. buka terminal pada file project yang telah dibuat 

![14](https://user-images.githubusercontent.com/62317084/78138185-bb7da200-7450-11ea-99b5-fcb68d9a934c.jpg)

2. mengetik perintah git add . untuk menambahkan semua file yang sudah dibuat

![20](https://user-images.githubusercontent.com/62317084/78138513-38a91700-7451-11ea-9ce7-aaf44f1ed8ae.JPG)

3. mengetik perintah git status untuk melihat dan memastikan apakah semua file yang dibuat tadi sudah berhasil ditambahkan

![22](https://user-images.githubusercontent.com/62317084/78138519-3b0b7100-7451-11ea-883c-1dd54c115740.JPG)

4. mengetik git commit -m "bebas" sebelum mem-push file

![23](https://user-images.githubusercontent.com/62317084/78138525-3d6dcb00-7451-11ea-967b-d31f7b5fe4e8.JPG)

5. mengetik push file -u origin master untuk mengirimkan perubahan ke master branch dari remote repository yang berhubungan dengan direktori kerja.

![24](https://user-images.githubusercontent.com/62317084/78138527-3e9ef800-7451-11ea-9eaa-440ab8d2f9de.JPG)

6. jika tampilan seperti pada gambar di bawah, artinya perubahan/update telah selesai dan berhasil dilakukan.

![25](https://user-images.githubusercontent.com/62317084/78138532-3fd02500-7451-11ea-884f-f48856b3ab8f.JPG)

baik mungkin sampai disini saja, semoga bermanfaat!