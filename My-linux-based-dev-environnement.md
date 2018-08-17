Notes more to myself but in case it is useful for someone else. I use latest linux mint, the atom editor and the standard lamp stack.


## Setup lamp on linux mint (currently 19)
```
sudo apt-get install lamp-server^
sudo apt install git
sudo apt install php-mbstring
sudo apt install php-curl
sudo apt install php-dom
curl -sS https://getcomposer.org/installer | php 
sudo mv composer.phar /usr/local/bin/composer 
sudo chmod +x /usr/local/bin/composer
```