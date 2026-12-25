# Docker

One compose stack per service group under `docker/<stack>/`, so a node runs a subset. Stack
names live in `ansible/group_vars/all.yml:compose_stacks`.

## Stacks

- `media`: qbittorrent-nox, prowlarr, radarr, sonarr, jellyfin
- `monitoring`: homarr, beszel (hub), beszel-agent
- `networking`: nginx-proxy (NPM), adguard, wg-easy
- `others`: code-server, pyload-ng
- `web`: nginx (mounts `docker/web/web/site`, not the checkout root)

## Files per stack

- `docker-compose.yml` — tracked
- `.env` — node facts (ports, uids, paths, host device GIDs), tracked; values pass
  through compose interpolation, so a `$` in a value doubles: `$$` in the file is one
  `$` at runtime, and an unescaped hash arrives mangled and the service silently loses
  its auth
- `.secrets.env` — secrets, gitignored, read through `env_file`
- state dirs (`<stack>/<service>/`) — untracked

## Network

- All `docker/` stacks use the external `homelab` network; each service gets an `ipv4_address`
  from its pool. One may stay a literal until another node would have to change it; name it
  then (`ADGUARD_IPV4`). The `ai/` stack is the exception — it runs on its own `panaderia`
  network, see [AI stack](#ai-stack).
- A container with `network_mode: host` or `pid: host` sits outside it and cannot resolve
  a peer on the homelab network: it reaches siblings through a shared volume or the public URL
  (`beszel-agent`, `BESZEL_URL`, `beszel.sock`).

## Host devices

- jellyfin gets `/dev/dri/renderD128` through `devices:` plus `group_add: ${RENDER_GID:-root}`;
  the device is group-owned by `render`, so the container needs the numeric host GID to read
  it, and an empty `RENDER_GID` grants `root` only (jellyfin then transcodes on the CPU).
- udev assigns that GID per node, so the `deploy` role rewrites `RENDER_GID` in the stack
  `.env` from the live device; the tracked value stays empty.
- `group_add: render` is wrong: the name resolves in the container's `/etc/group`, whose
  `render` number is not the host's.

## Health

- Every container reports `(healthy)`: the stacks carry a `healthcheck:` block, and jellyfin,
  Homarr and wg-easy rely on the `HEALTHCHECK` their image declares — those three need
  none here.
- `healthcheck.test` must start with `CMD`, `CMD-SHELL`, or `NONE` — `EXEC` is rejected
  even though the Docker docs show it. A warm-up goes in `start_period`.
- Any `${VAR}` used inside a `healthcheck:` must exist in that stack's `.env`; an unset
  one interpolates to an empty duration and fails to parse.

## Images

- Every image carries an explicit `:latest` — never a pin, never a bare tag.
- Upstream drift is accepted the way `apt upgrade` is, and the monthly refresh repairs a
  bad release.
- linuxserver images own `/init` with s6-overlay and refuse to run outside pid 1, so
  those containers get no `init: true`.

## Refresh

- `ansible/docker-refresh.yml` pulls all stacks (`pull: always`, so it always reports a
  change) and prunes old images.
- Run by `homelab-refresh.timer` on the first of each month at 04:00.

## AI stack

The bc250 node also runs an AI stack under `docker/bc250/ai/`: Hermes (built-in webapp
and gateway) and a QuarkStar (q36) inference engine, composed together so Hermes depends
on a healthy engine.

- Files: `docker/bc250/ai/docker-compose.yml`, `docker/bc250/ai/.env` (node facts),
  `docker/bc250/ai/hermes/data/config.yaml` (live Hermes state: engine provider, thinking
  effort, webapp, dashboard auth) are tracked; `docker/bc250/ai/.secrets.env`,
  `docker/bc250/ai/models/` (GGUF weights) and `docker/bc250/ai/kv/` (disk KV cache)
  are gitignored.
- Network: the `panaderia` bridge, created by `bc250.yml` (addresses live in the compose file
  and `group_vars/bc250.yml`). Ports `8642` (API) and `${HERMES_WEBAPP_PORT:-9120}` (webapp)
  are published on all interfaces for other devices; the engine stays internal. The bridge
  egresses, so the beszel-agent reaches the hub. Hermes reaches the engine at
  `http://engine:8080/v1` (inside Docker `localhost` is the Hermes container).
- Engine: QuarkStar (q36) — a C99 Vulkan engine tuned for gfx1013, built from
  `docker/bc250/ai/quarkstar/Dockerfile`. Chosen after a
  three-engine benchmark: 1.3–1.5× the decode speed of llama.cpp at every context
  depth, and the only engine that fits the stack's 200K context within this node's shared 15.2 GB RAM.
  The GPU works through the `/dev/dri` passthrough plus `group_add: ${RENDER_GID:-root}`
  — the same render-GID handling as jellyfin above. Port, healthcheck and engine
  specifics: the ai README.
- Fallback: the maintained `ghcr.io/ggml-org/llama.cpp:server-vulkan` image still
  serves the GSQ-RCO quant, which q36 cannot load (tokenizer pre-gate + BF16
  embedding whitelist); see the ai README for the swap. Official prefill is faster
  from ~32K up, decode ~30% slower, and 128K needs q4/q4 KV with under 250 MB free.
- Models: GGUFs live in `docker/bc250/ai/models/` (gitignored) — fetch the quant you
  want there (`hf download <repo> <file> --local-dir` or `curl -L` the HuggingFace resolve
  URL). The default is the **UD IQ3_XXS** build (`unsloth/Muse-Glimmer-1.5-30B-GGUF`, 13.1 GB
  file) — the only Muse quant q36 accepts and the fit that leaves the 200K setting operable. The
  uncensored GSQ-RCO IQ3_XXS (`Abiray/…`, 14.2 GB, ~11.5 GB on GPU) stays on disk as the
  official-engine fallback. Glimmer 1.5 needs a recent build of either engine. The ceiling
  holds one model at a time; `MODEL_FILE` in `docker/bc250/ai/.env` picks which the engine
  serves, and a quant that does not fit needs a lower `NGPU_LAYERS` (partial CPU offload)
  or a smaller quant.
- Deploy: `bc250.yml` creates the network, lays down the files, fills `RENDER_GID`, builds
  the engine image (layer-cached; ~15 min cold) and runs compose; the model download is a
  separate step. The monthly `docker-refresh.yml` is
  master-only, so the ai stack's image updates come from re-running `bc250.yml` or a manual pull.

## Commands

```bash
cd docker/<stack> && docker compose up --detach
docker compose down
docker compose restart
```

## TODO

- Uptime Kuma as a status page

## Related

- [Docs index](README.md)
- [Software and ports](SOFTWARE.md)
- [Ansible refresh cadence](ANSIBLE.md)
