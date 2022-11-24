# Shortest Path

## Penjelasan

Pada permasalahan graph, Shortest Path Problem merupakan pencarian path dari 2 vertex pada suatu graph yang mempunyai penjumlahan weight yang paling minimum. Permasalahan ini dapat diselesaikan dengan mudah menggunakan BFS apabila semua edge mempunyai weight 1. Namun, pada permasalahan kali ini, weight dapat bernilai berapapun. Terdapat banyak sekali implementasi untuk penyelesaian Shortest Path Problem, tapi yang akan kita bahas saat ini adalah Dijkstra’s Algorithm.

*Shortest Path* adalah algoritma yang menemukan jalur minimum dari satu node ke node lainnya. Terdapat beberapa algoritma untuk mencari shortest path. Namun pada kali ini, kita akan membahas algoritma Dijkstra atau *Dijkstra's Algorithm*.

Misalkan kita diminta untuk mencari jalur tercepat dari sebuah graph. Jalur tersebut dari node satu ke ujungnya (misal). Mengapa menggunakan *Shortest Path*? Mengapa tidak menggunakan bfs untuk menyelesaikan masalah ini?

Semisal semua edge memiliki weight yang sama (misal 1), atau bentuk graphnya itu unweighted, maka masalah tersebut dapat diselesaikan menggunakan bfs. Namun jika weight dari tiap edge bervariasi, maka bfs tidak dapat digunakan. Oleh karena itu diperlukan algoritma shortest path untuk menangani masalah ini.

## Dijkstra's Algorithm



![](img/m5-D.png)
> Sumber gambar: [researchgate.com](https://www.researchgate.net/figure/a-Network-topology-b-Steps-of-Dijkstra-algorithm_fig1_271518595)

## Referensi
- https://github.com/AlproITS/StrukturData/wiki/Modul-5-(Shortest-Path)
- https://www.geeksforgeeks.org/c-program-for-dijkstras-shortest-path-algorithm-greedy-algo-7/
