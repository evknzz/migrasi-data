<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 126 dari 151
FILE-INI          : part_126_dari_151.md
KATA-GLOBAL       : #533,165 s.d. #537,753 dari 650,101 kata (4,589 kata)
SHA256-ISI        : e64aeb8613b3
ID-MASUK          : [BATAS-125]  <-- cocokkan dengan ID-KELUAR di akhir part_125_dari_151.md
TERSAMBUNG-DARI   : part_125_dari_151.md (berakhir di kata global #533,164)
AKHIR-BAGIAN-LALU : "... kernel: variables, imports, and # loaded data survive across execute_code calls in one conversation, so"
AWAL-BAGIAN-INI   : "# multi-step data work stops re-loading its inputs every call. Pass # reset=true on a ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
# multi-step data work stops re-loading its inputs every call. Pass

# reset=true on a call to discard state; a timed-out/interrupted cell kills

# the kernel (next call starts fresh). Remote terminal backends currently

# run per-call (remote kernel host is tracked follow-up work). Security

# scrubbing, tool whitelist, and output redaction are identical either way.

# kernel_idle_timeout: 1800 # Reap kernels idle longer than this (seconds)

# max_session_kernels: 4 # Process-wide LRU cap on live kernels



# =============================================================================

# Subagent Delegation

# =============================================================================

# The delegate_task tool spawns child agents with isolated context.

# Supports single tasks and batch mode (default 3 parallel, configurable).

delegation:

# else the parent's route. model_map / profile_routes come from the

# advanced-delegation plugin; a backend that is missing, disabled or

# unavailable fails closed (tool error naming it; /delegation default or

# `hermes config set delegation.backend default` restores the default).

# model_map: # backend: model_map (advanced-delegation)

# options:

# - name: fast

# description: "Cheap and quick; lookups, summaries, simple edits."

# provider: "openrouter"

# model: "google/gemini-3-flash-preview"

# - name: deep

# description: "Slow and careful; hard debugging and design work."

# provider: "anthropic"

# model: "claude-opus-5"

# reasoning_effort: "high"

# service_tier: "fast" # optional: that task is refused when the route has no such tier

# # fallback_providers: [...] # optional; absent = delegation.fallback_providers, [] = none

# default: fast # optional: option for tasks that set none

# profile_routes: # backend: profile_routes (advanced-delegation). A listed

# profiles: # profile's subagents use ITS credentials, pool, SOUL.md and terminal policy.

# - name: coder

# description: "Writes and refactors code; runs tests."

# max_iterations: null # Tool-calling turns per child (default: null = unlimited, like

# agent.max_turns; same spellings). A positive int caps each child.

# Stuck children are stopped by the inactivity guards instead.

# max_concurrent_children: 10 # Max parallel child agents per batch (default: 10, floor: 1, no ceiling).

# WARNING: values above 10 multiply API cost linearly.

# max_spawn_depth: 1 # Delegation tree depth cap (floor: 1, no ceiling, default: 1 = flat).

# Raise to 2 to allow workers to spawn their own subagents.

# The runtime decides from depth which children may delegate.

# orchestrator_enabled: true # false = every child is a leaf, whatever max_spawn_depth says (default: true).

# subagent_auto_approve: false # When a subagent hits a dangerous-command approval prompt, auto-deny (default: false)

# or auto-approve "once" (true) instead of blocking on stdin.

# The parent TUI owns stdin, so blocking would deadlock; non-interactive resolution is required.

# Both choices emit a logger.warning audit line. Flip to true only for cron/batch pipelines.

# inherit_mcp_toolsets: true # When explicit child toolsets are narrowed, also keep the parent's MCP toolsets (default: true). Set false for strict intersection.

# model: "google/gemini-3-flash-preview" # Override model for subagents (empty = inherit parent)

# provider: "openrouter" # Override provider for subagents (empty = inherit parent)

# # Supported: openrouter, nous, zai, kimi-coding, minimax

# # Cost tip: keep the parent on a frontier model and pin

# # delegation.model to an inexpensive one — children carry the

# # planning quality stays with the frontier parent.

# fallback_providers: # Fallback chain for delegated children (same entry format as the

# - provider: "openrouter" # top-level list). Pinned children use only a declared child chain;

# model: "deepseek/deepseek-chat" # unpinned children inherit when unset. [] disables fallback (#65038).



# =============================================================================

# Display

# =============================================================================

display:

# Use compact banner mode (hides the ASCII-art banner, shows a single line).

# true: Compact single-line banner

# false: Full ASCII banner with tool/skill summary (default)

compact: false



# Tool progress display level (CLI, gateway, and the TUI/Desktop tool feed)

# off: Silent — no tool activity shown, just the final response

# new: Show a tool indicator only when the tool changes (skip repeats)

# all: Show every tool call with a short preview (default)

# verbose: Full args, results, and debug logs (same as /verbose)

# log: Silent in chat; append every tool call to ~/.hermes/logs/tool_calls.log (gateway only)

# Toggle at runtime with /verbose in the CLI

# Independent of show_reasoning: hiding reasoning never hides tool rows.

# Answer-only (just the final response) is show_reasoning: false plus

# tool_progress: off.

# tool_progress: all



# tool_progress, interim_assistant_messages, long_running_notifications,

# busy_ack_detail and show_reasoning are left unset here on purpose: a value

# set under display: applies to EVERY messaging platform and replaces its

# built-in default. To change one platform, set it under

# display.platforms.<platform> instead.

#

# Per-platform defaults can be quieter than the CLI. Telegram

# tunes for mobile: tool_progress and busy_ack_detail default off (no

# per-tool breadcrumb stream, no "iteration 21/60" debug detail in busy

# acks or heartbeats), but interim_assistant_messages and

# long_running_notifications STAY ON so the user has real signal between

# turn start and final answer (mid-turn assistant commentary + a single

# edit-in-place "⏳ Working — N min" heartbeat). Override under

# display.platforms.telegram.



# Auto-cleanup of temporary progress bubbles after the final response lands.

# On platforms that support message deletion (currently Telegram), this

# removes the tool-progress bubble, "⏳ Still working..." notices, and

# context-pressure status messages once the final reply has been delivered —

# keeping long-running turns visible live, then tidy afterward. Failed runs

# leave the bubbles in place as breadcrumbs. Off by default.

# Per-platform override: display.platforms.telegram.cleanup_progress

# true: Delete tracked progress/status bubbles on successful turn

# false: Leave everything in place (default)

# Example:

# display:

# platforms:

# telegram:

# cleanup_progress: true

cleanup_progress: false



# Natural mid-turn assistant updates.

# On gateway platforms, when true, completed assistant status messages are

# sent as separate chat messages. On the Desktop app, when true, mid-turn

# assistant narration streamed between tool calls is kept in the transcript

# instead of the bubble collapsing to only the final message on completion.

# Independent of tool_progress and gateway streaming.

# true: Keep/send mid-turn assistant updates (default; off on platforms

# that cannot edit messages)

# false: Only keep/send the final response

# interim_assistant_messages: true



# Opt-in: hide automatic warning/diagnostic notifications (compression, retry

# and fallback notices, credit/subagent failure lines, inactivity and watchdog

# stalls, media-delivery fallbacks, cron failure alerts) on this surface. Also

# hides the "returned only a silence marker" notice in groups/channels/threads:

# a successful turn ending on a bare [SILENT]/NO_REPLY there stays silent

# (failed/partial turns still show; DMs keep the notice).

# Requested results, approvals, clarifications and command outcomes are never

# hidden, and nothing is removed from the logs. Per-platform override under

# display.platforms.<platform>.suppress_warning_notifications.

suppress_warning_notifications: false



# Gateway-only long-running status heartbeats.

# When false, the platform does not receive periodic "⏳ Working — N min"

# notifications even if agent.gateway_notify_interval is non-zero. The

# heartbeat edits a single message in place (where the adapter supports

# editing) instead of posting a new bubble each interval.

# Default: true, including Telegram (silent agents are worse than a single

# edit-in-place heartbeat); false on Slack and on platforms that cannot edit.

# long_running_notifications: true



# Include detailed iteration/tool/status context in busy acknowledgments

# and long-running heartbeats. When true, busy acks show "iteration 21/60,

# terminal, 10 min" and the heartbeat shows "⏳ Working — 12 min,

# iteration 21/60, terminal". When false (Telegram, Slack and no-edit

# platform default), both stay terse: "Interrupting current task" and

# "⏳ Working — 12 min, terminal".

# busy_ack_detail: true



# What Enter does when Hermes is already busy (CLI and gateway platforms).

# interrupt: Interrupt the current run and redirect Hermes (default)

# queue: Queue your message for the next turn

# steer: Inject your message mid-run via /steer, arriving at the agent

# after the next tool call — no interrupt, no role violation.

# Falls back to 'queue' if the agent isn't running yet or if

# images are attached (steer only carries text).

# Ctrl+C (or /stop in gateway) always interrupts regardless of this setting.

# Toggle at runtime with /busy <interrupt|queue|steer>.

busy_input_mode: interrupt



# Background process notifications (gateway/messaging only).

# Controls how chatty the process watcher is when you use

# terminal(background=true, notify_on_complete=true) from Telegram/Discord/etc.

# concise: One-line status message on completion; failures include a short

# output tail (default)

# off: No watcher messages at all

# result: Only the final raw-output completion message

# error: Only the final raw-output message when exit code != 0

# all: Running output updates + final raw-output message

background_process_notifications: concise





# Play terminal bell when agent finishes a response.

# Useful for long-running tasks — your terminal will ding when the agent is done.

# Works over SSH. Most terminals can be configured to flash the taskbar or play a sound.

# true: Ring the terminal bell on each response

# false: Silent (default)

bell_on_complete: false



# Play terminal bell when a blocking prompt opens and waits on you:

# capture. Same mechanism as bell_on_complete (\a) — works over SSH.

# true: Ring whenever the agent is waiting for your input

# false: Silent (default)

bell_on_prompt: false



# Report OSC 7577 Program Resume commands to supporting terminals (when

# can restore the active Hermes session automatically.

# program_resume: true



# Show model reasoning/thinking before each response.

# When enabled, a dim box shows the model's thought process above the response.

# Toggle at runtime with /reasoning show or /reasoning hide.

# true: Show the reasoning box (CLI default)

# false: Hide reasoning (messaging platform default)

# show_reasoning: true



# line-by-line. Tool calls are still captured silently.

# false: Wait for the full response before rendering

# streaming: true



# Show [HH:MM] timestamps on user input and assistant response labels.

# timestamps: false



# ───────────────────────────────────────────────────────────────────────────

# Skin / Theme

# ───────────────────────────────────────────────────────────────────────────

# Customize CLI visual appearance — banner colors, spinner faces, tool prefix,

# response box label, and branding text. Change at runtime with /skin <name>.

#

# Built-in skins:

# default — Classic Hermes gold/kawaii

# ares — Crimson/bronze war-god theme with spinner wings

# mono — Clean grayscale monochrome

# slate — Cool blue developer-focused

# daylight — Bright light-mode theme

# warm-lightmode — Warm paper-tone light-mode theme

# poseidon — Sea-green/teal Olympian theme

# sisyphus — Earthy stone-and-moss theme

# charizard — Fiery orange dragon theme

#

# Custom skins: drop a YAML file in ~/.hermes/skins/<name>.yaml

# Schema (all fields optional, missing values inherit from default):

#

# name: my-theme

# description: Short description

# colors:

# banner_border: "#HEX" # Panel border

# banner_title: "#HEX" # Panel title

# banner_accent: "#HEX" # Section headers (Available Tools, etc.)

# banner_dim: "#HEX" # Dim/muted text

# banner_text: "#HEX" # Body text (tool names, skill names)

# ui_accent: "#HEX" # UI accent color

# response_border: "#HEX" # Response box border color

# spinner:

# waiting_faces: ["(⚔)", "(⛨)"] # Faces shown while waiting

# thinking_faces: ["(⚔)", "(⌁)"] # Faces shown while thinking

# thinking_verbs: ["forging", "plotting"] # Verbs for spinner messages

# wings: # Optional left/right spinner decorations

# - ["⟪⚔", "⚔⟫"]

# - ["⟪▲", "▲⟫"]

# branding:

# agent_name: "My Agent" # Banner title and branding

# welcome: "Welcome message" # Shown at CLI startup

# response_label: " ⚔ Agent " # Response box header label

# tool_prefix: "╎" # Tool output line prefix (default: ┊)

#

skin: default



# =============================================================================

# Model Aliases — short names for /model command

# =============================================================================

# Map short aliases to exact (model, provider, base_url) tuples.

# Used by /model tab completion and resolve_alias().

# Aliases are checked BEFORE the models.dev catalog, so they can route

# to endpoints not in the catalog (e.g. Ollama Cloud, local servers).

#

# An alias pointing at its own endpoint can carry that endpoint's

# whatever provider was active before the switch, which would send that

#

# model_aliases:

# opus:

# model: claude-opus-4-6

# provider: anthropic

# qwen:

# model: "qwen3.5:397b"

# provider: custom

# base_url: "https://ollama.com/v1"

# glm:

# model: glm-4.7

# provider: custom

# base_url: "https://ollama.com/v1"

# theta:

# model: theta-1

# provider: custom

# base_url: "https://theta.example.com/v1"



# =============================================================================

# Privacy

# =============================================================================

# privacy:

# # Redact PII from the LLM context prompt.

# # When true, phone numbers are stripped and user/chat IDs are replaced

# # with deterministic hashes before being sent to the model.

# # Names and usernames are NOT affected (user-chosen, publicly visible).

# # Routing/delivery still uses the original values internally.

# redact_pii: false



# =============================================================================

# Shell-script hooks

# =============================================================================

# Register shell scripts as plugin-hook callbacks. Each entry is executed as

# a subprocess (shell=False, shlex.split) with a JSON payload on stdin. On

# stdout the script may return JSON that either blocks the tool call or

# injects context into the next LLM call.

#

# Valid events (mirror hermes_cli.plugins.VALID_HOOKS):

# pre_tool_call, post_tool_call, pre_llm_call, post_llm_call,

# pre_api_request, post_api_request, on_session_start, on_session_end,

# on_session_finalize, on_session_reset, subagent_stop

#

# First-use consent: each (event, command) pair prompts once on a TTY, then

# is persisted to ~/.hermes/shell-hooks-allowlist.json. Non-interactive

# runs (gateway, cron) need --accept-hooks, HERMES_ACCEPT_HOOKS=1, or the

#

# See apps/docs/content/en/user-guide/features/hooks.md for the full JSON wire

# protocol and worked examples.

#

# hooks:

# pre_tool_call:

# - matcher: "terminal"

# command: "~/.hermes/agent-hooks/block-rm-rf.sh"

# timeout: 10

# post_tool_call:

# - matcher: "write_file|patch"

# command: "~/.hermes/agent-hooks/auto-format.sh"

# pre_llm_call:

# - command: "~/.hermes/agent-hooks/inject-cwd-context.sh"

# subagent_stop:

# - command: "~/.hermes/agent-hooks/log-orchestration.sh"

# post_llm_call:

# # async_rewake: run in the background; exit 2 wakes the idle session

# # with the hook's stderr (default timeout 3600, capped at 86400). After

# # max_consecutive_wakes (default 20) wakes with no message from you, the

# # model summarizes and asks you to confirm before the hook runs again.

# - command: "~/.hermes/agent-hooks/wait-for-inbox.sh"

# async_rewake: true

# timeout: 43200

#

# hooks_auto_accept: false





# =============================================================================

# Telemetry

# =============================================================================

# Shared metrics are disabled by default. When enabled, Hermes writes only

# allowlisted aggregate counters and immutable JSON

# packages under $HERMES_HOME/telemetry/shared_metrics.

# Packages include a random profile-scoped ID that stays stable until this

# directory is deleted. It is not derived from hardware, account, or host data.

# Successfully exported local history is retained for 30 days; pending deltas

# are retained until they can be exported.

# This profile-owned choice is not overridden by managed-scope configuration.

#

# Nothing is uploaded unless you also set `send: true`. That is a separate

# opt-in and requires `enabled`; it never turns collection on by itself.

# When sending is on:

# * only packages whose entire collection period falls within one

# continuous recorded consent window are ever sent. Consent windows open

# when you enable sending and close when you disable it, so data

# collected before you opted in — or during any gap between opt-ins —

# stays on this machine;

# * each package carries the profile-scoped ID as-is. It is a random UUID

# with no hardware, account, or host-derived content, and deleting the

# shared-metrics directory resets it.

# See docs/observability/relay-shared-metrics.md (Appendix A) for the full

# consent, identity, retention, and deletion decisions.

#

# Left commented on purpose: this file becomes a new install's config.yaml, and

# any value written here reads as an answer to the "Help improve Hermes?"

# question. Hermes writes your answer here when you give it (change it any time

# with `hermes setup telemetry`).

# telemetry:

# shared_metrics:

# enabled: false

# send: false

# # endpoint: https://telemetry.nousresearch.com/v1/telemetry





# =============================================================================

# Login Policy (credentials themselves live in auth.json / .env)

# =============================================================================

auth:

# Borrow and refresh the Codex CLI (~/.codex/auth.json) and Claude Code logins when Hermes has

# can log each other out; set false to make Hermes use only its own logins.

adopt_external_logins: true

# How `hermes auth add openai-codex` / `hermes model` sign in to OpenAI Codex.

# device_code (default) — open a URL and enter a code.

# browser — authorization-code + PKCE on http://localhost:1455/auth/callback (the redirect

# OpenAI registered for the Codex client) for organizations that disable the

# device-code grant; falls back to device code when that port is busy.

# `hermes auth add openai-codex --browser` opts in for a single login without changing this.

codex_login_flow: device_code





# =============================================================================

# Update Behavior

# =============================================================================

updates:

# Disable passive CLI/banner update checks with `hermes config set updates.check false`.

# Explicit `hermes update --check` and `hermes update` remain available.

check: true

# Backup taken before every `hermes update`:

# quick - snapshot of small critical state (pairing, cron jobs, config.yaml,

# .env, auth.json, profile databases) in state-snapshots/ (default)

# full - quick plus a zip of HERMES_HOME in backups/; slow on large homes

# off - no backup

# pre_update_backup: quick



# Number of pre-update backup zips to retain.

backup_keep: 5



# What non-interactive updates do with local source edits in the Hermes repo.

# Interactive terminal updates always prompt before restoring the autostash.

#

# stash - auto-stash before pull, then auto-restore after success (default)

# discard - drop the update-created stash after success; use only on managed

# installs where local source edits should not persist

non_interactive_local_changes: "stash"

_default_plugins_installed:

google
hermes-mobile-app-connector
qqbot
weixin




# =============================================================================

# Web Dashboard

# =============================================================================

# OAuth gate configuration for `hermes dashboard --host <non-loopback>`.

# The bundled Nous Portal plugin reads these on startup; settings here are

# the canonical surface. Each can be overridden by an environment variable:

#

# dashboard.oauth.client_id <- HERMES_DASHBOARD_OAUTH_CLIENT_ID

# dashboard.oauth.portal_url <- HERMES_DASHBOARD_PORTAL_URL

# dashboard.public_url <- HERMES_DASHBOARD_PUBLIC_URL

#

# Env wins when set to a non-empty value. This is what Fly.io's platform-

# bake a config.yaml into the image. Empty env values are treated as unset

#

# Local dev / on-prem deploys should typically set these via config.yaml

#

# dashboard:

# oauth:

# client_id: "" # agent:{instance_id}; Portal provisions this at deploy

# portal_url: "" # blank → default https://portal.nousresearch.com

#

# # Force the absolute base URL the OAuth callback (and any other public

# # URL the dashboard hands to external systems) is built from. Set this

# # for deploys behind reverse proxies that don't reliably forward

# # X-Forwarded-Host / X-Forwarded-Proto / X-Forwarded-Prefix (manual

# # nginx setups, on-prem ingresses, custom-domain Fly deploys without

# # full proxy header chains).

# #

# # When set, the value is the complete authority: scheme + host +

# # optional path prefix (e.g. "https://example.com/hermes"). The OAuth

# # callback URL becomes "<public_url>/auth/callback" — X-Forwarded-Prefix

# # is IGNORED on this code path because the operator has explicitly

# # declared the public URL and we no longer need to guess.

# #

# # Leave empty to use the existing proxy-header reconstruction (the

# # default — works on Fly.io out of the box).

# #

# # public_url: "https://example.com/hermes"

# #

# # Reverse proxies connecting from another container or host are not

# # trusted by default. Add only the proxy's exact IP address, or a bounded

# # CIDR for a dedicated proxy network, so X-Forwarded-Proto and

# # X-Forwarded-For can be honored. Loopback is always trusted. Wildcards

# # and /0 networks are rejected.

# #

# # trusted_proxies:

# # - "172.20.0.5"

# # # - "172.20.0.0/24" # dedicated network, if the IP is dynamic

#

# -----------------------------------------------------------------------------

# Self-hosted OIDC dashboard auth (generic OpenID Connect — Authentik,

# nous block above when gating the dashboard with your own identity provider.

# Each setting can be overridden by an environment variable:

#

# dashboard.oauth.self_hosted.issuer <- HERMES_DASHBOARD_OIDC_ISSUER

# dashboard.oauth.self_hosted.client_id <- HERMES_DASHBOARD_OIDC_CLIENT_ID

# dashboard.oauth.self_hosted.scopes <- HERMES_DASHBOARD_OIDC_SCOPES

#

# dashboard:

# oauth:

# provider: self-hosted

# self_hosted:

# issuer: "https://auth.example.com/application/o/hermes/" # required

# client_id: "hermes-dashboard" # required

# scopes: "openid profile email" # optional

#

# # OPTIONAL — set ONLY if your IDP registered the client as

# # IDP's discovery doc) IN ADDITION to PKCE. Leave unset for a public

# # (PKCE-only) client — the common case.

# #

# # in ~/.hermes/.env over putting it here in config.yaml.



# =============================================================================

# =============================================================================

# instead of storing them in ~/.hermes/.env. Only the manager's bootstrap

# (or your shell / desktop session); everything else rotates centrally.

# Failures never block startup — Hermes warns once and continues with

# whatever .env already had.

#

# Multiple sources can be enabled at once:

# map) beat "bulk" sources (whole-project dumps like Bitwarden BSM)

# - within a shape, the first source to claim a var wins; later claims

# are skipped with a startup warning (never a silent clobber)

# - a source's override_existing lets it beat .env/shell values, but

#

# # Optional explicit ordering of enabled sources.

#

# bitwarden:

# enabled: false

# project_id: "" # UUID of the BSM project to sync

# server_url: "" # "" = US Cloud; EU/self-hosted URL otherwise

# cache_ttl_seconds: 300 # 0 disables fresh caching

# encrypted_cache: # optional encrypted stale fallback

# enabled: false

# max_stale_seconds: 0 # 0 disables stale fallback

# override_existing: true # BSM values win over existing env

# auto_install: true # lazy-download bws into ~/.hermes/bin

#

# enabled: false

# # single `op read` at startup.

# env:

# account: "" # op --account shorthand; "" = default

# binary_path: "" # "" = resolve op via PATH; else absolute path

# cache_ttl_seconds: 300 # 0 disables BOTH cache layers

# override_existing: true # resolved values win over existing env

#

# # ---- Command helper (any CLI vault) --------------------------------------

# # pass, gpg, or a script that cats a tmpfs env file. Composes with the

# # sources above (enable any combination). POSIX-only (needs /bin/sh).

# # The helper must be fast and NON-interactive (hard timeout, 1 MiB cap);

# command:

# enabled: false

# helper_timeout_seconds: 3

# override_existing: false # .env/shell win by default

# # This runs ONCE per process at startup, so it cannot replace a credential

root@evknz:/home/evankece325/homelab/ai-stack#

Mode Chat Cepat di evknz AI sudah berjalan end-to-end — oc/subq-savant-1.4-free berhasil membalas normal (~68 tok) dan riwayat percakapan sudah tersimpan rapi.   
Screenshot 2026-12-20 015810.jpg

Untuk dua bug kecil yang terlihat di tangkapan layar (kita rapikan setelah Hermes beres):

⚠ Stream terputus: pada percobaan gemini/gemini-4-hydrogen tidak menampilkan detail penyebab setelah titik dua, kemungkinan karena str(exc) kosong saat terjadi timeout atau putus koneksi.

Badge oc/subq-savant-1.4-free → subq-savant-1.4-free menampilkan panah seolah terjadi fallback, padahal 9Router kemungkinan hanya memangkas prefix oc/ pada field model di respons.   
Screenshot 2026-12-20 015810.jpg

Di sisi hermes, status hermes /v1/models: 200 menunjukkan server API :8642 sudah hidup dan autentikasi HERMES_KEY lolos. Penyebab Hermes tadi menolak dengan pesan belum terhubung ke provider ada di /opt/data/config.yaml:

YAML
model:
  default: "anthropic/claude-opus-4.6"
  provider: "auto"
  base_url: "https://openrouter.ai/api/v1"
Nilai model.base_url masih mengarah ke OpenRouter (dan di Hermes, model.base_url diprioritaskan di atas routing provider), sedangkan model default-nya bukan model yang tersedia di 9router. (Catatan keamanan singkat untuk warning 0.0.0.0 + terminal.backend: local di log: port 8642 tidak di-publish ke host jadi tetap terisolasi di jaringan internal Docker, namun perintah yang dijalankan agent tetap dieksekusi langsung di dalam container hermes tanpa sandbox tambahan.)

Langkah Menghubungkan Hermes Agent ke 9router
Kita simpan API key di data/hermes/.env (chmod 600) supaya task latar belakang Hermes juga bisa membacanya, lalu daftarkan ninerouter sebagai named provider di providers: dan arahkan model.provider ke "custom:ninerouter". Untuk sekarang kita pakai oc/subq-savant-1.4-free karena sudah terbukti merespons — nanti mudah diganti ke Combo 9Router atau model lain yang stabil mendukung tool calling.   
Screenshot 2026-12-20 015810.jpg

Backup config.yaml, salin NINE_ROUTER_API_KEY ke data/hermes/.env, dan perbarui config.yaml
Perintah di bawah tidak menampilkan isi API key, menjaga kepemilikan file (uid:gid), dan memvalidasi YAML sebelum menulis file:

Bash
cd /home/evankece325/homelab/ai-stack
cp -a data/hermes/config.yaml data/hermes/config.yaml.bak

# Salin NINE_ROUTER_API_KEY dari .env root ke data/hermes/.env
touch data/hermes/.env
NR_LINE="$(grep -m1 '^NINE_ROUTER_API_KEY=' .env || true)"
if [ -z "$NR_LINE" ]; then
  echo "BATAL: NINE_ROUTER_API_KEY belum ada di .env root"
else
  grep -v '^NINE_ROUTER_API_KEY=' data/hermes/.env > data/hermes/.env.tmp || true
  printf '%s\n' "$NR_LINE" >> data/hermes/.env.tmp
  mv data/hermes/.env.tmp data/hermes/.env
  chown --reference=data/hermes/config.yaml data/hermes/.env
  chmod 600 data/hermes/.env
  echo "OK: data/hermes/.env keys -> $(cut -d= -f1 data/hermes/.env | grep -vE '^(#|$)' | tr '\n' ' ')"
fi

# Perbarui blok model: dan tambahkan providers.ninerouter di /opt/data/config.yaml
docker exec -i hermes python3 - <<'PY'
import os, re, yaml
from pathlib import Path

p = Path("/opt/data/config.yaml")
st = p.stat()
text = p.read_text(encoding="utf-8")

MODEL_ID = "oc/subq-savant-1.4-free"
BASE_URL = "http://9router:20128/v1"

lines = text.splitlines(keepends=True)
out = []
in_model = False
seen_default = seen_provider = seen_base = False
for line in lines:
    if re.match(r'^model:\s*($|#)', line):
        in_model = True
        out.append(line)
        continue
    if in_model and re.match(r'^[A-Za-z_][A-Za-z0-9_]*:\s*', line):
        if not seen_default:
            out.append(f'  default: "{MODEL_ID}"\n')
        if not seen_provider:
            out.append('  provider: "custom:ninerouter"\n')
        if not seen_base:
            out.append(f'  base_url: "{BASE_URL}"\n')
        in_model = False
        out.append(line)
        continue
    if in_model:
        if re.match(r'^  default:\s*', line):
            out.append(f'  default: "{MODEL_ID}"\n')
            seen_default = True
            continue
        if re.match(r'^  provider:\s*', line):
            out.append('  provider: "custom:ninerouter"\n')
            seen_provider = True
            continue
        if re.match(r'^  base_url:\s*', line):
            out.append(f'  base_url: "{BASE_URL}"\n')
            seen_base = True
            continue
        if re.match(r'^  api_key:\s*', line):
            continue  # pakai key_env di providers.ninerouter agar tidak duplikat
    out.append(line)

if in_model:
    if not seen_default:
        out.append(f'  default: "{MODEL_ID}"\n')
    if not seen_provider:
        out.append('  provider: "custom:ninerouter"\n')
    if not seen_base:
        out.append(f'  base_url: "{BASE_URL}"\n')

new_text = "".join(out)

if not re.search(r'^providers:\s*($|#|\{)', new_text, re.M):
    new_text = new_text.rstrip() + (
        "\n\nproviders:\n"
        "  ninerouter:\n"
        f'    base_url: "{BASE_URL}"\n'
        '    key_env: "NINE_ROUTER_API_KEY"\n'
        '    api_mode: "chat_completions"\n'
    )
elif re.search(r'^providers:\s*\{\s*\}\s*$', new_text, re.M):
    new_text = re.sub(
        r'^providers:\s*\{\s*\}\s*$',
        (
            "providers:\n"
            "  ninerouter:\n"
            f'    base_url: "{BASE_URL}"\n'
            '    key_env: "NINE_ROUTER_API_KEY"\n'
            '    api_mode: "chat_completions"'
        ),
        new_text,
        count=1,
        flags=re.M,
    )

parsed = yaml.safe_load(new_text)
assert isinstance(parsed, dict), "YAML bukan dict"

tmp = p.with_suffix(".yaml.tmp")
tmp.write_text(new_text, encoding="utf-8")
os.chown(tmp, st.st_uid, st.st_gid)
os.chmod(tmp, st.st_mode & 0o777)
os.replace(tmp, p)

print("MODEL:", parsed.get("model"))
print("PROVIDERS:", parsed.get("providers"))
PY
Verifikasi: Output mencetak daftar nama key .env yang memuat NINE_ROUTER_API_KEY, baris MODEL: berisi oc/subq-savant-1.4-free + custom:ninerouter + [http://9](http://9)router:20128/v1, serta PROVIDERS: berisi ninerouter. (Jika yaml.safe_load gagal—misalnya karena indentasi plugins.enabled di file asli—config.yaml tidak jadi ditimpa; tempelkan pesan errornya bersama sed -n '80,105p' data/hermes/config.yaml.)

Restart hermes, tunggu :8642 siap, lalu uji chat hermes-agent

Bash
docker restart hermes
for i in $(seq 1 20); do
  if docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); urllib.request.urlopen(req, timeout=3)" >/dev/null 2>&1; then
    echo "hermes siap di percobaan ke-$i"
    break
  fi
  sleep 2
done

docker exec hermes hermes config check 2>&1 | tail -n 20

docker exec -i custom-chat python - <<'PY'
import json, os, urllib.error, urllib.request
req = urllib.request.Request(
    "http://hermes:8642/v1/chat/completions",
    data=json.dumps({
        "model": "hermes-agent",
        "messages": [{"role": "user", "content": "balas 1 kata: OK"}],
    }).encode("utf-8"),
    headers={
        "Authorization": f"Bearer {os.getenv('HERMES_KEY', '')}",
        "Content-Type": "application/json",
    },
)
try:
    with urllib.request.urlopen(req, timeout=60) as r:
        print("hermes chat:", r.status, r.read().decode("utf-8", "ignore")[:350])
except urllib.error.HTTPError as e:
    print("hermes chat ERR:", e.code, e.read().decode("utf-8", "ignore")[:350])
except Exception as e:
    print("hermes chat EXC:", type(e).__name__, e)
PY
Verifikasi: hermes siap tampil tanpa ConnectionRefusedError, hermes config check tidak mengeluhkan provider, dan hermes chat: 200 mengembalikan balasan OK (bukan lagi peringatan Hermes is not connected to any AI provider yet).

Uji mode Agent di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Klik + Obrolan Baru, aktifkan tombol Agent di sebelah dropdown model, lalu kirim pesan tes singkat seperti halo, sebutkan mode kamu sekarang.
Verifikasi: Balasan Hermes mengalir normal di antarmuka web dan tetap tersimpan setelah F5.

Kalau di langkah 2 hermes chat sudah 200, berikutnya kita bisa langsung bereskan dua bug kecil tampilan tadi sekaligus rapikan fallback model 9router — tempelkan hasil langkah 1–2 jika ada error atau pesan provider yang masih menolak.

tolong lanjutkan dan juga ada bug ui, tolong bereskan juga bug ini

Kabar bagus: Hermes Agent sudah berhasil terhubung ke 9Router dan berjalan normal — di tangkapan layar terbaru, mode Agent sudah membalas memakai oc/subq-savant-1.4-free (hermes-agent ~34 tok) dengan indikator ● 9Router dan ● Hermes sama-sama hijau. Artinya, baik Chat Cepat maupun Agent sudah hidup end-to-end.   
image_f4e5d8.jpg
+ 2

Penyebab Bug UI yang Terlihat
Bug utama di tangkapan layar terbaru terlihat jelas jika dibandingkan dengan dua tangkapan layar sebelumnya:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 126 dari 151
FILE-INI          : part_126_dari_151.md
KATA-GLOBAL       : #533,165 s.d. #537,753 dari 650,101 kata
SHA256-ISI        : e64aeb8613b3
ID-KELUAR         : [BATAS-126]  --> cocokkan dengan ID-MASUK di awal part_127_dari_151.md
BERLANJUT-KE      : part_127_dari_151.md (dimulai di kata global #537,754)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... Bug utama di tangkapan layar terbaru terlihat jelas jika dibandingkan dengan dua tangkapan layar sebelumnya:"
AWAL-BAGIAN-BARU  : "Saat isi chat masih pendek, footer profil Shota / ADMIN di kiri bawah dan seluruh ..."
=============================================================== -->
