<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 45 dari 151
FILE-INI          : part_045_dari_151.md
KATA-GLOBAL       : #177,140 s.d. #181,150 dari 650,101 kata (4,011 kata)
SHA256-ISI        : 28463e05fb99
ID-MASUK          : [BATAS-044]  <-- cocokkan dengan ID-KELUAR di akhir part_044_dari_151.md
TERSAMBUNG-DARI   : part_044_dari_151.md (berakhir di kata global #177,139)
AKHIR-BAGIAN-LALU : "... evankece325 5489 Dec 10 15:22 homelab-generate-docs.py -rwxrwxr-x 1 evankece325 evankece325 5270 Dec 10 15:04 homelab-iowait-guard.py"
AWAL-BAGIAN-INI   : "-rwxrwxr-x 1 evankece325 evankece325 5078 Dec 11 16:30 homelab-jvm-align.py -rwxrwxr-x 1 evankece325 evankece325 1491 Dec ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
-rwxrwxr-x 1 evankece325 evankece325 5078 Dec 11 16:30 homelab-jvm-align.py

-rwxrwxr-x 1 evankece325 evankece325 1491 Dec 10 17:22 homelab-log-optimize.sh

-rwxr-xr-x 1 root root 9433 Dec 11 16:38 homelab-mc-hibernator.py

-rwxrwxr-x 1 evankece325 evankece325 7551 Dec 10 15:04 homelab-mc-lag-profiler.py

-rwxrwxr-x 1 evankece325 evankece325 7001 Dec 10 17:15 homelab-mc-plugin-check.py

-rwxrwxr-x 1 evankece325 evankece325 4315 Dec 11 16:22 homelab-mc-world-audit.py

-rwxrwxr-x 1 evankece325 evankece325 9098 Dec 11 16:27 homelab-monthly-report.py

-rwxrwxr-x 1 evankece325 evankece325 1623 Dec 11 12:09 homelab-nc-cleanup.sh

-rwxrwxr-x 1 evankece325 evankece325 3593 Dec 11 12:16 homelab-perm-guard.py

-rwxrwxr-x 1 evankece325 evankece325 1226 Dec 10 17:13 homelab-pre-update-snapshot.sh

-rwxr-xr-x 1 root root 1783 Dec 10 02:16 homelab-rollback.sh

-rwxr-xr-x 1 root root 5236 Dec 10 14:53 homelab-security-audit.sh

-rwxr-xr-x 1 root root 1402 Dec 10 11:59 homelab-security-report.sh

-rwxr-xr-x 1 root root 2201 Dec 10 12:19 homelab-set-rtcwake.sh

-rwxrwxr-x 1 evankece325 evankece325 2265 Dec 11 12:08 homelab-smart-backup.sh

-rwxr-xr-x 1 root root 2931 Dec 10 10:57 homelab-sqlite-audit.sh

-rwxrwxr-x 1 evankece325 evankece325 4117 Dec 10 17:14 homelab-ssl-check.py

-rwxr-xr-x 1 root root 4821 Dec 11 16:22 homelab-sync-ip.sh

-rwxrwxr-x 1 evankece325 evankece325 3221 Dec 10 15:16 homelab-telemetry-collect.py

-rwxr-xr-x 1 root root 3928 Dec 10 11:37 homelab-tune-mc.sh

-rwxr-xr-x 1 root root 5021 Dec 10 14:40 homelab-watchdog.sh

-rwxrwxr-x 1 evankece325 evankece325 4213 Dec 11 12:07 homelab-web-action-runner.py

-rwxrwxr-x 1 evankece325 evankece325 3267 Dec 10 17:23 homelab-weekly-digest.py

-rwxr-xr-x 1 root root 1827 Dec 10 10:34 homelab-wifi-guard.sh

-rwxrwxr-x 1 evankece325 evankece325 5159 Dec 11 16:30 homelab-wifi-quality.py

-rwxrwxr-x 1 evankece325 evankece325 6426 Dec 11 12:16 homelab-wifi-watchdog.py

-rwxr-xr-x 1 root root 1399 Dec 10 12:19 homelab-wol-enable.sh

-rwxrwxr-x 1 evankece325 evankece325 4613 Dec 11 12:14 homelab-zram-balancer.py

-rwxr-xr-x 1 root root 694 Dec 10 10:32 homelab-zram-setup.sh

-rwxr-xr-x 1 root root 1778 Dec 10 02:32 sync-ptero-node.sh

-rwxr-xr-x 1 root root 28303520 Dec 7 21:24 wings



>>> SCRIPT: /usr/local/bin/homelab-apply-guardrails.sh <<<

#!/usr/bin/env bash

set -euo pipefail



# Format: "nama_container|memory|memory_swap|cpus"

LIMITS=(

"nc-app|768m|1280m|1.5"

"nc-db|512m|896m|1.0"

"nc-redis|128m|256m|0.5"

"ptero-panel|640m|1024m|1.0"

"ptero-db|512m|896m|1.0"

"ptero-redis|96m|192m|0.5"

"npm|256m|512m|1.0"

"status-monitor|256m|512m|0.75"

)



for entry in "${LIMITS[@]}"; do

IFS='|' read -r cname mem mswap cpus <<< "$entry"

if docker inspect "$cname" >/dev/null 2>&1; then

docker update --memory="$mem" --memory-swap="$mswap" --cpus="$cpus" "$cname" >/dev/null 2>&1 || true

fi

done

/usr/local/bin/homelab-jvm-align.py >/dev/null 2>&1 || true



>>> SCRIPT: /usr/local/bin/homelab-apply-hardening.sh <<<

#!/usr/bin/env bash

set -euo pipefail



NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"



# 1. Tambahkan parameter stabilitas kernel (tanpa mengganggu sesi jaringan aktif)

cat <<'SYSCTL' > /etc/sysctl.d/99-homelab-opt.conf

vm.swappiness=40

vm.page-cluster=0

vm.vfs_cache_pressure=50

vm.dirty_background_ratio=5

vm.dirty_ratio=15

net.core.default_qdisc=fq

net.ipv4.tcp_congestion_control=bbr

net.core.rmem_max=4194304

net.core.wmem_max=4194304

kernel.panic=10

kernel.panic_on_oops=1

fs.inotify.max_user_watches=524288

fs.file-max=2097152

SYSCTL

sysctl --system >/dev/null



# 2. Pasang kebijakan Restart Backoff bertingkat pada unit layanan inti

SERVICES=("docker" "wings" "tailscaled" "avahi-daemon" "ssh" "homelab-battery-guard")

APPLIED=()



for svc in "${SERVICES[@]}"; do

if systemctl list-unit-files "${svc}.service" >/dev/null 2>&1; then

mkdir -p "/etc/systemd/system/${svc}.service.d"

cat <<'DROPIN' > "/etc/systemd/system/${svc}.service.d/restart-backoff.conf"

[Unit]

StartLimitIntervalSec=300

StartLimitBurst=6



[Service]

Restart=always

RestartSec=8s

TimeoutStopSec=30s

DROPIN

APPLIED+=("$svc")

fi

done



systemctl daemon-reload



if [[ -x "$NOTIFY_BIN" ]]; then

"$NOTIFY_BIN" "🛡️ Systemd Backoff & Kernel Hardening Aktif" \

"• **Waktu Eksekusi:** Jam Sepi ($(date '+%H:%M WIB'))\n• **Layanan Terlindungi:** \`${APPLIED[*]}\`\n• **Kebijakan:** Auto-restart jeda 8s (maks 6x/5 mnt) + kernel panic auto-recovery (10s)." \

"3849720" || true

fi



>>> SCRIPT: /usr/local/bin/homelab-backup-config.sh <<<

#!/usr/bin/env bash

set -euo pipefail



BACKUP_ROOT="/var/backups/homelab-configs"

TS=$(date '+%Y%m%d_%H%M%S')

DEST="$BACKUP_ROOT/snap_$TS"

mkdir -p "$DEST"



FILES=(

"/etc/pterodactyl/config.yml"

"/usr/local/bin/sync-ptero-node.sh"

"/usr/local/bin/homelab-sync-ip.sh"

"/usr/local/bin/homelab-watchdog.sh"

"/usr/local/bin/homelab-discord-notify.sh"

"/usr/local/bin/homelab-zram-setup.sh"

"/usr/local/bin/homelab-battery-guard.py"

"/usr/local/bin/homelab-wifi-guard.sh"

"/usr/local/bin/homelab-apply-guardrails.sh"

"/usr/local/bin/homelab-disk-health.sh"

"/usr/local/bin/homelab-sqlite-audit.sh"

"/usr/local/bin/homelab-apply-hardening.sh"

"/usr/local/bin/homelab-cpu-governor.py"

"/usr/local/bin/homelab-mc-hibernator.py"

"/usr/local/bin/homelab-tune-mc.sh"

"/usr/local/bin/homelab-db-optimize.sh"

"/usr/local/bin/homelab-security-report.sh"

"/etc/homelab/discord-channels.conf"

"/usr/local/bin/homelab-security-audit.sh"

"/usr/local/bin/homelab-docker-maintenance.sh"

"/usr/local/bin/homelab-wol-enable.sh"

"/usr/local/bin/homelab-set-rtcwake.sh"

"/usr/local/bin/homelab-iowait-guard.py"

"/usr/local/bin/homelab-mc-lag-profiler.py"

"/usr/local/bin/homelab-telemetry-collect.py"

"/usr/local/bin/homelab-generate-docs.py"

"/home/evankece325/homelab/docs/RECOVERY-MANUAL.md"

"/home/evankece325/homelab/docs/AI-CONTEXT.md"

"/etc/fail2ban/jail.local"

"/etc/fail2ban/action.d/homelab-ban.conf"

"/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml"

"/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml"

"/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/server.properties"

"/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/config/paper-global.yml"

"/home/evankece325/homelab/pterodactyl/docker-compose.yml"

"/home/evankece325/homelab/nextcloud/docker-compose.yml"

"/home/evankece325/homelab/status-page/main.py"

"/home/evankece325/homelab/status-page/static/index.html"

)



for src in "${FILES[@]}"; do

if [[ -s "$src" ]]; then

rel="${src#/}"

mkdir -p "$DEST/$(dirname "$rel")"

cp -a "$src" "$DEST/$rel"

fi

done



ln -sfn "$DEST" "$BACKUP_ROOT/latest"

if [[ "${1:-}" == "--mark-good" ]]; then

ln -sfn "$DEST" "$BACKUP_ROOT/last-known-good"

fi



# Pertahankan 15 snapshot terbaru

ls -1dt "$BACKUP_ROOT"/snap_* 2>/dev/null | tail -n +16 | xargs -r rm -rf

echo "$DEST"



>>> SCRIPT: /usr/local/bin/homelab-battery-guard.py <<<

#!/usr/bin/env python3

import glob

import json

import os

import subprocess

import time



STATE_PATH = "/var/lib/homelab/battery-state.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

SHUTDOWN_THRESHOLD = 15

CHARGE_START = 80

CHARGE_END = 85

DEBOUNCE_SECONDS = 10





def read_int(path: str):

try:

with open(path, "r", encoding="utf-8") as f:

return int(f.read().strip())

except Exception:

return None





def read_str(path: str):

try:

with open(path, "r", encoding="utf-8") as f:

return f.read().strip()

except Exception:

return None





def find_battery_dir():

for d in sorted(glob.glob("/sys/class/power_supply/BAT*")):

if os.path.isdir(d):

return d

return None





def apply_charge_limits(bat_dir: str) -> str:

start_p = os.path.join(bat_dir, "charge_control_start_threshold")

end_p = os.path.join(bat_dir, "charge_control_end_threshold")

acer_p = "/sys/bus/wmi/drivers/acer-wmi-battery/health_mode"



if os.path.exists(end_p):

try:

if os.path.exists(start_p):

with open(start_p, "w", encoding="utf-8") as f:

f.write(str(CHARGE_START))

with open(end_p, "w", encoding="utf-8") as f:

f.write(str(CHARGE_END))

return f"Aktif ({CHARGE_START}%-{CHARGE_END}%)"

except Exception as e:

return f"Gagal set threshold ({e})"



if os.path.exists(acer_p):

try:

with open(acer_p, "w", encoding="utf-8") as f:

f.write("1")

return "Aktif (Acer Health Mode 80%)"

except Exception as e:

return f"Gagal set Acer health_mode ({e})"



return "BIOS/EC Tidak Ekspos Threshold"





def get_battery_metrics(bat_dir: str) -> dict:

status = read_str(os.path.join(bat_dir, "status")) or "Unknown"

cap = read_int(os.path.join(bat_dir, "capacity"))



voltage_uv = read_int(os.path.join(bat_dir, "voltage_now")) or 11400000

energy_now_uwh = read_int(os.path.join(bat_dir, "energy_now"))

energy_full_uwh = read_int(os.path.join(bat_dir, "energy_full"))

energy_design_uwh = read_int(os.path.join(bat_dir, "energy_full_design"))

power_now_uw = read_int(os.path.join(bat_dir, "power_now"))



if energy_now_uwh is None:

charge_now = read_int(os.path.join(bat_dir, "charge_now"))

if charge_now is not None:

energy_now_uwh = int((charge_now * voltage_uv) / 1_000_000)



if energy_full_uwh is None:

charge_full = read_int(os.path.join(bat_dir, "charge_full"))

if charge_full is not None:

energy_full_uwh = int((charge_full * voltage_uv) / 1_000_000)



if energy_design_uwh is None:

charge_design = read_int(os.path.join(bat_dir, "charge_full_design"))

if charge_design is not None:

energy_design_uwh = int((charge_design * voltage_uv) / 1_000_000)



if power_now_uw is None:

current_ua = read_int(os.path.join(bat_dir, "current_now"))

if current_ua is not None:

power_now_uw = int((abs(current_ua) * voltage_uv) / 1_000_000)



energy_now_wh = round((energy_now_uwh or 0) / 1_000_000, 2)

energy_full_wh = round((energy_full_uwh or 0) / 1_000_000, 2)

energy_design_wh = round((energy_design_uwh or 0) / 1_000_000, 2)

power_now_w = round(abs(power_now_uw or 0) / 1_000_000, 2)



if cap is None and energy_full_wh > 0:

cap = max(0, min(100, round((energy_now_wh / energy_full_wh) * 100)))



health_pct = 100.0

if energy_design_wh > 0 and energy_full_wh > 0:

health_pct = round(min(100.0, (energy_full_wh / energy_design_wh) * 100), 1)



return {

"status": status,

"capacity": cap if cap is not None else -1,

"energy_now_wh": energy_now_wh,

"energy_full_wh": energy_full_wh,

"energy_design_wh": energy_design_wh,

"health_pct": health_pct,

"power_now_w": power_now_w,

}





def get_system_load_factor() -> float:

try:

load1 = os.getloadavg()[0]

# Core i3-1115G4 memiliki 4 logical threads

return round(min(4.0, load1 / 4.0), 2)

except Exception:

return 0.25





def load_state() -> dict:

if os.path.exists(STATE_PATH):

try:

with open(STATE_PATH, "r", encoding="utf-8") as f:

return json.load(f)

except Exception:

pass

return {

"ema_discharge_w": 9.5,

"on_battery": False,

"outage_start_ts": None,

"outage_start_cap": None,

"outage_start_wh": None,

"flicker_count": 0,

"warned_30": False,

"warned_20": False,

}





def save_state(state: dict):

os.makedirs(os.path.dirname(STATE_PATH), exist_ok=True)

tmp = STATE_PATH + ".tmp"

with open(tmp, "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(tmp, STATE_PATH)





def notify(title: str, desc: str, color: int):

if os.path.exists(NOTIFY_BIN):

subprocess.run([NOTIFY_BIN, title, desc, str(color)], check=False)





def emergency_shutdown(metrics: dict, mins_to_zero: int):

rtc_res = subprocess.run(["/usr/local/bin/homelab-set-rtcwake.sh", "auto"], capture_output=True, text=True, check=False)

rtc_info = (rtc_res.stdout or "Tidak tersedia").strip()

msg = (

f"• **Kapasitas Baterai:** `{metrics['capacity']}%` (`{metrics['energy_now_wh']} Wh` / `{metrics['energy_full_wh']} Wh`)\n"

f"• **Beban Daya Saat Ini:** `{metrics['power_now_w']} W` (Sisa estimasi ke 0%: `~{mins_to_zero} menit`)\n"

f"• **Jadwal Bangun Otomatis (RTC):** `{rtc_info}`\n"

f"• **Tindakan:** Menyimpan world Minecraft, menghentikan seluruh container database/web, dan mematikan laptop secara aman."

)

notify("🚨 DARURAT BATERAI ≤ 15% — AUTO SHUTDOWN", msg, 15158332)



subprocess.run(["docker", "unpause", "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"], check=False)

time.sleep(1)

subprocess.run(

["docker", "exec", "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9", "rcon-cli", "save-all"],

timeout=10,

check=False,

)

time.sleep(2)

subprocess.run(

["docker", "stop", "-t", "25", "f32b74ed-cbe2-49fc-8e19-d5f192bb846e", "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"],

timeout=35,

check=False,

)

subprocess.run(

["docker", "stop", "-t", "20", "nc-app", "nc-db", "nc-redis", "ptero-panel", "ptero-db", "ptero-redis", "npm", "status-monitor"],

timeout=30,

check=False,

)

subprocess.run(["sync"], check=False)

subprocess.run(["systemctl", "poweroff"], check=False)





def main():

bat_dir = find_battery_dir()

if not bat_dir:

return



limit_status = apply_charge_limits(bat_dir)

state = load_state()

last_limit_check = time.time()



while True:

now = time.time()

if now - last_limit_check >= 600:

limit_status = apply_charge_limits(bat_dir)

last_limit_check = now



m = get_battery_metrics(bat_dir)

status = m["status"]

cap = m["capacity"]

load_factor = get_system_load_factor()



# Debouncer perubahan status AC <-> Baterai

if status == "Discharging" and not state.get("on_battery", False):

time.sleep(DEBOUNCE_SECONDS)

m_recheck = get_battery_metrics(bat_dir)

if m_recheck["status"] != "Discharging":

state["flicker_count"] = int(state.get("flicker_count", 0)) + 1

save_state(state)

time.sleep(5)

continue

m = m_recheck

status = m["status"]

cap = m["capacity"]

state["on_battery"] = True

state["outage_start_ts"] = time.time()

state["outage_start_cap"] = cap

state["outage_start_wh"] = m["energy_now_wh"]

state["warned_30"] = False

state["warned_20"] = False



eff_w = max(5.0, float(state.get("ema_discharge_w", 9.5)))

if m["power_now_w"] >= 3.0:

eff_w = round(0.5 * m["power_now_w"] + 0.5 * eff_w, 2)



usable_wh = max(0.0, m["energy_now_wh"] - (SHUTDOWN_THRESHOLD / 100.0) * m["energy_full_wh"])

mins_cutoff = int((usable_wh / eff_w) * 60) if eff_w > 0 else 0

mins_zero = int((m["energy_now_wh"] / eff_w) * 60) if eff_w > 0 else 0



notify(

"⚡ Listrik Padam — Server Beralih ke Baterai",

(

f"• **Kapasitas Saat Ini:** `{cap}%` (`{m['energy_now_wh']} Wh` / `{m['energy_full_wh']} Wh`)\n"

f"• **Kesehatan Baterai:** `{m['health_pct']}%` (Desain `{m['energy_design_wh']} Wh`)\n"

f"• **Konsumsi Daya Aktif:** `{eff_w} W` (Load CPU `{int(load_factor*100)}%`)\n"

f"• **Prediksi Bertahan (s/d Shutdown 15%):** `~{mins_cutoff} menit` (Total ke 0%: `~{mins_zero} menit`)"

),

16098851,

)



elif status != "Discharging" and state.get("on_battery", False):

time.sleep(5)

m_recheck = get_battery_metrics(bat_dir)

if m_recheck["status"] != "Discharging":

dur_mins = max(1, int((time.time() - (state.get("outage_start_ts") or time.time())) / 60))

used_pct = max(0, (state.get("outage_start_cap") or cap) - m_recheck["capacity"])

state["on_battery"] = False

state["outage_start_ts"] = None

notify(

"🔌 Daya Listrik AC Kembali Normal",

(

f"• **Durasi Pemadaman:** `~{dur_mins} menit` (Baterai terpakai `{used_pct}%`)\n"

f"• **Kapasitas Baterai Kini:** `{m_recheck['capacity']}%` (`{m_recheck['status']}`)"

),

1096065,

)



# Pembaruan model konsumsi daya & prediksi runtime real

ema_w = float(state.get("ema_discharge_w", 9.5))

if status == "Discharging":

# Hitung laju debit aktual sejak listrik padam jika durasi > 2 menit

session_w = None

if state.get("outage_start_ts") and state.get("outage_start_wh"):

elapsed_h = (time.time() - state["outage_start_ts"]) / 3600.0

delta_wh = state["outage_start_wh"] - m["energy_now_wh"]

if elapsed_h >= 0.033 and delta_wh > 0.05:

session_w = delta_wh / elapsed_h



inst_w = m["power_now_w"] if m["power_now_w"] >= 3.0 else (7.5 + load_factor * 8.0)

blended_w = (0.55 * session_w + 0.45 * inst_w) if session_w else inst_w

ema_w = round(0.75 * ema_w + 0.25 * blended_w, 2)

state["ema_discharge_w"] = max(4.5, min(35.0, ema_w))

else:

# Saat tercolok AC, sesuaikan baseline watt dengan karakter beban CPU saat ini

estimated_baseline = round(7.0 + load_factor * 8.5, 2)

ema_w = round(0.9 * ema_w + 0.1 * estimated_baseline, 2)

state["ema_discharge_w"] = max(5.0, min(30.0, ema_w))



eff_w = state["ema_discharge_w"]

usable_wh = max(0.0, m["energy_now_wh"] - (SHUTDOWN_THRESHOLD / 100.0) * m["energy_full_wh"])

mins_to_cutoff = int((usable_wh / eff_w) * 60) if eff_w > 0 else 0

mins_to_zero = int((m["energy_now_wh"] / eff_w) * 60) if eff_w > 0 else 0



state.update(

{

"status": status,

"capacity": cap,

"energy_now_wh": m["energy_now_wh"],

"energy_full_wh": m["energy_full_wh"],

"energy_design_wh": m["energy_design_wh"],

"health_pct": m["health_pct"],

"power_now_w": m["power_now_w"],

"effective_draw_w": eff_w,

"predicted_mins_to_15pct": mins_to_cutoff,

"predicted_mins_to_0pct": mins_to_zero,

"charge_limit_policy": limit_status,

"shutdown_threshold_pct": SHUTDOWN_THRESHOLD,

"updated_at": int(time.time()),

}

)

save_state(state)



# Peringatan bertingkat & pemicu shutdown darurat 15%

if status == "Discharging" and cap >= 0:

if cap <= 30 and not state.get("warned_30"):

state["warned_30"] = True

save_state(state)

notify(

"🔋 Baterai Mencapai 30%",

f"Sisa estimasi sebelum *auto-shutdown* (15%): **~{mins_to_cutoff} menit** (`{eff_w} W`).",

16098851,

)

if cap <= 20 and not state.get("warned_20"):

state["warned_20"] = True

save_state(state)

notify(

"⚠️ Baterai Kritis 20%",

f"Sisa estimasi sebelum *auto-shutdown* (15%): **~{mins_to_cutoff} menit**. Siapkan penyimpanan pekerjaan.",

15158332,

)

if cap <= SHUTDOWN_THRESHOLD:

emergency_shutdown(m, mins_to_zero)

return



time.sleep(15)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-cf-sync.py <<<

#!/usr/bin/env python3

import json

import os

import re

import subprocess

import time

import urllib.request



CONF_FILE = "/etc/homelab/cloudflare.conf"

STATE_FILE = "/var/lib/homelab/cloudflare-state.json"

NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"





def load_conf() -> dict:

cfg = {}

if os.path.exists(CONF_FILE):

with open(CONF_FILE, "r", encoding="utf-8") as f:

for line in f:

line = line.strip()

if not line or line.startswith("#") or "=" not in line:

continue

k, v = line.split("=", 1)

cfg[k.strip()] = v.strip().strip('"').strip("'")

return cfg





def get_public_ipv4() -> str:

for url in ("https://api.ipify.org", "https://ipv4.icanhazip.com"):

try:

req = urllib.request.Request(url, headers={"User-Agent": "TRPL-Homelab-CF/1.0"})

with urllib.request.urlopen(req, timeout=6) as resp:

ip = resp.read().decode("utf-8").strip()

if re.match(r"^\d{1,3}(\.\d{1,3}){3}$", ip):

return ip

except Exception:

pass

return ""





def cf_api_request(method: str, path: str, token: str, payload: dict = None):

url = f"https://api.cloudflare.com/client/v4{path}"

data = json.dumps(payload).encode("utf-8") if payload is not None else None

req = urllib.request.Request(

url,

data=data,

headers={

"Authorization": f"Bearer {token}",

"Content-Type": "application/json",

},

method=method,

)

with urllib.request.urlopen(req, timeout=10) as resp:

return json.loads(resp.read().decode("utf-8"))





def check_quick_tunnel() -> dict:

res = subprocess.run(

["docker", "inspect", "-f", "{{.State.Running}}", "quick-tunnel"],

capture_output=True, text=True, check=False

)

if res.stdout.strip() != "true":

return {"present": False, "running": False, "url": ""}



logs = subprocess.run(

["docker", "logs", "--tail", "120", "quick-tunnel"],

capture_output=True, text=True, check=False

)

combined = (logs.stdout or "") + "\n" + (logs.stderr or "")

urls = re.findall(r"https://[a-z0-9-]+\.trycloudflare\.com", combined)

active_url = urls[-1] if urls else ""



if not active_url:

subprocess.run(["docker", "restart", "quick-tunnel"], capture_output=True, check=False)

time.sleep(5)

logs2 = subprocess.run(["docker", "logs", "--tail", "80", "quick-tunnel"], capture_output=True, text=True, check=False)

urls2 = re.findall(r"https://[a-z0-9-]+\.trycloudflare\.com", (logs2.stdout or "") + "\n" + (logs2.stderr or ""))

active_url = urls2[-1] if urls2 else ""



return {"present": True, "running": True, "url": active_url}





def main():

os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

prev = {}

if os.path.exists(STATE_FILE):

try:

with open(STATE_FILE, "r", encoding="utf-8") as f:

prev = json.load(f)

except Exception:

prev = {}



cfg = load_conf()

pub_ip = get_public_ipv4()

tunnel = check_quick_tunnel()

ddns_results = []



token="[REDACTED]""CF_API_TOKEN", "")

zone_id = cfg.get("CF_ZONE_ID", "")

records = [r.strip() for r in cfg.get("CF_RECORD_NAMES", "").split(",") if r.strip()]

proxied = cfg.get("CF_PROXIED", "false").lower() == "true"



if token and zone_id and records and pub_ip:

for rec_name in records:

try:

q = cf_api_request("GET", f"/zones/{zone_id}/dns_records?type=A&name={rec_name}", token)

items = q.get("result", [])

if items:

rec = items[0]

if rec.get("content") != pub_ip:

cf_api_request(

"PUT",

f"/zones/{zone_id}/dns_records/{rec['id']}",

token,

{"type": "A", "name": rec_name, "content": pub_ip, "ttl": 120, "proxied": proxied},

)

ddns_results.append(f"`{rec_name}` → `{pub_ip}` (diperbarui)")

else:

ddns_results.append(f"`{rec_name}` → `{pub_ip}` (sesuai)")

except Exception as e:

ddns_results.append(f"`{rec_name}` → gagal ({e})")



prev_tunnel_url = prev.get("quick_tunnel", {}).get("url", "")

new_tunnel_url = tunnel.get("url", "")

if new_tunnel_url and new_tunnel_url != prev_tunnel_url and os.path.exists(NOTIFY_BIN):

subprocess.run(

[

NOTIFY_BIN,

"🌐 URL Cloudflare Quick Tunnel Aktif",

f"• **Alamat Publik Baru:** {new_tunnel_url}\n• **IP Publik Host:** `{pub_ip or '-'}`",

"3849720",

"network",

],

check=False,

)



state = {

"public_ipv4": pub_ip,

"quick_tunnel": tunnel,

"ddns_records": ddns_results,

"updated_at": int(time.time()),

}

with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:

json.dump(state, f, indent=2)

os.replace(STATE_FILE + ".tmp", STATE_FILE)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-cpu-governor.py <<<

#!/usr/bin/env python3

import glob

import json

import os

import time



STATE_FILE = "/var/lib/homelab/cpu-thermal-state.json"

MC_SLEEP_FILE = "/var/lib/homelab/mc-sleep-state.json"

BAT_STATE_FILE = "/var/lib/homelab/battery-state.json"





def read_max_cpu_temp() -> float:

temps = []

for z in glob.glob("/sys/class/thermal/thermal_zone*"):

try:

with open(os.path.join(z, "type"), "r", encoding="utf-8") as f:

ztype = f.read().strip().lower()

if any(k in ztype for k in ("x86_pkg", "acpitz", "coretemp", "tcpu", "pch")):

with open(os.path.join(z, "temp"), "r", encoding="utf-8") as f:

val = int(f.read().strip()) / 1000.0

if 15.0 <= val <= 115.0:

temps.append(val)

except Exception:

pass

if not temps:

for tfile in glob.glob("/sys/class/thermal/thermal_zone*/temp"):

try:

with open(tfile, "r", encoding="utf-8") as f:

val = int(f.read().strip()) / 1000.0

if 15.0 <= val <= 115.0:

temps.append(val)

except Exception:

pass

return round(max(temps), 1) if temps else 0.0





def write_sysfs(pattern: str, value: str):

for p in glob.glob(pattern):

try:

with open(p, "w", encoding="utf-8") as f:

f.write(value)

except Exception:

pass





def read_json(path: str) -> dict:

if os.path.exists(path):

try:

with open(path, "r", encoding="utf-8") as f:

return json.load(f)

except Exception:

pass

return {}





def main():

thermal_throttled = False

while True:

temp_c = read_max_cpu_temp()

load1 = os.getloadavg()[0]

mc_state = read_json(MC_SLEEP_FILE)

bat_state = read_json(BAT_STATE_FILE)



mc_sleeping = bool(mc_state.get("sleeping", False))

mc_players = int(mc_state.get("players_online", 0))

on_battery = bool(bat_state.get("on_battery", False))



# Histeresis pengaman suhu tinggi (>= 78°C masuk mode dingin, < 68°C kembali normal)

if temp_c >= 78.0:

thermal_throttled = True

elif temp_c > 0 and temp_c < 68.0:

thermal_throttled = False



if thermal_throttled or on_battery:

profile = "thermal_eco" if thermal_throttled else "battery_saver"

gov = "powersave"

epp = "power"

no_turbo = "1"

elif mc_players > 0 or load1 >= 1.6:

profile = "active_performance"

gov = "powersave"

epp = "balance_performance"

no_turbo = "0"

else:

profile = "idle_balanced"

gov = "powersave"

epp = "balance_power"

no_turbo = "0"



write_sysfs("/sys/devices/system/cpu/cpu*/cpufreq/scaling_governor", gov)

write_sysfs("/sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference", epp)

write_sysfs("/sys/devices/system/cpu/intel_pstate/no_turbo", no_turbo)



os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)

tmp = STATE_FILE + ".tmp"

with open(tmp, "w", encoding="utf-8") as f:

json.dump(

{

"profile": profile,

"temp_c": temp_c,

"load1": round(load1, 2),

"governor": gov,

"epp": epp,

"turbo_enabled": no_turbo == "0",

"mc_sleeping": mc_sleeping,

"updated_at": int(time.time()),

},

f,

indent=2,

)

os.replace(tmp, STATE_FILE)

time.sleep(15)





if __name__ == "__main__":

main()



>>> SCRIPT: /usr/local/bin/homelab-db-optimize.sh <<<

#!/usr/bin/env bash

set -euo pipefail



REPORT_FILE="/var/lib/homelab/db-optimize.json"

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

CFG_DIR="/etc/homelab/mariadb"

mkdir -p "$CFG_DIR" /var/lib/homelab



cat <<'CNF' > "$CFG_DIR/nc-db.cnf"

[mysqld]

innodb_buffer_pool_size = 192M

innodb_flush_log_at_trx_commit = 2

innodb_flush_method = O_DIRECT

innodb_io_capacity = 150

innodb_io_capacity_max = 300

tmp_table_size = 32M

max_heap_table_size = 32M

CNF



cat <<'CNF' > "$CFG_DIR/ptero-db.cnf"

[mysqld]

innodb_buffer_pool_size = 128M

innodb_flush_log_at_trx_commit = 2

innodb_flush_method = O_DIRECT

innodb_io_capacity = 150

innodb_io_capacity_max = 300

tmp_table_size = 24M

max_heap_table_size = 24M

CNF



START_TS=$(date +%s)

SUMMARY_LINES=()

NEED_RESTART=0



for db_cid in "nc-db" "ptero-db"; do

if ! docker ps --format '{{.Names}}' | grep -q "^${db_cid}$"; then

continue

fi



CONF_TARGET=$(docker exec "$db_cid" sh -c 'if [ -d /etc/mysql/mariadb.conf.d ]; then echo /etc/mysql/mariadb.conf.d; else echo /etc/mysql/conf.d; fi')

NEW_HASH=$(sha256sum "$CFG_DIR/${db_cid}.cnf" | awk '{print $1}')

CUR_HASH=$(docker exec "$db_cid" sh -c "sha256sum ${CONF_TARGET}/zz-homelab-hdd.cnf 2>/dev/null | awk '{print \$1}'" || true)



if [[ "$NEW_HASH" != "$CUR_HASH" ]]; then

docker cp "$CFG_DIR/${db_cid}.cnf" "${db_cid}:${CONF_TARGET}/zz-homelab-hdd.cnf"

docker restart -t 30 "$db_cid" >/dev/null

NEED_RESTART=1

sleep 4

fi



for _ in $(seq 1 15); do

if docker exec "$db_cid" sh -c '

PW="${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"

[ -z "$PW" ] && [ -r "${MARIADB_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MARIADB_ROOT_PASSWORD_FILE")

[ -z "$PW" ] && [ -r "${MYSQL_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MYSQL_ROOT_PASSWORD_FILE")

[ -n "$PW" ] && export MYSQL_PWD="$PW"

ADMIN=$(command -v mariadb-admin || command -v mysqladmin)

"$ADMIN" ping -u root --silent

' >/dev/null 2>&1; then

break

fi

sleep 2

done



if docker exec "$db_cid" sh -c '

PW="${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"

[ -z "$PW" ] && [ -r "${MARIADB_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MARIADB_ROOT_PASSWORD_FILE")

[ -z "$PW" ] && [ -r "${MYSQL_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MYSQL_ROOT_PASSWORD_FILE")

if [ -n "$PW" ]; then export MYSQL_PWD="$PW"; fi

BIN=$(command -v mariadb-check || command -v mysqlcheck)

if "$BIN" -u root --auto-repair --optimize --all-databases >/dev/null 2>&1; then

exit 0

fi

DB_USER="${MARIADB_USER:-${MYSQL_USER:-}}"

DB_PASS="[REDACTED]""

[ -z "$DB_PASS" ] && [ -r "${MARIADB_PASSWORD_FILE:-/nonexistent}" ] && DB_PASS="[REDACTED]""$MARIADB_PASSWORD_FILE")

[ -z "$DB_PASS" ] && [ -r "${MYSQL_PASSWORD_FILE:-/nonexistent}" ] && DB_PASS="[REDACTED]""$MYSQL_PASSWORD_FILE")

[ -n "$DB_USER" ] && MYSQL_PWD="$DB_PASS" "$BIN" -u "$DB_USER" --auto-repair --optimize --databases "${MARIADB_DATABASE:-${MYSQL_DATABASE:-}}" >/dev/null

'; then

SUMMARY_LINES+=("• **\`$db_cid\`**: Tuning InnoDB & optimasi tabel berhasil")

else

SUMMARY_LINES+=("• **\`$db_cid\`**: Tuning InnoDB aktif (optimasi tabel dilewati)")

fi

done



if [[ "$NEED_RESTART" -eq 1 && -x /usr/local/bin/homelab-apply-guardrails.sh ]]; then

/usr/local/bin/homelab-apply-guardrails.sh >/dev/null 2>&1 || true

fi



END_TS=$(date +%s)

DUR=$((END_TS - START_TS))



cat <<JSON > "$REPORT_FILE"

{

"duration_sec": $DUR,

"tuned_applied": $NEED_RESTART,

"updated_at": $END_TS

}

JSON



if [[ -x "$NOTIFY_BIN" && "${#SUMMARY_LINES[@]}" -gt 0 ]]; then

MSG=$(printf "%s\n• **Durasi Proses:** \`%s detik\`" "$(printf "%s\n" "${SUMMARY_LINES[@]}")" "$DUR")

"$NOTIFY_BIN" "🗄️ Optimasi Database MariaDB Selesai" "$MSG" "3849720" || true

fi



>>> SCRIPT: /usr/local/bin/homelab-ddos-guard.sh <<<

#!/usr/bin/env bash

set -euo pipefail



# Pastikan subnet aman (Tailscale & LAN) tidak pernah terkena rate-limit UFW

if ufw status | grep -q "Status: active"; then

ufw prepend allow from 100.64.0.0/10 comment "Whitelist-Tailscale" >/dev/null 2>&1 || true

ufw prepend allow from 192.168.0.0/16 comment "Whitelist-LAN" >/dev/null 2>&1 || true

ufw limit 22/tcp comment "RateLimit-SSH" >/dev/null 2>&1 || true

ufw limit 2022/tcp comment "RateLimit-Wings-SFTP" >/dev/null 2>&1 || true

fi



# Buat rantai idempoten HOMELAB-DDOS untuk menyaring banjir koneksi ke container Docker

if iptables -L DOCKER-USER -n >/dev/null 2>&1; then

iptables -N HOMELAB-DDOS 2>/dev/null || true

iptables -F HOMELAB-DDOS



# Lewati pemeriksaan untuk loopback, Tailscale, & jaringan privat

iptables -A HOMELAB-DDOS -s 127.0.0.0/8 -j RETURN

iptables -A HOMELAB-DDOS -s 100.64.0.0/10 -j RETURN

iptables -A HOMELAB-DDOS -s 10.0.0.0/8 -j RETURN

iptables -A HOMELAB-DDOS -s 172.16.0.0/12 -j RETURN

iptables -A HOMELAB-DDOS -s 192.168.0.0/16 -j RETURN



# Batasi maksimal 45 koneksi TCP aktif bersamaan per IP publik untuk HTTP/HTTPS (80,443)

iptables -A HOMELAB-DDOS -p tcp -m multiport --dports 80,443 -m connlimit --connlimit-above 45 --connlimit-mask 32 -j DROP



# Batasi maksimal 10 koneksi TCP bersamaan per IP publik untuk port Minecraft (25565)

iptables -A HOMELAB-DDOS -p tcp --dport 25565 -m connlimit --connlimit-above 10 --connlimit-mask 32 -j DROP



# Redam lonjakan paket SYN baru per IP publik (>40 paket/detik, burst 80)

iptables -A HOMELAB-DDOS -p tcp --syn -m hashlimit \

--hashlimit-above 40/sec --hashlimit-burst 80 --hashlimit-mode srcip --hashlimit-name hl_syn_flood -j DROP



iptables -A HOMELAB-DDOS -j RETURN



if ! iptables -C DOCKER-USER -j HOMELAB-DDOS >/dev/null 2>&1; then

iptables -I DOCKER-USER 1 -j HOMELAB-DDOS

fi

fi



>>> SCRIPT: /usr/local/bin/homelab-discord-notify.sh <<<

#!/usr/bin/env bash

set -euo pipefail



CONF_FILE="/etc/homelab/discord-channels.conf"

MUTE_FILE="/var/lib/homelab/maintenance-mute.json"

QUEUE_FILE="/var/lib/homelab/discord-queue.jsonl"

MUTED_LOG="/var/log/homelab-muted.log"



mkdir -p /var/lib/homelab



MODE="${1:-}"

TITLE="${1:-Notifikasi Homelab}"

DESC="${2:-}"

COLOR="${3:-3849720}"

CATEGORY="${4:-auto}"



CONF_FILE="$CONF_FILE" MUTE_FILE="$MUTE_FILE" QUEUE_FILE="$QUEUE_FILE" MUTED_LOG="$MUTED_LOG" \

MODE="$MODE" TITLE="$TITLE" DESC="$DESC" COLOR="$COLOR" CATEGORY="$CATEGORY" python3 - <<'PY'

import json, os, re, time, urllib.error, urllib.request



conf_file = os.environ["CONF_FILE"]

mute_file = os.environ["MUTE_FILE"]

queue_file = os.environ["QUEUE_FILE"]

muted_log = os.environ["MUTED_LOG"]



mode = os.environ.get("MODE", "")

title = os.environ.get("TITLE", "")

desc = os.environ.get("DESC", "")

color_raw = os.environ.get("COLOR", "3849720")

category = os.environ.get("CATEGORY", "auto").strip().lower()



try:

color = int(color_raw)

except Exception:

color = 3849720





def load_webhooks() -> dict:

cfg = {}

if os.path.exists(conf_file):

with open(conf_file, "r", encoding="utf-8") as f:

for line in f:

line = line.strip()

if not line or line.startswith("#") or "=" not in line:

continue

k, v = line.split("=", 1)

cfg[k.strip()] = v.strip().strip('"').strip("'")

default_url = cfg.get("WEBHOOK_DEFAULT", "")

return {

"default": default_url,

"critical": cfg.get("WEBHOOK_CRITICAL") or default_url,

"security": cfg.get("WEBHOOK_SECURITY") or default_url,

"network": cfg.get("WEBHOOK_NETWORK") or default_url,

"game": cfg.get("WEBHOOK_GAME") or default_url,

"system": cfg.get("WEBHOOK_SYSTEM") or default_url,

}





def detect_category(t: str, d: str) -> str:

text = f"{t} {d}".lower()

if any(k in text for k in ("darurat", "korupsi", "smart", "terputus", "gagal", "critical", "🚨")):

return "critical"

if any(k in text for k in ("fail2ban", "keamanan", "security", "ssh", "intrusi", "tambalan", "🔐")):

return "security"

if any(k in text for k in ("jaringan", "wi-fi", "wifi", "tailscale", "ddns", "cgnat", "🌐")):

return "network"

if any(k in text for k in ("minecraft", "tps", "spark", "tidur", "bangun", "whitelist", "plugin", "☀️", "💤")):

return "game"

return "system"





def is_muted(cat: str) -> tuple[bool, str]:

if not os.path.exists(mute_file):

return False, ""

try:

with open(mute_file, "r", encoding="utf-8") as f:

st = json.load(f)

until_ts = float(st.get("until_ts", 0))

if time.time() < until_ts:

mute_crit = bool(st.get("mute_critical", False))

if cat == "critical" and not mute_crit:

return False, ""

return True, str(st.get("reason", "Maintenance"))

except Exception:

pass

return False, ""





def post_webhook(url: str, payload: dict) -> bool:

if not url:

return False

body = json.dumps(payload).encode("utf-8")

req = urllib.request.Request(

url,

data=body,

headers={

"Content-Type": "application/json",

"User-Agent": "TRPL-Homelab-Notifier/2.0",

},

method="POST",

)

try:

with urllib.request.urlopen(req, timeout=8) as resp:

return 200 <= resp.status < 300

except Exception:

return False





webhooks = load_webhooks()



if mode == "--flush":

if not os.path.exists(queue_file):

raise SystemExit(0)

remaining = []

with open(queue_file, "r", encoding="utf-8") as f:

for line in f:

line = line.strip()

if not line:

continue

try:

item = json.loads(line)

cat = item.get("category", "system")

target_url = webhooks.get(cat) or webhooks.get("default", "")

if not post_webhook(target_url, item["payload"]):

remaining.append(line)

except Exception:

pass

if remaining:

with open(queue_file, "w", encoding="utf-8") as f:

f.write("\n".join(remaining) + "\n")

else:

os.remove(queue_file)

raise SystemExit(0)



if category in ("", "auto"):

category = detect_category(title, desc)



muted, reason = is_muted(category)

if muted:

with open(muted_log, "a", encoding="utf-8") as f:

f.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] [MUTED:{category}] ({reason}) {title}\n")

raise SystemExit(0)



cat_badge = {

"critical": "CRITICAL",

"security": "SECURITY",

"network": "NETWORK",

"game": "MINECRAFT",

"system": "SYSTEM",

}.get(category, "SYSTEM")



payload = {

"embeds": [

{

"title": title[:250],

"description": desc[:4000],

"color": color,

"footer": {"text": f"TRPL Homelab • Channel: {cat_badge}"},

"timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),

}

]

}



target_url = webhooks.get(category) or webhooks.get("default", "")

if target_url and not post_webhook(target_url, payload):

with open(queue_file, "a", encoding="utf-8") as f:

f.write(json.dumps({"category": category, "payload": payload}) + "\n")

PY



>>> SCRIPT: /usr/local/bin/homelab-disk-health.sh <<<

#!/usr/bin/env bash

set -euo pipefail



STATE_FILE="/var/lib/homelab/disk-health.json"

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

mkdir -p /var/lib/homelab



DISK_DEV=$(lsblk -d -n -o NAME,TYPE | awk '$2=="disk" && $1 !~ /^zram/ {print "/dev/"$1; exit}')

DISK_DEV="${DISK_DEV:-/dev/sda}"



SMART_RAW=$(smartctl -H -A "$DISK_DEV" 2>/dev/null || true)

ROOT_PCT=$(df -P / | awk 'NR==2 {gsub("%",""); print $5}')

ROOT_AVAIL=$(df -h / | awk 'NR==2 {print $4}')



CLEANED_NOTE=""

if [[ "${ROOT_PCT:-0}" -ge 85 ]]; then

docker image prune -f >/dev/null 2>&1 || true

docker builder prune -af --filter "until=72h" >/dev/null 2>&1 || true

journalctl --vacuum-size=150M >/dev/null 2>&1 || true

find /var/lib/pterodactyl/volumes -name "*.log.gz" -mtime +14 -delete 2>/dev/null || true

NEW_PCT=$(df -P / | awk 'NR==2 {gsub("%",""); print $5}')

CLEANED_NOTE="Pembersihan otomatis dijalankan: penggunaan disk ${ROOT_PCT}% -> ${NEW_PCT}%."

ROOT_PCT="$NEW_PCT"

fi



SMART_RAW="$SMART_RAW" DISK_DEV="$DISK_DEV" ROOT_PCT="$ROOT_PCT" ROOT_AVAIL="$ROOT_AVAIL" CLEANED_NOTE="$CLEANED_NOTE" NOTIFY_BIN="$NOTIFY_BIN" STATE_FILE="$STATE_FILE" python3 - <<'PY'

import json, os, re, subprocess, time



raw = os.environ.get("SMART_RAW", "")

dev = os.environ.get("DISK_DEV", "/dev/sda")

root_pct = int(os.environ.get("ROOT_PCT", "0") or 0)

root_avail = os.environ.get("ROOT_AVAIL", "-")

cleaned_note = os.environ.get("CLEANED_NOTE", "").strip()

notify_bin = os.environ.get("NOTIFY_BIN", "")

state_file = os.environ.get("STATE_FILE", "")



health_ok = ("PASSED" in raw) or ("OK" in raw)

attrs = {}

for line in raw.splitlines():

m = re.match(r'^\s*(\d+)\s+(\S+)\s+\S+\s+\d+\s+\d+\s+\d+\s+\S+\s+\S+\s+\S+\s+(\d+)', line)

if m:

attrs[int(m.group(1))] = int(m.group(3))



temp_c = attrs.get(194) or attrs.get(190) or 0

realloc = attrs.get(5, 0)

pending = attrs.get(197, 0)

uncorr = attrs.get(198, 0)

poh = attrs.get(9, 0)



data = {

"device": dev,

"smart_passed": health_ok,

"temp_c": temp_c,

"reallocated_sectors": realloc,

"pending_sectors": pending,

"uncorrectable_sectors": uncorr,

"power_on_hours": poh,

"root_used_pct": root_pct,

"root_avail": root_avail,

"updated_at": int(time.time()),

}



with open(state_file + ".tmp", "w", encoding="utf-8") as f:

json.dump(data, f, indent=2)

os.replace(state_file + ".tmp", state_file)



alerts = []

if not health_ok:

alerts.append("Status SMART melaporkan **FAILED / WARNING**!")

if temp_c >= 48:

alerts.append(f"Suhu HDD tinggi: **`{temp_c}°C`** (batas aman < 48°C).")

if realloc > 0 or pending > 0 or uncorr > 0:

alerts.append(f"Terdeteksi sektor bermasalah — Reallocated: `{realloc}`, Pending: `{pending}`, Uncorrectable: `{uncorr}`.")

if cleaned_note:

alerts.append(cleaned_note)



if alerts and os.path.exists(notify_bin):

desc = (

f"• **Perangkat:** `{dev}` (Power-On: `{poh} jam`)\n"

f"• **Kapasitas Root (`/`):** Terpakai `{root_pct}%` (Sisa `{root_avail}`)\n"

+ "\n".join(f"• {a}" for a in alerts)

)

color = 15158332 if (not health_ok or realloc > 0 or pending > 0) else 16098851

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 45 dari 151
FILE-INI          : part_045_dari_151.md
KATA-GLOBAL       : #177,140 s.d. #181,150 dari 650,101 kata
SHA256-ISI        : 28463e05fb99
ID-KELUAR         : [BATAS-045]  --> cocokkan dengan ID-MASUK di awal part_046_dari_151.md
BERLANJUT-KE      : part_046_dari_151.md (dimulai di kata global #181,151)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... = 15158332 if (not health_ok or realloc > 0 or pending > 0) else 16098851"
AWAL-BAGIAN-BARU  : "subprocess.run([notify_bin, "💽 Peringatan Kesehatan & Kapasitas HDD", desc, str(color)], check=False) PY >>> SCRIPT: /usr/local/bin/homelab-docker-maintenance.sh <<< ..."
=============================================================== -->
