Konfigurasi modul `db-mysql` yang disimpan di konfigurasi aplikasi adalah `db`, `db_model`, dan `db_target`. Dimana konfigurasi yang harus ada hanya `db`.

Konfigurasi `db` menyimpan informasi koneksi database dan nama koneksi tersebut. Properti `db_model` menyimpan informasi koneksi yang akan digunakan masing-masing model untuk menulis atau membaca. Sementara `db_target` menyimpan informasi koneksi yang digunakan oleh model untuk membaca atau menulis secara default.

Contoh konfigurasi modul ini pada file `./etc/config.php` adalah sebagai berikut:

```php
<?php

return [
    'name' => 'Phun',
    ...
        'db' => [
        'default' => [
            'host'      => 'localhost',
            'user'      => 'root',
            'passwd'    => '',
            'dbname'    => 'phun',
            'port'      => '3306',
            'socket'    => '/tmp/mysql.sock'
        ],
        'conn_1' => [...],
        'conn_2' => [...],
        'conn_3' => [...]
    ],
    
    // optional
    'db_model' => [
        'Core\\Model\\User' => 'default',
        'Core\\Model\\UserProfile' => [
            'read' => 'conn_2'
        ],
        'Core\\Model\\UserFriend' => [
            'write' => 'conn_3'
        ],
        'Core\\Model\\UserSocial' => [
            'read' => 'conn_1',
            'write' => 'conn_2'
        ]
    ],
    
    // optional
    'db_target' => [
        'read' => 'default',
        'write'=> 'conn_1'
    ]
];
```

Melihat contoh di atas, kita mendefinisikan 4 koneksi database dengan nama `default`, `conn_1`, `conn_2`, dan `conn_3`. Jika nilai properti koneksi diset menjadi `NULL`, maka system akan mengambil nilainya dari `php.ini`.

Karena kita mendefinisikan konfigurasi `db_target`, maka model akan secara otomatis menggunakan koneksi `default` untuk membaca dan `conn_1` untuk menulis, kecuali ada ketentuan spesial pada masing-masing model di konfigurasi `db_model`.

Jika `db_model` tidak didefinisikan, maka model akan menggunakan koneksi yang didefinisikan oleh `db_target`, dan jika keduanya tidak didefinisikan, maka model akan menggunakan koneksi `default` untuk menulis dan membaca.

Dengan konfigurasi seperti di atas, maka bisa ditarik kesimpulan koneksi masing-masing model menjadi seperti di bawah:

Model `Core\Model\UserFamily` yang tidak didefinisikan di konfigurasi di atas, akan menggunakan koneksi `default` untuk membaca, dan `conn_1` untuk menulis. Hal ini karena kita mendefinisikan konfigurasi `db_target` untuk nilai default koneksi masing-masing model.

Model `Core\Model\User` akan menggunakan koneksi `default` untuk menulis dan membaca.

Model `Core\Model\UserProfile` akan membaca dari konesi `conn_2` dan menulis ke koneksi `conn_1`. Hal ini karena kita mendefinsikan koneksi membaca untuk model ini di `db_model` tapi tidak untuk koneksi menulis, sehingga koneksi yang didefinisikan `db_target` digunakan. Jika kita tidak mendefinisikan `db_target`, maka koneksi `default` akan digunakan untuk menulis.

Model `Core\Model\UserFriend` akan menggunakan koneksi `conn_3` untuk menulis ( diambil dari `db_model` ) dan koneksi `conn_1` untuk membaca ( diambil dari `db_target` ).

MOdel `Core\Model\UserSocial` akan membacar dari koneksi `conn_1` dan menulis ke `conn_2`. Keduanya mengambil dari `db_model`.

Ketentuan *membaca* dan *menulis* disini digunakan pada sebagian besar method-method model. Khusus untuk method `query` akan menggunakan koneksi *membaca* model secara default.

Beberapa method yang menggunakan konesi membaca adalah: `sum`, `max`, `min`, `get`, `count`, dan lain-lain.

Beberapa method yang menggunakan koneksi menulis adalah: `set`, `truncate`, `create`, `createMany`, `inc`, `dec`, dan lain-lain.