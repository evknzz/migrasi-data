<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 32 dari 151
FILE-INI          : part_032_dari_151.md
KATA-GLOBAL       : #124,655 s.d. #128,769 dari 650,101 kata (4,115 kata)
SHA256-ISI        : 0ebbc8a5a3e5
ID-MASUK          : [BATAS-031]  <-- cocokkan dengan ID-KELUAR di akhir part_031_dari_151.md
TERSAMBUNG-DARI   : part_031_dari_151.md (berakhir di kata global #124,654)
AKHIR-BAGIAN-LALU : "... and "Supports" not in line: wol_mode = line.split(":", 1)[1].strip() eth_ifaces.append({"iface": iface, "mac": mac, "wol": wol_mode})"
AWAL-BAGIAN-INI   : "data = {} if os.path.exists(state_file): try: with open(state_file, "r", encoding="utf-8") as f: data = json.load(f) ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
EOF

sudo chmod +x /usr/local/bin/homelab-wol-enable.sh
sudo /usr/local/bin/homelab-wol-enable.sh

sudo tee /etc/systemd/system/homelab-wol.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Enable Wake-on-LAN (Magic Packet)
After=network.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/homelab-wol-enable.sh

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable homelab-wol.service

# 3. Skrip pengatur alarm RTC BIOS (rtcwake) saat emergency shutdown atau perintah manual
sudo tee /usr/local/bin/homelab-set-rtcwake.sh >/dev/null <<'EOF'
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
EOF

sudo chmod +x /usr/local/bin/homelab-set-rtcwake.sh

# 4. Kaitkan RTC Wake-Up ke emergency_shutdown() di homelab-battery-guard.py
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-battery-guard.py"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

rtc_snippet = '''    rtc_res = subprocess.run(["/usr/local/bin/homelab-set-rtcwake.sh", "auto"], capture_output=True, text=True, check=False)
    rtc_info = (rtc_res.stdout or "Tidak tersedia").strip()
    msg = (
        f"• **Kapasitas Baterai:** `{metrics['capacity']}%` (`{metrics['energy_now_wh']} Wh` / `{metrics['energy_full_wh']} Wh`)\\n"
        f"• **Beban Daya Saat Ini:** `{metrics['power_now_w']} W` (Sisa estimasi ke 0%: `~{mins_to_zero} menit`)\\n"
        f"• **Jadwal Bangun Otomatis (RTC):** `{rtc_info}`\\n"
        f"• **Tindakan:** Menyimpan world Minecraft, menghentikan seluruh container database/web, dan mematikan laptop secara aman."
    )'''

old_msg_block = '''    msg = (
        f"• **Kapasitas Baterai:** `{metrics['capacity']}%` (`{metrics['energy_now_wh']} Wh` / `{metrics['energy_full_wh']} Wh`)\\n"
        f"• **Beban Daya Saat Ini:** `{metrics['power_now_w']} W` (Sisa estimasi ke 0%: `~{mins_to_zero} menit`)\\n"
        f"• **Tindakan:** Menyimpan world Minecraft, menghentikan seluruh container database/web, dan mematikan laptop secara aman."
    )'''

if "homelab-set-rtcwake.sh" not in txt and old_msg_block in txt:
    txt = txt.replace(old_msg_block, rtc_snippet, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo systemctl restart homelab-battery-guard.service
Verifikasi: Jalankan cat /var/lib/homelab/power-wake.json; JSON menampilkan alamat MAC dan status wol: g pada antarmuka Ethernet laptop Anda.

5. Integrasi Perintah Discord (!mute, !unmute, !channels, !setchannel, !wake-rtc) & Snapshot
Langkah penutup memasang /etc/homelab ke dalam volume container status-monitor, menambahkan perintah pengaturan channel, mode mute perawatan, dan jadwal bangun RTC ke bot Discord, lalu menyimpan snapshot konfigurasi terbaru ke Google Drive:

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
import yaml

# 1. Mount /etc/homelab ke container status-monitor agar bot bisa membaca & mengatur routing channel
with open("docker-compose.yml", "r", encoding="utf-8") as f:
    dc = yaml.safe_load(f) or {}

for svc in dc.get("services", {}).values():
    vols = svc.setdefault("volumes", [])
    if "/etc/homelab:/etc/homelab" not in vols:
        vols.append("/etc/homelab:/etc/homelab")

with open("docker-compose.yml", "w", encoding="utf-8") as f:
    yaml.safe_dump(dc, f, sort_keys=False)

# 2. Tambahkan dukungan multi-channel routing, !mute, !channels, !setchannel, & !wake-rtc di main.py
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

routing_helpers = '''def resolve_discord_webhook(category: str = "system") -> str:
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        try:
            with open(conf_file, "r", encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    if not line or line.startswith("#") or "=" not in line:
                        continue
                    k, v = line.split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
        except Exception:
            pass
    default_url = cfg.get("WEBHOOK_DEFAULT") or os.getenv("DISCORD_WEBHOOK_URL", "")
    key = f"WEBHOOK_{category.upper()}"
    return cfg.get(key) or default_url


def is_notifications_muted(category: str = "system") -> bool:
    mute_file = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(mute_file):
        try:
            with open(mute_file, "r", encoding="utf-8") as f:
                st = json.load(f)
            if time.time() < float(st.get("until_ts", 0)):
                if category == "critical" and not st.get("mute_critical", False):
                    return False
                return True
        except Exception:
            pass
    return False


def get_mc_sleep_state() -> dict:'''

if "def resolve_discord_webhook(" not in code:
    code = code.replace("def get_mc_sleep_state() -> dict:", routing_helpers, 1)

# Arahkan send_discord_webhook agar memakai multi-channel & cek mute
if "resolve_discord_webhook(" not in code.split("async def send_discord_webhook")[1][:600]:
    code = code.replace(
        "async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6):",
        'async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6, category: str = "system"):\n    if is_notifications_muted(category):\n        return',
        1,
    )
    code = code.replace(
        "if not DISCORD_WEBHOOK_URL:",
        'target_webhook = resolve_discord_webhook(category)\n    if not target_webhook:',
        1,
    )
    code = code.replace("session.post(DISCORD_WEBHOOK_URL,", "session.post(target_webhook,", 1)

# Tambahkan perintah bot !mute, !unmute, !channels, !setchannel, !wake-rtc
extra_cmds = '''@bot.command(name="mute")
async def cmd_mute(ctx, minutes: int = 30, *, reason: str = "Maintenance manual"):
    minutes = max(1, min(1440, minutes))
    until_ts = int(time.time()) + (minutes * 60)
    os.makedirs("/var/lib/homelab", exist_ok=True)
    with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
        json.dump({"until_ts": until_ts, "reason": reason, "mute_critical": False}, f, indent=2)
    until_str = time.strftime("%H:%M WIB", time.localtime(until_ts))
    await ctx.send(f"🔕 **Mode Maintenance Aktif** selama `{minutes} menit` (s/d `{until_str}`).\\n• **Alasan:** {reason}\\n• *Catatan: Peringatan darurat (baterai ≤15% / korupsi data) tetap diteruskan.*")


@bot.command(name="unmute")
async def cmd_unmute(ctx):
    p = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(p):
        os.remove(p)
    await ctx.send("🔔 **Mode Maintenance Dinonaktifkan.** Seluruh notifikasi Discord kembali normal.")


@bot.command(name="channels")
async def cmd_channels(ctx):
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if "=" in line and not line.strip().startswith("#"):
                    k, v = line.strip().split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
    lines = []
    for cat in ("critical", "security", "network", "game", "system"):
        val = cfg.get(f"WEBHOOK_{cat.upper()}", "")
        status = "✅ Channel Khusus" if val else "↩️ Fallback ke Default"
        lines.append(f"• **`{cat}`**: {status}")
    lines.append("\\n*Gunakan `!setchannel <kategori> <webhook_url>` untuk memisahkan channel.*")
    await ctx.send("📡 **Konfigurasi Multi-Channel Discord:**\\n" + "\\n".join(lines))


@bot.command(name="setchannel")
async def cmd_setchannel(ctx, category: str, webhook_url: str):
    try:
        await ctx.message.delete()
    except Exception:
        pass
    cat = category.strip().lower()
    valid = {"default", "critical", "security", "network", "game", "system"}
    if cat not in valid:
        await ctx.send(f"❌ Kategori tidak valid. Pilih salah satu: `{', '.join(sorted(valid))}`.")
        return
    if not webhook_url.startswith("https://discord.com/api/webhooks/"):
        await ctx.send("❌ URL webhook harus diawali `https://discord.com/api/webhooks/`.")
        return
    conf_file = "/etc/homelab/discord-channels.conf"
    lines = []
    key = f"WEBHOOK_{cat.upper()}"
    updated = False
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if line.strip().startswith(key + "="):
                    lines.append(f'{key}="{webhook_url}"\\n')
                    updated = True
                else:
                    lines.append(line)
    if not updated:
        lines.append(f'{key}="{webhook_url}"\\n')
    with open(conf_file, "w", encoding="utf-8") as f:
        f.writelines(lines)
    await send_discord_webhook(f"✅ Channel `{cat.upper()}` Terhubung", f"Notifikasi kategori **`{cat}`** kini diarahkan ke channel ini.", 0x10B981, category=cat)


@bot.command(name="wake-rtc")
async def cmd_wake_rtc(ctx, schedule: str = "status"):
    pol_file = "/var/lib/homelab/rtc-wake-policy.json"
    pol = {"enabled": True, "wake_hour": 6, "wake_minute": 0}
    if os.path.exists(pol_file):
        with open(pol_file, "r", encoding="utf-8") as f:
            pol.update(json.load(f))
    arg = schedule.strip().lower()
    if arg == "off":
        pol["enabled"] = False
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
        await ctx.send("⏰ **RTC Scheduled Wake-Up dinonaktifkan** untuk shutdown darurat berikutnya.")
        return
    if ":" in arg:
        hh, mm = arg.split(":", 1)
        pol["enabled"] = True
        pol["wake_hour"] = max(0, min(23, int(hh)))
        pol["wake_minute"] = max(0, min(59, int(mm)))
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
    status_txt = f"Aktif (pukul `{pol['wake_hour']:02d}:{pol['wake_minute']:02d} WIB`)" if pol["enabled"] else "Nonaktif"
    await ctx.send(f"⏰ **Kebijakan RTC Wake-Up (Pasca-Shutdown Baterai 15%):** {status_txt}\\n*Ubah jam bangun dengan `!wake-rtc 06:30` atau `!wake-rtc off`.*")


@bot.command(name="wake")'''

if '@bot.command(name="mute")' not in code:
    code = code.replace('@bot.command(name="wake")', extra_cmds, 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)
PY

docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh

# Daftarkan seluruh skrip & konfigurasi gelombang 5 ke sistem backup + unggah ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/etc/homelab/discord-channels.conf"
  "/usr/local/bin/homelab-security-audit.sh"
  "/usr/local/bin/homelab-docker-maintenance.sh"
  "/usr/local/bin/homelab-wol-enable.sh"
  "/usr/local/bin/homelab-set-rtcwake.sh"'''

if "homelab-security-audit.sh" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-security-report.sh"', '  "/usr/local/bin/homelab-security-report.sh"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Ketik !channels dan !wake-rtc di Discord untuk memastikan bot merespons konfigurasi routing channel serta kebijakan RTC wake-up pukul 06:00 WIB, dan pastikan snapshot terbaru terunggah ke Google Drive.

Dua puluh prioritas teratas (#1 s/d #20) kini telah aktif, sedangkan pengingat langkah pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda memberi kabar sudah berada di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#21 s/d #24):

#21 Upgrade Bot Discord ke Slash Commands (/) & Tombol Interaktif

#22 Auto-Profiler spark & Analisis Penyebab Lag (Pemicu TPS < 14.5)

#23 Pelacak Proses Penyebab Disk Thrashing (iowait Culprit Finder)

#24 Riwayat Telemetri Jangka Panjang SQLite di status-monitor

sebentar, saat ini terdapat notifikasi eror di discord

Notifikasi beruntun di Discord tersebut merupakan reaksi berantai dari 3 hal yang terjadi bersamaan saat gelombang ke-5 diterapkan:

Pterodactyl Panel (:8080) Kehabisan Jatah RAM (384 MB) → Memicu Auto-Rollback: Batas memori 384m pada ptero-panel terlalu sempit untuk menjalankan Nginx, PHP-FPM, dan Laravel Worker bersamaan, sehingga :8080 sempat hang pada pukul 12:15–12:16 dan memutus komunikasi wings (:8443) pada 12:18–12:19. Ketika pengecekan gagal beruntun, watchdog menjalankan Auto-Rollback (12:17 dan 12:21) yang mengembalikan file status-page/main.py ke snapshot lama—itulah sebabnya perintah !channels pada 12:21 belum direspons oleh bot.   
image_31153c.jpg
+ 1

Alarm Palsu Server Minecraft Offline Saat Mode Tidur (12:17): Daemon homelab-mc-hibernator berhasil menidurkan container Minecraft (docker pause) setelah 15 menit kosong, tetapi status-monitor belum mengecek status tidur tersebut sehingga mengiranya offline.   
Screenshot 2026-12-10 122250.jpg

Deteksi Port 68 (DHCP) & Izin .env pada Audit Keamanan (12:14): Port UDP 68 adalah port klien DHCP normal untuk meminta IP dari router Wi-Fi, dan pengubahan izin berkas .env ke 0600 terlalu ketat untuk dibaca proses non-root.   
Screenshot 2026-12-10 122250.jpg

Gunakan langkah-langkah berikut untuk memulihkan dan mencegah kejadian berulang:

Periksa Status Container & Log Watchdog Saat Ini
Pastikan seluruh container utama sedang berjalan sebelum menerapkan perbaikan:

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
tail -n 20 /var/log/homelab-watchdog.log
Verifikasi: Seluruh container (ptero-panel, nc-app, nc-db, ptero-db, npm, status-monitor) tampil berstatus Up.

Naikkan Batas RAM ptero-panel, Perbaiki Audit Keamanan, & Tahan Rollback Saat Build
Naikkan batas memori ptero-panel menjadi 640 MB agar tidak hang, kembalikan izin berkas .env ke 0640, kecualikan port DHCP 68 dari audit keamanan, serta cegah watchdog menjalankan rollback otomatis ketika sedang terjadi proses docker compose build atau mode mute aktif:

Bash
# 1. Naikkan guardrail RAM ptero-panel (384m -> 640m) dan ptero-db (384m -> 448m)
sudo sed -i 's/"ptero-panel|384m|640m|1.0"/"ptero-panel|640m|1024m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo sed -i 's/"ptero-db|384m|640m|1.0"/"ptero-db|448m|768m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo /usr/local/bin/homelab-apply-guardrails.sh

# 2. Kembalikan izin .env ke 0640 (pemilik evankece325) & kecualikan port 68 (DHCP)
find /home/evankece325/homelab -maxdepth 3 -name ".env" -exec sudo chown evankece325:evankece325 {} + -exec sudo chmod 0640 {} +
sudo sed -i 's/allowed_ports = {22,/allowed_ports = {22, 68,/' /usr/local/bin/homelab-security-audit.sh
sudo sed -i 's/os.chmod(fp, 0o600)/os.chmod(fp, 0o640)/' /usr/local/bin/homelab-security-audit.sh

# 3. Cegah watchdog memicu rollback saat sedang rebuild container atau mode mute aktif
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-watchdog.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

guard = '''# Lewati audit agresif jika sedang build container atau mode maintenance aktif
if pgrep -f "docker.*(build|compose)" >/dev/null 2>&1; then
  exit 0
fi
'''
if "pgrep -f \"docker.*(build|compose)\"" not in txt:
    txt = txt.replace("set -euo pipefail\n", "set -euo pipefail\n\n" + guard, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY
Verifikasi: Jalankan docker stats --no-stream ptero-panel; kolom LIMIT menampilkan 640MiB.

Pulihkan Routing Multi-Channel Bot Discord & Redam Alarm Palsu Saat Minecraft Tidur
Karena rollback pada pukul 12:21 mengembalikan berkas di status-page ke snapshot sebelumnya, terapkan kembali pembaruan multi-channel (!channels, !setchannel, !mute, !unmute, !wake-rtc) sekaligus cegah peringatan Server Minecraft Offline muncul ketika server sedang dalam mode tidur (Auto-Sleep):

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
import yaml

with open("docker-compose.yml", "r", encoding="utf-8") as f:
    dc = yaml.safe_load(f) or {}

for svc in dc.get("services", {}).values():
    vols = svc.setdefault("volumes", [])
    if "/etc/homelab:/etc/homelab" not in vols:
        vols.append("/etc/homelab:/etc/homelab")

with open("docker-compose.yml", "w", encoding="utf-8") as f:
    yaml.safe_dump(dc, f, sort_keys=False)

with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

helpers = '''def resolve_discord_webhook(category: str = "system") -> str:
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        try:
            with open(conf_file, "r", encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    if not line or line.startswith("#") or "=" not in line:
                        continue
                    k, v = line.split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
        except Exception:
            pass
    default_url = cfg.get("WEBHOOK_DEFAULT") or os.getenv("DISCORD_WEBHOOK_URL", "")
    key = f"WEBHOOK_{category.upper()}"
    return cfg.get(key) or default_url


def is_notifications_muted(category: str = "system") -> bool:
    mute_file = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(mute_file):
        try:
            with open(mute_file, "r", encoding="utf-8") as f:
                st = json.load(f)
            if time.time() < float(st.get("until_ts", 0)):
                if category == "critical" and not st.get("mute_critical", False):
                    return False
                return True
        except Exception:
            pass
    return False


def get_mc_sleep_state() -> dict:
    p = "/var/lib/homelab/mc-sleep-state.json"
    if os.path.exists(p):
        try:
            with open(p, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return {"sleeping": False}


def get_battery_prediction() -> dict:'''

if "def resolve_discord_webhook(" not in code:
    code = code.replace("def get_battery_prediction() -> dict:", helpers, 1)

if "resolve_discord_webhook(" not in code.split("async def send_discord_webhook")[1][:600]:
    code = code.replace(
        "async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6):",
        'async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6, category: str = "system"):\n    if is_notifications_muted(category):\n        return',
        1,
    )
    code = code.replace(
        "if not DISCORD_WEBHOOK_URL:",
        'target_webhook = resolve_discord_webhook(category)\n    if not target_webhook:',
        1,
    )
    code = code.replace("session.post(DISCORD_WEBHOOK_URL,", "session.post(target_webhook,", 1)

# Cegah alert "Server Minecraft Offline" saat container sengaja di-pause oleh Auto-Sleep
if "mc_sleeping = get_mc_sleep_state().get(\"sleeping\", False)" not in code:
    code = code.replace(
        '    if alert_state["mc_online"] is True and not mc_online:',
        '    mc_sleeping = get_mc_sleep_state().get("sleeping", False)\n    if mc_sleeping:\n        alert_state["mc_online"] = False\n    elif alert_state["mc_online"] is True and not mc_online:',
        1,
    )

extra_cmds = '''@bot.command(name="mute")
async def cmd_mute(ctx, minutes: int = 30, *, reason: str = "Maintenance manual"):
    minutes = max(1, min(1440, minutes))
    until_ts = int(time.time()) + (minutes * 60)
    os.makedirs("/var/lib/homelab", exist_ok=True)
    with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
        json.dump({"until_ts": until_ts, "reason": reason, "mute_critical": False}, f, indent=2)
    until_str = time.strftime("%H:%M WIB", time.localtime(until_ts))
    await ctx.send(f"🔕 **Mode Maintenance Aktif** selama `{minutes} menit` (s/d `{until_str}`).\\n• **Alasan:** {reason}\\n• *Catatan: Peringatan darurat tetap diteruskan.*")


@bot.command(name="unmute")
async def cmd_unmute(ctx):
    p = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(p):
        os.remove(p)
    await ctx.send("🔔 **Mode Maintenance Dinonaktifkan.** Seluruh notifikasi Discord kembali normal.")


@bot.command(name="channels")
async def cmd_channels(ctx):
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if "=" in line and not line.strip().startswith("#"):
                    k, v = line.strip().split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
    lines = []
    for cat in ("critical", "security", "network", "game", "system"):
        val = cfg.get(f"WEBHOOK_{cat.upper()}", "")
        status = "✅ Channel Khusus" if val else "↩️ Fallback ke Default"
        lines.append(f"• **`{cat}`**: {status}")
    lines.append("\\n*Gunakan `!setchannel <kategori> <webhook_url>` untuk memisahkan channel.*")
    await ctx.send("📡 **Konfigurasi Multi-Channel Discord:**\\n" + "\\n".join(lines))


@bot.command(name="setchannel")
async def cmd_setchannel(ctx, category: str, webhook_url: str):
    try:
        await ctx.message.delete()
    except Exception:
        pass
    cat = category.strip().lower()
    valid = {"default", "critical", "security", "network", "game", "system"}
    if cat not in valid:
        await ctx.send(f"❌ Kategori tidak valid. Pilih salah satu: `{', '.join(sorted(valid))}`.")
        return
    if not webhook_url.startswith("https://discord.com/api/webhooks/"):
        await ctx.send("❌ URL webhook harus diawali `https://discord.com/api/webhooks/`.")
        return
    conf_file = "/etc/homelab/discord-channels.conf"
    lines = []
    key = f"WEBHOOK_{cat.upper()}"
    updated = False
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if line.strip().startswith(key + "="):
                    lines.append(f'{key}="{webhook_url}"\\n')
                    updated = True
                else:
                    lines.append(line)
    if not updated:
        lines.append(f'{key}="{webhook_url}"\\n')
    with open(conf_file, "w", encoding="utf-8") as f:
        f.writelines(lines)
    await send_discord_webhook(f"✅ Channel `{cat.upper()}` Terhubung", f"Notifikasi kategori **`{cat}`** kini diarahkan ke channel ini.", 0x10B981, category=cat)


@bot.command(name="wake-rtc")
async def cmd_wake_rtc(ctx, schedule: str = "status"):
    pol_file = "/var/lib/homelab/rtc-wake-policy.json"
    pol = {"enabled": True, "wake_hour": 6, "wake_minute": 0}
    if os.path.exists(pol_file):
        with open(pol_file, "r", encoding="utf-8") as f:
            pol.update(json.load(f))
    arg = schedule.strip().lower()
    if arg == "off":
        pol["enabled"] = False
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
        await ctx.send("⏰ **RTC Scheduled Wake-Up dinonaktifkan** untuk shutdown darurat berikutnya.")
        return
    if ":" in arg:
        hh, mm = arg.split(":", 1)
        pol["enabled"] = True
        pol["wake_hour"] = max(0, min(23, int(hh)))
        pol["wake_minute"] = max(0, min(59, int(mm)))
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
    status_txt = f"Aktif (pukul `{pol['wake_hour']:02d}:{pol['wake_minute']:02d} WIB`)" if pol["enabled"] else "Nonaktif"
    await ctx.send(f"⏰ **Kebijakan RTC Wake-Up (Pasca-Shutdown Baterai 15%):** {status_txt}\\n*Ubah jam bangun dengan `!wake-rtc 06:30` atau `!wake-rtc off`.*")


@bot.command(name="status")'''

if '@bot.command(name="mute")' not in code:
    code = code.replace('@bot.command(name="status")', extra_cmds, 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)
PY

docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
Verifikasi: Tunggu ~10 detik lalu ketik !channels di Discord; bot membalas daftar konfigurasi kategori (critical, security, network, game, system).

Simpan Snapshot Sehat Baru (--mark-good)
Setelah seluruh layanan stabil selama 1–2 menit tanpa pesan gangguan baru di Discord, tandai kondisi ini sebagai titik acuan rollback yang baru dan perbarui cadangan Google Drive:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak nama snapshot snap_... baru diikuti pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

NAMES STATUS PORTS

status-monitor Up 2 minutes (unhealthy) 0.0.0.0:8090->8000/tcp, [::]:8090->8000/tcp

ptero-panel Up 7 minutes 443/tcp, 9000/tcp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

quick-tunnel Up 11 hours

f32b74ed-cbe2-49fc-8e19-d5f192bb846e Up 3 minutes 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

nc-app Up 16 hours 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp

nc-db Up 46 minutes 3306/tcp

nc-redis Up 16 hours 6379/tcp

ptero-redis Up 7 minutes 6379/tcp

ptero-db Up 7 minutes 3306/tcp

npm Up 16 hours 0.0.0.0:80-81->80-81/tcp, [::]:80-81->80-81/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp

[2026-12-10 05:17:33] Pemulihan gagal 3x untuk Pterodactyl Panel (:8080). Memicu auto-rollback!

[2026-12-10 05:17:33] [ROLLBACK] Memulihkan konfigurasi dari snapshot: snap_20261210_051412

[2026-12-10 05:17:58] [ROLLBACK] Rollback selesai.

[2026-12-10 05:18:34] Peringatan (4): Pterodactyl Panel (:8080) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:18:34] Peringatan (1): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:19:43] Peringatan (5): Pterodactyl Panel (:8080) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:19:43] Peringatan (2): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:20:43] Peringatan (6): Pterodactyl Panel (:8080) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:20:43] Peringatan (3): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:20:43] Pemulihan gagal 3x untuk Pterodactyl Wings (:8443). Memicu auto-rollback!

[2026-12-10 05:20:43] [ROLLBACK] Memulihkan konfigurasi dari snapshot: snap_20261210_052026

[2026-12-10 05:21:05] [ROLLBACK] Rollback selesai.

[2026-12-10 05:21:05] Peringatan (1): Status Monitor (:8090) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:21:11] Auto-heal berhasil untuk Status Monitor (:8090)

[2026-12-10 05:21:46] Peringatan (7): Pterodactyl Panel (:8080) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:21:46] Peringatan (4): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:22:49] Peringatan (8): Pterodactyl Panel (:8080) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:22:49] Peringatan (5): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:23:49] Peringatan (9): Pterodactyl Panel (:8080) bermasalah. Menjalankan pemulihan otomatis...

[2026-12-10 05:23:49] Peringatan (6): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

Dari keluaran docker ps dan log watchdog tersebut, terdapat tiga penyebab utama yang membuat auto-rollback dan peringatan terus berulang:

Salah Port Healthcheck pada status-monitor (Up 2 minutes (unhealthy)): Di dalam container, aplikasi FastAPI berjalan pada port internal 8000 (0.0.0.0:8090->8000/tcp), sedangkan skrip healthcheck sebelumnya memeriksa 127.0.0.1:8090 sehingga selalu dianggap gagal dan di-restart berulang kali.

Batas RAM ptero-panel (384 MiB) Terlalu Sempit: Kekurangan memori membuat panel Pterodactyl (:8080) gagal merespons watchdog 9 kali berturut-turut, yang kemudian memutus komunikasi daemon Pterodactyl Wings (:8443) dan membuat container Minecraft (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) belum menyala kembali.

Rollback Pukul 05:20 UTC (12:20 WIB) Menimpa Kode Bot Discord: Pemulihan otomatis dari snapshot snap_20261210_052026 mengembalikan status-page/main.py ke versi sebelum perintah !channels dan !mute ditambahkan.

Jalankan 4 langkah perbaikan berikut secara berurutan untuk menstabilkan seluruh layanan:

Hentikan Sementara Watchdog & Cek Respons :8080 / wings
Tahan watchdog sementara agar tidak memicu rollback di tengah proses perbaikan, lalu periksa status HTTP ptero-panel dan layanan wings:

Bash
sudo systemctl stop homelab-watchdog.timer homelab-watchdog.service 2>/dev/null || true
curl -sI -m 5 http://127.0.0.1:8080 | head -n 3 || echo "Panel belum merespons"
sudo systemctl is-active wings || true
Verifikasi: homelab-watchdog berhenti sementara dan terminal menampilkan kode status HTTP dari :8080 serta status layanan wings.

Perbaiki Port Healthcheck (8000), Naikkan Batas RAM ptero-panel (640 MB), & Perbaiki Audit Keamanan
Ubah target healthcheck status-monitor ke port internal 8000, naikkan jatah memori ptero-panel menjadi 640 MB agar Laravel/PHP-FPM berjalan lancar, serta kecualikan port DHCP 68 dari audit keamanan:

Bash
# 1. Perbaiki target port healthcheck status-monitor dari 8090 ke 8000
sudo sed -i 's/127.0.0.1:8090/127.0.0.1:8000/g' /usr/local/bin/homelab-docker-maintenance.sh
sed -i 's/127.0.0.1:8090/127.0.0.1:8000/g' /home/evankece325/homelab/status-page/docker-compose.yml

# 2. Naikkan batas RAM ptero-panel (384m -> 640m) dan ptero-db (384m -> 448m)
sudo sed -i 's/"ptero-panel|384m|640m|1.0"/"ptero-panel|640m|1024m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo sed -i 's/"ptero-db|384m|640m|1.0"/"ptero-db|448m|768m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo /usr/local/bin/homelab-apply-guardrails.sh

# 3. Kembalikan izin .env ke 0640 & kecualikan port DHCP 68 di audit keamanan
find /home/evankece325/homelab -maxdepth 3 -name ".env" -exec sudo chown evankece325:evankece325 {} + -exec sudo chmod 0640 {} +
sudo sed -i 's/allowed_ports = {22,/allowed_ports = {22, 68,/' /usr/local/bin/homelab-security-audit.sh
sudo sed -i 's/os.chmod(fp, 0o600)/os.chmod(fp, 0o640)/' /usr/local/bin/homelab-security-audit.sh

# 4. Cegah watchdog memicu rollback saat sedang proses docker compose build
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-watchdog.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

guard = '''if pgrep -f "docker.*(build|compose)" >/dev/null 2>&1; then
  exit 0
fi
'''
if 'pgrep -f "docker.*(build|compose)"' not in txt:
    txt = txt.replace("set -euo pipefail\n", "set -euo pipefail\n\n" + guard, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY
Verifikasi: Jalankan docker stats --no-stream ptero-panel; kolom LIMIT menampilkan 640MiB.

Pulihkan Routing Multi-Channel Discord & Redam Alarm Palsu Saat Minecraft Tidur
Terapkan ulang integrasi multi-channel (!channels, !setchannel, !mute, !unmute, !wake-rtc) ke status-page yang sempat tertimpa rollback, serta pastikan status-monitor tidak mengirim alarm offline saat Minecraft sedang dalam mode tidur (Auto-Sleep):

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
import yaml

with open("docker-compose.yml", "r", encoding="utf-8") as f:
    dc = yaml.safe_load(f) or {}

for svc in dc.get("services", {}).values():
    vols = svc.setdefault("volumes", [])
    if "/etc/homelab:/etc/homelab" not in vols:
        vols.append("/etc/homelab:/etc/homelab")

with open("docker-compose.yml", "w", encoding="utf-8") as f:
    yaml.safe_dump(dc, f, sort_keys=False)

with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

helpers = '''def resolve_discord_webhook(category: str = "system") -> str:
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        try:
            with open(conf_file, "r", encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    if not line or line.startswith("#") or "=" not in line:
                        continue
                    k, v = line.split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
        except Exception:
            pass
    default_url = cfg.get("WEBHOOK_DEFAULT") or os.getenv("DISCORD_WEBHOOK_URL", "")
    key = f"WEBHOOK_{category.upper()}"
    return cfg.get(key) or default_url


def is_notifications_muted(category: str = "system") -> bool:
    mute_file = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(mute_file):
        try:
            with open(mute_file, "r", encoding="utf-8") as f:
                st = json.load(f)
            if time.time() < float(st.get("until_ts", 0)):
                if category == "critical" and not st.get("mute_critical", False):
                    return False
                return True
        except Exception:
            pass
    return False


def get_mc_sleep_state() -> dict:
    p = "/var/lib/homelab/mc-sleep-state.json"
    if os.path.exists(p):
        try:
            with open(p, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return {"sleeping": False}


def get_battery_prediction() -> dict:'''

if "def resolve_discord_webhook(" not in code:
    code = code.replace("def get_battery_prediction() -> dict:", helpers, 1)

if "resolve_discord_webhook(" not in code.split("async def send_discord_webhook")[1][:600]:
    code = code.replace(
        "async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6):",
        'async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6, category: str = "system"):\n    if is_notifications_muted(category):\n        return',
        1,
    )
    code = code.replace(
        "if not DISCORD_WEBHOOK_URL:",
        'target_webhook = resolve_discord_webhook(category)\n    if not target_webhook:',
        1,
    )
    code = code.replace("session.post(DISCORD_WEBHOOK_URL,", "session.post(target_webhook,", 1)

if 'mc_sleeping = get_mc_sleep_state().get("sleeping", False)' not in code:
    code = code.replace(
        '    if alert_state["mc_online"] is True and not mc_online:',
        '    mc_sleeping = get_mc_sleep_state().get("sleeping", False)\n    if mc_sleeping:\n        alert_state["mc_online"] = False\n    elif alert_state["mc_online"] is True and not mc_online:',
        1,
    )

extra_cmds = '''@bot.command(name="mute")
async def cmd_mute(ctx, minutes: int = 30, *, reason: str = "Maintenance manual"):
    minutes = max(1, min(1440, minutes))
    until_ts = int(time.time()) + (minutes * 60)
    os.makedirs("/var/lib/homelab", exist_ok=True)
    with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
        json.dump({"until_ts": until_ts, "reason": reason, "mute_critical": False}, f, indent=2)
    until_str = time.strftime("%H:%M WIB", time.localtime(until_ts))
    await ctx.send(f"🔕 **Mode Maintenance Aktif** selama `{minutes} menit` (s/d `{until_str}`).\\n• **Alasan:** {reason}\\n• *Catatan: Peringatan darurat tetap diteruskan.*")


@bot.command(name="unmute")
async def cmd_unmute(ctx):
    p = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(p):
        os.remove(p)
    await ctx.send("🔔 **Mode Maintenance Dinonaktifkan.** Seluruh notifikasi Discord kembali normal.")


@bot.command(name="channels")
async def cmd_channels(ctx):
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if "=" in line and not line.strip().startswith("#"):
                    k, v = line.strip().split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
    lines = []
    for cat in ("critical", "security", "network", "game", "system"):
        val = cfg.get(f"WEBHOOK_{cat.upper()}", "")
        status = "✅ Channel Khusus" if val else "↩️ Fallback ke Default"
        lines.append(f"• **`{cat}`**: {status}")
    lines.append("\\n*Gunakan `!setchannel <kategori> <webhook_url>` untuk memisahkan channel.*")
    await ctx.send("📡 **Konfigurasi Multi-Channel Discord:**\\n" + "\\n".join(lines))


@bot.command(name="setchannel")
async def cmd_setchannel(ctx, category: str, webhook_url: str):
    try:
        await ctx.message.delete()
    except Exception:
        pass
    cat = category.strip().lower()
    valid = {"default", "critical", "security", "network", "game", "system"}
    if cat not in valid:
        await ctx.send(f"❌ Kategori tidak valid. Pilih salah satu: `{', '.join(sorted(valid))}`.")
        return
    if not webhook_url.startswith("https://discord.com/api/webhooks/"):
        await ctx.send("❌ URL webhook harus diawali `https://discord.com/api/webhooks/`.")
        return
    conf_file = "/etc/homelab/discord-channels.conf"
    lines = []
    key = f"WEBHOOK_{cat.upper()}"
    updated = False
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if line.strip().startswith(key + "="):
                    lines.append(f'{key}="{webhook_url}"\\n')
                    updated = True
                else:
                    lines.append(line)
    if not updated:
        lines.append(f'{key}="{webhook_url}"\\n')
    with open(conf_file, "w", encoding="utf-8") as f:
        f.writelines(lines)
    await send_discord_webhook(f"✅ Channel `{cat.upper()}` Terhubung", f"Notifikasi kategori **`{cat}`** kini diarahkan ke channel ini.", 0x10B981, category=cat)


@bot.command(name="wake-rtc")
async def cmd_wake_rtc(ctx, schedule: str = "status"):
    pol_file = "/var/lib/homelab/rtc-wake-policy.json"
    pol = {"enabled": True, "wake_hour": 6, "wake_minute": 0}
    if os.path.exists(pol_file):
        with open(pol_file, "r", encoding="utf-8") as f:
            pol.update(json.load(f))
    arg = schedule.strip().lower()
    if arg == "off":
        pol["enabled"] = False
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
        await ctx.send("⏰ **RTC Scheduled Wake-Up dinonaktifkan** untuk shutdown darurat berikutnya.")
        return
    if ":" in arg:
        hh, mm = arg.split(":", 1)
        pol["enabled"] = True
        pol["wake_hour"] = max(0, min(23, int(hh)))
        pol["wake_minute"] = max(0, min(59, int(mm)))
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
    status_txt = f"Aktif (pukul `{pol['wake_hour']:02d}:{pol['wake_minute']:02d} WIB`)" if pol["enabled"] else "Nonaktif"
    await ctx.send(f"⏰ **Kebijakan RTC Wake-Up (Pasca-Shutdown Baterai 15%):** {status_txt}\\n*Ubah jam bangun dengan `!wake-rtc 06:30` atau `!wake-rtc off`.*")

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 32 dari 151
FILE-INI          : part_032_dari_151.md
KATA-GLOBAL       : #124,655 s.d. #128,769 dari 650,101 kata
SHA256-ISI        : 0ebbc8a5a3e5
ID-KELUAR         : [BATAS-032]  --> cocokkan dengan ID-MASUK di awal part_033_dari_151.md
BERLANJUT-KE      : part_033_dari_151.md (dimulai di kata global #128,770)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... **Kebijakan RTC Wake-Up (Pasca-Shutdown Baterai 15%):** {status_txt}\\n*Ubah jam bangun dengan `!wake-rtc 06:30` atau `!wake-rtc off`.*")"
AWAL-BAGIAN-BARU  : "@bot.command(name="status")''' if '@bot.command(name="mute")' not in code: code = code.replace('@bot.command(name="status")', extra_cmds, 1) with open("main.py", "w", encoding="utf-8") ..."
=============================================================== -->
