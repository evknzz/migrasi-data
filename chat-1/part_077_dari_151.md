<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 77 dari 151
FILE-INI          : part_077_dari_151.md
KATA-GLOBAL       : #308,223 s.d. #312,821 dari 650,101 kata (4,599 kata)
SHA256-ISI        : d3bdea671351
ID-MASUK          : [BATAS-076]  <-- cocokkan dengan ID-KELUAR di akhir part_076_dari_151.md
TERSAMBUNG-DARI   : part_076_dari_151.md (berakhir di kata global #308,222)
AKHIR-BAGIAN-LALU : "... to server, berarti masalah berada pada konfigurasi DNS/SRV record atau layanan tunnel yang digunakan. image_454e63.png"
AWAL-BAGIAN-INI   : "5. Pastikan Sumber Masalah (Server vs Client) Buka situs pengecek status server Minecraft (misalnya mcsrvstat.us ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
5. Pastikan Sumber Masalah (Server vs Client)
Buka situs pengecek status server Minecraft (misalnya mcsrvstat.us atau mcstatus.io) di browser, lalu masukkan alamat server trplmc persis seperti yang ada di menu Edit.   
image_454e63.png

Jika di situs tersebut statusnya online dan MOTD muncul, berarti masalahnya hanya ada di sisi client kamu (cache DNS Windows atau mod/client)—coba bersihkan cache DNS Windows dengan perintah ipconfig /flushdns di Command Prompt lalu restart Minecraft.

Jika di situs tersebut juga gagal mengambil MOTD/offline, berarti masalah berada di server atau jalur tunnel/proxy.
Verifikasi: Bandingkan hasil MOTD antara browser dan daftar Multiplayer Minecraft setelah cache DNS dibersihkan.

Jika sudah dicek sampai langkah 3 tetapi tetap Can't connect to server, kirimkan potongan log Console saat kamu menekan tombol Refresh, serta apakah alamat trplmc menggunakan domain/tunnel (playit.gg, Cloudflare, SRV record) atau IP:port langsung supaya penyebab pastinya bisa langsung dibedah.   
image_454e63.png

sebelum itu, mengapa node.evdev.my.id sering begini? dan status node di panel itu merah

Di pesan ini lampiran gambar untuk tampilan node.evdev.my.id belum ikut masuk, tetapi secara teknis status node berwarna merah di Pterodactyl Panel berarti browser kamu gagal menghubungi endpoint sistem Wings di [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) (bisa karena daemon Wings mati, Cloudflare Tunnel putus/salah arah, atau permintaan diblokir oleh CORS/Cloudflare).

Penyebab paling sering membuat node.evdev.my.id sering putus-nyambung dan merah di setup self-hosted dengan Cloudflare Tunnel adalah:

Cloudflare Tunnel (cloudflared) putus sementara / reconnect karena fluktuasi jaringan atau hemat daya Wi-Fi di server.

Service wings mati atau terkena OOM (kehabisan RAM) saat server Minecraft dan container lain (Nextcloud, updater, dll.) sedang ramai dipakai, atau ruang disk penuh.

Tantangan keamanan Cloudflare / CORS, sehingga saat browser mengecek node.evdev.my.id dari panel.evdev.my.id, responsnya ditahan (error 403, JS Challenge, atau CORS error).

Mismatch Port / SSL antara pengaturan node di Admin Panel dan konfigurasi tunnel/Wings.

Jalankan pengecekan berurutan ini di terminal server Ubuntu untuk menemukan biang kerok pastinya:

1. Cek Status Service Utama & Log Error
Jalankan perintah ini untuk melihat apakah wings, docker, atau cloudflared sempat crash atau restart sendiri:

Bash
sudo systemctl status wings docker cloudflared --no-pager
sudo tail -n 35 /var/log/pterodactyl/wings.log
sudo journalctl -u wings -u cloudflared -n 35 --no-pager
(Jika cloudflared dijalankan lewat Docker, ganti pengecekannya dengan docker ps -a | grep -i cloudflare dan docker logs --tail 35 <nama-container>).

Jika Wings berhenti karena RAM/disk habis, cek sekaligus:

Bash
free -h && df -h / /var/lib/pterodactyl
Verifikasi: Ketiga service berstatus active (running) (atau container Up) tanpa baris error berulang seperti OOM, killed, failed to register, atau context deadline exceeded.

2. Uji Endpoint node.evdev.my.id Secara Langsung
Cek respons HTTP yang benar-benar diterima dari domain node:

Bash
curl -i https://node.evdev.my.id/api/system
Cocokkan kode status yang muncul:

HTTP 401 Unauthorized (dengan JSON pesan authorization headers were not present): Jalur jaringan, Tunnel, SSL, dan Wings sebenarnya hidup normal. Jika status di Panel tetap merah, penyebabnya hampir pasti di CORS, Cloudflare Bot Fight Mode/WAF, atau setting port di Admin Panel (lanjut ke Langkah 3).

HTTP 502 Bad Gateway: Tunnel cloudflared hidup, tetapi gagal menghubungi Wings lokal (biasanya wings mati atau port di konfigurasi tunnel tidak sama dengan port lokal Wings, mis. http://localhost:8080).

HTTP 530 / Error 1033: cloudflared di server Ubuntu sedang terputus dari jaringan Cloudflare.

HTTP 403 atau HTML halaman Cloudflare: Permintaan dicegat oleh keamanan/WAF Cloudflare.

Sekaligus, buka Admin -> Nodes di panel, tekan F12 -> tab Network, refresh halaman, lalu lihat baris request menuju node.evdev.my.id/api/system untuk memastikan kode status yang dilihat browser sama.
Verifikasi: curl -i [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) mengembalikan HTTP 401 secara konsisten saat dicek ulang beberapa kali.

3. Pastikan Kecocokan Port Tunnel, SSL, & allowed_origins
Saat node.evdev.my.id berada di belakang Cloudflare Tunnel, skema paling stabil adalah:

Di konfigurasi Cloudflare Tunnel (Zero Trust -> Tunnels -> Public Hostname): arahkan node.evdev.my.id ke HTTP -> localhost:8080 (atau 127.0.0.1:8080).

Di Pterodactyl Admin -> Nodes -> [Node] -> Settings:

FQDN: node.evdev.my.id

Communicate Over SSL: Use SSL Connection

Daemon Port: 443 (bukan 8080, karena HTTPS publik lewat Cloudflare Tunnel keluar di port 443)

Behind Proxy: Behind Proxy

Di /etc/pterodactyl/config.yml, cek baris berikut:

Bash
sudo grep -n -E "port:|enabled:|allowed_origins:" -A 2 /etc/pterodactyl/config.yml
Pastikan api.port adalah 8080, api.ssl.enabled adalah false (karena SSL sudah ditangani oleh Cloudflare Tunnel), dan allowed_origins mencantumkan [https://panel.evdev.my.id](https://panel.evdev.my.id).

Di dashboard Cloudflare (evdev.my.id -> Security), matikan Bot Fight Mode atau buat aturan WAF Skip khusus untuk hostname node.evdev.my.id agar pengecekan status node dari browser tidak terkena challenge.

Jika ada perubahan di config.yml, restart Wings:

Bash
sudo systemctl restart wings
Verifikasi: Refresh halaman Admin -> Nodes di panel; ikon hati di samping nama node berubah dari merah menjadi hijau.

4. Cegah Putus-Nyambung Berulang (Khusus Server Rumahan / Laptop)
Jika gejalanya muncul secara acak (sebentar hijau, lalu merah lagi):

Pastikan Wings & Cloudflared otomatis hidup kembali saat crash:

Bash
sudo systemctl cat wings | grep -i restart
Pastikan Restart=on-failure atau Restart=always aktif di unit systemd.

Matikan Wi-Fi Power Save jika server Ubuntu tersambung lewat Wi-Fi (bukan kabel LAN):

Bash
sudo iw dev $(iw dev | awk '$1=="Interface"{print $2}' | head -n1) set power_save off
(Lebih baik lagi menggunakan kabel LAN langsung ke router jika memungkinkan, agar koneksi Tunnel dan WebSocket console tidak drop).

Pastikan server tidak masuk mode sleep/suspend (cek dengan systemctl status sleep.target), terutama jika memakai perangkat laptop sebagai server headless.
Verifikasi: Pantau selama beberapa jam atau jalankan watch -n 5 curl -s -o /dev/null -w "%{http_code}\n" [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) — status harus konsisten menampilkan 401 tanpa berpindah ke 502/530/000.

Kalau kamu tadi bermaksud melampirkan screenshot error pada node.evdev.my.id, kirimkan ulang gambar tersebut beserta hasil curl -i [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) agar penyebab spesifiknya langsung bisa dipastikan.

evankece325@evknz:~$ sudo systemctl status wings docker cloudflared --no-pager

sudo tail -n 35 /var/log/pterodactyl/wings.log

sudo journalctl -u wings -u cloudflared -n 35 --no-pager

× wings.service - Pterodactyl Wings Daemon

Loaded: loaded (/etc/systemd/system/wings.service; enabled; preset: enabled)

Drop-In: /etc/systemd/system/wings.service.d

└─oom-guard.conf, restart-backoff.conf

Active: failed (Result: exit-code) since Thu 2026-12-17 18:24:46 WIB; 3h 42min ago

Duration: 37ms

Invocation: 02c1160ae52c4a48842488a4235ba7dd

Process: 4147173 ExecStart=/usr/local/bin/wings (code=exited, status=1/FAILURE)

Main PID: 4147173 (code=exited, status=1/FAILURE)

Mem peak: 6.4M

CPU: 37ms



Des 17 18:24:46 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 17 18:24:46 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 17 18:24:46 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:46 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 17 18:25:41 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 17 18:25:41 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:25:41 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 17 18:26:46 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 17 18:26:46 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:26:46 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.



● docker.service - Docker Application Container Engine

Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)

Drop-In: /etc/systemd/system/docker.service.d

└─oom-guard.conf, restart-backoff.conf

Active: active (running) since Sun 2026-12-13 06:02:28 WIB; 4 days ago

Invocation: edff913d1da4427b8e21f66404aa00bf

TriggeredBy: ● docker.socket

Docs: https://docs.docker.com

Main PID: 2155 (dockerd)

Tasks: 197

Memory: 3G (peak: 3G)

CPU: 1h 46min 15.499s

CGroup: /system.slice/docker.service

├─ 2155 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

├─ 467843 /usr/bin/docker-proxy -proto tcp -host-ip 0.0.0.0 -host-port 80 -container-ip 172.19.0.2 -contai…

├─ 467850 /usr/bin/docker-proxy -proto tcp -host-ip :: -host-port 80 -container-ip 172.19.0.2 -container-p…

├─ 467858 /usr/bin/docker-proxy -proto tcp -host-ip 100.77.122.17 -host-port 81 -container-ip 172.19.0.2 -…

├─ 467864 /usr/bin/docker-proxy -proto tcp -host-ip 127.0.0.1 -host-port 81 -container-ip 172.19.0.2 -cont…

├─ 467870 /usr/bin/docker-proxy -proto tcp -host-ip 0.0.0.0 -host-port 443 -container-ip 172.19.0.2 -conta…

├─ 467879 /usr/bin/docker-proxy -proto tcp -host-ip :: -host-port 443 -container-ip 172.19.0.2 -container-…

├─ 468712 /usr/bin/docker-proxy -proto tcp -host-ip 100.77.122.17 -host-port 8081 -container-ip 172.21.0.4…

├─ 468720 /usr/bin/docker-proxy -proto tcp -host-ip 127.0.0.1 -host-port 8081 -container-ip 172.21.0.4 -co…

├─ 496354 /usr/bin/docker-proxy -proto tcp -host-ip 0.0.0.0 -host-port 8080 -container-ip 172.20.0.4 -cont…

├─ 496360 /usr/bin/docker-proxy -proto tcp -host-ip :: -host-port 8080 -container-ip 172.20.0.4 -container…

├─3231826 /usr/bin/docker-proxy -proto tcp -host-ip 127.0.0.1 -host-port 8096 -container-ip 172.23.0.2 -co…

├─3231907 /usr/bin/docker-proxy -proto tcp -host-ip 127.0.0.1 -host-port 8095 -container-ip 172.23.0.3 -co…

├─4031507 /usr/bin/docker-proxy -proto tcp -host-ip 100.77.122.17 -host-port 8090 -container-ip 172.25.0.2…

├─4031513 /usr/bin/docker-proxy -proto tcp -host-ip 127.0.0.1 -host-port 8090 -container-ip 172.25.0.2 -co…

├─4148312 /usr/bin/docker-proxy -proto tcp -host-ip 0.0.0.0 -host-port 25555 -container-ip 172.25.0.4 -con…

├─4148318 /usr/bin/docker-proxy -proto udp -host-ip 0.0.0.0 -host-port 25555 -container-ip 172.25.0.4 -con…

├─4148601 /usr/bin/docker-proxy -proto tcp -host-ip 0.0.0.0 -host-port 19132 -container-ip 172.25.0.3 -con…

├─4148607 /usr/bin/docker-proxy -proto udp -host-ip 0.0.0.0 -host-port 19132 -container-ip 172.25.0.3 -con…

├─4148616 /usr/bin/docker-proxy -proto tcp -host-ip 0.0.0.0 -host-port 25565 -container-ip 172.25.0.3 -con…

└─4148622 /usr/bin/docker-proxy -proto udp -host-ip 0.0.0.0 -host-port 25565 -container-ip 172.25.0.3 -con…



Des 17 19:05:53 evknz dockerd[2155]: time="2026-12-17T19:05:53.016156599+07:00" level=error msg="[resolver] fai…tIN\t A"

Des 17 19:36:53 evknz dockerd[2155]: time="2026-12-17T19:36:53.019667082+07:00" level=error msg="[resolver] fai…\t AAAA"

Des 17 19:36:57 evknz dockerd[2155]: time="2026-12-17T19:36:57.020875231+07:00" level=error msg="[resolver] fai…\t AAAA"

Des 17 19:58:20 evknz dockerd[2155]: time="2026-12-17T19:58:20.730222283+07:00" level=error msg="[resolver] fai…\t AAAA"

Des 17 20:06:53 evknz dockerd[2155]: time="2026-12-17T20:06:53.802968610+07:00" level=error msg="[resolver] fai…\t AAAA"

Des 17 20:45:27 evknz dockerd[2155]: time="2026-12-17T20:45:27.388384707+07:00" level=error msg="[resolver] fai…\t AAAA"

Des 17 20:54:53 evknz dockerd[2155]: time="2026-12-17T20:54:53.045266616+07:00" level=error msg="[resolver] fai…\t AAAA"

Des 17 21:10:57 evknz dockerd[2155]: time="2026-12-17T21:10:57.635255412+07:00" level=error msg="[resolver] fai…tIN\t A"

Des 17 21:28:21 evknz dockerd[2155]: time="2026-12-17T21:28:21.561166486+07:00" level=error msg="[resolver] fai…\t AAAA"

Des 17 21:46:53 evknz dockerd[2155]: time="2026-12-17T21:46:53.015499950+07:00" level=error msg="[resolver] fai…tIN\t A"



● cloudflared.service - Cloudflare Tunnel client

Loaded: loaded (/etc/systemd/system/cloudflared.service; enabled; preset: enabled)

Active: active (running) since Sun 2026-12-13 06:02:03 WIB; 4 days ago

Invocation: e5fbaf3264ea4ebbb0ebaf46ad4437f8

Main PID: 1471 (cloudflared)

Tasks: 12 (limit: 23036)

Memory: 58.5M (peak: 70.9M)

CPU: 19min 37.835s

CGroup: /system.slice/cloudflared.service

└─1471 /usr/bin/cloudflared --no-autoupdate tunnel run --token-file /etc/cloudflared/token



Des 17 22:06:59 evknz cloudflared[1471]: 2026-12-17T15:06:59Z ERR error="Unable to reach the origin service. T…0.1:8443

Des 17 22:06:59 evknz cloudflared[1471]: 2026-12-17T15:06:59Z ERR Request failed error="Unable to reach the origin serv…

Des 17 22:07:01 evknz cloudflared[1471]: 2026-12-17T15:07:01Z ERR error="Unable to reach the origin service. T…0.1:8443

Des 17 22:07:01 evknz cloudflared[1471]: 2026-12-17T15:07:01Z ERR Request failed error="Unable to reach the ori…ype=http

Des 17 22:07:04 evknz cloudflared[1471]: 2026-12-17T15:07:04Z ERR error="Unable to reach the origin service. T…0.1:8443

Des 17 22:07:04 evknz cloudflared[1471]: 2026-12-17T15:07:04Z ERR Request failed error="Unable to reach the origin serv…

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR error="Unable to reach the origin service. T…0.1:8443

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR Request failed error="Unable to reach the origin serv…

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR error="Unable to reach the origin service. T…0.1:8443

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR Request failed error="Unable to reach the origin serv…

Hint: Some lines were ellipsized, use -l to show in full.

INFO: [Dec 17 15:00:01.589] processing servers returned by the API total_configs=2

INFO: [Dec 17 15:00:01.589] creating new server object from API response server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:01.589] creating new server object from API response server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:01.590] finished processing server configurations duration=813.33µs

INFO: [Dec 17 15:00:01.592] finished loading configuration for server server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:01.592] finished loading configuration for server server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:01.720] configuring server environment and restoring to previous state server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:01.721] configuring server environment and restoring to previous state server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:01.722] detected server is running, re-attaching to process... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:01.723] detected server is running, re-attaching to process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:01.724] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

INFO: [Dec 17 15:00:01.724] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

INFO: [Dec 17 15:00:01.812] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:01.838] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:02.049] configuring system crons interval=1m0s subsystem=cron

INFO: [Dec 17 15:00:02.050] starting cron processes subsystem=cron

INFO: [Dec 17 15:00:02.050] limiting the number of open connections, raise the open file limit for Wings to allow more http=2304 sftp=768

INFO: [Dec 17 15:00:02.050] configuring internal webserver host_address=0.0.0.0 host_port=8443 use_auto_tls=false use_ssl=false

INFO: [Dec 17 15:00:02.051] updating server states on Panel: marking installing/restoring servers as normal

INFO: [Dec 17 15:00:02.055] sftp server listening for connections listen=0.0.0.0:2022 public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBoAsmLc8/MAnm+zScgkTcwrKr/BJnAILjNLcAG2vmiS

INFO: [Dec 17 15:00:06.072] detected server as entering a crashed state; running crash handler server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:07.043] acquired exclusive lock on power actions, processing event... action=start lock_id=dfae1e0c-f9ef-11f1-b907-088fc389a1de server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:07.043] syncing server configuration with panel server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:07.073] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:07.449] completed server preflight, starting boot process... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:07.450] releasing exclusive lock for power action action=start lock_id=dfae1e0c-f9ef-11f1-b907-088fc389a1de server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 15:00:07.450] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

INFO: [Dec 17 15:00:11.252] detected server as entering a crashed state; running crash handler server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:12.177] acquired exclusive lock on power actions, processing event... action=start lock_id=e2bd91d8-f9ef-11f1-b907-088fc389a1de server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:12.177] syncing server configuration with panel server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:12.265] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:12.366] completed server preflight, starting boot process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:12.371] releasing exclusive lock for power action action=start lock_id=e2bd91d8-f9ef-11f1-b907-088fc389a1de server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 15:00:12.372] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

INFO: [Dec 17 18:24:10.417] received signal, shutting down signal=terminated

Des 17 22:05:56 evknz cloudflared[1471]: 2026-12-17T15:05:56Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 17 22:05:56 evknz cloudflared[1471]: 2026-12-17T15:05:56Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:05:56 evknz cloudflared[1471]: 2026-12-17T15:05:56Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 17 22:06:07 evknz cloudflared[1471]: 2026-12-17T15:06:07Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:07 evknz cloudflared[1471]: 2026-12-17T15:06:07Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 dest=https://node.evdev.my.id/api/system event=0 ip=198.41.192.37 type=http

Des 17 22:06:12 evknz cloudflared[1471]: 2026-12-17T15:06:12Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:12 evknz cloudflared[1471]: 2026-12-17T15:06:12Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 17 22:06:12 evknz cloudflared[1471]: 2026-12-17T15:06:12Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:12 evknz cloudflared[1471]: 2026-12-17T15:06:12Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 17 22:06:16 evknz cloudflared[1471]: 2026-12-17T15:06:16Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:16 evknz cloudflared[1471]: 2026-12-17T15:06:16Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 dest=https://node.evdev.my.id/api/system event=0 ip=198.41.192.37 type=http

Des 17 22:06:27 evknz cloudflared[1471]: 2026-12-17T15:06:27Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:27 evknz cloudflared[1471]: 2026-12-17T15:06:27Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 17 22:06:27 evknz cloudflared[1471]: 2026-12-17T15:06:27Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:27 evknz cloudflared[1471]: 2026-12-17T15:06:27Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 17 22:06:34 evknz cloudflared[1471]: 2026-12-17T15:06:34Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:34 evknz cloudflared[1471]: 2026-12-17T15:06:34Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 dest=https://node.evdev.my.id/api/system event=0 ip=198.41.192.37 type=http

Des 17 22:06:43 evknz cloudflared[1471]: 2026-12-17T15:06:43Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=0 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:43 evknz cloudflared[1471]: 2026-12-17T15:06:43Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=0 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.63 type=http

Des 17 22:06:43 evknz cloudflared[1471]: 2026-12-17T15:06:43Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:43 evknz cloudflared[1471]: 2026-12-17T15:06:43Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 17 22:06:50 evknz cloudflared[1471]: 2026-12-17T15:06:50Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:50 evknz cloudflared[1471]: 2026-12-17T15:06:50Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 dest=https://node.evdev.my.id/api/system event=0 ip=198.41.192.37 type=http

Des 17 22:06:58 evknz cloudflared[1471]: 2026-12-17T15:06:58Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:58 evknz cloudflared[1471]: 2026-12-17T15:06:58Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 17 22:06:59 evknz cloudflared[1471]: 2026-12-17T15:06:59Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:06:59 evknz cloudflared[1471]: 2026-12-17T15:06:59Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 17 22:07:01 evknz cloudflared[1471]: 2026-12-17T15:07:01Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:07:01 evknz cloudflared[1471]: 2026-12-17T15:07:01Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=1 dest=https://node.evdev.my.id/ event=0 ip=198.41.192.37 type=http

Des 17 22:07:04 evknz cloudflared[1471]: 2026-12-17T15:07:04Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=2 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:07:04 evknz cloudflared[1471]: 2026-12-17T15:07:04Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=2 dest=https://node.evdev.my.id/favicon.ico event=0 ip=198.41.192.107 type=http

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 17 22:07:14 evknz cloudflared[1471]: 2026-12-17T15:07:14Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

evankece325@evknz:~$

Akar masalahnya sudah ketemu: cloudflared dan Docker sebenarnya hidup normal, tetapi wings.service sedang mati (failed) sejak 18:24:46 WIB.

Rangkaian kejadiannya dari log kamu sangat jelas:

Pada 18:24:10, Wings menerima sinyal stop (SIGTERM), biasanya akibat perintah systemctl restart wings atau restart layanan.

Setelah itu, Wings mencoba hidup kembali tetapi langsung crash dalam 37 ms (code=exited, status=1/FAILURE) sebelum sempat menulis apa pun ke wings.log — pola khas kegagalan saat membaca konfigurasi (misalnya salah spasi/indentasi YAML di /etc/pterodactyl/config.yml setelah tadi diedit).

Di percobaan restart ke-2 (18:24:46), systemd berhenti mencoba dengan pesan Start request repeated too quickly (kemungkinan terbatasi aturan di drop-in restart-backoff.conf).

Koreksi soal port: Dari baris log host_port=8443, Wings kamu memang berjalan di port 8443 (bukan 8080, karena 8080 dipakai container Docker lain). Jadi pengaturan cloudflared ke [http://127.0.0.1:8443](http://127.0.0.1:8443) sudah benar; banjir error connection refused itu murni karena Wings sedang mati.

1. Lihat Pesan Error Asli dari Wings
Tadi pesan error wings di journalctl terpotong karena tertutup spam log cloudflared. Pisahkan pengecekannya dan jalankan Wings dalam mode debug (aman dijalankan sekarang karena service-nya sedang mati):

Bash
sudo journalctl -u wings -n 40 --no-pager
sudo wings --debug
Perhatikan pesan error merah/fatal yang muncul (biasanya langsung menyebut baris yang salah di /etc/pterodactyl/config.yml, masalah izin file, atau port bentrok).

Jika wings --debug berhasil jalan normal (muncul log server dan tidak langsung keluar), tekan Ctrl+C untuk menghentikannya, lalu lanjut ke Langkah 2.

2. Reset Batas Restart & Hidupkan Kembali Wings
Setelah penyebab error dari Langkah 1 diperbaiki (dan jika tadi sempat mengubah port, pastikan tetap 8443, bukan 8080), bersihkan status failed systemd lalu jalankan kembali wings:

Bash
sudo systemctl reset-failed wings
sudo systemctl start wings
sudo systemctl status wings --no-pager
(Sekaligus, abaikan dulu pesan [resolver] failed ... AAAA di log Docker—itu hanya timeout pencarian DNS IPv6 biasa dan bukan penyebab node.evdev.my.id merah).

3. Verifikasi
Jalankan pengecekan endpoint:

Bash
curl -i https://node.evdev.my.id/api/system
Jika mengembalikan HTTP 401 Unauthorized (JSON authorization headers were not present), berarti cloudflared sudah kembali tersambung ke Wings dan status node di Pterodactyl Panel akan berubah menjadi hijau.

Jika sudo wings --debug masih menampilkan error, tempelkan hasil outputnya di sini agar langsung bisa dibetulkan baris yang bermasalah.

evankece325@evknz:~$ sudo journalctl -u wings -n 40 --no-pager

sudo wings --debug

Des 17 18:24:10 evknz systemd[1]: wings.service: Consumed 15.609s CPU time over 3h 24min 8.882s wall clock time, 12.5M memory peak.

Des 17 18:24:10 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:10 evknz wings[4146412]: 2026/12/17 18:24:10 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 17 18:24:10 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 17 18:24:10 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:11 evknz systemd[1]: Stopped wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:11 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:11 evknz wings[4146584]: 2026/12/17 18:24:11 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 17 18:24:11 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 17 18:24:11 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:20 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 17 18:24:20 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:20 evknz wings[4146815]: 2026/12/17 18:24:20 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 17 18:24:20 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 17 18:24:20 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:28 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 17 18:24:28 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:28 evknz wings[4146873]: 2026/12/17 18:24:28 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 17 18:24:28 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 17 18:24:28 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:29 evknz systemd[1]: Stopped wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:29 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:29 evknz wings[4147132]: 2026/12/17 18:24:29 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 17 18:24:29 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 17 18:24:29 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:38 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 17 18:24:38 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 17 18:24:38 evknz wings[4147173]: 2026/12/17 18:24:38 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 17 18:24:38 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 17 18:24:38 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:46 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 17 18:24:46 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 17 18:24:46 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:24:46 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 17 18:25:41 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 17 18:25:41 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:25:41 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 17 18:26:46 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 17 18:26:46 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 17 18:26:46 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

INFO: [Dec 17 22:10:07.856] writing log files to disk path=/var/log/pterodactyl/wings.log



____

__ Pterodactyl _____/___/_______ _______ ______

\_____\ \/\/ / / / __ / ___/

\___\ / / / / /_/ /___ /

\___/\___/___/___/___/___ /______/

/_______/ v1.13.6



Copyright © 2018 - 2026 Dane Everitt & Contributors



Website: https://pterodactyl.io

Source: https://github.com/pterodactyl/wings

License: https://github.com/pterodactyl/wings/blob/develop/LICENSE



This software is made available under the terms of the MIT license.

The above copyright notice and this permission notice shall be included

in all copies or substantial portions of the Software.



DEBUG: [Dec 17 22:10:07.856] running in debug mode

INFO: [Dec 17 22:10:07.856] loading configuration from file config_file=/etc/pterodactyl/config.yml

INFO: [Dec 17 22:10:07.856] configured wings with system timezone timezone=Etc/UTC

DEBUG: [Dec 17 22:10:07.856] ensuring root data directory exists path=/var/lib/pterodactyl

DEBUG: [Dec 17 22:10:07.856] ensuring server data directory exists path=/var/lib/pterodactyl/volumes

DEBUG: [Dec 17 22:10:07.856] ensuring temporary data directory exists path=/tmp/pterodactyl

DEBUG: [Dec 17 22:10:07.856] ensuring archive data directory exists path=/var/lib/pterodactyl/archives

DEBUG: [Dec 17 22:10:07.856] ensuring backup data directory exists path=/var/lib/pterodactyl/backups

DEBUG: [Dec 17 22:10:07.856] ensuring machine-id directory exists path=/run/wings/machine-id

INFO: [Dec 17 22:10:07.857] checking for pterodactyl system user username=pterodactyl

INFO: [Dec 17 22:10:07.857] configured system user successfully gid=982 uid=999 username=pterodactyl

INFO: [Dec 17 22:10:07.859] fetching list of servers from API

DEBUG: [Dec 17 22:10:07.859] making request to external HTTP endpoint endpoint=http://127.0.0.1:8080/api/remote/servers?page=0&per_page=50 headers=map[Accept:[application/vnd.pterodactyl.v1+json] Authorization:[(redacted)] Content-Type:[application/json] User-Agent:[Pterodactyl Wings/vv1.13.6 (id:07puufo7sMJqZLbo)]] method=GET

INFO: [Dec 17 22:10:07.907] processing servers returned by the API total_configs=2

DEBUG: [Dec 17 22:10:07.907] using 4 workerpools to instantiate server instances

INFO: [Dec 17 22:10:07.907] creating new server object from API response server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 77 dari 151
FILE-INI          : part_077_dari_151.md
KATA-GLOBAL       : #308,223 s.d. #312,821 dari 650,101 kata
SHA256-ISI        : d3bdea671351
ID-KELUAR         : [BATAS-077]  --> cocokkan dengan ID-MASUK di awal part_078_dari_151.md
BERLANJUT-KE      : part_078_dari_151.md (dimulai di kata global #312,822)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... instantiate server instances INFO: [Dec 17 22:10:07.907] creating new server object from API response server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
AWAL-BAGIAN-BARU  : "DEBUG: [Dec 17 22:10:07.907] registering event listeners: console, state, resources... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 INFO: [Dec 17 22:10:07.908] ..."
=============================================================== -->
