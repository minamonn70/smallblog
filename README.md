# SmallBlog

SmallBlog is a Laravel blog application where users can register, log in, create posts, view posts, delete their own posts, and like posts. The application uses Laravel, Blade templates, Tailwind CSS, and MySQL.

## Features

- User registration and authentication
- Create and delete posts
- View a paginated post feed and individual posts
- Like and unlike posts
- Simple dashboard and user post profiles
- Email notification to a post author when a post is liked
- Soft deletion support for likes

## Technology stack

- PHP 7.3+ or 8.0+; Laravel 8
- MySQL 8
- Blade and Tailwind CSS
- Laravel Mix and JavaScript
- PHPUnit
- Docker Compose / Laravel Sail

## Prerequisites

Choose one setup:

### Native setup

- PHP 7.3 or newer
- Composer
- Node.js and npm
- MySQL

Enable the PHP extensions required by Laravel and MySQL, including `pdo_mysql`, `mbstring`, `openssl`, `curl`, and `xml`.

### Docker setup

- Docker Desktop
- Docker Compose

The Docker configuration runs Laravel, MySQL, Redis, and Mailhog.

## Native setup on Windows

1. Install dependencies:

   ```powershell
   composer install
   npm install
   ```

2. Create the local environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

   Configure MySQL in `.env`. For example:

   ```dotenv
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=smallblog
   DB_USERNAME=root
   DB_PASSWORD=your-local-database-password
   ```

3. Generate an application key:

   ```powershell
   php artisan key:generate
   ```

4. Create the `smallblog` database in MySQL, then run the migrations:

   ```powershell
   php artisan migrate
   ```

5. Build the frontend assets:

   ```powershell
   npm run dev
   ```

6. Start the application:

   ```powershell
   php artisan serve
   ```

   Open `http://127.0.0.1:8000`.

For automatic frontend rebuilds while developing, run `npm run watch` in a separate terminal.

## Docker setup with Laravel Sail

1. Install PHP dependencies:

   ```powershell
   composer install
   ```

2. Create the environment file and configure Docker database settings:

   ```powershell
   Copy-Item .env.example .env
   ```

   Set these values in `.env` before starting the containers:

   ```dotenv
   APP_URL=http://localhost
   DB_CONNECTION=mysql
   DB_HOST=mysql
   DB_PORT=3306
   DB_DATABASE=smallblog
   DB_USERNAME=root
   DB_PASSWORD=choose-a-local-password
   ```

   `DB_PASSWORD` is used as both the MySQL root password and application database password by `docker-compose.yml`. Keep it local and do not commit the resulting `.env`.

3. Generate the Laravel application key:

   ```powershell
   php artisan key:generate
   ```

4. Build and start the containers:

   ```powershell
   ./vendor/bin/sail up -d
   ```

5. Run migrations and install/build frontend assets inside or outside the containers:

   ```powershell
   ./vendor/bin/sail artisan migrate
   ./vendor/bin/sail npm install
   ./vendor/bin/sail npm run dev
   ```

   Open `http://localhost`. Mailhog is available at `http://localhost:8025`.

Stop the containers with:

```powershell
./vendor/bin/sail down
```

## Mail

The default `.env.example` is configured for Mailhog. In Docker, Mailhog listens on SMTP port `1025` and its web interface is available on port `8025`. For native local development, change `MAIL_HOST` and other mail settings to your mail provider or leave mail disabled as appropriate.

## Tests

Run the PHPUnit test suite:

```powershell
php artisan test
```

Or use PHPUnit directly:

```powershell
./vendor/bin/phpunit
```

## Frontend commands

- `npm run dev` - compile development assets once
- `npm run watch` - rebuild assets when source files change
- `npm run production` - compile optimized production assets

## Environment and credentials

- Never commit `.env`, `.env.backup`, private keys, API credentials, or database passwords.
- `.env` is excluded by `.gitignore`.
- `.env.example` contains placeholders and null values only; add real credentials only in your local `.env`.
- `APP_KEY`, database passwords, mail credentials, AWS credentials, Pusher credentials, and Redis passwords are read through environment variables.
- No private keys or hard-coded third-party credential patterns were found in the tracked project files during a credential scan.

## License

This project is based on the Laravel framework and is distributed under the MIT license. Verify the license requirements for any project-specific additions before publishing.
