# Stryve - Getting Started
This document will provide guidance on how to configure the Node and PHP environment that runs Stryve. It presumes you already have NodeJS, PHP, MySQL/MariaDB and Composer installed.

# Prerequisites
- [NodeJS](http://nodejs.org/)
- [PHP](http://php.net/) 5.6+ (Required extensions: mysql, mbstring, pdo, xml and tokenizer)
- [MySQL](https://www.mysql.com/downloads/) or [MariaDB](https://mariadb.org/)
- [Composer](https://getcomposer.org/)

**Note:** It is recommended that you fire up a [Laravel Homestead](https://laravel.com/docs/homestead) Vagrant box for local development. However, that is out of the scope of this guide.

# Instructions
### 1. Configure the Database
Setup and configure your MySQL/MariaDB server however you like. Below are the defaults. You can change these defaults from the `.env-example` file that can be found in the root directory of stryve-api-php.
```
HOST=127.0.0.1
PORT=3306
DATABASE=stryve_db
USERNAME=stryve
PASSWORD=password123
```

### 2. Configuring the API
Open a console window (Git Bash, Terminal, etc.)
```bash
$ git clone https://github.com/nicklaw5/stryve-api-php.git
$ cd stryve-api-php
$ composer install
$ cp .env-example .env
$ php artisan key:generate
$ php artisan migrate:refresh --seed
$ php artisan serve --host=0.0.0.0 --port=8181
```
Leave this console window running.

### 3. Configure the Socket Server
Open a new console window
```bash
$ git clone https://github.com/nicklaw5/stryve.git
$ cd stryve
$ npm install
$ npm run prod-server   # or `npm run dev-server` to run in debug mode
```
Leave this console window running.

### 4. Run Web Client
Open a new console window.
```bash
$ cd stryve
$ npm run w-app
```
Leave this console window running and point your browser to http://localhost:8080/.

### 5. (Optional) Run Desktop Client
Open a new console window.
```bash
$ npm install nw -g
$ cd stryve
$ npm run build
$ npm run d-app
```

By now you should have the PHP API install, the Socket.IO server running, and Stryve app up and running in either you browser, or in the desktop app, or both. Please submit any issues here - https://github.com/nicklaw5/stryve/issues.