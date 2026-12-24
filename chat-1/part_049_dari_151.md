<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 49 dari 151
FILE-INI          : part_049_dari_151.md
KATA-GLOBAL       : #193,173 s.d. #197,181 dari 650,101 kata (4,009 kata)
SHA256-ISI        : 43849f232e67
ID-MASUK          : [BATAS-048]  <-- cocokkan dengan ID-KELUAR di akhir part_048_dari_151.md
TERSAMBUNG-DARI   : part_048_dari_151.md (berakhir di kata global #193,172)
AKHIR-BAGIAN-LALU : "... "ss -tln | grep -q ':8090 ' && curl -fsS --max-time 4 http://127.0.0.1:8090/api/status >/dev/null" \"
AWAL-BAGIAN-INI   : ""docker restart status-monitor" check_and_heal "port_mc_java" "Minecraft Java Proxy (:25565)" \ "ss -tln | grep -q ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
"docker restart status-monitor"



check_and_heal "port_mc_java" "Minecraft Java Proxy (:25565)" \

"ss -tln | grep -q ':25565 '" \

"docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 && sleep 3 && docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e"



check_and_heal "port_mc_bedrock" "Minecraft Bedrock Geyser (:19132)" \

"ss -uln | grep -q ':19132 '" \

"docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e"



if [[ "$ALL_HEALTHY" -eq 1 ]]; then

/usr/local/bin/homelab-backup-config.sh --mark-good >/dev/null 2>&1 || true

fi



>>> SCRIPT: /usr/local/bin/homelab-web-action-runner.py <<<

#!/usr/bin/env python3

import json

import os

import re

import socket

import struct

import subprocess

import time



REQ_FILE = "/var/lib/homelab/web-action-req.json"

RES_FILE = "/var/lib/homelab/web-action-res.json"

PAPER_CID = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

SERVER_PROPS = f"/var/lib/pterodactyl/volumes/{PAPER_CID}/server.properties"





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

return "Password RCON tidak ditemukan."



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

return re.sub(r"§.", "", raw[12:-2].decode("utf-8", errors="ignore")).strip()

return "Perintah RCON terkirim."

except Exception as e:

return f"Gagal RCON: {e}"





def main():

if not os.path.exists(REQ_FILE):

return

try:

with open(REQ_FILE, "r", encoding="utf-8") as f:

req = json.load(f)

os.remove(REQ_FILE)

except Exception:

return



req_id = str(req.get("id", ""))

action = str(req.get("action", "")).strip()

ok = True

msg = "Selesai."



if action == "wake_mc":

with open("/var/run/homelab-mc-wake", "w", encoding="utf-8") as f:

f.write("1")

subprocess.run(["docker", "unpause", PAPER_CID], capture_output=True, check=False)

msg = "Sinyal Wake-on-Connect dikirim & TRPL Survival dibangunkan."

elif action == "save_mc":

subprocess.run(["docker", "unpause", PAPER_CID], capture_output=True, check=False)

time.sleep(1)

out = send_rcon("save-all")

msg = f"World disimpan: {out}"

elif action == "backup_now":

r = subprocess.run(["/usr/local/bin/homelab-backup-config.sh", "--mark-good"], capture_output=True, text=True, check=False)

subprocess.Popen(["/usr/local/bin/export-homelab-config.sh"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

ok = (r.returncode == 0)

msg = "Snapshot sehat lokal dibuat & sinkronisasi Google Drive dimulai." if ok else "Gagal membuat snapshot lokal."

elif action == "mute_30":

until_ts = int(time.time()) + 1800

with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:

json.dump({"until_ts": until_ts, "reason": "Tombol Kontrol Web (:8090)", "mute_critical": False}, f, indent=2)

until_str = time.strftime("%H:%M WIB", time.localtime(until_ts))

msg = f"Mode Maintenance aktif 30 menit (s/d {until_str})."

elif action == "unmute":

p = "/var/lib/homelab/maintenance-mute.json"

if os.path.exists(p):

os.remove(p)

msg = "Mode Maintenance dinonaktifkan."

elif action == "restart_wings":

r = subprocess.run(["systemctl", "restart", "wings"], capture_output=True, text=True, check=False)

ok = (r.returncode == 0)

msg = "Layanan Pterodactyl Wings berhasil dimulai ulang." if ok else f"Gagal restart Wings: {r.stderr.strip()}"

else:

ok = False

msg = "Aksi tidak dikenali."



with open(RES_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump({"id": req_id, "ok": ok, "message": msg, "ts": int(time.time())}, f)

os.chmod(RES_FILE + ".tmp", 0o644)

os.replace(RES_FILE + ".tmp", RES_FILE)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-weekly-digest.py <<<

#!/usr/bin/env python3

import json

import os

import shutil

import sqlite3

import subprocess

import time



DB_PATH = "/var/lib/homelab/telemetry.db"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"





def read_json(path: str) -> dict:

if os.path.exists(path):

try:

with open(path, "r", encoding="utf-8") as f:

return json.load(f)

except Exception:

pass

return {}





def get_uptime_human() -> str:

try:

with open("/proc/uptime", "r", encoding="utf-8") as f:

sec = int(float(f.read().split()[0]))

d, rem = divmod(sec, 86400)

h, rem = divmod(rem, 3600)

m, _ = divmod(rem, 60)

return f"{d}h {h}j {m}m"

except Exception:

return "-"





def main():

cutoff = int(time.time()) - (7 * 86400)

stats_line = "Belum cukup sampel telemetri 7 hari."

if os.path.exists(DB_PATH):

try:

conn = sqlite3.connect(f"file:{DB_PATH}?mode=ro", uri=True, timeout=5.0)

row = conn.execute(

"""

SELECT COUNT(*), AVG(cpu_pct), MAX(cpu_pct), AVG(ram_pct),

AVG(iowait_pct), MAX(cpu_temp), AVG(mc_tps)

FROM metrics WHERE ts >= ?

""",

(cutoff,),

).fetchone()

conn.close()

if row and row[0] > 0:

cnt, avg_cpu, max_cpu, avg_ram, avg_io, max_temp, avg_tps = row

stats_line = (

f"CPU rata-rata `{avg_cpu:.1f}%` (puncak `{max_cpu:.1f}%`) • RAM `{avg_ram:.1f}%`\n"

f"• **Termal & Disk (7h):** Suhu puncak `{max_temp:.1f}°C` • HDD iowait rata-rata `{avg_io:.2f}%` ({cnt} sampel)"

)

except Exception:

pass



total_b, used_b, free_b = shutil.disk_usage("/")

free_gb = round(free_b / (1024 ** 3), 1)

used_pct = round((used_b / total_b) * 100.0, 1)



sec = read_json("/var/lib/homelab/security-audit.json")

sq = read_json("/var/lib/homelab/sqlite-audit.json")

pl = read_json("/var/lib/homelab/mc-plugin-updates.json")

wf = read_json("/var/lib/homelab/wifi-quality.json")



sec_score = sec.get("security_score", "-")

sq_ok = f"{sq.get('total_checked', 0)} DB valid" if sq.get("corrupted_count", 0) == 0 else f"⚠️ {sq.get('corrupted_count')} korupsi!"

pl_out = pl.get("outdated_count", 0)

pl_txt = f"{pl_out} pembaruan tersedia" if pl_out else "Semua plugin terbaru"

wifi_sig = wf.get("signal_dbm", "-")

wifi_jit = wf.get("internet", {}).get("jitter_ms", "-")



desc = (

f"• **Uptime Laptop Server:** `{get_uptime_human()}`\n"

f"• **Performa 7 Hari:** {stats_line}\n"

f"• **Penyimpanan HDD (`/`):** Terpakai `{used_pct}%` (Tersisa **`{free_gb} GB`**)\n"

f"• **Keamanan & Database:** Skor `{sec_score}/100` • SQLite: `{sq_ok}`\n"

f"• **Wi-Fi & Minecraft:** Sinyal `{wifi_sig} dBm` (Jitter `{wifi_jit} ms`) • Plugin: `{pl_txt}`"

)



if os.path.exists(NOTIFY_BIN):

subprocess.run(

[NOTIFY_BIN, "📊 Ringkasan Kesehatan Mingguan (Weekly Digest)", desc, "1096065", "system"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-wifi-guard.sh <<<

#!/usr/bin/env bash

set -euo pipefail



LOG_FILE="/var/log/homelab-watchdog.log"

FAIL_FILE="/var/lib/homelab/failures/wifi.count"

mkdir -p /var/lib/homelab/failures



log() {

echo "[$(date '+%Y-%m-%d %H:%M:%S')] [WIFI] $*" | tee -a "$LOG_FILE"

}



WIFI_IFACE=$(iw dev 2>/dev/null | awk '$1=="Interface"{print $2; exit}')

WIFI_IFACE="${WIFI_IFACE:-wlp3s0}"



# Pastikan power_save selalu OFF setiap siklus

iw dev "$WIFI_IFACE" set power_save off >/dev/null 2>&1 || true



GW_IP=$(ip -4 route show default dev "$WIFI_IFACE" 2>/dev/null | awk '/default/ {print $3; exit}')

if [[ -z "${GW_IP:-}" ]]; then

GW_IP=$(ip -4 route show default 2>/dev/null | awk '/default/ {print $3; exit}')

fi



if [[ -n "${GW_IP:-}" ]] && ping -c 2 -W 2 "$GW_IP" >/dev/null 2>&1; then

if [[ -f "$FAIL_FILE" ]]; then

rm -f "$FAIL_FILE"

log "Koneksi Wi-Fi ($WIFI_IFACE -> $GW_IP) kembali normal."

/usr/local/bin/homelab-sync-ip.sh --force >/dev/null 2>&1 || true

fi

exit 0

fi



COUNT=0

[[ -f "$FAIL_FILE" ]] && COUNT=$(cat "$FAIL_FILE")

COUNT=$((COUNT + 1))

echo "$COUNT" > "$FAIL_FILE"

log "Gateway Wi-Fi tidak merespons (percobaan pemulihan ke-$COUNT pada $WIFI_IFACE)..."



if command -v nmcli >/dev/null 2>&1; then

if [[ "$COUNT" -le 2 ]]; then

nmcli device connect "$WIFI_IFACE" >/dev/null 2>&1 || true

else

nmcli radio wifi off >/dev/null 2>&1 || true

sleep 3

nmcli radio wifi on >/dev/null 2>&1 || true

sleep 4

nmcli device connect "$WIFI_IFACE" >/dev/null 2>&1 || true

fi

else

ip link set "$WIFI_IFACE" down >/dev/null 2>&1 || true

sleep 2

ip link set "$WIFI_IFACE" up >/dev/null 2>&1 || true

wpa_cli -i "$WIFI_IFACE" reconfigure >/dev/null 2>&1 || true

systemctl restart systemd-networkd >/dev/null 2>&1 || true

fi



sleep 3

/usr/local/bin/homelab-sync-ip.sh --force >/dev/null 2>&1 || true



>>> SCRIPT: /usr/local/bin/homelab-wifi-quality.py <<<

#!/usr/bin/env python3

import glob

import json

import os

import re

import subprocess

import time



STATE_FILE = "/var/lib/homelab/wifi-quality.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

ALERT_COOLDOWN_SEC = 1800





def detect_wifi_iface() -> str:

for path in sorted(glob.glob("/sys/class/net/*/wireless")):

return os.path.basename(os.path.dirname(path))

return "wlp3s0"





def get_default_gateway() -> str:

res = subprocess.run(["ip", "route", "show", "default"], capture_output=True, text=True, check=False)

m = re.search(r"default via ([0-9.]+)", res.stdout or "")

return m.group(1) if m else ""





def read_wifi_metrics(iface: str) -> dict:

ssid = "-"

signal_dbm = 0

quality_pct = 0

bitrate = "-"



iw_out = subprocess.run(["iw", "dev", iface, "link"], capture_output=True, text=True, check=False).stdout or ""

m_ssid = re.search(r"SSID:\s*(.+)", iw_out)

if m_ssid:

ssid = m_ssid.group(1).strip()

m_sig = re.search(r"signal:\s*(-?\d+)\s*dBm", iw_out)

if m_sig:

signal_dbm = int(m_sig.group(1))

m_tx = re.search(r"tx bitrate:\s*([^\n]+)", iw_out)

if m_tx:

bitrate = m_tx.group(1).strip()



if os.path.exists("/proc/net/wireless"):

try:

with open("/proc/net/wireless", "r", encoding="utf-8") as f:

for line in f:

if line.strip().startswith(iface + ":"):

parts = line.split(":", 1)[1].split()

link_val = float(parts[1].rstrip("."))

quality_pct = min(100, max(0, int(round((link_val / 70.0) * 100))))

if signal_dbm == 0:

signal_dbm = int(float(parts[2].rstrip(".")))

break

except Exception:

pass



if quality_pct == 0 and signal_dbm < 0:

quality_pct = min(100, max(0, 2 * (signal_dbm + 100)))



return {

"iface": iface,

"ssid": ssid,

"signal_dbm": signal_dbm,

"quality_pct": quality_pct,

"bitrate": bitrate,

}





def measure_ping(target: str) -> dict:

if not target:

return {"avg_ms": 0.0, "jitter_ms": 0.0, "loss_pct": 100.0}

res = subprocess.run(

["env", "LC_ALL=C", "ping", "-4", "-c", "5", "-i", "0.25", "-W", "1", target],

capture_output=True, text=True, check=False

)

out = res.stdout or ""

loss_pct = 100.0

m_loss = re.search(r"(\d+(?:\.\d+)?)%\s*packet loss", out)

if m_loss:

loss_pct = float(m_loss.group(1))



avg_ms = 0.0

jitter_ms = 0.0

m_rtt = re.search(r"=\s*([0-9.]+)/([0-9.]+)/([0-9.]+)/([0-9.]+)\s*ms", out)

if m_rtt:

avg_ms = round(float(m_rtt.group(2)), 2)

jitter_ms = round(float(m_rtt.group(4)), 2)



return {"avg_ms": avg_ms, "jitter_ms": jitter_ms, "loss_pct": loss_pct}





def main():

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

last_alert_ts = 0.0



while True:

iface = detect_wifi_iface()

wifi = read_wifi_metrics(iface)

gw = get_default_gateway()

lan_ping = measure_ping(gw)

wan_ping = measure_ping("1.1.1.1")



issues = []

if wifi["signal_dbm"] != 0 and wifi["signal_dbm"] <= -78:

issues.append(f"Sinyal Wi-Fi lemah (`{wifi['signal_dbm']} dBm` / `{wifi['quality_pct']}%`)")

if wan_ping["loss_pct"] >= 20.0:

issues.append(f"Packet loss internet tinggi (`{wan_ping['loss_pct']}%`)")

if wan_ping["jitter_ms"] >= 50.0 or lan_ping["jitter_ms"] >= 35.0:

issues.append(f"Jitter tinggi (LAN `{lan_ping['jitter_ms']} ms` • Internet `{wan_ping['jitter_ms']} ms`)")



now = time.time()

if issues and (now - last_alert_ts) >= ALERT_COOLDOWN_SEC and os.path.exists(NOTIFY_BIN):

last_alert_ts = now

desc = (

f"• **Antarmuka / SSID:** `{iface}` (`{wifi['ssid']}`)\n"

f"• **Sinyal & Bitrate:** `{wifi['signal_dbm']} dBm` (`{wifi['quality_pct']}%`) • `{wifi['bitrate']}`\n"

f"• **Latensi & Jitter:** Gateway `{lan_ping['avg_ms']} ms` (±`{lan_ping['jitter_ms']} ms`) | Internet `{wan_ping['avg_ms']} ms` (±`{wan_ping['jitter_ms']} ms`)\n"

f"• **Temuan:** {'; '.join(issues)}"

)

subprocess.run(

[NOTIFY_BIN, "📶 Kualitas Sinyal Wi-Fi / Jitter Menurun", desc, "16098851", "network"],

check=False,

)



state = {

**wifi,

"gateway_ip": gw,

"lan_ping_ms": lan_ping["avg_ms"],

"lan_jitter_ms": lan_ping["jitter_ms"],

"wan_ping_ms": wan_ping["avg_ms"],

"wan_jitter_ms": wan_ping["jitter_ms"],

"wan_loss_pct": wan_ping["loss_pct"],

"status": "degraded" if issues else "healthy",

"updated_at": int(now),

}

tmp = STATE_FILE + ".tmp"

with open(tmp, "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(tmp, STATE_FILE)

time.sleep(60)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-wifi-watchdog.py <<<

#!/usr/bin/env python3

import glob

import json

import os

import re

import shutil

import subprocess

import time



STATE_FILE = "/var/lib/homelab/wifi-watchdog.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

SYNC_IP_BIN = "/usr/local/bin/homelab-sync-ip.sh"





def detect_wifi_iface() -> str:

if os.path.exists("/sys/class/net/wlp3s0/wireless"):

return "wlp3s0"

for path in sorted(glob.glob("/sys/class/net/*/wireless")):

return path.split("/")[4]

return "wlp3s0"





def get_iface_ipv4(iface: str) -> str:

res = subprocess.run(["ip", "-4", "-o", "addr", "show", "dev", iface], capture_output=True, text=True, check=False)

m = re.search(r"inet\s+([0-9.]+)/", res.stdout or "")

return m.group(1) if m else ""





def get_gateway() -> str:

res = subprocess.run(["ip", "route", "show", "default"], capture_output=True, text=True, check=False)

m = re.search(r"default via ([0-9.]+)", res.stdout or "")

return m.group(1) if m else ""





def ping_ok(target: str) -> bool:

if not target:

return False

res = subprocess.run(["ping", "-c", "2", "-W", "2", target], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, check=False)

return res.returncode == 0





def check_tailscale() -> bool:

if not shutil.which("tailscale"):

return True

res = subprocess.run(["tailscale", "ip", "-4"], capture_output=True, text=True, timeout=5, check=False)

return res.returncode == 0 and bool(res.stdout.strip())





def get_wifi_driver(iface: str) -> str:

drv_link = f"/sys/class/net/{iface}/device/driver"

if os.path.islink(drv_link):

return os.path.basename(os.readlink(drv_link))

return ""





def recover_stage_1(iface: str):

if shutil.which("iw"):

subprocess.run(["iw", "dev", iface, "set", "power_save", "off"], capture_output=True, check=False)

if shutil.which("nmcli"):

subprocess.run(["nmcli", "radio", "wifi", "on"], capture_output=True, check=False)

subprocess.run(["nmcli", "device", "disconnect", iface], capture_output=True, timeout=10, check=False)

time.sleep(2)

subprocess.run(["nmcli", "device", "connect", iface], capture_output=True, timeout=20, check=False)

else:

subprocess.run(["ip", "link", "set", iface, "down"], capture_output=True, check=False)

time.sleep(2)

subprocess.run(["ip", "link", "set", iface, "up"], capture_output=True, check=False)





def recover_stage_2(iface: str):

if shutil.which("nmcli"):

subprocess.run(["systemctl", "restart", "NetworkManager"], capture_output=True, timeout=25, check=False)

time.sleep(5)

subprocess.run(["nmcli", "device", "connect", iface], capture_output=True, timeout=20, check=False)

else:

subprocess.run(["systemctl", "restart", "systemd-networkd"], capture_output=True, timeout=20, check=False)





def recover_stage_3(iface: str):

drv = get_wifi_driver(iface)

if drv:

subprocess.run(["modprobe", "-r", drv], capture_output=True, timeout=15, check=False)

time.sleep(3)

subprocess.run(["modprobe", drv], capture_output=True, timeout=15, check=False)

time.sleep(4)

recover_stage_2(iface)





def main():

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

fail_streak = 0

outage_start = 0.0

last_stage_used = ""

last_stage3_ts = 0.0

recovery_count = 0

last_recovery_wib = "-"



while True:

iface = detect_wifi_iface()

ipv4 = get_iface_ipv4(iface)

gw = get_gateway()

gw_ok = ping_ok(gw)

inet_ok = ping_ok("1.1.1.1") or ping_ok("8.8.8.8")

ts_ok = check_tailscale()



online = bool(ipv4) and inet_ok



if online:

if not ts_ok and shutil.which("tailscale"):

subprocess.run(["systemctl", "restart", "tailscaled"], capture_output=True, timeout=15, check=False)

time.sleep(2)

ts_ok = check_tailscale()



if outage_start > 0:

downtime_sec = max(1, int(time.time() - outage_start))

recovery_count += 1

last_recovery_wib = time.strftime("%Y-%m-%d %H:%M:%S WIB")

if os.path.exists(SYNC_IP_BIN):

subprocess.run([SYNC_IP_BIN], capture_output=True, check=False)

if os.path.exists(NOTIFY_BIN):

desc = (

f"• **Antarmuka:** `{iface}` (IP: `{ipv4}`)\n"

f"• **Durasi Terputus:** `{downtime_sec} detik`\n"

f"• **Metode Pemulihan:** `{last_stage_used}`\n"

f"• **Status Tailscale VPN:** `{'Aktif' if ts_ok else 'Menyambung ulang'}`"

)

subprocess.run(

[NOTIFY_BIN, "📶 Koneksi Wi-Fi Pulih Otomatis", desc, "1096065", "network"],

check=False,

)

outage_start = 0.0

last_stage_used = ""



fail_streak = 0

else:

fail_streak += 1

if outage_start == 0.0:

outage_start = time.time()



if fail_streak == 2:

last_stage_used = "Tahap 1 (nmcli Reconnect & PowerSave Off)"

recover_stage_1(iface)

elif fail_streak == 4:

last_stage_used = "Tahap 2 (Restart NetworkManager)"

recover_stage_2(iface)

elif fail_streak >= 6 and (time.time() - last_stage3_ts) >= 600:

last_stage3_ts = time.time()

last_stage_used = "Tahap 3 (Reload Driver Kernel Wi-Fi)"

recover_stage_3(iface)



state = {

"status": "online" if online else "recovering",

"iface": iface,

"ipv4": ipv4 or "-",

"gateway": gw or "-",

"gateway_ok": gw_ok,

"internet_ok": inet_ok,

"tailscale_ok": ts_ok,

"fail_streak": fail_streak,

"recovery_count": recovery_count,

"last_recovery_wib": last_recovery_wib,

"updated_at": int(time.time()),

}

with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.chmod(STATE_FILE + ".tmp", 0o644)

os.replace(STATE_FILE + ".tmp", STATE_FILE)



time.sleep(30)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-wol-enable.sh <<<

#!/usr/bin/env bash

set -euo pipefail



STATE_FILE="/var/lib/homelab/power-wake.json"

mkdir -p /var/lib/homelab



STATE_FILE="$STATE_FILE" python3 - <<'PY'

import glob, json, os, subprocess, time



state_file = os.environ["STATE_FILE"]

eth_ifaces = []



for path in sorted(glob.glob("/sys/class/net/*")):

iface = os.path.basename(path)

if iface.startswith(("en", "eth")):

mac = ""

try:

with open(os.path.join(path, "address"), "r", encoding="utf-8") as f:

mac = f.read().strip()

except Exception:

pass

subprocess.run(["ethtool", "-s", iface, "wol", "g"], check=False)

out = subprocess.run(["ethtool", iface], capture_output=True, text=True, check=False).stdout

wol_mode = "unknown"

for line in out.splitlines():

if "Wake-on:" in line and "Supports" not in line:

wol_mode = line.split(":", 1)[1].strip()

eth_ifaces.append({"iface": iface, "mac": mac, "wol": wol_mode})



data = {}

if os.path.exists(state_file):

try:

with open(state_file, "r", encoding="utf-8") as f:

data = json.load(f)

except Exception:

pass



data["ethernet_wol"] = eth_ifaces

data["wol_updated_at"] = int(time.time())



with open(state_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(data, f, indent=2)

os.replace(state_file + ".tmp", state_file)

PY



>>> SCRIPT: /usr/local/bin/homelab-zram-balancer.py <<<

#!/usr/bin/env python3

import json

import os

import subprocess

import time



STATE_FILE = "/var/lib/homelab/zram-balancer.json"

IOWAIT_FILE = "/var/lib/homelab/iowait-state.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"





def read_meminfo() -> dict:

info = {}

with open("/proc/meminfo", "r", encoding="utf-8") as f:

for line in f:

k, v = line.split(":", 1)

info[k.strip()] = int(v.strip().split()[0])

return info





def read_zram_stats() -> dict:

mm_path = "/sys/block/zram0/mm_stat"

if not os.path.exists(mm_path):

return {"active": False, "orig_mb": 0.0, "compr_mb": 0.0, "ratio": 0.0}

try:

with open(mm_path, "r", encoding="utf-8") as f:

parts = [int(x) for x in f.read().split()]

orig_mb = round(parts[0] / (1024 ** 2), 1)

compr_mb = round(parts[1] / (1024 ** 2), 1)

ratio = round(orig_mb / compr_mb, 2) if compr_mb > 0 else 0.0

return {"active": True, "orig_mb": orig_mb, "compr_mb": compr_mb, "ratio": ratio}

except Exception:

return {"active": False, "orig_mb": 0.0, "compr_mb": 0.0, "ratio": 0.0}





def apply_sysctl(params: dict):

for key, val in params.items():

path = "/proc/sys/" + key.replace(".", "/")

try:

with open(path, "w", encoding="utf-8") as f:

f.write(str(val))

except Exception:

pass





def main():

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

current_profile = ""

last_drop_ts = 0.0



while True:

mem = read_meminfo()

total_mb = max(1, mem.get("MemTotal", 1) // 1024)

avail_mb = mem.get("MemAvailable", 0) // 1024

used_pct = round(((total_mb - avail_mb) / total_mb) * 100.0, 1)

zram = read_zram_stats()



iowait_pct = 0.0

if os.path.exists(IOWAIT_FILE):

try:

iowait_pct = float(json.load(open(IOWAIT_FILE)).get("iowait_pct", 0.0))

except Exception:

pass



if used_pct >= 86.0 or avail_mb <= 550:

profile = "critical"

params = {

"vm.swappiness": 160,

"vm.vfs_cache_pressure": 160,

"vm.dirty_background_ratio": 10,

"vm.dirty_ratio": 25,

}

elif used_pct >= 72.0:

profile = "peak_compression"

params = {

"vm.swappiness": 130,

"vm.vfs_cache_pressure": 130,

"vm.dirty_background_ratio": 8,

"vm.dirty_ratio": 20,

}

else:

profile = "balanced"

params = {

"vm.swappiness": 85,

"vm.vfs_cache_pressure": 100,

"vm.dirty_background_ratio": 5,

"vm.dirty_ratio": 15,

}



if profile != current_profile:

apply_sysctl(params)

current_profile = profile



# Bersihkan pagecache bersih secara aman hanya jika RAM kritis & HDD sedang tidak sibuk

now = time.time()

if profile == "critical" and iowait_pct < 20.0 and (now - last_drop_ts) >= 900:

last_drop_ts = now

subprocess.run(["sync"], check=False)

try:

with open("/proc/sys/vm/drop_caches", "w", encoding="utf-8") as f:

f.write("1")

except Exception:

pass

if os.path.exists(NOTIFY_BIN):

desc = (

f"• **Profil Memori Aktif:** `CRITICAL` (`vm.swappiness=160`)\n"

f"• **RAM Terpakai:** `{used_pct}%` (Sisa Tersedia: `{avail_mb} MB`)\n"

f"• **Kompresi ZRAM:** `{zram['orig_mb']} MB` → `{zram['compr_mb']} MB` (Rasio `{zram['ratio']}x`)\n"

f"• **Tindakan:** Melepas pagecache bersih tanpa memutus layanan."

)

subprocess.run(

[NOTIFY_BIN, "🧠 Penyeimbang ZRAM & Memori Puncak Aktif", desc, "16098851", "system"],

check=False,

)



state = {

"profile": profile,

"ram_used_pct": used_pct,

"ram_avail_mb": avail_mb,

"zram": zram,

"sysctl": params,

"updated_at": int(time.time()),

}

with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.chmod(STATE_FILE + ".tmp", 0o644)

os.replace(STATE_FILE + ".tmp", STATE_FILE)



time.sleep(15)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-zram-setup.sh <<<

#!/usr/bin/env bash

set -euo pipefail



ACTION="${1:-start}"



if [[ "$ACTION" == "stop" ]]; then

swapoff /dev/zram0 2>/dev/null || true

if [[ -e /sys/block/zram0/reset ]]; then

echo 1 > /sys/block/zram0/reset

fi

exit 0

fi



if swapon --show=NAME --noheadings | grep -q '^/dev/zram0$'; then

exit 0

fi



modprobe zram num_devices=1

if [[ -e /sys/block/zram0/reset ]]; then

echo 1 > /sys/block/zram0/reset

fi



if grep -q 'zstd' /sys/block/zram0/comp_algorithm 2>/dev/null; then

echo zstd > /sys/block/zram0/comp_algorithm

else

echo lz4 > /sys/block/zram0/comp_algorithm

fi



echo 3G > /sys/block/zram0/disksize

mkswap -L homelab-zram /dev/zram0 >/dev/null

swapon -p 100 /dev/zram0



>>> SCRIPT: /usr/local/bin/sync-ptero-node.sh <<<

#!/usr/bin/env bash

set -euo pipefail



NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)

[[ -z "${NEW_IP:-}" ]] && exit 0

TS_IP=$(tailscale ip -4 2>/dev/null | head -n1 || true)



PANEL_CID=$(docker ps --filter "publish=8080" --format "{{.ID}}" | head -n1)

if [[ -n "$PANEL_CID" ]]; then

docker exec -e NEW_IP="$NEW_IP" "$PANEL_CID" php -r '

$pdo = new PDO(

"mysql:host=" . getenv("DB_HOST") . ";port=" . (getenv("DB_PORT") ?: 3306) . ";dbname=" . getenv("DB_DATABASE"),

getenv("DB_USERNAME"),

getenv("DB_PASSWORD")

);

$stmt = $pdo->prepare("UPDATE nodes SET fqdn = ?");

$stmt->execute([getenv("NEW_IP")]);

' >/dev/null 2>&1 || true

fi



if [[ -f /etc/pterodactyl/config.yml ]]; then

WINGS_PORT=$(NEW_IP="$NEW_IP" TS_IP="$TS_IP" python3 - <<'PY'

import os, re

new_ip = os.environ["NEW_IP"]

ts_ip = os.environ.get("TS_IP", "").strip()



with open("/etc/pterodactyl/config.yml", "r", encoding="utf-8") as f:

txt = f.read()



m = re.search(r'(?m)^\s*port:\s*(\d+)', txt)

port = m.group(1) if m else "8443"



origins = [

f"- http://{new_ip}:8080",

"- http://evknz.local:8080",

]

if ts_ip:

origins.append(f"- http://{ts_ip}:8080")

origins.append("- http://127.0.0.1:8080")



origins_block = "allowed_origins:\n" + "\n".join(origins) + "\n"

if re.search(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', txt):

txt = re.sub(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', origins_block, txt, count=1)

else:

txt += "\n" + origins_block



with open("/etc/pterodactyl/config.yml", "w", encoding="utf-8") as f:

f.write(txt)

print(port)

PY

)

ufw allow "${WINGS_PORT}/tcp" >/dev/null 2>&1 || true

ufw allow in on tailscale0 >/dev/null 2>&1 || true

systemctl restart wings

fi



=== 4. DOCKER CONTAINERS, NETWORKS & VOLUMES ===

NAMES IMAGE STATUS PORTS

status-monitor ab5d460bfc65 Up 11 hours (healthy) 0.0.0.0:8090->8000/tcp, [::]:8090->8000/tcp

f32b74ed-cbe2-49fc-8e19-d5f192bb846e ghcr.io/pterodactyl/yolks:java_25 Created

ptero-panel ghcr.io/pterodactyl/panel:latest Up 11 hours 443/tcp, 9000/tcp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

quick-tunnel cloudflare/cloudflared:latest Up 11 hours

nc-app nextcloud:stable Up 11 hours 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp

nc-db mariadb:10.11 Up 11 hours 3306/tcp

nc-redis redis:7-alpine Up 11 hours 6379/tcp

ptero-redis redis:7-alpine Up 11 hours 6379/tcp

ptero-db mariadb:10.11 Up 11 hours 3306/tcp

npm jc21/nginx-proxy-manager:latest Up 11 hours 0.0.0.0:80-81->80-81/tcp, [::]:80-81->80-81/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp

NETWORK ID NAME DRIVER SCOPE

18c4914a18a3 bridge bridge local

de28d64d710d host host local

ec381b8728d3 nextcloud_default bridge local

f818aaceaa60 none null local

2b24161908aa npm_default bridge local

2c2b5deeca44 proxy_net bridge local

dd7967963f1c pterodactyl_default bridge local

cb3db662fa60 pterodactyl_nw bridge local

caa7a5039f3e status-page_default bridge local

DRIVER VOLUME NAME

local 3b259197f546d1a0e288a38dc06f92c0da9eab83c73b3c9f467081153847f88b

local ffba0f19717de1457c7d86e1054e31363506aab7fff48f418e0ad44f2701d844



=== 5. NETWORK, FIREWALL & TUNNELS ===

Status: active

Logging: on (low)

Default: deny (incoming), allow (outgoing), deny (routed)

New profiles: skip



To Action From

-- ------ ----

Anywhere ALLOW IN 192.168.0.0/16 # Whitelist-LAN

Anywhere ALLOW IN 100.64.0.0/10 # Whitelist-Tailscale

22/tcp (OpenSSH) ALLOW IN Anywhere

80/tcp ALLOW IN Anywhere

443/tcp ALLOW IN Anywhere

81/tcp ALLOW IN Anywhere

2022/tcp LIMIT IN Anywhere # RateLimit-Wings-SFTP

25565/tcp ALLOW IN Anywhere

25565/udp ALLOW IN Anywhere

19132/tcp ALLOW IN Anywhere

19132/udp ALLOW IN Anywhere

8080/tcp ALLOW IN Anywhere

8081/tcp ALLOW IN Anywhere

8443/tcp ALLOW IN Anywhere

8090/tcp ALLOW IN Anywhere

25555/udp ALLOW IN Anywhere

25555/tcp ALLOW IN 172.16.0.0/12

25575/tcp ALLOW IN 172.16.0.0/12

5353/udp ALLOW IN Anywhere

22/tcp LIMIT IN Anywhere # RateLimit-SSH

Anywhere on tailscale0 ALLOW IN Anywhere

22/tcp (OpenSSH (v6)) ALLOW IN Anywhere (v6)

80/tcp (v6) ALLOW IN Anywhere (v6)

443/tcp (v6) ALLOW IN Anywhere (v6)

81/tcp (v6) ALLOW IN Anywhere (v6)

2022/tcp (v6) LIMIT IN Anywhere (v6) # RateLimit-Wings-SFTP

25565/tcp (v6) ALLOW IN Anywhere (v6)

25565/udp (v6) ALLOW IN Anywhere (v6)

19132/tcp (v6) ALLOW IN Anywhere (v6)

19132/udp (v6) ALLOW IN Anywhere (v6)

8080/tcp (v6) ALLOW IN Anywhere (v6)

8081/tcp (v6) ALLOW IN Anywhere (v6)

8443/tcp (v6) ALLOW IN Anywhere (v6)

8090/tcp (v6) ALLOW IN Anywhere (v6)

25555/udp (v6) ALLOW IN Anywhere (v6)

5353/udp (v6) ALLOW IN Anywhere (v6)

22/tcp (v6) LIMIT IN Anywhere (v6) # RateLimit-SSH

Anywhere (v6) on tailscale0 ALLOW IN Anywhere (v6)



100.77.122.17 evknz evanbagus999@ linux -

100.95.19.68 laptop-ea46slr8 evanbagus999@ windows -

100.121.235.4 poco-x6-pro-5g evanbagus999@ android offline, last seen 2d ago

Netid State Recv-Q Send-Q Local Address:Port Peer Address:PortProcess

udp UNCONN 0 0 0.0.0.0:5353 0.0.0.0:* users:(("avahi-daemon",pid=4421,fd=12))

udp UNCONN 0 0 0.0.0.0:54591 0.0.0.0:* users:(("playitd",pid=1275,fd=12))

udp UNCONN 0 0 0.0.0.0:41641 0.0.0.0:* users:(("tailscaled",pid=1762,fd=27))

udp UNCONN 0 0 0.0.0.0:41641 0.0.0.0:* users:(("tailscaled",pid=1762,fd=26))

udp UNCONN 0 0 0.0.0.0:41641 0.0.0.0:* users:(("tailscaled",pid=1762,fd=25))

udp UNCONN 0 0 0.0.0.0:41641 0.0.0.0:* users:(("tailscaled",pid=1762,fd=24))

udp UNCONN 0 0 0.0.0.0:46373 0.0.0.0:* users:(("playitd",pid=1275,fd=15))

udp UNCONN 0 0 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=606,fd=18))

udp UNCONN 0 0 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=606,fd=16))

udp UNCONN 0 0 192.168.1.5%wlp3s0:68 0.0.0.0:* users:(("systemd-network",pid=780,fd=36))

udp UNCONN 0 0 127.0.0.1:323 0.0.0.0:* users:(("chronyd",pid=1396,fd=4))

udp UNCONN 0 0 *:37944 *:* users:(("playitd",pid=1275,fd=13))

udp UNCONN 0 0 [::]:5353 [::]:* users:(("avahi-daemon",pid=4421,fd=13))

udp UNCONN 0 0 *:38623 *:* users:(("cloudflared",pid=1573,fd=9))

udp UNCONN 0 0 *:56301 *:* users:(("cloudflared",pid=1573,fd=7))

udp UNCONN 0 0 *:57839 *:* users:(("cloudflared",pid=1573,fd=4))

udp UNCONN 0 0 [::]:41641 [::]:* users:(("tailscaled",pid=1762,fd=11))

udp UNCONN 0 0 [::]:41641 [::]:* users:(("tailscaled",pid=1762,fd=22))

udp UNCONN 0 0 [::]:41641 [::]:* users:(("tailscaled",pid=1762,fd=23))

udp UNCONN 0 0 [::]:41641 [::]:* users:(("tailscaled",pid=1762,fd=28))

udp UNCONN 0 0 *:42201 *:* users:(("playitd",pid=1275,fd=16))

udp UNCONN 0 0 [::1]:323 [::]:* users:(("chronyd",pid=1396,fd=5))

udp UNCONN 0 0 [fe80::9e2f:9dff:fe86:dd91]%wlp3s0:546 [::]:* users:(("systemd-network",pid=780,fd=31))

udp UNCONN 0 0 *:50371 *:* users:(("cloudflared",pid=1573,fd=8))

tcp LISTEN 0 4096 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=606,fd=17))

tcp LISTEN 0 4096 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=606,fd=19))

tcp LISTEN 0 4096 0.0.0.0:81 0.0.0.0:* users:(("docker-proxy",pid=4826,fd=8))

tcp LISTEN 0 4096 0.0.0.0:80 0.0.0.0:* users:(("docker-proxy",pid=4808,fd=8))

tcp LISTEN 0 4096 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=416468,fd=3),("systemd",pid=1,fd=118))

tcp LISTEN 0 4096 127.0.0.1:20241 0.0.0.0:* users:(("cloudflared",pid=1573,fd=10))

tcp LISTEN 0 4096 0.0.0.0:443 0.0.0.0:* users:(("docker-proxy",pid=4841,fd=8))

tcp LISTEN 0 4096 100.77.122.17%tailscale0:62991 0.0.0.0:* users:(("tailscaled",pid=1762,fd=33))

tcp LISTEN 0 4096 0.0.0.0:8081 0.0.0.0:* users:(("docker-proxy",pid=5969,fd=8))

tcp LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:* users:(("docker-proxy",pid=7565,fd=8))

tcp LISTEN 0 4096 0.0.0.0:8090 0.0.0.0:* users:(("docker-proxy",pid=8718,fd=8))

tcp LISTEN 0 4096 [fd7a:115c:a1e0::2b01:7af2]%tailscale0:45417 [::]:* users:(("tailscaled",pid=1762,fd=34))

tcp LISTEN 0 4096 [::]:81 [::]:* users:(("docker-proxy",pid=4832,fd=8))

tcp LISTEN 0 4096 [::]:80 [::]:* users:(("docker-proxy",pid=4818,fd=8))

tcp LISTEN 0 4096 [::]:22 [::]:* users:(("sshd",pid=416468,fd=4),("systemd",pid=1,fd=119))

tcp LISTEN 0 4096 [::]:443 [::]:* users:(("docker-proxy",pid=4849,fd=8))

tcp LISTEN 0 4096 [::]:8081 [::]:* users:(("docker-proxy",pid=5976,fd=8))

tcp LISTEN 0 4096 [::]:8080 [::]:* users:(("docker-proxy",pid=7571,fd=8))

tcp LISTEN 0 4096 [::]:8090 [::]:* users:(("docker-proxy",pid=8725,fd=8))



=== 6. HOMELAB-DOCTOR OUTPUT ===



╔══════════════════════════════════════════════════════════════════════╗

║ 🩺 HOMELAB DOCTOR — DIAGNOSTIK TERPADU (#1 s/d #48) ║

╚══════════════════════════════════════════════════════════════════════╝

Waktu: 2026-12-12 21:29:43 WIB | Host: evknz | Uptime: 0d 11h 15m



[1] HOST, DAYA, TERMAL & PENYIMPANAN

Suhu CPU / Load : 27.8°C | Load Avg: 0.34, 0.29, 0.24
Daya & Baterai : 95% (Charging) | AC: Tersambung
RAM & ZRAM : Terpakai 8.3% (Sisa 17669 MB) | Profil: balanced | ZRAM: 9.0x
HDD 500GB (`/`) : Terpakai 7.8% (Tersisa 271.1 GB) | SMART: PASSED | iowait: 3.85%


[2] JARINGAN, TAILSCALE VPN & CLOUDFLARE TUNNEL

Wi-Fi (`wlp3s0`) : SSID `Alitha 2` | Sinyal -67 dBm (61%) | Watchdog: online
Latensi & Jitter : Ping 28.68 ms | Jitter 0.72 ms | Loss 0.0%
IP & Tunnel : LAN `192.168.1.5` | Tailscale `100.77.122.17` | Publik `182.9.2.156`
Quick Tunnel URL : https://sport-cooked-vital-tuning.trycloudflare.com | SSL Certs: 0 aktif (0 <14h)


[3] LAYANAN SYSTEMD, DOCKER & RESOURCE GUARDRAILS

Unit Otomasi : 36/61 unit homelab-* aktif
Container Docker : 10 terdaftar (9 running)
Memori JVM Paper : Xmx `- MB` → Cgroup Limit `- MB` (Aligned)
Kernel FD & Zombie: FD Open 2752 (0.13%) | Proses Zombie: 0


[4] MINECRAFT (`TRPL Survival`), KEAMANAN & PEMULIHAN BENCANA

Status Minecraft : AKTIF (Awake) | World: 614.16 MB (Korupsi: 0)
Plugin Minecraft : 21 dipindai (6 update tersedia)
Audit Keamanan : Skor 100/100 | Fail2ban + UFW + Anti-DDoS Aktif
Kesiapan DR Drill : Skor 100/100 | SQLite Backup Valid: 4 DB


[5] KESIMPULAN DIAGNOSTIK

⚠️ Unit systemd tidak aktif: wings.service(failed)

⚠️ Container berhenti: f32b74ed-cbe2-49fc-8e19-d5f192bb846e(created)

Secara keseluruhan fondasi otomasi server evknz (Ubuntu 26.04.1 LTS, Kernel 7.0.0-48-generic) sudah sangat matang—suhu CPU dingin (27.8°C), ZRAM aktif (9.0x), SMART HDD bersih, Tailscale & Cloudflare Quick Tunnel berjalan, dan arsitektur fail-safe sudah lengkap.

Namun, hasil audit mengungkap 2 masalah kritis yang sedang terjadi saat ini serta 6 bug/celah konfigurasi di dalam skrip dan firewall.

1. Temuan Kritis (Perlu Tindakan Segera)
A. wings.service Gagal (failed) & Server Minecraft Mati Total
Kondisi Aktual:

wings.service berstatus loaded failed failed, sehingga port :8443 tidak aktif.

Container Velocity Proxy (f32b74ed-cbe2-49fc-8e19-d5f192bb846e) berhenti di status Created (port :25565 & :19132 mati).

Container PaperMC TRPL Survival (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) tidak ada di docker ps -a (port :25555 & :25575 mati).

Mengapa tidak pulih otomatis?

Jalan buntu di homelab-watchdog.sh: Pada kegagalan ke-1 dan ke-2, watchdog menjalankan systemctl restart wings; pada ke-3 menjalankan homelab-rollback.sh auto; namun pada kegagalan ke-4 dst., watchdog berhenti melakukan apa pun selama berkas /var/lib/homelab/failures/wings_port.count masih ada.

False-positive di homelab-doctor: homelab-doctor memeriksa .State.Paused milik container Velocity (f32b74ed...), bukan PaperMC (9c4f24b6...), dan tidak mengecek .State.Running == "true". Karena status Created memiliki Paused=false, homelab-doctor keliru melaporkan Status Minecraft: AKTIF (Awake).

B. efivarfs Terisi 95% (Sisa 10 KB) & Batas Cas Baterai 80–85% Belum Aktif
Kondisi Aktual:

Baterai BAT1 saat ini berada di 95% (Charging) dengan kesehatan fisik tersisa 65.4% (2.75 Ah dari desain 4.20 Ah). Pembatas pengisian 80%–85% di homelab-battery-guard.py belum aktif karena modul kernel acer-wmi-battery menunggu pendaftaran kunci MOK Secure Boot secara fisik.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 49 dari 151
FILE-INI          : part_049_dari_151.md
KATA-GLOBAL       : #193,173 s.d. #197,181 dari 650,101 kata
SHA256-ISI        : 43849f232e67
ID-KELUAR         : [BATAS-049]  --> cocokkan dengan ID-MASUK di awal part_050_dari_151.md
BERLANJUT-KE      : part_050_dari_151.md (dimulai di kata global #197,182)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... homelab-battery-guard.py belum aktif karena modul kernel acer-wmi-battery menunggu pendaftaran kunci MOK Secure Boot secara fisik."
AWAL-BAGIAN-BARU  : "Partisi UEFI NVRAM (/sys/firmware/efi/efivars) terisi 169K / 184K (95%, sisa hanya 10 KB). Risiko: Jika ..."
=============================================================== -->
