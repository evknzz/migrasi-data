<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 37 dari 151
FILE-INI          : part_037_dari_151.md
KATA-GLOBAL       : #144,931 s.d. #148,959 dari 650,101 kata (4,029 kata)
SHA256-ISI        : 8a6595c3b928
ID-MASUK          : [BATAS-036]  <-- cocokkan dengan ID-KELUAR di akhir part_036_dari_151.md
TERSAMBUNG-DARI   : part_036_dari_151.md (berakhir di kata global #144,930)
AKHIR-BAGIAN-LALU : "... and dom not in seen_domains: info = check_live_sni(dom) if info: seen_domains.add(dom) certs.append(info) except Exception: pass"
AWAL-BAGIAN-INI   : "expiring = [c for c in certs if c["days_left"] <= WARN_DAYS] report = { "total_certs": ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
EOF

sudo mv /tmp/homelab-ssl-check.py /usr/local/bin/homelab-ssl-check.py
sudo chmod +x /usr/local/bin/homelab-ssl-check.py
sudo /usr/local/bin/homelab-ssl-check.py

sudo tee /etc/systemd/system/homelab-ssl-check.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab SSL Certificate & Domain Expiration Checker

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-ssl-check.py
EOF

sudo tee /etc/systemd/system/homelab-ssl-check.timer >/dev/null <<'EOF'
[Unit]
Description=Periksa Masa Berlaku Sertifikat SSL Setiap Hari Pukul 05:10 WIB

[Timer]
OnCalendar=*-*-* 05:10:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-ssl-check.timer
Verifikasi: Jalankan cat /var/lib/homelab/ssl-audit.json; JSON menampilkan daftar sertifikat yang terdeteksi beserta sisa hari masa berlakunya (days_left).

4. Prioritas #32 — Penyelarasan Batas Memori JVM dengan systemd (Xms/Xmx Auto-Calculator)
Proses Java (PaperMC) memerlukan ruang memori di luar heap (-Xmx) untuk Metaspace, DirectByteBuffer Netty, CodeCache, dan thread stack sekitar 512 MB – 640 MB. Skrip berikut memeriksa nilai -Xmx aktual yang sedang berjalan pada container 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 melalui /proc/<pid>/cmdline, menghitung batas cgroup MemoryMax yang aman (Xmx + 576 MB, dibatasi aman agar host tetap menyisakan memori untuk layanan lain), menerapkannya langsung tanpa me-restart server Minecraft, dan menautkannya ke homelab-apply-guardrails.sh:

Bash
cat <<'EOF' > /tmp/homelab-jvm-align.py
#!/usr/bin/env python3
import json
import os
import re
import subprocess
import time

PAPER_CID = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
STATE_FILE = "/var/lib/homelab/jvm-alignment.json"
OVERHEAD_HEADROOM_MB = 576


def read_host_total_mb() -> int:
    with open("/proc/meminfo", "r", encoding="utf-8") as f:
        for line in f:
            if line.startswith("MemTotal:"):
                return int(line.split()[1]) // 1024
    return 8192


def inspect_mc_jvm():
    res = subprocess.run(
        ["docker", "inspect", "-f", "{{.State.Running}}|{{.State.Pid}}|{{.HostConfig.Memory}}", PAPER_CID],
        capture_output=True, text=True, check=False
    )
    parts = res.stdout.strip().split("|")
    if len(parts) != 3 or parts[0] != "true":
        return None

    pid = int(parts[1])
    cur_limit_bytes = int(parts[2])
    cur_limit_mb = cur_limit_bytes // (1024 * 1024) if cur_limit_bytes > 0 else 0

    xmx_mb = 0
    xms_mb = 0
    for entry in os.listdir("/proc"):
        if not entry.isdigit():
            continue
        p = int(entry)
        try:
            with open(f"/proc/{p}/cgroup", "r", encoding="utf-8") as f:
                if PAPER_CID[:12] not in f.read():
                    continue
            with open(f"/proc/{p}/cmdline", "rb") as f:
                cmd = f.read().decode("utf-8", errors="ignore").replace("\x00", " ")
            if "java" not in cmd:
                continue
            m_xmx = re.search(r"-Xmx(\d+)([mMgG])", cmd)
            m_xms = re.search(r"-Xms(\d+)([mMgG])", cmd)
            if m_xmx:
                val = int(m_xmx.group(1))
                xmx_mb = val * 1024 if m_xmx.group(2).lower() == "g" else val
            if m_xms:
                val = int(m_xms.group(1))
                xms_mb = val * 1024 if m_xms.group(2).lower() == "g" else val
            if xmx_mb > 0:
                break
        except Exception:
            pass

    return {
        "pid": pid,
        "cur_limit_mb": cur_limit_mb,
        "xmx_mb": xmx_mb,
        "xms_mb": xms_mb,
    }


def main():
    os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)
    host_total_mb = read_host_total_mb()
    # Sisakan minimal 2800 MB RAM host untuk OS, Nextcloud, Pterodactyl Panel, DB, & NPM
    max_safe_container_mb = max(2048, host_total_mb - 2800)

    info = inspect_mc_jvm()
    if not info:
        with open(STATE_FILE, "w", encoding="utf-8") as f:
            json.dump({"status": "container_offline", "updated_at": int(time.time())}, f, indent=2)
        return

    xmx_mb = info["xmx_mb"]
    cur_limit_mb = info["cur_limit_mb"]

    if xmx_mb > 0:
        target_container_mb = min(max_safe_container_mb, xmx_mb + OVERHEAD_HEADROOM_MB)
        recommended_max_xmx_mb = max(1024, target_container_mb - OVERHEAD_HEADROOM_MB)
    else:
        target_container_mb = cur_limit_mb or min(max_safe_container_mb, 2560)
        recommended_max_xmx_mb = max(1024, target_container_mb - OVERHEAD_HEADROOM_MB)

    applied = False
    if target_container_mb > 0 and cur_limit_mb != target_container_mb:
        swap_limit_mb = target_container_mb + 512
        r = subprocess.run(
            ["docker", "update", "--memory", f"{target_container_mb}m", "--memory-swap", f"{swap_limit_mb}m", PAPER_CID],
            capture_output=True, text=True, check=False
        )
        applied = (r.returncode == 0)

    report = {
        "status": "aligned",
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
    os.replace(STATE_FILE + ".tmp", STATE_FILE)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-jvm-align.py /usr/local/bin/homelab-jvm-align.py
sudo chmod +x /usr/local/bin/homelab-jvm-align.py
sudo /usr/local/bin/homelab-jvm-align.py

# Kaitkan penyelarasan JVM ke homelab-apply-guardrails.sh
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-apply-guardrails.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

if "homelab-jvm-align.py" not in txt:
    txt = txt.rstrip() + "\n/usr/local/bin/homelab-jvm-align.py >/dev/null 2>&1 || true\n"
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

# Daftarkan seluruh skrip gelombang 8 ke sistem backup & simpan snapshot ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/usr/local/bin/homelab-pre-update-snapshot.sh"
  "/usr/local/bin/homelab-mc-world-audit.py"
  "/usr/local/bin/homelab-ssl-check.py"
  "/usr/local/bin/homelab-jvm-align.py"
  "/etc/apt/apt.conf.d/05homelab-pre-snapshot"'''

if "homelab-jvm-align.py" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-mc-player-audit.py"', '  "/usr/local/bin/homelab-mc-player-audit.py"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Jalankan cat /var/lib/homelab/jvm-alignment.json; JSON menampilkan nilai detected_xmx_mb, container_memory_limit_mb (dengan ruang cadangan non-heap +576 MB), serta recommended_pterodactyl_xmx_mb, dan snapshot terbaru terunggah ke Google Drive.

Tiga puluh dua prioritas teratas (#1 s/d #32) kini telah aktif, sedangkan pengingat langkah pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda berada langsung di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#33 s/d #36):

#33 Pengecek Pembaruan Plugin Minecraft (Modrinth & SpigotMC API)

#34 Penyegar Token & IP Otomatis Cloudflare DDNS + Tunnel Health

#35 Rotasi & Kompresi Log Agresif Hemat HDD (journald + Docker json-file)

#36 Laporan Ringkasan Kesehatan Mingguan ke Discord (Weekly Digest)

cat /var/lib/homelab/ssl-audit.json

Perintah cat /var/lib/homelab/ssl-audit.json tersebut perlu dijalankan di terminal SSH server (tampaknya perintahnya tersalin ke kolom chat tanpa hasil keluarannya).

Setelah perintah tersebut dijalankan di terminal server, cocokkan hasilnya dengan dua kondisi normal berikut:

Menggunakan Sertifikat SSL Lokal di Nginx Proxy Manager: JSON menampilkan "total_certs": 1 (atau lebih), "expiring_count": 0, serta daftar "certificates" berisi nama domain, "expires_utc", dan sisa hari berlaku ("days_left").

Menggunakan Cloudflare Tunnel (quick-tunnel) Tanpa Sertifikat Lokal di NPM: JSON menampilkan "total_certs": 0 dan "certificates": [] karena enkripsi HTTPS ditangani langsung di sisi Cloudflare, bukan di Nginx Proxy Manager lokal.

Verifikasi: Jalankan cat /var/lib/homelab/ssl-audit.json di terminal server; jika file belum ditemukan, jalankan sudo /usr/local/bin/homelab-ssl-check.py sekali untuk membuat laporannya.

Silakan tempel hasil keluarannya jika muncul pesan galat pada salah satu skrip Prioritas #29–#32, atau beri tahu jika semuanya sudah aman untuk lanjut ke Prioritas #33 s/d #36.

mari kita lanjutkan ke fitur selanjutnya

Penerapan gelombang kesembilan (Prioritas #33 hingga #36) difokuskan untuk memantau pembaruan plugin Minecraft secara otomatis melalui API Modrinth dan SpigotMC, menyinkronkan IP publik Cloudflare DDNS serta memantau kesehatan tunnel, menghemat ruang dan siklus tulis HDD 500 GB melalui kompresi log agresif, serta mengirimkan laporan ringkasan kesehatan mingguan ke Discord.

1. Prioritas #33 — Pengecek Pembaruan Plugin Minecraft (Modrinth & SpigotMC API)
Skrip berikut memindai seluruh berkas .jar di folder plugins/ pada container PaperMC (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) maupun Velocity Proxy (f32b74ed-cbe2-49fc-8e19-d5f192bb846e). Sistem mencocokkan hash SHA-512 setiap plugin ke Modrinth API v2 terlebih dahulu, lalu memeriksa metadata plugin.yml / velocity-plugin.json ke SpigotMC (Spiget) API bila plugin tidak tersedia di Modrinth, menyimpan hasilnya ke /var/lib/homelab/mc-plugin-updates.json, dan menjadwalkan pemeriksaan rutin setiap Rabu & Minggu pukul 05:30 WIB:

Bash
cat <<'EOF' > /tmp/homelab-mc-plugin-check.py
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
                f"  - **`{item['name']}`** ({item['server']}): `{item['current_version']}` → **`{item['latest_version']}`** ([{item['source']}]({item['url']}))"
            )
        subprocess.run(
            [NOTIFY_BIN, "🧩 Pembaruan Plugin Minecraft Tersedia", "\n".join(lines), "3849720", "game"],
            check=False,
        )


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-mc-plugin-check.py /usr/local/bin/homelab-mc-plugin-check.py
sudo chmod +x /usr/local/bin/homelab-mc-plugin-check.py
sudo /usr/local/bin/homelab-mc-plugin-check.py

sudo tee /etc/systemd/system/homelab-mc-plugin-check.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Minecraft Plugin Update Checker (Modrinth & SpigotMC)
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-mc-plugin-check.py
EOF

sudo tee /etc/systemd/system/homelab-mc-plugin-check.timer >/dev/null <<'EOF'
[Unit]
Description=Periksa Pembaruan Plugin Minecraft Setiap Rabu & Minggu Pukul 05:30 WIB

[Timer]
OnCalendar=Wed,Sun *-*-* 05:30:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-mc-plugin-check.timer
Verifikasi: Jalankan cat /var/lib/homelab/mc-plugin-updates.json; JSON menampilkan total_checked, outdated_count, serta daftar versi terpasang dibandingkan versi terbaru dari Modrinth/SpigotMC.

2. Prioritas #34 — Penyegar Token & IP Otomatis Cloudflare DDNS + Tunnel Health
Skrip berikut menjalankan dua tugas sinkronisasi jaringan sekaligus: memantau container quick-tunnel (mengekstrak URL aktif *.trycloudflare.com, memastikan tunnel tetap hidup, dan mengirimkan tautan baru ke channel Discord network jika alamat tunnel berubah), serta memperbarui catatan DNS Cloudflare DDNS secara otomatis setiap kali IP publik berubah (bila token API diisi di /etc/homelab/cloudflare.conf):

Bash
# 1. Buat berkas konfigurasi Cloudflare DDNS (opsional untuk domain kustom)
if [[ ! -f /etc/homelab/cloudflare.conf ]]; then
  sudo tee /etc/homelab/cloudflare.conf >/dev/null <<'EOF'
CF_API_TOKEN=""
CF_ZONE_ID=""
CF_RECORD_NAMES=""
CF_PROXIED="false"
EOF
  sudo chmod 0600 /etc/homelab/cloudflare.conf
fi

# 2. Buat daemon/skrip sinkronisasi Cloudflare DDNS & Quick Tunnel Health
cat <<'EOF' > /tmp/homelab-cf-sync.py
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

    token = cfg.get("CF_API_TOKEN", "")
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
EOF

sudo mv /tmp/homelab-cf-sync.py /usr/local/bin/homelab-cf-sync.py
sudo chmod +x /usr/local/bin/homelab-cf-sync.py
sudo /usr/local/bin/homelab-cf-sync.py

# Kaitkan ke homelab-sync-ip.sh agar langsung berjalan setiap pindah Wi-Fi
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-sync-ip.sh"
if os.path.exists(path):
    with open(path, "r", encoding="utf-8") as f:
        txt = f.read()
    if "homelab-cf-sync.py" not in txt:
        txt = txt.rstrip() + "\n/usr/local/bin/homelab-cf-sync.py >/dev/null 2>&1 || true\n"
        with open(path, "w", encoding="utf-8") as f:
            f.write(txt)
PY

sudo tee /etc/systemd/system/homelab-cf-sync.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Cloudflare DDNS & Quick Tunnel Health Sync
After=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-cf-sync.py
EOF

sudo tee /etc/systemd/system/homelab-cf-sync.timer >/dev/null <<'EOF'
[Unit]
Description=Sinkronisasi Cloudflare DDNS & Tunnel Health Setiap 10 Menit

[Timer]
OnBootSec=45s
OnUnitActiveSec=10min
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-cf-sync.timer
Verifikasi: Jalankan cat /var/lib/homelab/cloudflare-state.json; JSON menampilkan public_ipv4 dan URL aktif dari quick-tunnel.

3. Prioritas #35 — Rotasi & Kompresi Log Agresif Hemat HDD (journald + Docker json-file)
Langkah berikut membatasi ukuran total jurnal sistem (SystemMaxUse=150M), memperpanjang interval sinkronisasi jurnal ke HDD dari 5 detik menjadi 30 detik (SyncIntervalSec=30s) untuk mengurangi head seek piringan keras, mengaktifkan kompresi dan rotasi log otomatis pada daemon Docker (max-size: 15m, max-file: 3, compress: true) tanpa me-restart container yang sedang aktif (SIGHUP), memangkas log lama yang membengkak, serta menjadwalkan pembersihan rutin setiap Minggu pukul 05:45 WIB:

Bash
cat <<'EOF' > /tmp/homelab-log-optimize.sh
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
EOF

sudo mv /tmp/homelab-log-optimize.sh /usr/local/bin/homelab-log-optimize.sh
sudo chmod +x /usr/local/bin/homelab-log-optimize.sh
sudo /usr/local/bin/homelab-log-optimize.sh

sudo tee /etc/systemd/system/homelab-log-vacuum.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Weekly Journal & Container Log Vacuum

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-log-optimize.sh
EOF

sudo tee /etc/systemd/system/homelab-log-vacuum.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Kompresi & Pembersihan Log Mingguan Setiap Minggu Pukul 05:45 WIB

[Timer]
OnCalendar=Sun *-*-* 05:45:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-log-vacuum.timer
Verifikasi: Jalankan journalctl --disk-usage dan cat /etc/docker/daemon.json; ukuran jurnal dibatasi maksimal 150.0M dan daemon.json memuat max-size: 15m serta compress: true.

4. Prioritas #36 — Laporan Ringkasan Kesehatan Mingguan ke Discord (Weekly Digest)
Skrip terakhir merangkum seluruh telemetri 7 hari terakhir dari telemetry.db (rata-rata & puncak CPU, suhu CPU, iowait HDD, sisa ruang disk, skor keamanan, status SQLite, dan pembaruan plugin Minecraft) ke dalam laporan ringkas setiap hari Minggu pukul 08:00 WIB, sekaligus menambahkan perintah /digest dan !digest pada bot Discord agar Anda dapat memanggil ringkasan kesehatan kapan saja:

Bash
# 1. Buat skrip pembuat laporan mingguan (Weekly Digest)
cat <<'EOF' > /tmp/homelab-weekly-digest.py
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
EOF

sudo mv /tmp/homelab-weekly-digest.py /usr/local/bin/homelab-weekly-digest.py
sudo chmod +x /usr/local/bin/homelab-weekly-digest.py
sudo /usr/local/bin/homelab-weekly-digest.py

sudo tee /etc/systemd/system/homelab-weekly-digest.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Weekly Health Digest Reporter

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-weekly-digest.py
EOF

sudo tee /etc/systemd/system/homelab-weekly-digest.timer >/dev/null <<'EOF'
[Unit]
Description=Kirim Laporan Kesehatan Mingguan Setiap Minggu Pukul 08:00 WIB

[Timer]
OnCalendar=Sun *-*-* 08:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-weekly-digest.timer

# 2. Tambahkan perintah /digest dan !digest ke bot Discord di status-page
cd /home/evankece325/homelab/status-page

cat <<'EOF' > /tmp/patch_wave9_bot.py
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

digest_helper = '''def build_weekly_digest_text() -> str:
    import shutil, sqlite3
    db_path = "/var/lib/homelab/telemetry.db"
    cutoff = int(time.time()) - (7 * 86400)
    perf = "Sampel 7 hari belum mencukupi."
    if os.path.exists(db_path):
        try:
            conn = sqlite3.connect(f"file:{db_path}?mode=ro", uri=True, timeout=5.0)
            row = conn.execute(
                "SELECT COUNT(*), AVG(cpu_pct), MAX(cpu_pct), AVG(ram_pct), AVG(iowait_pct), MAX(cpu_temp) FROM metrics WHERE ts >= ?",
                (cutoff,),
            ).fetchone()
            conn.close()
            if row and row[0] > 0:
                perf = f"CPU rata-rata `{row[1]:.1f}%` (maks `{row[2]:.1f}%`) • RAM `{row[3]:.1f}%` • iowait `{row[4]:.2f}%` • Suhu puncak `{row[5]:.1f}°C` ({row[0]} sampel)"
        except Exception:
            pass
    _, used_b, free_b = shutil.disk_usage("/")
    free_gb = round(free_b / (1024 ** 3), 1)
    pl_out = 0
    if os.path.exists("/var/lib/homelab/mc-plugin-updates.json"):
        try:
            pl_out = json.load(open("/var/lib/homelab/mc-plugin-updates.json")).get("outdated_count", 0)
        except Exception:
            pass
    return (
        f"📊 **Ringkasan Kesehatan TRPL Homelab (7 Hari Terakhir)**\\n"
        f"• **Performa:** {perf}\\n"
        f"• **Sisa Ruang HDD (`/`):** `{free_gb} GB`\\n"
        f"• **Plugin Minecraft:** `{pl_out}` pembaruan tersedia"
    )


'''

if "def build_weekly_digest_text()" not in code:
    code = code.replace("# === SLASH COMMANDS (/) & INTERACTIVE BUTTONS ===", digest_helper + "# === SLASH COMMANDS (/) & INTERACTIVE BUTTONS ===", 1)

if 'name="digest"' not in code:
    slash_digest = '''    @bot.tree.command(name="digest", description="Tampilkan ringkasan kesehatan server 7 hari terakhir")
    async def slash_digest(interaction: discord.Interaction):
        await interaction.response.send_message(build_weekly_digest_text())

    @bot.listen("on_ready")'''
    code = code.replace('    @bot.listen("on_ready")', slash_digest, 1)

if '@bot.command(name="digest")' not in code:
    prefix_digest = '''@bot.command(name="digest")
async def cmd_digest(ctx):
    await ctx.send(build_weekly_digest_text())


@bot.command(name="mute")'''
    code = code.replace('@bot.command(name="mute")', prefix_digest, 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)
EOF

python3 /tmp/patch_wave9_bot.py && rm -f /tmp/patch_wave9_bot.py
python3 -m py_compile main.py
docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh

# 3. Daftarkan seluruh skrip gelombang 9 ke sistem backup & unggah snapshot ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/etc/homelab/cloudflare.conf"
  "/etc/systemd/journald.conf.d/99-homelab-hdd.conf"
  "/etc/docker/daemon.json"
  "/usr/local/bin/homelab-mc-plugin-check.py"
  "/usr/local/bin/homelab-cf-sync.py"
  "/usr/local/bin/homelab-log-optimize.sh"
  "/usr/local/bin/homelab-weekly-digest.py"'''

if "homelab-weekly-digest.py" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-jvm-align.py"', '  "/usr/local/bin/homelab-jvm-align.py"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Laporan 📊 Ringkasan Kesehatan Mingguan (Weekly Digest) langsung terkirim ke channel Discord kategori SYSTEM, perintah /digest tersedia di Discord, dan snapshot lengkap terunggah ke Google Drive.

Tiga puluh enam prioritas teratas (#1 s/d #36) kini telah aktif dan tercadangkan ke Google Drive, sedangkan pengingat langkah pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda berada di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#37 s/d #40):

#37 Tombol Kontrol Cepat di Halaman Web Status Monitor (:8090)

#38 Perlindungan Anti-DDoS & Pembatasan Laju Koneksi (SYN Flood + UFW Limit)

#39 Penjadwalan Ulang Otomatis Backup Tertunda Saat Baterai Lemah / Jaringan Putus

#40 Pembersih Otomatis Sesi & Sampah Nextcloud (occ files:cleanup & trashbin:expire)

pada prioritas 34, terdapat eror: File "<stdin>", line 2, in <module>

NameError: name 'os' is not defined. Did you forget to import 'os'?

Created symlink '/etc/systemd/system/timers.target.wants/homelab-cf-sync.timer' → '/etc/systemd/system/homelab-cf-sync.timer'.

Galat NameError: name 'os' is not defined terjadi hanya pada potongan skrip inline Python yang menautkan homelab-cf-sync.py ke /usr/local/bin/homelab-sync-ip.sh karena baris import os terlewat. File utama /usr/local/bin/homelab-cf-sync.py dan jadwal homelab-cf-sync.timer sendiri sudah terpasang dengan normal.

Tambahkan import os & Kaitkan Ulang ke homelab-sync-ip.sh
Jalankan ulang potongan skrip penautan berikut agar setiap perpindahan Wi-Fi langsung memicu pembaruan IP publik dan pemeriksaan tunnel:

Bash
sudo python3 - <<'PY'
import os

path = "/usr/local/bin/homelab-sync-ip.sh"
if os.path.exists(path):
    with open(path, "r", encoding="utf-8") as f:
        txt = f.read()
    if "homelab-cf-sync.py" not in txt:
        txt = txt.rstrip() + "\n/usr/local/bin/homelab-cf-sync.py >/dev/null 2>&1 || true\n"
        with open(path, "w", encoding="utf-8") as f:
            f.write(txt)
PY
Verifikasi: Jalankan grep -n "homelab-cf-sync.py" /usr/local/bin/homelab-sync-ip.sh; terminal menampilkan baris /usr/local/bin/homelab-cf-sync.py >/dev/null 2>&1 || true tanpa pesan galat.

Pastikan Status Timer & Data cloudflare-state.json Aktif
Periksa bahwa daemon sinkronisasi Cloudflare dan URL quick-tunnel sudah terekam dengan baik:

Bash
systemctl is-active homelab-cf-sync.timer
cat /var/lib/homelab/cloudflare-state.json
Verifikasi: Keluaran pertama menampilkan active dan JSON menampilkan public_ipv4 beserta objek quick_tunnel.

Setelah langkah di atas selesai, silakan lanjutkan menjalankan blok Prioritas #35 dan Prioritas #36 (yang di akhir blok #36 sudah otomatis menyimpan snapshot konfigurasi terbaru ke lokal dan Google Drive).

mari kita lanjutkan ke 4 fitur berikutnya

Penerapan gelombang kesepuluh (Prioritas #37 hingga #40) difokuskan untuk menghadirkan tombol aksi cepat berbasis PIN langsung di halaman web Status Monitor (:8090), memperketat pertahanan terhadap SYN flood dan lonjakan koneksi publik, menjadwalkan ulang cadangan otomatis apabila tertunda akibat baterai lemah atau jaringan terputus, serta membersihkan sesi dan sampah berkas Nextcloud secara berkala.

1. Prioritas #37 — Tombol Kontrol Cepat di Halaman Web Status Monitor (:8090)
Agar panel web dapat menjalankan perintah sistem secara aman tanpa membuka akses docker.sock ke dalam container, arsitektur berikut menggunakan berkas antrean di /var/lib/homelab yang dipantau secara event-driven (inotify) oleh systemd.path di host, dilindungi PIN 6-digit (/etc/homelab/web-control.conf), serta menyediakan 6 tombol aksi langsung (Wake Minecraft, Save World MC, Backup Snapshot, Mute 30m, Unmute, dan Restart Wings):

Bash
# 1. Buat PIN keamanan 6-digit otomatis untuk tombol kontrol web
sudo mkdir -p /etc/homelab /var/lib/homelab
if [[ ! -f /etc/homelab/web-control.conf ]]; then
  GEN_PIN=$(python3 -c 'import secrets; print(f"{secrets.randbelow(900000) + 100000}")')
  echo "WEB_CONTROL_PIN=\"${GEN_PIN}\"" | sudo tee /etc/homelab/web-control.conf >/dev/null
  sudo chmod 0640 /etc/homelab/web-control.conf
fi

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 37 dari 151
FILE-INI          : part_037_dari_151.md
KATA-GLOBAL       : #144,931 s.d. #148,959 dari 650,101 kata
SHA256-ISI        : 8a6595c3b928
ID-KELUAR         : [BATAS-037]  --> cocokkan dengan ID-MASUK di awal part_038_dari_151.md
BERLANJUT-KE      : part_038_dari_151.md (dimulai di kata global #148,960)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... print(f"{secrets.randbelow(900000) + 100000}")') echo "WEB_CONTROL_PIN=\"${GEN_PIN}\"" | sudo tee /etc/homelab/web-control.conf >/dev/null sudo chmod 0640 /etc/homelab/web-control.conf fi"
AWAL-BAGIAN-BARU  : "# 2. Buat eksekutor aksi host (dijalankan otomatis oleh systemd.path saat tombol diklik) cat <<'EOF' ..."
=============================================================== -->
