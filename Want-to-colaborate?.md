You are free to do so, just send a pull request if you want to improve something. (Hint: [take a look at the open issues](https://github.com/unreal4u/telegram-api/issues)!) Try to respect the PSR-2 styling guide (or PSR-12 whenever it comes out). 

Instructions

* Clone this repo (or your fork)

* Execute: 
```bash
vagrant up # Might take a while :)
vagrant ssh
cd /var/www/default/
composer install -o
```

* To unit test:
```bash
vagrant ssh
cd /var/www/default/
vendor/bin/phpunit
```

* To unit test with code coverage:
```bash
vagrant ssh
cd /var/www/default/
./execute-tests.sh
```

* That's all folks!