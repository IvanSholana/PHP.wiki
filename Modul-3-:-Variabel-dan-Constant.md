# Variabel 
Variabel merupakan suatu blok memori yang disediakan untuk menyimpan data di dalam program yang akan digunakan. Pada PHP variabel tidak perlu dideklarasikan tipe datanya karena akan menyesuaikan dengan tipe data value yang diberikan. Seperti pada pemograman lain, variabel pada PHP bersifat imutable yaitu dapat berubah-ubah. Untuk membuat sebuah variabel di dalam PHP maka perlu dituliskan tanda dollar `$` yang diikuti nama variabelnya, sehingga struktur penamaan variabel pada PHP adalah `$NamaVariabel`. 

Berikut merupakan penulisan variabel pada PHP : 
``````PHP
<?php
    $Variabel1 = 10;
    $Variabel2 = 10.5;
    $Variabel3 = "APAKABAR SEMUA";
    echo $Variabel1;
    echo "\n";
    echo $Variabel2;
    echo "\n";
    echo $Variabel3;
    echo "\n";

    // Merubah Nilai
    $Variabel1 = $Variabel3;
    echo $Variabel1;
?>
``````
Output : 
``````
10
10.5
APAKABAR SEMUA
APAKABAR SEMUA
``````

## Constant 
Mirip dengan variabel konstan juga menampung suatu nilai tetapi perbedaan antara keduanya adalah `constant` tidak imutable, sehingga setelah dideklarasikan nilainya maka nilai dari constant tersebut tidak dapat berubah. Selain itu perbedaan lain dari constant adalah cara mendeklaraikan dan mengaksesnya. 

Berikut contoh kode PHP konstant : 
``````PHP
<?php
    // Deklarasi Constant
    define("KONSTANTA_1",10); // --> Tanpa tanda dollar dan menggunakan fungsi define.
    define("KONSTANTA_2","IVAN SHOLANA"); // -->  Penulisan :  define("NAMA",VALUE);
    
    // Mengankses nilai konstanta tanpa dollar
    echo KONSTANTA_1;
    echo "\n";
    echo KONSTANTA_2;
?>
``````
Ouput : 
``````
10
IVAN SHOLANA
``````

## NULL VALUE
Selain tipe-tipe data di atas, sebuah variabel dapat diisini dengan null value tidak ada nilainya. Untuk melakukan tersebut maka tuliskan null pada variabel yang dirujuk. Kemudian untuk melakukan pengecekan apakah sebuah variabel tersebut null atau tidak maka dapat dilakukan dengan `is_null(variabel)`.
``````PHP
$nilai = null;
echo "apakah null?"
var_dump(is_null($nilai));
``````
Namun, selain null menjadikannya null kita juga dapat menghapus sebuah variabel sehingga variabel tersebut tidak akan digunakan lagi dengan menggunakan fungsi `unset` dengan penulisan `unset($variabel);`. Kemudian kebalikan dari `is_null` terdapat sebuah fungsi yaitu `is_set` untuk mengecek apakah sebuah variabel tidak bernilai null dengan penulisan `is_set($variabel)`.

