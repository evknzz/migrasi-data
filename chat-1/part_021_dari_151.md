<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 21 dari 151
FILE-INI          : part_021_dari_151.md
KATA-GLOBAL       : #80,426 s.d. #84,426 dari 650,101 kata (4,001 kata)
SHA256-ISI        : 2f471362d214
ID-MASUK          : [BATAS-020]  <-- cocokkan dengan ID-KELUAR di akhir part_020_dari_151.md
TERSAMBUNG-DARI   : part_020_dari_151.md (berakhir di kata global #80,425)
AKHIR-BAGIAN-LALU : "... dan 25555, lalu tetapkan ke masing-masing server. Setelah itu, jalankan perintah berikut di terminal server:"
AWAL-BAGIAN-INI   : "Bash PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e" PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9" sudo sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml" sudo sed -i ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

sudo sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml"
sudo sed -i 's|^survival = .*|survival = "172.17.0.1:25555"|' "$PROXY_VOL/velocity.toml"
sudo sed -i 's/^server-ip=.*/server-ip=/' "$PAPER_VOL/server.properties"

sudo systemctl restart wings
sudo docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
sleep 5
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Perintah sudo ss -tulnp | grep -E '25565|19132' menunjukkan port 25565 (TCP) dan 19132 (UDP) aktif mendengarkan pada 0.0.0.0.

Uji Konektivitas dari Laptop Utama (Cek Client Isolation Wi-Fi Kampus)
Pastikan laptop utamamu tersambung ke SSID Wi-Fi kampus yang sama, buka Command Prompt di Windows, lalu jalankan ping [IP_BARU]:

Jika ping membalas (Reply from ...): Masukkan [IP_BARU]:25565 di Minecraft Java atau [IP_BARU] port 19132 di Minecraft Bedrock.

Jika ping gagal (Request timed out): Wi-Fi kampus mengaktifkan AP/Client Isolation yang memblokir koneksi langsung antar-laptop mahasiswa. Untuk melewatinya di kampus, sambungkan kedua laptop menggunakan Hotspot HP, kabel LAN langsung (enp2s0), atau Tailscale / NetBird yang sudah dibahas sebelumnya.
Verifikasi: Klien Minecraft berhasil masuk ke dunia TRPL Survival tanpa galat Connection timed out.

Bagian 2 — Sistem Otomatis Saat Berganti Jaringan (Kost ↔ Kampus ↔ Hotspot)
Agar konfigurasi IP seluruh layanan (Pterodactyl, Wings, Nextcloud, Status Monitor, Velocity, dan nama domain lokal evknz.local) diperbarui secara otomatis tanpa intervensi manual setiap kali laptop berpindah jaringan, pasang sistem otomatisasi berbasis networkd-dispatcher + mDNS (avahi-daemon) berikut:

Aktifkan mDNS (avahi-daemon) agar Alamat Server Tidak Perlu Diganti di Minecraft
Dengan avahi-daemon, laptop server selalu dapat diakses menggunakan alamat tetap evknz.local:25565 (atau [http://evknz.local](http://evknz.local)) di jaringan lokal mana pun tanpa perlu mengetik ulang IP yang berubah-ubah:

Bash
sudo apt-get update && sudo apt-get install -y avahi-daemon
sudo systemctl enable --now avahi-daemon
sudo ufw allow 5353/udp
Verifikasi: Jalankan ping evknz.local dari Command Prompt Windows; Windows otomatis menerjemahkan evknz.local ke IP aktif laptop server saat ini.

Buat Skrip Sinkronisasi Otomatis /usr/local/bin/homelab-sync-ip.sh
Skrip ini mendeteksi antarmuka jaringan aktif (wlp3s0 maupun enp2s0), mencegah eksekusi ulang jika IP tidak berubah, menyelaraskan seluruh konfigurasi Docker/Pterodactyl/Nextcloud/Velocity, serta mencatat riwayat ke /var/log/homelab-sync-ip.log:

Bash
sudo tee /usr/local/bin/homelab-sync-ip.sh > /dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="/var/log/homelab-sync-ip.log"
STATE_FILE="/var/run/homelab-last-ip"
DISCORD_WEBHOOK_URL="" # Opsional: isi URL webhook Discord jika ingin notifikasi IP baru

log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

# Ambil IPv4 aktif yang memiliki rute internet (Wi-Fi wlp3s0 atau LAN enp2s0)
NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)

if [[ -z "${NEW_IP:-}" ]]; then
  log "Belum ada IPv4 aktif pada jaringan. Sinkronisasi ditunda."
  exit 0
fi

OLD_IP=""
[[ -f "$STATE_FILE" ]] && OLD_IP=$(cat "$STATE_FILE")

if [[ "$NEW_IP" == "$OLD_IP" ]]; then
  exit 0
fi

log "Perubahan jaringan terdeteksi: ${OLD_IP:-none} -> $NEW_IP"
echo "$NEW_IP" > "$STATE_FILE"

# 1. Pastikan konfigurasi Minecraft (Velocity & Paper) tetap memakai bind universal
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

if [[ -f "$PROXY_VOL/velocity.toml" ]]; then
  sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml"
  sed -i 's|^survival = .*|survival = "172.17.0.1:25555"|' "$PROXY_VOL/velocity.toml"
  chown pterodactyl:pterodactyl "$PROXY_VOL/velocity.toml"
fi

if [[ -f "$PAPER_VOL/server.properties" ]]; then
  sed -i 's/^server-ip=.*/server-ip=/' "$PAPER_VOL/server.properties"
  chown pterodactyl:pterodactyl "$PAPER_VOL/server.properties"
fi

# 2. Perbarui Nextcloud trusted_domains & overwrite.cli.url
if docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then
  docker exec -u www-data nc-app php occ config:system:set trusted_domains 1 --value="$NEW_IP" >/dev/null 2>&1 || true
  docker exec -u www-data nc-app php occ config:system:set overwrite.cli.url --value="http://${NEW_IP}:8081" >/dev/null 2>&1 || true
  log "Nextcloud trusted_domains diperbarui ke $NEW_IP"
fi

# 3. Sinkronkan Wings & muat ulang container yang bergantung pada IP host
if [[ -f /etc/pterodactyl/config.yml ]]; then
  sed -i 's|^remote:.*|remote: http://127.0.0.1:8080|' /etc/pterodactyl/config.yml
  systemctl restart wings || true
  log "Daemon Wings dimuat ulang."
fi

if [[ -d /home/evankece325/homelab/status-page ]]; then
  docker compose -f /home/evankece325/homelab/status-page/docker-compose.yml restart status-monitor >/dev/null 2>&1 || true
fi

# Pastikan container Minecraft menyala
docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true
sleep 3
docker start f32b74ed-cbe2-49fc-8e19-d5f192bb846e >/dev/null 2>&1 || true

# 4. Kirim notifikasi ke Discord jika webhook diisi
if [[ -n "$DISCORD_WEBHOOK_URL" ]]; then
  curl -s -X POST -H "Content-Type: application/json" \
    -d "{\"content\":\"**Jaringan Homelab Berpindah!**\n• IP Aktif: \`$NEW_IP\`\n• Minecraft: \`$NEW_IP:25565\` / \`evknz.local:25565\`\n• Portal: http://$NEW_IP\"}" \
    "$DISCORD_WEBHOOK_URL" >/dev/null 2>&1 || true
fi

log "Sinkronisasi selesai untuk IP $NEW_IP."
EOF

sudo chmod +x /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Jalankan sudo /usr/local/bin/homelab-sync-ip.sh && cat /var/log/homelab-sync-ip.log dan pastikan baris Sinkronisasi selesai untuk IP ... tercatat di log.

Pasang Pemicu Otomatis pada networkd-dispatcher Saat Wi-Fi Berpindah
Buat hook pada folder routable.d agar setiap kali Ubuntu Server selesai tersambung ke Wi-Fi baru (kost, kampus, atau hotspot) dan mendapatkan alamat IP, sistem langsung mengeksekusi homelab-sync-ip.sh secara otomatis:

Bash
sudo apt-get install -y networkd-dispatcher
sudo systemctl enable --now networkd-dispatcher

sudo tee /etc/networkd-dispatcher/routable.d/50-homelab-sync > /dev/null <<'EOF'
#!/usr/bin/env bash
if [[ "$IFACE" == "wlp3s0" || "$IFACE" == "enp2s0" ]]; then
  sleep 2
  /usr/local/bin/homelab-sync-ip.sh
fi
EOF

sudo chmod +x /etc/networkd-dispatcher/routable.d/50-homelab-sync
Verifikasi: Uji pemicu otomatis dengan menjalankan sudo rm -f /var/run/homelab-last-ip && sudo IFACE=wlp3s0 /etc/networkd-dispatcher/routable.d/50-homelab-sync && tail -n 10 /var/log/homelab-sync-ip.log dan pastikan skrip berjalan otomatis tanpa galat.

Dari hasil terminal tersebut, kedua container Minecraft (TRPL Survival di port 25555 dan Proxy TRPL di port 25565/19132) sudah berstatus Up dan mendengarkan pada semua antarmuka (0.0.0.0) dengan IP Wi-Fi kampus 10.80.0.73.   
image_8a56e8.png

Artinya, server Minecraft sendiri sudah menyala normal. Gagalnya koneksi saat ini disebabkan oleh salah satu dari dua hal berikut: Wi-Fi kampus memblokir koneksi langsung antar-perangkat (Client/AP Isolation), atau konfigurasi Wings / velocity.toml / Nextcloud masih menyimpan IP kost lama (192.168.1.105).

Lakukan tiga langkah berikut untuk menguji jalur Wi-Fi kampus sekaligus memasang sistem sinkronisasi IP otomatis saat berpindah jaringan:

Uji Apakah Wi-Fi Kampus Mengizinkan Koneksi Antar-Laptop (10.80.0.73)
Pastikan laptop utamamu terhubung ke SSID Wi-Fi kampus yang sama dengan laptop server, lalu buka PowerShell di Windows dan jalankan perintah berikut:

PowerShell
ping -n 2 10.80.0.73
Test-NetConnection -ComputerName 10.80.0.73 -Port 25565
Jika TcpTestSucceeded : True: Jaringan kampus mengizinkan koneksi lokal; langsung sambungkan Minecraft Java ke 10.80.0.73:25565 atau Bedrock ke 10.80.0.73 port 19132.

Jika Request timed out atau TcpTestSucceeded : False: Router Wi-Fi kampus mengaktifkan fitur Client/AP Isolation yang memblokir komunikasi langsung antar-laptop mahasiswa. Untuk melewatinya saat di kampus, hubungkan kedua laptop menggunakan Hotspot HP, kabel LAN langsung (enp2s0), atau alamat IPv6 (ip -6 addr show dev wlp3s0 scope global) jika Wi-Fi kampus menyediakan IPv6 publik.

Verifikasi: PowerShell menampilkan TcpTestSucceeded : True saat jalur jaringan yang tidak terisolasi digunakan.

Pasang Sistem Sinkronisasi Otomatis Saat Berganti Jaringan (Kost ↔ Kampus ↔ Hotspot)
Jalankan blok perintah berikut di terminal Ubuntu Server untuk memasang mDNS (avahi-daemon), skrip /usr/local/bin/homelab-sync-ip.sh, dan pemicu otomatis networkd-dispatcher sehingga setiap kali laptop berpindah Wi-Fi, seluruh konfigurasi (velocity.toml, server.properties, wings, Nextcloud, dan status-monitor) diperbarui otomatis ke IP baru (10.80.0.73 saat ini):

Bash
sudo apt-get update && sudo apt-get install -y avahi-daemon networkd-dispatcher
sudo systemctl enable --now avahi-daemon networkd-dispatcher
sudo ufw allow 5353/udp

sudo tee /usr/local/bin/homelab-sync-ip.sh > /dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="/var/log/homelab-sync-ip.log"
STATE_FILE="/var/run/homelab-last-ip"

log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)
if [[ -z "${NEW_IP:-}" ]]; then
  log "Belum ada IPv4 aktif. Sinkronisasi ditunda."
  exit 0
fi

OLD_IP=""
[[ -f "$STATE_FILE" ]] && OLD_IP=$(cat "$STATE_FILE")
if [[ "$NEW_IP" == "$OLD_IP" ]]; then
  exit 0
fi

log "Perubahan jaringan terdeteksi: ${OLD_IP:-none} -> $NEW_IP"
echo "$NEW_IP" > "$STATE_FILE"

PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

if [[ -f "$PROXY_VOL/velocity.toml" ]]; then
  sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml"
  sed -i 's|^\s*survival = .*|survival = "172.17.0.1:25555"|' "$PROXY_VOL/velocity.toml"
  chown pterodactyl:pterodactyl "$PROXY_VOL/velocity.toml"
fi

if [[ -f "$PAPER_VOL/server.properties" ]]; then
  sed -i 's/^server-ip=.*/server-ip=/' "$PAPER_VOL/server.properties"
  chown pterodactyl:pterodactyl "$PAPER_VOL/server.properties"
fi

if docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then
  docker exec -u www-data nc-app php occ config:system:set trusted_domains 1 --value="$NEW_IP" >/dev/null 2>&1 || true
  docker exec -u www-data nc-app php occ config:system:set overwrite.cli.url --value="http://${NEW_IP}:8081" >/dev/null 2>&1 || true
fi

if [[ -f /etc/pterodactyl/config.yml ]]; then
  sed -i 's|^remote:.*|remote: http://127.0.0.1:8080|' /etc/pterodactyl/config.yml
  systemctl restart wings || true
fi

if [[ -f /home/evankece325/homelab/status-page/docker-compose.yml ]]; then
  docker compose -f /home/evankece325/homelab/status-page/docker-compose.yml restart status-monitor >/dev/null 2>&1 || true
fi

docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true
sleep 3
docker start f32b74ed-cbe2-49fc-8e19-d5f192bb846e >/dev/null 2>&1 || true

log "Sinkronisasi selesai untuk IP $NEW_IP."
EOF

sudo chmod +x /usr/local/bin/homelab-sync-ip.sh

sudo tee /etc/networkd-dispatcher/routable.d/50-homelab-sync > /dev/null <<'EOF'
#!/usr/bin/env bash
if [[ "$IFACE" == "wlp3s0" || "$IFACE" == "enp2s0" ]]; then
  sleep 2
  /usr/local/bin/homelab-sync-ip.sh
fi
EOF

sudo chmod +x /etc/networkd-dispatcher/routable.d/50-homelab-sync
sudo rm -f /var/run/homelab-last-ip && sudo /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Terminal menampilkan baris [...] Sinkronisasi selesai untuk IP 10.80.0.73. tanpa pesan galat.

Gunakan Alamat Tetap evknz.local di Minecraft & Browser
Berkat avahi-daemon yang aktif pada langkah sebelumnya, kamu tidak perlu mengetik ulang IP setiap kali berpindah dari kost ke kampus (selama jaringan tidak mengaktifkan Client Isolation):

Minecraft Java: evknz.local:25565 (atau 10.80.0.73:25565)

Minecraft Bedrock: Server Address evknz.local, Port 19132

Homelab Gateway & Panel: [http://evknz.local](http://evknz.local) dan [http://evknz.local:8080](http://evknz.local:8080)

Verifikasi: Jalankan ping evknz.local di Windows atau sambungkan klien Minecraft ke evknz.local:25565, dan pastikan karakter langsung masuk ke dunia TRPL Survival.

Perintah ping -n 2 dan Test-NetConnection pada gambar tersebut merupakan perintah Windows PowerShell yang ditujukan untuk laptop utama (Windows), sehingga saat dijalankan di terminal Ubuntu Server (evankece325@evknz) muncul pesan Operation not permitted dan command not found.   
image_8a57a7.png

Jalankan Pengujian Koneksi dari Laptop Utama (Windows PowerShell)
Pastikan laptop utama (Windows) terhubung ke SSID Wi-Fi kampus yang sama dengan laptop server, lalu buka Windows PowerShell (Win + X → pilih Terminal atau PowerShell) dan jalankan perintah berikut:

PowerShell
ping -n 2 10.80.0.73
Test-NetConnection -ComputerName 10.80.0.73 -Port 25565
Verifikasi: Jika output menampilkan TcpTestSucceeded : True, Wi-Fi kampus mengizinkan koneksi lokal dan kamu bisa langsung masuk ke Minecraft Java menggunakan alamat 10.80.0.73:25565. Jika muncul Request timed out atau TcpTestSucceeded : False, berarti router Wi-Fi kampus mengaktifkan Client Isolation.

Verifikasi Port Lokal & Pasang Sistem Sinkronisasi Otomatis di Terminal Ubuntu Server
Pada jendela terminal Ubuntu Server (evankece325@evknz), gunakan perintah Linux nc untuk mengecek port internal sekaligus memasang skrip sinkronisasi otomatis (avahi-daemon + networkd-dispatcher) agar IP selalu diperbarui otomatis saat berpindah jaringan:   
image_8a57a7.png

Bash
nc -zv 127.0.0.1 25565

sudo apt-get update && sudo apt-get install -y avahi-daemon networkd-dispatcher
sudo systemctl enable --now avahi-daemon networkd-dispatcher
sudo ufw allow 5353/udp

sudo tee /usr/local/bin/homelab-sync-ip.sh > /dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="/var/log/homelab-sync-ip.log"
STATE_FILE="/var/run/homelab-last-ip"

log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)
if [[ -z "${NEW_IP:-}" ]]; then
  log "Belum ada IPv4 aktif. Sinkronisasi ditunda."
  exit 0
fi

OLD_IP=""
[[ -f "$STATE_FILE" ]] && OLD_IP=$(cat "$STATE_FILE")
if [[ "$NEW_IP" == "$OLD_IP" ]]; then
  exit 0
fi

log "Perubahan jaringan terdeteksi: ${OLD_IP:-none} -> $NEW_IP"
echo "$NEW_IP" > "$STATE_FILE"

PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

if [[ -f "$PROXY_VOL/velocity.toml" ]]; then
  sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml"
  sed -i 's|^\s*survival = .*|survival = "172.17.0.1:25555"|' "$PROXY_VOL/velocity.toml"
  chown pterodactyl:pterodactyl "$PROXY_VOL/velocity.toml"
fi

if [[ -f "$PAPER_VOL/server.properties" ]]; then
  sed -i 's/^server-ip=.*/server-ip=/' "$PAPER_VOL/server.properties"
  chown pterodactyl:pterodactyl "$PAPER_VOL/server.properties"
fi

if docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then
  docker exec -u www-data nc-app php occ config:system:set trusted_domains 1 --value="$NEW_IP" >/dev/null 2>&1 || true
  docker exec -u www-data nc-app php occ config:system:set overwrite.cli.url --value="http://${NEW_IP}:8081" >/dev/null 2>&1 || true
fi

if [[ -f /etc/pterodactyl/config.yml ]]; then
  sed -i 's|^remote:.*|remote: http://127.0.0.1:8080|' /etc/pterodactyl/config.yml
  systemctl restart wings || true
fi

if [[ -f /home/evankece325/homelab/status-page/docker-compose.yml ]]; then
  docker compose -f /home/evankece325/homelab/status-page/docker-compose.yml restart status-monitor >/dev/null 2>&1 || true
fi

docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true
sleep 3
docker start f32b74ed-cbe2-49fc-8e19-d5f192bb846e >/dev/null 2>&1 || true

log "Sinkronisasi selesai untuk IP $NEW_IP."
EOF

sudo chmod +x /usr/local/bin/homelab-sync-ip.sh

sudo tee /etc/networkd-dispatcher/routable.d/50-homelab-sync > /dev/null <<'EOF'
#!/usr/bin/env bash
if [[ "$IFACE" == "wlp3s0" || "$IFACE" == "enp2s0" ]]; then
  sleep 2
  /usr/local/bin/homelab-sync-ip.sh
fi
EOF

sudo chmod +x /etc/networkd-dispatcher/routable.d/50-homelab-sync
sudo rm -f /var/run/homelab-last-ip && sudo /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Terminal Ubuntu mencetak Connection to 127.0.0.1 25565 port [tcp/*] succeeded! dan di bagian akhir menampilkan Sinkronisasi selesai untuk IP 10.80.0.73..

Solusi Jika Wi-Fi Kampus Memblokir Koneksi Antar-Laptop (Client Isolation)
Apabila langkah pertama di PowerShell Windows menghasilkan Request timed out meskipun layanan di Ubuntu sudah aktif, router kampus memblokir komunikasi langsung antar-perangkat mahasiswa. Gunakan salah satu jalur berikut saat berada di kampus:

Hotspot HP atau Kabel LAN: Hubungkan kedua laptop ke hotspot HP yang sama atau sambungkan langsung dengan kabel LAN (enp2s0), lalu masuk ke Minecraft memakai alamat tetap evknz.local:25565.

Jalur IPv6 Kampus: Jalankan ip -6 addr show dev wlp3s0 scope global di Ubuntu Server; jika muncul alamat IPv6 global (2001:... atau 240x:...), masukkan [ALAMAT_IPV6]:25565 pada klien Minecraft di laptop utama.

Verifikasi: Klien Minecraft di laptop utama berhasil terhubung dan masuk ke dunia TRPL Survival.

saya tidak bisa memastikan langkah pertama, namun langkah kedua berhasil. bagaimana selanjutnya

Karena langkah kedua sudah berhasil, layanan mDNS (evknz.local) dan skrip sinkronisasi otomatis (homelab-sync-ip.sh) sudah aktif menyesuaikan seluruh konfigurasi ke IP kampus 10.80.0.73. Kamu bisa melewati pengujian PowerShell dan langsung menguji akses dari aplikasi klien.

Uji Akses Langsung di Minecraft dan Browser dari Perangkat Klien
Pastikan laptop utama (atau HP untuk Minecraft Bedrock) terhubung ke SSID Wi-Fi kampus yang sama dengan laptop server, lalu sambungkan langsung menggunakan alamat tetap berikut:

Minecraft Java: Masukkan evknz.local:25565 (jika gagal merespons nama domain, coba 10.80.0.73:25565).

Minecraft Bedrock: Masukkan Server Address evknz.local (atau 10.80.0.73) dengan Port 19132.

Homelab Gateway & Panel: Buka [http://evknz.local](http://evknz.local) atau [http://10.80.0.73:8080](http://10.80.0.73:8080) di browser.

Verifikasi: Halaman web portal terbuka atau status server Minecraft muncul hijau dan karakter dapat masuk ke dunia TRPL Survival.

Gunakan Jalur Alternatif Lokal Jika Wi-Fi Kampus Menerapkan Client Isolation
Apabila langkah 1 tetap menghasilkan galat Connection timed out atau Can't connect to server meskipun seluruh layanan di Ubuntu sudah menyala, router Wi-Fi kampus (10.80.0.x) memblokir komunikasi langsung antar-perangkat mahasiswa. Karena sistem otomatisasi yang baru kamu pasang sudah memantau antarmuka Wi-Fi (wlp3s0) dan LAN (enp2s0), gunakan salah satu jalur berikut tanpa perlu mengubah pengaturan server secara manual:

Hotspot HP: Aktifkan tethering/hotspot dari HP, lalu sambungkan laptop server dan laptop utama ke hotspot tersebut. Tunggu sekitar 5 detik agar homelab-sync-ip.sh menyinkronkan IP baru, lalu masuk ke Minecraft memakai evknz.local:25565.

Kabel LAN Langsung (enp2s0): Hubungkan kabel LAN langsung antara laptop server dan laptop utama, lalu sambungkan Minecraft ke evknz.local:25565.

Verifikasi: Klien Minecraft langsung menampilkan MOTD server dan masuk ke dunia TRPL Survival dengan latensi lokal (< 5 ms).

Pastikan Transisi Otomatis Berjalan Saat Kembali ke Wi-Fi Kost
Saat nanti kamu kembali ke kost dan laptop server otomatis tersambung ke Wi-Fi kost, networkd-dispatcher akan menjalankan homelab-sync-ip.sh secara otomatis di latar belakang. Jalankan perintah berikut di terminal Ubuntu Server untuk melihat riwayat perpindahan IP otomatisnya:

Bash
cat /var/log/homelab-sync-ip.log
Verifikasi: Terminal menampilkan baris Perubahan jaringan terdeteksi: 10.80.0.73 -> 192.168.1.xxx diikuti Sinkronisasi selesai, dan seluruh layanan langsung dapat diakses kembali melalui evknz.local.

masih saja connection time out

Karena layanan di Ubuntu Server (127.0.0.1:25565) sudah menyala normal namun klien tetap mengalami Connection timed out, penyebab paling umum di jaringan kampus (10.80.0.x) adalah Client/AP Isolation pada router Wi-Fi kampus yang menjatuhkan paket langsung antar-perangkat mahasiswa, atau pemblokiran profil Public Network di Windows Firewall laptop klien.

Pastikan Apakah Paket Klien Masuk ke Laptop Server (tcpdump)
Jalankan perintah pemantau paket berikut di terminal Ubuntu Server, lalu tekan tombol Refresh pada daftar server Minecraft di laptop utama:

Bash
sudo tcpdump -i wlp3s0 port 25565 -n -c 5
Jika terminal tetap kosong (0 paket masuk): Wi-Fi kampus terbukti mengaktifkan Client/AP Isolation dan memblokir komunikasi antar-laptop sebelum menyentuh server (tekan Ctrl + C untuk keluar, lalu langsung lanjut ke Langkah 2).

Jika muncul baris paket masuk (Flags [S]): Paket dari laptop utama berhasil melewati Wi-Fi kampus; izinkan subnet kampus di UFW dengan menjalankan sudo ufw allow from 10.80.0.0/16 to any port 25565 proto tcp.

Verifikasi: Terminal menampilkan paket masuk saat tombol Refresh Minecraft ditekan, atau dipastikan nol paket jika terblokir oleh router kampus.

Lewati Isolasi Wi-Fi Kampus dengan Hotspot HP (Tercepat Tanpa Kabel)
Jika router kampus mengisolasi sesama klien Wi-Fi, gunakan tethering Wi-Fi dari HP sebagai jembatan jaringan lokal (trafik game lokal tidak memakan kuota internet):

Aktifkan Hotspot Pribadi di HP, lalu sambungkan laptop server dan laptop utama ke hotspot HP tersebut.

Tunggu sekitar 5 detik agar homelab-sync-ip.sh otomatis menyinkronkan IP baru, lalu cek alamat IP baru di terminal Ubuntu Server:

Bash
ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}'
Buka Minecraft di laptop utama dan sambungkan ke evknz.local:25565 atau [IP_BARU_HOTSPOT]:25565.

Verifikasi: Status server Minecraft berubah menjadi hijau dan karakter langsung masuk ke dunia TRPL Survival.

Alternatif Kabel LAN Langsung Antar-Laptop (enp2s0) Tanpa Hotspot
Jika membawa kabel LAN (RJ45) dan ingin kedua laptop tetap tersambung ke internet Wi-Fi kampus sambil bermain dengan latensi di bawah 1 ms:

Hubungkan kabel LAN langsung dari port Ethernet laptop server ke laptop utama, lalu atur IP statis lokal pada enp2s0 di terminal Ubuntu Server:

Bash
sudo ip addr add 192.168.50.1/24 dev enp2s0
sudo ip link set enp2s0 up
sudo ufw allow in on enp2s0
Di Windows (laptop utama), buka Settings → Network & internet → Ethernet → Edit IP assignment → Manual (IPv4), isi IP address 192.168.50.2 dan Subnet mask 255.255.255.0 (kosongkan Gateway dan DNS agar akses internet tetap lewat Wi-Fi kampus), lalu simpan.

Sambungkan Minecraft ke 192.168.50.1:25565 (dan akses web panel melalui [http://192.168.50.1:8080](http://192.168.50.1:8080)).

Verifikasi: Klien Minecraft terhubung ke 192.168.50.1:25565 dengan ping 0–1 ms tanpa terganggu isolasi Wi-Fi kampus.

Periksa Windows Firewall pada Laptop Utama (Jika Masih Tertahan)
Saat berpindah ke jaringan baru, Windows menandainya sebagai Public network dan dapat memblokir proses Java (javaw.exe):

Tekan tombol Windows, ketik Allow an app through Windows Firewall, lalu tekan Enter.

Klik Change settings, cari seluruh baris Java(TM) Platform SE binary (atau OpenJDK Platform binary), pastikan kotak centang Private dan Public keduanya tercentang, lalu klik OK.

Verifikasi: Klik Refresh di menu Multiplayer Minecraft; bilah sinyal server tampil penuh tanpa pesan Connection timed out.

sudo tcpdump -i wlp3s0 port 25565 -n -c 5

tcpdump: verbose output suppressed, use -v[v]... for full protocol decode

listening on wlp3s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes

04:32:15.592169 IP 10.80.2.96.52679 > 10.80.0.73.25565: Flags [S], seq 2865002066, win 65535, options [mss 1460,nop,wscale 8,nop,nop,sackOK], length 0

04:32:15.592252 IP 10.80.0.73.25565 > 10.80.2.96.52679: Flags [S.], seq 4049063103, ack 2865002067, win 64240, options [mss 1460,nop,nop,sackOK,nop,wscale 10], length 0

04:32:15.594418 IP 10.80.2.96.52679 > 10.80.0.73.25565: Flags [.], ack 1, win 255, length 0

04:32:15.609141 IP 10.80.2.96.52679 > 10.80.0.73.25565: Flags [P.], seq 1:20, ack 1, win 255, length 19

04:32:15.609211 IP 10.80.0.73.25565 > 10.80.2.96.52679: Flags [.], ack 20, win 63, length 0

5 packets captured

14 packets received by filter

0 packets dropped by kernel

Hasil tcpdump tersebut memastikan Wi-Fi kampus tidak memblokir koneksi dasar: jabat tangan TCP (SYN → SYN-ACK → ACK) serta paket awal Minecraft berukuran 19 byte dari laptop utamamu (10.80.2.96) sudah masuk ke server (10.80.0.73:25565) dan dibalas ack 20 oleh kernel Ubuntu, dengan total 14 paket yang sebenarnya melintas sebelum batas -c 5 menghentikan tampilan.

Koneksi mengalami timeout setelah paket awal karena salah satu dari dua hal berikut: Proxy TRPL belum memuat ulang konfigurasi baru (perintah docker start pada skrip sinkronisasi tidak me-restart container yang sudah menyala), atau pengontrol Wi-Fi kampus membuang paket Minecraft berukuran besar (1460 byte) akibat batas MTU terowongan jaringan kampus.

Periksa Log Proxy TRPL & Tangkap 20 Paket Penuh (tcpdump)
Jalankan perintah berikut di terminal Ubuntu Server, lalu klik Refresh atau Join Server di Minecraft pada laptop utama untuk melihat apakah Proxy TRPL membalas atau terjadi pengiriman ulang paket (retransmission):

Bash
sudo docker logs --tail 30 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
sudo tcpdump -i wlp3s0 port 25565 -n -c 20
Verifikasi: Log Proxy TRPL menampilkan baris Listening on /0.0.0.0:25565 tanpa galat, dan tcpdump memperlihatkan aliran paket dua arah antara 10.80.2.96 dan 10.80.0.73.25565.

Restart Proxy TRPL & Pastikan Jalur Internal ke TRPL Survival (172.17.0.1:25555) Terbuka
Muat ulang container Proxy TRPL agar membaca konfigurasi terbaru, lalu uji apakah container proxy tersebut dapat menjangkau TRPL Survival di jaringan internal Docker:

Bash
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
sleep 4
nc -zv 172.17.0.1 25555
Verifikasi: Perintah nc mencetak Connection to 172.17.0.1 25555 port [tcp/*] succeeded!.

Turunkan Nilai MTU wlp3s0 ke 1380 untuk Mencegah Paket Besar Terbuang di Wi-Fi Kampus
Jaringan Wi-Fi kampus sering membungkus trafik antar-VLAN (10.80.2.x ke 10.80.0.x) dalam terowongan internal sehingga paket kecil (19 byte) lolos, tetapi paket besar berisi daftar server atau chunk dunia (1460 byte) dibuang diam-diam. Turunkan MTU antarmuka wlp3s0 menjadi 1380 lalu uji masuk kembali ke 10.80.0.73:25565:

Bash
sudo ip link set dev wlp3s0 mtu 1380
(Pengaturan ini otomatis kembali ke 1500 saat laptop tersambung ulang ke Wi-Fi lain, atau dapat dikembalikan manual kapan saja dengan sudo ip link set dev wlp3s0 mtu 1500).
Verifikasi: Klik Refresh pada menu Multiplayer Minecraft di laptop utama; status server langsung muncul hijau dan karakter berhasil masuk ke dunia TRPL Survival.

container@pterodactyl~ java -version

NOTE: Picked up JDK_JAVA_OPTIONS: -XX:-UseBASE64Intrinsics

openjdk version "25.0.5.1" 2026-11-17 LTS

OpenJDK Runtime Environment Temurin-25.0.5.1+2 (build 25.0.5.1+2-LTS)

OpenJDK 64-Bit Server VM Temurin-25.0.5.1+2 (build 25.0.5.1+2-LTS, mixed mode, sharing)

container@pterodactyl~ java -Xms128M -Xmx1536M -XX:+UseG1GC -XX:G1HeapRegionSize=4M -XX:+UnlockExperimentalVMOptions -XX:+ParallelRefProcEnabled -XX:+AlwaysPreTouch -XX:MaxInlineLevel=15 -Djdk.tls.client.protocols=TLSv1.2 -jar velocity.jar

NOTE: Picked up JDK_JAVA_OPTIONS: -XX:-UseBASE64Intrinsics

[04:18:30 INFO]: Booting up Velocity 4.3.2-SNAPSHOT (git-eba7cf38-b54)...

[04:18:30 INFO]: Connections will use epoll channels, libdeflate (Linux x86_64) compression, OpenSSL 3.x.x (Linux x86_64) ciphers

[04:18:30 WARN]: The proxy is running in offline mode! This is a security risk and you will NOT receive any support!

[04:18:30 INFO]: Loading localizations...

[04:18:30 INFO]: Loading plugins...

[04:18:30 INFO]: Loaded 1 plugins

[04:18:30 INFO]: Listening on /[0:0:0:0:0:0:0:0]:25565

[04:18:30 INFO]: Done (0.51s)!

[04:18:48 INFO]: [connected player] Evknzz (/10.80.2.96:58074) has connected

[04:19:13 INFO]: [connected player] Evknzz (/10.80.2.96:58074) has disconnected

[04:19:39 INFO]: [connected player] Evknzz (/10.80.2.96:57059) has connected

[04:20:10 INFO]: [connected player] Evknzz (/10.80.2.96:57059) has disconnected

[04:30:03 INFO]: [connected player] Evknzz (/10.80.2.96:62475) has connected

[04:30:33 INFO]: [connected player] Evknzz (/10.80.2.96:62475) has disconnected

[04:30:46 INFO]: [connected player] Evknzz (/10.80.2.96:62478) has connected

[04:31:16 INFO]: [connected player] Evknzz (/10.80.2.96:62478) has disconnected

tcpdump: verbose output suppressed, use -v[v]... for full protocol decode

listening on wlp3s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes

^[[?2026;2$y^[[?2027;3$y^[[?2048;0$y^[[?61;4;6;7;14;21;22;23;24;28;32;42;52c

Log Proxy TRPL menunjukkan pola yang spesifik: klienmu (10.80.2.96) berhasil mengirim paket awal (has connected), tetapi koneksi terputus tepat 30 detik kemudian (has disconnected sesuai batas read-timeout bawaan Velocity) tanpa pernah memunculkan baris [server connection] Evknzz -> survival. Artinya, jabat tangan awal berhasil masuk, tetapi paket lanjutan (Login Success / data konfigurasi yang berukuran lebih besar) terbuang di tengah jaringan antar-VLAN Wi-Fi kampus (10.80.0.x ke 10.80.2.x) karena batas ukuran paket (MTU).

Terapkan Batas MTU & TCP MSS Clamping (1300 Byte) untuk Trafik Docker di wlp3s0
Mengubah MTU saja hanya mengecilkan paket keluar dari Ubuntu, sedangkan aturan TCPMSS pada rantai POSTROUTING memaksa server maupun klien Windows (10.80.2.96) menegosiasikan ukuran paket maksimal 1300 byte sejak jabat tangan awal sehingga tidak terpotong oleh terowongan Wi-Fi kampus:

Bash
sudo ip link set dev wlp3s0 mtu 1350
sudo iptables -t mangle -C POSTROUTING -o wlp3s0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1300 2>/dev/null || \
  sudo iptables -t mangle -A POSTROUTING -o wlp3s0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1300
Verifikasi: Jalankan ip link show wlp3s0 | grep mtu dan pastikan tertulis mtu 1350, lalu sudo iptables -t mangle -L POSTROUTING -v -n menampilkan aturan TCPMSS set 1300.

Pastikan TRPL Survival Merespons & Rute try di velocity.toml Benar
Jalankan pemeriksaan singkat berikut untuk memastikan container backend TRPL Survival tidak sedang tertahan dan daftar try di velocity.toml mengarah ke survival:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo grep -E 'survival|try' "$PROXY_VOL/velocity.toml"
sudo docker logs --tail 10 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
Verifikasi: velocity.toml menampilkan survival = "172.17.0.1:25555" dan try = ["survival"], serta log TRPL Survival tidak menampilkan pesan hang atau error.

Simpan Penyesuaian MTU Otomatis Khusus Jaringan Kampus (10.80.*)
Tambahkan penyesuaian MTU dan TCPMSS otomatis ke dalam /usr/local/bin/homelab-sync-ip.sh agar aktif secara otomatis hanya saat laptop tersambung ke Wi-Fi kampus (10.80.*) dan kembali ke standar 1500 saat di kost:

Bash
sudo tee -a /usr/local/bin/homelab-sync-ip.sh > /dev/null <<'EOF'

# Penyesuaian MTU otomatis untuk Wi-Fi kampus (10.80.x.x)
if [[ "$NEW_IP" == 10.80.* ]]; then
  ip link set dev wlp3s0 mtu 1350 || true
  iptables -t mangle -C POSTROUTING -o wlp3s0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1300 2>/dev/null || \
    iptables -t mangle -A POSTROUTING -o wlp3s0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1300
else
  ip link set dev wlp3s0 mtu 1500 || true
fi
EOF
Verifikasi: Jalankan tail -n 10 /usr/local/bin/homelab-sync-ip.sh dan pastikan blok kondisional 10.80.* sudah tersimpan di bagian akhir skrip.

Uji Masuk Kembali ke Server (10.80.0.73:25565)
Buka klien Minecraft di laptop utama (10.80.2.96) dan klik Join Server pada 10.80.0.73:25565.

Jika berhasil: Konsol Proxy TRPL langsung mencatat [server connection] Evknzz -> survival has connected dan karakter masuk ke dunia TRPL Survival.

Jika masih terputus tepat 30 detik setelah has connected: Firewall kampus menerapkan inspeksi paket (DPI) pada port standar game 25565 setelah jabat tangan awal; gunakan Hotspot HP atau kabel LAN langsung antar-laptop saat berada di kampus agar trafik game tidak melewati filter DPI router kampus.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 21 dari 151
FILE-INI          : part_021_dari_151.md
KATA-GLOBAL       : #80,426 s.d. #84,426 dari 650,101 kata
SHA256-ISI        : 2f471362d214
ID-KELUAR         : [BATAS-021]  --> cocokkan dengan ID-MASUK di awal part_022_dari_151.md
BERLANJUT-KE      : part_022_dari_151.md (dimulai di kata global #84,427)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... langsung antar-laptop saat berada di kampus agar trafik game tidak melewati filter DPI router kampus."
AWAL-BAGIAN-BARU  : "survival = "172.17.0.1:25555" # In what order we should try servers when a player logs ..."
=============================================================== -->
