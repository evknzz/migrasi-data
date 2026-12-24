<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 136 dari 151
FILE-INI          : part_136_dari_151.md
KATA-GLOBAL       : #578,608 s.d. #583,205 dari 650,101 kata (4,598 kata)
SHA256-ISI        : 7c140da7052d
ID-MASUK          : [BATAS-135]  <-- cocokkan dengan ID-KELUAR di akhir part_135_dari_151.md
TERSAMBUNG-DARI   : part_135_dari_151.md (berakhir di kata global #578,607)
AKHIR-BAGIAN-LALU : "... 304 left: 50%; 305 transform: translateX(-50%) translateY(-6px); 306 z-index: 65; 307 max-width: calc(100vw - 24px);"
AWAL-BAGIAN-INI   : "308 padding: 8px 14px; 309 border-radius: 999px; 310 border: 1px solid var(--border-glow); 311 background: var(--surface-strong); ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
308 padding: 8px 14px;

309 border-radius: 999px;

310 border: 1px solid var(--border-glow);

311 background: var(--surface-strong);

312 color: var(--text);

313 font-size: 0.78rem;

314 font-weight: 500;

315 box-shadow: var(--shadow);

316 backdrop-filter: blur(16px);

317 -webkit-backdrop-filter: blur(16px);

318 opacity: 0;

319 pointer-events: none;

320 transition: opacity 0.18s ease, transform 0.18s ease;

321 }

322 .tb2-mini-toast.is-show {

323 opacity: 1;

324 transform: translateX(-50%) translateY(0);

325 }

326

327 /* Mobile rules (<= 640px) */

328 @media (max-width: 640px) {

329 header.topbar.tb-opt2 {

330 height: 52px;

331 min-height: 52px;

332 padding: 0 8px;

333 gap: 6px;

334 }

335 header.topbar.tb-opt2 .tb2-desktop-only {

336 display: none !important;

337 }

338 header.topbar.tb-opt2 .tb2-icon-btn {

339 width: 34px;

340 height: 34px;

341 }

342 header.topbar.tb-opt2 .tb2-title-btn {

343 max-width: 100%;

344 padding: 0 8px;

345 }

346 header.topbar.tb-opt2 .active-title {

347 font-size: 0.88rem;

348 }

349 header.topbar.tb-opt2 .tb2-status-badge {

350 width: 30px;

351 height: 30px;

352 padding: 0;

353 justify-content: center;

354 }

355 header.topbar.tb-opt2 .tb2-status-label {

356 display: none;

357 }

358 .tb2-pop-item {

359 padding: 10px 11px;

360 font-size: 0.86rem;

361 }

362 }

=== WAVE2 & THEMES MATCH ===

static/css/wave2.css:48:.upload-bar {

static/css/wave2.css:56:.upload-bar > span {

static/css/wave2.css:190:/* Context meter inside composer hint */

static/css/wave2.css:198:.ctx-meter {

static/css/wave2.css:210:.ctx-meter:hover { border-color: var(--border-glow); color: var(--text); }

static/css/wave2.css:211:.ctx-meter.warn { border-color: var(--warn); color: var(--warn); }

static/css/wave2.css:212:.ctx-meter.high { border-color: var(--danger); color: var(--danger); }

static/css/wave2.css:214:/* Skills modal list */

static/css/wave2.css:237:/* Export modal */

root@evknz:/home/evankece325/homelab/ai-stack/custom-chat#

Output tersebut mengoreksi dugaan saya sebelumnya: base.css asli sebenarnya sudah benar pada bagian overflow (static/css/base.css:174 sudah memiliki overflow: hidden; di .sidebar, dan baris 632 di .app-shell). Artinya, bug teks sidebar yang menumpuk transparan di atas chat hampir pasti berasal dari aturan override di sidebar_c3.css (di dalam patch_v27.py).   
image_2a8d60.jpg

Bukti Langsung dari Kode Asli vs. Screenshot
Bug utama — ghost overlay saat sidebar ditutup: Di base.css:665-668, .sb-close-btn (×) seharusnya tersembunyi di desktop (>960px), namun di screenshot v2.7 tombol × ikut tampil, bagian Folder (index.html:117-121) hilang, dan saat collapse isi .sidebar (Obrolan Baru, RIWAYAT, daftar chat, Shota ADMIN) meluap keluar tanpa background di atas balon chat sementara header evknz AI tertutup topbar (z-index: 15). Ini menandakan sidebar_c3.css mengubah properti overflow, width/position, atau z-index pada .sidebar tanpa menyembunyikannya saat .app-shell.sidebar-collapsed aktif.   
image_2a8a3c.jpg
+ 1

Duplikasi tombol topbar vs. sidebar di desktop: index.html:147 (#tb2-new-chat, class .tb2-desktop-only) hanya disembunyikan pada layar <=640px (topbar.css:335-337), sehingga di desktop tombol ☰ + + di topbar tampil bersamaan dengan Obrolan Baru dan × di sidebar. Ikon pencarian #btn-open-search (index.html:108) memakai karakter Unicode ⌕ yang terlihat terlalu kecil dan terjepit. (Catatan: blok .tb2-native-hooks di topbar.css:183-194 menyimpan ID #btn-open-export, #dot-router, #dot-hermes — jangan dihapus karena dipakai JS).   
image_2a8a3c.jpg

Progress bar modal Ringkas & Lanjutkan: Bar ungu terlihat hampir penuh pada angka Pesan ~5.456 tanpa label batas maksimal maupun persentase yang jelas, sementara teks legenda terlalu kecil dan kurang kontras.   
image_2a8a9d.jpg

(Jika setelah rollback tadi Anda belum menjalankan rebuild container, tampilan rusak masih akan terlihat sampai menjalankan cd /home/evankece325/homelab/ai-stack && docker compose up -d --build custom-chat agar container kembali ke 11 file v2.6 yang bersih di static/.)

Langkah Berikutnya — Inspeksi patch_v27.py (48 KB)
Supaya saya bisa langsung memperbaiki akar bug di patch_v27.py (bukan menebak aturan CSS di dalamnya), pilih salah satu cara berikut:

Opsi 1 — Paling cepat & rapi (upload file): Lampirkan langsung file patch_v27.py ke chat ini (dari laptop Anda saat sebelumnya mengunggahnya via scp). Dengan file utuhnya, saya bisa mengirimkan versi perbaikan siap pakai yang langsung kompatibel dengan base.css, topbar.css, wave2.css, dan index.html Anda.

Opsi 2 — Tanpa upload file (inspeksi di server): Jalankan skrip read-only ini untuk mencetak lokasi konstanta CSS/JS dan seluruh baris yang menyentuh .sidebar, sidebar-collapsed, overflow, z-index, sb-close, tb2-desktop-only, serta perhitungan progress bar modal di patch_v27.py:

Bash
cd /home/evankece325/homelab/ai-stack/custom-chat
python3 - <<'EOF'
import re
s = open("patch_v27.py", encoding="utf-8").read()
print("Total lines:", s.count("\n") + 1, "| chars:", len(s))
for m in re.finditer(r'(?m)^[A-Z0-9_]+.*(?:CSS|JS|SIDEBAR|MODAL|SUMMARY).*=', s):
    line = s.count("\n", 0, m.start()) + 1
    print(f"L{line}: {m.group(0).strip()}")
print("--- SUSPECT RULES ---")
for i, line in enumerate(s.splitlines(), 1):
    if re.search(r"sidebar-collapsed|\.sidebar\b|sb-close|overflow\s*:|z-index\s*:|tb2-desktop-only|progress|max.?tok", line, re.I):
        print(f"L{i}: {line}")
EOF
Sambil melampirkan patch_v27.py (atau menempelkan output di atas), pastikan juga preferensi desain Anda: apakah bagian Folder memang tetap ingin disembunyikan, tombol + di topbar hanya muncul saat sidebar tertutup, tombol × disembunyikan di desktop, ikon ⌕ diganti SVG yang proporsional, dan batas maksimal token pada progress bar modal Ringkas & Lanjutkan ingin diset ke angka tertentu?

root@evknz:/home/evankece325/homelab/ai-stack/custom-chat# cd /home/evankece325/homelab/ai-stack/custom-chat

python3 - <<'EOF'

import re

s = open("patch_v27.py", encoding="utf-8").read()

print("Total lines:", s.count("\n") + 1, "| chars:", len(s))

for m in re.finditer(r'(?m)^[A-Z0-9_]+.*(?:CSS|JS|SIDEBAR|MODAL|SUMMARY).*=', s):

line = s.count("\n", 0, m.start()) + 1

print(f"L{line}: {m.group(0).strip()}")

print("--- SUSPECT RULES ---")

for i, line in enumerate(s.splitlines(), 1):

if re.search(r"sidebar-collapsed|\.sidebar\b|sb-close|overflow\s*:|z-index\s*:|tb2-desktop-only|progress|max.?tok", line, re.I):

print(f"L{i}: {line}")

EOF

Total lines: 1473 | chars: 48759

L27: SIDEBAR_C3_CSS = r"""/* =====================================================================

L402: SUMMARY_MODAL_B2_CSS = r"""/* =====================================================================

L863: V27_ENHANCEMENTS_JS = r"""/* =====================================================================

--- SUSPECT RULES ---

L86: aside.sidebar,

L99: aside.sidebar .sb-top,

L109: aside.sidebar .sb-brand,

L120: aside.sidebar .sb-top-actions,

L127: aside.sidebar .sb-top-actions button,

L143: aside.sidebar .sb-top-actions button:hover,

L251: overflow: hidden;

L279: overflow: hidden;

L280: text-overflow: clip;

L313: aside.sidebar .sb-footer,

L314: aside.sidebar .sidebar-footer,

L316: aside.v27-sb-c3 .sidebar-footer {

L380: aside.sidebar,

L512: overflow: hidden;

L578: overflow: hidden;

L668: overflow: hidden;

L942: document.querySelector("aside.sidebar") ||

root@evknz:/home/evankece325/homelab/ai-stack/custom-chat#

Seluruh bug visual pada patch v2.7 sudah terkonfirmasi langsung dari isi patch_v27.py — termasuk penyebab sidebar menumpuk transparan saat ditutup, tombol × muncul di desktop, tombol modal yang terjebak di tengah, progress bar yang selalu penuh, hingga tidak adanya kode menu Opsi A1 sama sekali.   
patch_v27.py

Akar Masalah di patch_v27.py
Semua baris berikut merujuk langsung ke file patch_v27.py yang Anda unggah dibandingkan struktur asli static/index.html, static/css/base.css, dan static/css/topbar.css:

Lokasi Bug	Isi di patch_v27.py	Kondisi Kode Asli & Dampaknya
Ghost overlay sidebar (L89, L91)	width: 264px; dan border-right: ... !important tanpa rule .app-shell.sidebar-collapsed	Saat #app-shell menyusutkan kolom grid ke 0px (base.css:166), sidebar tetap memaksa lebar 264px sehingga isinya meluap menimpa area obrolan.
Tombol × bocor ke desktop (L127–135)	aside.sidebar .sb-top-actions button { display: inline-flex; }	Lebih spesifik daripada .sb-close-btn { display: none; } (base.css:665), sehingga tombol tutup mobile ikut tampil di desktop.
Breakpoint mobile meleset (L379)	@media (max-width: 768px)	Breakpoint asli proyek adalah 960px (base.css:606, 707, app.js:286); di rentang 769px–960px aturan desktop dan drawer saling bertabrakan.
Footer sidebar tidak ter-style (L328–364)	Menarget .sb-user, .sb-avatar, #btn-admin, #btn-settings	Di index.html:127–135 nama aslinya adalah .user-chip, #user-avatar, #btn-open-admin, dan #btn-open-settings.
Garis pemisah salah posisi (L962)	newChatBtn.insertAdjacentElement("afterend", hr)	#btn-new-chat berada di dalam .sb-actions (display: flex baris), sehingga .v27-sb-hairline masuk ke samping kanan tombol, bukan di bawahnya.
Ikon mentah & duplikasi +	Tidak mengganti ⌕/🛡/⚙ dan tidak mengatur #tb2-new-chat	Glyph Unicode terlihat terlalu kecil; tombol + topbar tampil bersamaan dengan Obrolan Baru saat sidebar terbuka.
Modal B2 salah urutan (L1025, L1049–1059)	Mencari .modal-header dan mengecek footerRef.parentElement === card	Selector header meleset (chip 9Router tidak muncul), sedangkan syarat parent gagal sehingga telemetri dan textarea ditempel di bawah baris tombol aksi.
Progress bar selalu penuh (L1236–1239)	Membagi msgTok / (msgTok + attTok + sumTok)	Tanpa lampiran dan ringkasan (0), msgTok / msgTok selalu 100% walaupun token baru beberapa ribu.
Opsi A1 belum ada	Hanya tertulis di docstring (L4)	
Tidak ada kode untuk menyisipkan menu Ringkas & Lanjutkan ke dropdown judul topbar. 
patch_v27.py

Perbaikan Siap Pakai: patch_v27_1.py
Skrip berikut memperbaiki seluruh bug B2 dan C3 Revisi di atas tanpa mengubah logika app.js/features.js asli, membuat backup otomatis di _backups/v2.7.1_*, dan mendukung --dry-run maupun --rollback. (Skrip ini belum menambahkan item menu Opsi A1 ke dropdown judul karena isi static/js/topbar.js belum kita lihat.)

Simpan skrip patch_v27_1.py di folder custom-chat:

Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/patch_v27_1.py
#!/usr/bin/env python3
"""
Skrip Patch UI evknz AI v2.7.1 (Perbaikan B2 + C3 Revisi + Kompatibilitas DOM Asli)
Penggunaan:
  python3 patch_v27_1.py --dry-run
  python3 patch_v27_1.py
  python3 patch_v27_1.py --rollback
"""

from __future__ import annotations

import argparse
import datetime as dt
import re
import shutil
from pathlib import Path

VERSION = "2.7.1"
BACKUP_PREFIX = "v2.7.1_"

SIDEBAR_C3_CSS = r"""/* =====================================================================
   evknz AI v2.7.1 — Sidebar Opsi C3 Revisi (Fixed Grid Collapse & DOM)
   Kompatibel dengan base.css (breakpoint 960px), topbar.css, semua tema.
   ===================================================================== */

:root {
  --v27-sb-bg: var(--sb-bg, var(--surface, #191525));
  --v27-surface-elev: var(--surface-elevated, var(--surface-strong, #1f1a2e));
  --v27-pill: var(--surface-pill, rgba(255, 255, 255, 0.055));
  --v27-pill-hover: var(--surface-pill-hover, rgba(255, 255, 255, 0.11));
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
  --v27-pill-hover: var(--surface-pill-hover, rgba(37, 99, 235, 0.12));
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
  --v27-pill-hover: var(--surface-pill-hover, rgba(40, 35, 28, 0.11));
  --v27-border: var(--border, rgba(40, 35, 28, 0.11));
  --v27-text: var(--text, #2b2620);
  --v27-muted: var(--text-muted, #7a7064);
  --v27-accent: var(--accent, #c96442);
  --v27-accent-soft: var(--accent-soft, rgba(201, 100, 66, 0.12));
  --v27-accent-text: #ffffff;
  --v27-accent-grad: linear-gradient(135deg, #d47452 0%, #c96442 100%);
  --v27-backdrop: rgba(43, 38, 32, 0.38);
}

/* ---------- Shell utama sidebar (tanpa fixed width global!) ---------- */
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

  /* Sembunyikan tombol X khusus mobile di layar desktop */
  aside.sidebar .sb-top-actions button.sb-close-btn,
  aside.v27-sb-c3 .sb-top-actions button.sb-close-btn {
    display: none !important;
  }

  /* Hindari duplikasi tombol + di topbar saat sidebar sudah terbuka */
  .app-shell:not(.sidebar-collapsed) header.topbar.tb-opt2 #tb2-new-chat {
    display: none !important;
  }
}

/* ---------- Header / Brand ---------- */
aside.sidebar .sb-top,
aside.v27-sb-c3 .sb-top {
  padding: 13px 12px 10px !important;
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

/* ---------- Tombol Obrolan Baru ---------- */
aside.sidebar .sb-actions,
aside.v27-sb-c3 .sb-actions {
  padding: 0 10px 6px !important;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
}

#btn-new-chat,
aside.v27-sb-c3 #btn-new-chat {
  margin: 0 !important;
  width: 100% !important;
  height: 36px !important;
  border: none !important;
  box-shadow: none !important;
  border-radius: 10px !important;
  background: transparent !important;
  color: var(--v27-text) !important;
  font-size: 0.82rem !important;
  font-weight: 600 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-start !important;
  gap: 9px !important;
  padding: 0 10px !important;
  cursor: pointer;
  transition: background 0.14s ease !important;
}

#btn-new-chat:hover,
aside.v27-sb-c3 #btn-new-chat:hover {
  background: var(--v27-pill-hover) !important;
}

#btn-new-chat svg {
  flex-shrink: 0;
  color: var(--v27-text);
  opacity: 0.88;
}

/* ---------- Garis tipis pemisah di bawah .sb-actions ---------- */
.v27-sb-hairline {
  height: 1px;
  background: var(--v27-border);
  margin: 2px 12px 8px;
  opacity: 0.8;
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
  padding: 4px 14px 4px !important;
  font-size: 0.68rem !important;
  letter-spacing: 0.055em;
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
  padding: 2px 8px 10px !important;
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
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 10px !important;
  border-radius: 9px !important;
  border: 1px solid transparent !important;
  background: transparent;
  font-size: 0.81rem !important;
  color: var(--v27-text);
  opacity: 0.86;
  cursor: pointer;
  overflow: hidden;
  transition: background 0.13s ease, opacity 0.13s ease;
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
  opacity: 1;
  font-weight: 500;
}

#conv-list .conv-title,
.conv-list .conv-title {
  flex: 1 1 auto;
  min-width: 0;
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
  opacity: 1;
}

/* ---------- Footer Profil User (selector asli index.html) ---------- */
aside.sidebar .sb-footer,
aside.v27-sb-c3 .sb-footer {
  margin-top: auto;
  padding: 10px 12px !important;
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

/* ---------- Mobile Drawer (<= 960px, cocok dengan base.css & app.js) ---------- */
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
   evknz AI v2.7.1 — Modal Ringkas & Lanjutkan Opsi B2 (Layout & Skala Fix)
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

@keyframes v27-spin {
  to { transform: rotate(360deg); }
}

.v27-spin {
  animation: v27-spin 0.85s linear infinite;
}

.v27-empty-hidden {
  display: none !important;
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

/* Hilangkan bingkai ganda bawaan pada info & stats */
#modal-summary #summary-info,
#modal-summary #summary-stats {
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0.78rem !important;
  color: var(--v27-m-muted) !important;
  line-height: 1.45;
}

#modal-summary #summary-info:empty,
#modal-summary #summary-stats:empty {
  display: none;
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

/* ---------- Footer Tombol (selalu di paling bawah!) ---------- */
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
   evknz AI v2.7.1 — Enhancement Non-Destruktif (B2 + C3 Revisi Fixed)
   ===================================================================== */
(function () {
  "use strict";
  if (window.__EVKNZ_V27_LOADED__) return;
  window.__EVKNZ_V27_LOADED__ = true;

  // Sesuaikan batas skala bar visual token (ubah ke 128000 bila perlu)
  const CTX_BUDGET = 32000;

  const ICONS = {
    squarePen: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.375 2.625a2.121 2.121 0 1 1 3 3L12 15l-4 1 1-4Z"/></svg>',
    search: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>',
    close: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>',
    shield: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/></svg>',
    settings: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.604.852.997 1.51 1H21a2 2 0 1 1 0 4h-.09c-.658.003-1.25.396-1.51 1z"/></svg>',
    sparkles: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9.94 15.5A2 2 0 0 0 8.5 14.06l-6.14-1.58a.5.5 0 0 1 0-.96L8.5 9.94A2 2 0 0 0 9.94 8.5l1.58-6.14a.5.5 0 0 1 .96 0L14.06 8.5A2 2 0 0 0 15.5 9.94l6.14 1.58a.5.5 0 0 1 0 .96L15.5 14.06a2 2 0 0 0-1.44 1.44l-1.58 6.14a.5.5 0 0 1-.96 0z"/></svg>',
    loader: '<svg class="v27-spin" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12a9 9 0 1 1-6.219-8.56"/></svg>',
    trash: '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/></svg>',
    save: '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15.2 3a2 2 0 0 1 1.4.6l3.8 3.8a2 2 0 0 1 .6 1.4V19a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2z"/><path d="M17 21v-7a1 1 0 0 0-1-1H8a1 1 0 0 0-1 1v7"/><path d="M7 3v4a1 1 0 0 0 1 1h7"/></svg>'
  };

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
      const label = (newChatBtn.textContent || "Obrolan Baru").replace(/^[+＋]\s*/, "").trim() || "Obrolan Baru";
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

  function estimateChatTokens() {
    const selectors = [
      "#messages .message",
      "#chat-messages .message",
      ".chat-container .msg",
      "[data-message-role]",
      ".message-body",
      ".msg-content"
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

    let head = card.querySelector(".modal-header, .modal-head, .m-head, header, .card-head");
    if (!head) {
      const titleCandidate = card.querySelector("h1, h2, h3, h4, .modal-title");
      if (titleCandidate && titleCandidate.parentElement && titleCandidate.parentElement !== card) {
        head = titleCandidate.parentElement;
      }
    }
    if (head) {
      head.classList.add("v27-b2-head");
      const titleEl = head.querySelector("h1, h2, h3, h4, .modal-title");
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 136 dari 151
FILE-INI          : part_136_dari_151.md
KATA-GLOBAL       : #578,608 s.d. #583,205 dari 650,101 kata
SHA256-ISI        : 7c140da7052d
ID-KELUAR         : [BATAS-136]  --> cocokkan dengan ID-MASUK di awal part_137_dari_151.md
BERLANJUT-KE      : part_137_dari_151.md (dimulai di kata global #583,206)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... titleCandidate.parentElement; } } if (head) { head.classList.add("v27-b2-head"); const titleEl = head.querySelector("h1, h2, h3, h4, .modal-title");"
AWAL-BAGIAN-BARU  : "if (titleEl && !head.querySelector(".v27-b2-chip")) { const wrap = document.createElement("div"); wrap.className = "v27-b2-head-left"; titleEl.parentNode.insertBefore(wrap, titleEl); wrap.appendChild(titleEl); ..."
=============================================================== -->
