<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 139 dari 151
FILE-INI          : part_139_dari_151.md
KATA-GLOBAL       : #592,401 s.d. #596,999 dari 650,101 kata (4,599 kata)
SHA256-ISI        : 1035f2c66419
ID-MASUK          : [BATAS-138]  <-- cocokkan dengan ID-KELUAR di akhir part_138_dari_151.md
TERSAMBUNG-DARI   : part_138_dari_151.md (berakhir di kata global #592,400)
AKHIR-BAGIAN-LALU : "... background: rgba(128, 128, 128, 0.24); border-radius: 99px; } #conv-list .conv-item, .conv-list .conv-item { position: relative;"
AWAL-BAGIAN-INI   : "display: flex; align-items: center; gap: 6px; min-height: 36px; padding: 8px 11px !important; margin: 0 !important; ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
  display: flex;
  align-items: center;
  gap: 6px;
  min-height: 36px;
  padding: 8px 11px !important;
  margin: 0 !important;
  border-radius: 10px !important;
  border: 1px solid transparent !important;
  background: transparent !important;
  font-size: 0.82rem !important;
  font-weight: 400 !important;
  line-height: 1.35 !important;
  color: var(--v27-text) !important;
  opacity: 0.78;
  box-sizing: border-box;
  cursor: pointer;
  overflow: hidden;
  transition: background-color 0.13s ease, border-color 0.13s ease, opacity 0.13s ease;
}

#conv-list .conv-item:hover,
.conv-list .conv-item:hover {
  background: var(--v27-pill) !important;
  opacity: 1;
}

#conv-list .conv-item.active,
#conv-list .conv-item.is-active,
.conv-list .conv-item.active {
  background: var(--v27-pill-hover) !important;
  border-color: var(--v27-border) !important;
  opacity: 1;
  font-weight: 500 !important;
}

#conv-list .conv-title,
.conv-list .conv-title {
  flex: 1 1 auto;
  min-width: 0;
  font-weight: inherit !important;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis !important;
  mask-image: none !important;
  -webkit-mask-image: none !important;
}

#conv-list .conv-more,
#conv-list .conv-actions,
.conv-list .conv-more,
.conv-list .conv-actions {
  opacity: 0;
  transition: opacity 0.14s ease;
  flex-shrink: 0;
}

#conv-list .conv-item:hover .conv-more,
#conv-list .conv-item.active .conv-more,
#conv-list .conv-item:hover .conv-actions,
#conv-list .conv-item.active .conv-actions {
  opacity: 0.85;
}

/* ---------- Footer Profil User ---------- */
aside.sidebar .sb-footer,
aside.v27-sb-c3 .sb-footer {
  margin-top: auto;
  padding: 11px 12px !important;
  border-top: 1px solid var(--v27-border) !important;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  background: transparent !important;
  flex-shrink: 0;
}

aside.v27-sb-c3 .user-chip {
  display: flex;
  align-items: center;
  gap: 9px;
  min-width: 0;
  flex: 1 1 auto;
}

aside.v27-sb-c3 #user-avatar,
aside.v27-sb-c3 .avatar {
  width: 30px;
  height: 30px;
  border-radius: 999px;
  background: var(--v27-accent-grad);
  color: var(--v27-accent-text);
  font-size: 0.76rem;
  font-weight: 800;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

aside.v27-sb-c3 .user-meta {
  min-width: 0;
  overflow: hidden;
}

aside.v27-sb-c3 .user-name {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--v27-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

aside.v27-sb-c3 .user-role {
  font-size: 0.64rem;
  letter-spacing: 0.04em;
  color: var(--v27-muted);
}

aside.v27-sb-c3 #btn-open-admin,
aside.v27-sb-c3 #btn-open-settings {
  width: 30px;
  height: 30px;
  border-radius: 8px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--v27-muted);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  flex-shrink: 0;
  cursor: pointer;
  transition: background 0.14s ease, color 0.14s ease;
}

aside.v27-sb-c3 #btn-open-admin.hidden,
aside.v27-sb-c3 #btn-open-settings.hidden {
  display: none !important;
}

aside.v27-sb-c3 #btn-open-admin:hover,
aside.v27-sb-c3 #btn-open-settings:hover {
  background: var(--v27-pill-hover);
  color: var(--v27-text);
}

/* ---------- Mobile Drawer (<= 960px) ---------- */
.drawer-backdrop {
  background: var(--v27-backdrop) !important;
  backdrop-filter: blur(3px);
  -webkit-backdrop-filter: blur(3px);
}

@media (max-width: 960px) {
  aside.sidebar,
  aside.v27-sb-c3 {
    position: fixed !important;
    left: 0;
    top: 0;
    bottom: 0;
    width: min(82vw, 292px) !important;
    max-width: 82vw !important;
    z-index: 30;
    background: var(--surface-strong, var(--v27-sb-bg)) !important;
    transition: transform 0.2s ease !important;
  }

  .app-shell:not(.sidebar-collapsed) aside.sidebar,
  .app-shell:not(.sidebar-collapsed) aside.v27-sb-c3 {
    transform: translateX(0) !important;
    visibility: visible !important;
    opacity: 1 !important;
    pointer-events: auto !important;
    box-shadow: 12px 0 36px rgba(0, 0, 0, 0.44);
  }

  .app-shell.sidebar-collapsed aside.sidebar,
  .app-shell.sidebar-collapsed aside.v27-sb-c3 {
    transform: translateX(-105%) !important;
    pointer-events: none !important;
    box-shadow: none !important;
  }

  aside.sidebar .sb-top-actions button.sb-close-btn,
  aside.v27-sb-c3 .sb-top-actions button.sb-close-btn {
    display: inline-flex !important;
  }

  aside.v27-sb-c3 .sb-top-actions button,
  aside.v27-sb-c3 #btn-open-admin,
  aside.v27-sb-c3 #btn-open-settings {
    width: 34px;
    height: 34px;
  }

  #conv-list .conv-more,
  #conv-list .conv-actions {
    opacity: 0.72;
  }
}
"""

SUMMARY_MODAL_B2_CSS = r"""/* =====================================================================
   evknz AI v2.7.3 — Modal Ringkas & Lanjutkan Opsi B2 + Item A1
   Termasuk penyembunyian pill "~5.032 tok" & tombol "Ringkas Konteks" lama
   ===================================================================== */

:root {
  --v27-m-bg: var(--surface-elevated, var(--surface-strong, rgba(28, 23, 42, 0.98)));
  --v27-m-field: var(--surface-field, rgba(12, 9, 20, 0.52));
  --v27-m-pill: var(--surface-pill, rgba(255, 255, 255, 0.055));
  --v27-m-pill-hover: var(--surface-pill-hover, rgba(255, 255, 255, 0.11));
  --v27-m-overlay: var(--overlay-bg, rgba(9, 7, 16, 0.62));
  --v27-m-border: var(--border, rgba(255, 255, 255, 0.1));
  --v27-m-border-strong: var(--border-strong, rgba(255, 255, 255, 0.17));
  --v27-m-border-glow: var(--border-glow, rgba(192, 132, 252, 0.36));
  --v27-m-text: var(--text, #f4f1fa);
  --v27-m-muted: var(--text-muted, #b2aac5);
  --v27-m-accent: var(--accent, #c084fc);
  --v27-m-accent-pastel: var(--accent-pastel, #e2b8f5);
  --v27-m-accent-soft: var(--accent-soft, rgba(192, 132, 252, 0.16));
  --v27-m-accent-text: var(--accent-text, #1c1229);
  --v27-m-accent-grad: var(--accent-grad, linear-gradient(135deg, #e2b8f5 0%, #c084fc 100%));
  --v27-m-ok: var(--ok, #6ee7b7);
  --v27-m-ok-soft: var(--ok-soft, rgba(110, 231, 183, 0.14));
  --v27-m-warn: var(--warn, #fcd34d);
  --v27-m-danger: var(--danger, #f87171);
  --v27-m-danger-soft: var(--danger-soft, rgba(248, 113, 113, 0.14));
  --v27-m-shadow: var(--shadow-pop, 0 22px 52px rgba(0, 0, 0, 0.58));
  --v27-m-handle: rgba(255, 255, 255, 0.26);
}

[data-theme="light-blue"],
[data-theme="light"] {
  --v27-m-bg: rgba(255, 255, 255, 0.98);
  --v27-m-field: rgba(241, 245, 249, 0.95);
  --v27-m-pill: rgba(37, 99, 235, 0.06);
  --v27-m-pill-hover: rgba(37, 99, 235, 0.12);
  --v27-m-overlay: rgba(15, 23, 42, 0.36);
  --v27-m-border: rgba(15, 23, 42, 0.11);
  --v27-m-border-strong: rgba(15, 23, 42, 0.18);
  --v27-m-border-glow: rgba(37, 99, 235, 0.28);
  --v27-m-text: #0f172a;
  --v27-m-muted: #475569;
  --v27-m-accent: #2563eb;
  --v27-m-accent-pastel: #1d4ed8;
  --v27-m-accent-soft: rgba(37, 99, 235, 0.12);
  --v27-m-accent-text: #ffffff;
  --v27-m-accent-grad: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  --v27-m-ok: #059669;
  --v27-m-ok-soft: rgba(16, 185, 129, 0.14);
  --v27-m-warn: #d97706;
  --v27-m-danger: #dc2626;
  --v27-m-danger-soft: rgba(220, 38, 38, 0.12);
  --v27-m-shadow: 0 20px 44px rgba(15, 23, 42, 0.18);
  --v27-m-handle: rgba(15, 23, 42, 0.2);
}

[data-theme="claude"],
[data-theme="claude-warm"] {
  --v27-m-bg: #fdfbf7;
  --v27-m-field: #f2ede3;
  --v27-m-pill: rgba(40, 35, 28, 0.055);
  --v27-m-pill-hover: rgba(40, 35, 28, 0.11);
  --v27-m-overlay: rgba(43, 38, 32, 0.4);
  --v27-m-border: rgba(40, 35, 28, 0.12);
  --v27-m-border-strong: rgba(40, 35, 28, 0.19);
  --v27-m-border-glow: rgba(201, 100, 66, 0.3);
  --v27-m-text: #2b2620;
  --v27-m-muted: #5c5349;
  --v27-m-accent: #c96442;
  --v27-m-accent-pastel: #b55434;
  --v27-m-accent-soft: rgba(201, 100, 66, 0.12);
  --v27-m-accent-text: #ffffff;
  --v27-m-accent-grad: linear-gradient(135deg, #d47452 0%, #c96442 100%);
  --v27-m-ok: #15803d;
  --v27-m-ok-soft: rgba(22, 163, 74, 0.12);
  --v27-m-warn: #b45309;
  --v27-m-danger: #b91c1c;
  --v27-m-danger-soft: rgba(220, 38, 38, 0.11);
  --v27-m-shadow: 0 20px 44px rgba(43, 38, 32, 0.18);
  --v27-m-handle: rgba(43, 38, 32, 0.22);
}

/* Sembunyikan pill token & link Ringkas Konteks lama di bawah composer
   (tetap ada di DOM agar handler asli app.js tetap bisa dipanggil oleh menu A1) */
#ctx-meter,
.ctx-meter,
#btn-open-summary,
#btn-summary-open,
[data-open-modal="modal-summary"],
.v27-moved-to-menu {
  display: none !important;
}

@keyframes v27-spin {
  to { transform: rotate(360deg); }
}

.v27-spin {
  animation: v27-spin 0.85s linear infinite;
}

.v27-empty-hidden {
  display: none !important;
}

/* Item A1 di dropdown judul topbar */
#tb2-title-pop .tb2-pop-item[data-tb2-act="summary"] svg {
  color: var(--v27-m-accent);
}

#modal-summary.v27-modal-b2-host {
  background: var(--v27-m-overlay) !important;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  padding: 20px;
}

#modal-summary .v27-b2-card {
  width: 100% !important;
  max-width: 560px !important;
  background: var(--v27-m-bg) !important;
  border: 1px solid var(--v27-m-border-strong) !important;
  border-radius: 16px !important;
  box-shadow: var(--v27-m-shadow) !important;
  color: var(--v27-m-text) !important;
  display: flex !important;
  flex-direction: column !important;
  overflow: hidden;
  padding: 0 !important;
  gap: 0 !important;
}

.v27-sheet-handle {
  display: none;
  width: 38px;
  height: 4px;
  border-radius: 99px;
  background: var(--v27-m-handle);
  margin: 9px auto 2px;
  flex-shrink: 0;
}

#modal-summary .v27-b2-head {
  padding: 14px 18px !important;
  display: flex !important;
  align-items: center !important;
  justify-content: space-between !important;
  gap: 10px;
  border-bottom: 1px solid var(--v27-m-border) !important;
  margin: 0 !important;
  flex-shrink: 0;
}

#modal-summary .v27-b2-head h3 {
  margin: 0 !important;
  font-size: 0.96rem !important;
  font-weight: 700 !important;
  color: var(--v27-m-text) !important;
}

#modal-summary .v27-b2-head [data-close-modal="modal-summary"] {
  width: 30px;
  height: 30px;
  padding: 0;
  border-radius: 8px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--v27-m-muted);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  cursor: pointer;
  transition: background 0.14s ease, color 0.14s ease;
}

#modal-summary .v27-b2-head [data-close-modal="modal-summary"]:hover {
  background: var(--v27-m-pill-hover);
  color: var(--v27-m-text);
}

.v27-b2-head-left {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.v27-b2-chip {
  padding: 2px 7px;
  border-radius: 6px;
  font-size: 0.66rem;
  font-weight: 700;
  letter-spacing: 0.03em;
  background: var(--v27-m-accent-soft);
  border: 1px solid var(--v27-m-border-glow);
  color: var(--v27-m-accent-pastel);
  flex-shrink: 0;
}

.v27-b2-body {
  padding: 14px 18px 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-height: 0;
  overflow-y: auto;
}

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
   evknz AI v2.7.3 — Enhancement Non-Destruktif (A1 + B2 + C3 Revisi)
   ===================================================================== */
(function () {
  "use strict";
  if (window.__EVKNZ_V27_LOADED__) return;
  window.__EVKNZ_V27_LOADED__ = true;

  // Sesuaikan batas skala visual token (ubah ke 128000 bila perlu)
  const CTX_BUDGET = 32000;

  const ICONS = {
    squarePen: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.375 2.625a2.121 2.121 0 1 1 3 3L12 15l-4 1 1-4Z"/></svg>',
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

  const TOK_PILL_RE = /^~?\s*\d[\d.,]*\s*k?(?:\s*\/\s*[\d.,]+\s*k?)?\s*tok(?:en)?$/i;
  const SUMMARY_LINK_RE = /^ringkas\s+(?:konteks|&\s*lanjutkan)$/i;
  const EXCLUDE_ZONE_SEL = "#modal-summary, .modal-backdrop, #tb2-title-pop, #messages, #messages-inner, aside.sidebar, header.topbar";

  let refreshSummaryTelemetry = () => {};
  let toastTimer = null;
  let savedSummaryTrigger = null;
  let savedTokenEl = null;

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
     0. SEMBUNYIKAN PILL "~5.032 tok" & TOMBOL "Ringkas Konteks" LAMA
        (disimpan referensinya agar menu A1 tetap memanggil handler asli)
     ------------------------------------------------------------------- */
  function hideMovedSummaryHooks() {
    document.querySelectorAll('#ctx-meter, .ctx-meter, #btn-open-summary, #btn-summary-open, [data-open-modal="modal-summary"]').forEach((el) => {
      if (el.closest(EXCLUDE_ZONE_SEL)) return;
      el.classList.add("v27-moved-to-menu");
      el.setAttribute("aria-hidden", "true");
      const text = stripLeadingGlyph(el.textContent || "");
      if (SUMMARY_LINK_RE.test(text) || el.id === "btn-open-summary" || el.id === "btn-summary-open" || el.getAttribute("data-open-modal") === "modal-summary") {
        savedSummaryTrigger = el;
      } else if (TOK_PILL_RE.test(text) || el.id === "ctx-meter") {
        savedTokenEl = el;
      }
    });

    const scopeRoot = document.querySelector("main, .chat-main, .composer-wrap, #app-shell") || document.body;
    scopeRoot.querySelectorAll("button, a, span, div").forEach((el) => {
      if (el.closest(EXCLUDE_ZONE_SEL)) return;
      if (el.children.length > 2) return;
      const raw = (el.textContent || "").replace(/\s+/g, " ").trim();
      if (!raw || raw.length > 32) return;
      const text = stripLeadingGlyph(raw);
      const isTok = TOK_PILL_RE.test(text);
      const isSum = SUMMARY_LINK_RE.test(text);
      if (!isTok && !isSum) return;

      let target = el;
      const btnParent = el.closest("button, a");
      if (btnParent && !btnParent.closest(EXCLUDE_ZONE_SEL)) {
        const parentText = stripLeadingGlyph((btnParent.textContent || "").replace(/\s+/g, " ").trim());
        if (TOK_PILL_RE.test(parentText) || SUMMARY_LINK_RE.test(parentText)) {
          target = btnParent;
        }
      }

      target.classList.add("v27-moved-to-menu");
      target.setAttribute("aria-hidden", "true");
      if (isSum && !savedSummaryTrigger) savedSummaryTrigger = target;
      if (isTok && !savedTokenEl) savedTokenEl = target;
    });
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
    hideMovedSummaryHooks();
    const nativeTrigger =
      savedSummaryTrigger ||
      document.querySelector('#btn-open-summary, #btn-summary-open, [data-open-modal="modal-summary"]') ||
      savedTokenEl ||
      document.querySelector("#ctx-meter, .ctx-meter");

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
     3. MODAL RINGKAS & LANJUTKAN OPSI B2
     ------------------------------------------------------------------- */
  function readLiveTokenHint() {
    const el = savedTokenEl || document.querySelector("#ctx-meter, .ctx-meter");
    if (!el) return 0;
    const raw = (el.textContent || "").trim();
    const m = raw.match(/(\d[\d.,]*)\s*(k)?\s*tok/i);
    if (!m) return 0;
    if (m[2]) {
      const n = parseFloat(m[1].replace(",", "."));
      return Number.isFinite(n) ? Math.round(n * 1000) : 0;
    }
    return parseLocaleNumber(m[1]);
  }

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
      const liveHint = readLiveTokenHint();
      const attTok = est.attTok;
      const msgTok = liveHint > 0 ? Math.max(0, liveHint - attTok - sumTok) : est.msgTok;
      const total = liveHint > 0 ? liveHint : msgTok + attTok + sumTok;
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
    hideMovedSummaryHooks();
    enhanceSidebarC3();
    enhanceTopbarA1();
    enhanceSummaryModalB2();

    // Ulangi ringan jika app.js merender ulang footer composer sesudah load
    setTimeout(hideMovedSummaryHooks, 400);
    setTimeout(hideMovedSummaryHooks, 1200);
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
        print("[INFO] Semua file v2.7.3 sudah mutakhir.")
        return

    backup_dir = create_backup(base_dir, [index_path, sb_css, modal_css, enh_js])
    print(f"[BACKUP] Tersimpan di     : {backup_dir}")
    for target_path, content in desired.items():
        target_path.write_text(content, encoding="utf-8")
    print("[SUKSES] Patch v2.7.3 diterapkan.")


<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 139 dari 151
FILE-INI          : part_139_dari_151.md
KATA-GLOBAL       : #592,401 s.d. #596,999 dari 650,101 kata
SHA256-ISI        : 1035f2c66419
ID-KELUAR         : [BATAS-139]  --> cocokkan dengan ID-MASUK di awal part_140_dari_151.md
BERLANJUT-KE      : part_140_dari_151.md (dimulai di kata global #597,000)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... Tersimpan di : {backup_dir}") for target_path, content in desired.items(): target_path.write_text(content, encoding="utf-8") print("[SUKSES] Patch v2.7.3 diterapkan.")"
AWAL-BAGIAN-BARU  : "def main() -> None: parser = argparse.ArgumentParser(description="Patch UI evknz AI v2.7.3") parser.add_argument("--dry-run", action="store_true") parser.add_argument("--rollback", action="store_true") ..."
=============================================================== -->
