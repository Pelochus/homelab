ARG UBUNTU_VERSION=26.04

FROM ubuntu:${UBUNTU_VERSION} AS build

ARG Q36_REPO=https://github.com/Ninnix/q36
ARG NATIVE_CPU_FLAG=-march=x86-64-v3

RUN apt-get update && apt-get install -y --no-install-recommends \
        git ca-certificates build-essential libvulkan-dev glslang-tools \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src

RUN git init . \
    && git remote add origin ${Q36_REPO} \
    && git fetch --depth 1 origin main \
    && git checkout --detach FETCH_HEAD

RUN make -j"$(nproc)" NATIVE_CPU_FLAG=${NATIVE_CPU_FLAG} \
    && mkdir -p /out/vulkan \
    && cp q36-server q36-bench /out/ \
    && cp vulkan/*.spv /out/vulkan/

FROM ubuntu:${UBUNTU_VERSION} AS server

RUN apt-get update && apt-get install -y --no-install-recommends \
        libvulkan1 mesa-vulkan-drivers curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /out/ /app/

WORKDIR /app

EXPOSE 8080
# q36 has no /health route; /v1/models doubles as the liveness probe.
HEALTHCHECK CMD [ "curl", "-f", "http://localhost:8080/v1/models" ]
ENTRYPOINT [ "/app/q36-server" ]
# Compose overrides this CMD with the model and flags.
CMD ["--host", "0.0.0.0", "--port", "8080"]
