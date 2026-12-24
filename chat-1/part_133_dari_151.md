<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 133 dari 151
FILE-INI          : part_133_dari_151.md
KATA-GLOBAL       : #564,823 s.d. #569,421 dari 650,101 kata (4,599 kata)
SHA256-ISI        : c2dfd19783c8
ID-MASUK          : [BATAS-132]  <-- cocokkan dengan ID-KELUAR di akhir part_132_dari_151.md
TERSAMBUNG-DARI   : part_132_dari_151.md (berakhir di kata global #564,822)
AKHIR-BAGIAN-LALU : "... balas Opsi 1, Opsi 2, atau Opsi 3 agar saya buatkan patch v2.6-nya. Opsi 2"
AWAL-BAGIAN-INI   : "Siap lanjut ke patch v2.6 untuk topbar evknz AI. Satu kendala kecil: saya tidak bisa ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Siap lanjut ke patch v2.6 untuk topbar evknz AI. Satu kendala kecil: saya tidak bisa membaca ulang isi kode preview_topbar_evknz.html yang dibuat sebelumnya, jadi saya tidak mau menebak detail Opsi 2 lalu menimpa tampilan ai.evdev.my.id dengan desain yang berbeda dari pilihanmu.

Supaya patch v2.6 langsung sesuai persis, kirim salah satu ini dulu:

Screenshot Opsi 2 dari halaman preview (tampilan Desktop/Mobile), atau

Judul & ciri singkat Opsi 2 (atau potongan HTML/CSS blok Opsi 2 dari file previewnya — posisi judul, gaya indikator status 9Router/Hermes, dan gaya bar/ikonnya).

Sekalian konfirmasi dua hal singkat supaya patch-nya mulus sekali jalan:

Apakah patch v2.5 (composer & picker ala Claude) sudah terpasang di server? Ini untuk memastikan bump ?v=2.6 dan aturan CSS barunya (topbar.css terpisah atau di base.css) tidak bentrok.

Ada detail kecil dari Opsi 2 yang ingin disesuaikan lagi (misalnya label 9Router/Hermes di mobile atau ukuran ikon SVG untuk #btn-toggle-sb, #btn-open-export, dan #btn-toggle-wb)? Semua ID asli (#active-title, #dot-router, #dot-hermes-wrap, #dot-hermes, dan ketiga tombol tersebut) akan tetap dipertahankan utuh.

Kamu bisa memerintahkan aku untuk mengirimkan kodenya ke aku. kamu buatkan perintah yang bisa menampilkan apa yang kamu mau

Ini dua perintah read-only yang saya butuhkan: perintah pertama mengecek kondisi aktual custom-chat di server evknz (termasuk versi patch aktif dan hook JS/CSS topbar, tanpa menyentuh .env), sedangkan perintah kedua mengambil kode Opsi 2 dari file preview_topbar_evknz.html kalau sudah kamu unduh dari panel preview.

1. Jalankan di Server evknz (Inspeksi Topbar & Status Patch)
Bash
cd /home/evankece325/homelab/ai-stack

echo "=== 1. STRUKTUR STATIC & VERSI ?v= ==="
ls -la custom-chat/static/ custom-chat/static/css/ custom-chat/static/js/
grep -nE '\?v=|composer\.(css|js)|topbar\.(css|js)|themes\.css|base\.css|wave2\.css' custom-chat/static/index.html

echo "=== 2. MARKUP TOPBAR (index.html) ==="
python3 - <<'PY'
from pathlib import Path
import re

html = Path("custom-chat/static/index.html").read_text(encoding="utf-8", errors="ignore").splitlines()
start = next((i for i, l in enumerate(html) if "<header" in l and "topbar" in l), None)
if start is not None:
    end = next((i for i in range(start, len(html)) if "</header>" in html[i]), min(len(html) - 1, start + 25))
    for i in range(start, end + 1):
        print(f"L{i+1:3d}: {html[i]}")
else:
    print("Header .topbar tidak ditemukan")

print("\n=== 3. CSS TOPBAR & STATUS DOT ===")
pat = re.compile(r"topbar|active-title|status-dot|\.dot\b|st-label|btn-toggle-sb|btn-open-export|btn-toggle-wb|@media", re.I)
for css in sorted(Path("custom-chat/static/css").glob("*.css")):
    lines = css.read_text(encoding="utf-8", errors="ignore").splitlines()
    hits = [i for i, l in enumerate(lines) if pat.search(l)]
    if hits:
        print(f"[{css.name}] (total={len(lines)})")
        shown = set()
        for h in hits:
            if "@media" in lines[h]:
                if h not in shown:
                    shown.add(h)
                    print(f"  L{h+1:3d}: {lines[h][:140]}")
                continue
            end = h
            while end < len(lines) and "}" not in lines[end] and (end - h) < 12:
                end += 1
            for k in range(h, min(len(lines), end + 1)):
                if k not in shown:
                    shown.add(k)
                    print(f"  L{k+1:3d}: {lines[k][:140]}")

print("\n=== 4. VARIABEL TEMA (themes.css) ===")
tp = Path("custom-chat/static/css/themes.css")
if tp.is_file():
    lines = tp.read_text(encoding="utf-8", errors="ignore").splitlines()
    print(f"[themes.css] (total={len(lines)})")
    for i, l in enumerate(lines[:60], 1):
        print(f"  L{i:3d}: {l[:140]}")
    themes = [f"L{i+1}: {l.strip()}" for i, l in enumerate(lines) if "data-theme" in l]
    print("  Daftar tema:", "; ".join(themes))

print("\n=== 5. REFERENSI JS KE ID TOPBAR ===")
jpat = re.compile(r"active-title|dot-router|dot-hermes|btn-toggle-sb|btn-open-export|btn-toggle-wb|status-dot|st-label", re.I)
for js in sorted(Path("custom-chat/static/js").glob("*.js")):
    lines = js.read_text(encoding="utf-8", errors="ignore").splitlines()
    hits = [i for i, l in enumerate(lines) if jpat.search(l)]
    if hits:
        print(f"[{js.name}]")
        shown = set()
        for h in hits:
            for k in range(max(0, h - 1), min(len(lines), h + 3)):
                if k not in shown:
                    shown.add(k)
                    print(f"  L{k+1:3d}: {lines[k][:150]}")

print("\n=== 6. CEK FILE PREVIEW DI SERVER ===")
cands = sorted(set(
    list(Path.home().glob("*preview*topbar*.html")) +
    list(Path(".").glob("*preview*topbar*.html")) +
    list(Path("/tmp").glob("*preview*topbar*.html"))
))
if cands:
    for c in cands:
        print(f"  DITEMUKAN: {c} ({c.stat().st_size} bytes)")
else:
    print("  Tidak ada file preview_topbar*.html di server.")
PY

echo "=== 7. ASET AKTIF DI CONTAINER :3000 ==="
curl -fsS "http://127.0.0.1:3000/" | grep -oE '(css|js)/[a-zA-Z0-9._-]+\?v=[0-9.]+' | sort -u
2. Ambil Kode Opsi 2 dari preview_topbar_evknz.html
Karena file preview itu dibuat di panel browser (bukan otomatis tersimpan di server Ubuntu), unduh dulu file-nya dari panel preview kalau belum ada, lalu jalankan sesuai OS tempat file tersimpan:

Windows (PowerShell):

PowerShell
$f = Get-ChildItem "$HOME\Downloads","$HOME\Desktop" -Filter "*preview*topbar*.html" -ErrorAction SilentlyContinue | Select-Object -First 1
if (-not $f) {
  Write-Host "File belum ada di Downloads/Desktop. Unduh dulu dari panel Preview, atau kirim screenshot Opsi 2."
} else {
  $text = Get-Content $f.FullName -Raw -Encoding UTF8
  Write-Host "FILE: $($f.FullName) ($($text.Length) chars)"
  $m = [regex]::Match($text, '(?is)<style[^>]*>(.*?)</style>')
  if ($m.Success) { Write-Host "`n=== STYLE ==="; $m.Groups[1].Value.Trim() }
  Write-Host "`n=== HIT OPSI 2 ==="
  Get-Content $f.FullName -Encoding UTF8 | Select-String -Pattern "Opsi\s*2|Option\s*2|opt-?2|variant-?2|style-?2" -Context 2,30
}
Linux / jika filenya sudah diupload ke server (Bash):

Bash
python3 - <<'PY'
from pathlib import Path
import re

cands = []
for base in [Path.home() / "Downloads", Path.home() / "Desktop", Path.home(), Path(".")]:
    if base.is_dir():
        cands.extend(sorted(base.glob("*preview*topbar*.html")))
if not cands:
    print("File preview_topbar*.html belum ditemukan di Downloads/Desktop/Home.")
else:
    f = cands[0]
    raw = f.read_text(encoding="utf-8", errors="ignore")
    print(f"FILE: {f} ({len(raw)} chars)")
    m = re.search(r"<style[^>]*>(.*?)</style>", raw, re.I | re.S)
    if m:
        print("\n=== STYLE ===")
        print(m.group(1).strip()[:8000])
    print("\n=== HIT OPSI 2 ===")
    lines = raw.splitlines()
    hits = [i for i, l in enumerate(lines) if re.search(r"opsi\s*2|option\s*2|opt-?2|variant-?2|style-?2", l, re.I)]
    shown = set()
    for h in hits[:6]:
        for k in range(max(0, h - 2), min(len(lines), h + 30)):
            if k not in shown:
                shown.add(k)
                print(f"L{k+1:3d}: {lines[k]}")
PY
Tempelkan hasil perintah 1 dan 2 (kalau preview belum terunduh, cukup kirim screenshot Opsi 2-nya saja) — saya langsung buatkan satu skrip patch v2.6 lengkap yang tinggal copy-paste ke server.

Root@evknz:/home/evankece325/homelab/ai-stack# cd /home/evankece325/homelab/ai-stack



echo "=== 1. STRUKTUR STATIC & VERSI ?v= ==="

ls -la custom-chat/static/ custom-chat/static/css/ custom-chat/static/js/

grep -nE '\?v=|composer\.(css|js)|topbar\.(css|js)|themes\.css|base\.css|wave2\.css' custom-chat/static/index.html



echo "=== 2. MARKUP TOPBAR (index.html) ==="

python3 - <<'PY'

from pathlib import Path

import re



html = Path("custom-chat/static/index.html").read_text(encoding="utf-8", errors="ignore").splitlines()

start = next((i for i, l in enumerate(html) if "<header" in l and "topbar" in l), None)

if start is not None:

end = next((i for i in range(start, len(html)) if "</header>" in html[i]), min(len(html) - 1, start + 25))

for i in range(start, end + 1):

print(f"L{i+1:3d}: {html[i]}")

else:

print("Header .topbar tidak ditemukan")



print("\n=== 3. CSS TOPBAR & STATUS DOT ===")

pat = re.compile(r"topbar|active-title|status-dot|\.dot\b|st-label|btn-toggle-sb|btn-open-export|btn-toggle-wb|@media", re.I)

for css in sorted(Path("custom-chat/static/css").glob("*.css")):

lines = css.read_text(encoding="utf-8", errors="ignore").splitlines()

hits = [i for i, l in enumerate(lines) if pat.search(l)]

if hits:

print(f"[{css.name}] (total={len(lines)})")

shown = set()

for h in hits:

if "@media" in lines[h]:

if h not in shown:

shown.add(h)

print(f" L{h+1:3d}: {lines[h][:140]}")

continue

end = h

while end < len(lines) and "}" not in lines[end] and (end - h) < 12:

end += 1

for k in range(h, min(len(lines), end + 1)):

if k not in shown:

shown.add(k)

print(f" L{k+1:3d}: {lines[k][:140]}")



print("\n=== 4. VARIABEL TEMA (themes.css) ===")

tp = Path("custom-chat/static/css/themes.css")

if tp.is_file():

lines = tp.read_text(encoding="utf-8", errors="ignore").splitlines()

print(f"[themes.css] (total={len(lines)})")

for i, l in enumerate(lines[:60], 1):

print(f" L{i:3d}: {l[:140]}")

themes = [f"L{i+1}: {l.strip()}" for i, l in enumerate(lines) if "data-theme" in l]

print(" Daftar tema:", "; ".join(themes))



print("\n=== 5. REFERENSI JS KE ID TOPBAR ===")

jpat = re.compile(r"active-title|dot-router|dot-hermes|btn-toggle-sb|btn-open-export|btn-toggle-wb|status-dot|st-label", re.I)

for js in sorted(Path("custom-chat/static/js").glob("*.js")):

lines = js.read_text(encoding="utf-8", errors="ignore").splitlines()

hits = [i for i, l in enumerate(lines) if jpat.search(l)]

if hits:

print(f"[{js.name}]")

shown = set()

for h in hits:

for k in range(max(0, h - 1), min(len(lines), h + 3)):

if k not in shown:

shown.add(k)

print(f" L{k+1:3d}: {lines[k][:150]}")



print("\n=== 6. CEK FILE PREVIEW DI SERVER ===")

cands = sorted(set(

list(Path.home().glob("*preview*topbar*.html")) +

list(Path(".").glob("*preview*topbar*.html")) +

list(Path("/tmp").glob("*preview*topbar*.html"))

))

if cands:

for c in cands:

print(f" DITEMUKAN: {c} ({c.stat().st_size} bytes)")

else:

print(" Tidak ada file preview_topbar*.html di server.")

PY



echo "=== 7. ASET AKTIF DI CONTAINER :3000 ==="

curl -fsS "http://127.0.0.1:3000/" | grep -oE '(css|js)/[a-zA-Z0-9._-]+\?v=[0-9.]+' | sort -u

=== 1. STRUKTUR STATIC & VERSI ?v= ===

custom-chat/static/:

total 40

drwxr-xr-x 4 evankece325 evankece325 4096 Dec 20 02:31 .

drwxr-xr-x 4 evankece325 evankece325 4096 Dec 20 05:55 ..

drwxr-xr-x 2 evankece325 evankece325 4096 Dec 20 07:57 css

-rw-r--r-- 1 evankece325 evankece325 23773 Dec 20 07:57 index.html

drwxr-xr-x 2 evankece325 evankece325 4096 Dec 20 07:57 js



custom-chat/static/css/:

total 76

drwxr-xr-x 2 evankece325 evankece325 4096 Dec 20 07:57 .

drwxr-xr-x 4 evankece325 evankece325 4096 Dec 20 02:31 ..

-rw-r--r-- 1 evankece325 evankece325 29846 Dec 20 07:51 base.css

-rw-rw-r-- 1 evankece325 evankece325 16061 Dec 20 07:57 composer.css

-rw-r--r-- 1 evankece325 evankece325 8595 Dec 19 22:47 themes.css

-rw-r--r-- 1 evankece325 evankece325 5940 Dec 19 23:30 wave2.css



custom-chat/static/js/:

total 120

drwxr-xr-x 2 evankece325 evankece325 4096 Dec 20 07:57 .

drwxr-xr-x 4 evankece325 evankece325 4096 Dec 20 02:31 ..

-rw-r--r-- 1 evankece325 evankece325 41458 Dec 20 07:51 app.js

-rw-r--r-- 1 evankece325 evankece325 23098 Dec 20 02:08 chat.js

-rw-rw-r-- 1 evankece325 evankece325 20224 Dec 20 07:57 composer.js

-rw-r--r-- 1 evankece325 evankece325 24224 Dec 19 23:30 features.js

20: <link rel="stylesheet" href="/static/css/themes.css?v=2.5">

21: <link rel="stylesheet" href="/static/css/base.css?v=2.5">

22: <link rel="stylesheet" href="/static/css/wave2.css?v=2.5">

23: <link rel="stylesheet" href="/static/css/composer.css?v=2.5">

28: <script defer src="/static/js/chat.js?v=2.5"></script>

29: <script defer src="/static/js/features.js?v=2.5"></script>

30: <script defer src="/static/js/app.js?v=2.5"></script>

31: <script defer src="/static/js/composer.js?v=2.5"></script>

=== 2. MARKUP TOPBAR (index.html) ===

L140: <header class="topbar">

L141: <div class="topbar-left">

L142: <button id="btn-toggle-sb" class="icon-btn" title="Sidebar" type="button">☰</button>

L143: </div>

L144: <div class="topbar-center">

L145: <span id="active-title" class="active-title" title="Klik untuk ganti nama / pin / folder">Obrolan Baru</span>

L146: </div>

L147: <div class="topbar-right">

L148: <span class="status-dot" title="Status 9Router"><span id="dot-router" class="dot"></span><span class="st-label">9Router</span></span>

L149: <span id="dot-hermes-wrap" class="status-dot hidden" title="Status Hermes Agent"><span id="dot-hermes" class="dot"></span><span class="st-label">Hermes</span></span>

L150: <button id="btn-open-export" class="icon-btn" title="Export Obrolan" type="button">⤓</button>

L151: <button id="btn-toggle-wb" class="icon-btn" title="Workbench Drawer" type="button">◧</button>

L152: </div>

L153: </header>



=== 3. CSS TOPBAR & STATUS DOT ===

[base.css] (total=1083)

L 44: @media (prefers-reduced-motion: reduce) {

L265: .topbar {

L266: height: 54px;

L267: padding: 0 14px;

L268: display: flex;

L269: align-items: center;

L270: justify-content: space-between;

L271: gap: 10px;

L272: border-bottom: 1px solid var(--border);

L273: background: var(--surface);

L274: backdrop-filter: blur(var(--blur));

L275: -webkit-backdrop-filter: blur(var(--blur));

L276: flex-shrink: 0;

L277: }

L278: .topbar-left, .topbar-right { display: flex; align-items: center; gap: 6px; min-width: 0; }

L279: .topbar-center { display: flex; align-items: center; gap: 6px; min-width: 0; flex: 1; justify-content: center; }

L280: .active-title {

L281: font-size: 0.92rem;

L282: font-weight: 600;

L283: white-space: nowrap;

L284: overflow: hidden;

L285: text-overflow: ellipsis;

L286: max-width: 360px;

L287: cursor: pointer;

L288: }

L289: .status-dot {

L290: display: inline-flex;

L291: align-items: center;

L292: gap: 5px;

L293: padding: 4px 8px;

L294: border-radius: 99px;

L295: border: 1px solid var(--border);

L296: font-size: 0.72rem;

L297: color: var(--text-muted);

L298: white-space: nowrap;

L299: }

L300: .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--text-muted); }

L301: .dot.on { background: var(--ok); box-shadow: 0 0 6px var(--ok); }

L302: .dot.off { background: var(--danger); }

L606: @media (max-width: 960px) {

L614: .status-dot .st-label { display: none; }

L646: .topbar,

L647: .composer-area,

L648: .sb-footer {

L649: flex-shrink: 0;

L650: }

L707: @media (max-width: 960px) {

L744: @media (max-width: 640px) {

L745: /* Topbar lebih lega & titik status bersih tanpa oval kosong */

L746: .topbar {

L747: height: 50px;

L748: padding: 0 8px;

L749: gap: 4px;

L750: }

L751: .topbar-left,

L752: .topbar-right {

L753: gap: 4px;

L754: flex-shrink: 0;

L755: }

L756: .topbar .icon-btn {

L757: width: 34px;

L758: height: 34px;

L759: font-size: 0.96rem;

L760: }

L761: .active-title {

L762: font-size: 0.88rem;

L763: max-width: 100%;

L764: }

L765: .status-dot {

L766: padding: 0;

L767: border: none;

L768: background: transparent;

L769: gap: 0;

L770: width: 12px;

L771: height: 12px;

L772: justify-content: center;

L773: }

L1049: @media (max-width: 960px) {

L1057: @media (max-width: 640px) {

[composer.css] (total=714)

L605: @media (max-width: 640px) {

[wave2.css] (total=260)

L258: @media (max-width: 600px) {



=== 4. VARIABEL TEMA (themes.css) ===

[themes.css] (total=260)

L 1: :root,

L 2: [data-theme="natal"] {

L 3: --bg: #fdf6ef;

L 4: --bg-mesh: radial-gradient(circle at 12% 14%, rgba(196, 44, 58, 0.14), transparent 42%),

L 5: radial-gradient(circle at 86% 18%, rgba(28, 107, 74, 0.12), transparent 40%),

L 6: radial-gradient(circle at 50% 95%, rgba(212, 162, 76, 0.13), transparent 45%);

L 7: --surface: rgba(255, 250, 245, 0.76);

L 8: --surface-strong: rgba(255, 252, 248, 0.92);

L 9: --surface-hover: rgba(185, 42, 54, 0.08);

L 10: --border: rgba(145, 44, 52, 0.16);

L 11: --border-glow: rgba(212, 162, 76, 0.42);

L 12: --text: #2c191a;

L 13: --text-muted: #765254;

L 14: --accent: #b82936;

L 15: --accent-soft: rgba(184, 41, 54, 0.12);

L 16: --accent-text: #ffffff;

L 17: --accent-grad: linear-gradient(135deg, #b82936, #1d6b4c);

L 18: --danger: #b91c1c;

L 19: --ok: #1d6b4c;

L 20: --warn: #b45309;

L 21: --code-bg: #1e1819;

L 22: --shadow: 0 12px 34px rgba(74, 20, 24, 0.11);

L 23: --snow-opacity: 0.78;

L 24: }

L 25:

L 26: [data-theme="gelap"] {

L 27: --bg: #0b0d12;

L 28: --bg-mesh: radial-gradient(circle at 18% 12%, rgba(99, 102, 241, 0.14), transparent 40%),

L 29: radial-gradient(circle at 84% 82%, rgba(56, 189, 248, 0.10), transparent 42%);

L 30: --surface: rgba(20, 24, 33, 0.72);

L 31: --surface-strong: rgba(24, 29, 40, 0.92);

L 32: --surface-hover: rgba(255, 255, 255, 0.07);

L 33: --border: rgba(255, 255, 255, 0.11);

L 34: --border-glow: rgba(148, 163, 184, 0.28);

L 35: --text: #edf2f7;

L 36: --text-muted: #94a3b8;

L 37: --accent: #818cf8;

L 38: --accent-soft: rgba(129, 140, 248, 0.16);

L 39: --accent-text: #0b0d12;

L 40: --accent-grad: linear-gradient(135deg, #818cf8, #38bdf8);

L 41: --danger: #f87171;

L 42: --ok: #34d399;

L 43: --warn: #fbbf24;

L 44: --code-bg: #0f131b;

L 45: --shadow: 0 16px 40px rgba(0, 0, 0, 0.45);

L 46: --snow-opacity: 0;

L 47: }

L 48:

L 49: [data-theme="biru-muda"] {

L 50: --bg: #eef7ff;

L 51: --bg-mesh: radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.22), transparent 44%),

L 52: radial-gradient(circle at 88% 78%, rgba(99, 102, 241, 0.14), transparent 44%);

L 53: --surface: rgba(255, 255, 255, 0.68);

L 54: --surface-strong: rgba(255, 255, 255, 0.9);

L 55: --surface-hover: rgba(14, 165, 233, 0.1);

L 56: --border: rgba(14, 116, 144, 0.15);

L 57: --border-glow: rgba(56, 189, 248, 0.42);

L 58: --text: #0f273d;

L 59: --text-muted: #4b6b84;

L 60: --accent: #0284c7;

Daftar tema: L2: [data-theme="natal"] {; L26: [data-theme="gelap"] {; L49: [data-theme="biru-muda"] {; L72: [data-theme="claude"] {; L94: [data-theme="chatgpt-light"] {; L116: [data-theme="chatgpt-dark"] {; L138: [data-theme="gemini"] {; L161: [data-theme="midnight-cyan"] {; L184: [data-theme="matcha-sage"] {; L207: [data-theme="mocha-dark"] {; L230: [data-theme="sepia-paper"] {



=== 5. REFERENSI JS KE ID TOPBAR ===

[app.js]

L173: document.getElementById("btn-open-admin").classList.toggle("hidden", !isAdmin);

L174: document.getElementById("dot-hermes-wrap").classList.toggle("hidden", !isAdmin);

L175: if (!isAdmin) state.mode = "router";

L176: setModeUI(state.mode);

L199: state.models = d.router_models || [];

L200: setDot("dot-router", d.router_online);

L201: const sel1 = document.getElementById("model-select");

L202: const sel2 = document.getElementById("model-select-2");

L212: } catch (_) {

L213: setDot("dot-router", false);

L214: }

L215: }

L219: const d = await api("/api/status");

L220: setDot("dot-router", d.router_online);

L221: if (typeof d.hermes_online === "boolean") setDot("dot-hermes", d.hermes_online);

L222: const stBody = document.getElementById("wb-status-info");

L223: if (stBody) {

L329: state.activeLeafId = d.conversation.active_leaf_id;

L330: document.getElementById("active-title").textContent = d.conversation.title;

L331: window.Features.updateContextMeter(state.contextStats, d.conversation.summary_context);

L332: renderCurrentMessages(scrollToBottom);

L344: state.activeLeafId = d.conversation.active_leaf_id;

L345: document.getElementById("active-title").textContent = d.conversation.title;

L346: document.getElementById("persona-select").value = d.conversation.persona_id || "";

L347: if (d.conversation.mode === "hermes" && state.user.role === "admin") setModeUI("hermes");

L370: state.activeLeafId = null;

L371: document.getElementById("active-title").textContent = "Obrolan Baru";

L372: window.Features.updateContextMeter(state.contextStats, "");

L373: renderEmptyState();

L793:

L794: document.getElementById("btn-toggle-sb").addEventListener("click", () => {

L795: document.getElementById("app-shell").classList.toggle("sidebar-collapsed");

L796: });

L797: document.getElementById("btn-toggle-wb").addEventListener("click", () => {

L798: const sh = document.getElementById("app-shell");

L799: if (sh.classList.contains("workbench-open")) sh.classList.remove("workbench-open");

L811:

L812: document.getElementById("btn-open-export").addEventListener("click", () => window.Features.openExportModal());

L813: document.getElementById("btn-open-summary").addEventListener("click", () => window.Features.openSummaryModal());

L814: document.getElementById("btn-wb-summarize").addEventListener("click", () => window.Features.openSummaryModal());

L838:

L839: document.getElementById("active-title").addEventListener("click", () => {

L840: if (state.currentConvId) openConvActions(state.currentConvId);

L841: });

L892: closeModal("modal-conv");

L893: if (state.currentConvId === cid) document.getElementById("active-title").textContent = document.getElementById("conv-act-title").value.trim();

L894: loadConversations();

L895: } catch (err) { toast(err.message, true); }



=== 6. CEK FILE PREVIEW DI SERVER ===

Tidak ada file preview_topbar*.html di server.

=== 7. ASET AKTIF DI CONTAINER :3000 ===

css/base.css?v=2.5

css/composer.css?v=2.5

css/themes.css?v=2.5

css/wave2.css?v=2.5

js/app.js?v=2.5

js/chat.js?v=2.5

js/composer.js?v=2.5

js/features.js?v=2.5

root@evknz:/home/evankece325/homelab/ai-stack#











untuk nomer 2, saya saat ini sedang memakai handphone jadi mungkin tidak bisa. lalu file preview mana yang kamu maksud? apakah yang saya kirimkan ini?

Ya, file Preview Topbar evknz AI (3 Opsi).html itu persis file yang saya maksud — jadi sekarang tidak perlu menjalankan perintah nomor 2 lagi. Dari output server evknz, v2.5 sudah aktif penuh di container :3000 dengan 11 tema di themes.css, sehingga patch v2.6 bisa langsung dibangun di atasnya lewat file terpisah (topbar.css dan topbar.js) tanpa mengubah logika inti app.js.   
Preview Topbar evknz AI (3 Opsi).html

Perubahan di Patch v2.6 (Opsi 2 — Minimalist Clean)
Tata letak 3 kolom presisi (52px) memakai grid-template-columns: auto minmax(0, 1fr) auto agar stabil tanpa tumpang tindih di layar HP sempit maupun desktop, dengan judul terpotong rapi (ellipsis).   
Preview Topbar evknz AI (3 Opsi).html

Dropdown menu pada judul obrolan (Ganti Nama, Sematkan/Pin, Pindah Folder, dan Export Obrolan) dirender sebagai portal position: fixed di body sehingga tidak pernah terpotong oleh overflow: hidden atau keluar batas layar.   
Preview Topbar evknz AI (3 Opsi).html

Indikator status bersih tanpa efek glow kabur: tampil sebagai pill Online / Parsial / Offline di desktop dan lingkaran 30×30 di mobile, dengan popover detail 9Router (dan Hermes Agent khusus admin).   
Preview Topbar evknz AI (3 Opsi).html

Otomatis sinkron dengan semua 11 tema di themes.css menggunakan variabel tema asli plus color-mix() (fallback rgba), serta otomatis mendeteksi dan menyambungkan tombol + (Obrolan Baru) di desktop ke tombol asli di sidebar.

Semua ID hook app.js tetap utuh (#active-title, #dot-router, #dot-hermes-wrap, #dot-hermes, #btn-toggle-sb, #btn-open-export, #btn-toggle-wb) sehingga status live, modal rename/pin/folder, export, dan highlight aktif workbench tetap bekerja normal.

Langkah Pemasangan Patch v2.6
Terapkan patch topbar.css, topbar.js, update <header class="topbar">, dan bump ?v=2.6
Cadangan otomatis disimpan di _backups/v2.6-<timestamp>/ (kepemilikan file tetap dijaga milik user non-root meski dijalankan dari root):

Bash
cd /home/evankece325/homelab/ai-stack
python3 - <<'PY'
import os, re, shutil, time
from pathlib import Path

bak_dir = Path("_backups") / f"v2.6-{time.strftime('%Y%m%d%H%M%S')}"
bak_dir.mkdir(parents=True, exist_ok=True)
html_p = Path("custom-chat/static/index.html")
ref_stat = html_p.stat()

def backup(p: Path):
    if p.is_file():
        shutil.copy2(p, bak_dir / p.name)

def write_file(p: Path, content: str):
    backup(p)
    p.write_text(content, encoding="utf-8")
    os.chmod(p, 0o644)
    if os.geteuid() == 0:
        try:
            os.chown(p, ref_stat.st_uid, ref_stat.st_gid)
        except OSError:
            pass

# 1) topbar.css — Opsi 2 Minimalist Clean (3 kolom, 52px, theme-aware)
topbar_css = r"""/* === TOPBAR OPSI 2 — MINIMALIST CLEAN v2.6 === */
header.topbar.tb-opt2 {
  position: relative;
  z-index: 15;
  height: 52px;
  min-height: 52px;
  padding: 0 12px;
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto;
  align-items: center;
  gap: 8px;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  backdrop-filter: blur(14px) saturate(125%);
  -webkit-backdrop-filter: blur(14px) saturate(125%);
  flex-shrink: 0;
  box-sizing: border-box;
}

header.topbar.tb-opt2 .tb2-left,
header.topbar.tb-opt2 .tb2-right {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
  min-width: 0;
}

header.topbar.tb-opt2 .tb2-center {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 0;
  overflow: hidden;
}

/* Icon buttons */
header.topbar.tb-opt2 .tb2-icon-btn {
  width: 32px;
  height: 32px;
  padding: 0;
  border-radius: 9px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--text-muted);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  cursor: pointer;
  touch-action: manipulation;
  transition: background 0.14s ease, color 0.14s ease, border-color 0.14s ease;
}
header.topbar.tb-opt2 .tb2-icon-btn:hover {
  background: var(--surface-hover);
  color: var(--text);
}
header.topbar.tb-opt2 .tb2-icon-btn.is-active {
  background: var(--accent-soft);
  color: var(--accent);
  border-color: var(--border-glow);
}
header.topbar.tb-opt2 .tb2-icon-btn.hidden {
  display: none !important;
}
header.topbar.tb-opt2 .tb2-icon-btn svg {
  display: block;
  flex-shrink: 0;
  pointer-events: none;
}

/* Title dropdown button */
header.topbar.tb-opt2 .tb2-title-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  max-width: min(100%, 480px);
  min-width: 0;
  height: 34px;
  padding: 0 10px;
  border: 1px solid transparent;
  border-radius: 10px;
  background: transparent;
  color: var(--text);
  font-family: inherit;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  touch-action: manipulation;
  transition: background 0.14s ease, border-color 0.14s ease;
}
header.topbar.tb-opt2 .tb2-title-btn:hover,
header.topbar.tb-opt2 .tb2-title-btn.is-open {
  background: var(--surface-hover);
  border-color: var(--border);
}
header.topbar.tb-opt2 .active-title {
  display: block;
  min-width: 0;
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-size: 0.9rem;
  font-weight: 600;
  line-height: 1.3;
  color: inherit;
  cursor: pointer;
}
header.topbar.tb-opt2 .tb2-chev {
  display: inline-flex;
  align-items: center;
  color: var(--text-muted);
  flex-shrink: 0;
  transition: transform 0.18s ease;
  pointer-events: none;
}
header.topbar.tb-opt2 .tb2-title-btn.is-open .tb2-chev {
  transform: rotate(180deg);
}

/* Status badge pill */
header.topbar.tb-opt2 .tb2-status-badge {
  height: 30px;
  padding: 0 10px;
  border-radius: 999px;
  border: 1px solid var(--border);
  background: var(--surface-hover);
  color: var(--text-muted);
  font-family: inherit;
  font-size: 0.72rem;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  white-space: nowrap;
  cursor: pointer;
  touch-action: manipulation;
  transition: background 0.18s ease, color 0.18s ease, border-color 0.18s ease;
}
header.topbar.tb-opt2 .tb2-status-badge.is-ok {
  background: rgba(52, 211, 153, 0.14);
  background: color-mix(in srgb, var(--ok) 14%, transparent);
  border-color: rgba(52, 211, 153, 0.28);
  border-color: color-mix(in srgb, var(--ok) 30%, transparent);
  color: var(--ok);
}
header.topbar.tb-opt2 .tb2-status-badge.is-warn {
  background: rgba(251, 191, 36, 0.14);
  background: color-mix(in srgb, var(--warn) 15%, transparent);
  border-color: rgba(251, 191, 36, 0.30);
  border-color: color-mix(in srgb, var(--warn) 32%, transparent);
  color: var(--warn);
}
header.topbar.tb-opt2 .tb2-status-badge.is-off {
  background: rgba(248, 113, 113, 0.14);
  background: color-mix(in srgb, var(--danger) 15%, transparent);
  border-color: rgba(248, 113, 113, 0.30);
  border-color: color-mix(in srgb, var(--danger) 32%, transparent);
  color: var(--danger);
}
header.topbar.tb-opt2 .tb2-status-badge:hover,
header.topbar.tb-opt2 .tb2-status-badge.is-open {
  filter: brightness(1.06);
}

/* Crisp solid status LED (no blurry glow) */
.tb2-led {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  flex-shrink: 0;
  background: var(--text-muted);
  box-shadow: none;
  transition: background 0.18s ease;
}
.tb2-led.is-ok { background: var(--ok); }
.tb2-led.is-warn { background: var(--warn); }
.tb2-led.is-off { background: var(--danger); }

/* Hidden original hooks kept out of layout flow */
.tb2-native-hooks {
  position: fixed;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
  pointer-events: none;
}

/* Portal popover backdrop & cards */
.tb2-pop-backdrop {
  position: fixed;
  inset: 0;
  z-index: 57;
  background: transparent;
  opacity: 0;
  pointer-events: none;
}
.tb2-pop-backdrop.is-open {
  opacity: 1;
  pointer-events: auto;
}

.tb2-popover {
  position: fixed;
  z-index: 58;
  min-width: 224px;
  max-width: calc(100vw - 20px);
  padding: 7px;
  border-radius: 14px;
  border: 1px solid var(--border-glow);
  background: var(--surface-strong);
  color: var(--text);
  box-shadow: var(--shadow);
  backdrop-filter: blur(20px) saturate(135%);
  -webkit-backdrop-filter: blur(20px) saturate(135%);
  box-sizing: border-box;
  opacity: 0;
  pointer-events: none;
  transform: translateY(-4px) scale(0.98);
  transition: opacity 0.14s ease, transform 0.16s cubic-bezier(0.22, 1, 0.36, 1);
}
.tb2-popover.is-open {
  opacity: 1;
  pointer-events: auto;
  transform: translateY(0) scale(1);
}
.tb2-pop-title {
  font-size: 0.68rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.055em;
  color: var(--text-muted);
  padding: 4px 9px 6px;
}
.tb2-pop-status-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 7px 9px;
  border-radius: 9px;
  font-size: 0.8rem;
}
.tb2-pop-status-row + .tb2-pop-status-row {
  margin-top: 2px;
}
.tb2-pop-status-left {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
}
.tb2-pop-status-val {
  font-size: 0.73rem;
  color: var(--text-muted);
  white-space: nowrap;
}
.tb2-pop-status-val.is-ok { color: var(--ok); }
.tb2-pop-status-val.is-off { color: var(--danger); }

.tb2-pop-item {
  width: 100%;
  box-sizing: border-box;
  border: none;
  border-radius: 9px;
  padding: 9px 10px;
  background: transparent;
  color: var(--text);
  font-family: inherit;
  font-size: 0.82rem;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 9px;
  text-align: left;
  cursor: pointer;
  touch-action: manipulation;
  transition: background 0.12s ease;
}
.tb2-pop-item:hover {
  background: var(--surface-hover);
}
.tb2-pop-item svg {
  display: block;
  flex-shrink: 0;
  color: var(--text-muted);
}
.tb2-pop-divider {
  height: 1px;
  margin: 4px 6px;
  background: var(--border);
}

.tb2-mini-toast {
  position: fixed;
  top: 62px;
  left: 50%;
  transform: translateX(-50%) translateY(-6px);
  z-index: 65;
  max-width: calc(100vw - 24px);
  padding: 8px 14px;
  border-radius: 999px;
  border: 1px solid var(--border-glow);
  background: var(--surface-strong);
  color: var(--text);
  font-size: 0.78rem;
  font-weight: 500;
  box-shadow: var(--shadow);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.18s ease, transform 0.18s ease;
}
.tb2-mini-toast.is-show {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}

/* Mobile rules (<= 640px) */
@media (max-width: 640px) {
  header.topbar.tb-opt2 {
    height: 52px;
    min-height: 52px;
    padding: 0 8px;
    gap: 6px;
  }
  header.topbar.tb-opt2 .tb2-desktop-only {
    display: none !important;
  }
  header.topbar.tb-opt2 .tb2-icon-btn {
    width: 34px;
    height: 34px;
  }
  header.topbar.tb-opt2 .tb2-title-btn {
    max-width: 100%;
    padding: 0 8px;
  }
  header.topbar.tb-opt2 .active-title {
    font-size: 0.88rem;
  }
  header.topbar.tb-opt2 .tb2-status-badge {
    width: 30px;
    height: 30px;
    padding: 0;
    justify-content: center;
  }
  header.topbar.tb-opt2 .tb2-status-label {
    display: none;
  }
  .tb2-pop-item {
    padding: 10px 11px;
    font-size: 0.86rem;
  }
}
"""
write_file(Path("custom-chat/static/css/topbar.css"), topbar_css)
print("[OK] topbar.css ditulis")

# 2) topbar.js — Portal dropdown judul, popover status live, sync workbench & new chat
topbar_js = r"""/* === TOPBAR OPSI 2 — MINIMALIST CLEAN v2.6 === */
(function () {
  "use strict";

  const ICONS = {
    pencil: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M17 3a2.85 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/></svg>',
    pin: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="12" x2="12" y1="17" y2="22"/><path d="M5 17h14v-1.76a2 2 0 0 0-1.11-1.79l-1.78-.9A2 2 0 0 1 15 10.76V6h1a2 2 0 0 0 0-4H8a2 2 0 0 0 0 4h1v4.76a2 2 0 0 1-1.11 1.79l-1.78.9A2 2 0 0 0 5 15.24Z"/></svg>',
    folder: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 20a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.9a2 2 0 0 1-1.69-.9L9.6 3.9A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13a2 2 0 0 0 2 2Z"/></svg>',
    download: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>',
  };

  function init() {
    const titleBtn = document.getElementById("tb2-title-btn");
    const activeTitle = document.getElementById("active-title");
    const statusBtn = document.getElementById("tb2-status-btn");
    const dotRouter = document.getElementById("dot-router");
    const dotHermesWrap = document.getElementById("dot-hermes-wrap");
    const dotHermes = document.getElementById("dot-hermes");
    const exportHook = document.getElementById("btn-open-export");
    const wbBtn = document.getElementById("btn-toggle-wb");
    const appShell = document.getElementById("app-shell");
    const newChatBtn = document.getElementById("tb2-new-chat");

    if (!titleBtn || !activeTitle || !statusBtn) return;

    // Build body-level portal elements (never clipped by overflow:hidden)
    const backdrop = document.createElement("div");
    backdrop.className = "tb2-pop-backdrop";
    backdrop.setAttribute("aria-hidden", "true");

    const menuPop = document.createElement("div");
    menuPop.id = "tb2-title-pop";
    menuPop.className = "tb2-popover";
    menuPop.setAttribute("role", "menu");
    menuPop.innerHTML = `
      <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="conv">${ICONS.pencil}<span>Ganti Nama</span></button>
      <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="conv">${ICONS.pin}<span>Sematkan (Pin)</span></button>
      <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="conv">${ICONS.folder}<span>Pindah Folder</span></button>
      <div class="tb2-pop-divider"></div>
      <button type="button" class="tb2-pop-item" role="menuitem" data-tb2-act="export">${ICONS.download}<span>Export Obrolan</span></button>
    `;

    const statusPop = document.createElement("div");
    statusPop.id = "tb2-status-pop";
    statusPop.className = "tb2-popover";
    statusPop.setAttribute("role", "dialog");
    statusPop.setAttribute("aria-label", "Status Layanan");

    const miniToast = document.createElement("div");
    miniToast.className = "tb2-mini-toast";
    miniToast.setAttribute("role", "status");

    document.body.appendChild(backdrop);
    document.body.appendChild(menuPop);
    document.body.appendChild(statusPop);
    document.body.appendChild(miniToast);

    let toastTimer = null;
    function showNote(msg) {
      miniToast.textContent = msg;
      miniToast.classList.add("is-show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => miniToast.classList.remove("is-show"), 2300);
    }

    let openKind = null; // "menu" | "status" | null
    let bypassTitleCapture = false;

    function positionPopover(anchor, pop, align) {
      const rect = anchor.getBoundingClientRect();
      const pad = 10;
      const maxW = Math.max(180, window.innerWidth - pad * 2);
      const pw = Math.min(pop.offsetWidth || 228, maxW);
      let left = align === "right" ? rect.right - pw : rect.left + rect.width / 2 - pw / 2;
      left = Math.max(pad, Math.min(left, window.innerWidth - pw - pad));
      const top = Math.max(pad, Math.min(rect.bottom + 8, window.innerHeight - 120));
      pop.style.left = `${left}px`;
      pop.style.top = `${top}px`;
    }

    function closeAll() {
      openKind = null;
      backdrop.classList.remove("is-open");
      menuPop.classList.remove("is-open");
      statusPop.classList.remove("is-open");
      titleBtn.classList.remove("is-open");
      titleBtn.setAttribute("aria-expanded", "false");
      statusBtn.classList.remove("is-open");
      statusBtn.setAttribute("aria-expanded", "false");
    }

    function toggle(kind) {
      if (openKind === kind) {
        closeAll();
        return;
      }
      closeAll();
      openKind = kind;
      backdrop.classList.add("is-open");
      if (kind === "menu") {
        titleBtn.classList.add("is-open");
        titleBtn.setAttribute("aria-expanded", "true");
        positionPopover(titleBtn, menuPop, "center");
        requestAnimationFrame(() => {
          if (openKind === "menu") menuPop.classList.add("is-open");
        });
      } else {
        syncStatus();
        statusBtn.classList.add("is-open");
        statusBtn.setAttribute("aria-expanded", "true");
        positionPopover(statusBtn, statusPop, "right");
        requestAnimationFrame(() => {
          if (openKind === "status") statusPop.classList.add("is-open");
        });
      }
    }

    // Intercept title button click in capture phase so app.js opens only via menu
    titleBtn.addEventListener("click", (e) => {
      if (bypassTitleCapture) return;
      e.preventDefault();
      e.stopPropagation();
      toggle("menu");
    }, true);

    statusBtn.addEventListener("click", (e) => {
      e.preventDefault();
      e.stopPropagation();
      toggle("status");
    });

    backdrop.addEventListener("click", closeAll);

    menuPop.addEventListener("click", (e) => {
      const item = e.target.closest("[data-tb2-act]");
      if (!item) return;
      const act = item.getAttribute("data-tb2-act");
      closeAll();
      if (act === "export") {
        if (exportHook) exportHook.click();
        return;
      }
      if (act === "conv") {
        bypassTitleCapture = true;
        try {
          activeTitle.click();
        } finally {
          bypassTitleCapture = false;
        }
        setTimeout(() => {
          const modal = document.getElementById("modal-conv");
          if (modal && modal.classList.contains("hidden")) {
            showNote("Kirim pesan dulu untuk mengelola obrolan ini.");
          }
        }, 220);
      }
    });

    document.addEventListener("keydown", (e) => {
      if (e.key === "Escape" && openKind) {
        e.preventDefault();
        closeAll();
      }
    });

    window.addEventListener("resize", () => {
      if (openKind === "menu") positionPopover(titleBtn, menuPop, "center");
      else if (openKind === "status") positionPopover(statusBtn, statusPop, "right");
    }, { passive: true });

    // Live status synchronization from hidden #dot-router / #dot-hermes hooks
    function readDotState(el) {
      if (!el) return "loading";
      if (el.classList.contains("on")) return "ok";
      if (el.classList.contains("off")) return "off";
      return "loading";
    }

    function statusText(st) {
      if (st === "ok") return "Terhubung";
      if (st === "off") return "Terputus";
      return "Memeriksa...";
    }

    function syncStatus() {
      const rSt = readDotState(dotRouter);
      const hVisible = Boolean(dotHermesWrap && !dotHermesWrap.classList.contains("hidden"));
      const hSt = readDotState(dotHermes);

      let combo = "loading";
      let comboLabel = "Cek...";
      if (!hVisible) {
        combo = rSt;
        comboLabel = rSt === "ok" ? "Online" : (rSt === "off" ? "Offline" : "Cek...");
      } else {
        if (rSt === "ok" && hSt === "ok") {
          combo = "ok"; comboLabel = "Online";
        } else if (rSt === "off" && hSt === "off") {
          combo = "off"; comboLabel = "Offline";
        } else if (rSt === "off" || hSt === "off") {
          combo = "warn"; comboLabel = "Parsial";
        } else if (rSt === "ok" || hSt === "ok") {
          combo = "ok"; comboLabel = "Online";
        }
      }

      statusBtn.classList.remove("is-ok", "is-warn", "is-off", "is-loading");
      statusBtn.classList.add(`is-${combo}`);
      statusBtn.title = hVisible
        ? `9Router: ${statusText(rSt)} · Hermes: ${statusText(hSt)}`
        : `9Router: ${statusText(rSt)}`;

      const led = statusBtn.querySelector(".tb2-led");
      if (led) led.className = `tb2-led is-${combo}`;
      const lbl = statusBtn.querySelector(".tb2-status-label");
      if (lbl) lbl.textContent = comboLabel;

      const hRow = hVisible
        ? `<div class="tb2-pop-status-row">
             <span class="tb2-pop-status-left"><span class="tb2-led is-${hSt}"></span>Hermes Agent</span>
             <span class="tb2-pop-status-val is-${hSt}">${statusText(hSt)}</span>
           </div>`
        : "";
      statusPop.innerHTML = `
        <div class="tb2-pop-title">Status Layanan</div>
        <div class="tb2-pop-status-row">
          <span class="tb2-pop-status-left"><span class="tb2-led is-${rSt}"></span>9Router</span>
          <span class="tb2-pop-status-val is-${rSt}">${statusText(rSt)}</span>
        </div>
        ${hRow}
      `;
    }

    const stObserver = new MutationObserver(syncStatus);
    if (dotRouter) stObserver.observe(dotRouter, { attributes: true, attributeFilter: ["class"] });
    if (dotHermes) stObserver.observe(dotHermes, { attributes: true, attributeFilter: ["class"] });
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 133 dari 151
FILE-INI          : part_133_dari_151.md
KATA-GLOBAL       : #564,823 s.d. #569,421 dari 650,101 kata
SHA256-ISI        : c2dfd19783c8
ID-KELUAR         : [BATAS-133]  --> cocokkan dengan ID-MASUK di awal part_134_dari_151.md
BERLANJUT-KE      : part_134_dari_151.md (dimulai di kata global #569,422)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... { attributes: true, attributeFilter: ["class"] }); if (dotHermes) stObserver.observe(dotHermes, { attributes: true, attributeFilter: ["class"] });"
AWAL-BAGIAN-BARU  : "if (dotHermesWrap) stObserver.observe(dotHermesWrap, { attributes: true, attributeFilter: ["class"] }); syncStatus(); // Sync workbench active highlight ..."
=============================================================== -->
