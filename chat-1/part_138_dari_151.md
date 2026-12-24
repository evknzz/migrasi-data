<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 138 dari 151
FILE-INI          : part_138_dari_151.md
KATA-GLOBAL       : #587,801 s.d. #592,400 dari 650,101 kata (4,600 kata)
SHA256-ISI        : fb8e84bae6ca
ID-MASUK          : [BATAS-137]  <-- cocokkan dengan ID-KELUAR di akhir part_137_dari_151.md
TERSAMBUNG-DARI   : part_137_dari_151.md (berakhir di kata global #587,800)
AKHIR-BAGIAN-LALU : "... padding: 14px 18px 16px; display: flex; flex-direction: column; gap: 12px; min-height: 0; overflow-y: auto; }"
AWAL-BAGIAN-INI   : "/* Rapikan #summary-meta asli (hilangkan bingkai ganda .info-card) */ #modal-summary #summary-meta, #modal-summary #summary-info, #modal-summary #summary-stats ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
/* Rapikan #summary-meta asli (hilangkan bingkai ganda .info-card) */
#modal-summary #summary-meta,
#modal-summary #summary-info,
#modal-summary #summary-stats {
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0.78rem !important;
  color: var(--v27-m-muted) !important;
  line-height: 1.48;
}

#modal-summary #summary-meta:empty,
#modal-summary #summary-info:empty,
#modal-summary #summary-stats:empty {
  display: none !important;
}

/* ---------- Telemetri Token ---------- */
.v27-telemetry {
  border: 1px solid var(--v27-m-border);
  background: var(--v27-m-pill);
  border-radius: 12px;
  padding: 11px 13px;
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.v27-bar-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-size: 0.76rem;
  color: var(--v27-m-text);
  font-weight: 600;
}

.v27-bar-meta .js-v27-scale {
  color: var(--v27-m-muted);
  font-weight: 500;
}

.v27-bar-track {
  height: 10px;
  border-radius: 99px;
  background: rgba(128, 128, 128, 0.24);
  overflow: hidden;
  display: flex;
  gap: 2px;
}

.v27-seg {
  height: 100%;
  width: 0%;
  transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
}

.v27-seg-msg { background: var(--v27-m-accent); }
.v27-seg-att { background: var(--v27-m-warn); }
.v27-seg-sum { background: var(--v27-m-ok); }

.v27-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 6px 14px;
  font-size: 0.75rem;
  color: var(--v27-m-text);
  opacity: 0.9;
}

.v27-leg-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.v27-leg-dot {
  width: 8px;
  height: 8px;
  border-radius: 2px;
  flex-shrink: 0;
}

.v27-kpi-strip {
  display: none;
  grid-template-columns: repeat(3, 1fr);
  gap: 6px;
}

.v27-kpi-strip.is-visible {
  display: grid;
}

.v27-kpi-cell {
  background: var(--v27-m-field);
  border: 1px solid var(--v27-m-border);
  border-radius: 8px;
  padding: 6px 9px;
  font-size: 0.7rem;
  color: var(--v27-m-muted);
}

.v27-kpi-cell strong {
  display: block;
  font-size: 0.84rem;
  color: var(--v27-m-text);
  margin-top: 1px;
}

.v27-kpi-cell.is-ok {
  border-color: var(--v27-m-ok);
  background: var(--v27-m-ok-soft);
}

.v27-kpi-cell.is-ok strong {
  color: var(--v27-m-ok);
}

/* ---------- Editor ---------- */
.v27-editor-frame {
  border: 1px solid var(--v27-m-border);
  border-radius: 12px;
  overflow: hidden;
  background: var(--v27-m-field);
  transition: border-color 0.16s ease, box-shadow 0.16s ease;
}

.v27-editor-frame:focus-within {
  border-color: var(--v27-m-accent);
  box-shadow: 0 0 0 3px var(--v27-m-accent-soft);
}

.v27-editor-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 7px 11px;
  border-bottom: 1px solid var(--v27-m-border);
  background: var(--v27-m-pill);
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.045em;
  text-transform: uppercase;
  color: var(--v27-m-muted);
}

.v27-auto-tag {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  text-transform: none;
  letter-spacing: 0;
  font-weight: 600;
  color: var(--v27-m-ok);
  white-space: nowrap;
}

.v27-dot-ok {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--v27-m-ok);
}

.v27-editor-pad {
  padding: 10px 12px;
}

#modal-summary #summary-textarea {
  width: 100% !important;
  min-height: 124px;
  max-height: 40vh;
  resize: vertical;
  border: none !important;
  outline: none !important;
  box-shadow: none !important;
  background: transparent !important;
  color: var(--v27-m-text) !important;
  font-family: inherit;
  font-size: 0.83rem !important;
  line-height: 1.56 !important;
  padding: 0 !important;
  margin: 0 !important;
}

#modal-summary #summary-textarea::placeholder {
  color: var(--v27-m-muted);
  opacity: 0.78;
}

.v27-char-row {
  display: flex;
  justify-content: flex-end;
  font-size: 0.7rem;
  color: var(--v27-m-muted);
  padding: 0 11px 8px;
}

/* ---------- Footer Tombol (selalu di paling bawah) ---------- */
#modal-summary .v27-b2-foot {
  padding: 12px 18px 14px !important;
  border-top: 1px solid var(--v27-m-border) !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  gap: 8px !important;
  flex-wrap: wrap;
  margin: 0 !important;
  flex-shrink: 0;
}

#modal-summary #btn-summary-run {
  border: none !important;
  background: var(--v27-m-accent-grad) !important;
  color: var(--v27-m-accent-text) !important;
  font-size: 0.8rem !important;
  font-weight: 700 !important;
  padding: 8px 15px !important;
  border-radius: 10px !important;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
  cursor: pointer;
  white-space: nowrap;
  transition: opacity 0.14s ease, transform 0.12s ease;
}

#modal-summary #btn-summary-run:hover:not(:disabled) { opacity: 0.92; }
#modal-summary #btn-summary-run:active:not(:disabled) { transform: scale(0.98); }
#modal-summary #btn-summary-run:disabled { opacity: 0.76; cursor: wait; }

#modal-summary #btn-summary-save {
  border: 1px solid var(--v27-m-border-strong) !important;
  background: var(--v27-m-pill) !important;
  color: var(--v27-m-text) !important;
  font-size: 0.79rem !important;
  font-weight: 600 !important;
  padding: 8px 13px !important;
  border-radius: 10px !important;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  cursor: pointer;
  white-space: nowrap;
}

#modal-summary #btn-summary-save:hover {
  background: var(--v27-m-pill-hover) !important;
}

#modal-summary #btn-summary-clear {
  border: 1px solid rgba(248, 113, 113, 0.38) !important;
  background: var(--v27-m-danger-soft) !important;
  color: var(--v27-m-danger) !important;
  font-size: 0.79rem !important;
  font-weight: 600 !important;
  padding: 8px 13px !important;
  border-radius: 10px !important;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  cursor: pointer;
  white-space: nowrap;
  margin-right: auto;
}

/* ---------- Mobile Bottom Sheet ---------- */
@media (max-width: 640px) {
  #modal-summary.v27-modal-b2-host {
    align-items: flex-end !important;
    justify-content: center !important;
    padding: 0 !important;
  }

  #modal-summary .v27-b2-card {
    max-width: 100% !important;
    border-radius: 20px 20px 0 0 !important;
    border-left: none !important;
    border-right: none !important;
    border-bottom: none !important;
    max-height: 88vh;
  }

  .v27-sheet-handle {
    display: block;
  }

  #modal-summary .v27-b2-foot {
    display: grid !important;
    grid-template-columns: 1fr 1fr;
    padding: 11px 14px calc(16px + env(safe-area-inset-bottom, 0px)) !important;
  }

  #modal-summary #btn-summary-clear {
    margin-right: 0;
  }

  #modal-summary #btn-summary-run {
    grid-column: 1 / -1;
    order: -1;
    width: 100%;
    padding: 10px 14px !important;
  }

  #modal-summary #btn-summary-clear,
  #modal-summary #btn-summary-save {
    width: 100%;
  }
}
"""

V27_ENHANCEMENTS_JS = r"""/* =====================================================================
   evknz AI v2.7.2 — Enhancement Non-Destruktif (A1 + B2 + C3 Revisi)
   ===================================================================== */
(function () {
  "use strict";
  if (window.__EVKNZ_V27_LOADED__) return;
  window.__EVKNZ_V27_LOADED__ = true;

  // Sesuaikan batas skala visual token (ubah ke 128000 bila perlu)
  const CTX_BUDGET = 32000;

  const ICONS = {
    squarePen: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.375 2.625a2.121 2.121 0 1 1 3 3L12 15l-4 1 1-4Z"/></svg>',
    search: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>',
    close: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>',
    shield: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/></svg>',
    settings: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.604.852.997 1.51 1H21a2 2 0 1 1 0 4h-.09c-.658.003-1.25.396-1.51 1z"/></svg>',
    sparkles: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9.94 15.5A2 2 0 0 0 8.5 14.06l-6.14-1.58a.5.5 0 0 1 0-.96L8.5 9.94A2 2 0 0 0 9.94 8.5l1.58-6.14a.5.5 0 0 1 .96 0L14.06 8.5A2 2 0 0 0 15.5 9.94l6.14 1.58a.5.5 0 0 1 0 .96L15.5 14.06a2 2 0 0 0-1.44 1.44l-1.58 6.14a.5.5 0 0 1-.96 0z"/></svg>',
    sparklesMenu: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9.94 15.5A2 2 0 0 0 8.5 14.06l-6.14-1.58a.5.5 0 0 1 0-.96L8.5 9.94A2 2 0 0 0 9.94 8.5l1.58-6.14a.5.5 0 0 1 .96 0L14.06 8.5A2 2 0 0 0 15.5 9.94l6.14 1.58a.5.5 0 0 1 0 .96L15.5 14.06a2 2 0 0 0-1.44 1.44l-1.58 6.14a.5.5 0 0 1-.96 0z"/></svg>',
    loader: '<svg class="v27-spin" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12a9 9 0 1 1-6.219-8.56"/></svg>',
    trash: '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/></svg>',
    save: '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15.2 3a2 2 0 0 1 1.4.6l3.8 3.8a2 2 0 0 1 .6 1.4V19a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2z"/><path d="M17 21v-7a1 1 0 0 0-1-1H8a1 1 0 0 0-1 1v7"/><path d="M7 3v4a1 1 0 0 0 1 1h7"/></svg>'
  };

  let refreshSummaryTelemetry = () => {};
  let toastTimer = null;

  function parseLocaleNumber(raw) {
    if (!raw) return 0;
    const cleaned = String(raw).replace(/\s+/g, "").replace(/[^\d.,]/g, "");
    if (!cleaned) return 0;
    const normalized = cleaned.replace(/[.,](?=\d{3}(?:\D|$))/g, "").replace(",", ".");
    const num = parseFloat(normalized);
    return Number.isFinite(num) ? Math.round(num) : 0;
  }

  function formatID(num) {
    return Math.max(0, Math.round(num || 0)).toLocaleString("id-ID");
  }

  function setButtonSvg(el, svgMarkup) {
    if (el && !el.querySelector("svg")) {
      el.innerHTML = svgMarkup;
    }
  }

  function stripLeadingGlyph(text) {
    return String(text || "").replace(/^[\s✨⏳⚡+＋]+/, "").trim();
  }

  function showMiniNote(msg) {
    let el = document.querySelector(".tb2-mini-toast");
    if (!el) {
      el = document.createElement("div");
      el.className = "tb2-mini-toast";
      el.setAttribute("role", "status");
      document.body.appendChild(el);
    }
    el.textContent = msg;
    el.classList.add("is-show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.classList.remove("is-show"), 2300);
  }

  /* -------------------------------------------------------------------
     1. SIDEBAR OPSI C3 REVISI
     ------------------------------------------------------------------- */
  function hideFolderFilterElements(sidebar) {
    ["#folder-chips", ".folder-chips", "#btn-new-folder", "#btn-add-folder"].forEach((sel) => {
      sidebar.querySelectorAll(sel).forEach((el) => {
        el.classList.add("v27-folder-hidden");
        el.setAttribute("aria-hidden", "true");
      });
    });

    const folderLabelRegex = /^(?:filter\s+)?folder(?:\s*\+)?$/i;
    sidebar.querySelectorAll("div, span, p, label, h3, h4, h5").forEach((el) => {
      if (el.id === "conv-list" || el.closest("#conv-list")) return;
      if (el.children.length > 2) return;
      const text = (el.textContent || "").trim().replace(/\s+/g, " ");
      if (folderLabelRegex.test(text)) {
        const parent = el.parentElement;
        if (parent && parent !== sidebar && parent.children.length <= 2) {
          const parentText = (parent.textContent || "").trim().replace(/\s+/g, " ");
          if (folderLabelRegex.test(parentText)) {
            parent.classList.add("v27-folder-hidden");
            parent.setAttribute("aria-hidden", "true");
            return;
          }
        }
        el.classList.add("v27-folder-hidden");
        el.setAttribute("aria-hidden", "true");
      }
    });
  }

  function enhanceSidebarC3() {
    const sidebar =
      document.querySelector("aside.sidebar") ||
      document.getElementById("sidebar") ||
      document.querySelector("aside");
    if (!sidebar) return;

    sidebar.classList.add("v27-sb-c3");
    hideFolderFilterElements(sidebar);

    setButtonSvg(sidebar.querySelector("#btn-open-search"), ICONS.search);
    setButtonSvg(sidebar.querySelector("#btn-close-sb"), ICONS.close);
    setButtonSvg(sidebar.querySelector("#btn-open-admin"), ICONS.shield);
    setButtonSvg(sidebar.querySelector("#btn-open-settings"), ICONS.settings);

    const newChatBtn = sidebar.querySelector("#btn-new-chat");
    if (newChatBtn && !newChatBtn.dataset.v27Styled) {
      newChatBtn.dataset.v27Styled = "1";
      const label = stripLeadingGlyph(newChatBtn.textContent || "Obrolan Baru") || "Obrolan Baru";
      if (!newChatBtn.querySelector("svg")) {
        newChatBtn.innerHTML = `${ICONS.squarePen}<span></span>`;
        newChatBtn.querySelector("span").textContent = label;
      }
      const anchorEl = newChatBtn.closest(".sb-actions") || newChatBtn;
      const next = anchorEl.nextElementSibling;
      if (!next || !next.classList.contains("v27-sb-hairline")) {
        const hr = document.createElement("div");
        hr.className = "v27-sb-hairline";
        hr.setAttribute("aria-hidden", "true");
        anchorEl.insertAdjacentElement("afterend", hr);
      }
    }

    if (!sidebar.dataset.v27Observed) {
      sidebar.dataset.v27Observed = "1";
      let timer = null;
      const obs = new MutationObserver(() => {
        clearTimeout(timer);
        timer = setTimeout(() => hideFolderFilterElements(sidebar), 60);
      });
      obs.observe(sidebar, { childList: true, subtree: true });
    }
  }

  /* -------------------------------------------------------------------
     2. OPSI A1: MENU "RINGKAS & LANJUTKAN" DI DROPDOWN #tb2-title-pop
     ------------------------------------------------------------------- */
  function openSummaryModalSafely() {
    const nativeTrigger = document.querySelector(
      '#btn-open-summary, #ctx-meter, .ctx-meter, [data-open-modal="modal-summary"]'
    );
    if (nativeTrigger) {
      nativeTrigger.click();
      return;
    }

    const modal = document.getElementById("modal-summary");
    if (!modal) {
      showMiniNote("Modal Ringkas & Lanjutkan tidak ditemukan.");
      return;
    }

    const hasMsgs = document.querySelectorAll("#messages-inner .msg-content, .msg-content").length > 0;
    if (!hasMsgs) {
      showMiniNote("Kirim pesan dulu untuk meringkas obrolan ini.");
      return;
    }

    modal.classList.remove("hidden");
    refreshSummaryTelemetry();
  }

  function injectMenuIntoTitlePop(menuPop) {
    if (!menuPop || menuPop.querySelector('[data-tb2-act="summary"]')) return false;

    const btn = document.createElement("button");
    btn.type = "button";
    btn.className = "tb2-pop-item";
    btn.setAttribute("role", "menuitem");
    btn.setAttribute("data-tb2-act", "summary");
    btn.innerHTML = `${ICONS.sparklesMenu}<span>Ringkas &amp; Lanjutkan</span>`;

    const exportBtn = menuPop.querySelector('[data-tb2-act="export"]');
    if (exportBtn) {
      menuPop.insertBefore(btn, exportBtn);
    } else {
      menuPop.appendChild(btn);
    }

    btn.addEventListener("click", () => {
      setTimeout(openSummaryModalSafely, 20);
    });
    return true;
  }

  function enhanceTopbarA1() {
    const existingPop = document.getElementById("tb2-title-pop");
    if (existingPop) {
      injectMenuIntoTitlePop(existingPop);
      return;
    }

    const bodyObs = new MutationObserver(() => {
      const pop = document.getElementById("tb2-title-pop");
      if (pop && injectMenuIntoTitlePop(pop)) {
        bodyObs.disconnect();
      }
    });
    bodyObs.observe(document.body, { childList: true });
    setTimeout(() => bodyObs.disconnect(), 10000);
  }

  /* -------------------------------------------------------------------
     3. MODAL RINGKAS & LANJUTKAN OPSI B2 (Sinkron DOM Asli index.html)
     ------------------------------------------------------------------- */
  function estimateChatTokens() {
    const selectors = [
      "#messages-inner .msg-content",
      ".msg-content",
      "#messages-inner .msg-row",
      "#messages .message",
      "#chat-messages .message",
      "[data-message-role]",
      ".message-body"
    ];
    let nodes = [];
    for (const sel of selectors) {
      const found = document.querySelectorAll(sel);
      if (found.length) {
        nodes = Array.from(found);
        break;
      }
    }
    let msgChars = 0;
    nodes.forEach((n) => {
      msgChars += (n.innerText || n.textContent || "").length;
    });

    let attChars = 0;
    document.querySelectorAll(".attachment-chip, .att-item, [data-attachment]").forEach((a) => {
      attChars += (a.innerText || a.textContent || "").length * 12;
    });

    return {
      msgTok: Math.ceil(msgChars / 4),
      attTok: Math.ceil(attChars / 4)
    };
  }

  function enhanceSummaryModalB2() {
    const modal = document.getElementById("modal-summary");
    if (!modal || modal.dataset.v27Enhanced) return;
    modal.dataset.v27Enhanced = "1";
    modal.classList.add("v27-modal-b2-host");

    const card =
      modal.querySelector(".modal-card, .modal-box, .modal-content, .modal-dialog") ||
      modal.firstElementChild;
    if (!card) return;
    card.classList.add("v27-b2-card");

    if (!card.querySelector(".v27-sheet-handle")) {
      const handle = document.createElement("div");
      handle.className = "v27-sheet-handle";
      handle.setAttribute("aria-hidden", "true");
      card.insertBefore(handle, card.firstChild);
    }

    const head = card.querySelector(".modal-head, .modal-header, .m-head, header, .card-head");
    if (head) {
      head.classList.add("v27-b2-head");
      const titleEl = head.querySelector("h1, h2, h3, h4, .modal-title");
      if (titleEl && !head.querySelector(".v27-b2-chip")) {
        const wrap = document.createElement("div");
        wrap.className = "v27-b2-head-left";
        titleEl.parentNode.insertBefore(wrap, titleEl);
        wrap.appendChild(titleEl);
        const chip = document.createElement("span");
        chip.className = "v27-b2-chip";
        chip.textContent = "9Router";
        wrap.appendChild(chip);
      }
      setButtonSvg(head.querySelector('[data-close-modal="modal-summary"]'), ICONS.close);
    }

    const oldBody = card.querySelector(".modal-body");
    const metaEl = modal.querySelector("#summary-meta");
    const infoEl = modal.querySelector("#summary-info");
    const statsEl = modal.querySelector("#summary-stats");
    const ta = modal.querySelector("#summary-textarea") || modal.querySelector("textarea");
    const btnRun = modal.querySelector("#btn-summary-run");
    const btnSave = modal.querySelector("#btn-summary-save");
    const btnClear = modal.querySelector("#btn-summary-clear");
    const closeBtn = modal.querySelector(
      '[data-close-modal="modal-summary"], [data-close], .modal-close, .close-btn, button[aria-label="Tutup"]'
    );

    const bodyWrap = document.createElement("div");
    bodyWrap.className = "v27-b2-body";
    if (head && head.parentElement === card) {
      head.insertAdjacentElement("afterend", bodyWrap);
    } else {
      card.appendChild(bodyWrap);
    }

    if (metaEl) bodyWrap.appendChild(metaEl);
    if (infoEl) bodyWrap.appendChild(infoEl);

    const telemetry = document.createElement("div");
    telemetry.className = "v27-telemetry";
    telemetry.innerHTML = `
      <div class="v27-bar-meta">
        <span class="js-v27-usage">Terpakai ~0 tok</span>
        <span class="js-v27-scale">Skala ~${formatID(CTX_BUDGET)} tok</span>
      </div>
      <div class="v27-bar-track" aria-label="Distribusi estimasi token">
        <div class="v27-seg v27-seg-msg"></div>
        <div class="v27-seg v27-seg-att"></div>
        <div class="v27-seg v27-seg-sum"></div>
      </div>
      <div class="v27-legend"></div>
      <div class="v27-kpi-strip">
        <div class="v27-kpi-cell">Sebelum<strong class="js-v27-before">-</strong></div>
        <div class="v27-kpi-cell">Sesudah<strong class="js-v27-after">-</strong></div>
        <div class="v27-kpi-cell is-ok">Hemat<strong class="js-v27-saved">-</strong></div>
      </div>
    `;
    bodyWrap.appendChild(telemetry);

    if (statsEl) bodyWrap.appendChild(statsEl);

    let charRow = null;
    if (ta) {
      const editorFrame = document.createElement("div");
      editorFrame.className = "v27-editor-frame";
      editorFrame.innerHTML = `
        <div class="v27-editor-bar">
          <span>Ringkasan Konteks Aktif</span>
          <span class="v27-auto-tag"><span class="v27-dot-ok"></span>Otomatis disisipkan</span>
        </div>
        <div class="v27-editor-pad"></div>
        <div class="v27-char-row">0 kar · ~0 tok</div>
      `;
      editorFrame.querySelector(".v27-editor-pad").appendChild(ta);
      charRow = editorFrame.querySelector(".v27-char-row");
      bodyWrap.appendChild(editorFrame);
    }

    const foot = document.createElement("div");
    foot.className = "v27-b2-foot";
    [btnClear, btnSave, btnRun].filter(Boolean).forEach((btn) => foot.appendChild(btn));
    card.appendChild(foot);

    // Sembunyikan .modal-body lama agar <label> duplikat tidak tertinggal
    if (oldBody && oldBody !== bodyWrap && !oldBody.querySelector("button, input, select, textarea")) {
      oldBody.classList.add("v27-empty-hidden");
    }

    if (btnClear && !btnClear.querySelector("svg")) {
      const txt = stripLeadingGlyph(btnClear.textContent || "Hapus") || "Hapus";
      btnClear.innerHTML = `${ICONS.trash}<span></span>`;
      btnClear.querySelector("span").textContent = txt;
    }
    if (btnSave && !btnSave.querySelector("svg")) {
      const txt = stripLeadingGlyph(btnSave.textContent || "Simpan Manual") || "Simpan Manual";
      btnSave.innerHTML = `${ICONS.save}<span></span>`;
      btnSave.querySelector("span").textContent = txt;
    }
    if (btnRun && !btnRun.querySelector("svg")) {
      const txt = stripLeadingGlyph(btnRun.textContent || "Buat Ringkasan AI") || "Buat Ringkasan AI";
      btnRun.innerHTML = `${ICONS.sparkles}<span></span>`;
      btnRun.querySelector("span").textContent = txt;
    }

    const usageEl = telemetry.querySelector(".js-v27-usage");
    const scaleEl = telemetry.querySelector(".js-v27-scale");
    const segMsg = telemetry.querySelector(".v27-seg-msg");
    const segAtt = telemetry.querySelector(".v27-seg-att");
    const segSum = telemetry.querySelector(".v27-seg-sum");
    const legend = telemetry.querySelector(".v27-legend");
    const kpiStrip = telemetry.querySelector(".v27-kpi-strip");
    const kpiBefore = telemetry.querySelector(".js-v27-before");
    const kpiAfter = telemetry.querySelector(".js-v27-after");
    const kpiSaved = telemetry.querySelector(".js-v27-saved");

    let lastBusy = null;
    let mutatingRunBtn = false;

    function syncRunButtonIcon() {
      if (!btnRun || mutatingRunBtn) return;
      const isBusy =
        btnRun.disabled || /meringkas|memproses|loading/i.test(btnRun.textContent || "");
      const currentSvg = btnRun.querySelector("svg");
      if (currentSvg && isBusy === lastBusy) return;

      mutatingRunBtn = true;
      try {
        lastBusy = isBusy;
        const cleanLabel = stripLeadingGlyph(btnRun.textContent || (isBusy ? "Meringkas..." : "Buat Ringkasan AI"));
        if (!currentSvg) {
          btnRun.innerHTML = `${isBusy ? ICONS.loader : ICONS.sparkles}<span></span>`;
          btnRun.querySelector("span").textContent = cleanLabel || "Buat Ringkasan AI";
        } else {
          currentSvg.outerHTML = isBusy ? ICONS.loader : ICONS.sparkles;
        }
      } finally {
        mutatingRunBtn = false;
      }
    }

    function updateTelemetry() {
      const textVal = ta ? ta.value : "";
      const chars = textVal.length;
      const sumTok = Math.ceil(chars / 4);
      if (charRow) {
        charRow.textContent = `${formatID(chars)} kar · ~${formatID(sumTok)} tok`;
      }

      syncRunButtonIcon();

      const rawMeta = [metaEl, infoEl, statsEl]
        .filter(Boolean)
        .map((el) => el.textContent || "")
        .join(" ");
      const pairMatch = rawMeta.match(
        /(\d[\d.,]*)\s*(?:tok(?:en)?\s*)?(?:→|->|=>|\bke\b)\s*~?\s*(\d[\d.,]*)/i
      );

      if (pairMatch) {
        const beforeTok = parseLocaleNumber(pairMatch[1]);
        const afterTok = parseLocaleNumber(pairMatch[2]);
        if (beforeTok > 0 && afterTok >= 0 && afterTok <= beforeTok) {
          const pct = Math.max(0, Math.round((1 - afterTok / beforeTok) * 100));
          const displaySum = sumTok > 0 ? Math.min(sumTok, afterTok) : afterTok;
          const displayMsg = Math.max(0, afterTok - displaySum);
          const denom = Math.max(CTX_BUDGET, afterTok, 1);
          const usedPct = Math.min(100, Math.round((afterTok / CTX_BUDGET) * 100));
          usageEl.textContent = `Sesudah kompres ~${formatID(afterTok)} tok (${usedPct}%)`;
          scaleEl.textContent = `Skala ~${formatID(CTX_BUDGET)} tok`;
          segMsg.style.width = `${(displayMsg / denom) * 100}%`;
          segAtt.style.width = "0%";
          segSum.style.width = `${(displaySum / denom) * 100}%`;
          legend.innerHTML =
            `<span class="v27-leg-item"><span class="v27-leg-dot" style="background:var(--v27-m-accent)"></span>Pesan baru ~${formatID(displayMsg)}</span>` +
            `<span class="v27-leg-item"><span class="v27-leg-dot" style="background:var(--v27-m-ok)"></span>Ringkasan aktif ~${formatID(displaySum)}</span>`;
          kpiBefore.textContent = `~${formatID(beforeTok)} tok`;
          kpiAfter.textContent = `~${formatID(afterTok)} tok`;
          kpiSaved.textContent = `${pct}%`;
          kpiStrip.classList.add("is-visible");
          return;
        }
      }

      kpiStrip.classList.remove("is-visible");
      const est = estimateChatTokens();
      const msgTok = est.msgTok;
      const attTok = est.attTok;
      const total = msgTok + attTok + sumTok;
      const denom = Math.max(CTX_BUDGET, total, 1);
      const usedPct = Math.round((total / CTX_BUDGET) * 100);

      usageEl.textContent = total > 0
        ? `Terpakai ~${formatID(total)} / ${formatID(CTX_BUDGET)} tok (${usedPct}%)`
        : `Terpakai 0 / ${formatID(CTX_BUDGET)} tok (0%)`;
      scaleEl.textContent = total > CTX_BUDGET ? "Melebihi skala" : `Skala ~${formatID(CTX_BUDGET)} tok`;

      segMsg.style.width = `${(msgTok / denom) * 100}%`;
      segAtt.style.width = `${(attTok / denom) * 100}%`;
      segSum.style.width = `${(sumTok / denom) * 100}%`;

      legend.innerHTML =
        `<span class="v27-leg-item"><span class="v27-leg-dot" style="background:var(--v27-m-accent)"></span>Pesan ~${formatID(msgTok)}</span>` +
        `<span class="v27-leg-item"><span class="v27-leg-dot" style="background:var(--v27-m-warn)"></span>Lampiran ~${formatID(attTok)}</span>` +
        `<span class="v27-leg-item"><span class="v27-leg-dot" style="background:var(--v27-m-ok)"></span>Ringkasan ~${formatID(sumTok)}</span>`;
    }

    refreshSummaryTelemetry = updateTelemetry;

    if (ta) ta.addEventListener("input", updateTelemetry);

    [metaEl, infoEl, statsEl, btnRun].filter(Boolean).forEach((t) => {
      const o = new MutationObserver(() => {
        if (mutatingRunBtn) return;
        updateTelemetry();
      });
      o.observe(t, { childList: true, characterData: true, subtree: true, attributes: true });
    });

    const modalObs = new MutationObserver(updateTelemetry);
    modalObs.observe(modal, { attributes: true, attributeFilter: ["class", "style", "hidden"] });

    modal.addEventListener("click", (e) => {
      if (e.target === modal && closeBtn) closeBtn.click();
    });
    document.addEventListener("keydown", (e) => {
      if (e.key === "Escape" && closeBtn) {
        const isVisible =
          !modal.classList.contains("hidden") &&
          !modal.hidden &&
          window.getComputedStyle(modal).display !== "none";
        if (isVisible) closeBtn.click();
      }
    });

    updateTelemetry();
  }

  function init() {
    enhanceSidebarC3();
    enhanceTopbarA1();
    enhanceSummaryModalB2();
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", init);
  } else {
    init();
  }
})();
"""


def detect_base_dir(cli_dir: str | None) -> Path:
    if cli_dir:
        base = Path(cli_dir).expanduser().resolve()
        if (base / "static" / "index.html").is_file():
            return base
        raise SystemExit(f"[ERROR] File static/index.html tidak ditemukan di: {base}")

    cwd = Path.cwd().resolve()
    for c in [cwd, cwd / "custom-chat", Path("/home/evankece325/homelab/ai-stack/custom-chat")]:
        if (c / "static" / "index.html").is_file():
            return c
    raise SystemExit("[ERROR] Direktori custom-chat dengan static/index.html tidak ditemukan.")


def detect_static_prefix(html: str) -> str:
    m = re.search(r'(?:href|src)=["\']((?:/?static/)?)[^"\']+\.(?:css|js)(?:\?[^"\']*)?["\']', html)
    return m.group(1) if m else "/static/"


def bump_cache_version(html: str, version: str) -> tuple[str, int]:
    count = 0

    def repl(match: re.Match[str]) -> str:
        nonlocal count
        prefix, url, old_v, quote = match.group(1), match.group(2), match.group(3), match.group(4)
        if url.startswith(("http://", "https://", "//")) or old_v == version:
            return match.group(0)
        count += 1
        return f"{prefix}{url}?v={version}{quote}"

    updated = re.sub(
        r'((?:href|src)=["\'])([^"\']+\.(?:css|js))\?v=([0-9.a-zA-Z_-]+)(["\'])',
        repl,
        html,
    )
    return updated, count


def inject_tag_before(html: str, tag: str, needle_pattern: str, marker: str) -> tuple[str, bool]:
    if marker in html:
        return html, False
    m = re.search(needle_pattern, html, flags=re.IGNORECASE)
    if not m:
        return html, False
    idx = m.start()
    return html[:idx] + f"  {tag}\n" + html[idx:], True


def create_backup(base_dir: Path, files: list[Path]) -> Path:
    stamp = dt.datetime.now().strftime("%Y%m%d_%H%M%S_%f")[:-3]
    bdir = base_dir / "_backups" / f"{BACKUP_PREFIX}{stamp}"
    bdir.mkdir(parents=True, exist_ok=True)
    for f in files:
        if f.is_file():
            dest = bdir / f.relative_to(base_dir)
            dest.parent.mkdir(parents=True, exist_ok=True)
            shutil.copy2(f, dest)
    missing = [str(f.relative_to(base_dir)) for f in files if not f.is_file()]
    (bdir / "_created_files.txt").write_text("\n".join(missing), encoding="utf-8")
    return bdir


def rollback_latest(base_dir: Path, dry_run: bool) -> None:
    backups_root = base_dir / "_backups"
    if not backups_root.is_dir():
        raise SystemExit("[ERROR] Folder _backups/ belum ada.")
    candidates = sorted(
        [p for p in backups_root.iterdir() if p.is_dir() and p.name.startswith(BACKUP_PREFIX)],
        reverse=True,
    )
    if not candidates:
        raise SystemExit(f"[ERROR] Tidak ditemukan backup {BACKUP_PREFIX}* untuk dikembalikan.")
    latest = candidates[0]
    print(f"[ROLLBACK] Menggunakan backup: {latest}")
    marker = latest / "_created_files.txt"
    if marker.is_file():
        for line in marker.read_text(encoding="utf-8").splitlines():
            target = base_dir / line.strip()
            if line.strip() and target.is_file():
                print(f"  - Hapus file baru: {line.strip()}")
                if not dry_run:
                    target.unlink()
    for src in latest.rglob("*"):
        if not src.is_file() or src.name == "_created_files.txt":
            continue
        rel = src.relative_to(latest)
        dest = base_dir / rel
        print(f"  - Pulihkan file  : {rel}")
        if not dry_run:
            dest.parent.mkdir(parents=True, exist_ok=True)
            shutil.copy2(src, dest)
    print("[SELESAI] Rollback selesai." if not dry_run else "[DRY-RUN] Simulasi rollback selesai.")


def apply_patch(base_dir: Path, dry_run: bool) -> None:
    static_dir = base_dir / "static"
    index_path = static_dir / "index.html"
    sb_css = static_dir / "sidebar_c3.css"
    modal_css = static_dir / "summary_modal_b2.css"
    enh_js = static_dir / "v27_enhancements.js"

    orig_html = index_path.read_text(encoding="utf-8")
    prefix = detect_static_prefix(orig_html)
    updated_html, bumped = bump_cache_version(orig_html, VERSION)

    css_sb_tag = f'<link rel="stylesheet" href="{prefix}sidebar_c3.css?v={VERSION}">'
    css_modal_tag = f'<link rel="stylesheet" href="{prefix}summary_modal_b2.css?v={VERSION}">'
    js_tag = f'<script src="{prefix}v27_enhancements.js?v={VERSION}" defer></script>'

    updated_html, added_sb = inject_tag_before(updated_html, css_sb_tag, r"</head>", "sidebar_c3.css")
    updated_html, added_modal = inject_tag_before(updated_html, css_modal_tag, r"</head>", "summary_modal_b2.css")
    updated_html, added_js = inject_tag_before(updated_html, js_tag, r"</body>", "v27_enhancements.js")

    print(f"[INFO] Direktori target   : {base_dir}")
    print(f"[INFO] Prefix aset statis : '{prefix}'")
    print(f"[INFO] Cache-bust ?v={VERSION}: {bumped} referensi diperbarui")
    print(f"[INFO] Tag di index.html  : sb={added_sb}, modal={added_modal}, js={added_js}")

    if dry_run:
        print("[DRY-RUN] Tidak ada file yang diubah.")
        return

    desired = {
        sb_css: SIDEBAR_C3_CSS,
        modal_css: SUMMARY_MODAL_B2_CSS,
        enh_js: V27_ENHANCEMENTS_JS,
        index_path: updated_html,
    }
    changed = [p for p, c in desired.items() if (not p.is_file()) or (p.read_text(encoding="utf-8") != c)]
    if not changed:
        print("[INFO] Semua file v2.7.2 sudah mutakhir.")
        return

    backup_dir = create_backup(base_dir, [index_path, sb_css, modal_css, enh_js])
    print(f"[BACKUP] Tersimpan di     : {backup_dir}")
    for target_path, content in desired.items():
        target_path.write_text(content, encoding="utf-8")
    print("[SUKSES] Patch v2.7.2 diterapkan.")


def main() -> None:
    parser = argparse.ArgumentParser(description="Patch UI evknz AI v2.7.2")
    parser.add_argument("--dry-run", action="store_true")
    parser.add_argument("--rollback", action="store_true")
    parser.add_argument("--dir", type=str, default=None)
    args = parser.parse_args()
    base_dir = detect_base_dir(args.dir)
    if args.rollback:
        rollback_latest(base_dir, args.dry_run)
    else:
        apply_patch(base_dir, args.dry_run)


if __name__ == "__main__":
    main()
EOF
Jalankan uji coba, terapkan patch, rapikan ownership, dan rebuild container:

Bash
cd /home/evankece325/homelab/ai-stack/custom-chat
python3 patch_v27_2.py --dry-run
python3 patch_v27_2.py
chown -R evankece325:evankece325 /home/evankece325/homelab/ai-stack/custom-chat/
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
Hard refresh browser (Ctrl+Shift+R) dan cek keempat area:

Dropdown judul (Opsi A1): Muncul menu Ringkas & Lanjutkan tepat di atas Export Obrolan; saat diklik, menu menutup lalu memicu pembuka modal asli (atau menampilkan mini-toast jika belum ada pesan).

Modal Ringkas & Lanjutkan (Opsi B2): Tanpa label duplikat, #summary-meta tampil rapi di atas bar token berskala 32.000 tok (sesuaikan konstanta CTX_BUDGET bila perlu), tombol Buat Ringkasan AI hanya punya satu ikon SVG, dan tombol Esc maupun klik area luar langsung menutup modal.

Sidebar (Opsi C3 Revisi): Saat ditutup di desktop tidak ada teks tumpang tindih; tombol × disembunyikan di desktop; tombol + di topbar hanya muncul saat sidebar tertutup.

Jika setelah dicoba menu Ringkas & Lanjutkan dari dropdown judul membuka modal tanpa mengisi ulang data #summary-meta, kirimkan hasil perintah ini agar selector pembuka aslinya bisa disamakan:

Bash
grep -nE "modal-summary|ctx-meter|openSummary" /home/evankece325/homelab/ai-stack/custom-chat/static/js/*.js
tolong tampilan gui pada sidebar masih kurang tertama pada kotak itu. lalu yang saya lingkarin masih ada, harusnya udah pindah ke judul di atas menunya

Dua masalah pada screenshot berasal dari konflik CSS dan elemen lama yang belum disembunyikan di patch_v27_2.py:

Kotak Obrolan Baru gepeng & abu-abu padat: Pada v2.7.2, .sb-actions diubah menjadi flex-direction: column, sehingga properti bawaan flex: 1 (flex-basis: 0%) pada #btn-new-chat di base.css berpindah fungsi mengatur tinggi dan mengalahkan height: 36px !important — membuat kotak menyusut mengikuti tinggi teks/ikon saja. Selain itu, gaya latar bawaan masih menimpa tombol sehingga tampak seperti blok abu-abu padat, dan judul obrolan aktif di daftar RIWAYAT tampil terlalu tebal dibandingkan item di bawahnya.   
image_2cd3d8.png

~5.032 tok dan Ringkas Konteks masih muncul di bawah kotak ketik: Menu Ringkas & Lanjutkan memang sudah ditambahkan ke dropdown judul topbar (#tb2-title-pop), tetapi kedua elemen lama di sebelah kanan Ctrl+K cari · ketik / skill belum disembunyikan.   
image_2cd6dd.png

Solusi: Terapkan patch_v27_3.py
Patch ini menyempurnakan sidebar dan menyembunyikan kedua elemen lama tersebut dengan display: none !important (tanpa menghapusnya dari DOM, agar handler asli app.js tetap terpanggil dari menu dropdown judul dan angka token asli tetap bisa dipakai untuk progress bar di modal).

Simpan skrip patch_v27_3.py:

Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/patch_v27_3.py
#!/usr/bin/env python3
"""
Skrip Patch UI evknz AI v2.7.3 (Fix Kotak Sidebar Obrolan Baru & Sembunyikan Pill Ringkas di Bawah Composer)
Penggunaan:
  python3 patch_v27_3.py --dry-run
  python3 patch_v27_3.py
  python3 patch_v27_3.py --rollback
"""

from __future__ import annotations

import argparse
import datetime as dt
import re
import shutil
from pathlib import Path

VERSION = "2.7.3"
BACKUP_PREFIX = "v2.7.3_"

SIDEBAR_C3_CSS = r"""/* =====================================================================
   evknz AI v2.7.3 — Sidebar Opsi C3 Revisi (Fix Height & Clean Hover)
   Kompatibel dengan base.css (breakpoint 960px), topbar.css, semua tema.
   ===================================================================== */

:root {
  --v27-sb-bg: var(--sb-bg, var(--surface, #191525));
  --v27-surface-elev: var(--surface-elevated, var(--surface-strong, #1f1a2e));
  --v27-pill: var(--surface-pill, rgba(255, 255, 255, 0.055));
  --v27-pill-hover: var(--surface-pill-hover, rgba(255, 255, 255, 0.095));
  --v27-border: var(--border, rgba(255, 255, 255, 0.09));
  --v27-text: var(--text, #f4f1fa);
  --v27-muted: var(--text-muted, #9e96b0);
  --v27-accent: var(--accent, #c084fc);
  --v27-accent-soft: var(--accent-soft, rgba(192, 132, 252, 0.15));
  --v27-accent-text: var(--accent-text, #1c1229);
  --v27-accent-grad: var(--accent-grad, linear-gradient(135deg, #e2b8f5 0%, #c084fc 100%));
  --v27-backdrop: var(--drawer-backdrop, rgba(7, 5, 13, 0.58));
}

[data-theme="light-blue"],
[data-theme="light"] {
  --v27-sb-bg: var(--sb-bg, #f1f6fd);
  --v27-surface-elev: var(--surface-elevated, rgba(255, 255, 255, 0.96));
  --v27-pill: var(--surface-pill, rgba(37, 99, 235, 0.06));
  --v27-pill-hover: var(--surface-pill-hover, rgba(37, 99, 235, 0.11));
  --v27-border: var(--border, rgba(15, 23, 42, 0.1));
  --v27-text: var(--text, #0f172a);
  --v27-muted: var(--text-muted, #64748b);
  --v27-accent: var(--accent, #2563eb);
  --v27-accent-soft: var(--accent-soft, rgba(37, 99, 235, 0.12));
  --v27-accent-text: #ffffff;
  --v27-accent-grad: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  --v27-backdrop: rgba(15, 23, 42, 0.34);
}

[data-theme="claude"],
[data-theme="claude-warm"] {
  --v27-sb-bg: var(--sb-bg, #ede8de);
  --v27-surface-elev: var(--surface-elevated, #fdfbf7);
  --v27-pill: var(--surface-pill, rgba(40, 35, 28, 0.055));
  --v27-pill-hover: var(--surface-pill-hover, rgba(40, 35, 28, 0.1));
  --v27-border: var(--border, rgba(40, 35, 28, 0.11));
  --v27-text: var(--text, #2b2620);
  --v27-muted: var(--text-muted, #7a7064);
  --v27-accent: var(--accent, #c96442);
  --v27-accent-soft: var(--accent-soft, rgba(201, 100, 66, 0.12));
  --v27-accent-text: #ffffff;
  --v27-accent-grad: linear-gradient(135deg, #d47452 0%, #c96442 100%);
  --v27-backdrop: rgba(43, 38, 32, 0.38);
}

/* ---------- Shell utama sidebar ---------- */
aside.sidebar,
aside.v27-sb-c3 {
  background: var(--v27-sb-bg) !important;
  border-right: 1px solid var(--v27-border) !important;
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
  overflow: hidden;
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  transition: opacity 0.15s ease, visibility 0.15s ease;
}

/* ---------- Desktop (> 960px): sinkron dengan grid-template-columns ---------- */
@media (min-width: 961px) {
  .app-shell:not(.sidebar-collapsed) {
    grid-template-columns: 264px minmax(0, 1fr) 0px;
  }
  .app-shell:not(.sidebar-collapsed).workbench-open {
    grid-template-columns: 264px minmax(0, 1fr) 390px;
  }
  .app-shell.sidebar-collapsed {
    grid-template-columns: 0px minmax(0, 1fr) 0px;
  }
  .app-shell.sidebar-collapsed.workbench-open {
    grid-template-columns: 0px minmax(0, 1fr) 390px;
  }

  aside.sidebar,
  aside.v27-sb-c3 {
    width: 100% !important;
    max-width: 100% !important;
    min-width: 0 !important;
    overflow: hidden !important;
  }

  .app-shell.sidebar-collapsed aside.sidebar,
  .app-shell.sidebar-collapsed aside.v27-sb-c3 {
    width: 0 !important;
    min-width: 0 !important;
    padding: 0 !important;
    border-right: 0 !important;
    visibility: hidden !important;
    opacity: 0 !important;
    pointer-events: none !important;
    overflow: hidden !important;
  }

  aside.sidebar .sb-top-actions button.sb-close-btn,
  aside.v27-sb-c3 .sb-top-actions button.sb-close-btn {
    display: none !important;
  }

  .app-shell:not(.sidebar-collapsed) header.topbar.tb-opt2 #tb2-new-chat {
    display: none !important;
  }
}

/* ---------- Header / Brand ---------- */
aside.sidebar .sb-top,
aside.v27-sb-c3 .sb-top {
  padding: 14px 12px 10px !important;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  border-bottom: none !important;
  flex-shrink: 0;
}

aside.sidebar .sb-brand,
aside.v27-sb-c3 .sb-brand {
  display: flex;
  align-items: center;
  gap: 9px;
  min-width: 0;
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--v27-text);
  letter-spacing: -0.015em;
  white-space: nowrap;
}

aside.sidebar .sb-top-actions,
aside.v27-sb-c3 .sb-top-actions {
  display: flex;
  align-items: center;
  gap: 2px;
  flex-shrink: 0;
}

aside.sidebar .sb-top-actions button:not(.sb-close-btn),
aside.v27-sb-c3 .sb-top-actions button:not(.sb-close-btn) {
  display: inline-flex;
}

aside.sidebar .sb-top-actions button,
aside.v27-sb-c3 .sb-top-actions button {
  width: 30px;
  height: 30px;
  border-radius: 8px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--v27-muted);
  align-items: center;
  justify-content: center;
  padding: 0;
  cursor: pointer;
  transition: background 0.14s ease, color 0.14s ease;
}

aside.sidebar .sb-top-actions button:hover,
aside.v27-sb-c3 .sb-top-actions button:hover {
  background: var(--v27-pill-hover);
  color: var(--v27-text);
}

aside.sidebar .sb-top-actions button svg,
aside.v27-sb-c3 .sb-top-actions button svg,
aside.v27-sb-c3 #btn-open-admin svg,
aside.v27-sb-c3 #btn-open-settings svg {
  display: block;
  flex-shrink: 0;
  pointer-events: none;
}

/* ---------- Tombol Obrolan Baru (Fix flex-basis:0% collapse dari base.css) ---------- */
html body .app-shell aside.sidebar .sb-actions,
aside.sidebar .sb-actions,
aside.v27-sb-c3 .sb-actions {
  display: block !important;
  padding: 4px 10px 8px !important;
  margin: 0 !important;
  flex: 0 0 auto !important;
  height: auto !important;
  min-height: 0 !important;
  overflow: visible !important;
}

html body .app-shell aside.sidebar.v27-sb-c3 #btn-new-chat,
aside.v27-sb-c3 #btn-new-chat,
#btn-new-chat {
  display: flex !important;
  flex: 0 0 auto !important;
  align-items: center !important;
  justify-content: flex-start !important;
  gap: 10px !important;
  width: 100% !important;
  height: 38px !important;
  min-height: 38px !important;
  max-height: 42px !important;
  margin: 0 !important;
  padding: 0 12px !important;
  box-sizing: border-box !important;
  line-height: 1.2 !important;
  border-radius: 10px !important;
  border: 1px solid transparent !important;
  background: transparent !important;
  background-color: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  color: var(--v27-text) !important;
  font-size: 0.84rem !important;
  font-weight: 500 !important;
  text-align: left !important;
  cursor: pointer;
  transition: background-color 0.14s ease, border-color 0.14s ease !important;
}

html body .app-shell aside.sidebar.v27-sb-c3 #btn-new-chat:hover,
aside.v27-sb-c3 #btn-new-chat:hover,
#btn-new-chat:hover {
  background: var(--v27-pill) !important;
  background-color: var(--v27-pill) !important;
  border-color: var(--v27-border) !important;
}

html body .app-shell aside.sidebar.v27-sb-c3 #btn-new-chat:active,
aside.v27-sb-c3 #btn-new-chat:active,
#btn-new-chat:active {
  background: var(--v27-pill-hover) !important;
  background-color: var(--v27-pill-hover) !important;
}

html body .app-shell aside.sidebar.v27-sb-c3 #btn-new-chat:focus-visible {
  outline: none !important;
  border-color: var(--v27-accent) !important;
  box-shadow: 0 0 0 2px var(--v27-accent-soft) !important;
}

aside.v27-sb-c3 #btn-new-chat svg,
#btn-new-chat svg {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
  color: var(--v27-text);
  opacity: 0.86;
  display: block;
}

aside.v27-sb-c3 #btn-new-chat span,
#btn-new-chat span {
  line-height: 1.2 !important;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* ---------- Garis tipis pemisah di bawah .sb-actions ---------- */
.v27-sb-hairline {
  height: 1px;
  background: var(--v27-border);
  margin: 2px 12px 10px;
  opacity: 0.65;
  flex-shrink: 0;
}

/* ---------- Sembunyikan baris filter folder ---------- */
#folder-chips,
.folder-chips,
#btn-new-folder,
.v27-folder-hidden {
  display: none !important;
}

aside.v27-sb-c3 .sb-section-title {
  padding: 4px 14px 6px !important;
  font-size: 0.67rem !important;
  font-weight: 600 !important;
  letter-spacing: 0.06em;
  color: var(--v27-muted);
  flex-shrink: 0;
}

/* ---------- Daftar Riwayat Obrolan ---------- */
#conv-list,
.conv-list {
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 0 8px 12px !important;
  scrollbar-width: thin;
}

#conv-list::-webkit-scrollbar,
.conv-list::-webkit-scrollbar {
  width: 4px;
}

#conv-list::-webkit-scrollbar-thumb,
.conv-list::-webkit-scrollbar-thumb {
  background: rgba(128, 128, 128, 0.24);
  border-radius: 99px;
}

#conv-list .conv-item,
.conv-list .conv-item {
  position: relative;
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 138 dari 151
FILE-INI          : part_138_dari_151.md
KATA-GLOBAL       : #587,801 s.d. #592,400 dari 650,101 kata
SHA256-ISI        : fb8e84bae6ca
ID-KELUAR         : [BATAS-138]  --> cocokkan dengan ID-MASUK di awal part_139_dari_151.md
BERLANJUT-KE      : part_139_dari_151.md (dimulai di kata global #592,401)
ALASAN-POTONG     : batas maksimal (di dalam blok kode yang masih terbuka)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... background: rgba(128, 128, 128, 0.24); border-radius: 99px; } #conv-list .conv-item, .conv-list .conv-item { position: relative;"
AWAL-BAGIAN-BARU  : "display: flex; align-items: center; gap: 6px; min-height: 36px; padding: 8px 11px !important; margin: 0 !important; ..."
=============================================================== -->
