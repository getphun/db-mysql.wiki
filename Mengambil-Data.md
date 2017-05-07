Cara paling umum yang digunakan untuk mengambil data dari tabel adalah dengan method `get`. Perintah ini menerima 4 parameter yaitu `$where` untuk kondisi pemilihan row, `$total` untuk menentukan jumlah baris yang ingin diambil, `$page` untuk penentu offset, properti ini dimulai dari 1, dan `$order` untuk menentukan bagaimana baris diurutkan.

Nilai `$total` secara default adalah `true`, yang artinya mengambil semua baris dan mengembalikan array object. Jika nilai `$total` adalah `false`, maka nilai yang dikembalikan hanya 1 baris dan bersifat object.

Semua method di bawah menggunakan koneksi `read`.

## Mengambil Data Baris

```php
// Mengambil 1 baris dari tabel user dengan id 1.
$user = User::get(1,false);
// SELECT * FROM `user` WHERE `id` = 1 LIMIT 1
deb($user);
/*
stdClass Object
(
    [id] => 1
    [name] => iqbal
    [age] => old
    [post] => 11
)
*/

// Mengambil semua baris dimana id lebih besar dari 1
$user = User::get('id > 1');
// SELECT * FROM `user` WHERE id > 1

/*
Array
(
    [0] => stdClass Object
        (
            [id] => 2
            [name] => sari
            [age] => old
            [post] => 7
        )

    [1] => stdClass Object
        (
            [id] => 3
            [name] => ilham
            [age] => young
            [post] => 
        )

    [2] => stdClass Object
        (
            [id] => 5
            [name] => rafif
            [age] => young
            [post] => 2
        )

)
*/

// Mengambil 2 baris dari table user dimana id lebih besar dari 1
// di halaman 2.
$users = User::get('id > 1', 2, 2);
// SELECT * FROM `user` WHERE id > 1 LIMIT 2 OFFSET 2

// Mengambil 2 baris dari tabel user diurutkan berdasarkan nama
$users = User::get(null, 2, false, 'name ASC');
// SELECT * FROM `user` ORDER BY name ASC LIMIT 2
```