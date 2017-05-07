Ada beberapa method untuk mengupdate data tabel, tapi yang paling sering digunakan adalah `set`. Method `set` menerima dua parameter, yang pertama adalah data row yang ingin diupdate, dan kondisi `$where` yang menentukan baris yang ingin diupdate. Semua method update table menggunakan koneksi `write`. Untuk lebih mengerti tentang cara mengisi nilai `$where`, silahkan lihat [Kondisi Where](Kondisi-Where).

## Update Kolom Dengan set

```php
$new_data = [ 'name' => 'Iqbal' ];
User::set($new_data, 1);
// UPDATE `tbl_user` SET `name` = 'Iqbal' WHERE `id` = 1
```

## Mengurangi Nilai Kolom Dengan dec

```php
// Mengurangi nilai kolom post pada tabel user dengan id 1
User::dec('post', 1);
// UPDATE `user` SET `post` = `post` - 1 WHERE `id` = 1

// Mengurai nilai kolom post sebanyak 5 pada tabel user
// dengan id 1,2, dan 5
User::dec('post', [1,2,5], 5);
// UPDATE `user` SET `post` = `post` - 5 WHERE `id` IN (1, 2, 5)
```

## Menambah Nilai Kolom Dengan inc

```php
// Menambah nilai kolom post pada tabel user dengan id 1
User::inc('post', 1);
// UPDATE `user` SET `post` = `post` + 1 WHERE `id` = 1

// Menambah nilai kolom post sebanyak 5 pada tabel user
// dengan id 1,2, dan 5
User::inc('post', [1,2,5], 5);
// UPDATE `user` SET `post` = `post` + 5 WHERE `id` IN (1, 2, 5)
```