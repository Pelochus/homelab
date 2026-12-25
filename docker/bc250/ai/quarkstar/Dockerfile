# bc250 engine image: QuarkStar (q36) — Ninnix's C99 Vulkan engine tuned for the
# BC-250's gfx1013 GPU; serves Muse Glimmer GGUFs. Build/run: ai/README.md.

ARG UBUNTU_VERSION=26.04

FROM ubuntu:${UBUNTU_VERSION} AS build
ARG Q36_REPO=https://github.com/Ninnix/q36
# Upstream has no tags; pin the validated snapshot by commit (shallow fetch).
ARG Q36_REF=994b2925c09beaaa0dc485e777e58ef1cd112e66
# Portable baseline, same as the engines' own releases (BC-250 CPU is Zen 2).
ARG NATIVE_CPU_FLAG=-march=x86-64-v3
RUN apt-get update && apt-get install -y --no-install-recommends \
        git ca-certificates build-essential libvulkan-dev glslang-tools \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /src
RUN git init . \
    && git remote add origin ${Q36_REPO} \
    && git fetch --depth 1 origin ${Q36_REF} \
    && git checkout --detach FETCH_HEAD
# Plain make: generic Vulkan, the BC-250 fast path is selected at runtime.
# The ./glslc wrapper drives glslangValidator; q36_vulkan.o pulls in vulkan/*.spv.
RUN make -j"$(nproc)" NATIVE_CPU_FLAG=${NATIVE_CPU_FLAG} \
    && mkdir -p /out/vulkan \
    && cp q36-server q36-bench /out/ \
    && cp vulkan/*.spv /out/vulkan/

FROM ubuntu:${UBUNTU_VERSION} AS server
# mesa-vulkan-drivers provides RADV; q36 is pure Vulkan compute — no GL libs.
RUN apt-get update && apt-get install -y --no-install-recommends \
        libvulkan1 mesa-vulkan-drivers curl \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /out/ /app/
# Shaders load by relative path vulkan/*.spv — the workdir must hold vulkan/.
WORKDIR /app
# Server defaults: Vulkan backend on Linux, 127.0.0.1:8000, ctx 32768.
EXPOSE 8000
# q36 has no /health route; /v1/models doubles as the liveness probe.
HEALTHCHECK CMD [ "curl", "-f", "http://localhost:8000/v1/models" ]
ENTRYPOINT [ "/app/q36-server" ]
# docker run args REPLACE this CMD — pass the full command, model included:
#   --host 0.0.0.0 --port 8000 -m /models/<file>.gguf --ctx 8192
CMD ["--host", "0.0.0.0", "--port", "8000"]
