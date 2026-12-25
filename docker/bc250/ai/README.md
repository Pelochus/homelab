# bc250 AI stack

The Hermes Agent WebUI, its gateway daemon, and a QuarkStar (q36) inference engine, composed on the
`panaderia` bridge (`10.0.2.0/24`) on the bc250 (PanaderIA) node. The engine is
the only thing that touches the GPU; Hermes reaches it at `http://engine:8080/v1`,
so no engine port is published.

## Layout

- `docker-compose.yml` — the three services and the `panaderia` network; the engine
  builds from `quarkstar/`.
- `.env` — node facts and the model knobs (tracked).
- `.secrets.env` — the WebUI password and the gateway API key (gitignored, mode
  `0600`; ansible copies it to the node).
- `hermes/config.yaml` — pre-seeds the engine as Hermes' chat provider (tracked).
- `hermes/data/`, `hermes/workspace/` — Hermes state (gitignored).
- `quarkstar/Dockerfile` — the engine image: QuarkStar (q36), pinned upstream commit.
- `models/` — GGUF weights (gitignored).
- `kv/` — the q36 disk KV cache (gitignored; cache files hold verbatim prompt text).

## First deploy

`ansible/bc250.yml` creates the `panaderia` network, lays down these files, fills
`RENDER_GID`, builds the engine image and brings the stack up. To run it by hand
on the node:

```bash
cd docker/bc250/ai
docker compose build engine     # first time ~15 min, layer-cached afterwards
docker compose up --detach      # engine first, then agent + WebUI
```

The engine serves whatever `MODEL_FILE` names in `.env`; if that GGUF is not
present under `models/` yet, fetch it from Hugging Face first:

```bash
hf download unsloth/Muse-Glimmer-1.5-30B-GGUF Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf \
    --local-dir models
```

The WebUI is published on `http://<node>:8787`; sign in with the password from
`.secrets.env`.

## Gateway agent (scheduled jobs)

The `hermes-agent` container runs `hermes gateway` — the daemon that ticks the
Tasks-panel scheduler every 60 s. The WebUI alone only fires jobs on "Run now";
without the gateway, cron jobs sit idle. It shares `hermes/data` (config,
sessions, state) and the engine provider with the WebUI, which reaches it at
`http://hermes-agent:8642` (`HERMES_API_URL`).

- The API listener on node-local `127.0.0.1:8642` binds only when
  `API_SERVER_KEY` in `.secrets.env` is at least 16 chars; the WebUI probe uses
  the same value as `HERMES_WEBUI_GATEWAY_API_KEY`. Rotate both lines together.
- Verify on the node: `docker compose exec hermes-agent hermes gateway status`
  or `curl -s http://127.0.0.1:8642/health/detailed`. In the UI, System
  Settings should show the gateway pill green.
- The gateway is managed outside the WebUI (#8391): restart it with
  `docker compose restart hermes-agent`, not the UI buttons.
- The `hermes/agent-src/` bind mount carries the agent source (`/opt/hermes`,
  the image's venv) into both containers. Docker does not seed bind mounts —
  populate it once per node: `docker create --name seed
  nousresearch/hermes-agent:latest && docker cp seed:/opt/hermes/.
  hermes/agent-src/ && docker rm seed`. After an agent image upgrade, refresh
  the directory the same way, or the containers keep the old source.
- Tools triggered from chat run in the WebUI container (#681) — the UI image
  carries no git/node; the gateway container is no tool host.

## Engine: QuarkStar (q36)

Chosen over official llama.cpp and two other engines in a 2026-12-25 benchmark on
this node (Muse-Glimmer-1.5-30B, KV q8/q4, Mesa RADV): q36 decodes 1.3–1.5× faster
at every context depth, and it is the only engine that serves 128K within the
shared 15.2 GB UMA budget — 1.66 GB free during prefill, at or above the ~1.5 GB
floor below which a config runs but is not operable. Official llama.cpp wins
prefill from ~32K up and was OOM-killed mid-prefill at 128K with q8/q4 KV. The two
rejected alternatives — a fused-gate llama.cpp fork (base predates Muse) and p36
(no Muse support) — live in the git history of this file.

q36 specifics that matter for the stack:

- **UD quant only.** GSQ-RCO files fail q36's tokenizer pre-gate and their BF16
  embeddings fail the tensor whitelist. UD-IQ3_XXS (everything quantized,
  `pre=inkling2`) passes both.
- **Port 8080** — compose pins it; the image defaults to 8000.
- **Reasoning model**: replies carry `reasoning_content` beside `content`; a short
  `max_tokens` can be spent entirely on reasoning and leave `content` empty.
- **`-n` caps output** (compose sets `MAX_OUTPUT_TOKENS`, default 8192); without a
  client limit q36 would generate up to 256K tokens.
- KV q8/q4 is q36's Vulkan default; `--warm-weights` is not set, so the served
  config stays identical to the benchmarked one.
- **Disk KV cache** (`--kv-disk-dir` + `--kv-disk-space-mb 8192`): one live KV
  session per server; Hermes' background requests (title generation) would evict
  it between turns, forcing a re-prefill. On-disk checkpoints restore the saved
  prefix instead.

Re-benchmarking: the image carries `/app/q36-bench` (sweeps context frontiers,
reports prefill + decode tok/s); a full sweep invocation is in the git history.

## Switching models and the official-engine fallback

One model is resident at a time; the ~14.4 GB ceiling holds UD-IQ3_XXS (13.1 GB
file) at full offload with 128K context. Edit `MODEL_FILE` and `MODEL_ID` together
in `.env`, then `docker compose up --detach` to re-create the engine.

The uncensored GSQ-RCO build (14.2 GB, abliterated) only runs on llama.cpp — q36
rejects it as above. To fall back, point the engine service at
`ghcr.io/ggml-org/llama.cpp:server-vulkan` with the llama.cpp flag set
(`--model /models/${MODEL_FILE} --alias ${MODEL_ID} --host 0.0.0.0 --port 8080
--ctx-size ${CTX_SIZE} -ngl ${NGPU_LAYERS} --jinja`) and its `/health` healthcheck;
`git log -p docker/bc250/ai/docker-compose.yml` has the previous service. Keep
`CTX_SIZE` at 64K there — 128K needs q4/q4 KV and still leaves under 250 MB free.

## Node gotchas

From the [bc250 setup guide](https://github.com/wdonega/bc250-llm-setup) review
plus this node's measured state:

- **Render group**: `renderD128` here is mode `0666`, so the GPU works without
  group membership; the deploy adds the user to `render` anyway so access survives
  a reset to the udev default (`0660 root:render`). If it ever breaks, Vulkan
  silently falls back to llvmpipe. Group membership needs a fresh login.
- **DRM card index can shift between reboots.** Compose mounts `card0` explicitly;
  if the engine fails to start after a driver update, resolve the card by PCI ID
  `1002:13fe` and fix the mount.
- **Kernel upgrades revert kernel-module unlocks.** The node runs 24 CUs; the
  40-CU unlock is gated off in ansible (40 CUs draw ~125 W vs ~95 W — thermal
  re-tune needed). Re-run unlock builds after `uname -r` changes.
- **zram stays on** (CachyOS default: zstd, 14.8G, swappiness 150, page-cluster 0).
  Measured: inference unaffected, ~64 MB of RAM held; on a box this tight it is
  the OOM safety valve.
- **Short benchmarks lie about thermals.** The governor throttles at 85 °C and
  recovers at 75 °C; judge speed changes on a 10–15 minute heat soak, not a
  two-minute run.
