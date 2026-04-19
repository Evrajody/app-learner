FROM php:8.3-fpm-alpine

## INSTALLATION DES DEPENDANCES

RUN apk add --no-cache \
    git curl zip unzip libpng-dev libjpeg-turbo-dev \
    freetype-dev libzip-dev icu-dev \
    oniguruma-dev linux-headers

### PHP EXTENSIONS
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install \
        pdo pdo_mysql mysqli \
        gd mbstring zip intl \
        bcmath opcache pcntl exif


## INSTALLATION COMPOSER
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

## REPERTOIRE DE TRAVAIL
WORKDIR /var/www

## USERS SETTINGS
RUN addgroup -g 1000 -S www && adduser -u 1000 -S www -G www

## DEFINE LE REPERTOIRE DE SURETE
RUN git config --global --add safe.directory /var/www

## DEFINITION DES PERMISSIONS
RUN chown -R www:www /var/www

## DEFINIR LE USER ACTIF
USER www

EXPOSE 9000

CMD [ "php-fpm" ]
