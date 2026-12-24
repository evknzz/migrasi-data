<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 54 dari 151
FILE-INI          : part_054_dari_151.md
KATA-GLOBAL       : #213,229 s.d. #217,233 dari 650,101 kata (4,005 kata)
SHA256-ISI        : 99491adba3eb
ID-MASUK          : [BATAS-053]  <-- cocokkan dengan ID-KELUAR di akhir part_053_dari_151.md
TERSAMBUNG-DARI   : part_053_dari_151.md (berakhir di kata global #213,228)
AKHIR-BAGIAN-LALU : "... berikut untuk melihat cara kerja ketiga skrip tersebut sekaligus memastikan status Node di database Pterodactyl:"
AWAL-BAGIAN-INI   : "Periksa Isi homelab-sync-ip.sh, homelab-ip-watchdog.service, dan homelab-wifi-guard.sh Jalankan perintah berikut untuk mengecek bagaimana skrip mendeteksi IP ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Periksa Isi homelab-sync-ip.sh, homelab-ip-watchdog.service, dan homelab-wifi-guard.sh
Jalankan perintah berikut untuk mengecek bagaimana skrip mendeteksi IP aktif (apakah mengikuti rute default LAN/Wi-Fi atau masih terpaku pada wlp3s0) serta pengaturan apa saja yang otomatis diubahnya:

Bash
cat /usr/local/bin/homelab-sync-ip.sh
echo "--- WIFI GUARD ---"
cat /usr/local/bin/homelab-wifi-guard.sh
echo "--- IP WATCHDOG UNIT ---"
systemctl cat homelab-ip-watchdog.service
Verifikasi: Terminal menampilkan kode lengkap homelab-sync-ip.sh, homelab-wifi-guard.sh, dan konfigurasi service homelab-ip-watchdog.

Periksa Konfigurasi Node yang Aktif di Database Pterodactyl
Cek nilai fqdn dan scheme yang tersimpan di tabel nodes saat ini untuk memastikan alamat mana yang sedang dicek oleh Panel/browser:

Bash
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
Verifikasi: Terminal menampilkan baris konfigurasi Node Pterodactyl Anda beserta kolom fqdn dan scheme.

Alur Penyelarasan yang Akan Diterapkan Setelah Output Terbaca

Penyelarasan Failover LAN → Wi-Fi: Jika homelab-sync-ip.sh masih mengambil IP secara spesifik dari wlp3s0, kita akan mengubahnya agar membaca antarmuka dan IP dari rute default aktif (ip route get 1.1.1.1) sehingga otomatis mengikuti prioritas metric (enp2s0 saat kabel terhubung, dan langsung berpindah ke wlp3s0 saat kabel LAN terputus). Selain itu, homelab-wifi-guard.sh akan disesuaikan agar tidak melakukan reset radio Wi-Fi ketika enp2s0 sedang aktif menangani lalu lintas utama.

Perbaikan Node Merah: Setelah melihat fqdn aktual pada tabel nodes (apakah ditimpa oleh homelab-sync-ip.sh ke IP LAN 192.168.1.8 sementara port 8080 hanya terikat pada 100.77.122.17, atau karena perbedaan http/https), kita akan menyelaraskan aturan binding port dan skrip sinkronisasi IP agar indikator Node langsung berubah menjadi hijau.

Silakan tempelkan output dari kedua perintah di atas agar kita bisa langsung menyesuaikan skripnya.

evankece325@evknz:~$ cat /usr/local/bin/homelab-sync-ip.sh

echo "--- WIFI GUARD ---"

cat /usr/local/bin/homelab-wifi-guard.sh

echo "--- IP WATCHDOG UNIT ---"

systemctl cat homelab-ip-watchdog.service

#!/usr/bin/env bash

set -uo pipefail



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



# Sinkronisasi jam NTP cepat setelah pindah jaringan Wi-Fi

if command -v chronyc >/dev/null 2>&1; then

chronyc -a 'burst 4/4' >/dev/null 2>&1 || true

sleep 1

chronyc -a makestep >/dev/null 2>&1 || true

fi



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



# Throttle tugas jaringan berat maksimal sekali per 5 menit (300 detik)

_NOW_TS=$(date +%s)

_LAST_NET_TS=$(cat /var/run/homelab-net-hooks.ts 2>/dev/null || echo 0)

if (( _NOW_TS - _LAST_NET_TS >= 300 )); then

echo "$_NOW_TS" > /var/run/homelab-net-hooks.ts

/usr/local/bin/homelab-cf-sync.py >/dev/null 2>&1 || true

/usr/local/bin/homelab-ddos-guard.sh >/dev/null 2>&1 || true

/usr/local/bin/homelab-smart-backup.sh --retry-only >/dev/null 2>&1 || true

fi

exit 0

--- WIFI GUARD ---

#!/usr/bin/env bash

set -euo pipefail



LOG_FILE="/var/log/homelab-watchdog.log"

FAIL_FILE="/var/lib/homelab/failures/wifi.count"

mkdir -p /var/lib/homelab/failures



log() {

echo "[$(date '+%Y-%m-%d %H:%M:%S')] [WIFI] $*" | tee -a "$LOG_FILE"

}



WIFI_IFACE=$(iw dev 2>/dev/null | awk '$1=="Interface"{print $2; exit}')

WIFI_IFACE="${WIFI_IFACE:-wlp3s0}"



# Pastikan power_save selalu OFF setiap siklus

iw dev "$WIFI_IFACE" set power_save off >/dev/null 2>&1 || true



GW_IP=$(ip -4 route show default dev "$WIFI_IFACE" 2>/dev/null | awk '/default/ {print $3; exit}')

if [[ -z "${GW_IP:-}" ]]; then

GW_IP=$(ip -4 route show default 2>/dev/null | awk '/default/ {print $3; exit}')

fi



if [[ -n "${GW_IP:-}" ]] && ping -c 2 -W 2 "$GW_IP" >/dev/null 2>&1; then

if [[ -f "$FAIL_FILE" ]]; then

rm -f "$FAIL_FILE"

log "Koneksi Wi-Fi ($WIFI_IFACE -> $GW_IP) kembali normal."

/usr/local/bin/homelab-sync-ip.sh --force >/dev/null 2>&1 || true

fi

exit 0

fi



COUNT=0

[[ -f "$FAIL_FILE" ]] && COUNT=$(cat "$FAIL_FILE")

COUNT=$((COUNT + 1))

echo "$COUNT" > "$FAIL_FILE"

log "Gateway Wi-Fi tidak merespons (percobaan pemulihan ke-$COUNT pada $WIFI_IFACE)..."



if command -v nmcli >/dev/null 2>&1; then

if [[ "$COUNT" -le 2 ]]; then

nmcli device connect "$WIFI_IFACE" >/dev/null 2>&1 || true

else

nmcli radio wifi off >/dev/null 2>&1 || true

sleep 3

nmcli radio wifi on >/dev/null 2>&1 || true

sleep 4

nmcli device connect "$WIFI_IFACE" >/dev/null 2>&1 || true

fi

else

ip link set "$WIFI_IFACE" down >/dev/null 2>&1 || true

sleep 2

ip link set "$WIFI_IFACE" up >/dev/null 2>&1 || true

wpa_cli -i "$WIFI_IFACE" reconfigure >/dev/null 2>&1 || true

systemctl restart systemd-networkd >/dev/null 2>&1 || true

fi



sleep 3

/usr/local/bin/homelab-sync-ip.sh --force >/dev/null 2>&1 || true

--- IP WATCHDOG UNIT ---

# /etc/systemd/system/homelab-ip-watchdog.service

[Unit]

Description=Sinkronisasi IP Homelab (Async & Watchdog)

After=network-online.target docker.service



[Service]

Type=oneshot

ExecStartPre=/bin/sleep 2

ExecStart=/usr/bin/flock -n -E 0 /var/lock/homelab-master.lock /usr/local/bin/homelab-sync-ip.sh

evankece325@evknz:~$

Deteksi perpindahan jalur di homelab-sync-ip.sh sudah otomatis mengikuti prioritas route metric (ip -4 route get 1.1.1.1), sehingga saat kabel LAN (enp2s0, metric 100) terputus, sistem langsung beralih ke Wi-Fi (wlp3s0, metric 600) dan menyinkronkan IP baru.

Namun, isi kedua skrip tersebut mengungkap tiga hal yang perlu segera diselaraskan:

Penyebab Node Pterodactyl Masih Merah: Baris 75 pada homelab-sync-ip.sh memanggil /usr/local/bin/sync-ptero-node.sh. Saat IP aktif berpindah ke 192.168.1.8, skrip tersebut kemungkinan menimpa kolom fqdn Node di database Panel dengan IP LAN (padahal akses Panel/browser memakai IP Tailscale 100.77.122.17 atau HTTPS).

Aturan UFW Terbuka Kembali Otomatis: Baris 46 pada homelab-sync-ip.sh menjalankan ufw allow untuk 22/tcp, 81/tcp, 8080/tcp, 8081/tcp, dan 8090/tcp setiap kali IP berubah—membuka kembali aturan UFW yang baru saja Anda hapus.

Potensi Gangguan systemd-networkd dari homelab-wifi-guard.sh: Jika Wi-Fi standby gagal terhubung ke AP saat kabel LAN sedang normal, skrip ini dapat mengeksekusi systemctl restart systemd-networkd yang ikut memutus koneksi LAN sesaat.

Lakukan langkah berikut untuk memeriksa sync-ptero-node.sh sekaligus menyelaraskan kedua skrip otomasi tersebut:

Periksa Isi /usr/local/bin/sync-ptero-node.sh dan Database Node Pterodactyl
Lihat bagaimana sync-ptero-node.sh mengatur alamat Node serta cek nilai fqdn dan scheme yang tersimpan saat ini di database Panel:

Bash
cat /usr/local/bin/sync-ptero-node.sh
echo "--- DB NODES ---"
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
Verifikasi: Terminal menampilkan isi lengkap skrip sync-ptero-node.sh beserta baris konfigurasi Node dari tabel nodes.

Hapus Port Admin dari Loop UFW di homelab-sync-ip.sh dan Bersihkan UFW
Cadangkan skrip ke /root/, hapus 22/tcp, 81/tcp, 8080/tcp, 8081/tcp, dan 8090/tcp dari daftar ufw allow otomatis di homelab-sync-ip.sh (sambil tetap mempertahankan 80, 443, 2022, 8443, dan port Minecraft), lalu hapus aturan UFW yang sempat terbuka kembali saat LAN aktif:

Bash
sudo mkdir -p /root/homelab-scripts-backup
sudo cp /usr/local/bin/homelab-sync-ip.sh /usr/local/bin/homelab-wifi-guard.sh /root/homelab-scripts-backup/

sudo sed -i 's|for rule in "22/tcp" "80/tcp" "443/tcp" "81/tcp" "2022/tcp" "25565/tcp" "19132/tcp" "19132/udp" "8080/tcp" "8081/tcp" "8443/tcp" "8090/tcp" "5353/udp"; do|for rule in "80/tcp" "443/tcp" "2022/tcp" "25565/tcp" "19132/tcp" "19132/udp" "8443/tcp" "5353/udp"; do|' /usr/local/bin/homelab-sync-ip.sh

for port in 22/tcp 81/tcp 8080/tcp 8081/tcp 8090/tcp; do
  sudo ufw delete allow "$port" 2>/dev/null || true
done
Verifikasi: Jalankan grep 'for rule in' /usr/local/bin/homelab-sync-ip.sh && sudo ufw status | grep -E '22/tcp|81/tcp|8080|8081|8090' dan pastikan kelima port tersebut tidak lagi muncul di loop skrip maupun status UFW.

Sesuaikan homelab-wifi-guard.sh untuk Mode Failover LAN → Wi-Fi
Tambahkan pengecekan jalur LAN (enp2s0) pada homelab-wifi-guard.sh agar selama kabel LAN aktif dan gateway merespons, Wi-Fi hanya melakukan pemindaian pasif (wpa_cli scan) tanpa me-restart systemd-networkd, serta langsung mengambil alih pemulihan jika kabel LAN terputus:

Bash
sudo python3 - <<'PY'
from pathlib import Path

p = Path("/usr/local/bin/homelab-wifi-guard.sh")
text = p.read_text()
target = 'iw dev "$WIFI_IFACE" set power_save off >/dev/null 2>&1 || true\n'
hook = (
    target
    + '\nLAN_GW=$(ip -4 route show default dev enp2s0 2>/dev/null | awk \'/default/ {print $3; exit}\')\n'
    + 'if [[ -n "${LAN_GW:-}" ]] && ping -c 1 -W 2 "$LAN_GW" >/dev/null 2>&1; then\n'
    + '  rm -f "$FAIL_FILE"\n'
    + '  wpa_cli -i "$WIFI_IFACE" scan >/dev/null 2>&1 || true\n'
    + '  exit 0\n'
    + 'fi\n'
)
assert target in text, "Target baris tidak ditemukan"
p.write_text(text.replace(target, hook, 1))
PY
Verifikasi: Jalankan sudo /usr/local/bin/homelab-wifi-guard.sh && head -n 26 /usr/local/bin/homelab-wifi-guard.sh dan pastikan perintah selesai tanpa error serta blok pengecekan LAN_GW sudah terpasang.

Tempelkan output dari Langkah 1 (sync-ptero-node.sh dan tabel nodes) agar kita bisa langsung menyelaraskan konfigurasi Node Pterodactyl dan menghijaukan indikatornya.

evankece325@evknz:~$ cat /usr/local/bin/sync-ptero-node.sh

echo "--- DB NODES ---"

docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"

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

--- DB NODES ---

id name fqdn scheme daemonListen behind_proxy

1 Main Node 192.168.1.8 http 8443 0

evankece325@evknz:~$

Penyebab indikator Node tetap merah sudah jelas dari output tersebut: skrip sync-ptero-node.sh otomatis menimpa kolom fqdn Node di database menjadi IP LAN lokal (192.168.1.8) setiap kali jaringan berpindah, sedangkan browser Anda mengakses Panel melalui IP Tailscale ([http://100.77.122.17:8080](http://100.77.122.17:8080)) dan gagal menjangkau 192.168.1.8:8443. Selain itu, sync-ptero-node.sh dan homelab-sync-ip.sh masih membuka kembali port 8443, 22, 81, 8080, 8081, dan 8090 di UFW setiap kali IP berubah.

Arahkan sync-ptero-node.sh ke IP Tailscale (100.77.122.17) dan Kunci UFW 8443
Cadangkan skrip, lalu ubah sync-ptero-node.sh agar menggunakan TS_IP (100.77.122.17) sebagai fqdn Node (dan hanya memakai IP lokal jika Tailscale offline) serta membatasi port 8443 ke subnet Docker internal:

Bash
sudo mkdir -p /root/homelab-scripts-backup
sudo cp /usr/local/bin/sync-ptero-node.sh /usr/local/bin/homelab-sync-ip.sh /usr/local/bin/homelab-wifi-guard.sh /root/homelab-scripts-backup/

sudo python3 - <<'PY'
from pathlib import Path

p = Path("/usr/local/bin/sync-ptero-node.sh")
txt = p.read_text()

txt = txt.replace(
    'docker exec -e NEW_IP="$NEW_IP" "$PANEL_CID" php -r \'',
    'NODE_FQDN="${TS_IP:-$NEW_IP}"\n  docker exec -e NODE_FQDN="$NODE_FQDN" "$PANEL_CID" php -r \''
).replace(
    '$stmt->execute([getenv("NEW_IP")]);',
    '$stmt->execute([getenv("NODE_FQDN")]);'
).replace(
    'ufw allow "${WINGS_PORT}/tcp" >/dev/null 2>&1 || true',
    'ufw allow from 172.16.0.0/12 to any port "${WINGS_PORT}" proto tcp >/dev/null 2>&1 || true'
)

p.write_text(txt)
PY
Verifikasi: Jalankan grep -E 'NODE_FQDN|WINGS_PORT' /usr/local/bin/sync-ptero-node.sh dan pastikan fqdn memakai NODE_FQDN serta aturan UFW memakai from 172.16.0.0/12.

Selaraskan homelab-sync-ip.sh dan homelab-wifi-guard.sh untuk Failover LAN → Wi-Fi
Pastikan homelab-sync-ip.sh tidak lagi membuka port admin/SSH ke publik saat perpindahan jaringan terjadi, dan homelab-wifi-guard.sh tidak me-restart systemd-networkd selama kabel LAN (enp2s0) aktif:

Bash
sudo python3 - <<'PY'
from pathlib import Path

sync_p = Path("/usr/local/bin/homelab-sync-ip.sh")
sync_txt = sync_p.read_text().replace(
    'for rule in "22/tcp" "80/tcp" "443/tcp" "81/tcp" "2022/tcp" "25565/tcp" "19132/tcp" "19132/udp" "8080/tcp" "8081/tcp" "8443/tcp" "8090/tcp" "5353/udp"; do',
    'for rule in "80/tcp" "443/tcp" "2022/tcp" "25565/tcp" "19132/tcp" "19132/udp" "5353/udp"; do'
)
sync_p.write_text(sync_txt)

wifi_p = Path("/usr/local/bin/homelab-wifi-guard.sh")
wifi_txt = wifi_p.read_text()
marker = 'iw dev "$WIFI_IFACE" set power_save off >/dev/null 2>&1 || true\n'
if "LAN_GW=" not in wifi_txt and marker in wifi_txt:
    hook = (
        marker
        + '\nLAN_GW=$(ip -4 route show default dev enp2s0 2>/dev/null | awk \'/default/ {print $3; exit}\')\n'
        + 'if [[ -n "${LAN_GW:-}" ]] && ping -c 1 -W 2 "$LAN_GW" >/dev/null 2>&1; then\n'
        + '  rm -f "$FAIL_FILE"\n'
        + '  wpa_cli -i "$WIFI_IFACE" scan >/dev/null 2>&1 || true\n'
        + '  exit 0\n'
        + 'fi\n'
    )
    wifi_p.write_text(wifi_txt.replace(marker, hook, 1))
PY

for port in 22/tcp 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp; do
  sudo ufw delete allow "$port" 2>/dev/null || true
done
Verifikasi: Jalankan sudo ufw status | grep -E '22/tcp|81/tcp|8080|8081|8090|8443' dan pastikan tidak ada satu pun baris berstatus ALLOW IN Anywhere.

Jalankan Sinkronisasi Ulang dan Cek Status Hijau pada Node
Terapkan pembaruan ke database Pterodactyl serta konfigurasi Wings sekarang, lalu uji respons API Wings melalui IP Tailscale:

Bash
sudo /usr/local/bin/sync-ptero-node.sh
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen FROM nodes;"
curl -s -o /dev/null -w "HTTP %{http_code}\n" http://100.77.122.17:8443/api/system
Verifikasi: Kolom fqdn berubah menjadi 100.77.122.17 dan curl mengembalikan HTTP 401. Muat ulang halaman [http://100.77.122.17:8080/admin/nodes](http://100.77.122.17:8080/admin/nodes) (Ctrl+F5) di browser Anda (pastikan membukanya lewat [http://100.77.122.17:8080](http://100.77.122.17:8080), bukan domain https://, agar tidak terblokir kebijakan Mixed Content browser) dan pastikan ikon hati Node berubah menjadi hijau.

evankece325@evknz:~$ grep -E 'NODE_FQDN|WINGS_PORT' /usr/local/bin/sync-ptero-node.sh

NODE_FQDN="${TS_IP:-$NEW_IP}"

docker exec -e NODE_FQDN="$NODE_FQDN" "$PANEL_CID" php -r '

$stmt->execute([getenv("NODE_FQDN")]);

WINGS_PORT=$(NEW_IP="$NEW_IP" TS_IP="$TS_IP" python3 - <<'PY'

ufw allow from 172.16.0.0/12 to any port "${WINGS_PORT}" proto tcp >/dev/null 2>&1 || true

evankece325@evknz:~$

Perubahan pada sync-ptero-node.sh sudah terpasang dengan benar (NODE_FQDN kini memprioritaskan IP Tailscale dan UFW membatasi port 8443 ke subnet internal Docker).

Lanjutkan dua langkah terakhir berikut untuk menyelaraskan skrip failover jaringan serta memperbarui database Node Pterodactyl agar indikatornya berubah menjadi hijau:

Selaraskan homelab-sync-ip.sh dan homelab-wifi-guard.sh untuk Failover LAN → Wi-Fi
Hapus port admin/SSH dari loop otomatis ufw allow di homelab-sync-ip.sh, tambahkan pengecekan gateway LAN (enp2s0) pada homelab-wifi-guard.sh agar tidak me-restart systemd-networkd selama kabel LAN aktif, serta bersihkan sisa aturan UFW publik:

Bash
sudo python3 - <<'PY'
from pathlib import Path

sync_p = Path("/usr/local/bin/homelab-sync-ip.sh")
sync_txt = sync_p.read_text().replace(
    'for rule in "22/tcp" "80/tcp" "443/tcp" "81/tcp" "2022/tcp" "25565/tcp" "19132/tcp" "19132/udp" "8080/tcp" "8081/tcp" "8443/tcp" "8090/tcp" "5353/udp"; do',
    'for rule in "80/tcp" "443/tcp" "2022/tcp" "25565/tcp" "19132/tcp" "19132/udp" "5353/udp"; do'
)
sync_p.write_text(sync_txt)

wifi_p = Path("/usr/local/bin/homelab-wifi-guard.sh")
wifi_txt = wifi_p.read_text()
marker = 'iw dev "$WIFI_IFACE" set power_save off >/dev/null 2>&1 || true\n'
if "LAN_GW=" not in wifi_txt and marker in wifi_txt:
    hook = (
        marker
        + '\nLAN_GW=$(ip -4 route show default dev enp2s0 2>/dev/null | awk \'/default/ {print $3; exit}\')\n'
        + 'if [[ -n "${LAN_GW:-}" ]] && ping -c 1 -W 2 "$LAN_GW" >/dev/null 2>&1; then\n'
        + '  rm -f "$FAIL_FILE"\n'
        + '  wpa_cli -i "$WIFI_IFACE" scan >/dev/null 2>&1 || true\n'
        + '  exit 0\n'
        + 'fi\n'
    )
    wifi_p.write_text(wifi_txt.replace(marker, hook, 1))
PY

for port in 22/tcp 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp; do
  sudo ufw delete allow "$port" 2>/dev/null || true
done
Verifikasi: Jalankan sudo ufw status | grep -E '22/tcp|81/tcp|8080|8081|8090|8443' dan pastikan tidak ada lagi baris berstatus ALLOW IN Anywhere.

Jalankan sync-ptero-node.sh dan Periksa Status Hijau pada Panel
Eksekusi skrip sinkronisasi Node yang baru diperbarui agar fqdn pada database Pterodactyl berubah dari 192.168.1.8 menjadi 100.77.122.17 dan daemon Wings me-reload allowed_origins:

Bash
sudo /usr/local/bin/sync-ptero-node.sh
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen FROM nodes;"
curl -s -o /dev/null -w "HTTP %{http_code}\n" http://100.77.122.17:8443/api/system
Verifikasi: Kolom fqdn menampilkan 100.77.122.17, perintah curl mencetak HTTP 401, dan setelah Anda memuat ulang halaman [http://100.77.122.17:8080/admin/nodes](http://100.77.122.17:8080/admin/nodes) (Ctrl+F5) di browser (pastikan menggunakan http://, bukan https://), ikon hati Node berubah menjadi hijau.

evankece325@evknz:~$ sudo ufw status | grep -E '22/tcp|81/tcp|8080|8081|8090|8443'

2022/tcp LIMIT Anywhere # RateLimit-Wings-SFTP

8443/tcp ALLOW 172.16.0.0/12

22/tcp LIMIT Anywhere # RateLimit-SSH

2022/tcp (v6) LIMIT Anywhere (v6) # RateLimit-Wings-SFTP

22/tcp (v6) LIMIT Anywhere (v6) # RateLimit-SSH

evankece325@evknz:~$

Aturan UFW sudah bersih: port admin internal (81, 8080, 8081, 8090) tidak lagi terbuka ke publik, port 8443 dibatasi khusus untuk subnet internal Docker (172.16.0.0/12) bersama LAN dan Tailscale, sedangkan aturan 22/tcp LIMIT tetap aman berada di bawah Whitelist-LAN dan Whitelist-Tailscale.

Lanjutkan dua langkah terakhir berikut untuk menerapkan pembaruan skrip ke database Pterodactyl dan menghijaukan indikator Node:

Jalankan sync-ptero-node.sh dan Uji API Wings via Tailscale
Eksekusi skrip sinkronisasi Node agar fqdn pada database Panel berubah dari 192.168.1.8 menjadi 100.77.122.17 sekaligus me-restart wings dengan daftar allowed_origins terbaru:

Bash
sudo /usr/local/bin/sync-ptero-node.sh
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen FROM nodes;"
curl -s -o /dev/null -w "HTTP %{http_code}\n" http://100.77.122.17:8443/api/system
Verifikasi: Kolom fqdn pada tabel nodes menampilkan 100.77.122.17 dan perintah curl mencetak HTTP 401.

Muat Ulang Halaman Admin Nodes di Browser
Buka [http://100.77.122.17:8080/admin/nodes](http://100.77.122.17:8080/admin/nodes) di browser (pastikan menggunakan protokol http://, bukan https://, agar browser tidak memblokir koneksi ke daemon [http://100.77.122.17:8443](http://100.77.122.17:8443) sebagai Mixed Content) lalu tekan Ctrl+F5.
Verifikasi: Ikon hati di samping Main Node berubah dari merah menjadi hijau dan console server Minecraft di dalam Panel dapat terhubung normal.

masih saja merah, tolong baca semua setup server ubuntuku ini

Indikator hati node berwarna merah di Pterodactyl selalu berasal dari kegagalan permintaan HTTP/WebSocket langsung dari browser Anda ke endpoint {scheme}://{fqdn}:{daemonListen}/api/system milik Wings—umumnya karena skrip sync-ptero-node.sh belum dieksekusi untuk memperbarui database, browser membuka Panel lewat HTTPS (Cloudflare Tunnel) sementara Wings memakai HTTP (Mixed Content), atau URL browser belum terdaftar di allowed_origins milik Wings.

Lakukan tiga langkah berikut untuk mengecek sekaligus seluruh konfigurasi server Ubuntu Anda dan memastikan penyebab node merah langsung teridentifikasi:

Eksekusi sync-ptero-node.sh dan Periksa Konfigurasi Node + Wings
Pada perintah sebelumnya, sync-ptero-node.sh baru diedit dan belum dijalankan, sehingga kolom fqdn di database kemungkinan masih berisi 192.168.1.8. Jalankan skrip sinkronisasi sekarang lalu tampilkan isi tabel nodes dan blok konfigurasi Wings:

Bash
sudo /usr/local/bin/sync-ptero-node.sh
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
sudo grep -E 'uuid:|remote:|host:|port:|enabled:|allowed_origins:' -A 5 /etc/pterodactyl/config.yml
curl -i -s http://100.77.122.17:8443/api/system | head -n 5
Verifikasi: Pastikan fqdn pada tabel nodes sudah berubah menjadi 100.77.122.17 dan perintah curl mengembalikan status HTTP/1.1 401 Unauthorized (menandakan daemon Wings aktif dan dapat dijangkau).

Pastikan Browser Tidak Membuka Panel Lewat HTTPS Saat Wings Masih HTTP
Periksa bilah alamat (address bar) browser tempat Anda membuka Pterodactyl Panel:

Jika Anda membuka Panel melalui Cloudflare Tunnel (https://...): Browser modern otomatis memblokir koneksi ke [http://100.77.122.17:8443](http://100.77.122.17:8443) dengan galat Mixed Content karena halaman induk memakai HTTPS sedangkan Wings memakai HTTP. Untuk akses admin harian, buka Panel secara langsung melalui [http://100.77.122.17:8080](http://100.77.122.17:8080) dari perangkat yang terhubung ke Tailscale.

Jika ingin tetap mengakses Panel lewat domain HTTPS: Wings juga harus diekspos lewat HTTPS (misalnya melalui subdomain Cloudflare Tunnel terpisah atau reverse proxy SSL ke port 8443), lalu ubah pengaturan Node di Panel menjadi Use SSL Connection dan Behind Proxy.
Verifikasi: Buka [http://100.77.122.17:8080/admin/nodes](http://100.77.122.17:8080/admin/nodes), tekan F12 lalu pilih tab Network, dan muat ulang halaman (Ctrl+F5); pastikan permintaan ke api/system mengembalikan kode status 200 dan ikon hati berubah menjadi hijau.

Tampilkan Audit Lengkap Setup Server Ubuntu (homelab-doctor & Jaringan)
Jalankan satu blok perintah berikut untuk membaca ringkasan seluruh kondisi server Anda—mencakup diagnosa homelab-doctor, rute jaringan LAN/Wi-Fi, firewall UFW dan DOCKER-USER, container Docker, serta konfigurasi Cloudflare Tunnel—tanpa memindai folder nextcloud/html/3rdparty agar output tidak terpotong:

Bash
sudo /usr/local/bin/homelab-doctor 2>/dev/null || true
echo "=== JARINGAN & RUTE ==="
ip -4 -br addr show && ip route show default
echo "=== FIREWALL UFW & DOCKER-USER ==="
sudo ufw status numbered
sudo iptables -L DOCKER-USER -n -v 2>/dev/null || true
echo "=== DOCKER & TUNNEL ==="
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker logs --tail 15 quick-tunnel 2>&1 || true
echo "=== LOG WINGS TERBARU ==="
sudo journalctl -u wings -n 15 --no-pager
Verifikasi: Seluruh bagian output mulai dari diagnosa homelab-doctor hingga log wings tercetak utuh di terminal tanpa terpotong.

Jika setelah langkah 1 dan 2 indikator node masih merah, tempelkan hasil output dari Langkah 1 dan Langkah 3 di atas agar kita bisa melihat tepat di titik mana permintaan browser ke Wings tertahan.

evankece325@evknz:~$ sudo /usr/local/bin/sync-ptero-node.sh

docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"

sudo grep -E 'uuid:|remote:|host:|port:|enabled:|allowed_origins:' -A 5 /etc/pterodactyl/config.yml

curl -i -s http://100.77.122.17:8443/api/system | head -n 5

id name fqdn scheme daemonListen behind_proxy

1 Main Node 100.77.122.17 http 8443 0

uuid: 04dedb4d-527d-452e-afeb-382db0aa2f07

token_id: 07puufo7sMJqZLbo

token: E8qbdSKuuiX3jgsOiAwdsAXeytomkSluKLuBL7tPkuqBtUfui0V28Y4mJcjnP4L8

api:

host: 0.0.0.0

port: 8443

ssl:

enabled: false

cert: /etc/letsencrypt/live/192.168.1.105/fullchain.pem

key: /etc/letsencrypt/live/192.168.1.105/privkey.pem

disable_remote_download: false

remote_download_allowlist: []

upload_limit: 100

--

enabled: false

container_uid: 0

container_gid: 0

uid: 999

gid: 982

passwd:

enabled: false

directory: /run/wings/etc

machine_id:

enabled: true

directory: /run/wings/machine-id

disk_check_interval: 150

activity_send_interval: 60

activity_send_count: 100

check_permissions_on_boot: true

--

bind_port: 2022

read_only: false

max_connections_per_user: 0

max_authenticating_connections_per_ip: 0

crash_detection:

enabled: true

detect_clean_exit_as_crash: true

timeout: 60

backups:

write_limit: 0

compression_level: best_speed

--

enabled: true

percent: 100

cpu_shares: 0

overhead:

override: false

default_multiplier: 1.05

--

enabled: true

lines: 2000

line_reset_interval: 100

remote: http://127.0.0.1:8080

remote_query:

timeout: 30

boot_servers_per_page: 50

allowed_mounts: []

allowed_origins:

http://192.168.1.8:8080
http://evknz.local:8080
http://100.77.122.17:8080
http://127.0.0.1:8080
allow_cors_private_network: false

evankece325@evknz:~$

Penyebab utama yang terlihat langsung dari konfigurasi /etc/pterodactyl/config.yml adalah allow_cors_private_network: false. Browser berbasis Chromium (Chrome, Edge, Brave) menerapkan kebijakan Private Network Access (PNA) pada rentang IP Tailscale (100.64.0.0/10) dan LAN, sehingga memblokir permintaan pengecekan status ke [http://100.77.122.17:8443/api/system](http://100.77.122.17:8443/api/system) apabila Wings tidak menyertakan header Access-Control-Allow-Private-Network: true. Selain itu, perintah curl sebelumnya berjalan sepersekian detik setelah systemctl restart wings selesai dipanggil sehingga belum sempat menerima respons dari port 8443.

Aktifkan allow_cors_private_network: true pada Konfigurasi Wings
Ubah pengaturan CORS jaringan privat di /etc/pterodactyl/config.yml, restart layanan wings, lalu tunggu 2 detik sebelum menguji respons endpoint /api/system melalui IP Tailscale:

Bash
sudo sed -i 's/^allow_cors_private_network:.*/allow_cors_private_network: true/' /etc/pterodactyl/config.yml
sudo systemctl restart wings
sleep 2
curl -i -s http://100.77.122.17:8443/api/system | head -n 10
Verifikasi: Output menampilkan HTTP/1.1 401 Unauthorized beserta header Access-Control-Allow-Private-Network: true.

Buka Panel Menggunakan Protokol http:// di Browser
Pastikan perangkat klien Anda terhubung ke Tailscale, lalu buka [http://100.77.122.17:8080/admin/nodes](http://100.77.122.17:8080/admin/nodes) (gunakan http://, bukan domain https:// Cloudflare Tunnel, karena browser memblokir koneksi dari halaman HTTPS ke daemon Wings HTTP sebagai Mixed Content) dan tekan Ctrl+F5.
Verifikasi: Ikon hati di sebelah Main Node berubah menjadi hijau. Jika masih merah, tekan F12 di browser lalu periksa pesan error merah pada tab Console atau Network.

Baca Ringkasan Setup Lengkap Server Ubuntu (Opsional / Jika Masih Merah)
Untuk meninjau seluruh status server Ubuntu Anda secara utuh—mencakup laporan homelab-doctor, rute LAN/Wi-Fi failover, aturan firewall UFW, container Docker, Cloudflare Tunnel, dan log Wings—jalankan perintah berikut:

Bash
sudo /usr/local/bin/homelab-doctor 2>/dev/null || true
echo "=== JARINGAN & RUTE ==="
ip -4 -br addr show && ip route show default
echo "=== FIREWALL UFW ==="
sudo ufw status numbered
echo "=== CONTAINER & CLOUDFLARE TUNNEL ==="
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker logs --tail 15 quick-tunnel 2>&1 || true
echo "=== LOG WINGS TERBARU ==="
sudo journalctl -u wings -n 15 --no-pager
Verifikasi: Seluruh blok diagnostik tercetak lengkap di terminal tanpa terpotong; tempelkan hasilnya jika indikator node masih merah agar penyebab spesifik di sisi browser atau tunnel bisa langsung ditangani.

evankece325@evknz:~$ sudo /usr/local/bin/homelab-doctor 2>/dev/null || true

echo "=== JARINGAN & RUTE ==="

ip -4 -br addr show && ip route show default

echo "=== FIREWALL UFW ==="

sudo ufw status numbered

echo "=== CONTAINER & CLOUDFLARE TUNNEL ==="

docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

docker logs --tail 15 quick-tunnel 2>&1 || true

echo "=== LOG WINGS TERBARU ==="

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 54 dari 151
FILE-INI          : part_054_dari_151.md
KATA-GLOBAL       : #213,229 s.d. #217,233 dari 650,101 kata
SHA256-ISI        : 99491adba3eb
ID-KELUAR         : [BATAS-054]  --> cocokkan dengan ID-MASUK di awal part_055_dari_151.md
BERLANJUT-KE      : part_055_dari_151.md (dimulai di kata global #217,234)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... {{.Names}}\t{{.Status}}\t{{.Ports}}" docker logs --tail 15 quick-tunnel 2>&1 || true echo "=== LOG WINGS TERBARU ===""
AWAL-BAGIAN-BARU  : "sudo journalctl -u wings -n 15 --no-pager ╔══════════════════════════════════════════════════════════════════════╗ ║ 🩺 HOMELAB DOCTOR — DIAGNOSTIK TERPADU ..."
=============================================================== -->
