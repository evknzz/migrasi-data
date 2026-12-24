<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 113 dari 151
FILE-INI          : part_113_dari_151.md
KATA-GLOBAL       : #473,435 s.d. #478,034 dari 650,101 kata (4,600 kata)
SHA256-ISI        : d9993b9a4094
ID-MASUK          : [BATAS-112]  <-- cocokkan dengan ID-KELUAR di akhir part_112_dari_151.md
TERSAMBUNG-DARI   : part_112_dari_151.md (berakhir di kata global #473,434)
AKHIR-BAGIAN-LALU : "... += decoder.decode(value, { stream: true }); const blocks = buffer.split("\n\n"); buffer = blocks.pop() || "";"
AWAL-BAGIAN-INI   : "for (const block of blocks) { if (!block.trim() || block.trim().startsWith(":")) continue; let evName = "message"; ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
      for (const block of blocks) {
        if (!block.trim() || block.trim().startsWith(":")) continue;
        let evName = "message";
        const dataLines = [];
        for (const line of block.split("\n")) {
          if (line.startsWith(":")) continue;
          if (line.startsWith("event:")) evName = line.slice(6).trim();
          else if (line.startsWith("data:")) dataLines.push(line.slice(5).trim());
        }
        if (!dataLines.length) continue;
        const raw = dataLines.join("\n");
        if (raw === "[DONE]") return;
        let parsed = null;
        try { parsed = JSON.parse(raw); } catch (_) { continue; }
        if (handlers[evName]) handlers[evName](parsed);
      }
    }
  }

  function buildAssistantCard(msg, onRegenerate) {
    const body = document.createElement("div");
    body.className = "msg-assistant-body";
    if (msg.id) body.dataset.msgId = msg.id;

    let thinkEl = null;
    if (msg.thinking_steps) {
      thinkEl = document.createElement("details");
      thinkEl.className = "thinking-block";
      thinkEl.innerHTML = `<summary>Langkah / Penalaran</summary><div class="thinking-body">${esc(msg.thinking_steps)}</div>`;
      body.appendChild(thinkEl);
    }

    const contentEl = document.createElement("div");
    contentEl.className = "msg-content";
    renderMarkdown(contentEl, msg.content || "", false);
    body.appendChild(contentEl);

    const metaEl = document.createElement("div");
    metaEl.className = "msg-meta";
    updateMetaBar(metaEl, msg, onRegenerate);
    body.appendChild(metaEl);

    return { body, contentEl, metaEl, thinkEl };
  }

  function updateMetaBar(metaEl, msg, onRegenerate) {
    const reqM = msg.requested_model || "";
    const actM = msg.actual_model || reqM;
    const fellBack = Boolean(reqM && actM && reqM !== actM);
    const badgeLabel = fellBack ? `${reqM} → ${actM}` : (actM || "model");
    metaEl.innerHTML = "";

    const badge = document.createElement("span");
    badge.className = `model-badge${fellBack ? " fallback" : ""}`;
    badge.textContent = badgeLabel;
    metaEl.appendChild(badge);

    if (msg.tokens_est) {
      const tk = document.createElement("span");
      tk.textContent = `~${msg.tokens_est} tok`;
      metaEl.appendChild(tk);
    }

    const copyBtn = document.createElement("button");
    copyBtn.className = "msg-action-btn";
    copyBtn.type = "button";
    copyBtn.textContent = "Salin";
    copyBtn.addEventListener("click", async () => {
      try {
        await navigator.clipboard.writeText(msg.content || "");
        copyBtn.textContent = "Disalin ✓";
        setTimeout(() => (copyBtn.textContent = "Salin"), 1300);
      } catch (_) {}
    });
    metaEl.appendChild(copyBtn);

    if (msg.parent_id && onRegenerate) {
      const regenBtn = document.createElement("button");
      regenBtn.className = "msg-action-btn";
      regenBtn.type = "button";
      regenBtn.textContent = "↻ Ulangi";
      regenBtn.addEventListener("click", () => onRegenerate(msg));
      metaEl.appendChild(regenBtn);
    }
  }

  function renderMessages(container, messages, onRegenerate) {
    container.innerHTML = "";
    if (!messages.length) return false;

    for (let i = 0; i < messages.length; i++) {
      const m = messages[i];
      if (m.role === "user") {
        const row = document.createElement("div");
        row.className = "msg-row";
        const bubble = document.createElement("div");
        bubble.className = "msg-user";
        bubble.textContent = m.content;
        row.appendChild(bubble);
        container.appendChild(row);
        continue;
      }

      if (m.compare_group && messages[i + 1] && messages[i + 1].compare_group === m.compare_group) {
        const row = document.createElement("div");
        row.className = "msg-row compare-grid";
        const c1 = buildAssistantCard(m, onRegenerate);
        const c2 = buildAssistantCard(messages[i + 1], onRegenerate);
        const w1 = document.createElement("div"); w1.className = "compare-card"; w1.appendChild(c1.body);
        const w2 = document.createElement("div"); w2.className = "compare-card"; w2.appendChild(c2.body);
        row.appendChild(w1);
        row.appendChild(w2);
        container.appendChild(row);
        i++;
        continue;
      }

      const row = document.createElement("div");
      row.className = "msg-row";
      const wrap = document.createElement("div");
      wrap.className = "msg-assistant-wrap";
      const av = document.createElement("div");
      av.className = "msg-ai-avatar";
      av.textContent = m.requested_model === "hermes-agent" ? "H" : "AI";
      const card = buildAssistantCard(m, onRegenerate);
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
          fullText += `\n\n> ⚠ ${d.message || "Terjadi kesalahan"}`;
          scheduleRender();
        },
        done: (d) => {
          msgObj.actual_model = d.actual_model || msgObj.requested_model;
          msgObj.tokens_est = d.tokens_est || 0;
        },
      });

      if (renderTimer) clearTimeout(renderTimer);
      msgObj.content = fullText;
      uiSlot.contentEl.classList.remove("streaming-cursor");
      renderMarkdown(uiSlot.contentEl, fullText, false);
      updateMetaBar(uiSlot.metaEl, msgObj, onFinish ? (m) => onFinish.onRegen(m) : null);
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
    renderMessages,
    createStreamPlaceholder,
    runOneStream,
    stopAll,
    isStreaming,
    openLivePreview,
  };
})();
EOF
D. /static/js/app.js (State, Persistensi Tema 2 Lapis, Auth + Google OAuth, Sidebar, Settings, Admin)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/js/app.js
(() => {
  const { esc } = window.ChatUI;
  const PREFS_KEY = "evai_prefs_v1";

  const THEMES = [
    { id: "natal", label: "Natal", swatch: "linear-gradient(135deg,#b82936,#1d6b4c)" },
    { id: "gelap", label: "Gelap", swatch: "linear-gradient(135deg,#0b0d12,#818cf8)" },
    { id: "biru-muda", label: "Biru Muda", swatch: "linear-gradient(135deg,#e0f2fe,#0284c7)" },
    { id: "claude", label: "Claude", swatch: "linear-gradient(135deg,#f5f2eb,#c96442)" },
    { id: "chatgpt-light", label: "ChatGPT Light", swatch: "linear-gradient(135deg,#ffffff,#10a37f)" },
    { id: "chatgpt-dark", label: "ChatGPT Dark", swatch: "linear-gradient(135deg,#212121,#10a37f)" },
    { id: "gemini", label: "Gemini", swatch: "linear-gradient(135deg,#4285f4,#9b72cb)" },
    { id: "midnight-cyan", label: "Midnight Cyan", swatch: "linear-gradient(135deg,#050b18,#22d3ee)" },
    { id: "matcha-sage", label: "Matcha Sage", swatch: "linear-gradient(135deg,#eff4ec,#4e7849)" },
    { id: "mocha-dark", label: "Mocha Dark", swatch: "linear-gradient(135deg,#1e1e2e,#cba6f7)" },
    { id: "sepia-paper", label: "Sepia Paper", swatch: "linear-gradient(135deg,#f4ecd8,#8f5425)" },
  ];

  const state = {
    user: null,
    csrf: "",
    authConfig: { needs_bootstrap: false, google_enabled: false, invite_only: true },
    prefs: loadLocalPrefs(),
    folders: [],
    activeFolderId: "",
    personas: [],
    conversations: [],
    currentConvId: null,
    currentConv: null,
    messages: [],
    models: [],
    mode: "router",
    activeLeafId: null,
    workbenchTab: "preview",
  };

  function loadLocalPrefs() {
    const def = { theme: "natal", font_style: "sans", glass_intensity: "medium", compare_enabled: false, default_model: "" };
    try {
      const raw = localStorage.getItem(PREFS_KEY);
      return raw ? { ...def, ...JSON.parse(raw) } : def;
    } catch (_) {
      return def;
    }
  }

  function applyPrefs(prefs) {
    state.prefs = { ...state.prefs, ...prefs };
    const root = document.documentElement;
    root.setAttribute("data-theme", state.prefs.theme || "natal");
    root.setAttribute("data-font", state.prefs.font_style || "sans");
    root.setAttribute("data-glass", state.prefs.glass_intensity || "medium");
    try { localStorage.setItem(PREFS_KEY, JSON.stringify(state.prefs)); } catch (_) {}
    updateCompareUI();
  }

  async function savePrefs(partial) {
    applyPrefs(partial);
    if (!state.user) return;
    try {
      const updated = await api("/api/preferences", { method: "PUT", body: JSON.stringify(partial) });
      applyPrefs(updated);
    } catch (err) {
      toast(err.message, true);
    }
  }

  async function api(path, opts = {}) {
    const method = (opts.method || "GET").toUpperCase();
    const headers = { ...(opts.headers || {}) };
    if (opts.body && !headers["Content-Type"]) headers["Content-Type"] = "application/json";
    if (method !== "GET" && method !== "HEAD" && state.csrf) headers["X-CSRF-Token"] = state.csrf;

    const resp = await fetch(path, { ...opts, method, headers, credentials: "same-origin" });
    if (resp.status === 401 && path !== "/api/auth/login" && path !== "/api/auth/me") {
      showAuthView();
      throw new Error("Sesi berakhir, silakan login ulang.");
    }
    let data = {};
    try { data = await resp.json(); } catch (_) {}
    if (!resp.ok) throw new Error(data.detail || `Error HTTP ${resp.status}`);
    return data;
  }

  function toast(msg, isErr = false) {
    const wrap = document.getElementById("toast-container");
    const el = document.createElement("div");
    el.className = `toast${isErr ? " err" : ""}`;
    el.textContent = msg;
    wrap.appendChild(el);
    setTimeout(() => el.remove(), 3400);
  }

  function showAuthView(bannerMsg = "", isErr = false) {
    state.user = null;
    state.csrf = "";
    document.getElementById("app-view").classList.add("hidden");
    document.getElementById("auth-view").classList.remove("hidden");
    const bn = document.getElementById("auth-banner");
    if (bannerMsg) {
      bn.textContent = bannerMsg;
      bn.className = `banner${isErr ? " err" : " ok"}`;
      bn.classList.remove("hidden");
    } else if (state.authConfig.needs_bootstrap) {
      bn.textContent = "Akun pertama yang mendaftar otomatis menjadi Admin.";
      bn.className = "banner ok";
      bn.classList.remove("hidden");
    } else {
      bn.classList.add("hidden");
    }
  }

  async function init() {
    applyPrefs(state.prefs);
    bindStaticEvents();

    const params = new URLSearchParams(window.location.search);
    const authErr = params.get("auth_error");
    if (authErr) window.history.replaceState({}, "", "/");

    try {
      state.authConfig = await api("/api/auth/config");
    } catch (_) {}
    updateGoogleButtons();

    try {
      const me = await api("/api/auth/me");
      state.user = me.user;
      state.csrf = me.csrf_token;
      await enterApp();
    } catch (_) {
      const errMap = {
        pending_approval: "Akun Google terdaftar dan menunggu persetujuan admin.",
        invalid_invite: "Kode undangan tidak valid atau sudah habis.",
        invite_required: "Pendaftaran membutuhkan kode undangan.",
        google_cancelled: "Login Google dibatalkan.",
        email_unverified: "Email Google belum terverifikasi.",
      };
      showAuthView(authErr ? (errMap[authErr] || `Gagal login Google (${authErr}).`) : "", Boolean(authErr && authErr !== "pending_approval"));
    }
  }

  function updateGoogleButtons() {
    const enabled = Boolean(state.authConfig.google_enabled);
    document.querySelectorAll(".btn-google-oauth").forEach((b) => {
      b.disabled = !enabled;
      b.title = enabled ? "Lanjutkan dengan akun Google" : "GOOGLE_CLIENT_ID belum diisi di .env";
      b.textContent = enabled ? "Lanjutkan dengan Google" : "Google Login (belum dikonfigurasi)";
    });
  }

  async function enterApp() {
    document.getElementById("auth-view").classList.add("hidden");
    document.getElementById("app-view").classList.remove("hidden");

    const isAdmin = state.user.role === "admin";
    document.getElementById("user-name").textContent = state.user.display_name || state.user.username;
    document.getElementById("user-role").textContent = isAdmin ? "ADMIN" : "USER";
    document.getElementById("user-avatar").textContent = (state.user.display_name || state.user.username || "U")[0].toUpperCase();
    document.getElementById("btn-mode-hermes").classList.toggle("hidden", !isAdmin);
    document.getElementById("btn-open-admin").classList.toggle("hidden", !isAdmin);
    document.getElementById("dot-hermes-wrap").classList.toggle("hidden", !isAdmin);
    if (!isAdmin) state.mode = "router";
    setModeUI(state.mode);

    try {
      const srvPrefs = await api("/api/preferences");
      applyPrefs(srvPrefs);
    } catch (_) {}

    await Promise.all([loadModels(), loadFolders(), loadPersonas(), loadConversations(), refreshStatus()]);
    renderEmptyState();
    setInterval(() => { if (!document.hidden && state.user) refreshStatus(); }, 30000);
  }

  async function loadModels() {
    try {
      const d = await api("/api/models");
      state.models = d.router_models || [];
      setDot("dot-router", d.router_online);
      const sel1 = document.getElementById("model-select");
      const sel2 = document.getElementById("model-select-2");
      const opts = ['<option value="auto">auto (9Router)</option>'].concat(
        state.models.map((m) => `<option value="${esc(m)}">${esc(m)}</option>`)
      ).join("");
      sel1.innerHTML = opts;
      sel2.innerHTML = opts;
      if (state.prefs.default_model && (state.prefs.default_model === "auto" || state.models.includes(state.prefs.default_model))) {
        sel1.value = state.prefs.default_model;
      }
      if (state.models.length >= 2) sel2.value = state.models[1];
    } catch (_) {
      setDot("dot-router", false);
    }
  }

  async function refreshStatus() {
    try {
      const d = await api("/api/status");
      setDot("dot-router", d.router_online);
      if (typeof d.hermes_online === "boolean") setDot("dot-hermes", d.hermes_online);
      const stBody = document.getElementById("wb-status-info");
      if (stBody) {
        stBody.innerHTML = `
          <div class="info-card"><strong>9Router (:20128):</strong> ${d.router_online ? "🟢 Online" : "🔴 Offline / belum dijalankan"}</div>
          ${state.user.role === "admin" ? `<div class="info-card"><strong>Hermes Agent (:8642):</strong> ${d.hermes_online ? "🟢 Online" : "🔴 Offline / belum dijalankan"}</div>` : ""}
          <div class="info-card"><strong>Mode DB:</strong> SQLite WAL + FTS5 · <strong>Chunked Upload &amp; Cron</strong> menyusul di Gelombang 2 &amp; 3.</div>
        `;
      }
    } catch (_) {}
  }

  function setDot(id, ok) {
    const el = document.getElementById(id);
    if (!el) return;
    el.className = `dot ${ok ? "on" : "off"}`;
  }

  async function loadFolders() {
    const d = await api("/api/folders");
    state.folders = d.folders || [];
    const box = document.getElementById("folder-chips");
    let html = `<button class="chip${state.activeFolderId === "" ? " active" : ""}" data-fid="">Semua</button>`;
    for (const f of state.folders) {
      html += `<button class="chip${state.activeFolderId === f.id ? " active" : ""}" data-fid="${esc(f.id)}">${esc(f.name)}</button>`;
    }
    box.innerHTML = html;
    box.querySelectorAll(".chip").forEach((btn) => {
      btn.addEventListener("click", () => {
        state.activeFolderId = btn.dataset.fid;
        loadFolders();
        loadConversations();
      });
    });
  }

  async function loadPersonas() {
    const d = await api("/api/personas");
    state.personas = d.personas || [];
    const sel = document.getElementById("persona-select");
    sel.innerHTML = `<option value="">Persona: Default</option>` +
      state.personas.map((p) => `<option value="${esc(p.id)}">${esc(p.name)}</option>`).join("");
  }

  async function loadConversations() {
    const q = state.activeFolderId ? `?folder_id=${encodeURIComponent(state.activeFolderId)}` : "";
    const d = await api(`/api/conversations${q}`);
    state.conversations = d.conversations || [];
    const list = document.getElementById("conv-list");
    if (!state.conversations.length) {
      list.innerHTML = `<div style="padding:14px;font-size:0.8rem;color:var(--text-muted);text-align:center;">Belum ada obrolan.</div>`;
      return;
    }
    list.innerHTML = state.conversations.map((c) => `
      <div class="conv-item${c.id === state.currentConvId ? " active" : ""}" data-cid="${esc(c.id)}">
        ${c.is_pinned ? `<span class="conv-pin" title="Disematkan">📌</span>` : ""}
        <span class="conv-title">${esc(c.title)}</span>
        <button class="conv-more" data-menu="${esc(c.id)}" title="Opsi">⋯</button>
      </div>
    `).join("");

    list.querySelectorAll(".conv-item").forEach((el) => {
      el.addEventListener("click", (e) => {
        if (e.target.dataset.menu) return;
        openConversation(el.dataset.cid);
        if (window.innerWidth <= 960) document.getElementById("app-shell").classList.add("sidebar-collapsed");
      });
    });
    list.querySelectorAll(".conv-more").forEach((btn) => {
      btn.addEventListener("click", (e) => {
        e.stopPropagation();
        openConvActions(btn.dataset.menu);
      });
    });
  }

  async function openConversation(convId) {
    try {
      const d = await api(`/api/conversations/${convId}`);
      state.currentConvId = convId;
      state.currentConv = d.conversation;
      state.messages = d.messages || [];
      state.activeLeafId = d.conversation.active_leaf_id;
      document.getElementById("active-title").textContent = d.conversation.title;
      document.getElementById("persona-select").value = d.conversation.persona_id || "";
      if (d.conversation.mode === "hermes" && state.user.role === "admin") setModeUI("hermes");
      else setModeUI("router");
      if (d.conversation.model && d.conversation.mode === "router") {
        const sel = document.getElementById("model-select");
        if ([...sel.options].some((o) => o.value === d.conversation.model)) sel.value = d.conversation.model;
      }

      const container = document.getElementById("messages-inner");
      const hasMsgs = window.ChatUI.renderMessages(container, state.messages, handleRegenerate);
      if (!hasMsgs) renderEmptyState();
      const scroller = document.getElementById("messages-scroll");
      scroller.scrollTop = scroller.scrollHeight;
      loadConversations();
    } catch (err) {
      toast(err.message, true);
    }
  }

  function startNewChat() {
    window.ChatUI.stopAll();
    updateSendButton(false);
    state.currentConvId = null;
    state.currentConv = null;
    state.messages = [];
    state.activeLeafId = null;
    document.getElementById("active-title").textContent = "Obrolan Baru";
    renderEmptyState();
    loadConversations();
  }

  function renderEmptyState() {
    const container = document.getElementById("messages-inner");
    const name = esc(state.user ? (state.user.display_name || state.user.username) : "");
    container.innerHTML = `
      <div class="empty-state glass">
        <div class="brand-mark" style="margin:0 auto;">ev</div>
        <h2>Halo, ${name}</h2>
        <p>Siap ngobrol lewat <strong>9Router</strong>${state.user && state.user.role === "admin" ? " atau jalankan tugas lewat <strong>Agent Mode (Hermes)</strong>" : ""}. Pilih pintasan cepat atau ketik pesan di bawah.</p>
        <div class="starter-grid">
          <button class="starter-card" data-prompt="Buatkan halaman kartu profil HTML + CSS minimalis bergaya glassmorphism lengkap dengan animasi lembut.">⚡ Bikin komponen HTML (Live Preview)</button>
          <button class="starter-card" data-prompt="Bantu review konfigurasi docker-compose.yml supaya hemat RAM di server CPU 2 core dan HDD 500GB.">🐳 Tips Docker hemat resource</button>
          <button class="starter-card" data-prompt="Jelaskan perbedaan indeks B-Tree vs Hash di database SQL dengan contoh query singkat.">📚 Materi kuliah Basis Data</button>
          <button class="starter-card" data-prompt="Rapikan kalimat berikut agar profesional dan ringkas untuk laporan praktikum: ">✍️ Rapikan draf laporan</button>
        </div>
      </div>
    `;
    container.querySelectorAll(".starter-card").forEach((c) => {
      c.addEventListener("click", () => {
        const inp = document.getElementById("composer-input");
        inp.value = c.dataset.prompt;
        inp.focus();
        autoGrow(inp);
      });
    });
  }

  function setModeUI(mode) {
    state.mode = mode === "hermes" && state.user && state.user.role === "admin" ? "hermes" : "router";
    document.getElementById("btn-mode-router").classList.toggle("active", state.mode === "router");
    document.getElementById("btn-mode-hermes").classList.toggle("active", state.mode === "hermes");
    document.getElementById("model-select").classList.toggle("hidden", state.mode === "hermes");
    updateCompareUI();
  }

  function updateCompareUI() {
    const show = Boolean(state.prefs.compare_enabled) && state.mode === "router";
    document.getElementById("model-select-2").classList.toggle("hidden", !show);
    document.getElementById("compare-label-vs").classList.toggle("hidden", !show);
  }

  function updateSendButton(streaming) {
    const btn = document.getElementById("btn-send");
    if (streaming) {
      btn.classList.add("stop");
      btn.textContent = "■ Stop";
      btn.title = "Hentikan jawaban";
    } else {
      btn.classList.remove("stop");
      btn.textContent = "Kirim ↑";
      btn.title = "Kirim pesan (Enter)";
    }
  }

  async function handleSend() {
    if (window.ChatUI.isStreaming()) {
      window.ChatUI.stopAll();
      updateSendButton(false);
      return;
    }
    const inp = document.getElementById("composer-input");
    const text = inp.value.trim();
    if (!text) return;

    const container = document.getElementById("messages-inner");
    if (container.querySelector(".empty-state")) container.innerHTML = "";
    inp.value = "";
    autoGrow(inp);

    const userRow = document.createElement("div");
    userRow.className = "msg-row";
    const bubble = document.createElement("div");
    bubble.className = "msg-user";
    bubble.textContent = text;
    userRow.appendChild(bubble);
    container.appendChild(userRow);

    const personaId = document.getElementById("persona-select").value || null;
    const model1 = document.getElementById("model-select").value || "auto";
    const compareOn = Boolean(state.prefs.compare_enabled) && state.mode === "router";
    const model2 = document.getElementById("model-select-2").value || "auto";
    const cmpGroup = compareOn ? `cmp-${Date.now()}` : null;

    updateSendButton(true);
    const scroller = document.getElementById("messages-scroll");

    if (compareOn) {
      const gridRow = document.createElement("div");
      gridRow.className = "msg-row compare-grid";
      container.appendChild(gridRow);
      const slot1 = window.ChatUI.createStreamPlaceholder(gridRow, model1, true);
      const slot2 = window.ChatUI.createStreamPlaceholder(gridRow, model2, true);
      scroller.scrollTop = scroller.scrollHeight;

      let p2 = null;
      const p1 = window.ChatUI.runOneStream(
        {
          conversation_id: state.currentConvId,
          parent_id: state.activeLeafId,
          mode: "router",
          model: model1,
          persona_id: personaId,
          content: text,
          compare_group: cmpGroup,
        },
        slot1,
        state.csrf,
        (meta) => {
          state.currentConvId = meta.conversation_id;
          state.activeLeafId = meta.assistant_message_id;
          if (!p2) {
            p2 = window.ChatUI.runOneStream(
              {
                conversation_id: meta.conversation_id,
                parent_id: meta.user_message_id,
                mode: "router",
                model: model2,
                persona_id: personaId,
                content: text,
                skip_user_save: true,
                compare_group: cmpGroup,
              },
              slot2,
              state.csrf,
              null,
              { onRegen: handleRegenerate }
            );
          }
        },
        { onRegen: handleRegenerate }
      );
      await p1;
      if (p2) await p2;
    } else {
      const label = state.mode === "hermes" ? "hermes-agent" : model1;
      const slot = window.ChatUI.createStreamPlaceholder(container, label, false);
      scroller.scrollTop = scroller.scrollHeight;
      await window.ChatUI.runOneStream(
        {
          conversation_id: state.currentConvId,
          parent_id: state.activeLeafId,
          mode: state.mode,
          model: model1,
          persona_id: personaId,
          content: text,
        },
        slot,
        state.csrf,
        (meta) => {
          state.currentConvId = meta.conversation_id;
          state.activeLeafId = meta.assistant_message_id;
        },
        { onRegen: handleRegenerate }
      );
    }

    updateSendButton(false);
    if (state.currentConvId) {
      await loadConversations();
      const cur = state.conversations.find((c) => c.id === state.currentConvId);
      if (cur) document.getElementById("active-title").textContent = cur.title;
    }
  }

  async function handleRegenerate(msg) {
    if (!state.currentConvId || !msg.parent_id || window.ChatUI.isStreaming()) return;
    const container = document.getElementById("messages-inner");
    const mode = msg.requested_model === "hermes-agent" && state.user.role === "admin" ? "hermes" : "router";
    const model = mode === "hermes" ? "hermes-agent" : (document.getElementById("model-select").value || "auto");
    const slot = window.ChatUI.createStreamPlaceholder(container, model, false);
    updateSendButton(true);
    await window.ChatUI.runOneStream(
      {
        conversation_id: state.currentConvId,
        parent_id: msg.parent_id,
        mode,
        model,
        regenerate: true,
      },
      slot,
      state.csrf,
      (meta) => { state.activeLeafId = meta.assistant_message_id; },
      { onRegen: handleRegenerate }
    );
    updateSendButton(false);
  }

  function autoGrow(el) {
    el.style.height = "auto";
    el.style.height = `${Math.min(el.scrollHeight, 200)}px`;
  }

  function openModal(id) { document.getElementById(id).classList.remove("hidden"); }
  function closeModal(id) { document.getElementById(id).classList.add("hidden"); }

  function openWorkbench(tab = "preview") {
    state.workbenchTab = tab;
    document.getElementById("app-shell").classList.add("workbench-open");
    document.querySelectorAll(".wb-tab").forEach((t) => t.classList.toggle("active", t.dataset.tab === tab));
    document.querySelectorAll(".wb-panel").forEach((p) => p.classList.toggle("hidden", p.dataset.panel !== tab));
  }

  function renderThemePicker(targetId) {
    const grid = document.getElementById(targetId);
    if (!grid) return;
    grid.innerHTML = THEMES.map((t) => `
      <button class="theme-card${state.prefs.theme === t.id ? " active" : ""}" data-theme-id="${t.id}" type="button">
        <span class="theme-swatch" style="background:${t.swatch}"></span>
        <span>${esc(t.label)}</span>
      </button>
    `).join("");
    grid.querySelectorAll(".theme-card").forEach((b) => {
      b.addEventListener("click", () => {
        savePrefs({ theme: b.dataset.themeId });
        renderThemePicker("settings-theme-grid");
        renderThemePicker("quick-theme-grid");
      });
    });
  }

  function openSettingsModal() {
    renderThemePicker("settings-theme-grid");
    document.getElementById("pref-font").value = state.prefs.font_style || "sans";
    document.getElementById("pref-glass").value = state.prefs.glass_intensity || "medium";
    document.getElementById("pref-compare").checked = Boolean(state.prefs.compare_enabled);
    openModal("modal-settings");
  }

  async function openConvActions(convId) {
    const conv = state.conversations.find((c) => c.id === convId);
    if (!conv) return;
    document.getElementById("conv-act-title").value = conv.title;
    document.getElementById("conv-act-pin").textContent = conv.is_pinned ? "Lepas Pin" : "Pin Obrolan";
    const sel = document.getElementById("conv-act-folder");
    sel.innerHTML = `<option value="">(Tanpa Folder)</option>` +
      state.folders.map((f) => `<option value="${esc(f.id)}"${conv.folder_id === f.id ? " selected" : ""}>${esc(f.name)}</option>`).join("");
    const modal = document.getElementById("modal-conv");
    modal.dataset.cid = convId;
    openModal("modal-conv");
  }

  async function openAdminModal() {
    openModal("modal-admin");
    await Promise.all([loadAdminUsers(), loadAdminInvites()]);
  }

  async function loadAdminUsers() {
    const d = await api("/api/admin/users");
    const tbody = document.getElementById("admin-users-body");
    tbody.innerHTML = (d.users || []).map((u) => `
      <tr>
        <td><strong>${esc(u.username)}</strong><br><span style="color:var(--text-muted);font-size:0.72rem">${esc(u.email)}</span></td>
        <td>${esc(u.role)}</td>
        <td>${u.is_active ? "🟢 Aktif" : "🟡 Pending/Nonaktif"}</td>
        <td>
          ${u.id === state.user.id ? `<span style="color:var(--text-muted)">(Anda)</span>` : `
            <button class="btn btn-sm" data-toggle-uid="${esc(u.id)}" data-active="${u.is_active ? 1 : 0}">${u.is_active ? "Nonaktifkan" : "Setujui"}</button>
          `}
        </td>
      </tr>
    `).join("");
    tbody.querySelectorAll("[data-toggle-uid]").forEach((b) => {
      b.addEventListener("click", async () => {
        try {
          await api(`/api/admin/users/${b.dataset.toggleUid}`, {
            method: "PATCH",
            body: JSON.stringify({ is_active: b.dataset.active !== "1" }),
          });
          loadAdminUsers();
        } catch (err) { toast(err.message, true); }
      });
    });
  }

  async function loadAdminInvites() {
    const d = await api("/api/admin/invites");
    const tbody = document.getElementById("admin-invites-body");
    tbody.innerHTML = (d.invites || []).map((inv) => `
      <tr>
        <td><code>${esc(inv.code)}</code></td>
        <td>${inv.used_count}/${inv.max_uses}</td>
        <td>${inv.is_active ? "Aktif" : "Dicabut"}</td>
        <td>${inv.is_active ? `<button class="btn btn-sm btn-danger" data-revoke="${esc(inv.code)}">Cabut</button>` : "-"}</td>
      </tr>
    `).join("");
    tbody.querySelectorAll("[data-revoke]").forEach((b) => {
      b.addEventListener("click", async () => {
        try {
          await api(`/api/admin/invites/${encodeURIComponent(b.dataset.revoke)}`, { method: "DELETE" });
          loadAdminInvites();
        } catch (err) { toast(err.message, true); }
      });
    });
  }

  function bindStaticEvents() {
    // Auth Tabs
    document.querySelectorAll(".auth-tab").forEach((t) => {
      t.addEventListener("click", () => {
        const mode = t.dataset.authMode;
        document.querySelectorAll(".auth-tab").forEach((x) => x.classList.toggle("active", x === t));
        document.getElementById("form-login").classList.toggle("hidden", mode !== "login");
        document.getElementById("form-register").classList.toggle("hidden", mode !== "register");
      });
    });

    document.getElementById("form-login").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const d = await api("/api/auth/login", {
          method: "POST",
          body: JSON.stringify({
            identifier: document.getElementById("login-ident").value.trim(),
            password: document.getElementById("login-pw").value,
          }),
        });
        state.user = d.user;
        state.csrf = d.csrf_token;
        await enterApp();
      } catch (err) { showAuthView(err.message, true); }
    });

    document.getElementById("form-register").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const d = await api("/api/auth/register", {
          method: "POST",
          body: JSON.stringify({
            username: document.getElementById("reg-username").value.trim(),
            display_name: document.getElementById("reg-name").value.trim(),
            email: document.getElementById("reg-email").value.trim(),
            password: document.getElementById("reg-pw").value,
            invite_code: document.getElementById("reg-invite").value.trim(),
          }),
        });
        if (d.pending) {
          showAuthView(d.message, false);
          return;
        }
        state.user = d.user;
        state.csrf = d.csrf_token;
        await enterApp();
      } catch (err) { showAuthView(err.message, true); }
    });

    document.querySelectorAll(".btn-google-oauth").forEach((b) => {
      b.addEventListener("click", () => {
        const inv = document.getElementById("reg-invite")?.value.trim() || "";
        window.location.href = inv ? `/auth/google/login?invite=${encodeURIComponent(inv)}` : "/auth/google/login";
      });
    });

    document.getElementById("auth-theme-toggle").addEventListener("click", () => {
      renderThemePicker("quick-theme-grid");
      openModal("modal-quick-theme");
    });

    // Shell controls
    document.getElementById("btn-toggle-sb").addEventListener("click", () => {
      document.getElementById("app-shell").classList.toggle("sidebar-collapsed");
    });
    document.getElementById("btn-toggle-wb").addEventListener("click", () => {
      const sh = document.getElementById("app-shell");
      if (sh.classList.contains("workbench-open")) sh.classList.remove("workbench-open");
      else openWorkbench(state.workbenchTab);
    });
    document.getElementById("btn-close-wb").addEventListener("click", () => {
      document.getElementById("app-shell").classList.remove("workbench-open");
    });
    document.querySelectorAll(".wb-tab").forEach((t) => t.addEventListener("click", () => openWorkbench(t.dataset.tab)));

    document.getElementById("btn-new-chat").addEventListener("click", startNewChat);
    document.getElementById("btn-mode-router").addEventListener("click", () => setModeUI("router"));
    document.getElementById("btn-mode-hermes").addEventListener("click", () => setModeUI("hermes"));
    document.getElementById("btn-send").addEventListener("click", handleSend);

    const inp = document.getElementById("composer-input");
    inp.addEventListener("input", () => autoGrow(inp));
    inp.addEventListener("keydown", (e) => {
      if (e.key === "Enter" && !e.shiftKey) {
        e.preventDefault();
        handleSend();
      }
    });

    document.getElementById("btn-new-folder").addEventListener("click", async () => {
      const name = prompt("Nama folder baru:");
      if (!name || !name.trim()) return;
      try {
        await api("/api/folders", { method: "POST", body: JSON.stringify({ name: name.trim() }) });
        loadFolders();
      } catch (err) { toast(err.message, true); }
    });

    document.getElementById("active-title").addEventListener("click", () => {
      if (state.currentConvId) openConvActions(state.currentConvId);
    });

    // Stub buttons (Wave 2)
    document.getElementById("btn-stub-upload").addEventListener("click", () => toast("Chunked Upload disiapkan di Gelombang 2."));
    document.getElementById("btn-stub-slash").addEventListener("click", () => toast("Slash Command & Upload SKILL.md disiapkan di Gelombang 2."));

    // Search Ctrl+K
    let searchTimer = null;
    document.getElementById("btn-open-search").addEventListener("click", () => {
      openModal("modal-search");
      document.getElementById("search-input").focus();
    });
    document.getElementById("search-input").addEventListener("input", (e) => {
      clearTimeout(searchTimer);
      searchTimer = setTimeout(async () => {
        const q = e.target.value.trim();
        const d = await api(`/api/conversations?q=${encodeURIComponent(q)}`);
        const res = document.getElementById("search-results");
        if (!d.conversations.length) {
          res.innerHTML = `<div style="color:var(--text-muted);font-size:0.84rem;padding:8px">Tidak ada hasil.</div>`;
          return;
        }
        res.innerHTML = d.conversations.map((c) => `
          <div class="search-res-item" data-cid="${esc(c.id)}">
            <strong>${esc(c.title)}</strong>
          </div>
        `).join("");
        res.querySelectorAll(".search-res-item").forEach((it) => {
          it.addEventListener("click", () => {
            closeModal("modal-search");
            openConversation(it.dataset.cid);
          });
        });
      }, 180);
    });

    // Settings
    document.getElementById("btn-open-settings").addEventListener("click", openSettingsModal);
    document.getElementById("pref-font").addEventListener("change", (e) => savePrefs({ font_style: e.target.value }));
    document.getElementById("pref-glass").addEventListener("change", (e) => savePrefs({ glass_intensity: e.target.value }));
    document.getElementById("pref-compare").addEventListener("change", (e) => savePrefs({ compare_enabled: e.target.checked }));
    document.getElementById("btn-logout").addEventListener("click", async () => {
      try { await api("/api/auth/logout", { method: "POST" }); } catch (_) {}
      closeModal("modal-settings");
      showAuthView("Kamu sudah keluar.", false);
    });

    // Conv Actions
    document.getElementById("conv-act-save").addEventListener("click", async () => {
      const cid = document.getElementById("modal-conv").dataset.cid;
      const fid = document.getElementById("conv-act-folder").value;
      try {
        await api(`/api/conversations/${cid}`, {
          method: "PATCH",
          body: JSON.stringify({
            title: document.getElementById("conv-act-title").value.trim(),
            folder_id: fid || null,
            clear_folder: !fid,
          }),
        });
        closeModal("modal-conv");
        if (state.currentConvId === cid) document.getElementById("active-title").textContent = document.getElementById("conv-act-title").value.trim();
        loadConversations();
      } catch (err) { toast(err.message, true); }
    });
    document.getElementById("conv-act-pin").addEventListener("click", async () => {
      const cid = document.getElementById("modal-conv").dataset.cid;
      const conv = state.conversations.find((c) => c.id === cid);
      await api(`/api/conversations/${cid}`, { method: "PATCH", body: JSON.stringify({ is_pinned: !conv.is_pinned }) });
      closeModal("modal-conv");
      loadConversations();
    });
    document.getElementById("conv-act-del").addEventListener("click", async () => {
      const cid = document.getElementById("modal-conv").dataset.cid;
      if (!confirm("Hapus percakapan ini?")) return;
      await api(`/api/conversations/${cid}`, { method: "DELETE" });
      closeModal("modal-conv");
      if (state.currentConvId === cid) startNewChat();
      else loadConversations();
    });

    // Persona modal
    document.getElementById("btn-manage-persona").addEventListener("click", () => openModal("modal-persona"));
    document.getElementById("form-persona").addEventListener("submit", async (e) => {
      e.preventDefault();
      try {
        const p = await api("/api/personas", {
          method: "POST",
          body: JSON.stringify({
            name: document.getElementById("persona-name").value.trim(),
            system_prompt: document.getElementById("persona-prompt").value.trim(),
          }),
        });
        await loadPersonas();
        document.getElementById("persona-select").value = p.id;
        e.target.reset();
        closeModal("modal-persona");
        toast("Persona disimpan.");
      } catch (err) { toast(err.message, true); }
    });

    // Admin
    document.getElementById("btn-open-admin").addEventListener("click", openAdminModal);
    document.getElementById("btn-create-invite").addEventListener("click", async () => {
      try {
        const d = await api("/api/admin/invites", { method: "POST", body: JSON.stringify({ max_uses: 1, expires_days: 7 }) });
        try { await navigator.clipboard.writeText(d.code); } catch (_) {}
        toast(`Kode dibuat & disalin: ${d.code}`);
        loadAdminInvites();
      } catch (err) { toast(err.message, true); }
    });

    // Close modals
    document.querySelectorAll("[data-close-modal]").forEach((btn) => {
      btn.addEventListener("click", () => closeModal(btn.dataset.closeModal));
    });
    document.querySelectorAll(".modal-backdrop").forEach((bd) => {
      bd.addEventListener("click", (e) => { if (e.target === bd) bd.classList.add("hidden"); });
    });

    // Shortcuts
    document.addEventListener("keydown", (e) => {
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k" && state.user) {
        e.preventDefault();
        openModal("modal-search");
        document.getElementById("search-input").focus();
      } else if (e.key === "Escape") {
        document.querySelectorAll(".modal-backdrop").forEach((m) => m.classList.add("hidden"));
      }
    });
  }

  window.AppUI = { openWorkbench, toast };
  init();
})();
EOF
E. /static/index.html (Anti-FOUC Persistensi Tema + Kerangka UI + Modals)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/index.html
<!doctype html>
<html lang="id" data-theme="natal" data-font="sans" data-glass="medium">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>evknz AI · Workspace</title>
  <script>
    (function () {
      try {
        var raw = localStorage.getItem("evai_prefs_v1");
        if (!raw) return;
        var p = JSON.parse(raw);
        var r = document.documentElement;
        if (p.theme) r.setAttribute("data-theme", p.theme);
        if (p.font_style) r.setAttribute("data-font", p.font_style);
        if (p.glass_intensity) r.setAttribute("data-glass", p.glass_intensity);
      } catch (e) {}
    })();
  </script>
  <link rel="stylesheet" href="/static/css/themes.css">
  <link rel="stylesheet" href="/static/css/base.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.10.0/styles/atom-one-dark.min.css">
  <script defer src="https://cdn.jsdelivr.net/npm/marked@14.1.2/marked.min.js"></script>
  <script defer src="https://cdn.jsdelivr.net/npm/dompurify@3.1.7/dist/purify.min.js"></script>
  <script defer src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.10.0/highlight.min.js"></script>
  <script defer src="/static/js/chat.js"></script>
  <script defer src="/static/js/app.js"></script>
</head>
<body>
  <div class="snow-layer" aria-hidden="true"></div>

  <!-- AUTH VIEW -->
  <div id="auth-view" class="auth-wrap">
    <button id="auth-theme-toggle" class="btn btn-sm auth-theme-btn" type="button">🎨 Tema</button>
    <div class="auth-card glass">
      <div class="auth-header">
        <div class="brand-mark">ev</div>
        <div>
          <h1>evknz AI</h1>
          <p>ai.evdev.my.id · Private Multi-Model Workspace</p>
        </div>
      </div>

      <div id="auth-banner" class="banner hidden"></div>

      <div class="auth-tabs">
        <button class="auth-tab active" data-auth-mode="login" type="button">Masuk</button>
        <button class="auth-tab" data-auth-mode="register" type="button">Daftar</button>
      </div>

      <form id="form-login">
        <div class="form-group">
          <label for="login-ident">Username atau Email</label>
          <input id="login-ident" class="field" required autocomplete="username">
        </div>
        <div class="form-group">
          <label for="login-pw">Password</label>
          <input id="login-pw" class="field" type="password" required autocomplete="current-password">
        </div>
        <button class="btn btn-primary" style="width:100%" type="submit">Masuk</button>
      </form>

      <form id="form-register" class="hidden">
        <div class="form-group">
          <label for="reg-username">Username</label>
          <input id="reg-username" class="field" required placeholder="huruf/angka, min 3 karakter">
        </div>
        <div class="form-group">
          <label for="reg-name">Nama Tampilan</label>
          <input id="reg-name" class="field" placeholder="opsional">
        </div>
        <div class="form-group">
          <label for="reg-email">Email</label>
          <input id="reg-email" class="field" type="email" required>
        </div>
        <div class="form-group">
          <label for="reg-pw">Password (min 8 karakter)</label>
          <input id="reg-pw" class="field" type="password" minlength="8" required>
        </div>
        <div class="form-group">
          <label for="reg-invite">Kode Undangan (opsional untuk akun pertama)</label>
          <input id="reg-invite" class="field" placeholder="EV-XXXXXX">
        </div>
        <button class="btn btn-primary" style="width:100%" type="submit">Buat Akun</button>
      </form>

      <div class="divider">atau</div>
      <button class="btn btn-google-oauth" style="width:100%" type="button">Lanjutkan dengan Google</button>
    </div>
  </div>

  <!-- APP VIEW -->
  <div id="app-view" class="hidden" style="height:100%">
    <div id="app-shell" class="app-shell">
      <aside class="sidebar">
        <div class="sb-top">
          <div class="sb-brand">
            <div class="brand-mark" style="width:30px;height:30px;font-size:0.86rem;border-radius:9px">ev</div>
            <span>evknz AI</span>
          </div>
          <button id="btn-open-search" class="icon-btn" title="Cari (Ctrl+K)" type="button">⌕</button>
        </div>

        <div class="sb-actions">
          <button id="btn-new-chat" class="btn sb-new" type="button">+ Obrolan Baru</button>
        </div>

        <div class="sb-section-title">
          <span>Folder</span>
          <button id="btn-new-folder" class="icon-btn" style="width:22px;height:22px;font-size:0.85rem" title="Folder baru" type="button">+</button>
        </div>
        <div id="folder-chips" class="folder-chips"></div>

        <div class="sb-section-title"><span>Riwayat</span></div>
        <div id="conv-list" class="conv-list"></div>

        <div class="sb-footer">
          <div class="user-chip">
            <div id="user-avatar" class="avatar">U</div>
            <div class="user-meta">
              <div id="user-name" class="user-name">User</div>
              <div id="user-role" class="user-role">USER</div>
            </div>
          </div>
          <button id="btn-open-admin" class="icon-btn hidden" title="Panel Admin" type="button">🛡</button>
          <button id="btn-open-settings" class="icon-btn" title="Pengaturan & Tema" type="button">⚙</button>
        </div>
      </aside>

      <main class="main-pane">
        <header class="topbar">
          <div class="topbar-left">
            <button id="btn-toggle-sb" class="icon-btn" title="Sidebar" type="button">☰</button>
          </div>
          <div class="topbar-center">
            <span id="active-title" class="active-title" title="Klik untuk ganti nama / pin / folder">Obrolan Baru</span>
          </div>
          <div class="topbar-right">
            <span class="status-dot" title="Status 9Router"><span id="dot-router" class="dot"></span><span class="st-label">9Router</span></span>
            <span id="dot-hermes-wrap" class="status-dot hidden" title="Status Hermes Agent"><span id="dot-hermes" class="dot"></span><span class="st-label">Hermes</span></span>
            <button id="btn-toggle-wb" class="icon-btn" title="Workbench Drawer" type="button">◧</button>
          </div>
        </header>

        <div id="messages-scroll" class="messages-scroll">
          <div id="messages-inner" class="messages-inner"></div>
        </div>

        <div class="composer-area">
          <div class="composer-box glass">
            <textarea id="composer-input" class="composer-input" rows="1" placeholder="Tulis pesan... (Enter kirim, Shift+Enter baris baru)"></textarea>
            <div class="composer-bar">
              <div class="composer-left">
                <div class="mode-pill">
                  <button id="btn-mode-router" class="mode-btn active" type="button">Chat Cepat</button>
                  <button id="btn-mode-hermes" class="mode-btn hidden" type="button">Agent</button>
                </div>
                <select id="model-select" class="mini-select" title="Model 9Router">
                  <option value="auto">auto (9Router)</option>
                </select>
                <span id="compare-label-vs" class="hidden" style="font-size:0.74rem;color:var(--text-muted)">vs</span>
                <select id="model-select-2" class="mini-select hidden" title="Model ke-2 (Side-by-Side)">
                  <option value="auto">auto (9Router)</option>
                </select>
                <select id="persona-select" class="mini-select" title="Persona / System Prompt">
                  <option value="">Persona: Default</option>
                </select>
                <button id="btn-manage-persona" class="icon-btn" style="width:28px;height:28px;font-size:0.85rem" title="Buat Persona Kustom" type="button">+</button>
              </div>
              <div class="composer-right">
                <button id="btn-stub-upload" class="icon-btn" title="Upload File (Gelombang 2)" type="button">📎</button>
                <button id="btn-stub-slash" class="icon-btn" title="Slash Commands / Skill (Gelombang 2)" type="button">/</button>
                <button id="btn-send" class="send-btn" type="button">Kirim ↑</button>
              </div>
            </div>
          </div>
          <div class="composer-hint">Batas respons panjang dijaga heartbeat SSE · Ctrl+K cari riwayat</div>
        </div>
      </main>

      <aside class="workbench">
        <div class="wb-tabs">
          <button class="wb-tab active" data-tab="preview" type="button">Preview</button>
          <button class="wb-tab" data-tab="memori" type="button">Memori</button>
          <button class="wb-tab" data-tab="status" type="button">Status</button>
          <div style="flex:1"></div>
          <button id="btn-close-wb" class="icon-btn" style="width:28px;height:28px" type="button">✕</button>
        </div>
        <div class="wb-body">
          <div class="wb-panel" data-panel="preview" style="display:flex;flex-direction:column;height:100%">
            <div id="preview-empty" class="info-card">Klik tombol <strong>Preview</strong> pada blok kode <code>html</code> atau <code>svg</code> di obrolan untuk melihat hasilnya langsung di iframe terisolasi.</div>
            <iframe id="preview-frame" class="preview-frame hidden" sandbox="allow-scripts" title="Live Preview"></iframe>
          </div>
          <div class="wb-panel hidden" data-panel="memori">
            <div class="info-card">Panel lihat &amp; edit <strong><code>MEMORY.md</code></strong> (maks 2.200 karakter), <strong><code>USER.md</code></strong> (maks 1.375 karakter), serta <strong><code>SKILL.md</code></strong> khusus admin diaktifkan pada <strong>Gelombang 3</strong> setelah repo <code>hermes-agent</code> terpasang.</div>
          </div>
          <div class="wb-panel hidden" data-panel="status">
            <div id="wb-status-info" style="display:flex;flex-direction:column;gap:8px"></div>
          </div>
        </div>
      </aside>
    </div>
  </div>

  <!-- MODAL: SETTINGS -->
  <div id="modal-settings" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="modal-head"><h3>Pengaturan &amp; Tema</h3><button class="icon-btn" data-close-modal="modal-settings" type="button">✕</button></div>
      <div class="modal-body">
        <div style="font-size:0.8rem;font-weight:600;color:var(--text-muted);margin-bottom:8px">Pilih Tema (tersimpan ke akun &amp; perangkat)</div>
        <div id="settings-theme-grid" class="theme-grid"></div>
        <div class="pref-row" style="margin-top:12px">
          <div><div class="pref-title">Tipografi</div><div class="pref-desc">Pilih nuansa baca (Sans, Serif editorial ala Claude, atau Mono)</div></div>
          <select id="pref-font" class="mini-select"><option value="sans">Sans-serif</option><option value="serif">Serif</option><option value="mono">Monospace</option></select>
        </div>
        <div class="pref-row">
          <div><div class="pref-title">Intensitas Liquid Glass</div><div class="pref-desc">Atur kekuatan blur kaca sesuai kenyamanan mata</div></div>
          <select id="pref-glass" class="mini-select"><option value="low">Ringan</option><option value="medium">Sedang</option><option value="high">Kuat</option></select>
        </div>
        <div class="pref-row">
          <div><div class="pref-title">Mode Bandingkan 2 Model (Side-by-Side)</div><div class="pref-desc">Default mati — aktifkan untuk membandingkan 2 jawaban 9Router sekaligus</div></div>
          <input id="pref-compare" type="checkbox" style="width:18px;height:18px;cursor:pointer">
        </div>
        <div class="pref-row">
          <div><div class="pref-title">Keluar Akun</div><div class="pref-desc">Pilihan tema tetap tersimpan di perangkat ini</div></div>
          <button id="btn-logout" class="btn btn-danger btn-sm" type="button">Logout</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: QUICK THEME (AUTH) -->
  <div id="modal-quick-theme" class="modal-backdrop hidden">
    <div class="modal-card" style="max-width:480px">
      <div class="modal-head"><h3>Pilih Tema</h3><button class="icon-btn" data-close-modal="modal-quick-theme" type="button">✕</button></div>
      <div class="modal-body"><div id="quick-theme-grid" class="theme-grid"></div></div>
    </div>
  </div>

  <!-- MODAL: SEARCH -->
  <div id="modal-search" class="modal-backdrop hidden">
    <div class="modal-card" style="max-width:520px">
      <div class="modal-head"><h3>Cari Obrolan (FTS5)</h3><button class="icon-btn" data-close-modal="modal-search" type="button">✕</button></div>
      <div class="modal-body">
        <input id="search-input" class="field" placeholder="Ketik kata kunci judul atau isi pesan...">
        <div id="search-results" style="margin-top:10px;max-height:300px;overflow-y:auto"></div>
      </div>
    </div>
  </div>

  <!-- MODAL: CONV ACTIONS -->
  <div id="modal-conv" class="modal-backdrop hidden">
    <div class="modal-card" style="max-width:420px">
      <div class="modal-head"><h3>Kelola Obrolan</h3><button class="icon-btn" data-close-modal="modal-conv" type="button">✕</button></div>
      <div class="modal-body">
        <div class="form-group"><label>Judul</label><input id="conv-act-title" class="field"></div>
        <div class="form-group"><label>Folder</label><select id="conv-act-folder" class="field"></select></div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:14px">
          <button id="conv-act-save" class="btn btn-primary" type="button">Simpan</button>
          <button id="conv-act-pin" class="btn" type="button">Pin Obrolan</button>
          <button id="conv-act-del" class="btn btn-danger" type="button">Hapus</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: PERSONA -->
  <div id="modal-persona" class="modal-backdrop hidden">
    <div class="modal-card" style="max-width:460px">
      <div class="modal-head"><h3>Buat Persona Kustom</h3><button class="icon-btn" data-close-modal="modal-persona" type="button">✕</button></div>
      <div class="modal-body">
        <form id="form-persona">
          <div class="form-group"><label>Nama Persona</label><input id="persona-name" class="field" required placeholder="Mis. Reviewer Paper"></div>
          <div class="form-group"><label>System Prompt</label><textarea id="persona-prompt" class="field" rows="4" required placeholder="Instruksi gaya jawaban AI..."></textarea></div>
          <button class="btn btn-primary" type="submit">Simpan Persona</button>
        </form>
      </div>
    </div>
  </div>

  <!-- MODAL: ADMIN -->
  <div id="modal-admin" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="modal-head"><h3>Panel Admin · Pengguna &amp; Invite Code</h3><button class="icon-btn" data-close-modal="modal-admin" type="button">✕</button></div>
      <div class="modal-body">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
          <strong style="font-size:0.86rem">Kode Undangan</strong>
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 113 dari 151
FILE-INI          : part_113_dari_151.md
KATA-GLOBAL       : #473,435 s.d. #478,034 dari 650,101 kata
SHA256-ISI        : d9993b9a4094
ID-KELUAR         : [BATAS-113]  --> cocokkan dengan ID-MASUK di awal part_114_dari_151.md
BERLANJUT-KE      : part_114_dari_151.md (dimulai di kata global #478,035)
ALASAN-POTONG     : batas maksimal (di dalam blok kode yang masih terbuka)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... · Pengguna &amp; Invite Code</h3><button class="icon-btn" data-close-modal="modal-admin" type="button">✕</button></div> <div class="modal-body"> <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px"> <strong style="font-size:0.86rem">Kode Undangan</strong>"
AWAL-BAGIAN-BARU  : "<button id="btn-create-invite" class="btn btn-primary btn-sm" type="button">+ Buat Kode</button> </div> <table class="data-table" style="margin-bottom:18px"> <thead><tr><th>Kode</th><th>Terpakai</th><th>Status</th><th>Aksi</th></tr></thead> <tbody id="admin-invites-body"></tbody> ..."
=============================================================== -->
