![image](https://user-images.githubusercontent.com/62318627/86511920-9faae300-be27-11ea-83ef-fff055344946.png)


Rencananya:

Pada aplikasi yang kita buat ini adalah halam login untuk user

Login merupakan fitur yang wajib ada di setiap sistem apapun.

Pada sistem informasi modern, login merupakan cara untuk mengamankan data dari pihak yang tidak berwenang.

Login juga merupakan cara untuk membagi hak akses halaman (page) kepada pengguna tertentu.

Didalam sistem login, terdapat session atau token yang digunakan untuk melacak aksi dari pengguna (user). Dengan demikian, hak akses user akan 
dengan mudah dikelompokkan.

Membuat sistem login dengan codeigniter, terkadang merupakan hal yang sulit bagi sebagai besar pemula.

### PERSIAPAN :

Sebelum proses pembuatan, ada tahap yang tidak boleh anda lewatkan begitu saja. Yaitu tahap persiapan.

Apa saja yang perlu anda persiapkan?

### Berikut listnya:

Codeiginter, jika anda belum memilikinya silahkan download di situs resminya www.codeigniter.com


Bootstrap, bootstrap ini berfungsi untuk mempercantik tampilan. Jika anda belum memilikinya, silahkan download di situs resminya 
www.getbootstrap.com


### langsung saja kita memulai pembuatannya seperti berikut : 


![image](https://user-images.githubusercontent.com/62318627/86451151-b4627a80-bd44-11ea-99a8-1189d0237906.png)

Download codeigniter V4 terlebih dahulu untuk memulai nya

![image](https://user-images.githubusercontent.com/62318627/86451256-da881a80-bd44-11ea-8762-27b54804f5f5.png)

Selanjutnya download template bootstrap juga, saya di sini memakai Admin template

![image](https://user-images.githubusercontent.com/62318627/86451308-ebd12700-bd44-11ea-920b-a85ce3c0efce.png)


Setelah di download, lalu ekstrak file downloadan tadi, untuk Codeigniternya bisa d coppy 

![image](https://user-images.githubusercontent.com/62318627/86451416-17541180-bd45-11ea-95ff-2ec3fe0650ae.png)


Lalu di pastekan kedalam file htdoc, jangan lupa untuk di rename disini saya rename menjadi system login


![image](https://user-images.githubusercontent.com/62318627/86451465-28048780-bd45-11ea-9fe8-8242d215d4a5.png)


Selanjutnya kita buka folder tadi lewatvisual studio code 

![image](https://user-images.githubusercontent.com/62318627/86451672-7580f480-bd45-11ea-8f21-e53f9740a917.png)


Selanjutnya create database, disini saya kasih nama system_login

![image](https://user-images.githubusercontent.com/62318627/86451711-83cf1080-bd45-11ea-8c3c-b1df5184f02c.png)

selanjutnya buat table id, first name, last name, email, password, date create, dan date update


![image](https://user-images.githubusercontent.com/62318627/86451851-acefa100-bd45-11ea-8b74-9f7ad0a6b117.png)


Selanjutnya kita konfigurasi di bagian app.php yang berada di folder app/config

![image](https://user-images.githubusercontent.com/62318627/86452002-dd373f80-bd45-11ea-8dc0-8a3d8e0cf596.png)


Ubah bagian baseURL menjadi public $baseURL = 'http://localhost/sistemlogin/public/';

Lalu bagian index paeg di ubah seperti ini public $indexPage = '';


![image](https://user-images.githubusercontent.com/62318627/86452130-1374bf00-bd46-11ea-84b1-9d2265ede2f5.png)


Selanjutnya konfigurasi database, ubah bagian 

'hostname' => 'localhost',

        'username' => 'root',

        'password' => '',

        'database' => 'sistem_login',

Pastikan di 'database'  itu adalah nama database yang kalian buat tadi


![image](https://user-images.githubusercontent.com/62318627/86452200-26878f00-bd46-11ea-9ee1-946cf8833b5b.png)


Selanjutnya file env di rename, beri titik di depannya jadi .env


![image](https://user-images.githubusercontent.com/62318627/86452224-30a98d80-bd46-11ea-81b0-3819b32a0d4d.png)


Lalu bagian CI_ENVIRONMENT di ubah menjadi (CI_ENVIRONMENT = development)

![image](https://user-images.githubusercontent.com/62318627/86452436-7f572780-bd46-11ea-9b85-9da645319b5f.png)


Selanjutnya buka folder template yang kita download tadi, lalu coppy folder seperti di atas, pindahkan ke dalam htdoc/file project tadi/folder

 public/ lalu buat folder baru lagi, kasih nama template


![image](https://user-images.githubusercontent.com/62318627/86452480-8d0cad00-bd46-11ea-86de-df1d7159e149.png)


Selanjutnya di dalam folder vew buat folder lagi namanya template

![image](https://user-images.githubusercontent.com/62318627/86452503-972eab80-bd46-11ea-9310-67b1b9fa97cc.png)


Lalu di dalam folder template kita buat file content.php, footer.php, header.php, lalu wrapper.php

![image](https://user-images.githubusercontent.com/62318627/86452638-c9d8a400-bd46-11ea-85fd-24a02da81347.png)


Selanjutnya di folder view buat file login.php sama register.php


![image](https://user-images.githubusercontent.com/62318627/86452667-d4933900-bd46-11ea-95c6-55d49fea876c.png)


Selanjutnya buka folder public/page lalu cari auth login, buka, lalu coppy semua codenya


![image](https://user-images.githubusercontent.com/62318627/86452990-4b303680-bd47-11ea-8375-de2db40434ec.png)


Selanjutnya paste codingan tadi, nah karena tadi kita buat file header sama footer, maka kodingan login tadi di pecah menjadi tiga bagian, yaitu
 bagian header di cut pindah ke header.php sama footer di cut pindah ke footer.php


![image](https://user-images.githubusercontent.com/62318627/86453036-5daa7000-bd47-11ea-86e3-5e65d8e91451.png)


Selanjutnya kita masuk ke folder controlser lalu buat new file dengan nama user.php

![image](https://user-images.githubusercontent.com/62318627/86453205-9ba79400-bd47-11ea-91de-35475da07e7a.png)


selanjutnya buka folder view, pilih content.php lalu kita buat tampilan untuk pemanggilan di controller user, kodingannya seperti gambar di atas.
 Untuk variablenya bebas disini saya pakai tampil


![image](https://user-images.githubusercontent.com/62318627/86453835-97c84180-bd48-11ea-8c3c-c32ff75840ab.png)


selanjutnya buka file wrapper.php , lalu buat pemangilan seperti di atas, lalu save.


![image](https://user-images.githubusercontent.com/62318627/86453933-c2b29580-bd48-11ea-8309-159089e180f6.png)


Lalu klik file user yanga da di controlers, selanjutnya isi controller dengan kodingan function seperti di atas. Disini bagian  echo 
view('templates/wrapper', $data); adalah koding untuk pemanggilan untuk di tampilkan


![image](https://user-images.githubusercontent.com/62318627/86453987-d100b180-bd48-11ea-999c-7242a98f8c8e.png)


Selanjutnya konfigurasi di bagian routes.php, bagian index ubah ke user, lalu save


![image](https://user-images.githubusercontent.com/62318627/86455659-21790e80-bd4b-11ea-9b21-15033eb6f69b.png)

Setelah itu di coba di run maka tampilan akan seperti itu, karena kita belom memberikan load cssnya


![image](https://user-images.githubusercontent.com/62318627/86455697-2fc72a80-bd4b-11ea-88e6-83db1b90a785.png)


untuk pemberian title maka ubah bagian tittle ganti dengan <title><?= $title; ?></title>

![image](https://user-images.githubusercontent.com/62318627/86455822-6309b980-bd4b-11ea-90a1-f449d933e4bc.png)


Setelah itu hapus css librarynya ubah bagian template css seperti gambar di atas. href="<?= base_url('template')kodingan ini digunakan untuk 
memanggil template css yang ada di folder template


![image](https://user-images.githubusercontent.com/62318627/86455869-71f06c00-bd4b-11ea-9a7b-4c3ec8ecdf3f.png)


Setelah itu coba di run, maka hasilnya akan seperti gambar di atas, untuk pembuatan from register juga sama 

![image](https://user-images.githubusercontent.com/62318627/86455906-7fa5f180-bd4b-11ea-98c4-0854b2e6057b.png)


Untuk register, tinggal coppy aja template auth register, lalu hapus bagian footer sama header, karena sudah ada 


![image](https://user-images.githubusercontent.com/62318627/86456691-aa447a00-bd4c-11ea-86e1-8c69e4927adf.png)


Lalu bagian controller/ lalu user tambahi fungsi pemanggilan register


![image](https://user-images.githubusercontent.com/62318627/86456749-c0ead100-bd4c-11ea-86cc-a14f861313c2.png)


Lalu coba jalankan, maka hasilnya akan seperti gambar diatas

## selanjutnya buat fungsi register 

![image](https://user-images.githubusercontent.com/62318627/86457160-69993080-bd4d-11ea-86c3-f93281a8d7fb.png)


buat kodingan seperti di atas untuk fungsi penginputan ke database


![image](https://user-images.githubusercontent.com/62318627/86457280-99e0cf00-bd4d-11ea-9eba-5b831b5ee757.png)


lalu buat file M_user.php di Model, lalu isikan kodingan seperti di atas

## selanjutnya buat validasi loginnya

![image](https://user-images.githubusercontent.com/62318627/86457521-ff34c000-bd4d-11ea-9c3d-226750fee73a.png)


di bawah </from> beri kodingan validasi seperti di atas


![image](https://user-images.githubusercontent.com/62318627/86457637-2be8d780-bd4e-11ea-9582-a55a8aa61668.png)


terahir buat kodingan koneksi.php untuk mengoneksikan ke databasenya, lalu simpan di luat folder



![image](https://user-images.githubusercontent.com/62318627/86459347-d7932700-bd50-11ea-9cdc-f633560091a5.png)

## lalu cobalah untuk register lalu login

