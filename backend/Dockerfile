FROM php:8.4-fpm-alpine

# --------------------------------------------------
# System dependencies
# --------------------------------------------------

RUN apk add --no-cache \
    bash \
    curl \
    git \
    unzip \
    libpq \
    oniguruma \
    libzip \
    && apk add --no-cache --virtual .build-deps \
    $PHPIZE_DEPS \
    postgresql-dev \
    oniguruma-dev \
    libzip-dev

# --------------------------------------------------
# PHP extensions
# --------------------------------------------------

RUN docker-php-ext-install -j$(nproc) \
    pdo_pgsql \
    mbstring \
    bcmath \
    pcntl \
    zip \
    opcache

# --------------------------------------------------
# Redis extension
# --------------------------------------------------

RUN pecl install redis \
    && docker-php-ext-enable redis

# --------------------------------------------------
# Remove build dependencies
# --------------------------------------------------

RUN apk del .build-deps

# --------------------------------------------------
# Composer
# --------------------------------------------------

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# --------------------------------------------------
# Working directory
# --------------------------------------------------

WORKDIR /var/www/html

# --------------------------------------------------
# PHP configuration
# --------------------------------------------------

COPY php.ini /usr/local/etc/php/conf.d/custom.ini

# --------------------------------------------------
# PHP-FPM
# --------------------------------------------------

EXPOSE 9000

CMD ["php-fpm"]