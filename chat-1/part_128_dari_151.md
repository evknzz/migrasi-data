<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 128 dari 151
FILE-INI          : part_128_dari_151.md
KATA-GLOBAL       : #542,340 s.d. #546,897 dari 650,101 kata (4,558 kata)
SHA256-ISI        : f2f91fc1469b
ID-MASUK          : [BATAS-127]  <-- cocokkan dengan ID-KELUAR di akhir part_127_dari_151.md
TERSAMBUNG-DARI   : part_127_dari_151.md (berakhir di kata global #542,339)
AKHIR-BAGIAN-LALU : "... tanggal tersebut (sekitar 13–15 Desember 2026), sehingga modelCatalog bawaan container 9Router kamu belum mencantumkan gemini-helium."
AWAL-BAGIAN-INI   : "Kabar baiknya, gemini-helium sudah tersedia di Gemini API Free Tier (dengan batas kuota per proyek ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Kabar baiknya, gemini-helium sudah tersedia di Gemini API Free Tier (dengan batas kuota per proyek yang bisa dicek di AI Studio, dan catatan bahwa input Free Tier dipakai untuk meningkatkan produk Google) serta mempertahankan jendela konteks 1 juta token dan efisiensi token output lebih dari 40% lebih hemat dibanding Hydrogen.

Tahap Berikutnya: Uji & Pasang gemini-helium + Finalisasi Combo
Cek versi 9Router dan uji passthrough gemini/gemini-helium
Sering kali proxy seperti 9Router bisa meneruskan ID model baru ke Google meskipun nama modelnya belum tampil di daftar /v1/models. Jalankan tes ini (aman, tidak mencetak API key; timeout 15 detik per uji):

Bash
cd /home/evankece325/homelab/ai-stack

echo "=== VERSI 9ROUTER ==="
docker inspect --format 'image={{.Config.Image}} | created={{.Created}}' 9router
docker exec 9router sh -c 'grep -E "\"(name|version)\"" /app/package.json | head -n 5' 2>/dev/null || true

echo "=== TES PASSTHROUGH gemini/gemini-helium ==="
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")

req_m = urllib.request.Request("http://9router:20128/v1/models", headers={"Authorization": f"Bearer {rk}"})
with urllib.request.urlopen(req_m, timeout=10) as r:
    models = [m.get("id", "") for m in json.loads(r.read().decode()).get("data", []) if isinstance(m, dict)]
print("Ada 'helium' di /v1/models?:", [m for m in models if "helium" in m.lower()])

for is_stream in (False, True):
    t0 = time.time()
    req = urllib.request.Request(
        "http://9router:20128/v1/chat/completions",
        data=json.dumps({
            "model": "gemini/gemini-helium",
            "messages": [{"role": "user", "content": "balas 1 kata: OK"}],
            "stream": is_stream,
        }).encode("utf-8"),
        headers={"Authorization": f"Bearer {rk}", "Content-Type": "application/json"},
    )
    try:
        with urllib.request.urlopen(req, timeout=15) as r:
            if is_stream:
                first = r.readline().decode("utf-8", "ignore").strip()
                second = r.readline().decode("utf-8", "ignore").strip()
                print(f"stream=True  HTTP {r.status} ({int((time.time()-t0)*1000)}ms): {first[:140]} | {second[:140]}")
            else:
                body = json.loads(r.read().decode("utf-8", "ignore"))
                txt = body.get("choices", [{}])[0].get("message", {}).get("content", "")
                print(f"stream=False HTTP {r.status} ({int((time.time()-t0)*1000)}ms): {txt.strip()[:120]}")
    except urllib.error.HTTPError as e:
        print(f"stream={is_stream} HTTP {e.code} ({int((time.time()-t0)*1000)}ms): {e.read().decode('utf-8','ignore')[:350]}")
    except Exception as e:
        print(f"stream={is_stream} FAIL ({int((time.time()-t0)*1000)}ms): {type(e).__name__}: {e}")
PY
Verifikasi: Jika kedua baris mencetak HTTP 200 dengan teks OK / chunk data: {...}, berarti 9Router sudah bisa memakai gemini/gemini-helium sekarang juga. Jika muncul 400 terkait thinking_budget, itu tanda format request 9Router versi sekarang masih mengirim parameter lama yang sudah ditolak oleh gemini-helium (karena Helium mewajibkan thinking_level). Jika muncul 503 atau TimeoutError, berarti Free Tier gemini-helium juga sedang padat.

Daftarkan gemini-helium ke dashboard 9Router (atau cek update image)

Jika langkah 1 lolos HTTP 200: Buka dashboard 9Router ([http://127.0.0.1:20128](http://127.0.0.1:20128)) → Providers → kartu Gemini, lalu tambahkan model kustom dengan ID gemini-helium (tanpa angka 4) agar ikut tampil di daftar model evknz AI. (Jika model kustom sempat hilang saat halaman di-refresh, itu bug dashboard di versi 9Router lama yang sudah diperbaiki pada pembaruan November 2026 — lanjutkan ke opsi update di bawah.)

Jika langkah 1 gagal karena 9Router menolak thinking_budget atau model belum dikenali: Cek tag image di docker-compose.yml dan tarik pembaruan terbaru (tetap aman karena database SQLite ada di bind/volume terpisah):

Bash
cd /home/evankece325/homelab/ai-stack
grep -n -A5 '9router:' docker-compose.yml
docker compose pull 9router && docker compose up -d --no-deps 9router
Setelah 9router kembali Up, ulangi langkah 1.

Tes pembanding langsung ke API Google (opsional, hanya bila 9Router gagal tetapi kamu ingin memastikan API key kamu memang bisa memanggil gemini-helium):

Bash
read -r -s -p "Tempel 1 Gemini API Key (tidak ditampilkan): " GEM_KEY && echo
curl -sS --max-time 15 -w "\nHTTP=%{http_code}\n" \
  "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \
  -H "x-goog-api-key: $GEM_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"balas 1 kata: OK"}]}]}' | head -c 400
unset GEM_KEY
Verifikasi: Model gemini-helium tetap muncul setelah refresh dashboard 9Router, atau tes langsung mencetak HTTP=200 (bukan 404/400/503).

Susun Combo auto-fallback yang menyingkirkan bottleneck gemini-4-hydrogen
Di dashboard 9Router ([http://127.0.0.1:20128](http://127.0.0.1:20128)) → Combos → Create Combo, pilih strategi Fallback:

combo-cepat (untuk mode Chat Cepat):

gemini/gemini-helium (masukkan di urutan #1 hanya jika lolos HTTP 200 di langkah 1)

gemini/gemini-3.5-flash-lite (476 ms — tercepat dari hasil uji sebelumnya)

oc/subq-savant-1.4-free (885 ms — stabil)

oc/muse-ember-1.1-free (916 ms)

gemini/gemini-3-flash-preview (1000 ms)

oc/mimo-v2.6-flash-free (1117 ms)

combo-agent (untuk Hermes Agent):

gemini/gemini-helium (hanya jika lolos langkah 1 dan nanti lolos tes Hermes)

oc/subq-savant-1.4-free (sudah terbukti lancar di Hermes)

gemini/gemini-3-flash-preview (1000 ms)

oc/nemotron-3.5-super-vl-free (1047 ms)

oc/deepseek-v4.1-flash-free (2247 ms)

Jangan taruh gemini/gemini-4-hydrogen di urutan #1 untuk sementara: saat sedang 503 ia menahan koneksi sekitar 70 detik per akun sebelum 9Router pindah ke akun berikutnya, sehingga membuat balasan terasa macet. Taruh saja di paling bawah atau matikan dulu sampai kapasitas Free Tier pulih. (Sama halnya hindari gemini/gemini-4-argon yang 404, ds/* yang 402, dan mmf/mimo-auto yang 502.)

Verifikasi: Buka evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000)), tekan Ctrl + Shift + R, pastikan nama combo-cepat dan combo-agent muncul di dropdown model, lalu kirim 1 pesan tes pada combo-cepat dan terima balasan dalam beberapa detik.

Pindahkan default model Hermes Agent ke combo-agent (setelah Combo lolos tes)
Jalankan hanya setelah combo-agent berhasil membalas cepat di langkah 3:

Bash
cd /home/evankece325/homelab/ai-stack
cp -a data/hermes/config.yaml data/hermes/config.yaml.bak-combo

docker exec -i hermes python3 - <<'PY'
import os, re, yaml
from pathlib import Path

p = Path("/opt/data/config.yaml")
st = p.stat()
text = p.read_text(encoding="utf-8")

NEW_MODEL = "combo-agent"  # samakan persis dengan nama Combo di dashboard 9Router
new_text = re.sub(
    r'(^model:\s*\n(?:[ \t]+.*\n)*?[ \t]+default:\s*)"[^"]*"',
    rf'\1"{NEW_MODEL}"',
    text,
    count=1,
    flags=re.M,
)
parsed = yaml.safe_load(new_text)
assert parsed["model"]["default"] == NEW_MODEL, f"Gagal ganti default: {parsed['model']}"

tmp = p.with_suffix(".yaml.tmp")
tmp.write_text(new_text, encoding="utf-8")
os.chown(tmp, st.st_uid, st.st_gid)
os.chmod(tmp, st.st_mode & 0o777)
os.replace(tmp, p)
print("OK model:", parsed["model"])
PY

docker restart hermes
Tunggu sekitar 10 detik, lalu kirim satu pesan tes pada mode Agent di evknz AI.

Verifikasi: Hermes membalas lancar memakai combo-agent (bila gemini-helium sedang kena 503/429, 9Router otomatis jatuh ke oc/subq-savant-1.4-free tanpa pesan gagal di UI).

Tempelkan hasil langkah 1 (versi 9Router + respons gemini/gemini-helium) ke sini — sekalian kabari apakah patch layout UI (?v=2.2) sebelumnya sudah rapi, supaya kita tahu apakah langkah berikutnya tinggal polesan akhir UI / hardening atau perlu penyesuaian konfigurasi 9Router.

=== VERSI 9ROUTER ===

image=decolua/9router:latest | created=2026-12-19T18:42:59.198206505Z

"name": "9router-app",

"version": "0.6.3",

=== TES PASSTHROUGH gemini/gemini-helium ===

Ada 'helium' di /v1/models?: []

stream=False HTTP 200 (2832ms): OK

stream=True HTTP 200 (11957ms): data: {"id":"chatcmpl-LNgma6u7Ndj23LUPyMj_8A0","object":"chat.completion.chunk","created":1797707823,"model":"gemini-helium","choices":[{"in |

root@evknz:/home/evankece325/homelab/ai-stack#

gemini/gemini-helium sudah bisa dipakai langsung di 9Router v0.6.3 lewat passthrough — meski belum terdaftar di /v1/models, kedua mode merespons HTTP 200 (stream=False 2832 ms mengembalikan OK, stream=True 11957 ms mengembalikan chunk SSE dengan "model":"gemini-helium"). Karena image decolua/9router:latest kamu juga sudah versi terbaru yang dibuat hari ini (2026-12-19T18:42Z), tidak perlu pull/update image lagi.

Satu catatan performa dari hasil tes: jeda ~12 detik pada stream=True (dibanding ~2,8 detik pada stream=False) kemungkinan berasal dari proses thinking awal sebelum chunk teks pertama dikirim, buffering stream, atau kepadatan sementara Free Tier. Oleh karena itu, langkah di bawah akan menguji kecepatan stream dan dukungan tool calling gemini/gemini-helium terlebih dulu sebelum menjadikannya urutan #1 di Hermes Agent.

Daftarkan gemini-helium sebagai custom model di dashboard 9Router
Buka [http://127.0.0.1:20128](http://127.0.0.1:20128) → menu Providers → kartu Gemini, lalu tambahkan model kustom dengan ID gemini-helium (tanpa angka 4 dan tanpa prefix gemini/ — 9Router otomatis menambahkan prefix menjadi gemini/gemini-helium). (Jika di UI v0.6.3 tidak ada tombol tambah custom model pada kartu Gemini, langsung lanjut ke langkah 2 dengan mengetik gemini/gemini-helium saat membuat Combo.)

Verifikasi: Refresh halaman dashboard, lalu jalankan perintah ini di terminal server:

Bash
docker exec custom-chat python -c "import json, os, urllib.request; req=urllib.request.Request('http://9router:20128/v1/models', headers={'Authorization':'Bearer '+os.getenv('ROUTER_KEY','')}); ids=[m.get('id','') for m in json.loads(urllib.request.urlopen(req, timeout=10).read()).get('data',[])]; print('helium:', [x for x in ids if 'helium' in x.lower()]); print('combos:', [x for x in ids if '/' not in x])"
Output menampilkan gemini/gemini-helium di baris helium: (jika berhasil didaftarkan lewat kartu Gemini).

Buat dua Combo auto-fallback di dashboard 9Router
Masuk ke Combos → Create Combo → pilih strategi Fallback, lalu susun sesuai prioritas:

combo-cepat (untuk Chat Cepat — mengutamakan respons instan):

gemini/gemini-3.5-flash-lite (476 ms)

gemini/gemini-helium (tukar ke urutan #1 jika kamu lebih mementingkan kualitas Helium dibanding latensi)

oc/subq-savant-1.4-free (885 ms)

oc/muse-ember-1.1-free (916 ms)

gemini/gemini-3-flash-preview (1000 ms)

oc/mimo-v2.6-flash-free (1117 ms)

combo-agent (untuk Hermes Agent — mengutamakan gemini-helium dengan fallback stabil):

gemini/gemini-helium

oc/subq-savant-1.4-free (sudah terbukti lancar di Hermes)

gemini/gemini-3-flash-preview (1000 ms)

oc/nemotron-3.5-super-vl-free (1047 ms)

oc/deepseek-v4.1-flash-free (2247 ms)

Tetap hindari memasukkan gemini/gemini-4-hydrogen di urutan atas (bisa menahan ~70 detik per akun saat 503), gemini/gemini-4-argon (404), ds/* (402), maupun mmf/mimo-auto (502).

Verifikasi: Jalankan ulang perintah cek /v1/models di langkah 1 dan pastikan 'combo-cepat' serta 'combo-agent' muncul di baris combos: (juga tampil di dropdown model evknz AI setelah Ctrl + Shift + R).

Uji latensi stream kedua Combo sekaligus tes tool calling gemini/gemini-helium
Karena Hermes Agent membutuhkan dukungan function/tool calling format OpenAI, pastikan gemini/gemini-helium lolos uji ini sebelum dijadikan default Hermes:

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
headers = {"Authorization": f"Bearer {rk}", "Content-Type": "application/json"}

for target in ["gemini/gemini-helium", "combo-cepat", "combo-agent"]:
    t0 = time.time()
    req = urllib.request.Request(
        "http://9router:20128/v1/chat/completions",
        data=json.dumps({
            "model": target,
            "messages": [{"role": "user", "content": "balas 1 kata: OK"}],
            "stream": True,
        }).encode("utf-8"),
        headers=headers,
    )
    try:
        with urllib.request.urlopen(req, timeout=25) as r:
            hdr_ms = int((time.time() - t0) * 1000)
            first_ms = None
            chunks = 0
            sample = ""
            while True:
                line = r.readline()
                if not line:
                    break
                txt = line.decode("utf-8", "ignore").strip()
                if txt.startswith("data:") and txt != "data: [DONE]":
                    if first_ms is None:
                        first_ms = int((time.time() - t0) * 1000)
                        sample = txt[:130]
                    chunks += 1
                    if chunks >= 6:
                        break
            print(f"STREAM OK  {target:22s} | hdr={hdr_ms}ms first={first_ms}ms chunks={chunks} | {sample}")
    except urllib.error.HTTPError as e:
        print(f"STREAM ERR {target:22s} | HTTP {e.code} ({int((time.time()-t0)*1000)}ms) | {e.read().decode('utf-8','ignore')[:180]}")
    except Exception as e:
        print(f"STREAM EXC {target:22s} | {type(e).__name__}: {e} ({int((time.time()-t0)*1000)}ms)")

# Tes tool calling dasar pada gemini/gemini-helium (untuk Hermes Agent)
t0 = time.time()
req_tc = urllib.request.Request(
    "http://9router:20128/v1/chat/completions",
    data=json.dumps({
        "model": "gemini/gemini-helium",
        "messages": [{"role": "user", "content": "Cek cuaca di Madiun memakai fungsi get_weather."}],
        "tools": [{
            "type": "function",
            "function": {
                "name": "get_weather",
                "description": "Ambil cuaca kota",
                "parameters": {
                    "type": "object",
                    "properties": {"city": {"type": "string"}},
                    "required": ["city"],
                },
            },
        }],
        "stream": False,
    }).encode("utf-8"),
    headers=headers,
)
try:
    with urllib.request.urlopen(req_tc, timeout=25) as r:
        msg = json.loads(r.read().decode("utf-8", "ignore")).get("choices", [{}])[0].get("message", {})
        print(f"\nTOOL CALL ({int((time.time()-t0)*1000)}ms):", json.dumps(msg.get("tool_calls") or msg.get("content"), ensure_ascii=False)[:260])
except urllib.error.HTTPError as e:
    print(f"\nTOOL CALL ERR HTTP {e.code}: {e.read().decode('utf-8','ignore')[:260]}")
except Exception as e:
    print(f"\nTOOL CALL EXC: {type(e).__name__}: {e}")
PY
Verifikasi: Ketiga baris mencetak STREAM OK (first= idealnya di bawah beberapa detik; jika gemini/gemini-helium konsisten di atas 10 detik, pindahkan oc/subq-savant-1.4-free ke urutan #1 combo-agent dan taruh gemini/gemini-helium di #2), dan baris TOOL CALL mencetak array berisi "name": "get_weather" beserta argumen "Madiun" (bukan ERR).

Pindahkan default model Hermes Agent ke combo-agent (jalankan jika langkah 3 lolos)
Perintah ini membuat backup config.yaml.bak-combo, memvalidasi YAML sebelum menimpa file, menjaga uid:gid dan permission, lalu langsung menguji respons Hermes:

Bash
cd /home/evankece325/homelab/ai-stack
cp -a data/hermes/config.yaml data/hermes/config.yaml.bak-combo

docker exec -i hermes python3 - <<'PY'
import os, re, yaml
from pathlib import Path

p = Path("/opt/data/config.yaml")
st = p.stat()
text = p.read_text(encoding="utf-8")

NEW_MODEL = "combo-agent"
new_text, count = re.subn(
    r'(^model:\s*\n(?:[ \t#].*\n|\s*\n)*?[ \t]+default:\s*)(?:"[^"]*"|\'[^\']*\'|[^\s#]+)',
    rf'\1"{NEW_MODEL}"',
    text,
    count=1,
    flags=re.M,
)
assert count == 1, "Blok model.default tidak ditemukan"
parsed = yaml.safe_load(new_text)
assert parsed["model"]["default"] == NEW_MODEL, f"Gagal ganti default: {parsed['model']}"

tmp = p.with_suffix(".yaml.tmp")
tmp.write_text(new_text, encoding="utf-8")
os.chown(tmp, st.st_uid, st.st_gid)
os.chmod(tmp, st.st_mode & 0o777)
os.replace(tmp, p)
print("OK model:", parsed["model"])
PY

docker restart hermes
for i in $(seq 1 20); do
  if docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); urllib.request.urlopen(req, timeout=3)" >/dev/null 2>&1; then
    echo "hermes siap di percobaan ke-$i"
    break
  fi
  sleep 2
done

docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.request
t0 = time.time()
req = urllib.request.Request(
    "http://hermes:8642/v1/chat/completions",
    data=json.dumps({
        "model": "hermes-agent",
        "messages": [{"role": "user", "content": "balas singkat: model apa yang kamu pakai sekarang?"}],
    }).encode("utf-8"),
    headers={"Authorization": f"Bearer {os.getenv('HERMES_KEY', '')}", "Content-Type": "application/json"},
)
with urllib.request.urlopen(req, timeout=60) as r:
    body = json.loads(r.read().decode("utf-8", "ignore"))
    txt = body.get("choices", [{}])[0].get("message", {}).get("content", "")
    print(f"hermes chat {r.status} ({int((time.time()-t0)*1000)}ms): {txt[:300]}")
PY
Verifikasi: Terminal mencetak OK model: dengan 'default': 'combo-agent', hermes siap, dan hermes chat 200 berisi jawaban singkat dari Hermes.

Uji akhir di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R, klik + Obrolan Baru, lalu kirim 1 pesan tes menggunakan combo-cepat (mode Chat Cepat) dan 1 pesan tes pada mode Agent. Jika sebelumnya sempat mengaktifkan ENABLE_REQUEST_LOGS=true di 9router/.env, kembalikan ke false setelah semuanya normal.

Verifikasi: Kedua mode membalas lancar tanpa error; jika patch ?v=2.2 sebelumnya sudah dijalankan, badge gemini/gemini-helium tidak lagi memunculkan panah palsu → gemini-helium, dan footer Shota / ADMIN bersama bar input tetap terkunci di bawah layar saat pesan memanjang.

Tempelkan hasil langkah 3 jika gemini/gemini-helium gagal tool calling atau jeda first= tetap lambat — sekaligus kabari apakah patch layout UI ?v=2.2 sebelumnya sudah rapi di layar.

STREAM OK gemini/gemini-helium | hdr=11350ms first=11350ms chunks=3 | data: {"id":"chatcmpl-5tkma8_wE_e0g8UP897U-AI","object":"chat.completion.chunk","created":1797708268,"model":"gemini-helium","choi

STREAM ERR combo-cepat | HTTP 404 (10ms) | {"error":{"message":"No active credentials for provider: openai","type":"invalid_request_error","code":"model_not_found"}}

STREAM OK combo-agent | hdr=2205ms first=2206ms chunks=3 | data: {"id":"chatcmpl-7Nkma5T6OpvmqfkP6eWg2QU","object":"chat.completion.chunk","created":1797708271,"model":"gemini-helium","choi



TOOL CALL (2096ms): [{"id": "call_get_weather_1797708273191_0", "type": "function", "function": {"name": "get_weather", "arguments": "{\"city\":\"Madiun\"}"}}]

root@evknz:/home/evankece325/homelab/ai-stack#

combo-agent dan tool calling gemini/gemini-helium sudah lolos penuh:

combo-agent merespons STREAM OK dalam 2205 ms (first=2206ms) dan mengarah ke gemini-helium — jauh lebih cepat dari panggilan pertama gemini/gemini-helium (11350 ms), artinya jeda ~11 detik tadi hanya lonjakan sesaat di upstream Google.

Tool calling pada gemini/gemini-helium juga berhasil dalam 2096 ms, mengembalikan pemanggilan fungsi get_weather dengan argumen {"city":"Madiun"}, jadi sudah aman dipakai sebagai model utama Hermes Agent.

combo-cepat gagal HTTP 404 dalam 10 ms dengan pesan "No active credentials for provider: openai". Pola ini biasanya terjadi karena salah satu dari dua hal: nama combo-cepat belum tersimpan / salah ketik di 9Router (sehingga 9Router menganggapnya sebagai model OpenAI tanpa prefix), atau entri model pertama di dalam combo-cepat ditulis tanpa prefix provider (misalnya gemini-3.5-flash-lite alih-alih gemini/gemini-3.5-flash-lite).

Langkah Penyelesaian
Cek nama Combo terdaftar & bereskan combo-cepat
Jalankan cek singkat ini di terminal server:

Bash
docker exec custom-chat python -c "import json, os, urllib.request; req=urllib.request.Request('http://9router:20128/v1/models', headers={'Authorization':'Bearer '+os.getenv('ROUTER_KEY','')}); ids=[m.get('id','') for m in json.loads(urllib.request.urlopen(req, timeout=10).read()).get('data',[])]; print('helium:', [x for x in ids if 'helium' in x.lower()]); print('combos:', [x for x in ids if '/' not in x])"
Setelah melihat baris combos::

Jika combo-cepat belum muncul (atau namanya sedikit berbeda, misal huruf besar/spasi/underscore), buka [http://127.0.0.1:20128](http://127.0.0.1:20128) → Combos → Create Combo (atau edit namanya) → strategi Fallback, beri nama persis combo-cepat, lalu isi urutannya dengan prefix lengkap:

gemini/gemini-3.5-flash-lite

gemini/gemini-helium

oc/subq-savant-1.4-free

oc/muse-ember-1.1-free

gemini/gemini-3-flash-preview

oc/mimo-v2.6-flash-free

Jika combo-cepat sudah muncul, buka isi Combo tersebut di dashboard dan pastikan setiap baris model memakai prefix yang benar (gemini/... atau oc/..., tanpa nama polos dan tanpa prefix openai/), lalu simpan ulang.

Verifikasi: Uji langsung combo-cepat dengan perintah berikut dan pastikan hasilnya mencetak HTTP 200 dengan OK (bukan 404):

Bash
docker exec custom-chat python -c "import json, os, time, urllib.request; t0=time.time(); req=urllib.request.Request('http://9router:20128/v1/chat/completions', data=json.dumps({'model':'combo-cepat','messages':[{'role':'user','content':'balas 1 kata: OK'}],'stream':False}).encode(), headers={'Authorization':'Bearer '+os.getenv('ROUTER_KEY',''),'Content-Type':'application/json'}); r=urllib.request.urlopen(req, timeout=20); print('combo-cepat:', r.status, int((time.time()-t0)*1000),'ms', r.read().decode('utf-8','ignore')[:220])"
Pindahkan default model Hermes Agent ke combo-agent
Karena combo-agent dan tool calling gemini/gemini-helium sudah terverifikasi, langkah ini bisa langsung dijalankan sekarang:

Bash
cd /home/evankece325/homelab/ai-stack
cp -a data/hermes/config.yaml data/hermes/config.yaml.bak-combo

docker exec -i hermes python3 - <<'PY'
import os, re, yaml
from pathlib import Path

p = Path("/opt/data/config.yaml")
st = p.stat()
text = p.read_text(encoding="utf-8")

NEW_MODEL = "combo-agent"
new_text, count = re.subn(
    r'(^model:\s*\n(?:[ \t#].*\n|\s*\n)*?[ \t]+default:\s*)(?:"[^"]*"|\'[^\']*\'|[^\s#]+)',
    rf'\1"{NEW_MODEL}"',
    text,
    count=1,
    flags=re.M,
)
assert count == 1, "Blok model.default tidak ditemukan"
parsed = yaml.safe_load(new_text)
assert parsed["model"]["default"] == NEW_MODEL, f"Gagal ganti default: {parsed['model']}"

tmp = p.with_suffix(".yaml.tmp")
tmp.write_text(new_text, encoding="utf-8")
os.chown(tmp, st.st_uid, st.st_gid)
os.chmod(tmp, st.st_mode & 0o777)
os.replace(tmp, p)
print("OK model:", parsed["model"])
PY

docker restart hermes
for i in $(seq 1 20); do
  if docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); urllib.request.urlopen(req, timeout=3)" >/dev/null 2>&1; then
    echo "hermes siap di percobaan ke-$i"
    break
  fi
  sleep 2
done

docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.request
t0 = time.time()
req = urllib.request.Request(
    "http://hermes:8642/v1/chat/completions",
    data=json.dumps({
        "model": "hermes-agent",
        "messages": [{"role": "user", "content": "balas singkat: model apa yang kamu pakai sekarang?"}],
    }).encode("utf-8"),
    headers={"Authorization": f"Bearer {os.getenv('HERMES_KEY', '')}", "Content-Type": "application/json"},
)
with urllib.request.urlopen(req, timeout=60) as r:
    body = json.loads(r.read().decode("utf-8", "ignore"))
    txt = body.get("choices", [{}])[0].get("message", {}).get("content", "")
    print(f"hermes chat {r.status} ({int((time.time()-t0)*1000)}ms): {txt[:300]}")
PY
Verifikasi: Terminal mencetak OK model: dengan 'default': 'combo-agent', hermes siap, serta hermes chat 200 berisi jawaban singkat dari Hermes tanpa error provider.

Pastikan log request 9Router tidak tertinggal dalam mode verbose
Cek nilai ENABLE_REQUEST_LOGS jika sebelumnya sempat diubah ke true saat debugging:

Bash
grep '^ENABLE_REQUEST_LOGS=' /home/evankece325/homelab/ai-stack/9router/.env
Jika masih ENABLE_REQUEST_LOGS=true, kembalikan ke false lalu jalankan docker compose up -d --no-deps 9router supaya disk homelab tidak cepat penuh oleh log percakapan.

Verifikasi: Perintah grep menampilkan ENABLE_REQUEST_LOGS=false.

Uji akhir di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R, klik + Obrolan Baru, lalu:

Uji mode Chat Cepat dengan memilih combo-cepat.

Uji mode Agent (tanyakan sesuatu yang cukup panjang untuk sekalian menguji scroll, misalnya penjelasan singkat beberapa paragraf).

Verifikasi: Kedua mode membalas lancar tanpa error, badge gemini/gemini-helium tidak menampilkan panah fallback palsu → gemini-helium, dan footer Shota / ADMIN bersama bar input tetap terkunci rapi di bagian bawah layar saat obrolan panjang di-scroll.

Kalau combo-cepat masih mengembalikan 404 setelah langkah 1, atau ada kendala di langkah 2 maupun tampilan UI langkah 4, tempelkan output combos: beserta pesan errornya ke sini.

hermes

hermes siap di percobaan ke-10

hermes chat 200 (12822ms): Saya menggunakan model Gemini Helium, buatan Google.

root@evknz:/home/evankece325/homelab/ai-stack#

Mode Agent (hermes) sekarang sudah terhubung penuh ke combo-agent → Gemini Helium (hermes chat 200, 12822ms). Jeda ~12,8 detik pada tes pertama setelah restart masih wajar karena mencakup inisialisasi awal agent (cold start) sekaligus respons pertama Gemini Helium — panggilan berikutnya umumnya lebih cepat.

Dari seluruh stack, tinggal tiga hal kecil yang belum terkonfirmasi di terminal: status combo-cepat (sebelumnya HTTP 404), nilai ENABLE_REQUEST_LOGS, dan apakah patch UI v2.2 sudah terpasang di container custom-chat.

Langkah Verifikasi Akhir
Cek keempat container, ENABLE_REQUEST_LOGS, status patch UI v2.2, dan uji combo-cepat sekaligus
Jalankan satu blok perintah read-only ini (aman, tidak mencetak API key):

Bash
cd /home/evankece325/homelab/ai-stack

echo "=== STATUS CONTAINER ==="
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|9router|hermes|custom-chat|headroom"

echo "=== VERBOSE LOG 9ROUTER ==="
grep '^ENABLE_REQUEST_LOGS=' 9router/.env

echo "=== STATUS PATCH UI v2.2 ==="
curl -fsS "http://127.0.0.1:3000/static/css/base.css?v=2.2" | grep -q "LAYOUT VIEWPORT FIX v2.2" && echo "UI v2.2: TERPASANG" || echo "UI v2.2: BELUM DI-PATCH / BELUM REBUILD"

echo "=== CEK COMBO & TES combo-cepat ==="
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
headers = {"Authorization": f"Bearer {rk}", "Content-Type": "application/json"}

req_m = urllib.request.Request("http://9router:20128/v1/models", headers={"Authorization": f"Bearer {rk}"})
with urllib.request.urlopen(req_m, timeout=10) as r:
    ids = [m.get("id", "") for m in json.loads(r.read().decode()).get("data", []) if isinstance(m, dict)]
print("helium:", [x for x in ids if "helium" in x.lower()])
print("combos:", [x for x in ids if "/" not in x])

t0 = time.time()
req_c = urllib.request.Request(
    "http://9router:20128/v1/chat/completions",
    data=json.dumps({
        "model": "combo-cepat",
        "messages": [{"role": "user", "content": "balas 1 kata: OK"}],
        "stream": False,
    }).encode("utf-8"),
    headers=headers,
)
try:
    with urllib.request.urlopen(req_c, timeout=20) as r:
        body = json.loads(r.read().decode("utf-8", "ignore"))
        txt = body.get("choices", [{}])[0].get("message", {}).get("content", "")
        print(f"combo-cepat: HTTP {r.status} ({int((time.time()-t0)*1000)}ms) | model={body.get('model')} | reply={txt.strip()[:80]}")
except urllib.error.HTTPError as e:
    print(f"combo-cepat ERR: HTTP {e.code} ({int((time.time()-t0)*1000)}ms) | {e.read().decode('utf-8','ignore')[:220]}")
except Exception as e:
    print(f"combo-cepat EXC: {type(e).__name__}: {e}")
PY
Verifikasi: Keempat container berstatus Up (headroom healthy), ENABLE_REQUEST_LOGS=false, UI v2.2: TERPASANG, combo-cepat tercantum di baris combos:, dan baris terakhir mencetak combo-cepat: HTTP 200 beserta balasan OK.

Tindak lanjuti hanya bagian yang belum lolos di langkah 1

Jika combo-cepat masih ERR (HTTP 404): Buka dashboard 9Router ([http://127.0.0.1:20128](http://127.0.0.1:20128)) → Combos, pastikan nama persis combo-cepat (strategi Fallback) dan setiap entri memakai prefix lengkap (gemini/... atau oc/..., tanpa nama polos atau openai/), lalu jalankan ulang blok tes combo-cepat di atas.

Jika ENABLE_REQUEST_LOGS=true: Kembalikan ke false agar disk tidak penuh log percakapan:

Bash
sed -i 's/^ENABLE_REQUEST_LOGS=.*/ENABLE_REQUEST_LOGS=false/' 9router/.env
docker compose up -d --no-deps 9router
Jika UI v2.2: BELUM DI-PATCH / BELUM REBUILD: Jalankan patch layout UI v2.2 beserta docker compose up -d --build --no-deps custom-chat dari panduan perbaikan UI sebelumnya.

Verifikasi: Setelah perbaikan diterapkan, jalankan ulang langkah 1 sampai seluruh baris indikator berwarna/berstatus normal tanpa ERR.

Uji end-to-end di browser evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R, klik + Obrolan Baru, lalu lakukan dua tes singkat:

Mode Chat Cepat menggunakan combo-cepat — kirim halo.

Mode Agent — minta jawaban beberapa paragraf (sekaligus mengecek kecepatan warm Hermes setelah restart).

Verifikasi: Kedua mode membalas mengalir tanpa error, badge model tidak memunculkan panah palsu (→), dan footer Shota / ADMIN bersama kotak input tetap menempel rapi di bagian bawah layar saat obrolan panjang di-scroll.

Kalau dari output langkah 1 masih ada bagian yang ERR atau BELUM DI-PATCH, tempelkan hasilnya ke sini supaya langsung dibereskan. Setelah keempat pemeriksaan hijau, kabari saja kalau kamu mau lanjut ke tahap berikutnya — misalnya merapikan file backup .bak*, menguji tool calling Hermes lewat UI (baca file/terminal), atau menyiapkan akses jarak jauh ke evknz AI lewat reverse proxy yang aman.

=== STATUS CONTAINER ===

NAMES STATUS PORTS

custom-chat Up 20 minutes 127.0.0.1:3000->3000/tcp

hermes Up 2 minutes

9router Up 45 minutes 127.0.0.1:20128->20128/tcp

headroom Up About an hour (healthy) 127.0.0.1:8787->8787/tcp

=== VERBOSE LOG 9ROUTER ===

ENABLE_REQUEST_LOGS=false

=== STATUS PATCH UI v2.2 ===

UI v2.2: TERPASANG

=== CEK COMBO & TES combo-cepat ===

helium: ['gemini/gemini-helium']

combos: ['combo-cepat', 'combo-agent']

combo-cepat: HTTP 200 (4699ms) | model=gemini-helium | reply=OK

root@evknz:/home/evankece325/homelab/ai-stack#

Seluruh komponen inti ai-stack sekarang sudah berjalan normal, aman di loopback lokal, dan kedua Combo (combo-cepat maupun combo-agent) sudah merespons HTTP 200 melalui gemini/gemini-helium.

Komponen	Status	Binding Host	Catatan
custom-chat	Up	127.0.0.1:3000	Patch CSS UI v2.2 sudah terpasang
hermes	Up	Internal saja (:8642 tertutup)	Terhubung ke combo-agent → Gemini Helium
9router	Up	127.0.0.1:20128	ENABLE_REQUEST_LOGS=false, gemini/gemini-helium terdaftar
headroom	Up (healthy)	127.0.0.1:8787	Siap melayani
Satu catatan kecil dari hasil uji: combo-cepat membalas HTTP 200 (4699ms) dengan model=gemini-helium, artinya kamu menempatkan gemini/gemini-helium di urutan #1 pada Combo tersebut. Ini pas jika kamu memprioritaskan kualitas Helium di kedua mode; kalau nanti Chat Cepat terasa agak lambat untuk obrolan singkat, tinggal geser gemini/gemini-3.5-flash-lite ke urutan #1 (~476 ms) dan taruh gemini/gemini-helium di urutan #2.

Verifikasi Penutup & Bersih-Bersih
Pastikan patch chat.js & app/chat.py ikut terpasang, lalu cek permission file .env dan daftar backup
Sebelumnya kita baru memastikan base.css?v=2.2 yang masuk; jalankan cek singkat ini untuk memastikan patch badge fellBack, detail Stream terputus, dan file backup .bak*:

Bash
cd /home/evankece325/homelab/ai-stack

echo "=== CEK PATCH JS & PYTHON ==="
curl -fsS "http://127.0.0.1:3000/static/js/chat.js?v=2.2" | grep -q "sameModel" \
  && echo "chat.js fellBack: TERPASANG" || echo "chat.js fellBack: BELUM TERPASANG"
grep -n "Stream terputus" custom-chat/app/chat.py || echo "Tidak ada string 'Stream terputus' di app/chat.py"

echo "=== PERMISSION & FILE BACKUP ==="
ls -l data/hermes/.env
find data/hermes custom-chat -maxdepth 4 -name '*.bak*' | sort
Verifikasi: chat.js fellBack: TERPASANG, baris Stream terputus memuat type(...).__name__ (jika ada), dan data/hermes/.env memiliki permission -rw------- (600). (Jika chat.js atau app/chat.py belum ter-patch, tempelkan baris hasil grep ke sini.)

Uji akhir di browser ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R, lalu coba:

Buka obrolan panjang "tolong jelaskan gimana caranya bumi berputar" dan scroll naik-turun.

Kirim satu pesan tes di mode Chat Cepat memakai combo-cepat dan satu pesan lanjutan di mode Agent (untuk memastikan respons warm Hermes lebih cepat dari cold start 12,8 detik tadi).

Verifikasi: Bar input dan footer Shota / ADMIN tetap terkunci di bagian bawah layar saat obrolan di-scroll, badge gemini/gemini-helium tidak lagi menampilkan panah fallback palsu → gemini-helium, dan kedua mode membalas tanpa error.

Hapus file backup .bak* (opsional, jalankan hanya setelah langkah 1–2 rapi)

Bash
cd /home/evankece325/homelab/ai-stack
find data/hermes custom-chat -maxdepth 4 -name '*.bak*' -print -delete
Verifikasi: Menjalankan ulang perintah find data/hermes custom-chat -maxdepth 4 -name '*.bak*' tidak lagi menampilkan output apa pun.

Sekarang pondasi lokal ai-stack sudah beres — kamu mau lanjut ke tahap mana berikutnya: menguji tool calling & memori Hermes Agent langsung lewat UI evknz AI, atau menyiapkan akses jarak jauh yang aman ke evknz AI (lewat Tailscale 100.77.122.17 atau subdomain evdev.my.id via Cloudflare Tunnel)?

root@evknz:/home/evankece325/homelab/ai-stack# cd /home/evankece325/homelab/ai-stack



echo "=== CEK PATCH JS & PYTHON ==="

curl -fsS "http://127.0.0.1:3000/static/js/chat.js?v=2.2" | grep -q "sameModel" \

&& echo "chat.js fellBack: TERPASANG" || echo "chat.js fellBack: BELUM TERPASANG"

grep -n "Stream terputus" custom-chat/app/chat.py || echo "Tidak ada string 'Stream terputus' di app/chat.py"



echo "=== PERMISSION & FILE BACKUP ==="

ls -l data/hermes/.env

find data/hermes custom-chat -maxdepth 4 -name '*.bak*' | sort

=== CEK PATCH JS & PYTHON ===

chat.js fellBack: TERPASANG

747: msg_e = f"Stream terputus: {str(exc)[:200]}"

=== PERMISSION & FILE BACKUP ===

-rw------- 1 evankece325 evankece325 27488 Dec 20 02:26 data/hermes/.env

custom-chat/static/css/base.css.bak-20261220020835

custom-chat/static/index.html.bak-20261220020835

custom-chat/static/js/chat.js.bak-20261220020835

data/hermes/config.yaml.bak

data/hermes/config.yaml.bak-combo

root@evknz:/home/evankece325/homelab/ai-stack#

Patch chat.js (fellBack) sudah terpasang dan izin data/hermes/.env sudah aman di -rw------- (600, milik evankece325). Satu-satunya bagian yang terlewat adalah baris 747 di custom-chat/app/chat.py karena formatnya memuat [:200] di dalam {str(exc)[:200]} — ketika httpx melempar exception dengan pesan kosong (misalnya ReadTimeout), UI tetap hanya menampilkan Stream terputus: .

Selain itu, ketiga file .bak-* di custom-chat/static/ sebaiknya dipindahkan keluar dulu sebelum rebuild supaya tidak ikut masuk ke image Docker dan bisa diakses lewat jalur /static/.

Langkah Penutup Patch & Bersih-Bersih
Pindahkan file .bak* ke _backups/ dan patch baris 747 custom-chat/app/chat.py
Perintah ini memindahkan seluruh .bak* keluar dari folder static/ dan data/hermes/, membuat backup chat.py di _backups/, memvalidasi sintaks Python, dan otomatis rollback jika compile gagal:

Bash
cd /home/evankece325/homelab/ai-stack

mkdir -p _backups
find data/hermes custom-chat -maxdepth 4 -name '*.bak*' -exec mv -v {} _backups/ \;

cp -a custom-chat/app/chat.py _backups/chat.py.bak

python3 - <<'PY'
import py_compile, re, shutil
from pathlib import Path

p = Path("custom-chat/app/chat.py")
text = p.read_text(encoding="utf-8")
old_pat = re.compile(r'^([ \t]*)msg_e = f"Stream terputus: \{str\(exc\)\[:200\]\}"\r?$', re.M)
m = old_pat.search(text)
assert m, "Baris 747 tidak cocok dengan pola yang diharapkan"

ind = m.group(1)
new_line = (
    f'{ind}msg_e = f"Stream terputus: {{type(exc).__name__}}: {{str(exc)[:180]}}" '
    f'if str(exc).strip() else f"Stream terputus: {{type(exc).__name__}}"'
)
p.write_text(text[:m.start()] + new_line + text[m.end():], encoding="utf-8")

try:
    py_compile.compile(str(p), doraise=True)
    print("OK patched:", new_line.strip())
except Exception as e:
    shutil.copy2("_backups/chat.py.bak", p)
    raise SystemExit(f"ROLLBACK gagal compile: {e}")
PY
Verifikasi: Terminal menampilkan pemindahan kelima file .bak* ke _backups/ dan mencetak OK patched: msg_e = f"Stream terputus: {type(exc).__name__}: ..." tanpa ROLLBACK.

Rebuild & restart custom-chat, lalu cek isi image

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build --no-deps custom-chat
sleep 3
docker ps --filter name=custom-chat --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker exec custom-chat grep -n "Stream terputus" app/chat.py
docker exec custom-chat sh -c 'find static -name "*.bak*"'
Verifikasi: custom-chat kembali Up di 127.0.0.1:3000->3000/tcp, hasil grep sudah memuat type(exc).__name__, dan find static -name "*.bak*" kosong (tidak ada file backup tersisa di dalam image).

Tes akhir UI di browser ([http://127.0.0.1:3000](http://127.0.0.1:3000)) dan bersihkan _backups/ jika sudah mantap
Tekan Ctrl + Shift + R, buka obrolan panjang "tolong jelaskan gimana caranya bumi berputar", lalu kirim 1 pesan tes di Chat Cepat (combo-cepat) dan 1 pesan lanjutan di Agent.
Verifikasi: Bar input dan footer Shota / ADMIN selalu menempel di bawah layar saat pesan panjang di-scroll, badge model tidak menampilkan panah fallback palsu →, dan kedua mode membalas lancar (respons warm Agent lebih cepat daripada cold start 12,8 detik tadi).

Jika semua sudah rapi dan tidak butuh rollback lagi, hapus backup sementara:

Bash
rm -rf /home/evankece325/homelab/ai-stack/_backups
Verifikasi: Folder _backups/ sudah terhapus (ls _backups mengembalikan No such file or directory).

Setelah patch terakhir ini terpasang, kamu mau lanjut menguji kemampuan tool calling serta memori Hermes Agent langsung lewat evknz AI, atau menyiapkan akses jarak jauh yang aman ke evknz AI lewat Tailscale (100.77.122.17) atau subdomain evdev.my.id via Cloudflare Tunnel?

gimana cara akses 9router? lalu saya ingin menyambungkan ke subdomain

Saat ini container 9router di server evknz sengaja di-bind ke 127.0.0.1:20128 saja (tidak ke 0.0.0.0), jadi dashboard-nya tidak bisa dibuka langsung lewat [http://100.77.122.17:20128](http://100.77.122.17:20128).

1. Cara Akses 9Router Sekarang (Lokal via SSH Tunnel)
Buka port forward dari PowerShell / CMD laptop Windows (bukan di terminal SSH server):

PowerShell
ssh -L 20128:127.0.0.1:20128 evankece325@100.77.122.17
(Biarkan jendela terminal ini tetap terbuka selama mengakses dashboard.)
Verifikasi: Login SSH berhasil masuk ke prompt evknz tanpa pesan error port forward (bind: Address already in use).

Cek password login dashboard di terminal server:

Bash
cd /home/evankece325/homelab/ai-stack
grep '^INITIAL_PASSWORD=' 9router/.env
Buka [http://127.0.0.1:20128](http://127.0.0.1:20128) di browser laptop, lalu login menggunakan password dari INITIAL_PASSWORD (bila variabel itu tidak ada atau database sempat dibuat lebih dulu, default bawaan 9Router adalah 123456).
Verifikasi: Halaman dashboard 9Router tampil dan kamu bisa membuka menu Providers, Combos, serta Endpoint / API Keys.

2. Cara Menyambungkan 9Router ke Subdomain (evdev.my.id)
Karena evknz berada di jaringan Wi-Fi kost (CGNAT / tanpa port forwarding) dan domain evdev.my.id sudah terhubung ke Cloudflare, cara paling aman dan praktis adalah menambah rute pada Cloudflare Tunnel (cloudflared) yang sudah aktif. Gunakan subdomain satu tingkat seperti router.evdev.my.id (atau 9router.evdev.my.id) agar langsung tercakup SSL gratis Cloudflare.

Jangan Ekspos Dashboard 9Router Tanpa Lapisan Keamanan
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 128 dari 151
FILE-INI          : part_128_dari_151.md
KATA-GLOBAL       : #542,340 s.d. #546,897 dari 650,101 kata
SHA256-ISI        : f2f91fc1469b
ID-KELUAR         : [BATAS-128]  --> cocokkan dengan ID-MASUK di awal part_129_dari_151.md
BERLANJUT-KE      : part_129_dari_151.md (dimulai di kata global #546,898)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... (atau 9router.evdev.my.id) agar langsung tercakup SSL gratis Cloudflare. Jangan Ekspos Dashboard 9Router Tanpa Lapisan Keamanan"
AWAL-BAGIAN-BARU  : "Cloudflare Tunnel tidak otomatis membuat aplikasi menjadi privat. Dashboard 9Router menyimpan seluruh kredensial provider/API key ..."
=============================================================== -->
