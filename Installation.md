## Requirements

You need a good webhosting provider that provides the following :

- php 5.6 or newer (7+ recomended)
- mysql
- composer
- git
- the ability to run cron jobs

All those features together are are hard to find, so people are obliged to use a VPS and setup everything themselves. This is a riskier proposal. I successfully installed everything at alwaysdata.com and your millage may vary at other places. I'd be very interested to list here other laravel friendly hosters.

## Installation

Currently, you need to know how to install a laravel application. This is perfectly standard and documented. You need composer up and running.

### Clone the repository
`$ git clone https://github.com/philippejadin/Mobilizator.git`


### Create and edit the configuration file from the example provided
`$ cp .env.example .env`
`$ editor .env`

You need to set at least your database credentials, site name. Check that your database exists and is reachable with those credentials.

### Download all the packages needed
`$ composer install`

### Generate a key
`$ php artisan key:generate`

### Migrate (create all tables in) the database
`$ php artisan migrate`

### Setup your web server
Then setup your web server to serve the /public directory. This is very important, since you don't want to expose the rest of the directories (for example you DON'T want to expose your .env file!)
 