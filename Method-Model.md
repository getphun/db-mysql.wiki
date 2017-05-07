Begitu suatu class extends dari class `Model`, maka secara otomatis class tersebut memiliki method-method seperti di bawah. Silahkan mengacu pada [Kondisi Where](Kondisi-Where) untuk penjelasan lebih detail tentang setiap parameter `$where` di masing-masing method di bawah.

## avg($field[, $where=null) 

```php
/**
 * Menghitung nilai rata-rata field suatu tabel.
 * @connection read
 * @param string $field Field yang akan dihitung.
 * @param mixed $where Kondisi `WHERE`.
 * @return integer
 */

// mengambil jumlah rata-rata kolom pageviews pada table post
$average = Post::avg('pageviews');

// mengambil jumlah rata-rata kolom pageviews pada table post
// dimana id > 100
$average = Post::avg('pageviews', 'id > 100');
```

## count([$where=null])

```php
/**
 * Menghitung jumlah baris pada suatu tabel
 * @connection read
 * @param mixed $where Kondisi `WHERE`.
 * @return integer
 */

// menghitung jumlah baris di tabel user.
$total = User::count();

// menghitung jumlah baris dimana id > 10
$total = User::count('id > 10');
```

## countGroup($group[, $where])

```php
/**
 * Menghitung jumlah baris berdasarkan suatu kolom
 * @connection read
 * @param string $group Pengelompokan baris
 * @param mixed $where Kondisi `WHERE`.
 * @return array
 */

// menghitung jumlah post per masing-masing user
$totals = Post::countGroup('user');

// menghitung jumlah post per masing-masing user dimana post id > 10
$totals = Post::countGroup('user', ['id > 10']);
```

## create($row)

```php
/**
 * Menambah data baru ke table 
 * @connection write
 * @param array $row field-value pair data yang ingin di tambahkan.
 * @return integer id table yang terbuat.
 */

$row = [
    'name' => 'Iqbal',
    'password' => '123456'
];

$row['id'] = User::create($row);
```

## createMany($rows)

```php
/**
 * Menambahkan beberapa data sekaligus ke tabel
 * @connection write
 * @param array $rows daftar $row yang ingin ditambakan.
 * @return boolean
 */

$rows = [
    [
        'name' => 'Iqbal'
    ],
    [
        'name' => 'Haris'
    ],
    ...
];

User::createMany($rows);
```

## dec($field[, $where=null[, $total=1]])

```php
/**
 * Mengurai nilai suatu kolom tabel
 * @connection write
 * @param string $field Kolom yang ingin dikurangi
 * @param array $where Kondisi `WHERE`
 * @param integer $total Total nilai kolom akan dikurangi, standar 1.
 * @return boolean
 */

// Mengurangi nilai kolom post di table user sebanyak 1.
User::dec('post');

// Mengaru nilai kolom post di tabel user untuk user id 1 sebanyak 1.
User::dec('post', 1);

// Mengurangi nilai kolom post di tabel user untuk user
// dengan id > 10 sebanyak 5
User::dec('post', ['id > 10'], 5);
```

## escape($str)

```php
/**
 * Escape string dengan `mysqli_real_escape_string`
 *     Hanya penggunaan method `query` yang perlu di escape
 *     method lain akan secara otomatis meng-escape nilai
 *     kolom
 * @connection read
 * @param string $str String yang ingin di-escape
 * @return string escaped str
 */

$str = User::escape("I'm fine");
```

## get([$where=null[, $total=true[, $page=false[, $order='']]]])

```php
/**
 * Mengambil baris dari suatu tabel
 * @connection read
 * @param mixed $where Kondisi `WHERE`
 * @param int|bool $total Total baris yang ingin diambil
 *    false untuk mengambil satu saja ( row dengan type object )
 *    true untuk mengambil semua baris ( array row dengan type object )
 *    integer mengambil sebanyak yang ditentukan ( array row dengan type object )
 * @param int|bool $page Pagination untuk menentukan offset, 
 *    page dimulai dari 1.
 *    false untuk page 1
 *    integer untuk page yang ditentukan
 * @param string $order Kondisi order row.
 * @return array|object|boolean
 */

// Mengambil semua row
$users = User::get();

// Mengambil user dengan id > 10
$users = User::get('id > 10');

// Mengambil user dengan id > 10 sebanyak 15
$users = User::get('id > 10', 10);

// Mengambil user dengan id > 10 sebanyak 15 halaman 2 ( offset 15 )
$users = User::get('id > 10', 15, 2);

// Mengambil user dengan id > 10 diurutkan berdasarkan nama
$users = User::get('id > 10', true, false, 'name ASC');
```

## getConn([$target='read'])

```php
/**
 * Mengambil object koneksi model
 * @param string $target Target koneksi ( read|write )
 * @return object MySQLi
 */

$conn = User::getConn('read'); // PDO Object
```

## getConnName([$target='read'])

```php
/**
 * Mengambil nama koneksi model
 * @param string $target Target koneksi ( read|write )
 * @return string Nama koneksi
 */

$conn_name = User::getConnName('read'); // conn_1
```

## getTable()

```php
/**
 * Mengambil nama tabel suatu model
 * @return string name table
 */

$table = User::getTable(); // user
```

## inc($field[, $where=null[, $total=1]])

```php
/**
 * Menambah nilai suatu kolom tabel
 * @connection write
 * @param string $field Kolom yang ingin ditambahkan
 * @param array $where Kondisi `WHERE`
 * @param integer $total Total nilai kolom akan ditambahkan, standar 1.
 * @return boolean
 */

// Menambah nilai kolom post di table user sebanyak 1.
User::inc('post');

// Menambah nilai kolom post di tabel user untuk user id 1 sebanyak 1.
User::inc('post', 1);

// Menambah nilai kolom post di tabel user untuk user
// dengan id > 10 sebanyak 5
User::inc('post', ['id > 10'], 5);
```

## lastId()

```php
/**
 * Mengambil niali auto-increment dari query insert terakhir
 * @connection write
 * @return integer
 */

$user = User::create([...]);
$user_id = User::lastId();
```

## lastQuery()

```php
/**
 * Mengabil query terakhir yang di eksekusi oleh model
 * @return string
 */

$last_query = User::lastQuery();
```

## max($field[, $where])

```php
/**
 * Mengambil nilai tertinggi pada suatu kolom
 * @param string $field Kolom yang akan dihitung
 * @param mixed $where Kondisi `WHERE`
 * @return integer nilai tertinggi
 */

// Mengambil nilai tertinggi dari kolom post di tabel user
$max = User::max('post');

// Mengambil nilai tertinggi dari kolom post di tabel user
// dimana user id > 10
$max = User::max('post', 'id > 10');
```

## min($field[, $where])

```php
/**
 * Mengambil nilai terendah pada suatu kolom
 * @param string $field Kolom yang akan dihitung
 * @param mixed $where Kondisi `WHERE`
 * @return integer nilai terendah
 */

// Mengambil nilai terendah dari kolom post di tabel user
$min = User::min('post');

// Mengambil nilai terendah dari kolom post di tabel user
// dimana user id > 10
$min = User::min('post', 'id > 10');
```

## putField($sql, $args)

```php
/**
 * Menambahkan nama kolom ke dalam suatu SQL string
 *    yang memiliki kolom placeholder
 * @param string $sql Sql string dengan placeholder
 * @param array $args placeholder-field pair yang akan ditambahkan ke $sql
 * @return string sql setelah placeholder diganti dengan nama field.
 */

$sql = 'SELECT :col FROM :table';
$bind = [
    'col' => 'id',
    'table' => 'user'
];
$sql = User::putField($sql, $bind);
// SELECT `id` FROM `user`
```

## putValue($sql, $args)

```php
/**
 * Menambahkan nilai kolom ke dalam suatu SQL string
 *    yang memiliki nilai placeholder
 * @param string $sql Sql string dengan placeholder
 * @param array $args placeholder-value pair yang akan ditambahkan ke $sql
 * @return string sql setelah placeholder diganti dengan nilai field.
 */

$sql = 'SELECT * FROM user WHERE id IN :ids AND name = :name';
$bind = [
    'ids' => [1,2],
    'name' => 'iqbal'
];
$sql = User::putValue($sql, $bind);
// SELECT * FROM user WHERE id IN (1, 2) AND name = 'iqbal'
```

## putWhere($sql, $where)

```php
/**
 * Menambahkan kondisi where ke dalam suatu SQL string
 *    yang memiliki nilai where placeholder
 * @param string $sql Sql string dengan placeholder
 * @param mixed $where kondisi where
 * @return string sql setelah placeholder diganti dengan nilai where.
 */

$sql = 'SELECT * FROM user WHERE :where';
$where = [
    'age' => 'old',
    'ids' => [1,2,3]
];

$sql = User::putWhere($sql, $where);
// SELECT * FROM user WHERE `age` = 'old' AND `ids` IN (1, 2, 3)
```

## query($sql[, $target='read'])

```php
/**
 * Eksekusi plain SQL. Setiap nilai harus sudah di escape
 *    agar menghindari SQL Injection
 * @param string $sql SQL yang akan dieksekusi
 * @param string $target Target koneksi DB, nilai standar 'read'
 * @return boolean|array Query select akan mengembalikan array rows
 *    selebihnya boolean
 */

$sql = 'SELECT * FROM user;';
$users = User::query($sql, 'read');
```

## remove([$where=null])

```php
/**
 * Menghapus baris dari table
 * @param mixed $where Kondisi `WHERE`
 * @return boolean true jika berhasil
 */

// Menghapus user id 1 dari table user
User::remove(1);
```

## set($row[, $where=null])

```php
/**
 * Update tabel
 * @param array $row field-value pair data yang akan diupdate
 * @param mixed $where Kondisi `WHERE`
 * @return boolean true jika berhasil
 */

$data = ['name' => 'iqbal'];

// Update data user dengan id 1
User::set($data, 1);
```

## sum($field[, $where=null])

```php
/**
 * Menjumlahkan semua nilai dari suatu field
 * @param string $field Field yang akan dijumlahkan
 * @param mixed $where Kondisi `WHERE`
 * @return integer nilai penjumlahan semua kolom
 */

// Menjumlahkan semua nilai kolom post di tabel user
$total = User::sum('post');

// Menjumlahkan semua nilai kolom post di table user
// dimana user id > 10
$total = User::sum('post', 'id > 10');
```

## truncate([$target='write'])

```php
/**
 * Truncate suatu tabel
 * @param string $target Target koneksi yang ingin di truncate
 * @return boolean true jika berhasil
 */

User::truncate();
```