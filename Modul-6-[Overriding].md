## Definisi Overriding?
Overriding adalah sebuah method dari superclass (kelas induk) yang ditulis kembali pada subclass (kelas anak). Karena sering kali terdapat sebuah method dari superclass (kelas induk) yang aksi pada methodnya tidak sesuai jika diterapkan pada subclass (kelas anak).

Terdapat beberapa aturan agar bisa disebut overriding:
* Parameter pada method overriding di subclass (kelas anak) harus sama dengan parameter dan return yang terdapat pada superclass (kelas induk) termasuk urutan dan banyak parameter (jika mempunyai parameter) begitupun dengan tipe data return (jika return method).
* Aturan hak akses pada fungsi overriding di subclass tidak boleh lebih ketat di bandingkan dengan hak akses method atau fungsi pada class induk.

Dengan arti bahwa overriding method membuat ulang method tertentu yang sama dengan method yang terdapat pada superclass (kelas induk) menjadi versi baru yang menyesuaikan kebutuhan subclass (kelas anak)


## Analogi Overriding

![image](https://github.com/lab-kcks/Modul-STRUKDAT/assets/143340695/e65bc312-7bc3-4d2d-ab78-fe861bb994ca)

Dalam analogi overriding ini, bayangkan Anda memiliki sebuah kelas mobil yang telah diturunkan dari kelas induk, misalnya "Mobil". Kemudian, Anda ingin membuat kelas baru yang spesifik untuk mobil sport, misalnya "MobilSport", yang memiliki beberapa fitur tambahan, seperti Turbo.