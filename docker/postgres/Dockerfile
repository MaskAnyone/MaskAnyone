# Postgres image, used for both development and the published release image.
# Build context: docker/postgres.
#
# The init scripts create the databases and the MaskAnyone schema on the very first
# start (when data/postgres is empty). keycloak.sql here only creates an empty Keycloak
# database. Development mounts dev/keycloak.sql over it, a full dump with a
# preconfigured realm and test users; that dump must never go into the published image.
FROM postgres:15.3-alpine

COPY ./docker-entrypoint-initdb.d /docker-entrypoint-initdb.d
