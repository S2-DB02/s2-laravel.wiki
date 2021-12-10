# ![](https://github.com/S2-DB02/s2-laravel/blob/master/public/img/icon64.ico) Laravel Bugreporter Installation Guide 

* [Prerequisites](#prerequisites)
    * [Prerequisite Installations](#prerequisite-installations)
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
- [*PHP*](https://www.php.net/) - 7.1.3 or above
- [*Composer*](https://getcomposer.org/) - 2.1.8 or above
- [*Laravel*](https://laravel.com/docs/5.8/) - 5.8
- **MariaDB/MySQL*() - 10.4.21 or above
- [*Git*](https://git-scm.com/) - latest version

**Make sure to initialize a MariaDB/MySQL server with an empty database using your preferred name. 
We will need this later. 
> If you don't know how to do this, consider familiarizing yourself with [MariaDB](https://mariadb.com/kb/en/getting-installing-and-upgrading-mariadb/) or MySQL first, or take a look at [Xampp](https://www.apachefriends.org/download.html).*

### Prerequisite Installations
The Laravel framework has a few system requirements. 
All of these requirements are satisfied by the Laravel Homestead virtual machine, 
so it's recommended that you use [Homestead](https://laravel.com/docs/5.8/homestead) as your local Laravel development environment.

However, if you are not using Homestead, you will need to make sure your server meets the following requirements:

```
- PHP >= 7.1.3
- BCMath PHP Extension
- Ctype PHP Extension
- JSON PHP Extension
- Mbstring PHP Extension
- OpenSSL PHP Extension
- PDO PHP Extension
- Tokenizer PHP Extension
- XML PHP Extension
```

Laravel utilizes Composer to manage its dependencies. 
So, before using Laravel, make sure you have Composer installed on your machine.
The download button on the [Composer website](https://getcomposer.org/) will tell you step by step how to download and install Composer.
Make sure to have the right version of PHP first, before installing this.

<br />


First, download the Laravel installer using Composer:

```
composer global require laravel/installer
```
Make sure to place composer's system-wide vendor bin directory in your $PATH so the laravel executable can be located by your system. This directory exists in different locations based on your operating system; however, some common locations include:

macOS and GNU / Linux Distributions: `$HOME/.composer/vendor/bin`

Windows: `%USERPROFILE%\AppData\Roaming\Composer\vendor\bin`

Now you are ready to download this project with your Laravel 5.8 installation. Read the full 5.8 Laravel manual [here](https://laravel.com/docs/5.8/#server-requirements).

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
   
    1. Clone the project
    2. Edit the environment file(s)
    3. Host the project on your device
    4. Use fake data with seeders (optional)



1 . Clone this project (preferably the master branch for the most stable experience).
> Make sure that git is installed on your server. Click [here](https://git-scm.com/downloads) for the installation link.

```bash
git clone https://github.com/S2-DB02/s2-laravel
```


2 . Head inside the folder and copy the ".env.example" file. Rename the copied file to ".env"

```bash
cp .env.example .env
```


3 . To get the application working, you'll have to edit some lines in the .env file. 
Click here for more information about [Laravel configuration files](https://laravel.com/docs/5.8/configuration).

 Below are the most common/important values in this project we need to change:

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

<br />

4 . After changing the environmental values, we'll install and/or update our packages using:
```bash
composer install
```
or
```bash
composer update
```
> `composer update` is usually done if packages are already installed and you would like to check for updates.
> There's no need to update if this is your first time installing the packages.

<br />

5 . When everything is installed/updated successfully, we want to initialize the database with a standard admin user:
```bash
php artisan db:seed --class=AdminSeeder
```
> *`php artisan migrate:fresh` wipes any previous data in the database.*

6 . Finally, we can start our webserver. 
```bash
php artisan serve --host=127.0.0.1
```
>*the `--host` is optional, but is nice to use for pointing your webserver outside, instead of only using localhost. With "host" we refer to the IP address where your Laravel application is running.*

### Default Admin credentials
- Email: admin@server.com
- Password: password

<br />

### Using Seeders
> **Notes:**
>
> - Using seeders is basically filling the database with fake data, mainly for testing or development purposes. This means it is optional to use and not recommended if you plan to set up the project for a production environment.
>   
>   
To use Seeders, use the following command before starting the application:
```bash
php artisan migrate:fresh --seed
```

This command will fill the database with random users, tickets and a couple of comments.


## Scripted Installation

[COMING SOON]


## Upcoming Installation Methods
* [As a Docker Container](docker-installation.md)
* < more coming soon >

## Further information
* The [S2-Webextension](https://github.com/S2-DB02/s2-webextension).