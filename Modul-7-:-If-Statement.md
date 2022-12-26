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