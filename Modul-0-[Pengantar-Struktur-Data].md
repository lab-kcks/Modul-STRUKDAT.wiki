# Pengantar Struktur Data

## Struktur Data dan Kegunaannya

Struktur data adalah sebuah manajemen data untuk menyimpan dan mengatur data secara terstruktur pada sistem komputer atau database sehingga memungkinkan pengaksesan dan pengoperasian data dengan efisien.

<img src="https://user-images.githubusercontent.com/80623591/188458753-a338d822-7fb3-4312-bd73-24bf019644f1.png" alt="Linked list" width="60%">

Dalam melakukan penyusunan data terdapat dua istilah yang biasanya sering didengar yaitu node dan indeks. Berikut ini merupakan penjelasan mengenai kedua istilah tersebut.

- Node : element yang terdapat pada struktur data. Dimana, pada setiap node mengandung pointer ke node selanjutnya.
- Indeks : objek dalam sistem database yang biasanya digunakan untuk mempercepat proses pencarian data.

Dengan mempelajari struktur data akan membantu kita dalam menyatukan banyak element data secara efektif dan efisien. Serta, struktur data juga dapat mempengaruhi ketepatan algoritma suatu pemrograman.

## Apa itu \***\*Abstract Data Type (ADT)\*\*** ?

Abstract Data Type atau yang biasa disingkat ADT merupakan tipe (atau kelas) untuk objek yang perilakunya ditentukan oleh sekumpulan nilai dan sekumpulan operasi. Definisi ADT hanya menyebutkan operasi apa yang akan dilakukan tetapi tidak menjelaskan bagaimana operasi ini akan diimpelementasikan. Hal itu tidak menentukan bagaimana data akan diatur dalam memori dan algoritma apa yang akan digunakan untuk mengimplementasikan operasi. Ini disebut "abstrak" karena memberikan tampilan yang tidak bergantung pada implementasi.

Sebagai contoh dari penggunaan ADT yaitu integer. Integer merupakan ADT yang mempunyai nilai-nilai seperti …,-1,0,1,… dan beberapa operasi seperti penambahan, pengurangan, perkalian, pembagian, dan lainnya. Pengguna tidak harus mengetahui bagaimana tipe data integer diimplementasikan tetapi hanya mengetahui apa yang dapat dilakukan oleh integer.

## ADT vs Struktur Data

<table>
<thead>
<tr>
<th>No</th>
<th>ADT</th>
<th>Struktur Data</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Menggambarkan data dan operasi untuk memanipulasi dan mengubahnya</td>
<td>Menggambarkan bagaimana operasi ini benar-benar diimplementasikan.</td>
</tr>
<tr>
<td>2</td>
<td>Sebagian besar program menjadi independen dari representasi tipe data abstrak, sehingga dapat ditingkatkan tanpa merusak program.</td>
<td>Yang tidak mungkin dalam type dan struktur data.</td>
</tr>
<tr>
<td>3</td>
<td>Lebih mudah bagi setiap bagian program untuk menggunakan implementasi tipe datanya dan itu akan lebih efisien.</td>
<td>Hal ini tidak begitu efisien dibandingkan dengan ADT.</td>
</tr>
<tr>
<td>4</td>
<td>Implementasi konsep tingkat tinggi</td>
<td>Implementasi konsep sederhana</td>
</tr>
<tr>
<td>5</td>
<td>Dapat digunakan di luar penggunaan aslinya.</td>
<td>Jarang dapat digunakan kembali di luar penggunaan aslinya.</td>
</tr>
<tr>
<td>6</td>
<td>Menyembunyikan detail internal.</td>
<td>Tidak menyembunyikan apapun.</td>
</tr>
<tr>
<td>7</td>
<td>Menggunakan class</td>
<td>Menggunakan struct</td>
</tr>
<tr>
<td>8</td>
<td>Contoh: lists, sets, stacks.</td>
<td>Contoh: arrays, linked lists, trees, graphs.</td>
</tr>
</tbody>
</table>

## Jenis-Jenis Strukur Data

Pada umumnya, struktur data dapat dibedakan berdasarkan bentuk penyimpanannya. Struktur data dikelompokkan menjadi dua jenis, yaitu Struktur Data Linear dan Struktur Data Non-Linear.

- Struktur Data Linear
  Dalam suatu struktur data, apabila elemen data disusun secara berurutan atau linier dimana setiap elemen melekat pada sebelumnya dan berikutnya berdekatan disebut **struktur data linear**. Struktur data linier lebih mudah diimplementasikan, hal tersebut dikarenakan memori komputer diatur secara linier. Contoh dari struktur data linear adalah array, stack, queue, linked list, dan lainnya.
- Struktur Data Non-Linear
  Dalam suatu struktur data, apabila elemen data tidak tersusun secara berurutan atau linear disebut **struktur data non-linear**. Struktur data non-linier lebih kompleks diimplementasikan dibandingkan dengan struktur data linear. Contohnya adalah tree dan graph.

<img src="https://i.ibb.co/7Jf4V1W/Classificationof-Data-Structure.jpg" alt="Linear vs Non-Linear" width="90%">

## Struktur Data Linear vs Struktur Data Non-Linear

Perbedaan antara Struktur Data Linear dan Non-Linear:

<table>
<thead>
<tr>
<th>No</th>
<th>Struktur Data Linear</th>
<th>Struktur Data Non-Linear</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Dalam struktur data linier, elemen data disusun dalam urutan linier di mana setiap elemen melekat pada yang berdekatan sebelumnya dan berikutnya.</td>
<td>Elemen data tidak tersusun secara berurutan atau linear.</td>
</tr>
<tr>
<td>2</td>
<td>level tunggal terlibat.</td>
<td>banyak level yang terlibat.</td>
</tr>
<tr>
<td>3</td>
<td>Implementasinya mudah dibandingkan dengan struktur data non-linear.</td>
<td>Implementasinya kompleks dibandingkan dengan struktur data linier.</td>
</tr>
<tr>
<td>4</td>
<td>Elemen data hanya dapat dilalui dalam sekali jalan.</td>
<td>Elemen data tidak dapat dilalui dalam sekali jalan saja.</td>
</tr>
<tr>
<td>5</td>
<td>Memori kurang digunakan secara efisien.</td>
<td>Memori digunakan secara efisien.</td>
</tr>
</tbody>
</table>

## Notasi Big-O

“Big-O” menggambarkan tingkat kompleksitas suatu sistem. Notasi ini digunakan untuk mengukur lama waktu proses (_runtime_) pada suatu algoritma. Faktor yang memengaruhi “Big-O” diidentifikasi berdasarkan tingkat pertumbuhan data/input yang dinotasikan dengan _N_.
Berikut grafik kompleksitas “Big-O”.

<img src="https://user-images.githubusercontent.com/80623591/188458362-58f03acf-26c9-4a56-98dd-b23002b07a09.png" alt="Grafik kompleksitas Big-O" width="60%">

<table>
<thead>
<tr>
<th>Kompleksitas</th>
<th>Sebutan</th>
<th>Contoh</th>
</tr>
</thead>
<tbody>
<tr>
<td>O(1)</td>
<td>Constant Time</td>
<td>Waktu yang dibutuhkan selalu konstan tidak peduli seberapa besar jumlah data. Contohnya mengakses elemen array.</td>
</tr>
<tr>
<td>O(N)</td>
<td>Linear Time</td>
<td>Waktu yang dibutuhkan sebanding dengan jumlah data. Contohnya Linear Search.</td>
</tr>
<tr>
<td>O(log N)</td>
<td>Logarithmic Time</td>
<td>Biasanya pada algoritma yang membagi masalah menjadi masalah yang lebih kecil (sub-problem). Contohnya Binary Search.</td>
</tr>
<tr>
<td>O(N log N)</td>
<td>Linearithmic Time</td>
<td>Contohnya pada Merge-Sort.</td>
</tr>
<tr>
<td>O(N<sup>2</sup>)</td>
<td>Quadratic Time</td>
<td>Contohnya pada Bubble-Sort.</td>
</tr>
<tr>
<td>O(2<sup>N</sup>)</td>
<td>Exponential Time</td>
<td>Mencari seluruh subset dari sebuah set memerlukan waktu 2N.</td>
</tr>
<tr>
<td>O(N!)</td>
<td>Factorial Time</td>
<td>Mencari seluruh permutasi dari sebuah string dengan panjang N.</td>
</tr>
</tbody>
</table>

Pemahaman “Big-O” berguna untuk meningkatkatkan kualitas dari algortima yang kita buat terhadap banyak data yang terlibat di dalamnya.

Berikut ini adalah contoh Notasi Big O dari beberapa Struktur Data dan Algoritma

<img src="https://i.ibb.co/YtQytXq/dclrxt1-6983ae59-a47b-4754-962e-b17d24624b9e.png" alt="Big O Cheatsheet">
