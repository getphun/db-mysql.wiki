Semua model yang ingin menggunakan fitur `db-mysql` harus extends dari class `Model`. Adalah optional menentukan property `table` jika model tersebut ingin menggunakan tabel yang bukan dari namanya. Di bawah adalah contoh sederhana suatu model ( dan sebagian besar model di aplikasi Phun akan berbentuk seperti di bawah ):

```php
<?php
/**
 * Comments
 */

namespace Module\Model;

class User extends \Model
{
    // optional set nama tabel secara manual
    public $table = 'user';
}
```

Properti `table` adalah optional. Jika tidak didefinisikan, maka model akan menggunakan nama tabel dari nama class. Contohnya class `Module\Model\User` akan menggunakan tabel `user`, sementara model `Module\Model\UserProfile` akan menggunakan tabel `user_profile`, dan model `Module\Model\UserPostChain` akan menggunakan tabel `user_post_chain`.