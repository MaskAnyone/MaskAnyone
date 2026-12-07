# Reverse proxy (HTTPS on 443), used for both development and the published release image.
# Build context: docker/proxy.
#
# conf/www.conf routes to the production services (frontend, backend, keycloak over HTTPS).
# Development (docker-compose.yml, service "nginx") mounts dev/www.conf over it, which
# routes to the dev services instead (yarn dev server with hot reload, python, keycloak:8080).
# Keep both configs' upload limit (client_max_body_size) in sync.
FROM nginx:1.25

RUN rm /etc/nginx/conf.d/default.conf

COPY ./conf/* /etc/nginx/conf.d

COPY ./ssl/* /etc/ssl-certificate/

WORKDIR /var/www
