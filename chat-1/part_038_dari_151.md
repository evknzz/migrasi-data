<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 38 dari 151
FILE-INI          : part_038_dari_151.md
KATA-GLOBAL       : #148,960 s.d. #153,007 dari 650,101 kata (4,048 kata)
SHA256-ISI        : 9700531abd90
ID-MASUK          : [BATAS-037]  <-- cocokkan dengan ID-KELUAR di akhir part_037_dari_151.md
TERSAMBUNG-DARI   : part_037_dari_151.md (berakhir di kata global #148,959)
AKHIR-BAGIAN-LALU : "... print(f"{secrets.randbelow(900000) + 100000}")') echo "WEB_CONTROL_PIN=\"${GEN_PIN}\"" | sudo tee /etc/homelab/web-control.conf >/dev/null sudo chmod 0640 /etc/homelab/web-control.conf fi"
AWAL-BAGIAN-INI   : "# 2. Buat eksekutor aksi host (dijalankan otomatis oleh systemd.path saat tombol diklik) cat <<'EOF' ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
# 2. Buat eksekutor aksi host (dijalankan otomatis oleh systemd.path saat tombol diklik)
cat <<'EOF' > /tmp/homelab-web-action-runner.py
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
EOF

sudo mv /tmp/homelab-web-action-runner.py /usr/local/bin/homelab-web-action-runner.py
sudo chmod +x /usr/local/bin/homelab-web-action-runner.py

# 3. Buat unit systemd.path (zero-CPU overhead, langsung jalan saat file permintaan berubah)
sudo tee /etc/systemd/system/homelab-web-action.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Web Dashboard Action Executor

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-web-action-runner.py
EOF

sudo tee /etc/systemd/system/homelab-web-action.path >/dev/null <<'EOF'
[Unit]
Description=Pantau Permintaan Tombol Kontrol Web Status Monitor

[Path]
PathChanged=/var/lib/homelab/web-action-req.json
MakeDirectory=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-web-action.path

# 4. Pastikan Discord /wake juga menulis trigger di /var/lib/homelab agar menembus container
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-mc-hibernator.py"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

extra_wake = '''    for wf in (WAKE_TRIGGER, "/var/lib/homelab/mc-wake-trigger"):
        if os.path.exists(wf):
            try:
                os.remove(wf)
            except Exception:
                pass
            return True'''

old_wake = '''    if os.path.exists(WAKE_TRIGGER):
        try:
            os.remove(WAKE_TRIGGER)
        except Exception:
            pass
        return True'''

if "/var/lib/homelab/mc-wake-trigger" not in txt and old_wake in txt:
    txt = txt.replace(old_wake, extra_wake, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY
sudo systemctl restart homelab-mc-hibernator.service

# 5. Tambahkan endpoint POST /api/action & panel tombol ke status-page
cd /home/evankece325/homelab/status-page

cat <<'EOF' > /tmp/patch_web_controls.py
import re

with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

action_api = '''@app.post("/api/action")
async def api_web_action(request: Request):
    import asyncio, hmac, uuid
    try:
        body = await request.json()
    except Exception:
        return JSONResponse({"ok": False, "message": "Format JSON tidak valid."}, status_code=400)

    pin_input = str(body.get("pin", "")).strip()
    action = str(body.get("action", "")).strip()

    expected_pin = ""
    conf_path = "/etc/homelab/web-control.conf"
    if os.path.exists(conf_path):
        try:
            with open(conf_path, "r", encoding="utf-8") as f:
                for line in f:
                    if line.strip().startswith("WEB_CONTROL_PIN="):
                        expected_pin = line.split("=", 1)[1].strip().strip('"').strip("'")
                        break
        except Exception:
            pass

    if not expected_pin or not hmac.compare_digest(pin_input, expected_pin):
        return JSONResponse({"ok": False, "message": "PIN Kontrol salah! Klik tombol Set PIN untuk memasukkan PIN 6-digit."}, status_code=403)

    allowed = {"wake_mc", "save_mc", "backup_now", "mute_30", "unmute", "restart_wings"}
    if action not in allowed:
        return JSONResponse({"ok": False, "message": "Aksi tidak diizinkan."}, status_code=400)

    req_id = str(uuid.uuid4())[:8]
    req_file = "/var/lib/homelab/web-action-req.json"
    res_file = "/var/lib/homelab/web-action-res.json"

    with open(req_file + ".tmp", "w", encoding="utf-8") as f:
        json.dump({"id": req_id, "action": action, "ts": int(time.time())}, f)
    os.replace(req_file + ".tmp", req_file)

    for _ in range(40):
        await asyncio.sleep(0.25)
        if os.path.exists(res_file):
            try:
                with open(res_file, "r", encoding="utf-8") as f:
                    res = json.load(f)
                if res.get("id") == req_id:
                    return JSONResponse({"ok": bool(res.get("ok", True)), "message": str(res.get("message", "Selesai."))})
            except Exception:
                pass

    return JSONResponse({"ok": True, "message": "Permintaan dikirim ke host dan sedang diproses."})


'''

if '@app.post("/api/action")' not in code:
    if "Request" not in code.split("from fastapi import")[1].split("\n")[0]:
        code = code.replace("from fastapi import FastAPI", "from fastapi import FastAPI, Request", 1)
    if "JSONResponse" not in code:
        code = code.replace("from fastapi.responses import", "from fastapi.responses import JSONResponse,", 1)
    m_ep = re.search(r'^@app\.get\(', code, flags=re.MULTILINE)
    if m_ep:
        code = code[:m_ep.start()] + action_api + code[m_ep.start():]

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)

with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

controls_html = '''
<div id="web-quick-controls" style="position:relative;z-index:40;pointer-events:auto;max-width:1280px;margin:0 auto 18px auto;padding:12px 16px;border-radius:12px;border:1px solid rgba(148,163,184,0.22);background:rgba(15,23,42,0.74);display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;">
  <div style="display:flex;flex-wrap:wrap;align-items:center;gap:7px;">
    <span style="font-size:11px;font-weight:700;letter-spacing:0.05em;text-transform:uppercase;color:#94a3b8;margin-right:4px;">⚡ Kontrol Cepat</span>
    <button type="button" onclick="window.runWebAction('wake_mc', 'Wake Minecraft')" style="padding:5px 10px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(52,211,153,0.45);background:rgba(6,95,70,0.45);color:#ecfdf5;cursor:pointer;">☀️ Wake MC</button>
    <button type="button" onclick="window.runWebAction('save_mc', 'Save World MC')" style="padding:5px 10px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(56,189,248,0.45);background:rgba(14,116,144,0.45);color:#f0f9ff;cursor:pointer;">💾 Save World</button>
    <button type="button" onclick="window.runWebAction('backup_now', 'Backup Snapshot')" style="padding:5px 10px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(129,140,248,0.45);background:rgba(55,48,163,0.45);color:#eef2ff;cursor:pointer;">📦 Backup Now</button>
    <button type="button" onclick="window.runWebAction('mute_30', 'Mute 30 Menit')" style="padding:5px 10px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(251,191,36,0.45);background:rgba(146,64,14,0.45);color:#fffbeb;cursor:pointer;">🔕 Mute 30m</button>
    <button type="button" onclick="window.runWebAction('unmute', 'Unmute Notifikasi')" style="padding:5px 10px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(148,163,184,0.35);background:rgba(30,41,59,0.9);color:#e2e8f0;cursor:pointer;">🔔 Unmute</button>
    <button type="button" onclick="window.runWebAction('restart_wings', 'Restart Wings')" style="padding:5px 10px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(244,63,94,0.45);background:rgba(159,18,57,0.45);color:#fff1f2;cursor:pointer;">🔄 Restart Wings</button>
  </div>
  <div style="display:flex;align-items:center;gap:8px;">
    <span id="web-action-feedback" style="font-size:11px;color:#94a3b8;">Siap</span>
    <button type="button" onclick="window.configureWebPin()" style="padding:4px 9px;font-size:11px;border-radius:7px;border:1px solid rgba(148,163,184,0.3);background:rgba(30,41,59,0.95);color:#cbd5e1;cursor:pointer;">🔑 Set PIN</button>
  </div>
</div>
<script>
(function() {
  window.configureWebPin = function() {
    const cur = localStorage.getItem("homelab_control_pin") || "";
    const entered = prompt("Masukkan PIN 6-digit Kontrol Web (/etc/homelab/web-control.conf):", cur);
    if (entered !== null && entered.trim() !== "") {
      localStorage.setItem("homelab_control_pin", entered.trim());
      const fb = document.getElementById("web-action-feedback");
      if (fb) { fb.style.color = "#34d399"; fb.textContent = "PIN disimpan di browser."; }
    }
  };

  window.runWebAction = async function(action, label) {
    let pin = localStorage.getItem("homelab_control_pin") || "";
    if (!pin) {
      pin = prompt("Masukkan PIN 6-digit Kontrol Web untuk menjalankan " + label + ":");
      if (!pin) return;
      localStorage.setItem("homelab_control_pin", pin.trim());
    }
    const fb = document.getElementById("web-action-feedback");
    if (fb) { fb.style.color = "#38bdf8"; fb.textContent = "Memproses " + label + "..."; }
    try {
      const res = await fetch("/api/action", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ action: action, pin: pin.trim() })
      });
      const data = await res.json();
      if (res.status === 403) {
        localStorage.removeItem("homelab_control_pin");
      }
      if (fb) {
        fb.style.color = data.ok ? "#34d399" : "#f87171";
        fb.textContent = data.message || (data.ok ? "Berhasil" : "Gagal");
      }
    } catch (e) {
      if (fb) { fb.style.color = "#f87171"; fb.textContent = "Gagal menghubungi server."; }
    }
  };
})();
</script>
'''

if "web-quick-controls" not in html:
    if 'id="host-uptime-card"' in html:
        html = re.sub(
            r'(<div id="host-uptime-card".*?</div>\s*</div>)',
            r'\1\n' + controls_html,
            html,
            count=1,
            flags=re.DOTALL,
        )
    elif re.search(r'</body>', html, flags=re.IGNORECASE):
        html = re.sub(r'</body>', controls_html + '\n</body>', html, count=1, flags=re.IGNORECASE)

with open("static/index.html", "w", encoding="utf-8") as f:
    f.write(html)
EOF

python3 /tmp/patch_web_controls.py && rm -f /tmp/patch_web_controls.py
python3 -m py_compile main.py
docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
sudo cat /etc/homelab/web-control.conf
Verifikasi: Terminal menampilkan WEB_CONTROL_PIN="XXXXXX", container status-monitor berstatus Up ... (healthy), dan deretan tombol ⚡ Kontrol Cepat muncul di bagian atas dashboard :8090.

2. Prioritas #38 — Perlindungan Anti-DDoS & Pembatasan Laju Koneksi (SYN Flood + UFW Limit)
Langkah berikut mengaktifkan perlindungan tingkat kernel terhadap SYN flood dan spoofing (/etc/sysctl.d/99-homelab-ddos.conf), menerapkan pembatasan laju koneksi SSH (22/tcp) dan SFTP Pterodactyl (2022/tcp) melalui ufw limit, serta memasang rantai batas koneksi serentak (HOMELAB-DDOS pada DOCKER-USER) yang mengecualikan jaringan lokal LAN dan Tailscale (100.64.0.0/10) agar akses pribadi tidak pernah terhambat:

Bash
# 1. Hardening parameter jaringan kernel anti-SYN flood & spoofing
sudo tee /etc/sysctl.d/99-homelab-ddos.conf >/dev/null <<'EOF'
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.tcp_synack_retries = 2
net.ipv4.tcp_syn_retries = 3
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
EOF

sudo sysctl --system >/dev/null

# 2. Skrip penerap UFW Limit & rantai iptables HOMELAB-DDOS pada DOCKER-USER
cat <<'EOF' > /tmp/homelab-ddos-guard.sh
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
EOF

sudo mv /tmp/homelab-ddos-guard.sh /usr/local/bin/homelab-ddos-guard.sh
sudo chmod +x /usr/local/bin/homelab-ddos-guard.sh
sudo /usr/local/bin/homelab-ddos-guard.sh

sudo tee /etc/systemd/system/homelab-ddos-guard.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Anti-DDoS & Connection Rate-Limit Guard
After=docker.service ufw.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/homelab-ddos-guard.sh

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable homelab-ddos-guard.service

# Kaitkan ke homelab-sync-ip.sh agar aturan DOCKER-USER tetap aktif setelah pindah jaringan
sudo python3 - <<'PY'
import os
path = "/usr/local/bin/homelab-sync-ip.sh"
if os.path.exists(path):
    with open(path, "r", encoding="utf-8") as f:
        txt = f.read()
    if "homelab-ddos-guard.sh" not in txt:
        txt = txt.rstrip() + "\n/usr/local/bin/homelab-ddos-guard.sh >/dev/null 2>&1 || true\n"
        with open(path, "w", encoding="utf-8") as f:
            f.write(txt)
PY
Verifikasi: Jalankan sudo iptables -L HOMELAB-DDOS -n -v dan sysctl net.ipv4.tcp_syncookies; aturan connlimit dan hashlimit tampil aktif serta net.ipv4.tcp_syncookies = 1.

3. Prioritas #39 — Penjadwalan Ulang Otomatis Backup Tertunda Saat Baterai Lemah / Jaringan Putus
Skrip pembungkus berikut (homelab-smart-backup.sh) memeriksa kondisi baterai (/var/lib/homelab/battery-state.json) dan konektivitas internet sebelum menjalankan snapshot atau unggahan Google Drive. Jika laptop sedang memakai baterai di bawah 40% atau jaringan internet terputus, tugas cadangan ditunda dengan aman ke antrean /var/lib/homelab/pending-backup.json lalu otomatis dieksekusi ulang setiap 15 menit (homelab-backup-retry.timer) maupun seketika saat Wi-Fi tersambung kembali:

Bash
cat <<'EOF' > /tmp/homelab-smart-backup.sh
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
EOF

sudo mv /tmp/homelab-smart-backup.sh /usr/local/bin/homelab-smart-backup.sh
sudo chmod +x /usr/local/bin/homelab-smart-backup.sh

sudo tee /etc/systemd/system/homelab-backup-retry.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Deferred Backup Retry Runner
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-smart-backup.sh --retry-only
EOF

sudo tee /etc/systemd/system/homelab-backup-retry.timer >/dev/null <<'EOF'
[Unit]
Description=Periksa & Jalankan Ulang Backup Tertunda Setiap 15 Menit

[Timer]
OnBootSec=2min
OnUnitActiveSec=15min
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-backup-retry.timer

# Kaitkan pengecekan backup tertunda ke homelab-sync-ip.sh saat Wi-Fi tersambung kembali
sudo python3 - <<'PY'
import os
path = "/usr/local/bin/homelab-sync-ip.sh"
if os.path.exists(path):
    with open(path, "r", encoding="utf-8") as f:
        txt = f.read()
    if "homelab-smart-backup.sh" not in txt:
        txt = txt.rstrip() + "\n/usr/local/bin/homelab-smart-backup.sh --retry-only >/dev/null 2>&1 || true\n"
        with open(path, "w", encoding="utf-8") as f:
            f.write(txt)
PY
Verifikasi: Jalankan systemctl is-active homelab-backup-retry.timer dan sudo /usr/local/bin/homelab-smart-backup.sh --retry-only; timer berstatus active dan perintah keluar bersih tanpa galat.

4. Prioritas #40 — Pembersih Otomatis Sesi & Sampah Nextcloud (occ files:cleanup & trashbin:expire)
Skrip terakhir membersihkan potongan unggahan sementara di RAMDisk /dev/shm/nc-tmp yang berusia lebih dari 6 jam, menjalankan perintah pemeliharaan resmi occ files:cleanup, occ trashbin:expire, dan occ versions:expire sebagai pengguna www-data di dalam container nc-app, menjadwalkannya setiap Rabu & Minggu pukul 06:15 WIB, serta menyimpan seluruh pembaruan gelombang ke-10 ke lokal dan Google Drive:

Bash
cat <<'EOF' > /tmp/homelab-nc-cleanup.sh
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
EOF

sudo mv /tmp/homelab-nc-cleanup.sh /usr/local/bin/homelab-nc-cleanup.sh
sudo chmod +x /usr/local/bin/homelab-nc-cleanup.sh
sudo /usr/local/bin/homelab-nc-cleanup.sh

sudo tee /etc/systemd/system/homelab-nc-cleanup.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Nextcloud Session, Trashbin & Version Cleaner
After=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-nc-cleanup.sh
EOF

sudo tee /etc/systemd/system/homelab-nc-cleanup.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Pembersihan Nextcloud Setiap Rabu & Minggu Pukul 06:15 WIB

[Timer]
OnCalendar=Wed,Sun *-*-* 06:15:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-nc-cleanup.timer

# Daftarkan seluruh skrip gelombang 10 ke sistem backup & simpan snapshot ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/etc/homelab/web-control.conf"
  "/etc/sysctl.d/99-homelab-ddos.conf"
  "/usr/local/bin/homelab-web-action-runner.py"
  "/usr/local/bin/homelab-ddos-guard.sh"
  "/usr/local/bin/homelab-smart-backup.sh"
  "/usr/local/bin/homelab-nc-cleanup.sh"'''

if "homelab-nc-cleanup.sh" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-weekly-digest.py"', '  "/usr/local/bin/homelab-weekly-digest.py"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Notifikasi 🧼 Pembersihan Otomatis Sesi & Sampah Nextcloud terkirim ke Discord, systemctl is-active homelab-nc-cleanup.timer berstatus active, dan snapshot terbaru terunggah ke Google Drive.

Empat puluh prioritas teratas (#1 s/d #40) kini telah aktif dan tercadangkan ke Google Drive, sementara pengingat langkah pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda berada langsung di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#41 s/d #44):

#41 Pemeriksa Pembaruan Container Docker Aman (Dry-Run Image Digest Checker)

#42 Penyeimbang Swap & ZRAM Dinamis Saat Beban Puncak

#43 Detektor Kontainer Zombie & Kebocoran File Descriptor (lsof / /proc FD Monitor)

#44 Ekspor Laporan Bulanan Otomatis ke Format CSV & PDF Ringkas

saya siap melanjutkan ke 4 fitur berikutnya

Penerapan gelombang kesebelas (Prioritas #41 hingga #44) difokuskan untuk memeriksa pembaruan image Docker secara aman tanpa mengunduh atau me-restart container (dry-run digest check), menyeimbangkan parameter swappiness dan ZRAM secara dinamis sesuai tekanan memori, mendeteksi proses zombie serta kebocoran file descriptor (FD), dan mengekspor laporan bulanan otomatis dalam format CSV serta PDF.

1. Prioritas #41 — Pemeriksa Pembaruan Container Docker Aman (Dry-Run Image Digest Checker)
Skrip berikut memeriksa seluruh container Docker yang sedang berjalan dan membandingkan digest SHA-256 lokal (RepoDigests) dengan manifest terbaru di repositori jarak jauh (Docker Hub maupun GitHub Container Registry) menggunakan metode dry-run tanpa mengunduh layer baru ke HDD dan tanpa me-restart layanan yang aktif. Hasilnya disimpan di /var/lib/homelab/docker-updates.json dan dijadwalkan setiap Kamis & Minggu pukul 06:30 WIB:

Bash
cat <<'EOF' > /tmp/homelab-docker-updates.py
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

    token = ""
    try:
        if registry in ("registry-1.docker.io", "docker.io"):
            registry = "registry-1.docker.io"
            auth_url = f"https://auth.docker.io/token?service=registry.docker.io&scope=repository:{urllib.parse.quote(repo)}:pull"
            with urllib.request.urlopen(auth_url, timeout=8) as r:
                token = json.loads(r.read().decode("utf-8")).get("token", "")
        elif registry == "ghcr.io":
            auth_url = f"https://ghcr.io/token?scope=repository:{urllib.parse.quote(repo)}:pull"
            with urllib.request.urlopen(auth_url, timeout=8) as r:
                token = json.loads(r.read().decode("utf-8")).get("token", "")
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
            lines.append(f"  - **`{u['container']}`** (`{u['image']}`): digest baru `{u['remote_digest']}...`")
        subprocess.run(
            [NOTIFY_BIN, "🐳 Pembaruan Image Docker Tersedia (Dry-Run)", "\n".join(lines), "3849720", "system"],
            check=False,
        )


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-docker-updates.py /usr/local/bin/homelab-docker-updates.py
sudo chmod +x /usr/local/bin/homelab-docker-updates.py
sudo /usr/local/bin/homelab-docker-updates.py

sudo tee /etc/systemd/system/homelab-docker-updates.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Safe Docker Image Digest Checker (Dry-Run)
After=docker.service network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-docker-updates.py
EOF

sudo tee /etc/systemd/system/homelab-docker-updates.timer >/dev/null <<'EOF'
[Unit]
Description=Periksa Pembaruan Image Docker (Dry-Run) Setiap Kamis & Minggu Pukul 06:30 WIB

[Timer]
OnCalendar=Thu,Sun *-*-* 06:30:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-docker-updates.timer
Verifikasi: Jalankan cat /var/lib/homelab/docker-updates.json; JSON menampilkan daftar container aktif beserta perbandingan digest lokal dan remote tanpa memicu restart container.

2. Prioritas #42 — Penyeimbang Swap & ZRAM Dinamis Saat Beban Puncak
Daemon berikut memantau penggunaan RAM, sisa MemAvailable, rasio kompresi zram0, serta beban antrean HDD (iowait) setiap 15 detik. Sistem menyesuaikan vm.swappiness, vm.vfs_cache_pressure, dan rasio penulisan halaman memori (vm.dirty_ratio) secara otomatis ke dalam tiga profil (Normal, Kompresi Puncak, dan Tekanan Kritis), menjaga agar ZRAM tetap diprioritaskan di atas swap disk, serta mencatat statusnya ke /var/lib/homelab/zram-balancer.json:

Bash
cat <<'EOF' > /tmp/homelab-zram-balancer.py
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
EOF

sudo mv /tmp/homelab-zram-balancer.py /usr/local/bin/homelab-zram-balancer.py
sudo chmod +x /usr/local/bin/homelab-zram-balancer.py

sudo tee /etc/systemd/system/homelab-zram-balancer.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Dynamic Swap & ZRAM Pressure Balancer
After=local-fs.target

[Service]
Type=simple
Restart=always
RestartSec=5
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-zram-balancer.py

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-zram-balancer.service
Verifikasi: Tunggu 4 detik lalu jalankan cat /var/lib/homelab/zram-balancer.json dan sysctl vm.swappiness; JSON menampilkan profil aktif beserta rasio kompresi ZRAM dan nilai vm.swappiness selaras dengan profil tersebut.

3. Prioritas #43 — Detektor Kontainer Zombie & Kebocoran File Descriptor (lsof / /proc FD Monitor)
Skrip berikut memindai tabel proses /proc setiap 2 menit untuk menghitung jumlah proses berstatus Zombie (State: Z), penggunaan file descriptor global (/proc/sys/fs/file-nr), serta jumlah FD terbuka pada tiap proses dibandingkan batas RLIMIT_NOFILE. Apabila terdeteksi kebocoran FD (>75% batas atau >8.192 FD) maupun penumpukan proses zombie di dalam container, sistem memetakan PID ke nama container terkait, memulihkan container non-database bila kebocoran mencapai ambang kritis (>90%), dan melaporkan hasilnya ke Discord:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 38 dari 151
FILE-INI          : part_038_dari_151.md
KATA-GLOBAL       : #148,960 s.d. #153,007 dari 650,101 kata
SHA256-ISI        : 9700531abd90
ID-KELUAR         : [BATAS-038]  --> cocokkan dengan ID-MASUK di awal part_039_dari_151.md
BERLANJUT-KE      : part_039_dari_151.md (dimulai di kata global #153,008)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... terkait, memulihkan container non-database bila kebocoran mencapai ambang kritis (>90%), dan melaporkan hasilnya ke Discord:"
AWAL-BAGIAN-BARU  : "Bash cat <<'EOF' > /tmp/homelab-fd-zombie-monitor.py #!/usr/bin/env python3 import json import os import re import subprocess ..."
=============================================================== -->
