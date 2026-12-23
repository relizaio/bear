FROM node:24.24.0-alpine3.25@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS builder
RUN mkdir /app
WORKDIR /app
COPY package*.json ./
RUN npm ci --ignore-scripts
COPY ./ .
RUN npm run build
# The image build is the test gate: a red suite fails the build and
# therefore the release. The suite needs no network, database, or AI key.
RUN npm test
# Reduce to production dependencies for the runtime image (lockfile-exact)
RUN npm ci --omit=dev --ignore-scripts

FROM node:24.24.0-alpine3.25@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS package
ARG CI_ENV=noci
ARG GIT_COMMIT=git_commit_undefined
ARG GIT_BRANCH=git_branch_undefined
ARG VERSION=not_versioned
# Pick up Alpine security fixes newer than the base image (openssl, busybox)
RUN apk upgrade --no-cache libcrypto3 libssl3 busybox busybox-binsh ssl_client
# The runtime only executes node; drop the bundled npm and yarn toolchains
# so their vendored dependencies stop surfacing in image scans
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx \
    /opt/yarn* /usr/local/bin/yarn /usr/local/bin/yarnpkg
RUN mkdir /app && echo "version=$VERSION" > /app/version && echo "commit=$GIT_COMMIT" >> /app/version && echo "branch=$GIT_BRANCH" >> /app/version
WORKDIR /app
RUN addgroup -S apprunner && adduser -S apprunner -G apprunner && chown apprunner:apprunner -R /app
COPY --chown=apprunner:apprunner package*.json ./
COPY --from=builder --chown=apprunner:apprunner /app/node_modules ./node_modules
COPY --from=builder --chown=apprunner:apprunner /app/dist ./
COPY --chown=apprunner:apprunner src/schema.graphql /app/src/
COPY --chown=apprunner:apprunner migrations /app/migrations
USER apprunner

LABEL git_commit=$GIT_COMMIT
LABEL git_branch=$GIT_BRANCH
LABEL ci_environment=$CI_ENV
LABEL org.opencontainers.image.version=$VERSION
LABEL org.opencontainers.image.vendor="Reliza Incorporated"
LABEL org.opencontainers.image.title="BEAR Backend"
LABEL org.opencontainers.image.source="https://github.com/relizaio/bear"
LABEL org.opencontainers.image.license="AGPL-3.0-only"
LABEL org.opencontainers.image.base.name="registry.relizahub.com/library/bear-backend"
LABEL org.opencontainers.image.version=$VERSION
LABEL org.opencontainers.image.url="https://rearmhq.com"

EXPOSE 4002

CMD ["node", "/app/src/main.js"]
