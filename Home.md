## Asian Games 2018 Apps Guide v.01

******Instalasi Pertama******
  * Clone Repository

      ```- git clone https://github.com/darilshield/asiangames-api.git```

  * Buat .env file -> (bisa di copy dari 'env.example')
  * Di terminal atau directory repo run :

      ```- composer install```

      ```- php artisan migrate```

  * Route untuk register di disable, untuk pendaftaran user admin untuk pertama kali bisa menggunakan route :

      ```- {url}/createadmin```

  * User admin yang dibuat :

      ```- Email    : admin@asiangames.com```

      ```- Password : admin```