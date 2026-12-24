<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 25 dari 151
FILE-INI          : part_025_dari_151.md
KATA-GLOBAL       : #96,456 s.d. #100,490 dari 650,101 kata (4,035 kata)
SHA256-ISI        : 83965de08359
ID-MASUK          : [BATAS-024]  <-- cocokkan dengan ID-KELUAR di akhir part_024_dari_151.md
TERSAMBUNG-DARI   : part_024_dari_151.md (berakhir di kata global #96,455)
AKHIR-BAGIAN-LALU : "... "" ? rawHost : "evknz.local"; const protocol = window.location.protocol === "https:" ? "https:" : "http:";"
AWAL-BAGIAN-INI   : "document.getElementById("active-host-badge").textContent = activeHost; document.getElementById("footer-host").textContent = activeHost; document.getElementById("java-addr").textContent = activeHost; document.getElementById("bedrock-addr").textContent = activeHost; document.getElementById("java-ip-hint").textContent = activeHost ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
      document.getElementById("active-host-badge").textContent = activeHost;
      document.getElementById("footer-host").textContent = activeHost;
      document.getElementById("java-addr").textContent = activeHost;
      document.getElementById("bedrock-addr").textContent = activeHost;
      document.getElementById("java-ip-hint").textContent = activeHost === "evknz.local" ? "192.168.1.105" : "evknz.local";

      document.getElementById("link-status").href = `${protocol}//${activeHost}:8090`;
      document.getElementById("link-nextcloud").href = `${protocol}//${activeHost}:8081`;
      document.getElementById("link-ptero").href = `${protocol}//${activeHost}:8080`;
      document.getElementById("link-npm").href = `${protocol}//${activeHost}:81`;
    })();

    function copyToClipboard(text, el, defaultLabel) {
      navigator.clipboard.writeText(text).then(() => {
        if (el.classList.contains("copy-btn")) {
          el.textContent = "Tersalin";
          el.classList.add("copied");
          setTimeout(() => {
            el.textContent = defaultLabel;
            el.classList.remove("copied");
          }, 1400);
        } else {
          const desc = el.querySelector("span");
          const oldText = desc.textContent;
          desc.textContent = "Perintah tersalin!";
          desc.style.color = "#34d399";
          setTimeout(() => {
            desc.textContent = oldText;
            desc.style.color = "";
          }, 1300);
        }
      });
    }

    function copyValue(elementId, btn) {
      const value = document.getElementById(elementId).textContent.trim();
      copyToClipboard(value, btn, "Salin");
    }

    function copyRaw(command, rowEl) {
      copyToClipboard(command, rowEl, "");
    }
  </script>
</body>
</html>
Langkah Penerapan
Simpan Kode di Nginx Proxy Manager

Di halaman [http://192.168.1.105:81/settings](http://192.168.1.105:81/settings) yang sedang terbuka, pilih semua teks lama di dalam kotak Custom HTML (Ctrl + A), tempelkan kode baru di atas, lalu klik tombol Save di bagian bawah halaman.


image_fa1b1d.png
Uji Tampilan Gateway

Buka tab baru menuju [http://evknz.local](http://evknz.local) dan [http://192.168.1.105](http://192.168.1.105); alamat server pada kartu Java Edition dan Bedrock Edition akan otomatis menyesuaikan dengan alamat yang sedang dibuka, sementara tombol Buka Status Monitor mengarah langsung ke port :8090.

aku minta untuk mengotomatisasikan seluruh konfigurasi ketika berpindah jaringan, jika ada port yang bermasalah, tampilan web bermasalah, sistem rollback, serta upgrade koneksi ke discord dan mematangkan agar tidak terjadi eror seperti tadi (notifikasi tidak muncul). aku juga ingin kamu mengoptimalisasikan seluruh program homelab!

Seluruh otomasi perpindahan jaringan, audit port, pemulihan tampilan web (self-healing), sistem rollback konfigurasi, serta penguatan koneksi Discord (antrean persisten anti-hilang saat Wi-Fi belum mendapat internet/DNS) dan optimasi perangkat keras laptop (Intel Core i3-1115G4, RAM 8 GB, HDD 500 GB) dapat diterapkan melalui 4 tahapan berikut.   
image_fa1b1d.png

1. Optimasi Kernel, Disk I/O HDD, Jaringan BBR, & Layanan Homelab
Konfigurasi berikut menekan swapping pada HDD laptop, mengaktifkan kontrol kemacetan jaringan TCP BBR serta buffer UDP untuk Geyser Bedrock (19132/udp), membatasi thread latar belakang PaperMC agar sesuai dengan topologi 2-core/4-thread i3-1115G4, dan mengaktifkan rotasi log Docker:   
image_fa1b1d.png

Bash
# 1. Tuning Kernel Memory, HDD I/O, & TCP BBR + Buffer UDP Bedrock
sudo tee /etc/sysctl.d/99-homelab-opt.conf >/dev/null <<'EOF'
vm.swappiness=10
vm.vfs_cache_pressure=50
vm.dirty_background_ratio=5
vm.dirty_ratio=15
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.core.rmem_max=4194304
net.core.wmem_max=4194304
EOF
sudo sysctl --system >/dev/null

# 2. Rotasi Log Docker Global agar HDD 500GB tidak penuh
sudo python3 - <<'PY'
import json, os
path = "/etc/docker/daemon.json"
data = {}
if os.path.exists(path):
    try:
        with open(path, "r", encoding="utf-8") as f:
            data = json.load(f)
    except Exception:
        data = {}
data["log-driver"] = "json-file"
data["log-opts"] = {"max-size": "10m", "max-file": "3"}
with open(path, "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
PY

# 3. Optimasi PaperMC & Velocity untuk CPU i3-1115G4 + HDD
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"

sudo sed -i 's/^simulation-distance=.*/simulation-distance=6/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^view-distance=.*/view-distance=8/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^sync-chunk-writes=.*/sync-chunk-writes=false/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^\(\s*io-threads:\).*/\1 2/' "$PAPER_VOL/config/paper-global.yml"
sudo sed -i 's/^\(\s*worker-threads:\).*/\1 2/' "$PAPER_VOL/config/paper-global.yml"
sudo sed -i 's/^\(\s*netty-threads:\).*/\1 2/' "$PAPER_VOL/config/paper-global.yml"
sudo sed -i 's/^\(\s*region-file-cache-size:\).*/\1 128/' "$PAPER_VOL/config/paper-global.yml"
sudo sed -i 's/^\(\s*tcp-fast-open = \).*/\1true/' "$PROXY_VOL/velocity.toml"
sudo chown -R pterodactyl:pterodactyl "$PAPER_VOL" "$PROXY_VOL"

# 4. Sinkronisasi Trusted Domains & Redis Nextcloud
if docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then
  docker exec -u www-data nc-app php occ config:system:set trusted_domains 0 --value="localhost" >/dev/null 2>&1 || true
  docker exec -u www-data nc-app php occ config:system:set trusted_domains 2 --value="evknz.local" >/dev/null 2>&1 || true
  docker exec -u www-data nc-app php occ config:system:set memcache.locking --value='\OC\Memcache\Redis' >/dev/null 2>&1 || true
fi
Verifikasi: Jalankan sysctl net.ipv4.tcp_congestion_control vm.swappiness; output menampilkan net.ipv4.tcp_congestion_control = bbr dan vm.swappiness = 10.

2. Pasang Sistem Snapshot & Rollback Otomatis (/usr/local/bin/homelab-rollback.sh)
Setiap sebelum perubahan jaringan dilakukan, sistem menyimpan salinan seluruh berkas konfigurasi inti ke /var/backups/homelab-configs/. Jika terjadi kegagalan layanan setelah perubahan, skrip rollback akan mengembalikan kondisi sehat terakhir (last-known-good) secara otomatis maupun manual:

Bash
sudo mkdir -p /var/backups/homelab-configs /var/lib/homelab

# 1. Skrip Snapshot Konfigurasi
sudo tee /usr/local/bin/homelab-backup-config.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

BACKUP_ROOT="/var/backups/homelab-configs"
TS=$(date '+%Y%m%d_%H%M%S')
DEST="$BACKUP_ROOT/snap_$TS"
mkdir -p "$DEST"

FILES=(
  "/etc/pterodactyl/config.yml"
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
EOF

# 2. Skrip Rollback Otomatis & Manual
sudo tee /usr/local/bin/homelab-rollback.sh >/dev/null <<'EOF'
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
EOF

sudo chmod +x /usr/local/bin/homelab-backup-config.sh /usr/local/bin/homelab-rollback.sh
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
Verifikasi: Jalankan sudo homelab-rollback.sh list; terminal menampilkan minimal satu nama direktori snapshot (snap_YYYYMMDD_HHMMSS).

3. Pasang Antrean Notifikasi Discord Persisten, Sync Jaringan, & Watchdog Port/Web
Penyebab utama notifikasi Discord gagal muncul saat berpindah Wi-Fi (terutama Wi-Fi kampus atau router dengan jeda DHCP/DNS) adalah skrip sebelumnya langsung menandai IP sebagai "selesai" meskipun curl gagal menjangkau discord.com. Pembaruan berikut:   
image_fa1b1d.png

Membaca DISCORD_WEBHOOK_URL langsung dari /home/evankece325/homelab/status-page/.env sebagai satu-satunya sumber URL.   
image_fa1b1d.png

Menyimpan setiap pesan ke Outbox Persisten (/var/lib/homelab/discord-outbox.jsonl) dan terus mencoba ulang lewat timer tiap 1 menit sampai benar-benar diterima server Discord (HTTP 200/204).

Mengaudit seluruh port (80, 81, 8080, 8443, 8081, 8090, 25565, 19132, 25555), aturan UFW, dan respons HTTP setiap antarmuka web, lalu melakukan pemulihan otomatis atau rollback bila ditemukan galat.   
image_fa1b1d.png

Bash
# 1. Pengirim Discord dengan Persistent Outbox Queue (Anti-Hilang)
sudo tee /usr/local/bin/homelab-discord-notify.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

OUTBOX="/var/lib/homelab/discord-outbox.jsonl"
ENV_FILE="/home/evankece325/homelab/status-page/.env"
mkdir -p /var/lib/homelab
touch "$OUTBOX"

get_webhook_url() {
  if [[ -f "$ENV_FILE" ]]; then
    grep -E '^DISCORD_WEBHOOK_URL=' "$ENV_FILE" | head -n1 | cut -d'=' -f2- | tr -d '"' | tr -d "'" | xargs
  fi
}

flush_outbox() {
  local webhook
  webhook=$(get_webhook_url)
  [[ -z "$webhook" ]] && return 1
  [[ ! -s "$OUTBOX" ]] && return 0

  local tmp_file
  tmp_file=$(mktemp)
  local all_ok=0

  while IFS= read -r line || [[ -n "$line" ]]; do
    [[ -z "$line" ]] && continue
    local code
    code=$(curl -sS -o /dev/null -w "%{http_code}" --connect-timeout 5 --max-time 10 \
      -H "Content-Type: application/json" -d "$line" "$webhook" 2>/dev/null || echo "000")
    if [[ "$code" == "200" || "$code" == "204" ]]; then
      continue
    else
      echo "$line" >> "$tmp_file"
      all_ok=1
    fi
  done < "$OUTBOX"

  mv "$tmp_file" "$OUTBOX"
  return $all_ok
}

if [[ "${1:-}" == "--flush" ]]; then
  flush_outbox
  exit $?
fi

TITLE="${1:-Notifikasi Homelab}"
DESC="${2:-Update status sistem.}"
COLOR="${3:-3900150}"

JSON_LINE=$(python3 -c '
import json, sys, time
title, desc, color = sys.argv[1], sys.argv[2], int(sys.argv[3])
payload = {
    "embeds": [{
        "title": title,
        "description": desc,
        "color": color,
        "footer": {"text": "TRPL Homelab Automation"},
        "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime())
    }]
}
print(json.dumps(payload, separators=(",", ":")))
' "$TITLE" "$DESC" "$COLOR")

echo "$JSON_LINE" >> "$OUTBOX"
flush_outbox || true
EOF

# 2. Skrip Otomatisasi Perpindahan Jaringan Lengkap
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
log "Perpindahan jaringan terdeteksi (${IFACE:-net} / $SSID): ${OLD_IP:-none} -> $NEW_IP"

# Backup konfigurasi sebelum perubahan otomatis
/usr/local/bin/homelab-backup-config.sh >/dev/null

# Pastikan aturan firewall UFW lengkap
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

# Sinkronisasi Nextcloud
if docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then
  docker exec -u www-data nc-app php occ config:system:set trusted_domains 1 --value="$NEW_IP" >/dev/null 2>&1 || true
  docker exec -u www-data nc-app php occ config:system:set trusted_domains 2 --value="evknz.local" >/dev/null 2>&1 || true
  docker exec -u www-data nc-app php occ config:system:set overwrite.cli.url --value="http://${NEW_IP}:8081" >/dev/null 2>&1 || true
fi

# Sinkronisasi Pterodactyl Node & Wings
/usr/local/bin/sync-ptero-node.sh >/dev/null 2>&1 || true
systemctl restart avahi-daemon >/dev/null 2>&1 || true

# Pastikan container game aktif
docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true
sleep 2
docker start f32b74ed-cbe2-49fc-8e19-d5f192bb846e >/dev/null 2>&1 || true

LOKASI="Jaringan Lokal ($SSID)"
[[ "$NEW_IP" == 192.168.1.* ]] && LOKASI="Wi-Fi Kost ($SSID)"
[[ "$NEW_IP" == 10.80.* ]] && LOKASI="Wi-Fi Kampus ($SSID)"

MSG=$(printf "• **Jaringan:** %s (\`%s\`)\n• **IP Lama → Baru:** \`%s\` → \`%s\` (\`evknz.local\`)\n• **Minecraft Java:** \`%s\` (\`evknz.local\`) • Port \`25565\`\n• **Minecraft Bedrock:** \`%s\` (\`evknz.local\`) • Port \`19132\`\n• **Gateway & Monitor:** http://%s | http://%s:8090\n• **Pterodactyl & Cloud:** http://%s:8080 | http://%s:8081" \
  "$LOKASI" "${IFACE:-auto}" "${OLD_IP:-none}" "$NEW_IP" "$NEW_IP" "$NEW_IP" "$NEW_IP" "$NEW_IP" "$NEW_IP" "$NEW_IP")

/usr/local/bin/homelab-discord-notify.sh "🌐 Homelab Berpindah Jaringan" "$MSG" "3849720" || true

echo "$NEW_IP" > "$STATE_FILE"
log "Sinkronisasi selesai untuk IP $NEW_IP."
EOF

# 3. Watchdog Port, Web Health, & Auto-Rollback
sudo tee /usr/local/bin/homelab-watchdog.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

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

# 2. Pastikan IP sinkron jika networkd-dispatcher terlewat
/usr/local/bin/homelab-sync-ip.sh >/dev/null 2>&1 || true

ALL_HEALTHY=1

check_and_heal() {
  local key="$1"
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
EOF

sudo chmod +x /usr/local/bin/homelab-discord-notify.sh /usr/local/bin/homelab-sync-ip.sh /usr/local/bin/homelab-watchdog.sh

# 4. Pasang Systemd Service & Timer (Setiap 1 Menit)
sudo tee /etc/systemd/system/homelab-ip-watchdog.service >/dev/null <<'EOF'
[Unit]
Description=Sinkronisasi IP Homelab (Async & Watchdog)
After=network-online.target docker.service

[Service]
Type=oneshot
ExecStartPre=/bin/sleep 2
ExecStart=/usr/bin/flock -n /var/lock/homelab-master.lock /usr/local/bin/homelab-sync-ip.sh
EOF

sudo tee /etc/systemd/system/homelab-watchdog.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog
After=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/bin/flock -n /var/lock/homelab-master.lock /usr/local/bin/homelab-watchdog.sh
EOF

sudo tee /etc/systemd/system/homelab-watchdog.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan TRPL Homelab Watchdog setiap 1 menit

[Timer]
OnBootSec=20s
OnUnitActiveSec=60s
Unit=homelab-watchdog.service

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-watchdog.timer
Verifikasi: Jalankan sudo systemctl status homelab-watchdog.timer --no-pager dan sudo /usr/local/bin/homelab-watchdog.sh; timer berstatus active (waiting) dan tidak ada galat pada eksekusi skrip.

4. Upgrade Bot & Webhook Discord pada status-monitor
Langkah terakhir menghubungkan status-monitor dengan direktori /var/lib/homelab sehingga:

Webhook Python otomatis mengirim ulang melalui antrean /var/lib/homelab/discord-outbox.jsonl apabila gagal koneksi.

Bot Discord (discord.py) memiliki loop auto-reconnect jika koneksi internet terputus saat berpindah jaringan, serta perintah baru !ports, !heal, dan !rollback:


image_fa1b1d.png
Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
# 1. Mount /var/lib/homelab ke docker-compose.yml
with open("docker-compose.yml", "r", encoding="utf-8") as f:
    dc = f.read()

if "/var/lib/homelab:/var/lib/homelab" not in dc:
    dc = dc.replace(
        "- /var/run/docker.sock:/var/run/docker.sock",
        "- /var/run/docker.sock:/var/run/docker.sock\n      - /var/lib/homelab:/var/lib/homelab",
    )
    with open("docker-compose.yml", "w", encoding="utf-8") as f:
        f.write(dc)

# 2. Upgrade resilience Discord & tambah perintah !ports, !heal, !rollback di main.py
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

old_webhook_fn = '''async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6):
    if not DISCORD_WEBHOOK_URL:
        return
    payload = {
        "embeds": [
            {
                "title": title,
                "description": description,
                "color": color,
                "footer": {"text": "TRPL Homelab Monitor"},
                "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
            }
        ]
    }
    try:
        async with httpx.AsyncClient(timeout=5.0) as client:
            await client.post(DISCORD_WEBHOOK_URL, json=payload)
    except Exception:
        pass'''

new_webhook_fn = '''OUTBOX_PATH = "/var/lib/homelab/discord-outbox.jsonl"

def enqueue_discord_payload(payload: dict):
    try:
        os.makedirs(os.path.dirname(OUTBOX_PATH), exist_ok=True)
        with open(OUTBOX_PATH, "a", encoding="utf-8") as f:
            f.write(json.dumps(payload, separators=(",", ":")) + "\\n")
    except Exception as e:
        print(f"[Discord Outbox Error] {e}", flush=True)

async def flush_discord_outbox():
    if not DISCORD_WEBHOOK_URL or not os.path.exists(OUTBOX_PATH):
        return
    try:
        if os.path.getsize(OUTBOX_PATH) == 0:
            return
        with open(OUTBOX_PATH, "r", encoding="utf-8") as f:
            lines = [ln.strip() for ln in f if ln.strip()]
        if not lines:
            return
        remaining = []
        async with httpx.AsyncClient(timeout=8.0) as client:
            for idx, ln in enumerate(lines):
                try:
                    res = await client.post(DISCORD_WEBHOOK_URL, content=ln, headers={"Content-Type": "application/json"})
                    if res.status_code not in (200, 204):
                        remaining.extend(lines[idx:])
                        break
                except Exception:
                    remaining.extend(lines[idx:])
                    break
        with open(OUTBOX_PATH, "w", encoding="utf-8") as f:
            for r in remaining:
                f.write(r + "\\n")
    except Exception as e:
        print(f"[Discord Flush Error] {e}", flush=True)

async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6):
    if not DISCORD_WEBHOOK_URL:
        return
    payload = {
        "embeds": [
            {
                "title": title,
                "description": description,
                "color": color,
                "footer": {"text": "TRPL Homelab Monitor"},
                "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
            }
        ]
    }
    for attempt in range(2):
        try:
            async with httpx.AsyncClient(timeout=8.0) as client:
                res = await client.post(DISCORD_WEBHOOK_URL, json=payload)
                if res.status_code in (200, 204):
                    return
        except Exception as e:
            print(f"[Discord Webhook Retry {attempt+1}] {e}", flush=True)
        await asyncio.sleep(1.5)
    enqueue_discord_payload(payload)'''

if "import json" not in code:
    code = "import json\n" + code

assert old_webhook_fn in code, "Blok send_discord_webhook tidak ditemukan"
code = code.replace(old_webhook_fn, new_webhook_fn, 1)

# Flush outbox tiap siklus poller
code = code.replace(
    "    await evaluate_alerts(payload)\n    await auto_heal_containers(containers)",
    "    await flush_discord_outbox()\n    await evaluate_alerts(payload)\n    await auto_heal_containers(containers)",
    1,
)

# Tambah perintah !ports, !heal, !rollback & update !help
extra_cmds = '''@bot.command(name="ports")
async def cmd_ports(ctx):
    data = cache_data["payload"] or await collect_all_data()
    ip = data["host"]["ip"]
    targets = [
        ("NPM Gateway (:80)", f"http://{ip}:80"),
        ("Pterodactyl (:8080)", f"http://{ip}:8080"),
        ("Nextcloud (:8081)", f"http://{ip}:8081/status.php"),
        ("Status Monitor (:8090)", "http://127.0.0.1:8000/api/status"),
    ]
    lines = []
    async with httpx.AsyncClient(timeout=3.0) as client:
        for label, url in targets:
            try:
                r = await client.get(url)
                lines.append(f"🟢 **{label}** — HTTP `{r.status_code}`")
            except Exception:
                lines.append(f"🔴 **{label}** — Tidak merespons")
    mc = data["minecraft"]
    lines.append(f"{'🟢' if mc['online'] else '🔴'} **Minecraft Java/Bedrock (:25565 / :19132)** — {'Aktif' if mc['online'] else 'Offline'}")
    embed = discord.Embed(title="🔌 Audit Port & Layanan Web", description="\\n".join(lines), color=0x38BDF8)
    await ctx.send(embed=embed)


@bot.command(name="rollback")
async def cmd_rollback(ctx, target: str = "auto"):
    if not is_authorized(ctx):
        await ctx.send("⛔ Akses ditolak.")
        return
    os.makedirs("/var/lib/homelab", exist_ok=True)
    with open("/var/lib/homelab/rollback.request", "w", encoding="utf-8") as f:
        f.write(target.strip() or "auto")
    await ctx.send(f"⏪ Permintaan rollback (`{target}`) dijadwalkan. Watchdog akan memulihkan konfigurasi dalam ≤ 60 detik.")


async def run_bot_supervisor():
    while True:
        try:
            await bot.start(DISCORD_BOT_TOKEN)
        except asyncio.CancelledError:
            break
        except Exception as e:
            print(f"[Discord Bot Reconnect] Terputus ({e}), mencoba lagi dalam 10 detik...", flush=True)
            await asyncio.sleep(10)


async def background_poller():'''

code = code.replace("async def background_poller():", extra_cmds, 1)
code = code.replace(
    "        bot_task = asyncio.create_task(bot.start(DISCORD_BOT_TOKEN))",
    "        bot_task = asyncio.create_task(run_bot_supervisor())",
    1,
)
code = code.replace(
    '    embed.add_field(name="!cmd <perintah>", value="Kirim perintah konsol ke server TRPL Survival", inline=False)',
    '    embed.add_field(name="!ports", value="Audit kesehatan port jaringan & HTTP endpoint web", inline=False)\n    embed.add_field(name="!rollback [auto|latest]", value="Pulihkan konfigurasi homelab ke snapshot sehat terakhir", inline=False)\n    embed.add_field(name="!cmd <perintah>", value="Kirim perintah konsol ke server TRPL Survival", inline=False)',
    1,
)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)
print("Upgrade status-monitor & Discord resilience selesai.")
PY

docker compose up -d --build
sudo /usr/local/bin/homelab-sync-ip.sh --force
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Cek channel Discord Anda untuk memastikan notifikasi embed 🌐 Homelab Berpindah Jaringan masuk dengan rincian Java (25565) dan Bedrock (19132), lalu uji perintah !ports di Discord untuk melihat hasil audit langsung seluruh port dan layanan web.

apakah memungkinkan saya mengakses ssh namun tidak satu network dengan laptop serverku?

Ya, sangat memungkinkan—meskipun laptop server Anda sering berpindah antara Wi-Fi kost dan Wi-Fi kampus serta terhalang oleh CGNAT.

Metode paling stabil untuk kondisi jaringan yang dinamis adalah Tailscale (Mesh VPN berbasis WireGuard). Tailscale memberikan satu alamat IP virtual statis (100.x.y.z) yang tidak pernah berubah walaupun laptop server berpindah Wi-Fi, menembus firewall/NAT tanpa port forwarding, serta memungkinkan Anda mengakses SSH maupun panel web (:8080, :8081, :8090) dari jaringan seluler atau tempat lain secara terenkripsi.

Langkah Instalasi & Konfigurasi Tailscale SSH
Pasang Tailscale di Laptop Ubuntu Server
Jalankan skrip instalasi resmi Tailscale pada terminal laptop server Anda:

Bash
curl -fsSL https://tailscale.com/install.sh | sh
Verifikasi: Perintah tailscale version menampilkan nomor versi Tailscale yang terpasang tanpa galat.

Aktifkan Layanan & Hubungkan Server ke Akun Tailscale
Nyalakan daemon latar belakang dan jalankan autentikasi beserta dukungan Tailscale SSH:

Bash
sudo systemctl enable --now tailscaled
sudo tailscale up --ssh
Buka tautan [https://login.tailscale.com/](https://login.tailscale.com/)... yang muncul di terminal menggunakan browser (di HP atau laptop utama), lalu login memakai akun Google/GitHub Anda. Disarankan membuka halaman Machines di dashboard admin Tailscale, klik ikon tiga titik pada mesin server, lalu pilih Disable key expiry agar sesi server tidak kedaluwarsa otomatis setelah 180 hari.
Verifikasi: Perintah tailscale status menampilkan status active beserta daftar perangkat yang terhubung.

Izinkan Antarmuka tailscale0 di Firewall UFW & Catat IP Statis
Tambahkan aturan UFW agar seluruh lalu lintas dari jaringan pribadi Tailscale Anda diizinkan masuk ke SSH maupun layanan web homelab, lalu cek alamat IP permanen server:

Bash
sudo ufw allow in on tailscale0
tailscale ip -4
Verifikasi: Terminal mencetak satu alamat IPv4 berawalan 100. (misalnya 100.84.12.34) dan sudo ufw status memuat aturan ALLOW IN pada tailscale0.

Hubungkan dari Perangkat Klien (Laptop Utama / HP) di Jaringan Berbeda

Di Laptop Windows / Linux Mint: Unduh dan pasang aplikasi Tailscale dari [tailscale.com/download](https://tailscale.com/download) (atau jalankan skrip langkah ke-1 di Linux Mint), lalu login menggunakan akun yang sama.

Di HP Android / iOS: Pasang aplikasi Tailscale dari Play Store / App Store, aktifkan VPN-nya, lalu gunakan klien SSH seperti Termius atau JuiceSSH.

Jalankan koneksi SSH memakai IP Tailscale permanen server dari jaringan mana pun (misalnya paket data seluler):

Bash
ssh evankece325@100.x.y.z
Verifikasi: Terminal langsung masuk ke sesi shell evankece325 pada laptop server meskipun perangkat klien memakai jaringan internet yang berbeda dari server.

Alternatif: Cloudflare Tunnel (cloudflared) untuk SSH
Jika Anda memiliki domain sendiri yang terhubung ke Cloudflare DNS dan tidak ingin memasang VPN di laptop klien, Anda dapat menggunakan Named Cloudflare Tunnel dengan protokol ssh://localhost:22 (berbeda dari container quick-tunnel trycloudflare.com yang hanya mendukung trafik HTTP/HTTPS). Namun, metode ini mewajibkan pemasangan program cloudflared serta konfigurasi ProxyCommand di setiap laptop klien dan kurang praktis untuk akses SSH dari ponsel, sehingga Tailscale tetap menjadi opsi paling ringkas untuk penggunaan harian.

sudah berhasil, berarti kini saya dapat mengakses laptop serverku dari kampus?

Ya, Anda sudah bisa mengakses laptop server dari kampus selama kedua perangkat (laptop server di kos dan laptop/HP Anda di kampus) terhubung ke internet serta aplikasi Tailscale dalam keadaan aktif dengan akun yang sama.

Layanan yang Langsung Dapat Diakses dari Kampus (Ganti 100.x.y.z dengan IP Tailscale Server)

Remote Terminal (SSH): Jalankan ssh evankece325@100.x.y.z dari terminal laptop atau aplikasi SSH di HP (seperti Termius/JuiceSSH).

Dashboard Monitoring & Gateway: Buka [http://100.](http://100.)x.y.z:8090 untuk Status Monitor dan [http://100.](http://100.)x.y.z untuk halaman portal utama.

Minecraft Java & Bedrock: Masukkan 100.x.y.z pada alamat server untuk bermain jarak jauh tanpa perlu port forwarding router.

Kendali Bot Discord: Perintah seperti !status, !mc, !ports, dan !power tetap berjalan normal dari mana saja selama server memiliki koneksi internet.

Catatan Penting untuk Akses dari Wi-Fi Kampus

Matikan Masa Kedaluwarsa Kunci (Disable Key Expiry)
Secara bawaan, sesi autentikasi Tailscale pada server Linux akan kedaluwarsa setelah 180 hari sehingga server terputus otomatis jika tidak diperbarui. Buka dashboard web login.tailscale.com/admin/machines, klik ikon tiga titik (...) di sebelah nama laptop server Anda, lalu pilih Disable key expiry.
Verifikasi: Label Expires di samping nama server pada dashboard Tailscale berubah menjadi Expiry disabled.

Daftarkan IP Tailscale ke Nextcloud & Pterodactyl
Nextcloud secara bawaan menolak akses dari alamat IP baru yang belum terdaftar di trusted_domains, sedangkan Wings Pterodactyl memeriksa allowed_origins saat membuka konsol web. Jalankan perintah berikut di terminal laptop server agar IP Tailscale Anda otomatis dikenali kedua layanan tersebut:

Bash
TS_IP=$(tailscale ip -4)

# 1. Izinkan IP Tailscale pada Nextcloud
docker exec -u www-data nc-app php occ config:system:set trusted_domains 3 --value="$TS_IP"

# 2. Tambahkan IP Tailscale ke otomasi allowed_origins Pterodactyl Wings
sudo sed -i "s|- http://evknz.local:8080|- http://evknz.local:8080\\\\n- http://${TS_IP}:8080|" /usr/local/bin/sync-ptero-node.sh
sudo /usr/local/bin/sync-ptero-node.sh
Verifikasi: Jalankan sudo grep -A 5 "allowed_origins:" /etc/pterodactyl/config.yml; alamat [http://100.](http://100.)x.y.z:8080 tampil di dalam daftar origin Wings.

Antisipasi Firewall Wi-Fi Kampus
Jika jaringan Wi-Fi kampus memblokir koneksi UDP langsung (direct WireGuard), Tailscale akan otomatis mengalihkan jalur melalui server relay (DERP). Koneksi SSH dan web tetap berhasil masuk meskipun ping terasa sedikit lebih tinggi daripada jalur langsung.

Cara Menguji Sebelum Berangkat ke Kampus

Putuskan laptop utama atau HP Anda dari Wi-Fi kos, hubungkan ke paket data seluler / hotspot HP (agar berada di jaringan luar), aktifkan VPN Tailscale di perangkat tersebut, lalu jalankan ssh evankece325@100.x.y.z. Jika prompt terminal server langsung muncul, akses jarak jauh dari kampus sudah siap digunakan sepenuhnya.

allowed_origins:

http://192.168.1.105:8080
http://evknz.local:8080
http://100.77.122.17:8080
http://127.0.0.1:8080
allow_cors_private_network: false

Konfigurasi allowed_origins pada Pterodactyl Wings sudah terpasang dengan benar—alamat IP Tailscale permanen server Anda tercatat sebagai 100.77.122.17, dan koneksi konsol maupun manajemen server dari panel web tidak akan terblokir CORS saat diakses dari kampus maupun jaringan lokal.

Ringkasan Akses Jarak Jauh (100.77.122.17)
Selama aplikasi Tailscale aktif di laptop server dan perangkat klien Anda (laptop utama atau HP), seluruh layanan berikut dapat langsung diakses dari kampus:

Layanan	Alamat / Perintah Akses	Keterangan
SSH Terminal	ssh evankece325@100.77.122.17	Akses shell penuh dari terminal atau Termius/JuiceSSH
Gateway Portal	[http://100.77.122.17](http://100.77.122.17)	Halaman utama panduan koneksi & pintasan layanan
Status Monitor	[http://100.77.122.17:8090](http://100.77.122.17:8090)	Telemetri CPU, RAM, baterai, dan status container Docker
Pterodactyl Panel	[http://100.77.122.17:8080](http://100.77.122.17:8080)	Manajemen server & konsol Wings (allowed_origins aktif)
Nextcloud Storage	[http://100.77.122.17:8081](http://100.77.122.17:8081)	Akses penyimpanan file pribadi (trusted_domains aktif)
Minecraft Java	100.77.122.17	Port default 25565 (tanpa perlu menulis port)
Minecraft Bedrock	100.77.122.17	Port default 19132
Langkah Opsional Terakhir
Simpan pembaruan skrip sync-ptero-node.sh dan snapshot sehat terbaru ke cadangan lokal serta Google Drive agar konfigurasi Tailscale tetap terjaga saat terjadi pemulihan otomatis:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak path snapshot snap_... dan pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

sebelum langkah terakhir, aku ingin kamu memasukkan tailscale ini kedalam pengotomatisasikan sistem homelab tadi

Integrasi Tailscale (100.77.122.17) ke dalam sistem otomasi homelab mencakup sinkronisasi aturan firewall dan origin layanan secara dinamis, pemulihan otomatis (self-healing) untuk daemon tailscaled serta layanan SSH, hingga pemantauan status VPN di dashboard web dan bot Discord.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 25 dari 151
FILE-INI          : part_025_dari_151.md
KATA-GLOBAL       : #96,456 s.d. #100,490 dari 650,101 kata
SHA256-ISI        : 83965de08359
ID-KELUAR         : [BATAS-025]  --> cocokkan dengan ID-MASUK di awal part_026_dari_151.md
BERLANJUT-KE      : part_026_dari_151.md (dimulai di kata global #100,491)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... daemon tailscaled serta layanan SSH, hingga pemantauan status VPN di dashboard web dan bot Discord."
AWAL-BAGIAN-BARU  : "1. Integrasi Tailscale ke Sinkronisasi Jaringan (sync-ptero-node.sh & homelab-sync-ip.sh) Skrip berikut memastikan antarmuka tailscale0 selalu ..."
=============================================================== -->
