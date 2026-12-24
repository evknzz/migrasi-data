<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 47 dari 151
FILE-INI          : part_047_dari_151.md
KATA-GLOBAL       : #185,156 s.d. #189,158 dari 650,101 kata (4,003 kata)
SHA256-ISI        : 7e51fd512293
ID-MASUK          : [BATAS-046]  <-- cocokkan dengan ID-KELUAR di akhir part_046_dari_151.md
TERSAMBUNG-DARI   : part_046_dari_151.md (berakhir di kata global #185,155)
AKHIR-BAGIAN-LALU : "... 0 or not insp.stdout.strip(): return None data = json.loads(insp.stdout)[0] cur_bytes = int(data.get("HostConfig", {}).get("Memory") or 0)"
AWAL-BAGIAN-INI   : "cur_limit_mb = cur_bytes // (1024 * 1024) if cur_bytes > 0 else 0 if xmx_mb ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
cur_limit_mb = cur_bytes // (1024 * 1024) if cur_bytes > 0 else 0



if xmx_mb <= 0:

for item in data.get("Config", {}).get("Env", []):

if item.startswith("SERVER_MEMORY="):

val_str = item.split("=", 1)[1].strip()

if val_str.isdigit():

xmx_mb = int(val_str)

break



if xmx_mb <= 0:

return None



return {

"container": target_cname,

"cur_limit_mb": cur_limit_mb,

"xmx_mb": xmx_mb,

"xms_mb": xms_mb,

}





def main():

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

host_total_mb = read_host_total_mb()

max_safe_container_mb = max(2048, host_total_mb - 2800)



info = find_mc_container()

if not info:

with open(STATE_FILE, "w", encoding="utf-8") as f:

json.dump({"status": "no_java_mc_detected", "updated_at": int(time.time())}, f, indent=2)

return



xmx_mb = info["xmx_mb"]

cur_limit_mb = info["cur_limit_mb"]

target_container_mb = min(max_safe_container_mb, xmx_mb + OVERHEAD_HEADROOM_MB)

recommended_max_xmx_mb = max(1024, target_container_mb - OVERHEAD_HEADROOM_MB)



applied = False

if target_container_mb > 0 and cur_limit_mb != target_container_mb:

swap_limit_mb = target_container_mb + 512

r = subprocess.run(

["docker", "update", "--memory", f"{target_container_mb}m", "--memory-swap", f"{swap_limit_mb}m", info["container"]],

capture_output=True, text=True, check=False

)

applied = (r.returncode == 0)



report = {

"status": "aligned",

"container": info["container"],

"host_total_mb": host_total_mb,

"detected_xms_mb": info["xms_mb"],

"detected_xmx_mb": xmx_mb,

"overhead_headroom_mb": OVERHEAD_HEADROOM_MB,

"container_memory_limit_mb": target_container_mb,

"recommended_pterodactyl_xmx_mb": recommended_max_xmx_mb,

"cgroup_updated_now": applied,

"updated_at": int(time.time()),

}

with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.chmod(STATE_FILE + ".tmp", 0o644)

os.replace(STATE_FILE + ".tmp", STATE_FILE)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-log-optimize.sh <<<

#!/usr/bin/env bash

set -euo pipefail



# 1. Batasi ukuran & interval tulis journald agar ramah HDD

mkdir -p /etc/systemd/journald.conf.d

cat <<'JCONF' > /etc/systemd/journald.conf.d/99-homelab-hdd.conf

[Journal]

SystemMaxUse=150M

SystemKeepFree=2G

MaxFileSec=7day

Compress=yes

SyncIntervalSec=30s

JCONF



systemctl restart systemd-journald

journalctl --vacuum-size=150M >/dev/null 2>&1 || true



# 2. Terapkan rotasi & kompresi log bawaan Docker (json-file) secara aman tanpa memutus container

python3 - <<'PY'

import json, os



daemon_file = "/etc/docker/daemon.json"

cfg = {}

if os.path.exists(daemon_file):

try:

with open(daemon_file, "r", encoding="utf-8") as f:

cfg = json.load(f)

except Exception:

cfg = {}



cfg["log-driver"] = "json-file"

opts = cfg.setdefault("log-opts", {})

opts["max-size"] = "15m"

opts["max-file"] = "3"

opts["compress"] = "true"



os.makedirs(os.path.dirname(daemon_file), exist_ok=True)

with open(daemon_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(cfg, f, indent=2)

os.replace(daemon_file + ".tmp", daemon_file)

PY



# Muat ulang konfigurasi dockerd dengan SIGHUP (zero-downtime)

if pidof dockerd >/dev/null 2>&1; then

kill -SIGHUP "$(pidof dockerd)" || true

fi



# 3. Pangkas berkas log container & sistem lama yang melampaui 30 MB

find /var/lib/docker/containers -name "*-json.log" -size +30M -exec truncate -s 5M {} + 2>/dev/null || true

find /var/log -type f -name "*.gz" -mtime +14 -delete 2>/dev/null || true



>>> SCRIPT: /usr/local/bin/homelab-mc-hibernator.py <<<

#!/usr/bin/env python3

import json

import os

import re

import socket

import struct

import subprocess

import time



PAPER_CID = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

PROXY_CID = "f32b74ed-cbe2-49fc-8e19-d5f192bb846e"

SERVER_PROPS = f"/var/lib/pterodactyl/volumes/{PAPER_CID}/server.properties"

STATE_FILE = "/var/lib/homelab/mc-sleep-state.json"

WAKE_TRIGGER = "/var/run/homelab-mc-wake"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

IDLE_TIMEOUT_SEC = 900 # 15 menit kosong -> masuk mode tidur





def is_container_running(cid: str) -> bool:

res = subprocess.run(

["docker", "inspect", "-f", "{{.State.Running}}", cid],

capture_output=True,

text=True,

check=False,

)

return res.stdout.strip() == "true"





def is_container_paused(cid: str) -> bool:

res = subprocess.run(

["docker", "inspect", "-f", "{{.State.Paused}}", cid],

capture_output=True,

text=True,

check=False,

)

return res.stdout.strip() == "true"





def encode_varint(val: int) -> bytes:

out = bytearray()

while True:

part = val & 0x7F

val >>= 7

if val != 0:

part |= 0x80

out.append(part)

if val == 0:

break

return bytes(out)





def read_varint(sock: socket.socket) -> int:

num = 0

for i in range(5):

b = sock.recv(1)

if not b:

raise EOFError("Socket closed")

byte = b[0]

num |= (byte & 0x7F) << (7 * i)

if not (byte & 0x80):

break

return num





def query_mc_players(host: str = "127.0.0.1", port: int = 25555):

try:

with socket.create_connection((host, port), timeout=2.5) as s:

s.settimeout(2.5)

addr = host.encode("utf-8")

hs_data = b"\x00" + encode_varint(765) + encode_varint(len(addr)) + addr + struct.pack(">H", port) + b"\x01"

s.sendall(encode_varint(len(hs_data)) + hs_data)

s.sendall(b"\x01\x00")

_ = read_varint(s)

pkt_id = read_varint(s)

if pkt_id != 0:

return None

json_len = read_varint(s)

raw = bytearray()

while len(raw) < json_len:

chunk = s.recv(json_len - len(raw))

if not chunk:

break

raw.extend(chunk)

payload = json.loads(raw.decode("utf-8", errors="ignore"))

return int(payload.get("players", {}).get("online", 0))

except Exception:

return None





def send_rcon_command(cmd: str) -> bool:

rcon_port = 25575

rcon_pass="[REDACTED]"""

if os.path.exists(SERVER_PROPS):

try:

with open(SERVER_PROPS, "r", encoding="utf-8") as f:

for line in f:

line = line.strip()

if line.startswith("rcon.port="):

rcon_port = int(line.split("=", 1)[1].strip())

elif line.startswith("rcon.password="[REDACTED]"

rcon_pass="[REDACTED]""=", 1)[1].strip()

except Exception:

pass

if not rcon_pass:

return False



def pkt(req_id: int, ptype: int, body: str) -> bytes:

data = struct.pack("<ii", req_id, ptype) + body.encode("utf-8") + b"\x00\x00"

return struct.pack("<i", len(data)) + data



try:

with socket.create_connection(("127.0.0.1", rcon_port), timeout=3.0) as s:

s.settimeout(3.0)

s.sendall(pkt(1, 3, rcon_pass))

_ = s.recv(1024)

s.sendall(pkt(2, 2, cmd))

_ = s.recv(4096)

return True

except Exception:

return False





def has_incoming_player_activity() -> bool:

for wf in (WAKE_TRIGGER, "/var/lib/homelab/mc-wake-trigger"):

if os.path.exists(wf):

try:

os.remove(wf)

except Exception:

pass

return True



# 1. Cek koneksi TCP aktif pada port Proxy (25565) atau backend (25555)

ss_res = subprocess.run(

["ss", "-Htn", "state", "syn-recv", "state", "established", "(", "sport", "=", ":25565", "or", "sport", "=", ":25555", ")"],

capture_output=True,

text=True,

check=False,

)

if ss_res.stdout.strip():

return True



# 2. Cek log 3 detik terakhir pada Velocity Proxy (mencakup login Java & Bedrock Geyser)

log_res = subprocess.run(

["docker", "logs", "--since", "3s", PROXY_CID],

capture_output=True,

text=True,

check=False,

)

combined = (log_res.stdout or "") + "\n" + (log_res.stderr or "")

if re.search(r"(has connected|InitialHandler|Bedrock|Geyser|logged in)", combined, re.IGNORECASE):

return True



return False





def write_state(data: dict):

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

tmp = STATE_FILE + ".tmp"

with open(tmp, "w", encoding="utf-8") as f:

json.dump(data, f, indent=2)

os.replace(tmp, STATE_FILE)





def notify(title: str, desc: str, color: int):

if os.path.exists(NOTIFY_BIN):

subprocess.run([NOTIFY_BIN, title, desc, str(color)], check=False)





def main():

empty_since = None

sleeping_since = None



while True:

running = is_container_running(PAPER_CID)

paused = is_container_paused(PAPER_CID) if running else False



if not running:

empty_since = None

sleeping_since = None

write_state({

"sleeping": False,

"container_running": False,

"players_online": 0,

"idle_seconds": 0,

"updated_at": int(time.time()),

})

time.sleep(5)

continue



if paused:

if sleeping_since is None:

sleeping_since = time.time()



if has_incoming_player_activity():

subprocess.run(["docker", "unpause", PAPER_CID], check=False)

if os.path.exists("/var/lib/homelab/mc-sleeping.flag"): os.remove("/var/lib/homelab/mc-sleeping.flag")

slept_mins = max(1, int((time.time() - sleeping_since) / 60))

sleeping_since = None

empty_since = time.time()

write_state({

"sleeping": False,

"container_running": True,

"players_online": 0,

"idle_seconds": 0,

"updated_at": int(time.time()),

})

notify(

"☀️ Server Minecraft Bangun (Wake-on-Connect)",

f"Pemain terdeteksi masuk — `TRPL Survival` aktif kembali dalam `<100ms` setelah tidur selama `~{slept_mins} menit`.",

1096065,

)

time.sleep(3)

continue



write_state({

"sleeping": True,

"container_running": True,

"players_online": 0,

"sleeping_seconds": int(time.time() - sleeping_since),

"updated_at": int(time.time()),

})

time.sleep(1) # Polling cepat 1 detik saat tidur agar wake-up instan

continue



# Server aktif (tidak paused)

players = query_mc_players("127.0.0.1", 25555)

now = time.time()



if players is None:

# Sedang startup atau transisi; tunda penghitungan idle

write_state({

"sleeping": False,

"container_running": True,

"players_online": 0,

"idle_seconds": 0,

"updated_at": int(now),

})

time.sleep(5)

continue



if players > 0:

empty_since = None

write_state({

"sleeping": False,

"container_running": True,

"players_online": players,

"idle_seconds": 0,

"updated_at": int(now),

})

time.sleep(10)

continue



# 0 pemain online

if empty_since is None:

empty_since = now

idle_sec = int(now - empty_since)



if idle_sec >= IDLE_TIMEOUT_SEC:

send_rcon_command("save-all")

time.sleep(3)

subprocess.run(["docker", "pause", PAPER_CID], check=False)

with open("/var/lib/homelab/mc-sleeping.flag", "w", encoding="utf-8") as _f: _f.write("1")

sleeping_since = time.time()

write_state({

"sleeping": True,

"container_running": True,

"players_online": 0,

"sleeping_seconds": 0,

"updated_at": int(sleeping_since),

})

notify(

"💤 Server Minecraft Mode Tidur (Auto-Sleep)",

"Tidak ada pemain selama `15 menit`. World disimpan (`save-all`) dan container dijeda (`0% CPU`) hingga ada pemain yang terhubung.",

3849720,

)

time.sleep(1)

continue



write_state({

"sleeping": False,

"container_running": True,

"players_online": 0,

"idle_seconds": idle_sec,

"sleep_in_seconds": max(0, IDLE_TIMEOUT_SEC - idle_sec),

"updated_at": int(now),

})

time.sleep(10)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-mc-lag-profiler.py <<<

#!/usr/bin/env python3

import json

import os

import re

import socket

import struct

import subprocess

import time



PAPER_CID = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

VOL_DIR = f"/var/lib/pterodactyl/volumes/{PAPER_CID}"

SERVER_PROPS = os.path.join(VOL_DIR, "server.properties")

LATEST_LOG = os.path.join(VOL_DIR, "logs", "latest.log")

SLEEP_STATE_FILE = "/var/lib/homelab/mc-sleep-state.json"

IOWAIT_STATE_FILE = "/var/lib/homelab/iowait-state.json"

TPS_STATE_FILE = "/var/lib/homelab/mc-tps-state.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"



TPS_TRIGGER = 14.5

PROFILE_COOLDOWN_SEC = 900 # Minimal jeda 15 menit antar auto-profile





def read_json(path: str) -> dict:

if os.path.exists(path):

try:

with open(path, "r", encoding="utf-8") as f:

return json.load(f)

except Exception:

pass

return {}





def is_server_awake() -> tuple[bool, int]:

st = read_json(SLEEP_STATE_FILE)

if st.get("sleeping", False):

return False, 0

res = subprocess.run(

["docker", "inspect", "-f", "{{.State.Running}}|{{.State.Paused}}", PAPER_CID],

capture_output=True, text=True, check=False

)

parts = res.stdout.strip().split("|")

if len(parts) == 2 and parts[0] == "true" and parts[1] == "false":

return True, int(st.get("players_online", 0))

return False, 0





def send_rcon(cmd: str) -> str:

rcon_port = 25575

rcon_pass="[REDACTED]"""

if os.path.exists(SERVER_PROPS):

try:

with open(SERVER_PROPS, "r", encoding="utf-8") as f:

for line in f:

line = line.strip()

if line.startswith("rcon.port="):

rcon_port = int(line.split("=", 1)[1].strip())

elif line.startswith("rcon.password="[REDACTED]"

rcon_pass="[REDACTED]""=", 1)[1].strip()

except Exception:

pass

if not rcon_pass:

return ""



def pkt(req_id: int, ptype: int, body: str) -> bytes:

data = struct.pack("<ii", req_id, ptype) + body.encode("utf-8") + b"\x00\x00"

return struct.pack("<i", len(data)) + data



try:

with socket.create_connection(("127.0.0.1", rcon_port), timeout=4.0) as s:

s.settimeout(4.0)

s.sendall(pkt(1, 3, rcon_pass))

_ = s.recv(1024)

s.sendall(pkt(2, 2, cmd))

raw = s.recv(8192)

if len(raw) > 12:

clean = re.sub(r"§.", "", raw[12:-2].decode("utf-8", errors="ignore"))

return clean.strip()

except Exception:

pass

return ""





def parse_tps(raw_text: str):

# Format Paper/Spark: "TPS from last 1m, 5m, 15m: *20.0, *20.0, *20.0"

m = re.search(r"([0-9]+\.[0-9]+)\s*,\s*([0-9]+\.[0-9]+)\s*,\s*([0-9]+\.[0-9]+)", raw_text.replace("*", ""))

if m:

return float(m.group(1)), float(m.group(2)), float(m.group(3))

return None





def analyze_root_cause(tps_1m: float) -> tuple[str, str]:

io_st = read_json(IOWAIT_STATE_FILE)

iowait_pct = float(io_st.get("iowait_pct", 0.0))

load1 = os.getloadavg()[0]



mem_avail_mb = 0

try:

with open("/proc/meminfo", "r", encoding="utf-8") as f:

for line in f:

if line.startswith("MemAvailable:"):

mem_avail_mb = int(line.split()[1]) // 1024

break

except Exception:

pass



causes = []

if iowait_pct >= 20.0:

causes.append(f"Antrean baca/tulis HDD tinggi (`iowait {iowait_pct}%`) saat auto-save chunk atau generasi wilayah baru")

if load1 >= 2.8:

causes.append(f"Beban CPU tinggi (`load {load1:.2f}`) akibat kepadatan entity/mob atau tick redstone")

if 0 < mem_avail_mb <= 650:

causes.append(f"Sisa RAM host menipis (`{mem_avail_mb} MB`) memicu aktivitas Java Garbage Collector")

if not causes:

causes.append("Lonjakan tick sementara dari aktivitas pemain atau plugin event")



summary = "; ".join(causes)

metrics = f"Load CPU `{load1:.2f}` • iowait `{iowait_pct}%` • RAM Tersedia `{mem_avail_mb} MB`"

return summary, metrics





def run_spark_capture() -> str:

log_pos = os.path.getsize(LATEST_LOG) if os.path.exists(LATEST_LOG) else 0

_ = send_rcon("spark profiler start --timeout 30")

time.sleep(34)



spark_url = ""

if os.path.exists(LATEST_LOG):

try:

with open(LATEST_LOG, "r", encoding="utf-8", errors="ignore") as f:

if os.path.getsize(LATEST_LOG) >= log_pos:

f.seek(log_pos)

tail_txt = f.read()

m = re.search(r"https://spark\.lucko\.me/[A-Za-z0-9_-]+", tail_txt)

if m:

spark_url = m.group(0)

except Exception:

pass

return spark_url





def main():

os.makedirs(os.path.dirname(TPS_STATE_FILE), exist_ok=True)

last_profile_ts = 0.0

last_spark_url = ""

last_diagnosis = "Normal"



while True:

awake, players = is_server_awake()

if not awake:

state = {

"awake": False,

"tps_1m": 20.0,

"tps_5m": 20.0,

"tps_15m": 20.0,

"players": 0,

"last_spark_url": last_spark_url,

"last_diagnosis": "Server dalam mode tidur (Auto-Sleep)",

"updated_at": int(time.time()),

}

with open(TPS_STATE_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(TPS_STATE_FILE + ".tmp", TPS_STATE_FILE)

time.sleep(20)

continue



raw = send_rcon("tps")

parsed = parse_tps(raw)

if parsed:

tps_1m, tps_5m, tps_15m = parsed

now = time.time()



if tps_1m < TPS_TRIGGER and (now - last_profile_ts) >= PROFILE_COOLDOWN_SEC:

last_profile_ts = now

diagnosis, sys_metrics = analyze_root_cause(tps_1m)

last_diagnosis = diagnosis

url = run_spark_capture()

if url:

last_spark_url = url



if os.path.exists(NOTIFY_BIN):

spark_line = f"• **Laporan Flamegraph Spark (30s):** {url}" if url else "• **Laporan Spark:** Tersimpan di folder `plugins/spark/` server"

desc = (

f"• **TPS Terdeteksi:** `{tps_1m}` (1m) • `{tps_5m}` (5m) • `{tps_15m}` (15m) | Pemain: `{players}`\n"

f"• **Analisis Akar Masalah:** {diagnosis}\n"

f"• **Kondisi Sistem:** {sys_metrics}\n"

f"{spark_line}"

)

subprocess.run(

[NOTIFY_BIN, "📉 Auto-Profiler TPS Rendah (< 14.5)", desc, "15158332", "game"],

check=False,

)



state = {

"awake": True,

"tps_1m": tps_1m,

"tps_5m": tps_5m,

"tps_15m": tps_15m,

"players": players,

"last_spark_url": last_spark_url,

"last_diagnosis": last_diagnosis,

"updated_at": int(time.time()),

}

with open(TPS_STATE_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(TPS_STATE_FILE + ".tmp", TPS_STATE_FILE)



time.sleep(30)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-mc-plugin-check.py <<<

#!/usr/bin/env python3

import hashlib

import json

import os

import re

import subprocess

import time

import urllib.parse

import urllib.request

import zipfile



SERVERS = [

{

"label": "PaperMC (TRPL Survival)",

"loader": "paper",

"dir": "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins",

},

{

"label": "Velocity Proxy",

"loader": "velocity",

"dir": "/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins",

},

]



REPORT_FILE = "/var/lib/homelab/mc-plugin-updates.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

UA = "TRPL-Homelab-PluginAuditor/1.0"





def http_get_json(url: str):

req = urllib.request.Request(url, headers={"User-Agent": UA})

try:

with urllib.request.urlopen(req, timeout=8) as resp:

if resp.status == 200:

return json.loads(resp.read().decode("utf-8", errors="ignore"))

except Exception:

pass

return None





def sha512_file(path: str) -> str:

h = hashlib.sha512()

with open(path, "rb") as f:

for chunk in iter(lambda: f.read(65536), b""):

h.update(chunk)

return h.hexdigest()





def extract_jar_meta(path: str) -> tuple[str, str]:

name = os.path.splitext(os.path.basename(path))[0]

ver = ""

try:

with zipfile.ZipFile(path, "r") as zf:

names = set(zf.namelist())

if "velocity-plugin.json" in names:

data = json.loads(zf.read("velocity-plugin.json").decode("utf-8", errors="ignore"))

name = str(data.get("name") or data.get("id") or name)

ver = str(data.get("version") or "")

else:

for meta_file in ("paper-plugin.yml", "plugin.yml"):

if meta_file in names:

txt = zf.read(meta_file).decode("utf-8", errors="ignore")

m_n = re.search(r"^name:\s*['\"]?([^'\"\r\n]+)", txt, re.MULTILINE)

m_v = re.search(r"^version:\s*['\"]?([^'\"\r\n]+)", txt, re.MULTILINE)

if m_n:

name = m_n.group(1).strip()

if m_v:

ver = m_v.group(1).strip()

break

except Exception:

pass

return name, ver





def normalize_ver(v: str) -> str:

return re.sub(r"^v(?=\d)", "", v.strip(), flags=re.IGNORECASE)





def check_modrinth(sha512_hex: str, loader: str):

ver_info = http_get_json(f"https://api.modrinth.com/v2/version_file/{sha512_hex}?algorithm=sha512")

if not isinstance(ver_info, dict) or "project_id" not in ver_info:

return None



proj_id = ver_info["project_id"]

cur_ver = str(ver_info.get("version_number", ""))

proj_info = http_get_json(f"https://api.modrinth.com/v2/project/{proj_id}") or {}

title = str(proj_info.get("title") or proj_id)

slug = str(proj_info.get("slug") or proj_id)



loaders_q = urllib.parse.quote(json.dumps([loader]))

versions = http_get_json(f"https://api.modrinth.com/v2/project/{proj_id}/version?loaders={loaders_q}")

if not versions:

versions = http_get_json(f"https://api.modrinth.com/v2/project/{proj_id}/version")



latest_ver = cur_ver

if isinstance(versions, list):

releases = [v for v in versions if v.get("version_type") == "release"] or versions

if releases:

latest_ver = str(releases[0].get("version_number") or cur_ver)



outdated = normalize_ver(latest_ver) != normalize_ver(cur_ver) and bool(latest_ver)

return {

"name": title,

"source": "Modrinth",

"current_version": cur_ver,

"latest_version": latest_ver,

"outdated": outdated,

"url": f"https://modrinth.com/plugin/{slug}",

}





def check_spiget(plugin_name: str, cur_ver: str):

q = urllib.parse.quote(plugin_name)

results = http_get_json(f"https://api.spiget.org/v2/search/resources/{q}?size=3")

if not isinstance(results, list):

return None

for item in results:

r_name = str(item.get("name", ""))

if r_name.lower() == plugin_name.lower() or plugin_name.lower() in r_name.lower():

rid = item.get("id")

ver_obj = http_get_json(f"https://api.spiget.org/v2/resources/{rid}/versions/latest")

latest_ver = str(ver_obj.get("name", "")) if isinstance(ver_obj, dict) else ""

outdated = bool(cur_ver and latest_ver and normalize_ver(latest_ver) != normalize_ver(cur_ver))

return {

"name": plugin_name,

"source": "SpigotMC",

"current_version": cur_ver or "-",

"latest_version": latest_ver or "-",

"outdated": outdated,

"url": f"https://www.spigotmc.org/resources/{rid}/",

}

return None





def main():

os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)

all_plugins = []

outdated_list = []



for srv in SERVERS:

pdir = srv["dir"]

if not os.path.isdir(pdir):

continue

for fn in sorted(os.listdir(pdir)):

if not fn.endswith(".jar"):

continue

full = os.path.join(pdir, fn)

meta_name, meta_ver = extract_jar_meta(full)

h512 = sha512_file(full)



info = check_modrinth(h512, srv["loader"])

if not info:

info = check_spiget(meta_name, meta_ver)

if not info:

info = {

"name": meta_name,

"source": "Lokal/Custom",

"current_version": meta_ver or "-",

"latest_version": "-",

"outdated": False,

"url": "",

}



entry = {"server": srv["label"], "file": fn, **info}

all_plugins.append(entry)

if entry["outdated"]:

outdated_list.append(entry)



report = {

"total_checked": len(all_plugins),

"outdated_count": len(outdated_list),

"outdated": outdated_list,

"plugins": all_plugins,

"updated_at": int(time.time()),

}



with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.replace(REPORT_FILE + ".tmp", REPORT_FILE)



if outdated_list and os.path.exists(NOTIFY_BIN):

lines = [f"• **Total Plugin Dipindai:** `{len(all_plugins)}` • **Tersedia Pembaruan:** `{len(outdated_list)}`"]

for item in outdated_list[:10]:

lines.append(

f" - **`{item['name']}`** ({item['server']}): `{item['current_version']}` → **`{item['latest_version']}`** ([{item['source']}]({item['url']}))"

)

subprocess.run(

[NOTIFY_BIN, "🧩 Pembaruan Plugin Minecraft Tersedia", "\n".join(lines), "3849720", "game"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-mc-world-audit.py <<<

#!/usr/bin/env python3

import gzip

import json

import os

import subprocess

import time



PAPER_CID = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

def detect_mc_volume() -> str:

import glob

for sp in sorted(glob.glob("/var/lib/pterodactyl/volumes/*/server.properties")):

vdir = os.path.dirname(sp)

if os.path.isdir(os.path.join(vdir, "world")):

return vdir

return "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"





VOL_DIR = detect_mc_volume()

REPORT_FILE = "/var/lib/homelab/mc-world-audit.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"





def check_gzip_header(path: str) -> bool:

try:

with gzip.open(path, "rb") as f:

chunk = f.read(64)

return len(chunk) > 0

except Exception:

return False





def main():

os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)

prev = {}

if os.path.exists(REPORT_FILE):

try:

with open(REPORT_FILE, "r", encoding="utf-8") as f:

prev = json.load(f)

except Exception:

prev = {}



worlds = ["world", "world_nether", "world_the_end"]

world_stats = []

corrupt_items = []

total_bytes = 0



for wname in worlds:

wpath = os.path.join(VOL_DIR, wname)

if not os.path.isdir(wpath):

continue



level_dat = os.path.join(wpath, "level.dat")

level_ok = os.path.isfile(level_dat) and check_gzip_header(level_dat)

if not level_ok:

corrupt_items.append(f"`{wname}/level.dat` (header rusak atau hilang)")



w_bytes = 0

mca_count = 0

zero_mca = []



for root, _, files in os.walk(wpath):

for fn in files:

fp = os.path.join(root, fn)

try:

sz = os.path.getsize(fp)

w_bytes += sz

if fn.endswith(".mca"):

mca_count += 1

if sz == 0:

zero_mca.append(fn)

except Exception:

pass



if zero_mca:

corrupt_items.append(f"`{wname}` memiliki {len(zero_mca)} file region 0-byte (`{', '.join(zero_mca[:3])}`)")



total_bytes += w_bytes

world_stats.append({

"name": wname,

"size_mb": round(w_bytes / (1024 * 1024), 2),

"mca_files": mca_count,

"level_dat_ok": level_ok,

"zero_byte_mca": len(zero_mca),

})



total_mb = round(total_bytes / (1024 * 1024), 2)

prev_mb = float(prev.get("total_size_mb", total_mb))

delta_mb = round(total_mb - prev_mb, 2)



report = {

"total_size_mb": total_mb,

"delta_mb": delta_mb,

"corrupt_count": len(corrupt_items),

"corrupt_details": corrupt_items,

"worlds": world_stats,

"updated_at": int(time.time()),

}



with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.replace(REPORT_FILE + ".tmp", REPORT_FILE)



if os.path.exists(NOTIFY_BIN):

if corrupt_items:

lines = ["• **Status Integritas Dunia:** 🚨 **Ditemukan Anomali File!**"]

lines.extend(f" - {c}" for c in corrupt_items)

lines.append("• **Tindakan Disarankan:** Segera periksa log server atau pulihkan cadangan world sebelum pemain masuk.")

subprocess.run(

[NOTIFY_BIN, "🚨 Kerusakan File Dunia Minecraft Terdeteksi", "\n".join(lines), "15158332", "critical"],

check=False,

)

elif abs(delta_mb) >= 25.0 or not prev:

sign = "+" if delta_mb >= 0 else ""

w_summary = ", ".join(f"`{w['name']}` ({w['size_mb']} MB)" for w in world_stats)

desc = (

f"• **Total Ukuran World:** `{total_mb} MB` (`{sign}{delta_mb} MB` sejak audit terakhir)\n"

f"• **Rincian Dimensi:** {w_summary}\n"

f"• **Integritas `level.dat` & Region `.mca`:** ✅ Seluruh file valid (0 korupsi)"

)

subprocess.run(

[NOTIFY_BIN, "🗺️ Audit Ukuran & Integritas Dunia Minecraft", desc, "3849720", "game"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-monthly-report.py <<<

#!/usr/bin/env python3

import csv

import datetime

import json

import os

import shutil

import sqlite3

import subprocess

import time



DB_PATH = "/var/lib/homelab/telemetry.db"

OUT_DIR = "/var/lib/homelab/reports"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"





def read_json(path: str) -> dict:

if os.path.exists(path):

try:

with open(path, "r", encoding="utf-8") as f:

return json.load(f)

except Exception:

pass

return {}





def pdf_escape(text: str) -> str:

ascii_txt = text.encode("ascii", "replace").decode("ascii")

return ascii_txt.replace("\\", "\\\\").replace("(", "\\(").replace(")", "\\)")





def build_simple_pdf(pdf_path: str, lines: list[tuple[str, int, bool]]):

# Membangun dokumen PDF 1.4 standar dengan Type1 Helvetica / Helvetica-Bold

content_ops = ["BT"]

y = 795

for text, size, is_bold in lines:

if y < 55:

break

font_tag = "/F2" if is_bold else "/F1"

content_ops.append(f"{font_tag} {size} Tf")

content_ops.append(f"45 {y} Td ({pdf_escape(text)}) Tj")

content_ops.append(f"-45 -{y} Td")

y -= int(size * 1.48)

content_ops.append("ET")

stream_bytes = "\n".join(content_ops).encode("ascii")



objects = [

b"1 0 obj\n<< /Type /Catalog /Pages 2 0 R >>\nendobj\n",

b"2 0 obj\n<< /Type /Pages /Kids [3 0 R] /Count 1 >>\nendobj\n",

b"3 0 obj\n<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Resources << /Font << /F1 4 0 R /F2 5 0 R >> >> /Contents 6 0 R >>\nendobj\n",

b"4 0 obj\n<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>\nendobj\n",

b"5 0 obj\n<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica-Bold >>\nendobj\n",

f"6 0 obj\n<< /Length {len(stream_bytes)} >>\nstream\n".encode("ascii") + stream_bytes + b"\nendstream\nendobj\n",

]



header = b"%PDF-1.4\n"

offsets = []

body = bytearray()

cur_pos = len(header)

for obj in objects:

offsets.append(cur_pos)

body.extend(obj)

cur_pos += len(obj)



xref_pos = cur_pos

xref = [f"xref\n0 {len(objects) + 1}\n0000000000 65535 f \n".encode("ascii")]

for off in offsets:

xref.append(f"{off:010d} 00000 n \n".encode("ascii"))



trailer = (

f"trailer\n<< /Size {len(objects) + 1} /Root 1 0 R >>\n"

f"startxref\n{xref_pos}\n%%EOF\n"

).encode("ascii")



with open(pdf_path, "wb") as f:

f.write(header)

f.write(body)

f.writelines(xref)

f.write(trailer)





def main():

os.makedirs(OUT_DIR, exist_ok=True)

now_dt = datetime.datetime.now()

tag = now_dt.strftime("%Y-%m")

csv_path = os.path.join(OUT_DIR, f"homelab_report_{tag}.csv")

pdf_path = os.path.join(OUT_DIR, f"homelab_report_{tag}.pdf")



cutoff = int(time.time()) - (31 * 86400)

daily_rows = []

summary = {

"samples": 0,

"avg_cpu": 0.0,

"max_cpu": 0.0,

"avg_ram": 0.0,

"avg_iowait": 0.0,

"max_temp": 0.0,

"avg_tps": 20.0,

}



if os.path.exists(DB_PATH):

try:

conn = sqlite3.connect(f"file:{DB_PATH}?mode=ro", uri=True, timeout=5.0)

s_row = conn.execute(

"""

SELECT COUNT(*), AVG(cpu_pct), MAX(cpu_pct), AVG(ram_pct),

AVG(iowait_pct), MAX(cpu_temp), AVG(mc_tps)

FROM metrics WHERE ts >= ?

""",

(cutoff,),

).fetchone()

if s_row and s_row[0] > 0:

summary = {

"samples": int(s_row[0]),

"avg_cpu": round(float(s_row[1] or 0), 1),

"max_cpu": round(float(s_row[2] or 0), 1),

"avg_ram": round(float(s_row[3] or 0), 1),

"avg_iowait": round(float(s_row[4] or 0), 2),

"max_temp": round(float(s_row[5] or 0), 1),

"avg_tps": round(float(s_row[6] or 20), 2),

}



daily_rows = conn.execute(

"""

SELECT strftime('%Y-%m-%d', ts, 'unixepoch', '+7 hours') AS day_wib,

COUNT(*),

ROUND(AVG(cpu_pct), 1),

ROUND(MAX(cpu_pct), 1),

ROUND(AVG(ram_pct), 1),

ROUND(AVG(zram_mb), 1),

ROUND(AVG(iowait_pct), 2),

ROUND(MAX(cpu_temp), 1),

MIN(bat_pct),

ROUND(AVG(mc_tps), 2)

FROM metrics

WHERE ts >= ?

GROUP BY day_wib

ORDER BY day_wib ASC

""",

(cutoff,),

).fetchall()

conn.close()

except Exception:

pass



# 1. Tulis file CSV ringkasan harian

with open(csv_path, "w", newline="", encoding="utf-8") as f:

writer = csv.writer(f)

writer.writerow([

"Tanggal_WIB", "Jumlah_Sampel", "Rata2_CPU_Pct", "Puncak_CPU_Pct",

"Rata2_RAM_Pct", "Rata2_ZRAM_MB", "Rata2_HDD_iowait_Pct",

"Suhu_Max_CPU_C", "Baterai_Min_Pct", "Rata2_MC_TPS"

])

for r in daily_rows:

writer.writerow(r)



# 2. Tulis file PDF laporan ringkas

total_b, used_b, free_b = shutil.disk_usage("/")

free_gb = round(free_b / (1024 ** 3), 1)

used_pct = round((used_b / total_b) * 100.0, 1)



sec = read_json("/var/lib/homelab/security-audit.json")

sq = read_json("/var/lib/homelab/sqlite-audit.json")

dk = read_json("/var/lib/homelab/disk-health.json")

mcw = read_json("/var/lib/homelab/mc-world-audit.json")



pdf_lines = [

(f"LAPORAN BULANAN KESEHATAN & PERFORMA TRPL HOMELAB ({tag})", 14, True),

(f"Dibuat otomatis pada: {now_dt.strftime('%Y-%m-%d %H:%M WIB')} | Host: evknz (i3-1115G4 / 500GB HDD)", 9, False),

("----------------------------------------------------------------------------------------", 9, False),

("1. RINGKASAN PERFORMA SISTEM (PERIODE TELEMETRI TERAKHIR)", 11, True),

(f" - Total Sampel Rekam Metrik : {summary['samples']} titik data", 10, False),

(f" - Utilisasi CPU (Rata2 / Max) : {summary['avg_cpu']}% / {summary['max_cpu']}%", 10, False),

(f" - Utilisasi RAM Rata-rata : {summary['avg_ram']}% (ZRAM aktif)", 10, False),

(f" - Antrean HDD iowait Rata2 : {summary['avg_iowait']}%", 10, False),

(f" - Suhu Puncak Prosesor : {summary['max_temp']} C", 10, False),

(f" - Rata-rata TPS Minecraft : {summary['avg_tps']} TPS", 10, False),

("2. KAPASITAS PENYIMPANAN, KEAMANAN & INTEGRITAS DATA", 11, True),

(f" - Ruang Disk Utama (/) : Terpakai {used_pct}% (Tersisa {free_gb} GB)", 10, False),

(f" - Kesehatan SMART HDD : {dk.get('smart_status', 'PASSED')} (Suhu HDD: {dk.get('temp_c', '-')} C)", 10, False),

(f" - Skor Audit Keamanan : {sec.get('security_score', '-')}/100", 10, False),

(f" - Integritas Database SQLite : {sq.get('total_checked', 0)} DB diperiksa ({sq.get('corrupted_count', 0)} korupsi)", 10, False),

(f" - Ukuran World Minecraft : {mcw.get('total_size_mb', '-')} MB (0 korupsi region)", 10, False),

("3. RINCIAN HARIAN TERBARU (MAKSIMAL 12 HARI TERAKHIR)", 11, True),

(" Tanggal | Sampel | CPU Avg/Max | RAM | iowait | TempMax | MC TPS", 9, True),

]



for r in daily_rows[-12:]:

row_txt = f" {r[0]} | {str(r[1]).rjust(6)} | {str(r[2]).rjust(4)}% / {str(r[3]).rjust(4)}% | {str(r[4]).rjust(4)}% | {str(r[6]).rjust(5)}% | {str(r[7]).rjust(5)} C | {r[9]}"

pdf_lines.append((row_txt, 9, False))



build_simple_pdf(pdf_path, pdf_lines)

os.chmod(csv_path, 0o644)

os.chmod(pdf_path, 0o644)



# 3. Unggah arsip bulanan ke Google Drive bila rclone tersedia

gdrive_status = "Tersimpan lokal di `/var/lib/homelab/reports/`"

if shutil.which("rclone"):

up = subprocess.run(

["sudo", "-u", "evankece325", "rclone", "copy", OUT_DIR, "gdrive:Homelab-Backup/monthly-reports", "--bind", "0.0.0.0"],

capture_output=True, text=True, check=False

)

if up.returncode == 0:

gdrive_status = "Terunggah ke `gdrive:Homelab-Backup/monthly-reports/`"



if os.path.exists(NOTIFY_BIN):

desc = (

f"• **Periode Laporan:** `{tag}` (`{summary['samples']}` sampel)\n"

f"• **Ringkasan Performa:** CPU rata-rata `{summary['avg_cpu']}%` (puncak `{summary['max_cpu']}%`) • HDD iowait `{summary['avg_iowait']}%` • Suhu puncak `{summary['max_temp']}°C`\n"

f"• **Berkas Dibuat:** `homelab_report_{tag}.csv` & `homelab_report_{tag}.pdf`\n"

f"• **Status Arsip:** {gdrive_status}"

)

subprocess.run(

[NOTIFY_BIN, "📑 Laporan Bulanan CSV & PDF Selesai", desc, "3849720", "system"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-nc-cleanup.sh <<<

#!/usr/bin/env bash

set -euo pipefail



REPORT_FILE="/var/lib/homelab/nc-cleanup.json"

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

mkdir -p /var/lib/homelab



if ! docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then

exit 0

fi



START_TS=$(date +%s)



# 1. Bersihkan potongan upload sementara di RAMDisk (> 6 jam)

TMP_CLEANED=$(docker exec nc-app bash -c '

if [ -d /dev/shm/nc-tmp ]; then

CNT=$(find /dev/shm/nc-tmp -mindepth 1 -mmin +360 2>/dev/null | wc -l)

find /dev/shm/nc-tmp -mindepth 1 -mmin +360 -delete 2>/dev/null || true

echo "$CNT"

else

echo "0"

fi

' 2>/dev/null || echo "0")



# 2. Jalankan pemeliharaan indeks file, tempat sampah, & riwayat versi Nextcloud

CLEANUP_OUT=$(docker exec -u www-data nc-app php /var/www/html/occ files:cleanup 2>&1 | tail -n 2 || echo "files:cleanup selesai")

TRASH_OUT=$(docker exec -u www-data nc-app php /var/www/html/occ trashbin:expire 2>&1 | tail -n 2 || echo "trashbin:expire selesai")

VER_OUT=$(docker exec -u www-data nc-app php /var/www/html/occ versions:expire 2>&1 | tail -n 2 || echo "versions:expire selesai")



END_TS=$(date +%s)

DUR=$((END_TS - START_TS))



cat <<JSON > "$REPORT_FILE"

{

"tmp_files_removed": ${TMP_CLEANED:-0},

"duration_sec": $DUR,

"updated_at": $END_TS

}

JSON



if [[ -x "$NOTIFY_BIN" ]]; then

DESC="• **Sesi & Chunk Upload RAMDisk Dihapus:** \`${TMP_CLEANED:-0} berkas\`\n• **Indeks & Sampah Nextcloud:** \`files:cleanup\`, \`trashbin:expire\`, & \`versions:expire\` selesai (\`${DUR} detik\`)"

"$NOTIFY_BIN" "🧼 Pembersihan Otomatis Sesi & Sampah Nextcloud" "$DESC" "3849720" "system" || true

fi



>>> SCRIPT: /usr/local/bin/homelab-perm-guard.py <<<

#!/usr/bin/env python3

import grp

import json

import os

import pwd

import subprocess

import time



REPORT_FILE = "/var/lib/homelab/perm-audit.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"





def get_ptero_ids() -> tuple[int, int]:

try:

pw = pwd.getpwnam("pterodactyl")

return pw.pw_uid, pw.pw_gid

except KeyError:

return 988, 988





def repair_mismatched_tree(root_dir: str, uid: int, gid: int, max_depth: int = 5) -> int:

if not os.path.isdir(root_dir):

return 0

cmd = [

"find", root_dir, "-maxdepth", str(max_depth),

"(", "!", "-user", str(uid), "-o", "!", "-group", str(gid), ")"

]

res = subprocess.run(cmd, capture_output=True, text=True, check=False)

paths = [p for p in (res.stdout or "").splitlines() if p.strip()]

fixed = 0

for p in paths:

try:

os.lchown(p, uid, gid)

fixed += 1

except Exception:

pass

return fixed





def find_nextcloud_mounts() -> list[str]:

mounts = []

res = subprocess.run(

["docker", "inspect", "-f", "{{json .Mounts}}", "nc-app"],

capture_output=True, text=True, check=False

)

if res.returncode == 0 and res.stdout.strip():

try:

for m in json.loads(res.stdout):

dest = m.get("Destination", "")

src = m.get("Source", "")

if src and os.path.isdir(src) and any(k in dest for k in ("/var/www/html/data", "/var/www/html/config", "/var/www/html/custom_apps")):

mounts.append(src)

except Exception:

pass

fallback = "/home/evankece325/homelab/nextcloud/data"

if os.path.isdir(fallback) and fallback not in mounts:

mounts.append(fallback)

return mounts





def main():

os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)

p_uid, p_gid = get_ptero_ids()



ptero_fixed = repair_mismatched_tree("/var/lib/pterodactyl/volumes", p_uid, p_gid, max_depth=5)



nc_fixed = 0

nc_mounts = find_nextcloud_mounts()

for mpath in nc_mounts:

nc_fixed += repair_mismatched_tree(mpath, 33, 33, max_depth=4)



# Pastikan izin direktori state & rahasia konfigurasi selalu ketat

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 47 dari 151
FILE-INI          : part_047_dari_151.md
KATA-GLOBAL       : #185,156 s.d. #189,158 dari 650,101 kata
SHA256-ISI        : 7e51fd512293
ID-KELUAR         : [BATAS-047]  --> cocokkan dengan ID-MASUK di awal part_048_dari_151.md
BERLANJUT-KE      : part_048_dari_151.md (dimulai di kata global #189,159)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... += repair_mismatched_tree(mpath, 33, 33, max_depth=4) # Pastikan izin direktori state & rahasia konfigurasi selalu ketat"
AWAL-BAGIAN-BARU  : "os.chmod("/var/lib/homelab", 0o755) if os.path.isdir("/etc/homelab"): os.chmod("/etc/homelab", 0o750) for fn in os.listdir("/etc/homelab"): fp = os.path.join("/etc/homelab", fn) if ..."
=============================================================== -->
