pertama kita membuat folder buku-alamat melalui command line(cmd) dengan perintah ng new buku-alamat,nama folder tidak boleh mengunakan garis bawah.kemudian akan muncul Would you like to add Angular routing? (y/N). maka selanjutnya ketik y kemudian enter.kemudian pilih css kemudian enter lagi.seperti gambar berikut:

![1](https://user-images.githubusercontent.com/62318591/79060830-d30c2480-7cb3-11ea-9731-a6b5ab8cc118.PNG)
kemudian masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut,apabila proses sukses maka akn muncul compiled succerssfully.

![2](https://user-images.githubusercontent.com/62318591/79060832-d3a4bb00-7cb3-11ea-969a-d4b956192aa8.PNG)

selanjutnya memasang template dengan perintah ng add @angular/material,kemudian pilih sesuai keinginan template yang ingin di gunakan:

![3](https://user-images.githubusercontent.com/62318591/79060833-d4d5e800-7cb3-11ea-86c3-2089df771dcb.PNG)

Memasukkan modul komponen Material Desain kedalam modul app.module.ts Buka file app.module.ts dan tambahkan import {MatToolbarModule} from '@angular/material/toolbar'; dan MatToolbarModule seperti pada kode program berikut:

![4](https://user-images.githubusercontent.com/62318591/79060835-d6071500-7cb3-11ea-9429-3d20753352b6.PNG)
selanjutnya buka app.component.html kemudian tambah kode program seperti berikut,tampilan ini di gunakan untuk mengubah tampilan utama pada web buku alamat.

![5](https://user-images.githubusercontent.com/62318591/79060836-d7d0d880-7cb3-11ea-8a17-404b87fe5bba.PNG)

selanjutnya membuat toolbar yaitu kita akan menambahkan tombol buat alamat.pertama buka app.component.css kemudian tambahkan kode program berikut:

![6](https://user-images.githubusercontent.com/62318591/79060837-d8696f00-7cb3-11ea-9701-96b0b84e2cf4.PNG)

pada app.module.ts tambahkan import {MatButtonModule} from '@angular/material/button'; dan MatButtonModule, seperti pada gambar:

![7](https://user-images.githubusercontent.com/62318591/79060838-d9020580-7cb3-11ea-822b-6eed6ea12ee0.PNG)

kemudian buka app.component.html kemudian tambahkan kode program seperti berikut ini:

![8](https://user-images.githubusercontent.com/62318591/79060839-da333280-7cb3-11ea-8169-f9331aa9904e.PNG)

![9](https://user-images.githubusercontent.com/62318591/79060840-dacbc900-7cb3-11ea-81a1-81570eac7acb.PNG)

![10](https://user-images.githubusercontent.com/62318591/79060841-dc958c80-7cb3-11ea-90a7-a547f8e30ebb.PNG)

![11](https://user-images.githubusercontent.com/62318591/79060842-ddc6b980-7cb3-11ea-92ab-6c2b0fc9a2cc.PNG)

![12](https://user-images.githubusercontent.com/62318591/79060843-def7e680-7cb3-11ea-9a64-9e2de96ee9d6.PNG)

![13](https://user-images.githubusercontent.com/62318591/79060845-e0291380-7cb3-11ea-9a36-1bb596484321.PNG)

![14](https://user-images.githubusercontent.com/62318591/79060847-e1f2d700-7cb3-11ea-9dd3-9fd5fb798d66.PNG)

![15](https://user-images.githubusercontent.com/62318591/79060848-e3240400-7cb3-11ea-83f4-f784190c41d7.png)

![16](https://user-images.githubusercontent.com/62318591/79060849-e5865e00-7cb3-11ea-9cc7-b40e87c776d0.PNG)

![17](https://user-images.githubusercontent.com/62318591/79060851-e7502180-7cb3-11ea-8da4-a9711fbe70d5.PNG)

![18](https://user-images.githubusercontent.com/62318591/79060853-e919e500-7cb3-11ea-9aaf-b9513e940d6e.PNG)

![19](https://user-images.githubusercontent.com/62318591/79060854-e9b27b80-7cb3-11ea-820c-6e7517a32f49.PNG)

![20](https://user-images.githubusercontent.com/62318591/79060855-eae3a880-7cb3-11ea-9710-5e4a0339a4db.PNG)

![21](https://user-images.githubusercontent.com/62318591/79060797-ace68480-7cb3-11ea-81cd-3c22be438558.PNG)

![22](https://user-images.githubusercontent.com/62318591/79060798-af48de80-7cb3-11ea-8a04-372d259655c6.PNG)

![23](https://user-images.githubusercontent.com/62318591/79060799-b07a0b80-7cb3-11ea-9a17-06b652b32fef.PNG)

![24](https://user-images.githubusercontent.com/62318591/79060800-b243cf00-7cb3-11ea-9998-a81007f5d484.PNG)

![25](https://user-images.githubusercontent.com/62318591/79060801-b40d9280-7cb3-11ea-98bf-afdf1abd7e1e.PNG)

![26](https://user-images.githubusercontent.com/62318591/79060802-b53ebf80-7cb3-11ea-9f9a-c78f393dc3aa.PNG)

![27](https://user-images.githubusercontent.com/62318591/79060803-b66fec80-7cb3-11ea-8a7d-f66631709b00.PNG)

![28](https://user-images.githubusercontent.com/62318591/79060804-b7a11980-7cb3-11ea-804d-6adcf4657f5f.PNG)

![29](https://user-images.githubusercontent.com/62318591/79060805-b8d24680-7cb3-11ea-89e4-7965b7a9846d.PNG)

![30](https://user-images.githubusercontent.com/62318591/79060806-ba037380-7cb3-11ea-8e4c-6af739c8f867.PNG)

![31](https://user-images.githubusercontent.com/62318591/79060807-ba9c0a00-7cb3-11ea-9747-ac9bf6338160.PNG)

![32](https://user-images.githubusercontent.com/62318591/79060808-bb34a080-7cb3-11ea-8419-e7bd7c4d0c6c.PNG)

![33](https://user-images.githubusercontent.com/62318591/79060809-bcfe6400-7cb3-11ea-96e4-99504ff46530.PNG)

![34](https://user-images.githubusercontent.com/62318591/79060811-bd96fa80-7cb3-11ea-80c2-dc96e3fd9a82.PNG)

![35](https://user-images.githubusercontent.com/62318591/79060812-bec82780-7cb3-11ea-8cf1-3edf1795172c.PNG)

![36](https://user-images.githubusercontent.com/62318591/79060813-c091eb00-7cb3-11ea-9e94-741c6ada9b2a.PNG)

![37](https://user-images.githubusercontent.com/62318591/79060814-c12a8180-7cb3-11ea-9997-4d525a317308.PNG)

![38](https://user-images.githubusercontent.com/62318591/79060815-c25bae80-7cb3-11ea-8eea-b6f3413dcf95.PNG)

![39](https://user-images.githubusercontent.com/62318591/79060816-c38cdb80-7cb3-11ea-8bbb-e76c2b1494bd.PNG)

![40](https://user-images.githubusercontent.com/62318591/79060817-c4257200-7cb3-11ea-8268-07e2495c9765.PNG)

![41](https://user-images.githubusercontent.com/62318591/79060818-c687cc00-7cb3-11ea-8931-2e617f8e0b30.PNG)

![42](https://user-images.githubusercontent.com/62318591/79060819-c8518f80-7cb3-11ea-9787-e346a5284f8b.PNG)

![43](https://user-images.githubusercontent.com/62318591/79060820-c982bc80-7cb3-11ea-97ae-6364a3608f4f.PNG)

![44](https://user-images.githubusercontent.com/62318591/79060822-ca1b5300-7cb3-11ea-88d3-286dd4a346d2.PNG)

![45](https://user-images.githubusercontent.com/62318591/79060823-cb4c8000-7cb3-11ea-9c84-43506c59db70.PNG)

![46](https://user-images.githubusercontent.com/62318591/79060824-cbe51680-7cb3-11ea-84b9-6bc194b7e2f2.PNG)

![47](https://user-images.githubusercontent.com/62318591/79060825-cd164380-7cb3-11ea-9a9f-a3e372ad545e.PNG)

![48](https://user-images.githubusercontent.com/62318591/79060826-cee00700-7cb3-11ea-87c6-07dd1855e9da.PNG)

![49](https://user-images.githubusercontent.com/62318591/79060828-d0113400-7cb3-11ea-95f9-649bf6bf1256.PNG)

![50](https://user-images.githubusercontent.com/62318591/79060829-d1426100-7cb3-11ea-88cf-130543a3464c.PNG)


