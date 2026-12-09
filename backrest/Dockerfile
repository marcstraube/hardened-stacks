# Upstream image plus rsync, which the pre-backup hooks use to pull the data of
# remote servers into the staging directory. The base image is set in
# docker-compose.yml (base_image), where the update workflow bumps it.
ARG base_image
FROM ${base_image}

RUN apk add --no-cache rsync
