# String Manipulation
String merupakan salah satu tipe data yang dapat digunakan dalam bahasa pemograman PHP. String merupakan tipe data yang terdiri dari sekumpulkan karater yang membentuk sebuah kalimat. String dalam PHP dapat dideklarasikan mengggunakan petik satu `' '` ataupun petik dua `" "`. Selain itu di dalam PHP kita dapat melakukan manipulasi string sesuai dengan kebutuhan yang kita inginkan. Manipulasi-manipulasi tersebut antara lain : 
1. Dot Operator, merupakan operator `.` yang digunakan untuk menyambung string dengan value lain. Contoh penggunaan dari dot operator adalah sebagai berikut : 

   ``````PHP
   <?php
    $NamaDepan = "IVAN";
    $NamaBelakang = "SHOLANA";

    $NamaLengkap = $NamaDepan." ".$NamaBelakang;
    echo "Nama lengkap saya adalah ".$NamaLengkap.PHP_EOL;
   ?>
   ``````
   Output : 
   ``````
   Nama lengkap saya adalah IVAN SHOLANA
   ``````

   PHP.EOL adalah sebuah fungsi mirip `\n`.

2. Konversi Tipe Data, dalam PHP kita dapat mengubah tipe data suatu value. Cara mengubah tipe data sangat mudah, yaitu dengan menuliskan `(tipe_data 
   tujuan) variabel`. Berikut contoh dari konversi tipe data :

   ``````PHP
   <?php
    $NamaDepan = "IVAN";
    $NamaBelakang = "SHOLANA";
    $Umur = 21;
    $NamaLengkap = $NamaDepan." ".$NamaBelakang;
    echo "Nama lengkap saya adalah ".$NamaLengkap.PHP_EOL;
    echo $NamaLengkap." telah berumur ".(string) $Umur;
   ?>
   ``````
   Output : 
   ``````
   Nama lengkap saya adalah IVAN SHOLANA
   IVAN SHOLANA telah berumur 21
   ``````

   Secara otomatis umur yang sebelumnya bertipe data integer menjadi string.

3. Akses Karakter, di dalam PHP string merupakan array of character sehingga tiap tiap characternya memiliki indeks dan dapat diakses melalui indeks 
   tersebut. Berikut contoh dari akses karakter : 

   ``````PHP
   <?php
    $NamaDepan = "IVAN";
    $NamaBelakang = "SHOLANA";
    echo $NamaDepan." diawali dengan huruf ".$NamaDepan[0];
   ?>
   ``````
   Output : 
   ``````
   IVAN diawali dengan huruf I 
   ``````

   Pada program di atas dilakukan pengaksesan karakter pada variabel `$NamaDepan` indeks ke 0 dan didapatkan karakter `I`.
4. Variabel Parsing, selain menggunakan `dot operator` untuk menggabungkan string kita juga dapat menggunakan `Variabel Parsing` yaitu dengan menuliskan 
   langsung variabelnya di dalam string yang ingin dioutputkan. Contoh dari `Variabel Parsing` adalah sebagai berikut : 
   ``````PHP
   <?php
    $NamaDepan = "IVAN";
    $NamaBelakang = "SHOLANA";
    $Usia = 21;
    echo "Nama lengkapnya adalah $NamaDepan $NamaBelakang dan berusia $Usia";
   ?>
   ``````
   Output : 
   ``````
   Nama lengkapnya adalah IVAN SHOLANA dan berusia 21
   ``````
   Hasilnya mirip dengan `dot operator` namun variabel langsung dituliskan di dalam stringnya. Cara ini tidak dapat dilakukan di `nowdoc`.

5. Curly Brace, merupakan manipulasi string menggunakan operator `{}`. Tujuannya adalah memanipulasi nilai dari variabelnya dengan menempelkan di 
   variabel. Maksudnya adalah ketika kita menuliskan variabel di dalam string maka akan ada spasi di antara value variabel dan string dan ketika kita 
   ingin menambahkan karakter tambahan pada value variabel tanpa spasi maka akan merubah nama dari variabel yang akan dioutputkan. Untuk mengatasi hal 
   tersebut maka digunakan `Curly Brace`. Contoh penggunaan dari `Curly Brace` adalah sebagai berikut : 

   ``````PHP
   <?php
    $NamaDepan = "Ivan";
    echo "Nama panggilannya di jepang adalah {$NamaDepan}-Kun";
   ?>
   ``````
   Output : 
   ``````
   Nama panggilannya di jepang adalah Ivan-Kun
   ``````

   Dengan demikian value dari `$NamaDepan` dan `-Kun` dapat tersambung tanpa terdapat spasi di antaranya.