Welcome to the tekweblanjut_1800016056 ( Adelia Putri) wiki!



## Membuat Aplikasi Buku-Alamat Menggunakan Angular 
Untuk membuat aplikasi buku-alamat ini kita membutuhkan beberapa software pendukung seperti Node-js + npm, Xampp, Angular, dan pastinya notepad++ atau visual code dan sejenisnya.
Langkah-langkah untuk membuat aplikasi buku-alamat ini yaitu 
1.	Pastikan semua software sudah terinstall.
2.	Buka CMD dan masuk ke direktori yang akan diletakkan project angular tersebut
3.	Jika sudah, ketikkan perintah ng new buku-alamat
![1](https://user-images.githubusercontent.com/62319506/79146579-cc34fd00-7dec-11ea-9c45-b6bb59886f81.jpg)
4.	Apabila project berhasil terbuat maka akan ada pemberitahuan packages installed successfully
![2](https://user-images.githubusercontent.com/62319506/79146583-cccd9380-7dec-11ea-9765-b4daef4bbb6a.jpg)
5.	Masuk Kembali ke direktori project yang telah dibuat menggunakan perintah cd [nama direktori project]
6.	Setelah masuk ketikkan perintah ng serve untuk mengaktifkan localhost
![3](https://user-images.githubusercontent.com/62319506/79146589-ce975700-7dec-11ea-9a0b-f074c133ad2d.jpg)
7.	Jika berhasil maka tampilan awalnya akan seperti gambar dibawah ini : 
![4](https://user-images.githubusercontent.com/62319506/79146593-cfc88400-7dec-11ea-9718-53765609f63e.jpg)
8.	Apabila localhost sedang berjalan atau aktif . maka untuk keluar atau memberhentikan prosesnya silahkan tekan ctrl + c. dan pilih y (yang berarti yes)
![5](https://user-images.githubusercontent.com/62319506/79146600-d0f9b100-7dec-11ea-871a-db6244e57a3d.jpg)
### **MEMASANG TEMPLATE** 
9.	Masukkan perintah ng add @angular/material
10.	 Pilih tamplate desain tamplate yang akan dipilih untuk tampilan aplikasi buku-alamat, setelah itu tamplate akan melakukan (installing), jangan di close apabila sedang melakukan penginstallan
![6](https://user-images.githubusercontent.com/62319506/79146602-d2c37480-7dec-11ea-8f0a-f94db7ed6f49.jpg)
11.	Jika telah berhasil menginstal, maka aka nada pemberitahuan packages install succesfully
![7](https://user-images.githubusercontent.com/62319506/79146608-d3f4a180-7dec-11ea-963b-9b76efff79d1.jpg)
12.	Gambar dibawah ini merupakan tampilan tamplate yang berhasil diinstall 
![8](https://user-images.githubusercontent.com/62319506/79146609-d48d3800-7dec-11ea-847f-5f5aa96284c8.jpg)
### **Menerapkan Tamplate dalam aplikasi**
13.	Memasukkan modul komponen Material Desain kedalam modul app.module.ts
![10](https://user-images.githubusercontent.com/62319506/79146617-d6ef9200-7dec-11ea-89a5-6b8ce7c47d6c.jpg)
14.	Memasukkan komponen desain pada app.component.html
![9](https://user-images.githubusercontent.com/62319506/79146613-d5be6500-7dec-11ea-9465-89eec0a543fd.jpg)

### **MEMBUAT TOOLBAR**

15.	Tambahkan CSS pada file app.component.css dengan kode berikut ini:
![11](https://user-images.githubusercontent.com/62319506/79146619-d820bf00-7dec-11ea-82bd-27bce6e413cb.jpg)
16.	Selanjutnya menambahkan komponen button pada app.module.ts
![12](https://user-images.githubusercontent.com/62319506/79146622-d951ec00-7dec-11ea-92ab-ae694e20205c.jpg)
17.	Kemudian menambahkan nama (Tambah Alamat) pada button tersebut 
![13](https://user-images.githubusercontent.com/62319506/79146630-dc4cdc80-7dec-11ea-9bac-f9d1ebeb8b6c.jpg)
### **MEMBUAT CARD  DAFTAR ALAMAT**

Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

18.	Tambahkan komponen card, icon, dan list  (contohnya terdapat pada gambar ) pada app.module.ts 
![14](https://user-images.githubusercontent.com/62319506/79146636-de16a000-7dec-11ea-8a1f-8f8863619dd4.jpg)
19.	Membuat desain card pada app.component.html..
![15](https://user-images.githubusercontent.com/62319506/79146641-e1119080-7dec-11ea-9288-26f5a6aa8672.jpg)
20.	Silahkan cari gambar yang diinginkan . kemudian simpan pada folder src/assets. Dikarenakan pada file app.component.html pemanggilan gambar di arahkah ke folder tersebut.
![16](https://user-images.githubusercontent.com/62319506/79146643-e2db5400-7dec-11ea-8c52-6ed5c8f41fdc.jpg)
21.     Tambahkan css.container pada app.component.css. contohnya pada gambar dibawah ini . 
![17](https://user-images.githubusercontent.com/62319506/79146649-e53dae00-7dec-11ea-9355-d4f675eca34b.jpg)
** Maka akan terlihat hasil  seperti ini setelah penambahan gambar**
![18](https://user-images.githubusercontent.com/62319506/79146654-e8389e80-7dec-11ea-86b1-3ab1e0c9b5f9.jpg)

### **MEMBUAT LIST MENU**

22.	Selanjutnya membuat list ( detail, edit, delete ) . 
23.	Tambahkan komponen MatMenuModule pada file app.module.ts
![19](https://user-images.githubusercontent.com/62319506/79146663-ea9af880-7dec-11ea-9251-6ad1612ea800.jpg)
24.	Kemudian tambahkan bagian detail, edit, delete pada b
![20](https://user-images.githubusercontent.com/62319506/79146666-ecfd5280-7dec-11ea-8974-96c32c30f14a.jpg)
25.	Maka tampilannya akan menjadi seperti gambar dibawah ini 
![21](https://user-images.githubusercontent.com/62319506/79146669-ef5fac80-7dec-11ea-9860-2365e318b470.jpg)
### **MEMBUAT DIALOG PENAMBAHAN ALAMAT** 
26.	Menambahkan MatDialog, MatFormField, dan MatInput pada app.module.ts
![22](https://user-images.githubusercontent.com/62319506/79146674-f090d980-7dec-11ea-94ff-5dfa49cdeae5.jpg)
27.	Selanjutnya hal terpenting adalah membuat folder atau component tambah-alamat dengan cara memasukkan perintah ng generate component tambah-alamat. Maka secara otomatis folder atau file tersebut akan terbuat
![23](https://user-images.githubusercontent.com/62319506/79146679-f25a9d00-7dec-11ea-8fac-e8514e9119c6.jpg)
27.	Selanjutnya hal terpenting adalah membuat folder atau component tambah-alamat dengan cara memasukkan perintah ng generate component tambah-alamat. Maka secara otomatis folder atau file tersebut akan terbuat
![24](https://user-images.githubusercontent.com/62319506/79146683-f2f33380-7dec-11ea-8c22-ccf8c51409d7.jpg)
29.	Gambar dibawah ini merupakan codingan yang dapat dilakukan untuk menampilkan form tambah alamat . kita dapat mengedit pada bagian component :
-	App. Modul.ts
-	Tambah-alamat.component.html
-	App.component.html
-	App.component.ts
![25](https://user-images.githubusercontent.com/62319506/79146686-f4bcf700-7dec-11ea-9930-86202a00ca00.jpg)
![27](https://user-images.githubusercontent.com/62319506/79146699-f8e91480-7dec-11ea-897b-1d9ff7f1e11c.jpg)
![28](https://user-images.githubusercontent.com/62319506/79146713-fd153200-7dec-11ea-93ad-d30ea18b275f.jpg)
![30](https://user-images.githubusercontent.com/62319506/79146727-02727c80-7ded-11ea-86ef-ba42b09af7e1.jpg)
### **MEMBUAT DIALOG DETAIL ALAMAT**

30.	Masukkan perintah ng generate component detail-alamat
![31](https://user-images.githubusercontent.com/62319506/79146729-043c4000-7ded-11ea-9f6a-7d67eb184c80.jpg)
31.	Tambahkan kode pada component detail-alamat.component.html, dan pastikan pada app.module.ts sudah dimasukkan import terhadap DetailAlamatComponent dibagian EntryComponent. Gambar dibawah ini merupakan contoh kode apa saja yang dapat dimasukkan pada bagian pembuatan detail alamat 
![32](https://user-images.githubusercontent.com/62319506/79146737-069e9a00-7ded-11ea-82db-395abeaadfc1.jpg)
![33](https://user-images.githubusercontent.com/62319506/79146742-08685d80-7ded-11ea-8882-f7ace48ed1d8.jpg)
![34](https://user-images.githubusercontent.com/62319506/79146750-0b634e00-7ded-11ea-8295-3378aa4c520e.jpg)
![35](https://user-images.githubusercontent.com/62319506/79146759-0f8f6b80-7ded-11ea-8e18-942bdb90b659.jpg)
### **MEMBUAT DIALOG KONFIRMASI HAPUS DATA**
32.	Masukkan perintah ng g c dialog-konfirmasi  pada CMD 
![36](https://user-images.githubusercontent.com/62319506/79146767-11f1c580-7ded-11ea-8edb-41663a99b299.jpg)
33.	Kemudian Menambahkan DialogKonfirmasiComponent pada atribut yang diperlukan seperti pada file app.component.ts, app.module.ts, dan melakukan pengeditan dibagian file dialog-konfimasi.component dengan ekstensi ts, html. Gambar dibawah ini merupakan contoh kode yang diperlukan pada saat pengeditan
![37](https://user-images.githubusercontent.com/62319506/79146410-97c14100-7dec-11ea-9099-6b8ba35c18b1.jpg)
![38](https://user-images.githubusercontent.com/62319506/79146422-9b54c800-7dec-11ea-83f8-d517bf1aee66.jpg)
![39](https://user-images.githubusercontent.com/62319506/79146431-9d1e8b80-7dec-11ea-900b-7de05057ef2d.jpg)
![40](https://user-images.githubusercontent.com/62319506/79146434-9e4fb880-7dec-11ea-9450-899d07868aa3.jpg)
### **MEMBUAT API MENGGUNAKAN CODEIGNITER**

 	API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. 

34.	Pastikan kita sudah mendownload API. Masukkan folder API tersebut pada folder xampp – htdoc. 
![41](https://user-images.githubusercontent.com/62319506/79146436-9f80e580-7dec-11ea-84ec-3ce3e1f2b171.jpg)
35.	Kemudian buka XAMPP . Aktifkan bagian apache , dan MySQL
![42](https://user-images.githubusercontent.com/62319506/79146440-a1e33f80-7dec-11ea-9563-517a68958352.jpg)
36.    kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
![43](https://user-images.githubusercontent.com/62319506/79146445-a3ad0300-7dec-11ea-8a1e-2b1baaca496c.jpg)
37.	Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
![44](https://user-images.githubusercontent.com/62319506/79146452-a60f5d00-7dec-11ea-902e-d57a5bd1806b.jpg)
38.	Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. tuliskan kode seperti gambar dibawah ini 
![45](https://user-images.githubusercontent.com/62319506/79146453-a6a7f380-7dec-11ea-863b-757c9f5eb886.jpg)
![46](https://user-images.githubusercontent.com/62319506/79146457-a7408a00-7dec-11ea-976f-28de09b4c0b6.jpg)
Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
![47](https://user-images.githubusercontent.com/62319506/79146461-a90a4d80-7dec-11ea-9ffb-ab5368efa0b6.jpg)
### **Menampilkan Data Server**

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. Lihatlah contohnya pada gambar dibawah ini 
![PHP](https://user-images.githubusercontent.com/62319506/79146574-ca6b3980-7dec-11ea-89c0-dbd0c9d61e68.jpg)

Jika berhasil melakukan penampilan data maka dibagian network – data akan terlihat data yang telah kita masukkan atau insert pada mysql. Gambar dibawah ini merupakan hasilnya. segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP detail, edit, dan delete.
![DATABASE](https://user-images.githubusercontent.com/62319506/79146558-c7704900-7dec-11ea-9506-fabf79620b91.jpg)
**Tampilan data bases yang berhasil dibuat **
![52](https://user-images.githubusercontent.com/62319506/79146482-b0315b80-7dec-11ea-8e93-6f7c1186c9f6.jpg)
### **Menampilkan Data pada Aplikasi Angular**
39.	lakukan pengeditan kode agar dapat melakukan penambahan data, memperbaharui data (edit), dan menghapus data
### **BAGIAN MENAMBAHKAN DATA BARU**

Pertama, buka kembali file api.service.ts, tambahkan Fungsi simpan(data), fungsi ini akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
![61](https://user-images.githubusercontent.com/62319506/79146511-b9bac380-7dec-11ea-9bb1-bbac918a2545.jpg)
Kedua, buka file tambah-alamat.component.ts. tambahkan ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).
![62](https://user-images.githubusercontent.com/62319506/79146513-baebf080-7dec-11ea-968e-d757686def1f.jpg)
Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.
![63](https://user-images.githubusercontent.com/62319506/79146518-bc1d1d80-7dec-11ea-9f93-38100f401bd1.jpg)
Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini. Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. 
Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![64](https://user-images.githubusercontent.com/62319506/79146525-bde6e100-7dec-11ea-885b-a5158b37dfc3.jpg)
![55](https://user-images.githubusercontent.com/62319506/79146495-b3c4e280-7dec-11ea-8073-0e9f95d8fe8f.jpg)
![56](https://user-images.githubusercontent.com/62319506/79146497-b4f60f80-7dec-11ea-99c2-0ad78034ccb5.jpg)
![57](https://user-images.githubusercontent.com/62319506/79146501-b58ea600-7dec-11ea-9d88-cc09587824be.jpg)
### **BAGIAN MENGHAPUS DATA**

Bagian ini sudah ada diatas tentang penjelasannya. 
![Menghapus data](https://user-images.githubusercontent.com/62319506/79146567-c93a0c80-7dec-11ea-9ce2-aecab69ef3c7.jpg)
![53](https://user-images.githubusercontent.com/62319506/79146487-b1fb1f00-7dec-11ea-9d1b-e310bc89923a.jpg)
### **BAGIAN MENAMPILKAN DATA** 

-	Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
![65(edit)](https://user-images.githubusercontent.com/62319506/79146529-bfb0a480-7dec-11ea-8c0c-a1ea7e9ae875.jpg)

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut
![66](https://user-images.githubusercontent.com/62319506/79146533-c17a6800-7dec-11ea-98b1-2269d4860645.jpg)

Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
![67](https://user-images.githubusercontent.com/62319506/79146538-c3442b80-7dec-11ea-9eb4-2cd6601af360.jpg)
keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
![68](https://user-images.githubusercontent.com/62319506/79146541-c4755880-7dec-11ea-831e-30f12cf4dac9.jpg)

**Tampilan detail**
![58](https://user-images.githubusercontent.com/62319506/79146504-b6bfd300-7dec-11ea-8830-3992519ac61c.jpg)
40.	kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. 
![54(1)](https://user-images.githubusercontent.com/62319506/79154327-8c284700-7df9-11ea-8e66-787ffb1a3bdb.jpg)
Tampilan setelah melakukan penambahan data
![59](https://user-images.githubusercontent.com/62319506/79146508-b7f10000-7dec-11ea-93a6-74c6956faeb6.jpg)

### **Mendistribusikan Aplikasi ke Website**
![60](https://user-images.githubusercontent.com/62319506/79146510-b9222d00-7dec-11ea-836a-7c0834070a20.JPG)

Perintah tersebut akan menciptakan folder dist pada proyek Angular. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![folder build](https://user-images.githubusercontent.com/62319506/79146564-c8a17600-7dec-11ea-9a11-c0dd0a8f90f4.jpg)
**Tampilan jika membuka lewat localhost/buku-alamat**
![buka lewat buku-alamat](https://user-images.githubusercontent.com/62319506/79146552-c6d7b280-7dec-11ea-9dc9-cfec2b67a510.jpg)

### _**CATATAN SELAMA PEMBUATAN APLIKASI BUKU ALAMAT**_

   Sering terjadi error pada file app.component.ts, app.component.html, dan tambah-alamat.component, hal ini terjadi karena banyaknya kesalahan penulisan. error juga terjadi ketika dilakukannya penambahan alamat yang hanya bisa dilakukan apabila penambahan data dari MySQL, ternyata ada kesalahan antara penulisan, jadi penulisan pada sebuah fungsi harus sama pada setiap komponent sehingga apabila funsgi itu dipanggil, ia dapat bekerja.

kendala terberat pada pembuatan aplikasi buku-alamat ini adalah menyinkronkan antara setiap pembaharuan dengan kode-kode atau file-file yang terkait. yang terpenting harus jeli atau paham bagaimana cara melihat letak errornya.  


