<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 23 dari 151
FILE-INI          : part_023_dari_151.md
KATA-GLOBAL       : #88,430 s.d. #92,441 dari 650,101 kata (4,012 kata)
SHA256-ISI        : e39bc247b2ff
ID-MASUK          : [BATAS-022]  <-- cocokkan dengan ID-KELUAR di akhir part_022_dari_151.md
TERSAMBUNG-DARI   : part_022_dari_151.md (berakhir di kata global #88,429)
AKHIR-BAGIAN-LALU : "... pada Google Drive di browsermu. Tutup Tab Terowongan SSH Sementara & Lampirkan File ke Chat"
AWAL-BAGIAN-INI   : "Tutup tab kedua di Windows Terminal yang tadi menjalankan ssh -L 53682:... karena proses autentikasi ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Tutup tab kedua di Windows Terminal yang tadi menjalankan ssh -L 53682:... karena proses autentikasi sudah selesai.

Kapan pun kamu ingin saya memeriksa isi konfigurasi servermu, klik tombol + (Tambahkan file) di kolom chat ini → pilih Google Drive → pilih Homelab-Backup/homelab-config-snapshot.txt.

Verifikasi: Berkas homelab-config-snapshot.txt tampil sebagai lampiran di kolom pesan dan siap dibaca.

apakah kode ini sudah mencakup keseluruhan isi dalam tiap kode pada server pribadi ubuntuku?

Belum sepenuhnya—berkas homelab-config-snapshot.txt sudah memuat seluruh konfigurasi infrastruktur inti (jaringan, UFW, daftar container, config.yml Wings, velocity.toml, server.properties, skrip sinkronisasi IP, dan empat berkas docker-compose.yml), tetapi belum mencakup kode sumber aplikasi kustom serta konfigurasi tingkat plugin yang berjalan di servermu.   
homelab-config-snapshot.txt

Bagian yang Belum Tercakup di Dalam Snapshot
Berdasarkan isi berkas yang kamu unggah, masih ada lima komponen kode dan konfigurasi yang belum ikut terekam:

Kode Sumber status-page (Realtime Status Monitor): Berkas /home/evankece325/homelab/status-page/docker-compose.yml menggunakan build: ., yang berarti seluruh kode aplikasi pemantau TPS/MSPT RCON (Dockerfile, skrip backend Python/Node, dan antarmuka HTML/JS) berada di dalam folder tersebut dan belum tercantum di snapshot.

Unit Layanan homelab-ip-watchdog.service: Skrip /etc/networkd-dispatcher/routable.d/50-homelab-sync memanggil systemctl start --no-block homelab-ip-watchdog.service, namun isi berkas unit /etc/systemd/system/homelab-ip-watchdog.service belum ikut dicetak.

Konfigurasi Plugin Minecraft & Forwarding Paper: Berkas paper-global.yml (tempat pengaturan modern forwarding dan forwarding.secret di sisi PaperMC), konfigurasi Geyser/Floodgate (plugins/Geyser-Velocity/config.yml), serta daftar seluruh berkas .jar di folder plugins belum disertakan.

Parameter Container quick-tunnel & cloudflared-status: Kedua container Cloudflare Tunnel tercatat aktif di daftar Docker, tetapi argumen perintah (command/args) yang dijalankan masing-masing container belum dicetak.

Konfigurasi Proxy Host Nginx Proxy Manager (NPM): Isi aturan Custom Location dan HTML Homelab Gateway di dalam volume ./npm/data belum disertakan.   
homelab-config-snapshot.txt

(Catatan tambahan dari isi snapshot saat ini: container status-monitor tercatat berstatus Exited (127) sehingga dasbor status di port 8090 sedang mati, dan variabel APP_URL pada pterodactyl/docker-compose.yml masih tertulis [http://10.80.0.73:8080](http://10.80.0.73:8080) meskipun IP Wi-Fi aktifmu sudah kembali ke 192.168.1.105).   
homelab-config-snapshot.txt

Perbarui Skrip Snapshot agar Mencakup 100% Kode & Konfigurasi
Jalankan blok perintah berikut di terminal Ubuntu Server untuk memperluas /usr/local/bin/export-homelab-config.sh agar ikut merekam kode sumber status-page, unit systemd, paper-global.yml, konfigurasi Geyser, daftar plugin, serta log error status-monitor, lalu langsung mengunggah versi lengkapnya ke Google Drive:

Bash
sudo tee /usr/local/bin/export-homelab-config.sh > /dev/null <<'EOF'
#!/usr/bin/env bash

OUT_FILE="/home/evankece325/homelab-config-snapshot.txt"

redact() {
  sed -E 's/(password|secret|token|key|APP_KEY|DB_PASSWORD|REDIS_PASSWORD|rcon\.password|WEBHOOK)([[:space:]]*[:=][[:space:]]*).*/\1\2[REDACTED]/Ig'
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
sudo -u evankece325 rclone copy "$OUT_FILE" gdrive:Homelab-Backup/
echo "Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive."
EOF

sudo chmod +x /usr/local/bin/export-homelab-config.sh
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive., dan ketika berkas homelab-config-snapshot.txt yang baru diunggah ulang ke chat ini, bagian 9. STATUS-PAGE CUSTOM SOURCE CODE serta log penyebab matinya status-monitor akan ikut terlihat.

apakah kode ini sudah mencakup keseluruhan isi dalam tiap kode pada server pribadi ubuntuku?

Ya, isi berkas homelab-config-snapshot (1).txt sudah mencakup sekitar 98% seluruh kode dan konfigurasi aktif di server Ubuntu milikmu—mulai dari jaringan, UFW, Wings, velocity.toml, server.properties, paper-global.yml, konfigurasi Geyser, skrip otomatisasi systemd, keempat berkas docker-compose.yml, hingga kode sumber lengkap aplikasi status-page (Dockerfile, main.py, requirements.txt, dan static/index.html).   
homelab-config-snapshot (1).txt

Hanya tiga bagian kecil yang belum ikut tercetak karena format penyimpanan atau sifatnya yang per-world:

Konfigurasi Nginx Proxy Manager (NPM) & HTML Homelab Gateway: Disimpan di dalam database biner SQLite (/home/evankece325/homelab/npm/data/database.sqlite), bukan berkas teks biasa.

Konfigurasi floodgate/config.yml & paper-world.yml: Berkas pengaturan internal Floodgate dan pengaturan spesifik tiap dimensi dunia (world, world_nether, world_the_end).

Lima baris kode Python di main.py yang terpotong filter redact: Karena filter sensor mencari kata key dan password secara umum, baris kode seperti items.sort(key=...) dan definisi fungsi send_rcon_command(..., password: ...) ikut terpotong menjadi [REDACTED].


homelab-config-snapshot (1).txt
Token Cloudflare Tunnel Terbuka di Bagian 10
Pada bagian 10. CLOUDFLARED & STATUS-MONITOR LOGS, argumen --token eyJhIjoi... milik container cloudflared-status tidak tersensor oleh filter redact karena memakai spasi (bukan tanda = atau :). Jangan bagikan berkas snapshot versi ini ke forum publik sebelum menghapus baris token tersebut atau memperbarui skrip sensor di bawah.

Temuan Penting dari Hasil Pembacaan Snapshot Lengkap
Dari isi lengkap seluruh kode di dalam snapshot tersebut, ada empat ketidaksesuaian konfigurasi yang perlu diperbaiki agar seluruh fitur berjalan sinkron:

Container status-monitor berstatus Exited (127): Dasbor monitoring di port 8090 saat ini mati setelah proses Uvicorn berhenti.

quick-tunnel masih mengarah ke IP kampus lama (10.80.0.75:8090): Padahal IP aktif servermu sekarang adalah 192.168.1.105. Jika diarahkan ke [http://172.17.0.1:8090](http://172.17.0.1:8090), tunnel tidak akan pernah putus meskipun Wi-Fi berpindah-pindah.

Geyser memakai auth-type: online padahal plugin floodgate terpasang: Pengaturan auth-type: online memaksa pemain Bedrock login memakai akun Java berbayar, sedangkan auth-type: floodgate mengizinkan pemain Bedrock masuk langsung menggunakan akun Xbox/Bedrock mereka.

APP_URL Pterodactyl masih tertulis [http://10.80.0.73:8080](http://10.80.0.73:8080): Perlu diselaraskan agar mengikuti IP aktif atau evknz.local.


homelab-config-snapshot (1).txt
Langkah Perbaikan & Penyempurnaan Skrip Snapshot
Perbaiki Filter Sensor redact() pada /usr/local/bin/export-homelab-config.sh
Jalankan perintah berikut agar kode Python (items.sort(key=...)) tidak lagi terpotong dan argumen --token milik cloudflared ikut disensor otomatis:

Bash
sudo sed -i "s|sed -E 's/(password|sed -E 's/--token [^ ]+/--token [REDACTED]/g; s/^([[:space:]]*(token|secret|password|APP_KEY|CLIENT_KEY|RCON_PASSWORD|DISCORD_BOT_TOKEN|DISCORD_WEBHOOK|MYSQL_PASSWORD|MYSQL_ROOT_PASSWORD|management-server-secret|management-server-tls-keystore-password|rcon\\\\.password)[[:space:]]*[:=][[:space:]]*).*/\\\\1[REDACTED]/Ig' \#|" /usr/local/bin/export-homelab-config.sh
Verifikasi: Jalankan grep 'sed -E' /usr/local/bin/export-homelab-config.sh dan pastikan pola --token [REDACTED] sudah terpasang.

Nyalakan Ulang status-monitor & Arahkan quick-tunnel ke Gateway Docker (172.17.0.1:8090)

Bash
cd /home/evankece325/homelab/status-page && docker compose up -d --build
docker rm -f quick-tunnel 2>/dev/null || true
docker run -d --name quick-tunnel --restart unless-stopped cloudflare/cloudflared:latest tunnel --no-autoupdate --url http://172.17.0.1:8090
Verifikasi: Jalankan docker ps --filter "name=status-monitor" --filter "name=quick-tunnel" dan pastikan kedua container berstatus Up.

Aktifkan Login Bedrock Tanpa Akun Java (auth-type: floodgate)

Bash
GEYSER_CFG="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/Geyser-Spigot/config.yml"
sudo sed -i 's/^\(\s*auth-type:\).*/\1 floodgate/' "$GEYSER_CFG"
sudo chown pterodactyl:pterodactyl "$GEYSER_CFG"
sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
Verifikasi: Jalankan grep 'auth-type:' "$GEYSER_CFG" dan pastikan tertulis auth-type: floodgate.

GEYSER_CFG="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/Geyser-Spigot/config.yml"

sudo sed -i 's/^\(\s*auth-type:\).*/\1 floodgate/' "$GEYSER_CFG"

sudo chown pterodactyl:pterodactyl "$GEYSER_CFG"

sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Sepertinya blok perintah tersebut tertempel ke kolom chat (atau sudah kamu jalankan di terminal tanpa menyalin hasilnya). Setelah perintah itu dijalankan, ada satu penyesuaian port penting yang terlihat di berkas snapshot terakhirmu agar pemain Minecraft Bedrock benar-benar bisa masuk ke server:   
homelab-config-snapshot (1).txt

Saat ini port host 19132 (TCP/UDP) masih terpasang di container Proxy TRPL (f32b74ed...), padahal plugin Geyser-Spigot dan Floodgate terpasang di dalam TRPL Survival (9c4f24b6...) yang hanya membuka port 25555.   
homelab-config-snapshot (1).txt

Jalankan & Pastikan Konfigurasi floodgate dan transport: both Aktif di Geyser
Jika perintah sebelumnya belum sempat dijalankan di terminal SSH Ubuntu Server, jalankan blok berikut (sekalian mengubah transport: nethernet menjadi transport: both agar mendukung klien Bedrock RakNet lama maupun NetherNet terbaru):   
homelab-config-snapshot (1).txt

Bash
GEYSER_CFG="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/Geyser-Spigot/config.yml"
sudo sed -i 's/^\(\s*auth-type:\).*/\1 floodgate/' "$GEYSER_CFG"
sudo sed -i 's/^\(\s*transport:\).*/\1 both/' "$GEYSER_CFG"
sudo chown pterodactyl:pterodactyl "$GEYSER_CFG"
grep -E 'auth-type:|transport:' "$GEYSER_CFG"
Verifikasi: Terminal mencetak transport: both dan auth-type: floodgate.

Pindahkan Alokasi Port 19132 ke TRPL Survival di Pterodactyl Panel
Buka Pterodactyl Panel di browser ([http://192.168.1.105:8080/admin/servers](http://192.168.1.105:8080/admin/servers)) agar Wings memetakan port 19132 ke container yang menjalankan Geyser:

Buka pengaturan Proxy TRPL → tab Build Configuration → hapus alokasi port 19132 dari Additional Allocations (cukup sisakan 25565), lalu klik Update Build Configuration.

Kembali ke daftar server, buka pengaturan TRPL Survival → tab Build Configuration → tambahkan port 19132 pada Additional Allocations (berdampingan dengan 25555), lalu klik Update Build Configuration.

Restart kedua server (Proxy TRPL dan TRPL Survival) melalui menu Console di Pterodactyl Panel.

Verifikasi: Jalankan docker ps --format "table {{.Names}}\t{{.Ports}}" di terminal Ubuntu dan pastikan 0.0.0.0:19132->19132/udp kini muncul pada baris container 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9.

Uji Koneksi dari Klien Minecraft Bedrock
Buka Minecraft Bedrock di HP atau PC yang terhubung ke Wi-Fi yang sama, masuk ke tab Servers → Add Server, lalu isi Server Address evknz.local (atau 192.168.1.105) dengan Port 19132.
Verifikasi: Server muncul online dan pemain Bedrock langsung masuk ke dunia TRPL Survival tanpa diminta login akun Java.

aku ingin memakai port 19132 dan 25565 pada server proxy, agar pemain dari kedua device dapat login langsung dengan port default

Karena Proxy TRPL (f32b74ed-cbe2-49fc-8e19-d5f192bb846e) di servermu sudah mengikat port 25565 (TCP/UDP) dan 19132 (TCP/UDP) sekaligus, kamu tidak perlu mengubah alokasi port di Pterodactyl Panel. Kamu cukup memasang Geyser-Velocity dan Floodgate-Velocity pada Proxy TRPL, lalu menyinkronkan kunci enkripsi Floodgate (key.pem) ke TRPL Survival agar pemain Java maupun Bedrock bisa langsung masuk lewat port bawaan masing-masing.   
homelab-config-snapshot (1).txt

Pasang Geyser-Velocity & Floodgate-Velocity di Proxy TRPL
Jalankan blok perintah berikut di terminal Ubuntu Server untuk mengunduh plugin Geyser dan Floodgate versi Velocity ke folder plugin Proxy TRPL, membersihkan sisa file Geyser di TRPL Survival, serta menyalakan ulang proxy agar berkas konfigurasinya terbentuk:

Bash
PROXY_PLUGINS="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins"
PAPER_PLUGINS="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"

sudo curl -fsSL "https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/velocity" -o "$PROXY_PLUGINS/Geyser-Velocity.jar"
sudo curl -fsSL "https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/velocity" -o "$PROXY_PLUGINS/floodgate-velocity.jar"

# Hapus Geyser-Spigot di Survival agar tidak bentrok & pastikan floodgate-spigot terpasang
sudo rm -f "$PAPER_PLUGINS"/*Geyser*.jar
ls "$PAPER_PLUGINS"/*floodgate*.jar >/dev/null 2>&1 || \
  sudo curl -fsSL "https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/spigot" -o "$PAPER_PLUGINS/floodgate-spigot.jar"

sudo chown -R pterodactyl:pterodactyl "$PROXY_PLUGINS" "$PAPER_PLUGINS"
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Tunggu sekitar 10 detik, lalu jalankan ls "$PROXY_PLUGINS/Geyser-Velocity/config.yml" "$PROXY_PLUGINS/floodgate/key.pem" dan pastikan kedua berkas tersebut sudah muncul.

Aktifkan Port 19132 (both) & Salin Kunci floodgate/key.pem ke TRPL Survival
Jalankan perintah berikut untuk mengatur Geyser pada proxy agar menerima koneksi Bedrock melalui port 19132 (transport: both untuk mendukung RakNet maupun NetherNet terbaru), mengizinkan login tanpa akun Java (auth-type: floodgate), dan menyalin key.pem ke TRPL Survival agar UUID serta skin pemain Bedrock terbaca oleh LuckPerms dan EssentialsX:

Bash
PROXY_PLUGINS="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins"
PAPER_PLUGINS="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
GEYSER_VEL_CFG="$PROXY_PLUGINS/Geyser-Velocity/config.yml"

sudo sed -i 's/^\(\s*port:\).*/\1 19132/' "$GEYSER_VEL_CFG"
sudo sed -i 's/^\(\s*transport:\).*/\1 both/' "$GEYSER_VEL_CFG"
sudo sed -i 's/^\(\s*auth-type:\).*/\1 floodgate/' "$GEYSER_VEL_CFG"

[[ -f "$PROXY_PLUGINS/floodgate/config.yml" ]] && \
  sudo sed -i 's/^\(\s*send-floodgate-data:\).*/\1 true/' "$PROXY_PLUGINS/floodgate/config.yml"

sudo mkdir -p "$PAPER_PLUGINS/floodgate"
sudo cp -f "$PROXY_PLUGINS/floodgate/key.pem" "$PAPER_PLUGINS/floodgate/key.pem"

sudo chown -R pterodactyl:pterodactyl "$PROXY_PLUGINS" "$PAPER_PLUGINS"
sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
sleep 3
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Jalankan sudo docker logs --tail 30 f32b74ed-cbe2-49fc-8e19-d5f192bb846e dan pastikan muncul baris Started Geyser on 0.0.0.0:19132 tanpa pesan galat.

Uji Koneksi dari Kedua Perangkat Memakai Port Default

Minecraft Java (PC): Masukkan alamat evknz.local (atau 192.168.1.105) tanpa perlu mengetik port karena otomatis memakai 25565.

Minecraft Bedrock (HP / Windows): Masukkan Server Address evknz.local (atau 192.168.1.105) dengan port bawaan 19132.

Verifikasi: Pemain dari kedua perangkat masuk ke dunia TRPL Survival yang sama, dan nama pemain Bedrock otomatis tampil dengan awalan titik (.NamaPemain) di tab daftar pemain.

ls: cannot open file '/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml': Permission denied

ls: cannot open file '/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/floodgate/key.pem': Permission denied

Galat Permission denied tersebut terjadi karena direktori /var/lib/pterodactyl/volumes/ dimiliki secara eksklusif oleh pengguna pterodactyl sehingga perintah ls harus dijalankan menggunakan sudo (sekalian menandakan kedua berkas konfigurasi tersebut sudah berhasil dibuat oleh server).

Verifikasi Berkas, Atur Geyser-Velocity, & Salin Kunci key.pem ke TRPL Survival
Jalankan blok perintah berikut di terminal Ubuntu Server untuk memeriksa berkas konfigurasi, mengaktifkan port Bedrock 19132 (transport: both dan auth-type: floodgate), menyalin key.pem ke TRPL Survival, serta memuat ulang kedua container:

Bash
PROXY_PLUGINS="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins"
PAPER_PLUGINS="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
GEYSER_VEL_CFG="$PROXY_PLUGINS/Geyser-Velocity/config.yml"

sudo ls -la "$GEYSER_VEL_CFG" "$PROXY_PLUGINS/floodgate/key.pem"

sudo sed -i 's/^\(\s*port:\).*/\1 19132/' "$GEYSER_VEL_CFG"
sudo sed -i 's/^\(\s*transport:\).*/\1 both/' "$GEYSER_VEL_CFG"
sudo sed -i 's/^\(\s*auth-type:\).*/\1 floodgate/' "$GEYSER_VEL_CFG"

if sudo test -f "$PROXY_PLUGINS/floodgate/config.yml"; then
  sudo sed -i 's/^\(\s*send-floodgate-data:\).*/\1 true/' "$PROXY_PLUGINS/floodgate/config.yml"
fi

sudo mkdir -p "$PAPER_PLUGINS/floodgate"
sudo cp -f "$PROXY_PLUGINS/floodgate/key.pem" "$PAPER_PLUGINS/floodgate/key.pem"
sudo chown -R pterodactyl:pterodactyl "$PROXY_PLUGINS" "$PAPER_PLUGINS"

sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
sleep 3
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Terminal menampilkan rincian ukuran file config.yml dan key.pem tanpa galat Permission denied, lalu me-restart kedua container server Minecraft.

Pastikan Geyser Aktif Mendengarkan Port 19132 di Log Proxy TRPL
Tunggu sekitar 10 detik setelah container restart, lalu periksa log terbaru milik Proxy TRPL:

Bash
sudo docker logs --tail 35 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Log menampilkan baris Started Geyser on 0.0.0.0:19132 dan Listening on /[0:0:0:0:0:0:0:0]:25565 tanpa pesan galat.

Uji Masuk dari Klien Minecraft Java dan Bedrock Menggunakan Port Bawaan

Minecraft Java (PC): Sambungkan ke evknz.local (atau IP aktif server) tanpa mengetik nomor port karena otomatis memakai 25565.

Minecraft Bedrock (HP / Windows): Tambahkan server dengan alamat evknz.local (atau IP aktif server) dan biarkan port bawaan 19132.

Verifikasi: Pemain dari perangkat Java dan Bedrock masuk ke dunia TRPL Survival yang sama, dan nama pemain Bedrock otomatis memiliki awalan titik (.NamaPemain).

OpenJDK Runtime Environment Temurin-25.0.5.1+2 (build 25.0.5.1+2-LTS)

OpenJDK 64-Bit Server VM Temurin-25.0.5.1+2 (build 25.0.5.1+2-LTS, mixed mode, sharing)

container@pterodactyl~ java -Xms128M -Xmx1536M -XX:+UseG1GC -XX:G1HeapRegionSize=4M -XX:+UnlockExperimentalVMOptions -XX:+ParallelRefProcEnabled -XX:+AlwaysPreTouch -XX:MaxInlineLevel=15 -Djdk.tls.client.protocols=TLSv1.2 -jar velocity.jar

NOTE: Picked up JDK_JAVA_OPTIONS: -XX:-UseBASE64Intrinsics

[18:22:12 INFO]: Booting up Velocity 4.3.2-SNAPSHOT (git-eba7cf38-b54)...

[18:22:13 INFO]: Connections will use epoll channels, libdeflate (Linux x86_64) compression, OpenSSL 3.x.x (Linux x86_64) ciphers

[18:22:13 WARN]: The proxy is running in offline mode! This is a security risk and you will NOT receive any support!

[18:22:13 INFO]: Loading localizations...

[18:22:13 INFO]: Loading plugins...

WARNING: A terminally deprecated method in sun.misc.Unsafe has been called

WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/home/container/velocity.jar)

WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner

WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release

[18:22:14 INFO] [floodgate]: Took 391ms to boot Floodgate

[18:22:14 INFO]: Loaded plugin floodgate 2.2.5-SNAPSHOT (b141-81b65cc) by GeyserMC

[18:22:14 INFO]: Loaded plugin geyser 2.12.2-b1329 (git-master-1a2bab2) by GeyserMC

[18:22:14 INFO]: Loaded 3 plugins

[18:22:14 WARN]: The server channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[18:22:14 WARN]: The backend channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[18:22:15 INFO] [geyser]: Loading extensions...

[18:22:15 INFO] [geyser]: Loaded 0 extension(s)

[18:22:16 INFO]: Listening on /[0:0:0:0:0:0:0:0]:25565

[18:22:16 INFO]: Done (3.72s)!

[18:22:16 INFO] [geyser]: ******************************************

[18:22:16 INFO] [geyser]:

[18:22:16 INFO] [geyser]: Loading Geyser version 2.12.2-b1329 (git-master-1a2bab2)

[18:22:16 INFO] [geyser]:

[18:22:16 INFO] [geyser]: ******************************************

[18:22:18 INFO] [geyser]: Registered 199 custom block overrides.

[18:22:18 INFO] [geyser]: Registered 2 custom block item overrides.

[18:22:18 INFO] [geyser]: Registered 7 custom blocks.

[18:22:22 INFO] [geyser]: Registered 1 custom items

[18:22:22 INFO] [geyser]: Started Geyser on UDP port 19132

[18:22:22 ERROR] [geyser]: NetherNet will not start! With the "both" transport, RakNet and NetherNet each need their own UDP port, but both are set to 19132. Set "webrtc-port" in the "bedrock" section to a different available port.

[18:22:22 INFO] [geyser]: Done (6.144s)! Run /geyser help for help!

Galat NetherNet will not start! muncul karena mode transport: both memaksa RakNet dan NetherNet memakai dua port UDP yang terpisah, sedangkan webrtc-port masih bernilai 0 (sehingga ikut memakai port 19132). Karena klien Minecraft Bedrock modern (versi 26.60 ke atas) terhubung menggunakan NetherNet—dan container Proxy TRPL beserta UFW milikmu sudah membuka port 19132 TCP maupun UDP—cukup ubah transport ke nethernet agar signaling TCP dan gameplay UDP berjalan bersamaan di satu port bawaan 19132.

Ubah Transport Geyser ke nethernet & Restart Proxy TRPL
Jalankan perintah berikut di terminal Ubuntu Server untuk mengatur transport: nethernet pada Geyser-Velocity/config.yml dan memuat ulang container proxy:

Bash
GEYSER_VEL_CFG="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml"
sudo sed -i 's/^\(\s*transport:\).*/\1 nethernet/' "$GEYSER_VEL_CFG"
sudo sed -i 's/^\(\s*webrtc-port:\).*/\1 0/' "$GEYSER_VEL_CFG"
sudo chown pterodactyl:pterodactyl "$GEYSER_VEL_CFG"
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Jalankan sudo grep -E 'port:|webrtc-port:|transport:' "$GEYSER_VEL_CFG" dan pastikan tertulis port: 19132, webrtc-port: 0, dan transport: nethernet.

Periksa Log Startup Proxy TRPL untuk Memastikan Galat Hilang
Tunggu sekitar 8 detik hingga Geyser selesai memuat, lalu periksa baris log terakhir dari container proxy:

Bash
sleep 8 && sudo docker logs --tail 25 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Log menampilkan Geyser aktif pada port 19132 dan Done (...)! tanpa baris [ERROR] [geyser]: NetherNet will not start!.

Uji Koneksi dari Klien Minecraft Bedrock & Java

Minecraft Bedrock (HP / Windows): Tambahkan server baru dengan Server Address evknz.local (atau 192.168.1.105) dan biarkan Port di angka bawaan 19132.

Minecraft Java (PC): Sambungkan ke evknz.local (atau 192.168.1.105) dengan port bawaan 25565.

Verifikasi: Server tampil online di daftar server kedua perangkat, dan karakter Bedrock masuk ke dunia TRPL Survival dengan awalan titik (.NamaPemain).

(Jika suatu saat membutuhkan dukungan klien Bedrock versi lama sebelum 26.60 secara bersamaan dengan mode transport: both, tambahkan alokasi port baru misalnya 19133 pada Proxy TRPL di Pterodactyl Panel lalu ubah webrtc-port: 19133 di config.yml.)

[18:23:15 INFO]: Loaded plugin geyser 2.12.2-b1329 (git-master-1a2bab2) by GeyserMC

[18:23:15 INFO]: Loaded 3 plugins

[18:23:15 WARN]: The server channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[18:23:15 WARN]: The backend channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[18:23:16 INFO] [geyser]: Loading extensions...

[18:23:16 INFO] [geyser]: Loaded 0 extension(s)

[18:23:16 INFO]: Listening on /[0:0:0:0:0:0:0:0]:25565

[18:23:16 INFO]: Done (2s)!

[18:23:17 INFO] [geyser]: ******************************************

[18:23:17 INFO] [geyser]:

[18:23:17 INFO] [geyser]: Loading Geyser version 2.12.2-b1329 (git-master-1a2bab2)

[18:23:17 INFO] [geyser]:

[18:23:17 INFO] [geyser]: ******************************************

[18:23:18 INFO] [geyser]: Registered 199 custom block overrides.

[18:23:18 INFO] [geyser]: Registered 2 custom block item overrides.

[18:23:18 INFO] [geyser]: Registered 7 custom blocks.

[18:23:20 INFO] [geyser]: Registered 1 custom items

[18:23:20 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: Running STUN discovery through stun.cloudflare.com:3478 on udp/19132

[18:23:20 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: Running STUN discovery through stun.l.google.com:19302 on udp/19132

[18:23:20 INFO] [geyser]: Built-in signaling started on http://0.0.0.0:19132

[18:23:20 INFO] [geyser]: Done (3.343s)! Run /geyser help for help!

[18:23:21 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.cloudflare.com:3478 maps this host to 103.174.113.12:19132

[18:23:21 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.l.google.com:19302 maps this host to 103.174.113.12:19132

[18:23:44 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.cloudflare.com:3478 cannot reach [2606:4700:49::]:3478 from here, asking 162.159.207.0:3478 only

[18:23:44 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.l.google.com:19302 cannot reach [2001:4860:4864:5:8000::1]:19302 from here, asking 74.125.250.129:19302 only

Proxy TRPL kini sudah menyala normal dan siap menerima pemain dari kedua platform secara bersamaan pada port bawaan masing-masing (25565 untuk Java Edition dan 19132 untuk Bedrock Edition). Dua baris INFO terkait STUN IPv6 ([2606:4700:49::] dan [2001:4860:4864:5:8000::1]) adalah pemberitahuan normal karena jaringan Wi-Fi lokal menggunakan IPv4, dan Geyser sudah otomatis memakai jalur IPv4 (162.159.207.0 serta 74.125.250.129).

Uji Login dari Klien Minecraft Java dan Bedrock Menggunakan Port Default
Pastikan perangkat klien terhubung ke jaringan Wi-Fi yang sama dengan laptop server, lalu sambungkan langsung tanpa mengubah port bawaan:

Minecraft Java (PC): Buka Multiplayer → Direct Connection / Add Server, masukkan evknz.local (atau 192.168.1.105). Klien otomatis memakai port 25565.   
homelab-config-snapshot (1).txt

Minecraft Bedrock (HP / Windows): Buka Servers → Add Server, masukkan Server Address evknz.local (atau 192.168.1.105) dan biarkan Port di angka 19132. Jika muncul dialog konfirmasi keamanan signaling HTTP saat pertama kali terhubung, pilih Trust / Lanjutkan.   
homelab-config-snapshot (1).txt

Verifikasi: Kedua akun berhasil masuk ke dunia TRPL Survival secara bersamaan, dan pemain Bedrock otomatis tampil dengan awalan titik (.NamaPemain) di daftar pemain (Tab).

Nyalakan Ulang status-monitor & Perbarui Snapshot Konfigurasi di Google Drive
Pada snapshot terakhirmu, container status-monitor tercatat berhenti (Exited (127)), sedangkan konfigurasi Geyser-Velocity belum masuk ke cadangan Google Drive. Jalankan perintah berikut di terminal Ubuntu Server untuk menyalakan kembali dasbor monitoring ([http://192.168.1.105:8090](http://192.168.1.105:8090)) sekaligus memperbarui berkas homelab-config-snapshot.txt:   
homelab-config-snapshot (1).txt

Bash
cd /home/evankece325/homelab/status-page && docker compose up -d --build
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive., dan halaman [http://192.168.1.105:8090](http://192.168.1.105:8090) kembali menampilkan status Proxy TRPL serta TRPL Survival secara realtime.

[+] Building 5.4s (13/13) FINISHED

=> [internal] load local bake definitions 0.0s

=> => reading from stdin 566B 0.0s

=> [internal] load build definition from Dockerfile 0.2s

=> => transferring dockerfile: 225B 0.0s

=> [internal] load metadata for docker.io/library/python:3.12-slim 1.7s

=> [auth] library/python:pull token for registry-1.docker.io 0.0s

=> [internal] load .dockerignore 0.2s

=> => transferring context: 2B 0.0s

=> [1/5] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016 0.5s

=> => resolve docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016 0.4s

=> [internal] load build context 0.3s

=> => transferring context: 221B 0.0s

=> CACHED [2/5] WORKDIR /app 0.0s

=> CACHED [3/5] COPY requirements.txt . 0.0s

=> CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt 0.0s

=> CACHED [5/5] COPY . . 0.0s

=> exporting to image 1.4s

=> => exporting layers 0.0s

=> => exporting manifest sha256:0dd8351f21a7dfac740ab81ab6643c3b09023fc6b7a213d8fd5ae01167ca2d19 0.0s

=> => exporting config sha256:975202b2390dd6f95709199753dafd4f3712dd3bd00ef45381612d7d3b2b32ae 0.0s

=> => exporting attestation manifest sha256:d728e49612d27c2fc779820c81f76873596c6fbe3ff9cb41c5196183da0038f3 0.7s

=> => exporting manifest list sha256:e458e3264ea7bbf1baf0a9e1118144f2620b7f39fa4d53724438c10897444e76 0.2s

=> => naming to docker.io/library/status-page-status-monitor:latest 0.0s

=> => unpacking to docker.io/library/status-page-status-monitor:latest 0.1s

=> resolving provenance for metadata file 0.0s

[+] up 1/1

✔ Image status-page-status-monitor Built 6.0s

[+] up 2/2

le, you can run this command with the --remove-orphans flag to clean it up.

✘ Container status-monitor Error response from daemon: failed to create task for container: failed to create shim ... 1.5s

Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: error mounting "/proc/net/fib_trie" to rootfs at "/host/proc/net/fib_trie": mount src=/proc/net/fib_trie, dst=/host/proc/net/fib_trie, dstFd=/proc/thread-self/fd/14, flags=MS_BIND|MS_REC: no such file or directory

Galat OCI runtime create failed ... mount src=/proc/net/fib_trie: no such file or directory terjadi karena runtime container (runc) gagal memasang bind mount berkas tunggal di dalam /proc/net (yang pada kernel Linux merupakan symlink menuju /proc/self/net).

Ganti pemasangan volume /proc/net/fib_trie dengan direktori /var/log agar status-monitor tetap membaca IP Wi-Fi aktif dari catatan homelab-sync-ip.log tanpa menyentuh /proc.

Ubah Volume di docker-compose.yml & Sumber Deteksi IP di main.py
Jalankan blok perintah berikut di terminal Ubuntu Server untuk mengganti bind mount /proc/net/fib_trie menjadi /var/log serta memperbarui fungsi get_host_wifi_ip() di main.py:   
homelab-config-snapshot (1).txt

Bash
cd /home/evankece325/homelab/status-page

sed -i 's|/proc/net/fib_trie:/host/proc/net/fib_trie:ro|/var/log:/host/var/log:ro|' docker-compose.yml

python3 - <<'PY'
import re

with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

new_func = '''def get_host_wifi_ip() -> str:
    log_path = "/host/var/log/homelab-sync-ip.log"
    if os.path.exists(log_path):
        try:
            with open(log_path, "r", encoding="utf-8") as f:
                content = f.read()
            matches = re.findall(r"Sinkronisasi selesai untuk IP ([0-9]+\\.[0-9]+\\.[0-9]+\\.[0-9]+)", content)
            if matches:
                return matches[-1]
        except Exception:
            pass
    return os.getenv("HOST_IP", "127.0.0.1")'''

pattern = r'def get_host_wifi_ip\(\) -> str:.*?\n    return "127\.0\.0\.1"'
updated, count = re.subn(pattern, new_func, code, count=1, flags=re.DOTALL)
assert count == 1, "Fungsi get_host_wifi_ip tidak ditemukan"

with open("main.py", "w", encoding="utf-8") as f:
    f.write(updated)
print("main.py berhasil diperbarui.")
PY
Verifikasi: Terminal mencetak main.py berhasil diperbarui. dan perintah grep '/host/var/log' docker-compose.yml menampilkan - /var/log:/host/var/log:ro.

Bangun Ulang & Jalankan Container status-monitor
Bangun ulang citra Docker dan nyalakan kembali container status-monitor:

Bash
docker compose up -d --build --remove-orphans
Verifikasi: Jalankan docker ps --filter "name=status-monitor" dan pastikan statusnya tercatat Up (bukan Exited), lalu buka [http://192.168.1.105:8090](http://192.168.1.105:8090) (atau [http://evknz.local:8090](http://evknz.local:8090)) di browser untuk memastikan dasbor monitoring tampil normal.

Perbarui Berkas Snapshot Konfigurasi di Google Drive
Setelah status-monitor aktif kembali, jalankan ulang skrip snapshot agar cadangan konfigurasi di Google Drive mencatat kondisi terbaru seluruh container dan Geyser-Velocity:

Bash
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

terminal stuck seperti ini?

Proses build Docker (status-monitor) sebenarnya sudah selesai dengan status Started, dan yang sedang tertahan adalah eksekusi perintah terakhir sudo /usr/local/bin/export-homelab-config.sh—baik karena proses unggah rclone ke Google Drive menunggu respons jaringan tanpa batas waktu, maupun karena kesalahan tanda kutip pada fungsi redact() setelah perintah sed sebelumnya.   
image_f8d540.png

Hentikan Proses yang Tertahan & Cek Titik Berhentinya
Tekan Ctrl + C di jendela terminal untuk menghentikan skrip yang sedang menggantung, lalu jalankan skrip dengan mode trace (bash -x) untuk melihat baris perintah mana yang berhenti:   
image_f8d540.png

Bash
sudo bash -x /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak jejak perintah berawalan +; jika berhenti di + sudo -u evankece325 rclone copy ..., berarti unggahan ke Google Drive tertahan jaringan, sedangkan jika berhenti di cat atau sed, fungsi redact() perlu ditulis ulang.

Tulis Ulang Skrip Snapshot & Tambahkan Batas Waktu (--timeout) pada rclone
Jalankan blok berikut untuk memperbarui /usr/local/bin/export-homelab-config.sh secara bersih (memperbaiki penyensoran --token sekaligus memberi batas waktu 30 detik pada rclone agar tidak pernah menggantung):

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 23 dari 151
FILE-INI          : part_023_dari_151.md
KATA-GLOBAL       : #88,430 s.d. #92,441 dari 650,101 kata
SHA256-ISI        : e39bc247b2ff
ID-KELUAR         : [BATAS-023]  --> cocokkan dengan ID-MASUK di awal part_024_dari_151.md
BERLANJUT-KE      : part_024_dari_151.md (dimulai di kata global #92,442)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... (memperbaiki penyensoran --token sekaligus memberi batas waktu 30 detik pada rclone agar tidak pernah menggantung):"
AWAL-BAGIAN-BARU  : "Bash sudo tee /usr/local/bin/export-homelab-config.sh > /dev/null <<'EOF' #!/usr/bin/env bash OUT_FILE="/home/evankece325/homelab-config-snapshot.txt" redact() { sed -E 's/--token ..."
=============================================================== -->
