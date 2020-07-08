Langkah-langkah dalam pembuatan form login diantara nya sebagai berikut :
1. Langkah pertama adalah menginstal codeigniter 4 pada computer dan menjalankannya menggunakan perintah pada cmd seperti dibawah ini :
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/1#issue-653326007
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/2#issue-653326581

2. Kemudian membuat database pada localhost/phpmyadmin
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/3#issue-653327632

3. Buka folder ci4 yang ada di htdocs menggunakan text editor
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/4#issue-653328352


4. Hubungkan database yang telah dibuat sebelumnya dengan menyesuaikan script yang ada pada database.php
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/5#issue-653329053

5. Buat model untuk form pada folder model kemudian buat file baru dan isi kode php nya 
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/6#issue-653329736

6. Kemudian buat form untuk login 
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/7#issue-653330408
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/8#issue-653330831

7. Setelah login form berhasil dibuat, coba jalankan pada browser dengan alamat localhost:8080/login, jika telah berhasil maka akan muncul tampilan seperti berikut :
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/9#issue-653331837

8. Kemudian untuk mengatur saat pengguna memasukan email dan password yang benar ataupun salah, tambahkan function pada file login.php seperti dibawah ini :
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/10#issue-653332463

9. Untuk membuat tampilan ketika berhasil login dapat membuat file baru pada folder view kemudian untuk kode nya dapat menyalin dari starter dan jumbotron pada bootstrap.
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/11#issue-653333454

10. Untuk menjalankannya terlebih dahulu buat file pada controller.
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/12#issue-653334064

11. Jika dimasukan email dan password dengan benar maka login berhasil dan berlanjut ke halaman user.
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/13#issue-653334764

12. Untuk menambahkan halaman untuk logout yaitu kembali ke halaman login dengan cara menambah function pada login.php
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/14#issue-653335500

13. Untuk mengatur jika memasukan password atau username yang salah sehingga tidak dapat melakukan login, dapat dengan menambahkan session pada login.php agar dapat memunculkan alert ‘gagal’ sebagai berikut :
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/15#issue-653336187

14. Kemudian tambahkan juga untuk tampilan alert gagal pada form.php sebagai berikut :
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/16#issue-653336995

15. Maka saat memasukan username atau password yang salah akan memunculkan alert sebagai berikut :
https://github.com/Dheasyafiras05/formLogin_1800016091/issues/17#issue-653337821
