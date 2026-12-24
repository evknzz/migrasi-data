<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 116 dari 151
FILE-INI          : part_116_dari_151.md
KATA-GLOBAL       : #487,217 s.d. #491,809 dari 650,101 kata (4,593 kata)
SHA256-ISI        : c1b18efda3b3
ID-MASUK          : [BATAS-115]  <-- cocokkan dengan ID-KELUAR di akhir part_115_dari_151.md
TERSAMBUNG-DARI   : part_115_dari_151.md (berakhir di kata global #487,216)
AKHIR-BAGIAN-LALU : "... -s -o /dev/null -w "CSS: %{http_code}\n" http://127.0.0.1:3000/static/css/themes.css curl -s -o /dev/null -w "JS: %{http_code}\n" http://127.0.0.1:3000/static/js/app.js"
AWAL-BAGIAN-INI   : "Verifikasi: Terminal menampilkan COOKIE_SECURE=false, lalu UI: 200, CSS: 200, dan JS: 200. (Kalau CSS atau ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Verifikasi: Terminal menampilkan COOKIE_SECURE=false, lalu UI: 200, CSS: 200, dan JS: 200. (Kalau CSS atau JS keluar 404, cek apakah struktur folder benar ada di custom-chat/static/css/ dan custom-chat/static/js/.)

Buka UI lewat SSH tunnel, klaim akun ADMIN, dan uji tema
Dari terminal laptop Windows / Linux Mint kamu:

Bash
ssh -L 3000:127.0.0.1:3000 evankece325@100.77.122.17
Buka [http://127.0.0.1:3000](http://127.0.0.1:3000) di browser:

Masuk tab Daftar dan buat akun pertamamu (kolom kode undangan biarkan kosong).

Buka ikon ⚙ Pengaturan, ubah tema Natal → Claude, lalu tekan Refresh (F5).

Klik Logout, lalu periksa halaman login.
Verifikasi: Setelah daftar, dashboard tampil dengan label role ADMIN di pojok kiri bawah tanpa mental balik ke layar login; tema Claude tetap bertahan baik setelah refresh maupun setelah logout.

Titik cek untuk lanjut ke tahap berikutnya
Begitu Langkah 1 dan 2 beres, balas dengan:

Konfirmasi hasilnya (atau tempelkan error jika ada, termasuk dari tab Console F12 bila tampilan/login bermasalah).

Sekalian tempelkan output perintah inspeksi 9router & hermes-agent (bagian 3 pada pesan sebelumnya) supaya kita langsung mengunci docker-compose.yml lengkap, menghubungkan ai.evdev.my.id, dan menerapkan Gelombang 2 dengan rapi.

sudah saya cek dan berhasil

Mantap — fondasi Gelombang 1 (backend, UI, akun ADMIN, dan persistensi tema) sudah aman terkunci secara lokal sebelum dibuka ke internet.

Sekarang kita selesaikan seluruh Gelombang 2 dalam satu kali rebuild: backend (file dari balasan Gelombang 2 sebelumnya) + frontend lengkap di bawah ini (#3 Chunked Upload + Ctrl+V/drag-drop, #4 Edit & Branching < 1 / N >, #7 Export 4 gaya, #8 Slash / & Upload SKILL.md, dan #9 Meter Konteks + Ringkas & Lanjutkan).

1. Samakan Izin Folder & Pasang Backend Gelombang 2
Jika sedang di prompt evankece325@evknz, jalankan chown sekali dulu, lalu jalankan blok A–D (uploads.py, skills.py, exports.py, chat.py, main.py) dari balasan Gelombang 2 sebelumnya (jangan rebuild dulu — langsung lanjut ke Bagian 2 supaya cukup 1× rebuild):

Bash
sudo chown -R evankece325:evankece325 /home/evankece325/homelab/ai-stack/custom-chat /home/evankece325/homelab/ai-stack/data/custom-chat
2. Pasang Frontend Gelombang 2 (static/)
A. /static/css/wave2.css (Chip Upload, Branch Switcher, Slash Popover, Context Meter)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/css/wave2.css
.composer-box { position: relative; }
.composer-box.drag-over {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft), var(--shadow);
}

/* Pending attachments & active skills */
.composer-extras {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 8px;
}
.att-chip, .skill-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 9px;
  border-radius: 9px;
  border: 1px solid var(--border);
  background: var(--surface-strong);
  font-size: 0.77rem;
  max-width: 260px;
}
.att-chip .att-name, .skill-chip .sk-name {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.att-chip.err { border-color: var(--danger); color: var(--danger); }
.att-chip.uploading { border-color: var(--accent); }
.skill-chip {
  border-color: var(--border-glow);
  background: var(--accent-soft);
  color: var(--accent);
  font-weight: 600;
}
.chip-x {
  border: none;
  background: transparent;
  cursor: pointer;
  color: var(--text-muted);
  font-size: 0.85rem;
  padding: 0 2px;
  line-height: 1;
}
.chip-x:hover { color: var(--danger); }
.upload-bar {
  width: 48px;
  height: 4px;
  border-radius: 99px;
  background: var(--border);
  overflow: hidden;
  flex-shrink: 0;
}
.upload-bar > span {
  display: block;
  height: 100%;
  background: var(--accent-grad);
  transition: width 0.12s linear;
}

/* Attachments inside user messages */
.msg-atts {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 6px;
  justify-content: flex-end;
}
.msg-att-link {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 9px;
  border-radius: 8px;
  border: 1px solid var(--border);
  background: var(--surface-strong);
  color: var(--text);
  text-decoration: none;
  font-size: 0.76rem;
}
.msg-att-link:hover { border-color: var(--border-glow); }
.msg-att-img {
  max-width: 240px;
  max-height: 180px;
  border-radius: 10px;
  border: 1px solid var(--border);
  display: block;
  object-fit: cover;
}

/* User message actions & inline edit */
.msg-user-wrap {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 4px;
}
.msg-user-meta {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.73rem;
  color: var(--text-muted);
}
.edit-box {
  width: min(100%, 660px);
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 10px 12px;
  border-radius: 14px;
  border: 1px solid var(--accent);
  background: var(--surface-strong);
}
.edit-textarea {
  width: 100%;
  min-height: 76px;
  max-height: 240px;
  resize: vertical;
  border: 1px solid var(--border);
  border-radius: 9px;
  background: var(--bg);
  padding: 8px 10px;
  font-size: 0.92rem;
  line-height: 1.5;
  outline: none;
}
.edit-actions { display: flex; justify-content: flex-end; gap: 6px; }

/* Branch switcher < 1 / N > */
.branch-nav {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  border: 1px solid var(--border);
  border-radius: 99px;
  padding: 1px 4px;
  background: var(--surface-strong);
  font-size: 0.72rem;
  color: var(--text-muted);
}
.branch-btn {
  border: none;
  background: transparent;
  cursor: pointer;
  padding: 1px 5px;
  border-radius: 99px;
  color: var(--text);
  font-size: 0.74rem;
}
.branch-btn:disabled { opacity: 0.3; cursor: not-allowed; }
.branch-btn:hover:not(:disabled) { background: var(--surface-hover); }

/* Slash command popover */
.slash-popover {
  position: absolute;
  left: 10px;
  right: 10px;
  bottom: calc(100% + 8px);
  max-height: 260px;
  overflow-y: auto;
  border-radius: 14px;
  border: 1px solid var(--border-glow);
  background: var(--surface-strong);
  box-shadow: var(--shadow);
  padding: 6px;
  z-index: 25;
}
.slash-item {
  width: 100%;
  text-align: left;
  border: 1px solid transparent;
  background: transparent;
  border-radius: 9px;
  padding: 8px 10px;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.slash-item:hover, .slash-item.active {
  background: var(--accent-soft);
  border-color: var(--border-glow);
}
.slash-cmd { font-size: 0.84rem; font-weight: 700; color: var(--accent); }
.slash-desc { font-size: 0.75rem; color: var(--text-muted); }

/* Context meter inside composer hint */
.composer-hint {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}
.ctx-meter {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 8px;
  border-radius: 99px;
  border: 1px solid var(--border);
  background: var(--surface);
  font-size: 0.71rem;
  color: var(--text-muted);
  cursor: pointer;
}
.ctx-meter:hover { border-color: var(--border-glow); color: var(--text); }
.ctx-meter.warn { border-color: var(--warn); color: var(--warn); }
.ctx-meter.high { border-color: var(--danger); color: var(--danger); }

/* Skills modal list */
.skill-list { display: flex; flex-direction: column; gap: 8px; margin-bottom: 16px; }
.skill-item {
  padding: 10px 12px;
  border-radius: 12px;
  border: 1px solid var(--border);
  background: var(--surface);
}
.skill-item-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}
.skill-badge {
  font-size: 0.69rem;
  padding: 2px 6px;
  border-radius: 99px;
  border: 1px solid var(--border-glow);
  color: var(--accent);
}

/* Export modal */
.export-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px;
  margin-bottom: 12px;
}
.export-option {
  text-align: left;
  padding: 10px 12px;
  border-radius: 12px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  cursor: pointer;
}
.export-option.active {
  border-color: var(--accent);
  background: var(--accent-soft);
}
.export-option strong { display: block; font-size: 0.85rem; }
.export-option span { display: block; font-size: 0.74rem; color: var(--text-muted); margin-top: 2px; }
@media (max-width: 600px) {
  .export-grid { grid-template-columns: 1fr; }
}
EOF
B. /static/js/features.js (Chunked Upload, SKILL.md & Slash /, Export 4 Gaya, Ringkas Konteks)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/js/features.js
(() => {
  let deps = null;
  let pendingUploads = [];
  let skills = [];
  let activeSkills = [];
  let slashMatches = [];
  let slashIndex = 0;
  let exportStyle = "human";
  let lastSummaryMeta = null;

  function esc(str) {
    return window.ChatUI.esc(str);
  }

  function formatBytes(bytes) {
    const b = Number(bytes || 0);
    if (b < 1024) return `${b} B`;
    if (b < 1024 * 1024) return `${(b / 1024).toFixed(1)} KB`;
    if (b < 1024 ** 3) return `${(b / (1024 * 1024)).toFixed(1)} MB`;
    return `${(b / (1024 ** 3)).toFixed(2)} GB`;
  }

  function init(options) {
    deps = options;
    bindEvents();
  }

  /* ---------------- UPLOADS (#3) ---------------- */
  function renderComposerExtras() {
    const box = document.getElementById("composer-extras");
    if (!box) return;
    if (!pendingUploads.length && !activeSkills.length) {
      box.classList.add("hidden");
      box.innerHTML = "";
      return;
    }
    box.classList.remove("hidden");

    const skillHtml = activeSkills.map((s) => `
      <span class="skill-chip" title="${esc(s.description || s.name)}">
        <span>/</span><span class="sk-name">${esc(s.slug)}</span>
        <button class="chip-x" type="button" data-rm-skill="${esc(s.id)}" title="Lepas skill">×</button>
      </span>
    `).join("");

    const upHtml = pendingUploads.map((u) => {
      const cls = u.status === "error" ? " err" : (u.status === "uploading" ? " uploading" : "");
      const icon = u.mime_type && u.mime_type.startsWith("image/") ? "🖼" : "📎";
      const bar = u.status === "uploading"
        ? `<span class="upload-bar"><span style="width:${u.progress}%"></span></span><span>${u.progress}%</span>`
        : (u.status === "error" ? `<span>${esc(u.error || "gagal")}</span>` : `<span style="color:var(--text-muted)">${formatBytes(u.size_bytes)}</span>`);
      return `
        <span class="att-chip${cls}" title="${esc(u.original_name)}">
          <span>${icon}</span>
          <span class="att-name">${esc(u.original_name)}</span>
          ${bar}
          <button class="chip-x" type="button" data-rm-up="${esc(u.tempId)}" title="Hapus">×</button>
        </span>
      `;
    }).join("");

    box.innerHTML = skillHtml + upHtml;
    box.querySelectorAll("[data-rm-skill]").forEach((btn) => {
      btn.addEventListener("click", () => {
        activeSkills = activeSkills.filter((s) => s.id !== btn.dataset.rmSkill);
        renderComposerExtras();
      });
    });
    box.querySelectorAll("[data-rm-up]").forEach((btn) => {
      btn.addEventListener("click", () => removePendingUpload(btn.dataset.rmUp));
    });
  }

  async function removePendingUpload(tempId) {
    const item = pendingUploads.find((u) => u.tempId === tempId);
    if (!item) return;
    item.cancelled = true;
    if (item.abortCtrl) item.abortCtrl.abort();
    pendingUploads = pendingUploads.filter((u) => u.tempId !== tempId);
    renderComposerExtras();
    if (item.id) {
      try {
        await deps.api(`/api/uploads/${item.id}`, { method: "DELETE" });
      } catch (_) {}
    }
  }

  async function uploadFile(file) {
    if (!file) return;
    const tempId = `up-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`;
    const entry = {
      tempId,
      id: "",
      original_name: file.name || `paste-${Date.now()}.png`,
      mime_type: file.type || "",
      size_bytes: file.size,
      status: "uploading",
      progress: 0,
      error: "",
      cancelled: false,
      abortCtrl: null,
    };
    pendingUploads.push(entry);
    renderComposerExtras();

    try {
      const initRes = await deps.api("/api/uploads/init", {
        method: "POST",
        body: JSON.stringify({
          filename: entry.original_name,
          mime_type: entry.mime_type,
          total_size: file.size,
          conversation_id: deps.getConvId() || null,
        }),
      });
      entry.id = initRes.upload_id;
      entry.original_name = initRes.original_name;
      entry.mime_type = initRes.mime_type;

      const chunkSize = initRes.recommended_chunk_bytes || 5 * 1024 * 1024;
      let offset = 0;
      while (offset < file.size) {
        if (entry.cancelled) return;
        const end = Math.min(offset + chunkSize, file.size);
        const blob = file.slice(offset, end);
        entry.abortCtrl = new AbortController();

        const resp = await fetch(`/api/uploads/${entry.id}/chunk?offset=${offset}`, {
          method: "POST",
          credentials: "same-origin",
          headers: {
            "X-CSRF-Token": deps.getCsrf(),
            "Content-Type": "application/octet-stream",
          },
          body: blob,
          signal: entry.abortCtrl.signal,
        });
        if (!resp.ok) {
          let detail = `HTTP ${resp.status}`;
          try { detail = (await resp.json()).detail || detail; } catch (_) {}
          throw new Error(detail);
        }
        offset = end;
        entry.progress = file.size ? Math.min(99, Math.round((offset / file.size) * 100)) : 99;
        renderComposerExtras();
      }

      if (entry.cancelled) return;
      const done = await deps.api(`/api/uploads/${entry.id}/complete`, { method: "POST" });
      entry.status = "ready";
      entry.progress = 100;
      entry.id = done.id;
      entry.original_name = done.original_name;
      entry.size_bytes = done.size_bytes;
      entry.mime_type = done.mime_type;
      renderComposerExtras();
    } catch (err) {
      if (entry.cancelled) return;
      entry.status = "error";
      entry.error = err.message || "Gagal";
      renderComposerExtras();
      deps.toast(`Upload gagal: ${entry.error}`, true);
    }
  }

  function isUploading() {
    return pendingUploads.some((u) => u.status === "uploading");
  }

  function consumeComposerExtras() {
    const readyUps = pendingUploads.filter((u) => u.status === "ready");
    const chosenSkills = [...activeSkills];
    pendingUploads = pendingUploads.filter((u) => u.status === "uploading");
    activeSkills = [];
    renderComposerExtras();
    return {
      attachments: readyUps.map((u) => ({
        id: u.id,
        original_name: u.original_name,
        mime_type: u.mime_type,
        size_bytes: u.size_bytes,
      })),
      attachmentIds: readyUps.map((u) => u.id),
      skillIds: chosenSkills.map((s) => s.id),
    };
  }

  function resetComposerExtras() {
    pendingUploads.forEach((u) => {
      u.cancelled = true;
      if (u.abortCtrl) u.abortCtrl.abort();
    });
    pendingUploads = [];
    activeSkills = [];
    hideSlashPopover();
    renderComposerExtras();
  }

  /* ---------------- SKILLS & SLASH (#8) ---------------- */
  async function loadSkills() {
    try {
      const d = await deps.api("/api/skills");
      skills = d.skills || [];
      renderSkillModalList();
    } catch (_) {}
  }

  function renderSkillModalList() {
    const list = document.getElementById("skill-list");
    if (!list) return;
    if (!skills.length) {
      list.innerHTML = `<div class="info-card" style="color:var(--text-muted)">Belum ada skill. Tambah manual atau upload file <code>SKILL.md</code> di bawah.</div>`;
      return;
    }
    const isAdmin = deps.getUser()?.role === "admin";
    list.innerHTML = skills.map((s) => {
      const canEdit = !s.is_global || isAdmin;
      return `
        <div class="skill-item">
          <div class="skill-item-head">
            <div>
              <strong>/${esc(s.slug)}</strong> · ${esc(s.name)}
              ${s.is_global ? `<span class="skill-badge">Global</span>` : ""}
            </div>
            <div style="display:flex;gap:5px;flex-wrap:wrap">
              <button class="btn btn-sm" type="button" data-sk-use="${esc(s.id)}">Pakai</button>
              <a class="btn btn-sm" href="/api/skills/${esc(s.id)}/download" style="text-decoration:none">.md</a>
              ${canEdit ? `<button class="btn btn-sm" type="button" data-sk-edit="${esc(s.id)}">Edit</button>` : ""}
              ${canEdit ? `<button class="btn btn-sm btn-danger" type="button" data-sk-del="${esc(s.id)}">Hapus</button>` : ""}
            </div>
          </div>
          <div style="font-size:0.77rem;color:var(--text-muted);margin-top:4px">${esc(s.description || s.triggers || "Tanpa deskripsi")}</div>
        </div>
      `;
    }).join("");

    list.querySelectorAll("[data-sk-use]").forEach((b) => {
      b.addEventListener("click", () => {
        const s = skills.find((x) => x.id === b.dataset.skUse);
        if (s) {
          addActiveSkill(s);
          deps.closeModal("modal-skills");
        }
      });
    });
    list.querySelectorAll("[data-sk-edit]").forEach((b) => {
      b.addEventListener("click", () => {
        const s = skills.find((x) => x.id === b.dataset.skEdit);
        if (!s) return;
        document.getElementById("skill-id").value = s.id;
        document.getElementById("skill-name").value = s.name;
        document.getElementById("skill-slug").value = s.slug;
        document.getElementById("skill-desc").value = s.description || "";
        document.getElementById("skill-triggers").value = s.triggers || "";
        document.getElementById("skill-content").value = s.content_md || "";
        const gEl = document.getElementById("skill-global");
        gEl.checked = Boolean(s.is_global);
        gEl.disabled = true;
      });
    });
    list.querySelectorAll("[data-sk-del]").forEach((b) => {
      b.addEventListener("click", async () => {
        if (!confirm("Hapus skill ini?")) return;
        try {
          await deps.api(`/api/skills/${b.dataset.skDel}`, { method: "DELETE" });
          activeSkills = activeSkills.filter((x) => x.id !== b.dataset.skDel);
          renderComposerExtras();
          await loadSkills();
          deps.toast("Skill dihapus.");
        } catch (err) {
          deps.toast(err.message, true);
        }
      });
    });
  }

  function resetSkillForm() {
    document.getElementById("form-skill").reset();
    document.getElementById("skill-id").value = "";
    const gEl = document.getElementById("skill-global");
    gEl.disabled = false;
  }

  function openSkillsModal() {
    const isAdmin = deps.getUser()?.role === "admin";
    document.getElementById("skill-global-wrap").classList.toggle("hidden", !isAdmin);
    loadSkills();
    deps.openModal("modal-skills");
  }

  function addActiveSkill(skill) {
    if (!activeSkills.some((x) => x.id === skill.id)) {
      activeSkills.push(skill);
      renderComposerExtras();
    }
    const inp = document.getElementById("composer-input");
    if (inp && /^\/[\w-]*$/.test(inp.value.trim())) {
      inp.value = "";
      inp.style.height = "auto";
    }
    hideSlashPopover();
    inp?.focus();
  }

  function buildSlashItems(filterText) {
    const q = (filterText || "").toLowerCase();
    const base = [
      {
        kind: "action",
        id: "__manage__",
        slug: "kelola-skill",
        name: "Kelola & Upload SKILL.md",
        description: "Tambah, edit, atau impor file .md skill baru",
      },
      {
        kind: "action",
        id: "__summarize__",
        slug: "ringkas",
        name: "Ringkas & Lanjutkan",
        description: "Kompres riwayat obrolan aktif menjadi ringkasan konteks",
      },
      ...skills.map((s) => ({ kind: "skill", ...s })),
    ];
    if (!q) return base;
    return base.filter((it) =>
      it.slug.toLowerCase().includes(q)
      || (it.name || "").toLowerCase().includes(q)
      || (it.triggers || "").toLowerCase().includes(q)
    );
  }

  function renderSlashPopover() {
    const pop = document.getElementById("slash-popover");
    if (!pop) return;
    if (!slashMatches.length) {
      pop.innerHTML = `<div style="padding:8px 10px;font-size:0.8rem;color:var(--text-muted)">Tidak ada perintah cocok.</div>`;
      pop.classList.remove("hidden");
      return;
    }
    pop.innerHTML = slashMatches.map((it, idx) => `
      <button type="button" class="slash-item${idx === slashIndex ? " active" : ""}" data-sl-idx="${idx}">
        <span class="slash-cmd">/${esc(it.slug)}${it.kind === "skill" ? ` · ${esc(it.name)}` : ""}</span>
        <span class="slash-desc">${esc(it.description || "Instruksi skill")}</span>
      </button>
    `).join("");
    pop.classList.remove("hidden");
    pop.querySelectorAll("[data-sl-idx]").forEach((btn) => {
      btn.addEventListener("click", () => selectSlashItem(Number(btn.dataset.slIdx)));
    });
  }

  function selectSlashItem(idx) {
    const item = slashMatches[idx];
    if (!item) return;
    hideSlashPopover();
    const inp = document.getElementById("composer-input");
    if (item.kind === "action") {
      if (inp && /^\/[\w-]*$/.test(inp.value.trim())) inp.value = "";
      if (item.id === "__manage__") openSkillsModal();
      else if (item.id === "__summarize__") openSummaryModal();
      return;
    }
    addActiveSkill(item);
  }

  function hideSlashPopover() {
    slashMatches = [];
    const pop = document.getElementById("slash-popover");
    if (pop) pop.classList.add("hidden");
  }

  function handleComposerInput(inp) {
    const val = inp.value;
    const m = val.match(/^\/([\w-]*)$/);
    if (!m) {
      hideSlashPopover();
      return;
    }
    slashMatches = buildSlashItems(m[1]);
    slashIndex = 0;
    renderSlashPopover();
  }

  function handleComposerKeydown(e) {
    const pop = document.getElementById("slash-popover");
    if (!pop || pop.classList.contains("hidden") || !slashMatches.length) return false;
    if (e.key === "ArrowDown") {
      e.preventDefault();
      slashIndex = (slashIndex + 1) % slashMatches.length;
      renderSlashPopover();
      return true;
    }
    if (e.key === "ArrowUp") {
      e.preventDefault();
      slashIndex = (slashIndex - 1 + slashMatches.length) % slashMatches.length;
      renderSlashPopover();
      return true;
    }
    if (e.key === "Tab" || (e.key === "Enter" && !e.shiftKey)) {
      e.preventDefault();
      selectSlashItem(slashIndex);
      return true;
    }
    if (e.key === "Escape") {
      e.preventDefault();
      hideSlashPopover();
      return true;
    }
    return false;
  }

  /* ---------------- EXPORT (#7) ---------------- */
  function openExportModal() {
    if (!deps.getConvId()) {
      deps.toast("Buka atau mulai percakapan dulu sebelum export.", true);
      return;
    }
    deps.openModal("modal-export");
  }

  async function runExport(doDownload) {
    const cid = deps.getConvId();
    if (!cid) return;
    const branch = document.getElementById("export-branch").value || "active";
    const url = `/api/conversations/${cid}/export?style=${encodeURIComponent(exportStyle)}&branch=${encodeURIComponent(branch)}&download=${doDownload ? 1 : 0}`;
    try {
      const resp = await fetch(url, { credentials: "same-origin" });
      if (!resp.ok) {
        let d = `HTTP ${resp.status}`;
        try { d = (await resp.json()).detail || d; } catch (_) {}
        throw new Error(d);
      }
      const text = await resp.text();
      if (!doDownload) {
        await navigator.clipboard.writeText(text);
        deps.toast("Hasil export disalin ke clipboard.");
        return;
      }
      const cd = resp.headers.get("Content-Disposition") || "";
      const fnMatch = cd.match(/filename="?([^";]+)"?/i);
      const extMap = { human: "md", ai: "md", html: "html", json: "json" };
      const filename = fnMatch ? fnMatch[1] : `export.${extMap[exportStyle] || "txt"}`;
      const blob = new Blob([text], { type: resp.headers.get("Content-Type") || "text/plain;charset=utf-8" });
      const blobUrl = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = blobUrl;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(blobUrl);
      deps.toast(`File ${filename} diunduh.`);
      deps.closeModal("modal-export");
    } catch (err) {
      deps.toast(err.message, true);
    }
  }

  /* ---------------- CONTEXT METER & SUMMARIZE (#9) ---------------- */
  function updateContextMeter(stats, summaryText) {
    const wrap = document.getElementById("ctx-meter-wrap");
    const txt = document.getElementById("ctx-meter-text");
    const wbBox = document.getElementById("wb-ctx-breakdown");
    const total = stats?.total_tokens || 0;

    if (wrap && txt) {
      if (!deps?.getConvId() && total === 0) {
        wrap.classList.add("hidden");
      } else {
        wrap.classList.remove("hidden");
        wrap.classList.remove("warn", "high");
        if (total >= 28000) wrap.classList.add("high");
        else if (total >= 12000) wrap.classList.add("warn");
        txt.textContent = `~${total.toLocaleString("id-ID")} tok${summaryText ? " · teringkas" : ""}`;
      }
    }
    if (wbBox) {
      wbBox.innerHTML = `
        <div><strong>Pesan:</strong> ~${(stats?.messages_tokens || 0).toLocaleString("id-ID")} tok</div>
        <div><strong>Lampiran teks:</strong> ~${(stats?.attachment_tokens || 0).toLocaleString("id-ID")} tok</div>
        <div><strong>Ringkasan aktif:</strong> ~${(stats?.summary_tokens || 0).toLocaleString("id-ID")} tok</div>
      `;
    }
  }

  function openSummaryModal() {
    if (!deps.getConvId()) {
      deps.toast("Belum ada percakapan aktif untuk diringkas.", true);
      return;
    }
    const existing = deps.getSummary() || "";
    document.getElementById("summary-textarea").value = existing;
    document.getElementById("summary-meta").textContent = lastSummaryMeta
      ? `Kompresi terakhir: ~${lastSummaryMeta.before} tok → ~${lastSummaryMeta.after} tok`
      : (existing ? "Ringkasan konteks aktif akan disisipkan otomatis ke prompt berikutnya." : "Klik 'Buat Ringkasan AI' untuk mengompres riwayat obrolan lewat 9Router.");
    deps.openModal("modal-summary");
  }

  async function runSummarize() {
    const cid = deps.getConvId();
    if (!cid) return;
    const btn = document.getElementById("btn-summary-run");
    btn.disabled = true;
    btn.textContent = "Meringkas...";
    try {
      const res = await deps.api(`/api/conversations/${cid}/summarize`, {
        method: "POST",
        body: JSON.stringify({ model: deps.getModel() || "auto" }),
      });
      document.getElementById("summary-textarea").value = res.summary_context || "";
      lastSummaryMeta = { before: res.est_tokens_before, after: res.est_tokens_after };
      document.getElementById("summary-meta").textContent = `Berhasil: ~${res.est_tokens_before.toLocaleString("id-ID")} tok → ~${res.est_tokens_after.toLocaleString("id-ID")} tok`;
      deps.toast("Ringkasan dibuat & disimpan.");
      await deps.onConversationUpdated();
    } catch (err) {
      deps.toast(err.message, true);
    } finally {
      btn.disabled = false;
      btn.textContent = "✨ Buat Ringkasan AI";
    }
  }

  async function saveSummaryText(text) {
    const cid = deps.getConvId();
    if (!cid) return;
    try {
      await deps.api(`/api/conversations/${cid}`, {
        method: "PATCH",
        body: JSON.stringify({ summary_context: text }),
      });
      deps.toast(text ? "Ringkasan disimpan." : "Ringkasan dihapus.");
      deps.closeModal("modal-summary");
      await deps.onConversationUpdated();
    } catch (err) {
      deps.toast(err.message, true);
    }
  }

  /* ---------------- EVENT BINDING ---------------- */
  function bindEvents() {
    const fileInput = document.getElementById("file-upload-input");
    const btnUpload = document.getElementById("btn-upload");
    const composerBox = document.querySelector(".composer-box");
    const composerInput = document.getElementById("composer-input");

    btnUpload?.addEventListener("click", () => fileInput?.click());
    fileInput?.addEventListener("change", () => {
      const files = Array.from(fileInput.files || []);
      fileInput.value = "";
      files.forEach(uploadFile);
    });

    if (composerBox) {
      composerBox.addEventListener("dragover", (e) => {
        e.preventDefault();
        composerBox.classList.add("drag-over");
      });
      composerBox.addEventListener("dragleave", () => composerBox.classList.remove("drag-over"));
      composerBox.addEventListener("drop", (e) => {
        e.preventDefault();
        composerBox.classList.remove("drag-over");
        const files = Array.from(e.dataTransfer?.files || []);
        files.forEach(uploadFile);
      });
    }

    composerInput?.addEventListener("paste", (e) => {
      const items = Array.from(e.clipboardData?.files || []);
      if (items.length) {
        items.forEach(uploadFile);
      }
    });

    document.getElementById("btn-slash")?.addEventListener("click", () => {
      const pop = document.getElementById("slash-popover");
      if (pop && !pop.classList.contains("hidden")) {
        hideSlashPopover();
        return;
      }
      slashMatches = buildSlashItems("");
      slashIndex = 0;
      renderSlashPopover();
    });

    document.addEventListener("click", (e) => {
      const pop = document.getElementById("slash-popover");
      const btn = document.getElementById("btn-slash");
      if (!pop || pop.classList.contains("hidden")) return;
      if (!pop.contains(e.target) && e.target !== btn && e.target !== composerInput) hideSlashPopover();
    });

    // Skill form & upload SKILL.md
    document.getElementById("btn-skill-reset")?.addEventListener("click", resetSkillForm);
    document.getElementById("skill-file-input")?.addEventListener("change", async (e) => {
      const f = e.target.files?.[0];
      e.target.value = "";
      if (!f) return;
      const text = await f.text();
      document.getElementById("skill-content").value = text;
      if (!document.getElementById("skill-name").value.trim()) {
        const m = text.match(/^name:\s*(.+)$/im);
        document.getElementById("skill-name").value = m ? m[1].trim().replace(/^["']|["']$/g, "") : f.name.replace(/\.(md|txt)$/i, "");
      }
      deps.toast(`File ${f.name} dimuat ke editor.`);
    });

    document.getElementById("form-skill")?.addEventListener("submit", async (e) => {
      e.preventDefault();
      const editId = document.getElementById("skill-id").value.trim();
      const payload = {
        name: document.getElementById("skill-name").value.trim(),
        slug: document.getElementById("skill-slug").value.trim(),
        description: document.getElementById("skill-desc").value.trim(),
        triggers: document.getElementById("skill-triggers").value.trim(),
        content_md: document.getElementById("skill-content").value,
        is_global: document.getElementById("skill-global").checked,
      };
      try {
        if (editId) {
          await deps.api(`/api/skills/${editId}`, { method: "PUT", body: JSON.stringify(payload) });
          deps.toast("Skill diperbarui.");
        } else {
          await deps.api("/api/skills", { method: "POST", body: JSON.stringify(payload) });
          deps.toast("Skill ditambahkan.");
        }
        resetSkillForm();
        await loadSkills();
      } catch (err) {
        deps.toast(err.message, true);
      }
    });

    // Export modal
    document.querySelectorAll(".export-option").forEach((btn) => {
      btn.addEventListener("click", () => {
        exportStyle = btn.dataset.expStyle;
        document.querySelectorAll(".export-option").forEach((x) => x.classList.toggle("active", x === btn));
      });
    });
    document.getElementById("btn-export-download")?.addEventListener("click", () => runExport(true));
    document.getElementById("btn-export-copy")?.addEventListener("click", () => runExport(false));

    // Summary modal
    document.getElementById("btn-summary-run")?.addEventListener("click", runSummarize);
    document.getElementById("btn-summary-save")?.addEventListener("click", () => {
      saveSummaryText(document.getElementById("summary-textarea").value.trim());
    });
    document.getElementById("btn-summary-clear")?.addEventListener("click", () => saveSummaryText(""));
  }

  window.Features = {
    init,
    formatBytes,
    loadSkills,
    isUploading,
    consumeComposerExtras,
    resetComposerExtras,
    handleComposerInput,
    handleComposerKeydown,
    openSkillsModal,
    openExportModal,
    openSummaryModal,
    updateContextMeter,
  };
})();
EOF
C. /static/js/chat.js (Branching < 1 / N >, Edit Pesan, Render Lampiran Gambar/File)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/js/chat.js
(() => {
  let activeControllers = [];
  const IMAGE_MIMES = new Set(["image/png", "image/jpeg", "image/webp", "image/gif"]);

  function esc(str) {
    return String(str ?? "").replace(/[&<>"']/g, (c) => ({
      "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
    }[c]));
  }

  function renderMarkdown(targetEl, rawText, isStreaming = false) {
    const text = rawText || "";
    if (window.marked && window.DOMPurify) {
      const parsed = window.marked.parse(text, { breaks: true, gfm: true });
      targetEl.innerHTML = window.DOMPurify.sanitize(parsed);
    } else {
      targetEl.innerHTML = `<pre style="white-space:pre-wrap;margin:0">${esc(text)}</pre>`;
    }

    targetEl.querySelectorAll("pre").forEach((pre) => {
      if (pre.parentElement && pre.parentElement.classList.contains("code-block-wrap")) return;
      const codeEl = pre.querySelector("code");
      const rawCode = codeEl ? codeEl.textContent : pre.textContent;
      const match = codeEl ? (codeEl.className || "").match(/language-([\w+-]+)/) : null;
      const lang = match ? match[1].toLowerCase() : "text";
      const canPreview = lang === "html" || lang === "htm" || lang === "svg";

      if (codeEl && window.hljs && !isStreaming) {
        try { window.hljs.highlightElement(codeEl); } catch (_) {}
      }

      const wrap = document.createElement("div");
      wrap.className = "code-block-wrap";

      const head = document.createElement("div");
      head.className = "code-block-head";
      head.innerHTML = `<span>${esc(lang)}</span><div class="code-block-btns"></div>`;
      const btnBox = head.querySelector(".code-block-btns");

      if (canPreview) {
        const pvBtn = document.createElement("button");
        pvBtn.className = "code-btn";
        pvBtn.type = "button";
        pvBtn.textContent = "Preview";
        pvBtn.addEventListener("click", () => openLivePreview(rawCode, lang));
        btnBox.appendChild(pvBtn);
      }

      const copyBtn = document.createElement("button");
      copyBtn.className = "code-btn";
      copyBtn.type = "button";
      copyBtn.textContent = "Salin";
      copyBtn.addEventListener("click", async () => {
        try {
          await navigator.clipboard.writeText(rawCode);
          copyBtn.textContent = "Disalin ✓";
          setTimeout(() => (copyBtn.textContent = "Salin"), 1400);
        } catch (_) {
          copyBtn.textContent = "Gagal";
        }
      });
      btnBox.appendChild(copyBtn);

      pre.parentNode.insertBefore(wrap, pre);
      wrap.appendChild(head);
      wrap.appendChild(pre);
    });
  }

  function openLivePreview(code, lang) {
    const frame = document.getElementById("preview-frame");
    const empty = document.getElementById("preview-empty");
    if (!frame) return;
    let doc = code;
    if (lang === "svg") {
      doc = `<!doctype html><html><body style="margin:0;display:flex;align-items:center;justify-content:center;min-height:100vh;background:#f8fafc">${code}</body></html>`;
    }
    frame.srcdoc = doc;
    frame.classList.remove("hidden");
    if (empty) empty.classList.add("hidden");
    if (window.AppUI) window.AppUI.openWorkbench("preview");
  }

  async function parseSSE(resp, handlers) {
    const reader = resp.body.getReader();
    const decoder = new TextDecoder();
    let buffer = "";

    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      const blocks = buffer.split("\n\n");
      buffer = blocks.pop() || "";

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

  /* ---- Branch Tree Helpers (#4) ---- */
  function indexMessages(allMessages) {
    const byId = new Map();
    const childrenByParent = new Map();
    for (const m of allMessages) {
      byId.set(m.id, m);
      const key = m.parent_id || "__ROOT__";
      if (!childrenByParent.has(key)) childrenByParent.set(key, []);
      childrenByParent.get(key).push(m);
    }
    return { byId, childrenByParent };
  }

  function getSiblingUnits(childrenByParent, parentKey) {
    const kids = childrenByParent.get(parentKey) || [];
    const units = [];
    const seenGroups = new Set();
    for (const m of kids) {
      if (m.compare_group) {
        if (seenGroups.has(m.compare_group)) continue;
        seenGroups.add(m.compare_group);
        units.push(kids.filter((x) => x.compare_group === m.compare_group));
      } else {
        units.push([m]);
      }
    }
    return units;
  }

  function findLatestLeaf(childrenByParent, startId) {
    let curr = startId;
    const seen = new Set();
    while (curr && !seen.has(curr)) {
      seen.add(curr);
      const kids = childrenByParent.get(curr) || [];
      if (!kids.length) break;
      curr = kids[kids.length - 1].id;
    }
    return curr;
  }

  function buildActivePath(allMessages, activeLeafId) {
    if (!allMessages.length) return [];
    const { byId, childrenByParent } = indexMessages(allMessages);
    let leaf = activeLeafId && byId.has(activeLeafId) ? activeLeafId : allMessages[allMessages.length - 1].id;

    const chain = [];
    const visited = new Set();
    while (leaf && byId.has(leaf) && !visited.has(leaf)) {
      visited.add(leaf);
      chain.push(byId.get(leaf));
      leaf = byId.get(leaf).parent_id;
    }
    chain.reverse();

    return chain.map((m) => {
      const parentKey = m.parent_id || "__ROOT__";
      const units = getSiblingUnits(childrenByParent, parentKey);
      let idx = units.findIndex((u) => u.some((x) => x.id === m.id));
      if (idx < 0) idx = 0;
      return {
        unit: units[idx] || [m],
        siblingIndex: idx,
        siblingCount: units.length,
        prevLeaf: idx > 0 ? findLatestLeaf(childrenByParent, units[idx - 1][0].id) : null,
        nextLeaf: idx < units.length - 1 ? findLatestLeaf(childrenByParent, units[idx + 1][0].id) : null,
      };
    });
  }

  function buildBranchNav(step, onSwitchBranch) {
    if (!step || step.siblingCount <= 1 || !onSwitchBranch) return null;
    const nav = document.createElement("span");
    nav.className = "branch-nav";

    const prev = document.createElement("button");
    prev.type = "button";
    prev.className = "branch-btn";
    prev.textContent = "‹";
    prev.disabled = !step.prevLeaf;
    prev.title = "Cabang sebelumnya";
    prev.addEventListener("click", () => onSwitchBranch(step.prevLeaf));

    const label = document.createElement("span");
    label.textContent = `${step.siblingIndex + 1}/${step.siblingCount}`;

    const next = document.createElement("button");
    next.type = "button";
    next.className = "branch-btn";
    next.textContent = "›";
    next.disabled = !step.nextLeaf;
    next.title = "Cabang berikutnya";
    next.addEventListener("click", () => onSwitchBranch(step.nextLeaf));

    nav.appendChild(prev);
    nav.appendChild(label);
    nav.appendChild(next);
    return nav;
  }

  function renderAttachmentsBar(atts) {
    if (!atts || !atts.length) return null;
    const box = document.createElement("div");
    box.className = "msg-atts";
    for (const a of atts) {
      const dlUrl = `/api/uploads/${encodeURIComponent(a.id)}/download`;
      if (IMAGE_MIMES.has(a.mime_type)) {
        const link = document.createElement("a");
        link.href = dlUrl;
        link.target = "_blank";
        link.rel = "noopener";
        link.innerHTML = `<img class="msg-att-img" src="${dlUrl}?inline=1" loading="lazy" alt="${esc(a.original_name)}">`;
        box.appendChild(link);
      } else {
        const link = document.createElement("a");
        link.className = "msg-att-link";
        link.href = dlUrl;
        link.target = "_blank";
        link.rel = "noopener";
        const sz = window.Features ? window.Features.formatBytes(a.size_bytes) : `${a.size_bytes} B`;
        link.textContent = `📎 ${a.original_name} (${sz})`;
        box.appendChild(link);
      }
    }
    return box;
  }

  function buildAssistantCard(msg, onRegenerate, branchStep, onSwitchBranch) {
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
    updateMetaBar(metaEl, msg, onRegenerate, branchStep, onSwitchBranch);
    body.appendChild(metaEl);

    return { body, contentEl, metaEl, thinkEl };
  }

  function updateMetaBar(metaEl, msg, onRegenerate, branchStep = null, onSwitchBranch = null) {
    const reqM = msg.requested_model || "";
    const actM = msg.actual_model || reqM;
    const fellBack = Boolean(reqM && actM && reqM !== actM);
    const badgeLabel = fellBack ? `${reqM} → ${actM}` : (actM || "model");
    metaEl.innerHTML = "";

    const nav = buildBranchNav(branchStep, onSwitchBranch);
    if (nav) metaEl.appendChild(nav);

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

  function renderMessages(container, messages, activeLeafId, attachments, callbacks = {}) {
    container.innerHTML = "";
    if (!messages || !messages.length) return false;

    const attsByMsg = new Map();
    for (const a of (attachments || [])) {
      if (!a.message_id) continue;
      if (!attsByMsg.has(a.message_id)) attsByMsg.set(a.message_id, []);
      attsByMsg.get(a.message_id).push(a);
    }

    const path = buildActivePath(messages, activeLeafId);
    for (const step of path) {
      const unit = step.unit;
      const first = unit[0];

      if (first.role === "user") {
        const row = document.createElement("div");
        row.className = "msg-row msg-user-wrap";

        const attBar = renderAttachmentsBar(attsByMsg.get(first.id));
        if (attBar) row.appendChild(attBar);

        const bubble = document.createElement("div");
        bubble.className = "msg-user";
        bubble.textContent = first.content || "(lampiran)";
        row.appendChild(bubble);

        const uMeta = document.createElement("div");
        uMeta.className = "msg-user-meta";
        const nav = buildBranchNav(step, callbacks.onSwitchBranch);
        if (nav) uMeta.appendChild(nav);

        if (callbacks.onEdit) {
          const editBtn = document.createElement("button");
          editBtn.type = "button";
          editBtn.className = "msg-action-btn";
          editBtn.textContent = "✎ Edit";
          editBtn.addEventListener("click", () => {
            if (row.querySelector(".edit-box")) return;
            bubble.classList.add("hidden");
            uMeta.classList.add("hidden");

            const editBox = document.createElement("div");
            editBox.className = "edit-box";
            const ta = document.createElement("textarea");
            ta.className = "edit-textarea";
            ta.value = first.content || "";
            const actions = document.createElement("div");
            actions.className = "edit-actions";
            const cancelBtn = document.createElement("button");
            cancelBtn.type = "button";
            cancelBtn.className = "btn btn-sm";
            cancelBtn.textContent = "Batal";
            const saveBtn = document.createElement("button");
            saveBtn.type = "button";
            saveBtn.className = "btn btn-primary btn-sm";
            saveBtn.textContent = "Simpan & Buat Cabang";

            cancelBtn.addEventListener("click", () => {
              editBox.remove();
              bubble.classList.remove("hidden");
              uMeta.classList.remove("hidden");
            });
            saveBtn.addEventListener("click", () => {
              const nextText = ta.value.trim();
              if (!nextText) return;
              callbacks.onEdit(first, nextText);
            });

            actions.appendChild(cancelBtn);
            actions.appendChild(saveBtn);
            editBox.appendChild(ta);
            editBox.appendChild(actions);
            row.appendChild(editBox);
            ta.focus();
          });
          uMeta.appendChild(editBtn);
        }

        if (uMeta.children.length) row.appendChild(uMeta);
        container.appendChild(row);
        continue;
      }

      if (unit.length > 1) {
        const row = document.createElement("div");
        row.className = "msg-row compare-grid";
        unit.forEach((m, idx) => {
          const card = buildAssistantCard(m, callbacks.onRegenerate, idx === 0 ? step : null, callbacks.onSwitchBranch);
          const wrap = document.createElement("div");
          wrap.className = "compare-card";
          wrap.appendChild(card.body);
          row.appendChild(wrap);
        });
        container.appendChild(row);
        continue;
      }

      const row = document.createElement("div");
      row.className = "msg-row";
      const wrap = document.createElement("div");
      wrap.className = "msg-assistant-wrap";
      const av = document.createElement("div");
      av.className = "msg-ai-avatar";
      av.textContent = first.requested_model === "hermes-agent" ? "H" : "AI";
      const card = buildAssistantCard(first, callbacks.onRegenerate, step, callbacks.onSwitchBranch);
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
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 116 dari 151
FILE-INI          : part_116_dari_151.md
KATA-GLOBAL       : #487,217 s.d. #491,809 dari 650,101 kata
SHA256-ISI        : c1b18efda3b3
ID-KELUAR         : [BATAS-116]  --> cocokkan dengan ID-MASUK di awal part_117_dari_151.md
BERLANJUT-KE      : part_117_dari_151.md (dimulai di kata global #491,810)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... csrfToken }, body: JSON.stringify(payload), signal: controller.signal, }); if (!resp.ok) { let detail = `HTTP ${resp.status}`;"
AWAL-BAGIAN-BARU  : "try { const err = await resp.json(); detail = err.detail || detail; } catch (_) ..."
=============================================================== -->
