Langkah-Langkah :
1.	Pastikan Laptop sudah terinstal NodeJS dan Angular.
2.	Membuat project baru Angular, bukalah Command Prompt (CMD) lalu ketikkan ng new buku-alamat. Pada saat akan proses pembuatan project akan muncul pertanyaan Would you like to add Angular routing? (y/N) maka ketik y lalu enter untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
3.	Kemudian akan muncul pertanyaan Which stylesheet format would you like to use? maka pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.
![1](https://user-images.githubusercontent.com/62321656/79884932-23a42000-8420-11ea-9882-ac59c1712a16.png)

4.	Setelah itu masuk kedalam folder aplikasi Angular dengan menuliskan perintah cd buku-alamat dan untuk menjalankan project maka ketiklah perintah ng serve seperti pada gambar berikut.
![2](https://user-images.githubusercontent.com/62321656/79885080-649c3480-8420-11ea-9b89-8788e2f8aadc.png)


![3](https://user-images.githubusercontent.com/62321656/79885245-b775ec00-8420-11ea-9063-a154fdaa4787.png)


5.	Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut.
-	app-routing-module.ts untuk mengatur navigasi.
-	app.component.css untuk membuat style desain user interface
-	app.component.html untuk membuat desain user interface.
-	app.component.spec.ts
-	app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
-	app.module.ts adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

6.	Memasang Template
-	Menambahkan material desain ke dalam project Angular dengan perintah ng add @angular/material, untuk material desain dapat diakses melalui http://material.angular.io. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan dan prosesnya seperti gambar berikut ini.
![4](https://user-images.githubusercontent.com/62321656/79886882-fe191580-8423-11ea-8ecc-b9684aac8196.png)

-	Tampilan Pada Localhost:4200
![5](https://user-images.githubusercontent.com/62321656/79891175-d4172180-842a-11ea-9db9-eb2bfca786fd.png)

7.	Sekarang kita akan memasang beberapa komponen UI framework kedalam aplikasi yang akan dibuat dengan langkah berikut.
-	Memasukkan modul suatu komponen material desain kedalam modul app.module.ts dengan cara membuka file app.module.ts pada Notepad++ lalu import komponen modul material desain seperti pada script program berikut.
![6](https://user-images.githubusercontent.com/62321656/79891167-d0839a80-842a-11ea-83b1-474362b089b2.png)


-	Modul komponen Toolbar telah di import pada tahap pertama. Selanjutnya adalah men-import komponen material desain kedalam file app.component.html (buka melalui Notepad++). Hapus semua script pada file tersebut dan ganti dengan komponen toolbar seperti pada script program berikut
![7](https://user-images.githubusercontent.com/62321656/79891321-09bc0a80-842b-11ea-8f5d-1176ce6cf50e.png)

-	Tambahkan button pada app.component.html didalam Toolbar
![8](https://user-images.githubusercontent.com/62321656/79891332-0d4f9180-842b-11ea-97af-2e33fff63b26.png)


8.	Membuat Toolbar
-	Bukalah file app.component.css pada Notepad++ lalu tambahkan script seperti berikut.
![9](https://user-images.githubusercontent.com/62321656/79891334-0f195500-842b-11ea-9ee2-cdd931aad342.png)


-	Menambahkan didalam modul yaitu komponen Button pada file app.module.ts seperti gambar berikut.
![10](https://user-images.githubusercontent.com/62321656/79891342-104a8200-842b-11ea-8a24-7b5593387fe1.png)


-	Menambahkan komponen Button pada file app.component.html didalam Toolbar seperti gambar berikut.
![11](https://user-images.githubusercontent.com/62321656/79891352-12acdc00-842b-11ea-8a57-880ea8f67db5.png)


9.	Membuat Card Daftar Alamat Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
-	Memasukkan komponen Card, List, dan Icon kedalam file app.module.ts seperti gambar berikut.
![12](https://user-images.githubusercontent.com/62321656/79891359-13de0900-842b-11ea-8d68-791d3a740f4c.png)


-	Membuat desain card pada file app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu perlu menambahkan gambar dengan nama ava1.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![13](https://user-images.githubusercontent.com/62321656/79891365-150f3600-842b-11ea-8774-fb880226cbe5.png)


-	Menambahkan CSS pada file app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah seperti gambar berikut.
![14](https://user-images.githubusercontent.com/62321656/79891370-16406300-842b-11ea-8978-62fea9008404.png)


10.	Membuat List Menu
-	Menambahkan kode pada file app.module.ts seperti berikut.
![15](https://user-images.githubusercontent.com/62321656/79891375-17719000-842b-11ea-9d4b-7e61a3a8b955.png)


-	Tambahkan kode pada file app.component.html seperti berikut
![16](https://user-images.githubusercontent.com/62321656/79891380-193b5380-842b-11ea-9ec2-aece139d6639.png)


-	Tampilan pada localhost:4200 seperti gambar berikut.
![17](https://user-images.githubusercontent.com/62321656/79891382-19d3ea00-842b-11ea-8339-de6027750803.png)

11.	Dialog Penambahan Alamat
-	Tambahkan modul MatDialog, MatFormField, dan MatInput pada file app.module.ts.
![18](https://user-images.githubusercontent.com/62321656/79891388-1b9dad80-842b-11ea-931c-550ae15b3038.png)

-	Membuat component baru untuk membuat desain dialog. Melalui CMD, ketikkan perintah ng generate component tambah- alamat seperti gambar berikut.
![19](https://user-images.githubusercontent.com/62321656/79891391-1cceda80-842b-11ea-9554-9d98dc0b6458.png)


-	Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada file app.module.ts. Lalu tambahkan komponen pada atribut EntryComponents yang ada pada file app.module.ts seperti gambar berikut:
![20](https://user-images.githubusercontent.com/62321656/79891396-1e000780-842b-11ea-828b-b3d95193bf12.png)

-	Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut.
![21](https://user-images.githubusercontent.com/62321656/79891400-1fc9cb00-842b-11ea-9888-64ab2aa28b41.png)

-	Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![22](https://user-images.githubusercontent.com/62321656/79891405-20626180-842b-11ea-8a1c-ab8e88fb9e0a.png)

-	Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html untuk memanggil fungsi buatAlamat() yang sudah dibuat pada langkah sebelumnya.
![23](https://user-images.githubusercontent.com/62321656/79891414-235d5200-842b-11ea-9f71-da4e47a96f30.png)

-	Tampilan pada localhost:4200 seperti gambar berikut
![24](https://user-images.githubusercontent.com/62321656/79891416-23f5e880-842b-11ea-8612-bd62075c833d.png)

12.	Dialog Detail Alamat
-	Buatlah komponen baru dengan menuliskan perintah berikut ini pada CMD.
![25](https://user-images.githubusercontent.com/62321656/79891418-25271580-842b-11ea-9e84-684ff3eeb26e.png)

-	Tambahkan kode HTML berikut ini pada file detail-alamat.component.html seperti gambar berikut.
![26](https://user-images.githubusercontent.com/62321656/79891429-29ebc980-842b-11ea-907a-038b4ad6a920.png)

-	Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts.
![27](https://user-images.githubusercontent.com/62321656/79891443-3112d780-842b-11ea-846a-8fa04e653552.png)

-	Tambahkan juga komponen DetailAlamatComponent pada file app.component.ts dan buat juga fungsi untuk membuka dialog seperti gambar berikut.
![28](https://user-images.githubusercontent.com/62321656/79891453-340dc800-842b-11ea-9bdf-12b69ea52ec7.png)

-	Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu pada file app.component.html
![29](https://user-images.githubusercontent.com/62321656/79891457-35d78b80-842b-11ea-81c0-ebd26894a0ec.png)

13.	Membuat Dialog Konfirmasi Hapus Data
-	Membuat komponen dialog-konfirmasi menggunakan perintah ng g c dialog-konfirmasi. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
![30](https://user-images.githubusercontent.com/62321656/79891462-37a14f00-842b-11ea-9e86-79a451a209d9.png)

-	Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts. Kemudian import komponen DialogKonfirmasiComponent pada file app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![31](https://user-images.githubusercontent.com/62321656/79891465-38d27c00-842b-11ea-9b8a-0b05e36f98f3.png)
![32](https://user-images.githubusercontent.com/62321656/79891479-3b34d600-842b-11ea-991a-dfd2e59f3748.png)

-	Tambahkan kode HTML pada file dialog-konfirmasi.html.
![33](https://user-images.githubusercontent.com/62321656/79891290-fc9f1b80-842a-11ea-9bed-86ccb00d6ee6.png)

-	Menambahkan fungsi konfirmasi() pada file dialog-konfirmasi.component.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![34](https://user-images.githubusercontent.com/62321656/79891297-ff9a0c00-842a-11ea-84ce-d9bc1bc3db04.png)

-	Tampilan pada localhost:4200 seperti gambar berikut.
![35](https://user-images.githubusercontent.com/62321656/79891299-00cb3900-842b-11ea-800b-0165805ce04d.png)
![36](https://user-images.githubusercontent.com/62321656/79891302-0163cf80-842b-11ea-9fd0-4f5cf262e22d.png)

14.	Membuat API menggunakan Codeigniter Pada tahap ini pastikan PC/Komputer memiliki Apache web service dengan menggunakan aplikasi XAMPP yang dapat membantu membuat web service dengan mudah.
-	Membuat API menggunakan Codeigniter dan disarankan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api. Pastikan isi folder rest-api adalah seperti berikut.
![37](https://user-images.githubusercontent.com/62321656/79891771-a9799880-842b-11ea-916d-bf9237ab179d.png)


15.	Mengatur Koneksi HTTP Angular Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.
-	Pertama, kita perlu untuk memasang modul HTTP pada file app.module.ts seperti tampak pada kode berikut.
![38](https://user-images.githubusercontent.com/62321656/79891800-b26a6a00-842b-11ea-9985-8d6e7513c784.png)

-	Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api melalui CMD.
![39](https://user-images.githubusercontent.com/62321656/79891817-b8f8e180-842b-11ea-8b8a-8d1528777be9.png)
-	Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Ketikkan kode berikut ini pada file api.service.ts.
![40](https://user-images.githubusercontent.com/62321656/79891838-c57d3a00-842b-11ea-84b9-90ac589b3cd3.png)

-	Membuat fungsi pada file api.service.ts. Perhatikan kode berikut
![41](https://user-images.githubusercontent.com/62321656/79891846-c6ae6700-842b-11ea-91a0-8ddad17e1d79.png)
-	Setelah itu, memanggil data pada server melalui komponen file app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
![42](https://user-images.githubusercontent.com/62321656/79891849-c746fd80-842b-11ea-9295-c87d427c1d97.png)

-	Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network lalu klik pada bagian status jika sukses maka akan muncul tulisan OK dan perhatikan gambar berikut.
![43](https://user-images.githubusercontent.com/62321656/79893711-a3d18200-842e-11ea-9016-2788e0e63fac.png)
16.	Menampilkan Data Server
-	Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![44](https://user-images.githubusercontent.com/62321656/79891862-cca44800-842b-11ea-9ce3-3faaaaf86505.png)


-	Buatlah data sample dengan mengeksekusi kode sql berikut
![45](https://user-images.githubusercontent.com/62321656/79891865-cdd57500-842b-11ea-8785-bd9d7fab2aaa.png)

-	Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah sebelumnya.
![46](https://user-images.githubusercontent.com/62321656/79891870-cf06a200-842b-11ea-99b5-a1dd50271aa1.png)

-	Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![47](https://user-images.githubusercontent.com/62321656/79891875-d0d06580-842b-11ea-83b5-c3b505fcc595.png)


17.	Menampilkan Data pada Aplikasi Angular
-	Update file api.service.ts sehingga menjadi seperti kode berikut.
![48](https://user-images.githubusercontent.com/62321656/79891878-d168fc00-842b-11ea-83a8-45ea4c799ef1.png)

-	Update file app.component.ts seperti berikut.
![49](https://user-images.githubusercontent.com/62321656/79891879-d2019280-842b-11ea-93c3-

-	Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![50](https://user-images.githubusercontent.com/62321656/79891624-759e7300-842b-11ea-9f4f-4f41478cc475.png)

-	Update file app.component.html sehingga seperti pada kode berikut.
![51](https://user-images.githubusercontent.com/62321656/79891637-7b945400-842b-11ea-82ca-2f26a5c8189a.png)

-	Tampilan pada localhost:4200 seperti gambar berikut.
![52](https://user-images.githubusercontent.com/62321656/79891643-7d5e1780-842b-11ea-8c4a-6e9fcaa24208.png)

18.	Menambahkan Data Baru
-	Buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini.
![53](https://user-images.githubusercontent.com/62321656/79891648-80f19e80-842b-11ea-8b85-d4af4e36a42a.png)

-	Buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut.
![54](https://user-images.githubusercontent.com/62321656/79891654-8353f880-842b-11ea-8131-0b4588ada15d.png)

-	Buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut.
![55](https://user-images.githubusercontent.com/62321656/79891656-83ec8f00-842b-11ea-9a20-4175994b75ed.png)
-	Tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut.
![56](https://user-images.githubusercontent.com/62321656/79891660-85b65280-842b-11ea-9d2d-6fda3b5c8245.png)

19.	Membuat List Daftar Alamat Otomatis Diperbarui
-	Buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini.
![57](https://user-images.githubusercontent.com/62321656/79891670-8949d980-842b-11ea-9d14-d628514a9a50.png)
20.	Menampilkan Data
-	Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
![58](https://user-images.githubusercontent.com/62321656/79891677-8a7b0680-842b-11ea-9468-3a1a1019a350.png)

-	Buka file app.component.ts dan sesuaikan kode dengan kode berikut.
![59](https://user-images.githubusercontent.com/62321656/79891686-8cdd6080-842b-11ea-9023-63220b56657c.png)

-	Buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut.
![60](https://user-images.githubusercontent.com/62321656/79891715-96ff5f00-842b-11ea-960e-38303b10f9fe.png)

-	Buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini.
![61](https://user-images.githubusercontent.com/62321656/79891716-98c92280-842b-11ea-88a9-e742d3f33be1.png)

21.	Memperbarui Data
-	Buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item).
![62](https://user-images.githubusercontent.com/62321656/79891722-9a92e600-842b-11ea-84a2-1ba40f60f026.png)
-	Sesuaikan kode pada file app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut.
![63](https://user-images.githubusercontent.com/62321656/79891729-9cf54000-842b-11ea-9866-8a338f6dcd50.png)
-	Sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini.
![64](https://user-images.githubusercontent.com/62321656/79891734-9e266d00-842b-11ea-9635-c09caa209138.png)
-	Sesuaikan kode pada file app.component.ts menjadi seperti berikut ini.
![65](https://user-images.githubusercontent.com/62321656/79891739-9ff03080-842b-11ea-8b5d-bd7a63a4a4ac.png)

22.	Menghapus Data
-	Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada file app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut.
![66](https://user-images.githubusercontent.com/62321656/79891744-a1b9f400-842b-11ea-820a-bce930635144.png)

-	Pastikan perintah hapus pada tombol sudah dilengkapi dengan parameter id data dengan kode berikut.
![67](https://user-images.githubusercontent.com/62321656/79891751-a383b780-842b-11ea-8d3a-cef2b365f52c.png)

23.	Mendistribusikan Aplikasi ke Website
-	Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah ng build --base-href ./. Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![68](https://user-images.githubusercontent.com/62321656/79891756-a54d7b00-842b-11ea-969a-d1adb0855a39.png)

-	File-file dibawah ini merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat.
![69](https://user-images.githubusercontent.com/62321656/79891762-a5e61180-842b-11ea-9375-6198505f99c1.png)

Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama yang berhasil didistribusikan dalam web. File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.

~Selain itu, selama proses membuat project 1 ini saya mengalami kendala pada internet sehingga pengerjaannya cukup lama. Seperti Eror ketika menginstall buku-alamat, itu membutuhkan waktu berhari-hari sehingg sangat menguras waktu.
~Terimakasih, sekian.
