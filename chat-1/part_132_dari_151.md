<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 132 dari 151
FILE-INI          : part_132_dari_151.md
KATA-GLOBAL       : #560,233 s.d. #564,822 dari 650,101 kata (4,590 kata)
SHA256-ISI        : 54983e67dc4b
ID-MASUK          : [BATAS-131]  <-- cocokkan dengan ID-KELUAR di akhir part_131_dari_151.md
TERSAMBUNG-DARI   : part_131_dari_151.md (berakhir di kata global #560,232)
AKHIR-BAGIAN-LALU : "... backdrop gelap, tombol ✕, pencarian instan, dan tanda centang aktif ✓ tanpa lingkaran radio bawaan."
AWAL-BAGIAN-INI   : "Pengelompokan & nama rapi: model otomatis dikelompokkan (Rekomendasi, Google Gemini, OpenCode, dll.), prefix gemini/ / ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Pengelompokan & nama rapi: model otomatis dikelompokkan (Rekomendasi, Google Gemini, OpenCode, dll.), prefix gemini/ / oc/ dirapikan menjadi judul bersih seperti Gemini 3.1 Flash Lite dengan ID asli di subteks kecil + badge COMBO / GRATIS / PREVIEW, sementara daftar persona dibersihkan dari prefix Persona: dan dilengkapi tombol + Buat Persona Kustom langsung di bagian bawah menu.

Tata letak kolom chat & ikon seragam:

Desktop: satu baris bersih — [📎] [/] [Persona ⌄] [+] di kiri, dan [Chat Cepat | Agent] + [Model ⌄] + tombol kirim bulat ↑ di kanan.

Mobile: dua baris seimbang — baris atas berisi [Chat Cepat | Agent] + [Model ⌄] sejajar penuh, baris bawah berisi [📎] [/] [Persona ⌄] di kiri dan tombol kirim ↑ di kanan (tombol + pindah ke dalam sheet Persona agar tidak sempit), disertai ikon SVG seragam pengganti emoji 📎, /, dan +.

Sinkronisasi penuh: tetap memakai elemen <select> asli di belakang layar (tersembunyi) sehingga mode Compare (2 model), mode Agent, pembuatan persona baru, maupun tombol Stop saat streaming tetap berjalan normal.

Langkah Pemasangan Patch v2.5
Buat composer.css + composer.js, perbarui index.html, dan bump ?v=2.5
Skrip ini otomatis membuat cadangan di _backups/v2.5-<timestamp>/, bekerja baik jika kamu saat ini masih di v2.3 maupun sudah di v2.4, dan memvalidasi tiap bagian index.html sebelum menyimpan:

Bash
cd /home/evankece325/homelab/ai-stack
python3 - <<'PY'
import re, shutil, time
from pathlib import Path

bak_dir = Path("_backups") / f"v2.5-{time.strftime('%Y%m%d%H%M%S')}"
bak_dir.mkdir(parents=True, exist_ok=True)
def backup(p: Path):
    if p.is_file():
        shutil.copy2(p, bak_dir / p.name)

# 1) composer.css — Styling composer modern (desktop + mobile) & Claude-style picker
css_p = Path("custom-chat/static/css/composer.css")
composer_css = r"""/* === MODERN COMPOSER & PICKER v2.5 (Claude-style, Theme-aware) === */
.ev-sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

.ev-native-select {
  display: none !important;
}

/* Composer wrapper & card */
.composer-area {
  padding: 8px 18px 14px;
  flex-shrink: 0;
}
.composer-box {
  max-width: 820px;
  margin: 0 auto;
  border-radius: 24px;
  padding: 13px 14px 10px;
  background: var(--surface-strong);
  border: 1px solid var(--border);
  box-shadow: 0 8px 28px rgba(0, 0, 0, 0.16);
  transition: border-color 0.18s ease, box-shadow 0.18s ease;
}
.composer-box:focus-within {
  border-color: var(--border-glow);
  box-shadow: 0 10px 34px rgba(0, 0, 0, 0.22), 0 0 0 3px var(--accent-soft);
}

.composer-input {
  width: 100%;
  box-sizing: border-box;
  border: none;
  background: transparent;
  color: var(--text);
  resize: none;
  outline: none;
  font-size: 0.96rem;
  line-height: 1.5;
  min-height: 40px;
  max-height: 200px;
  padding: 2px 6px 4px;
}
.composer-input::placeholder {
  color: var(--text-muted);
  opacity: 0.8;
}

/* Toolbar — Desktop single clean row */
.composer-bar {
  margin-top: 8px;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
  justify-content: flex-start;
}
.composer-bar::before,
.composer-bar::after {
  content: none !important;
  display: none !important;
}
.composer-left,
.composer-right {
  display: contents !important;
}

/* Order on Desktop: [📎] [/] [Persona ⌄] [+]  ···  [Chat Cepat|Agent] [Model ⌄] [vs] [Model2 ⌄] [↑] */
#btn-upload { order: 1; }
#btn-slash { order: 2; }
#ev-trigger-persona-select { order: 3; }
#btn-manage-persona { order: 4; }
.composer-bar .mode-pill { order: 5; margin-left: auto; }
#ev-trigger-model-select { order: 6; }
#compare-label-vs { order: 7; align-self: center; font-size: 0.72rem; color: var(--text-muted); padding: 0 1px; }
#ev-trigger-model-select-2 { order: 8; }
#btn-send { order: 9; }

/* Flat modern action icon buttons */
#btn-upload,
#btn-slash,
#btn-manage-persona {
  width: 32px !important;
  height: 32px !important;
  padding: 0 !important;
  border-radius: 10px !important;
  border: 1px solid transparent !important;
  background: transparent !important;
  color: var(--text-muted) !important;
  display: inline-flex !important;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  cursor: pointer;
  transition: background 0.14s ease, color 0.14s ease, border-color 0.14s ease;
}
#btn-manage-persona {
  width: 28px !important;
  height: 28px !important;
  border-radius: 8px !important;
}
#btn-upload:hover,
#btn-slash:hover,
#btn-manage-persona:hover {
  background: var(--surface-hover) !important;
  color: var(--text) !important;
  border-color: var(--border) !important;
}
#btn-upload svg,
#btn-slash svg,
#btn-manage-persona svg {
  display: block;
  pointer-events: none;
}

/* Refined Mode Segmented Pill */
.composer-bar .mode-pill {
  display: inline-flex;
  align-items: center;
  padding: 3px;
  gap: 2px;
  border-radius: 999px;
  border: 1px solid var(--border);
  background: var(--surface-hover);
  flex: 0 0 auto;
}
.composer-bar .mode-btn {
  border: none;
  background: transparent;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  line-height: 1.25;
  color: var(--text-muted);
  white-space: nowrap;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease, box-shadow 0.15s ease;
}
.composer-bar .mode-btn.active {
  background: var(--surface-strong);
  color: var(--accent);
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.18);
}

/* Claude-style Ghost Trigger Pill (Model & Persona) */
.ev-picker-trigger {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 32px;
  max-width: 210px;
  min-width: 0;
  padding: 0 9px 0 10px;
  border-radius: 10px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--text);
  font-size: 0.8rem;
  font-weight: 500;
  font-family: inherit;
  line-height: 1;
  cursor: pointer;
  transition: background 0.14s ease, border-color 0.14s ease, color 0.14s ease;
  flex: 0 1 auto;
}
.ev-picker-trigger:hover,
.ev-picker-trigger.is-open {
  background: var(--surface-hover);
  border-color: var(--border);
}
.ev-picker-trigger.is-model {
  background: var(--surface-hover);
  border-color: var(--border);
  border-radius: 999px;
  padding: 0 10px 0 9px;
}
.ev-picker-trigger.is-model:hover,
.ev-picker-trigger.is-model.is-open {
  border-color: var(--border-glow);
  background: var(--accent-soft);
}
.ev-picker-trigger.is-persona {
  color: var(--text-muted);
  max-width: 165px;
}
.ev-picker-trigger.is-persona:hover,
.ev-picker-trigger.is-persona.is-open {
  color: var(--text);
}
.ev-picker-trigger .ev-trig-ico {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: var(--accent);
  flex-shrink: 0;
  opacity: 0.92;
}
.ev-picker-trigger.is-persona .ev-trig-ico {
  color: var(--text-muted);
}
.ev-picker-trigger .ev-trig-label {
  flex: 1 1 auto;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  text-align: left;
}
.ev-picker-trigger .ev-trig-chev {
  display: inline-flex;
  align-items: center;
  color: var(--text-muted);
  flex-shrink: 0;
  transition: transform 0.18s ease;
}
.ev-picker-trigger.is-open .ev-trig-chev {
  transform: rotate(180deg);
}

/* Sleek Send Button (Claude-style rounded ↑ / ■) */
#btn-send {
  width: 34px !important;
  height: 34px !important;
  min-width: 34px !important;
  padding: 0 !important;
  border-radius: 12px !important;
  border: none !important;
  background: var(--accent-grad) !important;
  color: var(--accent-text) !important;
  display: inline-flex !important;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  cursor: pointer;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
  transition: transform 0.12s ease, opacity 0.15s ease, filter 0.15s ease;
}
#btn-send:hover {
  filter: brightness(1.06);
  transform: translateY(-1px);
}
#btn-send:active {
  transform: scale(0.95);
}
#btn-send:disabled {
  opacity: 0.45;
  cursor: not-allowed;
  transform: none;
}
#btn-send.is-stop {
  background: var(--danger) !important;
  color: #fff !important;
}
#btn-send svg {
  display: block;
  pointer-events: none;
}

/* Hint bar underneath composer */
.composer-hint {
  max-width: 820px;
  margin: 7px auto 0;
  padding: 0 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  font-size: 0.72rem;
  color: var(--text-muted);
}
.composer-hint .msg-action-btn {
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 0.72rem;
}

/* === PORTAL PICKER (Desktop Popover & Mobile Bottom Sheet) === */
.ev-picker-backdrop {
  position: fixed;
  inset: 0;
  z-index: 55;
  background: rgba(6, 5, 14, 0.42);
  backdrop-filter: blur(2px);
  -webkit-backdrop-filter: blur(2px);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.18s ease;
}
.ev-picker-backdrop.is-open {
  opacity: 1;
  pointer-events: auto;
}
.ev-picker-backdrop.is-desktop {
  background: transparent;
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
}

.ev-picker-panel {
  position: fixed;
  z-index: 56;
  display: flex;
  flex-direction: column;
  background: var(--surface-strong);
  color: var(--text);
  border: 1px solid var(--border-glow);
  box-shadow: 0 18px 50px rgba(0, 0, 0, 0.42);
  backdrop-filter: blur(24px) saturate(135%);
  -webkit-backdrop-filter: blur(24px) saturate(135%);
  overflow: hidden;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.16s ease, transform 0.2s cubic-bezier(0.22, 1, 0.36, 1);
}
.ev-picker-panel.is-popover {
  width: 332px;
  max-width: calc(100vw - 24px);
  border-radius: 16px;
  transform: translateY(6px) scale(0.98);
  transform-origin: bottom center;
}
.ev-picker-panel.is-popover.is-persona {
  width: 276px;
}
.ev-picker-panel.is-popover.is-open {
  opacity: 1;
  pointer-events: auto;
  transform: translateY(0) scale(1);
}

.ev-picker-panel.is-sheet {
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  max-height: min(76dvh, 560px);
  border-radius: 22px 22px 0 0;
  border-left: none;
  border-right: none;
  border-bottom: none;
  padding-bottom: env(safe-area-inset-bottom, 0px);
  transform: translateY(100%);
}
.ev-picker-panel.is-sheet.is-open {
  opacity: 1;
  pointer-events: auto;
  transform: translateY(0);
}

.ev-picker-handle {
  display: none;
  width: 38px;
  height: 4px;
  border-radius: 99px;
  background: var(--text-muted);
  opacity: 0.35;
  margin: 9px auto 2px;
  flex-shrink: 0;
}
.ev-picker-panel.is-sheet .ev-picker-handle {
  display: block;
}

.ev-picker-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 11px 14px 8px;
  flex-shrink: 0;
}
.ev-picker-title {
  font-size: 0.86rem;
  font-weight: 650;
  color: var(--text);
  letter-spacing: -0.01em;
}
.ev-picker-close {
  width: 28px;
  height: 28px;
  border-radius: 999px;
  border: 1px solid var(--border);
  background: var(--surface-hover);
  color: var(--text-muted);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  padding: 0;
  transition: color 0.14s, background 0.14s;
}
.ev-picker-close:hover {
  color: var(--text);
  background: var(--surface);
}
.ev-picker-panel.is-popover .ev-picker-close {
  width: 24px;
  height: 24px;
  border-color: transparent;
  background: transparent;
}

.ev-picker-search-wrap {
  padding: 0 12px 9px;
  flex-shrink: 0;
  position: relative;
}
.ev-picker-search-wrap.hidden {
  display: none;
}
.ev-picker-search-ico {
  position: absolute;
  left: 22px;
  top: 50%;
  transform: translateY(-72%);
  color: var(--text-muted);
  display: inline-flex;
  pointer-events: none;
}
.ev-picker-search {
  width: 100%;
  box-sizing: border-box;
  height: 36px;
  padding: 0 12px 0 34px;
  border-radius: 11px;
  border: 1px solid var(--border);
  background: var(--surface-hover);
  color: var(--text);
  font-size: 0.84rem;
  font-family: inherit;
  outline: none;
  transition: border-color 0.14s ease, box-shadow 0.14s ease;
}
.ev-picker-search:focus {
  border-color: var(--border-glow);
  box-shadow: 0 0 0 2px var(--accent-soft);
}

.ev-picker-list {
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  overscroll-behavior: contain;
  padding: 2px 8px 10px;
  -webkit-overflow-scrolling: touch;
}
.ev-picker-group-label {
  padding: 9px 10px 4px;
  font-size: 0.67rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--text-muted);
  opacity: 0.8;
}
.ev-picker-group-label:first-child {
  padding-top: 3px;
}

.ev-picker-item {
  width: 100%;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 9px 10px;
  margin-bottom: 2px;
  border-radius: 11px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--text);
  text-align: left;
  font-family: inherit;
  cursor: pointer;
  transition: background 0.12s ease, border-color 0.12s ease;
}
.ev-picker-item:hover,
.ev-picker-item.is-focused {
  background: var(--surface-hover);
}
.ev-picker-item.is-selected {
  background: var(--accent-soft);
  border-color: var(--border-glow);
}
.ev-picker-item-main {
  flex: 1 1 auto;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.ev-picker-item-top {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}
.ev-picker-item-title {
  font-size: 0.85rem;
  font-weight: 600;
  line-height: 1.25;
  color: var(--text);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.ev-picker-item-sub {
  font-size: 0.72rem;
  line-height: 1.25;
  color: var(--text-muted);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}
.ev-picker-item-sub.is-desc {
  font-family: inherit;
}
.ev-picker-badge {
  flex: 0 0 auto;
  padding: 1px 6px;
  border-radius: 999px;
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text-muted);
}
.ev-picker-badge.is-combo {
  border-color: var(--border-glow);
  color: var(--accent);
  background: var(--accent-soft);
}
.ev-picker-badge.is-free {
  border-color: rgba(34, 197, 94, 0.35);
  color: var(--ok);
  background: rgba(34, 197, 94, 0.1);
}
.ev-picker-badge.is-auto {
  border-color: var(--border-glow);
  color: var(--accent);
}
.ev-picker-check {
  flex: 0 0 auto;
  width: 20px;
  height: 20px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: var(--accent);
  opacity: 0;
  transition: opacity 0.12s ease;
}
.ev-picker-item.is-selected .ev-picker-check {
  opacity: 1;
}
.ev-picker-empty {
  padding: 22px 12px;
  text-align: center;
  font-size: 0.82rem;
  color: var(--text-muted);
}

.ev-picker-foot {
  padding: 8px 10px 10px;
  border-top: 1px solid var(--border);
  flex-shrink: 0;
}
.ev-picker-foot.hidden {
  display: none;
}
.ev-picker-foot-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  height: 38px;
  border-radius: 11px;
  border: 1px dashed var(--border-glow);
  background: var(--surface-hover);
  color: var(--accent);
  font-size: 0.82rem;
  font-weight: 600;
  font-family: inherit;
  cursor: pointer;
  transition: background 0.14s ease, border-color 0.14s ease;
}
.ev-picker-foot-btn:hover {
  background: var(--accent-soft);
}

/* === MOBILE COMPOSER 2-ROW BALANCED LAYOUT (<= 640px) === */
@media (max-width: 640px) {
  .composer-area {
    padding: 6px 10px calc(10px + env(safe-area-inset-bottom, 0px));
  }
  .composer-box {
    border-radius: 22px;
    padding: 10px 11px 9px;
  }
  .composer-input {
    font-size: 16px;
    line-height: 1.42;
    min-height: 36px;
    max-height: 140px;
    padding: 2px 4px 2px;
  }
  .composer-bar {
    margin-top: 8px;
    column-gap: 6px;
    row-gap: 0;
    align-items: center;
  }
  /* Baris pemisah bersih antara baris 1 (mode+model) & baris 2 (aksi+persona+kirim) */
  .composer-bar::after {
    content: "" !important;
    display: block !important;
    flex: 0 0 100%;
    width: 100%;
    height: 7px;
    order: 4;
  }

  /* Row 1: [Chat Cepat | Agent]  [✦ combo-cepat ⌄] */
  .composer-bar .mode-pill {
    order: 1;
    margin-left: 0;
    padding: 2px;
    flex: 0 0 auto;
  }
  .composer-bar .mode-btn {
    padding: 5px 9px;
    font-size: 0.72rem;
  }
  #ev-trigger-model-select {
    order: 2;
    flex: 1 1 0;
    max-width: none;
    height: 32px;
    font-size: 0.76rem;
  }
  #compare-label-vs {
    order: 3;
    flex: 0 0 auto;
    font-size: 0.68rem;
  }
  #ev-trigger-model-select-2 {
    order: 3;
    flex: 1 1 42%;
    max-width: none;
    height: 32px;
    margin-top: 6px;
    font-size: 0.75rem;
  }

  /* Row 2: [📎] [/] [Persona ⌄]     [↑] */
  #btn-upload { order: 5; width: 32px !important; height: 32px !important; }
  #btn-slash { order: 6; width: 32px !important; height: 32px !important; }
  #ev-trigger-persona-select {
    order: 7;
    flex: 0 1 auto;
    max-width: 158px;
    height: 32px;
    padding: 0 8px 0 8px;
    font-size: 0.76rem;
    border-color: var(--border);
    background: var(--surface);
    border-radius: 999px;
  }
  /* Disembunyikan di mobile karena sudah ada "+ Buat Persona Kustom" di dalam sheet Persona */
  #btn-manage-persona {
    display: none !important;
  }
  #btn-send {
    order: 9;
    margin-left: auto;
    width: 36px !important;
    height: 36px !important;
    min-width: 36px !important;
    border-radius: 999px !important;
  }

  .composer-hint {
    margin-top: 6px;
    gap: 8px;
    font-size: 0.7rem;
  }
  .composer-hint > span:first-child {
    display: none;
  }

  .ev-picker-item {
    padding: 11px 12px;
  }
  .ev-picker-item-title {
    font-size: 0.9rem;
  }
  .ev-picker-search {
    font-size: 16px;
    height: 40px;
  }
}
"""
backup(css_p)
css_p.write_text(composer_css, encoding="utf-8")
print("[OK] composer.css ditulis")

# 2) composer.js — Portal Claude-style picker + smart model/persona formatter + SVG send sync
js_p = Path("custom-chat/static/js/composer.js")
composer_js = r"""/* === MODERN COMPOSER & PICKER v2.5 (Claude-style) === */
(function () {
  "use strict";

  const TARGETS = [
    { id: "model-select", kind: "model", title: "Pilih Model" },
    { id: "model-select-2", kind: "model", title: "Pilih Model ke-2" },
    { id: "persona-select", kind: "persona", title: "Pilih Persona" },
  ];

  const PERSONA_HINTS = {
    "default": "Gaya seimbang & natural",
    "singkat & padat": "Jawaban langsung ke inti",
    "tutor koding": "Penjelasan bertahap & contoh kode",
    "debug linux & docker": "Fokus analisis log & troubleshooting",
    "rapikan laporan": "Bahasa formal & struktur rapi",
  };

  const ICONS = {
    sparkle: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9.937 15.5A2 2 0 0 0 8.5 14.063l-6.135-1.582a.5.5 0 0 1 0-.962L8.5 9.936A2 2 0 0 0 9.937 8.5l1.582-6.135a.5.5 0 0 1 .963 0L14.063 8.5A2 2 0 0 0 15.5 9.937l6.135 1.581a.5.5 0 0 1 0 .964L15.5 14.063a2 2 0 0 0-1.437 1.437l-1.582 6.135a.5.5 0 0 1-.963 0z"/></svg>',
    user: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M5 20a7 7 0 0 1 14 0"/></svg>',
    chev: '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="m6 9 6 6 6-6"/></svg>',
    search: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>',
    check: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>',
    close: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>',
    plus: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14"/><path d="M5 12h14"/></svg>',
    arrowUp: '<svg class="ev-send-svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M12 19V5"/><path d="m5 12 7-7 7 7"/></svg>',
    stop: '<svg class="ev-send-svg" width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><rect x="4" y="4" width="16" height="16" rx="3"/></svg>',
  };

  const mqMobile = window.matchMedia("(max-width: 640px)");

  function esc(s) {
    return String(s ?? "").replace(/[&<>"']/g, (c) => ({
      "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;",
    }[c]));
  }

  function formatModel(valRaw, labelRaw) {
    const val = (valRaw || "").trim();
    const lbl = (labelRaw || val).trim();
    if (!val || val === "auto") {
      return {
        title: "Auto (9Router)",
        shortTitle: "Auto",
        sub: "Routing otomatis via 9Router",
        isDesc: true,
        group: "Rekomendasi",
        badge: "AUTO",
        badgeCls: "is-auto",
        search: "auto 9router default routing otomatis",
      };
    }
    if (!val.includes("/")) {
      const low = val.toLowerCase();
      let sub = "Combo fallback 9Router";
      if (low.includes("cepat")) sub = "Respons cepat · auto-fallback";
      else if (low.includes("agent")) sub = "Optimal untuk Hermes Agent";
      return {
        title: lbl,
        shortTitle: lbl,
        sub,
        isDesc: true,
        group: "Rekomendasi",
        badge: "COMBO",
        badgeCls: "is-combo",
        search: `${lbl} ${val} ${sub} combo`.toLowerCase(),
      };
    }
    const idx = val.indexOf("/");
    const prov = val.slice(0, idx).toLowerCase();
    const slug = val.slice(idx + 1);
    const isFree = /-free$/i.test(slug);
    const isPreview = /-preview$/i.test(slug);
    const cleanSlug = slug.replace(/-(free|preview)$/i, "");
    const pretty = cleanSlug
      .split(/[-_]/)
      .filter(Boolean)
      .map((w) => {
        const lw = w.toLowerCase();
        if (lw === "deepseek") return "DeepSeek";
        if (lw === "subq") return "SubQ";
        if (lw === "mimo") return "MiMo";
        if (lw === "gpt") return "GPT";
        if (/^(vl|it|ai|xl|oss|fp8)$/i.test(lw)) return lw.toUpperCase();
        if (/^\d+(\.\d+)*b$/i.test(lw)) return lw.toUpperCase();
        if (/^v\d/i.test(lw) || /^\d/.test(lw)) return lw;
        return lw.charAt(0).toUpperCase() + lw.slice(1);
      })
      .join(" ");

    let group = prov.toUpperCase();
    if (prov === "gemini") group = "Google Gemini";
    else if (prov === "oc") group = "OpenCode";
    else if (prov === "mmf") group = "MiMo";
    else if (prov === "ds") group = "DeepSeek";
    else if (prov === "openai") group = "OpenAI";
    else if (prov === "anthropic") group = "Anthropic";

    const title = pretty || lbl;
    const badge = isFree ? "GRATIS" : (isPreview ? "PREVIEW" : "");
    const badgeCls = isFree ? "is-free" : "";
    return {
      title,
      shortTitle: title,
      sub: val,
      isDesc: false,
      group,
      badge,
      badgeCls,
      search: `${title} ${lbl} ${val} ${group} ${badge}`.toLowerCase(),
    };
  }

  function formatPersona(valRaw, labelRaw) {
    const raw = (labelRaw || "Default").trim();
    const title = raw.replace(/^persona:\s*/i, "").trim() || "Default";
    const hint = PERSONA_HINTS[title.toLowerCase()] || "";
    return {
      title,
      shortTitle: title,
      sub: hint,
      isDesc: true,
      group: "",
      badge: "",
      badgeCls: "",
      search: `${title} ${raw} ${hint} ${valRaw}`.toLowerCase(),
    };
  }

  let portal = null;
  let active = null; // { sel, trigger, cfg, focusedIdx, items }

  function ensurePortal() {
    if (portal) return portal;
    const backdrop = document.createElement("div");
    backdrop.className = "ev-picker-backdrop";
    backdrop.setAttribute("aria-hidden", "true");

    const panel = document.createElement("div");
    panel.className = "ev-picker-panel";
    panel.setAttribute("role", "listbox");
    panel.innerHTML = `
      <div class="ev-picker-handle" aria-hidden="true"></div>
      <div class="ev-picker-head">
        <span class="ev-picker-title"></span>
        <button type="button" class="ev-picker-close" aria-label="Tutup">${ICONS.close}</button>
      </div>
      <div class="ev-picker-search-wrap">
        <span class="ev-picker-search-ico">${ICONS.search}</span>
        <input type="search" class="ev-picker-search" placeholder="Cari model..." autocomplete="off" spellcheck="false">
      </div>
      <div class="ev-picker-list"></div>
      <div class="ev-picker-foot hidden">
        <button type="button" class="ev-picker-foot-btn">${ICONS.plus}<span>Buat Persona Kustom</span></button>
      </div>
    `;

    document.body.appendChild(backdrop);
    document.body.appendChild(panel);

    const titleEl = panel.querySelector(".ev-picker-title");
    const closeBtn = panel.querySelector(".ev-picker-close");
    const searchWrap = panel.querySelector(".ev-picker-search-wrap");
    const searchInput = panel.querySelector(".ev-picker-search");
    const listEl = panel.querySelector(".ev-picker-list");
    const footEl = panel.querySelector(".ev-picker-foot");
    const footBtn = panel.querySelector(".ev-picker-foot-btn");

    backdrop.addEventListener("click", closePicker);
    closeBtn.addEventListener("click", closePicker);
    searchInput.addEventListener("input", () => {
      if (active) renderList(searchInput.value);
    });
    searchInput.addEventListener("keydown", (e) => {
      if (!active) return;
      if (e.key === "ArrowDown") {
        e.preventDefault();
        moveFocus(1);
      } else if (e.key === "ArrowUp") {
        e.preventDefault();
        moveFocus(-1);
      } else if (e.key === "Enter") {
        e.preventDefault();
        const btns = listEl.querySelectorAll(".ev-picker-item");
        const target = btns[active.focusedIdx] || btns[0];
        if (target) target.click();
      }
    });
    footBtn.addEventListener("click", () => {
      closePicker();
      const manageBtn = document.getElementById("btn-manage-persona");
      if (manageBtn) manageBtn.click();
    });

    portal = { backdrop, panel, titleEl, searchWrap, searchInput, listEl, footEl };
    return portal;
  }

  function positionPopover() {
    if (!active || !portal || mqMobile.matches) return;
    const rect = active.trigger.getBoundingClientRect();
    const panel = portal.panel;
    const panelW = active.cfg.kind === "persona" ? 276 : 332;
    const actualW = Math.min(panelW, window.innerWidth - 24);
    panel.style.width = `${actualW}px`;

    const spaceAbove = Math.max(180, rect.top - 18);
    panel.style.maxHeight = `${Math.min(440, spaceAbove)}px`;
    panel.style.bottom = `${Math.max(12, window.innerHeight - rect.top + 8)}px`;
    panel.style.top = "auto";

    let left = active.cfg.kind === "persona" ? rect.left : rect.right - actualW;
    left = Math.max(12, Math.min(left, window.innerWidth - actualW - 12));
    panel.style.left = `${left}px`;
    panel.style.right = "auto";
  }

  function moveFocus(delta) {
    if (!active || !portal) return;
    const btns = Array.from(portal.listEl.querySelectorAll(".ev-picker-item"));
    if (!btns.length) return;
    let next = active.focusedIdx + delta;
    if (next < 0) next = btns.length - 1;
    if (next >= btns.length) next = 0;
    btns.forEach((b) => b.classList.remove("is-focused"));
    btns[next].classList.add("is-focused");
    btns[next].scrollIntoView({ block: "nearest" });
    active.focusedIdx = next;
  }

  function renderList(queryText) {
    if (!active || !portal) return;
    const { sel, cfg } = active;
    const q = (queryText || "").trim().toLowerCase();
    const currentVal = sel.value;
    const opts = Array.from(sel.options).map((o) => {
      const meta = cfg.kind === "model" ? formatModel(o.value, o.textContent) : formatPersona(o.value, o.textContent);
      return { value: o.value, disabled: o.disabled, meta };
    }).filter((x) => !q || x.meta.search.includes(q));

    if (!opts.length) {
      portal.listEl.innerHTML = `<div class="ev-picker-empty">Tidak ditemukan hasil untuk "${esc(queryText)}".</div>`;
      active.focusedIdx = -1;
      return;
    }

    const html = [];
    if (cfg.kind === "model") {
      const order = ["Rekomendasi", "Google Gemini", "OpenCode"];
      const groups = new Map();
      opts.forEach((item) => {
        const g = item.meta.group || "Lainnya";
        if (!groups.has(g)) groups.set(g, []);
        groups.get(g).push(item);
      });
      const sortedKeys = Array.from(groups.keys()).sort((a, b) => {
        const ia = order.indexOf(a);
        const ib = order.indexOf(b);
        if (ia !== -1 && ib !== -1) return ia - ib;
        if (ia !== -1) return -1;
        if (ib !== -1) return 1;
        return a.localeCompare(b);
      });
      sortedKeys.forEach((g) => {
        html.push(`<div class="ev-picker-group-label">${esc(g)}</div>`);
        groups.get(g).forEach((item) => html.push(renderItem(item, currentVal)));
      });
    } else {
      opts.forEach((item) => html.push(renderItem(item, currentVal)));
    }

    portal.listEl.innerHTML = html.join("");
    const btns = Array.from(portal.listEl.querySelectorAll(".ev-picker-item"));
    active.focusedIdx = btns.findIndex((b) => b.classList.contains("is-selected"));
    btns.forEach((btn) => {
      btn.addEventListener("click", () => {
        const val = btn.getAttribute("data-value");
        selectValue(sel, val);
        closePicker();
      });
    });
  }

  function renderItem(item, currentVal) {
    const selected = item.value === currentVal;
    const badge = item.meta.badge
      ? `<span class="ev-picker-badge ${item.meta.badgeCls}">${esc(item.meta.badge)}</span>`
      : "";
    const sub = item.meta.sub
      ? `<div class="ev-picker-item-sub ${item.meta.isDesc ? "is-desc" : ""}">${esc(item.meta.sub)}</div>`
      : "";
    return `
      <button type="button" role="option" aria-selected="${selected}" class="ev-picker-item${selected ? " is-selected" : ""}" data-value="${esc(item.value)}"${item.disabled ? " disabled" : ""}>
        <div class="ev-picker-item-main">
          <div class="ev-picker-item-top">
            <span class="ev-picker-item-title">${esc(item.meta.title)}</span>
            ${badge}
          </div>
          ${sub}
        </div>
        <span class="ev-picker-check" aria-hidden="true">${ICONS.check}</span>
      </button>
    `;
  }

  function selectValue(sel, val) {
    if (sel.value !== val) {
      sel.value = val;
      sel.dispatchEvent(new Event("change", { bubbles: true }));
    }
    if (typeof sel.__evSyncTrigger === "function") sel.__evSyncTrigger();
  }

  function openPicker(sel, trigger, cfg) {
    if (active && active.sel === sel) {
      closePicker();
      return;
    }
    closePicker();
    const p = ensurePortal();
    const isMobile = mqMobile.matches;

    active = { sel, trigger, cfg, focusedIdx: -1 };
    trigger.classList.add("is-open");
    trigger.setAttribute("aria-expanded", "true");

    p.titleEl.textContent = cfg.title;
    p.searchInput.value = "";
    const showSearch = cfg.kind === "model" || sel.options.length > 6;
    p.searchWrap.classList.toggle("hidden", !showSearch);
    p.searchInput.setAttribute("placeholder", cfg.kind === "model" ? "Cari model..." : "Cari persona...");
    p.footEl.classList.toggle("hidden", cfg.kind !== "persona");

    p.panel.classList.remove("is-sheet", "is-popover", "is-persona", "is-open");
    p.panel.classList.add(isMobile ? "is-sheet" : "is-popover");
    if (cfg.kind === "persona") p.panel.classList.add("is-persona");
    p.backdrop.classList.toggle("is-desktop", !isMobile);

    if (isMobile) {
      p.panel.style.left = "";
      p.panel.style.right = "";
      p.panel.style.top = "";
      p.panel.style.bottom = "";
      p.panel.style.width = "";
      p.panel.style.maxHeight = "";
    } else {
      positionPopover();
    }

    renderList("");
    requestAnimationFrame(() => {
      if (!active || active.sel !== sel) return;
      p.backdrop.classList.add("is-open");
      p.panel.classList.add("is-open");
      const selItem = p.listEl.querySelector(".ev-picker-item.is-selected");
      if (selItem) selItem.scrollIntoView({ block: "nearest" });
      if (!isMobile && showSearch) p.searchInput.focus({ preventScroll: true });
    });
  }

  function closePicker() {
    if (!portal) return;
    portal.backdrop.classList.remove("is-open");
    portal.panel.classList.remove("is-open");
    if (active && active.trigger) {
      active.trigger.classList.remove("is-open");
      active.trigger.setAttribute("aria-expanded", "false");
    }
    active = null;
  }

  function enhanceSelect(cfg) {
    const sel = document.getElementById(cfg.id);
    if (!sel || document.getElementById(`ev-trigger-${cfg.id}`)) return;

    sel.classList.add("ev-native-select");

    const trigger = document.createElement("button");
    trigger.type = "button";
    trigger.id = `ev-trigger-${cfg.id}`;
    trigger.className = `ev-picker-trigger ${cfg.kind === "model" ? "is-model" : "is-persona"}`;
    trigger.setAttribute("aria-haspopup", "listbox");
    trigger.setAttribute("aria-expanded", "false");
    trigger.innerHTML = `
      <span class="ev-trig-ico" aria-hidden="true">${cfg.kind === "model" ? ICONS.sparkle : ICONS.user}</span>
      <span class="ev-trig-label"></span>
      <span class="ev-trig-chev" aria-hidden="true">${ICONS.chev}</span>
    `;
    sel.insertAdjacentElement("afterend", trigger);

    const labelEl = trigger.querySelector(".ev-trig-label");
    const sync = () => {
      const opt = sel.options[sel.selectedIndex] ||
        Array.from(sel.options).find((o) => o.value === sel.value) ||
        sel.options[0];
      const val = opt ? opt.value : "";
      const text = opt ? opt.textContent : (cfg.kind === "model" ? "Auto" : "Default");
      const meta = cfg.kind === "model" ? formatModel(val, text) : formatPersona(val, text);
      labelEl.textContent = meta.shortTitle;
      trigger.title = cfg.kind === "model" ? `Model: ${val || text}` : `Persona: ${meta.title}`;
      trigger.classList.toggle("hidden", sel.classList.contains("hidden") || sel.hidden);
      trigger.disabled = sel.disabled;
      if (active && active.sel === sel) renderList(portal ? portal.searchInput.value : "");
    };
    sel.__evSyncTrigger = sync;

    const valDesc = Object.getOwnPropertyDescriptor(HTMLSelectElement.prototype, "value");
    if (valDesc && valDesc.get && valDesc.set && !sel.__evValHooked) {
      sel.__evValHooked = true;
      Object.defineProperty(sel, "value", {
        configurable: true,
        get() { return valDesc.get.call(this); },
        set(v) {
          valDesc.set.call(this, v);
          sync();
        },
      });
    }
    const idxDesc = Object.getOwnPropertyDescriptor(HTMLSelectElement.prototype, "selectedIndex");
    if (idxDesc && idxDesc.get && idxDesc.set && !sel.__evIdxHooked) {
      sel.__evIdxHooked = true;
      Object.defineProperty(sel, "selectedIndex", {
        configurable: true,
        get() { return idxDesc.get.call(this); },
        set(v) {
          idxDesc.set.call(this, v);
          sync();
        },
      });
    }

    sel.addEventListener("change", sync);
    trigger.addEventListener("click", (e) => {
      e.preventDefault();
      e.stopPropagation();
      openPicker(sel, trigger, cfg);
    });

    const mo = new MutationObserver(sync);
    mo.observe(sel, {
      childList: true,
      subtree: true,
      characterData: true,
      attributes: true,
      attributeFilter: ["class", "disabled", "selected", "hidden"],
    });

    sync();
  }

  function enhanceSendButton() {
    const btn = document.getElementById("btn-send");
    if (!btn || btn.__evSendHooked) return;
    btn.__evSendHooked = true;

    let busy = false;
    const apply = () => {
      if (busy) return;
      const sr = btn.querySelector(".ev-sr-only");
      const raw = (sr ? sr.textContent : btn.textContent || "").trim();
      const isStop = /stop|henti|batal|■|⏹/i.test(raw);
      const wantedState = isStop ? "stop" : "send";
      if (btn.dataset.evSendState === wantedState && btn.querySelector("svg.ev-send-svg")) return;

      busy = true;
      btn.dataset.evSendState = wantedState;
      btn.classList.toggle("is-stop", isStop);
      btn.setAttribute("aria-label", isStop ? "Hentikan" : "Kirim pesan");
      btn.setAttribute("title", isStop ? "Hentikan respons" : "Kirim (Enter)");
      const labelTxt = raw || (isStop ? "Stop" : "Kirim ↑");
      btn.innerHTML = `${isStop ? ICONS.stop : ICONS.arrowUp}<span class="ev-sr-only">${esc(labelTxt)}</span>`;
      busy = false;
    };

    const mo = new MutationObserver(apply);
    mo.observe(btn, { childList: true, characterData: true, subtree: true });
    apply();
  }

  function init() {
    TARGETS.forEach(enhanceSelect);
    enhanceSendButton();

    document.addEventListener("keydown", (e) => {
      if (!active) return;
      if (e.key === "Escape") {
        e.preventDefault();
        e.stopPropagation();
        closePicker();
      } else if ((e.key === "ArrowDown" || e.key === "ArrowUp") && e.target !== (portal && portal.searchInput)) {
        e.preventDefault();
        moveFocus(e.key === "ArrowDown" ? 1 : -1);
      }
    }, true);

    let lastMobile = mqMobile.matches;
    window.addEventListener("resize", () => {
      if (!active) { lastMobile = mqMobile.matches; return; }
      if (mqMobile.matches !== lastMobile) {
        lastMobile = mqMobile.matches;
        closePicker();
      } else if (!mqMobile.matches) {
        positionPopover();
      }
    }, { passive: true });
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", init);
  } else {
    init();
  }
})();
"""
backup(js_p)
js_p.write_text(composer_js, encoding="utf-8")
print("[OK] composer.js ditulis")

# 3) index.html — include composer.css + composer.js, crisp SVG icons, bump ?v=2.5
html_p = Path("custom-chat/static/index.html")
html = html_p.read_text(encoding="utf-8")
html_orig = html

if "/static/css/composer.css" not in html:
    html, n = re.subn(
        r'(<link\s+rel="stylesheet"\s+href="/static/css/wave2\.css\?v=[^"]+">)',
        r'\1\n  <link rel="stylesheet" href="/static/css/composer.css?v=2.5">',
        html, count=1
    )
    assert n == 1, "Tag link wave2.css tidak ditemukan"
    print("[index.html] composer.css ditambahkan")

if "/static/js/composer.js" not in html:
    html, n = re.subn(
        r'(<script\s+defer\s+src="/static/js/app\.js\?v=[^"]+"></script>)',
        r'\1\n  <script defer src="/static/js/composer.js?v=2.5"></script>',
        html, count=1
    )
    assert n == 1, "Tag script app.js tidak ditemukan"
    print("[index.html] composer.js ditambahkan")

svgs = {
    "btn-upload": '<svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m21.44 11.05-9.19 9.19a6 6 0 0 1-8.49-8.49l8.57-8.57A4 4 0 1 1 18 8.84l-8.59 8.57a2 2 0 0 1-2.83-2.83l8.49-8.48"/></svg>',
    "btn-slash": '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="18" height="18" rx="4"/><path d="M9 17 15 7"/></svg>',
    "btn-manage-persona": '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 5v14"/><path d="M5 12h14"/></svg>',
}
for bid, svg in svgs.items():
    pat = re.compile(rf'(<button\s+id="{re.escape(bid)}"[^>]*>).*?(</button>)', re.S)
    html, n = pat.subn(rf'\1{svg}\2', html, count=1)
    assert n == 1, f"Tombol #{bid} tidak ditemukan di index.html"
print("[index.html] Ikon SVG composer diperbarui")

html, n_v = re.subn(r'\?v=2\.\d+(?=")', "?v=2.5", html)
print(f"[index.html] cache-bust bumped ({n_v} tag -> ?v=2.5)")

if html != html_orig:
    backup(html_p)
    html_p.write_text(html, encoding="utf-8")
    print("[OK] index.html tersimpan")
print(f"Backup tersimpan di: {bak_dir}")
PY
Verifikasi: Terminal mencetak [OK] composer.css ditulis, [OK] composer.js ditulis, dan [OK] index.html tersimpan tanpa error.

Validasi sintaks JS, rebuild custom-chat, dan cek aset v2.5

Bash
cd /home/evankece325/homelab/ai-stack
command -v node >/dev/null && node --check custom-chat/static/js/composer.js && echo "JS syntax: OK" || true
docker compose up -d --build --no-deps custom-chat

READY=0
for i in $(seq 1 15); do
  if curl -fsS -o /dev/null --max-time 3 "http://127.0.0.1:3000/"; then
    echo "Port 3000 siap di percobaan ke-$i"
    READY=1
    break
  fi
  sleep 2
done

if [ "$READY" -eq 1 ]; then
  curl -fsS "http://127.0.0.1:3000/" | grep -q "composer.js?v=2.5" && echo "HTML v2.5: OK" || echo "HTML v2.5: GAGAL"
  curl -fsS "http://127.0.0.1:3000/static/css/composer.css?v=2.5" | grep -q "MODERN COMPOSER" && echo "CSS v2.5: OK" || echo "CSS v2.5: GAGAL"
  curl -fsS "http://127.0.0.1:3000/static/js/composer.js?v=2.5" | grep -q "ev-picker-panel" && echo "JS v2.5: OK" || echo "JS v2.5: GAGAL"
  curl -fsS "https://ai.evdev.my.id/" | grep -q "composer.js?v=2.5" && echo "Publik v2.5: OK" || echo "Publik v2.5: GAGAL"
else
  docker logs --tail 40 custom-chat
fi
Verifikasi: Keempat baris (HTML, CSS, JS, dan Publik v2.5) mencetak OK.

Uji di HP dan Desktop ([https://ai.evdev.my.id](https://ai.evdev.my.id))

Di HP: tutup tab lama lalu buka ulang [https://ai.evdev.my.id](https://ai.evdev.my.id) agar aset ?v=2.5 termuat penuh. Ketuk tombol model (Auto / combo-cepat) dan tombol persona (Default) untuk memastikan bottom sheet meluncur mulus dengan grup rapi, pencarian berfungsi, dan tombol + Buat Persona Kustom membuka modal persona.

Di Desktop: tekan Ctrl + Shift + R. Pastikan toolbar composer rapi satu baris, popover model membuka ke atas dengan fokus otomatis ke kolom pencarian, dan tombol kirim bulat ↑ berubah menjadi ikon kotak merah ■ saat AI sedang membalas.

Setelah dicoba di HP dan desktop, kabari kalau ada detail yang ingin disesuaikan lagi — misalnya urutan tombol, ukuran pill, label grup model, atau mau langsung bersihkan folder _backups/.

Tolong ubah bagian ini menjadi lebih modern dan tampil stabil di dua versi browser (mobile & desktop). buatkan dulu 3 preview html untuk saya pilih

Saya akan membuat satu halaman HTML interaktif yang menampilkan 3 preview desain ulang topbar evknz AI lengkap dengan simulasi Desktop dan Mobile, kontrol uji judul panjang, status layanan, serta tema warna.

Preview Topbar evknz AI (3 Opsi)
20 Des, 08.09
Kamu bisa langsung klik Preview untuk membandingkan ketiga opsi dalam tampilan Desktop maupun Mobile, menguji judul panjang, mengubah status 9Router/Hermes, dan mengganti tema warna sesuai tema aktif di evknz AI. Kalau sudah cocok, tinggal balas Opsi 1, Opsi 2, atau Opsi 3 agar saya buatkan patch v2.6-nya.

Opsi 2

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 132 dari 151
FILE-INI          : part_132_dari_151.md
KATA-GLOBAL       : #560,233 s.d. #564,822 dari 650,101 kata
SHA256-ISI        : 54983e67dc4b
ID-KELUAR         : [BATAS-132]  --> cocokkan dengan ID-MASUK di awal part_133_dari_151.md
BERLANJUT-KE      : part_133_dari_151.md (dimulai di kata global #564,823)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... balas Opsi 1, Opsi 2, atau Opsi 3 agar saya buatkan patch v2.6-nya. Opsi 2"
AWAL-BAGIAN-BARU  : "Siap lanjut ke patch v2.6 untuk topbar evknz AI. Satu kendala kecil: saya tidak bisa ..."
=============================================================== -->
