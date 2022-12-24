# Pengenalan PHP
PHP merupakan singkatan dari `PHP : Hypertext Processor` merupakan salah satu jenis bahasa pemograman yang dibuat khusus untuk kebutuhan web development dan bersifat `open source`. PHP dibuat pada tahun 1995 oleh **Rasmus Lerdorf** untuk keperluan pengembangan website yang dinamis. PHP merupakan bahasa pemograman server-side yang mana script dari PHP akan dijalanlan atau dieksekusi di server seperti Apache dan Nginx. Namun, untuk mengakses server yang memproses PHP tidak harus memerlukan internet karena kita dapat membuat server lokal pada komputer kita melalui aplikasi seperti `XAMPP`. Hasil dari pemograman PHP sangatlah beragam seperti command `line scripting`, `desktop aplication`, namun PHP paling sering digunakan sebagai `server-side scripting`.

![](https://tenten.vn/tin-tuc/wp-content/uploads/2022/04/why_update_to_the_latest_php_version_how_to_do_it_right-1-4.png)

## Memulai Pemograman PHP
Aplikasi pertama dalam belajar seluruh bahasa pemograman adalah mengoutputkan sesuatu seperti kalimat legend yaitu "HELLO WORLD". Di dalam PHP untuk mengoutputkan kalimat "HELL WORLD" maka kita perlu membuat sebuah file dengan format `NamaFile.php`.

Berikut merupakan kode program untuk mengoutputkan "HELLO WORLD" : 
``````PHP
<?php
    echo "hello world";
?>
``````
OUTPUT : 
``````
hello world
``````

Pada kode program di atas, ada 2 element penting yang perlu diperhatikan yaitu `<?php ?>` dan `echo`.
1. `<?php ?>`, merupakan tag yang menandakan awal dan akhir dari program PHP yang di antara keduanya merupakan kode program PHP yang akan kita 
   jalankan.
2. `echo`, merupakan fungsi dalam PHP yang bertugas untuk mengoutputkan sesuatu seperti string atau sebuah nilai dari variabel atau pemrosesan program.