ARG BUSCO_BASE_PLATFORM=linux/amd64
FROM --platform=${BUSCO_BASE_PLATFORM} docker.io/ezlabgva/busco:v6.0.0_cv1

ENV DEBIAN_FRONTEND=noninteractive

USER root

COPY docker/taf-busco-entrypoint /usr/local/bin/taf-busco-entrypoint
RUN chmod +x /usr/local/bin/taf-busco-entrypoint

WORKDIR /busco_wd

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=busco
