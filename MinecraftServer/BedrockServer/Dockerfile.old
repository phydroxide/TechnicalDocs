FROM --platform=linux/arm64 debian:bookworm-slim

RUN mkdir /BedrockServer

RUN apt-get update && apt-get install -y \
    git cmake build-essential python3 ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/ptitSeb/box64.git /tmp/box64 \
    && mkdir /tmp/box64/build && cd /tmp/box64/build \
    && cmake .. -D ARM64=1 -D ARM_DYNAREC=ON -D CMAKE_BUILD_TYPE=RelWithDebInfo \
    && make -j$(nproc) && make install \
    && rm -rf /tmp/box64

ENTRYPOINT ["box64"]

