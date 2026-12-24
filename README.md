# Разворот проекта

## Копируем env файл

```bash
cp .env.example .env
```

## Устанавливаем переменные окружения
### Указываем свободные порты:
```
APP_PORT=
```

## Запускаем docker контейнеры
```bash
docker compose up -d --build
```

## Устанавливаем бекэнд зависимости
```bash
docker compose exec php-fpm composer install
```

## Выполняем команду
```bash
docker compose exec php-fpm php artisan key:generate &&
docker compose exec php-fpm php artisan jwt:secret &&
docker compose exec php-fpm php artisan storage:link &&
docker compose exec php-fpm php artisan migrate --seed
```

## Запуск статического анализа кода
### Phpstan
```bash
docker compose exec php-fpm composer analyse
```
### Cs-fixer
```bash
docker compose exec php-fpm composer cs-fixer:check
```
```bash
docker compose exec php-fpm composer cs-fixer:fix
```

### Запуск тестов
```bash
docker compose exec php-fpm php artisan test
```
