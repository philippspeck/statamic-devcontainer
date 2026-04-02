FROM php:8.5-cli

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    wget \
    ca-certificates \
    unzip \
    zip \
    sqlite3 \
    libsqlite3-dev \
    libxml2-dev \
    libzip-dev \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    libonig-dev \
    libcurl4-openssl-dev \
    libssl-dev \
    libicu-dev \
    g++ \
    make \
    autoconf \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Install PHP extensions required by Laravel
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
    bcmath \
    ctype \
    curl \
    fileinfo \
    filter \
    gd \
    intl \
    pcntl \
    pdo \
    pdo_sqlite \
    zip

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Install Node.js and npm (for frontend assets)
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

# Set PHP configuration for development
RUN echo "display_errors = On" >> /usr/local/etc/php/conf.d/docker-php-development.ini && \
    echo "error_reporting = E_ALL" >> /usr/local/etc/php/conf.d/docker-php-development.ini && \
    echo "post_max_size = 100M" >> /usr/local/etc/php/conf.d/docker-php-development.ini && \
    echo "upload_max_filesize = 100M" >> /usr/local/etc/php/conf.d/docker-php-development.ini

# Install sudo and vim
RUN apt-get update && apt-get install -y --no-install-recommends \
    sudo \
    vim \
    && rm -rf /var/lib/apt/lists/*

# Create user and add to sudoers
RUN useradd -m -s /bin/bash user && \
    echo "user ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/user && \
    chmod 0440 /etc/sudoers.d/user

# Install oh-my-bash for user
RUN sudo -u user git clone https://github.com/ohmybash/oh-my-bash.git /home/user/.oh-my-bash && \
    sudo -u user cp /home/user/.oh-my-bash/templates/bashrc.osh-template /home/user/.bashrc

# Add aliases to bashrc
RUN echo "" >> /home/user/.bashrc && \
    echo "# Custom aliases" >> /home/user/.bashrc && \
    echo "alias ll='ls -lh'" >> /home/user/.bashrc && \
    echo "alias la='ls -lha'" >> /home/user/.bashrc && \
    chown user:user /home/user/.bashrc

# Set workspace directory
WORKDIR /workspace

# Install global PHP tools for root
RUN composer global require --no-interaction \
    statamic/cli \
    laravel/installer \
    laravel/tinker

ENV PATH="/root/.composer/vendor/bin:${PATH}"

# Also install for user
RUN sudo -u user composer global require --no-interaction \
    statamic/cli \
    laravel/installer \
    laravel/tinker

ENV PATH="/home/user/.composer/vendor/bin:${PATH}"
