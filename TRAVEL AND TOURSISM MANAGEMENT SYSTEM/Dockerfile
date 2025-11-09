# Use the official PHP image with Apache
FROM php:8.3-apache

# Install system dependencies and PHP extensions (for MySQL)
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Enable Apache mod_rewrite (useful for clean URLs)
RUN a2enmod rewrite

# Copy your app code to the Apache web root
COPY . /var/www/html/

# Set working directory
WORKDIR /var/www/html/

# Give Apache permission to read your files
RUN chown -R www-data:www-data /var/www/html

# Expose port 80
EXPOSE 80

# Start Apache in the foreground
CMD ["apache2-foreground"]
