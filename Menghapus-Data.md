Data row bisa dihapus dari tabel dengan perintah `remove`. Method ini menerima satu parameter yaitu `$where` untuk selector baris yang ingin dihapus. Method ini menggunakan koneksi `write`.

```php

// menghapus baris dengan tabel id 2
User::remove(2);

// menghapus baris dengan post lebih besar dari 10
User::remove('post > 10');

// menghapus baris dengan id 1,3,4 dan 5
User::remove([1,3,4,5]);
```

Lihat [Kondisi Where](Kondisi-Where) untuk mengerti lebih jelas tentang cara mengisi nilai `$where`.