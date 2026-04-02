# Statamic Laravel 13 Development Container

This DevContainer provides a complete development environment for Statamic with Laravel 13 using Laravel's built-in PHP development server.

## Features

- **PHP 8.5** CLI
- **All Laravel 8+ required PHP extensions**:
  - BCMath
  - Ctype
  - cURL
  - DOM
  - Fileinfo
  - Filter
  - GD (image processing)
  - Hash
  - Intl
  - JSON
  - Mbstring
  - OpenSSL
  - PCRE
  - PDO with SQLite
  - Tokenizer
  - XML
  - ZIP

- **Composer** for PHP dependency management
- **Node.js & npm** for frontend asset compilation
- **Vite** development server support (port 5173)
- **Flat-file mode** (no database required)
- **Pre-configured VS Code extensions** for Laravel development

## Quick Start

1. **Open in DevPod/VS Code Remote Containers**:
   - Open the workspace in DevPod or VS Code Remote - Containers
   - The container will build automatically
   - Dependencies (composer, npm) will install automatically

2. **Create a new Statamic project**:
   ```bash
   statamic new my-site
   cd my-site
   # npm install is already done by postCreateCommand
   ```

3. **Or initialize existing project**:
   ```bash
   # Install dependencies
   composer install
   npm install

   # Copy the example environment file
   cp .devcontainer/.env.example .env

   # Generate Laravel app key
   php artisan key:generate

   # Initialize Statamic
   php artisan statamic:install
   ```

4. **Start Development**:
   ```bash
   # In one terminal - start the Laravel dev server
   php artisan serve --host=0.0.0.0 --port=8000

   # In another terminal - build frontend assets
   npm run dev
   ```

5. **Access Application**:
   - Application: `http://localhost:8000`
   - Vite dev server: `http://localhost:5173`

## Port Forwarding

- **8000**: Laravel development server
- **5173**: Vite development server for hot module reloading

## Configuration

### PHP Settings
- `display_errors`: On (for development)
- `error_reporting`: E_ALL
- `post_max_size`: 100M
- `upload_max_filesize`: 100M

## Development Workflow

### Running Artisan Commands
```bash
php artisan tinker
php artisan migrate
php artisan storage:link
```

### Managing Statamic (Flat File Mode)
```bash
# Create new collection
php artisan statamic:make:collection posts

# Create new blueprint
php artisan statamic:make:blueprint post
```

### Frontend Development
```bash
# Watch for changes
npm run dev

# Build for production
npm run build
```

## Pre-installed Global Tools

- **statamic/cli**: Statamic command-line tool for creating and managing projects
- **laravel/installer**: Laravel project installer
- **laravel/tinker**: Interactive REPL for Laravel

These are available globally, so you can run `statamic`, `laravel`, and `tinker` from anywhere.

## Included VS Code Extensions

- **Intelephense**: PHP code intelligence and autocomplete
- **PHP Debug**: Debugging support
- **Laravel Extension Pack**: Complete Laravel development tools
- **Laravel Blade**: Blade template syntax highlighting
- **EditorConfig**: Consistent coding styles
- **ESLint**: JavaScript linting
- **Prettier**: Code formatting

## SSH & Git Configuration

Your local SSH keys and git config are mounted into the container for seamless GitHub operations.

## Troubleshooting

### Laravel dev server not starting?
```bash
# Make sure port 8000 is available
lsof -i :8000

# Start with different port if needed
php artisan serve --host=0.0.0.0 --port=8001
```

### Composer memory issues?
```bash
php -d memory_limit=-1 /usr/bin/composer install
```

### Node modules issues?
```bash
rm -rf node_modules package-lock.json
npm install
```

### Permission issues with storage directory?
```bash
chmod -R 775 storage bootstrap/cache
```

## Notes

- The container runs as the `user` account (with passwordless sudo access)
- SQLite database operations are available but configured for flat-file mode
- The workspace directory is mounted at `/workspace` in the container
- Use `php artisan serve --host=0.0.0.0` to make the dev server accessible from the host machine
- Your SSH keys and Git config are automatically mounted from your host machine
