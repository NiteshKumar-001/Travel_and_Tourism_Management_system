FROM php:8.3-apache

# Install PHP extensions required for database connections
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Copy your PHP files to the Apache web root
COPY . /var/www/html/

EXPOSE 80
