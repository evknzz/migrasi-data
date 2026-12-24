<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 51 dari 151
FILE-INI          : part_051_dari_151.md
KATA-GLOBAL       : #201,208 s.d. #205,218 dari 650,101 kata (4,011 kata)
SHA256-ISI        : b09117b04dc1
ID-MASUK          : [BATAS-050]  <-- cocokkan dengan ID-KELUAR di akhir part_050_dari_151.md
TERSAMBUNG-DARI   : part_050_dari_151.md (berakhir di kata global #201,207)
AKHIR-BAGIAN-LALU : "... head -n 5 dan pastikan owner direktori home adalah evankece325:evankece325 serta owner skrip adalah root:root."
AWAL-BAGIAN-INI   : "Hapus Aturan UFW ALLOW IN Anywhere untuk Port Internal & SSH Publik Tutup eksposur publik ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Hapus Aturan UFW ALLOW IN Anywhere untuk Port Internal & SSH Publik
Tutup eksposur publik untuk port admin dan SSH karena subnet LAN dan Tailscale sudah diizinkan secara spesifik:

Bash
for port in 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp 22/tcp; do
  sudo ufw delete allow "$port"
done
Verifikasi: Jalankan sudo ufw status numbered dan pastikan tidak ada lagi aturan ALLOW IN Anywhere pada daftar port tersebut.

Rapikan Unit wings.service dan Reset session-c1.scope
Perbarui path legacy /var/run/ pada service Pterodactyl Wings dan bersihkan status gagal pada sesi login lama:

Bash
sudo sed -i 's|/var/run/wings/daemon.pid|/run/wings/daemon.pid|g' /etc/systemd/system/wings.service
sudo systemctl daemon-reload
sudo systemctl reset-failed session-c1.scope
Verifikasi: Jalankan systemctl --failed dan pastikan output menampilkan 0 loaded units listed.

Setelah langkah di atas selesai, dua hal krusial berikutnya yang perlu diamankan adalah memastikan skrip homelab-perm-guard.py tidak menimpa ulang kepemilikan file tadi, serta membatasi binding port Docker (81, 8080, 8081, 8090) ke 127.0.0.1 atau IP Tailscale agar tidak melewati aturan UFW.

evankece325@evknz:~$ ls -ld /home/evankece325 && ls -l /usr/local/bin/homelab-* | head -n 5

drwxr-xr-x 8 evankece325 evankece325 4096 Dec 13 08:31 /home/evankece325

-rwxr-xr-x 1 root root 632 Dec 10 17:14 /usr/local/bin/homelab-apply-guardrails.sh

-rwxr-xr-x 1 root root 1487 Dec 10 10:59 /usr/local/bin/homelab-apply-hardening.sh

-rwxr-xr-x 1 root root 2459 Dec 11 12:16 /usr/local/bin/homelab-backup-config.sh

-rwxr-xr-x 1 root root 13267 Dec 10 12:19 /usr/local/bin/homelab-battery-guard.py

-rwxr-xr-x 1 root root 5342 Dec 10 17:20 /usr/local/bin/homelab-cf-sync.py

evankece325@evknz:~$

Kepemilikan /home/evankece325 (evankece325:evankece325) dan seluruh skrip otomasi di /usr/local/bin/homelab-* (root:root, izin 755) sudah kembali aman.

Lanjutkan ke sisa eksekusi perbaikan UFW, systemd, serta pengecekan skrip guard agar perubahan ownership barusan tidak tertimpa otomatis oleh timer sistem:

Tutup Port Publik di UFW dan Rapikan Unit Systemd
Hapus aturan ALLOW IN Anywhere untuk port admin dan SSH publik (karena subnet LAN dan Tailscale sudah diizinkan), lalu perbarui path PID wings.service serta bersihkan status gagal session-c1.scope:

Bash
for port in 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp 22/tcp; do
  sudo ufw delete allow "$port"
done

sudo sed -i 's|/var/run/wings/daemon.pid|/run/wings/daemon.pid|g' /etc/systemd/system/wings.service
sudo systemctl daemon-reload
sudo systemctl reset-failed session-c1.scope
Verifikasi: Jalankan sudo ufw status numbered && systemctl --failed dan pastikan port-port tersebut tidak lagi berstatus ALLOW IN Anywhere serta unit gagal berjumlah 0 loaded units listed.

Periksa Aturan Ownership di homelab-apply-hardening.sh dan homelab-perm-guard.py
Cek isi kedua skrip tersebut untuk memastikan tidak ada perintah chown lama yang akan mengembalikan /home/evankece325 ke root atau /usr/local/bin/homelab-* ke evankece325 saat timer berjalan:

Bash
cat /usr/local/bin/homelab-apply-hardening.sh
echo "--- PERM GUARD ---"
grep -nE 'chown|chmod|evankece325|/usr/local/bin' /usr/local/bin/homelab-perm-guard.py
Verifikasi: Terminal menampilkan baris konfigurasi izin file dan direktori dari kedua skrip tanpa pesan No such file or directory.

Audit Binding Port Container Docker
Periksa interface jaringan yang dipakai oleh container Docker saat ini sebelum mengunci port internal (81, 8080, 8081, 8090, 8443) ke 127.0.0.1 atau IP Tailscale agar tidak melewati aturan UFW:

Bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
Verifikasi: Terminal menampilkan daftar seluruh container aktif beserta alamat IP host (0.0.0.0 atau 127.0.0.1) yang terikat pada masing-masing port.

Silakan tempelkan output dari perintah di atas jika ada baris aturan di homelab-perm-guard.py atau docker-compose.yml yang perlu langsung kita patch.

evankece325@evknz:~$ cat /usr/local/bin/homelab-apply-hardening.sh

echo "--- PERM GUARD ---"

grep -nE 'chown|chmod|evankece325|/usr/local/bin' /usr/local/bin/homelab-perm-guard.py

#!/usr/bin/env bash

set -euo pipefail



NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"



# 1. Tambahkan parameter stabilitas kernel (tanpa mengganggu sesi jaringan aktif)

cat <<'SYSCTL' > /etc/sysctl.d/99-homelab-opt.conf

vm.swappiness=40

vm.page-cluster=0

vm.vfs_cache_pressure=50

vm.dirty_background_ratio=5

vm.dirty_ratio=15

net.core.default_qdisc=fq

net.ipv4.tcp_congestion_control=bbr

net.core.rmem_max=4194304

net.core.wmem_max=4194304

kernel.panic=10

kernel.panic_on_oops=1

fs.inotify.max_user_watches=524288

fs.file-max=2097152

SYSCTL

sysctl --system >/dev/null



# 2. Pasang kebijakan Restart Backoff bertingkat pada unit layanan inti

SERVICES=("docker" "wings" "tailscaled" "avahi-daemon" "ssh" "homelab-battery-guard")

APPLIED=()



for svc in "${SERVICES[@]}"; do

if systemctl list-unit-files "${svc}.service" >/dev/null 2>&1; then

mkdir -p "/etc/systemd/system/${svc}.service.d"

cat <<'DROPIN' > "/etc/systemd/system/${svc}.service.d/restart-backoff.conf"

[Unit]

StartLimitIntervalSec=300

StartLimitBurst=6



[Service]

Restart=always

RestartSec=8s

TimeoutStopSec=30s

DROPIN

APPLIED+=("$svc")

fi

done



systemctl daemon-reload



if [[ -x "$NOTIFY_BIN" ]]; then

"$NOTIFY_BIN" "🛡️ Systemd Backoff & Kernel Hardening Aktif" \

"• **Waktu Eksekusi:** Jam Sepi ($(date '+%H:%M WIB'))\n• **Layanan Terlindungi:** \`${APPLIED[*]}\`\n• **Kebijakan:** Auto-restart jeda 8s (maks 6x/5 mnt) + kernel panic auto-recovery (10s)." \

"3849720" || true

fi

--- PERM GUARD ---

10:NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

33: os.lchown(p, uid, gid)

55: fallback = "/home/evankece325/homelab/nextcloud/data"

73: os.chmod("/var/lib/homelab", 0o755)

75: os.chmod("/etc/homelab", 0o750)

79: os.chmod(fp, 0o640)

93: os.chmod(REPORT_FILE + ".tmp", 0o644)

Kedua skrip tersebut aman dan tidak akan menimpa perbaikan kepemilikan (ownership) yang baru saja Anda jalankan. homelab-apply-hardening.sh hanya mengatur parameter kernel sysctl dan kebijakan restart backoff systemd, sedangkan homelab-perm-guard.py hanya mengelola izin pada direktori nextcloud/data, /var/lib/homelab, dan /etc/homelab. Ketidaksesuaian ownership sebelumnya terjadi karena perintah sudo mv mempertahankan pemilik asal file (evankece325) saat skrip dipindahkan ke /usr/local/bin/.

Dengan skrip guard yang sudah terkonfirmasi aman, lanjutkan tiga langkah terakhir berikut untuk menutup celah firewall, merapikan unit systemd, dan memeriksa binding port Docker:

Hapus Aturan Publik UFW untuk Port Admin & SSH
Jalankan perintah berikut untuk menghapus aturan ALLOW IN Anywhere pada port internal dan SSH publik (akses dari subnet LAN dan Tailscale Anda tetap aman karena sudah diizinkan secara spesifik):

Bash
for port in 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp 22/tcp; do
  sudo ufw delete allow "$port"
done
sudo ufw status numbered
Verifikasi: Pastikan daftar aturan UFW yang tampil tidak lagi memuat ALLOW IN Anywhere untuk port 22, 81, 8080, 8081, 8090, maupun 8443.

Perbarui Path PID wings.service dan Bersihkan Unit Gagal
Ganti path legacy /var/run/ pada konfigurasi service Pterodactyl Wings ke /run/ dan reset status gagal pada sesi login lama:

Bash
sudo sed -i 's|/var/run/wings/daemon.pid|/run/wings/daemon.pid|g' /etc/systemd/system/wings.service
sudo systemctl daemon-reload
sudo systemctl reset-failed session-c1.scope
systemctl --failed
Verifikasi: Output systemctl --failed harus menampilkan 0 loaded units listed.

Periksa Binding Port Aktif pada Seluruh Container Docker
Docker membuat aturan NAT iptables sendiri yang melewati chain INPUT UFW jika port dipublikasikan pada 0.0.0.0. Periksa alamat IP host yang saat ini dipakai setiap container:

Bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
Verifikasi: Terminal menampilkan daftar seluruh container beserta kolom PORTS; catat container yang masih menggunakan 0.0.0.0:81, 0.0.0.0:8080, 0.0.0.0:8081, atau 0.0.0.0:8090 agar dapat dikunci ke 127.0.0.1 atau IP Tailscale pada file docker-compose.yml masing-masing.

evankece325@evknz:~$ for port in 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp 22/tcp; do

sudo ufw delete allow "$port"

done



sudo sed -i 's|/var/run/wings/daemon.pid|/run/wings/daemon.pid|g' /etc/systemd/system/wings.service

sudo systemctl daemon-reload

sudo systemctl reset-failed session-c1.scope

Rule deleted

Rule deleted (v6)

Rule deleted

Rule deleted (v6)

Rule deleted

Rule deleted (v6)

Rule deleted

Rule deleted (v6)

Rule deleted

Rule deleted (v6)

Rule deleted

Rule deleted (v6)

evankece325@evknz:~$ sudo ufw status numbered && systemctl --failed

Status: active



To Action From

-- ------ ----

[ 1] Anywhere ALLOW IN 192.168.0.0/16 # Whitelist-LAN

[ 2] Anywhere ALLOW IN 100.64.0.0/10 # Whitelist-Tailscale

[ 3] OpenSSH ALLOW IN Anywhere

[ 4] 80/tcp ALLOW IN Anywhere

[ 5] 443/tcp ALLOW IN Anywhere

[ 6] 2022/tcp ALLOW IN Anywhere

[ 7] 25565/tcp ALLOW IN Anywhere

[ 8] 25565/udp ALLOW IN Anywhere

[ 9] 19132/tcp ALLOW IN Anywhere

[10] 19132/udp ALLOW IN Anywhere

[11] 25555/udp ALLOW IN Anywhere

[12] 25555/tcp ALLOW IN 172.16.0.0/12

[13] 25575/tcp ALLOW IN 172.16.0.0/12

[14] 5353/udp ALLOW IN Anywhere

[15] Anywhere on tailscale0 ALLOW IN Anywhere

[16] OpenSSH (v6) ALLOW IN Anywhere (v6)

[17] 80/tcp (v6) ALLOW IN Anywhere (v6)

[18] 443/tcp (v6) ALLOW IN Anywhere (v6)

[19] 2022/tcp (v6) ALLOW IN Anywhere (v6)

[20] 25565/tcp (v6) ALLOW IN Anywhere (v6)

[21] 25565/udp (v6) ALLOW IN Anywhere (v6)

[22] 19132/tcp (v6) ALLOW IN Anywhere (v6)

[23] 19132/udp (v6) ALLOW IN Anywhere (v6)

[24] 25555/udp (v6) ALLOW IN Anywhere (v6)

[25] 5353/udp (v6) ALLOW IN Anywhere (v6)

[26] Anywhere (v6) on tailscale0 ALLOW IN Anywhere (v6)



UNIT LOAD ACTIVE SUB DESCRIPTION



0 loaded units listed.

Status systemctl --failed sudah bersih (0 loaded units listed), dan port 81, 8080, 8081, 8090, serta 8443 berhasil dihapus dari UFW. Namun, pada output ufw status numbered masih tersisa aturan profil OpenSSH di nomor [3] dan [16] yang membuka port 22 ke Anywhere.

Lanjutkan tiga langkah berikut untuk menutup sisa aturan SSH publik dan mengaudit binding port Docker serta Wings:

Hapus Profil OpenSSH dari UFW
Karena subnet LAN ([1] 192.168.0.0/16) dan Tailscale ([2] 100.64.0.0/10) sudah diizinkan untuk semua port, hapus profil OpenSSH agar port 22 tidak lagi terbuka ke publik:

Bash
sudo ufw delete allow OpenSSH
sudo ufw status numbered
Verifikasi: Pastikan baris OpenSSH ALLOW IN Anywhere dan OpenSSH (v6) sudah hilang dari daftar, sementara aturan Whitelist-LAN dan Whitelist-Tailscale tetap berada di urutan teratas.

Periksa Binding Port Container Docker
Meskipun port 81, 8080, 8081, dan 8090 sudah dihapus dari UFW, Docker membuat aturan NAT iptables sendiri yang melewati aturan INPUT UFW jika container dipublikasikan pada 0.0.0.0. Cek daftar port container saat ini:

Bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
Verifikasi: Terminal menampilkan tabel nama container dan port yang dipakai; catat seluruh container yang masih menggunakan 0.0.0.0 pada port admin/web internal agar bisa dikunci ke 127.0.0.1 atau IP Tailscale (100.77.122.17).

Periksa Konfigurasi Port API Pterodactyl Wings
Karena wings.service berjalan langsung di host (bukan di dalam container), periksa interface dan port API yang digunakan Wings di /etc/pterodactyl/config.yml:

Bash
sudo grep -E 'api:|ssl:' -A 4 /etc/pterodactyl/config.yml
Verifikasi: Output menampilkan nilai host dan port API Wings sehingga dapat dipastikan apakah interface-nya sudah dibatasi atau masih mendengarkan di 0.0.0.0.

Silakan tempelkan output docker ps dan konfigurasi api: Wings tersebut agar bisa langsung kita sesuaikan binding-nya.

evankece325@evknz:~$ sudo ufw delete allow OpenSSH

sudo ufw status numbered

[sudo: authenticate] Password:

Rule deleted

Rule deleted (v6)

Status: active



To Action From

-- ------ ----

[ 1] Anywhere ALLOW IN 192.168.0.0/16 # Whitelist-LAN

[ 2] Anywhere ALLOW IN 100.64.0.0/10 # Whitelist-Tailscale

[ 3] 80/tcp ALLOW IN Anywhere

[ 4] 443/tcp ALLOW IN Anywhere

[ 5] 2022/tcp ALLOW IN Anywhere

[ 6] 25565/tcp ALLOW IN Anywhere

[ 7] 25565/udp ALLOW IN Anywhere

[ 8] 19132/tcp ALLOW IN Anywhere

[ 9] 19132/udp ALLOW IN Anywhere

[10] 25555/udp ALLOW IN Anywhere

[11] 25555/tcp ALLOW IN 172.16.0.0/12

[12] 25575/tcp ALLOW IN 172.16.0.0/12

[13] 5353/udp ALLOW IN Anywhere

[14] Anywhere on tailscale0 ALLOW IN Anywhere

[15] 80/tcp (v6) ALLOW IN Anywhere (v6)

[16] 443/tcp (v6) ALLOW IN Anywhere (v6)

[17] 2022/tcp (v6) ALLOW IN Anywhere (v6)

[18] 25565/tcp (v6) ALLOW IN Anywhere (v6)

[19] 25565/udp (v6) ALLOW IN Anywhere (v6)

[20] 19132/tcp (v6) ALLOW IN Anywhere (v6)

[21] 19132/udp (v6) ALLOW IN Anywhere (v6)

[22] 25555/udp (v6) ALLOW IN Anywhere (v6)

[23] 5353/udp (v6) ALLOW IN Anywhere (v6)

[24] Anywhere (v6) on tailscale0 ALLOW IN Anywhere (v6)

Aturan OpenSSH publik sudah terhapus dan konfigurasi firewall UFW Anda kini bersih—akses SSH hanya diizinkan dari subnet LAN (192.168.0.0/16) dan Tailscale (100.64.0.0/10), sementara port layanan publik (80, 443, 2022, dan port Minecraft) tetap terbuka sesuai kebutuhan.

Karena Docker membuat aturan NAT iptables sendiri yang melewati penyaringan INPUT UFW saat port dipublikasikan pada 0.0.0.0, lanjutkan pemeriksaan binding jaringan pada container Docker dan daemon Wings:

Periksa Port Binding Container Docker dan Socket Aktif
Jalankan perintah berikut untuk melihat apakah container internal (NPM 81, Panel 8080, Nextcloud 8081, dan Status 8090) masih mendengarkan di 0.0.0.0:

Bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
sudo ss -tulpn | grep -E ':(81|8080|8081|8090|8443)\b'
Verifikasi: Terminal menampilkan tabel container beserta alamat IP host (0.0.0.0 atau 127.0.0.1) pada kolom PORTS dan daftar proses docker-proxy atau wings yang sedang listen.

Periksa Konfigurasi Listener API Pterodactyl Wings
Karena wings.service berjalan langsung di sistem host (di luar Docker), periksa konfigurasi interface dan port API di /etc/pterodactyl/config.yml:

Bash
sudo grep -E 'api:|ssl:' -A 4 /etc/pterodactyl/config.yml
Verifikasi: Output menampilkan parameter host, port, dan status ssl yang digunakan oleh Wings.

Tempelkan hasil kedua perintah tersebut agar kita dapat langsung mengunci mapping port docker-compose.yml dan Wings ke 127.0.0.1 atau IP Tailscale (100.77.122.17) tanpa memutus jalur reverse proxy NPM maupun Cloudflare Tunnel.

evankece325@evknz:~$ docker ps --format "table {{.Names}}\t{{.Ports}}"

sudo ss -tulpn | grep -E ':(81|8080|8081|8090|8443)\b'

NAMES PORTS

status-monitor 0.0.0.0:8090->8000/tcp, [::]:8090->8000/tcp

f32b74ed-cbe2-49fc-8e19-d5f192bb846e 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 0.0.0.0:25555->25555/tcp, 0.0.0.0:25555->25555/udp

ptero-panel 443/tcp, 9000/tcp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

quick-tunnel

nc-app 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp

nc-db 3306/tcp

nc-redis 6379/tcp

ptero-redis 6379/tcp

ptero-db 3306/tcp

npm 0.0.0.0:80-81->80-81/tcp, [::]:80-81->80-81/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp

tcp LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:* users:(("docker-proxy",pid=8088,fd=8))

tcp LISTEN 0 4096 0.0.0.0:8081 0.0.0.0:* users:(("docker-proxy",pid=8713,fd=8))

tcp LISTEN 0 4096 0.0.0.0:8090 0.0.0.0:* users:(("docker-proxy",pid=375368,fd=8))

tcp LISTEN 0 4096 0.0.0.0:81 0.0.0.0:* users:(("docker-proxy",pid=7196,fd=8))

tcp LISTEN 0 4096 [::]:8080 [::]:* users:(("docker-proxy",pid=8095,fd=8))

tcp LISTEN 0 4096 [::]:8081 [::]:* users:(("docker-proxy",pid=8721,fd=8))

tcp LISTEN 0 4096 [::]:8090 [::]:* users:(("docker-proxy",pid=375375,fd=8))

tcp LISTEN 0 4096 [::]:81 [::]:* users:(("docker-proxy",pid=7202,fd=8))

tcp LISTEN 0 4096 *:8443 *:* users:(("wings",pid=372711,fd=10))

evankece325@evknz:~$

Keempat layanan web internal (npm pada port 81, ptero-panel pada 8080, nc-app pada 8081, dan status-monitor pada 8090) masih mendengarkan di 0.0.0.0 dan [::] melalui docker-proxy yang melewati aturan INPUT UFW, sementara wings mendengarkan di *:8443.

Periksa Konfigurasi docker-compose.yml dan Listener API wings
Cek seluruh berkas docker-compose*.yml di direktori homelab serta bagian api: pada konfigurasi Pterodactyl Wings untuk memastikan jalur komunikasi antara Nginx Proxy Manager (NPM) dan container backend tidak terputus saat port dikunci:

Bash
find /home/evankece325/homelab -maxdepth 3 -name "docker-compose*.yml" -exec head -n 45 {} +
sudo grep -E 'api:|ssl:' -A 5 /etc/pterodactyl/config.yml
Verifikasi: Terminal menampilkan blok ports: dan networks: dari masing-masing layanan (npm, pterodactyl, nextcloud, status-monitor) beserta parameter host, port, dan ssl milik wings.

Kunci Binding Port Container Internal di docker-compose.yml
Setelah melihat berkas compose pada langkah 1, ubah format publikasi port pada masing-masing docker-compose.yml lalu terapkan ulang dengan docker compose up -d:

Dashboard Admin NPM (81): Ubah '81:81' menjadi '127.0.0.1:81:81' (atau '100.77.122.17:81:81' jika ingin mengakses admin NPM langsung via Tailscale tanpa SSH port-forwarding). Biarkan '80:80' dan '443:443' tetap terbuka.

Backend (8080, 8081, 8090): Jika NPM meneruskan trafik menggunakan nama container di jaringan Docker yang sama (misalnya http://ptero-panel:80), ubah port host menjadi '127.0.0.1:8080:80', '127.0.0.1:8081:80', dan '127.0.0.1:8090:8000'. Jika NPM dikonfigurasi mengarah ke IP gateway bridge Docker (172.17.0.1), gunakan '172.17.0.1:8080:80' agar NPM tetap dapat menjangkaunya tanpa mengekspos port ke LAN/WAN.

Verifikasi: Jalankan sudo ss -tulpn | grep -E ':(81|8080|8081|8090)\b' dan pastikan kolom Local Address:Port hanya menampilkan 127.0.0.1 (atau IP Tailscale/bridge), bukan 0.0.0.0 maupun [::].

Sesuaikan Port 8443 pada Pterodactyl Wings

Jika wings memakai SSL langsung (enabled: true pada hasil grep langkah 1): Browser klien membutuhkan koneksi WebSocket langsung ke port 8443 saat membuka console server di Panel. Biarkan api.host tetap 0.0.0.0 dan buka kembali port tersebut di firewall dengan sudo ufw allow 8443/tcp.

Jika wings berada di balik NPM atau Cloudflare Tunnel (ssl.enabled: false): Ubah host: 0.0.0.0 menjadi host: 127.0.0.1 pada bagian api: di /etc/pterodactyl/config.yml, lalu jalankan sudo systemctl restart wings.

Verifikasi: Buka halaman admin Panel Pterodactyl, pastikan status Node berwarna hijau (online), dan pastikan halaman console server terhubung tanpa galat koneksi WebSocket.

evankece325@evknz:~$ find /home/evankece325/homelab -maxdepth 3 -name "docker-compose*.yml" -exec head -n 45 {} +

sudo grep -E 'api:|ssl:' -A 5 /etc/pterodactyl/config.yml

find: ‘/home/evankece325/homelab/nextcloud/data’: Permission denied

==> /home/evankece325/homelab/npm/docker-compose.yml <==

services:

npm:

image: jc21/nginx-proxy-manager:latest

container_name: npm

restart: unless-stopped

ports:

80:80
81:81
443:443
volumes:

./data:/data
./letsencrypt:/etc/letsencrypt
healthcheck:

test:

CMD-SHELL
curl -fsS http://127.0.0.1:81/api/ || exit 1
interval: 60s

timeout: 10s

retries: 3

start_period: 30s

networks:

proxy_net:

external: true



==> /home/evankece325/homelab/status-page/docker-compose.yml <==

services:

status-monitor:

build: .

container_name: status-monitor

restart: unless-stopped

env_file:

.env
ports:

8090:8000
extra_hosts:

host.docker.internal:host-gateway
volumes:

/var/run/docker.sock:/var/run/docker.sock
/var/lib/homelab:/var/lib/homelab
/var/log:/host/var/log:ro
/sys/class/power_supply:/host/sys/class/power_supply:ro
/sys/class/thermal:/host/sys/class/thermal:ro
/etc/homelab:/etc/homelab
networks:

default
pterodactyl_nw
healthcheck:

test:

CMD-SHELL
python3 -c 'import urllib.request; urllib.request.urlopen("http://127.0.0.1:8000/",
timeout=4)' || exit 1

interval: 45s

timeout: 10s

retries: 3

start_period: 20s

networks:

pterodactyl_nw:

external: true



==> /home/evankece325/homelab/pterodactyl/docker-compose.yml <==

services:

database:

image: mariadb:10.11

container_name: ptero-db

restart: unless-stopped

command: --default-authentication-plugin=mysql_native_password

volumes:

./data/database:/var/lib/mysql
environment:

MYSQL_DATABASE: panel

MYSQL_USER: pterodactyl

MYSQL_PASSWORD: "evankece123"

MYSQL_ROOT_PASSWORD: "evankece123"



cache:

image: redis:7-alpine

container_name: ptero-redis

restart: unless-stopped



panel:

image: ghcr.io/pterodactyl/panel:latest

container_name: ptero-panel

restart: unless-stopped

depends_on:

database
cache
ports:

"8080:80"
volumes:

./data/var:/app/var
./data/nginx:/etc/nginx/http.d
./data/logs:/app/storage/logs
./data/certs:/etc/letsencrypt
./my.cnf:/etc/my.cnf.d/disable-ssl.cnf
environment:

APP_URL: "http://evknz.local:8080"

APP_TIMEZONE: "Asia/Jakarta"

APP_SERVICE_AUTHOR: "evkunzhelp@gmail.com"

TRUSTED_PROXIES: "*"

DB_HOST: database

DB_PORT: 3306

DB_DATABASE: panel

DB_USERNAME: pterodactyl

DB_PASSWORD: "evankece123"

CACHE_DRIVER: redis



==> /home/evankece325/homelab/nextcloud/docker-compose.yml <==

services:

nextcloud-db:

image: mariadb:10.11

container_name: nc-db

restart: unless-stopped

command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW

volumes:

./db:/var/lib/mysql
environment:

MYSQL_ROOT_PASSWORD: "evankece123"

MYSQL_DATABASE: nextcloud

MYSQL_USER: nextcloud

MYSQL_PASSWORD: "evankece123"



nextcloud-redis:

image: redis:7-alpine

container_name: nc-redis

restart: unless-stopped



nextcloud:

image: nextcloud:stable

container_name: nc-app

restart: unless-stopped

depends_on:

nextcloud-db
nextcloud-redis
ports:

"8081:80"
volumes:

./html:/var/www/html
./data:/var/www/html/data
environment:

MYSQL_HOST: nextcloud-db

MYSQL_DATABASE: nextcloud

MYSQL_USER: nextcloud

MYSQL_PASSWORD: "evankece123"

REDIS_HOST: nextcloud-redis

NEXTCLOUD_TRUSTED_DOMAINS: "10.80.0.75.*.*"

networks:

default
proxy_net
networks:

proxy_net:

external: true

api:

host: 0.0.0.0

port: 8443

ssl:

enabled: false

cert: /etc/letsencrypt/live/192.168.1.105/fullchain.pem

key: /etc/letsencrypt/live/192.168.1.105/privkey.pem

disable_remote_download: false

remote_download_allowlist: []

evankece325@evknz:~$

Dari konfigurasi tersebut, ada dua detail arsitektur yang perlu diperhatikan sebelum mengubah port agar layanan tidak terputus:

Pterodactyl Wings (8443) sudah terlindungi UFW: Karena wings berjalan sebagai layanan native di sistem host (bukan container Docker) dengan ssl.enabled: false, lalu lintas ke port 8443 sudah disaring oleh UFW. Jangan ubah api.host menjadi 127.0.0.1, karena container ptero-panel di dalam Docker membutuhkan akses ke IP host (172.17.0.1 atau IP LAN/Tailscale) untuk berkomunikasi dengan Wings.

Empat container Docker masih terbuka di 0.0.0.0: Port 81 (npm), 8080 (ptero-panel dengan APP_URL: "[http://evknz.local:8080](http://evknz.local:8080)"), 8081 (nc-app), dan 8090 (status-monitor) masih mendengarkan di seluruh interface jaringan dan melewati UFW.

Lakukan langkah berikut untuk mengunci port Docker ke jaringan internal tanpa memutus jalur reverse proxy maupun akses lokal:

Periksa IP Interface Internal & Target Upstream NPM
Pastikan IP LAN, Tailscale, dan bridge Docker yang aktif saat ini serta cek alamat tujuan (proxy_pass) yang dipakai oleh konfigurasi Nginx Proxy Manager agar tidak putus saat port 0.0.0.0 ditutup:

Bash
ip -4 -br addr show
grep -rn "proxy_pass" /home/evankece325/homelab/npm/data/nginx/proxy_host/ 2>/dev/null || true
Verifikasi: Catat alamat IPv4 pada interface LAN (misalnya 192.168.1.105), tailscale0 (100.77.122.17), dan docker0 (172.17.0.1), serta periksa apakah proxy_pass NPM mengarah ke IP host atau nama container.

Kunci Binding Port di Masing-Masing docker-compose.yml
Pilih salah satu pendekatan berikut sesuai cara Anda mengakses layanan tersebut, lalu terapkan perubahan dengan menjalankan docker compose up -d di dalam tiap direktori (npm, pterodactyl, nextcloud, dan status-page):

Opsi A — Akses Lokal via LAN (evknz.local:8080) & Tailscale Tetap Aktif (Direkomendasikan):
Ganti mapping port menjadi spesifik ke IP 127.0.0.1, IP LAN aktual, dan IP Tailscale (100.77.122.17) agar APP_URL: "[http://evknz.local:8080](http://evknz.local:8080)" tetap bisa dibuka dari jaringan lokal tanpa terekspos ke publik:

YAML
# Contoh pada /home/evankece325/homelab/pterodactyl/docker-compose.yml (sesuaikan IP LAN Anda)
ports:
  - "127.0.0.1:8080:80"
  - "192.168.1.105:8080:80"
  - "100.77.122.17:8080:80"
Terapkan pola IP yang sama untuk port 81:81 di npm/docker-compose.yml (biarkan 80:80 dan 443:443 tetap 0.0.0.0), port 8081:80 di nextcloud/docker-compose.yml, dan port 8090:8000 di status-page/docker-compose.yml.

Opsi B — Kunci Penuh ke 127.0.0.1 (Jika 100% Akses Lewat Cloudflare Tunnel / NPM):
Jika Anda tidak lagi membuka [http://evknz.local:8080](http://evknz.local:8080) secara langsung dan seluruh proxy_pass NPM memakai nama container di dalam network Docker (proxy_net), ubah mapping port menjadi 127.0.0.1:81:81, 127.0.0.1:8080:80, 127.0.0.1:8081:80, dan 127.0.0.1:8090:8000 (akses admin lokal dilakukan lewat SSH port-forwarding).

Verifikasi: Setelah menjalankan docker compose up -d di keempat folder, jalankan sudo ss -tulpn | grep -E ':(81|8080|8081|8090)\b' dan pastikan tidak ada lagi baris 0.0.0.0 maupun [::] pada keempat port tersebut.

Izinkan Subnet Docker ke Port 8443 Wings di UFW
Biarkan api.host: 0.0.0.0 pada /etc/pterodactyl/config.yml, lalu pastikan UFW mengizinkan subnet container Docker (172.16.0.0/12) menghubungi port 8443 milik Wings di host agar komunikasi Panel ke Node tetap lancar:

Bash
sudo ufw allow from 172.16.0.0/12 to any port 8443 proto tcp
Verifikasi: Jalankan sudo ufw status | grep 8443 untuk memastikan hanya subnet internal (172.16.0.0/12, LAN, dan Tailscale) yang diizinkan mengakses port 8443, lalu periksa halaman Nodes di dashboard Pterodactyl dan pastikan indikator status node tetap berwarna hijau.

evankece325@evknz:~$ ip -4 -br addr show

grep -rn "proxy_pass" /home/evankece325/homelab/npm/data/nginx/proxy_host/ 2>/dev/null || true

lo UNKNOWN 127.0.0.1/8

wlp3s0 UP 192.168.1.3/24 metric 600

tailscale0 UNKNOWN 100.77.122.17/32

pterodactyl0 UP 172.25.0.1/16

br-dd7967963f1c UP 172.20.0.1/16

br-ec381b8728d3 UP 172.21.0.1/16

docker0 UP 172.17.0.1/16

br-2b24161908aa UP 172.19.0.1/16

br-2c2b5deeca44 UP 172.18.0.1/16

br-caa7a5039f3e UP 172.22.0.1/16

evankece325@evknz:~$

Hasil pemeriksaan menunjukkan dua hal penting:

NPM belum memiliki proxy_host aktif: Output grep kosong menandakan trafik layanan web internal belum diteruskan lewat proxy host NPM, sehingga membatasi binding port Docker tidak akan memutus aturan reverse proxy apa pun.

IP Wi-Fi (wlp3s0) bersifat dinamis: Interface wlp3s0 saat ini memakai 192.168.1.3 (berbeda dari 192.168.1.105 pada konfigurasi lama Wings). Jangan mengikat port Docker ke IP LAN jika IP Wi-Fi tidak di-reserve statis di router, karena perubahan IP DHCP saat reboot akan membuat container gagal start. Mengikat port ke 127.0.0.1 dan IP Tailscale 100.77.122.17 adalah opsi paling aman agar layanan tetap dapat diakses dari perangkat Anda melalui Tailscale maupun localhost tanpa terekspos ke 0.0.0.0.

Backup dan Kunci Binding Port pada Keempat docker-compose.yml
Jalankan perintah berikut untuk mencadangkan berkas docker-compose.yml, mengubah binding port 81, 8080, 8081, dan 8090 agar hanya mendengarkan di 127.0.0.1 dan 100.77.122.17 (sambil membiarkan port publik 80 dan 443 NPM tetap terbuka), lalu menerapkan ulang seluruh container:

Bash
python3 - <<'PY'
import re, shutil
from pathlib import Path

targets = {
    "/home/evankece325/homelab/npm/docker-compose.yml": "81:81",
    "/home/evankece325/homelab/pterodactyl/docker-compose.yml": "8080:80",
    "/home/evankece325/homelab/nextcloud/docker-compose.yml": "8081:80",
    "/home/evankece325/homelab/status-page/docker-compose.yml": "8090:8000",
}

for path_str, mapping in targets.items():
    p = Path(path_str)
    shutil.copy2(p, f"{path_str}.bak")
    text = p.read_text()
    pattern = rf'^(\s*-\s*)["\']?{re.escape(mapping)}["\']?\s*$'
    replacement = rf'\g<1>"127.0.0.1:{mapping}"\n\g<1>"100.77.122.17:{mapping}"'
    new_text, count = re.subn(pattern, replacement, text, flags=re.MULTILINE)
    assert count == 1, f"Gagal mencocokkan {mapping} di {path_str}"
    p.write_text(new_text)
    print(f"Updated: {path_str}")
PY

for dir in npm pterodactyl nextcloud status-page; do
  docker compose -f "/home/evankece325/homelab/${dir}/docker-compose.yml" up -d
done
(Catatan: Jika Anda tetap ingin membuka [http://evknz.local:8080](http://evknz.local:8080) langsung dari Wi-Fi lokal dan IP 192.168.1.3 sudah di-reserve di router, tambahkan baris - "192.168.1.3:8080:80" di bawah blok ports: Pterodactyl lalu jalankan ulang docker compose up -d.)

Verifikasi: Jalankan sudo ss -tulpn | grep -E ':(81|8080|8081|8090)\b' dan pastikan seluruh port tersebut hanya tampil pada 127.0.0.1 dan 100.77.122.17, tanpa satu pun baris 0.0.0.0 maupun [::].

Izinkan Subnet Docker Mengakses Port 8443 Pterodactyl Wings
Karena wings berjalan sebagai service native di host dengan api.host: 0.0.0.0, tambahkan aturan UFW khusus agar container ptero-panel dari subnet internal Docker (172.16.0.0/12) tetap dapat terhubung ke daemon Wings di port 8443:

Bash
sudo ufw allow from 172.16.0.0/12 to any port 8443 proto tcp
Verifikasi: Jalankan sudo ufw status | grep 8443 untuk memastikan aturan 8443/tcp ALLOW IN 172.16.0.0/12 aktif, lalu buka [http://100.77.122.17:8080](http://100.77.122.17:8080) dan pastikan status Node di menu Nodes Pterodactyl tetap berwarna hijau.

Jika saat mengakses Nextcloud melalui [http://100.77.122.17:8081](http://100.77.122.17:8081) muncul peringatan Access through untrusted domain, tambahkan '100.77.122.17' ke dalam array trusted_domains di /home/evankece325/homelab/nextcloud/html/config/config.php.

evankece325@evknz:~$ python3 - <<'PY'

import re, shutil

from pathlib import Path



targets = {

"/home/evankece325/homelab/npm/docker-compose.yml": "81:81",

"/home/evankece325/homelab/pterodactyl/docker-compose.yml": "8080:80",

"/home/evankece325/homelab/nextcloud/docker-compose.yml": "8081:80",

"/home/evankece325/homelab/status-page/docker-compose.yml": "8090:8000",

}



for path_str, mapping in targets.items():

p = Path(path_str)

shutil.copy2(p, f"{path_str}.bak")

text = p.read_text()

pattern = rf'^(\s*-\s*)["\']?{re.escape(mapping)}["\']?\s*$'

replacement = rf'\g<1>"127.0.0.1:{mapping}"\n\g<1>"100.77.122.17:{mapping}"'

new_text, count = re.subn(pattern, replacement, text, flags=re.MULTILINE)

assert count == 1, f"Gagal mencocokkan {mapping} di {path_str}"

p.write_text(new_text)

print(f"Updated: {path_str}")

PY



for dir in npm pterodactyl nextcloud status-page; do

docker compose -f "/home/evankece325/homelab/${dir}/docker-compose.yml" up -d

done

Traceback (most recent call last):

File "<stdin>", line 18, in <module>

AssertionError: Gagal mencocokkan 81:81 di /home/evankece325/homelab/npm/docker-compose.yml

[+] up 1/1

✔ Container npm Removed 0.4s

[+] up 3/3

✔ Container ptero-db Running 0.0s

✔ Container ptero-redis Running 0.0s

✔ Container ptero-panel Running 0.0s

[+] up 3/3

✔ Container nc-db Running 0.0s

✔ Container nc-redis Running 0.0s

✔ Container nc-app Running 0.0s

[+] up 1/1

✔ Container status-monitor Running 0.0s

evankece325@evknz:~$

Skrip Python berhenti pada berkas pertama (/home/evankece325/homelab/npm/docker-compose.yml) karena baris port 81:81 tidak cocok dengan pola regex (umumnya akibat karakter akhir baris Windows CRLF atau komentar sebaris), sehingga keempat berkas docker-compose.yml belum berubah sama sekali. Selain itu, perintah docker compose up -d menghapus container npm tanpa menjalankannya kembali, sehingga container npm saat ini dalam kondisi mati.

Lakukan langkah berikut untuk memulihkan container npm dan mengunci binding port keempat layanan ke 127.0.0.1 serta IP Tailscale (100.77.122.17):

Periksa Format Baris npm/docker-compose.yml dan Status Container npm
Jalankan perintah berikut untuk melihat karakter tersembunyi (^M / $) pada berkas compose NPM serta memastikan tidak ada container npm lama yang tertinggal:

Bash
cat -A /home/evankece325/homelab/npm/docker-compose.yml
docker ps -a --filter "name=npm"
Verifikasi: Terminal menampilkan isi lengkap npm/docker-compose.yml beserta posisi baris port 81:81 dan daftar container bernama npm (kosong jika sudah terhapus bersih).

Perbarui Keempat docker-compose.yml dan Jalankan Ulang Seluruh Container
Gunakan pemrosesan per baris (splitlines()) agar tahan terhadap format CRLF maupun komentar sebaris, lalu jalankan ulang keempat stack Docker:

Bash
python3 - <<'PY'
import re, shutil
from pathlib import Path

targets = {
    "/home/evankece325/homelab/npm/docker-compose.yml": "81:81",
    "/home/evankece325/homelab/pterodactyl/docker-compose.yml": "8080:80",
    "/home/evankece325/homelab/nextcloud/docker-compose.yml": "8081:80",
    "/home/evankece325/homelab/status-page/docker-compose.yml": "8090:8000",
}

for path_str, mapping in targets.items():
    p = Path(path_str)
    bak = Path(f"{path_str}.bak")
    if not bak.exists():
        shutil.copy2(p, bak)
    lines = p.read_text().splitlines()
    new_lines = []
    replaced = 0
    pattern = re.compile(rf'^(\s*-\s*)["\']?(?:0\.0\.0\.0:)?{re.escape(mapping)}["\']?(\s*(?:#.*)?)$')
    for line in lines:
        m = pattern.match(line)
        if m:
            prefix, suffix = m.group(1), m.group(2)
            new_lines.append(f'{prefix}"127.0.0.1:{mapping}"{suffix}')
            new_lines.append(f'{prefix}"100.77.122.17:{mapping}"')
            replaced += 1
        else:
            new_lines.append(line)
    assert replaced == 1, f"Gagal mencocokkan {mapping} di {path_str} (cocok: {replaced})"
    p.write_text("\n".join(new_lines) + "\n")
    print(f"Updated: {path_str}")
PY

for dir in npm pterodactyl nextcloud status-page; do
  docker compose -f "/home/evankece325/homelab/${dir}/docker-compose.yml" up -d
done
Verifikasi: Output menampilkan Updated: untuk keempat file diikuti Container npm Started serta Recreated untuk ptero-panel, nc-app, dan status-monitor.

Validasi Socket Aktif dan Buka Akses Internal Wings (8443) untuk Docker
Pastikan keempat port admin tidak lagi mendengarkan pada 0.0.0.0 maupun [::], lalu izinkan subnet internal Docker (172.16.0.0/12) menghubungi daemon Wings di port 8443:

Bash
sudo ufw allow from 172.16.0.0/12 to any port 8443 proto tcp
sudo ss -tulpn | grep -E ':(81|8080|8081|8090)\b'
Verifikasi: Seluruh baris port 81, 8080, 8081, dan 8090 pada ss -tulpn hanya terikat pada 127.0.0.1 dan 100.77.122.17, dan container npm kembali berstatus Up pada docker ps.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 51 dari 151
FILE-INI          : part_051_dari_151.md
KATA-GLOBAL       : #201,208 s.d. #205,218 dari 650,101 kata
SHA256-ISI        : b09117b04dc1
ID-KELUAR         : [BATAS-051]  --> cocokkan dengan ID-MASUK di awal part_052_dari_151.md
BERLANJUT-KE      : part_052_dari_151.md (dimulai di kata global #205,219)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... hanya terikat pada 127.0.0.1 dan 100.77.122.17, dan container npm kembali berstatus Up pada docker ps."
AWAL-BAGIAN-BARU  : "Jika baris 81:81 pada langkah 1 ternyata memakai format lain (misalnya rentang port 80-81:80-81), tempelkan ..."
=============================================================== -->
