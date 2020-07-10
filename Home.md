Nama : Merlina 
NIM : 1800016022

Membuat Form Login dengan menggunakan framework CodeIgniter
__________________________________________________________________________________________

CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka. CI memungkinkan pengembang
fokus pada proyek dengan meminimalkan penulisan kode yang diperlukan. CI dapat diinstal dalam beberapa cara yaitu: secara manual, menggunakan Composer , atau menggunakan Git


Langkah- langkah :

1. Hal yang dilakukan pertama yaitu mendownload CodeIgniter, lalu setelah di download Extract file hasil download, letakkan didalam file htdocs pada xampp

2. Setelah itu dapat dilakukan test Instalasi dengan menggunakan CMD, nyalakan Mysql terlebih dahulu di XAMPP , 

![1](https://user-images.githubusercontent.com/62318698/87147810-7f6f9e00-c2d7-11ea-8046-35802bec961b.PNG)


3. Untuk mengetes hasil instalasi dapat menggunakan browser dengan alamat : http://localhost:8080.  Maka hasilnya akan seperti dibawah ini

![2](https://user-images.githubusercontent.com/62318698/87147830-88606f80-c2d7-11ea-8422-251254de3012.PNG)


4. Selanjutnya membuat database dengan nama Ci4 yang memuat tabel : Nama, No tlp, Email dan password

![3](https://user-images.githubusercontent.com/62318698/87147856-92826e00-c2d7-11ea-802f-b1a73b471b5c.PNG)

5. Selanjutnya buka Aplikasi sublime Text , dan buka file framework CodeInteger yang telah di download sebelumnya. Lalu Buka file env dan rename menjadi .env , pada baris ke 17 hapus tanda # dan tambahkan text Development seperti dibawah ini ! 

![4](https://user-images.githubusercontent.com/62318698/87147887-9b733f80-c2d7-11ea-8211-a4e3145e77a9.PNG)


6. Lalu pada bagian database ubahlah beberapa nama file yang sesuai dengan file yang anda buat. EX : nama database 
 
![5](https://user-images.githubusercontent.com/62318698/87147905-a1692080-c2d7-11ea-8dd3-f2f41fd287ab.PNG)

7. Setelah itu membuat tampilan untuk Sign Up . Tampilan sign up berisi Nama, No tlp, email, password dan button submit, Kurang lebih kodenya seperti dibawah ini :

![6](https://user-images.githubusercontent.com/62318698/87147935-b1810000-c2d7-11ea-879d-56018900baee.PNG)

8. Setelah itu membuat tampilan untuk log in, kurang lebih seperti berikut :

![tlogin](https://user-images.githubusercontent.com/62318698/87151993-0f651600-c2df-11ea-9b50-41e9dfd37bcb.PNG)


9. Setelah membuat tampilan untuk sign up dan log in lalu membuat kode php untuk personal, seperti dibawah ini :

![tmpiln-m7](https://user-images.githubusercontent.com/62318698/87147943-b6de4a80-c2d7-11ea-8e72-b9484af55b18.PNG)


10. Setelah itu menyamakan nama file database yang anda buat dengan yang didalamnya

![dtbs8](https://user-images.githubusercontent.com/62318698/87147961-bcd42b80-c2d7-11ea-8858-49b14ab7912b.PNG)


11. Lalu ganti nama file di dalam file routers dengan yang sesuai anda buat

![roters9](https://user-images.githubusercontent.com/62318698/87147980-c3fb3980-c2d7-11ea-96f3-9ce18cd19893.PNG)


12. Kode php untuk home

![homephp10](https://user-images.githubusercontent.com/62318698/87147993-c8bfed80-c2d7-11ea-8435-15c87a36da85.PNG)

13. Kode php untuk personal_m

![prsnlphp-1-1](https://user-images.githubusercontent.com/62318698/87148008-cc537480-c2d7-11ea-80ad-9b4952af6a16.PNG)


14. Hasil akhir untuk tampilan Personal / Home

![homee](https://user-images.githubusercontent.com/62318698/87148018-d2e1ec00-c2d7-11ea-945e-74fd1e9eab55.PNG)

15. Hasil akhir untuk tampilan Sign Up

![tmpln personlsignup](https://user-images.githubusercontent.com/62318698/87152890-b8604080-c2e0-11ea-9936-7761e41c899e.PNG)




