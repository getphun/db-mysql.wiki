Ada dua method untuk menambah data dengan modul ini, pertama `create` untuk menambah satu baris, dan `createMany` untuk menambah banyak baris dalam satu kali query. Kedua perintah ini menggunakan koneksi `write`.

## Menambah Satu Baris

```php

$data = [ 'name' => 'Iqbal' ];

$id = User::create($data);
deb( User::lastQuery() );
// INSERT INTO `tbl_user` (`name`) VALUES ('Iqbal')
```

Perintah `create` akan mengembalikan id baris yang baru dibuat.

## Menambah Banyak Baris

Panggil method `createMany` dengan parameter semua baris baru. Nilai yang dikembalikan dengan query ini adalah `boolean` `true` jika berhasil.

```php
$data = [
    [ 'name' => 'Haris' ],
    [ 'name' => 'Sari', 'posts' => 12 ],
    [ 'name' => 'Ilham', 'email' => 'ilham@gmail.com' ]
];

$result = User::createMany($data);
deb( User::lastQuery() );
// INSERT INTO `tbl_user` (`name`, `posts`, `email`) VALUES 
//     ('Haris', NULL, NULL), 
//     ('Sari', 12, NULL), 
//     ('Ilham', NULL, 'ilham@gmail.com');
```

Perhatikan bahwa masing-masing row memiliki properi yang berbeda. Model akan menggenerasi query agar semua row memiliki jumlah properti yang sama. Jika properti tidak ada, maka nilai `NULL` akan digunakan.