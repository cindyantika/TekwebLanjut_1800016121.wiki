1. Buat folder buku alamat dengan perintah _ng new buku-alamat_
![1](https://user-images.githubusercontent.com/62324886/79340891-24870e80-7f55-11ea-8742-6f05cc19bf21.png)
2. Install template dengan perintah _ng add @angular/material_
![2](https://user-images.githubusercontent.com/62324886/79340895-251fa500-7f55-11ea-9d9b-8967f4265304.png)
3. app.component.html
![3](https://user-images.githubusercontent.com/62324886/79340897-251fa500-7f55-11ea-8363-a195ce7e3370.png)
4. app.module.ts
![4](https://user-images.githubusercontent.com/62324886/79340901-25b83b80-7f55-11ea-8f10-1608486cca7b.png)
![5](https://user-images.githubusercontent.com/62324886/79340902-2650d200-7f55-11ea-9301-9d02c386d328.png)
5. app.component.ts
![6](https://user-images.githubusercontent.com/62324886/79340904-2781ff00-7f55-11ea-9534-32f83cbbbd06.png)
![7](https://user-images.githubusercontent.com/62324886/79340906-2781ff00-7f55-11ea-8bbd-1f5a8a93cb22.png)
6. app.component.css
![8](https://user-images.githubusercontent.com/62324886/79340910-281a9580-7f55-11ea-9fb6-09f24cd67cb2.png)
7. selanjutnya kita buat api service dengan perintah _ng g service api_ setelah itu pada api.services.ts kita isikan seperti ini
![9](https://user-images.githubusercontent.com/62324886/79340913-28b32c00-7f55-11ea-8bf3-9820597d45d0.png)
8. pada xampp/htdocs/rest-api/applications/config/database.php
![10](https://user-images.githubusercontent.com/62324886/79340915-28b32c00-7f55-11ea-8c93-1d6554a8ee47.png)
9. xampp/htdocs/rest-api/applications/controllers/api.php
![11](https://user-images.githubusercontent.com/62324886/79340918-294bc280-7f55-11ea-8fe2-c128a5a8d34d.png)
10. lalu kita cek statusnya
![12](https://user-images.githubusercontent.com/62324886/79340848-1cc76a00-7f55-11ea-8b52-0316250064b9.png)
11. buat database buku_alamat lalu buat table alamat dan isikan kolom sesuai gambar dibawah
![13](https://user-images.githubusercontent.com/62324886/79340852-1df89700-7f55-11ea-8f4e-200fafddc487.png)
12. tambahkan data dengan perintah query seperti dibawah ini
![14](https://user-images.githubusercontent.com/62324886/79340855-1e912d80-7f55-11ea-8ac7-2ae7907c1e83.png)
13. kita cek data yang kita buat tadi dan ini hasilnya
![15](https://user-images.githubusercontent.com/62324886/79340857-1f29c400-7f55-11ea-9eb0-09eb3f22c89e.png)
14. kita bikin folder tambah alamat dengan perintah _ng g c tambah-alamat_ lalu pada tambah-alamat.component.html kita isikan seperti dibawah ini
![16](https://user-images.githubusercontent.com/62324886/79340859-1fc25a80-7f55-11ea-82b3-78108330fc7b.png)
15. pada tambah-alamat.component.ts kita isikan seperti dibawah
![17](https://user-images.githubusercontent.com/62324886/79340863-1fc25a80-7f55-11ea-9252-83e27acd11ba.png)
16. lalu kita buat folder dialog-konfirmasi dengan perintah _ng g c dialog-konfirmasi_ lalu pada dialoh-konfirmasi.component.html kita isikan seperti dibawah ini
![18](https://user-images.githubusercontent.com/62324886/79340864-205af100-7f55-11ea-8cb1-998133f14f14.png)
17. pada dialog-konfirmasi.component.ts kita isikan seperti ini
![19](https://user-images.githubusercontent.com/62324886/79340865-20f38780-7f55-11ea-8da0-edfdd5debff0.png)
18. selanjutnya kita buat folder detail-alamat dengan perintah _ng g c detail-alamat_ dan pada detail-alamat.component.html kita isikan seperti ini
![20](https://user-images.githubusercontent.com/62324886/79340866-20f38780-7f55-11ea-9487-87c4fd0c8857.png)
19. isikan detail-alamat.component.ts seperti dibawah
![21](https://user-images.githubusercontent.com/62324886/79340870-218c1e00-7f55-11ea-9a6f-3517db377bb2.png)
20. selanjutnya kita distribusikan aplikasi ke website dengan perintah _ng build --base-href_ nanti akan terbuat folder pada dist yang bernama buku-alamat
![22](https://user-images.githubusercontent.com/62324886/79340874-2224b480-7f55-11ea-8802-332c4bb107f4.png)
21. lalu pidahkan folder buku-alamat yang kita buat dengan perintah _ng build --base-href_ tadi ke xampp/htdocs agar aplikasi dapat dibuka dengan browser .
![23](https://user-images.githubusercontent.com/62324886/79340875-2224b480-7f55-11ea-92f1-283ada3799ad.png)

dibawah ini adalah hasil aplikasi CRUD(Create Read Update Delete) yang saya buat:
1. Read
![24](https://user-images.githubusercontent.com/62324886/79340878-22bd4b00-7f55-11ea-99bb-e565e8f4359a.png)
2. Create
![25](https://user-images.githubusercontent.com/62324886/79340880-2355e180-7f55-11ea-813f-a7a0522d44a9.png)
3. Update
![26](https://user-images.githubusercontent.com/62324886/79340887-23ee7800-7f55-11ea-9f54-df242304375f.png)
4. Delete
![27](https://user-images.githubusercontent.com/62324886/79340888-23ee7800-7f55-11ea-8ba9-ebe581d69684.png)