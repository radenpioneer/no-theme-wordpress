FROM wordpress:7.2.0-fpm-alpine@sha256:4346c4597e9b531f8681d1263daf6b42e135755fba2dd44155a7963f09cc570a

WORKDIR /var/www/html/

RUN apk update && \
    apk add zip curl --no-cache

RUN curl -o wpgraphql.zip -fL https://downloads.wordpress.org/plugin/wp-graphql.1.8.1.zip && \
    unzip -q wpgraphql.zip -d wp-content/plugins/ && \
    rm wpgraphql.zip