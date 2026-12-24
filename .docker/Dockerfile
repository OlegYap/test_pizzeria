FROM php:8.5-fpm AS base

FROM base AS extensions

RUN apt-get update && apt-get install -y --no-install-recommends \
        libfreetype6-dev libjpeg62-turbo-dev libpng-dev \
        libicu-dev libpq-dev libzip-dev \
    && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j"$(nproc)" gd intl zip pgsql pdo_pgsql exif sockets pcntl

RUN pecl install redis xdebug \
    && docker-php-ext-enable redis xdebug

FROM base AS runtime

RUN apt-get update && apt-get install -y --no-install-recommends \
        git unzip libfreetype6 libjpeg62-turbo libpng16-16t64 \
        libicu76 libpq5 libzip5 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=extensions /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
COPY --from=extensions /usr/local/etc/php/conf.d/ /usr/local/etc/php/conf.d/
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

WORKDIR /var/www/html
