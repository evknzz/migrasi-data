<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 24 dari 151
FILE-INI          : part_024_dari_151.md
KATA-GLOBAL       : #92,442 s.d. #96,455 dari 650,101 kata (4,014 kata)
SHA256-ISI        : 895405ee7d8c
ID-MASUK          : [BATAS-023]  <-- cocokkan dengan ID-KELUAR di akhir part_023_dari_151.md
TERSAMBUNG-DARI   : part_023_dari_151.md (berakhir di kata global #92,441)
AKHIR-BAGIAN-LALU : "... (memperbaiki penyensoran --token sekaligus memberi batas waktu 30 detik pada rclone agar tidak pernah menggantung):"
AWAL-BAGIAN-INI   : "Bash sudo tee /usr/local/bin/export-homelab-config.sh > /dev/null <<'EOF' #!/usr/bin/env bash OUT_FILE="/home/evankece325/homelab-config-snapshot.txt" redact() { sed -E 's/--token ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Bash
sudo tee /usr/local/bin/export-homelab-config.sh > /dev/null <<'EOF'
#!/usr/bin/env bash

OUT_FILE="/home/evankece325/homelab-config-snapshot.txt"

redact() {
  sed -E 's/--token [^ ]+/--token [REDACTED]/g; s/^([[:space:]]*(token|secret|password|APP_KEY|CLIENT_KEY|RCON_PASSWORD|DISCORD_BOT_TOKEN|DISCORD_WEBHOOK|MYSQL_PASSWORD|MYSQL_ROOT_PASSWORD|management-server-secret|management-server-tls-keystore-password|rcon\.password)[[:space:]]*[:=][[:space:]]*).*/\1[REDACTED]/Ig'
}

{
  echo "=== HOMELAB CONFIG SNAPSHOT ($(date '+%Y-%m-%d %H:%M:%S')) ==="
  echo ""
  echo "--- 1. NETWORK & FIREWALL ---"
  ip -4 -brief addr
  echo ""
  ufw status numbered 2>/dev/null || true

  echo ""
  echo "--- 2. DOCKER CONTAINERS ---"
  docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"

  echo ""
  echo "--- 3. PTERODACTYL WINGS (/etc/pterodactyl/config.yml) ---"
  [[ -f /etc/pterodactyl/config.yml ]] && cat /etc/pterodactyl/config.yml | redact

  echo ""
  echo "--- 4. VELOCITY PROXY (velocity.toml) ---"
  PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
  [[ -f "$PROXY_VOL/velocity.toml" ]] && cat "$PROXY_VOL/velocity.toml" | redact

  echo ""
  echo "--- 5. PAPERMC SURVIVAL (server.properties & paper-global.yml) ---"
  PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
  [[ -f "$PAPER_VOL/server.properties" ]] && cat "$PAPER_VOL/server.properties" | redact
  if [[ -f "$PAPER_VOL/config/paper-global.yml" ]]; then
    echo ""
    echo ">>> FILE: paper-global.yml <<<"
    cat "$PAPER_VOL/config/paper-global.yml" | redact
  fi

  echo ""
  echo "--- 6. MINECRAFT PLUGINS & GEYSER ---"
  echo ">>> Proxy Plugins <<<"
  ls -1 "$PROXY_VOL/plugins" 2>/dev/null || true
  echo ">>> Survival Plugins <<<"
  ls -1 "$PAPER_VOL/plugins" 2>/dev/null || true
  for gcfg in "$PROXY_VOL/plugins/Geyser-Velocity/config.yml" "$PAPER_VOL/plugins/Geyser-Spigot/config.yml"; do
    if [[ -f "$gcfg" ]]; then
      echo ">>> FILE: $gcfg <<<"
      cat "$gcfg" | redact
    fi
  done

  echo ""
  echo "--- 7. CUSTOM AUTOMATION SCRIPTS & SYSTEMD ---"
  for script in /usr/local/bin/homelab-sync-ip.sh /usr/local/bin/sync-ptero-node.sh /etc/networkd-dispatcher/routable.d/50-homelab-sync /etc/systemd/system/homelab-ip-watchdog.service; do
    if [[ -f "$script" ]]; then
      echo ">>> FILE: $script <<<"
      cat "$script" | redact
      echo ""
    fi
  done

  echo "--- 8. DOCKER COMPOSE FILES ---"
  find /home/evankece325 /opt /srv -maxdepth 3 -name "docker-compose*.yml" 2>/dev/null | while read -r f; do
    echo ">>> FILE: $f <<<"
    cat "$f" | redact
    echo ""
  done

  echo "--- 9. STATUS-PAGE CUSTOM SOURCE CODE ---"
  if [[ -d /home/evankece325/homelab/status-page ]]; then
    find /home/evankece325/homelab/status-page -maxdepth 3 -type f \
      ! -path "*/venv/*" ! -path "*/__pycache__/*" ! -path "*/node_modules/*" ! -name ".env*" | sort | while read -r src; do
      echo ">>> FILE: $src <<<"
      cat "$src" | redact
      echo ""
    done
  fi

  echo "--- 10. CLOUDFLARED & STATUS-MONITOR LOGS ---"
  for cname in quick-tunnel cloudflared-status; do
    if docker ps -a --format '{{.Names}}' | grep -q "^${cname}$"; then
      echo ">>> CONTAINER CMD: $cname <<<"
      docker inspect --format '{{.Config.Cmd}}' "$cname" | redact
    fi
  done
  echo ">>> LOGS: status-monitor (last 20 lines) <<<"
  docker logs --tail 20 status-monitor 2>&1 || true
} > "$OUT_FILE"

chown evankece325:evankece325 "$OUT_FILE"
sudo -u evankece325 rclone copy --contimeout 10s --timeout 30s --retries 1 "$OUT_FILE" gdrive:Homelab-Backup/
echo "Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive."
EOF

sudo chmod +x /usr/local/bin/export-homelab-config.sh
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal selesai dalam beberapa detik dan mencetak Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

Periksa Dasbor status-monitor & Pulihkan cloudflared-status Jika Dipakai
Jalankan pemeriksaan container berikut untuk memastikan status-monitor tetap berjalan normal:

Bash
docker ps --filter "name=status-monitor"
Verifikasi: Container status-monitor tercatat berstatus Up dan halaman dasbor terbuka di [http://192.168.1.105:8090](http://192.168.1.105:8090) (atau [http://evknz.local:8090](http://evknz.local:8090)). Sebagai catatan tambahan, opsi --remove-orphans tadi ikut menghapus container cloudflared-status; jika kamu masih memakai Cloudflare Tunnel dengan token tersebut untuk mengakses halaman status dari luar jaringan, jalankan ulang docker run -d --name cloudflared-status --restart unless-stopped cloudflare/cloudflared:latest tunnel --no-autoupdate run --token <TOKEN_TUNNEL_KAMU>.   
image_f8d540.png

setelah ini, apakah ada hal lain yang perlu diperbaiki atau di optimasi?

Berdasarkan hasil audit pada homelab-config-snapshot (2).txt, konfigurasi lintas platform Java (25565) dan Bedrock (19132) sudah aktif, tetapi terdapat satu bug aktif pada dasbor monitoring (404 Not Found) serta beberapa celah stabilitas dan konfigurasi sisa yang perlu diperbaiki:

Bug Endpoint /api/logs Hilang: Log status-monitor mencatat galat GET /api/logs?target=minecraft&lines=40 404 Not Found setiap 3 detik karena rute tersebut belum terpasang di main.py, membuat kotak Live Console Logs gagal memuat log.

Timeout Ekstrem & Validasi Chat Velocity: Nilai connection-timeout = 5000000000000 dan read-timeout = 30000000000000000 di velocity.toml membuat koneksi mati tidak pernah diputus otomatis. Selain itu, force-key-authentication = true pada Velocity dan enforce-secure-profile=true pada TRPL Survival berisiko memicu kick saat pemain offline-mode atau Bedrock mengirim pesan karena proxy berjalan dengan online-mode = false.

Stabilitas I/O & Anti-Flight PaperMC: Opsi sync-chunk-writes=true memaksa fsync sinkron pada penyimpanan laptop saat menyimpan chunk (memicu penurunan TPS), sedangkan allow-flight=false sering keliru mengeluarkan pemain Bedrock saat melakukan bridging atau mengalami lonjakan latensi.

Tampilan MOTD & Cache Skin Bedrock: Pada velocity.toml, seluruh bagian [ping-passthrough] masih bernilai false sehingga kedua platform hanya melihat "A Velocity Server" alih-alih MOTD dan jumlah pemain asli dari TRPL Survival, sementara cache-images: 0 di Geyser membuat skin Bedrock diunduh ulang setiap kali login.

Sisa Folder Lama & Hardcode IP Kampus: Folder konfigurasi lama Geyser-Spigot masih tertinggal di direktori plugin TRPL Survival, APP_URL Pterodactyl masih memakai IP kampus lama (10.80.0.73), dan pesan webhook Discord belum mencantumkan port Bedrock 19132.


homelab-config-snapshot (2).txt
1. Pulihkan Fitur Live Console Logs (/api/logs) di status-monitor
Jalankan perintah berikut untuk menambahkan kembali endpoint /api/logs ke main.py (mendukung pembacaan frame log Docker multiplexed maupun raw) dan membangun ulang container status-monitor:

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

if "/api/logs" not in code:
    logs_route = '''
@app.get("/api/logs")
async def get_logs(target: str = "minecraft", lines: int = 40):
    lines = max(1, min(200, lines))
    target_map = {
        "minecraft": ("9c4f24b6-2000-4ed1-82e4-d9a93460e8b9", "TRPL Survival"),
        "proxy": ("f32b74ed-cbe2-49fc-8e19-d5f192bb846e", "Proxy TRPL"),
    }
    cid, label = target_map.get(target, (target, target))
    if not re.match(r"^[a-zA-Z0-9_.-]+$", cid):
        return {"container": label, "lines": ["Target container tidak valid."]}

    try:
        transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
        async with httpx.AsyncClient(transport=transport, timeout=3.0) as client:
            res = await client.get(f"http://docker/containers/{cid}/logs?stdout=true&stderr=true&tail={lines}")
            if res.status_code != 200:
                return {"container": label, "lines": [f"Log tidak tersedia (HTTP {res.status_code})"]}
            raw = res.content
            idx, chunks = 0, []
            while idx + 8 <= len(raw):
                if raw[idx] in (0, 1, 2) and raw[idx + 1:idx + 4] == b"\\x00\\x00\\x00":
                    frame_len = int.from_bytes(raw[idx + 4:idx + 8], "big")
                    idx += 8
                    chunks.append(raw[idx:idx + frame_len].decode("utf-8", errors="replace"))
                    idx += frame_len
                else:
                    chunks.append(raw[idx:].decode("utf-8", errors="replace"))
                    break
            clean = re.sub(r"\\x1b\\[[0-9;]*[mK]", "", "".join(chunks))
            return {"container": label, "lines": clean.splitlines()[-lines:]}
    except Exception as e:
        return {"container": label, "lines": [f"Gagal membaca log: {e}"]}


@app.get("/")'''
    code = code.replace('@app.get("/")', logs_route, 1)
    with open("main.py", "w", encoding="utf-8") as f:
        f.write(code)
    print("Endpoint /api/logs berhasil ditambahkan.")
else:
    print("Endpoint /api/logs sudah ada.")
PY

docker compose up -d --build
Verifikasi: Buka [http://192.168.1.105:8090](http://192.168.1.105:8090) di browser; kotak Live Console Logs langsung menampilkan baris log terbaru dari TRPL Survival, dan docker logs --tail 10 status-monitor tidak lagi memunculkan galat 404 Not Found.

2. Optimasi Konfigurasi Velocity, PaperMC, & Geyser-Velocity
Jalankan blok perintah berikut untuk memperbaiki nilai timeout dan ping-passthrough di velocity.toml, menyelaraskan aturan chat/I/O/flight di server.properties, mengaktifkan cache skin Geyser, serta menghapus sisa folder Geyser-Spigot:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

# 1. Perbaiki velocity.toml
sudo sed -i 's/^force-key-authentication = .*/force-key-authentication = false/' "$PROXY_VOL/velocity.toml"
sudo sed -i 's/^\(\s*connection-timeout = \).*/\15000/' "$PROXY_VOL/velocity.toml"
sudo sed -i 's/^\(\s*read-timeout = \).*/\130000/' "$PROXY_VOL/velocity.toml"
sudo sed -i '/"10\.80\.0\.73:25555"/d' "$PROXY_VOL/velocity.toml"
sudo sed -i '/^\[ping-passthrough\]/,/^$/ {
  s/^\(\s*version = \).*/\1true/
  s/^\(\s*players = \).*/\1true/
  s/^\(\s*description = \).*/\1true/
  s/^\(\s*favicon = \).*/\1true/
}' "$PROXY_VOL/velocity.toml"

# 2. Optimasi server.properties TRPL Survival
sudo sed -i 's/^enforce-secure-profile=.*/enforce-secure-profile=false/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^sync-chunk-writes=.*/sync-chunk-writes=false/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^allow-flight=.*/allow-flight=true/' "$PAPER_VOL/server.properties"

# 3. Aktifkan cache skin Geyser & bersihkan sisa folder Geyser-Spigot
sudo sed -i 's/^\(\s*server-name:\).*/\1 TRPL Survival/' "$PROXY_VOL/plugins/Geyser-Velocity/config.yml"
sudo sed -i 's/^\(\s*cache-images:\).*/\1 7/' "$PROXY_VOL/plugins/Geyser-Velocity/config.yml"
sudo rm -rf "$PAPER_VOL/plugins/Geyser-Spigot"

sudo chown -R pterodactyl:pterodactyl "$PROXY_VOL" "$PAPER_VOL"
sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
sleep 3
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Cek daftar server di klien Minecraft Java maupun Bedrock; MOTD dan jumlah slot pemain kini mengikuti konfigurasi TRPL Survival (20 slot) secara sinkron, dan perintah sudo ls "$PAPER_VOL/plugins" tidak lagi menampilkan folder Geyser-Spigot.

3. Rapikan APP_URL Pterodactyl & Notifikasi Webhook IP Wi-Fi
Jalankan perintah berikut untuk mengganti IP kampus lama pada docker-compose.yml Pterodactyl dengan alamat mDNS evknz.local, menambahkan dukungan port Bedrock 19132 pada notifikasi Discord di /usr/local/bin/homelab-sync-ip.sh, dan mengunggah ulang snapshot konfigurasi:

Bash
# 1. Perbarui APP_URL Pterodactyl ke evknz.local
sed -i 's|APP_URL: "http://10\.80\.0\.73:8080"|APP_URL: "http://evknz.local:8080"|' /home/evankece325/homelab/pterodactyl/docker-compose.yml
docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d panel

# 2. Tambahkan info Bedrock (19132) & evknz.local pada notifikasi IP Discord
sudo sed -i 's|f"- \*\*Minecraft Java:\*\* `{ip}:25565` / `evknz.local:25565`\\n"|f"- **Minecraft Java:** `{ip}` (`evknz.local`) • Port `25565`\\n"\n    f"- **Minecraft Bedrock:** `{ip}` (`evknz.local`) • Port `19132`\\n"|' /usr/local/bin/homelab-sync-ip.sh

# 3. Simpan snapshot terbaru ke Google Drive
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive., dan panel Pterodactyl dapat diakses tanpa peringatan Mixed/Origin mismatch melalui [http://evknz.local:8080](http://evknz.local:8080) maupun [http://192.168.1.105:8080](http://192.168.1.105:8080).

setelah ini, apakah ada hal lain yang perlu diperbaiki atau di optimasi?

Berdasarkan pemeriksaan terhadap homelab-config-snapshot (3).txt, konfigurasi lintas platform pada Proxy TRPL (25565 dan 19132), parameter timeout Velocity, serta aturan chat/chunk PaperMC sudah terpasang dengan benar, tetapi masih terdapat satu bug yang belum terpasang pada status-monitor serta beberapa optimasi penting untuk spesifikasi laptop server (Intel Core i3-1115G4, RAM 8 GB, HDD 500 GB):   
homelab-config-snapshot (3).txt

Endpoint /api/logs Masih 404 Not Found: Kode main.py pada snapshot terbaru belum memuat rute /api/logs, sehingga kotak Live Console Logs di dasbor [http://192.168.1.105:8090](http://192.168.1.105:8090) masih gagal memuat log setiap 3 detik dan avatar pemain Bedrock (yang diawali tanda titik seperti .NamaPemain) berpotensi gagal dimuat oleh mc-heads.net.

Beban I/O HDD & CPU dari simulation-distance=10: Pada penyimpanan laptop berbasis HDD 500 GB dengan RAM 8 GB yang berbagi beban bersama Nextcloud, Pterodactyl Panel, MariaDB, dan Redis, nilai bawaan simulation-distance=10 memaksa server memproses logika entity dan redstone pada 441 chunk per pemain; menurunkannya ke 6 (dengan view-distance=8) memangkas beban disk dan CPU hingga sekitar 50–60% tanpa mengurangi kenyamanan jarak pandang.

MOTD Default & Aturan Firewall 25555/udp: server.properties masih memakai teks bawaan motd=A Minecraft Server (yang kini diteruskan ke daftar server pemain karena ping-passthrough aktif), sementara port 25555/udp di UFW terbuka ke Anywhere padahal hanya port 19132/udp pada proxy yang menerima koneksi Bedrock.   
homelab-config-snapshot (3).txt

1. Pasang Endpoint /api/logs & Perbaiki Avatar Pemain Bedrock di status-monitor
Jalankan blok perintah berikut untuk menambahkan rute /api/logs ke main.py, membersihkan awalan titik (.) pada URL avatar pemain Bedrock di static/index.html, lalu membangun ulang container status-monitor:

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

if "/api/logs" not in code:
    logs_route = '''
@app.get("/api/logs")
async def get_logs(target: str = "minecraft", lines: int = 40):
    lines = max(1, min(200, lines))
    target_map = {
        "minecraft": ("9c4f24b6-2000-4ed1-82e4-d9a93460e8b9", "TRPL Survival"),
        "proxy": ("f32b74ed-cbe2-49fc-8e19-d5f192bb846e", "Proxy TRPL"),
    }
    cid, label = target_map.get(target, (target, target))
    if not re.match(r"^[a-zA-Z0-9_.-]+$", cid):
        return {"container": label, "lines": ["Target container tidak valid."]}

    try:
        transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
        async with httpx.AsyncClient(transport=transport, timeout=3.0) as client:
            res = await client.get(f"http://docker/containers/{cid}/logs?stdout=true&stderr=true&tail={lines}")
            if res.status_code != 200:
                return {"container": label, "lines": [f"Log tidak tersedia (HTTP {res.status_code})"]}
            raw = res.content
            idx, chunks = 0, []
            while idx + 8 <= len(raw):
                if raw[idx] in (0, 1, 2) and raw[idx + 1:idx + 4] == b"\\x00\\x00\\x00":
                    frame_len = int.from_bytes(raw[idx + 4:idx + 8], "big")
                    idx += 8
                    chunks.append(raw[idx:idx + frame_len].decode("utf-8", errors="replace"))
                    idx += frame_len
                else:
                    chunks.append(raw[idx:].decode("utf-8", errors="replace"))
                    break
            clean = re.sub(r"\\x1b\\[[0-9;]*[mK]", "", "".join(chunks))
            return {"container": label, "lines": clean.splitlines()[-lines:]}
    except Exception as e:
        return {"container": label, "lines": [f"Gagal membaca log: {e}"]}


@app.get("/")'''
    assert '@app.get("/")' in code, "Anchor @app.get('/') tidak ditemukan"
    code = code.replace('@app.get("/")', logs_route, 1)
    with open("main.py", "w", encoding="utf-8") as f:
        f.write(code)
    print("Endpoint /api/logs berhasil ditambahkan ke main.py.")
else:
    print("Endpoint /api/logs sudah terpasang.")

with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

old_img = 'https://mc-heads.net/avatar/${name}/24'
new_img = "https://mc-heads.net/avatar/${name.replace(/^\\./, '')}/24"
if old_img in html:
    html = html.replace(old_img, new_img)
    with open("static/index.html", "w", encoding="utf-8") as f:
        f.write(html)
    print("URL avatar Bedrock pada index.html berhasil diperbaiki.")
PY

docker compose up -d --build
Verifikasi: Jalankan docker logs --tail 10 status-monitor setelah membuka [http://192.168.1.105:8090](http://192.168.1.105:8090); status respons berubah menjadi GET /api/logs?target=minecraft&lines=40 HTTP/1.1" 200 OK dan kotak Live Console Logs menampilkan isi konsol server.

2. Optimasi Jarak Simulasi HDD, MOTD Server, & Tutup Port 25555/udp
Jalankan perintah berikut untuk menyesuaikan simulation-distance dan view-distance agar ringan di HDD laptop, mempercantik MOTD server lintas platform, serta menutup port UDP 25555 yang tidak terpakai pada firewall UFW:

Bash
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

sudo sed -i 's/^simulation-distance=.*/simulation-distance=6/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^view-distance=.*/view-distance=8/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^motd=.*/motd=\\u00A7b\\u00A7lTRPL Survival \\u00A77- \\u00A7fJava \\& Bedrock/' "$PAPER_VOL/server.properties"
sudo chown pterodactyl:pterodactyl "$PAPER_VOL/server.properties"

sudo ufw delete allow 25555/udp 2>/dev/null || true
sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
Verifikasi: Segarkan daftar server di klien Minecraft Java maupun Bedrock; judul server kini tampil sebagai TRPL Survival - Java & Bedrock, dan sudo ufw status tidak lagi menampilkan aturan 25555/udp.

3. Simpan Snapshot Konfigurasi Bersih ke Google Drive
Perbarui berkas cadangan konfigurasi di Google Drive agar merekam kondisi terbaru seluruh container dan perbaikan di atas:

Bash
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive. dalam beberapa detik tanpa tertahan.

aku ingin menghapuskan log atau console pada status-monitor

Untuk menghapus tampilan Live Console Logs beserta proses pengambilan log otomatisnya dari dasbor status-monitor, hapus bagian HTML dan polling JavaScript pada /home/evankece325/homelab/status-page/static/index.html (serta rute /api/logs di main.py jika sudah terpasang), lalu bangun ulang container. Menghapus fitur ini juga mencegah log konsol server tampil secara publik saat halaman status dibagikan melalui quick-tunnel.   
homelab-config-snapshot (3).txt

Hapus Bagian Console Logs dari static/index.html & main.py
Jalankan blok perintah berikut di terminal Ubuntu Server untuk membersihkan elemen UI Live Console Logs, menghentikan interval refresh log setiap 3 detik pada frontend, serta menghapus endpoint /api/logs dari backend jika ada:   
homelab-config-snapshot (3).txt

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
import re

with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

html = html.replace(
    "Telemetri perangkat keras laptop, Docker stack, dan live console server",
    "Telemetri perangkat keras laptop dan status Docker stack",
)
html = re.sub(r'\s*<!-- Live Console Logs -->.*?</section>', '', html, count=1, flags=re.DOTALL)
html = re.sub(r'\n\s*let logAutoRefresh = true;', '', html)
html = re.sub(r'\n\s*let containerOptionsLoaded = false;', '', html)
html = re.sub(r'\s*function toggleLogStream\(\).*?(?=\n\s*const ctx =)', '', html, count=1, flags=re.DOTALL)
html = re.sub(
    r'\s*if \(!containerOptionsLoaded && data\.containers\.length > 0\) \{.*?containerOptionsLoaded = true;\s*\}',
    '',
    html,
    count=1,
    flags=re.DOTALL,
)
html = re.sub(r'\n\s*refreshLogs\(\);', '', html)
html = re.sub(r'\s*setInterval\(\(\) => \{\s*if \(logAutoRefresh\) refreshLogs\(\);\s*\}, 3000\);', '', html)

with open("static/index.html", "w", encoding="utf-8") as f:
    f.write(html)

with open("main.py", "r", encoding="utf-8") as f:
    py_code = f.read()

py_cleaned = re.sub(r'\n*@app\.get\("/api/logs"\).*?(?=\n@app\.get\("/"\))', '\n\n', py_code, count=1, flags=re.DOTALL)
with open("main.py", "w", encoding="utf-8") as f:
    f.write(py_cleaned)

print("Komponen Live Console Logs berhasil dihapus dari index.html dan main.py.")
PY
Verifikasi: Terminal mencetak Komponen Live Console Logs berhasil dihapus dari index.html dan main.py., dan perintah grep -c "Live Console Logs" static/index.html menghasilkan 0.

Bangun Ulang Container status-monitor
Terapkan perubahan kode dengan membangun ulang citra Docker status-monitor:

Bash
docker compose up -d --build
Verifikasi: Muat ulang halaman [http://192.168.1.105:8090](http://192.168.1.105:8090) (atau [http://evknz.local:8090](http://evknz.local:8090)) di browser; kotak Live Console Logs sudah hilang sepenuhnya di antara kartu status Minecraft dan Node Pterodactyl, serta docker logs --tail 10 status-monitor hanya mencatat permintaan GET /api/status tanpa request ke /api/logs.   
homelab-config-snapshot (3).txt

Perbarui Berkas Snapshot Konfigurasi di Google Drive
Simpan versi terbaru kode status-page ke cadangan Google Drive agar sinkron:

Bash
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal menampilkan pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

aku ingin mengubah ini menjadi tampilan yang lebih modern, informatif, dan tidak repeat funcion. artinya hal yang sudah ada di halaman status-page tidak ditampilkan disini.

Agar tidak tumpang tindih dengan Status Monitor (:8090) yang sudah menangani seluruh telemetri CPU/RAM/baterai, status container Docker, dan daftar pemain realtime, halaman utama Nginx Proxy Manager (:80) sebaiknya difokuskan sebagai Gateway & Panduan Koneksi Lintas Platform. Halaman ini menyajikan informasi statis-interaktif yang tidak tersedia di status-page—seperti panduan masuk untuk pemain Java maupun Bedrock, deteksi alamat host otomatis (evknz.local atau IP aktif), peta port jaringan, dan referensi cepat perintah bot Discord—dengan tampilan Bento Grid bernuansa liquid glass tanpa bergantung pada CDN eksternal.   
homelab-config-snapshot (3).txt
+ 1

Kode Custom HTML untuk Nginx Proxy Manager
Salin seluruh kode berikut dan tempelkan ke kolom Custom HTML pada menu Settings → Default Site di Nginx Proxy Manager ([http://192.168.1.105:81/settings](http://192.168.1.105:81/settings)):   
image_fa1b1d.png

HTML
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TRPL Homelab — Gateway & Panduan Koneksi</title>
  <style>
    :root {
      --bg-base: #060913;
      --bg-card: rgba(15, 23, 42, 0.62);
      --bg-card-hover: rgba(23, 35, 62, 0.78);
      --bg-chip: rgba(9, 14, 28, 0.72);
      --border-glass: rgba(148, 163, 184, 0.14);
      --border-highlight: rgba(56, 189, 248, 0.38);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --text-dim: #64748b;
      --sky: #38bdf8;
      --indigo: #818cf8;
      --emerald: #34d399;
      --amber: #fbbf24;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background-color: var(--bg-base);
      background-image:
        radial-gradient(circle at 12% 10%, rgba(56, 189, 248, 0.14), transparent 36%),
        radial-gradient(circle at 88% 18%, rgba(129, 140, 248, 0.14), transparent 38%),
        radial-gradient(circle at 50% 95%, rgba(52, 211, 153, 0.08), transparent 42%);
      color: var(--text-main);
      min-height: 100vh;
      line-height: 1.55;
      padding: 2rem 1.25rem 3.5rem;
    }

    .container {
      max-width: 1080px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .glass {
      background: var(--bg-card);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border-glass);
      border-radius: 20px;
      box-shadow: 0 18px 40px -18px rgba(0, 0, 0, 0.65);
      transition: border-color 0.25s ease, transform 0.25s ease, background 0.25s ease;
    }

    .glass:hover {
      border-color: rgba(148, 163, 184, 0.26);
    }

    /* Hero Banner */
    .hero {
      padding: 2rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
      position: relative;
      overflow: hidden;
    }

    .hero::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(120deg, rgba(56, 189, 248, 0.06), transparent 55%);
      pointer-events: none;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--sky);
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(56, 189, 248, 0.24);
      padding: 0.32rem 0.75rem;
      border-radius: 999px;
      margin-bottom: 0.85rem;
    }

    .hero h1 {
      font-size: clamp(1.55rem, 2.8vw, 2.15rem);
      font-weight: 700;
      letter-spacing: -0.025em;
      color: #ffffff;
    }

    .hero p {
      color: var(--text-muted);
      font-size: 0.94rem;
      max-width: 560px;
      margin-top: 0.45rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      z-index: 1;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.55rem;
      font-size: 0.86rem;
      font-weight: 600;
      padding: 0.72rem 1.15rem;
      border-radius: 12px;
      text-decoration: none;
      cursor: pointer;
      border: 1px solid transparent;
      transition: all 0.2s ease;
    }

    .btn-primary {
      background: linear-gradient(135deg, #0284c7, #4f46e5);
      color: #ffffff;
      box-shadow: 0 8px 20px -6px rgba(56, 189, 248, 0.45);
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      filter: brightness(1.08);
    }

    .btn-secondary {
      background: var(--bg-chip);
      color: var(--text-main);
      border-color: var(--border-glass);
    }

    .btn-secondary:hover {
      background: var(--bg-card-hover);
      border-color: var(--border-highlight);
    }

    /* Section Title */
    .section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      margin-bottom: 0.85rem;
      padding: 0 0.2rem;
    }

    .section-head h2 {
      font-size: 1.02rem;
      font-weight: 600;
      color: #f1f5f9;
      letter-spacing: -0.01em;
    }

    .section-head span {
      font-size: 0.78rem;
      color: var(--text-dim);
    }

    /* Grid Layouts */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 1.25rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.1rem;
    }

    /* Minecraft Edition Cards */
    .edition-card {
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 1.15rem;
    }

    .edition-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .badge {
      font-size: 0.72rem;
      font-weight: 600;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      letter-spacing: 0.02em;
    }

    .badge-java {
      background: rgba(56, 189, 248, 0.14);
      color: var(--sky);
      border: 1px solid rgba(56, 189, 248, 0.28);
    }

    .badge-bedrock {
      background: rgba(52, 211, 153, 0.14);
      color: var(--emerald);
      border: 1px solid rgba(52, 211, 153, 0.28);
    }

    .edition-card h3 {
      font-size: 1.12rem;
      font-weight: 700;
      color: #ffffff;
    }

    .edition-desc {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-top: 0.25rem;
    }

    .addr-box {
      background: var(--bg-chip);
      border: 1px solid var(--border-glass);
      border-radius: 14px;
      padding: 0.85rem 1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .addr-meta {
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .addr-label {
      font-size: 0.72rem;
      color: var(--text-dim);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .addr-value {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.92rem;
      font-weight: 600;
      color: #f8fafc;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      margin-top: 0.15rem;
    }

    .copy-btn {
      background: rgba(148, 163, 184, 0.12);
      color: #e2e8f0;
      border: 1px solid rgba(148, 163, 184, 0.2);
      border-radius: 10px;
      padding: 0.48rem 0.8rem;
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
      flex-shrink: 0;
      transition: all 0.18s ease;
    }

    .copy-btn:hover {
      background: rgba(56, 189, 248, 0.18);
      border-color: var(--border-highlight);
      color: #ffffff;
    }

    .copy-btn.copied {
      background: rgba(52, 211, 153, 0.2);
      border-color: rgba(52, 211, 153, 0.45);
      color: var(--emerald);
    }

    .steps {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 0.45rem;
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    .steps li {
      display: flex;
      align-items: baseline;
      gap: 0.55rem;
    }

    .steps li::before {
      content: "•";
      color: var(--sky);
      font-weight: 700;
    }

    code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.8rem;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.18);
      padding: 0.1rem 0.4rem;
      border-radius: 6px;
      color: #e2e8f0;
    }

    /* Info & Port Topology Cards */
    .info-card {
      padding: 1.35rem;
    }

    .info-card h3 {
      font-size: 0.96rem;
      font-weight: 600;
      color: #ffffff;
      margin-bottom: 0.75rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .port-list {
      display: flex;
      flex-direction: column;
      gap: 0.55rem;
    }

    .port-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      background: var(--bg-chip);
      border: 1px solid var(--border-glass);
      padding: 0.55rem 0.8rem;
      border-radius: 10px;
      font-size: 0.82rem;
    }

    .port-name {
      color: var(--text-muted);
    }

    .port-tag {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--sky);
    }

    /* Command Chips */
    .cmd-list {
      display: flex;
      flex-direction: column;
      gap: 0.55rem;
    }

    .cmd-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      background: var(--bg-chip);
      border: 1px solid var(--border-glass);
      padding: 0.55rem 0.8rem;
      border-radius: 10px;
      cursor: pointer;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .cmd-item:hover {
      border-color: var(--border-highlight);
      background: var(--bg-card-hover);
    }

    .cmd-item span {
      font-size: 0.8rem;
      color: var(--text-muted);
      text-align: right;
    }

    /* Footer Admin Links */
    .footer-bar {
      padding: 1.15rem 1.5rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      font-size: 0.82rem;
      color: var(--text-dim);
    }

    .admin-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
    }

    .admin-links a {
      color: var(--text-muted);
      text-decoration: none;
      background: var(--bg-chip);
      border: 1px solid var(--border-glass);
      padding: 0.42rem 0.8rem;
      border-radius: 10px;
      font-weight: 500;
      transition: all 0.2s ease;
    }

    .admin-links a:hover {
      color: #ffffff;
      border-color: var(--border-highlight);
    }
  </style>
</head>
<body>
  <main class="container">
    <!-- Hero Gateway -->
    <section class="glass hero">
      <div>
        <div class="eyebrow">Local Gateway • <span id="active-host-badge">evknz.local</span></div>
        <h1>TRPL Homelab Portal</h1>
        <p>
          Gerbang akses jaringan lokal untuk server permainan lintas platform dan layanan penyimpanan pribadi.
          Untuk memantau beban perangkat keras, container Docker, dan pemain aktif secara langsung, buka halaman Status Monitor.
        </p>
      </div>
      <div class="hero-actions">
        <a id="link-status" href="http://evknz.local:8090" target="_blank" rel="noopener" class="btn btn-primary">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"></polyline></svg>
          Buka Status Monitor
        </a>
        <a id="link-nextcloud" href="http://evknz.local:8081" target="_blank" rel="noopener" class="btn btn-secondary">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17.5 19H9a7 7 0 1 1 6.71-9h1.79a4.5 4.5 0 1 1 0 9Z"></path></svg>
          Nextcloud Storage
        </a>
      </div>
    </section>

    <!-- Panduan Koneksi Minecraft Cross-Play -->
    <div>
      <div class="section-head">
        <h2>Panduan Koneksi TRPL Survival (Cross-Play)</h2>
        <span>Terhubung melalui Velocity + Geyser/Floodgate</span>
      </div>
      <div class="grid-2">
        <!-- Java Edition -->
        <article class="glass edition-card">
          <div>
            <div class="edition-top">
              <div>
                <h3>Minecraft Java Edition</h3>
                <p class="edition-desc">Untuk pemain PC (Windows, Linux, macOS) tanpa perlu mengubah nomor port.</p>
              </div>
              <span class="badge badge-java">PC • TCP 25565</span>
            </div>
          </div>

          <div class="addr-box">
            <div class="addr-meta">
              <span class="addr-label">Server Address (Port Default)</span>
              <span class="addr-value" id="java-addr">evknz.local</span>
            </div>
            <button class="copy-btn" onclick="copyValue('java-addr', this)">Salin</button>
          </div>

          <ul class="steps">
            <li>Pastikan perangkat terhubung ke jaringan Wi-Fi yang sama dengan server.</li>
            <li>Buka menu <strong>Multiplayer → Direct Connection / Add Server</strong>.</li>
            <li>Masukkan <code>evknz.local</code> (atau <code id="java-ip-hint">192.168.1.105</code>) tanpa menambahkan port.</li>
          </ul>
        </article>

        <!-- Bedrock Edition -->
        <article class="glass edition-card">
          <div>
            <div class="edition-top">
              <div>
                <h3>Minecraft Bedrock Edition</h3>
                <p class="edition-desc">Untuk pemain HP (Android/iOS) dan Windows Bedrock Edition dalam dunia yang sama.</p>
              </div>
              <span class="badge badge-bedrock">Mobile • UDP/TCP 19132</span>
            </div>
          </div>

          <div class="addr-box">
            <div class="addr-meta">
              <span class="addr-label">Server Address & Port Default</span>
              <span class="addr-value" id="bedrock-addr">evknz.local</span>
            </div>
            <button class="copy-btn" onclick="copyValue('bedrock-addr', this)">Salin</button>
          </div>

          <ul class="steps">
            <li>Buka <strong>Play → Servers → Add Server</strong> dan biarkan Port di angka <code>19132</code>.</li>
            <li>Pilih <strong>Trust / Lanjutkan</strong> jika muncul konfirmasi keamanan <em>signaling</em> saat pertama masuk.</li>
            <li>Akun Bedrock otomatis memakai awalan titik (<code>.NamaPemain</code>) di dalam server.</li>
          </ul>
        </article>
      </div>
    </div>

    <!-- Topologi Port & Referensi Bot Discord -->
    <div class="grid-2">
      <!-- Peta Port & Routing -->
      <section class="glass info-card">
        <h3>
          <span>Peta Arsitektur & Port Jaringan</span>
          <span class="badge badge-java">mDNS Active</span>
        </h3>
        <div class="port-list">
          <div class="port-row">
            <span class="port-name">Proxy Velocity (Java Ingress)</span>
            <span class="port-tag">25565 / TCP</span>
          </div>
          <div class="port-row">
            <span class="port-name">Geyser NetherNet (Bedrock Ingress)</span>
            <span class="port-tag">19132 / TCP+UDP</span>
          </div>
          <div class="port-row">
            <span class="port-name">PaperMC Backend (Internal Bridge)</span>
            <span class="port-tag">172.17.0.1:25555</span>
          </div>
          <div class="port-row">
            <span class="port-name">Pterodactyl Wings & SFTP</span>
            <span class="port-tag">8443 • 2022 / TCP</span>
          </div>
        </div>
      </section>

      <!-- Perintah Bot Discord -->
      <section class="glass info-card">
        <h3>
          <span>Referensi Perintah Bot Discord</span>
          <span style="font-size: 0.74rem; color: var(--text-dim);">Klik untuk salin</span>
        </h3>
        <div class="cmd-list">
          <div class="cmd-item" onclick="copyRaw('!status', this)">
            <code>!status</code>
            <span>Cek baterai, suhu CPU, IP Wi-Fi, & Docker</span>
          </div>
          <div class="cmd-item" onclick="copyRaw('!mc', this)">
            <code>!mc</code>
            <span>Cek TPS Survival, jaringan, & pemain online</span>
          </div>
          <div class="cmd-item" onclick="copyRaw('!power restart survival', this)">
            <code>!power &lt;start|restart|stop&gt;</code>
            <span>Kendali daya server Survival / Proxy</span>
          </div>
          <div class="cmd-item" onclick="copyRaw('!docker list', this)">
            <code>!docker &lt;list|restart&gt;</code>
            <span>Kelola container homelab dari Discord</span>
          </div>
        </div>
      </section>
    </div>

    <!-- Footer Akses Administrasi -->
    <footer class="glass footer-bar">
      <div>Endpoint Administrasi & Infrastruktur (<span id="footer-host">evknz.local</span>)</div>
      <div class="admin-links">
        <a id="link-ptero" href="http://evknz.local:8080" target="_blank" rel="noopener">Pterodactyl Panel (:8080)</a>
        <a id="link-npm" href="http://evknz.local:81" target="_blank" rel="noopener">Proxy Manager (:81)</a>
      </div>
    </footer>
  </main>

  <script>
    (function initPortal() {
      const rawHost = window.location.hostname;
      const activeHost = rawHost && rawHost !== "" ? rawHost : "evknz.local";
      const protocol = window.location.protocol === "https:" ? "https:" : "http:";

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 24 dari 151
FILE-INI          : part_024_dari_151.md
KATA-GLOBAL       : #92,442 s.d. #96,455 dari 650,101 kata
SHA256-ISI        : 895405ee7d8c
ID-KELUAR         : [BATAS-024]  --> cocokkan dengan ID-MASUK di awal part_025_dari_151.md
BERLANJUT-KE      : part_025_dari_151.md (dimulai di kata global #96,456)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... "" ? rawHost : "evknz.local"; const protocol = window.location.protocol === "https:" ? "https:" : "http:";"
AWAL-BAGIAN-BARU  : "document.getElementById("active-host-badge").textContent = activeHost; document.getElementById("footer-host").textContent = activeHost; document.getElementById("java-addr").textContent = activeHost; document.getElementById("bedrock-addr").textContent = activeHost; document.getElementById("java-ip-hint").textContent = activeHost ..."
=============================================================== -->
