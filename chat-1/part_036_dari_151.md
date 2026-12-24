<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 36 dari 151
FILE-INI          : part_036_dari_151.md
KATA-GLOBAL       : #140,895 s.d. #144,930 dari 650,101 kata (4,036 kata)
SHA256-ISI        : d7be855bf1ab
ID-MASUK          : [BATAS-035]  <-- cocokkan dengan ID-KELUAR di akhir part_035_dari_151.md
TERSAMBUNG-DARI   : part_035_dari_151.md (berakhir di kata global #140,894)
AKHIR-BAGIAN-LALU : "... Tunggu 5 detik lalu jalankan cat /var/lib/homelab/wifi-quality.json; JSON menampilkan signal_dbm, quality_pct, avg_ms, serta nilai jitter_ms."
AWAL-BAGIAN-INI   : "2. Prioritas #26 — Generator Buku Panduan Pemulihan (RECOVERY-MANUAL.md) & Konteks AI (AI-CONTEXT.md) Skrip berikut ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
2. Prioritas #26 — Generator Buku Panduan Pemulihan (RECOVERY-MANUAL.md) & Konteks AI (AI-CONTEXT.md)
Skrip berikut menyusun dua dokumen referensi secara otomatis berdasarkan kondisi riil server saat ini (alamat IP Tailscale, IP lokal, alamat MAC Wake-on-LAN, daftar container Docker beserta batas RAM-nya, timer systemd, dan langkah pemulihan database/snapshot), menjadwalkan pembaruannya setiap hari Minggu pukul 04:30 WIB, serta menautkannya ke export-homelab-config.sh agar selalu ikut terunggah ke Google Drive:

Bash
cat <<'EOF' > /tmp/homelab-generate-docs.sh
#!/usr/bin/env bash
set -euo pipefail

OUT_DIR="/home/evankece325/homelab"
mkdir -p "$OUT_DIR"

python3 - <<'PY'
import datetime, json, os, subprocess

out_dir = "/home/evankece325/homelab"
now_str = datetime.datetime.now().strftime("%Y-%m-%d %H:%M WIB")

def run(cmd):
    return subprocess.run(cmd, shell=True, capture_output=True, text=True, check=False).stdout.strip()

ts_ip = run("tailscale ip -4 2>/dev/null | head -n 1") or "Tidak terhubung"
lan_ip = run("hostname -I | awk '{print $1}'") or "-"
kernel = run("uname -r")
docker_ps = run("docker ps --format '| {{.Names}} | {{.Image}} | {{.Status}} | {{.Ports}} |'")
timers = run("systemctl list-timers 'homelab-*' --no-pager --no-legend | awk '{print \"- `\" $NF \"` → jadwal berikutnya: `\" $1 \" \" $2 \"` \"}'")
latest_snap = run("ls -1t /var/backups/homelab-snapshots 2>/dev/null | head -n 1") or "Belum ada"

mac_info = "-"
if os.path.exists("/var/lib/homelab/power-wake.json"):
    try:
        pw = json.load(open("/var/lib/homelab/power-wake.json"))
        eths = pw.get("ethernet_wol", [])
        if eths:
            mac_info = ", ".join(f"{e['iface']} (`{e['mac']}`, wol={e['wol']})" for e in eths)
    except Exception:
        pass

recovery_md = f"""# Buku Panduan Pemulihan Darurat — TRPL Homelab (`evknz`)
*Diperbarui otomatis pada: **{now_str}***

## 1. Identitas & Akses Cepat Server
- **Hostname / User:** `evknz` / `evankece325`
- **IP Tailscale VPN:** `{ts_ip}`
- **IP Wi-Fi Lokal:** `{lan_ip}`
- **Port Ethernet Wake-on-LAN (WoL):** {mac_info}
- **Snapshot Sehat Terakhir:** `{latest_snap}`

## 2. Pemulihan Konfigurasi Otomatis (Rollback)
Jika terjadi kesalahan konfigurasi pada layanan web, panel, atau proxy:
```bash
# Pulihkan snapshot sehat terakhir secara otomatis
sudo /usr/local/bin/homelab-backup-config.sh --rollback

# Atau pulihkan cadangan lengkap dari Google Drive
rclone copy gdrive:homelab-backups/latest /tmp/homelab-restore
3. Pemulihan Database SQLite (Audit & Telemetry)
Salinan atomik terverifikasi tersimpan setiap malam di /var/backups/homelab-sqlite:

Bash
ls -lh /var/backups/homelab-sqlite
# Contoh pemulihan telemetry.db:
sudo cp /var/backups/homelab-sqlite/telemetry.db.*.latest.sqlite /var/lib/homelab/telemetry.db
sudo chmod 0644 /var/lib/homelab/telemetry.db
4. Pemulihan Layanan Utama
Pterodactyl Panel (:8080) & Wings (:8443):

Bash
docker restart ptero-db ptero-panel
sudo systemctl restart wings
Nextcloud (:8081):

Bash
docker restart nc-db nc-redis nc-app
Status Monitor & Bot Discord (:8090):

Bash
cd /home/evankece325/homelab/status-page && docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
Bangunkan Server Minecraft (TRPL Survival) dari Mode Tidur:

Bash
echo 1 | sudo tee /var/run/homelab-mc-wake
5. Daftar Container Docker Aktif
Nama Container	Image	Status	Port
{docker_ps}			
"""			
ai_context_md = f"""# Konteks Arsitektur Sistem — TRPL Homelab (evknz)
Dokumen ringkas siap salin untuk sesi kolaborasi AI • Diperbarui: {now_str}

Spesifikasi & Lingkungan Host
Perangkat: Laptop server headless (Intel Core i3-1115G4, HDD 500 GB, ZRAM aktif, Kernel {kernel})

Jaringan: Wi-Fi wlp3s0 ({lan_ip}) + Tailscale Mesh VPN ({ts_ip}) + Nginx Proxy Manager (:80, :443, :81)

Direktori Proyek: /home/evankece325/homelab (status-page, nextcloud, pterodactyl, npm)

Direktori Skrip & State: /usr/local/bin/homelab-* dan /var/lib/homelab/*.json + /var/lib/homelab/telemetry.db

Layanan & Otomasi Terpasang (Prioritas #1–#28)
Proteksi Daya & Termal: homelab-battery-guard.service (auto-shutdown aman ≤15% baterai + RTC BIOS wake-up), thermald, homelab-cpu-governor.service.

Ketahanan & Pemulihan: homelab-watchdog.timer (auto-heal & auto-rollback snapshot), homelab-backup-config.sh + export-homelab-config.sh (sinkronisasi Google Drive via rclone), homelab-sqlite-audit.timer.

Optimasi HDD & Database: homelab-apply-guardrails.sh (cgroup RAM/CPU limits), homelab-iowait-guard.service (detektor disk thrashing), homelab-db-optimize.timer (InnoDB tuning & mariadb-check), homelab-tune-mc.sh (sync-chunk-writes=false, max-auto-save-chunks-per-tick=6).

Server Minecraft (TRPL Survival):

Backend PaperMC Container ID: 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 (RCON 127.0.0.1:25575)

Velocity + Geyser/Floodgate Proxy Container ID: f32b74ed-cbe2-49fc-8e19-d5f192bb846e (Java :25565, Bedrock :19132)

Otomasi: homelab-mc-hibernator.service (Auto-Sleep 15m kosong & Wake-on-Connect), homelab-mc-lag-profiler.service (Auto-Spark saat TPS < 14.5), homelab-mc-player-audit.service (audit login & RCON whitelist).

Keamanan & Jaringan: fail2ban (blokir 10 menit ke UFW + DOCKER-USER), unattended-upgrades (tanpa auto-reboot), homelab-security-audit.timer, pam_exec SSH login alert, chrony fast NTP sync, homelab-wifi-quality.service.

Observabilitas & Bot Discord (status-monitor :8090):

Multi-channel routing (/etc/homelab/discord-channels.conf: critical, security, network, game, system) + mode maintenance (/mute, /unmute).

Slash commands (/diag, /wake, /mute, /unmute, /whitelist) + grafik telemetri SQLite (/api/telemetry).

Timer Terjadwal Aktif
{timers}
"""

with open(os.path.join(out_dir, "RECOVERY-MANUAL.md"), "w", encoding="utf-8") as f:
f.write(recovery_md)

with open(os.path.join(out_dir, "AI-CONTEXT.md"), "w", encoding="utf-8") as f:
f.write(ai_context_md)
PY

chown evankece325:evankece325 "$OUT_DIR/RECOVERY-MANUAL.md" "$OUT_DIR/AI-CONTEXT.md"
EOF

sudo mv /tmp/homelab-generate-docs.sh /usr/local/bin/homelab-generate-docs.sh
sudo chmod +x /usr/local/bin/homelab-generate-docs.sh
sudo /usr/local/bin/homelab-generate-docs.sh

sudo tee /etc/systemd/system/homelab-generate-docs.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Recovery Manual & AI Context Generator

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-generate-docs.sh
EOF

sudo tee /etc/systemd/system/homelab-generate-docs.timer >/dev/null <<'EOF'
[Unit]
Description=Perbarui RECOVERY-MANUAL.md & AI-CONTEXT.md Setiap Minggu Pukul 04:30 WIB

[Timer]
OnCalendar=Sun --* 04:30:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-generate-docs.timer

Kaitkan generator dokumen ke export-homelab-config.sh agar selalu ikut terunggah ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/export-homelab-config.sh"
if os.path.exists(path):
with open(path, "r", encoding="utf-8") as f:
txt = f.read()
if "homelab-generate-docs.sh" not in txt:
txt = txt.replace("set -euo pipefail\n", "set -euo pipefail\n/usr/local/bin/homelab-generate-docs.sh >/dev/null 2>&1 || true\n", 1)
with open(path, "w", encoding="utf-8") as f:
f.write(txt)
PY

*Verifikasi:* Jalankan `ls -lh /home/evankece325/homelab/RECOVERY-MANUAL.md /home/evankece325/homelab/AI-CONTEXT.md`; kedua file terbentuk dan berisi dokumentasi lengkap sesuai kondisi server terkini.

---

### 3. Prioritas #27 — Notifikasi Login SSH Real-Time (`pam_exec` Hook ke Channel Discord Terpisah)

Skrip berikut mendaftarkan modul `session optional pam_exec.so` pada `/etc/pam.d/sshd` (opsi `optional` memastikan login SSH tidak pernah terblokir meskipun jaringan sedang terputus). Setiap kali sesi SSH dibuka, sistem mengklasifikasikan asal IP (**Tailscale VPN**, **Jaringan Lokal LAN**, atau **IP Publik**), mencatat riwayat ke `/var/lib/homelab/ssh-logins.json`, dan mengirimkan notifikasi latar belakang ke channel Discord kategori **`security`**:

```bash
cat <<'EOF' > /tmp/homelab-ssh-notify.sh
#!/usr/bin/env bash
set -euo pipefail

# Hanya proses saat sesi SSH baru dibuka
if [[ "${PAM_TYPE:-}" != "open_session" ]]; then
  exit 0
fi

USER_NAME="${PAM_USER:-unknown}"
REMOTE_IP="${PAM_RHOST:-local}"
TTY_NAME="${PAM_TTY:-ssh}"

# Jalankan di latar belakang agar tidak memperlambat proses login SSH
nohup python3 - "$USER_NAME" "$REMOTE_IP" "$TTY_NAME" >/dev/null 2>&1 <<'PY' &
import ipaddress, json, os, subprocess, sys, time

user_name = sys.argv[1]
remote_ip = sys.argv[2]
tty_name = sys.argv[3]
log_file = "/var/lib/homelab/ssh-logins.json"
notify_bin = "/usr/local/bin/homelab-discord-notify.sh"

zone = "IP Publik / Eksternal"
color = 15158332  # Merah peringatan
badge = "⚠️"

try:
    ip_obj = ipaddress.ip_address(remote_ip)
    if ip_obj in ipaddress.ip_network("100.64.0.0/10"):
        zone = "Tailscale VPN (Terverifikasi)"
        color = 1096065  # Hijau
        badge = "🛡️"
    elif ip_obj.is_private or ip_obj.is_loopback:
        zone = "Jaringan Lokal (LAN)"
        color = 3849720  # Biru
        badge = "🏠"
except Exception:
    zone = f"Host ({remote_ip})"
    color = 16098851
    badge = "🔑"

os.makedirs("/var/lib/homelab", exist_ok=True)
history = []
if os.path.exists(log_file):
    try:
        with open(log_file, "r", encoding="utf-8") as f:
            history = json.load(f)
    except Exception:
        history = []

history.insert(0, {
    "user": user_name,
    "ip": remote_ip,
    "zone": zone,
    "tty": tty_name,
    "timestamp": int(time.time()),
    "time_wib": time.strftime("%Y-%m-%d %H:%M:%S WIB"),
})
history = history[:25]

with open(log_file + ".tmp", "w", encoding="utf-8") as f:
    json.dump(history, f, indent=2)
os.replace(log_file + ".tmp", log_file)

if os.path.exists(notify_bin):
    desc = (
        f"• **Pengguna:** `{user_name}`\n"
        f"• **Alamat IP Asal:** `{remote_ip}`\n"
        f"• **Zona Jaringan:** {badge} `{zone}`\n"
        f"• **Waktu Login:** `{time.strftime('%d %b %Y, %H:%M:%S WIB')}`"
    )
    subprocess.run(
        [notify_bin, "🔑 Login Sesi SSH Terdeteksi", desc, str(color), "security"],
        check=False,
    )
PY
EOF

sudo mv /tmp/homelab-ssh-notify.sh /usr/local/bin/homelab-ssh-notify.sh
sudo chmod +x /usr/local/bin/homelab-ssh-notify.sh

# Daftarkan hook pam_exec secara aman (optional) di /etc/pam.d/sshd
if ! grep -q "homelab-ssh-notify.sh" /etc/pam.d/sshd; then
  echo "session optional pam_exec.so seteuid /usr/local/bin/homelab-ssh-notify.sh" | sudo tee -a /etc/pam.d/sshd >/dev/null
fi
Verifikasi: Jalankan uji simulasi hook dengan sudo PAM_TYPE=open_session PAM_USER=evankece325 PAM_RHOST=100.77.122.17 PAM_TTY=pts/0 /usr/local/bin/homelab-ssh-notify.sh; notifikasi 🔑 Login Sesi SSH Terdeteksi masuk ke channel Discord kategori SECURITY.

4. Prioritas #28 — Audit Login Pemain & Whitelist Instan via Discord
Bagian ini terdiri atas dua komponen yang saling terhubung:

Daemon Auditor Pemain & Jembatan RCON (homelab-mc-player-audit.py): Memantau logs/latest.log pada server TRPL Survival (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) secara real-time untuk melaporkan pemain masuk (Java maupun Bedrock), durasi bermain saat keluar, serta percobaan masuk oleh pemain yang belum masuk whitelist ke channel game, sekaligus mengeksekusi permintaan RCON whitelist dari bot Discord (otomatis membangunkan server jika sedang dalam mode tidur).

Perintah Discord /whitelist dan !whitelist (add, remove, list, on, off): Menambahkan perintah manajemen whitelist instan dan metrik kualitas Wi-Fi ke status-page, lalu menyimpan snapshot konfigurasi terbaru ke lokal dan Google Drive:

Bash
# 1. Buat daemon auditor pemain & eksekutor RCON Whitelist
cat <<'EOF' > /tmp/homelab-mc-player-audit.py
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
LATEST_LOG = os.path.join(VOL_DIR, "logs", "latest.log")
SERVER_PROPS = os.path.join(VOL_DIR, "server.properties")
WHITELIST_JSON = os.path.join(VOL_DIR, "whitelist.json")

AUDIT_FILE = "/var/lib/homelab/mc-player-audit.json"
REQ_FILE = "/var/lib/homelab/mc-cmd-req.json"
RES_FILE = "/var/lib/homelab/mc-cmd-res.json"
NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"


def send_rcon(cmd: str) -> str:
    rcon_port = 25575
    rcon_pass = ""
    if os.path.exists(SERVER_PROPS):
        try:
            with open(SERVER_PROPS, "r", encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    if line.startswith("rcon.port="):
                        rcon_port = int(line.split("=", 1)[1].strip())
                    elif line.startswith("rcon.password="):
                        rcon_pass = line.split("=", 1)[1].strip()
        except Exception:
            pass
    if not rcon_pass:
        return "ERROR: RCON password tidak ditemukan."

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
            return "Perintah terkirim."
    except Exception as e:
        return f"ERROR RCON: {e}"


def wake_if_paused():
    res = subprocess.run(
        ["docker", "inspect", "-f", "{{.State.Paused}}", PAPER_CID],
        capture_output=True, text=True, check=False
    )
    if res.stdout.strip() == "true":
        subprocess.run(["docker", "unpause", PAPER_CID], check=False)
        time.sleep(1.5)


def process_ipc_command():
    if not os.path.exists(REQ_FILE):
        return
    try:
        with open(REQ_FILE, "r", encoding="utf-8") as f:
            req = json.load(f)
        os.remove(REQ_FILE)
    except Exception:
        return

    req_id = req.get("id", "")
    action = req.get("action", "")
    target = re.sub(r"[^A-Za-z0-9_.-]", "", req.get("target", ""))

    if action == "list":
        names = []
        if os.path.exists(WHITELIST_JSON):
            try:
                wl = json.load(open(WHITELIST_JSON, "r", encoding="utf-8"))
                names = [entry.get("name", "") for entry in wl if entry.get("name")]
            except Exception:
                pass
        out_msg = f"Daftar Whitelist ({len(names)} pemain): " + (", ".join(names) if names else "(kosong)")
    elif action == "add" and target:
        wake_if_paused()
        out_msg = send_rcon(f"whitelist add {target}")
        _ = send_rcon("whitelist reload")
    elif action == "remove" and target:
        wake_if_paused()
        out_msg = send_rcon(f"whitelist remove {target}")
        _ = send_rcon("whitelist reload")
    elif action in ("on", "off"):
        wake_if_paused()
        out_msg = send_rcon(f"whitelist {action}")
    else:
        out_msg = "Aksi whitelist tidak valid."

    with open(RES_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump({"id": req_id, "output": out_msg, "ts": int(time.time())}, f)
    os.replace(RES_FILE + ".tmp", RES_FILE)


def append_audit_event(event: dict):
    os.makedirs("/var/lib/homelab", exist_ok=True)
    events = []
    if os.path.exists(AUDIT_FILE):
        try:
            with open(AUDIT_FILE, "r", encoding="utf-8") as f:
                events = json.load(f)
        except Exception:
            events = []
    events.insert(0, event)
    events = events[:50]
    with open(AUDIT_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump(events, f, indent=2)
    os.replace(AUDIT_FILE + ".tmp", AUDIT_FILE)


def notify_game(title: str, desc: str, color: int):
    if os.path.exists(NOTIFY_BIN):
        subprocess.run([NOTIFY_BIN, title, desc, str(color), "game"], check=False)


def main():
    os.makedirs("/var/lib/homelab", exist_ok=True)
    sessions = {}
    cur_inode = None
    fh = None

    while True:
        process_ipc_command()

        if not os.path.exists(LATEST_LOG):
            time.sleep(0.5)
            continue

        try:
            st = os.stat(LATEST_LOG)
            if cur_inode != st.st_ino or fh is None:
                if fh:
                    fh.close()
                fh = open(LATEST_LOG, "r", encoding="utf-8", errors="ignore")
                fh.seek(0, os.SEEK_END)
                cur_inode = st.st_ino
            elif st.st_size < fh.tell():
                fh.seek(0)

            while True:
                line = fh.readline()
                if not line:
                    break
                clean = re.sub(r"§.", "", line).strip()

                # 1. Deteksi pemain masuk
                m_join = re.search(r":\s+([A-Za-z0-9_.-]{2,20}) joined the game", clean)
                if m_join:
                    player = m_join.group(1)
                    edition = "Bedrock" if player.startswith(".") else "Java"
                    sessions[player] = time.time()
                    append_audit_event({
                        "type": "join",
                        "player": player,
                        "edition": edition,
                        "time_wib": time.strftime("%Y-%m-%d %H:%M:%S WIB"),
                    })
                    notify_game(
                        "🎮 Pemain Masuk Server Minecraft",
                        f"• **Pemain:** `{player}` (`{edition}`)\n• **Server:** `TRPL Survival`\n• **Waktu:** `{time.strftime('%H:%M:%S WIB')}`",
                        1096065,
                    )
                    continue

                # 2. Deteksi pemain keluar + hitung durasi bermain
                m_left = re.search(r":\s+([A-Za-z0-9_.-]{2,20}) left the game", clean)
                if m_left:
                    player = m_left.group(1)
                    start_t = sessions.pop(player, None)
                    dur_mins = max(1, int((time.time() - start_t) / 60)) if start_t else None
                    dur_txt = f"`{dur_mins} menit`" if dur_mins is not None else "`-`"
                    append_audit_event({
                        "type": "leave",
                        "player": player,
                        "duration_mins": dur_mins,
                        "time_wib": time.strftime("%Y-%m-%d %H:%M:%S WIB"),
                    })
                    notify_game(
                        "👋 Pemain Keluar Server Minecraft",
                        f"• **Pemain:** `{player}`\n• **Durasi Bermain:** {dur_txt}\n• **Waktu:** `{time.strftime('%H:%M:%S WIB')}`",
                        3849720,
                    )
                    continue

                # 3. Deteksi percobaan login ditolak Whitelist
                if "not white-listed" in clean.lower():
                    m_wl = re.search(r"Disconnecting\s+([A-Za-z0-9_.-]{2,20})", clean) or re.search(r"([A-Za-z0-9_.-]{2,20}).*not white-listed", clean, re.IGNORECASE)
                    intruder = m_wl.group(1) if m_wl else "Tidak dikenal"
                    append_audit_event({
                        "type": "whitelist_denied",
                        "player": intruder,
                        "time_wib": time.strftime("%Y-%m-%d %H:%M:%S WIB"),
                    })
                    notify_game(
                        "🚫 Login Ditolak (Belum Whitelist)",
                        f"• **Username:** `{intruder}`\n• **Tindakan Cepat:** Gunakan `/whitelist add {intruder}` di Discord jika diizinkan masuk.",
                        16098851,
                    )
        except Exception:
            pass

        time.sleep(0.5)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-mc-player-audit.py /usr/local/bin/homelab-mc-player-audit.py
sudo chmod +x /usr/local/bin/homelab-mc-player-audit.py

sudo tee /etc/systemd/system/homelab-mc-player-audit.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Minecraft Player Login Audit & Whitelist Executor
After=docker.service

[Service]
Type=simple
Restart=always
RestartSec=5
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-mc-player-audit.py

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-mc-player-audit.service

# 2. Tambahkan perintah /whitelist & !whitelist serta metrik Wi-Fi ke status-page
cd /home/evankece325/homelab/status-page

cat <<'EOF' > /tmp/patch_wave7_bot.py
import re

with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

wl_helper = '''async def execute_mc_whitelist(action: str, target: str = "") -> str:
    import asyncio, uuid
    req_id = str(uuid.uuid4())[:8]
    req_file = "/var/lib/homelab/mc-cmd-req.json"
    res_file = "/var/lib/homelab/mc-cmd-res.json"
    if os.path.exists(res_file):
        try:
            os.remove(res_file)
        except Exception:
            pass
    with open(req_file + ".tmp", "w", encoding="utf-8") as f:
        json.dump({"id": req_id, "action": action, "target": target}, f)
    os.replace(req_file + ".tmp", req_file)

    for _ in range(32):
        await asyncio.sleep(0.25)
        if os.path.exists(res_file):
            try:
                with open(res_file, "r", encoding="utf-8") as f:
                    res = json.load(f)
                if res.get("id") == req_id:
                    return str(res.get("output", "Selesai."))
            except Exception:
                pass
    return "⏳ Permintaan dikirim (server sedang startup atau sibuk)."


'''

if "async def execute_mc_whitelist(" not in code:
    code = code.replace("# === SLASH COMMANDS (/) & INTERACTIVE BUTTONS ===", wl_helper + "# === SLASH COMMANDS (/) & INTERACTIVE BUTTONS ===", 1)

# Tambahkan info Wi-Fi & Jitter ke panel /diag
if "wifi-quality.json" not in code:
    code = code.replace(
        '        bt_st = _rj("/var/lib/homelab/battery-state.json")',
        '        bt_st = _rj("/var/lib/homelab/battery-state.json")\n        wf_st = _rj("/var/lib/homelab/wifi-quality.json")',
        1,
    )
    wifi_field = '''        inet = wf_st.get("internet", {})
        emb.add_field(
            name="📶 Wi-Fi & Jitter",
            value=f"Sinyal: `{wf_st.get('signal_dbm', '-')} dBm` (`{wf_st.get('quality_pct', '-')}%`) | `{wf_st.get('band', '-')}`\\nPing: `{inet.get('avg_ms', '-')} ms` • Jitter: `{inet.get('jitter_ms', '-')} ms` • Loss: `{inet.get('loss_pct', '-')}%`",
            inline=False,
        )
        return emb'''
    code = code.replace("        return emb", wifi_field, 1)

# Tambahkan Slash Command /whitelist
slash_wl = '''    @bot.tree.command(name="whitelist", description="Kelola whitelist server Minecraft TRPL Survival secara instan")
    @app_commands.describe(aksi="Pilih aksi: add, remove, list, on, atau off", username="Username pemain Java atau .Bedrock")
    async def slash_whitelist(interaction: discord.Interaction, aksi: str = "list", username: str = ""):
        await interaction.response.defer(thinking=True)
        act = aksi.strip().lower()
        if act not in ("add", "remove", "list", "on", "off"):
            await interaction.followup.send("❌ Pilihan aksi: `add`, `remove`, `list`, `on`, `off`.")
            return
        if act in ("add", "remove") and not username.strip():
            await interaction.followup.send(f"❌ Masukkan username pemain untuk aksi `{act}`.")
            return
        result = await execute_mc_whitelist(act, username.strip())
        await interaction.followup.send(f"📋 **Whitelist Minecraft (`{act}`):**\\n`{result}`")

    @bot.listen("on_ready")'''

if 'name="whitelist"' not in code:
    code = code.replace('    @bot.listen("on_ready")', slash_wl, 1)

# Tambahkan Prefix Command !whitelist
prefix_wl = '''@bot.command(name="whitelist")
async def cmd_whitelist(ctx, aksi: str = "list", username: str = ""):
    act = aksi.strip().lower()
    if act not in ("add", "remove", "list", "on", "off"):
        await ctx.send("❌ Format: `!whitelist <add|remove|list|on|off> [username]`")
        return
    if act in ("add", "remove") and not username.strip():
        await ctx.send(f"❌ Masukkan username pemain: `!whitelist {act} <username>`")
        return
    result = await execute_mc_whitelist(act, username.strip())
    await ctx.send(f"📋 **Whitelist Minecraft (`{act}`):**\\n`{result}`")


@bot.command(name="mute")'''

if '@bot.command(name="whitelist")' not in code:
    code = code.replace('@bot.command(name="mute")', prefix_wl, 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)
EOF

python3 /tmp/patch_wave7_bot.py && rm -f /tmp/patch_wave7_bot.py
python3 -m py_compile main.py
docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh

# Daftarkan seluruh skrip & dokumen gelombang 7 ke sistem backup + unggah ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/usr/local/bin/homelab-wifi-quality.py"
  "/usr/local/bin/homelab-generate-docs.sh"
  "/usr/local/bin/homelab-ssh-notify.sh"
  "/usr/local/bin/homelab-mc-player-audit.py"
  "/home/evankece325/homelab/RECOVERY-MANUAL.md"
  "/home/evankece325/homelab/AI-CONTEXT.md"'''

if "homelab-mc-player-audit.py" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-telemetry-collect.py"', '  "/usr/local/bin/homelab-telemetry-collect.py"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Ketik /whitelist aksi:list (atau !whitelist list) di Discord untuk melihat daftar pemain yang terdaftar di whitelist server, jalankan /diag untuk melihat kartu 📶 Wi-Fi & Jitter, dan pastikan snapshot lengkap beserta RECOVERY-MANUAL.md serta AI-CONTEXT.md terunggah ke Google Drive.

Dua puluh delapan prioritas teratas (#1 s/d #28) kini telah aktif, sedangkan pengingat langkah pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda berada di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#29 s/d #32):

#29 Snapshot Konfigurasi Pra-Update (apt / docker-compose Pre-Change Hook)

#30 Pelacakan Perubahan Ukuran & Integritas File Dunia Minecraft

#31 Pemeriksa Kedaluwarsa Sertifikat SSL & Domain Publik

#32 Penyelarasan Batas Memori JVM dengan systemd (Xms/Xmx Auto-Calculator)

evankece325@evknz:~$ ls -lh /var/backups/homelab-sqlite

# Contoh pemulihan telemetry.db:

sudo cp /var/backups/homelab-sqlite/telemetry.db.*.latest.sqlite /var/lib/homelab/telemetry.db

sudo chmod 0644 /var/lib/homelab/telemetry.db

total 124K

-rw-r--r-- 1 root root 116K Dec 10 03:57 database.sqlite.fe1e4dfe.latest.sqlite

-rw-r--r-- 1 root root 8,0K Dec 10 03:57 test.sqlite.70ec888e.latest.sqlite

cp: cannot stat '/var/backups/homelab-sqlite/telemetry.db.*.latest.sqlite': No such file or directory

evankece325@evknz:~$

Perintah tersebut adalah blok contoh pemulihan dari dokumen RECOVERY-MANUAL.md yang baru dibuat pada Prioritas #26. Berkas telemetry.db.*.latest.sqlite belum muncul di /var/backups/homelab-sqlite karena jadwal harian homelab-sqlite-audit.timer terakhir berjalan pukul 03:57 WIB—sebelum /var/lib/homelab/telemetry.db dibuat pada Prioritas #24. Database /var/lib/homelab/telemetry.db Anda saat ini tetap aman dan tidak tertimpa karena perintah cp otomatis batal saat berkas sumber tidak ditemukan.

Picu Pencadangan SQLite Sekarang agar Salinan telemetry.db Tersedia
Jalankan auditor integritas SQLite secara manual satu kali agar telemetry.db langsung diperiksa dan dicadangkan ke /var/backups/homelab-sqlite:

Bash
sudo /usr/local/bin/homelab-sqlite-audit.sh
ls -lh /var/backups/homelab-sqlite
Verifikasi: Keluaran ls -lh menampilkan berkas baru bernama telemetry.db.<hash>.latest.sqlite di dalam /var/backups/homelab-sqlite.

Pastikan Database Telemetri Aktif Berisi Data & Dapat Dibaca
Periksa jumlah rekaman metrik di /var/lib/homelab/telemetry.db untuk memastikan layanan kolektor tetap berjalan normal:

Bash
python3 -c 'import sqlite3; c=sqlite3.connect("file:/var/lib/homelab/telemetry.db?mode=ro", uri=True); print("Jumlah baris telemetri:", c.execute("SELECT COUNT(*) FROM metrics").fetchone()[0])'
Verifikasi: Terminal mencetak Jumlah baris telemetri: dengan angka 1 atau lebih tanpa galat.

Setelah cadangan SQLite terverifikasi, beri tahu saja jika Anda siap melanjutkan penerapan gelombang kedelapan (Prioritas #29 s/d #32):

#29 Snapshot Konfigurasi Pra-Update (apt / docker-compose Pre-Change Hook)

#30 Pelacakan Perubahan Ukuran & Integritas File Dunia Minecraft

#31 Pemeriksa Kedaluwarsa Sertifikat SSL & Domain Publik

#32 Penyelarasan Batas Memori JVM dengan systemd (Xms/Xmx Auto-Calculator)

evankece325@evknz:~$ sudo /usr/local/bin/homelab-sqlite-audit.sh

ls -lh /var/backups/homelab-sqlite

[sudo: authenticate] Password:

total 328K

-rw-r--r-- 1 root root 116K Dec 10 10:12 database.sqlite.fe1e4dfe.latest.sqlite

-rw-r--r-- 1 root root 116K Dec 10 03:57 database.sqlite.fe1e4dfe.prev.sqlite

-rw-r--r-- 1 root root 72K Dec 10 10:12 fail2ban.sqlite3.e337ae0e.latest.sqlite

-rw-r--r-- 1 root root 8,0K Dec 10 10:12 telemetry.db.040dbc9f.latest.sqlite

-rw-r--r-- 1 root root 8,0K Dec 10 10:12 test.sqlite.70ec888e.latest.sqlite

-rw-r--r-- 1 root root 8,0K Dec 10 03:57 test.sqlite.70ec888e.prev.sqlite

Salinan cadangan SQLite (telemetry.db.040dbc9f.latest.sqlite, database.sqlite.fe1e4dfe.latest.sqlite, dan fail2ban.sqlite3.e337ae0e.latest.sqlite) sudah terbentuk lengkap di /var/backups/homelab-sqlite. Berikut adalah langkah-langkah penerapan gelombang kedelapan (Prioritas #29 hingga #32):

1. Prioritas #29 — Snapshot Konfigurasi Pra-Update (apt & docker-compose Pre-Change Hook)
Skrip berikut membuat cadangan ringkas otomatis dari seluruh konfigurasi sistem (/etc), skrip otomasi (/usr/local/bin/homelab-*), serta berkas docker-compose.yml dan .env sebelum perintah apt atau apt-get memodifikasi paket sistem. Mekanisme jeda 15 menit mencegah pembuatan arsip ganda apabila Anda menjalankan beberapa perintah apt secara berurutan, dan 8 arsip pra-update terakhir disimpan di /var/backups/homelab-pre-update:

Bash
cat <<'EOF' > /tmp/homelab-pre-update-snapshot.sh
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
EOF

sudo mv /tmp/homelab-pre-update-snapshot.sh /usr/local/bin/homelab-pre-update-snapshot.sh
sudo chmod +x /usr/local/bin/homelab-pre-update-snapshot.sh

# Daftarkan hook otomatis pada APT sebelum instalasi/upgrade paket berjalan
sudo tee /etc/apt/apt.conf.d/05homelab-pre-snapshot >/dev/null <<'EOF'
DPkg::Pre-Invoke { "/usr/local/bin/homelab-pre-update-snapshot.sh apt-pre-invoke || true"; };
EOF

sudo /usr/local/bin/homelab-pre-update-snapshot.sh init-test
Verifikasi: Jalankan ls -lh /var/backups/homelab-pre-update; arsip pre_init-test_...tar.gz terbentuk dan berkas /etc/apt/apt.conf.d/05homelab-pre-snapshot terpasang.

2. Prioritas #30 — Pelacakan Perubahan Ukuran & Integritas File Dunia Minecraft
Skrip berikut memantau folder dunia (world, world_nether, world_the_end) pada volume TRPL Survival (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) setiap hari pukul 04:50 WIB. Auditor memeriksa keutuhan header kompresi GZip pada berkas level.dat, mendeteksi keberadaan berkas region .mca berukuran 0 byte (indikasi gagal tulis piringan HDD), mencatat pertumbuhan ukuran dunia dalam MB, serta mengirimkan laporan ke channel game (atau critical bila ditemukan kerusakan file):

Bash
cat <<'EOF' > /tmp/homelab-mc-world-audit.py
#!/usr/bin/env python3
import gzip
import json
import os
import subprocess
import time

PAPER_CID = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
VOL_DIR = f"/var/lib/pterodactyl/volumes/{PAPER_CID}"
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
            lines.extend(f"  - {c}" for c in corrupt_items)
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
EOF

sudo mv /tmp/homelab-mc-world-audit.py /usr/local/bin/homelab-mc-world-audit.py
sudo chmod +x /usr/local/bin/homelab-mc-world-audit.py
sudo /usr/local/bin/homelab-mc-world-audit.py

sudo tee /etc/systemd/system/homelab-mc-world-audit.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Minecraft World Size & Integrity Auditor

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-mc-world-audit.py
EOF

sudo tee /etc/systemd/system/homelab-mc-world-audit.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Audit Dunia Minecraft Setiap Hari Pukul 04:50 WIB

[Timer]
OnCalendar=*-*-* 04:50:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-mc-world-audit.timer
Verifikasi: Jalankan cat /var/lib/homelab/mc-world-audit.json; JSON menampilkan "corrupt_count": 0, total ukuran dunia dalam MB, serta rincian world, world_nether, dan world_the_end.

3. Prioritas #31 — Pemeriksa Kedaluwarsa Sertifikat SSL & Domain Publik
Skrip berikut memindai berkas sertifikat Let's Encrypt milik Nginx Proxy Manager maupun domain yang terdaftar pada berkas konfigurasi proxy_host/*.conf untuk menghitung sisa hari masa berlaku sertifikat TLS menggunakan openssl. Hasilnya disimpan di /var/lib/homelab/ssl-audit.json dan dijadwalkan setiap hari pukul 05:10 WIB, dengan peringatan otomatis ke channel network jika ada sertifikat yang tersisa kurang dari 14 hari:

Bash
cat <<'EOF' > /tmp/homelab-ssl-check.py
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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 36 dari 151
FILE-INI          : part_036_dari_151.md
KATA-GLOBAL       : #140,895 s.d. #144,930 dari 650,101 kata
SHA256-ISI        : d7be855bf1ab
ID-KELUAR         : [BATAS-036]  --> cocokkan dengan ID-MASUK di awal part_037_dari_151.md
BERLANJUT-KE      : part_037_dari_151.md (dimulai di kata global #144,931)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... and dom not in seen_domains: info = check_live_sni(dom) if info: seen_domains.add(dom) certs.append(info) except Exception: pass"
AWAL-BAGIAN-BARU  : "expiring = [c for c in certs if c["days_left"] <= WARN_DAYS] report = { "total_certs": ..."
=============================================================== -->
