FROM ubuntu:18.04

ENV APACHE_VERSION=2.2.0 \
    APACHE_PREFIX=/usr/local/apache2 \
    DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    curl \
    libexpat1-dev \
    libpcre3-dev \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src

RUN curl -fsSL "https://archive.apache.org/dist/httpd/httpd-${APACHE_VERSION}.tar.gz" -o httpd.tar.gz \
    && tar -xzf httpd.tar.gz \
    && rm httpd.tar.gz \
    && cd "httpd-${APACHE_VERSION}" \
    && ./configure \
        --prefix="${APACHE_PREFIX}" \
        --with-included-apr \
        --enable-so \
        --enable-rewrite \
        --enable-deflate \
        --enable-headers \
        --enable-mods-shared=most \
    && make -j"$(nproc)" \
    && make install \
    && cd / \
    && rm -rf "/usr/src/httpd-${APACHE_VERSION}"

# Redirect logs to Docker stdout/stderr and set default ServerName
RUN sed -ri \
        -e 's!^(\s*CustomLog)\s+\S+!\1 /proc/self/fd/1!g' \
        -e 's!^(\s*ErrorLog)\s+\S+!\1 /proc/self/fd/2!g' \
        -e 's!^#ServerName www\.example\.com:80!ServerName localhost:80!' \
        "${APACHE_PREFIX}/conf/httpd.conf"

ENV PATH="${APACHE_PREFIX}/bin:${PATH}"

WORKDIR ${APACHE_PREFIX}

COPY "./config-files/httpd.conf" "${APACHE_PREFIX}/conf/"

EXPOSE 80

CMD ["httpd", "-DFOREGROUND"]
