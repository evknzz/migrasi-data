<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 127 dari 151
FILE-INI          : part_127_dari_151.md
KATA-GLOBAL       : #537,754 s.d. #542,339 dari 650,101 kata (4,586 kata)
SHA256-ISI        : 0bc109bb5d3d
ID-MASUK          : [BATAS-126]  <-- cocokkan dengan ID-KELUAR di akhir part_126_dari_151.md
TERSAMBUNG-DARI   : part_126_dari_151.md (berakhir di kata global #537,753)
AKHIR-BAGIAN-LALU : "... Bug utama di tangkapan layar terbaru terlihat jelas jika dibandingkan dengan dua tangkapan layar sebelumnya:"
AWAL-BAGIAN-INI   : "Saat isi chat masih pendek, footer profil Shota / ADMIN di kiri bawah dan seluruh ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Saat isi chat masih pendek, footer profil Shota / ADMIN di kiri bawah dan seluruh bar input (termasuk Chat Cepat, Agent, dropdown model, dan tombol kirim) masih tampil utuh.   
image_f479d4.jpg

Saat percakapan mulai tinggi, Shota / ADMIN hilang dari kiri bawah dan baris bawah kotak input ikut terpotong.   
Screenshot 2026-12-20 015810.jpg

Saat balasan Hermes tentang rotasi Bumi makin panjang, seluruh kotak input terdorong keluar layar bawah dan baris terakhir teks ikut terpotong di ...pergantian siang-malam, terbit dan, sementara topbar tetap diam di atas.   
image_f4e5d8.jpg

Ini pola klasik overflow flexbox/viewport di CSS: container luar memakai min-height: 100vh (bukan tinggi terkunci height: 100vh / 100dvh + overflow: hidden), dan/atau area daftar pesan belum punya min-height: 0 serta overflow-y: auto. Akibatnya, area chat memanjang melewati tinggi layar alih-alih menggulir (scroll) di dalam bingkai — sekaligus menarik tinggi sidebar (karena perilaku default flex align-items: stretch), sehingga Shota / ADMIN dan kotak input sama-sama terdorong ke bawah viewport.

Supaya patch yang saya berikan nanti tepat sasaran (tanpa menebak nama class/selector CSS), kita ambil potongan relevan CSS, HTML, JS, dan backend dulu sekaligus lanjutkan uji sisa model untuk fallback 9Router.

Langkah Lanjutan
Inspeksi mount Docker, aturan CSS layout, serta baris Stream terputus & badge model di custom-chat
Perintah ini read-only dan tidak membaca file .env maupun API key, jadi aman ditempel utuh ke sini:

Bash
cd /home/evankece325/homelab/ai-stack

echo "=== MOUNT & STRUKTUR CUSTOM-CHAT ==="
docker inspect --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} ({{.Type}}){{"\n"}}{{end}}' custom-chat
find custom-chat -maxdepth 3 -not -path '*/.*' -not -path '*/__pycache__*' -not -path '*/data*' | sort

echo "=== DIAGNOSTIK CSS, HTML, JS, BACKEND ==="
python3 - <<'PY'
import re
from pathlib import Path

root = Path("custom-chat")
skip = {"node_modules", ".venv", "venv", "__pycache__", "data"}

def iter_files(ext):
    for p in sorted(root.rglob(f"*{ext}")):
        if not any(part in skip for part in p.parts):
            yield p

print("\n-- CSS LAYOUT RULES --")
css_pat = re.compile(
    r"100d?vh|overflow|flex-direction|display:\s*(flex|grid)|min-height|max-height|"
    r"height:\s*(100%|calc|100d?vh|auto)|position:\s*(fixed|sticky)|align-items:\s*stretch",
    re.I,
)
for css in iter_files(".css"):
    lines = css.read_text(encoding="utf-8", errors="ignore").splitlines()
    print(f"[{css}] lines={len(lines)}")
    count = 0
    for i, line in enumerate(lines, 1):
        if css_pat.search(line):
            sel = ""
            for j in range(i - 1, max(0, i - 10) - 1, -1):
                if "{" in lines[j]:
                    sel = lines[j].strip()[:70]
                    break
            print(f"  L{i:3d} ({sel}) | {line.strip()[:115]}")
            count += 1
            if count >= 80:
                print("  ... (terpotong di 80 baris)")
                break

print("\n-- HTML SHELL & CACHE BUST (?v=) --")
html_pat = re.compile(
    r"v=\d|class=\"[^\"]*(app|shell|layout|sidebar|main|chat|msg|message|composer|input|foot|head|wrap|scroll|panel|content)|"
    r"<(main|aside|header|footer|textarea)|id=\"(chat|msg|messages|sidebar|composer|input|app|scroll)",
    re.I,
)
for html in iter_files(".html"):
    lines = html.read_text(encoding="utf-8", errors="ignore").splitlines()
    print(f"[{html}] lines={len(lines)}")
    for i, line in enumerate(lines, 1):
        if html_pat.search(line):
            print(f"  L{i:3d}: {line.strip()[:140]}")

print("\n-- BACKEND: Stream terputus / timeout / model --")
py_pat = re.compile(r"Stream terputus|Upstream |timeout|actual_model|used_model|fallback|response_model|model_used|\"model\"", re.I)
for pyf in iter_files(".py"):
    lines = pyf.read_text(encoding="utf-8", errors="ignore").splitlines()
    hits = [i for i, l in enumerate(lines, 1) if py_pat.search(l)]
    if hits:
        print(f"[{pyf}]")
        shown = set()
        for h in hits[:15]:
            for k in range(max(1, h - 1), min(len(lines), h + 2) + 1):
                if k not in shown:
                    shown.add(k)
                    print(f"  L{k:3d}: {lines[k-1][:140]}")

print("\n-- JS: badge panah / scroll / error --")
js_pat = re.compile(r"→|\\u2192|Stream terputus|scrollTop|scrollIntoView|scrollHeight|model_used|used_model|actual|fallback|upstream", re.I)
for jsf in iter_files(".js"):
    lines = jsf.read_text(encoding="utf-8", errors="ignore").splitlines()
    hits = [i for i, l in enumerate(lines, 1) if js_pat.search(l)]
    if hits:
        print(f"[{jsf}]")
        for h in hits[:30]:
            print(f"  L{h:3d}: {lines[h-1].strip()[:140]}")
PY
Verifikasi: Terminal menampilkan tipe mount volume custom-chat, daftar file, aturan CSS bertanda height/overflow/flex, struktur HTML shell, serta baris kode terkait Stream terputus dan tanda panah →.

Uji sisa model (mmf/*, oc/*, dan gemini/*) untuk Combo auto-fallback 9Router & opsi model Hermes
Pengujian ini memakai oc/subq-savant-1.4-free sebagai pembanding kecepatan (timeout 10 detik per model agar cepat selesai):

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
models = [
    "oc/subq-savant-1.4-free",
    "mmf/mimo-auto",
    "oc/big-pickle",
    "oc/mimo-v2.6-flash-free",
    "oc/deepseek-v4.1-flash-free",
    "oc/iceman-free",
    "oc/nemotron-3.5-super-vl-free",
    "oc/jev-1.13-free",
    "oc/nemotron-3.5-lightning-free",
    "oc/hy4-flash-free",
    "oc/muse-ember-1.1-free",
    "oc/flint-v1.1-free",
    "gemini/gemini-3.5-flash-lite",
    "gemini/gemini-3.1-flash-lite-preview",
    "gemini/gemini-3-flash-preview",
    "gemini/gemini-3.6-flash",
    "gemini/gemma-4-31b-it",
    "gemini/gemini-3.1-pro-preview",
]

ok_list = []
for m in models:
    t0 = time.time()
    req = urllib.request.Request(
        "http://9router:20128/v1/chat/completions",
        data=json.dumps({
            "model": m,
            "messages": [{"role": "user", "content": "balas 1 kata: OK"}],
            "stream": False,
        }).encode("utf-8"),
        headers={"Authorization": f"Bearer {rk}", "Content-Type": "application/json"},
    )
    try:
        with urllib.request.urlopen(req, timeout=10) as r:
            ms = int((time.time() - t0) * 1000)
            msg = json.loads(r.read().decode("utf-8", "ignore")).get("choices", [{}])[0].get("message", {})
            txt = (msg.get("content") or msg.get("reasoning_content") or "").strip().replace("\n", " ")[:60]
            tag = "OK"
            ok_list.append((ms, m))
    except urllib.error.HTTPError as e:
        ms = int((time.time() - t0) * 1000)
        tag = f"HTTP {e.code}"
        txt = e.read().decode("utf-8", "ignore").replace("\n", " ")[:110]
    except Exception as e:
        ms = int((time.time() - t0) * 1000)
        tag = "FAIL"
        txt = f"{type(e).__name__}: {e}"
    print(f"{tag:8s} {ms:5d}ms  {m:36s}  {txt}", flush=True)

print("\n=== MODEL SIAP PAKAI (URUT TERCEPAT) ===")
for ms, m in sorted(ok_list):
    print(f"  {ms:5d}ms  {m}")
PY
Verifikasi: Bagian akhir MODEL SIAP PAKAI mencetak daftar model OK urut dari latensi terendah beserta perbandingan terhadap oc/subq-savant-1.4-free.

Tempelkan hasil langkah 1 dan bagian MODEL SIAP PAKAI dari langkah 2 ke sini — saya langsung buatkan satu patch tepat untuk:

Mengunci layout evknz AI agar area chat bisa di-scroll rapi sementara kotak input dan Shota / ADMIN selalu menempel di bawah layar.   
image_f479d4.jpg
+ 1

Merapikan pesan ⚠ Stream terputus: (agar menampilkan jenis/alasan error saat timeout) serta badge oc/subq-savant-1.4-free → subq-savant-1.4-free agar tidak terlihat seperti fallback palsu.   
Screenshot 2026-12-20 015810.jpg

Menyusun urutan model Combo 9Router dan default model Hermes yang paling cepat dan stabil.

root@evknz:/home/evankece325/homelab/ai-stack# cd /home/evankece325/homelab/ai-stack



echo "=== MOUNT & STRUKTUR CUSTOM-CHAT ==="

docker inspect --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} ({{.Type}}){{"\n"}}{{end}}' custom-chat

find custom-chat -maxdepth 3 -not -path '*/.*' -not -path '*/__pycache__*' -not -path '*/data*' | sort



echo "=== DIAGNOSTIK CSS, HTML, JS, BACKEND ==="

python3 - <<'PY'

import re

from pathlib import Path



root = Path("custom-chat")

skip = {"node_modules", ".venv", "venv", "__pycache__", "data"}



def iter_files(ext):

for p in sorted(root.rglob(f"*{ext}")):

if not any(part in skip for part in p.parts):

yield p



print("\n-- CSS LAYOUT RULES --")

css_pat = re.compile(

r"100d?vh|overflow|flex-direction|display:\s*(flex|grid)|min-height|max-height|"

r"height:\s*(100%|calc|100d?vh|auto)|position:\s*(fixed|sticky)|align-items:\s*stretch",

re.I,

)

for css in iter_files(".css"):

lines = css.read_text(encoding="utf-8", errors="ignore").splitlines()

print(f"[{css}] lines={len(lines)}")

count = 0

for i, line in enumerate(lines, 1):

if css_pat.search(line):

sel = ""

for j in range(i - 1, max(0, i - 10) - 1, -1):

if "{" in lines[j]:

sel = lines[j].strip()[:70]

break

print(f" L{i:3d} ({sel}) | {line.strip()[:115]}")

count += 1

if count >= 80:

print(" ... (terpotong di 80 baris)")

break



print("\n-- HTML SHELL & CACHE BUST (?v=) --")

html_pat = re.compile(

r"v=\d|class=\"[^\"]*(app|shell|layout|sidebar|main|chat|msg|message|composer|input|foot|head|wrap|scroll|panel|content)|"

r"<(main|aside|header|footer|textarea)|id=\"(chat|msg|messages|sidebar|composer|input|app|scroll)",

re.I,

)

for html in iter_files(".html"):

lines = html.read_text(encoding="utf-8", errors="ignore").splitlines()

print(f"[{html}] lines={len(lines)}")

for i, line in enumerate(lines, 1):

if html_pat.search(line):

print(f" L{i:3d}: {line.strip()[:140]}")



print("\n-- BACKEND: Stream terputus / timeout / model --")

py_pat = re.compile(r"Stream terputus|Upstream |timeout|actual_model|used_model|fallback|response_model|model_used|\"model\"", re.I)

for pyf in iter_files(".py"):

lines = pyf.read_text(encoding="utf-8", errors="ignore").splitlines()

hits = [i for i, l in enumerate(lines, 1) if py_pat.search(l)]

if hits:

print(f"[{pyf}]")

shown = set()

for h in hits[:15]:

for k in range(max(1, h - 1), min(len(lines), h + 2) + 1):

if k not in shown:

shown.add(k)

print(f" L{k:3d}: {lines[k-1][:140]}")



print("\n-- JS: badge panah / scroll / error --")

js_pat = re.compile(r"→|\\u2192|Stream terputus|scrollTop|scrollIntoView|scrollHeight|model_used|used_model|actual|fallback|upstream", re.I)

for jsf in iter_files(".js"):

lines = jsf.read_text(encoding="utf-8", errors="ignore").splitlines()

hits = [i for i, l in enumerate(lines, 1) if js_pat.search(l)]

if hits:

print(f"[{jsf}]")

for h in hits[:30]:

print(f" L{h:3d}: {lines[h-1].strip()[:140]}")

PY

=== MOUNT & STRUKTUR CUSTOM-CHAT ===

/home/evankece325/homelab/ai-stack/data/hermes -> /hermes-data (bind)

/home/evankece325/homelab/ai-stack/data/custom-chat -> /app/data (bind)



custom-chat

custom-chat/app

custom-chat/app/auth.py

custom-chat/app/chat.py

custom-chat/app/db.py

custom-chat/app/exports.py

custom-chat/app/__init__.py

custom-chat/app/skills.py

custom-chat/app/uploads.py

custom-chat/Dockerfile

custom-chat/main.py

custom-chat/requirements.txt

custom-chat/static

custom-chat/static/css

custom-chat/static/css/base.css

custom-chat/static/css/themes.css

custom-chat/static/css/wave2.css

custom-chat/static/index.html

custom-chat/static/js

custom-chat/static/js/app.js

custom-chat/static/js/chat.js

custom-chat/static/js/features.js

=== DIAGNOSTIK CSS, HTML, JS, BACKEND ===



-- CSS LAYOUT RULES --

[custom-chat/static/css/base.css] lines=615

L 2 (html, body { height: 100%; margin: 0; padding: 0; }) | html, body { height: 100%; margin: 0; padding: 0; }

L 9 (body {) | overflow: hidden;

L 23 (.snow-layer {) | position: fixed;

L109 (.auth-wrap {) | height: 100%;

L110 (.auth-wrap {) | display: flex;

L114 (.auth-wrap {) | overflow-y: auto;

L116 (.auth-theme-btn { position: fixed; top: 16px; right: 16px; z-index: 5;) | .auth-theme-btn { position: fixed; top: 16px; right: 16px; z-index: 5; }

L136 (.auth-header { display: flex; align-items: center; gap: 12px; margin-b) | .auth-header { display: flex; align-items: center; gap: 12px; margin-bottom: 18px; }

L139 (.auth-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; ) | .auth-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; padding: 4px; border-radius: 12px; background

L154 (.divider { display: flex; align-items: center; gap: 10px; margin: 14px) | .divider { display: flex; align-items: center; gap: 10px; margin: 14px 0; color: var(--text-muted); font-size: 0.76

L161 (.app-shell {) | display: grid;

L163 (.app-shell {) | height: 100%;

L172 (.sidebar {) | display: flex;

L173 (.sidebar {) | flex-direction: column;

L174 (.sidebar {) | overflow: hidden;

L180 (.sb-top { padding: 14px 12px 10px; display: flex; align-items: center;) | .sb-top { padding: 14px 12px 10px; display: flex; align-items: center; justify-content: space-between; gap: 8px; }

L181 (.sb-brand { display: flex; align-items: center; gap: 9px; font-weight:) | .sb-brand { display: flex; align-items: center; gap: 9px; font-weight: 700; font-size: 0.96rem; white-space: nowrap

L182 (.sb-actions { padding: 0 12px 10px; display: flex; gap: 6px; }) | .sb-actions { padding: 0 12px 10px; display: flex; gap: 6px; }

L186 (.sb-section-title {) | display: flex;

L195 (.folder-chips { display: flex; flex-wrap: wrap; gap: 5px; padding: 0 1) | .folder-chips { display: flex; flex-wrap: wrap; gap: 5px; padding: 0 12px 8px; }

L209 (.conv-list { flex: 1; overflow-y: auto; padding: 4px 8px 10px; }) | .conv-list { flex: 1; overflow-y: auto; padding: 4px 8px 10px; }

L211 (.conv-item {) | display: flex;

L223 (.conv-title { flex: 1; overflow: hidden; text-overflow: ellipsis; whit) | .conv-title { flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

L241 (.sb-footer {) | display: flex;

L246 (.user-chip { display: flex; align-items: center; gap: 8px; min-width: ) | .user-chip { display: flex; align-items: center; gap: 8px; min-width: 0; flex: 1; }

L252 (.avatar {) | display: flex;

L260 (.user-name { font-size: 0.83rem; font-weight: 600; white-space: nowrap) | .user-name { font-size: 0.83rem; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;

L264 (.main-pane { display: flex; flex-direction: column; height: 100%; min-) | .main-pane { display: flex; flex-direction: column; height: 100%; min-width: 0; position: relative; }

L268 (.topbar {) | display: flex;

L278 (.topbar-left, .topbar-right { display: flex; align-items: center; gap:) | .topbar-left, .topbar-right { display: flex; align-items: center; gap: 6px; min-width: 0; }

L279 (.topbar-center { display: flex; align-items: center; gap: 6px; min-wid) | .topbar-center { display: flex; align-items: center; gap: 6px; min-width: 0; flex: 1; justify-content: center; }

L284 (.active-title {) | overflow: hidden;

L285 (.active-title {) | text-overflow: ellipsis;

L305 (.messages-scroll { flex: 1; overflow-y: auto; padding: 24px 18px 20px;) | .messages-scroll { flex: 1; overflow-y: auto; padding: 24px 18px 20px; }

L306 (.messages-inner { max-width: 840px; margin: 0 auto; display: flex; fle) | .messages-inner { max-width: 840px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }

L316 (.starter-grid { display: grid; grid-template-columns: repeat(2, minmax) | .starter-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }

L330 (.msg-row { display: flex; flex-direction: column; gap: 6px; }) | .msg-row { display: flex; flex-direction: column; gap: 6px; }

L343 (.msg-assistant-wrap { display: flex; align-items: flex-start; gap: 11p) | .msg-assistant-wrap { display: flex; align-items: flex-start; gap: 11px; }

L351 (.msg-ai-avatar {) | display: flex;

L377 (.code-block-wrap {) | overflow: hidden;

L382 (.code-block-head {) | display: flex;

L390 (.code-block-btns { display: flex; gap: 6px; }) | .code-block-btns { display: flex; gap: 6px; }

L401 (.code-block-wrap pre { margin: 0; padding: 13px 14px; overflow-x: auto) | .code-block-wrap pre { margin: 0; padding: 13px 14px; overflow-x: auto; font-size: 0.84rem; line-height: 1.5; color

L413 (.thinking-body { margin-top: 6px; white-space: pre-wrap; color: var(--) | .thinking-body { margin-top: 6px; white-space: pre-wrap; color: var(--text-muted); max-height: 220px; overflow-y: a

L416 (.msg-meta {) | display: flex;

L443 (.compare-grid { display: grid; grid-template-columns: repeat(2, minmax) | .compare-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }

L466 (.composer-input {) | min-height: 44px;

L467 (.composer-input {) | max-height: 200px;

L472 (.composer-bar {) | display: flex;

L478 (.composer-left, .composer-right { display: flex; align-items: center; ) | .composer-left, .composer-right { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }

L519 (.workbench {) | display: flex;

L520 (.workbench {) | flex-direction: column;

L521 (.workbench {) | overflow: hidden;

L527 (.wb-tabs { display: flex; align-items: center; gap: 4px; padding: 10px) | .wb-tabs { display: flex; align-items: center; gap: 4px; padding: 10px 10px 8px; border-bottom: 1px solid var(--bor

L539 (.wb-body { flex: 1; overflow-y: auto; padding: 12px; display: flex; fl) | .wb-body { flex: 1; overflow-y: auto; padding: 12px; display: flex; flex-direction: column; gap: 10px; }

L540 (.preview-frame { width: 100%; flex: 1; min-height: 420px; border: 1px ) | .preview-frame { width: 100%; flex: 1; min-height: 420px; border: 1px solid var(--border); border-radius: 12px; bac

L545 (.modal-backdrop {) | position: fixed;

L550 (.modal-backdrop {) | display: flex;

L558 (.modal-card {) | max-height: 86vh;

L559 (.modal-card {) | display: flex;

L560 (.modal-card {) | flex-direction: column;

L565 () | overflow: hidden;

L567 (.modal-head { padding: 15px 18px; display: flex; align-items: center; ) | .modal-head { padding: 15px 18px; display: flex; align-items: center; justify-content: space-between; border-bottom

L569 (.modal-body { padding: 16px 18px; overflow-y: auto; }) | .modal-body { padding: 16px 18px; overflow-y: auto; }

L570 (.theme-grid { display: grid; grid-template-columns: repeat(auto-fill, ) | .theme-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(126px, 1fr)); gap: 8px; }

L577 (.theme-card {) | display: flex;

L585 (.pref-row { display: flex; align-items: center; justify-content: space) | .pref-row { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 11px 0; border-

L594 (.toast-wrap { position: fixed; bottom: 20px; right: 20px; z-index: 60;) | .toast-wrap { position: fixed; bottom: 20px; right: 20px; z-index: 60; display: flex; flex-direction: column; gap:

L608 (.sidebar { position: fixed; left: 0; top: 0; bottom: 0; width: 272px; ) | .sidebar { position: fixed; left: 0; top: 0; bottom: 0; width: 272px; z-index: 30; transform: translateX(0); transi

L610 (.workbench { position: fixed; right: 0; top: 0; bottom: 0; width: min() | .workbench { position: fixed; right: 0; top: 0; bottom: 0; width: min(92vw, 390px); z-index: 30; transform: transla

[custom-chat/static/css/themes.css] lines=260

[custom-chat/static/css/wave2.css] lines=260

L 9 (.composer-extras {) | display: flex;

L 26 (.att-chip .att-name, .skill-chip .sk-name {) | overflow: hidden;

L 27 (.att-chip .att-name, .skill-chip .sk-name {) | text-overflow: ellipsis;

L 53 (.upload-bar {) | overflow: hidden;

L 58 (.upload-bar > span {) | height: 100%;

L 65 (.msg-atts {) | display: flex;

L 86 (.msg-att-img {) | max-height: 180px;

L 95 (.msg-user-wrap {) | display: flex;

L 96 (.msg-user-wrap {) | flex-direction: column;

L101 (.msg-user-meta {) | display: flex;

L109 (.edit-box {) | display: flex;

L110 (.edit-box {) | flex-direction: column;

L119 (.edit-textarea {) | min-height: 76px;

L120 (.edit-textarea {) | max-height: 240px;

L130 (.edit-actions { display: flex; justify-content: flex-end; gap: 6px; }) | .edit-actions { display: flex; justify-content: flex-end; gap: 6px; }

L162 (.slash-popover {) | max-height: 260px;

L163 (.slash-popover {) | overflow-y: auto;

L179 (.slash-item {) | display: flex;

L180 (.slash-item {) | flex-direction: column;

L192 (.composer-hint {) | display: flex;

L215 (.skill-list { display: flex; flex-direction: column; gap: 8px; margin-) | .skill-list { display: flex; flex-direction: column; gap: 8px; margin-bottom: 16px; }

L223 (.skill-item-head {) | display: flex;

L239 (.export-grid {) | display: grid;



-- HTML SHELL & CACHE BUST (?v=) --

[custom-chat/static/index.html] lines=406

L 20: <link rel="stylesheet" href="/static/css/themes.css?v=2.1">

L 21: <link rel="stylesheet" href="/static/css/base.css?v=2.1">

L 22: <link rel="stylesheet" href="/static/css/wave2.css?v=2.1">

L 27: <script defer src="/static/js/chat.js?v=2.1"></script>

L 28: <script defer src="/static/js/features.js?v=2.1"></script>

L 29: <script defer src="/static/js/app.js?v=2.1"></script>

L 35: <div id="auth-view" class="auth-wrap">

L 38: <div class="auth-header">

L 95: <div id="app-view" class="hidden" style="height:100%">

L 96: <div id="app-shell" class="app-shell">

L 97: <aside class="sidebar">

L119: <div class="sb-footer">

L132: <main class="main-pane">

L133: <header class="topbar">

L148: <div id="messages-scroll" class="messages-scroll">

L149: <div id="messages-inner" class="messages-inner"></div>

L152: <div class="composer-area">

L153: <div class="composer-box glass">

L155: <div id="composer-extras" class="composer-extras hidden"></div>

L157: <textarea id="composer-input" class="composer-input" rows="1" placeholder="Tulis pesan atau ketik / untuk skill... (Enter kirim, Shift+Enter

L158: <div class="composer-bar">

L159: <div class="composer-left">

L176: <div class="composer-right">

L183: <div class="composer-hint">

L188: <button id="btn-open-summary" class="msg-action-btn" type="button">Ringkas Konteks</button>

L193: <aside class="workbench">

L202: <div class="wb-panel" data-panel="preview" style="display:flex;flex-direction:column;height:100%">

L206: <div class="wb-panel hidden" data-panel="memori">

L209: <div class="wb-panel hidden" data-panel="status">

L225: <div class="modal-head"><h3>Pengaturan &amp; Tema</h3><button class="icon-btn" data-close-modal="modal-settings" type="button">✕</button></d

L252: <div class="modal-head"><h3>Pilih Tema</h3><button class="icon-btn" data-close-modal="modal-quick-theme" type="button">✕</button></div>

L260: <div class="modal-head"><h3>Cari Obrolan (FTS5)</h3><button class="icon-btn" data-close-modal="modal-search" type="button">✕</button></div>

L271: <div class="modal-head"><h3>Kelola Obrolan</h3><button class="icon-btn" data-close-modal="modal-conv" type="button">✕</button></div>

L288: <div class="modal-head"><h3>Buat Persona Kustom</h3><button class="icon-btn" data-close-modal="modal-persona" type="button">✕</button></div>

L292: <div class="form-group"><label>System Prompt</label><textarea id="persona-prompt" class="field" rows="4" required placeholder="Instruksi gay

L302: <div class="modal-head"><h3>Kelola Skill &amp; Upload SKILL.md</h3><button class="icon-btn" data-close-modal="modal-skills" type="button">✕<

L323: <div class="form-group"><label>Isi Markdown (mendukung frontmatter YAML <code>---</code>)</label><textarea id="skill-content" class="field"

L338: <div class="modal-head"><h3>Export Obrolan</h3><button class="icon-btn" data-close-modal="modal-export" type="button">✕</button></div>

L364: <div class="modal-head"><h3>Ringkas &amp; Lanjutkan</h3><button class="icon-btn" data-close-modal="modal-summary" type="button">✕</button></

L369: <textarea id="summary-textarea" class="field" rows="8" placeholder="Belum ada ringkasan..."></textarea>

L385: <div class="modal-head"><h3>Panel Admin · Pengguna &amp; Invite Code</h3><button class="icon-btn" data-close-modal="modal-admin" type="butto

L404: <div id="toast-container" class="toast-wrap"></div>



-- BACKEND: Stream terputus / timeout / model --

[custom-chat/app/auth.py]

L448:

L449: async with httpx.AsyncClient(timeout=15.0) as client:

L450: tok_resp = await client.post(

L451: "https://oauth2.googleapis.com/token",

[custom-chat/app/chat.py]

L 57: cur = await conn.execute(

L 58: "SELECT id, parent_id, role, content, actual_model FROM messages WHERE conversation_id = ?",

L 59: (conv_id,),

L 60: )

L 80: node = by_id[curr]

L 81: if node.get("actual_model") == "error":

L 82: curr = node["parent_id"]

L 83: continue

L136: thinking: str,

L137: actual_model: str,

L138: update_leaf: bool,

L139: delete_empty: bool,

L145: else:

L146: tokens = 0 if actual_model == "error" else _estimate_tokens(content)

L147: await conn.execute(

L148: "UPDATE messages SET content = ?, thinking_steps = ?, actual_model = ?, tokens_est = ? WHERE id = ?",

L149: (content, thinking, actual_model, tokens, msg_id),

L150: )

L151: await conn.execute("DELETE FROM messages_fts WHERE message_id = ?", (msg_id,))

L152: if content and actual_model != "error":

L153: await conn.execute(

L154: "INSERT INTO messages_fts (message_id, conversation_id, user_id, content) VALUES (?, ?, ?, ?)",

L291: try:

L292: async with httpx.AsyncClient(timeout=8.0) as client:

L293: resp = await client.get(f"{ROUTER_URL}/models", headers=headers)

L294: if resp.status_code == 200:

L310: try:

L311: async with httpx.AsyncClient(timeout=3.0) as client:

L312: r = await client.get(f"{url}/models", headers=headers)

L313: return r.status_code < 500

L439: await conn.commit()

L440: return {"id": cid, "title": req.title.strip() or "Obrolan Baru", "mode": req.mode, "model": req.model}

L441:

L442:

L459:

L460: msg_tokens = sum(m.get("tokens_est") or (0 if m.get("actual_model") == "error" else _estimate_tokens(m.get("content", ""))) for m in msg

L461: summary_tokens = _estimate_tokens(conv.get("summary_context", ""))

L462: att_tokens = sum((a.get("text_len") or 0) // 4 for a in atts)

L483: is_pinned = conv["is_pinned"] if req.is_pinned is None else (1 if req.is_pinned else 0)

L484: model = conv["model"] if req.model is None else req.model[:120]

L485: mode = conv["mode"] if req.mode is None else req.mode

L486: leaf = conv["active_leaf_id"] if req.active_leaf_id is None else req.active_leaf_id

L523:

L524: model_name = req.model.strip() or conv.get("model") or "auto"

L525: headers = {"Content-Type": "application/json"}

L526: if ROUTER_KEY:

L528: payload = {

L529: "model": model_name,

L530: "stream": False,

L531: "messages": [

L544: try:

L545: async with httpx.AsyncClient(timeout=90.0) as client:

L546: resp = await client.post(f"{ROUTER_URL}/chat/completions", json=payload, headers=headers)

L547: if resp.status_code != 200:

[custom-chat/app/db.py]

L 60: await conn.execute("PRAGMA foreign_keys=ON;")

L 61: await conn.execute("PRAGMA busy_timeout=5000;")

L 62: yield conn

L 63: finally:

L 72: await conn.execute("PRAGMA foreign_keys=ON;")

L 73: await conn.execute("PRAGMA busy_timeout=5000;")

L 74:

L 75: await conn.executescript(

L168: requested_model TEXT NOT NULL DEFAULT '',

L169: actual_model TEXT NOT NULL DEFAULT '',

L170: compare_group TEXT,

L171: tokens_est INTEGER NOT NULL DEFAULT 0,

[custom-chat/app/exports.py]

L 83: for m in msgs:

L 84: model_attr = f' model="{html.escape(m.get("actual_model") or m.get("requested_model") or "", quote=True)}"' if m["role"] == "ass

L 85: lines.append(f'<turn role="{m["role"]}"{model_attr}>')

L 86: for a in atts_by_msg.get(m["id"], []):

L 98: for m in msgs:

L 99: role_label = "Kamu" if m["role"] == "user" else f"AI ({m.get('actual_model') or m.get('requested_model') or 'model'})"

L100: cls = "user" if m["role"] == "user" else "ai"

L101: att_html = "".join(f'<div class="att">📎 {html.escape(a["original_name"])} ({a["size_bytes"]} byte)</div>' for a in atts_by_msg.g

L126: for m in msgs:

L127: heading = "### Kamu" if m["role"] == "user" else f"### AI · `{m.get('actual_model') or m.get('requested_model') or 'model'}`"

L128: lines += [heading, ""]

L129: for a in atts_by_msg.get(m["id"], []):



-- JS: badge panah / scroll / error --

[custom-chat/static/js/app.js]

L317: scroller.scrollTop = scroller.scrollHeight;

L478: scroller.scrollTop = scroller.scrollHeight;

L525: scroller.scrollTop = scroller.scrollHeight;

L591: scroller.scrollTop = scroller.scrollHeight;

L628: el.style.height = `${Math.min(el.scrollHeight, 200)}px`;

[custom-chat/static/js/chat.js]

L258: const actM = msg.actual_model || reqM;

L261: const badgeLabel = fellBack ? `${reqM} → ${actM}` : (actM || "model");

L265: badge.className = `model-badge${fellBack ? " fallback" : ""}`;

L539: actual_model: "",

L568: if (scroller && scroller.scrollHeight - scroller.scrollTop - scroller.clientHeight < 180) {

L569: scroller.scrollTop = scroller.scrollHeight;

L592: msgObj.actual_model = "error";

L596: msgObj.actual_model = d.actual_model || msgObj.actual_model || msgObj.requested_model;

[custom-chat/static/js/features.js]

L494: ? `Kompresi terakhir: ~${lastSummaryMeta.before} tok → ~${lastSummaryMeta.after} tok`

L512: document.getElementById("summary-meta").textContent = `Berhasil: ~${res.est_tokens_before.toLocaleString("id-ID")} tok → ~${res.est_tokens_a

root@evknz:/home/evankece325/homelab/ai-stack#



























OK 885ms oc/subq-savant-1.4-free OK

HTTP 502 613ms mmf/mimo-auto {"error":{"message":"[502]: MiMo bootstrap failed: 404","type":"server_error","code":"bad_gateway"}}

OK 3410ms oc/big-pickle OK

OK 1117ms oc/mimo-v2.6-flash-free OK

OK 2247ms oc/deepseek-v4.1-flash-free OK

OK 3966ms oc/iceman-free OK

OK 1047ms oc/nemotron-3.5-super-vl-free OK

HTTP 400 283ms oc/jev-1.13-free {"error":{"message":"[400]: {\"type\":\"error\",\"error\":{\"type\":\"ModelProtocolUnsupported\",\"message\":\

OK 1458ms oc/nemotron-3.5-lightning-free OK

OK 2383ms oc/hy4-flash-free OK

OK 916ms oc/muse-ember-1.1-free OK

OK 2287ms oc/flint-v1.1-free The user says "balas 1 kata: OK". This is ambiguous. It seem

OK 476ms gemini/gemini-3.5-flash-lite OK

OK 830ms gemini/gemini-3.1-flash-lite-preview OK.

OK 1000ms gemini/gemini-3-flash-preview OK

FAIL 10011ms gemini/gemini-3.6-flash TimeoutError: timed out

FAIL 10010ms gemini/gemma-4-31b-it TimeoutError: timed out

HTTP 503 269ms gemini/gemini-3.1-pro-preview {"error":{"message":"[gemini/gemini-3.1-pro-preview] [429]: {\n \"error\": {\n \"code\": 429,\n \"messa



=== MODEL SIAP PAKAI (URUT TERCEPAT) ===

476ms gemini/gemini-3.5-flash-lite

830ms gemini/gemini-3.1-flash-lite-preview

885ms oc/subq-savant-1.4-free

916ms oc/muse-ember-1.1-free

1000ms gemini/gemini-3-flash-preview

1047ms oc/nemotron-3.5-super-vl-free

1117ms oc/mimo-v2.6-flash-free

1458ms oc/nemotron-3.5-lightning-free

2247ms oc/deepseek-v4.1-flash-free

2287ms oc/flint-v1.1-free

2383ms oc/hy4-flash-free

3410ms oc/big-pickle

3966ms oc/iceman-free

root@evknz:/home/evankece325/homelab/ai-stack#

Penyebab ketiga bug sudah teridentifikasi langsung dari hasil diagnostik — dan 13 dari 18 model di 9Router sudah siap dipakai (gemini/gemini-3.5-flash-lite tercepat di 476 ms).

Bug UI terpotong (kotak input & Shota / ADMIN menghilang saat chat panjang): Di custom-chat/static/css/base.css, .app-shell (L161) memakai display: grid; height: 100% tanpa grid-template-rows: minmax(0, 1fr) dan tanpa overflow: hidden. Di sisi lain, .main-pane (L264) tidak punya min-height: 0 maupun overflow: hidden, dan .messages-scroll (L305), .conv-list (L209), .sidebar (L172), .workbench (L519), serta .wb-body (L539) belum dikunci dengan min-height: 0. Akibatnya item grid ikut melar mengikuti tinggi pesan melewati layar dan terpotong oleh body { overflow: hidden; }.

Bug badge panah palsu (oc/subq-savant-1.4-free → subq-savant-1.4-free): Di custom-chat/static/js/chat.js (L258–L265), fellBack menganggap terjadi fallback padahal 9Router hanya memangkas prefix oc/ pada nama model di respons.

Bug pesan Stream terputus: kosong: httpx dapat menghasilkan str(exc) kosong saat timeout atau putus koneksi, sehingga detail error setelah titik dua tidak tampil. (Kita inspeksi baris persisnya sekaligus patch jika cocok.)

Catatan penting build: Karena docker inspect hanya me-mount data/hermes dan data/custom-chat (bukan static/ atau app/), container custom-chat wajib di-rebuild agar perubahan file terpakai.

Langkah Perbaikan
Terapkan patch CSS layout, badge fellBack, detail Stream terputus, dan bump cache ?v=2.2
Skrip ini membuat backup bertimestamp untuk setiap file sebelum diubah, bersifat idempoten, memvalidasi sintaks Python, dan otomatis mengembalikan backup jika terjadi error:

Bash
cd /home/evankece325/homelab/ai-stack
python3 - <<'PY'
import py_compile, re, shutil, time
from pathlib import Path

ts = time.strftime("%Y%m%d%H%M%S")
def backup(p: Path) -> Path:
    b = p.with_name(f"{p.name}.bak-{ts}")
    shutil.copy2(p, b)
    return b

# 1) base.css — kunci tinggi grid/flex & overflow agar hanya .messages-scroll yang scroll
css_path = Path("custom-chat/static/css/base.css")
css = css_path.read_text(encoding="utf-8")
marker = "/* === LAYOUT VIEWPORT FIX v2.2 === */"
if marker not in css:
    backup(css_path)
    fix_css = f"""
{marker}
html, body {{
  height: 100%;
  height: 100dvh;
  overflow: hidden;
}}
#app-view {{
  height: 100%;
  height: 100dvh;
  overflow: hidden;
}}
.app-shell {{
  height: 100%;
  min-height: 0;
  grid-template-rows: minmax(0, 1fr);
  overflow: hidden;
}}
.sidebar,
.workbench,
.conv-list,
.wb-body {{
  min-height: 0;
}}
.main-pane {{
  height: 100%;
  min-height: 0;
  min-width: 0;
  overflow: hidden;
}}
.topbar,
.composer-area,
.sb-footer {{
  flex-shrink: 0;
}}
.messages-scroll {{
  flex: 1 1 0%;
  min-height: 0;
  overflow-y: auto;
  overscroll-behavior: contain;
}}
"""
    css_path.write_text(css.rstrip() + "\n" + fix_css, encoding="utf-8")
    print("[OK] base.css patched")
else:
    print("[SKIP] base.css sudah terpasang v2.2")

# 2) chat.js — abaikan beda prefix provider/ pada badge fallback palsu
js_path = Path("custom-chat/static/js/chat.js")
js = js_path.read_text(encoding="utf-8")
js_lines = js.splitlines()
print("\n-- chat.js L255-L267 --")
for i in range(254, min(len(js_lines), 267)):
    print(f"  L{i+1}: {js_lines[i]}")

if "sameModel" not in js:
    pat_js = re.compile(r"^([ \t]*)const fellBack\s*=.*;$", re.M)
    m = pat_js.search(js)
    if m:
        backup(js_path)
        ind = m.group(1)
        replacement = (
            f"{ind}const sameModel = !reqM || !actM || reqM === actM ||\n"
            f'{ind}  (!actM.includes("/") && reqM.toLowerCase().endsWith("/" + actM.toLowerCase())) ||\n'
            f'{ind}  (!reqM.includes("/") && actM.toLowerCase().endsWith("/" + reqM.toLowerCase()));\n'
            f"{ind}const fellBack = Boolean(reqM && actM && !sameModel);"
        )
        js_new = js[:m.start()] + replacement + js[m.end():]
        js_path.write_text(js_new, encoding="utf-8")
        print("[OK] chat.js fellBack patched")
    else:
        print("[INFO] Pola const fellBack tidak cocok otomatis — belum diubah")
else:
    print("[SKIP] chat.js sudah terpasang sameModel")

# 3) app/chat.py — tampilkan nama exception saat str(e) kosong pada "Stream terputus"
py_path = Path("custom-chat/app/chat.py")
py_text = py_path.read_text(encoding="utf-8")
py_lines = py_text.splitlines()
hits = [i for i, l in enumerate(py_lines) if "Stream terputus" in l]
print("\n-- app/chat.py hits 'Stream terputus' --")
for h in hits:
    for k in range(max(0, h - 2), min(len(py_lines), h + 3)):
        print(f"  L{k+1}: {py_lines[k]}")
if hits:
    pat_py = re.compile(r'(f["\']Stream terputus:\s*\{)([A-Za-z_][A-Za-z0-9_]*)(\}["\'])')
    py_new, n = pat_py.subn(lambda g: f"{g.group(1)}{g.group(2)} or type({g.group(2)}).__name__{g.group(3)}", py_text)
    if n > 0:
        b = backup(py_path)
        py_path.write_text(py_new, encoding="utf-8")
        try:
            py_compile.compile(str(py_path), doraise=True)
            print(f"[OK] app/chat.py patched ({n} baris)")
        except Exception as e:
            shutil.copy2(b, py_path)
            print(f"[ROLLBACK] app/chat.py gagal compile: {e}")
    else:
        print("[INFO] Format 'Stream terputus' berbeda — belum diubah, lihat baris di atas")

# 4) index.html — bump cache-buster ?v=2.1 -> ?v=2.2
html_path = Path("custom-chat/static/index.html")
html_text = html_path.read_text(encoding="utf-8")
html_new, n_html = re.subn(r'\?v=2\.1(?=")', "?v=2.2", html_text)
if n_html > 0:
    backup(html_path)
    html_path.write_text(html_new, encoding="utf-8")
    print(f"\n[OK] index.html cache-bust bumped ({n_html} tag -> ?v=2.2)")
else:
    print("\n[SKIP] Tidak ada ?v=2.1 di index.html")
PY
Verifikasi: Output mencetak [OK] base.css patched, [OK] index.html cache-bust bumped, serta status patch chat.js dan app/chat.py tanpa [ROLLBACK].

Rebuild & jalankan ulang custom-chat saja (tanpa mengganggu 9router / hermes / headroom)

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build --no-deps custom-chat
sleep 3
docker ps --filter name=custom-chat --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
curl -fsS "http://127.0.0.1:3000/static/css/base.css?v=2.2" | tail -n 10
Verifikasi: custom-chat kembali Up pada port 127.0.0.1:3000->3000/tcp, dan curl menampilkan baris akhir .messages-scroll { ... overscroll-behavior: contain; }.

Uji hasil perbaikan UI di browser ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R, buka kembali obrolan panjang "tolong jelaskan gimana caranya bumi berputar" (serta obrolan oc/subq-savant-1.4-free).
Verifikasi: Footer Shota / ADMIN di kiri bawah dan seluruh bar input (Chat Cepat, Agent, dropdown model, tombol kirim) selalu menempel rapi di bagian bawah layar; area pesan bisa di-scroll mulus di tengah; dan badge oc/subq-savant-1.4-free tidak lagi menampilkan panah → subq-savant-1.4-free (hanya muncul untuk fallback sungguhan).

Susun Combo auto-fallback lintas provider di dashboard 9Router ([http://127.0.0.1:20128](http://127.0.0.1:20128))
Berdasarkan hasil uji latensi tadi, buat Combo memakai model yang terbukti OK dan campur provider agar kebal 503/429:

combo-cepat (rekomendasi untuk Chat Cepat):

gemini/gemini-3.5-flash-lite (476 ms)

oc/subq-savant-1.4-free (885 ms)

gemini/gemini-3-flash-preview (1000 ms)

oc/muse-ember-1.1-free (916 ms)

oc/mimo-v2.6-flash-free (1117 ms)

combo-agent (opsional untuk Hermes Agent — tetap taruh oc/subq-savant-1.4-free di atas karena sudah terbukti lancar di Hermes):

oc/subq-savant-1.4-free (885 ms)

gemini/gemini-3-flash-preview (1000 ms)

oc/deepseek-v4.1-flash-free (2247 ms)

oc/nemotron-3.5-super-vl-free (1047 ms)

Hindari sementara di Combo: gemini/gemini-4-argon (404), gemini/gemini-3.1-pro-preview (429/503), gemini/gemini-4-hydrogen/3.8-flash/3.7-flash/3.6-flash/gemma-4-31b-it (timeout), ds/* (402 Insufficient Balance), mmf/mimo-auto (502), oc/jev-1.13-free (400), serta oc/flint-v1.1-free (rawan melenceng dari instruksi singkat).

Verifikasi: Setelah Combo disimpan, refresh evknz AI dan pastikan nama Combo muncul di dropdown model lalu membalas dalam hitungan detik.

Jika pada langkah 1 bagian chat.js atau app/chat.py mencetak [INFO] (belum ter-patch otomatis), tempelkan potongan baris yang dicetak terminal tersebut — atau jika UI di langkah 3 masih terpotong, kabari beserta tangkapan layar terbarunya supaya bisa langsung disesuaikan.

kita lanjutkan ke tahap berikutnya, saya telah mencoba beberapa model dan berhasil. memang model hydrogen tidak bekerja, padahal itu prioritas saya dan juga gemini helium belum ada

Dua hal yang kamu alami sebenarnya saling berkaitan dan wajar terjadi per 20 Desember 2026:

gemini/gemini-4-hydrogen memang sedang bermasalah di jalur API Free Tier: Sepanjang Desember 2026 banyak laporan error 503 UNAVAILABLE ("high demand") dan timeout persisten di Gemini Developer API (generativelanguage.googleapis.com) pada gemini-4-hydrogen (serta gemini-3.8-flash) lintas akun, meskipun di Google AI Studio web masih berjalan normal. Jadi kegagalan di 9Router bukan karena konfigurasi container kamu — melainkan kapasitas server upstream di sisi Google.

gemini-helium baru saja rilis dan belum masuk katalog bawaan 9Router: Google merilis Gemini Helium pada 18 Desember 2026 sebagai pengganti langsung Gemini 4 Hydrogen, dengan ID model resmi gemini-helium (tanpa angka 4). Sementara itu, rilis image decolua/9router:latest di Docker Hub maupun commit terakhir di repositori GitHub-nya tercatat sebelum tanggal tersebut (sekitar 13–15 Desember 2026), sehingga modelCatalog bawaan container 9Router kamu belum mencantumkan gemini-helium.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 127 dari 151
FILE-INI          : part_127_dari_151.md
KATA-GLOBAL       : #537,754 s.d. #542,339 dari 650,101 kata
SHA256-ISI        : 0bc109bb5d3d
ID-KELUAR         : [BATAS-127]  --> cocokkan dengan ID-MASUK di awal part_128_dari_151.md
BERLANJUT-KE      : part_128_dari_151.md (dimulai di kata global #542,340)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... tanggal tersebut (sekitar 13–15 Desember 2026), sehingga modelCatalog bawaan container 9Router kamu belum mencantumkan gemini-helium."
AWAL-BAGIAN-BARU  : "Kabar baiknya, gemini-helium sudah tersedia di Gemini API Free Tier (dengan batas kuota per proyek ..."
=============================================================== -->
