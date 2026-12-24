<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 125 dari 151
FILE-INI          : part_125_dari_151.md
KATA-GLOBAL       : #528,571 s.d. #533,164 dari 650,101 kata (4,594 kata)
SHA256-ISI        : 890fae35bf11
ID-MASUK          : [BATAS-124]  <-- cocokkan dengan ID-KELUAR di akhir part_124_dari_151.md
TERSAMBUNG-DARI   : part_124_dari_151.md (berakhir di kata global #528,570)
AKHIR-BAGIAN-LALU : "... cheap to # interrupt: the user is told the gateway is restarting and the session"
AWAL-BAGIAN-INI   : "# resumes on their next message. A cron run has no such safety net — ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
# resumes on their next message. A cron run has no such safety net — it is

# recorded in jobs.json as a permanent failure, nobody is waiting on it, and

# a recurring job simply skips to its next schedule. So in-flight cron work

# gets its own grace window instead of inheriting the 0 above, and so do

# api_server (/v1) runs: an interrupted /v1 run fails its waiting caller.

# Clamped at runtime to the shutdown-watchdog leash (restart_drain_timeout

# + 60s) minus teardown headroom, so values past ~50s need a matching

# TimeoutStopSec bump to take effect. Set 0 to opt out and drain cron and

# /v1 runs on restart_drain_timeout like before.

# cron_drain_timeout: 30



# In-band restart wait (seconds) for active turns to finish BEFORE stop()

# begins. /restart and SIGUSR1 refuse new work, then wait up to this cap for

# in-flight agent, cron and API runs to complete so the requesting turn is

# not cut off by restart_drain_timeout. 0 = enter stop()/drain immediately.

# Excluded from the wait: wedged runs, and cron runs already handed to a

# worker in its own restart-safe systemd scope (they outlive the restart).

# The default (30 min) is a safety valve for wedged agents, not a target

# latency; raise it for long unattended turns. Env: HERMES_RESTART_AFTER_TURN_TIMEOUT.

# restart_after_turn_timeout: 1800



# Upper bound (seconds) a submitted prompt waits for the deferred agent

# build (MCP discovery, model metadata, skills scan) before failing with a

# visible error. The wait is patient — the message is delivered as soon as

# the build completes, and a progress notice is shown past 30s — so this cap

# only fires on a genuinely hung build. Raise it for deployments with many

# slow or unreachable MCP servers. Default 600.

# build_wait_timeout: 600



# Max app-level retry attempts for API errors (connection drops, provider

# timeouts, 5xx, etc.) before the agent surfaces the failure. Lower this

# to 1 if you use fallback providers and want fast failover on flaky

# primaries (default 3). The OpenAI SDK does its own low-level retries

# underneath this wrapper — this is the Hermes-level loop.

# api_max_retries: 3



# zstd-compress requests to the official ChatGPT Codex endpoint on Python 3.14+,

# like the official Codex client. The endpoint rejects some valid zstd bodies

# with a bare HTTP 400; Hermes then resends that request once as plain JSON.

# Set false to always send plain JSON.

# codex_request_compression: true



# Once api_max_retries AND the fallback chain are spent on a transient outage

# (5xx, overloaded/529, connect/read timeouts) and nothing has been delivered

# yet, Hermes waits and retries this many more cycles (jittered 15/30/60/60/60s;

# a provider Retry-After wins, up to 120s) showing "Provider temporarily

# unavailable — retrying automatically in Ns (cycle k/5); press Esc to stop"

# instead of ending the turn. Auth/format/billing/policy errors never enter.

# Set 0 to disable (default 5).

# auto_recovery_cycles: 5



# After the agent edits code without fresh passing verification, nudge it to

# verify before finishing. Off by default (false). Set true to force it on

# everywhere, or "auto" for the surface-aware mode: on for interactive

# coding surfaces (CLI, TUI, desktop) and programmatic callers, off on

# conversational messaging surfaces (Telegram, Discord, etc.) where the

# verification summary would reach a human as chat noise. The

# HERMES_VERIFY_ON_STOP env var (1/0) takes precedence.

# verify_on_stop: false



# Standing operator instructions for the coding posture (when Hermes is in a

# code workspace). Appended to the coding brief as an extra system block, so

# you can pin project-wide workflow rules without editing the shipped brief.

# Accepts a string or a list of strings. Takes effect next session.

# coding_instructions:

# - "For UI work, don't run tsc/lint until I approve the look."

# - "Clean the diff before you commit and push."



# When verify-on-stop finds edited code without fresh verification evidence,

# append guidance for creative UI work (avoid broad tsc/lint/test before visual

# approval) and clean-diff expectations. Set false to keep that nudge terse.

# verify_guidance: true



# A `pre_verify` hook (plugin or shell, see Event Hooks docs) can keep the

# agent going one more turn to verify/clean before finishing. This caps how

# many times one turn may be nudged to continue, so a hook can't trap the loop.

# Default 3.

# max_verify_nudges: 3



# Reasoning effort level (OpenRouter and Nous Portal)

# Controls how much "thinking" the model does before responding.

# Options: "xhigh" (max), "high", "medium", "low", "minimal", "none" (disable)

# Providers with bespoke thinking tiers (a relay serving fast/thinking): use the

# dict form and the level is sent verbatim. Bare strings stay strict (typo guard).

# reasoning_effort:

# enabled: true

# effort: thinking

reasoning_effort: "medium"



# Per-model reasoning effort overrides (optional dict)

# provider prefix optional). First match wins.

# Value: reasoning effort level (same options as reasoning_effort, dict form included)

# Override the global reasoning_effort for that specific model.

# reasoning_overrides:

# "openrouter/anthropic/claude-opus-4.5": "xhigh"

# "openai/gpt-5": "low"

# "claude-opus-4.6": "high" # bare model name also works

# "deepseek/deepseek-v4-pro": "xhigh" # dots and dashes are interchangeable

reasoning_overrides: {}



# Fast mode (OpenAI Priority Processing / xAI Grok 4.6 / Anthropic Fast Mode

# on Opus 4.8+). Premium pricing; only sent to first-party endpoints.

# "" / "normal" - off (default)

# "fast" - every request

# "auto" - only the first fast_auto_seconds of every turn

# "cold" - that window on the first turn of a session only

# Also: /fast normal|fast|auto|cold [--global]

service_tier: ""

fast_auto_seconds: 60



# OpenAI Daybreak (Trusted Access for Cyber) on the ChatGPT/Codex

# subscription. Sent only on models your account's Codex catalog lists for

# it; Desktop shows the switch on those models. Grants no access itself.

daybreak: false



# Custom personalities (use with /personality command).

# Built-ins (helpful, concise, technical, creative, teacher, kawaii, catgirl,

# pirate, shakespeare, surfer, noir, uwu, philosopher, hype) are always

# available on every surface — defined once in hermes_cli/personality.py.

# Entries here ADD new personalities or OVERRIDE a built-in by name.

# The active selection is stored in display.personality (never here, and

# never in agent.system_prompt — that field is your manual system prompt).

personalities: {}

# mentor: "You are a supportive mentor. Guide, don't lecture."

# reviewer:

# system_prompt: "You are a meticulous code reviewer."

# tone: "direct"

# style: "terse"



# =============================================================================

# Gateway Lifecycle

# =============================================================================

gateway:

# Loopback port of the private listener the CLI, TUI and Desktop use when the

# Webapp is off. 0 = ephemeral. Pin it for an SSH PermitOpen rule or an OS

# sandbox that allows only known loopback ports.

# api_port: 0



# Post-interrupt grace for running agents during an unexpected SIGTERM.

# Adapter, bridge, and database teardown starts after this many seconds even

# if an agent has not unwound. Keep it below the service-manager stop budget.

# signal_interrupt_grace_timeout: 1



# Let platform adapters honor HTTP_PROXY / HTTPS_PROXY / NO_PROXY (and

# SSL_CERT_FILE) from the process environment, plus macOS system-proxy

# auto-detection. Set to false when the gateway inherits a proxy it must not

# use (e.g. a Windows Scheduled Task picking up a local Clash/V2Ray proxy that

# isn't running). Explicit per-platform vars like DISCORD_PROXY still apply.

# trust_env: true



# Debug guard: flag SessionDB (state.db) calls made on the gateway event loop,

# where slow storage blocks every platform. "warn" logs each call site once with

# its stack; "raise" fails the call (CI / development). Off by default.

# sessiondb_loop_guard: off



# Linux only: let a managed-worker turn (a Kanban task, a gateway.managed_workers

# session) keep running through a gateway stop or restart; the next gateway of

# this profile reattaches it. Under systemd it needs the user's session bus

# (`loginctl enable-linger <user>` for a system-level unit). Off by default.

# detached_workers: false



# =============================================================================

# Toolsets

# =============================================================================

# Control which tools the agent has access to.

# Use `hermes tools` to interactively enable/disable tools per platform.



# =============================================================================

# Platform Toolsets (per-platform tool configuration)

# =============================================================================

# Override which toolsets are available on each platform.

# If a platform isn't listed here, its built-in default is used.

#

# You can use EITHER:

# - A preset like "hermes-cli" or "hermes-telegram" (curated tool set)

# - A list of individual toolsets to compose your own (see list below)

#

#

# Examples:

#

# # Use presets (same as defaults):

# platform_toolsets:

# cli: [hermes-cli]

# telegram: [hermes-telegram]

#

# # Custom: give Telegram only web + terminal + file + planning:

# platform_toolsets:

# telegram: [web, terminal, file, todo]

#

# # Custom: CLI without browser or image gen:

# platform_toolsets:

# cli: [web, terminal, file, skills, todo, tts, cronjob]

#

# # Restrictive: Discord gets read-only tools only:

# platform_toolsets:

# discord: [web, vision, skills, todo]

#

# If not set, defaults are:

# cli: hermes-cli (everything + cronjob management)

# telegram: hermes-telegram (terminal, file, web, vision, image, tts, browser, skills, todo, cronjob, messaging)

# discord: hermes-discord (same as telegram)

# whatsapp: hermes-whatsapp (same as telegram)

# slack: hermes-slack (same as telegram)

# signal: hermes-signal (same as telegram)

# teams: hermes-teams (same as telegram)

# google_chat: hermes-google_chat (same as telegram)

#

platform_toolsets:

cli: [hermes-cli]

telegram: [hermes-telegram]

discord: [hermes-discord]

whatsapp: [hermes-whatsapp]

slack: [hermes-slack]

signal: [hermes-signal]

# Plugin platforms (teams, google_chat, ...) need no row: they default to hermes-<platform> once loaded.



# =============================================================================

# Gateway Platform Settings

# =============================================================================

# Optional per-platform messaging settings.

# Platform-specific knobs live under `extra`.

#

# platforms:

# telegram:

# reply_to_mode: "first" # off | first | all

# # guest_mode lets explicit @mentions from non-allowlisted groups through.

# # Default false; ordinary messages, replies, and regex wake words stay blocked.

# guest_mode: false

# # allowed_chats: ["-1001234567890"]

# extra:

# drop_pending_on_cold_boot: false # Answer messages sent while the gateway was off (default; Telegram keeps them up to 24 h). Set true to drop that backlog on a cold boot; watcher reconnects always preserve it

# disable_link_previews: false # Set true to suppress Telegram URL previews in bot messages

# rich_messages: false # Bot API 10.1 rich messages (tables/task lists/details/math); default false for copyable legacy MarkdownV2, set true to opt in

# rich_drafts: false # Experimental rich draft previews during Telegram DM streaming; default false because Telegram Desktop/macOS can visually overlay draft frames

# allow_cjk_rich_messages: false # Keep CJK content on the safe MarkdownV2 path unless an unaffected client explicitly opts in to native rich rendering

# command_menu:

# # Telegram allows up to 100 BotCommands; Hermes defaults to 60 so

# # all built-in commands plus common skill commands stay visible

# # while remaining under Telegram's payload-size limit. Clamped 1..100.

# max_commands: 60

# # prepend = user priority first, then Hermes defaults

# # append = Hermes defaults first, then user priority

# # replace = only the list below defines priority

# priority_mode: prepend

# # Priority is applied across core + plugin + skill commands before

# # the cap, so a listed skill command always keeps a menu slot.

# priority:

# - my_plugin_command

# - my-important-skill

# matrix:

# # Platform-wide: successful explicit NO_REPLY/[SILENT] finals stay silent in every

# # chat on this platform (DMs included), even when addressed. A room's own

# # allow_silence (true or false) overrides it; omitted/null inherits.

# # allow_silence: true

# channel_overrides:

# "!exampleTeamRoom:example.org":

# # Successful explicit NO_REPLY/[SILENT] finals stay silent, even when addressed.

# # Omitted/null takes the platform's allow_silence; false keeps the current

# # reply policy. Failures remain visible.

# # Restart the gateway after changing room overrides.

# allow_silence: true

# slack:

# extra:

# # Render live tool calls as Slack-native plan/task cards. This explicit

# # opt-in works even though Slack text tool_progress defaults to off.

# native_task_cards: false

# # dashboard/mobile front-end) count as human instead of being dropped

# # as app traffic. Narrower than allow_bots: all. Users only — never apps.

# api_human_users: ["U0AAAAAAA", "U0BBBBBBB"]

# # Suppress automatic link-preview cards without removing clickable links.

# unfurl_links: false

# unfurl_media: false

# webhook:

# extra:

# # Route scripts default to a 30 second timeout. Scripts must live under

# # the active profile's scripts directory and receive webhook JSON on stdin.

# script_timeout_seconds: 30

# # Public HTTPS origin in front of this listener; MCP servers with

# # `events: true` POST event deliveries to <public_url>/webhooks/<route>.

# public_url: "https://hermes.example.com"

#

# Discord-specific settings (config.yaml top-level, not under platforms:):

#

# discord:

# require_mention: true # Require @mention in server channels (default: true)

# bots_require_inline_mention: true # Bot authors must type a literal @mention (default: true)

# auto_thread: true # Auto-create thread on @mention (default: true)

# free_response_auto_thread: false # Free-response channels also auto-thread (default: reply inline)

# free_response_channels: "" # Channel IDs where no mention is needed

# reactions: true # Show processing reactions (default: true)

# history_backfill: true # Recover missed channel messages on mention (default: true)

# history_backfill_limit: 50 # Max messages to scan backwards (default: 50)



# ─────────────────────────────────────────────────────────────────────────────

# Available toolsets (use these names in platform_toolsets or the toolsets list)

#

# Run `hermes chat --list-toolsets` to see all toolsets and their tools.

# Run `hermes chat --list-tools` to see every individual tool with descriptions.

# ─────────────────────────────────────────────────────────────────────────────

#

# INDIVIDUAL TOOLSETS (compose your own):

# web - web_search, web_extract

# search - web_search only (no scraping)

# terminal - terminal, process

# file - read_file, write_file, patch, search

# browser - browser_exec, browser_cdp, browser_dialog, browser_vault

# skills - skills_list, skill_view

# skills_hub - skill_hub (search/install/manage from online registries — user-driven only)

# todo - todo (in-memory task planning, no deps)

# cronjob - cronjob (create/list/update/pause/resume/run/remove scheduled tasks)

#

# PRESETS (curated bundles):

# hermes-cli - All of the above except send_message

# hermes-telegram - terminal, file, web, vision, image_gen, tts, browser,

# skills, todo, cronjob, send_message

# hermes-discord - Same as hermes-telegram

# hermes-whatsapp - Same as hermes-telegram

# hermes-slack - Same as hermes-telegram

#

# COMPOSITE:

# debugging - terminal + web + file

# safe - web + vision (no terminal access)

# all - Everything available

#

# web - Web search and content extraction (web_search, web_extract)

# search - Web search only, no scraping (web_search)

# terminal - Command execution and process management (terminal, process)

# file - File operations: read, write, patch, search

# browser - Browser automation over CDP (browser_exec drives a real Chromium)

# vision - Image analysis (vision_analyze)

# image_gen - Image generation with FLUX (image_generate)

# skills - Load skill documents (skills_list, skill_view)

# todo - Task planning and tracking for multi-step work

# memory - Persistent memory across sessions (personal notes + user profile)

# session_search - Search and recall past conversations (FTS5 + Gemini Flash summarization)

# tts - Text-to-speech (Edge TTS free, ElevenLabs, OpenAI, MiniMax, Mistral)

# cronjob - Schedule and manage automated tasks (CLI-only)

#

# Composite toolsets:

# debugging - terminal + web + file (for troubleshooting)

# safe - web + vision (no terminal access)



# Tool configuration is managed per-platform via platform_toolsets above.

# Use `hermes tools` to configure interactively, or edit platform_toolsets directly.

#

# CLI override: hermes chat --toolsets terminal,web,file



# =============================================================================

# MCP (Model Context Protocol) Servers

# =============================================================================

# Connect to external MCP servers to add tools from the MCP ecosystem.

# Each server's tools are automatically discovered and registered.

# See apps/docs/content/en/user-guide/features/mcp.md for full documentation.

#

# Stdio servers (spawn a subprocess):

# command: the executable to run

# args: command-line arguments

# env: environment variables (only these + safe defaults passed to subprocess)

#

# HTTP servers (connect to a URL):

# url: the MCP server endpoint

# headers: HTTP headers (e.g., for authentication)

#

# Optional per-server settings:

# timeout: tool call timeout in seconds (default: 120)

# connect_timeout: initial connection timeout (default: 60)

# keepalive_interval: liveness ping cadence in seconds (floored at 5s).

# HTTP servers default to 180s; lower it below the server's session TTL for

# servers that expire idle sessions quickly (e.g. Unreal Engine editor MCP,

# ~15s), otherwise idle tool calls hit an expired session and pay a slow

# reconnect. Stdio servers disable keepalive by default; set this explicitly

# to opt a stdio server in.

# lazy: register the server's tools from the on-disk schema cache at startup

# and only spawn/connect it on the first tool call (default: false). Saves

# one child process per server in processes that rarely call tools. Needs

# one prior live connect to populate the cache; a missing or stale cache

# entry falls back to the normal eager connect. The banner and the TUI show

# such a server as "lazy" with its cached tool count until it is first used.

#

# mcp_servers:

# time:

# command: uvx

# args: ["mcp-server-time"]

# filesystem:

# command: npx

# args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user"]

# notion:

# url: https://mcp.notion.com/mcp

# github:

# command: npx

# args: ["-y", "@modelcontextprotocol/server-github"]

# env:

#

# Sampling (server-initiated LLM requests) — enabled by default.

# analysis:

# command: npx

# args: ["-y", "analysis-server"]

# sampling:

# enabled: true # default: true

# model: "gemini-3-flash" # override model (optional)

# timeout: 30 # LLM call timeout (seconds)

# max_rpm: 10 # max requests per minute

# allowed_models: [] # model whitelist (empty = all)

# max_tool_rounds: 5 # tool loop limit (0 = disable)

# expose_client_tools: false # advertise extended sampling.tools capability

# log_level: "info" # audit verbosity

#

# MCP events (experimental, webhook delivery) — opt-in per server. Adds the

# list_event_types / subscribe_event / unsubscribe_event tools; needs

# platforms.webhook.extra.public_url and a running gateway:

# feeds:

# url: https://feeds.example.com/mcp

# events: true



# =============================================================================

# Text-to-Speech

# =============================================================================

# Global gateway auto-TTS is disabled by default. With it enabled, all preserves

# audio replies to text and voice; voice_only requires voice input. Per-chat

# /voice off, /voice on, and /voice tts override this global scope.

# voice:

# auto_tts: false

# auto_tts_mode: "all" # "all" (default) | "voice_only"

#

# TTS defaults to Edge TTS unless changed in ~/.hermes/config.yaml.

# Gemini TTS supports persona/director prompt files, and Gemini 3.1 Flash TTS

# can use a hidden auxiliary rewrite pass to insert expressive square-bracket

# audio tags into the TTS script without showing tags in chat.

#

# tts:

# provider: "gemini"

# speed: 1.0 # global speed multiplier (provider-specific overrides this)

# # Per-platform audio upload limits. Built-in defaults: discord 10 MiB,

# # telegram 50 MiB, everything else 10 MiB, each with safety_ratio 0.85

# # (the fraction of max_file_bytes actually targeted). Override per platform:

# delivery_profiles:

# telegram:

# max_file_bytes: 52428800

# safety_ratio: 0.85

# gemini:

# model: "gemini-3.1-flash-tts-preview"

# voice: "Kore"

# audio_tags: false

# persona_prompt_file: "" # e.g. ~/.hermes/tts/radio-host.md

# xai:

# voice_id: "eve" # built-in or custom voice ID from xAI Console

# language: "en" # BCP-47 code ("en", "pt-BR") or "auto"

# speed: 1.0 # 0.7-1.5 playback speed

# auto_speech_tags: false # insert expressive audio tags via LLM rewrite

# text_normalization: false # normalize numbers/abbreviations/symbols

# optimize_streaming_latency: 0 # 0-2, trades quality for lower latency

# sample_rate: 24000 # 22050 / 24000 / 44100 / 48000

# bit_rate: 128000 # MP3 bitrate (codec=mp3 only)



# =============================================================================

# Voice Transcription (Speech-to-Text)

# =============================================================================

# Automatically transcribe voice messages on messaging platforms.

# Providers: local (free, faster-whisper) | groq (free tier) | openai (Whisper API) | mistral (Voxtral Transcribe)

stt:

enabled: true

# provider: "local" # auto-detected if omitted

# --- Cloud pre-upload silence trim (groq/openai/mistral/xai/elevenlabs/deepinfra) ---

# Local whisper gets Silero VAD; cloud endpoints otherwise receive raw audio —

# silence inflates upload time, per-audio-minute billing, and hallucination risk.

# Collapses pauses with ffmpeg client-side; clips under 12s skip the trim, and

# on any failure the original uploads untouched.

# cloud_trim_silence: true # set false to always upload the original audio

# cloud_trim_threshold_db: -40 # audio quieter than this counts as silence

# cloud_trim_keep_ms: 300 # how much of each pause survives (keeps natural pacing)

# Optional static transcription prompt: vocabulary/context hints for

# prompt-capable backends. Composition is deterministic: this config value

# is the base, then `pre_transcription` hooks run in registration order with

# last-writer-wins semantics per field.

#

# Privacy: the final prompt is sent to the configured STT provider alongside

# that provider.

#

# Length / truncation contract: Whisper-family backends (local, openai,

# truncates longer prompts client-side (keeping the tail) with a WARNING

# log — never an error. Other backends own their own validation.

#

# Provider behavior:

# local (faster-whisper) -> `initial_prompt`, forwarded unchanged

# openai / groq -> `prompt`, forwarded unchanged

# mistral -> `prompt`, forwarded unchanged

# deepinfra -> OpenAI-compatible `prompt`, unchanged

# local_command/xai/

# elevenlabs -> unsupported; DEBUG log, then continue

# plugin providers -> `prompt` in `**extra`; plugin owns limits

# prompt: "Hermes, Teknium, Nous Research, kanban"

local:

model: "base" # tiny | base | small | medium | large-v3 | turbo

# language: "" # blank = inherit stt.language; set "en", "es", "fr", etc. to force

# initial_prompt: "" # Optional faster-whisper prompt, e.g. bias Chinese output to simplified Chinese

# --- Anti-hallucination hardening (whisper decodes junk from silence without these) ---

# vad: true # Silero VAD filter (default on) — silence never reaches whisper.

# # Set false to restore raw behavior (e.g. transcribing music/ambient audio).

# vad_min_silence_ms: 500 # min silence (ms) that splits speech chunks when vad is on

# no_speech_prob_threshold: 0.6 # drop a segment only if no_speech_prob > this...

# logprob_threshold: -1.0 # ...AND avg_logprob < this (both must hit — quiet real speech survives)

# unload_after_idle_seconds: 0 # 0=never unload (default); e.g. 300 releases the model after 5min idle (frees VRAM on GPU; next voice message reloads it)

language: "en" # Global hint; a nonempty provider language wins. Blank falls back to HERMES_LOCAL_STT_LANGUAGE, then auto-detect.

# groq:

# model: "whisper-large-v3-turbo"

# language: "" # blank inherits stt.language, then HERMES_LOCAL_STT_LANGUAGE

openai:

model: "whisper-1" # whisper-1 | gpt-4o-mini-transcribe | gpt-4o-transcribe | gpt-transcribe

language: "" # blank = inherit stt.language; set "en", "es", "fr", etc. to force

timeout: 60 # request timeout in seconds; increase for self-hosted model cold starts

max_retries: 1 # OpenAI SDK transport retries; set 0 to disable

# mistral:

# model: "voxtral-mini-latest" # voxtral-mini-latest | voxtral-mini-2602

# xai:

# # Sent as the multipart ``model`` field. Hermes uses 2.0 by default;

# # pin 1.0 only if a rollback is needed.

# model: "grok-voice-transcribe-2.0" # or grok-voice-transcribe-1.0

# # language: "" # blank = stt.language > HERMES_LOCAL_STT_LANGUAGE > auto-detect

# deepinfra:

# # Model id is discovered live from the DeepInfra catalog filtered

# # by the `stt` surface tag — leave `model` blank to take the first

# # live result. Pin only when you need a specific Whisper variant.

# model: ""

# gemini:

# model: "gemini-transcribe-1"

# language: "" # blank = stt.language, empty everywhere = auto-detect (93 languages)

# mode: "verbatim" # or "smart": drops fillers, applies spoken self-corrections

# Custom command providers (stt.providers.<name>: type: command) can

# normalize browser WebM/Opus and other input formats to 16 kHz mono m4a

# before substituting {input_path}. This is opt-in so CLIs that already

# accept arbitrary containers (e.g. whisper.cpp) remain unchanged.

# providers:

# custom-asr:

# type: "command"

# command: "custom-asr --input {input_path} --output {output_path}"

# normalize: true # requires ffmpeg; default false



# =============================================================================

# Grok Voice in the CLI and Discord voice channels

# =============================================================================

# xAI's realtime speech-to-speech voice holds the conversation and hands real

# work to Hermes (the same Grok Voice engine as the desktop app). Needs an xAI

# Guide → Features → Voice Mode.

# voice:

# voice_chat_mode: grok-live # /voice on in the CLI talks to Grok Voice

# # (auto stays on the chained pipeline in the CLI)

# grok_live:

# voice: ara # ara | eve | rex | sal | leo

# full_duplex: false # true = mic stays hot while it speaks (headphones)

# idle_pause_seconds: 120 # CLI: pause the hot mic after silence (0 = never)

# discord: false # also run Grok Voice in Discord voice channels

# require_wake_name: auto # auto: with 2+ humans in the channel, say "Hermes"

# # wake_names: ["Jarvis"] # extra 1-2 word names; the bot's name is included

# # discord_text_mirror: false # true = also post answers to the bound text channel



# Text-to-speech. Only the deepinfra block is documented here — the

# remaining providers (edge, openai, xai, minimax, mistral, gemini,

# elevenlabs, neutts, kittentts, piper) inherit sensible defaults from

# DEFAULT_CONFIG in hermes_cli/config.py.

# tts:

# provider: "deepinfra"

# deepinfra:

# # Model id is discovered live from the DeepInfra catalog filtered

# # by the `tts` surface tag — leave `model` blank to take the first

# # live result.

# model: ""

# voice: "default"



# "Hey Hermes" hands-free wake word (off by default; toggle with /wake).

# Full engine/provider options inherit from DEFAULT_CONFIG in

# hermes_cli/config_defaults.py — only capture placement is documented here.

# wake_word:

# enabled: false

# capture: "auto" # auto | local | client

# # auto: backend PortAudio mic when one exists; a remote

# # desktop on a mic-less (headless/VPS) backend

# # streams its own mic via the wake.feed RPC.

# # local: always the backend mic (wake_word.input_device).

# # client: always desktop-streamed PCM (detection stays

# # on the backend).



# Turns whose reply is heard (CLI/TUI/Desktop voice, messaging /voice mode) get a

# short spoken-reply note on the user message; disable it to treat dictation like typed input.

# voice.instructions are your own words for every voice conversation (language,

# tone, pace): sent with each spoken turn and added to the GPT-Live persona.

# voice:

# concise_responses: true

# instructions: "I speak English, sometimes Indonesian. Always reply in English."



# Image generation. Each provider plugin reads its own ``image_gen.<name>``

# block; deepinfra discovers models live from

# api.deepinfra.com/v1/openai/models filtered by the ``image-gen`` tag —

# no model id is hardcoded, so retired models disappear automatically.

# image_gen:

# provider: "deepinfra"

# deepinfra:

# # Leave `model` blank for the first live `image-gen`-tagged result.

# model: ""



# =============================================================================

# Response Pacing (Messaging Platforms)

# =============================================================================

# Add human-like delays between message chunks.

# human_delay:

# mode: "off" # "off" | "natural" | "custom"

# min_ms: 800 # Min delay (custom mode only)

# max_ms: 2500 # Max delay (custom mode only)



# =============================================================================

# Session Logging

# =============================================================================

# Session trajectories are automatically saved to logs/ directory.

# Each session creates: logs/session_YYYYMMDD_HHMMSS_UUID.json

#

# The session ID is displayed in the welcome banner for easy reference.

# Logs contain full conversation history in trajectory format:

# - System prompt, user messages, assistant responses

# - Tool calls with inputs/outputs

# - Timestamps for debugging

#

# No configuration needed - logging is always enabled.

# To disable, you would need to modify the source code.



# =============================================================================

# Code Execution Sandbox (Programmatic Tool Calling)

# =============================================================================

# The execute_code tool runs Python scripts that call Hermes tools via RPC.

# Intermediate tool results stay out of the LLM's context window.

code_execution:

timeout: 300 # Max seconds per script before kill (default: 300 = 5 min)

max_tool_calls: 50 # Max RPC tool calls per execution (default: 50)

# Local execution uses a persistent session kernel: variables, imports, and

# loaded data survive across execute_code calls in one conversation, so

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 125 dari 151
FILE-INI          : part_125_dari_151.md
KATA-GLOBAL       : #528,571 s.d. #533,164 dari 650,101 kata
SHA256-ISI        : 890fae35bf11
ID-KELUAR         : [BATAS-125]  --> cocokkan dengan ID-MASUK di awal part_126_dari_151.md
BERLANJUT-KE      : part_126_dari_151.md (dimulai di kata global #533,165)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... kernel: variables, imports, and # loaded data survive across execute_code calls in one conversation, so"
AWAL-BAGIAN-BARU  : "# multi-step data work stops re-loading its inputs every call. Pass # reset=true on a ..."
=============================================================== -->
