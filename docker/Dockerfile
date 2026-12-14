FROM apache/tika:4.3.0

COPY config/tika-config.json /tika-config.json

LABEL org.opencontainers.image.source="https://github.com/KontextWork/docker-image-tika-test"

EXPOSE 9998
CMD ["-c", "/tika-config.json"]
