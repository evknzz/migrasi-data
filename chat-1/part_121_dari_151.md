<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 121 dari 151
FILE-INI          : part_121_dari_151.md
KATA-GLOBAL       : #510,192 s.d. #514,787 dari 650,101 kata (4,596 kata)
SHA256-ISI        : 593fff5d216b
ID-MASUK          : [BATAS-120]  <-- cocokkan dengan ID-KELUAR di akhir part_120_dari_151.md
TERSAMBUNG-DARI   : part_120_dari_151.md (berakhir di kata global #510,191)
AKHIR-BAGIAN-LALU : "... byId.has(curr) && !visited.has(curr)) { visited.add(curr); const node = byId.get(curr); chain.push(node); curr = node.parent_id; } chain.reverse();"
AWAL-BAGIAN-INI   : "for (let i = 0; i < chain.length; i++) { const m = chain[i]; const ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    for (let i = 0; i < chain.length; i++) {
      const m = chain[i];
      const pk = m.parent_id || "__root__";
      const siblings = childrenByParent.get(pk) || [];

      if (m.role === "user") {
        const row = document.createElement("div");
        row.className = "msg-row msg-user-wrap";

        const attBar = renderAttachmentsBar(attsByMsg.get(m.id) || []);
        if (attBar) row.appendChild(attBar);

        const bubble = document.createElement("div");
        bubble.className = "msg-user";
        bubble.textContent = m.content || "(lampiran)";
        row.appendChild(bubble);

        const meta = document.createElement("div");
        meta.className = "msg-user-meta";
        const bNav = makeBranchNav(siblings, m.id, findLeaf, onSwitchBranch);
        if (bNav) meta.appendChild(bNav);

        if (onEdit) {
          const editBtn = document.createElement("button");
          editBtn.type = "button";
          editBtn.className = "msg-action-btn";
          editBtn.textContent = "Edit";
          editBtn.addEventListener("click", () => {
            bubble.classList.add("hidden");
            meta.classList.add("hidden");
            const box = document.createElement("div");
            box.className = "edit-box";
            const ta = document.createElement("textarea");
            ta.className = "edit-textarea";
            ta.value = m.content || "";
            const act = document.createElement("div");
            act.className = "edit-actions";
            const cancelBtn = document.createElement("button");
            cancelBtn.type = "button";
            cancelBtn.className = "btn-secondary";
            cancelBtn.textContent = "Batal";
            cancelBtn.addEventListener("click", () => {
              box.remove();
              bubble.classList.remove("hidden");
              meta.classList.remove("hidden");
            });
            const saveBtn = document.createElement("button");
            saveBtn.type = "button";
            saveBtn.className = "btn-primary";
            saveBtn.textContent = "Simpan & Kirim";
            saveBtn.addEventListener("click", () => {
              const val = ta.value.trim();
              if (!val) return;
              onEdit(m, val);
            });
            act.appendChild(cancelBtn);
            act.appendChild(saveBtn);
            box.appendChild(ta);
            box.appendChild(act);
            row.appendChild(box);
            ta.focus();
          });
          meta.appendChild(editBtn);
        }

        if (meta.childNodes.length) row.appendChild(meta);
        container.appendChild(row);
        continue;
      }

      if (m.compare_group) {
        const pair = siblings.filter((s) => s.compare_group === m.compare_group);
        if (pair.length >= 2) {
          const row = document.createElement("div");
          row.className = "msg-row compare-grid";
          for (const pm of pair.slice(0, 2)) {
            const c = buildAssistantCard(pm, cb, null);
            const w = document.createElement("div");
            w.className = "compare-card";
            w.appendChild(c.body);
            row.appendChild(w);
          }
          container.appendChild(row);
          continue;
        }
      }

      const row = document.createElement("div");
      row.className = "msg-row";
      const wrap = document.createElement("div");
      wrap.className = "msg-assistant-wrap";
      const av = document.createElement("div");
      av.className = "msg-ai-avatar";
      av.textContent = m.requested_model === "hermes-agent" ? "H" : "AI";
      const bNav = makeBranchNav(siblings, m.id, findLeaf, onSwitchBranch);
      const card = buildAssistantCard(m, cb, bNav);
      wrap.appendChild(av);
      wrap.appendChild(card.body);
      row.appendChild(wrap);
      container.appendChild(row);
    }
    return true;
  }

  function createStreamPlaceholder(container, labelText, isCompare = false) {
    const body = document.createElement("div");
    body.className = "msg-assistant-body";

    const thinkEl = document.createElement("details");
    thinkEl.className = "thinking-block hidden";
    thinkEl.innerHTML = `<summary>Langkah / Penalaran</summary><div class="thinking-body"></div>`;
    body.appendChild(thinkEl);

    const contentEl = document.createElement("div");
    contentEl.className = "msg-content streaming-cursor";
    contentEl.textContent = "";
    body.appendChild(contentEl);

    const metaEl = document.createElement("div");
    metaEl.className = "msg-meta";
    metaEl.innerHTML = `<span class="model-badge">${esc(labelText)}</span><span>mengetik...</span>`;
    body.appendChild(metaEl);

    if (isCompare) {
      const card = document.createElement("div");
      card.className = "compare-card";
      card.appendChild(body);
      container.appendChild(card);
    } else {
      const row = document.createElement("div");
      row.className = "msg-row";
      const wrap = document.createElement("div");
      wrap.className = "msg-assistant-wrap";
      const av = document.createElement("div");
      av.className = "msg-ai-avatar";
      av.textContent = labelText === "hermes-agent" ? "H" : "AI";
      wrap.appendChild(av);
      wrap.appendChild(body);
      row.appendChild(wrap);
      container.appendChild(row);
    }
    return { body, thinkEl, thinkBody: thinkEl.querySelector(".thinking-body"), contentEl, metaEl };
  }

  async function runOneStream(payload, uiSlot, csrfToken, onMeta, onFinish) {
    const controller = new AbortController();
    activeControllers.push(controller);
    let fullText = "";
    let fullThink = "";
    let msgObj = {
      id: "",
      parent_id: payload.parent_id || "",
      requested_model: payload.mode === "hermes" ? "hermes-agent" : (payload.model || "auto"),
      actual_model: "",
      content: "",
      tokens_est: 0,
    };

    try {
      const resp = await fetch("/api/chat", {
        method: "POST",
        credentials: "same-origin",
        headers: { "Content-Type": "application/json", "X-CSRF-Token": csrfToken },
        body: JSON.stringify(payload),
        signal: controller.signal,
      });

      if (!resp.ok) {
        let detail = `HTTP ${resp.status}`;
        try { const err = await resp.json(); detail = err.detail || detail; } catch (_) {}
        uiSlot.contentEl.classList.remove("streaming-cursor");
        uiSlot.contentEl.innerHTML = `<span style="color:var(--danger)">⚠ ${esc(detail)}</span>`;
        return;
      }

      let renderTimer = null;
      const scheduleRender = () => {
        if (renderTimer) return;
        renderTimer = setTimeout(() => {
          renderTimer = null;
          renderMarkdown(uiSlot.contentEl, fullText, true);
          const scroller = document.getElementById("messages-scroll");
          if (scroller && scroller.scrollHeight - scroller.scrollTop - scroller.clientHeight < 180) {
            scroller.scrollTop = scroller.scrollHeight;
          }
        }, 45);
      };

      await parseSSE(resp, {
        meta: (d) => {
          msgObj.id = d.assistant_message_id;
          msgObj.parent_id = d.user_message_id;
          msgObj.requested_model = d.requested_model;
          if (onMeta) onMeta(d);
        },
        thinking: (d) => {
          fullThink += d.text || "";
          uiSlot.thinkEl.classList.remove("hidden");
          uiSlot.thinkBody.textContent = fullThink;
        },
        delta: (d) => {
          fullText += d.text || "";
          scheduleRender();
        },
        error: (d) => {
          fullText += (fullText ? "\n\n" : "") + `> ⚠ ${d.message || "Terjadi kesalahan"}`;
          msgObj.actual_model = "error";
          scheduleRender();
        },
        done: (d) => {
          msgObj.actual_model = d.actual_model || msgObj.actual_model || msgObj.requested_model;
          msgObj.tokens_est = d.tokens_est || 0;
        },
      });

      if (renderTimer) clearTimeout(renderTimer);
      msgObj.content = fullText;
      uiSlot.contentEl.classList.remove("streaming-cursor");
      renderMarkdown(uiSlot.contentEl, fullText, false);
      updateMetaBar(uiSlot.metaEl, msgObj, onFinish || null, null);
    } catch (err) {
      uiSlot.contentEl.classList.remove("streaming-cursor");
      if (err.name === "AbortError") {
        msgObj.content = fullText;
        renderMarkdown(uiSlot.contentEl, fullText + (fullText ? "\n\n*(dihentikan)*" : "*(dihentikan)*"), false);
      } else {
        uiSlot.contentEl.innerHTML = `<span style="color:var(--danger)">⚠ Koneksi terputus</span>`;
      }
    } finally {
      activeControllers = activeControllers.filter((c) => c !== controller);
    }
  }

  function stopAll() {
    activeControllers.forEach((c) => c.abort());
    activeControllers = [];
  }

  function isStreaming() {
    return activeControllers.length > 0;
  }

  window.ChatUI = {
    esc,
    renderMarkdown,
    renderAttachmentsBar,
    renderMessages,
    createStreamPlaceholder,
    runOneStream,
    stopAll,
    isStreaming,
    openLivePreview,
  };
})();
EOF
2. Rebuild custom-chat & Verifikasi
Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 4
curl -s -o /dev/null -w "health: %{http_code}\n" [http://127.0.0.1:3000/health](http://127.0.0.1:3000/health)
curl -s -o /dev/null -w "skills: %{http_code}\n" [http://127.0.0.1:3000/api/skills](http://127.0.0.1:3000/api/skills)
curl -sI "[http://127.0.0.1:3000/static/js/chat.js?v=2.1](http://127.0.0.1:3000/static/js/chat.js?v=2.1)" | grep -iE 'http/|cache-control'
Verifikasi: health: 200, skills: 401, dan cache-control: no-cache, must-revalidate.

3. Hard Refresh & Tes di Browser
Di http://127.0.0.1:3000, tekan Ctrl + Shift + R, lalu:

Klik riwayat lama "halo, tolong jelaskan kamu berjalan menggunakan apa?" → pesanmu harus muncul di kanan (tidak lagi layar kosong).

Kirim 1 pesan tes → pesanmu muncul di kanan dan, selama 9Router masih merah, muncul kartu balasan ⚠ Tidak bisa terhubung ke 9Router (http://9router:20128/v1/chat/completions) dengan badge auto → error yang tetap bertahan saat F5.

Kalau sudah beres, langkah terakhir tinggal menyalakan 9router dan hermes-agent di ai_nw supaya kedua indikator di pojok kanan atas berubah hijau dan AI benar-benar membalas. Kirimkan output inspeksi kedua repo tersebut kalau kamu siap lanjut:

Bash
cd /home/evankece325/homelab/ai-stack
echo "=== 9ROUTER COMPOSE ==="; cat 9router/docker-compose.yml
echo "=== 9ROUTER ENV ==="; cat 9router/.env.example
echo "=== HERMES COMPOSE ==="; cat hermes-agent/docker-compose.yml
echo "=== HERMES ENV KEYS ==="; grep -nE '^(# *)?(API_SERVER|OPENAI|HERMES_HOME|WEBAPP|DASHBOARD|CRON|GATEWAY|AUTH|TELEGRAM|DISCORD)' hermes-agent/.env.example | head -n 60
root@evknz:/home/evankece325/homelab/ai-stack# cd /home/evankece325/homelab/ai-stack

echo "=== 9ROUTER COMPOSE ==="; cat 9router/docker-compose.yml

echo "=== 9ROUTER ENV ==="; cat 9router/.env.example

echo "=== HERMES COMPOSE ==="; cat hermes-agent/docker-compose.yml

echo "=== HERMES ENV KEYS ==="; grep -nE '^(# *)?(API_SERVER|OPENAI|HERMES_HOME|WEBAPP|DASHBOARD|CRON|GATEWAY|AUTH|TELEGRAM|DISCORD)' hermes-agent/.env.example | head -n 60

=== 9ROUTER COMPOSE ===

services:

9router:

image: decolua/9router:latest

container_name: 9router

restart: always

ports:

"20128:20128"
volumes:

9router-data:/app/data
env_file:

.env
environment:

DATA_DIR: /app/data

PORT: "20128"

HOSTNAME: "0.0.0.0"

NODE_ENV: production

HEADROOM_URL: http://headroom:8787

depends_on:

headroom


headroom:

image: ghcr.io/chopratejas/headroom:latest

container_name: headroom

restart: always

ports:

"127.0.0.1:8787:8787"


volumes:

9router-data:

name: 9router-data

=== 9ROUTER ENV ===

# 9Router environment contract

# This file reflects actual runtime usage in the current codebase.



# Required

JWT_SECRET=change-me-to-a-long-random-secret

INITIAL_PASSWORD=change-me

DATA_DIR=/var/lib/9router



# Recommended runtime variables

PORT=20128

NODE_ENV=production



# Recommended security and ops variables

API_KEY_SECRET=endpoint-proxy-api-key-secret

MACHINE_ID_SALT=endpoint-proxy-salt

ENABLE_REQUEST_LOGS=false

OBSERVABILITY_ENABLED=true

AUTH_COOKIE_SECURE=false

REQUIRE_API_KEY=false



# Optional time to wait for upstream response headers for both MiniMax Code regions (ms).

# Defaults to FETCH_CONNECT_TIMEOUT_MS (60000 ms if unset).

# MINIMAX_CODE_RESPONSE_HEADERS_TIMEOUT_MS=240000



# Maximum idle time between upstream Responses SSE chunks when buffering a JSON reply.

# RESPONSES_JSON_IDLE_TIMEOUT_MS=120000



# Cloud sync variables

# Must point to this running instance so internal sync jobs can call /api/sync/cloud.

# Server-side preferred variables:

BASE_URL=http://localhost:20128

CLOUD_URL=https://9router.com

# Backward-compatible/public variables:

NEXT_PUBLIC_BASE_URL=http://localhost:20128

NEXT_PUBLIC_CLOUD_URL=https://9router.com



# Optional outbound proxy variables for upstream provider calls

# Lowercase variants are also supported: http_proxy, https_proxy, all_proxy, no_proxy

# HTTP_PROXY=http://127.0.0.1:7890

# HTTPS_PROXY=http://127.0.0.1:7890

# ALL_PROXY=socks5://127.0.0.1:7890

# NO_PROXY=localhost,127.0.0.1



# Optional SearXNG endpoint for the built-in unauthenticated web-search provider.

# SEARXNG_URL=http://searxng:8080/search



# Currently unused by application runtime (kept as reference)

# INSTANCE_NAME=9router

=== HERMES COMPOSE ===

#

# docker-compose.yml for Hermes Agent

#

# Usage:

# HERMES_UID=$(id -u) HERMES_GID=$(id -g) docker compose up -d

#

# Set HERMES_UID / HERMES_GID to the host user that owns ~/.hermes so

# files created inside the container stay readable/writable on the host.

# The s6-overlay stage2 hook remaps the internal `hermes` user to these

# values via usermod/groupmod; each supervised service then drops to that

# user via `s6-setuidgid`.

#

# Security notes:

# - The dashboard service binds to 127.0.0.1 by default. It stores API

# keys; exposing it on LAN without auth is unsafe. If you want remote

# access, use an SSH tunnel or put it behind a reverse proxy that

# adds authentication — do NOT pass --insecure --host 0.0.0.0.

# - If you override entrypoint, keep `/init` as the first command in

# the chain (or let docker use the image's default ENTRYPOINT,

# which is `["/init", "/opt/hermes/docker/main-wrapper.sh"]`).

# `/init` is s6-overlay's PID 1 — it runs the cont-init.d scripts

# (chown, profile reconcile, dashboard toggle) and sets up the

# supervision tree before any service starts. Bypassing it skips

# all of that setup and the gateway will not work correctly.

# - The gateway's API server is off unless you uncomment API_SERVER_KEY

# and API_SERVER_HOST. See docs/user-guide/api-server.md before doing

# this on an internet-facing host.

#

services:

gateway:

build: .

image: hermes-agent

container_name: hermes

restart: unless-stopped

network_mode: host

volumes:

~/.hermes:/opt/data
environment:

HERMES_UID=${HERMES_UID:-10000}
HERMES_GID=${HERMES_GID:-10000}
# To expose the OpenAI-compatible API server beyond localhost,

# uncomment BOTH lines (API_SERVER_KEY is mandatory for auth):

# - API_SERVER_HOST=0.0.0.0

# - API_SERVER_KEY=${API_SERVER_KEY}

# Microsoft Teams — uncomment and fill in to enable Teams gateway.

# Register your bot at https://dev.botframework.com/ to get these values.

# - TEAMS_CLIENT_ID=${TEAMS_CLIENT_ID}

# - TEAMS_CLIENT_SECRET=${TEAMS_CLIENT_SECRET}

# - TEAMS_TENANT_ID=${TEAMS_TENANT_ID}

# - TEAMS_ALLOWED_USERS=${TEAMS_ALLOWED_USERS}

# - TEAMS_PORT=${TEAMS_PORT:-3978}

# Google Chat — uncomment and fill in to enable the Google Chat gateway.

# See apps/docs/content/en/user-guide/messaging/google_chat.md for the full setup.

# The SA JSON path must point to a file mounted into the container —

# add a volume entry above (e.g. ``- ~/.hermes/google-chat-sa.json:/secrets/google-chat-sa.json:ro``)

# then set GOOGLE_CHAT_SERVICE_ACCOUNT_JSON to that mount path.

# - GOOGLE_CHAT_PROJECT_ID=${GOOGLE_CHAT_PROJECT_ID}

# - GOOGLE_CHAT_SUBSCRIPTION_NAME=${GOOGLE_CHAT_SUBSCRIPTION_NAME}

# - GOOGLE_CHAT_SERVICE_ACCOUNT_JSON=${GOOGLE_CHAT_SERVICE_ACCOUNT_JSON}

# - GOOGLE_CHAT_ALLOWED_USERS=${GOOGLE_CHAT_ALLOWED_USERS}

command: ["gateway", "run"]



dashboard:

image: hermes-agent

container_name: hermes-dashboard

restart: unless-stopped

network_mode: host

depends_on:

gateway
volumes:

~/.hermes:/opt/data
environment:

HERMES_UID=${HERMES_UID:-10000}
HERMES_GID=${HERMES_GID:-10000}
# Localhost-only. For remote access, tunnel via `ssh -L 9119:localhost:9119`.

command: ["dashboard", "--host", "127.0.0.1", "--no-open"]

=== HERMES ENV KEYS ===

362:# DISCORD INTEGRATION

371:# DISCORD_BOT_TOKEN=

372:# DISCORD_ALLOWED_USERS= # Comma-separated Discord user IDs (or usernames)

373:# DISCORD_ALLOWED_ROLES= # Optional: comma-separated role IDs (anyone with the role)

374:# DISCORD_HOME_CHANNEL= # Channel ID for cron delivery (or type /set-home in Discord)

393:# TELEGRAM INTEGRATION

396:# TELEGRAM_BOT_TOKEN=

397:# TELEGRAM_ALLOWED_USERS= # Comma-separated user IDs

398:# TELEGRAM_HOME_CHANNEL= # Default chat for cron delivery

399:# TELEGRAM_HOME_CHANNEL_NAME= # Display name for home channel

400:# TELEGRAM_CRON_THREAD_ID= # Forum topic ID for cron deliveries; overrides TELEGRAM_HOME_CHANNEL_THREAD_ID for cron so replies work in topic mode

404:# TELEGRAM_WEBHOOK_URL=https://my-app.fly.dev/telegram

405:# TELEGRAM_WEBHOOK_PORT=8443

406:# TELEGRAM_WEBHOOK_SECRET= # Recommended for production

426:# GATEWAY_ALLOW_ALL_USERS=false

root@evknz:/home/evankece325/homelab/ai-stack#

Sip, dari docker-compose.yml dan .env.example kedua repo sudah jelas semua kontraknya. Beberapa hal penting yang langsung kita bereskan di docker-compose.yml gabungan:

9Router memakai image resmi decolua/9router:latest dengan DATA_DIR=/app/data, port 20128, dan opsional headroom (ghcr.io/chopratejas/headroom:latest). Kita taruh semuanya di bridge network ai_nw, bind 127.0.0.1:20128:20128 (aman, tidak terbuka ke LAN), dan aktifkan REQUIRE_API_KEY=false dulu atau isi API_KEY kalau mau ketat.   
gemini-code-1797690966329.md

Hermes Agent default-nya memakai network_mode: host dengan API_SERVER_HOST / API_SERVER_KEY masih di-comment. Supaya bisa ngobrol dengan 9router dan custom-chat di dalam ai_nw, kita hapus network_mode: host, pasang networks: [ai_nw], aktifkan API_SERVER_HOST=0.0.0.0 + API_SERVER_KEY, dan arahkan OpenAI endpoint-nya ke [http://9](http://9)router:20128/v1.

UID/GID & Volume — kita pakai HERMES_UID=1000 & HERMES_GID=1000 (atau sesuaikan id -u evankece325) agar folder ./data/hermes tetap bisa dibaca :ro oleh custom-chat dan tidak terkunci root.

Rotasi log & batas RAM — tetap dipasang (json-file, 10m × 3, mem_limit) supaya HDD 500GB dan server Minecraft/PaperMC tidak terganggu.   
gemini-code-1797690966329.md

1. Siapkan .env untuk 9router dan hermes
Jalankan di terminal root@evknz:/home/evankece325/homelab/ai-stack#:

Bash
cd /home/evankece325/homelab/ai-stack
mkdir -p data/9router data/hermes data/custom-chat

# Buat secret acak
JWT_SEC=$(openssl rand -hex 24)
API_SEC=$(openssl rand -hex 24)
SALT_SEC=$(openssl rand -hex 16)
HERMES_KEY=$(openssl rand -hex 24)

# 1. File .env untuk 9Router
cat <<EOF > 9router/.env
JWT_SECRET=${JWT_SEC}
INITIAL_PASSWORD=ganti-password-9router-kamu
DATA_DIR=/app/data
PORT=20128
NODE_ENV=production
API_KEY_SECRET=${API_SEC}
MACHINE_ID_SALT=${SALT_SEC}
ENABLE_REQUEST_LOGS=false
OBSERVABILITY_ENABLED=true
AUTH_COOKIE_SECURE=false
REQUIRE_API_KEY=false
BASE_URL=http://127.0.0.1:20128
NEXT_PUBLIC_BASE_URL=http://127.0.0.1:20128
EOF

# 2. Catat HERMES_KEY yang sama ke custom-chat/.env
grep -v '^HERMES_KEY=' custom-chat/.env > custom-chat/.env.tmp 2>/dev/null || true
echo "HERMES_KEY=${HERMES_KEY}" >> custom-chat/.env.tmp
mv custom-chat/.env.tmp custom-chat/.env

# 3. Simpan HERMES_KEY untuk docker-compose root
cat <<EOF > .env
HERMES_API_SERVER_KEY=${HERMES_KEY}
HERMES_UID=$(id -u evankece325)
HERMES_GID=$(id -g evankece325)
EOF

echo "ENV READY"
Catatan: Nanti setelah 9Router nyala dan kamu sudah membuat API Key di dashboard 9Router, kamu bisa mengisi ROUTER_KEY=... di custom-chat/.env dan mengubah REQUIRE_API_KEY=true.

2. Tulis docker-compose.yml Final (Satu Stack di ai_nw)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/docker-compose.yml
networks:
  ai_nw:
    name: ai_nw
    driver: bridge

services:
  headroom:
    image: ghcr.io/chopratejas/headroom:latest
    container_name: headroom
    restart: unless-stopped
    networks:
      - ai_nw
    ports:
      - "127.0.0.1:8787:8787"
    mem_limit: 256m
    cpus: "0.5"
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  9router:
    image: decolua/9router:latest
    container_name: 9router
    restart: unless-stopped
    depends_on:
      - headroom
    networks:
      - ai_nw
    ports:
      - "127.0.0.1:20128:20128"
    env_file:
      - ./9router/.env
    environment:
      DATA_DIR: /app/data
      PORT: "20128"
      HOSTNAME: "0.0.0.0"
      NODE_ENV: production
      HEADROOM_URL: http://headroom:8787
    volumes:
      - ./data/9router:/app/data
    mem_limit: 512m
    cpus: "1.0"
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  hermes:
    build: ./hermes-agent
    image: hermes-agent
    container_name: hermes
    restart: unless-stopped
    depends_on:
      - 9router
    networks:
      - ai_nw
    environment:
      - HERMES_UID=${HERMES_UID:-1000}
      - HERMES_GID=${HERMES_GID:-1000}
      - API_SERVER_HOST=0.0.0.0
      - API_SERVER_KEY=${HERMES_API_SERVER_KEY}
      - OPENAI_BASE_URL=http://9router:20128/v1
      - OPENAI_API_KEY=dummy-key-from-9router
    volumes:
      - ./data/hermes:/opt/data
    command: ["gateway", "run"]
    mem_limit: 1024m
    cpus: "1.5"
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  custom-chat:
    build: ./custom-chat
    container_name: custom-chat
    restart: unless-stopped
    depends_on:
      - 9router
    networks:
      - ai_nw
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - ./custom-chat/.env
    environment:
      ROUTER_URL: http://9router:20128/v1
      HERMES_URL: http://hermes:8642/v1
      HERMES_DATA_DIR: /hermes-data
    volumes:
      - ./data/hermes:/hermes-data:ro
      - ./data/custom-chat:/app/data
    mem_limit: 256m
    cpus: "0.5"
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
EOF
(Catatan: hermes-dashboard sengaja tidak dinyalakan dulu supaya hemat RAM — kamu tetap bisa menambahkannya nanti kalau butuh.)

3. Nyalakan headroom, 9router, dan hermes
Jalankan satu per satu agar build hermes-agent tidak terasa lama menumpuk:

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d headroom 9router
sleep 6
docker compose up -d --build hermes
docker compose up -d custom-chat
4. Verifikasi Status & Indikator Hijau
Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
curl -s -o /dev/null -w "9router /v1/models: %{http_code}\n" http://127.0.0.1:20128/v1/models
docker exec custom-chat python -c "import urllib.request; print('from custom-chat -> 9router:', urllib.request.urlopen('http://9router:20128/v1/models', timeout=5).status)"
docker logs hermes --tail 25
Setelah itu:

Buka dashboard 9Router di [http://127.0.0.1:20128](http://127.0.0.1:20128) (pakai SSH tunnel ssh -L 20128:127.0.0.1:20128 evankece325@100.77.122.17 atau tailscale serve), login pakai password INITIAL_PASSWORD, lalu sambungkan minimal 1 provider / API key / free tier.   
gemini-code-1797690966329.md

Refresh [http://127.0.0.1:3000](http://127.0.0.1:3000) (Ctrl + Shift + R) — indikator ● 9Router dan ● Hermes di pojok kanan atas seharusnya langsung berubah hijau, dropdown model terisi, dan pesan chat sudah langsung dibalas AI.

Kalau salah satu container (9router atau hermes) gagal start atau log-nya memunculkan error, tempelkan hasil docker logs 9router --tail 30 / docker logs hermes --tail 30 ke sini.

root@evknz:/home/evankece325/homelab/ai-stack# docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

curl -s -o /dev/null -w "9router /v1/models: %{http_code}\n" http://127.0.0.1:20128/v1/models

docker exec custom-chat python -c "import urllib.request; print('from custom-chat -> 9router:', urllib.request.urlopen('http://9router:20128/v1/models', timeout=5).status)"

docker logs hermes --tail 25

NAMES STATUS PORTS

custom-chat Up About a minute 127.0.0.1:3000->3000/tcp

hermes Up About a minute

9router Up 22 minutes 127.0.0.1:20128->20128/tcp

headroom Up 22 minutes (healthy) 127.0.0.1:8787->8787/tcp

f32b74ed-cbe2-49fc-8e19-d5f192bb846e Up 6 hours 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 Up 6 hours 0.0.0.0:25555->25555/tcp, 0.0.0.0:25555->25555/udp

mc-updater-frontend Up 3 days 127.0.0.1:8095->3000/tcp

mc-updater-backend Up 3 days 127.0.0.1:8096->8000/tcp

ptero-panel Up 6 days 443/tcp, 9000/tcp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

status-monitor Up About an hour (healthy) 100.77.122.17:8090->8000/tcp, 127.0.0.1:8090->8000/tcp

nc-app Up 6 days 100.77.122.17:8081->80/tcp, 127.0.0.1:8081->80/tcp

npm Up 6 days (healthy) 0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp, 100.77.122.17:81->81/tcp, 127.0.0.1:81->81/tcp

quick-tunnel Up 2 days

nc-db Up 6 days 3306/tcp

nc-redis Up 6 days 6379/tcp

ptero-redis Up 6 days 6379/tcp

ptero-db Up 6 days 3306/tcp

9router /v1/models: 401

Traceback (most recent call last):

File "<string>", line 1, in <module>

File "/usr/local/lib/python3.12/urllib/request.py", line 215, in urlopen

return opener.open(url, data, timeout)

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 521, in open

response = meth(req, response)

^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 630, in http_response

response = self.parent.error(

^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 559, in error

return self._call_chain(*args)

^^^^^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 492, in _call_chain

result = func(*args)

^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 639, in http_error_default

raise HTTPError(req.full_url, code, msg, hdrs, fp)

urllib.error.HTTPError: HTTP Error 401: Unauthorized

reconcile: profile=default prior_state=running action=started

cont-init: info: /etc/cont-init.d/02-reconcile-profiles exited 0

s6-rc: info: service legacy-cont-init successfully started

s6-rc: info: service profile-gateways: starting

s6-rc: info: service main-hermes: starting

s6-rc: info: service dashboard: starting

s6-rc: info: service profile-gateways successfully started

s6-rc: info: service main-hermes successfully started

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



2026-12-19 18:27:20,680 WARNING gateway.platforms.api_server: [Api_Server] API server is network-accessible (0.0.0.0) AND the terminal backend is 'local' (unsandboxed). Agent work dispatched through this endpoint runs as the host user with full terminal/file access. Strongly consider a sandboxed backend (terminal.backend: docker) and firewalling this port to trusted networks only.

root@evknz:/home/evankece325/homelab/ai-stack#

Keempat container (headroom, 9router, hermes, custom-chat) sudah Up di ai_nw, dan jaringan Docker antar-container sudah tersambung. Satu-satunya penghalang yang terlihat sekarang adalah 9router menolak request /v1/models dengan 401 Unauthorized — artinya request tanpa API key ditolak (kemungkinan karena autentikasi API key di 9Router aktif, atau container 9router yang sudah hidup 22 menit belum memuat perubahan .env baru).

Efeknya langsung terasa ke dua layanan:

Di custom-chat, ROUTER_KEY belum terisi sehingga /api/models dan pengiriman chat akan gagal 401 (meski titik ● 9Router di UI bisa terlihat hijau karena /api/status menganggap kode < 500 sebagai hidup).

Di hermes, env masih memakai OPENAI_API_KEY=dummy-key-from-9router, jadi panggilan LLM dari Hermes ke 9Router juga akan ikut ditolak 401.

Catatan soal log WARNING di hermes: pesan itu justru mengonfirmasi API server Hermes (:8642) sudah aktif di ai_nw. Karena service hermes tidak memetakan ports: ke host dan tidak me-mount docker.sock, backend terminal local itu hanya terisolasi di dalam container hermes — tetap jangan pernah buka port 8642 ke publik.

Langkah Penyelesaian
Cek penyebab 401 pada 9router dan pastikan hermes:8642 sudah merespons custom-chat
Jalankan di terminal root@evknz:/home/evankece325/homelab/ai-stack#:

Bash
cd /home/evankece325/homelab/ai-stack
echo "=== 9ROUTER 401 DETAIL & ENV ==="
curl -i -s http://127.0.0.1:20128/v1/models | head -n 20
echo
docker exec 9router sh -c 'env | grep -iE "REQUIRE_API_KEY|NODE_ENV|PORT|DATA_DIR"'
echo "=== TEST CUSTOM-CHAT -> HERMES ==="
docker exec custom-chat python -c "import os, urllib.request, urllib.error; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); r=urllib.request.urlopen(req, timeout=5); print('hermes:', r.status, r.read().decode()[:300])"
echo "=== 9ROUTER LOGS ==="
docker logs 9router --tail 20
Verifikasi: hermes: mencetak 200 (berarti jalur custom-chat → hermes beres dan autentikasi HERMES_KEY cocok), serta kamu melihat isi JSON error 401 dan nilai REQUIRE_API_KEY yang aktif di container 9router.

Login ke Dashboard 9Router, sambungkan provider, dan buat API Key
Dari laptop/PC kamu (bukan di SSH server), buka tunnel sementara:

Bash
ssh -L 20128:127.0.0.1:20128 evankece325@100.77.122.17
Lalu buka [http://127.0.0.1:20128](http://127.0.0.1:20128) di browser (alternatif harian yang lebih praktis nanti: tailscale serve ke [http://127.0.0.1:20128](http://127.0.0.1:20128)).

Login menggunakan password di 9router/.env (INITIAL_PASSWORD, atau password default 123456 bila database 9router dibuat sebelum .env diisi — segera ganti jika masih default).   
gemini-code-1797690966329.md

Sambungkan minimal 1 provider / API key / combo di dashboard 9Router.

Buat API Key baru di bagian manajemen API key dashboard 9Router, lalu salin nilainya. (Solusi ini lebih aman daripada mematikan REQUIRE_API_KEY.)   
gemini-code-1797690966329.md

Verifikasi: Di dashboard 9Router sudah tampil minimal 1 provider/model aktif dan kamu sudah memegang satu string API key baru.

Pasang API Key 9Router ke custom-chat dan hermes, lalu recreate keduanya
Di terminal server, ganti TEMPEL_API_KEY_9ROUTER dengan key yang baru disalin (biarkan di dalam tanda kutip tunggal):

Bash
cd /home/evankece325/homelab/ai-stack
NR_KEY='TEMPEL_API_KEY_9ROUTER'

# Pastikan custom-chat memakai key tersebut
grep -v '^ROUTER_KEY=' custom-chat/.env > custom-chat/.env.tmp 2>/dev/null || true
echo "ROUTER_KEY=${NR_KEY}" >> custom-chat/.env.tmp
mv custom-chat/.env.tmp custom-chat/.env

# Simpan juga untuk container hermes
grep -v '^NINE_ROUTER_API_KEY=' .env > .env.tmp 2>/dev/null || true
echo "NINE_ROUTER_API_KEY=${NR_KEY}" >> .env.tmp
mv .env.tmp .env

# Ganti dummy key di docker-compose.yml agar Hermes memakai API key asli
sed -i 's|OPENAI_API_KEY=dummy-key-from-9router|OPENAI_API_KEY=${NINE_ROUTER_API_KEY}|g' docker-compose.yml

# Muat ulang custom-chat dan hermes
docker compose up -d custom-chat hermes
(Kalau pada langkah 1 ternyata 9router berjalan tanpa REQUIRE_API_KEY=true dan kamu justru ingin membiarkan key kosong untuk uji lokal dulu, jalankan docker compose up -d --force-recreate 9router — namun memakai API key asli tetap jauh lebih rapi.)

Verifikasi: Jalankan pengecekan ulang koneksi dari dalam container custom-chat:

Bash
docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://9router:20128/v1/models', headers={'Authorization':'Bearer '+os.getenv('ROUTER_KEY','')}); r=urllib.request.urlopen(req, timeout=5); print('9router:', r.status, r.read().decode()[:300])"
Output harus mencetak 9router: 200 diikuti JSON daftar model.

Uji kirim pesan di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R di tab [http://127.0.0.1:3000](http://127.0.0.1:3000), cek kedua indikator kanan atas, pilih model yang muncul di dropdown, lalu kirim 1 pesan tes pada mode Chat Cepat dan 1 pesan tes pada mode Agent.

Verifikasi: Indikator ● 9Router dan ● Hermes hijau, dropdown model menampilkan daftar model/combo dari 9Router (bukan hanya auto (9Router)), balasan AI mengalir (streaming) dan tetap tersimpan saat F5.

Kalau di langkah 1 hermes: ternyata bukan 200 atau 9router tetap mengembalikan 401/403 sesudah langkah 3, tempelkan hasil output langkah 1 dan docker logs hermes --tail 30 ke sini.

root@evknz:/home/evankece325/homelab/ai-stack# cd /home/evankece325/homelab/ai-stack

echo "=== 9ROUTER 401 DETAIL & ENV ==="

curl -i -s http://127.0.0.1:20128/v1/models | head -n 20

echo

docker exec 9router sh -c 'env | grep -iE "REQUIRE_API_KEY|NODE_ENV|PORT|DATA_DIR"'

echo "=== TEST CUSTOM-CHAT -> HERMES ==="

docker exec custom-chat python -c "import os, urllib.request, urllib.error; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); r=urllib.request.urlopen(req, timeout=5); print('hermes:', r.status, r.read().decode()[:300])"

echo "=== 9ROUTER LOGS ==="

docker logs 9router --tail 20

=== 9ROUTER 401 DETAIL & ENV ===

HTTP/1.1 401 Unauthorized

content-type: application/json

Vary: Accept-Encoding

Date: Sat, 19 Dec 2026 18:29:28 GMT

Connection: keep-alive

Keep-Alive: timeout=5

Transfer-Encoding: chunked



{"error":"API key required for remote API access"}

PORT=20128

DATA_DIR=/app/data

NODE_ENV=production

REQUIRE_API_KEY=false

=== TEST CUSTOM-CHAT -> HERMES ===

hermes: 200 {"object": "list", "data": [{"id": "hermes-agent", "object": "model", "created": 1797704969, "owned_by": "hermes", "permission": [], "root": "hermes-agent", "parent": null}]}

=== 9ROUTER LOGS ===

▲ Next.js 16.5.1

Local: http://localhost:20128
Network: http://0.0.0.0:20128
✓ Ready in 0ms

✓ Running next.config took 7ms

(node:1) [MODULE_TYPELESS_PACKAGE_JSON] Warning: Module type of file:///app/src/sse/services/backgroundTokenRefresh.js is not specified and it doesn't parse as CommonJS.

Reparsing as ES module because module syntax was detected. This incurs a performance overhead.

To eliminate this warning, add "type": "module" to /app/package.json.

(Use `node --trace-warnings ...` to show where the warning was created)

[DB] Driver: better-sqlite3 | file: /app/data/db/data.sqlite

[DB][migrate] applied #1 initial

[modelCatalog] 7023 models, 328 providers, 1901.9KB

root@evknz:/home/evankece325/homelab/ai-stack#

Bug frontend evknz AI sudah tuntas: pesan user, navigasi cabang < 2/2 >, kartu balasan error Upstream 401, serta indikator ● 9Router dan ● Hermes sama-sama sudah hijau. Jalur custom-chat → hermes:8642 juga sudah lolos dengan hermes: 200 dan model hermes-agent.   
image_f3ab7d.jpg

Satu-satunya penghalang tersisa ada di autentikasi 9router. Meski REQUIRE_API_KEY=false sudah aktif di env container, respons 401 menyebutkan "API key required for remote API access" — artinya request yang masuk lewat jaringan bridge Docker (dari custom-chat maupun port-forward host) tidak dianggap loopback oleh 9router, sehingga API key tetap wajib untuk akses /v1/*.

Langkah Menyalakan Balasan AI
Buka dashboard 9router, sambungkan provider, dan buat API Key
Di terminal laptop Windows kamu (PowerShell/CMD, bukan terminal SSH server), buka port forward untuk dashboard 9router (kalau sebelumnya kamu sudah forward port 3000 lewat VS Code/SSH, cukup tambahkan port 20128):   
gemini-code-1797690966329.md

PowerShell
ssh -L 20128:127.0.0.1:20128 evankece325@100.77.122.17
Cek password login di terminal server (atau coba default 123456 bila database sempat dibuat sebelum .env terisi):

Bash
grep '^INITIAL_PASSWORD=' /home/evankece325/homelab/ai-stack/9router/.env
Setelah itu buka [http://127.0.0.1:20128](http://127.0.0.1:20128) di browser, login, sambungkan minimal 1 provider / model (atau combo), lalu buat 1 API Key dari menu manajemen API key di dashboard 9router dan salin nilainya.

Verifikasi: Minimal satu provider/model tampil aktif di dashboard 9router dan kamu sudah menyalin satu string API key baru.

Pasang API Key 9router ke custom-chat dan hermes
Di terminal server, ganti TEMPEL_API_KEY_9ROUTER dengan key yang baru disalin (pertahankan tanda kutip tunggal):

Bash
cd /home/evankece325/homelab/ai-stack
NR_KEY='TEMPEL_API_KEY_9ROUTER'

# Update ROUTER_KEY di custom-chat/.env
grep -v '^ROUTER_KEY=' custom-chat/.env > custom-chat/.env.tmp 2>/dev/null || true
printf 'ROUTER_KEY=%s\n' "$NR_KEY" >> custom-chat/.env.tmp
mv custom-chat/.env.tmp custom-chat/.env

# Simpan NINE_ROUTER_API_KEY di .env root untuk container hermes
grep -v '^NINE_ROUTER_API_KEY=' .env > .env.tmp 2>/dev/null || true
printf 'NINE_ROUTER_API_KEY=%s\n' "$NR_KEY" >> .env.tmp
mv .env.tmp .env

# Pastikan hermes memakai env key asli, bukan dummy-key-from-9router
sed -i 's|OPENAI_API_KEY=dummy-key-from-9router|OPENAI_API_KEY=${NINE_ROUTER_API_KEY}|g' docker-compose.yml

# Muat ulang kedua container dengan env terbaru
docker compose up -d --force-recreate custom-chat hermes
Verifikasi: Kedua container kembali berstatus Up pada docker ps --filter name=custom-chat --filter name=hermes.

Tes koneksi custom-chat → 9router dan custom-chat → hermes
Tunggu beberapa detik sampai hermes selesai start, lalu jalankan kedua tes ini di server:

Bash
docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://9router:20128/v1/models', headers={'Authorization':'Bearer '+os.getenv('ROUTER_KEY','')}); r=urllib.request.urlopen(req, timeout=5); print('9router:', r.status, r.read().decode()[:300])"

docker exec -i custom-chat python - <<'PY'
import json, os, urllib.error, urllib.request
req = urllib.request.Request(
    "http://hermes:8642/v1/chat/completions",
    data=json.dumps({
        "model": "hermes-agent",
        "messages": [{"role": "user", "content": "balas singkat: ok"}],
    }).encode(),
    headers={
        "Authorization": "Bearer " + os.getenv("HERMES_KEY", ""),
        "Content-Type": "application/json",
    },
)
try:
    with urllib.request.urlopen(req, timeout=45) as r:
        print("hermes chat:", r.status, r.read().decode()[:400])
except urllib.error.HTTPError as e:
    print("hermes chat ERR:", e.code, e.read().decode()[:400])
PY
Verifikasi: Baris pertama mencetak 9router: 200 beserta JSON daftar model (bukan 401 lagi), dan baris kedua mencetak hermes chat: 200 dengan balasan singkat.

Uji langsung di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R di browser, buka dropdown model (di sebelah tombol Agent), pilih model/combo dari 9router, lalu kirim pesan pada mode Chat Cepat dan mode Agent.

Verifikasi: Dropdown tidak lagi hanya berisi auto (9Router), balasan AI mengalir normal (streaming) tanpa kartu Upstream 401, dan tetap tersimpan setelah F5.

Kalau 9router: 200 sudah berhasil tetapi hermes chat mengembalikan error (misalnya karena Hermes membaca konfigurasi provider dari file di data/hermes/ alih-alih env OPENAI_BASE_URL), tempelkan hasil langkah 3 beserta docker logs hermes --tail 25 dan ls -la /home/evankece325/homelab/ai-stack/data/hermes.

root@evknz:~# docker ps --filter name=custom-chat --filter name=hermes

CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES

root@evknz:~#

Hasil kosong berarti custom-chat dan hermes sedang tidak dalam status Up — kemungkinan besar keduanya berhenti (Exited/Created) atau sempat terhapus lalu gagal dibuat ulang saat docker compose up -d --force-recreate dijalankan (perintah docker ps tanpa -a menyembunyikan container yang berhenti). Perhatikan juga prompt kamu sedang di root@evknz:~#, jadi pastikan masuk dulu ke folder stack sebelum menjalankan docker compose.

Langkah Diagnosa & Pemulihan
Cek semua status container (termasuk yang berhenti atau gagal start)
Jalankan perintah ini untuk melihat kondisi keempat layanan stack AI:

Bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|custom-chat|hermes|9router|headroom"
Verifikasi: Cek kolom STATUS. Jika tertulis Exited, Created, atau Restarting, container masih ada tapi gagal jalan; jika baris custom-chat atau hermes tidak muncul sama sekali, container terhapus saat recreate dan gagal dibuat ulang.

Validasi docker-compose.yml dan format key di .env (tanpa menampilkan isi key)
Masuk ke folder stack lalu cek apakah ada error sintaks Compose, placeholder yang belum diganti, atau karakter $ yang ikut terinterpolasi:

Bash
cd /home/evankece325/homelab/ai-stack
docker compose config --quiet && echo "COMPOSE OK" || docker compose config 2>&1 | tail -n 20
grep -n 'OPENAI_API_KEY' docker-compose.yml
python3 - <<'PY'
from pathlib import Path
for f, k in [(".env", "NINE_ROUTER_API_KEY"), ("custom-chat/.env", "ROUTER_KEY")]:
    p = Path(f)
    if not p.is_file():
        print(f, "TIDAK ADA")
        continue
    lines = [l.split("=", 1)[1] for l in p.read_text().splitlines() if l.startswith(k + "=")]
    v = lines[-1] if lines else ""
    print(f, k, "len=", len(v), "has_$=", "$" in v, "placeholder=", "TEMPEL_" in v, "has_quote=", ('"' in v or "'" in v))
PY
Verifikasi: Output menampilkan COMPOSE OK, baris OPENAI_API_KEY=${NINE_ROUTER_API_KEY}, len= lebih dari 0, serta has_$= False, placeholder= False, dan has_quote= False. (Jika has_$= True, bungkus nilainya dengan tanda kutip tunggal di .env atau gandakan $ menjadi $$ agar tidak dirusak interpolasi Docker Compose.)

Baca log terakhir jika container berstatus Exited / Restarting
Lewati langkah ini jika di langkah 1 kedua container benar-benar tidak ada.

Bash
docker logs custom-chat --tail 30 2>&1
echo "---"
docker logs hermes --tail 30 2>&1
Verifikasi: Output menampilkan pesan error spesifik (jika crash), atau pesan No such container bila memang terhapus.

Jalankan ulang custom-chat dan hermes lalu cek statusnya
Jika langkah 2 mencetak COMPOSE OK, naikkan kembali kedua container:

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d custom-chat hermes
sleep 5
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|custom-chat|hermes|9router|headroom"
Verifikasi: Kedua baris custom-chat dan hermes muncul dengan status Up ..., dan custom-chat menampilkan 127.0.0.1:3000->3000/tcp.

Tes ulang koneksi custom-chat → 9router
Setelah keduanya Up, jalankan verifikasi singkat:

Bash
docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://9router:20128/v1/models', headers={'Authorization':'Bearer '+os.getenv('ROUTER_KEY','')}); r=urllib.request.urlopen(req, timeout=5); print('9router:', r.status, r.read().decode()[:300])"
Verifikasi: Terminal mencetak 9router: 200 beserta potongan JSON daftar model.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 121 dari 151
FILE-INI          : part_121_dari_151.md
KATA-GLOBAL       : #510,192 s.d. #514,787 dari 650,101 kata
SHA256-ISI        : 593fff5d216b
ID-KELUAR         : [BATAS-121]  --> cocokkan dengan ID-MASUK di awal part_122_dari_151.md
BERLANJUT-KE      : part_122_dari_151.md (dimulai di kata global #514,788)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... r=urllib.request.urlopen(req, timeout=5); print('9router:', r.status, r.read().decode()[:300])" Verifikasi: Terminal mencetak 9router: 200 beserta potongan JSON daftar model."
AWAL-BAGIAN-BARU  : "Jika pada langkah 4 salah satunya masih gagal menjadi Up (atau langkah 2 tidak mencetak ..."
=============================================================== -->
