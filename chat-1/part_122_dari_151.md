<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 122 dari 151
FILE-INI          : part_122_dari_151.md
KATA-GLOBAL       : #514,788 s.d. #519,383 dari 650,101 kata (4,596 kata)
SHA256-ISI        : 73477a59ef6c
ID-MASUK          : [BATAS-121]  <-- cocokkan dengan ID-KELUAR di akhir part_121_dari_151.md
TERSAMBUNG-DARI   : part_121_dari_151.md (berakhir di kata global #514,787)
AKHIR-BAGIAN-LALU : "... r=urllib.request.urlopen(req, timeout=5); print('9router:', r.status, r.read().decode()[:300])" Verifikasi: Terminal mencetak 9router: 200 beserta potongan JSON daftar model."
AWAL-BAGIAN-INI   : "Jika pada langkah 4 salah satunya masih gagal menjadi Up (atau langkah 2 tidak mencetak ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Jika pada langkah 4 salah satunya masih gagal menjadi Up (atau langkah 2 tidak mencetak COMPOSE OK), tempelkan output langkah 1–4 ke sini — perintah di atas aman ditempel karena tidak mencetak nilai API key kamu.

root@evknz:~# docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|custom-chat|hermes|9router|headroom"

NAMES STATUS PORTS

hermes Created

custom-chat Created

9router Up About a minute 127.0.0.1:20128->20128/tcp

headroom Up 39 minutes (healthy) 127.0.0.1:8787->8787/tcp

root@evknz:~#

Status Created pada hermes dan custom-chat berarti kedua container sudah selesai dibuat Docker, tetapi belum sempat dijalankan (start). Ini biasanya terjadi karena proses docker compose up -d --force-recreate sebelumnya terputus tepat setelah 9router selesai di-recreate (terlihat dari uptime-nya yang turun dari 22 menit menjadi Up About a minute), atau gagal saat mulai menyalakan salah satu container.

Jalankan langsung hermes dan custom-chat tanpa menyentuh 9router
Perintah docker start langsung memulai container yang sudah dibuat dan segera memunculkan pesan error asli bila ada kendala (port bentrok, network, atau volume mount):

Bash
docker start hermes custom-chat
sleep 3
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|custom-chat|hermes|9router|headroom"
Verifikasi: hermes dan custom-chat berubah dari Created menjadi Up ..., dan custom-chat kembali menampilkan 127.0.0.1:3000->3000/tcp.

Cek alasan gagal start & pastikan 9router tidak crash-loop
Jalankan jika di langkah 1 ada yang gagal menjadi Up, langsung keluar, atau untuk memastikan 9router memang baru di-recreate (bukan terus-menerus restart):

Bash
docker inspect --format '{{.Name}} | status={{.State.Status}} | restarts={{.RestartCount}} | exit={{.State.ExitCode}} | err={{.State.Error}}' hermes custom-chat 9router
docker logs custom-chat --tail 20 2>&1
echo "---"
docker logs hermes --tail 20 2>&1
Verifikasi: Kondisi sehat menampilkan status=running, restarts=0, dan err= kosong pada ketiganya, tanpa error baru di log.

Pastikan API Key 9router terpasang valid di kedua container & uji /v1/models
Setelah keduanya Up, cek isi env (tanpa mencetak nilai key-nya) lalu tes koneksi custom-chat ke 9router:

Bash
docker exec custom-chat python -c "import os; k=os.getenv('ROUTER_KEY',''); print('custom-chat ROUTER_KEY len=', len(k), 'placeholder=', 'TEMPEL_' in k)"
docker exec hermes sh -c 'k="${OPENAI_API_KEY:-}"; case "$k" in *TEMPEL_*) p=yes;; *) p=no;; esac; case "$k" in *dummy*) d=yes;; *) d=no;; esac; echo "hermes OPENAI_API_KEY len=${#k} placeholder=$p dummy=$d"'
docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://9router:20128/v1/models', headers={'Authorization':'Bearer '+os.getenv('ROUTER_KEY','')}); r=urllib.request.urlopen(req, timeout=5); print('9router:', r.status, r.read().decode()[:300])"
Verifikasi: len= lebih dari 0, placeholder=False/no, dummy=no, dan baris terakhir mencetak 9router: 200 beserta potongan JSON daftar model (bukan 401). (Jika masih 401 atau placeholder=yes, berarti API key dari dashboard 9router belum terisi ke custom-chat/.env dan .env root.)

Uji di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R, cek dropdown model di samping tombol Agent, lalu kirim 1 pesan tes pada mode Chat Cepat dan mode Agent.
Verifikasi: Kedua indikator kanan atas hijau, dropdown menampilkan model/combo dari 9router (bukan hanya auto (9Router)), dan balasan AI mengalir tanpa kartu Upstream 401.

Kalau di langkah 1 docker start memunculkan error, atau langkah 2/3 menunjukkan restarts bertambah atau kode selain 200, tempelkan outputnya ke sini (aman, perintah di atas tidak menampilkan API key kamu).

root@evknz:~# docker start hermes custom-chat

sleep 3

docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|custom-chat|hermes|9router|headroom"

hermes

custom-chat

NAMES STATUS PORTS

hermes Up 5 seconds

custom-chat Up 3 seconds 127.0.0.1:3000->3000/tcp

9router Up 2 minutes 127.0.0.1:20128->20128/tcp

headroom Up 41 minutes (healthy) 127.0.0.1:8787->8787/tcp

root@evknz:~#

Keempat container (hermes, custom-chat, 9router, headroom) sekarang sudah Up, dan 9router tetap stabil (Up 2 minutes). Selanjutnya tinggal memastikan API key 9router sudah terbaca dengan benar oleh kedua container dan jalur balasan AI lolos end-to-end.

Uji ROUTER_KEY, 9router /v1/models, OPENAI_API_KEY Hermes, dan hermes chat sekaligus

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
print("custom-chat ROUTER_KEY len=", len(rk), "placeholder=", "TEMPEL_" in rk)

try:
    req = urllib.request.Request(
        "http://9router:20128/v1/models",
        headers={"Authorization": f"Bearer {rk}"},
    )
    with urllib.request.urlopen(req, timeout=15) as r:
        body = json.loads(r.read().decode("utf-8"))
        data = body.get("data", [])
        ids = [m.get("id") for m in data if isinstance(m, dict)][:8]
        print(f"9router /v1/models: {r.status} | total={len(data)} | sample={ids}")
except urllib.error.HTTPError as e:
    print(f"9router /v1/models ERR: {e.code} {e.read().decode('utf-8', 'ignore')[:200]}")
except Exception as e:
    print(f"9router /v1/models ERR: {e}")

try:
    req = urllib.request.Request(
        "http://hermes:8642/v1/chat/completions",
        data=json.dumps({
            "model": "hermes-agent",
            "messages": [{"role": "user", "content": "balas singkat: ok"}],
        }).encode("utf-8"),
        headers={
            "Authorization": f"Bearer {os.getenv('HERMES_KEY', '')}",
            "Content-Type": "application/json",
        },
    )
    with urllib.request.urlopen(req, timeout=60) as r:
        print(f"hermes chat: {r.status} | {r.read().decode('utf-8', 'ignore')[:300]}")
except urllib.error.HTTPError as e:
    print(f"hermes chat ERR: {e.code} {e.read().decode('utf-8', 'ignore')[:300]}")
except Exception as e:
    print(f"hermes chat ERR: {e}")
PY

docker exec hermes sh -c 'k="${OPENAI_API_KEY:-}"; echo "hermes OPENAI_API_KEY len=${#k} dummy=$(printf %s "$k" | grep -qi dummy && echo yes || echo no)"'
Verifikasi: Kedua panjang key (len=) lebih dari 0 dengan placeholder= False dan dummy=no, 9router /v1/models mencetak 200 diikuti jumlah dan contoh ID model, serta hermes chat mencetak 200 dengan balasan singkat.

Tes kirim pesan di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R di browser, pastikan ● 9Router dan ● Hermes hijau, pilih salah satu model di dropdown (bukan lagi hanya auto (9Router)), lalu kirim 1 pesan tes pada mode Chat Cepat dan 1 pesan tes pada mode Agent.
Verifikasi: Balasan AI mengalir (streaming) tanpa kartu Upstream 401, dan tetap tersimpan setelah F5.

Kalau di langkah 1 9router /v1/models sudah 200 tetapi hermes chat masih error (misalnya karena Hermes belum membaca env OPENAI_BASE_URL atau butuh konfigurasi file di data/hermes), kirim hasil output langkah 1 bersama docker logs hermes --tail 25 dan ls -la /home/evankece325/homelab/ai-stack/data/hermes — semuanya aman ditempel karena tidak menampilkan isi API key.

custom-chat ROUTER_KEY len= 0 placeholder= False

9router /v1/models ERR: 401 {"error":"API key required for remote API access"}

hermes chat: 200 | {"id": "chatcmpl-ffbdf75216214e9dac8422b78d7dd", "object": "chat.completion", "created": 1797706012, "model": "hermes-agent", "choices": [{"index": 0, "message": {"role": "assistant", "content": "\u26a0\ufe0f Hermes is not connected to any AI provider yet. Run `hermes model` to pick one, type `/logi

hermes OPENAI_API_KEY len=0 dummy=no

root@evknz:~#

Hasilnya sudah jelas: jalur custom-chat → hermes:8642 sebenarnya sudah berhasil (200) — jadi autentikasi HERMES_KEY dan jaringan ai_nw sudah beres. Yang masih kosong dan menahan kedua AI sekarang adalah:

ROUTER_KEY di custom-chat kosong (len=0), makanya 9router terus mengembalikan 401 {"error":"API key required for remote API access"}.

OPENAI_API_KEY di hermes juga kosong (len=0), dan Hermes sendiri belum memilih provider/model (muncul pesan Hermes is not connected to any AI provider yet).

(Catatan: OPENAI_API_KEY berubah dari dummy menjadi len=0 karena docker-compose.yml sudah memakai ${NINE_ROUTER_API_KEY}, sementara variabel itu belum terisi di .env root.)

Langkah Perbaikan
Sambungkan minimal 1 provider dan buat API Key di dashboard 9router
Kalau dashboard 9router belum terbuka di browser laptop Windows kamu, jalankan tunnel ini di PowerShell/CMD laptop (bukan di terminal SSH server):   
gemini-code-1797690966329.md

PowerShell
ssh -L 20128:127.0.0.1:20128 evankece325@100.77.122.17
Cek password login dashboard lewat terminal server (INITIAL_PASSWORD, atau coba default 123456 jika database sempat terinisialisasi lebih dulu):

Bash
grep '^INITIAL_PASSWORD=' /home/evankece325/homelab/ai-stack/9router/.env
Buka [http://127.0.0.1:20128](http://127.0.0.1:20128) di browser, login, hubungkan minimal 1 provider/model (atau combo), lalu buat 1 API Key di menu manajemen API key dashboard dan salin nilainya. (Jika kamu sudah punya provider dan API Key aktif di 9router, langsung loncat ke langkah 2.)

Verifikasi: Di dashboard 9router terlihat minimal satu provider/model aktif dan kamu sudah memegang satu string API key baru.

Simpan API Key ke .env (custom-chat & root) lalu muat ulang kedua container
Jalankan blok ini di terminal server (root@evknz:~#). Saat diminta, tempel API Key 9router lalu tekan Enter (tanpa 9router ikut di-restart):

Bash
cd /home/evankece325/homelab/ai-stack
read -r -p "Tempel API Key 9Router lalu Enter: " NR_KEY
NR_KEY="$(printf '%s' "$NR_KEY" | tr -d '[:space:]')"
if [ -z "$NR_KEY" ]; then
  echo "BATAL: API key masih kosong."
else
  touch custom-chat/.env .env
  grep -v '^ROUTER_KEY=' custom-chat/.env > custom-chat/.env.tmp || true
  printf 'ROUTER_KEY=%s\n' "$NR_KEY" >> custom-chat/.env.tmp
  mv custom-chat/.env.tmp custom-chat/.env

  grep -v '^NINE_ROUTER_API_KEY=' .env > .env.tmp || true
  printf 'NINE_ROUTER_API_KEY=%s\n' "$NR_KEY" >> .env.tmp
  mv .env.tmp .env

  grep -n 'OPENAI_' docker-compose.yml
  docker compose up -d --no-deps custom-chat hermes
  echo "SELESAI: len=${#NR_KEY}"
fi
Verifikasi: Terminal mencetak OPENAI_BASE_URL=[http://9](http://9)router:20128/v1, OPENAI_API_KEY=${NINE_ROUTER_API_KEY}, dan SELESAI: len=... (angka lebih dari 0). Pastikan tidak ada pesan error Compose.

Uji 9router /v1/models, OPENAI_API_KEY Hermes, dan hermes chat
Tunggu sekitar 5 detik setelah langkah 2 selesai, lalu jalankan pengecekan ini:

Bash
docker exec custom-chat python -c "import os; print('custom-chat ROUTER_KEY len=', len(os.getenv('ROUTER_KEY','')))"
docker exec hermes sh -c 'echo "hermes OPENAI_API_KEY len=${#OPENAI_API_KEY}"'

docker exec -i custom-chat python - <<'PY'
import json, os, urllib.error, urllib.request
try:
    req = urllib.request.Request(
        "http://9router:20128/v1/models",
        headers={"Authorization": f"Bearer {os.getenv('ROUTER_KEY', '')}"},
    )
    with urllib.request.urlopen(req, timeout=15) as r:
        data = json.loads(r.read().decode("utf-8")).get("data", [])
        print(f"9router /v1/models: {r.status} | total={len(data)} | sample={[m.get('id') for m in data[:8] if isinstance(m, dict)]}")
except urllib.error.HTTPError as e:
    print(f"9router /v1/models ERR: {e.code} {e.read().decode('utf-8', 'ignore')[:200]}")

try:
    req = urllib.request.Request(
        "http://hermes:8642/v1/chat/completions",
        data=json.dumps({
            "model": "hermes-agent",
            "messages": [{"role": "user", "content": "balas singkat: ok"}],
        }).encode("utf-8"),
        headers={
            "Authorization": f"Bearer {os.getenv('HERMES_KEY', '')}",
            "Content-Type": "application/json",
        },
    )
    with urllib.request.urlopen(req, timeout=60) as r:
        print(f"hermes chat: {r.status} | {r.read().decode('utf-8', 'ignore')[:350]}")
except urllib.error.HTTPError as e:
    print(f"hermes chat ERR: {e.code} {e.read().decode('utf-8', 'ignore')[:300]}")
PY
Verifikasi: Kedua len= lebih dari 0, 9router /v1/models mencetak 200 diikuti jumlah dan contoh model, dan hermes chat mencetak 200 berisi balasan normal (bukan lagi peringatan not connected to any AI provider yet).

Cek langsung di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R di browser, buka dropdown model di sebelah tombol Agent, pilih salah satu model/combo dari 9router, lalu kirim pesan tes pada mode Chat Cepat dan mode Agent.

Verifikasi: Dropdown tidak lagi hanya menampilkan auto (9Router), indikator ● 9Router dan ● Hermes tetap hijau, balasan AI mengalir normal, dan riwayat bertahan setelah F5.

(Catatan jika di langkah 3 9router /v1/models sudah 200 tapi hermes chat masih menampilkan ⚠️ Hermes is not connected to any AI provider yet, jalankan ls -la /home/evankece325/homelab/ai-stack/data/hermes dan docker exec hermes sh -c 'ls -la /opt/data; which hermes; grep -viE "key|token|secret|password" /opt/data/config.yaml 2>/dev/null || true' lalu tempelkan hasilnya ke sini — saya langsung arahkan konfigurasi provider custom 9router di Hermes.)

custom-chat ROUTER_KEY len= 35

hermes OPENAI_API_KEY len=35

9router /v1/models: 200 | total=30 | sample=['gemini/gemini-4-hydrogen', 'gemini/gemini-4-argon', 'gemini/gemini-3.8-flash', 'gemini/gemini-3.7-flash', 'gemini/gemini-3.6-flash', 'gemini/gemini-3.5-flash-lite', 'gemini/gemini-3.1-pro-preview', 'gemini/gemini-3.1-flash-lite-preview']

Traceback (most recent call last):

File "/usr/local/lib/python3.12/urllib/request.py", line 1357, in do_open

h.request(req.get_method(), req.selector, req.data, headers,

File "/usr/local/lib/python3.12/http/client.py", line 1386, in request

self._send_request(method, url, body, headers, encode_chunked)

File "/usr/local/lib/python3.12/http/client.py", line 1432, in _send_request

self.endheaders(body, encode_chunked=encode_chunked)

File "/usr/local/lib/python3.12/http/client.py", line 1381, in endheaders

self._send_output(message_body, encode_chunked=encode_chunked)

File "/usr/local/lib/python3.12/http/client.py", line 1141, in _send_output

self.send(msg)

File "/usr/local/lib/python3.12/http/client.py", line 1085, in send

self.connect()

File "/usr/local/lib/python3.12/http/client.py", line 1051, in connect

self.sock = self._create_connection(

^^^^^^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/socket.py", line 865, in create_connection

raise exceptions[0]

File "/usr/local/lib/python3.12/socket.py", line 850, in create_connection

sock.connect(sa)

ConnectionRefusedError: [Errno 111] Connection refused



During handling of the above exception, another exception occurred:



Traceback (most recent call last):

File "<stdin>", line 25, in <module>

File "/usr/local/lib/python3.12/urllib/request.py", line 215, in urlopen

return opener.open(url, data, timeout)

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 515, in open

response = self._open(req, data)

^^^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 532, in _open

result = self._call_chain(self.handle_open, protocol, protocol +

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 492, in _call_chain

result = func(*args)

^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 1386, in http_open

return self.do_open(http.client.HTTPConnection, req)

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "/usr/local/lib/python3.12/urllib/request.py", line 1360, in do_open

raise URLError(err)

urllib.error.URLError: <urlopen error [Errno 111] Connection refused>

root@evknz:/home/evankece325/homelab/ai-stack#

Koneksi custom-chat → 9router sudah beres sepenuhnya: kedua key (ROUTER_KEY dan OPENAI_API_KEY) sudah terbaca sepanjang 35 karakter, dan 9router /v1/models mengembalikan 200 dengan 30 model aktif (gemini/gemini-4-hydrogen, gemini/gemini-3.8-flash, dll.).

Error ConnectionRefusedError: [Errno 111] pada http://hermes:8642 berarti nama container hermes berhasil di-resolve di ai_nw, tetapi port 8642 belum mendengarkan saat tes dijalankan — paling sering karena s6-overlay di dalam hermes masih proses startup (reconcile-profiles → gateway run) ketika jeda baru 5 detik, atau proses gateway-nya sempat crash/restart sesudah di-recreate.

Langkah Penyelesaian
Uji dulu mode Chat Cepat di evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000))
Tekan Ctrl + Shift + R di tab browser evknz AI, buka dropdown model di sebelah tombol Agent, pilih salah satu model yang muncul (misalnya gemini/gemini-3.8-flash), lalu kirim satu pesan tes pada mode Chat Cepat.
Verifikasi: Dropdown menampilkan daftar 30 model dari 9router, balasan AI mengalir (streaming) tanpa kartu Upstream 401, dan riwayat tetap ada setelah F5.

Cek apakah hermes sudah selesai startup atau sedang restart/crash
Jalankan di terminal server (root@evknz:/home/evankece325/homelab/ai-stack#):

Bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|hermes|custom-chat|9router"
docker inspect --format '{{.Name}} | status={{.State.Status}} | restarts={{.RestartCount}} | exit={{.State.ExitCode}} | err={{.State.Error}}' hermes
docker logs hermes --tail 35 2>&1
docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); print('hermes /v1/models:', urllib.request.urlopen(req, timeout=5).status)"
Verifikasi: Output sehat menampilkan status=running, restarts=0, log berakhir pada startup Hermes Gateway tanpa traceback crash, dan baris terakhir mencetak hermes /v1/models: 200.

Uji respons hermes chat sekaligus cek konfigurasi provider di /opt/data
Jika di langkah 2 sudah mencetak hermes /v1/models: 200, jalankan perintah berikut untuk mengecek apakah Hermes masih memunculkan peringatan belum terhubung ke provider, sekaligus mengambil struktur konfigurasi non-rahasia (aman ditempel, tidak menampilkan API key):

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, urllib.request
req = urllib.request.Request(
    "http://hermes:8642/v1/chat/completions",
    data=json.dumps({
        "model": "hermes-agent",
        "messages": [{"role": "user", "content": "balas singkat: ok"}],
    }).encode("utf-8"),
    headers={
        "Authorization": f"Bearer {os.getenv('HERMES_KEY', '')}",
        "Content-Type": "application/json",
    },
)
try:
    with urllib.request.urlopen(req, timeout=60) as r:
        print("hermes chat:", r.status, r.read().decode("utf-8", "ignore")[:350])
except Exception as e:
    print("hermes chat ERR:", e)
PY

echo "=== HERMES DATA & ENV ==="
ls -la /home/evankece325/homelab/ai-stack/data/hermes
docker exec hermes sh -c 'grep "^hermes:" /etc/passwd; env | grep -iE "^(HOME|HERMES_HOME|OPENAI_BASE_URL|API_SERVER_HOST)="; which hermes'
echo "=== CONFIG.YAML (tanpa secret) ==="
docker exec hermes sh -c 'grep -viE "key|token|secret|password" /opt/data/config.yaml 2>/dev/null || echo "config.yaml belum ada"'
echo "=== HERMES MODEL HELP ==="
docker exec hermes sh -c 'hermes model --help 2>&1 | head -n 25'
Verifikasi: Jika hermes chat: mencetak 200 dengan balasan normal (bukan Hermes is not connected to any AI provider yet), mode Agent di evknz AI sudah siap dipakai. Jika masih belum terhubung (atau langkah 2 masih Connection refused), tempelkan hasil langkah 2 dan 3 ke sini agar konfigurasi custom endpoint [http://9](http://9)router:20128/v1 di Hermes bisa langsung disesuaikan tanpa merusak permission file /opt/data milik evankece325.

Dari tangkapan layar, integrasi ROUTER_KEY ke 9router sudah bekerja: dropdown model sudah memuat gemini/gemini-4-hydrogen dan kedua indikator ● 9Router serta ● Hermes tidak lagi merah, sementara dua kartu Upstream 401 di atasnya adalah riwayat error lama yang tersimpan sebelum key dipasang.   
image_f479d4.jpg

Masalah sekarang adalah balasan gemini/gemini-4-hydrogen tertahan di mengetik... dengan tombol ■ Stop masih aktif. Ini terjadi karena koneksi streaming SSE dari custom-chat ke 9router sudah terbuka tetapi belum menerima satu chunk pun (biasanya akibat model/provider di 9router sedang macet, terkena rate limit/kuota, gagal otentikasi upstream, atau mengembalikan format yang tidak sesuai). Backend app/chat.py memiliki timeout baca 240 detik, jadi UI akan menunggu sampai 4 menit jika 9router tidak segera merespons atau menutup koneksi. (Kartu gemini/gemini-4-hydrogen muncul di bawah kartu Upstream 401 karena tombol ↻ Ulangi menambahkan placeholder baru di bawah sampai stream selesai.)   
image_f479d4.jpg

Langkah Diagnosa & Perbaikan
Hentikan stream yang macet dan coba di obrolan baru dengan model lain
Klik tombol ■ Stop di kanan bawah, lalu klik + Obrolan Baru di sidebar kiri agar riwayat Upstream 401 lama tidak ikut terbawa dalam konteks. Ubah dropdown model dari gemini/gemini-4-hydrogen ke gemini/gemini-3.8-flash (atau gemini/gemini-3.5-flash-lite), lalu kirim pesan singkat halo.
Verifikasi: Balasan AI mulai mengalir dalam beberapa detik tanpa tertahan di mengetik... (jika model lain langsung membalas, berarti masalahnya khusus di model/rute gemini/gemini-4-hydrogen pada dashboard 9router).   
image_f479d4.jpg

Uji stream 9router langsung dari dalam custom-chat & cek log
Jalankan perintah ini di terminal server untuk melihat respons mentah, kode HTTP, dan jeda waktu ke baris pertama (time to first chunk) dari 9router:

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
for model in ["gemini/gemini-4-hydrogen", "gemini/gemini-3.8-flash"]:
    print(f"\n=== TEST {model} (stream=True) ===")
    t0 = time.time()
    req = urllib.request.Request(
        "http://9router:20128/v1/chat/completions",
        data=json.dumps({
            "model": model,
            "messages": [{"role": "user", "content": "balas singkat: ok"}],
            "stream": True,
        }).encode("utf-8"),
        headers={"Authorization": f"Bearer {rk}", "Content-Type": "application/json"},
    )
    try:
        with urllib.request.urlopen(req, timeout=25) as r:
            print(f"HTTP {r.status} | content-type={r.headers.get('Content-Type')} | header_ms={int((time.time()-t0)*1000)}")
            for _ in range(8):
                line = r.readline()
                if not line:
                    print(f"  [EOF after {int((time.time()-t0)*1000)}ms]")
                    break
                print(f"  +{int((time.time()-t0)*1000)}ms: {line.decode('utf-8', 'ignore').rstrip()[:220]}")
    except urllib.error.HTTPError as e:
        print(f"HTTP ERR {e.code} after {int((time.time()-t0)*1000)}ms: {e.read().decode('utf-8', 'ignore')[:400]}")
    except Exception as e:
        print(f"EXC after {int((time.time()-t0)*1000)}ms: {type(e).__name__}: {e}")
PY

echo "=== 9ROUTER LOGS ==="
docker logs 9router --tail 35 2>&1
echo "=== CUSTOM-CHAT LOGS ==="
docker logs custom-chat --tail 25 2>&1
Verifikasi: Jika jalur normal, HTTP 200 tampil bersama content-type=text/event-stream dan baris data: {...} muncul dalam hitungan detik; jika macet atau ditolak upstream, terminal akan langsung mencetak TimeoutError, HTTP ERR, atau format content-type/isi log 9router yang menjadi biang masalah.

Pastikan hermes:8642 sudah pulih untuk mode Agent
Karena pengecekan sebelumnya sempat mengembalikan ConnectionRefusedError pada hermes, jalankan cek singkat ini sekalian:

Bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|hermes|9router|custom-chat"
docker logs hermes --tail 25 2>&1
docker exec -i custom-chat python - <<'PY'
import json, os, urllib.request
hk = os.getenv("HERMES_KEY", "")
try:
    req = urllib.request.Request("http://hermes:8642/v1/models", headers={"Authorization": f"Bearer {hk}"})
    with urllib.request.urlopen(req, timeout=8) as r:
        print("hermes /v1/models:", r.status, r.read().decode("utf-8", "ignore")[:200])
    req2 = urllib.request.Request(
        "http://hermes:8642/v1/chat/completions",
        data=json.dumps({"model": "hermes-agent", "messages": [{"role": "user", "content": "balas singkat: ok"}]}).encode("utf-8"),
        headers={"Authorization": f"Bearer {hk}", "Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req2, timeout=30) as r:
        print("hermes chat:", r.status, r.read().decode("utf-8", "ignore")[:350])
except Exception as e:
    print("hermes ERR:", type(e).__name__, e)
PY
Verifikasi: hermes /v1/models mencetak 200, dan hermes chat mencetak 200 berisi balasan singkat (bukan peringatan not connected to any AI provider yet).

Kalau di langkah 1 gemini/gemini-3.8-flash juga ikut macet atau gagal, tempelkan hasil langkah 2 dan 3 ke sini (aman karena tidak menampilkan API key) supaya penyebab di sisi provider 9router dan konfigurasi hermes bisa langsung dibereskan.

echo "=== 9ROUTER LOGS ==="

docker logs 9router --tail 35 2>&1

echo "=== CUSTOM-CHAT LOGS ==="

docker logs custom-chat --tail 25 2>&1



=== TEST gemini/gemini-4-hydrogen (stream=True) ===

EXC after 25063ms: TimeoutError: timed out



=== TEST gemini/gemini-3.8-flash (stream=True) ===

gemini/gemini-4-hydrogen gagal sebelum mengirim header HTTP sama sekali (TimeoutError di detik ke-25), dan pengujian gemini/gemini-3.8-flash ikut tertahan sebelum bagian log sempat tercetak. Ini artinya 9router sedang menggantung saat meneruskan request — penyebab terseringnya adalah koneksi outbound/IPv6 dari dalam container 9router yang macet, upstream provider Gemini yang sedang retry/limit/salah konfigurasi, atau gangguan di proxy headroom (http://headroom:8787).

Langkah Diagnosa
Hentikan tes yang masih menggantung, lalu baca log 9router, headroom, dan custom-chat
Jika terminal masih berhenti di baris TEST gemini/gemini-3.8-flash, tekan Ctrl + C dulu, lalu jalankan perintah ini (langsung selesai tanpa menunggu jaringan):

Bash
echo "=== 9ROUTER LOGS ==="
docker logs 9router --tail 40 2>&1
echo "=== HEADROOM LOGS ==="
docker logs headroom --tail 25 2>&1
echo "=== CUSTOM-CHAT LOGS ==="
docker logs custom-chat --tail 20 2>&1
Verifikasi: Terminal langsung menampilkan ketiga bagian log lengkap — perhatikan apakah ada baris timeout, 429, 401, ECONNREFUSED, ENOTFOUND, atau error upstream di log 9router maupun headroom.

Uji koneksi keluar (DNS/HTTPS) dari dalam 9router dan ke headroom
Perintah ini memakai node bawaan container 9router dengan batas waktu pendek agar tidak ikut menggantung:

Bash
docker exec 9router node -e '
const t0 = Date.now();
fetch("https://generativelanguage.googleapis.com", { signal: AbortSignal.timeout(8000) })
  .then(r => console.log("google HTTP:", r.status, (Date.now()-t0)+"ms"))
  .catch(e => console.log("google ERR:", e.name, e.cause?.code || e.message, (Date.now()-t0)+"ms"));
fetch("http://headroom:8787/health", { signal: AbortSignal.timeout(4000) })
  .then(async r => console.log("headroom HTTP:", r.status, (Date.now()-t0)+"ms", (await r.text()).slice(0,120)))
  .catch(e => console.log("headroom ERR:", e.name, e.cause?.code || e.message, (Date.now()-t0)+"ms"));
'
Verifikasi: Jika jalur jaringan normal, baris google HTTP: dan headroom HTTP: langsung muncul dalam hitungan milidetik (status 404 pun tetap berarti terhubung). Jika muncul TimeoutError atau ENOTFOUND pada google, masalahnya ada pada DNS/IPv6/akses internet keluar di dalam container 9router.

Tampilkan seluruh 30 model dan uji mode stream=False (timeout 10 detik)
Langkah ini memastikan apakah masalahnya hanya terjadi saat stream=True atau hanya pada model gemini/* tertentu:

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
headers = {"Authorization": f"Bearer {rk}", "Content-Type": "application/json"}

req_m = urllib.request.Request("http://9router:20128/v1/models", headers={"Authorization": f"Bearer {rk}"})
with urllib.request.urlopen(req_m, timeout=10) as r:
    models = [m.get("id") for m in json.loads(r.read().decode()).get("data", []) if isinstance(m, dict)]
print("ALL MODELS:", models)

targets = ["gemini/gemini-4-hydrogen", "gemini/gemini-3.5-flash-lite"]
non_gem = [m for m in models if not str(m).startswith("gemini/")]
if non_gem:
    targets.append(non_gem[0])

for m in targets:
    t0 = time.time()
    req = urllib.request.Request(
        "http://9router:20128/v1/chat/completions",
        data=json.dumps({"model": m, "messages": [{"role": "user", "content": "ok"}], "stream": False}).encode(),
        headers=headers,
    )
    try:
        with urllib.request.urlopen(req, timeout=10) as r:
            print(f"OK {m} ({int((time.time()-t0)*1000)}ms): {r.read().decode('utf-8','ignore')[:220]}")
    except urllib.error.HTTPError as e:
        print(f"HTTP {e.code} {m} ({int((time.time()-t0)*1000)}ms): {e.read().decode('utf-8','ignore')[:300]}")
    except Exception as e:
        print(f"EXC {m} ({int((time.time()-t0)*1000)}ms): {type(e).__name__}: {e}")
PY
Verifikasi: Daftar lengkap ALL MODELS tercetak, lalu setiap model mengembalikan OK ..., kode HTTP ..., atau EXC maksimal dalam 10 detik per model.

Aktifkan log request 9router sementara (hanya jika log langkah 1 sepi)
Di 9router/.env saat ini tercatat ENABLE_REQUEST_LOGS=false, jadi detail panggilan upstream bisa tidak tampil di terminal. Jika langkah 1 belum menunjukkan penyebab error, buka tab Providers / Logs / Usage di dashboard 9router ([http://127.0.0.1:20128](http://127.0.0.1:20128)) untuk melihat status koneksi provider Gemini atau coba tes langsung dari dashboard tersebut. Jika tetap belum jelas, nyalakan sementara ENABLE_REQUEST_LOGS=true dengan:

Bash
cd /home/evankece325/homelab/ai-stack
sed -i 's/^ENABLE_REQUEST_LOGS=.*/ENABLE_REQUEST_LOGS=true/' 9router/.env
docker compose up -d --no-deps 9router
Verifikasi: Setelah mengirim 1 pesan tes lagi, docker logs 9router --tail 30 akan mulai mencatat rincian request dan respons upstream (nanti kembalikan ke false setelah masalah beres).

Tempelkan hasil langkah 1, 2, dan 3 ke sini (aman karena tidak memuat API key), dan sekaligus kabari status provider yang terlihat di dashboard 9router — dari situ kita bisa langsung pastikan apakah perbaikannya di sisi DNS/IPv6 Docker, headroom, atau konfigurasi model/provider di 9router.

root@evknz:/home/evankece325/homelab/ai-stack# echo "=== 9ROUTER LOGS ==="

docker logs 9router --tail 35 2>&1

echo "=== CUSTOM-CHAT LOGS ==="

docker logs custom-chat --tail 25 2>&1



=== TEST gemini/gemini-4-hydrogen (stream=True) ===

EXC after 25063ms: TimeoutError: timed out



=== TEST gemini/gemini-3.8-flash (stream=True) ===

=== 9ROUTER LOGS ===

▲ Next.js 16.5.1

Local: http://localhost:20128
Network: http://0.0.0.0:20128
✓ Ready in 0ms

✓ Running next.config took 26ms

(node:1) [MODULE_TYPELESS_PACKAGE_JSON] Warning: Module type of file:///app/src/sse/services/backgroundTokenRefresh.js is not specified and it doesn't parse as CommonJS.

Reparsing as ES module because module syntax was detected. This incurs a performance overhead.

To eliminate this warning, add "type": "module" to /app/package.json.

(Use `node --trace-warnings ...` to show where the warning was created)

[DB] Driver: better-sqlite3 | file: /app/data/db/data.sqlite

[modelCatalog] 7025 models, 328 providers, 1901.9KB

[18:50:40] 🟢 ▶ POST gemini/gemini-4-hydrogen → gemini/gemini-4-hydrogen · FMT: openai→gemini · STREAM · 1 MSG · ACC:Gemini 1

[18:51:10] 🟢 ▶ POST gemini/gemini-4-hydrogen → gemini/gemini-4-hydrogen · FMT: openai→gemini · STREAM · 1 MSG · ACC:Gemini 1

[18:52:27] 🟢 ▶ POST gemini/gemini-4-hydrogen → gemini/gemini-4-hydrogen · FMT: openai→gemini · STREAM · 1 MSG · ACC:Gemini 1

[18:52:52] 🟢 ▶ POST gemini/gemini-3.8-flash → gemini/gemini-3.8-flash · FMT: openai→gemini · STREAM · 1 MSG · ACC:Gemini 1

[18:53:37] 🟢 ✗ ERROR 503 · gemini/gemini-4-hydrogen · 70006ms

URL: https://generativelanguage.googleapis.com/v1beta/models/gemini-4-hydrogen:streamGenerateContent?alt=sse

[503]: {

"error": {

"code": 503,

"message": "This model is currently experiencing high demand. Spikes in demand are usually temporary. Please try again later.",

"status": "UNAVAILABLE"

}

}



[18:53:37] ⚠️ [AUTH] Gemini 1 locked modelLock_gemini-4-hydrogen for 30s [503]

❌ gemini [503]: [503]: {

"error": {

"code": 503,

"message": "This model is currently experiencing high demand. Spikes in demand are usually temporary. Please try again later.",

"status": "UNAVAILABLE"



[18:53:37] ⚠️ [FALLBACK] ⇄ ACC:Gemini 1 UNAVAILABLE (503) → NEXT ACCOUNT

[18:53:37] 🟢 ▶ POST gemini/gemini-4-hydrogen → gemini/gemini-4-hydrogen · FMT: openai→gemini · STREAM · 1 MSG · ACC:Gemini 2

=== CUSTOM-CHAT LOGS ===

INFO: 172.24.0.1:54942 - "GET /api/models HTTP/1.1" 200 OK

INFO: 172.24.0.1:54962 - "GET /api/status HTTP/1.1" 200 OK

INFO: 172.24.0.1:54962 - "GET /api/conversations/4b65386e02f34aa6b918985eb6265347 HTTP/1.1" 200 OK

INFO: 172.24.0.1:54962 - "GET /api/conversations HTTP/1.1" 200 OK

INFO: 172.24.0.1:51744 - "POST /api/chat HTTP/1.1" 200 OK

INFO: 172.24.0.1:51750 - "GET /api/status HTTP/1.1" 200 OK

INFO: 172.24.0.1:34890 - "GET / HTTP/1.1" 200 OK

INFO: 172.24.0.1:34890 - "GET /static/css/themes.css?v=2.1 HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:34896 - "GET /static/css/wave2.css?v=2.1 HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:34906 - "GET /static/css/base.css?v=2.1 HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:34916 - "GET /static/js/chat.js?v=2.1 HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:34928 - "GET /static/js/features.js?v=2.1 HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:34932 - "GET /static/js/app.js?v=2.1 HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:34932 - "GET /api/auth/config HTTP/1.1" 200 OK

INFO: 172.24.0.1:34932 - "GET /api/auth/me HTTP/1.1" 200 OK

INFO: 172.24.0.1:34932 - "GET /api/preferences HTTP/1.1" 200 OK

INFO: 172.24.0.1:34890 - "GET /api/skills HTTP/1.1" 200 OK

INFO: 172.24.0.1:34916 - "GET /api/personas HTTP/1.1" 200 OK

INFO: 172.24.0.1:34906 - "GET /api/conversations HTTP/1.1" 200 OK

INFO: 172.24.0.1:34928 - "GET /api/folders HTTP/1.1" 200 OK

INFO: 172.24.0.1:34932 - "GET /api/models HTTP/1.1" 200 OK

INFO: 172.24.0.1:34896 - "GET /api/status HTTP/1.1" 200 OK

INFO: 172.24.0.1:34896 - "GET /api/conversations/4b65386e02f34aa6b918985eb6265347 HTTP/1.1" 200 OK

INFO: 172.24.0.1:34896 - "GET /api/conversations HTTP/1.1" 200 OK

INFO: 172.24.0.1:37370 - "POST /api/chat HTTP/1.1" 200 OK

-bash: syntax error near unexpected token `('

EXC: command not found

-bash: syntax error near unexpected token `('

root@evknz:/home/evankece325/homelab/ai-stack#

Masalahnya sudah ketemu dari log 9router: stack lokal kamu (custom-chat, 9router, API key, dan koneksi HTTPS ke Google) sebenarnya sudah normal semua. Yang membuat evknz AI macet di mengetik... adalah server Google mengembalikan 503 UNAVAILABLE ("high demand") pada gemini/gemini-4-hydrogen setelah 70 detik (70006ms), lalu 9router otomatis mengunci Gemini 1 selama 30 detik dan memindahkan request ke ACC:Gemini 2 dengan model yang sama — jadi waktu tunggu kembali membengkak dari awal.

Di log 9router terlihat:

POST /api/chat di custom-chat dan semua aset ?v=2.1 + /api/skills sudah 200 OK.

9router berhasil menembak generativelanguage.googleapis.com, tetapi gemini/gemini-4-hydrogen sedang padat (503) dan gemini/gemini-3.8-flash (dikirim 18:52:52) juga belum selesai pada 18:53:37.

Error -bash: syntax error dan EXC: command not found di baris bawah terminal aman diabaikan — itu hanya teks output yang tidak sengaja ikut ter-paste ke bash.

Langkah Penyelesaian
Hentikan stream yang menggantung di browser
Di tab evknz AI ([http://127.0.0.1:3000](http://127.0.0.1:3000)), klik ■ Stop lalu klik + Obrolan Baru supaya request lama ke gemini-4-hydrogen tidak terus mengantre.
Verifikasi: Tombol merah ■ Stop berubah kembali menjadi Kirim ↑ dan jendela chat kosong siap dipakai.

Cari model yang cepat merespons dari 30 model 9router saat ini
Salin blok perintah di bawah ini saja (timeout dibatasi 12 detik per model supaya tidak tertahan 70 detik):

Bash
docker exec -i custom-chat python - <<'PY'
import json, os, time, urllib.error, urllib.request

rk = os.getenv("ROUTER_KEY", "")
req_m = urllib.request.Request(
    "http://9router:20128/v1/models",
    headers={"Authorization": f"Bearer {rk}"},
)
with urllib.request.urlopen(req_m, timeout=10) as r:
    models = [m.get("id") for m in json.loads(r.read().decode()).get("data", []) if isinstance(m, dict)]

print("TOTAL:", len(models))
print("ALL:", models)

candidates = [m for m in models if any(k in m.lower() for k in ("flash-lite", "flash", "mini", "haiku"))]
non_gem = [m for m in models if not m.lower().startswith("gemini/")]
test_list = list(dict.fromkeys(candidates[:4] + non_gem[:3] + models[:2]))[:6]

print("\nTES CEPAT:", test_list)
for m in test_list:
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
        with urllib.request.urlopen(req, timeout=12) as r:
            body = json.loads(r.read().decode("utf-8", "ignore"))
            txt = body.get("choices", [{}])[0].get("message", {}).get("content", "")
            print(f"OK   {m} ({int((time.time()-t0)*1000)}ms): {txt.strip()[:80]}")
    except urllib.error.HTTPError as e:
        print(f"HTTP {e.code} {m} ({int((time.time()-t0)*1000)}ms): {e.read().decode('utf-8','ignore')[:160]}")
    except Exception as e:
        print(f"FAIL {m} ({int((time.time()-t0)*1000)}ms): {type(e).__name__}: {e}")
PY
Verifikasi: Terminal menampilkan baris OK <nama_model> (...ms): OK dalam hitungan detik untuk minimal satu model (jika seluruh kandidat Gemini FAIL/503, berarti endpoint Gemini API memang sedang mengalami lonjakan trafik sementara).

Coba model yang lolos OK langsung di evknz AI & siapkan Combo lintas model

Pilih model yang mencetak OK di dropdown evknz AI, lalu kirim pesan tes halo di Obrolan Baru.

Di dashboard 9router ([http://127.0.0.1:20128](http://127.0.0.1:20128)), jangan hanya mengandalkan rotasi Gemini 1 → Gemini 2 pada satu nama model yang sama: buat satu Combo auto-fallback yang mengurutkan model berbeda (dan/atau provider cadangan seperti Groq, OpenRouter, DeepSeek, atau free tier yang tersedia) agar saat satu model 503 langsung pindah ke model berikutnya.   
gemini-code-1797690966329.md

Verifikasi: Pesan tes di evknz AI langsung mengalir (streaming) dalam beberapa detik dan tetap tersimpan saat F5.

Cek sekalian status hermes (:8642) untuk mode Agent
Jalankan pengecekan ini agar nanti kita bisa langsung mengarahkan Hermes ke model/Combo yang lolos OK di langkah 2:

Bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep -E "NAMES|hermes|9router|custom-chat"
docker logs hermes --tail 25 2>&1
docker exec custom-chat python -c "import os, urllib.request; req=urllib.request.Request('http://hermes:8642/v1/models', headers={'Authorization':'Bearer '+os.getenv('HERMES_KEY','')}); print('hermes /v1/models:', urllib.request.urlopen(req, timeout=8).status)"
docker exec hermes sh -c 'grep -viE "key|token|secret|password" /opt/data/config.yaml 2>/dev/null || echo "config.yaml belum ada"'
Verifikasi: Baris ketiga mencetak hermes /v1/models: 200 (tanpa ConnectionRefusedError) dan log tidak menampilkan traceback crash.

Kirimkan hasil langkah 2 dan 4 (kalau di langkah 2 semua model Gemini masih FAIL, sekalian infokan apakah di dashboard 9router kamu hanya menyambungkan provider Gemini atau ada provider lain).

root@evknz:/home/evankece325/homelab/ai-stack# docker exec -i custom-chat python - <<'PY'

import json, os, time, urllib.error, urllib.request



rk = os.getenv("ROUTER_KEY", "")

req_m = urllib.request.Request(

"http://9router:20128/v1/models",

headers={"Authorization": f"Bearer {rk}"},

)

with urllib.request.urlopen(req_m, timeout=10) as r:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 122 dari 151
FILE-INI          : part_122_dari_151.md
KATA-GLOBAL       : #514,788 s.d. #519,383 dari 650,101 kata
SHA256-ISI        : 73477a59ef6c
ID-KELUAR         : [BATAS-122]  --> cocokkan dengan ID-MASUK di awal part_123_dari_151.md
BERLANJUT-KE      : part_123_dari_151.md (dimulai di kata global #519,384)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... os.getenv("ROUTER_KEY", "") req_m = urllib.request.Request( "http://9router:20128/v1/models", headers={"Authorization": f"Bearer {rk}"}, ) with urllib.request.urlopen(req_m, timeout=10) as r:"
AWAL-BAGIAN-BARU  : "models = [m.get("id") for m in json.loads(r.read().decode()).get("data", []) if isinstance(m, dict)] print("TOTAL:", len(models)) print("ALL:", models) ..."
=============================================================== -->
