# PHP Login and Registration Project

A beginner-friendly PHP + MySQL authentication project with:
- User registration and login
- Password hashing using `password_hash()` and verification using `password_verify()`
- Prepared SQL statements (PDO)
- Session-based authentication and logout
- CSRF token validation
- Protected dashboard

## Requirements
- PHP 8.0+ with PDO MySQL and mbstring extensions
- MySQL 5.7+ / MySQL 8+
- Apache (XAMPP, WAMP, LAMP) or PHP's built-in development server

## Setup with XAMPP (Windows)
1. Extract the ZIP into `C:\xampp\htdocs\php-login-registration`.
2. Start Apache and MySQL from XAMPP Control Panel.
3. Open phpMyAdmin at `http://localhost/phpmyadmin`.
4. Import `database.sql`.
5. Open `config.php` and set your MySQL username/password.
6. Visit `http://localhost/php-login-registration/`.

## Setup on Ubuntu (Apache + PHP + MySQL)
Install packages:
```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php php-mysql php-mbstring mysql-server
sudo systemctl enable --now apache2 mysql
```
Copy/extract the project into the web root, for example:
```bash
sudo mkdir -p /var/www/html/php-login-registration
# Copy the extracted project files into this directory.
sudo chown -R www-data:www-data /var/www/html/php-login-registration
```
Create the database:
```bash
sudo mysql < database.sql
```
Edit database credentials in `config.php`. If you use a MySQL account that requires a password, set it in `$pass`.
Then open:
`http://YOUR_SERVER_IP/php-login-registration/`

## Optional local development server
From the project directory:
```bash
php -S 127.0.0.1:8000
```
Open `http://127.0.0.1:8000`.

## Important
- Change the database credentials before deployment.
- Use HTTPS in production.
- Use a dedicated database user with only the required privileges; avoid using MySQL root in production.
- Configure secure session cookie settings and add rate limiting / account recovery before public production use.
