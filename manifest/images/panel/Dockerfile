FROM --platform=$TARGETOS/$TARGETARCH docker.io/library/almalinux:9-minimal AS base

LABEL maintainer="Cameron Carney <ccarney@zyphi.co>"

# Allows the end user to customize what php modules and packages they want on buildtime
ENV PHP_VERSION=8.4
ENV PHP_MODULES=bcmath,cli,common,fpm,gd,gmp,intl,json,mbstring,mysqlnd,opcache,pdo,pecl-zip,process,soap,sodium,xml,zstd
ENV EXTRA_PACKAGES="nmap-ncat mariadb"

# Create the Caddy group and user with ID 500
RUN microdnf install -y shadow-utils tzdata && \
    groupadd -r -g 500 caddy && \
    useradd -r -g caddy -u 500 -d /var/lib/caddy -s /sbin/nologin -c 'Caddy web server' caddy && \
    install -d -m 0750 -o caddy -g caddy /var/lib/caddy

# Install any required dependencies for the container to operate
RUN rpm --install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm && \
    rpm --install https://rpms.remirepo.net/enterprise/remi-release-9.rpm && \
    curl -Lo /etc/yum.repos.d/caddy.repo https://copr.fedorainfracloud.org/coprs/g/caddy/caddy/repo/epel-9/group_caddy-caddy-epel-9.repo && \
    microdnf module enable -y php:remi-${PHP_VERSION} nodejs:22 && \
    eval microdnf install -y ca-certificates caddy php-{$PHP_MODULES} \
        python3 python3-pip tini ${EXTRA_PACKAGES} && \
    pip3 install yacron && \
    microdnf clean all && \
    pip3 cache purge

# Copy contents to root directory
COPY ./root/ /

# Export a persistent volume for caddy to store persistent data
VOLUME [ "/var/lib/caddy" ]

WORKDIR /var/www/html

# Let tini execute /entrypoint. This allows proper reaping of processes
#USER caddy
ENTRYPOINT [ "/usr/bin/tini", "--", "/entrypoint.sh" ]
CMD [ "start-web" ]

# Build phase of the container
# This is where composer is added and pterodactyl properly setup
FROM base AS build

ARG VERSION
ARG GIT_BRANCH=release/${VERSION}

ENV VERSION=${VERSION}
#ENV NODE_OPTIONS=--openssl-legacy-provider

#USER root

RUN \
    microdnf install -y nodejs npm findutils git

RUN \
    export APP_KEY="$(php -r 'echo "base64:".base64_encode(random_bytes(32));')" \
        APP_ENV=production APP_DEBUG=false APP_ENVIRONMENT_ONLY=true \
        CACHE_DRIVER=array SESSION_DRIVER=array QUEUE_DRIVER=sync \
        PTERODACTYL_EXTENSIONS_ENABLED=false && \
    git clone https://github.com/pterodactyl/panel ./ --depth 1 --branch ${GIT_BRANCH} && \
    rm .git -rf && \
    chmod -R 755 storage/* bootstrap/cache && \
    find storage -type d > .storage.tmpl && \
    curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer && \
    composer install --no-dev --optimize-autoloader && \
    mkdir -p bootstrap/cache && \ 
    chown -R caddy:caddy bootstrap/cache && \
    php artisan package:discover --ansi

RUN \
    npm ci --no-audit --no-fund && \
    npm run build:force

# Remove persistent data folders as they will be symlinked further down
RUN rm -rf node_modules ./storage extensions public/assets/extensions bootstrap/cache/*.php

# Final Production phase of the controller
# All build requirements get scrapped as to maintain a small image
FROM base AS production

ARG VERSION
ENV VERSION=${VERSION}

COPY --from=build --chown=root:root /var/www /var/www

# Symlink storage, config and cache to /data
RUN \
    chown -R caddy:caddy bootstrap/cache && \
    ln -s /data/extensions extensions && \
    ln -s /data/extension-assets public/assets/extensions && \
    ln -s /data/storage storage && \
    ln -s /data/pterodactyl.conf .env;

VOLUME [ "/data" ]
