Begitu suatu class extends dari class `Model`, maka secara otomatis class tersebut memiliki method-method seperti di bawah:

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