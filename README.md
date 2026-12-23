# AutoEcole Manager

A web app for running a driving school: administrators manage students, instructors and lessons, and students follow their own progress. Group university project in PHP and MySQL.

## Features

**Administrators**
- Manage students, instructors, lessons and user accounts

**Students**
- See upcoming lessons and lesson history
- View statistics: lessons and hours in total, this month and over the last six months
- Browse instructors and update their profile

## Tech stack

PHP (PDO, prepared statements) · MySQL · HTML/CSS

## Run it locally

Requires PHP 8 and MySQL, for example with XAMPP.

1. Clone the repository into your web root (`htdocs` for XAMPP).
2. Check the MySQL user and password in `connector.php` and `setup_database.php`.
3. Create the database and add test data:

```bash
php setup_database.php
php seed_test_data.php
```

4. Open `login.php` in the browser through your local server.

Local test accounts: `admin` / `admin123` and `userdemo` / `user123`.

## Known limitation

Passwords are stored in plain text. This is a learning project and must not be deployed as is; the next step is `password_hash()` and `password_verify()`.
