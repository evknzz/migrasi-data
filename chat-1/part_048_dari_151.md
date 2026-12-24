<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 48 dari 151
FILE-INI          : part_048_dari_151.md
KATA-GLOBAL       : #189,159 s.d. #193,172 dari 650,101 kata (4,014 kata)
SHA256-ISI        : cd6c51f6e750
ID-MASUK          : [BATAS-047]  <-- cocokkan dengan ID-KELUAR di akhir part_047_dari_151.md
TERSAMBUNG-DARI   : part_047_dari_151.md (berakhir di kata global #189,158)
AKHIR-BAGIAN-LALU : "... += repair_mismatched_tree(mpath, 33, 33, max_depth=4) # Pastikan izin direktori state & rahasia konfigurasi selalu ketat"
AWAL-BAGIAN-INI   : "os.chmod("/var/lib/homelab", 0o755) if os.path.isdir("/etc/homelab"): os.chmod("/etc/homelab", 0o750) for fn in os.listdir("/etc/homelab"): fp = os.path.join("/etc/homelab", fn) if ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
os.chmod("/var/lib/homelab", 0o755)

if os.path.isdir("/etc/homelab"):

os.chmod("/etc/homelab", 0o750)

for fn in os.listdir("/etc/homelab"):

fp = os.path.join("/etc/homelab", fn)

if os.path.isfile(fp):

os.chmod(fp, 0o640)



total_fixed = ptero_fixed + nc_fixed

report = {

"pterodactyl_uid_gid": f"{p_uid}:{p_gid}",

"pterodactyl_fixed_count": ptero_fixed,

"nextcloud_mounts_checked": len(nc_mounts),

"nextcloud_fixed_count": nc_fixed,

"total_fixed": total_fixed,

"updated_at": int(time.time()),

}



with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.chmod(REPORT_FILE + ".tmp", 0o644)

os.replace(REPORT_FILE + ".tmp", REPORT_FILE)



if total_fixed > 0 and os.path.exists(NOTIFY_BIN):

desc = (

f"• **Volume Pterodactyl (`{p_uid}:{p_gid}`):** `{ptero_fixed}` item diperbaiki\n"

f"• **Volume Nextcloud (`33:33`):** `{nc_fixed}` item diperbaiki\n"

f"• **Status:** Kepemilikan direktori kembali selaras tanpa galat izin tulis."

)

subprocess.run(

[NOTIFY_BIN, "🔐 Audit & Perbaikan Izin Volume Docker", desc, "3849720", "system"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-pre-update-snapshot.sh <<<

#!/usr/bin/env bash

set -euo pipefail



REASON="${1:-manual}"

BACKUP_DIR="/var/backups/homelab-pre-update"

LOCK_FILE="/var/run/homelab-pre-update.lock"

mkdir -p "$BACKUP_DIR"



# Cegah duplikasi snapshot dalam rentang 15 menit (900 detik) untuk pemicu otomatis apt

if [[ "$REASON" == "apt-pre-invoke" && -f "$LOCK_FILE" ]]; then

LAST_TS=$(stat -c %Y "$LOCK_FILE" 2>/dev/null || echo 0)

NOW_TS=$(date +%s)

if (( NOW_TS - LAST_TS < 900 )); then

exit 0

fi

fi

touch "$LOCK_FILE"



TS=$(date '+%Y%m%d_%H%M%S')

SAFE_REASON=$(echo "$REASON" | tr -cd 'A-Za-z0-9_-')

ARCHIVE="${BACKUP_DIR}/pre_${SAFE_REASON}_${TS}.tar.gz"



tar -czf "$ARCHIVE" \

--ignore-failed-read \

--exclude='/home/evankece325/homelab/nextcloud/data' \

--exclude='*.sqlite*' \

--exclude='*.db' \

/etc/systemd/system/homelab-* \

/etc/homelab \

/etc/fail2ban/jail.local \

/etc/chrony/conf.d \

/usr/local/bin/homelab-* \

/usr/local/bin/export-homelab-config.sh \

/home/evankece325/homelab/*/docker-compose.yml \

/home/evankece325/homelab/*/.env 2>/dev/null || true



chmod 0600 "$ARCHIVE"



# Simpan maksimal 8 arsip pra-update terakhir agar hemat ruang HDD

ls -1t "${BACKUP_DIR}"/pre_*.tar.gz 2>/dev/null | tail -n +9 | xargs -r rm -f



>>> SCRIPT: /usr/local/bin/homelab-rollback.sh <<<

#!/usr/bin/env bash

set -euo pipefail



BACKUP_ROOT="/var/backups/homelab-configs"

LOG_FILE="/var/log/homelab-watchdog.log"

MODE="${1:-auto}"



log() {

echo "[$(date '+%Y-%m-%d %H:%M:%S')] [ROLLBACK] $*" | tee -a "$LOG_FILE"

}



if [[ "$MODE" == "list" ]]; then

ls -1dt "$BACKUP_ROOT"/snap_* 2>/dev/null | xargs -r -n1 basename || echo "Belum ada snapshot."

exit 0

fi



TARGET=""

if [[ "$MODE" == "auto" || "$MODE" == "good" ]]; then

[[ -d "$BACKUP_ROOT/last-known-good" ]] && TARGET=$(readlink -f "$BACKUP_ROOT/last-known-good")

elif [[ "$MODE" == "latest" ]]; then

[[ -d "$BACKUP_ROOT/latest" ]] && TARGET=$(readlink -f "$BACKUP_ROOT/latest")

elif [[ -d "$BACKUP_ROOT/$MODE" ]]; then

TARGET="$BACKUP_ROOT/$MODE"

elif [[ -d "$MODE" ]]; then

TARGET="$MODE"

fi



if [[ -z "$TARGET" || ! -d "$TARGET" ]]; then

log "Snapshot rollback tidak ditemukan untuk target '$MODE'."

exit 1

fi



log "Memulihkan konfigurasi dari snapshot: $(basename "$TARGET")"

cp -a "$TARGET"/. /

chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 2>/dev/null || true



systemctl restart wings || true

docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true

sleep 3

docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e >/dev/null 2>&1 || true

docker compose -f /home/evankece325/homelab/status-page/docker-compose.yml up -d --build >/dev/null 2>&1 || true



if [[ -x /usr/local/bin/homelab-discord-notify.sh ]]; then

/usr/local/bin/homelab-discord-notify.sh \

"⏪ Sistem Rollback Dijalankan" \

"Konfigurasi homelab dipulihkan ke snapshot **$(basename "$TARGET")** dan seluruh layanan telah dimulai ulang." \

"16098851" || true

fi

log "Rollback selesai."



>>> SCRIPT: /usr/local/bin/homelab-security-audit.sh <<<

#!/usr/bin/env bash

set -euo pipefail



REPORT_FILE="/var/lib/homelab/security-audit.json"

BASELINE_FILE="/var/lib/homelab/security-baseline.json"

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

mkdir -p /var/lib/homelab



UFW_OUT=$(ufw status verbose 2>/dev/null || echo "inactive")

SS_OUT=$(ss -tuln 2>/dev/null || true)

DOCKER_PS=$(docker ps --format '{{.Names}}|{{.Image}}|{{.Ports}}' 2>/dev/null || true)



UFW_OUT="$UFW_OUT" SS_OUT="$SS_OUT" DOCKER_PS="$DOCKER_PS" \

REPORT_FILE="$REPORT_FILE" BASELINE_FILE="$BASELINE_FILE" NOTIFY_BIN="$NOTIFY_BIN" python3 - <<'PY'

import glob, hashlib, json, os, re, stat, subprocess, time



ufw_out = os.environ.get("UFW_OUT", "")

ss_out = os.environ.get("SS_OUT", "")

docker_ps = os.environ.get("DOCKER_PS", "")

report_file = os.environ["REPORT_FILE"]

baseline_file = os.environ["BASELINE_FILE"]

notify_bin = os.environ["NOTIFY_BIN"]



score = 100

findings = []



# 1. Cek UFW Firewall

if "Status: active" not in ufw_out:

score -= 25

findings.append("Firewall UFW tidak aktif!")

elif "deny (incoming)" not in ufw_out:

score -= 10

findings.append("Kebijakan default incoming UFW bukan deny.")



# 2. Cek Port Terbuka pada 0.0.0.0 / ::

allowed_ports = {22, 68, 68, 53, 80, 81, 443, 2022, 5353, 8080, 8081, 8090, 8443, 19132, 25565}

unexpected_ports = set()

for line in ss_out.splitlines():

parts = line.split()

if len(parts) < 5:

continue

local_addr = parts[4]

if local_addr.startswith(("127.", "[::1]", "172.")):

continue

m = re.search(r':(\d+)$', local_addr)

if m:

p = int(m.group(1))

if p not in allowed_ports and p < 32768:

unexpected_ports.add(p)



if unexpected_ports:

score -= min(20, 5 * len(unexpected_ports))

findings.append(f"Port publik tidak terdaftar terbuka: `{sorted(unexpected_ports)}`")



# 3. Cek Izin Berkas Sensitif (World-Readable / World-Writable)

sensitive_files = [

"/etc/homelab/discord-channels.conf",

"/etc/pterodactyl/config.yml",

] + glob.glob("/home/evankece325/homelab/**/.env", recursive=True)



loose_files = []

for fp in sensitive_files:

if os.path.isfile(fp):

st = os.stat(fp)

mode = stat.S_IMODE(st.st_mode)

if mode & (stat.S_IWOTH | stat.S_IROTH):

# Amankan izin berkas .env & conf secara otomatis

if fp.endswith((".env", ".conf")):

os.chmod(fp, 0o644)

loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")



if loose_files:

score -= min(15, 5 * len(loose_files))

findings.append(f"Izin berkas sensitif terlalu terbuka (diperketat): `{', '.join(loose_files)}`")



# 4. Cek Container Privileged

priv_containers = []

for line in docker_ps.splitlines():

if not line.strip():

continue

cname = line.split("|", 1)[0]

res = subprocess.run(

["docker", "inspect", "-f", "{{.HostConfig.Privileged}}", cname],

capture_output=True, text=True, check=False

)

if res.stdout.strip() == "true":

priv_containers.append(cname)



if priv_containers:

score -= 10

findings.append(f"Container berjalan mode privileged: `{', '.join(priv_containers)}`")



# 5. Deteksi Drift Konfigurasi Inti (SHA-256)

watched_files = [

"/etc/ssh/sshd_config",

"/etc/pterodactyl/config.yml",

"/etc/ufw/user.rules",

"/etc/fail2ban/jail.local",

] + sorted(glob.glob("/home/evankece325/homelab/*/docker-compose.yml"))



current_hashes = {}

for wf in watched_files:

if os.path.isfile(wf):

try:

with open(wf, "rb") as f:

current_hashes[wf] = hashlib.sha256(f.read()).hexdigest()[:16]

except Exception:

pass



prev_hashes = {}

if os.path.exists(baseline_file):

try:

with open(baseline_file, "r", encoding="utf-8") as f:

prev_hashes = json.load(f)

except Exception:

pass



changed_files = []

if prev_hashes:

for wf, h in current_hashes.items():

if wf in prev_hashes and prev_hashes[wf] != h:

changed_files.append(wf)



with open(baseline_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(current_hashes, f, indent=2)

os.replace(baseline_file + ".tmp", baseline_file)



score = max(0, score)

report = {

"security_score": score,

"findings": findings,

"config_drift": changed_files,

"updated_at": int(time.time()),

}



with open(report_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.replace(report_file + ".tmp", report_file)



if os.path.exists(notify_bin):

badge = "🟢" if score >= 90 else ("🟡" if score >= 75 else "🔴")

lines = [f"• **Skor Keamanan Sistem:** {badge} **`{score}/100`**"]

if findings:

lines.extend(f"• ⚠️ {item}" for item in findings)

else:

lines.append("• ✅ Firewall UFW, izin berkas sensitif, dan aturan port dalam kondisi aman.")

if changed_files:

lines.append(f"• 📝 **Perubahan Konfigurasi Terdeteksi:** `{', '.join(os.path.basename(x) for x in changed_files)}`")

color = 1096065 if score >= 90 else (16098851 if score >= 75 else 15158332)

subprocess.run([notify_bin, "🛡️ Audit Keamanan & Konfigurasi Mingguan", "\n".join(lines), str(color), "security"], check=False)

PY



>>> SCRIPT: /usr/local/bin/homelab-security-report.sh <<<

#!/usr/bin/env bash

set -euo pipefail



NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

LOG_FILE="/var/log/unattended-upgrades/unattended-upgrades.log"

STATE_FILE="/var/lib/homelab/last-sec-report.hash"

mkdir -p /var/lib/homelab



TODAY=$(date '+%Y-%m-%d')

YESTERDAY=$(date -d 'yesterday' '+%Y-%m-%d' 2>/dev/null || date '+%Y-%m-%d')



PATCHED=""

if [[ -f "$LOG_FILE" ]]; then

PATCHED=$(grep -E "^(${TODAY}|${YESTERDAY}).*Packages that will be upgraded:" "$LOG_FILE" | tail -n 3 | sed 's/.*Packages that will be upgraded: //' || true)

fi



REBOOT_REQ="Tidak"

REBOOT_PKGS=""

if [[ -f /var/run/reboot-required ]]; then

REBOOT_REQ="Ya (Menunggu jadwal reboot manual)"

if [[ -f /var/run/reboot-required.pkgs ]]; then

REBOOT_PKGS=$(tr '\n' ' ' < /var/run/reboot-required.pkgs | xargs)

fi

fi



SIG=$(printf "%s|%s|%s" "$PATCHED" "$REBOOT_REQ" "$REBOOT_PKGS" | sha256sum | awk '{print $1}')

OLD_SIG=$(cat "$STATE_FILE" 2>/dev/null || true)



if [[ "$SIG" != "$OLD_SIG" && ( -n "$PATCHED" || "$REBOOT_REQ" != "Tidak" ) ]]; then

echo "$SIG" > "$STATE_FILE"

if [[ -x "$NOTIFY_BIN" ]]; then

MSG="• **Paket Keamanan Ditambal:** \`${PATCHED:-Tidak ada paket baru}\`\n• **Perlu Reboot Manual:** \`${REBOOT_REQ}\`"

[[ -n "$REBOOT_PKGS" ]] && MSG="${MSG}\n• **Pemicu Reboot:** \`${REBOOT_PKGS}\`"

"$NOTIFY_BIN" "🔐 Laporan Tambalan Keamanan Ubuntu" "$MSG" "3849720" || true

fi

fi



>>> SCRIPT: /usr/local/bin/homelab-set-rtcwake.sh <<<

#!/usr/bin/env bash

set -euo pipefail



POLICY_FILE="/var/lib/homelab/rtc-wake-policy.json"

STATE_FILE="/var/lib/homelab/power-wake.json"

MODE="${1:-auto}"



POLICY_FILE="$POLICY_FILE" STATE_FILE="$STATE_FILE" MODE="$MODE" python3 - <<'PY'

import datetime, json, os, subprocess, time



policy_file = os.environ["POLICY_FILE"]

state_file = os.environ["STATE_FILE"]

mode = os.environ.get("MODE", "auto").strip().lower()



policy = {"enabled": True, "wake_hour": 6, "wake_minute": 0}

if os.path.exists(policy_file):

try:

with open(policy_file, "r", encoding="utf-8") as f:

policy.update(json.load(f))

except Exception:

pass



state = {}

if os.path.exists(state_file):

try:

with open(state_file, "r", encoding="utf-8") as f:

state = json.load(f)

except Exception:

pass



if mode == "clear" or not policy.get("enabled", True):

subprocess.run(["rtcwake", "-m", "disable"], capture_output=True, check=False)

state["rtc_armed"] = False

state["rtc_wake_human"] = "Nonaktif"

with open(state_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(state_file + ".tmp", state_file)

print("Nonaktif")

raise SystemExit(0)



now = datetime.datetime.now()

target = now.replace(hour=int(policy["wake_hour"]), minute=int(policy["wake_minute"]), second=0, microsecond=0)

# Pastikan minimal 15 menit dari sekarang; jika sudah lewat jam bangun hari ini, jadwalkan besok

if target <= now + datetime.timedelta(minutes=15):

target = target + datetime.timedelta(days=1)



epoch = int(target.timestamp())

subprocess.run(["rtcwake", "-m", "disable"], capture_output=True, check=False)

res = subprocess.run(["rtcwake", "-m", "no", "-t", str(epoch)], capture_output=True, text=True, check=False)



armed = (res.returncode == 0)

human_str = target.strftime("%Y-%m-%d %H:%M WIB") if armed else f"Gagal ({res.stderr.strip()})"



state["rtc_armed"] = armed

state["rtc_wake_epoch"] = epoch if armed else None

state["rtc_wake_human"] = human_str



with open(state_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(state_file + ".tmp", state_file)

print(human_str)

PY



>>> SCRIPT: /usr/local/bin/homelab-smart-backup.sh <<<

#!/usr/bin/env bash

set -euo pipefail



MODE="${1:-scheduled}"

PENDING_FILE="/var/lib/homelab/pending-backup.json"

BAT_FILE="/var/lib/homelab/battery-state.json"

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

mkdir -p /var/lib/homelab



# Jika mode --retry-only, hanya berjalan apabila memang ada backup tertunda

if [[ "$MODE" == "--retry-only" && ! -f "$PENDING_FILE" ]]; then

exit 0

fi



WAS_PENDING=0

[[ -f "$PENDING_FILE" ]] && WAS_PENDING=1



# 1. Periksa kondisi daya baterai (tunda jika on_battery dan kapasitas < 40%)

BAT_OK=$(python3 - <<'PY'

import json, os

p = "/var/lib/homelab/battery-state.json"

if not os.path.exists(p):

print("1")

raise SystemExit(0)

try:

st = json.load(open(p))

on_bat = bool(st.get("on_battery", False))

cap = int(st.get("capacity", 100))

print("0" if (on_bat and cap < 40) else "1")

except Exception:

print("1")

PY

)



if [[ "$BAT_OK" == "0" ]]; then

cat <<JSON > "$PENDING_FILE"

{

"pending_local": true,

"pending_gdrive": true,

"reason": "Baterai lemah (<40%) tanpa daya AC",

"updated_at": $(date +%s)

}

JSON

exit 0

fi



# 2. Jalankan snapshot konfigurasi lokal terlebih dahulu

if [[ "$MODE" == "--mark-good" ]]; then

/usr/local/bin/homelab-backup-config.sh --mark-good >/dev/null

else

/usr/local/bin/homelab-backup-config.sh >/dev/null

fi



# 3. Periksa konektivitas internet sebelum unggah ke Google Drive

if ! ping -c 1 -W 3 1.1.1.1 >/dev/null 2>&1; then

cat <<JSON > "$PENDING_FILE"

{

"pending_local": false,

"pending_gdrive": true,

"reason": "Koneksi internet terputus saat jadwal unggah Google Drive",

"updated_at": $(date +%s)

}

JSON

exit 0

fi



# 4. Jalankan ekspor ke Google Drive

if /usr/local/bin/export-homelab-config.sh >/dev/null 2>&1; then

rm -f "$PENDING_FILE"

if [[ "$WAS_PENDING" -eq 1 && -x "$NOTIFY_BIN" ]]; then

"$NOTIFY_BIN" "✅ Backup Tertunda Berhasil Diselesaikan" \

"Daya dan koneksi internet telah kembali stabil. Snapshot lokal dan cadangan Google Drive yang sempat tertunda berhasil diperbarui." \

"1096065" "system" || true

fi

else

cat <<JSON > "$PENDING_FILE"

{

"pending_local": false,

"pending_gdrive": true,

"reason": "Unggahan rclone ke Google Drive gagal sementara",

"updated_at": $(date +%s)

}

JSON

fi



>>> SCRIPT: /usr/local/bin/homelab-sqlite-audit.sh <<<

#!/usr/bin/env bash

set -euo pipefail



BACKUP_DIR="/var/backups/homelab-sqlite"

REPORT_FILE="/var/lib/homelab/sqlite-audit.json"

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

mkdir -p "$BACKUP_DIR" /var/lib/homelab



BACKUP_DIR="$BACKUP_DIR" REPORT_FILE="$REPORT_FILE" NOTIFY_BIN="$NOTIFY_BIN" python3 - <<'PY'

import hashlib, json, os, shutil, sqlite3, subprocess, time



backup_dir = os.environ["BACKUP_DIR"]

report_file = os.environ["REPORT_FILE"]

notify_bin = os.environ["NOTIFY_BIN"]



search_roots = ["/home/evankece325/homelab", "/var/lib/homelab", "/var/lib/fail2ban"]

db_files = []



for root in search_roots:

if not os.path.exists(root):

continue

for dirpath, _, filenames in os.walk(root):

for fn in filenames:

if fn.endswith((".sqlite", ".sqlite3", ".db")):

full = os.path.join(dirpath, fn)

try:

with open(full, "rb") as f:

header = f.read(15)

if header == b"SQLite format 3":

db_files.append(full)

except Exception:

pass



results = []

corrupted = []



for db in sorted(set(db_files)):

is_ok = False

out = ""

slug = hashlib.sha1(db.encode("utf-8")).hexdigest()[:8]

base = os.path.basename(db)

bak_curr = os.path.join(backup_dir, f"{base}.{slug}.latest.sqlite")

bak_prev = os.path.join(backup_dir, f"{base}.{slug}.prev.sqlite")

bak_tmp = os.path.join(backup_dir, f"{base}.{slug}.tmp.sqlite")



try:

src = sqlite3.connect(db, timeout=10.0)

rows = [str(r[0]) for r in src.execute("PRAGMA integrity_check;").fetchall()]

out = "\n".join(rows).strip()

is_ok = (out.lower() == "ok")



if is_ok:

if os.path.exists(bak_tmp):

os.remove(bak_tmp)

dst = sqlite3.connect(bak_tmp)

src.backup(dst)

dst.close()

if os.path.exists(bak_curr):

shutil.copy2(bak_curr, bak_prev)

os.replace(bak_tmp, bak_curr)

src.close()

except Exception as e:

out = str(e)

is_ok = False



if not is_ok:

corrupted.append((db, out or "Unknown error"))



results.append({

"path": db,

"ok": is_ok,

"detail": out[:200],

"backup_path": bak_curr if is_ok else None,

})



summary = {

"total_checked": len(results),

"corrupted_count": len(corrupted),

"databases": results,

"updated_at": int(time.time()),

}



with open(report_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(summary, f, indent=2)

os.replace(report_file + ".tmp", report_file)



if corrupted and os.path.exists(notify_bin):

lines = [f"• `{p}` → `{err}`" for p, err in corrupted]

subprocess.run(

[notify_bin, "🚨 Korupsi Database SQLite Terdeteksi", "\n".join(lines), "15158332"],

check=False,

)

PY



>>> SCRIPT: /usr/local/bin/homelab-ssl-check.py <<<

#!/usr/bin/env python3

import datetime

import glob

import json

import os

import re

import subprocess

import time



REPORT_FILE = "/var/lib/homelab/ssl-audit.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

WARN_DAYS = 14





def parse_x509_file(pem_path: str):

res = subprocess.run(

["openssl", "x509", "-in", pem_path, "-noout", "-enddate", "-subject"],

capture_output=True, text=True, check=False

)

if res.returncode != 0:

return None

m_end = re.search(r"notAfter=(.+)", res.stdout)

m_sub = re.search(r"CN\s*=\s*([^\n,/]+)", res.stdout)

if not m_end:

return None

exp_dt = datetime.datetime.strptime(m_end.group(1).strip(), "%b %d %H:%M:%S %Y %Z").replace(tzinfo=datetime.timezone.utc)

now_dt = datetime.datetime.now(datetime.timezone.utc)

days_left = round((exp_dt - now_dt).total_seconds() / 86400.0, 1)

cn = m_sub.group(1).strip() if m_sub else os.path.basename(os.path.dirname(pem_path))

return {

"domain": cn,

"source": pem_path,

"expires_utc": exp_dt.strftime("%Y-%m-%d %H:%M UTC"),

"days_left": days_left,

}





def check_live_sni(domain: str):

cmd = f"echo | openssl s_client -servername {domain} -connect 127.0.0.1:443 2>/dev/null | openssl x509 -noout -enddate"

res = subprocess.run(cmd, shell=True, capture_output=True, text=True, check=False)

m_end = re.search(r"notAfter=(.+)", res.stdout or "")

if not m_end:

return None

exp_dt = datetime.datetime.strptime(m_end.group(1).strip(), "%b %d %H:%M:%S %Y %Z").replace(tzinfo=datetime.timezone.utc)

now_dt = datetime.datetime.now(datetime.timezone.utc)

days_left = round((exp_dt - now_dt).total_seconds() / 86400.0, 1)

return {

"domain": domain,

"source": "live:443",

"expires_utc": exp_dt.strftime("%Y-%m-%d %H:%M UTC"),

"days_left": days_left,

}





def main():

os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)

certs = []

seen_domains = set()



# 1. Periksa sertifikat Let's Encrypt milik Nginx Proxy Manager & sistem

pem_patterns = [

"/home/evankece325/homelab/npm/letsencrypt/live/*/fullchain.pem",

"/etc/letsencrypt/live/*/fullchain.pem",

]

for pat in pem_patterns:

for pem in sorted(glob.glob(pat)):

info = parse_x509_file(pem)

if info and info["domain"] not in seen_domains:

seen_domains.add(info["domain"])

certs.append(info)



# 2. Periksa domain aktif dari konfigurasi proxy_host Nginx Proxy Manager

for conf in sorted(glob.glob("/home/evankece325/homelab/npm/data/nginx/proxy_host/*.conf")):

try:

with open(conf, "r", encoding="utf-8", errors="ignore") as f:

txt = f.read()

if "ssl_certificate" not in txt:

continue

for m in re.finditer(r"server_name\s+([^;]+);", txt):

for dom in m.group(1).split():

dom = dom.strip()

if dom and dom != "_" and "*" not in dom and dom not in seen_domains:

info = check_live_sni(dom)

if info:

seen_domains.add(dom)

certs.append(info)

except Exception:

pass



expiring = [c for c in certs if c["days_left"] <= WARN_DAYS]

report = {

"total_certs": len(certs),

"expiring_count": len(expiring),

"certificates": certs,

"updated_at": int(time.time()),

}



with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(report, f, indent=2)

os.replace(REPORT_FILE + ".tmp", REPORT_FILE)



if expiring and os.path.exists(NOTIFY_BIN):

lines = [f"• **`{c['domain']}`**: tersisa **`{c['days_left']} hari`** (kedaluwarsa `{c['expires_utc']}`)" for c in expiring]

subprocess.run(

[NOTIFY_BIN, "⚠️ Sertifikat SSL Mendekati Kedaluwarsa", "\n".join(lines), "16098851", "network"],

check=False,

)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-sync-ip.sh <<<

#!/usr/bin/env bash

set -uo pipefail



LOG_FILE="/var/log/homelab-sync-ip.log"

STATE_FILE="/var/run/homelab-last-ip"



log() {

echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"

}



NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)

IFACE=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="dev") print $(i+1)}' | head -n1)

TS_IP=$(tailscale ip -4 2>/dev/null | head -n1 || true)



if [[ -z "${NEW_IP:-}" ]]; then

log "Belum ada IPv4 aktif. Sinkronisasi ditunda."

exit 0

fi



OLD_IP=""

[[ -f "$STATE_FILE" ]] && OLD_IP=$(cat "$STATE_FILE")



if [[ "$NEW_IP" == "$OLD_IP" && "${1:-}" != "--force" ]]; then

/usr/local/bin/homelab-discord-notify.sh --flush >/dev/null 2>&1 || true

exit 0

fi



SSID=$(iwgetid -r 2>/dev/null || echo "Ethernet/LAN")

log "Perpindahan jaringan terdeteksi (${IFACE:-net} / $SSID): ${OLD_IP:-none} -> $NEW_IP (Tailscale: ${TS_IP:-offline})"



/usr/local/bin/homelab-backup-config.sh >/dev/null



# Sinkronisasi jam NTP cepat setelah pindah jaringan Wi-Fi

if command -v chronyc >/dev/null 2>&1; then

chronyc -a 'burst 4/4' >/dev/null 2>&1 || true

sleep 1

chronyc -a makestep >/dev/null 2>&1 || true

fi



# Pastikan aturan firewall UFW & Tailscale aktif

ufw allow in on tailscale0 >/dev/null 2>&1 || true

for rule in "22/tcp" "80/tcp" "443/tcp" "81/tcp" "2022/tcp" "25565/tcp" "19132/tcp" "19132/udp" "8080/tcp" "8081/tcp" "8443/tcp" "8090/tcp" "5353/udp"; do

ufw allow "$rule" >/dev/null 2>&1 || true

done

ufw allow from 172.16.0.0/12 to any port 25555 proto tcp >/dev/null 2>&1 || true

ufw allow from 172.16.0.0/12 to any port 25575 proto tcp >/dev/null 2>&1 || true



# Sinkronisasi Velocity & PaperMC

PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"

PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"



if [[ -f "$PROXY_VOL/velocity.toml" ]]; then

sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml"

sed -i 's|^\s*survival = .*|survival = "172.17.0.1:25555"|' "$PROXY_VOL/velocity.toml"

chown pterodactyl:pterodactyl "$PROXY_VOL/velocity.toml"

fi



if [[ -f "$PAPER_VOL/server.properties" ]]; then

sed -i 's/^server-ip=.*/server-ip=0.0.0.0/' "$PAPER_VOL/server.properties"

chown pterodactyl:pterodactyl "$PAPER_VOL/server.properties"

fi



# Sinkronisasi Nextcloud (Lokal, mDNS, & Tailscale)

if docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then

docker exec -u www-data nc-app php occ config:system:set trusted_domains 1 --value="$NEW_IP" >/dev/null 2>&1 || true

docker exec -u www-data nc-app php occ config:system:set trusted_domains 2 --value="evknz.local" >/dev/null 2>&1 || true

if [[ -n "$TS_IP" ]]; then

docker exec -u www-data nc-app php occ config:system:set trusted_domains 3 --value="$TS_IP" >/dev/null 2>&1 || true

fi

docker exec -u www-data nc-app php occ config:system:set overwrite.cli.url --value="http://${NEW_IP}:8081" >/dev/null 2>&1 || true

fi



/usr/local/bin/sync-ptero-node.sh >/dev/null 2>&1 || true

systemctl restart avahi-daemon >/dev/null 2>&1 || true



docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true

sleep 2

docker start f32b74ed-cbe2-49fc-8e19-d5f192bb846e >/dev/null 2>&1 || true



LOKASI="Jaringan Lokal ($SSID)"

[[ "$NEW_IP" == 192.168.1.* ]] && LOKASI="Wi-Fi Kost ($SSID)"

[[ "$NEW_IP" == 10.80.* ]] && LOKASI="Wi-Fi Kampus ($SSID)"



TS_LINE="• **Tailscale VPN (Remote):** \`${TS_IP:-Offline}\`"

if [[ -n "$TS_IP" ]]; then

TS_LINE=$(printf "• **Tailscale VPN (Remote):** \`%s\`\n• **Remote SSH & Web:** \`ssh evankece325@%s\` | http://%s:8090" "$TS_IP" "$TS_IP" "$TS_IP")

fi



MSG=$(printf "• **Jaringan:** %s (\`%s\`)\n• **IP Lokal:** \`%s\` → \`%s\` (\`evknz.local\`)\n%s\n• **Minecraft Java:** \`%s\` / \`%s\` • Port \`25565\`\n• **Minecraft Bedrock:** \`%s\` / \`%s\` • Port \`19132\`\n• **Web Lokal:** http://%s | http://%s:8090 | http://%s:8080" \

"$LOKASI" "${IFACE:-auto}" "${OLD_IP:-none}" "$NEW_IP" "$TS_LINE" \

"$NEW_IP" "${TS_IP:-evknz.local}" "$NEW_IP" "${TS_IP:-evknz.local}" \

"$NEW_IP" "$NEW_IP" "$NEW_IP")



/usr/local/bin/homelab-discord-notify.sh "🌐 Homelab Berpindah Jaringan" "$MSG" "3849720" || true



echo "$NEW_IP" > "$STATE_FILE"

log "Sinkronisasi selesai untuk IP $NEW_IP (Tailscale: ${TS_IP:-offline})."



# Throttle tugas jaringan berat maksimal sekali per 5 menit (300 detik)

_NOW_TS=$(date +%s)

_LAST_NET_TS=$(cat /var/run/homelab-net-hooks.ts 2>/dev/null || echo 0)

if (( _NOW_TS - _LAST_NET_TS >= 300 )); then

echo "$_NOW_TS" > /var/run/homelab-net-hooks.ts

/usr/local/bin/homelab-cf-sync.py >/dev/null 2>&1 || true

/usr/local/bin/homelab-ddos-guard.sh >/dev/null 2>&1 || true

/usr/local/bin/homelab-smart-backup.sh --retry-only >/dev/null 2>&1 || true

fi

exit 0



>>> SCRIPT: /usr/local/bin/homelab-telemetry-collect.py <<<

#!/usr/bin/env python3

import json

import os

import sqlite3

import time



DB_PATH = "/var/lib/homelab/telemetry.db"

RETENTION_SECONDS = 14 * 86400





def read_json(path: str) -> dict:

if os.path.exists(path):

try:

with open(path, "r", encoding="utf-8") as f:

return json.load(f)

except Exception:

pass

return {}





def get_cpu_pct() -> float:

def snap():

with open("/proc/stat", "r", encoding="utf-8") as f:

p = [int(x) for x in f.readline().split()[1:9]]

return sum(p), p[3] + p[4]

t1, i1 = snap()

time.sleep(0.5)

t2, i2 = snap()

dt = max(1, t2 - t1)

di = max(0, i2 - i1)

return round(100.0 * (1.0 - (di / dt)), 1)





def get_ram_and_zram() -> tuple[float, float]:

mem = {}

with open("/proc/meminfo", "r", encoding="utf-8") as f:

for line in f:

k, v = line.split(":", 1)

mem[k.strip()] = int(v.strip().split()[0])

total = max(1, mem.get("MemTotal", 1))

avail = mem.get("MemAvailable", 0)

ram_pct = round(((total - avail) / total) * 100.0, 1)



zram_mb = 0.0

try:

with open("/sys/block/zram0/mm_stat", "r", encoding="utf-8") as f:

parts = [int(x) for x in f.read().split()]

zram_mb = round(parts[1] / (1024 ** 2), 1)

except Exception:

pass

return ram_pct, zram_mb





def main():

os.makedirs(os.path.dirname(DB_PATH), exist_ok=True)

now_ts = int(time.time())



cpu_pct = get_cpu_pct()

ram_pct, zram_mb = get_ram_and_zram()

io_st = read_json("/var/lib/homelab/iowait-state.json")

th_st = read_json("/var/lib/homelab/cpu-thermal-state.json")

dk_st = read_json("/var/lib/homelab/disk-health.json")

bt_st = read_json("/var/lib/homelab/battery-state.json")

tp_st = read_json("/var/lib/homelab/mc-tps-state.json")



iowait_pct = float(io_st.get("iowait_pct", 0.0))

cpu_temp = float(th_st.get("temp_c", 0.0))

hdd_temp = float(dk_st.get("temp_c", 0.0))

bat_pct = int(bt_st.get("capacity", 0))

bat_watts = float(bt_st.get("effective_draw_w", 0.0))

mc_tps = float(tp_st.get("tps_1m", 20.0))

mc_players = int(tp_st.get("players", 0))



conn = sqlite3.connect(DB_PATH, timeout=10.0)

conn.execute("PRAGMA journal_mode=DELETE;")

conn.execute("""

CREATE TABLE IF NOT EXISTS metrics (

ts INTEGER PRIMARY KEY,

cpu_pct REAL,

ram_pct REAL,

zram_mb REAL,

iowait_pct REAL,

cpu_temp REAL,

hdd_temp REAL,

bat_pct INTEGER,

bat_watts REAL,

mc_tps REAL,

mc_players INTEGER

)

""")

conn.execute(

"""

INSERT OR REPLACE INTO metrics

(ts, cpu_pct, ram_pct, zram_mb, iowait_pct, cpu_temp, hdd_temp, bat_pct, bat_watts, mc_tps, mc_players)

VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)

""",

(now_ts, cpu_pct, ram_pct, zram_mb, iowait_pct, cpu_temp, hdd_temp, bat_pct, bat_watts, mc_tps, mc_players),

)

conn.execute("DELETE FROM metrics WHERE ts < ?", (now_ts - RETENTION_SECONDS,))

conn.commit()

conn.close()





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-tune-mc.sh <<<

#!/usr/bin/env bash

set -euo pipefail



PAPER_CID="9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

VOL_DIR="/var/lib/pterodactyl/volumes/${PAPER_CID}"

BACKUP_DIR="/var/backups/homelab-mc-tuning"

STATE_FILE="/var/lib/homelab/mc-sleep-state.json"



PLAYERS=$(python3 -c "import json; print(json.load(open('$STATE_FILE')).get('players_online', 0))" 2>/dev/null || echo "0")

if [[ "$PLAYERS" -gt 0 ]]; then

echo "Ada $PLAYERS pemain sedang online. Tunda tuning sampai server kosong."

exit 1

fi



mkdir -p "$BACKUP_DIR"

TS=$(date '+%Y%m%d_%H%M%S')

for f in "spigot.yml" "config/paper-world-defaults.yml" "server.properties"; do

if [[ -f "$VOL_DIR/$f" ]]; then

mkdir -p "$BACKUP_DIR/$(dirname "$f")"

cp -a "$VOL_DIR/$f" "$BACKUP_DIR/${f}.${TS}.bak"

fi

done



systemctl stop homelab-mc-hibernator.service 2>/dev/null || true

docker unpause "$PAPER_CID" >/dev/null 2>&1 || true

docker stop -t 30 "$PAPER_CID" >/dev/null 2>&1 || true



# Pastikan sync-chunk-writes=false di server.properties agar tulis HDD tidak menahan main tick

if [[ -f "$VOL_DIR/server.properties" ]]; then

if grep -q '^sync-chunk-writes=' "$VOL_DIR/server.properties"; then

sed -i 's/^sync-chunk-writes=.*/sync-chunk-writes=false/' "$VOL_DIR/server.properties"

else

echo "sync-chunk-writes=false" >> "$VOL_DIR/server.properties"

fi

fi



VOL_DIR="$VOL_DIR" python3 - <<'PY'

import os, yaml



vol = os.environ["VOL_DIR"]



# 1. Tuning spigot.yml (Entity Activation, Tracking, & Merge Radius)

spigot_path = os.path.join(vol, "spigot.yml")

if os.path.exists(spigot_path):

with open(spigot_path, "r", encoding="utf-8") as f:

spigot = yaml.safe_load(f) or {}



ws = spigot.setdefault("world-settings", {}).setdefault("default", {})

ear = ws.setdefault("entity-activation-range", {})

ear.update({

"animals": 16,

"monsters": 24,

"raiders": 48,

"misc": 8,

"water": 12,

"villagers": 16,

"flying-monsters": 32,

})



etr = ws.setdefault("entity-tracking-range", {})

etr.update({

"players": 48,

"animals": 32,

"monsters": 32,

"misc": 24,

"display": 64,

"other": 48,

})



mr = ws.setdefault("merge-radius", {})

mr.update({

"item": 3.5,

"exp": 4.0,

})



with open(spigot_path, "w", encoding="utf-8") as f:

yaml.safe_dump(spigot, f, sort_keys=False)



# 2. Tuning config/paper-world-defaults.yml (Chunk Save HDD & Hopper/Collision)

paper_path = os.path.join(vol, "config", "paper-world-defaults.yml")

if os.path.exists(paper_path):

with open(paper_path, "r", encoding="utf-8") as f:

paper = yaml.safe_load(f) or {}



chunks = paper.setdefault("chunks", {})

chunks["max-auto-save-chunks-per-tick"] = 6

chunks["prevent-moving-into-unloaded-chunks"] = True

chunks["delay-chunk-unloads-by"] = "10s"

save_lim = chunks.setdefault("entity-per-chunk-save-limit", {})

save_lim.update({

"experience_orb": 16,

"snowball": 16,

"gravel": 16,

"arrow": 16,

"item": 32,

})



hoppers = paper.setdefault("hoppers", {})

hoppers["cooldown-when-full"] = True

hoppers["disable-move-event"] = True



collisions = paper.setdefault("collisions", {})

collisions["max-entity-collisions"] = 2



spawning = paper.setdefault("entities", {}).setdefault("spawning", {})

despawn = spawning.setdefault("despawn-ranges", {})

for cat in ("monster", "creature", "ambient", "axolotls", "underground_water_creature", "water_creature", "water_ambient", "misc"):

if isinstance(despawn.get(cat), dict):

despawn[cat]["soft"] = 28

despawn[cat]["hard"] = 96



with open(paper_path, "w", encoding="utf-8") as f:

yaml.safe_dump(paper, f, sort_keys=False)

PY



chown -R pterodactyl:pterodactyl "$VOL_DIR"

docker start "$PAPER_CID" >/dev/null

systemctl start homelab-mc-hibernator.service



>>> SCRIPT: /usr/local/bin/homelab-watchdog.sh <<<

#!/usr/bin/env bash

set -euo pipefail



if pgrep -f "docker.*(build|compose)" >/dev/null 2>&1; then

exit 0

fi



LOG_FILE="/var/log/homelab-watchdog.log"

FAIL_DIR="/var/lib/homelab/failures"

ROLLBACK_REQ="/var/lib/homelab/rollback.request"

mkdir -p "$FAIL_DIR"



log() {

echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"

}



# 0. Tangani permintaan rollback dari Discord Bot jika ada

if [[ -f "$ROLLBACK_REQ" ]]; then

TARGET_SNAP=$(cat "$ROLLBACK_REQ" | xargs)

rm -f "$ROLLBACK_REQ"

/usr/local/bin/homelab-rollback.sh "${TARGET_SNAP:-auto}"

exit 0

fi



# 1. Kirim ulang antrean notifikasi Discord yang tertunda

/usr/local/bin/homelab-discord-notify.sh --flush >/dev/null 2>&1 || true



# 1b. Pastikan Wi-Fi anti-sleep aktif & auto-reconnect jika gateway putus

/usr/local/bin/homelab-wifi-guard.sh >/dev/null 2>&1 || true



# 2. Pastikan IP sinkron jika networkd-dispatcher terlewat

/usr/local/bin/homelab-sync-ip.sh >/dev/null 2>&1 || true



ALL_HEALTHY=1



check_and_heal() {

local key="[REDACTED]""

local label="$2"

local test_cmd="$3"

local heal_cmd="$4"

local counter_file="$FAIL_DIR/$key.count"



if eval "$test_cmd" >/dev/null 2>&1; then

if [[ -f "$counter_file" ]]; then

rm -f "$counter_file"

log "Layanan pulih: $label"

/usr/local/bin/homelab-discord-notify.sh "✅ Layanan Kembali Normal" "**$label** telah pulih dan berjalan normal." "1096065" || true

fi

return 0

fi



ALL_HEALTHY=0

local count=0

[[ -f "$counter_file" ]] && count=$(cat "$counter_file")

count=$((count + 1))

echo "$count" > "$counter_file"

log "Peringatan ($count): $label bermasalah. Menjalankan pemulihan otomatis..."



if [[ "$count" -le 2 ]]; then

eval "$heal_cmd" >/dev/null 2>&1 || true

sleep 4

if eval "$test_cmd" >/dev/null 2>&1; then

rm -f "$counter_file"

log "Auto-heal berhasil untuk $label"

/usr/local/bin/homelab-discord-notify.sh "🩺 Auto-Heal Berhasil" "**$label** sempat bermasalah dan berhasil dipulihkan otomatis." "1096065" || true

ALL_HEALTHY=1

else

/usr/local/bin/homelab-discord-notify.sh "⚠️ Gangguan Terdeteksi: $label" "Percobaan pemulihan ke-$count pada **$label** sedang diproses." "16098851" || true

fi

elif [[ "$count" -eq 3 ]]; then

log "Pemulihan gagal 3x untuk $label. Memicu auto-rollback!"

/usr/local/bin/homelab-rollback.sh auto || true

fi

}



# Audit Tailscale VPN & Layanan SSH Remote

check_and_heal "vpn_tailscale" "Tailscale Mesh VPN (tailscale0)" \

"systemctl is-active --quiet tailscaled && ip link show tailscale0 >/dev/null 2>&1 && [[ -n \"\$(tailscale ip -4 2>/dev/null)\" ]]" \

"systemctl restart tailscaled && sleep 2 && ufw allow in on tailscale0"



check_and_heal "ssh_daemon" "OpenSSH Remote Server (:22)" \

"ss -tln | grep -q ':22 '" \

"systemctl restart ssh"



# Ekspor status Tailscale ke /var/lib/homelab/tailscale-status.json untuk status-monitor

TS_IP_NOW=$(tailscale ip -4 2>/dev/null | head -n1 || true)

TS_STATE=$(tailscale status --json 2>/dev/null | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d.get("BackendState","Unknown"))' 2>/dev/null || echo "Stopped")

python3 -c '

import json, sys, time

ip, state = sys.argv[1], sys.argv[2]

data = {

"online": bool(ip) and state == "Running",

"ip": ip if ip else "-",

"state": state,

"updated_at": int(time.time())

}

with open("/var/lib/homelab/tailscale-status.json", "w", encoding="utf-8") as f:

json.dump(data, f)

' "${TS_IP_NOW:-}" "$TS_STATE"



/usr/local/bin/homelab-apply-guardrails.sh >/dev/null 2>&1 || true



# Audit Port & Web Endpoints

check_and_heal "web_npm" "Gateway Web NPM (:80)" \

"ss -tln | grep -q ':80 ' && curl -fsS --max-time 4 http://127.0.0.1:80 >/dev/null" \

"docker restart npm"



check_and_heal "web_ptero" "Pterodactyl Panel (:8080)" \

"ss -tln | grep -q ':8080 ' && curl -fsSL --max-time 5 http://127.0.0.1:8080 >/dev/null" \

"docker restart ptero-db ptero-redis ptero-panel"



check_and_heal "wings_port" "Pterodactyl Wings (:8443)" \

"ss -tln | grep -q ':8443 ' && systemctl is-active --quiet wings" \

"systemctl restart wings"



check_and_heal "web_nc" "Nextcloud Web (:8081)" \

"ss -tln | grep -q ':8081 ' && curl -fsS --max-time 5 http://127.0.0.1:8081/status.php | grep -q '\"installed\":true'" \

"docker restart nc-db nc-redis nc-app"



check_and_heal "web_status" "Status Monitor (:8090)" \

"ss -tln | grep -q ':8090 ' && curl -fsS --max-time 4 http://127.0.0.1:8090/api/status >/dev/null" \

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 48 dari 151
FILE-INI          : part_048_dari_151.md
KATA-GLOBAL       : #189,159 s.d. #193,172 dari 650,101 kata
SHA256-ISI        : cd6c51f6e750
ID-KELUAR         : [BATAS-048]  --> cocokkan dengan ID-MASUK di awal part_049_dari_151.md
BERLANJUT-KE      : part_049_dari_151.md (dimulai di kata global #193,173)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... "ss -tln | grep -q ':8090 ' && curl -fsS --max-time 4 http://127.0.0.1:8090/api/status >/dev/null" \"
AWAL-BAGIAN-BARU  : ""docker restart status-monitor" check_and_heal "port_mc_java" "Minecraft Java Proxy (:25565)" \ "ss -tln | grep -q ..."
=============================================================== -->
