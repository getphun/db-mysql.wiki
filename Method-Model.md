Begitu suatu class extends dari class `Model`, maka secara otomatis class tersebut memiliki method-method seperti di bawah. Silahkan mengacu pada [Kondisi Where](Kondisi-Where) untuk penjelasan lebih detail tentang setiap parameter `$where` di masing-masing method di bawah.

1. [avg](#avgfield-wherenull)
1. [count](#countwherenull)
1. [countGroup](#countgroupgroup-where)
1. [create](#createrow)
1. [createMany](#createmanyrows)
1. [dec](#decfield-wherenull-total1)
1. [escape](#escapestr)
1. [get](#getwherenull-totaltrue-pagefalse-order)
1. [getConn](#getconntargetread)
1. [getConnName](#getconnnametargetread)
1. [getTable](#gettable)
1. [inc](#incfield-wherenull-total1)
1. [lastError](#lasterror)
1. [lastId](#lastid)
1. [lastQuery](#lastquery)
1. [max](#maxfield-where)
1. [min](#minfield-where)
1. [putField](#putfieldsql-args)
1. [putValue](#putvaluesql-args)
1. [putWhere](#putwheresql-where)
1. [query](#querysql-targetread)
1. [remove](#removewherenull)
1. [set](#setrow-wherenull)
1. [sum](#sumfield-wherenull)
1. [truncate](#truncatetargetwrite)

## avg($field[, $where=null) 

Menghitung nilai rata-rata salah satu field suatu tabel.

```php
/**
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

Menghitung jumlah baris yang ada pada suatu tabel.

```php
/**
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

Menghitung jumlah baris yang dikelompokkan berdasarkan suatu nilai kolom pada suatu
tabel.

```php
/**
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

Menambah data baru ke table 


```php
/**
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

Menambahkan beberapa data sekaligus ke tabel

```php
/**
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

Mengurai nilai suatu kolom tabel

```php
/**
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

Escape string dengan `mysqli_real_escape_string`. Hanya penggunaan method `query`
yang perlu di-escape. Method lain akan secara otomatis meng-escape nilai kolom.

```php
/**
 * @connection read
 * @param string $str String yang ingin di-escape
 * @return string escaped str
 */

$str = User::escape("I'm fine");
```

## get([$where=null[, $total=true[, $page=false[, $order='']]]])

Mengambil baris dari suatu tabel dengan berbagai ketentuan.

```php
/**
 * 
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

Mengambil object koneksi model. Fungsi ini akan mengembalikan nilai yang dikembalikan
oleh fungsi `mysqli_connect`.

```php
/**
 * @param string $target Target koneksi ( read|write )
 * @return object MySQLi
 */

$conn = User::getConn('read'); // PDO Object
```

## getConnName([$target='read'])

Mengambil nama koneksi model.

```php
/**
 * @param string $target Target koneksi ( read|write )
 * @return string Nama koneksi
 */

$conn_name = User::getConnName('read'); // conn_1
```

## getTable()

Mengambil nama tabel yang diwakili oleh model.

```php
/**
 * @return string name table
 */

$table = User::getTable(); // user
```

## inc($field[, $where=null[, $total=1]])

Menambah nilai suatu kolom tabel

```php
/**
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

## lastError()

Mengambil pesan error dari eksekusi query terakhi.

```php
/**
 * @return boolean false atau string pesan error
 */

if(false === User::create(['id'=>1, 'not-exists-field'=>2]))
    echo User::lastError();
```


## lastId()

Mengambil nilai auto-increment dari query insert terakhir.


```php
/**
 * @connection write
 * @return integer
 */

$user = User::create([...]);
$user_id = User::lastId();
```

## lastQuery()

Mengabil query terakhir yang dieksekusi oleh model.

```php
/**
 * @return string
 */

$last_query = User::lastQuery();
```

## max($field[, $where])

Mengambil nilai tertinggi pada suatu kolom.

```php
/**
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

Mengambil nilai terendah pada suatu kolom.

```php
/**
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

Menambahkan nama kolom ke dalam suatu SQL string yang memiliki kolom placeholder.

```php
/**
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

Menambahkan nilai kolom ke dalam suatu SQL string yang memiliki nilai placeholder.
Fungsi ini akan meng-escape semua nilai secara otomatis.

```php
/**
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

Menambahkan kondisi where ke dalam suatu SQL string yang memiliki `:where` placeholder.

```php
/**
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

Eksekusi plain SQL. Setiap nilai harus sudah di-escape agar menghindari SQL Injection

```php
/**
 * @param string $sql SQL yang akan dieksekusi
 * @param string $target Target koneksi DB, nilai standar 'read'
 * @return boolean|array Query select akan mengembalikan array rows
 *    selebihnya boolean
 */

$sql = 'SELECT * FROM user;';
$users = User::query($sql, 'read');
```

## remove([$where=null])

Menghapus baris dari tabel.

```php
/**
 * @param mixed $where Kondisi `WHERE`
 * @return boolean true jika berhasil
 */

// Menghapus user id 1 dari table user
User::remove(1);
```

## set($row[, $where=null])

Update tabel.

```php
/**
 * @param array $row field-value pair data yang akan diupdate
 * @param mixed $where Kondisi `WHERE`
 * @return boolean true jika berhasil
 */

$data = ['name' => 'iqbal'];

// Update data user dengan id 1
User::set($data, 1);
```

## sum($field[, $where=null])

Menjumlahkan semua nilai dari suatu field

```php
/**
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

Truncate suatu tabel.

```php
/**
 * @param string $target Target koneksi yang ingin di truncate
 * @return boolean true jika berhasil
 */

User::truncate();
```