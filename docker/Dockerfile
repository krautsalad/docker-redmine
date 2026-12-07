ARG REDMINE_VERSION

FROM node:26-alpine AS build

RUN apk add --no-cache git python3

ARG OPALE_BUILDER_REPO=https://github.com/gagnieray/custom-opale-builder.git
ARG OPALE_BUILDER_REV

RUN git clone --depth 1 --recurse-submodules --shallow-submodules --branch "$OPALE_BUILDER_REV" "$OPALE_BUILDER_REPO" /build

COPY docker/opalepurple/_custom-variables.scss /build/src/_custom-variables.scss

WORKDIR /build
RUN cp -a src/favicon.example src/favicon && \
    ./build -n opalepurple

FROM redmine:${REDMINE_VERSION:-latest}

USER root

RUN apk update && \
    apk add --no-cache pandoc && \
    apk add --no-cache --virtual .build-deps build-base git && \
    echo -e "gem 'dalli'\ngem 'sidekiq'\ngem 'redis'\ngem 'redmineup'" > /usr/src/redmine/Gemfile.local && \
    gosu redmine bundle install && \
    apk del .build-deps && \
    rm -rf /root/.cache /tmp/* /var/cache/apk/* /var/tmp/*

COPY --from=build --chown=redmine:redmine /build/dist/opalepurple /usr/src/redmine/themes/opalepurple

USER redmine
