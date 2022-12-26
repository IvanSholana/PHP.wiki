# Perulangan
Perulangan (Looping) merupakan salah satu _control flow_ yang memiliki cara kerja menjalankan suatu block program yang sama secara berulang hingga menemukan suatu kondisi yang membuat perulangan tersebut berhenti. Suatu perulangan (Looping) akan mengulang program dengan suatu parameter kondisi yang menghasilkan nilai `true` dan akan langsung berhenti jika parameter kondisi tersebut mengasilkan nilai `false`.
# For Loop
Perulangan `for` merupakan perulangan yang mengharuskan developer untuk mendeklarasikan keseluruhan parameter yang dibutuhkan untuk melakukan perulangan di awal. Terdapat 3 parameter yang dibutuhkan untuk melakukan perulangan pada `for` yang dituliskan dalam tanda (....). Adapun ketiga parameter tersebut dapat dilihat pada kode program di bawah ini.

```````PHP
for($number = 0; $number < 10; $number++){}
```````

- `$number = 0` merupakan `initial condition` yang menunjukkan awal/_start_ dari perulangan.
- `$number < 10` merupakan `looping condition` yang harus dipenuhi dengan menghasilkan nilai true sebagai syarat berlangsungnya perulangan tersebut.
- `$number++` merupakan `step` yang akan melakukan perubahan nilai terhadap variabel a. Perubahan dapat dilakukan menggunakan operasi `assigment` seperti `increment` atau `decrement`.

Adapun sytax keseluruhan untuk perulangan for adalah sebagai berikut
``````PHP
for(initial condition; looping condition; step){
   statment;
}
``````
Berikut merupakan contoh dari program perulangan for : 
``````PHP
for($number = 0; $number < 10; $number++){
    echo "ini perulangan ke $number\n";
}
```````
Output :
``````
ini perulangan ke 0
ini perulangan ke 1
ini perulangan ke 2
ini perulangan ke 3
ini perulangan ke 4
ini perulangan ke 5
ini perulangan ke 6
ini perulangan ke 7
ini perulangan ke 8
ini perulangan ke 9
``````

# While Loop
Perulangan while atau _while loop_ merupakan perulangan yang hanya membutuhkan satu parameter saja untuk menjalankannya. Parameter tersebut merupakan suatu kondisi yang harus menghasilkan nilai keluaran bernilai `true` agar perulangan tersebut dapat terus berjalan yang dituliskan pada (....). Berikut merupakan sytax dari _while loop_
``````PHP
while(kondisi){ // --> perulangan while akan dilakukan ketika kondisi di dalam tanda kurung bernilai true
      statement;
}
``````
Perulangan while tersebut akan terus berlangsung hingga kondisi di dalam tanda (....) menghasilkan nilai false. Untuk itu, diperlukan suatu kode program yang membuat kondisi while menghasilkan nilai `false`. Contoh kode program untuk menghentikan perulangan while dapat dilihan pada kode program berikut :
 
``````PHP
<?php
    $number = 0;
    while($number < 10){
        echo "ini perulangan ke $number\n";
        $number++;
    }
?>
``````
Output : 
``````
ini perulangan ke 0
ini perulangan ke 1
ini perulangan ke 2
ini perulangan ke 3
ini perulangan ke 4
ini perulangan ke 5
ini perulangan ke 6
ini perulangan ke 7
ini perulangan ke 8
ini perulangan ke 9
``````
# Do-While Loop
Perulangan `do-while` merupakan perulangan yang memiliki konsep kerja hampir mirip dengan perulangan `while`. Perbedaan yang membedakan antara keduanya adalah pada perulangan `do-while` statement di dalam perulangan tersebut akan di jalankan terlebih dahulu terlepas dari hasil kondisi pada `do-while`. Berikut merupakan sytax dari perulangan `do-while` :
```````PHP
do{
   statement;
}while(kondisi);
```````
Berikut merupakan contoh dari looping `do-while` : 
``````PHP
<?php
    $a = 0;
    do{
        echo "ini adalah angka : $a\n";
        $a++;
    }while($a < 10);
?>
``````
Output : 
``````
ini adalah angka : 0
ini adalah angka : 1
ini adalah angka : 2
ini adalah angka : 3
ini adalah angka : 4
ini adalah angka : 5
ini adalah angka : 6
ini adalah angka : 7
ini adalah angka : 8
ini adalah angka : 9
``````
# For Each
For Each digunakan untuk melakukan perulangan terhadap array atau alternatif perulangan jika daya yang digunakan dalam perulangan adalah array. Penulisan dari for each looping adalah sebagai berikut : 
``````PHP
<?php
    $array = [1,"ivan",2,"sholana"];
    foreach($array as $data){ //--> nama $array adalah nama array dan $data merupakan variabel yang menyimpan value tiap index.
        echo $data."\n";
    }
?>
``````
Output : 
``````
1      
ivan   
2      
sholana
``````
Untuk array dalam bentuk map dapat dilakukan sebagai berikut : 
``````PHP
<?php
    $data = [   "Nama" => "Ivan Sholana",
                "Kelas" => "IF-01-01",
                "Umur" => 21,
                "Alamat" => ["Kota" => "Probolinggo","Kecamatan" => "Dringu"]
            ];
    foreach($data as $key => $value){
        if($key == "Alamat"){
            echo "$key : \n";
            foreach($value as $alamat => $detail){
                echo "$alamat : $detail\n";
            }
        }else{
            echo "$key \t: $value\n";
        }
    }
?>
``````
Output : 
``````
Nama    : Ivan Sholana
Kelas   : IF-01-01
Umur    : 21
Alamat :
Kota : Probolinggo
Kecamatan : Dringu
``````