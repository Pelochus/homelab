ARG UBUNTU_VERSION=26.04

FROM ubuntu:${UBUNTU_VERSION} AS build

ARG PREON_REPO=https://github.com/Trecto34/PreonStar
ARG PREON_REF=main
ARG NATIVE_CPU_FLAG=-march=x86-64-v3

RUN apt-get update && apt-get install -y --no-install-recommends \
        git ca-certificates build-essential libvulkan-dev glslang-tools \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN git clone --depth 1 --branch ${PREON_REF} ${PREON_REPO} .

RUN make -j"$(nproc)" NATIVE_CPU_FLAG=${NATIVE_CPU_FLAG} \
    && mkdir -p /out/vulkan /out/vulkan_w32 \
    && cp p36-server p36-bench /out/ \
    && cp vulkan/*.spv /out/vulkan/ \
    && cp vulkan_w32/*.spv /out/vulkan_w32/

FROM ubuntu:${UBUNTU_VERSION} AS server

RUN apt-get update && apt-get install -y --no-install-recommends \
        libvulkan1 mesa-vulkan-drivers curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /out/ /app/
WORKDIR /app

EXPOSE 8080
HEALTHCHECK CMD [ "curl", "-f", "http://localhost:8080/health" ]
ENTRYPOINT [ "/app/p36-server" ]

# Compose overrides this CMD with the model and flags.
CMD [ "--host", "0.0.0.0", "--port", "8080" ]
