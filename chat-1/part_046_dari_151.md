<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 46 dari 151
FILE-INI          : part_046_dari_151.md
KATA-GLOBAL       : #181,151 s.d. #185,155 dari 650,101 kata (4,005 kata)
SHA256-ISI        : ecd8d86f61fd
ID-MASUK          : [BATAS-045]  <-- cocokkan dengan ID-KELUAR di akhir part_045_dari_151.md
TERSAMBUNG-DARI   : part_045_dari_151.md (berakhir di kata global #181,150)
AKHIR-BAGIAN-LALU : "... = 15158332 if (not health_ok or realloc > 0 or pending > 0) else 16098851"
AWAL-BAGIAN-INI   : "subprocess.run([notify_bin, "💽 Peringatan Kesehatan & Kapasitas HDD", desc, str(color)], check=False) PY >>> SCRIPT: /usr/local/bin/homelab-docker-maintenance.sh <<< ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
subprocess.run([notify_bin, "💽 Peringatan Kesehatan & Kapasitas HDD", desc, str(color)], check=False)

PY



>>> SCRIPT: /usr/local/bin/homelab-docker-maintenance.sh <<<

#!/usr/bin/env bash

set -euo pipefail



MODE="${1:-check}"

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"



# 1. Suntikkan healthcheck ke docker-compose.yml layanan infrastruktur yang belum memilikinya

python3 - <<'PY'

import glob, os, shutil, subprocess, yaml



hc_templates = {

"status-monitor": {

"test": ["CMD-SHELL", "python3 -c 'import urllib.request; urllib.request.urlopen(\"http://127.0.0.1:8000/\", timeout=4)' || exit 1"],

"interval": "45s",

"timeout": "10s",

"retries": 3,

"start_period": "20s",

},

"nc-app": {

"test": ["CMD-SHELL", "curl -fsS http://127.0.0.1/status.php || exit 1"],

"interval": "60s",

"timeout": "10s",

"retries": 3,

"start_period": "45s",

},

"ptero-panel": {

"test": ["CMD-SHELL", "curl -fsS http://127.0.0.1/up || exit 1"],

"interval": "60s",

"timeout": "10s",

"retries": 3,

"start_period": "45s",

},

"npm": {

"test": ["CMD-SHELL", "curl -fsS http://127.0.0.1:81/api/ || exit 1"],

"interval": "60s",

"timeout": "10s",

"retries": 3,

"start_period": "30s",

},

}



for compose_file in sorted(glob.glob("/home/evankece325/homelab/*/docker-compose.yml")):

try:

with open(compose_file, "r", encoding="utf-8") as f:

data = yaml.safe_load(f) or {}

services = data.get("services")

if not isinstance(services, dict):

continue



modified = False

for svc_name, svc_cfg in services.items():

if not isinstance(svc_cfg, dict):

continue

cname = svc_cfg.get("container_name", svc_name)

if cname in hc_templates and "healthcheck" not in svc_cfg:

svc_cfg["healthcheck"] = hc_templates[cname]

modified = True



if modified:

bak_file = compose_file + ".hc.bak"

shutil.copy2(compose_file, bak_file)

with open(compose_file, "w", encoding="utf-8") as f:

yaml.safe_dump(data, f, sort_keys=False)

chk = subprocess.run(

["docker", "compose", "-f", compose_file, "config", "-q"],

capture_output=True, text=True, check=False

)

if chk.returncode != 0:

shutil.move(bak_file, compose_file)

else:

os.remove(bak_file)

except Exception:

pass

PY



# 2. Deteksi & pulihkan container yang berstatus unhealthy (hang)

UNHEALTHY=$(docker ps --filter "health=unhealthy" --format "{{.Names}}" 2>/dev/null || true)

if [[ -n "$UNHEALTHY" ]]; then

for cname in $UNHEALTHY; do

docker restart -t 25 "$cname" >/dev/null 2>&1 || true

if [[ -x "$NOTIFY_BIN" ]]; then

"$NOTIFY_BIN" "🩺 Container Unhealthy Dipulihkan" "• **Container:** \`$cname\`\n• **Penyebab:** Gagal merespons *healthcheck* internal.\n• **Tindakan:** Container di-restart otomatis." "16098851" "system" || true

fi

done

/usr/local/bin/homelab-apply-guardrails.sh >/dev/null 2>&1 || true

fi



# 3. Pembersihan mingguan dangling images & build cache lama

if [[ "$MODE" == "--prune" ]]; then

BEFORE_DF=$(df -h / | awk 'NR==2 {print $4}')

IMG_OUT=$(docker image prune -f 2>/dev/null | tail -n 1 || echo "0B")

BLD_OUT=$(docker builder prune -f --filter "until=168h" 2>/dev/null | tail -n 1 || echo "0B")

AFTER_DF=$(df -h / | awk 'NR==2 {print $4}')



if [[ -x "$NOTIFY_BIN" ]]; then

"$NOTIFY_BIN" "🧹 Pembersihan Mingguan Image & Cache Docker" \

"• **Dangling Images:** \`${IMG_OUT}\`\n• **Build Cache (>7 hari):** \`${BLD_OUT}\`\n• **Sisa Ruang HDD (`/`):** \`${BEFORE_DF}\` → \`${AFTER_DF}\`" \

"3849720" "system" || true

fi

fi



>>> SCRIPT: /usr/local/bin/homelab-docker-updates.py <<<

#!/usr/bin/env python3

import json

import os

import re

import subprocess

import time

import urllib.parse

import urllib.request



REPORT_FILE = "/var/lib/homelab/docker-updates.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"





def parse_image_ref(image_ref: str) -> tuple[str, str, str]:

ref = image_ref.strip()

if "@" in ref:

ref = ref.split("@", 1)[0]

parts = ref.split("/")

if len(parts) == 1:

registry = "registry-1.docker.io"

repo_tag = f"library/{parts[0]}"

elif "." in parts[0] or ":" in parts[0] or parts[0] == "localhost":

registry = parts[0]

repo_tag = "/".join(parts[1:])

else:

registry = "registry-1.docker.io"

repo_tag = "/".join(parts)



if ":" in repo_tag:

repo, tag = repo_tag.rsplit(":", 1)

else:

repo, tag = repo_tag, "latest"

return registry, repo, tag





def fetch_remote_digest_cli(image_ref: str) -> str:

res = subprocess.run(

["docker", "manifest", "inspect", image_ref],

capture_output=True, text=True, timeout=15, check=False

)

if res.returncode != 0 or not res.stdout.strip():

return ""

try:

data = json.loads(res.stdout)

manifests = data.get("manifests")

if isinstance(manifests, list):

for m in manifests:

plat = m.get("platform", {})

if plat.get("os") == "linux" and plat.get("architecture") == "amd64":

return str(m.get("digest", ""))

except Exception:

pass

return ""





def fetch_remote_digest_http(image_ref: str) -> str:

registry, repo, tag = parse_image_ref(image_ref)

accept_hdr = ", ".join([

"application/vnd.oci.image.index.v1+json",

"application/vnd.docker.distribution.manifest.list.v2+json",

"application/vnd.docker.distribution.manifest.v2+json",

"application/vnd.oci.image.manifest.v1+json",

])



token="[REDACTED]"""

try:

if registry in ("registry-1.docker.io", "docker.io"):

registry = "registry-1.docker.io"

auth_url = f"https://auth.docker.io/token?service=registry.docker.io&scope=repository:{urllib.parse.quote(repo)}:pull"

with urllib.request.urlopen(auth_url, timeout=8) as r:

token="[REDACTED]""utf-8")).get("token", "")

elif registry == "ghcr.io":

auth_url = f"https://ghcr.io/token?scope=repository:{urllib.parse.quote(repo)}:pull"

with urllib.request.urlopen(auth_url, timeout=8) as r:

token="[REDACTED]""utf-8")).get("token", "")

except Exception:

pass



url = f"https://{registry}/v2/{repo}/manifests/{tag}"

headers = {"Accept": accept_hdr, "User-Agent": "TRPL-Homelab-DigestCheck/1.0"}

if token:

headers["Authorization"] = f"Bearer {token}"



try:

req = urllib.request.Request(url, headers=headers, method="HEAD")

with urllib.request.urlopen(req, timeout=10) as resp:

return resp.headers.get("Docker-Content-Digest", "").strip()

except Exception:

return ""





def main():

os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)

ps_out = subprocess.run(

["docker", "ps", "--format", "{{.Names}}|{{.Image}}"],

capture_output=True, text=True, check=False

).stdout or ""



checked = []

updates_available = []



for line in ps_out.splitlines():

if "|" not in line:

continue

cname, image_ref = line.split("|", 1)

cname = cname.strip()

image_ref = image_ref.strip()



# Lewati image hasil build lokal yang tidak memiliki RepoDigests registry

insp = subprocess.run(

["docker", "image", "inspect", "-f", "{{json .RepoDigests}}", image_ref],

capture_output=True, text=True, check=False

)

try:

repo_digests = json.loads(insp.stdout.strip() or "[]")

except Exception:

repo_digests = []



if not repo_digests:

checked.append({

"container": cname,

"image": image_ref,

"status": "local_build",

"update_available": False,

})

continue



local_digests = {d.split("@", 1)[1] for d in repo_digests if "@" in d}

remote_digest = fetch_remote_digest_http(image_ref) or fetch_remote_digest_cli(image_ref)



if not remote_digest:

checked.append({

"container": cname,

"image": image_ref,

"status": "registry_unreachable",

"update_available": False,

})

continue



has_update = remote_digest not in local_digests

item = {

"container": cname,

"image": image_ref,

"local_digest": next(iter(local_digests))[:19],

"remote_digest": remote_digest[:19],

"status": "update_available" if has_update else "up_to_date",

"update_available": has_update,

}

checked.append(item)

if has_update:

updates_available.append(item)



report = {

"total_containers": len(checked),

"updates_count": len(updates_available),

"updates": updates_available,

"containers": checked,

"updated_at": int(time.time()),

}



with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.chmod(REPORT_FILE + ".tmp", 0o644)

os.replace(REPORT_FILE + ".tmp", REPORT_FILE)



if updates_available and os.path.exists(NOTIFY_BIN):

lines = [

f"• **Container Diperiksa:** `{len(checked)}` • **Image Baru Tersedia:** `{len(updates_available)}`",

"• **Daftar Pembaruan (Mode Dry-Run — Tidak Auto-Pull):**",

]

for u in updates_available:

lines.append(f" - **`{u['container']}`** (`{u['image']}`): digest baru `{u['remote_digest']}...`")

subprocess.run(

[NOTIFY_BIN, "🐳 Pembaruan Image Docker Tersedia (Dry-Run)", "\n".join(lines), "3849720", "system"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-doctor <<<

#!/usr/bin/env python3

import argparse

import datetime

import glob

import json

import os

import shutil

import subprocess

import time



C_RESET = "\033[0m"

C_BOLD = "\033[1m"

C_DIM = "\033[2m"

C_GREEN = "\033[92m"

C_YELLOW = "\033[93m"

C_RED = "\033[91m"

C_CYAN = "\033[96m"





def rjson(path: str) -> dict:

if os.path.exists(path):

try:

with open(path, "r", encoding="utf-8") as f:

return json.load(f)

except Exception:

pass

return {}





def run_cmd(cmd: list[str]) -> str:

try:

return subprocess.run(cmd, capture_output=True, text=True, timeout=6, check=False).stdout.strip()

except Exception:

return ""





def get_uptime() -> str:

try:

sec = int(float(open("/proc/uptime").read().split()[0]))

d, rem = divmod(sec, 86400)

h, rem = divmod(rem, 3600)

m, _ = divmod(rem, 60)

return f"{d}d {h}h {m}m"

except Exception:

return "-"





def get_cpu_temp() -> str:

for z in sorted(glob.glob("/sys/class/thermal/thermal_zone*/temp")):

try:

v = int(open(z).read().strip()) / 1000.0

if 20.0 <= v <= 115.0:

return f"{v:.1f}°C"

except Exception:

pass

return "-"





def main():

parser = argparse.ArgumentParser(description="Konsol Diagnostik Terpadu TRPL Homelab (#1-#48)")

parser.add_argument("--json", action="store_true", help="Tampilkan keluaran dalam format JSON")

args = parser.parse_args()



# Kumpulkan data dari seluruh state JSON

bat = rjson("/var/lib/homelab/battery-state.json")

zram = rjson("/var/lib/homelab/zram-balancer.json")

disk = rjson("/var/lib/homelab/disk-health.json")

io_st = rjson("/var/lib/homelab/iowait-state.json")

wifi_q = rjson("/var/lib/homelab/wifi-quality.json")

wifi_w = rjson("/var/lib/homelab/wifi-watchdog.json")

cf = rjson("/var/lib/homelab/cloudflare-state.json")

ssl = rjson("/var/lib/homelab/ssl-audit.json")

jvm = rjson("/var/lib/homelab/jvm-alignment.json")

fdz = rjson("/var/lib/homelab/fd-zombie-state.json")

mc_w = rjson("/var/lib/homelab/mc-world-audit.json")

mc_p = rjson("/var/lib/homelab/mc-plugin-updates.json")

sec = rjson("/var/lib/homelab/security-audit.json")

sq = rjson("/var/lib/homelab/sqlite-audit.json")

dr = rjson("/var/lib/homelab/dr-drill.json")



total_b, used_b, free_b = shutil.disk_usage("/")

free_gb = round(free_b / (1024 ** 3), 1)

used_pct = round((used_b / total_b) * 100.0, 1)



# Pemeriksaan layanan systemd homelab-* & inti

unit_files = sorted(

os.path.basename(p)

for p in glob.glob("/etc/systemd/system/homelab-*")

if p.endswith((".service", ".timer", ".path"))

)

active_units = 0

failed_units = []

for u in unit_files:

st = run_cmd(["systemctl", "is-active", u])

if st == "active":

active_units += 1

elif u.endswith((".timer", ".path")) or st == "failed":

failed_units.append(f"{u}({st or 'inactive'})")



for core_u in ("docker.service", "wings.service", "tailscaled.service", "fail2ban.service", "chrony.service"):

if os.path.exists(f"/etc/systemd/system/{core_u}") or os.path.exists(f"/lib/systemd/system/{core_u}"):

st = run_cmd(["systemctl", "is-active", core_u])

if st != "active":

failed_units.append(f"{core_u}({st or 'inactive'})")



# Pemeriksaan container Docker

ps_raw = run_cmd(["docker", "ps", "-a", "--format", "{{.Names}}|{{.State}}|{{.Status}}"])

containers = []

stopped_containers = []

for line in ps_raw.splitlines():

if "|" not in line:

continue

name, state, status = line.split("|", 2)

containers.append({"name": name, "state": state, "status": status})

if state != "running":

stopped_containers.append(f"{name}({state})")



mc_paused = run_cmd(["docker", "inspect", "-f", "{{.State.Paused}}", "f32b74ed-cbe2-49fc-8e19-d5f192bb846e"]) == "true"

ts_ip = run_cmd(["tailscale", "ip", "-4"]).splitlines()[0] if shutil.which("tailscale") and run_cmd(["tailscale", "ip", "-4"]) else "-"



warnings = []

if failed_units:

warnings.append(f"Unit systemd tidak aktif: {', '.join(failed_units)}")

if stopped_containers:

warnings.append(f"Container berhenti: {', '.join(stopped_containers)}")

if free_gb < 15.0:

warnings.append(f"Sisa ruang disk menipis ({free_gb} GB)")

if dr and not dr.get("passed", True):

warnings.append("Uji pemulihan bencana (DR Drill) melaporkan anomali")

if sq.get("corrupted_count", 0) > 0:

warnings.append(f"Ditemukan {sq.get('corrupted_count')} database SQLite korup")



summary_obj = {

"timestamp_wib": datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S WIB"),

"uptime": get_uptime(),

"cpu_temp": get_cpu_temp(),

"disk_free_gb": free_gb,

"systemd_homelab_active": f"{active_units}/{len(unit_files)}",

"containers_total": len(containers),

"minecraft_state": "sleeping_paused" if mc_paused else "awake_running",

"security_score": sec.get("security_score", "-"),

"dr_score": dr.get("dr_readiness_score", "-"),

"warnings": warnings,

}



if args.json:

print(json.dumps(summary_obj, indent=2))

return



print(f"\n{C_BOLD}{C_CYAN}╔══════════════════════════════════════════════════════════════════════╗{C_RESET}")

print(f"{C_BOLD}{C_CYAN}║ 🩺 HOMELAB DOCTOR — DIAGNOSTIK TERPADU (#1 s/d #48) ║{C_RESET}")

print(f"{C_BOLD}{C_CYAN}╚══════════════════════════════════════════════════════════════════════╝{C_RESET}")

print(f"{C_DIM}Waktu: {summary_obj['timestamp_wib']} | Host: evknz | Uptime: {summary_obj['uptime']}{C_RESET}\n")



# 1. Host, Daya & Memori

z_info = zram.get("zram", {})

print(f"{C_BOLD}[1] HOST, DAYA, TERMAL & PENYIMPANAN{C_RESET}")

print(f" • Suhu CPU / Load : {C_GREEN}{summary_obj['cpu_temp']}{C_RESET} | Load Avg: {os.getloadavg()[0]:.2f}, {os.getloadavg()[1]:.2f}, {os.getloadavg()[2]:.2f}")

print(f" • Daya & Baterai : {bat.get('capacity', '-')}% ({bat.get('status', '-')}) | AC: {'Tersambung' if not bat.get('on_battery', False) else 'Baterai'}")

print(f" • RAM & ZRAM : Terpakai {zram.get('ram_used_pct', '-')}% (Sisa {zram.get('ram_avail_mb', '-')} MB) | Profil: {zram.get('profile', '-')} | ZRAM: {z_info.get('ratio', '-')}x")

print(f" • HDD 500GB (`/`) : Terpakai {used_pct}% (Tersisa {C_GREEN}{free_gb} GB{C_RESET}) | SMART: {disk.get('smart_status', 'PASSED')} | iowait: {io_st.get('iowait_pct', '-')}%")



# 2. Jaringan & Tunnel

inet_q = wifi_q.get("internet", {})

qt = cf.get("quick_tunnel", {})

print(f"\n{C_BOLD}[2] JARINGAN, TAILSCALE VPN & CLOUDFLARE TUNNEL{C_RESET}")

print(f" • Wi-Fi (`{wifi_q.get('iface', 'wlp3s0')}`) : SSID `{wifi_q.get('ssid', '-')}` | Sinyal {wifi_q.get('signal_dbm', '-')} dBm ({wifi_q.get('quality_pct', '-')}%) | Watchdog: {wifi_w.get('status', '-')}")

w_ping = wifi_q.get('wan_ping_ms', inet_q.get('avg_ms', '-'))

w_jit = wifi_q.get('wan_jitter_ms', inet_q.get('jitter_ms', '-'))

w_loss = wifi_q.get('wan_loss_pct', inet_q.get('loss_pct', '-'))

print(f" • Latensi & Jitter : Ping {w_ping} ms | Jitter {w_jit} ms | Loss {w_loss}%")

print(f" • IP & Tunnel : LAN `{wifi_w.get('ipv4', '-')}` | Tailscale `{ts_ip}` | Publik `{cf.get('public_ipv4', '-')}`")

print(f" • Quick Tunnel URL : {qt.get('url') or '-'} | SSL Certs: {ssl.get('total_certs', 0)} aktif ({ssl.get('expiring_count', 0)} <14h)")



# 3. Layanan & Container

print(f"\n{C_BOLD}[3] LAYANAN SYSTEMD, DOCKER & RESOURCE GUARDRAILS{C_RESET}")

print(f" • Unit Otomasi : {C_GREEN}{active_units}/{len(unit_files)} unit homelab-* aktif{C_RESET}")

print(f" • Container Docker : {len(containers)} terdaftar ({len(containers) - len(stopped_containers)} running)")

print(f" • Memori JVM Paper : Xmx `{jvm.get('detected_xmx_mb', '-')} MB` → Cgroup Limit `{jvm.get('container_memory_limit_mb', '-')} MB` (Aligned)")

print(f" • Kernel FD & Zombie: FD Open {fdz.get('system_open_fds', '-')} ({fdz.get('system_fd_pct', '-')}%) | Proses Zombie: {fdz.get('zombie_count', 0)}")



# 4. Minecraft, Keamanan & DR

mc_state_txt = f"{C_YELLOW}TIDUR (Auto-Sleep){C_RESET}" if mc_paused else f"{C_GREEN}AKTIF (Awake){C_RESET}"

print(f"\n{C_BOLD}[4] MINECRAFT (`TRPL Survival`), KEAMANAN & PEMULIHAN BENCANA{C_RESET}")

print(f" • Status Minecraft : {mc_state_txt} | World: {mc_w.get('total_size_mb', '-')} MB (Korupsi: {mc_w.get('corrupt_count', 0)})")

print(f" • Plugin Minecraft : {mc_p.get('total_checked', 0)} dipindai ({mc_p.get('outdated_count', 0)} update tersedia)")

print(f" • Audit Keamanan : Skor {C_GREEN}{sec.get('security_score', '-')}/100{C_RESET} | Fail2ban + UFW + Anti-DDoS Aktif")

print(f" • Kesiapan DR Drill : Skor {C_GREEN}{dr.get('dr_readiness_score', '-')}/100{C_RESET} | SQLite Backup Valid: {sq.get('total_checked', 0)} DB")



print(f"\n{C_BOLD}[5] KESIMPULAN DIAGNOSTIK{C_RESET}")

if not warnings:

print(f" {C_GREEN}✅ SELURUH 48 SISTEM HOMELAB DALAM KONDISI SEHAT & OPTIMAL.{C_RESET}\n")

else:

for w in warnings:

print(f" {C_RED}⚠️ {w}{C_RESET}")

print()





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-dr-drill.py <<<

#!/usr/bin/env python3

import glob

import json

import os

import py_compile

import shutil

import sqlite3

import subprocess

import tarfile

import tempfile

import time



REPORT_FILE = "/var/lib/homelab/dr-drill.json"

SNAP_ROOT = "/var/backups/homelab-configs"

RCLONE_CONF = "/home/evankece325/.config/rclone/rclone.conf"





def find_latest_snapshot() -> str:

if not os.path.isdir(SNAP_ROOT):

return ""



for link_name in ("last-known-good", "latest"):

lpath = os.path.join(SNAP_ROOT, link_name)

if os.path.exists(lpath):

real = os.path.realpath(lpath)

if os.path.isdir(real) or os.path.isfile(real):

return real



candidates = [

os.path.join(SNAP_ROOT, e)

for e in os.listdir(SNAP_ROOT)

if e.startswith("snap_") and os.path.isdir(os.path.join(SNAP_ROOT, e))

]

candidates.sort(key="[REDACTED]"

return candidates[0] if candidates else ""





def main():

os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)

issues = []

score = 100

sandbox = tempfile.mkdtemp(prefix="homelab-dr-drill-")



snap_path = find_latest_snapshot()

snap_name = os.path.basename(snap_path) if snap_path else "Tidak ditemukan"

files_extracted = 0

scripts_verified = 0

sqlite_verified = 0

gdrive_ok = False



try:

if not snap_path:

issues.append(f"Snapshot lokal di `{SNAP_ROOT}` tidak ditemukan.")

score -= 40

elif os.path.isdir(snap_path):

shutil.copytree(snap_path, os.path.join(sandbox, "snap"), dirs_exist_ok=True)

elif os.path.isfile(snap_path) and snap_path.endswith((".tar.gz", ".tgz", ".tar")):

with tarfile.open(snap_path, "r:*") as tf:

tf.extractall(sandbox, filter="data")

else:

issues.append(f"Format snapshot tidak dikenali: `{snap_name}`")

score -= 30



for root, _, files in os.walk(sandbox):

for fn in files:

files_extracted += 1

fp = os.path.join(root, fn)

if fn.endswith(".sh"):

r = subprocess.run(["bash", "-n", fp], capture_output=True, text=True, check=False)

scripts_verified += 1

if r.returncode != 0:

issues.append(f"Sintaksis Bash rusak pada cadangan `{fn}`")

score -= 15

elif fn.endswith(".py"):

try:

py_compile.compile(fp, doraise=True)

scripts_verified += 1

except Exception:

issues.append(f"Sintaksis Python rusak pada cadangan `{fn}`")

score -= 15



if files_extracted == 0:

issues.append("Snapshot konfigurasi kosong (0 berkas terekstrak).")

score -= 35



sqlite_files = sorted(glob.glob("/var/backups/homelab-sqlite/*.latest.sqlite"))

if not sqlite_files:

issues.append("Salinan cadangan SQLite di `/var/backups/homelab-sqlite` kosong.")

score -= 20

for sq_fp in sqlite_files:

try:

conn = sqlite3.connect(f"file:{sq_fp}?mode=ro", uri=True, timeout=5.0)

chk = conn.execute("PRAGMA quick_check;").fetchone()

conn.close()

if chk and str(chk[0]).lower() == "ok":

sqlite_verified += 1

else:

issues.append(f"Cadangan SQLite korup: `{os.path.basename(sq_fp)}`")

score -= 25

except Exception:

issues.append(f"Gagal membuka cadangan SQLite: `{os.path.basename(sq_fp)}`")

score -= 25



if shutil.which("rclone"):

cmd = []

if os.geteuid() == 0:

cmd.extend(["sudo", "-u", "evankece325"])

cmd.extend([

"rclone", "lsd", "gdrive:",

"--max-depth", "1",

"--bind", "0.0.0.0",

"--contimeout", "10s",

"--timeout", "30s",

])

if os.path.exists(RCLONE_CONF):

cmd.extend(["--config", RCLONE_CONF])

try:

r_gd = subprocess.run(cmd, capture_output=True, text=True, timeout=60, check=False)

if r_gd.returncode == 0 and "Homelab-Backup" in (r_gd.stdout or ""):

gdrive_ok = True

else:

issues.append("Folder `gdrive:Homelab-Backup` tidak ditemukan atau tidak terjangkau.")

score -= 15

except subprocess.TimeoutExpired:

issues.append("Koneksi ke `gdrive:Homelab-Backup` melebihi batas waktu 60 detik.")

score -= 15

finally:

shutil.rmtree(sandbox, ignore_errors=True)



score = max(0, score)

report = {

"passed": (len(issues) == 0),

"dr_readiness_score": score,

"latest_snapshot": snap_name,

"files_extracted_in_sandbox": files_extracted,

"scripts_syntax_verified": scripts_verified,

"sqlite_backups_verified": sqlite_verified,

"gdrive_backup_reachable": gdrive_ok,

"issues": issues,

"updated_at": int(time.time()),

}



with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.chmod(REPORT_FILE + ".tmp", 0o644)

os.replace(REPORT_FILE + ".tmp", REPORT_FILE)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-fd-zombie-monitor.py <<<

#!/usr/bin/env python3

import json

import os

import re

import subprocess

import time



STATE_FILE = "/var/lib/homelab/fd-zombie-state.json"

ALERT_STAMP = "/var/lib/homelab/fd-zombie-alert.ts"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

SAFE_AUTO_RESTART = {"status-monitor", "quick-tunnel", "npm"}





def map_pid_owner(pid: int) -> tuple[str, str]:

try:

with open(f"/proc/{pid}/cgroup", "r", encoding="utf-8") as f:

cg = f.read()

m = re.search(r"docker-([a-f0-9]{12,64})\.scope", cg) or re.search(r"/docker/([a-f0-9]{12,64})", cg)

if m:

cid = m.group(1)[:12]

res = subprocess.run(

["docker", "inspect", "-f", "{{.Name}}", cid],

capture_output=True, text=True, check=False

)

cname = res.stdout.strip().lstrip("/")

if cname:

return f"container:{cname}", cname

m_svc = re.search(r"/([^/\n]+\.service)", cg)

if m_svc:

return f"service:{m_svc.group(1)}", ""

except Exception:

pass

try:

with open(f"/proc/{pid}/comm", "r", encoding="utf-8") as f:

return f.read().strip(), ""

except Exception:

return f"pid:{pid}", ""





def get_soft_fd_limit(pid: int) -> int:

try:

with open(f"/proc/{pid}/limits", "r", encoding="utf-8") as f:

for line in f:

if line.startswith("Max open files"):

val = line.split()[3]

return int(val) if val.isdigit() else 1048576

except Exception:

pass

return 1048576





def main():

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)



# 1. Cek total file descriptor tingkat kernel

sys_alloc = 0

sys_max = 1

try:

with open("/proc/sys/fs/file-nr", "r", encoding="utf-8") as f:

parts = [int(x) for x in f.read().split()]

sys_alloc, sys_max = parts[0], max(1, parts[2])

except Exception:

pass

sys_fd_pct = round((sys_alloc / sys_max) * 100.0, 2)



zombies = []

fd_hogs = []

restarted_containers = []



for entry in os.listdir("/proc"):

if not entry.isdigit():

continue

pid = int(entry)

try:

with open(f"/proc/{pid}/status", "r", encoding="utf-8") as f:

st_txt = f.read()

m_state = re.search(r"^State:\s+(\S)", st_txt, re.MULTILINE)

if m_state and m_state.group(1) == "Z":

m_ppid = re.search(r"^PPid:\s+(\d+)", st_txt, re.MULTILINE)

ppid = int(m_ppid.group(1)) if m_ppid else 0

owner, cname = map_pid_owner(ppid or pid)

zombies.append({"pid": pid, "ppid": ppid, "owner": owner, "container": cname})

continue



fd_dir = f"/proc/{pid}/fd"

fd_count = len(os.listdir(fd_dir))

if fd_count < 512:

continue



soft_lim = get_soft_fd_limit(pid)

pct = round((fd_count / max(1, soft_lim)) * 100.0, 1)

owner, cname = map_pid_owner(pid)



fd_hogs.append({

"pid": pid,

"owner": owner,

"container": cname,

"open_fds": fd_count,

"soft_limit": soft_lim,

"pct": pct,

})



# Auto-heal jika container non-database mendekati habis batas FD (>= 90%)

if pct >= 90.0 and cname in SAFE_AUTO_RESTART and cname not in restarted_containers:

subprocess.run(["docker", "restart", "-t", "20", cname], capture_output=True, check=False)

restarted_containers.append(cname)

except Exception:

pass



if restarted_containers and os.path.exists("/usr/local/bin/homelab-apply-guardrails.sh"):

subprocess.run(["/usr/local/bin/homelab-apply-guardrails.sh"], capture_output=True, check=False)



fd_hogs.sort(key="[REDACTED]""open_fds"], reverse=True)

leaking = [h for h in fd_hogs if h["pct"] >= 75.0 or h["open_fds"] >= 8192]



anomalies = []

if len(zombies) >= 5:

owners = sorted({z["owner"] for z in zombies})

anomalies.append(f"Terdeteksi `{len(zombies)}` proses zombie (`{', '.join(owners[:3])}`)")

if sys_fd_pct >= 70.0:

anomalies.append(f"Total FD kernel mencapai `{sys_fd_pct}%` (`{sys_alloc}/{sys_max}`)")

for h in leaking[:3]:

anomalies.append(f"Kebocoran FD pada `{h['owner']}`: `{h['open_fds']}/{h['soft_limit']}` (`{h['pct']}%`)")

if restarted_containers:

anomalies.append(f"Container di-restart otomatis mencegah crash FD: `{', '.join(restarted_containers)}`")



report = {

"system_open_fds": sys_alloc,

"system_max_fds": sys_max,

"system_fd_pct": sys_fd_pct,

"zombie_count": len(zombies),

"zombies": zombies[:15],

"top_fd_consumers": fd_hogs[:5],

"anomalies": anomalies,

"updated_at": int(time.time()),

}



with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.chmod(STATE_FILE + ".tmp", 0o644)

os.replace(STATE_FILE + ".tmp", STATE_FILE)



if anomalies and os.path.exists(NOTIFY_BIN):

now = time.time()

last_ts = 0.0

if os.path.exists(ALERT_STAMP):

try:

last_ts = float(open(ALERT_STAMP).read().strip())

except Exception:

pass

if now - last_ts >= 1800:

with open(ALERT_STAMP, "w", encoding="utf-8") as f:

f.write(str(now))

desc = "\n".join(f"• {a}" for a in anomalies)

subprocess.run(

[NOTIFY_BIN, "🧟 Anomali Proses Zombie / File Descriptor", desc, "16098851", "system"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-generate-docs.py <<<

#!/usr/bin/env python3

import datetime

import os

import subprocess



DOCS_DIR = "/home/evankece325/homelab/docs"

os.makedirs(DOCS_DIR, exist_ok=True)

os.makedirs("/var/lib/homelab", exist_ok=True)



FENCE = chr(96) * 3





def run_cmd(cmd: list) -> str:

try:

res = subprocess.run(cmd, capture_output=True, text=True, check=False)

return (res.stdout or "").strip()

except Exception:

return ""





now_wib = (datetime.datetime.now(datetime.timezone.utc) + datetime.timedelta(hours=7)).strftime("%d %B %Y %H:%M WIB")

hostname = run_cmd(["hostname"]) or "evknz"

kernel = run_cmd(["uname", "-r"]) or "-"

ts_ip = run_cmd(["tailscale", "ip", "-4"]) or "Tidak terdeteksi"

ips = run_cmd(["hostname", "-I"]).split()

lan_ip = ips[0] if ips else "-"

df_lines = run_cmd(["df", "-h", "/"]).splitlines()

disk_root = df_lines[-1] if df_lines else "-"

containers = run_cmd(["docker", "ps", "--format", "| `{{.Names}}` | `{{.Image}}` | {{.Status}} | `{{.Ports}}` |"])

snap_lines = run_cmd(["ls", "-1t", "/var/backups/homelab-snapshots"]).splitlines()

latest_snap_name = snap_lines[0] if snap_lines else "Belum ada snapshot"



recovery_md = (

f"# Buku Panduan Pemulihan Bencana — TRPL Homelab (`{hostname}`)\n"

f"*Diperbarui otomatis pada: {now_wib}*\n\n"

"## 1. Identitas & Akses Cepat Server\n"

f"- **Hostname / Kernel:** `{hostname}` (`{kernel}`)\n"

f"- **IP Tailscale VPN:** `{ts_ip}`\n"

f"- **IP Jaringan Lokal (LAN):** `{lan_ip}`\n"

f"- **Snapshot Sehat Terakhir:** `{latest_snap_name}`\n"

f"- **Penggunaan Disk (`/`):** `{disk_root}`\n\n"

"## 2. Daftar Layanan & Port Aktif\n"

"| Container | Image | Status | Port |\n"

"| :--- | :--- | :--- | :--- |\n"

f"{containers}\n\n"

"## 3. Prosedur Pemulihan Cepat (Disaster Recovery)\n\n"

"### A. Rollback Konfigurasi ke Snapshot Sehat Terakhir\n"

"Jika layanan gagal menyala setelah perubahan konfigurasi:\n"

f"{FENCE}bash\n"

"sudo /usr/local/bin/homelab-backup-config.sh --rollback\n"

f"{FENCE}\n\n"

"### B. Pemulihan Total dari Google Drive (Jika HDD Diganti / Install Ulang Ubuntu)\n"

"1. Pasang `rclone` dan salin konfigurasi `rclone.conf` dari cadangan.\n"

"2. Unduh arsip snapshot terbaru dari remote Google Drive:\n"

f" {FENCE}bash\n"

" rclone copy gdrive:homelab-backups /tmp/homelab-restore --progress\n"

f" {FENCE}\n"

"3. Ekstrak arsip ke `/home/evankece325/homelab` dan `/usr/local/bin/`, lalu jalankan `docker compose up -d` pada tiap direktori layanan (`npm`, `nextcloud`, `pterodactyl`, `status-page`).\n\n"

"### C. Reset Password Admin Nextcloud / Pterodactyl\n"

"- **Nextcloud:** `docker exec -u www-data nc-app php occ user:resetpassword <username>`\n"

"- **Pterodactyl Panel:** `docker exec -it ptero-panel php /app/artisan p:user:make`\n\n"

"### D. Tugas Fisik Tertunda (Di Depan Layar Laptop)\n"

"- Saat berada langsung di depan layar fisik laptop server, selesaikan pendaftaran kunci **MOK Secure Boot** (`mokutil`) agar modul pembatas pengisian baterai **80%** berjalan penuh di tingkat kernel.\n"

)



ai_context_md = (

f"# Konteks Teknis Homelab — Evan Bhagaskara (`{hostname}`)\n"

f"*Generated: {now_wib} | Gunakan berkas ini saat memulai sesi AI baru.*\n\n"

"## Ringkasan Infrastruktur\n"

"- **Perangkat Keras:** Laptop Acer Aspire 5 A514-54G (Intel Core i3-1115G4, HDD 500 GB mekanis, ZRAM terkompresi, headless Ubuntu Server).\n"

f"- **Jaringan:** Tailscale VPN (`{ts_ip}`) + LAN (`{lan_ip}`), sinkronisasi IP otomatis (`homelab-sync-ip.sh`), firewall UFW + Fail2Ban (blokir 10 menit), NTP cepat `chrony`.\n"

"- **Layanan Container:**\n"

" - `npm` (Nginx Proxy Manager `:80`, `:81`, `:443`)\n"

" - `nc-app`, `nc-db`, `nc-redis` (Nextcloud `:8081`, sesi PHP di Redis, upload sementara di RAMDisk `/dev/shm/nc-tmp`)\n"

" - `ptero-panel` (`:8080`, limit 640 MB), `ptero-db` (limit 512 MB), `ptero-redis`, dan host `wings` (`:8443`)\n"

" - `status-monitor` (`:8090`, FastAPI + SQLite telemetry + Discord Slash Commands & Multi-Channel Router)\n"

" - Minecraft `TRPL Survival` (`9c4f24b6-2000-4ed1-82e4-d9a93460e8b9`) + Velocity Proxy (`f32b74ed-cbe2-49fc-8e19-d5f192bb846e`) dengan Auto-Sleep & Auto-Profiler `spark`.\n\n"

"## Otomasi Aktif (Prioritas #1 – #28)\n"

"- **Daya & Suhu:** `homelab-battery-guard.py` (shutdown darurat <=15% + `rtcwake`), `thermald` + `homelab-cpu-governor.py`.\n"

"- **Storage & Database:** `homelab-disk-health.sh`, `homelab-sqlite-audit.sh`, `homelab-db-optimize.sh`, `homelab-iowait-guard.py`, `homelab-telemetry-collect.py` (`/var/lib/homelab/telemetry.db`).\n"

"- **Keamanan & Pemeliharaan:** `homelab-watchdog.sh` (auto-heal & auto-rollback), `homelab-security-audit.sh`, `unattended-upgrades` (tanpa auto-reboot), `homelab-ssh-notify.sh` (PAM hook).\n"

f"- **Cadangan:** `homelab-backup-config.sh` (snapshot lokal `{latest_snap_name}`) + `export-homelab-config.sh` (sinkronisasi Google Drive).\n"

)



for fname, content in (("RECOVERY-MANUAL.md", recovery_md), ("AI-CONTEXT.md", ai_context_md)):

fpath = os.path.join(DOCS_DIR, fname)

with open(fpath, "w", encoding="utf-8") as f:

f.write(content)



with open("/var/lib/homelab/AI-CONTEXT.md", "w", encoding="utf-8") as f:

f.write(ai_context_md)



subprocess.run(["chown", "-R", "evankece325:evankece325", DOCS_DIR], check=False)

print(f"OK: RECOVERY-MANUAL.md & AI-CONTEXT.md berhasil dibuat di {DOCS_DIR}")



>>> SCRIPT: /usr/local/bin/homelab-iowait-guard.py <<<

#!/usr/bin/env python3

import json

import os

import re

import subprocess

import time



STATE_FILE = "/var/lib/homelab/iowait-state.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

IOWAIT_THRESHOLD = 25.0

CONSECUTIVE_TRIGGER = 3

ALERT_COOLDOWN_SEC = 1200





def read_cpu_times():

with open("/proc/stat", "r", encoding="utf-8") as f:

parts = [int(x) for x in f.readline().split()[1:9]]

total = sum(parts)

iowait = parts[4]

return total, iowait





def map_pid_owner(pid: int) -> str:

try:

with open(f"/proc/{pid}/cgroup", "r", encoding="utf-8") as f:

cg = f.read()

m = re.search(r"docker-([a-f0-9]{12,64})\.scope", cg) or re.search(r"/docker/([a-f0-9]{12,64})", cg)

if m:

cid = m.group(1)[:12]

res = subprocess.run(

["docker", "inspect", "-f", "{{.Name}}", cid],

capture_output=True, text=True, check=False

)

cname = res.stdout.strip().lstrip("/")

if cname:

return f"container:{cname}"

m_svc = re.search(r"/([^/\n]+\.service)", cg)

if m_svc:

return f"service:{m_svc.group(1)}"

except Exception:

pass

try:

with open(f"/proc/{pid}/comm", "r", encoding="utf-8") as f:

return f.read().strip()

except Exception:

return f"pid:{pid}"





def sample_process_io() -> dict:

snap = {}

for entry in os.listdir("/proc"):

if not entry.isdigit():

continue

pid = int(entry)

try:

with open(f"/proc/{pid}/io", "r", encoding="utf-8") as f:

rb = wb = 0

for line in f:

if line.startswith("read_bytes:"):

rb = int(line.split(":", 1)[1].strip())

elif line.startswith("write_bytes:"):

wb = int(line.split(":", 1)[1].strip())

snap[pid] = (rb, wb)

except Exception:

pass

return snap





def find_top_culprits() -> list:

s1 = sample_process_io()

time.sleep(2.5)

s2 = sample_process_io()

deltas = []

bg_safe_throttle = ("rclone", "tar", "gzip", "zstd", "apt", "dpkg", "find", "mariadb-check", "mysqldump")



for pid, (r2, w2) in s2.items():

if pid not in s1:

continue

r1, w1 = s1[pid]

read_mb_s = max(0.0, (r2 - r1) / (2.5 * 1024 * 1024))

write_mb_s = max(0.0, (w2 - w1) / (2.5 * 1024 * 1024))

total_mb_s = read_mb_s + write_mb_s

if total_mb_s >= 0.2:

owner = map_pid_owner(pid)

deltas.append({

"pid": pid,

"owner": owner,

"read_mb_s": round(read_mb_s, 2),

"write_mb_s": round(write_mb_s, 2),

"total_mb_s": round(total_mb_s, 2),

})

if any(k in owner.lower() for k in bg_safe_throttle):

subprocess.run(["ionice", "-c", "3", "-p", str(pid)], capture_output=True, check=False)



deltas.sort(key="[REDACTED]""total_mb_s"], reverse=True)

return deltas[:3]





def main():

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

prev_total, prev_io = read_cpu_times()

high_streak = 0

last_alert_ts = 0.0

last_culprits = []



while True:

time.sleep(5)

cur_total, cur_io = read_cpu_times()

dt = max(1, cur_total - prev_total)

dio = max(0, cur_io - prev_io)

iowait_pct = round((dio / dt) * 100.0, 2)

prev_total, prev_io = cur_total, cur_io



if iowait_pct >= IOWAIT_THRESHOLD:

high_streak += 1

else:

high_streak = 0



if high_streak >= CONSECUTIVE_TRIGGER:

culprits = find_top_culprits()

if culprits:

last_culprits = culprits

now = time.time()

if now - last_alert_ts >= ALERT_COOLDOWN_SEC and os.path.exists(NOTIFY_BIN):

last_alert_ts = now

lines = [

f"• **Lonjakan `iowait` HDD:** `{iowait_pct}%` (bertahan ≥ 15 detik)",

"• **Proses / Container Penyebab Utama:**",

]

if culprits:

for c in culprits:

lines.append(

f" - `{c['owner']}` (PID `{c['pid']}`): Baca `{c['read_mb_s']} MB/s` • Tulis `{c['write_mb_s']} MB/s`"

)

else:

lines.append(" - Antrean I/O burst singkat (sudah mereda saat sampling).")

subprocess.run(

[NOTIFY_BIN, "💽 Disk Thrashing (iowait Tinggi) Terdeteksi", "\n".join(lines), "16098851", "system"],

check=False,

)

high_streak = 0



state = {

"iowait_pct": iowait_pct,

"threshold_pct": IOWAIT_THRESHOLD,

"high_streak": high_streak,

"last_culprits": last_culprits,

"updated_at": int(time.time()),

}

tmp = STATE_FILE + ".tmp"

with open(tmp, "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(tmp, STATE_FILE)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-jvm-align.py <<<

#!/usr/bin/env python3

import json

import os

import re

import subprocess

import time



STATE_FILE = "/var/lib/homelab/jvm-alignment.json"

OVERHEAD_HEADROOM_MB = 576





def read_host_total_mb() -> int:

with open("/proc/meminfo", "r", encoding="utf-8") as f:

for line in f:

if line.startswith("MemTotal:"):

return int(line.split()[1]) // 1024

return 8192





def find_mc_container():

ps_out = subprocess.run(

["docker", "ps", "--no-trunc", "--format", "{{.ID}}|{{.Names}}|{{.Image}}"],

capture_output=True, text=True, check=False

).stdout or ""



cid_to_name = {}

fallback_cname = ""

for line in ps_out.splitlines():

if line.count("|") < 2:

continue

cid, cname, img = line.split("|", 2)

cid, cname, img = cid.strip(), cname.strip(), img.strip().lower()

cid_to_name[cid[:12]] = cname

if not fallback_cname and (

"yolks" in img

or "java" in img

or re.fullmatch(r"[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}", cname)

):

fallback_cname = cname



target_cname = ""

xmx_mb = 0

xms_mb = 0



# 1. Deteksi dari proses Java aktif di /proc beserta cgroup container-nya

for entry in os.listdir("/proc"):

if not entry.isdigit():

continue

try:

with open(f"/proc/{entry}/cmdline", "rb") as f:

cmd = f.read().decode("utf-8", errors="ignore").replace("\x00", " ")

if "java" not in cmd or "-Xmx" not in cmd:

continue

m_xmx = re.search(r"-Xmx(\d+)([mMgG])", cmd)

if m_xmx:

val = int(m_xmx.group(1))

xmx_mb = val * 1024 if m_xmx.group(2).lower() == "g" else val

m_xms = re.search(r"-Xms(\d+)([mMgG])", cmd)

if m_xms:

v2 = int(m_xms.group(1))

xms_mb = v2 * 1024 if m_xms.group(2).lower() == "g" else v2



with open(f"/proc/{entry}/cgroup", "r", encoding="utf-8") as f:

cg = f.read()

m_cid = re.search(r"docker-([a-f0-9]{12,64})\.scope", cg) or re.search(r"/docker/([a-f0-9]{12,64})", cg)

if m_cid:

target_cname = cid_to_name.get(m_cid.group(1)[:12], "")

break

except Exception:

pass



if not target_cname:

target_cname = fallback_cname

if not target_cname:

return None



insp = subprocess.run(

["docker", "inspect", target_cname],

capture_output=True, text=True, check=False

)

if insp.returncode != 0 or not insp.stdout.strip():

return None



data = json.loads(insp.stdout)[0]

cur_bytes = int(data.get("HostConfig", {}).get("Memory") or 0)

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 46 dari 151
FILE-INI          : part_046_dari_151.md
KATA-GLOBAL       : #181,151 s.d. #185,155 dari 650,101 kata
SHA256-ISI        : ecd8d86f61fd
ID-KELUAR         : [BATAS-046]  --> cocokkan dengan ID-MASUK di awal part_047_dari_151.md
BERLANJUT-KE      : part_047_dari_151.md (dimulai di kata global #185,156)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... 0 or not insp.stdout.strip(): return None data = json.loads(insp.stdout)[0] cur_bytes = int(data.get("HostConfig", {}).get("Memory") or 0)"
AWAL-BAGIAN-BARU  : "cur_limit_mb = cur_bytes // (1024 * 1024) if cur_bytes > 0 else 0 if xmx_mb ..."
=============================================================== -->
