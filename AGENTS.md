# AGENTS.md — quadlet

Podman quadlet definitions for the always-on Fedora server and the kitchen Raspberry Pi.

## Layout
- `quadlet/` — server (`melody@192.168.0.2`, Fedora). Pods: `smarthome.pod` (HA, LVA, Ollama,
  Qwen3-ASR, Kokoro, Music Assistant, mosquitto, matter-server, rest980, sendspin), `net.pod`
  (nginx-proxy-manager for `*.melhome.me`), plus immich/bots/etc.
- `rpi_quadlet/` — kitchen Pi (LVA `lva_kitchen` + Jabra helper, BT proxy, sendspin, WoL).
- Home Assistant itself is documented in `~/Projects/home-assistant-server/AGENTS.md`.

## Deploying
- Push to GitHub → webhook → [quadlet-sync](https://github.com/machineonamission/quadlet-sync)
  rsyncs the repo into `/etc/containers/systemd` (anything not in the repo is DELETED there).
- **Sync does not restart containers.** After a push, restart the changed units by hand
  (`systemctl restart <unit>` on the host, or Cockpit).

## Gotchas
- quadlet-sync **flattens** the repo: every file under `quadlet/` (or `rpi_quadlet/`) lands
  directly in `/etc/containers/systemd/`, so non-unit files need globally unique names.
- **net.pod + adguard + nginx carry `[Service]` cgroup-priority keys** (CPUWeight/IOWeight 10000,
  adguard+nginx also Nice=-19, MemoryLow, OOMScoreAdjust) — the LAN's DNS/WireGuard/nginx must beat
  smarthome workloads (ollama/vllm/HA, default weight 100) under contention. Don't drop them.
  Host side is tuned too: `tuned` profile `network-latency` (performance governor) and melody's
  rootless `podman-auto-update.timer` is masked (broken on CoreOS, spams failures).
- NPM tuning lives in `/data/nginx/custom/` (host: `/srv/volumes/net/nginx/data/nginx/custom/`,
  NOT in this repo): `events.conf` (worker_connections 4096 — NPM default is 512, the classic NPM
  bottleneck — + multi_accept) and `http_top.conf` (keepalive_requests, open_file_cache). NPM's own
  generated conf dirs must not be hand-edited; `custom/` is the supported slot.
- quadlet-sync (rsync -av + daemon-reload) does NOT restart running containers — verified live:
  touching a deployed unit + daemon-reload leaves containers alone. Unit changes take effect on the
  next restart/reboot only.
- AdGuard (server-side config, NOT in this repo — `/srv/volumes/net/adguard/conf/AdGuardHome.yaml`):
  DoT-only upstreams (DoH entries removed: same CF backend, cold-TLS handshakes caused p90 tails).
  Querylog interval 1d = max-performance setting (~25MB log; the 90d it once had = multi-GB JSON
  rewrites = DNS stalls; v1.0.2 has no sqlite option, JSON is all it gets). cache_ttl_min is a bare
  int of seconds — a `30s` string
  makes AGH refuse to boot.
- **ghcr auth (host config, NOT in this repo)**: PAT lives in `/etc/containers/auth.json`
  (machineonamission). Podman 6 does NOT read that path by default (search path is only
  `$XDG_RUNTIME_DIR/containers/auth.json`, `~/.config/containers/auth.json`, `~/.docker/*`),
  and `[engine] authfile` in containers.conf was REMOVED in 6.x ("Failed to decode the keys").
  What works: `/etc/tmpfiles.d/podman-auth.conf` symlinks `/run/containers/0/auth.json ->
  /etc/containers/auth.json` (rootful podman's first search path; parent dirs auto-created).
  Plus drop-in `/etc/systemd/system/podman-auto-update.service.d/10-ghcr-auth.conf` sets
  `REGISTRY_AUTH_FILE=/etc/containers/auth.json` explicitly. Without this, private packages
  (`machineonamission/smutdownloader`, `cymkeight/gockai`) fail with "unable to retrieve auth
  token: invalid username/password"; public packages mask the breakage. Old placeholder file
  `/etc/containers/ghcr-auth.json` (junk `YOUR_GITHUB_USERNAME` token) deleted 2026-12-14,
  backup at `/root/ghcr-auth.json.bak-2026-12-14`.
- **LVA sitecustomize shim** (`*/smarthome/lva/lva_sitecustomize.py`, mounted as
  `/app/patches/sitecustomize.py` with `PYTHONPATH=/app/patches`, identical in both dirs).
  HA 2026.12 (core #190096) multiplies satellite audio by `audio_settings.volume_multiplier`.
  LVA never sends audio_settings, so HA reads protobuf 0.0 and the audio becomes silence; Qwen3-ASR
  then transcribes it as "Ahora.". The shim makes LVA send 1.0. Drop it once HA or LVA fixes this.
  (Pinning older LVA nightlies does NOT help: it's the HA side.)
- Qwen3-ASR (`smarthome/qwen3asr`) listens on :8000 and Kokoro on :8880 (host network).
  Served by upstream `vllm/vllm-openai` (not malaiwah's wrapper, whose old vLLM ignored
  `prompt`). `/v1/audio/transcriptions` honours `prompt` (vocabulary biasing) and `language`
  (ISO codes only: "en"; "English" is a 400). Measured behaviour (3 s clips):
  | request                  | digital zeros   | room noise      | speech          |
  | no language, no prompt   | "Ahora."        | ""              | ok              |
  | language=en              | "I'm not sure." | "I'm not sure." | ok              |
  | language=en + prompt     | echoes prompt   | echoes prompt   | names fixed     |
  | prompt, no language      | ""              | ""              | names fixed     |
  So the prompt must go with NO language. That is done by `smarthome/wyoming-openai`
  (Wyoming proxy, :10300, for HA's core `wyoming` integration): `STT_PROMPT` = vocabulary list,
  `STT_EXTRA_BODY={"languages":["en"]}` makes the proxy drop HA's `language=en`, and vLLM ignores
  `languages`. Verified over Wyoming: speech ok in 0.9 s, silence/noise "". It replaces the
  locally patched local_openai_stt custom component (see home-assistant-server/AGENTS.md).
  GPU is a GTX 1650 (sm_75, 3.64 GiB usable, shared with Kokoro). vLLM 0.34 gotchas on it:
  no fp8 KV cache (needs SM89), no bf16 (runs fp16), and its extensible KV cache bootloops
  ("No available memory for the cache blocks") → `--no-enable-extensible-kv-cache`.
  v0.34.0 is CUDA 13 → host driver >= 580 (host has 620).
