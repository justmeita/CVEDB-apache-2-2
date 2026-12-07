FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl netcat-openbsd nmap \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /lab
CMD ["sleep","infinity"]