# Keycloak image, used for both development and the published release image.
# The image runs in production mode (`start --optimized`, behind the proxy).
# Development (docker-compose.yml) overrides the command with `start-dev` and sets the
# development database login; production sets it via MaskAnyoneProdInfrastructure/.env.
FROM quay.io/keycloak/keycloak:23.0.6 as builder

# Build-time options, baked into the optimized build
ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true
ENV KC_DB=postgres
ENV KC_HTTP_RELATIVE_PATH=/auth/

WORKDIR /opt/keycloak

# Self-signed certificate; sufficient because Keycloak is only reached through the reverse proxy
RUN keytool -genkeypair -storepass password -storetype PKCS12 -keyalg RSA -keysize 2048 -validity 3650 -dname "CN=server" -alias server -ext "SAN:c=DNS:localhost,IP:127.0.0.1" -keystore conf/server.keystore
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:23.0.6
COPY --from=builder /opt/keycloak/ /opt/keycloak/

# Repeated at runtime: `start-dev` (development) rebuilds from runtime options, and would
# otherwise fall back to the defaults (e.g. serving at / instead of /auth/).
ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true
ENV KC_DB=postgres
ENV KC_HTTP_RELATIVE_PATH=/auth/
ENV KC_PROXY=edge
ENV KC_HOSTNAME=localhost

# The database URL and login are set by the compose file (KC_DB_URL, KC_DB_USERNAME, KC_DB_PASSWORD).
ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
CMD ["start", "--optimized"]
