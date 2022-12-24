# Tipe Data
Tipe data merupakan jenis dari data yang terdapat di dalam suatu program. Data-data ini biasanya disimpan di dalam variabel untuk dilakukan pemrosesan. Di dalam PHP terdapat beberapa jenis tipe data yaitu `Numerik`, `Boolean`, dan `String`.

## Tipe data numerik 
Tipe data numerik merupakan tipe data yang berhubungan dengan angka. Secara garis besar tipe data numerik terbagi menjadi 2 yaitu `integer` dan `float`. 
1. Tipe data integer, merupakan tipe data bilang bulat yang bersifat diskrit. Di dalam PHP tipe data ini terbagi kembali menjadi 4 yaitu :
   |Tipe Data|Penjelasan|
   |---------|----------|
   |Desimal|Tipe data integer dengan basis 10 yang terdiri dari susunan angka 0 - 9 dan dituliskan seperti bilangan bulat biasa|
   |Biner|Tipe data integer dengan basis 2 yaitu 0 dan 1. Penulisan biner diawali dengan `0b`.|
   |Octal|Tipe data integer dengan basis 8 dari 0 - 8. Penulisan octal diawali dengan `0`|
   |Hexadecimal|Tipe data integer dengan basis 16 dari 0 - 9 dan A - F. Penulisan hexadecimal diawali dengan `0x`|
2. Tipe data float, merupakan tipe data bilangan desimal yang melibatkan koma dan bersifat continue.

Pada PHP kita dapat menambahkan `e notation` yaitu `e` yang menandakan dikali `e-` yang menandakan dibagi. Contoh `12e3` artinya 12 dikali 1000 karena 3 menandakan 1000, jika `12e4` maka dikali 1000. Begitu juga dengan `e-`, contoh `123.4e-5` maka artinya 123.4 dibagi 100000. Pada PHP, integer memiliki batas value, ketika value tersebut telah melewati batas maka akan dikonversi menjadi float yang kondisi tersebut `integer overflow`.

Berikut merupakan contoh kode program dari PHP untuk menunjukkan tipe data :

``````PHP
<?php
    echo "Decimal : ";
    var_dump(123e4); // terdapat e notation e4 yang artinya dikali 10000
    echo "HexaDecimal : ";
    var_dump(0x123A);
    echo("Octal : ");
    var_dump(01234);
    echo "Biner : ";
    var_dump(0b010101);
    echo "Floating Point : ";
    var_dump(1.23e-4); // terdapat e notation e-4 yang artinya dibagi 10000
?>
``````
Output : 
``````
Decimal : float(1230000)
HexaDecimal : int(4666)
Octal : int(668)
Biner : int(21)
Floating Point : float(0.000123)
``````
`var_dump` merupakan fungsi dalam PHP untuk mengoutputkan jenis tipe data dari suatu value.
Di dalam PHP terdapat suatu hal yang unik yaitu `underscore` yaitu memberikan tanda `_` untuk memisah antar angka agar readble atau lebih mudah dibaca. Contoh : 
``````PHP
<?php
    echo "Underscore Number : ";
    var_dump(1_234_567);
?>
``````
Output : 
``````
Underscore Number : int(1234567)
``````
Underscore diberikan hanya untuk memudahkan ketika dibaca, ketika ditampilkan di terminal maka underscore akan dihilangkan.

## Tipe Data Boolean
Tipe data boolean merupakan nilai yang hanya memiliki 2 nilai yaitu `true` dan `false`. Pada PHP nilai boolean tidak case sensitive. Berikut contoh kode program tipe data boolean : 
``````PHP
<?php
    echo "Boolean True : ";
    var_dump(True);
    var_dump(true);
    var_dump(TRUE);
    echo "Boolean False : ";
    var_dump(False);
    var_dump(false);
    var_dump(FALSE);
?>
``````
Output : 
``````
Boolean True : bool(true)      
bool(true)
bool(true)
Boolean False : bool(false)    
bool(false)
bool(false)
``````

## Tipe Data String
Tipe data string merupakan tipe data yang berbentuk suatu teks atau tulisan yang terdiri dari sekumpulkan char. Untuk mendeklarasikan char dapat dituliskan dengan petik satu `' '` atau `" "`. Namun ketika menggunakan petik satu, tidak dapat digunakan `escape sequance` sepeti `\n` dan `\t`. Berikut contoh dari String : 
``````PHP
<?php
    echo 'String 1 : ';
    var_dump('Ivan Sholana');
    echo 'String 2 : ';
    var_dump("Ivan\nSholana");
?>
``````
Output : 
``````
String 1 : string(12) "Ivan Sholana"
String 2 : string(12) "Ivan
Sholana"
``````
Namun, pada PHP terdapat sebuah fitur yang unik untuk melakukan penulisan multi-line string yaitu `HEREDOC` dan `NOWDOC`. Berikut contoh penulisan keduanya : 
``````PHP
<?php
    // Heredoc
    echo <<<TEXT
    Hallo apakabar kalian semua sobatku yang setia
    ini adalah awal dunis boskuuuu
    maka marilah kita sambut kesuksesan kitaaaa, teheeeee.
    TEXT;
    echo "\n\n";
    // Nowdoc
    echo <<<'TEXT'
    Hallo apakabar kalian semua sobatku yang setia
    ini adalah awal dunis boskuuuu
    maka marilah kita sambut kesuksesan kitaaaa, teheeeee.
    TEXT;
?>
``````
Output : 
``````
Hallo apakabar kalian semua sobatku yang setia
ini adalah awal dunis boskuuuu
maka marilah kita sambut kesuksesan kitaaaa, teheeeee.

Hallo apakabar kalian semua sobatku yang setia
ini adalah awal dunis boskuuuu
maka marilah kita sambut kesuksesan kitaaaa, teheeeee.
``````
Dengan menggunakan `heredoc` dan `nowdoc` maka string akan menyesuaikan bentuknya dengan apa yang kita tuliskan di dalam program. Perbedaan di antara keduanya adalah pada `nowdoc` tidak mendukung parsing yang akan dibahas pada materi manipulasi string.
