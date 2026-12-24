<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 137 dari 151
FILE-INI          : part_137_dari_151.md
KATA-GLOBAL       : #583,206 s.d. #587,800 dari 650,101 kata (4,595 kata)
SHA256-ISI        : fd751f7c1079
ID-MASUK          : [BATAS-136]  <-- cocokkan dengan ID-KELUAR di akhir part_136_dari_151.md
TERSAMBUNG-DARI   : part_136_dari_151.md (berakhir di kata global #583,205)
AKHIR-BAGIAN-LALU : "... titleCandidate.parentElement; } } if (head) { head.classList.add("v27-b2-head"); const titleEl = head.querySelector("h1, h2, h3, h4, .modal-title");"
AWAL-BAGIAN-INI   : "if (titleEl && !head.querySelector(".v27-b2-chip")) { const wrap = document.createElement("div"); wrap.className = "v27-b2-head-left"; titleEl.parentNode.insertBefore(wrap, titleEl); wrap.appendChild(titleEl); ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
    }

    const ta = modal.querySelector("#summary-textarea") || modal.querySelector("textarea");
    const infoEl = modal.querySelector("#summary-info");
    const statsEl = modal.querySelector("#summary-stats");
    const btnRun = modal.querySelector("#btn-summary-run");
    const btnSave = modal.querySelector("#btn-summary-save");
    const btnClear = modal.querySelector("#btn-summary-clear");
    const closeBtn = modal.querySelector("[data-close], .modal-close, .close-btn, button[aria-label='Tutup']");

    const bodyWrap = document.createElement("div");
    bodyWrap.className = "v27-b2-body";
    if (head && head.parentElement === card) {
      head.insertAdjacentElement("afterend", bodyWrap);
    } else {
      card.appendChild(bodyWrap);
    }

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

    if (btnClear && !btnClear.querySelector("svg")) {
      const txt = (btnClear.textContent || "Hapus").trim();
      btnClear.innerHTML = `${ICONS.trash}<span></span>`;
      btnClear.querySelector("span").textContent = txt;
    }
    if (btnSave && !btnSave.querySelector("svg")) {
      const txt = (btnSave.textContent || "Simpan Manual").trim();
      btnSave.innerHTML = `${ICONS.save}<span></span>`;
      btnSave.querySelector("span").textContent = txt;
    }
    if (btnRun && !btnRun.querySelector("svg")) {
      const txt = (btnRun.textContent || "Buat Ringkasan AI").trim();
      btnRun.innerHTML = `${ICONS.sparkles}<span></span>`;
      btnRun.querySelector("span").textContent = txt;
    }

    Array.from(card.children).forEach((child) => {
      if (child === head || child === bodyWrap || child === foot || child.classList.contains("v27-sheet-handle")) return;
      if (head && child.contains(head)) return;
      if (closeBtn && child.contains(closeBtn)) return;
      const hasControls = child.querySelector("button, input, select, textarea");
      const hasText = (child.textContent || "").trim().length > 0;
      if (!hasControls && !hasText) {
        child.classList.add("v27-empty-hidden");
      }
    });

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

    function updateTelemetry() {
      const textVal = ta ? ta.value : "";
      const chars = textVal.length;
      const sumTok = Math.ceil(chars / 4);
      if (charRow) {
        charRow.textContent = `${formatID(chars)} kar · ~${formatID(sumTok)} tok`;
      }

      if (btnRun) {
        const isBusy =
          btnRun.disabled || /meringkas|memproses|loading/i.test(btnRun.textContent || "");
        if (isBusy !== lastBusy) {
          lastBusy = isBusy;
          const iconHolder = btnRun.querySelector("svg");
          if (iconHolder) {
            iconHolder.outerHTML = isBusy ? ICONS.loader : ICONS.sparkles;
          }
        }
      }

      const rawMeta = `${infoEl ? infoEl.textContent : ""} ${statsEl ? statsEl.textContent : ""}`;
      const pairMatch = rawMeta.match(/(\d[\d.,]*)\s*(?:→|->|=>|\bke\b)\s*(\d[\d.,]*)/i);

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

    if (ta) ta.addEventListener("input", updateTelemetry);

    [infoEl, statsEl, btnRun].filter(Boolean).forEach((t) => {
      const o = new MutationObserver(updateTelemetry);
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
          !modal.hidden &&
          window.getComputedStyle(modal).display !== "none" &&
          modal.offsetParent !== null;
        if (isVisible) closeBtn.click();
      }
    });

    updateTelemetry();
  }

  function init() {
    enhanceSidebarC3();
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
        print("[INFO] Semua file v2.7.1 sudah mutakhir.")
        return

    backup_dir = create_backup(base_dir, [index_path, sb_css, modal_css, enh_js])
    print(f"[BACKUP] Tersimpan di     : {backup_dir}")
    for target_path, content in desired.items():
        target_path.write_text(content, encoding="utf-8")
    print("[SUKSES] Patch v2.7.1 diterapkan.")


def main() -> None:
    parser = argparse.ArgumentParser(description="Patch UI evknz AI v2.7.1")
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
Verifikasi: File tersimpan tanpa error dan sintaks Python valid saat dicek di langkah berikutnya.

Uji coba (--dry-run), terapkan patch, dan rapikan kepemilikan file (karena shell berjalan sebagai root):

Bash
cd /home/evankece325/homelab/ai-stack/custom-chat
python3 patch_v27_1.py --dry-run
python3 patch_v27_1.py
chown -R evankece325:evankece325 /home/evankece325/homelab/ai-stack/custom-chat/
Verifikasi: Output menampilkan [SUKSES] Patch v2.7.1 diterapkan. beserta lokasi backup _backups/v2.7.1_*.

Rebuild container custom-chat dan hard refresh browser (Ctrl+Shift+R):

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
Verifikasi: Di layar desktop, sidebar terbuka selebar 264px tanpa tombol × dan tanpa tombol + ganda di topbar, terdapat garis tipis pemisah di bawah Obrolan Baru, ikon pencarian/admin/pengaturan proporsional, saat sidebar ditutup area obrolan bersih total tanpa teks tumpang tindih, dan modal Ringkas & Lanjutkan menampilkan chip 9Router di header, bar skala 32.000 tok (ubah konstanta CTX_BUDGET jika limit model Anda berbeda, misalnya 128000), serta tombol Hapus / Simpan Manual / Buat Ringkasan AI terkunci rapi di footer bawah.

Jika Ingin Menambahkan Opsi A1 (Menu "Ringkas & Lanjutkan" di Dropdown Judul)
Karena Opsi A1 belum ada di patch_v27.py, jalankan perintah read-only ini lalu tempel output-nya jika Anda ingin saya menuliskan patch tambahan yang langsung terhubung ke dropdown asli dan #modal-summary:

Bash
cd /home/evankece325/homelab/ai-stack/custom-chat
echo "=== MODAL SUMMARY HTML ==="
grep -n -A 35 'id="modal-summary"' static/index.html
echo "=== TOPBAR.JS ==="
nl -ba static/js/topbar.js | sed -n '1,180p'
root@evknz:/home/evankece325/homelab/ai-stack/custom-chat# cd /home/evankece325/homelab/ai-stack/custom-chat

echo "=== MODAL SUMMARY HTML ==="

grep -n -A 35 'id="modal-summary"' static/index.html

echo "=== TOPBAR.JS ==="

nl -ba static/js/topbar.js | sed -n '1,180p'

=== MODAL SUMMARY HTML ===

389: <div id="modal-summary" class="modal-backdrop hidden">

390- <div class="modal-card" style="max-width:580px">

391- <div class="modal-head"><h3>Ringkas &amp; Lanjutkan</h3><button class="icon-btn" data-close-modal="modal-summary" type="button">✕</button></div>

392- <div class="modal-body">

393- <div id="summary-meta" class="info-card" style="margin-bottom:10px"></div>

394- <div class="form-group">

395- <label>Ringkasan Konteks Aktif (otomatis disisipkan saat kirim pesan)</label>

396- <textarea id="summary-textarea" class="field" rows="8" placeholder="Belum ada ringkasan..."></textarea>

397- </div>

398- <div style="display:flex;gap:8px;flex-wrap:wrap;justify-content:space-between">

399- <button id="btn-summary-run" class="btn btn-primary" type="button">✨ Buat Ringkasan AI</button>

400- <div style="display:flex;gap:6px">

401- <button id="btn-summary-clear" class="btn btn-danger btn-sm" type="button">Hapus</button>

402- <button id="btn-summary-save" class="btn btn-sm" type="button">Simpan Manual</button>

403- </div>

404- </div>

405- </div>

406- </div>

407- </div>

408-

409- <!-- MODAL: ADMIN -->

410- <div id="modal-admin" class="modal-backdrop hidden">

411- <div class="modal-card">

412- <div class="modal-head"><h3>Panel Admin · Pengguna &amp; Invite Code</h3><button class="icon-btn" data-close-modal="modal-admin" type="button">✕</button></div>

413- <div class="modal-body">

414- <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">

415- <strong style="font-size:0.86rem">Kode Undangan</strong>

416- <button id="btn-create-invite" class="btn btn-primary btn-sm" type="button">+ Buat Kode</button>

417- </div>

418- <table class="data-table" style="margin-bottom:18px">

419- <thead><tr><th>Kode</th><th>Terpakai</th><th>Status</th><th>Aksi</th></tr></thead>

420- <tbody id="admin-invites-body"></tbody>

421- </table>

422- <strong style="font-size:0.86rem;display:block;margin-bottom:8px">Daftar Pengguna</strong>

423- <table class="data-table">

424- <thead><tr><th>User</th><th>Role</th><th>Status</th><th>Aksi</th></tr></thead>

=== TOPBAR.JS ===

1 /* === TOPBAR OPSI 2 — MINIMALIST CLEAN v2.6 === */

2 (function () {

3 "use strict";

4

5 const ICONS = {

6 pencil: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M17 3a2.85 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/></svg>',

7 pin: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="12" x2="12" y1="17" y2="22"/><path d="M5 17h14v-1.76a2 2 0 0 0-1.11-1.79l-1.78-.9A2 2 0 0 1 15 10.76V6h1a2 2 0 0 0 0-4H8a2 2 0 0 0 0 4h1v4.76a2 2 0 0 1-1.11 1.79l-1.78.9A2 2 0 0 0 5 15.24Z"/></svg>',

8 folder: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 20a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.9a2 2 0 0 1-1.69-.9L9.6 3.9A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13a2 2 0 0 0 2 2Z"/></svg>',

9 download: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>',

10 };

11

12 function init() {

13 const titleBtn = document.getElementById("tb2-title-btn");

14 const activeTitle = document.getElementById("active-title");

15 const statusBtn = document.getElementById("tb2-status-btn");

16 const dotRouter = document.getElementById("dot-router");

17 const dotHermesWrap = document.getElementById("dot-hermes-wrap");

18 const dotHermes = document.getElementById("dot-hermes");

19 const exportHook = document.getElementById("btn-open-export");

20 const wbBtn = document.getElementById("btn-toggle-wb");

21 const appShell = document.getElementById("app-shell");

22 const newChatBtn = document.getElementById("tb2-new-chat");

23

24 if (!titleBtn || !activeTitle || !statusBtn) return;

25

26 // Build body-level portal elements (never clipped by overflow:hidden)

27 const backdrop = document.createElement("div");

28 backdrop.className = "tb2-pop-backdrop";

29 backdrop.setAttribute("aria-hidden", "true");

30

31 const menuPop = document.createElement("div");

32 menuPop.id = "tb2-title-pop";

33 menuPop.className = "tb2-popover";

34 menuPop.setAttribute("role", "menu");

35 menuPop.innerHTML = `

36 <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="conv">${ICONS.pencil}<span>Ganti Nama</span></button>

37 <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="conv">${ICONS.pin}<span>Sematkan (Pin)</span></button>

38 <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="conv">${ICONS.folder}<span>Pindah Folder</span></button>

39 <div class="tb2-pop-divider"></div>

40 <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="export">${ICONS.download}<span>Export Obrolan</span></button>

41 `;

42

43 const statusPop = document.createElement("div");

44 statusPop.id = "tb2-status-pop";

45 statusPop.className = "tb2-popover";

46 statusPop.setAttribute("role", "dialog");

47 statusPop.setAttribute("aria-label", "Status Layanan");

48

49 const miniToast = document.createElement("div");

50 miniToast.className = "tb2-mini-toast";

51 miniToast.setAttribute("role", "status");

52

53 document.body.appendChild(backdrop);

54 document.body.appendChild(menuPop);

55 document.body.appendChild(statusPop);

56 document.body.appendChild(miniToast);

57

58 let toastTimer = null;

59 function showNote(msg) {

60 miniToast.textContent = msg;

61 miniToast.classList.add("is-show");

62 clearTimeout(toastTimer);

63 toastTimer = setTimeout(() => miniToast.classList.remove("is-show"), 2300);

64 }

65

66 let openKind = null; // "menu" | "status" | null

67 let bypassTitleCapture = false;

68

69 function positionPopover(anchor, pop, align) {

70 const rect = anchor.getBoundingClientRect();

71 const pad = 10;

72 const maxW = Math.max(180, window.innerWidth - pad * 2);

73 const pw = Math.min(pop.offsetWidth || 228, maxW);

74 let left = align === "right" ? rect.right - pw : rect.left + rect.width / 2 - pw / 2;

75 left = Math.max(pad, Math.min(left, window.innerWidth - pw - pad));

76 const top = Math.max(pad, Math.min(rect.bottom + 8, window.innerHeight - 120));

77 pop.style.left = `${left}px`;

78 pop.style.top = `${top}px`;

79 }

80

81 function closeAll() {

82 openKind = null;

83 backdrop.classList.remove("is-open");

84 menuPop.classList.remove("is-open");

85 statusPop.classList.remove("is-open");

86 titleBtn.classList.remove("is-open");

87 titleBtn.setAttribute("aria-expanded", "false");

88 statusBtn.classList.remove("is-open");

89 statusBtn.setAttribute("aria-expanded", "false");

90 }

91

92 function toggle(kind) {

93 if (openKind === kind) {

94 closeAll();

95 return;

96 }

97 closeAll();

98 openKind = kind;

99 backdrop.classList.add("is-open");

100 if (kind === "menu") {

101 titleBtn.classList.add("is-open");

102 titleBtn.setAttribute("aria-expanded", "true");

103 positionPopover(titleBtn, menuPop, "center");

104 requestAnimationFrame(() => {

105 if (openKind === "menu") menuPop.classList.add("is-open");

106 });

107 } else {

108 syncStatus();

109 statusBtn.classList.add("is-open");

110 statusBtn.setAttribute("aria-expanded", "true");

111 positionPopover(statusBtn, statusPop, "right");

112 requestAnimationFrame(() => {

113 if (openKind === "status") statusPop.classList.add("is-open");

114 });

115 }

116 }

117

118 // Intercept title button click in capture phase so app.js opens only via menu

119 titleBtn.addEventListener("click", (e) => {

120 if (bypassTitleCapture) return;

121 e.preventDefault();

122 e.stopPropagation();

123 toggle("menu");

124 }, true);

125

126 statusBtn.addEventListener("click", (e) => {

127 e.preventDefault();

128 e.stopPropagation();

129 toggle("status");

130 });

131

132 backdrop.addEventListener("click", closeAll);

133

134 menuPop.addEventListener("click", (e) => {

135 const item = e.target.closest("[data-tb2-act]");

136 if (!item) return;

137 const act = item.getAttribute("data-tb2-act");

138 closeAll();

139 if (act === "export") {

140 if (exportHook) exportHook.click();

141 return;

142 }

143 if (act === "conv") {

144 bypassTitleCapture = true;

145 try {

146 activeTitle.click();

147 } finally {

148 bypassTitleCapture = false;

149 }

150 setTimeout(() => {

151 const modal = document.getElementById("modal-conv");

152 if (modal && modal.classList.contains("hidden")) {

153 showNote("Kirim pesan dulu untuk mengelola obrolan ini.");

154 }

155 }, 220);

156 }

157 });

158

159 document.addEventListener("keydown", (e) => {

160 if (e.key === "Escape" && openKind) {

161 e.preventDefault();

162 closeAll();

163 }

164 });

165

166 window.addEventListener("resize", () => {

167 if (openKind === "menu") positionPopover(titleBtn, menuPop, "center");

168 else if (openKind === "status") positionPopover(statusBtn, statusPop, "right");

169 }, { passive: true });

170

171 // Live status synchronization from hidden #dot-router / #dot-hermes hooks

172 function readDotState(el) {

173 if (!el) return "loading";

174 if (el.classList.contains("on")) return "ok";

175 if (el.classList.contains("off")) return "off";

176 return "loading";

177 }

178

179 function statusText(st) {

180 if (st === "ok") return "Terhubung";

root@evknz:/home/evankece325/homelab/ai-stack/custom-chat#

Output tersebut mengungkap empat ketidaksesuaian DOM asli pada static/index.html dan static/js/topbar.js yang sebelumnya tidak tertangani oleh patch_v27.py maupun patch_v27_1.py:

ID metadata berbeda: Elemen status di static/index.html:393 bernama #summary-meta (dengan class .info-card), bukan #summary-info atau #summary-stats. Akibatnya, pembacaan rasio token sebelum → sesudah dan perapihan gaya bingkai sebelumnya tidak mengenai elemen aslinya.

Duplikasi label setelah pemindahan textarea: #summary-textarea dibungkus <div class="form-group"><label>Ringkasan Konteks Aktif ...</label>...</div> (index.html:394-397). Saat textarea dipindah ke frame editor baru, .modal-body lama tetap menyimpan <label> duplikat tersebut.

Close button & Escape tidak bekerja pada modal position: fixed: Tombol tutup memakai atribut data-close-modal="modal-summary" (index.html:391), bukan .modal-close / [data-close]. Selain itu, pengecekan modal.offsetParent !== null selalu bernilai false untuk elemen position: fixed, sehingga tombol Esc tidak pernah menutup modal.

Tombol ✨ ganda & hook Opsi A1: Teks asli #btn-summary-run adalah ✨ Buat Ringkasan AI (index.html:399). Di static/js/topbar.js:31-41, dropdown judul dibuat sebagai portal #tb2-title-pop dengan handler menuPop.addEventListener("click") yang otomatis memanggil closeAll() untuk setiap item ber-atribut data-tb2-act — sehingga menu Ringkas & Lanjutkan bisa disisipkan langsung via data-tb2-act="summary" tanpa perlu mengedit static/js/topbar.js.

Terapkan Patch Gabungan patch_v27_2.py (A1 + B2 + C3 Revisi)
Skrip ini aman dijalankan langsung di atas kondisi v2.6 bersih maupun di atas v2.7 / v2.7.1, otomatis membuat backup ke _backups/v2.7.2_*, dan menyertakan perintah --rollback.

Simpan patch_v27_2.py:

Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/patch_v27_2.py
#!/usr/bin/env python3
"""
Skrip Patch UI evknz AI v2.7.2 (Opsi A1 + B2 + C3 Revisi — Sinkron DOM Asli)
Penggunaan:
  python3 patch_v27_2.py --dry-run
  python3 patch_v27_2.py
  python3 patch_v27_2.py --rollback
"""

from __future__ import annotations

import argparse
import datetime as dt
import re
import shutil
from pathlib import Path

VERSION = "2.7.2"
BACKUP_PREFIX = "v2.7.2_"

SIDEBAR_C3_CSS = r"""/* =====================================================================
   evknz AI v2.7.2 — Sidebar Opsi C3 Revisi (Fixed Grid Collapse & DOM)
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

/* ---------- Shell utama sidebar (tanpa fixed width global) ---------- */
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
   evknz AI v2.7.2 — Modal Ringkas & Lanjutkan Opsi B2 + Item A1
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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 137 dari 151
FILE-INI          : part_137_dari_151.md
KATA-GLOBAL       : #583,206 s.d. #587,800 dari 650,101 kata
SHA256-ISI        : fd751f7c1079
ID-KELUAR         : [BATAS-137]  --> cocokkan dengan ID-MASUK di awal part_138_dari_151.md
BERLANJUT-KE      : part_138_dari_151.md (dimulai di kata global #587,801)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... padding: 14px 18px 16px; display: flex; flex-direction: column; gap: 12px; min-height: 0; overflow-y: auto; }"
AWAL-BAGIAN-BARU  : "/* Rapikan #summary-meta asli (hilangkan bingkai ganda .info-card) */ #modal-summary #summary-meta, #modal-summary #summary-info, #modal-summary #summary-stats ..."
=============================================================== -->
