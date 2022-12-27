# Include dan Require
Dalam pemograman kurang bagus jika seluruh kode program dijadikan satu dalam satu file, hal tersebut akan membuat management kode program akan sulit dilakukan karena dalam satu file akan banyak terdapat kode program. Untuk itu dalam pemograman lebih baik kode tiap fitur dibuat di file-file terpisah dengan satu file main atau utama. Untuk menghubungkan file-file tersebut maka digunakanlah fitur `include` dan `require`.

Contoh dari Include dan Require dapat dilihat pada gambar berikut : 

![image](https://user-images.githubusercontent.com/94579033/209603909-ea2b16f5-bb6e-4cb1-9b2d-ab50293765aa.png)

Gambar di atas merupakan file file yang terdapat di dalam satu folder, terdapat 3 buah file yang mana 2 file dengan nama tambah dan kurang berisi fungsi untuk melakukan penjumlahan pada file tambah dan pengurangan pada file kurang.

![image](https://user-images.githubusercontent.com/94579033/209604014-e15737b4-362b-4d7f-943b-11f60db9717a.png)
![image](https://user-images.githubusercontent.com/94579033/209604040-7e37bec2-1408-4873-a9d8-f8a5e4e3b2ff.png)

Gambar sebelah kiri merupakan isi file dari file tambah dan gambar sebelah kanan merupakan isi dari file kurang. Kemudian berikut merupakan isi dari main filenya : 

![image](https://user-images.githubusercontent.com/94579033/209604194-9a106548-2e09-499a-9284-90366dbea50a.png)

Dapat dilihat di dalam main file dituliskan fungsi dengan nama tambah dan kurang yang mana tidak dideklarasikan di dalam file tersebut melainkan di file lain. Untuk menggunakan file tersebut maka digunakan `include` dan `require` sehingga kode program di dalam file lain dapat digunakan. Perbedaan mendasar antara `include` dan `require` adalah jika pada `include` ketika file yang dirujuk tidak ada maka hanya akan muncul warning dan program akan tetap berjalan, tetapi jika `require` program akan langsung berhenti.