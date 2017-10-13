I try to keep the master branch always in a good, safe, and working condition (this is called a "rolling release" model).
That means that tests passes and that you get the latest features

You can at anytime do this to update your install :

```
$ php artisan down
$ git pull
$ composer install
$ php artisan migrate
$ php artisan up
```

If you don't know how all this works, don't setup a production server around this tool without first digging laravel docs.

Note that you need to remove bootstrap/cache/compiled.php if updating from an older (laravel 5.2 based) release.