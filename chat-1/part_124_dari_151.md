<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 124 dari 151
FILE-INI          : part_124_dari_151.md
KATA-GLOBAL       : #523,979 s.d. #528,570 dari 650,101 kata (4,592 kata)
SHA256-ISI        : ca1265c68b7e
ID-MASUK          : [BATAS-123]  <-- cocokkan dengan ID-KELUAR di akhir part_123_dari_151.md
TERSAMBUNG-DARI   : part_123_dari_151.md (berakhir di kata global #523,978)
AKHIR-BAGIAN-LALU : "... a # # directory listed here. In other checkouts, such as a repository the agent"
AWAL-BAGIAN-INI   : "# # cloned, only servers that run no project code start (pinned to # # ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
# # cloned, only servers that run no project code start (pinned to

# # Hermes-side tools) and the npx tsc / rustfmt lint fallbacks are skipped.

# trusted_workspaces:

# - ~/code/my-app



# =============================================================================

# Browser Tool Configuration

# =============================================================================

browser:

# Inactivity timeout in seconds - browser sessions are automatically closed

# after this period of no activity between agent loops (default: 120 = 2 minutes)

inactivity_timeout: 120



# Local Chromium for browser_exec. Empty executable_path = pm's chromium

# (`hermes pm install chromium`), the Docker image's build, or a system

# chromium where pm builds none (Termux). user_data_dir keeps one persistent

# profile for every local session (empty = a throwaway profile per session).

# executable_path: ""

# user_data_dir: ""

# chromium_args: ["--lang=de"]



# With a cloud provider (Browserbase, Browser Use, ...), LAN/localhost URLs

# open in a local Chromium sidecar on this host instead. The sidecar ignores

# security.allow_private_urls (like the plain local Chromium, it reaches what

# the terminal reaches); set false to refuse private URLs instead.

# auto_local_for_private_urls: true



# =============================================================================

# Tool Loop Guardrails

# =============================================================================

# Soft warnings are enabled by default. They append guidance to repeated failed

# or non-progressing tool results but still let the tool execute. Hard stops stay

# opt-in for interactive CLI/TUI/Desktop/ACP sessions, but default on for unattended

# gateway/cron sessions where nobody is present to interrupt a model that

# ignores loop warnings.

tool_loop_guardrails:

warnings_enabled: true

hard_stop_enabled: false

non_interactive_hard_stop_enabled: true

warn_after:

exact_failure: 2

same_tool_failure: 3

idempotent_no_progress: 2

hard_stop_after:

exact_failure: 5

same_tool_failure: 8

idempotent_no_progress: 5



# =============================================================================

# Context Compression (Auto-shrinks long conversations)

# =============================================================================

# When conversation approaches model's context limit, middle turns are

# automatically summarized to free up space while preserving important context.

#

# HOW IT WORKS:

# 3. Protects first 3 turns (system prompt, initial request, first response)

# 4. Protects last N turns (default 20 messages = ~10 full turns of recent context)

# 5. Summarizes middle turns using a fast/cheap model

# 6. Inserts summary as a user message, continues conversation seamlessly

#

# Post-compression tail budget is target_ratio × threshold × context_length:

#

compression:

# Enable automatic context compression (default: true)

# Set to false if you prefer to manage context manually or want errors on overflow

enabled: true



# Fail closed before lossy compaction unless an active memory provider that

# implements the pre-compress checkpoint contract (API v2) confirms its

# durable checkpoint (default: false). With this on and no checkpoint, the

# compaction attempt errors with BLOCKED_MISSING_PREREQUISITE and the

# uncompressed transcript is preserved for a later retry. The gate binds to

# every compaction authority the host runs: server-side native compaction

# (codex_responses_native) is suppressed while armed, post-turn

# micro-compaction is forced off (no checkpoint hook in its path), the

# call site, and the codex_app_server API mode is refused at agent init (the

# codex agent compacts its own thread — no checkpoint can be guaranteed

# there). Not covered: a plugin context engine that removes or rewrites

# host-transcript messages outside compress() (from on_turn_complete(),

# say); the host cannot checkpoint that path and does not refuse such an

# engine yet. Only enable it with a checkpoint-capable provider configured

# — see apps/docs/content/en/developer-guide/memory-provider-plugin.md

# ("Pre-Compress Checkpoints").

checkpoint_required: false



# Opt-in compression progress notices on chat platforms (default: false).

# By design, routine automatic compression is SILENT on human-facing chat

# gateways (Telegram, Discord, Slack, ...) — it happens in the background

# with server-side logging only. Set true to also deliver the routine

# progress statuses (compacting started, preflight/pre-API compression,

# idle compaction, retry progress, and the compaction-complete notice) to

# chat platforms. Unrelated operational noise (auxiliary model failures,

# provider retry chatter) stays suppressed either way, and compression

# FAILURE notices + manual /compress feedback are always visible

# regardless of this setting. (#52995)

progress_notices: false



# Trigger compression at this % of model's context limit (default: 0.50 = 50%)

# Lower values = more aggressive compression, higher values = compress later

# Models with context windows below 512K are floored at 0.75 (raise-only) so

# compaction doesn't fire with half the window still free; set above 0.75 to override.

threshold: 0.50



# name (longest match wins). Useful when some models need different compaction

# points — e.g. a 1M-context model can compress later (0.30) while a 128K

# model needs to compress earlier (0.60). The small-context floor (75% for

# <512K models) still applies on top of per-model overrides.

# model_thresholds:

# "glm-5.2": 0.40

# "claude-sonnet": 0.35

# "gpt-5": 0.30



# When set, compression fires at the LOWER of the ratio-based threshold and this

# cap above the window is a no-op. Survives model switches and fallback activations.



# Existing Codex gpt-5.5 behavior: raise Hermes' compaction trigger to 85%

# for the ChatGPT Codex OAuth route. Set false to opt back down to threshold.

codex_gpt55_autoraise: true



# Fraction of the threshold to preserve as recent tail (default: 0.20 = 20%)

# e.g. 20% of 50% threshold = 10% of total context kept as recent messages.

# Range: 0.10 - 0.80

target_ratio: 0.20



# Number of most-recent messages to always preserve (default: 20 ≈ 10 full turns)

# Higher values keep more recent conversation intact at the cost of more aggressive

# compression of older turns.

protect_last_n: 20



# Minimum number of REAL (actionable) user messages guaranteed to survive in

# the uncompressed tail (default: 1 = the existing single last-user anchor,

# behavior-preserving). Raise to e.g. 3 to keep the last 3 real user turns

# platform echoes, compaction handoffs, and synthetic continuation rows never

# cut back; the guarantee wins over the budget by design.

min_tail_user_messages: 1



# Compression retry rounds before a turn gives up with "max compression

# attempts reached" (default: 3, same as the previous hardcoded value).

# Raise (e.g. 6) for tool-schema-heavy sessions where 3 rounds cannot bring

# the request estimate under the threshold. Validated >= 1, hard cap 10.

max_attempts: 3



# Codex app-server (codex CLI runtime) thread-compaction mode. The codex

# agent owns the real thread context on this runtime, so Hermes' summarizer

# cannot shrink it — compaction goes through the app server instead.

# native = let Codex decide when to compact its own thread (default)

# hermes = let Hermes threshold trigger Codex thread/compact/start

# off = Hermes will not auto-trigger compaction; Codex may still compact natively

codex_app_server_auto: native



# auto: request server-side compaction on official Codex OAuth only, for all

# models including -900k aliases. true also opts in on eligible direct API

# routes (gpt-5.6). false keeps Hermes summaries. Local compression remains

# available if the server rejects compaction or returns no checkpoint.

codex_responses_native: auto



# safety margin. For example, a local trigger of 765000 selects 756808.

# A positive integer stays absolute and only clamps downward when needed so

# the server compacts first. Invalid values use this automatic behavior. If

# the local trigger is unavailable, automatic mode uses 200000.

codex_responses_compact_threshold:



# Number of non-system messages to protect at the head of the transcript, in

# ADDITION to the system prompt (which is always implicitly protected).

# Head messages are NEVER summarized — they survive every compression

# indefinitely. This gives stable early context for short/medium sessions,

# but in long-running sessions that rely on rolling compaction the pinned

# opening turns may not match how you want the session framed over time.

# Set to 0 to preserve ONLY the system prompt (plus the rolling summary

# and recent tail) — the cleanest configuration for long-running sessions.

# Default 3 preserves the system prompt plus the first three non-system

# head messages, matching the pre-feature behaviour.

protect_first_n: 3



# Idle compaction (default: 0 = disabled). When > 0, a session that resumes

# after at least this many seconds of inactivity compacts its accumulated

# history up front, before the first reply, so a long-lived thread you come

# back to later doesn't re-read its full stale context on every turn.

# Time-based, so it complements (does not replace) the size-based `threshold`

# above. It is skipped when the context is already small (at or below the

# post-compression target = threshold × target_ratio), so it never wastes a

# summarization on a short idle thread. Example: 1800 = compact after 30 min idle.

idle_compact_after_seconds: 0



# Gateway session-hygiene turn-hold budget (default: 10). Max seconds an

# arriving user turn is held while a still-streaming hygiene summary

# finishes. Distinct from hygiene_timeout_seconds (compressor inactivity

# budget): this bounds user-visible latency so chat transports (Telegram

# ~30s) do not drop a silent connection. On expiry the turn proceeds

# uncompressed; the detached worker keeps its commit admission (when the

# commit is watermark-fenced) and the summary is adopted at the next safe

# boundary. Thinking-model summarizers often need longer than 10s to emit

# time-to-first-content) only if you want THIS turn to wait for the

# compression instead of adopting it one turn late.

hygiene_max_turn_hold_seconds: 10



# for a deterministic, no-LLM prune of OLD tool-result payloads, run

# independently of `threshold` above. On large-window models (512K/1M) the

# ratio threshold rarely fires, so bulky tool outputs (terminal dumps, file

# reads, web extracts) ride along in history and get re-billed every turn.

# results, summarizes older oversized ones, and truncates large tool-call

# arguments — protecting the most recent `protect_last_n` messages and never

# calling the model. Try 48000 to enable. Built-in compressor engine only;

# other context engines inherit a safe no-op.

# NOTE: a committed prune rewrites already-sent history, which invalidates

# the provider's prompt-cache prefix — the min_reclaim gate below keeps

# those cache breaks episodic (like a compression boundary) instead of

# per-turn.



# The prune's summarize pass only touches tool results larger than this many

# characters (clamped to >= 200 so a generated summary can't be

# re-summarized). Default 8000.

proactive_prune_min_result_chars: 8000



# (measured on the pruned output). This is the prompt-cache hysteresis gate:

# one meaningful, amortized cache break per batch of stale tool output

# instead of a tiny break on every tool iteration. 0 = commit any non-zero

# prune. Default 4096.



# To pin a specific model/provider for compression summaries, use the

# auxiliary section below (auxiliary.compression.provider / model).



# =============================================================================

# Tool-result budget (optional)

# =============================================================================

# Controls when a large tool result is spilled to disk (full output saved to

# $HERMES_HOME/cache/spillover, preview + path kept in context). MCP tool

# results (tools named mcp_*) spill at a tighter 50,000-char threshold than

# the generic 100K default: MCP servers routinely return un-paginated 20-50K

# payloads that bloat context and slow every subsequent turn. Nothing is

# lost — the full result is on disk and readable with read_file.

#

# tool_budget:

# mcp_result_size_chars: 50000 # per-result spillover threshold for mcp_* tools



# =============================================================================

# Anthropic prompt caching TTL

# =============================================================================

# When prompt caching is active (Claude via OpenRouter or native Anthropic),

# Anthropic supports two TTL tiers for cached prefixes: "5m" and "1h". The

# default "auto" picks per session: "1h" when a person types the turns (CLI,

# TUI, Desktop, messaging), "5m" for subagents, cron, one-shots, webhooks,

# Kanban, the API server and batch runs. "off" (or false/none/disabled/no)

# turns prompt caching off entirely; any other unrecognised value means "5m".

#

# prompt_caching:

# cache_ttl: "auto" # or pin "5m" / "1h" for every session, or "off"



# =============================================================================

# Auxiliary Models (Advanced — Experimental)

# =============================================================================

# Hermes uses lightweight "auxiliary" models for side tasks: image analysis,

# browser screenshot analysis, web page summarization, TTS audio-tag insertion,

# and context compression.

#

# By default these use Gemini Flash via OpenRouter or Nous Portal and are

# auto-detected from your credentials. You do NOT need to change anything

# here for normal usage.

#

# WARNING: Overriding these with providers other than OpenRouter or Nous Portal

# is EXPERIMENTAL and may not work. Not all models/providers support vision,

# produce usable summaries, or accept the same API format. Change at your own

# risk — if things break, reset to "auto" / empty values.

#

# Each task has its own provider + model pair so you can mix providers.

# For example: OpenRouter for vision (needs multimodal), but your main

# local endpoint for compression (just needs text).

#

# Provider options:

# "auto" - Best available: OpenRouter → Nous Portal → main endpoint (default)

# "nous" - Force Nous Portal (requires: hermes auth add nous)

# "codex" - Force Codex OAuth (requires: hermes model → Codex).

# Uses gpt-5.3-codex which supports vision.

# Works with OpenAI API, local models, or any OpenAI-compatible

#

# Model: leave empty to use the provider's default. When empty, OpenRouter

# uses "google/gemini-3-flash-preview" and Nous uses "gemini-3-flash".

# Other providers pick a sensible default automatically.

#

# Native vision embeds (vision_analyze / browser screenshots when the MAIN model

# is vision-capable) ride conversation history and are re-sent on every later

# API call, so both knobs below bound recurring cost:

#

# vision:

# # Byte budget for one embedded image (clamped 64 KiB..4 MiB). Raise it for

# # dense phone screenshots of tables that read as "unreadable" at 256 KB.

# embed_target_bytes: 262144

# # How often vision_analyze may embed the SAME image (region crops included)

# # per session. Unset = 3 inside delegated subagents, unlimited for the main

# # agent; a number applies everywhere; 0 = unlimited.

# max_calls_per_image: 3

# # Newest user images re-sent on turns rebuilt from the session DB (API server,

# # --resume) when the model takes images natively; 0 = off. Older images drop

# # in whole batches of this size, so the cached prefix changes once per batch.

# replay_recent_images: 3

#

# auxiliary:

# # Image analysis: vision_analyze tool + browser screenshots

# vision:

# provider: "auto"

# model: "" # e.g. "google/gemini-2.5-flash", "openai/gpt-4o"

# timeout: 30 # LLM API call timeout (seconds)

# download_timeout: 30 # Image HTTP download timeout (seconds)

# # Increase for slow connections or self-hosted image servers

# reasoning_effort: "" # Per-task thinking level: none, minimal, low, medium,

# # high, xhigh, max, ultra. Empty = provider default.

# # Works on every auxiliary task block (vision,

# # web_extract, compression, title_generation, curator,

# # background_review, moa_reference, ...). Example: run

# # compression at "low" and vision at "none" to cut

# # side-task latency/cost on reasoning models.

#

# # Web page scraping / summarization + browser page text extraction

# web_extract:

# provider: "auto"

# model: ""

# reasoning_effort: "low"

#

# # Gemini 3.1 TTS hidden audio-tag insertion

# tts_audio_tags:

# provider: "auto" # empty model = your main chat model

# model: ""

# timeout: 30

#

# # Automatic session title generation after the first exchange

# title_generation:

# enabled: true # set false to disable auto-title generation

# model_upgrade_enabled: true # set false to keep the instant derived title and skip the model call

# provider: "auto"

# model: ""

# timeout: 30

# language: "" # empty = match the user's language; or e.g. "English"

#

# # Session search — summarizes matching past sessions

# session_search:

# provider: "auto"

# model: ""

# timeout: 30

# max_concurrency: 3 # Limit parallel summaries to reduce request-burst 429s

# extra_body: {} # Provider-specific OpenAI-compatible request fields

# # Example for providers that support request-body

# # reasoning controls:

# # extra_body:

# # enable_thinking: false

# # Some vLLM/Qwen deployments expect this nested:

# # extra_body:

# # chat_template_kwargs:

# # enable_thinking: false

#

# # Auto-generated short session titles after the first exchange.

# # Each active Discord/Telegram channel can spawn a background title

# # call. Cap concurrency to keep retries during provider incidents

# # from amplifying the request burst. Leave unset for legacy behavior

# # (unlimited).

# title_generation:

# provider: "auto"

# model: ""

# # max_concurrency: 2 # Optional: cap simultaneous title calls

#

# # Context compression — summarizes long sessions to shrink the prompt.

# # Heavy and often hits the slowest provider chain. Setting a small

# # cap prevents many sessions from compressing simultaneously during

# # provider degradation. Leave unset for legacy behavior (unlimited).

# compression:

# provider: "auto"

# model: ""

# # max_concurrency: 2 # Optional: cap simultaneous compression calls

# # no_progress_timeout: 60 # Codex/Responses-only: seconds a stream may go without a

# # substantive event before it fails fast (default: 60).

# # Independent of "timeout" above (the overall request

# # budget) — raising "timeout" alone does not widen this

# # window. Each substantive event re-arms it; a slow but

# # progressing reasoning/summary stream is not affected.

#

# # Post-turn memory/skill self-improvement review fork. Runs after a turn

# # when the nudge intervals fire; writes skills/memories in a daemon thread.

# # Usage is recorded under session_model_usage task='background_review'.

# background_review:

# enabled: true # false = skip automatic forks (/refine still works)

# provider: "auto" # or pin a cheaper model (see memory.md)

# model: ""



# =============================================================================

# Persistent Memory

# =============================================================================

# Bounded curated memory injected into the system prompt every session.

# Two stores: MEMORY.md (agent's notes) and USER.md (user profile).

# Character limits keep the memory small and focused. The agent manages

# pruning -- when at the limit, it must consolidate or replace entries.

# Disabled by default in batch_runner.

#

memory:

# Agent's personal notes: environment facts, conventions, things learned

memory_enabled: true



# User profile: preferences, communication style, expectations

user_profile_enabled: true



# External prefetch only: opt in to head/tail previews using hooks.output_spill.

# Defaults to keeping the full provider-ranked recall. Restart to apply changes.

prefetch_spill_enabled: false





# Periodic memory nudge: remind the agent to consider saving memories

# every N user turns. Set to 0 to disable. Only active when memory is enabled.

nudge_interval: 10 # Nudge every 10 user turns (0 = disabled)



# =============================================================================

# Session Continuity (Messaging Platforms)

# =============================================================================

# Conversations persist across inactivity and daily boundaries. Use /new or

# /reset explicitly; context compression manages long conversations.



# Maximum number of simultaneously active chat sessions across CLI, TUI,

# dashboard chat, and messaging gateway. Set to null, 0, or omit to allow

# unlimited concurrent sessions. When the limit is reached, new sessions get a

# clean error while existing active sessions keep their normal behavior. This

# is a best-effort single-host/profile runtime guard; Hermes fails open if the

# local runtime lease registry cannot be read or locked.

max_concurrent_sessions:



# When true, group/channel chats use one session per participant when the platform

# provides a user ID. This is the secure default and prevents users in the same

# explicitly want one shared "room brain" per group/channel.

group_sessions_per_user: true



# =============================================================================

# Native Hosted-Room Discussion Limits

# =============================================================================

# Shared ceilings per discussion across all members, applied to all native hosted

# rooms (not Desktop renderer/mirrored rooms). Positive integers only: no 0,

# unlimited, null, booleans, strings, or floats; an invalid value is logged and

# Set in the root owner's config.yaml beside shared-state.db, not a member's

# profile config. Read once at startup; refresh every server process sharing the

# room database to apply (not just the service the client connects to).

# For a larger discussion budget, use max_rounds: 6 and max_messages: 30.

hosted_rooms:

discussion:

max_rounds: 3

max_messages: 10 # Total visible bot replies, not per member



# =============================================================================

# Session Storage Retention (state.db)

# =============================================================================

# ~/.hermes/state.db keeps every session, message, and tool call, plus the

# FTS5 search indexes. Auto-pruning is OFF by default; when enabled, at

# CLI/gateway/cron startup (at most once per min_interval_hours) Hermes deletes

# ENDED sessions whose last activity is older than retention_days. While

# auto_prune is unset, Hermes asks once when the disk holding state.db runs

# low (/autoprune on|off|later answers it). Open, pinned, and in-progress sessions are never

# deleted. Stale automation sessions (cron/kanban/subagent/one-shot CLI) whose

# process died without closing them are first *closed*, then aged through a

# further full retention window before removal.

#

# After a prune that removed rows, VACUUM reclaims disk space only when both

# the time throttle (min_vacuum_interval_days) has elapsed AND more than 25%

# of the file's pages are reclaimable — a dense database never pays for a full

# rewrite to reclaim a few MB.

#

# A CLI/TUI/Desktop session left with no viewer (a killed terminal, a dropped

# connection, a gateway restart) is ended by the gateway orphan_end_grace_s

# seconds later, once its running turn settles. It stays resumable, and a viewer

# that comes back within the grace keeps it open. 0 never ends it. After a

# restart it also waits out the rest of 6h since the session's last activity.

# It replaces dashboard.ws_orphan_reap_grace_s / startup_orphan_sweep for these

# sessions; while it is unset, their opt-outs (0 / false) still turn it off.

#

# Uncomment to change the defaults shown; auto_prune: true bounds the file,

# auto_prune: false keeps every ended session and silences the low-disk prompt.

# sessions:

# auto_prune: false

# retention_days: 90

# vacuum_after_prune: true

# min_vacuum_interval_days: 30

# min_interval_hours: 24

# orphan_end_grace_s: 300



# Optional direct endpoint for autonomous Bot Mode rooms spanning gateways.

# Leave unset for the safe default: Desktop coordinates cross-gateway rooms and

# same-gateway rooms can still continue on their own. Set this only to the

# public HTTPS base URL that another trusted Hermes gateway can reach. The API

# Network access should still be limited to the peer gateways (for example with

# your VPN or firewall).

# Plain HTTP is accepted only for loopback testing; every reachable peer URL

# must use HTTPS.

#

# gateway:

# room_link_url: "https://hermes.example.net"

#

# The equivalent environment override is HERMES_ROOM_LINK_URL. After changing

# it, restart the gateway and reopen New Group Chat > Advanced; Hermes will

# re-check the selected gateways automatically.



# Startup sweep of session rows orphaned by a dead gateway process.

# The normal disconnect cleanup runs on an in-process grace timer, so a

# gateway restart (update, crash, systemd) leaves those rows permanently

# "active". On every gateway boot — stdio TUI *and* the desktop/dashboard

# WS sidecar — tui/desktop/subagent rows whose start time AND newest

# message are both older than the session TTL (HERMES_TUI_SESSION_TTL_S,

# default 6h) are closed with end_reason "startup_orphan_reap".

# Messaging-platform sessions (Telegram, Discord, ...) are never touched;

# live in-memory sessions are excluded; swept sessions stay resumable.

#

# dashboard:

# startup_orphan_sweep: true



# ─────────────────────────────────────────────────────────────────────────────

# API Server — per-client model routing

# ─────────────────────────────────────────────────────────────────────────────

# Route different API clients to different models/providers on a single

# Hermes deployment. Clients choose a backend by sending a specific string

# as the OpenAI ``model`` field. Unmapped model values fall back to the

# global model configured in the ``model:`` section above, and an explicit

# session /model override always wins over a route.

#

# Configure via the ``platforms.api_server.extra.model_routes`` gateway

# config block:

#

# platforms:

# api_server:

# enabled: true

# extra:

# model_routes:

# # Xiaozhi clients send model="minimax-m2" → routed to MiniMax via OpenRouter

# minimax-m2:

# model: "minimax/minimax-m1"

# provider: "openrouter" # optional — overrides global provider

# # base_url: "https://..." # optional — per-route base URL

# # GPT clients keep their own alias

# gpt-5:

# model: "openai/gpt-5"

# provider: "openrouter"

#

# Configured aliases are automatically listed by GET /v1/models so clients

# can discover them without manual coordination. Caller authentication is

# unchanged: every request still authenticates with the global API server



# ─────────────────────────────────────────────────────────────────────────────

# Gateway Streaming

# ─────────────────────────────────────────────────────────────────────────────

# Disabled by default — enable to try the streaming UX on Telegram/Discord/Slack.

# For Telegram, partial edits are sent as plain text and only the final edit uses MarkdownV2.

streaming:

enabled: false

# transport: edit # "edit" = progressive editMessageText

# edit_interval: 0.3 # seconds between message edits

# buffer_threshold: 40 # chars before forcing an edit flush

# cursor: " ▉" # cursor shown during streaming



# =============================================================================

# Skills Configuration

# =============================================================================

# Skills are reusable procedures the agent can load and follow. The agent can

# also create new skills after completing complex tasks.

#

skills:

# Nudge the agent to create skills after complex tasks.

# Every N tool-calling iterations, remind the model to consider saving a skill.

# Set to 0 to disable.

creation_nudge_interval: 15



# External skill directories — share skills across tools/agents without

# copying them into ~/.hermes/skills/. Each path is expanded (~ and ${VAR})

# and resolved to an absolute path. External dirs are read-only: skill

# creation always writes to ~/.hermes/skills/. Local skills take precedence

# when names collide.

# external_dirs:

# - ~/.agents/skills

# - /home/shared/team-skills



# =============================================================================

# Agent Behavior

# =============================================================================

agent:

# Maximum tool-calling iterations per conversation (default: unlimited).

# A positive number caps each turn; stuck runs are stopped by the

# inactivity guards instead of a fixed cap.

# max_turns: 500



# Inactivity timeout for gateway agent runs (seconds, 0 = unlimited).

# The agent can run indefinitely when actively calling tools or receiving

# API responses. Only fires after the agent has been idle for this duration.

# gateway_timeout: 1800



# resolved session lease. On expiry Hermes rejects this inbound message and

# asks the user to resend rather than running it without serialization.

# Non-positive values fall back to the 5-second default.

# gateway_turn_lease_timeout: 5



# Staged warning: send a warning before escalating to full timeout.

# Fires once per run when inactivity reaches this threshold (seconds).

# Set to 0 to disable the warning.

# gateway_timeout_warning: 900



# Session stall watchdog (seconds). When a busy session has a pending

# inbound follow-up and the agent activity clock is idle this long, the

# gateway logs a WARNING and notifies the user to try /new. Does not kill

# the turn (see gateway_timeout). 0 = disable. Default 300.

# session_stall_timeout: 300



# Transcript-sanitiser repeated-heal escalation (#96870). The pre-send

# sanitiser silently repairs empty non-final turns on the wire copy; after

# this many heal passes within a 10-minute session window Hermes logs one

# ERROR (with session id + heal pattern) and sends a ONE-TIME out-of-band

# notice to the user suggesting /debug share or `hermes doctor`. The notice

# goes through the status channel only — conversation context and prompt

# caching are untouched. Set 0 to disable escalation (per-window WARNINGs

# still fire). Default 3.

# sanitizer_heal_escalation_threshold: 3



# Related in-agent compression timeouts (they live under the top-level

# compression: block, shown here for discoverability next to the stall

# watchdog they complement — a hung compression is a common stall cause):

# compression:

# context_timeout_seconds: 120 # inactivity budget for in-agent

# # compress_context (0 = disable)

# context_total_ceiling_seconds: 600 # absolute cap on the pre-commit

# context_hard_ceiling_seconds: 0 # opt-in limit prompt reading can't

# # extend (0 = off)



# Graceful drain timeout for gateway stop/restart (seconds).

# Default 0 = no drain: a restart interrupts in-flight agents immediately,

# cleans up, and exits. Set a positive value only if you want a grace

# window on /restart, and keep it well under systemd's TimeoutStopSec.

# restart_drain_timeout: 0



# Floor under the same drain for cron jobs and api_server (/v1) runs

# (seconds). Default 30.

# restart_drain_timeout above is written for chat turns, which are cheap to

# interrupt: the user is told the gateway is restarting and the session

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 124 dari 151
FILE-INI          : part_124_dari_151.md
KATA-GLOBAL       : #523,979 s.d. #528,570 dari 650,101 kata
SHA256-ISI        : ca1265c68b7e
ID-KELUAR         : [BATAS-124]  --> cocokkan dengan ID-MASUK di awal part_125_dari_151.md
BERLANJUT-KE      : part_125_dari_151.md (dimulai di kata global #528,571)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... cheap to # interrupt: the user is told the gateway is restarting and the session"
AWAL-BAGIAN-BARU  : "# resumes on their next message. A cron run has no such safety net — ..."
=============================================================== -->
