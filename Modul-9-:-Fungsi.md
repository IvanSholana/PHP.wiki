# Fungsi
Fungsi dan prosedur merupakan suatu bagian dari program (sub-program). Fungsi dan prosedur digunakan untuk menjalankan program tertentu. Biasanya fungsi dan prosedur digunakan untuk mendefinisikan sub-program yang dilakukan berulang kali. Beberapa tujuan dari fungsi dan prosedur adalah :
1. Modularisasi, memisahkan langkah-langkah detail ke satu atau lebih fungsi.
2. Dapat mengurangi pengulangan (duplikasi) kode, sehingga mengurangi ukuran file program.
3. Mudah memahami alur program.
4. Mudah menemukan kesalahan program (bug).
Di dalam PHP dan beberapa bahasa pemograman lain, fungsi juga biasa disebut dengan method.
Untuk mendeklarasikan fungsi pada bahasa PHP dapat dilakukan dengan cara sebagai berikut : 
``````PHP
<?php
    sayHello(); // --> memanggil fungsi
    function sayHello(){ // --> dituliskan keyword function namafungsi(){ statement }
        echo "Hello beb";
    }
?>
``````
Output : 
``````
Hello beb
``````
Dapat dilihat pada kode program di atas, penulsan fungsi dilakukan dengan menulskan keyword `function` terlebih dahulu kemudian diikuti dengan nama fungsi. Kemudian mungkin bagi sebagian orang yang telah belajar bahasa pemograman lain seperti C maka akan terlihat aneh ketika melihat pemanggilan fungsi berada sebelum deklarasi fungsi, pada PHP hal tersebut memungkinkan karena fungsi pada PHP sangat flexible.

# Function Argument
Fungsi argument merupakan nilai yang dikirimkan ketika memanggil sebuah fungsi yang nanti akan ditangkap oleh parameter dan dilakukan pengolahan di dalam statement fungsi. 
Berikut contoh dari Function Argumen : 
``````PHP
<?php
    function Tambah($angka1,$angka2){
        $hasil = $angka1 + $angka2;
        echo "Hasil $angka1 + $angka2 = $hasil\n";
    }
    
    Tambah(1,2);
?>
``````
Output : 
``````
Hasil 1 + 2 = 3
``````
Namun secara default fungsi pada PHP memiliki kelemahan yaitu parameter atau argumen pada PHP bersifat dinamis. Bayangkan jika kita memanggil fungsi operasi tambah tapi malah mengirimkan sebuah string, tentu operasi tambah akan menghasilkan hasil yang salah. Untuk itu pada PHP terdapat `type declaration`. `Type Declaration` bekerja dengan cara mendeklarasikan value apa yang dapat diterima oleh parameter. Untuk melakukan itu maka ditambahkan tipe data di depan nama parameternya. 

Contoh dari `type declaration` adalah sebagai berikut : 
``````PHP
<?php
    function Tambah(int $angka1,int $angka2){
        $hasil = $angka1 + $angka2;
        echo "Hasil $angka1 + $angka2 = $hasil\n";
    }
    
    Tambah(1,2);
?>
``````
Dengan demikian fungsi tambah hanya dapat menerima value parameter dengan tipe data integer, jika tipe data adalah float maka akan diambil angka sebelumnya saja dan akan menghasilkan error jika value argument bertipe data string.

# Return Value
Return value adalah nilai yang dikembalikan dari proses yang terjadi di dalam fungsi yang terjadi. Nilai yang dikembalikan tersebut dapat disimpan di dalam sebuah variabel. Untuk mengembalikan nilai dari fungsi maka digunakan `return`. 
Berikut merupakan contoh kode program menggunakan return value : 
``````PHP
<?php
    function Tambah(int $angka1,int $angka2):int{
        return $angka1 + $angka2;
    }
    
    $hasil = Tambah(1,2);
    echo "Hasil dari 1 + 2 adalah $hasil\n";
?>
``````
Output : 
``````
Hasil dari 1 + 2 adalah 3
``````
Hasil dari fungsi yaitu penambahan parameter $angka1 dan $angka2 dikembalikan dan ditampung oleh variabel $hasil. Kemudian dioutputkan untuk membuktikan bahwa fungsi tersebut mengembalikan nilai. untuk penulisan `:int` di sebelah parameter digunakan untuk mengatur nilai kembalian, dengan menambahkan `:int` maka kita menentukkan return value haruslah bernilai integer.