FROM rockylinux:9.3

RUN dnf -y update

RUN dnf -y install https://rpms.remirepo.net/enterprise/remi-release-9.rpm
RUN dnf -y module reset php
RUN dnf -y module enable php:remi-8.5

RUN dnf install -y php php-{cli,pdo,mysql,zip,gd,mbstring,dom,fpm,bcmath} \
    wget \
    unzip \
    vim \
    git \
    libtool \
    net-tools;

RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" && \
    HASH="$(wget -q -O - https://composer.github.io/installer.sig)" && \
    php composer-setup.php --install-dir=/usr/local/bin --filename=composer && \
    rm -f composer-setup.php

RUN dnf module reset nodejs
RUN dnf module -y enable nodejs:22
RUN dnf module -y install nodejs:22/common
RUN npm install --global yarn

ENV TZ=Asia/Jakarta
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

COPY ./conf/supervisord.conf /etc/supervisor/conf.d/supervisord.conf
COPY ./conf/php-fpm.conf /etc/php-fpm.conf
COPY ./conf/php.ini /etc/php.ini

RUN groupadd -g 1000 app && useradd -u 1000 -g 1000 -m -s /bin/bash app

WORKDIR /var/www/html

RUN mkdir -p /var/run/php-fpm/
