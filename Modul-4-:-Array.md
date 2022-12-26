# Pengenalan Array
Array adalah struktur data pada memori yang terdiri dari sekumpulan elemen atau value yang bertujuan untuk menyimpan beberapa value dalam satu nama atau satu blok memory. Perbedaan array di PHP dengan array di bahasa pemograman lain adalah array pada PHP lebih mirip list yaitu dinamis. Dengan sifat yang dinamis kita dapat melakukan penambahan dan pengurangan jumlah data dari array yang telah dideklarasikan. Panjang dari array di PHP sendiri tidak perlu dideklarasikan di awal.

Terdapat 2 cara pendeklarasian array pada PHP, seperti yang ditulis di bawah ini :
``````PHP
<?php
    $nilai1 = array(1,"ivan",2,"shlana",50.5); // Cara pertama deklarasi array
    $nilai2 = [1,"ivan",2,"array",50.0]; // Cara kedua deklarasi array
    echo $nilai1[0];
    echo "\n";
    echo $nilai2[0];
?>
``````
# Operasi Array
Kemudian setelah mendeklarasikan array, kita dapat melakukan pengoperasian pada array tersebut seperti melakukan manipulasi array (menambah,mengubah,menghapus) element dari array, dll. 
|Operasi|Deskripsi|
|-------|---------|
|$NamaArray[index]|Melakukan pengaksesan terhadap value|
|$NamaArray[intex] = value|Mengubah suatu value|
|$NamaArray[] = value|Menambahkan value/anggota array|
|unset($NamaArray[index])|Menghapus value dari array|
|count($NamaArray)|Mencari panjang dari dari array|

Berikut contoh dari kode program operasi array dalam PHP :
``````PHP
<?php
    // Deklarasi Array :
    $nilai1 = array(1,"ivan",2,"shlana",50.5); // Cara pertama deklarasi array
    $nilai2 = [1,"ivan",2,"array",50.0]; // Cara kedua deklarasi array
    // Mengakses Data
    echo $nilai1[0];
    echo "\n";
    echo $nilai2[0];
    echo "\n";
    // Merubah Nilai : 
    $nilai1[0] = 10;
    echo $nilai1[0];
    echo "\n";
    // Menambah data dan Mencari Banyak Data : 
    echo "Sebelum ditambah : ";
    echo count($nilai1);
    $nilai1[] = "ivan sholana";
    echo "\n";
    echo "Setelah ditambah : ";
    echo count($nilai1);
    echo "\n";
    // Menghapus data : 
    unset($nilai1[0]);
    echo "Setelah dihapus : ";
    echo count($nilai1);
?>
``````
Output : 
``````
1
1
10
Sebelum ditambah : 5
Setelah ditambah : 6
Setelah dihapus : 5 
``````

Namun, ketika kita menghapus data di dalam array. Index dari data yang lain tidak bergeser dan tetap memiliki index yang sama dari index sebelumnya.

# Array Sebagai Map
Map merupakan sebuah struktur daya mirip array yang juga digunakan untuk menyimpan himpunan data. Namun, perbedaan mendasar antara map dan array adalah bentuk dari indexnya. Pada array index hanya terbatas pada angka, tetapi di Map index tidak terbatas oleh angka. Sehingga daripada disebut index, pada map lebih sering disebut `key`. Kita dapat menggunakan segala jenis tipe data, namun biasanya developer menggunakan string sebagai tipe data keynya. 

Berikut contoh dari map di PHP : 
``````PHP
<?php
    $Identitas = array(
        "Nama" => "Ivan Sholana",
        "Umur" => 21,
        "Alamat" => array("Kota" => "Probolinggo","Kecamatan" => "Dringu","Desa" => "Kedungdalem")
    );

    $Identitas2 = [
        "Nama" => "Ivan Sholana",
        "Umur" => 21,
        "Alamat" => ["Kota" => "Probolinggo","Kecamatan" => "Dringu","Desa" => "Kedungdalem"]
    ];

    echo $Identitas["Alamat"]["Kota"]; // --> Mengakses nilai array
?>
`````` 
Output : 
``````
Probolinggo
``````
# Operator Array
Ada beberapa operator array yang dapat digunakan di PHP. Berikut beberapa operator array pada pemograman PHP : 
|Operator|Deskripsi|
|--------|---------|
|$array1 + $array2|Menggabungkan 2 buah array (union)|
|$array1 == $array2|Membandingkan 2 buah array apakah memiliki value yang sama atau tidak (true jika sama)|
|$array1 === $array2|Membandingkan 2 buah array apakah memiliki value yang sama atau tidak (posisi value juga harus sama) (true jika sama)|
|$array1 != $array2|Membandingkan 2 buah array apakah memiliki value yang sama atau tidak (true jika tidak)|
|$array1 <> $array2|Membandingkan 2 buah array apakah memiliki value yang sama atau tidak (true jika tidak)|
|$array1 !== $array2|Membandingkan 2 buah array apakah memiliki value yang sama atau tidak (true jika tidak) (true jika tidak)|

Contoh : 
``````PHP
<?php
    <?php
    $Identitas = array(
        "Nama" => "Ivan Sholana",
        "Umur" => 21,
        "Alamat" => array("Kota" => "Probolinggo","Kecamatan" => "Dringu","Desa" => "Kedungdalem")
    );

    $Identitas2 = [
        "Nama" => "Ivan Sholana",
        "Umur" => 21,
        "Alamat" => ["Kota" => "Probolinggo","Kecamatan" => "Dringu","Desa" => "Kedungdalem"],
        "Pekerjaan" => "HEKER"
    ];

    var_dump($Identitas === $Identitas2);
    var_dump($Identitas == $Identitas2);
    var_dump($Identitas !== $Identitas2);

    $Identitas3 = $Identitas + $Identitas2;
    var_dump($Identitas3);
?>
?>
``````
Output : 
``````
bool(false)
bool(false)
bool(true)
array(4) {
  ["Nama"]=>
  string(12) "Ivan Sholana"
  ["Umur"]=>
  int(21)
  ["Alamat"]=>
  array(3) {
    ["Kota"]=>
    string(11) "Probolinggo"
    ["Kecamatan"]=>
    string(6) "Dringu"
    ["Desa"]=>
    string(11) "Kedungdalem"
  }
  ["Pekerjaan"]=>
  string(5) "HEKER"
}
``````
Dapat dilihat pada variabel 3 terdapat key pekerjaan dari `$Identitas2` dan key-value yang sama ditumpuk sehingga penjumlahan yang  terjadi hanya pada key `Pekerjaan`.