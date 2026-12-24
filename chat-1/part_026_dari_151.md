<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 26 dari 151
FILE-INI          : part_026_dari_151.md
KATA-GLOBAL       : #100,491 s.d. #104,499 dari 650,101 kata (4,009 kata)
SHA256-ISI        : a517c3f4328a
ID-MASUK          : [BATAS-025]  <-- cocokkan dengan ID-KELUAR di akhir part_025_dari_151.md
TERSAMBUNG-DARI   : part_025_dari_151.md (berakhir di kata global #100,490)
AKHIR-BAGIAN-LALU : "... daemon tailscaled serta layanan SSH, hingga pemantauan status VPN di dashboard web dan bot Discord."
AWAL-BAGIAN-INI   : "1. Integrasi Tailscale ke Sinkronisasi Jaringan (sync-ptero-node.sh & homelab-sync-ip.sh) Skrip berikut memastikan antarmuka tailscale0 selalu ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
1. Integrasi Tailscale ke Sinkronisasi Jaringan (sync-ptero-node.sh & homelab-sync-ip.sh)
Skrip berikut memastikan antarmuka tailscale0 selalu diizinkan di UFW, IP Tailscale otomatis didaftarkan ke allowed_origins Pterodactyl Wings dan trusted_domains Nextcloud setiap kali Wi-Fi berpindah, serta alamat akses jarak jauh Tailscale ikut dikirim pada notifikasi Discord:

Bash
# 1. Perbarui sync-ptero-node.sh agar mendeteksi IP Tailscale secara dinamis
sudo tee /usr/local/bin/sync-ptero-node.sh >/dev/null <<'EOF'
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
EOF

# 2. Perbarui homelab-sync-ip.sh agar menyertakan Tailscale di UFW, Nextcloud, & Discord
sudo tee /usr/local/bin/homelab-sync-ip.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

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
EOF

sudo chmod +x /usr/local/bin/sync-ptero-node.sh /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Jalankan sudo /usr/local/bin/sync-ptero-node.sh; perintah selesai tanpa galat dan sudo grep -A 5 "allowed_origins:" /etc/pterodactyl/config.yml memuat IP Wi-Fi lokal, evknz.local, serta 100.77.122.17.

2. Audit Tailscale & SSH di Watchdog + Backup Skrip Otomasi
Pembaruan berikut menambahkan pemeriksaan otomatis daemon tailscaled, interface tailscale0, dan layanan ssh (port 22) setiap 1 menit, menulis telemetri Tailscale ke /var/lib/homelab/tailscale-status.json agar dapat dibaca oleh status-monitor, serta memasukkan skrip otomasi ke dalam snapshot rollback:

Bash
# 1. Sertakan skrip otomasi ke dalam snapshot backup & rollback
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

extra_files = '''  "/usr/local/bin/sync-ptero-node.sh"
  "/usr/local/bin/homelab-sync-ip.sh"
  "/usr/local/bin/homelab-watchdog.sh"
  "/usr/local/bin/homelab-discord-notify.sh"'''

if "/usr/local/bin/sync-ptero-node.sh" not in txt:
    txt = txt.replace('  "/etc/pterodactyl/config.yml"', '  "/etc/pterodactyl/config.yml"\n' + extra_files, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

# 2. Tambahkan audit Tailscale, SSH, & ekspor status JSON ke homelab-watchdog.sh
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-watchdog.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

ts_block = '''# Audit Tailscale VPN & Layanan SSH Remote
check_and_heal "vpn_tailscale" "Tailscale Mesh VPN (tailscale0)" \\
  "systemctl is-active --quiet tailscaled && ip link show tailscale0 >/dev/null 2>&1 && [[ -n \\"\\$(tailscale ip -4 2>/dev/null)\\" ]]" \\
  "systemctl restart tailscaled && sleep 2 && ufw allow in on tailscale0"

check_and_heal "ssh_daemon" "OpenSSH Remote Server (:22)" \\
  "ss -tln | grep -q ':22 '" \\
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

# Audit Port & Web Endpoints'''

if "vpn_tailscale" not in txt:
    txt = txt.replace("# Audit Port & Web Endpoints", ts_block, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-watchdog.sh
Verifikasi: Jalankan cat /var/lib/homelab/tailscale-status.json; output menampilkan {"online": true, "ip": "100.77.122.17", "state": "Running", ...}.

3. Tampilkan Status & IP Tailscale di Dashboard Web & Bot Discord
Langkah ini menambahkan tombol salin Tailscale IP (100.77.122.17) pada bagian atas dashboard :8090, menampilkan status Tailscale VPN pada perintah Discord !status dan !ports, serta mengirim peringatan otomatis ke Discord apabila koneksi Tailscale terputus atau pulih kembali:

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
# 1. Perbarui main.py untuk membaca status Tailscale, alert, dan perintah Discord
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

ts_helper = '''def get_tailscale_status() -> dict:
    ts_file = "/var/lib/homelab/tailscale-status.json"
    if os.path.exists(ts_file):
        try:
            with open(ts_file, "r", encoding="utf-8") as f:
                data = json.load(f)
            return {
                "online": bool(data.get("online", False)),
                "ip": str(data.get("ip", "-")),
                "state": str(data.get("state", "Unknown")),
            }
        except Exception:
            pass
    return {"online": False, "ip": "-", "state": "Unknown"}


def get_host_wifi_ip() -> str:'''

if "def get_tailscale_status()" not in code:
    code = code.replace("def get_host_wifi_ip() -> str:", ts_helper, 1)

# Alert perubahan status Tailscale
ts_alert = '''    ts_info = data["host"].get("tailscale", {})
    ts_online = bool(ts_info.get("online", False))
    prev_ts = alert_state.get("ts_online")
    if prev_ts is True and not ts_online:
        await send_discord_webhook("🛡️ Tailscale VPN Terputus", "Antarmuka `tailscale0` offline. Watchdog sedang memulihkan koneksi...", 0xF59E0B)
    elif prev_ts is False and ts_online:
        await send_discord_webhook("🛡️ Tailscale VPN Online", f"Akses jarak jauh aktif kembali di `{ts_info.get('ip', '-')}`.", 0x10B981)
    alert_state["ts_online"] = ts_online

    if alert_state["mc_online"] is True and not mc_online:'''

if 'alert_state["ts_online"]' not in code:
    code = code.replace('    if alert_state["mc_online"] is True and not mc_online:', ts_alert, 1)

# Sertakan data tailscale di collect_all_data()
if '"tailscale": get_tailscale_status(),' not in code:
    code = code.replace(
        '"ip": host_ip,',
        '"ip": host_ip,\n            "tailscale": get_tailscale_status(),',
        1,
    )

# Tampilkan Tailscale di !status
if 'name="🛡️ Tailscale VPN"' not in code:
    code = code.replace(
        'embed.add_field(name="🌐 IP Wi-Fi Aktif", value=f"`{h[\'ip\']}`", inline=True)',
        'ts = h.get("tailscale", {})\n    ts_val = f"🟢 `{ts.get(\'ip\', \'-\')}`" if ts.get("online") else "🔴 Offline"\n    embed.add_field(name="🌐 IP Wi-Fi Aktif", value=f"`{h[\'ip\']}`", inline=True)\n    embed.add_field(name="🛡️ Tailscale VPN", value=ts_val, inline=True)',
        1,
    )

# Tampilkan Tailscale di !ports
if "Tailscale Mesh VPN" not in code:
    code = code.replace(
        '    mc = data["minecraft"]',
        '    ts = data["host"].get("tailscale", {})\n    lines.append(f"{\'🟢\' if ts.get(\'online\') else \'🔴\'} **Tailscale Mesh VPN (:22 SSH)** — `{ts.get(\'ip\', \'-\')}` ({ts.get(\'state\', \'Unknown\')})")\n    mc = data["minecraft"]',
        1,
    )

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)

# 2. Tambahkan tombol salin IP Tailscale di header static/index.html
with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

old_btn = '''        <button onclick="copyText(currentHostIp, this)" class="text-xs bg-indigo-500/15 hover:bg-indigo-500/25 text-indigo-300 border border-indigo-500/30 px-3 py-2 rounded-lg transition">
          IP Wi-Fi: <strong id="header-ip">--</strong> (Salin)
        </button>'''

new_btn = old_btn + '''
        <button onclick="copyText(currentTsIp, this)" class="text-xs bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border border-emerald-500/30 px-3 py-2 rounded-lg transition">
          Tailscale: <strong id="header-ts-ip">--</strong> (Salin)
        </button>'''

if "header-ts-ip" not in html:
    html = html.replace(old_btn, new_btn, 1)
    html = html.replace('let currentHostIp = "127.0.0.1";', 'let currentHostIp = "127.0.0.1";\n    let currentTsIp = "100.77.122.17";', 1)
    html = html.replace(
        'document.getElementById("header-ip").textContent = h.ip;',
        'document.getElementById("header-ip").textContent = h.ip;\n        if (h.tailscale) {\n          currentTsIp = h.tailscale.ip || "-";\n          document.getElementById("header-ts-ip").textContent = h.tailscale.online ? currentTsIp : "Offline";\n        }',
        1,
    )
    with open("static/index.html", "w", encoding="utf-8") as f:
        f.write(html)
PY

docker compose up -d --build
Verifikasi: Buka [http://100.77.122.17:8090](http://100.77.122.17:8090) (atau [http://192.168.1.105:8090](http://192.168.1.105:8090)); tombol hijau Tailscale: 100.77.122.17 (Salin) muncul di bagian kanan atas, dan perintah !status di Discord menampilkan kolom 🛡️ Tailscale VPN.

4. Langkah Akhir: Simpan Snapshot Sehat & Unggah ke Google Drive
Setelah seluruh integrasi di atas aktif, tandai kondisi saat ini sebagai last-known-good untuk sistem rollback dan perbarui berkas snapshot di Google Drive:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak nama snapshot snap_... diikuti pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

aku lupa password, gimana cara cek nya

Password akun Nextcloud disimpan dalam bentuk hash satu arah (Argon2id/bcrypt) di database nc-db, sehingga kata sandi asli tidak bisa dilihat dalam bentuk teks biasa dari server. Selain itu, pada tampilan login tersebut terlihat Anda memasukkan alamat email evanbagus999@gmail.com—padahal akun admin Nextcloud yang baru dibuat sering kali belum memiliki email tertaut, sehingga login dengan email akan selalu ditolak meskipun password-nya benar.   
image_faa5cc.png

Gunakan langkah berikut untuk mengecek username terdaftar sekaligus menyetel ulang kata sandi langsung melalui container nc-app:

Cek Pengelola Sandi Browser atau File Konfigurasi Lokal

Di browser Chrome yang sedang Anda gunakan, buka tab baru dan ketik chrome://password-manager/passwords, lalu cari kata kunci 192.168.1.105 atau evknz.local untuk melihat apakah browser menyimpan sandi saat instalasi awal.

Jika tidak tersimpan di browser, masuk ke terminal server Ubuntu Anda (via lokal atau ssh evankece325@100.77.122.17) dan periksa apakah ada file .env di direktori Nextcloud:

Bash
ls -la /home/evankece325/homelab/nextcloud
Verifikasi: Jika sandi ditemukan di Password Manager Chrome, coba login kembali menggunakan username (bukan email); jika tidak ada, lanjutkan ke langkah berikutnya.

Cek Daftar Username Terdaftar di Container nc-app
Jalankan perintah occ berikut di terminal Ubuntu Server untuk melihat nama akun (username) yang sebenarnya terdaftar di Nextcloud:

Bash
docker exec -u www-data nc-app php occ user:list
Verifikasi: Terminal menampilkan daftar akun dalam format - <username>: <Nama Tampilan> (misalnya - evan: evan atau - admin: admin).

Reset Password Langsung Melalui Terminal (occ)
Ganti <username> pada perintah di bawah dengan nama akun yang muncul pada langkah ke-2, lalu masukkan password baru saat diminta:

Bash
docker exec -it -u www-data nc-app php occ user:resetpassword <username>
Verifikasi: Terminal menampilkan pesan Successfully reset password for <username>.

Tautkan Email ke Akun (Opsional agar Bisa Login Pakai Email)
Agar ke depannya Anda bisa masuk menggunakan evanbagus999@gmail.com maupun username, daftarkan email tersebut ke profil akun Anda:

Bash
docker exec -u www-data nc-app php occ user:setting <username> settings email "evanbagus999@gmail.com"
Verifikasi: Kembali ke halaman login Nextcloud ([http://192.168.1.105:8081](http://192.168.1.105:8081) atau [http://evknz.local:8081](http://evknz.local:8081)), masukkan <username> (atau evanbagus999@gmail.com) beserta password baru, lalu klik Masuk hingga berhasil masuk ke beranda file Nextcloud.

drwxrwxr-x 5 evankece325 evankece325 4096 Dec 8 02:45 .

drwxrwxr-x 6 evankece325 evankece325 4096 Dec 8 03:38 ..

drwxrwx--- 4 www-data www-data 4096 Dec 7 14:03 data

drwxr-xr-x 6 pterodactyl systemd-journal 4096 Dec 9 13:15 db

-rw-rw-r-- 1 evankece325 evankece325 979 Dec 8 02:45 docker-compose.yml

drwxr-xr-x 15 www-data www-data 4096 Dec 7 13:39 html

Tidak ada berkas .env di direktori tersebut karena akun admin dibuat langsung melalui wizard web saat instalasi awal, sehingga kata sandi tidak tersimpan dalam teks biasa di server. Lanjutkan langsung dengan mengecek username dan menyetel ulang kata sandi melalui CLI occ di container nc-app:

Cek Username yang Terdaftar di Nextcloud
Jalankan perintah berikut untuk menampilkan daftar username yang ada di database Nextcloud:

Bash
docker exec -u www-data nc-app php occ user:list
Verifikasi: Terminal menampilkan nama akun dengan format - <username>: <Nama Tampilan> (misalnya - evan: evan atau - admin: admin).

Reset Kata Sandi Melalui Terminal
Ganti <username> dengan nama akun dari langkah pertama, lalu ketik kata sandi baru dua kali saat diminta (ketikan tidak terlihat di layar):

Bash
docker exec -it -u www-data nc-app php occ user:resetpassword <username>
Verifikasi: Terminal menampilkan pesan Successfully reset password for <username>.

Tautkan Alamat Email ke Akun
Daftarkan evanbagus999@gmail.com ke profil akun tersebut agar ke depannya bisa dipakai untuk login maupun pemulihan sandi:

Bash
docker exec -u www-data nc-app php occ user:setting <username> settings email "evanbagus999@gmail.com"
Verifikasi: Jalankan docker exec -u www-data nc-app php occ user:info <username> | grep email untuk memastikan evanbagus999@gmail.com sudah tercatat, lalu masuk kembali ke halaman Nextcloud ([http://192.168.1.105:8081](http://192.168.1.105:8081) atau [http://evknz.local:8081](http://evknz.local:8081)) menggunakan kata sandi baru Anda.

ohh sudah berhasil, ternyata usernamenya typo, yaitu evknzs

Mantap, untung langsung ketahuan lewat occ user:list jadi tidak perlu reset ulang kata sandi atau bongkar database.

Jika ke depannya ingin tetap bisa login memakai alamat email evanbagus999@gmail.com tanpa perlu mengingat typo evknzs, tautkan email tersebut ke akun Anda:

Bash
docker exec -u www-data nc-app php occ user:setting evknzs settings email "evanbagus999@gmail.com"
Setelah itu, jangan lupa jalankan langkah terakhir untuk menyimpan snapshot konfigurasi homelab terbaru (termasuk integrasi Tailscale) ke cadangan lokal dan Google Drive:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
saya ternyata juga bisa mengkoneksikan server minecraft dengan tailspace juga, apakah ada kekurangan?

Bisa, bahkan itu salah satu keunggulan utama Tailscale karena paket TCP (25565 Java) dan UDP (19132 Bedrock) langsung diteruskan lewat jaringan terenkripsi tanpa perlu port forwarding router. Namun, ada beberapa kekurangan dan batasan teknis yang perlu diperhatikan saat bermain Minecraft melalui Tailscale:

Semua Pemain Wajib Memasang Tailscale: Teman yang ingin ikut bermain tidak bisa langsung masuk hanya dengan IP—mereka harus menginstal aplikasi Tailscale, membuat akun, dan menerima undangan share mesin server dari dashboard Tailscale Anda.

Lonjakan Ping Jika Terkena Relay (DERP): Jika jaringan kedua perangkat mendukung koneksi langsung (peer-to-peer), tambahan latensi enkripsi WireGuard hanya sekitar 2–10 ms. Namun, jika Wi-Fi kampus atau jaringan seluler memblokir koneksi UDP langsung, Tailscale membelokkan trafik lewat server relay DERP (seperti Singapura/Tokyo) sehingga ping bisa naik ke 50–100+ ms dan terasa lag saat PvP atau loading chunk.

Overhead CPU & Baterai: Proses enkripsi/dekripsi paket di tailscaled berjalan di userspace, sehingga sedikit menambah beban prosesor laptop server (Core i3-1115G4) saat banyak pemain memuat chunk bersamaan, serta membuat baterai HP lebih cepat berkurang bagi pemain Bedrock karena VPN aktif terus-menerus.

Negosiasi Awal Bedrock (NetherNet/WebRTC): Karena Geyser pada server Anda memakai transport: nethernet, koneksi pertama dari klien Bedrock melewati tahapan ICE/WebRTC candidate check lewat IP 100.77.122.17 yang terkadang butuh waktu beberapa detik lebih lama saat connecting dibanding koneksi Wi-Fi lokal (evknz.local).

Risiko Keamanan Jika Berbagi Akses dengan Teman: Secara bawaan, perangkat yang terhubung ke jaringan Tailscale Anda dapat menjangkau semua port yang terbuka pada antarmuka tailscale0—termasuk SSH (:22), Pterodactyl (:8080), dan Nextcloud (:8081).

Tips Jika Ingin Mabar dengan Teman via Tailscale
Gunakan LAN saat di Kost, Tailscale saat di Luar: Tetap gunakan alamat lokal (evknz.local atau 192.168.1.105) ketika bermain satu jaringan Wi-Fi agar ping tetap 1–3 ms tanpa beban enkripsi, dan gunakan 100.77.122.17 hanya saat berada di luar jaringan.

Batasi Port Teman dengan ACL Tailscale: Jika Anda membagikan server (Share machine) ke akun Tailscale teman, atur bagian Access Controls (ACL) di dashboard admin Tailscale agar akun eksternal hanya diizinkan mengakses port 100.77.122.17:25565 dan 100.77.122.17:19132, sehingga port SSH dan panel administrasi Anda tetap terkunci hanya untuk perangkat milik Anda sendiri.

ohhh oke lupakan saja tentang perkataanku barusan. sekarang berikan saran kepadaku, fitur apa yang harus saya buat untuk homelabku yang sekiranya berguna dan bermanfaa? tolong berikan 10 saran

Automated Offsite World & Database Backup ke Google Drive (dengan Retensi)
Saat ini export-homelab-config.sh hanya mencadangkan file konfigurasi, belum mencakup data world Minecraft (/var/lib/pterodactyl/volumes/.../world), database Pterodactyl (ptero-db), dan database Nextcloud (nc-db). Karena penyimpanan server menggunakan HDD mekanis 500 GB yang berjalan 24/7, buat skrip terjadwal setiap pukul 03.00 WIB untuk menjalankan mysqldump dan mengompresi folder world menggunakan zstd (kompresi cepat dengan beban CPU rendah), lalu mengunggahnya ke Google Drive via rclone dengan rotasi otomatis 7 hari terakhir serta laporan ukuran/durasi ke Discord.

Emergency Graceful Shutdown & Battery Charge Limiter (Proteksi Mati Listrik)
Laptop yang tercolok charger terus-menerus berisiko mengalami degradasi baterai jika tertahan di 100%, sekaligus berisiko merusak database MariaDB dan chunk Minecraft jika listrik padam hingga baterai habis mendadak. Batasi pengisian maksimal baterai di 60–80% melalui charge_control_end_threshold pada /sys/class/power_supply/BAT*, dan tambahkan pemicu darurat pada homelab-watchdog.sh: saat charger terlepas dan kapasitas baterai menyentuh ≤ 10%, kirim peringatan kritis ke Discord, jalankan save-all serta docker stop pada seluruh container database/game, lalu matikan laptop secara aman (systemctl poweroff).

Auto-Sleep & Wake-on-Ping untuk Server Minecraft (Empty Server Hibernate)
Prosesor Core i3-1115G4 dan RAM 8 GB terus memproses tick dunia meskipun tidak ada pemain di dalam server. Tambahkan logika pemantauan di status-monitor (atau plugin hibernate di PaperMC) yang mendeteksi kondisi 0 pemain selama 15–20 menit: server otomatis menyimpan world dan masuk ke mode tidur/henti sementara sehingga penggunaan CPU turun ke ~0%, suhu laptop tetap dingin, dan konsumsi RAM bebas kembali ke sistem.

Bridge Chat & Notifikasi Event Minecraft ↔ Discord Dua Arah
Hubungkan aktivitas di dalam TRPL Survival (pemain bergabung/keluar, advancement, kematian, dan pesan chat) ke satu channel Discord khusus secara realtime, sekaligus izinkan anggota mengirim pesan dari Discord ke chat dalam game. Implementasinya bisa menggunakan plugin DiscordSRV pada PaperMC atau modul ringan di bot Python status-monitor yang membaca log container dan meneruskan balasan lewat koneksi RCON tanpa menambah beban container baru.

Riwayat Telemetri Jangka Panjang Berbasis SQLite di status-monitor
Grafik di status-monitor (:8090) saat ini hanya menyimpan data 5 menit terakhir di memori (deque(maxlen=60)) yang terhapus setiap kali container dimulai ulang. Simpan sampel metrik setiap 1 menit (CPU, suhu, RAM, TPS Minecraft, latensi jaringan, dan log waktu downtime) ke file database SQLite di volume /var/lib/homelab, sehingga dashboard dapat menampilkan grafik tren 24 jam hingga 7 hari serta menghitung persentase uptime bulanan.

Named Cloudflare Tunnel (Subdomain Tetap Tanpa Acak URL)
Container quick-tunnel dengan trycloudflare.com menghasilkan URL acak baru setiap kali restart dan tidak memiliki proteksi akses. Tingkatkan menjadi Named Cloudflare Tunnel menggunakan domain murah (seperti .my.id atau .web.id yang terhubung ke DNS Cloudflare gratis) untuk mendapatkan alamat permanen seperti status.domainkamu.my.id dan cloud.domainkamu.my.id, lengkap dengan fitur Cloudflare Access (Zero Trust OTP Email) agar halaman admin tetap aman meski diakses dari jaringan publik.

Local DNS & Ad-Blocker Jaringan (AdGuard Home) + Split DNS
Menjalankan container AdGuard Home (~60–80 MB RAM) memungkinkan seluruh perangkat di Wi-Fi lokal maupun klien yang terhubung via Tailscale terbebas dari iklan dan tracker di tingkat DNS. Selain itu, fitur DNS Rewrites di AdGuard Home mempermudah akses layanan memakai domain internal yang rapi seperti portal.evknz.local, panel.evknz.local, dan cloud.evknz.local tanpa bergantung pada mDNS Avahi yang sering tidak terbaca di perangkat Android.

Self-Hosted Git Server & CI/CD Auto-Deploy (Gitea)
Pasang Gitea (~120 MB RAM) sebagai server Git pribadi untuk menyimpan kode proyek kuliah, konfigurasi homelab, maupun pengembangan status-page dan bot Discord. Dengan menambahkan webhook lokal, setiap kali Anda melakukan git push dari laptop utama, server otomatis menjalankan git pull dan membangun ulang container terkait secara otomatis tanpa perlu masuk ke terminal SSH.

Pelacak Pembaruan Otomatis Plugin Minecraft & Docker Image
Memperbarui Geyser-Velocity, Floodgate, dan ViaVersion sangat krusial setiap kali klien Minecraft Bedrock di HP mendapat pembaruan versi dari Play Store/App Store. Buat skrip mingguan di cron/systemd yang memeriksa versi rilis terbaru dari API Modrinth, Hangar, dan GitHub dibandingkan versi .jar di folder plugin saat ini, lalu mengirimkan notifikasi ke Discord saat pembaruan lintas platform tersedia.

Quick File-Drop Portal dengan Tautan Kedaluwarsa Otomatis
Selain penyimpanan jangka panjang di Nextcloud, sediakan layanan berbagi berkas instan (ephemeral file sharing) seperti Pingvin Share atau fitur public drop-link Nextcloud yang terhubung ke Cloudflare Tunnel/Tailscale. Fitur ini memudahkan transfer file berukuran besar (rekaman layar, arsip tugas, atau modpack) antar HP, laptop, dan teman dengan batas waktu kedaluwarsa otomatis (misalnya terhapus otomatis setelah 24 jam) agar kapasitas HDD 500 GB tetap lega.

Yang saya setujui adalah nomer:

2, dengan catatan pembatasan baterainya di 80-90%, lalu atur batas pemicu darurat di 15%
3, sangat boleh diadopsi
5, boleh dan layak dicoba
6, mungkin ini sangat menarik untuk dicoba tetapi saat ini saya sedang tidak ingin mengeluarkan biaya sepeserpun
7, sangat boleh dan layak diimplementasikan
9, jika bisa buat sistem yang memeriksa seluruh update terbaru plugin dari seluruh server yang mengambil sumber dari web https://modrinth.com/ atau www-spigotmc-org
10, sangat boleh diimplementasikan, namun penggunalah yang mengatur kapan tautan kadaluarsanya (Misal diberi pilihan 1 jam hingga 1 minggu)


semua fitur yang kamu berikan sangat berguna bagiku, aku ingin kamu memberikan 10 saran lainnya kepadaku. saran yang saya terima kali ini kamu tampung dulu hingga saya memberikan perintah lebih lanjut atau kabar terbaru dari saya

Ketujuh fitur pilihan beserta penyesuaian khususnya sudah dicatat dan ditampung (tidak akan dieksekusi sampai ada perintah lebih lanjut dari Anda):

#2 Proteksi Baterai & Mati Listrik: Batas pengisian daya di 80–90% dan pemicu graceful shutdown darurat di 15%.

#3 Auto-Sleep Minecraft: Mode hibernasi otomatis saat server kosong.

#5 Riwayat Telemetri SQLite: Penyimpanan grafik jangka panjang di status-monitor.

#6 Tunnel Publik Gratis (Rp 0): Dicatat menggunakan opsi tanpa biaya domain berbayar (seperti subdomain gratis atau Tailscale Funnel).

#7 AdGuard Home & Split DNS: Pemblokir iklan tingkat DNS serta resolusi domain lokal.

#9 Pelacak Update Plugin Otomatis: Pemindaian seluruh plugin di semua server dari sumber Modrinth dan SpigotMC.

#10 Quick File-Drop Portal: Berbagi file dengan pilihan masa berlaku tautan oleh pengguna (1 jam hingga 1 minggu).

Berikut 10 saran fitur baru di luar daftar sebelumnya yang dirancang khusus untuk spesifikasi laptop server Anda (Intel Core i3-1115G4, RAM 8 GB, HDD 500 GB):

ZRAM Compressed Swap & OOM Priority Guard (Optimalisasi RAM 8 GB)
Mengaktifkan ZRAM (zstd/lz4) sebesar ~2–3 GB di dalam RAM sehingga lonjakan memori dari Java 25 (PaperMC + Velocity/Geyser) maupun Nextcloud dikompresi langsung di memori alih-alih menulis ke swap HDD 500 GB yang lambat. Ditambah pengaturan skor prioritas oom_score_adj agar proses krusial seperti sshd, tailscaled, dan wings tidak pernah dimatikan paksa oleh kernel saat RAM penuh.

SMART HDD Health Monitor & Pembersih Otomatis (smartmontools)
Karena server berjalan 24/7 menggunakan hard disk mekanis (HDD) 500 GB, skrip pemantau smartctl dapat membaca suhu piringan disk, jumlah reallocated sectors, dan jam pemakaian untuk mengirim peringatan dini ke Discord sebelum terjadi kerusakan fisik. Sistem ini juga otomatis membersihkan cache build Docker lama (docker builder prune) serta log sistem berlebih saat kapasitas disk menyentuh 85%.

Fail2Ban & Peringatan Percobaan Intrusi ke Discord
Memasang Fail2Ban untuk memantau log autentikasi SSH (:22), SFTP Pterodactyl (:2022), dan Nginx Proxy Manager (:80/:443). Jika ada perangkat di jaringan lokal (seperti Wi-Fi kampus atau kost) yang gagal login berulang kali, IP penyerang langsung diblokir sementara di firewall dan detail IP beserta port targetnya dikirim ke Discord.

Pre-Generate Map Otomatis Saat Kosong (Chunky Smart Scheduler)
Memanfaatkan plugin Chunky yang sudah terpasang di TRPL Survival melalui perintah RCON otomatis hanya pada jam sepi (misalnya pukul 01.00–05.00 WIB saat 0 pemain online) dan langsung dijeda (pause) begitu ada pemain masuk. Menghasilkan chunk peta terlebih dahulu menghilangkan lag pembacaan HDD secara drastis saat pemain menjelajah wilayah baru.

Scheduled Rolling Restart dengan Pengumuman Hitung Mundur In-Game
Instance Java 25 PaperMC dan Geyser yang menyala berhari-hari tanpa jeda cenderung mengalami fragmentasi memori heap. Penjadwal pintar pada pukul 04.00 WIB akan memeriksa jumlah pemain: jika kosong, server langsung restart; jika masih ada yang bermain, sistem mengirim pengumuman hitung mundur (title & chat) 5 menit sebelumnya, menjalankan save-all, lalu memulai ulang PaperMC dan Proxy secara berurutan.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 26 dari 151
FILE-INI          : part_026_dari_151.md
KATA-GLOBAL       : #100,491 s.d. #104,499 dari 650,101 kata
SHA256-ISI        : a517c3f4328a
ID-KELUAR         : [BATAS-026]  --> cocokkan dengan ID-MASUK di awal part_027_dari_151.md
BERLANJUT-KE      : part_027_dari_151.md (dimulai di kata global #104,500)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... & chat) 5 menit sebelumnya, menjalankan save-all, lalu memulai ulang PaperMC dan Proxy secara berurutan."
AWAL-BAGIAN-BARU  : "Upgrade Bot Discord ke Slash Commands (/) & Tombol Interaktif Meningkatkan bot discord.py di status-monitor ..."
=============================================================== -->
