<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 55 dari 151
FILE-INI          : part_055_dari_151.md
KATA-GLOBAL       : #217,234 s.d. #221,306 dari 650,101 kata (4,073 kata)
SHA256-ISI        : 5c076046a495
ID-MASUK          : [BATAS-054]  <-- cocokkan dengan ID-KELUAR di akhir part_054_dari_151.md
TERSAMBUNG-DARI   : part_054_dari_151.md (berakhir di kata global #217,233)
AKHIR-BAGIAN-LALU : "... {{.Names}}\t{{.Status}}\t{{.Ports}}" docker logs --tail 15 quick-tunnel 2>&1 || true echo "=== LOG WINGS TERBARU ===""
AWAL-BAGIAN-INI   : "sudo journalctl -u wings -n 15 --no-pager ╔══════════════════════════════════════════════════════════════════════╗ ║ 🩺 HOMELAB DOCTOR — DIAGNOSTIK TERPADU ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
sudo journalctl -u wings -n 15 --no-pager



╔══════════════════════════════════════════════════════════════════════╗

║ 🩺 HOMELAB DOCTOR — DIAGNOSTIK TERPADU (#1 s/d #48) ║

╚══════════════════════════════════════════════════════════════════════╝

Waktu: 2026-12-13 17:44:44 WIB | Host: evknz | Uptime: 0d 11h 43m



[1] HOST, DAYA, TERMAL & PENYIMPANAN

Suhu CPU / Load : 27.8°C | Load Avg: 0.20, 0.26, 0.40
Daya & Baterai : 100% (Full) | AC: Tersambung
RAM & ZRAM : Terpakai 22.4% (Sisa 14954 MB) | Profil: balanced | ZRAM: 0.0x
HDD 500GB (`/`) : Terpakai 7.7% (Tersisa 271.6 GB) | SMART: PASSED | iowait: 0.3%


[2] JARINGAN, TAILSCALE VPN & CLOUDFLARE TUNNEL

Wi-Fi (`wlp3s0`) : SSID `Alitha 2` | Sinyal -68 dBm (60%) | Watchdog: online
Latensi & Jitter : Ping 28.1 ms | Jitter 1.03 ms | Loss 0.0%
IP & Tunnel : LAN `192.168.1.3` | Tailscale `100.77.122.17` | Publik `182.9.1.68`
Quick Tunnel URL : https://shield-pulse-policies-handhelds.trycloudflare.com | SSL Certs: 0 aktif (0 <14h)


[3] LAYANAN SYSTEMD, DOCKER & RESOURCE GUARDRAILS

Unit Otomasi : 36/61 unit homelab-* aktif
Container Docker : 11 terdaftar (11 running)
Memori JVM Paper : Xmx `1536 MB` → Cgroup Limit `2112 MB` (Aligned)
Kernel FD & Zombie: FD Open 3280 (0.16%) | Proses Zombie: 0


[4] MINECRAFT (`TRPL Survival`), KEAMANAN & PEMULIHAN BENCANA

Status Minecraft : AKTIF (Awake) | World: 614.16 MB (Korupsi: 0)
Plugin Minecraft : 21 dipindai (10 update tersedia)
Audit Keamanan : Skor 85/100 | Fail2ban + UFW + Anti-DDoS Aktif
Kesiapan DR Drill : Skor 100/100 | SQLite Backup Valid: 4 DB


[5] KESIMPULAN DIAGNOSTIK

✅ SELURUH 48 SISTEM HOMELAB DALAM KONDISI SEHAT & OPTIMAL.



=== JARINGAN & RUTE ===

lo UNKNOWN 127.0.0.1/8

enp2s0 UP 192.168.1.8/24 metric 100

wlp3s0 UP 192.168.1.3/24 metric 600

tailscale0 UNKNOWN 100.77.122.17/32

pterodactyl0 UP 172.25.0.1/16

br-dd7967963f1c UP 172.20.0.1/16

br-ec381b8728d3 UP 172.21.0.1/16

docker0 UP 172.17.0.1/16

br-2b24161908aa UP 172.19.0.1/16

br-2c2b5deeca44 UP 172.18.0.1/16

br-caa7a5039f3e UP 172.22.0.1/16

default via 192.168.1.1 dev enp2s0 proto dhcp src 192.168.1.8 metric 100

default via 192.168.1.1 dev wlp3s0 proto dhcp src 192.168.1.3 metric 600

=== FIREWALL UFW ===

Status: active



To Action From

-- ------ ----

[ 1] Anywhere ALLOW IN 192.168.0.0/16 # Whitelist-LAN

[ 2] Anywhere ALLOW IN 100.64.0.0/10 # Whitelist-Tailscale

[ 3] 80/tcp ALLOW IN Anywhere

[ 4] 443/tcp ALLOW IN Anywhere

[ 5] 2022/tcp LIMIT IN Anywhere # RateLimit-Wings-SFTP

[ 6] 25565/tcp ALLOW IN Anywhere

[ 7] 25565/udp ALLOW IN Anywhere

[ 8] 19132/tcp ALLOW IN Anywhere

[ 9] 19132/udp ALLOW IN Anywhere

[10] 25555/udp ALLOW IN Anywhere

[11] 25555/tcp ALLOW IN 172.16.0.0/12

[12] 25575/tcp ALLOW IN 172.16.0.0/12

[13] 5353/udp ALLOW IN Anywhere

[14] Anywhere on tailscale0 ALLOW IN Anywhere

[15] 8443/tcp ALLOW IN 172.16.0.0/12

[16] 22/tcp LIMIT IN Anywhere # RateLimit-SSH

[17] 80/tcp (v6) ALLOW IN Anywhere (v6)

[18] 443/tcp (v6) ALLOW IN Anywhere (v6)

[19] 2022/tcp (v6) LIMIT IN Anywhere (v6) # RateLimit-Wings-SFTP

[20] 25565/tcp (v6) ALLOW IN Anywhere (v6)

[21] 25565/udp (v6) ALLOW IN Anywhere (v6)

[22] 19132/tcp (v6) ALLOW IN Anywhere (v6)

[23] 19132/udp (v6) ALLOW IN Anywhere (v6)

[24] 25555/udp (v6) ALLOW IN Anywhere (v6)

[25] 5353/udp (v6) ALLOW IN Anywhere (v6)

[26] Anywhere (v6) on tailscale0 ALLOW IN Anywhere (v6)

[27] 22/tcp (v6) LIMIT IN Anywhere (v6) # RateLimit-SSH



=== CONTAINER & CLOUDFLARE TUNNEL ===

NAMES STATUS PORTS

ptero-panel Up 17 minutes 443/tcp, 9000/tcp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

status-monitor Up 18 minutes (healthy) 100.77.122.17:8090->8000/tcp, 127.0.0.1:8090->8000/tcp

nc-app Up 23 minutes 100.77.122.17:8081->80/tcp, 127.0.0.1:8081->80/tcp

npm Up 23 minutes (healthy) 0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp, 100.77.122.17:81->81/tcp, 127.0.0.1:81->81/tcp

f32b74ed-cbe2-49fc-8e19-d5f192bb846e Up 20 minutes 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 Up 20 minutes 0.0.0.0:25555->25555/tcp, 0.0.0.0:25555->25555/udp

quick-tunnel Up 12 hours

nc-db Up 12 hours 3306/tcp

nc-redis Up 12 hours 6379/tcp

ptero-redis Up 12 hours 6379/tcp

ptero-db Up 12 hours 3306/tcp

2026-12-13T08:05:59Z INF Tunnel connection curve preferences: [X25519MLKEM768 CurveID(65074) CurveP256] connIndex=0 event=0 ip=198.41.200.63

2026-12-13T08:06:04Z ERR Failed to dial a quic connection error="failed to dial to edge with quic: timeout: no recent network activity" connIndex=0 event=0 ip=198.41.200.63

2026-12-13T08:06:04Z INF Retrying connection in up to 16s connIndex=0 event=0 ip=198.41.200.63

2026-12-13T08:06:17Z INF Tunnel connection curve preferences: [X25519MLKEM768 CurveID(65074) CurveP256] connIndex=0 event=0 ip=198.41.200.193

2026-12-13T08:06:22Z ERR Failed to dial a quic connection error="failed to dial to edge with quic: timeout: no recent network activity" connIndex=0 event=0 ip=198.41.200.193

2026-12-13T08:06:22Z INF Retrying connection in up to 32s connIndex=0 event=0 ip=198.41.200.193

2026-12-13T08:06:51Z INF Tunnel connection curve preferences: [X25519MLKEM768 CurveID(65074) CurveP256] connIndex=0 event=0 ip=198.41.192.167

2026-12-13T08:06:56Z ERR Failed to dial a quic connection error="failed to dial to edge with quic: timeout: no recent network activity" connIndex=0 event=0 ip=198.41.192.167

2026-12-13T08:06:56Z INF Retrying connection in up to 32s connIndex=0 event=0 ip=198.41.192.167

2026-12-13T08:07:22Z INF Tunnel connection curve preferences: [X25519MLKEM768 CurveID(65074) CurveP256] connIndex=0 event=0 ip=198.41.200.63

2026-12-13T08:07:22Z INF Registered tunnel connection connIndex=0 connection=45da76b3-8c0b-4988-b8ae-b7c5d88b7a02 event=0 ip=198.41.200.63 location=sin14 protocol=quic

2026-12-13T08:10:20Z ERR Serve tunnel error error="datagram manager error: timeout: no recent network activity" connIndex=0 event=0 ip=198.41.200.63

2026-12-13T08:10:20Z INF Retrying connection in up to 2s connIndex=0 event=0 ip=198.41.200.63

2026-12-13T08:10:20Z INF Tunnel connection curve preferences: [X25519MLKEM768 CurveID(65074) CurveP256] connIndex=0 event=0 ip=198.41.200.233

2026-12-13T08:10:26Z INF Registered tunnel connection connIndex=0 connection=43ceafbd-da2a-4ea2-89cf-67a5928e7205 event=0 ip=198.41.200.233 location=sin07 protocol=quic

=== LOG WINGS TERBARU ===

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.043] finished loading configuration for server server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.044] configuring server environment and restoring to previous state server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.044] configuring server environment and restoring to previous state server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.045] detected server is running, re-attaching to process... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.045] detected server is running, re-attaching to process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.046] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.046] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.069] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.077] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.262] configuring system crons interval=1m0s subsystem=cron

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.262] starting cron processes subsystem=cron

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.262] limiting the number of open connections, raise the open file limit for Wings to allow more http=2304 sftp=768

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.262] configuring internal webserver host_address=0.0.0.0 host_port=8443 use_auto_tls=false use_ssl=false

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.263] updating server states on Panel: marking installing/restoring servers as normal

Des 13 17:44:06 evknz wings[488426]: INFO: [Dec 13 17:44:06.270] sftp server listening for connections listen=0.0.0.0:2022 public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBoAsmLc8/MAnm+zScgkTcwrKr/BJnAILjNLcAG2vmiS

evankece325@evknz:~$

Dari hasil pembacaan seluruh diagnostik server Ubuntu Anda, sisi server sebenarnya sudah 100% sehat dan Wings aktif berjalan:

Infrastruktur & Failover: Suhu CPU normal (27.8°C), RAM longgar (22.4%), rute utama aktif lewat kabel LAN enp2s0 (192.168.1.8, metric 100) dengan Wi-Fi wlp3s0 (192.168.1.3, metric 600) siap failover, dan Tailscale terhubung di 100.77.122.17.

Daemon Wings & Game Server: Wings berjalan normal (host_address=0.0.0.0, host_port=8443, use_ssl=false), berhasil menyinkronkan status dengan Panel (marking installing/restoring servers as normal), serta kedua container Minecraft (Velocity dan PaperMC) menyala.

Mengapa Indikator Node di Browser Masih Merah?
Di Pterodactyl, ikon hati hijau/merah tidak dicek oleh server Panel, melainkan dicek langsung oleh browser Anda yang mengirim permintaan ke [http://100.77.122.17:8443/api/system](http://100.77.122.17:8443/api/system). Ada tiga penghalang di jalur browser Anda saat ini:

allow_cors_private_network: false pada Wings: Browser berbasis Chromium (Chrome, Edge, Brave) menerapkan kebijakan Private Network Access (PNA) pada rentang IP Tailscale (100.64.0.0/10) dan otomatis memblokir koneksi ke port 8443 jika header ini belum diaktifkan di /etc/pterodactyl/config.yml.

Membuka Panel Lewat URL HTTPS (Cloudflare Quick Tunnel): Pada hasil homelab-doctor, terlihat URL [https://shield-pulse-policies-handhelds.trycloudflare.com](https://shield-pulse-policies-handhelds.trycloudflare.com). Jika Anda membuka Panel lewat alamat https:// tersebut, browser memblokir keras koneksi ke [http://100.77.122.17:8443](http://100.77.122.17:8443) karena pelanggaran Mixed Content (halaman HTTPS memanggil daemon HTTP).

Tailscale di Perangkat Klien (Laptop/HP): Karena FQDN Node sekarang menggunakan 100.77.122.17, perangkat yang Anda pakai untuk membuka browser wajib menyalakan aplikasi Tailscale agar bisa merutekan paket ke IP tersebut.

Langkah Perbaikan
Aktifkan allow_cors_private_network: true pada Wings
Jalankan perintah berikut di terminal server untuk mengizinkan browser mengakses Wings melalui jaringan privat Tailscale, lalu uji respons header CORS-nya:

Bash
sudo sed -i 's/^allow_cors_private_network:.*/allow_cors_private_network: true/' /etc/pterodactyl/config.yml
sudo systemctl restart wings
sleep 2
curl -i -s -X OPTIONS \
  -H "Origin: http://100.77.122.17:8080" \
  -H "Access-Control-Request-Method: GET" \
  -H "Access-Control-Request-Private-Network: true" \
  http://100.77.122.17:8443/api/system | grep -iE 'HTTP/|Access-Control'
Verifikasi: Output menampilkan HTTP/1.1 204 No Content (atau 200 OK) beserta baris Access-Control-Allow-Private-Network: true.

Buka Panel Lewat [http://100.77.122.17:8080](http://100.77.122.17:8080) dengan Tailscale Aktif di Perangkat Anda

Pastikan aplikasi Tailscale di perangkat klien (laptop/PC/HP Anda) dalam status Connected.

Buka Pterodactyl Panel menggunakan protokol http:// di alamat [http://100.77.122.17:8080/admin/nodes](http://100.77.122.17:8080/admin/nodes) (jangan gunakan URL [https://...trycloudflare.com](https://...trycloudflare.com)), lalu muat ulang paksa (Ctrl+F5).

Verifikasi: Ikon hati di sebelah Main Node berubah menjadi hijau. Jika masih merah, tekan F12 di browser → buka tab Network → klik baris permintaan system yang berwarna merah untuk melihat pesan galat spesifiknya.

Kunci Kembali Port 8080 ptero-panel dari 0.0.0.0 ke Tailscale & Localhost
Pada output docker ps terakhir, ptero-panel kembali mendengarkan pada 0.0.0.0:8080 (terbuka di LAN/publik lewat NAT Docker). Setelah indikator Node hijau, kunci kembali port 8080 agar hanya mendengarkan di 127.0.0.1 dan 100.77.122.17 sama seperti layanan admin lainnya:

Bash
sudo python3 - <<'PY'
from pathlib import Path
p = Path("/home/evankece325/homelab/pterodactyl/docker-compose.yml")
txt = p.read_text().replace('- "8080:80"', '- "127.0.0.1:8080:80"\n  - "100.77.122.17:8080:80"')
p.write_text(txt)
PY
docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d
Verifikasi: Jalankan docker ps --filter "name=ptero-panel" --format "{{.Ports}}" dan pastikan hanya tampil 100.77.122.17:8080->80/tcp, 127.0.0.1:8080->80/tcp.

saya buka panelnya lewat domainku sendiri. jadi saya menggunakan cloudflare tunnel dan menghubungkannya dengan domain "evdev.my.id" milikku

Indikator node tetap merah karena Anda membuka Panel melalui HTTPS di domain evdev.my.id (via Cloudflare Tunnel), sementara konfigurasi Node di database masih mengarah ke [http://100.77.122.17:8443](http://100.77.122.17:8443). Browser otomatis memblokir koneksi dari halaman HTTPS ke endpoint HTTP sebagai pelanggaran Mixed Content, dan Cloudflare Tunnel belum memiliki rute publik yang meneruskan trafik HTTPS ke daemon Wings (127.0.0.1:8443).

1. Tambahkan Subdomain Khusus Wings di Cloudflare Tunnel
Cloudflare Tunnel membutuhkan dua Public Hostname terpisah—satu untuk Panel (127.0.0.1:8080) dan satu lagi untuk daemon Wings (127.0.0.1:8443):

Buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → pilih tunnel evdev.my.id → tab Public Hostname → Add a public hostname.

Isi konfigurasi berikut (gunakan subdomain node atau wings):

Subdomain: node (menghasilkan node.evdev.my.id)

Domain: evdev.my.id

Service Type: HTTP

URL: 127.0.0.1:8443

Klik Save hostname.

Verifikasi: Buka [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) di browser; halaman harus menampilkan JSON {"error":"The required authorization headers were not present in the request."} (bukan error Cloudflare 502 atau 1033).

2. Ubah Pengaturan Node di Pterodactyl Panel
Buka halaman admin Panel di domain Anda (Admin → Nodes → Main Node → tab Settings) dan sesuaikan agar Panel serta browser menghubungi Wings melalui HTTPS Cloudflare pada port 443, sementara Wings tetap berjalan secara lokal di port HTTP 8443:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes.

Verifikasi: Pastikan pengaturan Node tersimpan dengan status Use SSL Connection dan Behind Proxy aktif.

3. Periksa Konfigurasi Tunnel & Selaraskan allowed_origins Serta sync-ptero-node.sh
Agar Wings menerima permintaan CORS dan WebSocket console dari domain Panel Anda serta tidak tertimpa kembali oleh skrip otomasi IP:

Periksa konfigurasi cloudflared dan homelab-cf-sync.py untuk melihat subdomain Panel yang sudah terdaftar di server:

Bash
sudo systemctl status cloudflared --no-pager 2>/dev/null || true
cat /usr/local/bin/homelab-cf-sync.py
Verifikasi: Output menampilkan daftar subdomain evdev.my.id yang aktif diteruskan ke port 8080.

Daftarkan Domain Panel di Wings dan Kunci sync-ptero-node.sh:
Ganti panel.evdev.my.id pada perintah berikut sesuai subdomain Panel Anda (misalnya panel.evdev.my.id atau ptero.evdev.my.id), lalu jalankan untuk memperbarui allowed_origins Wings, APP_URL Panel, serta mencegah sync-ptero-node.sh menimpa nodes.fqdn dengan IP lokal/Tailscale:

Bash
PANEL_DOMAIN="panel.evdev.my.id"

sudo sed -i "s|APP_URL:.*|APP_URL: \"https://${PANEL_DOMAIN}\"|g" /home/evankece325/homelab/pterodactyl/docker-compose.yml
docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d

sudo PANEL_DOMAIN="$PANEL_DOMAIN" python3 - <<'PY'
import os, re
from pathlib import Path

panel_domain = os.environ["PANEL_DOMAIN"]

# 1. Hapus overwrite nodes.fqdn di sync-ptero-node.sh & tambahkan origin HTTPS domain
sync_p = Path("/usr/local/bin/sync-ptero-node.sh")
sync_txt = sync_p.read_text()
sync_txt = re.sub(
    r'if \[\[ -n "\$PANEL_CID" \]\]; then.*?fi\n',
    '# FQDN Node dikelola via domain Cloudflare Tunnel (evdev.my.id)\n',
    sync_txt,
    flags=re.DOTALL
)
sync_txt = sync_txt.replace(
    'origins = [',
    f'origins = [\n    "https://{panel_domain}",'
)
sync_p.write_text(sync_txt)

# 2. Tambahkan origin HTTPS domain & aktifkan allow_cors_private_network di config.yml Wings
cfg_p = Path("/etc/pterodactyl/config.yml")
cfg_txt = cfg_p.read_text()
if f"https://{panel_domain}" not in cfg_txt:
    cfg_txt = cfg_txt.replace("allowed_origins:\n", f"allowed_origins:\n- https://{panel_domain}\n")
cfg_txt = re.sub(r'(?m)^allow_cors_private_network:.*', 'allow_cors_private_network: true', cfg_txt)
cfg_p.write_text(cfg_txt)
PY

sudo systemctl restart wings
Verifikasi: Muat ulang halaman https://[subdomain-panel].evdev.my.id/admin/nodes (Ctrl+F5) di browser; ikon hati Main Node berubah menjadi hijau dan terminal console server Minecraft dapat terhubung tanpa pesan error koneksi.

(Catatan: SFTP Pterodactyl pada port 2022 tidak dapat dilewatkan melalui proxy HTTP standar Cloudflare Tunnel; untuk akses SFTP tetap gunakan alamat IP Tailscale 100.77.122.17 port 2022.)

Pada tampilan Cloudflare Zero Trust tunnel web node trpl yang sedang terbuka, pengaturan subdomain tidak lagi berada di tab Public Hostname, melainkan di tab Routes (di sebelah Overview) atau melalui tombol View all → pada kartu Routes yang sudah memuat 6 aplikasi terpublikasi. Sementara itu, pengaturan allow_cors_private_network: true di sisi Wings pada terminal sudah aktif.   
image_ff30e2.jpg

Lakukan tiga langkah berikut untuk menghubungkan daemon Wings ke subdomain evdev.my.id dan menghijaukan indikator Node:

Tambahkan Rute Subdomain Wings di Tab Routes Cloudflare Tunnel

Pada halaman tunnel web node trpl, klik tab Routes di bagian atas (atau klik View all → pada kartu Routes).   
image_ff30e2.jpg

Catat nama subdomain yang saat ini mengarah ke port 8080 (alamat domain Pterodactyl Panel Anda, misalnya panel.evdev.my.id atau ptero.evdev.my.id).

Klik Add a route → pilih Published application, lalu isi:

Subdomain: node (membentuk node.evdev.my.id)

Domain: evdev.my.id

Service Type: HTTP

URL: 127.0.0.1:8443

Klik Save untuk menyimpan rute baru.

Verifikasi: Buka [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) pada tab baru browser; halaman menampilkan respons JSON {"error":"The required authorization headers were not present in the request."} (bukan galat Cloudflare 502 atau 1033).

Ubah Pengaturan Node di Pterodactyl Panel ke Mode SSL & Proxy

Buka Pterodactyl Panel melalui domain evdev.my.id Anda, lalu masuk ke Admin (ikon gir) → Nodes → Main Node → tab Settings.

Ubah konfigurasi berikut:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes.

Verifikasi: Pengaturan Node tersimpan tanpa galat dengan opsi Use SSL Connection dan Behind Proxy aktif.

Daftarkan Domain HTTPS Panel di Wings & Hentikan Overwrite IP pada sync-ptero-node.sh
Ganti panel.evdev.my.id pada perintah di bawah sesuai dengan subdomain Panel yang Anda lihat di tab Routes pada Langkah 1, lalu jalankan di terminal agar Wings mengizinkan koneksi dari domain HTTPS tersebut dan skrip otomasi tidak lagi menimpa fqdn Node dengan IP lokal:

Bash
PANEL_DOMAIN="panel.evdev.my.id"

sudo sed -i "s|APP_URL:.*|APP_URL: \"https://${PANEL_DOMAIN}\"|g" /home/evankece325/homelab/pterodactyl/docker-compose.yml
docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d

sudo PANEL_DOMAIN="$PANEL_DOMAIN" python3 - <<'PY'
import os, re
from pathlib import Path

panel_domain = os.environ["PANEL_DOMAIN"]

sync_p = Path("/usr/local/bin/sync-ptero-node.sh")
sync_txt = sync_p.read_text()
sync_txt = re.sub(
    r'if \[\[ -n "\$PANEL_CID" \]\]; then.*?fi\n',
    '# FQDN Node dikelola via domain Cloudflare Tunnel (evdev.my.id)\n',
    sync_txt,
    flags=re.DOTALL
)
if f"https://{panel_domain}" not in sync_txt:
    sync_txt = sync_txt.replace(
        'origins = [',
        f'origins = [\n    "https://{panel_domain}",'
    )
sync_p.write_text(sync_txt)

cfg_p = Path("/etc/pterodactyl/config.yml")
cfg_txt = cfg_p.read_text()
if f"https://{panel_domain}" not in cfg_txt:
    cfg_txt = cfg_txt.replace("allowed_origins:\n", f"allowed_origins:\n- https://{panel_domain}\n")
cfg_p.write_text(cfg_txt)
PY

sudo systemctl restart wings
Verifikasi: Muat ulang halaman https://[subdomain-panel].evdev.my.id/admin/nodes (Ctrl+F5) di browser; ikon hati di sebelah Main Node berubah menjadi hijau dan terminal console server Minecraft dapat terhubung normal.

saya awalnya menyeting untuk subdomain pada panel pterodactyl dengan seting begini

Konfigurasi panel.evdev.my.id → [http://127.0.0.1:8080](http://127.0.0.1:8080) pada gambar tersebut sudah benar untuk membuka tampilan web Panel. Namun, pada daftar 6 rute yang terlihat di latar belakang (80, 8080, 8081, 81, dan 8090), belum ada rute yang meneruskan trafik ke daemon Wings (127.0.0.1:8443). Di Pterodactyl, halaman web Panel (panel.evdev.my.id) dan daemon server (Wings) harus memiliki dua subdomain terpisah di Cloudflare Tunnel agar browser tidak memblokir koneksi status Node.   
image_ff3425.jpg

Biarkan Rute panel.evdev.my.id dan Tambahkan Rute Baru untuk Wings (8443)

Pada modal Edit published application yang sedang terbuka di browser Anda, klik Cancel karena pengaturan panel.evdev.my.id sudah sesuai.   
image_ff3425.jpg

Di halaman Routes tunnel web node trpl, klik Add a route → pilih Published application, lalu isi:

Subdomain: node (menghasilkan node.evdev.my.id)

Domain: evdev.my.id

Service Type: HTTP

URL: 127.0.0.1:8443

Klik Save.

Verifikasi: Buka tab baru di browser dan akses [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system); browser menampilkan teks JSON {"error":"The required authorization headers were not present in the request."} (bukan halaman error Cloudflare 502 atau 1033).

Arahkan Pengaturan Node di Pterodactyl Panel ke node.evdev.my.id (SSL & Proxy)

Buka [https://panel.evdev.my.id](https://panel.evdev.my.id), lalu masuk ke menu Admin (ikon gir) → Nodes → Main Node → tab Settings.

Ubah empat pengaturan berikut agar Panel menghubungi Wings melalui jalur HTTPS Cloudflare:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes.

Verifikasi: Halaman pengaturan Node tersimpan tanpa galat dan menampilkan status Use SSL Connection serta Behind Proxy aktif.

Daftarkan [https://panel.evdev.my.id](https://panel.evdev.my.id) pada Wings dan Kunci Skrip sync-ptero-node.sh
Jalankan perintah berikut di terminal server untuk mengubah APP_URL Panel menjadi [https://panel.evdev.my.id](https://panel.evdev.my.id), mengizinkan domain tersebut pada allowed_origins milik Wings, serta mencegah sync-ptero-node.sh menimpa kembali FQDN Node dengan IP lokal saat server berpindah jaringan LAN/Wi-Fi:

Bash
sudo sed -i 's|APP_URL:.*|APP_URL: "https://panel.evdev.my.id"|g' /home/evankece325/homelab/pterodactyl/docker-compose.yml
docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d

sudo python3 - <<'PY'
import re
from pathlib import Path

sync_p = Path("/usr/local/bin/sync-ptero-node.sh")
sync_txt = sync_p.read_text()
sync_txt = re.sub(
    r'if \[\[ -n "\$PANEL_CID" \]\]; then.*?fi\n',
    '# FQDN Node dikelola via domain Cloudflare Tunnel (node.evdev.my.id)\n',
    sync_txt,
    flags=re.DOTALL
)
if "https://panel.evdev.my.id" not in sync_txt:
    sync_txt = sync_txt.replace(
        'origins = [',
        'origins = [\n    "https://panel.evdev.my.id",'
    )
sync_p.write_text(sync_txt)

cfg_p = Path("/etc/pterodactyl/config.yml")
cfg_txt = cfg_p.read_text()
if "https://panel.evdev.my.id" not in cfg_txt:
    cfg_txt = cfg_txt.replace("allowed_origins:\n", "allowed_origins:\n- https://panel.evdev.my.id\n")
cfg_p.write_text(cfg_txt)
PY

sudo systemctl restart wings
Verifikasi: Muat ulang halaman [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (Ctrl+F5) di browser; ikon hati di sebelah Main Node berubah menjadi hijau dan terminal console server Minecraft dapat terhubung normal.

Dari tangkapan layar tersebut, ada tiga hal yang masih menahan koneksi browser ke daemon Wings sehingga indikator hati tetap merah:

Browser memuat versi HTTP (Not secure | panel.evdev.my.id): Bilah alamat menampilkan status Not secure, yang berarti halaman dibuka melalui [http://panel.evdev.my.id](http://panel.evdev.my.id) (bukan https://), sehingga browser mengirim header Origin: [http://panel.evdev.my.id](http://panel.evdev.my.id) yang belum terdaftar di allowed_origins Wings.

Pengaturan Node masih memakai koneksi non-SSL: Kolom SSL pada baris Main Node masih menampilkan ikon gembok merah terbuka (mode Use HTTP Connection pada port 8443), sedangkan Cloudflare Tunnel hanya meneruskan trafik melalui port standar 80 dan 443.

Rute subdomain Wings di Cloudflare Tunnel: Subdomain node.evdev.my.id harus sudah terpasang pada daftar Routes tunnel web node trpl dan mengarah ke [http://127.0.0.1:8443](http://127.0.0.1:8443).   
image_ff3be2.jpg

Lakukan tiga langkah berikut secara berurutan untuk menyelaraskannya:

Pastikan Rute node.evdev.my.id Aktif di Cloudflare Tunnel

Buka Cloudflare Zero Trust → Networks → Tunnels → web node trpl → tab Routes → Add a route → Published application.

Isi Subdomain: node, Domain: evdev.my.id, Service Type: HTTP, URL: 127.0.0.1:8443, lalu klik Save (lewati langkah ini jika rute node.evdev.my.id sudah ada di daftar Routes).

Verifikasi: Jalankan curl -s [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) di terminal server; output harus menampilkan JSON {"error":"The required authorization headers were not present in the request."} (bukan error Cloudflare 1033 atau 502).

Ubah Pengaturan Main Node di Pterodactyl Panel ke SSL & Behind Proxy

Klik Main Node pada halaman Admin → Nodes, lalu buka tab Settings.

Ubah keempat pengaturan berikut:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes.

Verifikasi: Kembali ke menu Admin → Nodes; ikon gembok di kolom SSL berubah dari merah terbuka menjadi hijau terkunci.

Tambahkan [http://panel.evdev.my.id](http://panel.evdev.my.id) ke Wings dan Aktifkan Always Use HTTPS

Jalankan perintah berikut di terminal server untuk menambahkan [http://panel.evdev.my.id](http://panel.evdev.my.id) ke allowed_origins Wings serta sync-ptero-node.sh sebagai cadangan jika browser mengakses versi HTTP:

Bash
sudo python3 - <<'PY'
from pathlib import Path

for path_str, target, addition in [
    ("/etc/pterodactyl/config.yml", "allowed_origins:\n", "allowed_origins:\n- http://panel.evdev.my.id\n"),
    ("/usr/local/bin/sync-ptero-node.sh", "origins = [\n", 'origins = [\n    "http://panel.evdev.my.id",\n'),
]:
    p = Path(path_str)
    txt = p.read_text()
    if "http://panel.evdev.my.id" not in txt and target in txt:
        p.write_text(txt.replace(target, addition, 1))
PY
sudo systemctl restart wings
Di dashboard Cloudflare untuk domain evdev.my.id → SSL/TLS → Edge Certificates, aktifkan Always Use HTTPS agar alamat panel.evdev.my.id otomatis beralih ke https://.

Verifikasi: Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan diawali https:// tanpa label Not secure), lalu tekan Ctrl+F5; ikon hati Main Node berubah menjadi hijau. Jika masih merah, tekan F12 di browser dan kirimkan tangkapan layar tab Console agar galat spesifik dari browser langsung terlihat.

apakah dengan begini, pemain lain dapat mengakses server dengan domain evdev.my.id?

Tidak bisa. Konfigurasi Cloudflare Tunnel pada evdev.my.id saat ini hanya meneruskan trafik web (HTTP/HTTPS port 80 dan 443), sehingga pemain lain hanya bisa membuka halaman web seperti [https://panel.evdev.my.id](https://panel.evdev.my.id), bukan masuk ke dalam game Minecraft melalui aplikasi client.

Ada dua batasan teknis yang mencegah pemain masuk lewat evdev.my.id saat ini:

Cloudflare Tunnel tidak meneruskan trafik game: Layanan proxy standar Cloudflare (termasuk Cloudflare Tunnel dan DNS berikon awan oranye) hanya memproses protokol web HTTP/HTTPS. Protokol Minecraft Java (25565/tcp) dan Minecraft Bedrock/Geyser (19132/udp) menggunakan koneksi socket raw TCP dan UDP yang otomatis ditolak oleh proxy HTTP Cloudflare.

Jaringan ISP berada di balik CGNAT: IP publik router lokal Anda (182.9.1.68) berbagi alamat dengan pelanggan ISP lain sehingga tidak bisa menerima port forwarding langsung dari internet tanpa bantuan tunnel TCP/UDP atau VPN.

Cara Agar Pemain Lain Bisa Masuk Menggunakan Subdomain play.evdev.my.id
Anda tetap dapat memakai nama domain play.evdev.my.id untuk alamat server Minecraft dengan menghubungkannya ke salah satu jalur penerus (tunnel) TCP/UDP berikut:

Opsi 1 — Gunakan Playit.gg + Subdomain play.evdev.my.id (Untuk Publik Tanpa VPS)
Playit.gg menyediakan tunnel gratis khusus game yang mendukung penerusan port TCP (25565 untuk Java) sekaligus UDP (19132 untuk Bedrock) melewati CGNAT:

Pasang agen playit di server Ubuntu (curl -SsL [https://playit-cloud.github.io/ppa/key.gpg](https://playit-cloud.github.io/ppa/key.gpg) | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/playit.gpg >/dev/null lalu echo "deb [signed-by=/etc/apt/trusted.gpg.d/playit.gpg] [https://playit-cloud.github.io/ppa/data](https://playit-cloud.github.io/ppa/data) ./" | sudo tee /etc/apt/sources.list.d/playit-cloud.list && sudo apt update && sudo apt install -y playit).

Jalankan playit, tautkan ke akun Anda, lalu buat dua tunnel: Minecraft Java diarahkan ke 127.0.0.1:25565 dan Minecraft Bedrock diarahkan ke 127.0.0.1:19132.

Di dashboard DNS Cloudflare untuk domain evdev.my.id, tambahkan record CNAME dengan nama play, target berupa alamat tunnel dari Playit.gg (misalnya ...joinmc.link), dan pastikan status proxy dimatikan (DNS only / awan abu-abu).

Verifikasi: Jalankan dig +short play.evdev.my.id di terminal hingga mengembalikan IP milik Playit.gg, lalu uji masuk dari game client Minecraft menggunakan alamat play.evdev.my.id.

Opsi 2 — Arahkan play.evdev.my.id ke IP Tailscale 100.77.122.17 (Khusus Teman Satu Komunitas)
Jika server hanya dimainkan bersama teman dekat atau anggota kampus TRPL tanpa membuka port ke publik:

Di dashboard DNS Cloudflare domain evdev.my.id, buat record A dengan nama play, isi IPv4 100.77.122.17, dan pilih DNS only (awan abu-abu).

Bagikan akses node Tailscale server Anda kepada pemain melalui menu Share di dashboard Tailscale Admin Console.

Verifikasi: Setelah pemain mengaktifkan Tailscale di perangkatnya, jalankan ping atau uji koneksi langsung di Minecraft ke play.evdev.my.id (Java port 25565 dan Bedrock port 19132).

Opsi 3 — Gunakan VPS Murah sebagai Bridge (FRP / Rathole) + DNS A Record
Jika Anda memiliki atau menyewa VPS ber-IP publik statis:

Jalankan reverse proxy TCP/UDP seperti Rathole atau FRP di VPS untuk meneruskan port 25565/tcp dan 19132/udp ke 127.0.0.1 di server homelab Anda.

Di dashboard DNS Cloudflare domain evdev.my.id, buat record A bernama play yang mengarah ke IP publik VPS tersebut dengan status DNS only (awan abu-abu).

Verifikasi: Uji port terbuka dari luar jaringan menggunakan nc -zv play.evdev.my.id 25565 dan pastikan koneksi diterima oleh Velocity proxy Anda.

apakah saat menggunakan playit.gg ada tambahan latensi>

Ya, ada tambahan latensi, karena Playit.gg bekerja sebagai relay perantara sehingga paket data game harus menempuh jalur bolak-balik ke pusat data Playit sebelum sampai ke server homelab Anda (Pemain → Datacenter Playit → Server Homelab, dan sebaliknya).

Karena Playit.gg belum memiliki datacenter di Indonesia—lokasi terdekatnya di Asia Tenggara berada di Singapura (bersama Jepang dan India untuk wilayah Asia)—trafik pemain di Indonesia akan memutar terlebih dahulu ke Singapura.

Faktor Penentu Besar Tambahan Latensi
Rute Bolak-Balik ke Singapura: Untuk pemain di Indonesia, lintasan Indonesia → Singapura → Server Homelab umumnya menambah sekitar 30–60 ms di atas ping lokal biasa (total ping di dalam game rata-rata berada di kisaran 50–85 ms). Angka ini masih sangat lancar untuk Minecraft Survival/SMP, tetapi terasa lebih tinggi dibanding koneksi langsung.

Routing Anycast pada Paket Gratis (Free): Paket gratis Playit.gg menggunakan Global Anycast yang tidak selalu memilih rute paling optimal. Bergantung pada routing BGP ISP lokal, koneksi terkadang bisa terlempar ke server India atau Jepang sehingga ping melonjak ke 110–180+ ms. Paket Premium ($5/bulan) mengizinkan Anda mengunci lokasi datacenter spesifik (misalnya Singapura) agar ping tetap stabil.

Perbandingan Jalur Akses & Latensi
Metode Koneksi	Jalur Paket	Estimasi Ping Total (Pemain ID)	Catatan Teknis
Playit.gg (Free)	Pemain → Anycast (SG/IN/JP) → Homelab	50–150+ ms	Gratis, tanpa aplikasi klien, tetapi rute Anycast bisa berubah
Playit.gg (Premium)	Pemain → Singapura → Homelab	45–80 ms	Bisa mengunci datacenter Singapura untuk menjaga ping stabil
Tailscale (100.77.122.17)	Pemain ↔ Homelab (P2P Langsung)	15–35 ms	Latensi terendah karena jalur langsung antar-ISP lokal, tetapi pemain wajib instal Tailscale
VPS Jakarta + Rathole/FRP	Pemain → VPS Jakarta → Homelab	20–45 ms	Latensi mendekati lokal dan tanpa aplikasi klien, tetapi butuh sewa VPS Indonesia
Cara Menguji Ping Sebelum Memasang
Uji Ping ke Datacenter Playit: Buka [https://ping.playit.gg/](https://ping.playit.gg/) dari browser Anda untuk melihat latensi aktual dari jaringan ISP Anda menuju node Singapore.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 55 dari 151
FILE-INI          : part_055_dari_151.md
KATA-GLOBAL       : #217,234 s.d. #221,306 dari 650,101 kata
SHA256-ISI        : 5c076046a495
ID-KELUAR         : [BATAS-055]  --> cocokkan dengan ID-MASUK di awal part_056_dari_151.md
BERLANJUT-KE      : part_056_dari_151.md (dimulai di kata global #221,307)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... [https://ping.playit.gg/](https://ping.playit.gg/) dari browser Anda untuk melihat latensi aktual dari jaringan ISP Anda menuju node Singapore."
AWAL-BAGIAN-BARU  : "Cek Node Tunnel Aktif: Jika agen playit sudah terpasang, buka [http://ping.gl.ply.gg](http://ping.gl.ply.gg) dari perangkat pemain untuk ..."
=============================================================== -->
