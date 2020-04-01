MEMBUAT HALAMAN BARU DAN NAVIGASI PADA ANGULAR.

>>LANGKAH-LANGKAH :


1.	Buka folder tekweb1800016066 >src >app, klik kanan , pilih git bash here untuk melakukan modifikasi di dalam folder app
![1](https://user-images.githubusercontent.com/62321656/78169286-58553500-747b-11ea-9127-7fa50d88a192.png)

2.	Lalu akan otomatis masuk pada Git Bash >> Lalu ketikan perintah ng generate component/namafile. Hal tersebut berfungsi untuk membuat folder baru dengan nama pages yang didalamnya berisi folder student, home dan halaman baru. Contoh seperti gambar dibawah ini
![gitb](https://user-images.githubusercontent.com/62321656/78163267-5a66c600-7472-11ea-8724-67b819394808.png)

3.	Jika sudah maka dalam folder app akan muncul folder baru (pages) yg berisi file yang kita buat pada Git Bash sebelumnya
![pages](https://user-images.githubusercontent.com/62321656/78163319-71a5b380-7472-11ea-920a-062b34eed417.png)

4.	Buka File app.component.html, app.module.ts, app-routing.module.ts, dan halaman-baru.component.html pada notepad++
5.	Mengubah atau melakukan modifikasi pada bagian file untuk mendapatkan tampilan yang diinginkan
6.	Modifikasi File app.component.html.
Kita dapat melakukan pemanggilan link pada bagian home dan student dengan cara menambahkan syntax href, seperti pada gambar dibawah ini
![2](https://user-images.githubusercontent.com/62321656/78169369-7b7fe480-747b-11ea-9038-8b127d3570e2.png)

7.	Modifikasi file app.modul.ts
![3](https://user-images.githubusercontent.com/62321656/78169442-95b9c280-747b-11ea-9c2d-d72ef8a057f5.png)

8.	Modifikasi file app-routing.module.ts
![kod](https://user-images.githubusercontent.com/62321656/78163373-82eec000-7472-11ea-89c2-2514bffe5c09.png)

9.	Modifikasi file halaman-baru.component.html
![4](https://user-images.githubusercontent.com/62321656/78169509-b255fa80-747b-11ea-94a9-9deba941346f.png)

10.	Jika sudah selanjutnya buka CMD >> masuk ke direktori tekweb1800016066 >> lalu ketik ng serve
![trakhir](https://user-images.githubusercontent.com/62321656/78163434-94d06300-7472-11ea-94a6-35510e46db8a.png)

11.	Lalu buka Localhost:4200
12.	Maka tampilan akan seperti pada gambar dibawah ini 
![h0](https://user-images.githubusercontent.com/62321656/78170100-a454a980-747c-11ea-871d-7165468e9997.png)

13.	Jika ingin masuk/kembali ke halaman baru klik pada button maka akan masuk pada halaman yang dituju.


HASIL :

![h1](https://user-images.githubusercontent.com/62321656/78169572-ce599c00-747b-11ea-93d8-e48f8cdb2404.png)

![h2](https://user-images.githubusercontent.com/62321656/78169639-e6c9b680-747b-11ea-9353-ea45d142ee2c.png)

![h3](https://user-images.githubusercontent.com/62321656/78169676-f77a2c80-747b-11ea-8af9-199ffe6c9139.png)
