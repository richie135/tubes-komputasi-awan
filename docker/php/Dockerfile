FROM php:8.2-apache

# Enable Apache rewrite
RUN a2enmod rewrite

# Install PHP extensions (umum dipakai di pure PHP)
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Apache config
COPY vhost.conf /etc/apache2/sites-available/000-default.conf

# PHP config
COPY php.ini /usr/local/etc/php/

WORKDIR /var/www/html
