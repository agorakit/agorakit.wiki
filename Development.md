## Option 1 : Using php's built in server

If you want to start a local server for development :
```
$ php artisan serve
```
The install will be available to localhost:8000

## Option 2 : Simplest installation using Vagrant, for development purposes

To use vagrant, you need to install : [Virtual Box](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](https://www.virtualbox.org/wiki/Downloads).

After in the root of your project :

````bash
$ vagrant up
$ vagrant ssh
$ cd mobilizator
$ composer install
$ php artisan key:generate
$ php artisan migrate
$ php artisan db:seed (if you want the db filled with fake infos)
````

Then you will have access to the project using :

http://192.168.10.12/

#### Modifying your hosts file

You must add the "domains" for your Nginx sites to the hosts file on your machine. The hosts file will redirect requests for your Homestead sites into your Homestead machine. On Mac and Linux, this file is located at /etc/hosts. On Windows, it is located at C:\Windows\System32\drivers\etc\hosts. The lines you add to this file will look like the following:

````
192.168.10.12  loc.participer.toutautrechose.be
192.168.10.12  loc.deelnemen.hardbovenhard.be
````
