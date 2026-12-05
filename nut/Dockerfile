
ARG BUILD_FROM=ghcr.io/hassio-addons/debian-base:8.1.3

FROM ${BUILD_FROM} AS builder

ARG NUT_VERSION=2.8.1

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        patch \
        pkg-config \
        libusb-1.0-0-dev \
        libsystemd-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src

RUN curl -fSL \
        "https://github.com/networkupstools/nut/releases/download/v${NUT_VERSION}/nut-${NUT_VERSION}.tar.gz" \
        -o nut.tar.gz \
    && tar -xzf nut.tar.gz \
    && rm nut.tar.gz

WORKDIR /usr/src/nut-${NUT_VERSION}

COPY patches/atlantis-hid.patch /tmp/atlantis-hid.patch

RUN patch --dry-run -p1 < /tmp/atlantis-hid.patch \
    && patch -p1 < /tmp/atlantis-hid.patch

RUN ./configure \
        --with-usb \
        --without-snmp \
        --without-neon \
        --without-modbus \
        --without-doc \
        --with-user=nut \
        --with-group=nut \
        --with-statepath=/run/nut \
        --sysconfdir=/etc/nut \
        --with-pidpath=/run/nut \
    && make -C drivers -j2 usbhid-ups \
    && test -x drivers/usbhid-ups \
    && mkdir -p /output \
    && install -m 0755 drivers/usbhid-ups /output/usbhid-ups

FROM ${BUILD_FROM}

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        nut=2.8.1-5 \
        nut-snmp=2.8.1-5 \
        nut-xml=2.8.1-5 \
        nut-modbus=2.8.1-5 \
        usbutils=1:018-2 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /output/usbhid-ups /tmp/usbhid-ups

RUN test -f /lib/nut/usbhid-ups \
    && install -m 0755 /tmp/usbhid-ups /lib/nut/usbhid-ups \
    && rm /tmp/usbhid-ups \
    && ldd /lib/nut/usbhid-ups > /tmp/driver-libs \
    && cat /tmp/driver-libs \
    && ! grep -q "not found" /tmp/driver-libs \
    && rm /tmp/driver-libs

COPY rootfs /

ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
