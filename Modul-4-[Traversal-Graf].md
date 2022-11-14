# Traversal Graf

## BFS

BFS atau *Breadth First Search* adalah metode pencarian jalur agar tidak ada 1 node yang sama terulang (untuk menghindari cycle) pada graph. BFS akan melakukan traversal untuk setiap layer dari graph. Layer 1 -> Layer 2 -> dst hingga selesai.

BFS bekerja dengan mengimplementasikan **queue**. BFS biasanya membagi *vertex* pada graph menjadi 2 kategori:

1. Visited
2. Not Visited

Cara Kerja BFS:

1. Dimulai dengan meletakkan vertex awal dari graph di queue paling belakang (enqueue)
2. Ambil node yang berada paling depan (deque) lalu tambahkan vertex ke list *visited*.
3. Cari tetangga dari node yang berada di queue paling depan. Apabila tidak ada di list *visited*, masukkan ke dalam list queue paling belakang (enqueue).
4. Ulangi langkah 2 - 3 hingga seluruh node sudah dikunjungi.

Berikut adalah ilustrasi dari penggunaan BFS.

![image](https://user-images.githubusercontent.com/77750276/201640865-76d9b5f8-305b-44eb-94a1-034258c20fe8.png)

![image](https://user-images.githubusercontent.com/77750276/201640879-2ce58772-e759-4dd8-b110-c756183c6f86.png)

![image](https://user-images.githubusercontent.com/77750276/201640906-b08abe69-7e1f-43d4-8f32-2492fb86d13e.png)

![image](https://user-images.githubusercontent.com/77750276/201640940-ce496e76-bd80-48b7-9275-c79feaa07a9b.png)

![image](https://user-images.githubusercontent.com/77750276/201640959-84a19607-0dc1-448f-b5f7-a2550d6b06a6.png)

> Sumber gambar: [programiz.com](https://www.programiz.com/dsa/graph-bfs)
>
> Untuk implementasi pada codingan akan dijelaskan pada modul 5 :D

## DFS

DFS atau *Depth First Search* adalah metode yang digunakan untuk mencari jalur agar dapat menghindari cycle pada graph. Bedanya dengan BFS adalah DFS melakukan traversal hingga ke vertex paling 'dalam'.

DFS memanfaatkan **stack** & mengkategorikan vertex pada graph menjadi 2 kategori:

1. Visited
2. Not Visited

Cara Kerja DFS:

1. Dimulai dengan meletakkan vertex awal dari graph pada stack (push).
2. Ambil node yang berada paling bawah (pop) lalu tambahkan vertex ke list *visited*.
3. Cari tetangga dari node yang berada di paling bawah. Apabila tidak ada di list *visited*, masukkan ke dalam stack (push).
4. Ulangi langkah 2 - 3 hingga seluruh node sudah dikunjungi

Berikut adalah ilustrasi dari penggunaan DFS.

![image](https://user-images.githubusercontent.com/77750276/201640404-1090310d-1144-4eaa-af84-08ab2d87dabd.png)

![image](https://user-images.githubusercontent.com/77750276/201640433-4379380f-39b2-4a80-82a2-1266a875618b.png)

![image](https://user-images.githubusercontent.com/77750276/201640448-ff680965-4b1c-4a1b-98be-59faa0a288d2.png)

![image](https://user-images.githubusercontent.com/77750276/201640463-ef03631d-1af5-4406-bba3-f51fc1bae5d5.png)

![image](https://user-images.githubusercontent.com/77750276/201640489-65fcd18c-d769-4e50-a0eb-003754d88fde.png)


> Sumber gambar: [programiz.com](https://www.programiz.com/dsa/graph-dfs)
>
> Untuk implementasi pada codingan akan dijelaskan pada modul 5 :D

## Perbedaan BFS dan DFS

| Pembeda | BFS | DFS |
| --- | --- | --- |
| Kepanjangan | Breadth First Search | Depth First Search |
| Struktur Data | queue | stack |
| Definisi | traversal dengan menelusuri seluruh node dalam 1 layer | traversal dengan menelusuri node sejauh mungkin hingga tidak ada nearby nodes |
| Pendekatan | First In First Out **(FIFO)** | Last In First Out **(LIFO)** |
| Cocok untuk | Mencari vertex yang lebih dekat ke source | Mencari solusi lain yang jauh dari source |
| Backtracking | tidak ada | ada |
| Memory | lebih banyak | lebih sedikit |
| Kecepatan | lebih lambat | lebih cepat |

## Referensi

* https://www.programiz.com/dsa/graph-bfs
* https://www.programiz.com/dsa/graph-dfs
* https://www.geeksforgeeks.org/difference-between-bfs-and-dfs/
