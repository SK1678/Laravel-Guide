### 🚀 1. Start Laravel Development Server
```bash
php artisan serve
```
👉 Runs project at: http://127.0.0.1:8000

#### Custom port:
```bash
php artisan serve --port=8080
```
### 📦 2. Install Dependencies
composer install

Update packages:

composer update
🔑 3. Generate App Key (important first setup)
php artisan key:generate
🧱 4. Database Migration

Run migrations:

php artisan migrate

Fresh reset + migrate:

php artisan migrate:fresh

With seed data:

php artisan migrate:fresh --seed
🌱 5. Seeder Run
php artisan db:seed
⚙️ 6. Cache & Config Commands

Clear cache:

php artisan cache:clear

Clear config:

php artisan config:clear

Clear route cache:

php artisan route:clear

Clear view cache:

php artisan view:clear

Optimize all:

php artisan optimize:clear
🛣️ 7. Route Check

List all routes:

php artisan route:list
🧑‍💻 8. Make Files (CRUD fast setup)

Controller:

php artisan make:controller UserController

Model:

php artisan make:model Product

Model + migration:

php artisan make:model Product -m

Migration only:

php artisan make:migration create_products_table
🔐 9. Auth / UI (if needed)
php artisan make:auth

(For older setups / scaffolding)

🧪 10. Queue & Jobs

Run queue worker:

php artisan queue:work
📡 11. Storage Link
php artisan storage:link
🧹 12. Useful Maintenance

Clear all compiled files:

php artisan clear-compiled

Restart server (manually stop + rerun):

Ctrl + C
php artisan serve
