# ![](https://github.com/S2-DB02/s2-laravel/blob/master/public/img/icon64.ico) Laravel Bugreporter Installation Guide 

* [Prerequisites](#prerequisites)
* [Installation methods](#installation-methods)
    * [Manual Installation](#automatic-installation)
         * [Default Admin Credentials](#default-admin-credentials)
         * [Using Seeders](#using-seeders)
    * [Scripted Installation](#scripted-installation)
* [Upcoming Installation Methods](#upcoming-installation-methods)
* [Further information](#further-information)


The following is an overview of the different installation methods available. Each of these methods should result
in a system configured to run the Bugreporter.

## Prerequisites
This project runs on some specific software versions. The following software packages are required:
- [*PHP*](https://www.php.net/) - 7.4.13 
- [*Composer*](https://getcomposer.org/) - 2.1.8 or above
- **MariaDB/MySQL*() - 10.4.21 or above

**Make sure to initialize a MariaDB/MySQL server with an empty database using your preferred name. We will need this later. If you don't know how to do this, consider familiarizing yourself with [MariaDB](https://mariadb.com/kb/en/getting-installing-and-upgrading-mariadb/) or MySQL first, or take a look at [Xampp](https://www.apachefriends.org/download.html).*

## Installation methods

> **Notes:**
>
> - At this moment, there is only one way of installing this application. That is by installing it manually and running it as a Laravel webserver.


| Installation method                                  | Description                                                                           |
|------------------------------------------------------|---------------------------------------------------------------------------------------|
| [Manual](#manual-installation)                       | Follow a number of steps required to install the Laravel application as a webservice. |
| [Scripted](#scripted-installation)                   | An auto script (COMING SOON).                                                         |


## Manual Installation
Manual installation instructions are currently only available for a Laravel Webserver and document how to:
```   
    1. Clone the project
    2. Edit the environment file(s)
    3. Host the project on your device
    4. Use fake data with seeders (optional)
```

1 . Clone this project (preferably the master branch for the most stable experience)

```bash
git clone https://github.com/S2-DB02/s2-laravel
```


2 . Copy the ".env.example" file and rename it to ".env"

```bash
cp .env.example .env
```


3 . To get the application working, you'll have to edit some lines in the .env file. Click here for the official [Laravel DotEnv docs](https://laravel.com/docs/8.x/configuration#environment-configuration).

 Below are the most common/important ones in this project:

```env
APP_DEBUG=true
BASE_API_URL=https://yourserver.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=

```


> - `APP_DEBUG` = used to limit the amount of error details your application displays through the browser. It should not be confused with toggling logging to a log file.
>  - `BASE_API_URL` = used as the response link for the API. This corresponds with the url from the [S2-Webextension](https://github.com/S2-DB02/s2-webextension)'s config.json. This can be an IP or a url.
> -   ` DB_CONNECTION` = is the type of database
> - `DB_HOST` = the address of your db, e.g. 127.0.0.1
> - `DB_PORT` = what port your db is hosted on. (MySQL usually uses 3306)
> - `DB_DATABASE` = the database name we previously created
> - `DB_USERNAME` = usually root
> - `DB_PASSWORD` = You should know your own password


4 . After changing the environmental values, we'll install and/or update our packages using:
```bash
composer install
```
or
```bash
composer update
```

5 . When everything is installed/updated successfully, we want to initialize the database with a standard admin user:
```bash
php artisan db:seed --class=AdminSeeder
```
> *`php artisan migrate:fresh` wipes any previous data in the database.*

6 . Finally, we can start our webserver. 
```bash
php artisan serve --host=127.0.0.1
```
>*the `--host` is optional, but is nice to use for pointing your webserver outside, instead of only using localhost.*

### Default Admin credentials
- Email: admin@server.com
- Password: password

<br />

### Using Seeders
> **Notes:**
>
> - Using seeders is basically filling the database with fake data, mainly for testing or development environments. This means it is optional to use and not recommended if you plan to set up the project for a production environment.
>   
>   
To use Seeders, use the following command before starting the application:
```bash
php artisan migrate:fresh --seed
```


## Scripted Installation

[COMING SOON]


## Upcoming Installation Methods
* [As a Docker Container](docker-installation.md)
* < more coming soon >

## Further information
* The [S2-Webextension](https://github.com/S2-DB02/s2-webextension).