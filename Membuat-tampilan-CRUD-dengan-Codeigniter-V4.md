
# Pada tutorial ini Anda akan belajar tentang:

# Bagaimana membuat CRUD menggunakan Codeigniter 4 dengan modal Bootstrap.

### Mari kita mulai saja.

## Step #1. Persiapan

Untuk membuat CRUD dengan Codeigniter dan Modal Bootstrap, inilah yang perlu Anda persiapkan:

1. Codeigniter 4

2. JQuery

5. Bootstrap

Pada tutorial ini saya menggunakan Codeigniter v4.0.2

JQuery v3.4.1 bisa pakai yang online 

https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css

Bootstrap v4.4.x. bisa pakai yang online

https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css

untuk Bootstrap dan JQuery nanti akan di gunakan pada view, jadi tinggal copas tidak perlu download


## Step #2. Instalasi Codeigniter 4

Karena kemaren kita sudah membuat login dengan Codeigniter 4 maka kali ini kita akan menggunakan folder project kemaren,
jadi kita tinggal membuat file Model baru, file Controller baru, dan file View baru kurang lebih akan seperti ini. 

![image](https://user-images.githubusercontent.com/62318627/87249330-ade0ab00-c488-11ea-96ca-ffdbea5c3324.png)

 
Database dll kita menggunakan yang kemaren saja jadi langsung saja..

## Step #3. Membuat file Model

Selanjutnya buat file model bernama “User_model.php” pada folder “app/Models”, kemudian ketikan kode berikut:
disine 'user' merupakan nama tabel yang ada di database

![image](https://user-images.githubusercontent.com/62318627/87249350-cf419700-c488-11ea-9ead-34e1780088f8.png)

 
## Step #4. Membuat file Controller

Selanjutnya buat file controllerl bernama disini saya pakai nama “User_login.php” pada folder “app/controller”, kemudian ketikan kode berikut:
pada public function index terdapat /user_view itu merupakan file view yang akan di tampilkan

![image](https://user-images.githubusercontent.com/62318627/87249365-dff20d00-c488-11ea-8958-437d399363e7.png)
![image](https://user-images.githubusercontent.com/62318627/87249373-f304dd00-c488-11ea-837d-cc6866950d8c.png)

   
## Step #5. Membuat file View

Selanjutnya buat file view bernama “User_view.php” pada folder “app/Views”, kemudian ketikan kode berikut:

![image](https://user-images.githubusercontent.com/62318627/87249385-0617ad00-c489-11ea-8695-60a209fdd65e.png)
![image](https://user-images.githubusercontent.com/62318627/87249390-0b74f780-c489-11ea-8a29-34a68ac2c1a6.png)
![image](https://user-images.githubusercontent.com/62318627/87249393-0f087e80-c489-11ea-9354-1cc9bf487fb3.png)
![image](https://user-images.githubusercontent.com/62318627/87249395-116ad880-c489-11ea-87e2-2374a96e7722.png)
![image](https://user-images.githubusercontent.com/62318627/87249397-1465c900-c489-11ea-8ce9-18bda615d09a.png)
![image](https://user-images.githubusercontent.com/62318627/87249399-16c82300-c489-11ea-8438-61b6c3304002.png)
![image](https://user-images.githubusercontent.com/62318627/87249401-192a7d00-c489-11ea-9975-cea5e5a373e5.png)
![image](https://user-images.githubusercontent.com/62318627/87249404-1c256d80-c489-11ea-9677-caf28da7f854.png)
               
## Step #6. Testing

Ketikkan link seperti ini: http://localhost/sistemlogin/public/user_login/index\

Maka tampilan akan seperti berikut, yang di tampilkan berikut adalah table database login kemaren

![image](https://user-images.githubusercontent.com/62318627/87249426-38290f00-c489-11ea-8f72-99f83c0f050a.png)


Apabila di klik add new maka 

![image](https://user-images.githubusercontent.com/62318627/87249437-46772b00-c489-11ea-9441-c00532d58788.png)
 
Apa bila di klik edit

![image](https://user-images.githubusercontent.com/62318627/87249442-50992980-c489-11ea-8e0a-f08afe2af5f4.png)

Apa bila di klik hapus

![image](https://user-images.githubusercontent.com/62318627/87249461-6e668e80-c489-11ea-946e-f148c1dfadeb.png)
 
## Step #7. Menghubungkan dengan login

Agar saat kita klik login lalu bisa masuk ke dalam tampilan CRUD maka caranya

Buka bagian view login.php lalu cari kodingan

![image](https://user-images.githubusercontent.com/62318627/87249470-7d4d4100-c489-11ea-8880-76f15f4d2f97.png)


Di bagian user_login/index  user_login merupakan nama controller, sedangkan index merupakan nama functionnya


jadi apabila kita login dengan email yang terdaftar dia akan otomatis masuk ke halaman CRUD

              ![image](https://user-images.githubusercontent.com/62318627/87249531-ca311780-c489-11ea-8be7-e3439e1d8d2e.png)

              ![image](https://user-images.githubusercontent.com/62318627/87249556-f3ea3e80-c489-11ea-9188-30d1434340aa.png)



mudah bukan??? silahkan di coba
