FROM php:8.5-apache

# Laravelに必要なツールやライブラリを入れる
RUN apt-get update \
    && apt-get install -y git unzip libonig-dev libzip-dev \
    && docker-php-ext-install pdo_mysql mbstring zip \
    && rm -rf /var/lib/apt/lists/*

# ComposerをPHPコンテナに入れる
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# ApacheがLaravelのpublicフォルダを見るようにする
ENV APACHE_DOCUMENT_ROOT=/var/www/html/public

RUN sed -ri 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' \
    /etc/apache2/sites-available/*.conf \
    /etc/apache2/apache2.conf \
    /etc/apache2/conf-available/*.conf \
    && a2enmod rewrite

WORKDIR /var/www/html