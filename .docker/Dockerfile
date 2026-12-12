FROM wordpress:7.2.0-fpm-alpine@sha256:d8944e37bba6b2084a18e6cd43033c0c92b1996fe022497e1252746ea222c66d

WORKDIR /var/www/html/

RUN apk update && \
    apk add zip curl --no-cache

RUN curl -o wpgraphql.zip -fL https://downloads.wordpress.org/plugin/wp-graphql.1.8.1.zip && \
    unzip -q wpgraphql.zip -d wp-content/plugins/ && \
    rm wpgraphql.zip