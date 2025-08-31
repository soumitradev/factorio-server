FROM ubuntu:noble@sha256:d4f6f70979d0758d7a6f81e34a61195677f4f4fa576eaf808b79f17499fd93d1

RUN apt-get update && apt-get install --no-install-recommends -y libssl-dev zlib1g-dev libopus-dev cmake pkg-config g++ gcc git make inetutils-ping iproute2 && apt-get clean && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src/DPP

COPY ./src/DPP .

WORKDIR /usr/src/DPP/build

RUN cmake .. -DDPP_BUILD_TEST=OFF
RUN make -j "$(nproc)"
RUN make install

WORKDIR /usr/src/fdr-remake

COPY ./src/fdr-remake .

RUN cmake .
RUN make -j "$(nproc)"

RUN mkdir -p /bot

RUN cp ./FDR /bot
COPY ./bot/config.cfg /bot

WORKDIR /bot
CMD sed -i "s/FACTORIO_IP/$(ping -c1 factorio | head -n1 | cut -d' ' -f3 | grep -o '[0-9]*\.[0-9]*\.[0-9]*\.[0-9]*')/g" config.cfg && cat config.cfg && sleep 10 && ./FDR
