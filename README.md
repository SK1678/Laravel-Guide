<div align="center">

# 🚀 Laravel + Blade Project

**A modern web application built with Laravel and Blade templating.**

Laravel is the PHP framework for web artisans. Blade is its built-in templating engine for writing clean, reusable HTML views.

[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat-square&logo=php&logoColor=white)](https://php.net)
[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=flat-square&logo=laravel&logoColor=white)](https://laravel.com)
[![Composer](https://img.shields.io/badge/Composer-2.x-885630?style=flat-square&logo=composer&logoColor=white)](https://getcomposer.org)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org)

</div>

---

## 📋 Table of Contents

- [What is Laravel?](#-what-is-laravel)
- [What is Blade?](#-what-is-blade)
- [Requirements](#-requirements)
- [Installing Required Tools](#-installing-required-tools)
- [Creating a New Laravel Project](#-creating-a-new-laravel-project)
- [Setting Up Blade](#-setting-up-blade)
- [Environment Configuration](#-environment-configuration)
- [Database Setup](#-database-setup)
- [Running the App](#-running-the-app)
- [Daily Development Commands](#-daily-development-commands)
- [Code Generation (make commands)](#-code-generation-make-commands)
- [Testing](#-testing)
- [Queue & Jobs](#-queue--jobs)
- [Maintenance & Production](#-maintenance--production)
- [Troubleshooting](#-troubleshooting)
- [Key Folders Reference](#-key-folders-reference)
- [Useful Resources](#-useful-resources)

---

## 💡 What is Laravel?

Laravel is a PHP web framework that gives your project a clean, organised structure for building websites and web APIs. Think of it as a professional toolkit — it handles the hard, repetitive stuff (database connections, routing, user authentication, file uploads, sending emails) so you can focus on building actual features.

**Without Laravel:** You write everything from scratch — routing, DB connections, security, validation...

**With Laravel:** All of that is ready to go. You just build your app.

---

## 🎨 What is Blade?

Blade is Laravel's built-in **templating engine** — the system you use to write your HTML pages. Instead of mixing raw PHP with HTML (which gets messy fast), Blade gives you a clean, readable syntax.

**Plain PHP HTML (messy):**
```php
<?php if ($user->isAdmin()): ?>
  <p>Welcome, Admin!</p>
<?php endif; ?>
```

**Blade (clean):**
```blade
@if ($user->isAdmin())
  <p>Welcome, Admin!</p>
@endif
```

Blade also lets you create **reusable layouts** — write your header and footer once, and every page uses them automatically. No copy-pasting.

> 📝 Blade is **already included** with Laravel — you do not need to install it separately.

---

## ✅ Requirements

Before you begin, make sure your machine has the following. Each row tells you how to check.

| Tool | Minimum Version | What it does | How to check |
|------|----------------|--------------|--------------|
| **PHP** | 8.2+ | Runs Laravel on your machine | `php --version` |
| **Composer** | 2.x | PHP package manager (like npm for PHP) | `composer --version` |
| **Node.js** | 18+ | Needed for Vite (compiles CSS/JS) | `node --version` |
| **npm** | 9+ | Comes with Node.js, manages frontend packages | `npm --version` |
| **MySQL** | 8+ | Database — stores your app's data | — |
| **Git** | Any | Version control — for cloning repos | `git --version` |

If any of these return "command not found", follow the installation steps below.

---

## 🔧 Installing Required Tools

Complete this section **once** on a new machine. Skip any tool you already have.

### Install PHP

**Windows:**

Download PHP from the official Windows builds site:
```
https://windows.php.net/download/
```
> 📝 Download the **Thread Safe** ZIP for your system (x64 is most common). Extract it to `C:\php`, then add `C:\php` to your system's `PATH` environment variable. Restart your terminal and run `php --version` to confirm.

**macOS (using Homebrew):**
```bash
brew install php
```

**Ubuntu / Debian Linux:**
```bash
sudo apt update
sudo apt install php8.2 php8.2-cli php8.2-mbstring php8.2-xml php8.2-curl php8.2-zip php8.2-mysql -y
```

> 📝 Laravel requires several PHP extensions. The command above installs the most common ones. If you later get an "Extension not found" error, install the missing extension the same way (e.g. `sudo apt install php8.2-bcmath`).

---

### Install Composer

Composer is PHP's package manager — you need it to install Laravel and all its dependencies.

**macOS / Linux:**
```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

**Windows:**

Download and run the installer from:
```
https://getcomposer.org/Composer-Setup.exe
```

> 📝 The Windows installer adds Composer to your PATH automatically. After installing, open a **new** terminal window and run `composer --version` to confirm it works.

---

### Install Node.js and npm

Node.js is needed to run Vite, which compiles your CSS and JavaScript for Blade templates.

Download the **LTS** version from:
```
https://nodejs.org
```

> 📝 The installer includes npm automatically. After installing, run `node --version` and `npm --version` to confirm both work.

**macOS (Homebrew):**
```bash
brew install node
```

**Ubuntu / Debian:**
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

---

### Install MySQL

**Windows / macOS:**

Download MySQL Community Server from:
```
https://dev.mysql.com/downloads/mysql/
```

**Ubuntu / Debian:**
```bash
sudo apt install mysql-server -y
sudo mysql_secure_installation
```

> 📝 After installation, log in with `mysql -u root -p` to confirm it works. You will create a database for your Laravel project in a later step.

---

### (Optional) Install the Laravel Installer

This gives you a shorter `laravel new` command as an alternative to `composer create-project`.

```bash
composer global require laravel/installer
```

> 📝 After running this, make sure Composer's global bin directory is in your PATH. On Linux/macOS, add this line to your `~/.bashrc` or `~/.zshrc`:
> ```bash
> export PATH="$HOME/.composer/vendor/bin:$PATH"
> ```
> Then run `source ~/.bashrc` (or restart your terminal). On Windows, Composer's global bin is usually already in PATH after installation.

---

## 🛠️ Creating a New Laravel Project

### Option A — Using Composer (recommended, always works)

```bash
composer create-project laravel/laravel your-project-name
```

> 📝 This single command does everything: downloads the Laravel skeleton, installs all PHP dependencies, creates your `.env` file, and generates your app encryption key. Replace `your-project-name` with whatever you want your folder to be called (e.g. `my-blog`, `shop`, `portfolio`).

---

### Option B — Using the Laravel Installer (shorter)

```bash
laravel new your-project-name
```

> 📝 Same result as Option A, just a shorter command. It will ask you a few interactive questions (starter kit, testing framework, database type). Press **Enter** to accept the defaults if you are unsure.

---

### Option C — Install into the current folder

```bash
composer create-project laravel/laravel .
```

> 📝 The `.` (dot) means "install right here" — no subfolder is created. Use this when you have already created and navigated into your project folder.

---

### Enter your project folder

```bash
cd your-project-name
```

> 📝 All `php artisan` commands must be run from **inside** your project folder. If you get "artisan not found", you are probably in the wrong directory.

---

### Install PHP dependencies (only when cloning an existing project)

```bash
composer install
```

> 📝 The `vendor/` folder is never committed to Git, so Composer must recreate it when you clone a repo. When you use `create-project`, this step runs automatically — you can skip it.

---

### Install frontend dependencies

```bash
npm install
```

> 📝 Reads `package.json` and downloads all frontend packages (Vite, Tailwind, etc.) into `node_modules/`. Required for Vite to compile your Blade template assets. Run this on every fresh clone.

---

## 🎨 Setting Up Blade

Blade comes pre-installed with Laravel — there is nothing extra to install. Here is how to set it up correctly for a new project.

### Understanding where Blade files live

All Blade templates live in the `resources/views/` folder and use the `.blade.php` file extension.

```
resources/
└── views/
    ├── layouts/
    │   └── app.blade.php       ← master layout (header, nav, footer)
    ├── components/
    │   └── alert.blade.php     ← reusable UI pieces
    ├── posts/
    │   ├── index.blade.php     ← list all posts
    │   └── show.blade.php      ← show one post
    └── welcome.blade.php       ← the default homepage
```

---

### Step 1 — Create a master layout file

A layout is your "master template" — the outer HTML shell (doctype, head, nav, footer) that every page on your site shares. Create this file at `resources/views/layouts/app.blade.php`:

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title', 'My Laravel App')</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body>

    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
    </nav>

    <main>
        @yield('content')
    </main>

    <footer>
        <p>&copy; {{ date('Y') }} My App. All rights reserved.</p>
    </footer>

</body>
</html>
```

> 📝 `@yield('content')` is a placeholder slot — it says "put each page's unique content here". `@vite(...)` tells Blade to load your compiled CSS and JS files. `{{ date('Y') }}` prints the current year dynamically.

---

### Step 2 — Create a page view that uses the layout

Create `resources/views/home.blade.php`:

```blade
@extends('layouts.app')

@section('title', 'Home — My App')

@section('content')
    <h1>Welcome, {{ $name }}!</h1>
    <p>This is the home page. You are viewing a Blade template.</p>

    @if ($showMessage)
        <p class="notice">You have a special message today!</p>
    @endif
@endsection
```

> 📝
> - `@extends('layouts.app')` — "use the app layout as my outer shell"
> - `@section('content')` — fills the `@yield('content')` slot in the layout
> - `{{ $name }}` — safely prints a variable. Blade automatically escapes HTML to prevent XSS attacks
> - `@if / @endif` — conditionally show content based on data passed from your controller

---

### Step 3 — Create a route that returns your view

Open `routes/web.php` and add:

```php
<?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('home', [
        'name'        => 'World',
        'showMessage' => true,
    ]);
});
```

> 📝 `view('home', [...])` renders `resources/views/home.blade.php` and passes the array as variables available inside the template. The key `'name'` becomes `$name` in Blade.

---

### Step 4 — Create a reusable Blade component

Components are small, self-contained pieces of UI (buttons, alerts, cards, modals) that you can drop into any page. Create `resources/views/components/alert.blade.php`:

```blade
<div class="alert alert-{{ $type ?? 'info' }}">
    <strong>{{ $title ?? '' }}</strong>
    {{ $slot }}
</div>
```

Use it in any Blade template:

```blade
<x-alert type="success" title="Done!">
    Your changes have been saved successfully.
</x-alert>

<x-alert type="danger">
    Something went wrong. Please try again.
</x-alert>
```

> 📝
> - `$slot` — the content you put between the component's opening and closing tags
> - `$type ?? 'info'` — use the `type` attribute if given, otherwise default to `'info'`
> - `x-alert` — the `x-` prefix tells Blade this is a component. The name maps to `components/alert.blade.php`

---

### Step 5 — Create a class-based component (for more logic)

When a component needs PHP logic (not just HTML), generate it with Artisan:

```bash
php artisan make:component Alert
```

> 📝 This creates two files:
> - `app/View/Components/Alert.php` — the PHP class (for logic, props, computed values)
> - `resources/views/components/alert.blade.php` — the template

The PHP class looks like:

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class Alert extends Component
{
    public function __construct(
        public string $type = 'info',
        public string $title = '',
    ) {}

    public function render()
    {
        return view('components.alert');
    }
}
```

---

### Step 6 — Blade syntax quick reference

| Syntax | What it does |
|--------|--------------|
| `{{ $variable }}` | Print a variable safely (HTML escaped) |
| `{!! $html !!}` | Print raw HTML — use carefully, not escaped |
| `@if (...) / @elseif / @else / @endif` | Conditional blocks |
| `@foreach ($items as $item) / @endforeach` | Loop over a list |
| `@forelse ($items as $item) / @empty / @endforelse` | Loop with a fallback when the list is empty |
| `@for ($i = 0; $i < 10; $i++) / @endfor` | Classic for loop |
| `@while (...) / @endwhile` | While loop |
| `@extends('layout')` | Inherit a layout template |
| `@section('name') / @endsection` | Define a named content block |
| `@yield('name')` | Output a named content block |
| `@include('partial')` | Embed another Blade file inline |
| `<x-component-name />` | Use a Blade component |
| `@csrf` | Hidden CSRF token field — required in every form |
| `@method('PUT')` | Spoof HTTP method in forms (for PUT, PATCH, DELETE) |
| `@auth / @endauth` | Show content only to logged-in users |
| `@guest / @endguest` | Show content only to guests (not logged in) |
| `@php ... @endphp` | Run a PHP block inside Blade |
| `{{-- comment --}}` | Blade comment — not sent to the browser |

---

### Step 7 — Set up Vite for CSS and JavaScript

Vite is the tool that compiles your CSS and JavaScript and injects them into Blade via the `@vite()` directive.

Check that `vite.config.js` in your project root looks like this (it should by default):

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
    ],
});
```

> 📝 `refresh: true` enables automatic browser refresh when you save a Blade file. The `input` array tells Vite which files are your entry points — your CSS and JavaScript start here.

Start the Vite dev server (keep this running while you develop):

```bash
npm run dev
```

---

### (Optional) Add Tailwind CSS to Blade

Tailwind is a utility-first CSS framework that pairs perfectly with Blade. Install it with:

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Update `tailwind.config.js` to scan your Blade files:

```js
export default {
    content: [
        './resources/**/*.blade.php',
        './resources/**/*.js',
    ],
    theme: {
        extend: {},
    },
    plugins: [],
}
```

Add the Tailwind directives to `resources/css/app.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Run `npm run dev` and you can now use Tailwind utility classes directly in any Blade file:

```blade
<h1 class="text-3xl font-bold text-blue-600">Hello World</h1>
<button class="px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600">
    Save
</button>
```

> 📝 Tailwind scans your Blade files and generates only the CSS classes you actually use — so your final stylesheet stays small even though Tailwind has thousands of utilities.

---

## ⚙️ Environment Configuration

The `.env` file stores all your app's settings — database credentials, API keys, mail config, etc. It is never committed to Git.

Open `.env` in any text editor and update these values:

```env
# ─── Application ────────────────────────────────────────
APP_NAME=YourAppName
APP_ENV=local              # local | staging | production
APP_DEBUG=true             # ⚠️  Always set to false in production!
APP_URL=http://localhost

# ─── Database ───────────────────────────────────────────
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name    # ← create this in MySQL first
DB_USERNAME=root
DB_PASSWORD=your_password

# ─── Mail (sending emails) ──────────────────────────────
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

# ─── Cache & Session ────────────────────────────────────
CACHE_STORE=database
SESSION_DRIVER=database
QUEUE_CONNECTION=database
```

> ⚠️ **Never commit your real `.env` file to Git.** It contains passwords and secret keys. The `.gitignore` file already excludes it — never remove that entry. Commit `.env.example` instead (it has the same keys but no real values).

After editing `.env`, always clear the config cache:

```bash
php artisan config:clear
```

---

## 🗄️ Database Setup

### Step 1 — Create the database

Log into MySQL and create a new database:

```sql
CREATE DATABASE your_database_name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Or use a GUI tool like **TablePlus**, **DBeaver**, or **phpMyAdmin**.

> 📝 The database name must exactly match the `DB_DATABASE` value in your `.env` file.

---

### Step 2 — Run migrations

```bash
php artisan migrate
```

> 📝 Migrations are version-controlled blueprints for your database tables. This command reads every file in `database/migrations/` and creates the corresponding tables. Run this every time you pull new code that includes new migration files.

---

### Wipe and rebuild (development only)

```bash
php artisan migrate:fresh --seed
```

> 📝 ⚠️ **Deletes all data!** Drops every table, re-runs all migrations, then seeds the database with sample data. Only use during development when you want a completely clean slate.

---

### Add sample data only (no wipe)

```bash
php artisan db:seed
```

> 📝 Runs your seeder classes to insert dummy rows. Does **not** change your table structure.

---

### Check migration status

```bash
php artisan migrate:status
```

> 📝 Lists every migration file and whether it has been run (`Yes`) or is still pending (`No`). First place to check when your database seems out of sync.

---

### Roll back the last migration

```bash
php artisan migrate:rollback
```

> 📝 Undoes the most recent batch of migrations. Fix the migration file, then run `php artisan migrate` again.

---

## ▶️ Running the App

### Start the Laravel development server

```bash
php artisan serve
```

> 📝 Starts a built-in web server at **http://127.0.0.1:8000**. Keep this terminal open while developing. Press `Ctrl+C` to stop.

### Start the Vite asset compiler (in a separate terminal)

```bash
npm run dev
```

> 📝 Watches `resources/css/` and `resources/js/` for changes and recompiles them instantly. Also enables browser hot-reload when you edit Blade files. Run this in a **second terminal** alongside `php artisan serve`.

### Build assets for production

```bash
npm run build
```

> 📝 Compiles and minifies all assets for production. Run this before deploying. Never use `npm run dev` on a live server.

---

## 🧰 Daily Development Commands

Commands you will use every day while building features.

### View all registered routes

```bash
php artisan route:list
```

> 📝 Prints a table of every URL your app responds to — HTTP method, route name, middleware, and the controller/closure that handles it. First thing to check when a page returns 404.

### Open the interactive console (Tinker)

```bash
php artisan tinker
```

> 📝 A live PHP shell connected to your entire application. Use it to query the database, test functions, or create records without touching any files. Type `exit` to quit.

```php
# Fetch all users
App\Models\User::all();

# Create a record
App\Models\Post::create(['title' => 'Hello', 'body' => 'World', 'user_id' => 1]);

# Find a specific record
App\Models\Post::find(1);

# Count records
App\Models\Post::count();
```

### Clear all caches at once

```bash
php artisan optimize:clear
```

> 📝 Clears config, route, view, and application cache in one command. Run this whenever things behave unexpectedly, especially after editing `.env`.

### Clear only compiled Blade views

```bash
php artisan view:clear
```

> 📝 Deletes all pre-compiled Blade templates. Run this if your view changes are not showing up after saving.

---

## 🏗️ Code Generation (make commands)

Laravel generates boilerplate files for you — you do not have to write them from scratch.

### Create a Model + Migration together

```bash
php artisan make:model Post -m
```

> 📝 The most-used command when adding a new feature. Creates `app/Models/Post.php` and a blank migration file. The `-m` flag means "also create a migration". You then open the migration file and define your table columns.

### Create a Controller

```bash
php artisan make:controller PostController
```

> 📝 Creates `app/Http/Controllers/PostController.php`. Controllers receive requests from routes, run logic (query DB, validate input), and return a Blade view or response.

Full resource controller (creates all 7 CRUD methods automatically):

```bash
php artisan make:controller PostController --resource
```

### Create a Blade View

```bash
php artisan make:view posts.index
```

> 📝 Creates `resources/views/posts/index.blade.php`. Dot notation maps to subfolders. *(Available in Laravel 10.23+)*

### Create a Blade Component

```bash
php artisan make:component Alert
```

> 📝 Creates `app/View/Components/Alert.php` and `resources/views/components/alert.blade.php`. Use in any template with `<x-alert />`.

### Create a Migration (standalone)

```bash
php artisan make:migration add_status_to_posts_table
```

> 📝 Use a descriptive name. Convention: `create_X_table` for new tables, `add_Y_to_X_table` for new columns.

### Create a Seeder

```bash
php artisan make:seeder PostSeeder
```

> 📝 Creates `database/seeders/PostSeeder.php`. Write code here to insert test data. Run with `php artisan db:seed --class=PostSeeder`.

### Create a Form Request (validation)

```bash
php artisan make:request StorePostRequest
```

> 📝 A dedicated class for validation rules. Keeps controllers lean. Lives in `app/Http/Requests/`.

### Create Middleware

```bash
php artisan make:middleware EnsureUserIsActive
```

> 📝 Runs logic before/after each request. Common uses: auth checks, logging, permission gates.

### Create a Job (for queues)

```bash
php artisan make:job SendWelcomeEmail
```

> 📝 A class for background processing. Ideal for slow tasks: sending emails, generating PDFs, resizing images.

---

## 🧪 Testing

### Run all tests

```bash
php artisan test
```

> 📝 Runs your entire test suite using PHPUnit. Green = passing, red = failing. Always run before pushing code or deploying.

### Run a specific test class

```bash
php artisan test --filter=PostTest
```

> 📝 Only runs tests inside the `PostTest` class. Faster when you are working on one feature.

### Run with code coverage

```bash
php artisan test --coverage
```

> 📝 Shows what percentage of your code is covered by tests. Requires the Xdebug or PCOV PHP extension.

---

## 📬 Queue & Jobs

Queues let slow tasks run in the background so users do not have to wait.

### Start the queue worker

```bash
php artisan queue:work
```

> 📝 Processes jobs from the queue one by one. Keep this running in production using **Supervisor** or **Laravel Horizon**. Press `Ctrl+C` to stop.

### List failed jobs

```bash
php artisan queue:failed
```

### Retry all failed jobs

```bash
php artisan queue:retry all
```

### Delete all failed jobs

```bash
php artisan queue:flush
```

---

## 🔧 Maintenance & Production

### Cache everything for speed

```bash
php artisan optimize
```

> 📝 Caches config, routes, and Blade views in one command. Run on every production deployment for a significant speed boost.

### Clear all caches

```bash
php artisan optimize:clear
```

> 📝 The opposite of `optimize`. Use this when new deployments are not taking effect.

### Put the app into maintenance mode

```bash
php artisan down
```

> 📝 Shows a "503 Be right back" page to all visitors. Use before running risky migrations or deployments.

With a secret bypass URL (you can still browse the site):

```bash
php artisan down --secret="my-secret-token"
```

> Visit `http://your-app.com/my-secret-token` to bypass the maintenance page.

### Bring the app back online

```bash
php artisan up
```

### Cache routes (production only)

```bash
php artisan route:cache
```

> 📝 Compiles routes into one fast cached file. After running this, new routes will not appear until you run `php artisan route:clear`.

### Cache Blade views (production only)

```bash
php artisan view:cache
```

> 📝 Pre-compiles all Blade templates. Run during every deployment.

---

## 🚀 Deployment Checklist

Run these commands every time you deploy to a production server:

```bash
# 1. Enable maintenance mode
php artisan down

# 2. Pull latest code
git pull origin main

# 3. Update PHP packages (no dev dependencies in production)
composer install --no-dev --optimize-autoloader

# 4. Install and compile frontend assets
npm ci
npm run build

# 5. Run any new database migrations
php artisan migrate --force

# 6. Cache config, routes, and views
php artisan optimize

# 7. Restart queue workers so they load new code
php artisan queue:restart

# 8. Create storage symlink (first deploy only)
php artisan storage:link

# 9. Bring the app back online
php artisan up
```

---

## 🩺 Troubleshooting

| Problem | Solution | Command |
|---------|----------|---------|
| Code changes not showing | Clear all caches | `php artisan optimize:clear` |
| Blade template not updating | Clear compiled views | `php artisan view:clear` |
| Route returning 404 | Check the route list | `php artisan route:list` |
| `.env` changes not working | Clear config cache | `php artisan config:clear` |
| Blank white page | Read the error log | `tail -f storage/logs/laravel.log` |
| Permission denied errors | Fix folder permissions | `chmod -R 775 storage bootstrap/cache` |
| Database not connecting | Verify `.env` DB values, clear config | `php artisan config:clear` |
| Vite assets not loading | Make sure `npm run dev` is running | `npm run dev` |
| `@vite()` error in Blade | Check input paths in `vite.config.js` | — |
| Component not found | Check the file name matches `<x-name>` | — |

### Read the error log live

```bash
tail -f storage/logs/laravel.log
```

> 📝 Streams the Laravel error log as new entries are written. This is always the **first place to look** when something breaks. The error will tell you exactly what went wrong and which file caused it.

---

## 📁 Key Folders Reference

```
your-project/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/        ← Handle requests, call models, return views
│   │   ├── Middleware/         ← Run logic before/after each request
│   │   └── Requests/           ← Form validation rules
│   ├── Models/                 ← Eloquent classes — one per database table
│   └── View/
│       └── Components/         ← PHP classes powering Blade components (<x-...>)
│
├── config/                     ← All configuration files (database, mail, cache...)
│
├── database/
│   ├── migrations/             ← Database table blueprints (version control for DB)
│   ├── seeders/                ← Insert sample/test data into the database
│   └── factories/              ← Generate realistic fake data for testing
│
├── public/                     ← ⚠️  Web root — point your web server HERE
│   └── build/                  ← Compiled Vite assets (auto-generated, never edit)
│
├── resources/
│   ├── css/
│   │   └── app.css             ← Your main stylesheet entry point
│   ├── js/
│   │   └── app.js              ← Your main JavaScript entry point
│   └── views/                  ← All Blade templates (.blade.php files)
│       ├── layouts/            ← Master layout templates (shared header/footer)
│       ├── components/         ← Reusable Blade UI components
│       └── [feature]/          ← Page views organised by feature
│
├── routes/
│   ├── web.php                 ← Routes that return HTML / Blade views
│   └── api.php                 ← Routes that return JSON (REST APIs)
│
├── storage/
│   └── logs/laravel.log        ← ⚠️  Read this when something breaks
│
├── tests/                      ← Automated tests (PHPUnit / Pest)
│
├── .env                        ← ⚠️  Secrets & settings — NEVER commit to Git
├── .env.example                ← Safe template of .env — commit this one
├── artisan                     ← CLI entry point for all php artisan commands
├── composer.json               ← PHP dependency list
├── package.json                ← JavaScript/npm dependency list
└── vite.config.js              ← Asset bundler configuration
```

---

## 📚 Useful Resources

| Resource | Link |
|----------|------|
| 📖 Official Laravel Documentation | https://laravel.com/docs |
| 🎨 Blade Templates Documentation | https://laravel.com/docs/blade |
| 🌊 Tailwind CSS Documentation | https://tailwindcss.com/docs |
| ⚡ Vite Documentation | https://vitejs.dev |
| 🎓 Laracasts (free video tutorials) | https://laracasts.com |
| 💬 Laravel Discord Community | https://discord.gg/laravel |
| 🐛 Laravel GitHub Issues | https://github.com/laravel/laravel/issues |

---

<div align="center">

Made with ❤️ using [Laravel](https://laravel.com) & [Blade](https://laravel.com/docs/blade)

</div>
