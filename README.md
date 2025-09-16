### Nama : Nadhifah Afiyah Qurota'ain
### NIM  : 362458302100
### Kelas: TRPL2D

# Pembuatan Form Login dan Registrasi Interaktif #

## A. Desain dan Konsep Layout (Wireframe)
Wireframe sederhana yang merepresentasikan tata letak halaman

* ### Wireframe Halaman Login
    ![alt text](dokumentasi/1.png)

* ### Wireframe Halaman Registrasi
    ![alt text](dokumentasi/2.png)

## B. Latihan untuk Eksplorasi

#### 1. Validasi Input: 
menambahkan validasi yang lebih baik seperti email format yang benar mengandung @, dan password memiliki panjang 6 karakter pada file register_page.dart
    ![alt text](dokumentasi/3.png)
* format email yg perlu mengandung "@"
    ![alt text](dokumentasi/3.1.png)
* password yang harus memiliki panjang 6 karakter
    ![alt text](dokumentasi/3.2.png)
* Tampilan jika benar menginputkan
    ![alt text](dokumentasi/3.3.png)

#### 2. Tampilan Password: 
menambahkan icon mata pada bagian TextField password yang bisa ditekan untuk menampilkan dan menyempunyikan teks password
* sytanx yang dimasukkan pada file login_page.dart
    ![alt text](dokumentasi/4.png)
* tampilan pada browser
    ![alt text](dokumentasi/5.1.png)

#### 3. Animasi Sederhana
menambahkan Hero widget pada icon di halaman login dan registrasi agar ada transisi animasi yang halus
* halaman login di file login_page.dart
    ![alt text](dokumentasi/login.png)
* halaman registrasi di file register_page.dart
    ![alt text](dokumentasi/registrasi.png)

#### 4. Simpan Sesi Login
menggunakan package shared_preferences untuk menyimpan status login, dimana saat aplikasi ditutup dan dibuka lagi pengguna tidak perlu login ulang jika sesinya masih aktif
* menambahkan syntax dibawah ini pada file pubspec.yaml dan lakukan flutter pub get pada terminal vs code   
   ![alt text](dokumentasi/8.png) 
* mengimport package pada beberapa file
    ![alt text](dokumentasi/9.png)
* sytanx yang dimasukkan di file login_page.dart
    ![alt text](dokumentasi/10.png)
* tampilan di browser saat kita login
    ![alt text](dokumentasi/11.png)
