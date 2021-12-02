# Laravel Bugreporter Installation Guide

* [Prerequisites](#prerequisites)
* [Installation methods](#installation-methods)
    * [Manual Installation](#automatic-installation)
         * [Using Seeders](#using-seeders)
    * [Scripted Installation](#scripted-installation)
* [Upcoming Installation Methods](#upcoming-installation-methods)
* [Further information](#further-information)


The following is an overview of the different installation methods available. All of these methods equally result
in a system configured to run the Bugreporter.

## Prerequisites
This project runs on some specific software versions. Below a list of all:
- [*PHP*](https://www.php.net/) - 7.4.13 
- [*Composer*](https://getcomposer.org/) - at least version 2.1.8
- **MariaDB/MySQL*() - 10.4.21 or above

**Make sure to initialize a MariaDB/MySQL server with an empty DataBase using your preferred name. We will need this later. If you don't know how to do this, consider familiarizing with [MariaDB](https://mariadb.com/kb/en/getting-installing-and-upgrading-mariadb/) or MySQL first, or take a look at [Xampp](https://www.apachefriends.org/download.html).*
## Installation methods

> **Notes:**
>
> - At this moment, there is is one way of installing this application, and that is by running it as a Laravel webserver, installing it manually.


| Installation method                                  | Description                                                                             |
|------------------------------------------------------|-----------------------------------------------------------------------------------------|
| [Manual](#manual-installation)                       |Follow a number of steps required to install the Laravel application as a webservice.    |                                      | [Scripted](#scripted-installation)                   |An auto script (COMING SOON).                                                            |


## Manual Installation
Manual installation instructions are currently only available for a Laravel Webserver and document how to:
```   
    1. Clone the project, edit the environment file(s)
    2. Host the project on your device
    3. Use fake data with seeders (optional)

```

1 . Clone this project (preferably the master branch for the most stable experience)

```bash
git clone https://github.com/S2-DB02/s2-laravel
```


2 . Copy the ".env.example" file and rename it to ".env"

```bash
cp .env.example .env
```


3 . To get the application working, we have to edit some lines in the .env file. Click here for the official [Laravel DotEnv docs](https://laravel.com/docs/8.x/configuration#environment-configuration).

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


> - `APP_DEBUG` = used to limit the amount of error details your application displays through the browser. It should not be confused with controlling the logging in a log file.
>  - `BASE_API_URL` = used for as the response link for the API. This corresponds with the url from the [S2-Webextension](https://github.com/S2-DB02/s2-webextension)'s config.json. This can be an IP or a url.
> -   ` DB_CONNECTION` = is the type of Database
> - `DB_HOST` = the address of your db, e.g. 127.0.0.1
> - `DB_PORT` = what port your db is hosted on. (MySQL usually uses 3306)
> - `DB_DATABASE` = the databasename we previously created
> - `DB_USERNAME` = usually root
> - `DB_PASSWORD` = You should know your own password


4 . After changing the environmental values, we'll install and/or update our packages using:
```bash
composer install // composer update
```

5 . When everything is installed/updated successfully, we want to initialize the database with empty rows:
```bash
php artisan migrate
```
> *`migrate:fresh` wipes any previous data in the database.*

6 . Finally, we can start our webserver. 
```bash
php artisan serve --host=127.0.0.1
```
>*the `--host` is optional, but is nice to use for pointing your webserver outside, instead of only using localhost.*

### Using Seeders
> **Notes:**
>
> - Using seeders is basically filling the database with fake data, mainly for testing production environments. This means it is optional to use and not recommended if you plan to set the project in production.
>   
>   
To use Seeders, use the following command before starting the applcation:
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