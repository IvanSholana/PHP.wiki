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

# Fungsi Variabel
Fungsi variabel adalah sebuah metode di dalam PHP yang mana kita memasukkan sebuah fungsi ke dalam sebuah variabel. Untuk lebih jelasnya perhatikan contoh berikut : 
``````PHP
<?php
    function ManipulasiString(string $kalimat, string $fungsi){
        $hasilManipulasi = $fungsi($kalimat);
        echo "Hasil manipulasi string adalah : $hasilManipulasi\n";
    }

    $fungsiVariabel = "ManipulasiString";
    $fungsiVariabel("ivan sholana","strtoupper");
    $fungsiVariabel("IVAN SHOLANA", "strtolower");
?>
``````
Pada kode program di atas terdapat sebuah fungsi dengan nama `ManipulasiString`, fungsi tersebut kemudian disimpan di dalam sebuah variabel dengan nama`$fungsiVariabel` sehingga dengan melakukan hal demikian kita dapat memanggil fungsi ManipulasiString melalui variabel `$fungsiVariabel`. Kemudian dengan konsep yang sama parameter string pada contoh di atas yaitu `strtoupper` dan `strtolower` dikonversi dari string kembali menjadi fungsi. Sehingga fungsi `ManipulasiString` dapat melakukan banyak manipulasi dalam satu fungsi berdasarkan parameter yang dikirimkan.

# Anonymous Function
Anonymous function merupakan fungsi yang tidak memiliki nama pada fungsinya. Terdapat beberapa bentuk dari penggunaan anonymous function yaitu disimpan ke dalam variabel dan dituliskan secara langsung sebagai sebuah argument. 
Berikut contoh dari `Anonymous Function` : 
``````PHP
<?php
    $Manipulasi = function (string $kalimat, $fungsi){ // --> anonymous function yang disimpan di dalam variabel
        return $fungsi($kalimat);
    };
    
    $kalimat2 = $Manipulasi("ivan sholana",function($kalimat){ // --> anonymous function sebagai argument value
        return strtoupper($kalimat);
    });

    echo $kalimat2;
?>
``````
# Arrow Function
Arrow function sebenenarnya mirip dengan anonymous function namun dengan menggunakan arrow function statement yang dilakukan tidak dapat banyak sehingga arrow function hanya digunakan untuk fungsi dengan statement yang sederhana. Arrow function akan secara otomatis melakukan return value terhadap hasil dari statementnya, sehingga perlu diberikan sebuah container untuk menyimpan nilai kembaliannya. Berbeda dengan fungsi, deklarasi arrow function menggunakan `fn`.
Contoh dari Arrow Function adalah sebagai berikut : 
``````PHP
<?php
    $hasil = fn(int $angka1,int $angka2) => "Hasil dari $angka1 + $angka2 adalah ".($angka1 + $angka2);
    echo $hasil(1,2);
?>  
``````
Output : 
``````
Hasil dari 1 + 2 adalah 3 
``````
Dapat dilihat bahwa arrow function melakukan return dari statement setelah tanda `=>` dan hanya dapat dilakukan pada sebuah statement. Sehingga arrow function hanya dapat digunakan ketika statement yang dilakukan sangat sederhana.
# Recursive Function
Recursive function adalah fungsi yang memanggil dirinya sendiri. Perhatikan contoh berikut : 
``````PHP
<?php
    function faktorial(int $a){
        if($a > 1) return $a * faktorial($a-1); // --> memanggil dirinya sendiri
        else return 1;
    }
    $hasil = faktorial(5);
    echo $hasil;
?>  
``````
Output : 
``````
120
``````