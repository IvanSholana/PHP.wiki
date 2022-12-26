# If Statement
If Statement adalah control flow dari pemograman. Dengan menggunakan If Statement maka kita dapat menentukkan statement program mana yang akan diekseskusi. Penentuan tersebut dilakukan berdasarkan hasil dari kondisi yang diberikan. Statement akan dieksekusi jika hasil kondisinya bernilai true.
Berikut contoh dari pemograman IF :
``````PHP
<?php
    $Nilai = readline("Masukkan nilai anda : ");
    if($Nilai <= 100 && $Nilai > 80){
        echo "Nilai anda A\n";
    }
?>
``````
`readline` merupakan fungsi untuk melakukan input, disini kondisi akan bernilai true dan statement akan dieksekusi ketika nilai dari inputan lebih dari 80 dan kurang dari sama dengan 100.
# Else Statement
Else Statement adalah sebuah statement yang akan mengeksekusi blok program yang dimilikinya ketika kondisi If statement bernilai false. Contohh dari penrgunaan else statement adalah sebagai berikut : 
``````PHP
<?php
    $Nilai = readline("Masukkan nilai anda : ");
    if($Nilai <= 100 && $Nilai > 80){
        echo "Nilai anda A\n";
    }else{
        echo "Mending Pulang dek";
    }
?>
``````
`echo "Mending Pulang dek"` akan dieksekusi ketika input nilai tidak kurang dari sama dengan 100 dan tidak lebih dari 80.
# Else If Statement
Dengan menggunakan `Else If Statement` maka kondisi yang dapat terjadi tidak terbatas 2 namun dapat lebih dari itu. `Else If Statement` berperan sebagai kondisi kondisi lain yang selain IF dan Else Statement yang akan dieksekusi ketika Else If Statement tersebut bernilai `True`.
``````PHP
<?php
    $Nilai = readline("Masukkan nilai anda : ");
    if($Nilai <= 100 && $Nilai > 80){
        echo "Nilai anda A\n";
    }else if ($Nilai <= 80 && $Nilai > 60) {
        echo "Nilai anda B\n";
    }else{
        echo "Pulang aja dek\n";
    }
?>
``````
Kode program akan dilakukan pemeriksaan dari atas ke bawah, sehingga bila if statement bernilai true maka kondiei else if dan else tidak akan dieksekusi, begitu pula jika if bernilai false maka akan masuk ke else if statement dan jika kondisi tersebut bernilai true maka akan menjalankan kode program di dalam else if dan jika kedua kondisi tersebut false maka akan masuk ke kondisi terakhir yaitu else.

# Switch-Case
Jika pada If statement kondisi yang diperiksa dapat berupa sebuah perbandingan. Maka pada switch case kondisi yang diperiksa lebih sederhana lagi yaitu berupa karakter ataupun integer. Sehingga jika kode program yang dibutuhkan memiliki kondisi yang sederhana dapat digunakan switch case. Berikut contoh dari switch case : 
`````PHP
<?php
    $Nilai = readline("Masukkan nilai anda : ");
    switch($Nilai){
        case "A" :
            echo "ANDA PINTAR BOSKUUUU";
            break;
        case "B" :
        case "C" :
            echo "LUMAYAN LAH";
            break;
        case "D" :
            echo "LEREN AE MAS";
            break;
        default :
            echo "NILAI YANG ANDA INPUTKAN INVALID";
    }
?>
`````
Kondisi yang dimiliki oleh setiap case sangat sesederhana yaitu berupa char untuk bernilai true, dengan menggunakan switch case tidak didukung kondisi perbandingan. Pada program di atas case "B" dan case "C" memiliki statement yang sama dan break merupakan penanda akhir dari blok program yang harus dieksekusi ketika kondisi bernilai true, jika tidak diberikan break maka seluruh kode program di bawah kondisi bernilai true akan dieksekusi.

# Ternary Operator
Ternary operator adalah sebuah control flow yang mirip dengan cara kerja IF Statement namun hanya berbeda syntax saja. Ternary operator menggunakan operator `?` dan `:`. Untuk lebih jelasnya perhatikan kode program berikut : 
``````PHP
<?php
    $Nilai = readline("Masukkan nilai anda : ");
    $output = ($Nilai <= 100 && $Nilai > 80) ? "Nilai anda A" : "Nilai anda B";
    echo "Output : $output";
?>
``````
Dapat dilihat statment setelah operator `?` menunjukkan statement yang akan dipilih berdasarkan kondisi di sebelum operator `?`. Kondisi di sebelah kiri merupakan statement yang akan dipilih jika kondisi bernilai true dan statement di sebelah kanan adalah statement yang akan dipilih ketika kondisi bernilai false. 
