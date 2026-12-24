<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 123 dari 151
FILE-INI          : part_123_dari_151.md
KATA-GLOBAL       : #519,384 s.d. #523,978 dari 650,101 kata (4,595 kata)
SHA256-ISI        : 90faa54f263e
ID-MASUK          : [BATAS-122]  <-- cocokkan dengan ID-KELUAR di akhir part_122_dari_151.md
TERSAMBUNG-DARI   : part_122_dari_151.md (berakhir di kata global #519,383)
AKHIR-BAGIAN-LALU : "... os.getenv("ROUTER_KEY", "") req_m = urllib.request.Request( "http://9router:20128/v1/models", headers={"Authorization": f"Bearer {rk}"}, ) with urllib.request.urlopen(req_m, timeout=10) as r:"
AWAL-BAGIAN-INI   : "models = [m.get("id") for m in json.loads(r.read().decode()).get("data", []) if isinstance(m, dict)] print("TOTAL:", len(models)) print("ALL:", models) ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
models = [m.get("id") for m in json.loads(r.read().decode()).get("data", []) if isinstance(m, dict)]



print("TOTAL:", len(models))

print("ALL:", models)



candidates = [m for m in models if any(k in m.lower() for k in ("flash-lite", "flash", "mini", "haiku"))]

non_gem = [m for m in models if not m.lower().startswith("gemini/")]

test_list = list(dict.fromkeys(candidates[:4] + non_gem[:3] + models[:2]))[:6]



print("\nTES CEPAT:", test_list)

for m in test_list:

t0 = time.time()

req = urllib.request.Request(

"http://9router:20128/v1/chat/completions",

data=json.dumps({

"model": m,

"messages": [{"role": "user", "content": "balas 1 kata: OK"}],

"stream": False,

}).encode("utf-8"),

headers={"Authorization": f"Bearer {rk}", "Content-Type": "application/json"},

)

try:

with urllib.request.urlopen(req, timeout=12) as r:

body = json.loads(r.read().decode("utf-8", "ignore"))

txt = body.get("choices", [{}])[0].get("message", {}).get("content", "")

print(f"OK {m} ({int((time.time()-t0)*1000)}ms): {txt.strip()[:80]}")

except urllib.error.HTTPError as e:

print(f"HTTP {e.code} {m} ({int((time.time()-t0)*1000)}ms): {e.read().decode('utf-8','ignore')[:160]}")

except Exception as e:

print(f"FAIL {m} ({int((time.time()-t0)*1000)}ms): {type(e).__name__}: {e}")

PY

TOTAL: 30

ALL: ['gemini/gemini-4-hydrogen', 'gemini/gemini-4-argon', 'gemini/gemini-3.8-flash', 'gemini/gemini-3.7-flash', 'gemini/gemini-3.6-flash', 'gemini/gemini-3.5-flash-lite', 'gemini/gemini-3.1-pro-preview', 'gemini/gemini-3.1-flash-lite-preview', 'gemini/gemini-3-flash-preview', 'gemini/gemma-4-31b-it', 'ds/deepseek-v4-pro', 'ds/deepseek-v4-pro-max', 'ds/deepseek-v4-pro-none', 'ds/deepseek-v4.1-flash', 'ds/deepseek-v4-flash', 'ds/deepseek-v4-flash-vision-exp', 'ds/deepseek-chat', 'ds/deepseek-reasoner', 'mmf/mimo-auto', 'oc/big-pickle', 'oc/mimo-v2.6-flash-free', 'oc/deepseek-v4.1-flash-free', 'oc/iceman-free', 'oc/nemotron-3.5-super-vl-free', 'oc/jev-1.13-free', 'oc/nemotron-3.5-lightning-free', 'oc/hy4-flash-free', 'oc/subq-savant-1.4-free', 'oc/muse-ember-1.1-free', 'oc/flint-v1.1-free']



TES CEPAT: ['gemini/gemini-4-hydrogen', 'gemini/gemini-4-argon', 'gemini/gemini-3.8-flash', 'gemini/gemini-3.7-flash', 'ds/deepseek-v4-pro', 'ds/deepseek-v4-pro-max']

FAIL gemini/gemini-4-hydrogen (12013ms): TimeoutError: timed out

HTTP 503 gemini/gemini-4-argon (239ms): {"error":{"message":"[gemini/gemini-4-argon] [404]: {\n \"error\": {\n \"code\": 404,\n \"message\": \"This model models/gemini-4-argon is no longer avai

FAIL gemini/gemini-3.8-flash (12012ms): TimeoutError: timed out

FAIL gemini/gemini-3.7-flash (12013ms): TimeoutError: timed out

HTTP 503 ds/deepseek-v4-pro (513ms): {"error":{"message":"[deepseek/deepseek-v4-pro] [402]: {\"error\":{\"message\":\"Insufficient Balance (request_id: e82fec05-959b-4fc6-b2b8-686f3d6de510)\",\"typ

HTTP 503 ds/deepseek-v4-pro-max (450ms): {"error":{"message":"[deepseek/deepseek-v4-pro-max] [402]: {\"error\":{\"message\":\"Insufficient Balance (request_id: ce8cd91d-31fe-4fa4-b183-22b5d9e9a3c5)\",\

root@evknz:/home/evankece325/homelab/ai-stack#

Hasil tesnya langsung mengerucutkan masalah pada ketiga grup model di 9router:

ds/* (deepseek-v4-pro, deepseek-v4-pro-max) gagal karena saldo akun DeepSeek kosong ([402]: Insufficient Balance), sehingga seluruh grup ds/* kemungkinan besar ikut gagal sampai saldo diisi.

gemini/* yang sudah dites mengalami dua masalah berbeda: gemini/gemini-4-argon sudah dihentikan ([404]: ... no longer available), sedangkan 4-hydrogen, 3.8-flash, dan 3.7-flash melewati batas waktu 12 detik (sebelumnya 4-hydrogen berakhir 503 UNAVAILABLE).

mmf/mimo-auto, 11 model gratis oc/*, dan 6 model gemini/* lainnya belum ikut dites karena filter skrip sebelumnya terlanjur mengambil gemini/* dan ds/*.

Langkah Perbaikan
Uji sisa 18 model (mmf/*, oc/*, lalu sisa gemini/*) secara berurutan
mmf/* dan oc/* ditaruh di urutan atas agar model yang cepat langsung terlihat tanpa menunggu timeout Gemini. Pengujian dijalankan satu per satu (timeout 10 detik) supaya akun gratis oc/* tidak terkena rate limit palsu:

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
models = [
    "mmf/mimo-auto",
    "oc/big-pickle",
    "oc/mimo-v2.6-flash-free",
    "oc/deepseek-v4.1-flash-free",
    "oc/iceman-free",
    "oc/nemotron-3.5-super-vl-free",
    "oc/jev-1.13-free",
    "oc/nemotron-3.5-lightning-free",
    "oc/hy4-flash-free",
    "oc/subq-savant-1.4-free",
    "oc/muse-ember-1.1-free",
    "oc/flint-v1.1-free",
    "gemini/gemini-3.5-flash-lite",
    "gemini/gemini-3.1-flash-lite-preview",
    "gemini/gemini-3-flash-preview",
    "gemini/gemini-3.6-flash",
    "gemini/gemma-4-31b-it",
    "gemini/gemini-3.1-pro-preview",
]

ok_list = []
for m in models:
    t0 = time.time()
    req = urllib.request.Request(
        "http://9router:20128/v1/chat/completions",
        data=json.dumps({
            "model": m,
            "messages": [{"role": "user", "content": "balas 1 kata: OK"}],
            "stream": False,
        }).encode("utf-8"),
        headers={"Authorization": f"Bearer {rk}", "Content-Type": "application/json"},
    )
    try:
        with urllib.request.urlopen(req, timeout=10) as r:
            ms = int((time.time() - t0) * 1000)
            msg = json.loads(r.read().decode("utf-8", "ignore")).get("choices", [{}])[0].get("message", {})
            txt = (msg.get("content") or msg.get("reasoning_content") or "").strip().replace("\n", " ")[:60]
            tag = "OK"
            ok_list.append((ms, m))
    except urllib.error.HTTPError as e:
        ms = int((time.time() - t0) * 1000)
        tag = f"HTTP {e.code}"
        txt = e.read().decode("utf-8", "ignore").replace("\n", " ")[:120]
    except Exception as e:
        ms = int((time.time() - t0) * 1000)
        tag = "FAIL"
        txt = f"{type(e).__name__}: {e}"
    print(f"{tag:8s} {ms:5d}ms  {m:36s}  {txt}", flush=True)

print("\n=== MODEL SIAP PAKAI (URUT TERCEPAT) ===")
for ms, m in sorted(ok_list):
    print(f"  {ms:5d}ms  {m}")
if not ok_list:
    print("  (tidak ada model OK)")
PY
Verifikasi: Baris hasil tampil satu per satu dan bagian akhir MODEL SIAP PAKAI mencetak minimal satu model berstatus OK beserta latensinya dalam milidetik. (Kamu boleh menekan Ctrl + C lebih cepat jika sudah melihat beberapa model oc/* yang cepat dan stabil.)

Pakai model yang lolos OK di evknz AI dan rapikan fallback di 9router

Buka [http://127.0.0.1:3000](http://127.0.0.1:3000), klik + Obrolan Baru, pilih model tercepat dari hasil MODEL SIAP PAKAI di dropdown bawah, lalu kirim pesan tes halo.

Di dashboard 9router ([http://127.0.0.1:20128](http://127.0.0.1:20128)), susun Combo auto-fallback yang hanya berisi daftar model OK (jangan masukkan gemini/gemini-4-argon atau ds/* sebelum saldo DeepSeek terisi) supaya saat satu model padat/limit langsung berpindah ke model berikutnya.   
gemini-code-1797690966329.md

Verifikasi: Balasan AI langsung mengalir (streaming) dalam hitungan detik di evknz AI tanpa tertahan di mengetik..., dan pesan tetap ada saat F5.

Cek sekalian status hermes (:8642) agar mode Agent bisa ikut disambungkan
Langkah ini belum sempat terjawab di output sebelumnya; hasilnya diperlukan untuk mengarahkan Hermes langsung ke model/Combo yang lolos OK di langkah 1:

Bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|hermes|9router|custom-chat"
docker logs hermes --tail 25 2>&1
docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); print('hermes /v1/models:', urllib.request.urlopen(req, timeout=8).status)"
docker exec hermes sh -c 'grep -viE "key|token|secret|password" /opt/data/config.yaml 2>/dev/null || echo "config.yaml belum ada"'
Verifikasi: Baris ketiga mencetak hermes /v1/models: 200 (tanpa ConnectionRefusedError) dan log tidak menampilkan traceback crash.

Tempelkan bagian MODEL SIAP PAKAI (atau baris error jika seluruh 18 model gagal) beserta output langkah 3 ke sini agar konfigurasi mode Agent di hermes bisa langsung diselesaikan.

ini hasil jawaban, ada bug sedikitjadi nanti kita bereskan. lalu berikut hasil langka hyang belum terlaksanakan sebelumnya





root@evknz:/home/evankece325/homelab/ai-stack# docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|hermes|9router|custom-chat"

docker logs hermes --tail 25 2>&1

docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); print('hermes /v1/models:', urllib.request.urlopen(req, timeout=8).status)"

docker exec hermes sh -c 'grep -viE "key|token|secret|password" /opt/data/config.yaml 2>/dev/null || echo "config.yaml belum ada"'

NAMES STATUS PORTS

hermes Up 9 minutes

custom-chat Up 9 minutes 127.0.0.1:3000->3000/tcp

9router Up 14 minutes 127.0.0.1:20128->20128/tcp

reconcile: profile=default prior_state=running action=started

cont-init: info: /etc/cont-init.d/02-reconcile-profiles exited 0

s6-rc: info: service legacy-cont-init successfully started

s6-rc: info: service profile-gateways: starting

s6-rc: info: service main-hermes: starting

s6-rc: info: service dashboard: starting

s6-rc: info: service main-hermes successfully started

s6-rc: info: service profile-gateways successfully started

s6-rc: info: service dashboard successfully started

s6-rc: info: service legacy-services: starting

s6-rc: info: service legacy-services successfully started

→ gateway is now running under s6 supervision (auto-restart on crash,

dashboard supervised alongside if HERMES_DASHBOARD is set).

This is the recommended setup for the s6 container image — the

gateway will keep running even if it crashes.

Use `--no-supervise` (or HERMES_GATEWAY_NO_SUPERVISE=1) to opt out

and get the pre-s6 foreground behavior instead.

┌─────────────────────────────────────────────────────────┐

│ ☤ Hermes Gateway Starting... │

├─────────────────────────────────────────────────────────┤

│ Messaging platforms + cron scheduler │

│ Press Ctrl+C to stop │

└─────────────────────────────────────────────────────────┘



2026-12-19 18:49:15,032 WARNING gateway.platforms.api_server: [Api_Server] API server is network-accessible (0.0.0.0) AND the terminal backend is 'local' (unsandboxed). Agent work dispatched through this endpoint runs as the host user with full terminal/file access. Strongly consider a sandboxed backend (terminal.backend: docker) and firewalling this port to trusted networks only.

hermes /v1/models: 200

# Hermes Agent CLI Configuration

# Copy settings from this example into ~/.hermes/config.yaml, or use

# variables in .env take precedence over their corresponding settings.



# Schema version of this file. The installers copy it to seed config.yaml, and

# `hermes update` uses it to know which one-time migrations the file already

# has. Hermes manages it: do not copy it into another config.

_config_version: 59



# =============================================================================

# Database Configuration

# =============================================================================

# WAL is the normal default. Hermes automatically falls back to DELETE when

# SQLite reports that WAL is incompatible with the filesystem. Set this to

# "delete" explicitly for deployments whose backing filesystem is not WAL

# crash-safe, such as Linux containers bind-mounted through macOS virtiofs,

# NFS, or SMB. Hermes will not live-downgrade a database already open in WAL.

database:

journal_mode: "wal" # Supported values: "wal", "delete"

# Optional WAL sizing pragmas (integers). Unset = SQLite defaults.

# wal_autocheckpoint: 1000 # pages between automatic checkpoints

# journal_size_limit: 67108864 # cap the WAL/journal file size in bytes

#

# Durability level for every state.db connection: OFF, NORMAL, FULL, EXTRA

# (or 0-3). Unset leaves SQLite's default, which is baked in at compile time

# (SQLITE_DEFAULT_WAL_SYNCHRONOUS) and therefore differs between the bundled

# interpreter, a distro python3 and a Homebrew one. Set it if you need to

# know which one you are running rather than infer it. On macOS this is a

# floor, not a pin: values below FULL are refused because Darwin's fsync()

# does not guarantee write ordering, while EXTRA is honored normally.

# synchronous: FULL



# =============================================================================

# Runtime Limits

# =============================================================================

# Long-running Hermes server processes raise their RLIMIT_NOFILE soft limit to

# this value when the operating system permits it. The value is clamped to the

# hard limit and never lowers an already higher soft limit. Set to 0, false, or

# null to disable the adjustment. Default: 4096.

#

# malloc_arena_max caps glibc malloc arenas in the gateway / `hermes serve`

# process (Linux/glibc only; child commands keep glibc's default). An explicit

# MALLOC_ARENA_MAX (exported or in .env) wins. 0, false, or null = glibc default

# (8 per CPU core). Default: 4.

#

# disk_reserve_mb is the size of the file Hermes keeps in its root directory and

# deletes when the disk fills, so it can still start and clean up. 0, false, or

# null = no reserve. Default: 16.

runtime:

nofile_soft_limit: 4096

malloc_arena_max: 4

disk_reserve_mb: 16



# =============================================================================

# Attachments

# =============================================================================

# Where the TUI/Desktop gateway stages session file attachments (file uploads and

# pasted text). Read per profile: a session bound to profile X follows X's own

# config.yaml, so each agent's attachments stay with its workspace.

# hermes-home (default) <profile home>/attachments — the directory container

# backends bind-mount, so @file: refs resolve inside the sandbox.

# workspace <session workspace>/.hermes/attachments — staging lands inside

# the allowed reference root, so the profile's agent can always

# read its own attachments back. A remote (ssh) workspace keeps

# the profile home directory either way.

attachments:

storage: "hermes-home"



# =============================================================================

# Plugin Installation

# =============================================================================

plugins:

# Deadline for each Git clone, fetch or checkout during plugin install. Default: 300

# seconds. Subdirectory installs download only that folder.

# Raise this for large repositories or slow connections. Maximum: 3600.

clone_timeout_seconds: 300

# Plugin updates the gateway finds (every auto_update_check_hours, default 24) are applied

# unattended through the same scan and consent checks as `hermes plugins update`; updates that

# need your consent are skipped and reported. To turn this off (`hermes plugins auto-update off`):

# auto_apply: false



# =============================================================================

# Model Configuration

# =============================================================================

enabled:

google
hermes-mobile-app-connector
qqbot
weixin
disabled: []

model:

# Default model to use (can be overridden with --model flag)

default: "anthropic/claude-opus-4.6"



# Inference provider selection:

# "auto" - Auto-detect from credentials (default)

# "nous" - Nous Portal OAuth (requires: hermes auth add nous)

# "openai-codex" - OpenAI Codex (requires: hermes auth)

#

# Local servers (LM Studio, Ollama, vLLM, llama.cpp):

# "custom" - Any other OpenAI-compatible endpoint. Set base_url below.

# Aliases: "ollama", "vllm", "llamacpp" all map to "custom".

# LM Studio is first-class and uses provider: "lmstudio".

# It works with both no-auth and auth-enabled server modes.

#

# Can also be overridden for a single invocation with the --provider flag.

provider: "auto"



base_url: "https://openrouter.ai/api/v1"



# Stream API responses from the provider (default: true). The agent core

# prefers streaming for every turn — subagents included — for liveness

# health-checking. Set false to force non-streaming requests for the whole

# session (persists across mid-session model switches). Escape hatch for

# self-hosted OpenAI-compatible servers whose streaming tool-call path is

# broken (e.g. vLLM with --tool-call-parser qwen3_xml + a reasoning parser

# can leak tool calls into plain text instead of returning tool_calls —

# only.

# streaming: true



# provider: "azure-foundry"

# base_url: "https://<resource>.openai.azure.com/openai/v1"

# auth_mode: "entra_id" # DefaultAzureCredential: az login, managed identity, workload identity, etc.

# default: "gpt-4o" # Deployment/model name

# entra:

# scope: "https://ai.azure.com/.default" # Optional; this is the default.



#

# Controls when Hermes compresses history and validates requests.

# Leave unset — Hermes auto-detects the correct value from the provider.

# Set manually only when auto-detection is wrong (e.g. a local server with

# a custom num_ctx, or a proxy that doesn't expose /v1/models).

#

# context_length: 131072

#

# ollama_num_ctx: Ollama only — the num_ctx sent on every chat request.

# Hermes auto-detects the model's window and sends it (Ollama otherwise

# defaults to 2048); context_length, if set, caps the detected value.

# An explicit ollama_num_ctx is sent as-is (never capped) — set it to

# pin VRAM use.

#

# ollama_num_ctx: 32768

#

# protocols requiring a limit receive an internal value from Hermes.



# ── Custom request headers (optional) ─────────────────────────────────────

#

# default_headers: extra HTTP headers sent on every request to an

# OpenAI-compatible endpoint. User values take precedence over the

# provider/SDK defaults, so this is the supported way to override the

# OpenAI Python SDK's identifying headers (User-Agent: OpenAI/Python ...,

# X-Stainless-*) when a custom provider sits behind a gateway/WAF that

# rejects them — e.g. an upstream that returns "502 Upstream access

# forbidden" for the SDK default User-Agent but accepts a plain one.

# Applies on the OpenAI wire only (not native Anthropic / Bedrock).

#

# default_headers:

# User-Agent: "curl/8.7.1"

#

# extra_headers: accepted as an alias of default_headers (merged, with

# extra_headers winning when both are set) — matches the per-provider

#

# Per-provider variant: named providers / custom_providers entries accept an

# extra_headers dict scoped to that endpoint only — for reverse proxies,

# Merged onto SDK/provider defaults with the entry's values winning.

#

# providers:

# my-proxy:

# base_url: "https://llm.internal.example.com/v1"

# extra_headers:

# CF-Access-Client-Id: "xxxx.access"

# X-Client-Name: "hermes-agent"

#

# session_affinity_header: NAME of a header that carries Hermes' conversation

# id on every request to that provider (all api_modes + auxiliary calls). Off

# unless set. For session-aware proxies that otherwise treat each agent-loop

# request as a new conversation and replay the whole history upstream.

#

# providers:

# my-proxy:

# base_url: "http://127.0.0.1:4000/v1"

# session_affinity_header: x-litellm-session-id

# providers:

# meta:

# base_url: https://api.meta.ai/v1

# # api_mode auto-detected as codex_responses for api.meta.ai; no need to set

# # (the bundled meta-ai provider covers this — a named custom provider is

# # only needed for a non-default Meta-compatible endpoint)

# Fast/priority tier behind an OpenAI-compatible gateway or proxy: agent.service_tier

# (`/fast`) only reaches first-party endpoints; ask a gateway for its own tier via

# extra_body, which is merged into every request routed to that provider.

# providers:

# my-gateway:

# base_url: https://gateway.example.com/v1

# extra_body:

# service_tier: priority # whatever tier value your gateway documents

# providers:

# router:

# base_url: https://api.router.com/v1

# # api_mode auto-detected as codex_responses for api.router.com — the

# # Responses API is Router's native wire (chat/completions is only a

# # compatibility shim). The bundled router provider covers this; a named

# # custom provider is only needed for a non-default Router-compatible

# # endpoint.





# ------------------------------------------------------------------

# Enterprise gateways often issue SHORT-LIVED bearers (SSO/OIDC brokers, cloud

# request (cached until shortly before expiry), so long sessions keep working

# with no restart.

#

#

#

# Applies to the main agent turn and to auxiliary tasks (title generation,

# context compression, vision, embedding) alike.

#

# DURING a session, because a startup-time env var cannot be re-minted after it

# expires.

#

# providers:

# my-gateway:

# base_url: "https://gateway.internal.example.com/v1"

# api_mode: chat_completions

#

# Worked example — an AI gateway that routes by model family, so one entry per

# wire format shares the same credential helper:

#

# providers:

# dbx: # OpenAI-compatible (MLflow) route

# base_url: "https://<workspace>.cloud.databricks.com/ai-gateway/mlflow/v1"

# api_mode: chat_completions

# model: databricks-claude-sonnet-4-6

# dbx-gpt: # OpenAI Responses route

# base_url: "https://<workspace>.cloud.databricks.com/ai-gateway/openai/v1"

# api_mode: codex_responses

# model: databricks-gpt-5-5

# dbx-claude: # Anthropic Messages route

# base_url: "https://<workspace>.cloud.databricks.com/ai-gateway/anthropic"

# api_mode: anthropic_messages

# model: databricks-claude-fable-5



# Named provider overrides (optional)

# Use this for per-provider request timeouts, non-stream stale timeouts,

# and per-model exceptions.

# Applies to the primary turn client on every api_mode (OpenAI-wire, native

# Anthropic, and Anthropic-compatible providers), the fallback chain, and

# client rebuilds during credential rotation. For OpenAI-wire chat

# completions (streaming and non-streaming) the configured value is also

# used as the per-request ``timeout=`` kwarg so it wins over the legacy

# HERMES_API_TIMEOUT env var (which still applies when no config is set).

# ``stale_timeout_seconds`` controls the non-streaming stale-call detector and

# wins over the legacy HERMES_API_CALL_STALE_TIMEOUT env var. Leaving these

# unset keeps the legacy defaults (HERMES_API_TIMEOUT=1800s,

# HERMES_API_CALL_STALE_TIMEOUT=90s, native Anthropic 900s). The

# implicit non-stream stale detector is auto-disabled for local endpoints

# and can scale upward for very large contexts.

#

# AWS Bedrock (providers.bedrock): the resolved value is the socket read

# timeout of the boto3 Converse client and of the AnthropicBedrock SDK

# client, chosen per request for the active model. Connect stays fixed

# (botocore 60s / SDK 10s); unset keeps botocore's 60s read on Converse.

#

# providers:

# ollama-local:

# request_timeout_seconds: 300 # Longer timeout for local cold-starts

# stale_timeout_seconds: 900 # Explicitly re-enable stale detection on local endpoints

# anthropic:

# request_timeout_seconds: 30 # Fast-fail cloud requests

# models:

# claude-opus-4.6:

# timeout_seconds: 600 # Longer timeout for extended-thinking Opus calls

# openai-codex:

# models:

# gpt-6-sol:

# stale_timeout_seconds: 1800 # Longer non-stream stale timeout for slow large-context turns



# =============================================================================

# Unified Timeouts (operation deadlines)

# =============================================================================

# One place to override Hermes's internal operation deadlines (seconds).

# Precedence: this section > legacy HERMES_* env var (back-compat) > built-in

# default. 0 or a negative value disables the bound (unbounded); very large

# values are clamped to a platform-safe maximum automatically.

#

#

# timeouts:

# tools:

# concurrent_batch: 420 # Deadline for a parallel tool-call batch

# # (legacy env: HERMES_CONCURRENT_TOOL_TIMEOUT_S)

# sequential_call: 420 # Deadline for one sequentially-executed tool call.

# # Defaults to concurrent_batch's value so the two

# # executor paths stay in sync; human waits

# # (approval prompts, clarify) never count against it.



# =============================================================================

# OpenRouter Provider Routing (only applies when using OpenRouter)

# =============================================================================

# Control how requests are routed across providers on OpenRouter.

# See: https://openrouter.ai/docs/guides/routing/provider-selection

#

# provider_routing:

# # Sort strategy: "price" (default), "throughput", or "latency"

# # Append :nitro to model name for a shortcut to throughput sorting.

# sort: "throughput"

#

# # Only allow these providers (provider slugs from OpenRouter)

# # only: ["anthropic", "google"]

#

# # Skip these providers entirely

# # ignore: ["deepinfra", "fireworks"]

#

# # Try providers in this order (overrides default load balancing)

# # order: ["anthropic", "google", "together"]

#

# # Require providers to support all parameters in your request

# # require_parameters: true

#

# # Data policy: "allow" (default) or "deny" to exclude providers that may store data

# # data_collection: "deny"

#

# # models:

# # "openai/gpt-6-astra":

# # only: ["openai"]

# # "anthropic/claude-fable-5.1":

# # only: ["anthropic"]



# =============================================================================

# OpenRouter Response Caching (only applies when using OpenRouter)

# =============================================================================

# Cache identical API responses at the OpenRouter edge for free instant replays.

# When enabled, identical requests (same model, messages, parameters) return

# cached responses with zero billing. Separate from Anthropic prompt caching.

# See: https://openrouter.ai/docs/guides/features/response-caching

#

# openrouter:

# response_cache: true # Enable response caching (default: true)

# response_cache_ttl: 300 # Cache TTL in seconds, 1-86400 (default: 300)



# =============================================================================

# Git Worktree Isolation

# =============================================================================

# When enabled, each CLI session creates an isolated git worktree so multiple

# agents can work on the same repo concurrently without file collisions.

# Equivalent to always passing --worktree / -w on the command line.

#

# worktree: true # Always create a worktree when in a git repo

# worktree: false # Default — only create when -w flag is passed

#

# By default a new worktree branches from the freshly-fetched remote tip

# (the current branch's upstream, else the remote's default branch) so it

# starts current with the project instead of from the local clone's

# (possibly stale) HEAD. Set worktree_sync: false to branch from local HEAD

# instead — useful when offline or when you deliberately want the clone's

# exact current state as the base.

#

# worktree_sync: true # Default — branch from the fetched remote tip

# worktree_sync: false # Branch from local HEAD (offline / pinned base)



# Stale worktree sweep (startup of `hermes -w` + every 6h from the cron ticker, over

# every repo Hermes created a worktree in). Idle dirty/unpushed trees are archived to

# refs/hermes/archive/<tree> and removed; `hermes worktree restore <name>` brings one back.

# worktrees:

# archive_dirty: true # false = never remove dirty/unpushed trees (old behaviour)

# archive_max_file_mb: 50 # untracked files above this are not archived; their tree is kept

# archive_retention_days: 30 # archive refs older than this are deleted (0 = keep)

# max_total_gb: 0 # optional budget for idle trees; oldest evicted first



# =============================================================================

# Kanban Review Dispatch

# =============================================================================

# First-class review tasks are dispatched automatically by default. The worker

# is spawned with the bundled sdlc-review skill and can approve, request changes

# back to the original implementer, or escalate a genuine external blocker.

# Disable this only when every review is performed manually from the dashboard.

kanban:

review_dispatch: true



# =============================================================================

# Terminal Tool Configuration

# =============================================================================

# Choose ONE of the following terminal configurations by uncommenting it.

# The terminal tool executes commands in the specified environment.



# -----------------------------------------------------------------------------

# OPTION 1: Local execution (default)

# Commands run directly on your machine in the current directory

# -----------------------------------------------------------------------------

# Working directory behavior:

# - CLI (`hermes` command): Uses "." (current directory where you run hermes)

# - Gateway/messaging/cron: Uses terminal.cwd here; legacy .env cwd values are deprecated

cron:

catch_up_missed: true # False skips past-grace recurring misses after planned downtime.



terminal:

backend: "local"

cwd: "." # For local backend: "." = current directory. Ignored for remote backends unless a backend documents otherwise.

# Desktop xterm font. Install the font locally; Nerd Fonts render Powerlevel10k glyphs.

# font_family: "MesloLGS NF" # Also accepts a CSS stack; blank uses bundled JetBrains Mono.

timeout: 180

# HOME policy for tool subprocesses:

# auto - default: host uses your real HOME; containers use HERMES_HOME/home

# real - force your real OS-user HOME

# profile - force HERMES_HOME/home for strict per-profile CLI config isolation

home_mode: "auto"

docker_mount_cwd_to_workspace: false # SECURITY: off by default. Opt in to mount the launch cwd into Docker /workspace.

lifetime_seconds: 300

# Two process_manage wait/poll calls in a row with no new output on a running background process

# turn on notify_on_complete for it and tell the agent to stop checking; false = poll as before.

process_wait_auto_notify: true

# A `hermes` / `hermes --tui` session's local tools (terminal, background processes, execute_code)

# start with the launching shell's toolchain: PATH, an activated venv and CONDA_* / NODE_* / NVM_* /

# PYENV_* (plus GOPATH, GOROOT, CARGO_HOME, RUSTUP_HOME, JAVA_HOME), for that session only, when

# the client runs on the gateway's host (a remote client's session keeps the gateway's toolchain).

# As in the classic CLI, the venv reaches `terminal` through PATH (`which python`): VIRTUAL_ENV and

# CONDA_PREFIX themselves are unset there; execute_code sees them.

# A toolchain name the client did not export is unset for its session's tools (PATH excepted).

client_env_passthrough: [] # e.g. ["GEM_HOME", "POETRY_HOME"]



# -----------------------------------------------------------------------------

# OPTION 2: SSH remote execution

# Commands run on a remote server - agent code stays local (sandboxed)

# Great for: keeping agent isolated from its own code, using powerful remote hardware

# -----------------------------------------------------------------------------

# terminal:

# backend: "ssh"

# cwd: "/home/myuser/project" # Path on the REMOTE server

# timeout: 180

# lifetime_seconds: 300

# ssh_host: "my-server.example.com"

# ssh_user: "myuser"

# ssh_port: 22



# -----------------------------------------------------------------------------

# OPTION 3: Docker container

# Commands run in an isolated Docker container

# Great for: reproducible environments, testing, isolation

# -----------------------------------------------------------------------------

# terminal:

# backend: "docker"

# cwd: "/workspace" # Path INSIDE the container (default: /)

# timeout: 180

# lifetime_seconds: 300

# docker_image: "nousresearch/hermes-sandbox:desktop"

# docker_mount_cwd_to_workspace: true # Explicit opt-in: mount your launch cwd into /workspace

# # Optional: run the container as your host user's uid:gid so files written

# # into bind-mounted dirs are owned by you, not root. Drops SETUID/SETGID

# # caps too since no gosu privilege drop is needed. Leave off if your

# # chosen docker_image expects to start as root.

# docker_run_as_host_user: true

# # Optional: explicitly forward selected env vars into Docker.

# # These values come from your current shell first, then ~/.hermes/.env.

# # Warning: anything forwarded here is visible to commands run in the container.

# docker_forward_env:

# # Optional: extra flags passed verbatim to docker run (appended after security defaults).

# # Useful for adding capabilities (e.g. apt installs needing SETUID) or custom options.

# # Example: add a Linux capability not included by default

# # docker_extra_args:

# # - "--cap-add"

# # - "SETUID"



# -----------------------------------------------------------------------------

# OPTION 4: Singularity/Apptainer container (the official `singularity` plugin)

# Commands run in a Singularity container (common in HPC environments)

# Great for: HPC clusters, shared compute environments

# Install it first: hermes plugins install singularity

# -----------------------------------------------------------------------------

# terminal:

# backend: "singularity"

# cwd: "/workspace" # Path INSIDE the container (default: /root)

# timeout: 180

# lifetime_seconds: 300

# singularity_image: "docker://nousresearch/hermes-sandbox:desktop"



# -----------------------------------------------------------------------------

# OPTION 5: Modal cloud execution

# Commands run on Modal's cloud infrastructure

# Great for: GPU access, scalable compute, serverless execution

# -----------------------------------------------------------------------------

# terminal:

# backend: "modal"

# cwd: "/workspace" # Path INSIDE the sandbox (default: /root)

# timeout: 180

# lifetime_seconds: 300

# modal_image: "nousresearch/hermes-sandbox:desktop"



# -----------------------------------------------------------------------------

# OPTION 6: Daytona cloud execution

# Commands run in Daytona cloud sandboxes

# Great for: Cloud dev environments, persistent workspaces, team collaboration

# -----------------------------------------------------------------------------

# terminal:

# backend: "daytona"

# cwd: "~"

# timeout: 180

# lifetime_seconds: 300

# daytona_image: "nousresearch/hermes-sandbox:desktop"

# container_disk: 10240 # Daytona max is 10GB per sandbox



#

# --- Container resource limits (docker, modal, daytona, container plugin backends -- ignored for local/ssh) ---

# These settings apply to all container backends. They control the resources

# allocated to the sandbox and whether its filesystem persists across sessions.

container_cpu: 1 # CPU cores

container_memory: 5120 # Memory in MB (5120 = 5GB)

container_disk: 51200 # Disk in MB (51200 = 50GB)

container_persistent: true # Persist filesystem across sessions (false = ephemeral)



# -----------------------------------------------------------------------------

# SUDO SUPPORT (works with ALL backends above)

# -----------------------------------------------------------------------------

# Preferred setup:

# - Interactive CLI / TUI: leave unset; Hermes probes `sudo -n true` first and

# prompts out-of-band (45s timeout, cached for the session only, never in chat).

#

# ALTERNATIVES:

# - Containers: Run as root inside the container (no sudo needed)

# - Local: Configure /etc/sudoers for specific commands

#



# =============================================================================

# Security

# =============================================================================

# security:

# # Private/internal addresses (localhost, 192.168.x.x, CGNAT) for web_extract,

# # vision/media URL fetches and cloud/CDP browsers. The local Chromium and the

# # hybrid sidecar (browser.auto_local_for_private_urls) are not covered.

# # Cloud-metadata endpoints stay blocked even when true.

# allow_private_urls: false

# approval:

# transport: builtin # Or an explicitly enabled plugin transport name

# transport_fallback: deny # Set builtin to opt into fallback on transport failure

# # Agent writes to instruction files that steer the agent itself

# # (AGENTS.md, CLAUDE.md, SOUL.md, ...) always ask for human approval,

# # even under --yolo, and are refused when nobody can answer. Set false to

# # disable the gate; add fnmatch patterns on the basename to protect more files.

# protected_instruction_files: true

# protected_instruction_extra_patterns: []



# =============================================================================

# LSP Diagnostics (post-write lint for write_file / patch)

# =============================================================================

# lsp:

# enabled: true

# # Language servers only load code a project ships (its .venv interpreter,

# # node_modules TypeScript, svelte.config.js, cargo/Gradle/mix build files)

# # in the git worktree of the directory you launched Hermes in or opened

# # the session in (hermes -w, a Desktop project, terminal.cwd), or under a

# # directory listed here. In other checkouts, such as a repository the agent

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 123 dari 151
FILE-INI          : part_123_dari_151.md
KATA-GLOBAL       : #519,384 s.d. #523,978 dari 650,101 kata
SHA256-ISI        : 90faa54f263e
ID-KELUAR         : [BATAS-123]  --> cocokkan dengan ID-MASUK di awal part_124_dari_151.md
BERLANJUT-KE      : part_124_dari_151.md (dimulai di kata global #523,979)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... a # # directory listed here. In other checkouts, such as a repository the agent"
AWAL-BAGIAN-BARU  : "# # cloned, only servers that run no project code start (pinned to # # ..."
=============================================================== -->
