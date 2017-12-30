Kondisi `$where` bisa didefinisikan dengan berbagai cara. Setiap method yang menerima argument `$where` bisa menggunakan salah satu dari beberapa cara mendefinisikan `$where` di bawah:

## Satu Table ID

Jika ingin memiliki satu baris saja dan mengetahui id baris tersebut, maka bisa menggunakan bentuk `$where` integer:

```php
$where = 1;
$user = User::get($where);
// SELECT * FROM `user` WHERE `id` = 1
```

## Beberapa Tabel ID

Untuk memilih beberapa baris tabel kita bisa mengirimkan `$where` array id tabel.

```php
$where = [1,2,3];
$user = User::get($where);
// SELECT * FROM `user` WHERE `id` IN (1, 2, 3)
```

## Plain String

Kondisi `$where` juga bisa menggunakan plain string jika memiliki query simpel. Selalu `escape` nilai jika menggunakan cara ini untuk mengantisipasi SQL Injection, atau lebih baik gunakan metode yang lain. Jika menggunakan metode ini, sebaiknya escape field-name karena system tidak melakukan escape pada nilai dan field.

```php
$where = 'id > 1';
$user = User::get($where);
// SELECT * FROM `user` WHERE id > 1
```

## Array 0 String

Sama seperti cara sebelumnya, menggunakan array dengan satu item di dalamnya dengan type string akan diperlakukan sama persis dengan cara `Plain String`.

```php
$where = ['id > 1'];
$user = User::get($where);
// SELECT * FROM `user` WHERE id > 1
```

## Array 0 Dengan Placeholder

Solusi yang hampir sama dengan cara sebelumnya, tapi dengan menambahkan properti `bind` untuk menempelkan nilai pada query. Nilai bind akan secara otomatis di-escape dan nilai array akan dikonversi menjadi bentuk SQL.

```php
$where = [
    'id > :id AND user IN :names',
    'bind' => [
        'id' => 1,
        'names' => ['iqbal','haris']
    ]
];
$users = User::get($where);
// SELECT * FROM `user` WHERE id > 1 AND user IN ('iqbal', 'haris')
```

## Assoc Array

Cara ini menggunakan `$where` dari assoc array. Semua nilai akan di-escape. Nilai array akan dikonversi menjadi bentuk SQL. Masing-masing nilai akan dihubungkan dengan `=` dan penghubung kondisi dengan `AND`.

```php
$where = [
    'id' => 1,
    'name' => ['iqbal', 'haris']
];
$users = User::get($where);
// SELECT * FROM `user` WHERE `id` = 1 AND `name` IN ('iqbal', 'haris')
```

## Assoc Array Dengan __op

Jika membutuhkan operator selain `=`, assoc array juga bisa mau menerima array dengan item pertama adalah string `__op`:

```php
$where = [
    'id' => ['__op', '!=', 1],
    'name' => ['__op', 'NOT IN', ['iqbal', 'haris']]
];
$users = User::get($where);
// SELECT * FROM `user` WHERE `id` != 1 AND `name` NOT IN ('iqbal', 'haris')
```

## Assoc Array Dengan __between

Assoc Array juga menerima key `__between` untuk membentuk kondisi `BETWEEN` dengan nilai array index #1 adalah nilai minimal, dan nilai array #2 adalah nilai maksimal.

```php
$where = [
    'price' => ['__between', 12, 125]
];
$users = Product::get($where);
// SELECT * FROM `product` WHERE `price` BETWEEN 12 AND 125;
```

## q_field

Ini adalah public properti model yang menentukan nama kolom yang akan digunkan pada `LIKE` operator jika nama field yang dikirim adalah `q`. Hal ini dibutuhkan ketika ingin mencari suatu data dimana pemilihan baris dilakukan dengan operator `LIKE` pada suatu kolom tertentu.

Untuk bisa menggunakan fitur ini, pastikan model memiliki properti `public $q_field` dengan nilai nama kolom yang bisa dicari. Contoh di bawah adalah cara mendefinisikan model `User` yang mana pencarian bisa dilakukan pada `fullname`:

```php
<?php

namespace Core\Model;

class User extends \Model{
    public $q_field = 'fullname';
}
```

Dengan begitu, pada saat pemilihan data dengan perintah `get` dan menggunakan where kondisi [Assoc Array](#assoc-array), maka kolom `q` akan diubah secara otomatis menjadi `fullname` dan operator yang digunakan adalah `LIKE`. Lihat contoh di bawah untuk lebih mengerti:

```php
...
public function index(){
    $user = User::get([ 'q' => 'qb' ]);
    deb( User::lastQuery() );
    // SELECT * FROM `user` WHERE `fullname` LIKE '%qb%'
}
```