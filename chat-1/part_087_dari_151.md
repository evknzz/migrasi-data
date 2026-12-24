<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 87 dari 151
FILE-INI          : part_087_dari_151.md
KATA-GLOBAL       : #354,045 s.d. #358,617 dari 650,101 kata (4,573 kata)
SHA256-ISI        : 151e10004d5b
ID-MASUK          : [BATAS-086]  <-- cocokkan dengan ID-KELUAR di akhir part_086_dari_151.md
TERSAMBUNG-DARI   : part_086_dari_151.md (berakhir di kata global #354,044)
AKHIR-BAGIAN-LALU : "... error saat mulai login SSH maupun menjalankan frps/frpc—kirim saja screenshot atau teks errornya ke sini."
AWAL-BAGIAN-INI   : "Konfigurasi Inbound port rules (7) di network-relay-nsg (terpasang ke network-relay842) sudah tepat seluruhnya: SSH (22/TCP, ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Konfigurasi Inbound port rules (7) di network-relay-nsg (terpasang ke network-relay842) sudah tepat seluruhnya: SSH (22/TCP, prioritas 300), Allow-MC-Java (25565/TCP, 310), Allow-MC-Bedrock (19132/UDP, 320), dan Allow-FRP (7000/TCP, 330) semuanya aktif dengan status Allow, sementara tiga aturan bawaan (65000, 65001, 65500) tidak berubah. Tahap di Azure Portal selesai—kamu bisa langsung beralih ke terminal untuk masuk ke VM 85.211.177.143 dan mengaktifkan frps (pengaturan Budget $100 di Cost Management bisa dilakukan kapan saja setelah ini).   
image_ee6bc4.png
+ 1

Langkah berikut menggunakan Windows PowerShell untuk memasang frps di VM Azure:

Hubungkan SSH ke VM Azure. Buka PowerShell lalu jalankan perintah ini (sesuaikan lokasi file jika network-relay_key.pem tidak berada di folder Downloads). Saat muncul pertanyaan fingerprint pertama kali, ketik yes lalu tekan Enter.

PowerShell
ssh -i "$env:USERPROFILE\Downloads\network-relay_key.pem" azureuser@85.211.177.143
Jika muncul error UNPROTECTED PRIVATE KEY FILE, rapikan izin file kunci dulu lalu ulangi perintah ssh di atas:

PowerShell
icacls "$env:USERPROFILE\Downloads\network-relay_key.pem" /inheritance:r
icacls "$env:USERPROFILE\Downloads\network-relay_key.pem" /grant:r "$($env:USERNAME):(R)"
Verifikasi: Prompt terminal berubah menjadi azureuser@network-relay:~$.

Unduh dan ekstrak biner frp (linux_amd64).

Bash
sudo apt update && sudo apt install -y curl tar
FRP_URL=$(curl -fsSL https://api.github.com/repos/fatedier/frp/releases/latest | grep -oE 'https://[^"]+linux_amd64\.tar\.gz' | head -n1)
echo "Download URL: $FRP_URL"
curl -fL "$FRP_URL" -o /tmp/frp.tar.gz
sudo mkdir -p /opt/frp
sudo tar -xzf /tmp/frp.tar.gz --strip-components=1 -C /opt/frp
rm /tmp/frp.tar.gz
ls -l /opt/frp/frps /opt/frp/frpc
Verifikasi: Download URL: mencetak tautan GitHub .tar.gz dan perintah ls menampilkan /opt/frp/frps serta /opt/frp/frpc.

Buat token autentikasi acak dan salin hasilnya ke catatan sementara (token yang sama akan dipakai nanti di evknz).

Bash
openssl rand -hex 24
Verifikasi: Muncul 48 karakter acak heksadesimal.

Buat konfigurasi /etc/frp/frps.toml. Ganti GANTI_DENGAN_TOKEN_TADI dengan token hasil langkah 3 sebelum menekan Enter (allowPorts membatasi tunnel hanya pada port 25565 dan 19132).

Bash
sudo mkdir -p /etc/frp
sudo tee /etc/frp/frps.toml > /dev/null <<'EOF'
bindPort = 7000
auth.method = "token"
auth.token = "GANTI_DENGAN_TOKEN_TADI"
allowPorts = [
  { single = 25565 },
  { single = 19132 }
]
EOF
sudo chmod 600 /etc/frp/frps.toml
sudo cat /etc/frp/frps.toml
Verifikasi: Isi file menampilkan token milikmu tanpa spasi tambahan atau sisa teks GANTI_DENGAN_TOKEN_TADI.

Aktifkan frps sebagai layanan systemd.

Bash
sudo tee /etc/systemd/system/frps.service > /dev/null <<'EOF'
[Unit]
Description=frp server (Minecraft relay)
After=network.target

[Service]
Type=simple
ExecStart=/opt/frp/frps -c /etc/frp/frps.toml
Restart=on-failure
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frps
sudo systemctl status frps --no-pager
sudo ss -tulpn | grep 7000
Verifikasi: Status frps bertuliskan active (running) dan ss menampilkan proses frps mendengarkan di port 7000.

Periksa firewall internal Ubuntu (ufw).

Bash
sudo ufw status
Jika hasilnya Status: inactive, tidak perlu diubah karena penyaringan sudah ditangani network-relay-nsg. Jika ternyata active, jalankan:   
image_ee6bc4.png

Bash
sudo ufw allow 22/tcp && sudo ufw allow 7000/tcp && sudo ufw allow 25565/tcp && sudo ufw allow 19132/udp
Verifikasi: Status ufw tetap inactive, atau keempat port (22/tcp, 7000/tcp, 25565/tcp, 19132/udp) tercatat ALLOW jika ufw aktif.

Setelah frps menampilkan active (running), cukup kabari saja—atau kirim tangkapan layar/teks error jika ada langkah yang tertahan—supaya kita lanjut mengonfigurasi frpc di server rumah evknz dan mengarahkan record A play.evdev.my.id (DNS only) di Cloudflare.

azureuser@network-relay:~$ sudo apt update && sudo apt install -y curl tar

FRP_URL=$(curl -fsSL https://api.github.com/repos/fatedier/frp/releases/latest | grep -oE 'https://[^"]+linux_amd64\.tar\.gz' | head -n1)

echo "Download URL: $FRP_URL"

curl -fL "$FRP_URL" -o /tmp/frp.tar.gz

sudo mkdir -p /opt/frp

sudo tar -xzf /tmp/frp.tar.gz --strip-components=1 -C /opt/frp

rm /tmp/frp.tar.gz

ls -l /opt/frp/frps /opt/frp/frpc

Hit:1 http://azure.archive.ubuntu.com/ubuntu noble InRelease

Get:2 http://azure.archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]

Get:3 http://azure.archive.ubuntu.com/ubuntu noble-backports InRelease [126 kB]

Get:4 http://azure.archive.ubuntu.com/ubuntu noble-security InRelease [126 kB]

Get:5 http://azure.archive.ubuntu.com/ubuntu noble/universe amd64 Packages [15.0 MB]

Get:6 http://azure.archive.ubuntu.com/ubuntu noble/universe Translation-en [5982 kB]

Get:7 http://azure.archive.ubuntu.com/ubuntu noble/universe amd64 Components [3871 kB]

Get:8 http://azure.archive.ubuntu.com/ubuntu noble/universe amd64 c-n-f Metadata [301 kB]

Get:9 http://azure.archive.ubuntu.com/ubuntu noble/multiverse amd64 Packages [269 kB]

Get:10 http://azure.archive.ubuntu.com/ubuntu noble/multiverse Translation-en [118 kB]

Get:11 http://azure.archive.ubuntu.com/ubuntu noble/multiverse amd64 Components [35.0 kB]

Get:12 http://azure.archive.ubuntu.com/ubuntu noble/multiverse amd64 c-n-f Metadata [8328 B]

Get:13 http://azure.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages [1554 kB]

Get:14 http://azure.archive.ubuntu.com/ubuntu noble-updates/main Translation-en [331 kB]

Get:15 http://azure.archive.ubuntu.com/ubuntu noble-updates/main amd64 Components [189 kB]

Get:16 http://azure.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages [1761 kB]

Get:17 http://azure.archive.ubuntu.com/ubuntu noble-updates/universe Translation-en [365 kB]

Get:18 http://azure.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Components [389 kB]

Get:19 http://azure.archive.ubuntu.com/ubuntu noble-updates/universe amd64 c-n-f Metadata [34.9 kB]

Get:20 http://azure.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Packages [50.7 kB]

Get:21 http://azure.archive.ubuntu.com/ubuntu noble-updates/multiverse Translation-en [14.9 kB]

Get:22 http://azure.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Components [940 B]

Get:23 http://azure.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 c-n-f Metadata [656 B]

Get:24 http://azure.archive.ubuntu.com/ubuntu noble-backports/main amd64 Packages [40.6 kB]

Get:25 http://azure.archive.ubuntu.com/ubuntu noble-backports/main Translation-en [9172 B]

Get:26 http://azure.archive.ubuntu.com/ubuntu noble-backports/main amd64 Components [5760 B]

Get:27 http://azure.archive.ubuntu.com/ubuntu noble-backports/main amd64 c-n-f Metadata [368 B]

Get:28 http://azure.archive.ubuntu.com/ubuntu noble-backports/universe amd64 Packages [31.2 kB]

Get:29 http://azure.archive.ubuntu.com/ubuntu noble-backports/universe Translation-en [18.6 kB]

Get:30 http://azure.archive.ubuntu.com/ubuntu noble-backports/universe amd64 Components [12.6 kB]

Get:31 http://azure.archive.ubuntu.com/ubuntu noble-backports/universe amd64 c-n-f Metadata [1588 B]

Get:32 http://azure.archive.ubuntu.com/ubuntu noble-backports/restricted amd64 Components [212 B]

Get:33 http://azure.archive.ubuntu.com/ubuntu noble-backports/restricted amd64 c-n-f Metadata [116 B]

Get:34 http://azure.archive.ubuntu.com/ubuntu noble-backports/multiverse amd64 Packages [748 B]

Get:35 http://azure.archive.ubuntu.com/ubuntu noble-backports/multiverse Translation-en [340 B]

Get:36 http://azure.archive.ubuntu.com/ubuntu noble-backports/multiverse amd64 Components [212 B]

Get:37 http://azure.archive.ubuntu.com/ubuntu noble-backports/multiverse amd64 c-n-f Metadata [116 B]

Get:38 http://azure.archive.ubuntu.com/ubuntu noble-security/main amd64 Packages [1316 kB]

Get:39 http://azure.archive.ubuntu.com/ubuntu noble-security/main Translation-en [261 kB]

Get:40 http://azure.archive.ubuntu.com/ubuntu noble-security/main amd64 Components [55.1 kB]

Get:41 http://azure.archive.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1292 kB]

Get:42 http://azure.archive.ubuntu.com/ubuntu noble-security/universe Translation-en [275 kB]

Get:43 http://azure.archive.ubuntu.com/ubuntu noble-security/universe amd64 Components [76.9 kB]

Get:44 http://azure.archive.ubuntu.com/ubuntu noble-security/universe amd64 c-n-f Metadata [24.2 kB]

Get:45 http://azure.archive.ubuntu.com/ubuntu noble-security/multiverse amd64 Packages [54.3 kB]

Get:46 http://azure.archive.ubuntu.com/ubuntu noble-security/multiverse Translation-en [13.5 kB]

Get:47 http://azure.archive.ubuntu.com/ubuntu noble-security/multiverse amd64 Components [208 B]

Get:48 http://azure.archive.ubuntu.com/ubuntu noble-security/multiverse amd64 c-n-f Metadata [468 B]

Fetched 34.2 MB in 4s (8632 kB/s)

Reading package lists... Done

Building dependency tree... Done

Reading state information... Done

34 packages can be upgraded. Run 'apt list --upgradable' to see them.

Reading package lists... Done

Building dependency tree... Done

Reading state information... Done

tar is already the newest version (1.35+dfsg-3ubuntu0.5).

tar set to manually installed.

The following additional packages will be installed:

libcurl3t64-gnutls libcurl4t64

The following packages will be upgraded:

curl libcurl3t64-gnutls libcurl4t64

3 upgraded, 0 newly installed, 0 to remove and 31 not upgraded.

Need to get 908 kB of archives.

After this operation, 0 B of additional disk space will be used.

Get:1 http://azure.archive.ubuntu.com/ubuntu noble-security/main amd64 curl amd64 8.5.0-2ubuntu10.17 [226 kB]

Get:2 http://azure.archive.ubuntu.com/ubuntu noble-security/main amd64 libcurl4t64 amd64 8.5.0-2ubuntu10.17 [345 kB]

Get:3 http://azure.archive.ubuntu.com/ubuntu noble-security/main amd64 libcurl3t64-gnutls amd64 8.5.0-2ubuntu10.17 [337 kB]

Fetched 908 kB in 0s (14.7 MB/s)

(Reading database ... 79772 files and directories currently installed.)

Preparing to unpack .../curl_8.5.0-2ubuntu10.17_amd64.deb ...

Unpacking curl (8.5.0-2ubuntu10.17) over (8.5.0-2ubuntu10.16) ...

Preparing to unpack .../libcurl4t64_8.5.0-2ubuntu10.17_amd64.deb ...

Unpacking libcurl4t64:amd64 (8.5.0-2ubuntu10.17) over (8.5.0-2ubuntu10.16) ...

Preparing to unpack .../libcurl3t64-gnutls_8.5.0-2ubuntu10.17_amd64.deb ...

Unpacking libcurl3t64-gnutls:amd64 (8.5.0-2ubuntu10.17) over (8.5.0-2ubuntu10.16) ...

Setting up libcurl4t64:amd64 (8.5.0-2ubuntu10.17) ...

Setting up libcurl3t64-gnutls:amd64 (8.5.0-2ubuntu10.17) ...

Setting up curl (8.5.0-2ubuntu10.17) ...

Processing triggers for man-db (2.12.0-4build2) ...

Processing triggers for libc-bin (2.39-0ubuntu8.13) ...

Scanning processes...

Scanning candidates...

Scanning linux images...



Running kernel seems to be up-to-date.



Restarting services...

systemctl restart packagekit.service



No containers need to be restarted.



No user sessions are running outdated binaries.



No VM guests are running outdated hypervisor (qemu) binaries on this host.

Download URL: https://github.com/fatedier/frp/releases/download/v0.72.1/frp_0.72.1_linux_amd64.tar.gz

% Total % Received % Xferd Average Speed Time Time Time Current

Dload Upload Total Spent Left Speed

0 0 0 0 0 0 0 0 --:--:-- --:--:-- --:--:-- 0

100 13.8M 100 13.8M 0 0 13.0M 0 0:00:01 0:00:01 --:--:-- 533M

-rwxr-xr-x 1 1001 1001 17465506 Dec 11 16:13 /opt/frp/frpc

-rwxr-xr-x 1 1001 1001 21328034 Dec 11 16:13 /opt/frp/frps

azureuser@network-relay:~$ openssl rand -hex 24

7a0a0af6d1d5f7f40fb976f656655449a6a893d234a15a96

azureuser@network-relay:~$ sudo mkdir -p /etc/frp

sudo tee /etc/frp/frps.toml > /dev/null <<'EOF'

bindPort = 7000

auth.method = "token"

auth.token = "7a0a0af6d1d5f7f40fb976f656655449a6a893d234a15a96"

allowPorts = [

{ single = 25565 },

{ single = 19132 }

]

EOF

sudo chmod 600 /etc/frp/frps.toml

sudo cat /etc/frp/frps.toml

bindPort = 7000

auth.method = "token"

auth.token = "7a0a0af6d1d5f7f40fb976f656655449a6a893d234a15a96"

allowPorts = [

{ single = 25565 },

{ single = 19132 }

]

azureuser@network-relay:~$ sudo tee /etc/systemd/system/frps.service > /dev/null <<'EOF'

[Unit]

Description=frp server (Minecraft relay)

After=network.target



[Service]

Type=simple

ExecStart=/opt/frp/frps -c /etc/frp/frps.toml

Restart=on-failure

RestartSec=5

LimitNOFILE=65536



[Install]

WantedBy=multi-user.target

EOF



sudo systemctl daemon-reload

sudo systemctl enable --now frps

sudo systemctl status frps --no-pager

sudo ss -tulpn | grep 7000

Created symlink /etc/systemd/system/multi-user.target.wants/frps.service → /etc/systemd/system/frps.service.

● frps.service - frp server (Minecraft relay)

Loaded: loaded (/etc/systemd/system/frps.service; enabled; preset: enabled)

Active: active (running) since Fri 2026-12-18 07:30:48 UTC; 26ms ago

Main PID: 2190 (frps)

Tasks: 6 (limit: 532)

Memory: 2.6M (peak: 2.6M)

CPU: 23ms

CGroup: /system.slice/frps.service

└─2190 /opt/frp/frps -c /etc/frp/frps.toml



Dec 18 07:30:48 network-relay systemd[1]: Started frps.service - frp server (Minecraft relay).

Dec 18 07:30:48 network-relay frps[2190]: 2026-12-18 07:30:48.668 [I] [frps/root.go:115] frps uses config file:…rps.toml

Dec 18 07:30:48 network-relay frps[2190]: 2026-12-18 07:30:48.705 [I] [server/service.go:249] frps tcp listen o…0.0:7000

Dec 18 07:30:48 network-relay frps[2190]: 2026-12-18 07:30:48.705 [I] [frps/root.go:124] frps started successfully

Hint: Some lines were ellipsized, use -l to show in full.

tcp LISTEN 0 4096 *:7000 *:* users:(("frps",pid=2190,fd=3))

azureuser@network-relay:~$ sudo ufw status

Status: inactive

azureuser@network-relay:~$

Sisi Azure beres tanpa hambatan: frps v0.72.1 sudah active (running), mendengar di 0.0.0.0:7000 dengan pemakaian RAM hanya 2.6M, dan ufw dalam keadaan inactive sehingga penyaringan port sepenuhnya rapi di NSG Azure (network-relay-nsg).

(Catatan kecil keamanan: karena token 7a0a0af6d1d5f7f40fb976f656655449a6a893d234a15a96 sudah sempat tampil di obrolan ini, pakai dulu saja supaya instalasi cepat jalan—setelah semuanya terbukti normal, kamu bisa menggantinya kapan saja dengan openssl rand -hex 24 baru di /etc/frp/frps.toml dan /etc/frp/frpc.toml lalu restart frps dan frpc.)

Sekarang biarkan sesi SSH Azure terbuka (atau keluar dengan exit), lalu masuk ke terminal server rumah evknz untuk memasang frpc.

1. Pasang & Aktifkan frpc di Server evknz
Cek alamat bind Velocity dan Geyser di evknz:

Bash
sudo ss -tulpn | grep -E '25565|19132'
Perhatikan kolom Local Address:

Jika tertulis 0.0.0.0, *, atau 127.0.0.1, pakai 127.0.0.1 pada localIP di langkah 3 (paling aman karena tidak terpengaruh saat IP Wi-Fi kost berubah).

Jika alokasi Pterodactyl/Docker mengikat langsung ke IP Wi-Fi (misalnya 192.168.x.x), sesuaikan localIP ke IP tersebut—dan perlu diingat bila homelab-sync-ip.sh nanti mengubah IP itu lagi, localIP di frpc.toml juga harus ikut diperbarui (atau ubah alokasi binding Docker ke 0.0.0.0).

Jika ternyata belum muncul apa pun, pastikan server Velocity/Geyser sedang menyala di Pterodactyl dulu.

Verifikasi: TCP 25565 dan UDP 19132 terlihat aktif di keluaran ss.

Unduh biner frp versi yang sama persis (v0.72.1, linux_amd64):

Bash
sudo apt update && sudo apt install -y curl tar
curl -fL https://github.com/fatedier/frp/releases/download/v0.72.1/frp_0.72.1_linux_amd64.tar.gz -o /tmp/frp.tar.gz
sudo mkdir -p /opt/frp
sudo tar -xzf /tmp/frp.tar.gz --strip-components=1 -C /opt/frp
rm /tmp/frp.tar.gz
ls -l /opt/frp/frpc
Verifikasi: File biner /opt/frp/frpc tampil tanpa error.

Buat konfigurasi /etc/frp/frpc.toml (ganti 127.0.0.1 hanya jika hasil langkah 1 mengikat ke IP spesifik selain 0.0.0.0/*/127.0.0.1):

Bash
sudo mkdir -p /etc/frp
sudo tee /etc/frp/frpc.toml > /dev/null <<'EOF'
serverAddr = "85.211.177.143"
serverPort = 7000
auth.method = "token"
auth.token = "7a0a0af6d1d5f7f40fb976f656655449a6a893d234a15a96"

[[proxies]]
name = "mc-java"
type = "tcp"
localIP = "127.0.0.1"
localPort = 25565
remotePort = 25565

[[proxies]]
name = "mc-bedrock"
type = "udp"
localIP = "127.0.0.1"
localPort = 19132
remotePort = 19132
EOF
sudo chmod 600 /etc/frp/frpc.toml
Verifikasi: File tersimpan dengan izin 600 dan isi auth.token identik dengan /etc/frp/frps.toml di Azure.

Jalankan frpc otomatis via systemd:

Bash
sudo tee /etc/systemd/system/frpc.service > /dev/null <<'EOF'
[Unit]
Description=frp client (Minecraft relay to Azure)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/opt/frp/frpc -c /etc/frp/frpc.toml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frpc
sleep 2
sudo journalctl -u frpc -n 20 --no-pager
Verifikasi: Log menampilkan login to server success, [mc-java] start proxy success, dan [mc-bedrock] start proxy success.

Pastikan kedua port relay sudah terbuka di sisi VM Azure. Jalankan di terminal SSH Azure:

Bash
sudo ss -tulpn | grep -E '25565|19132'
Verifikasi: frps aktif mendengar di TCP 25565 dan UDP 19132.

2. Arahkan play.evdev.my.id di Cloudflare
Buka dashboard Cloudflare untuk evdev.my.id → DNS → Records.

Hapus record CNAME play lama (jika masih ada), lalu buat/ubah record berikut:

Type: A

Name: play

IPv4 address: 85.211.177.143

Proxy status: DNS only (ikon awan abu-abu — jangan diaktifkan oranye karena Cloudflare proxy memutus trafik Minecraft non-HTTP/UDP)

Uji koneksi langsung:

Minecraft Java: play.evdev.my.id (tanpa port)

Minecraft Bedrock: play.evdev.my.id port 19132

Begitu keduanya berhasil masuk, hapus record SRV _minecraft._tcp.play lama di Cloudflare lalu hentikan layanan playit.gg. (Biarkan PROXY protocol tetap nonaktif agar akses langsung lewat Tailscale 100.77.122.17:25565 tetap jalan mulus.)

Kelebihan pola ini untuk setup evknz di Wi-Fi kost: frpc membuka koneksi keluar ke Azure, jadi meskipun IP Wi-Fi berubah, tunnel akan tersambung ulang otomatis tanpa perlu port forwarding di router.

Tempelkan hasil sudo ss -tulpn | grep -E '25565|19132' dan log journalctl -u frpc -n 20 --no-pager dari evknz kalau sudah dijalankan—terutama kalau localIP mengikat ke IP khusus atau muncul kendala koneksi.

evankece325@evknz:~$ sudo ss -tulpn | grep -E '25565|19132'

[sudo: authenticate] Password:

udp UNCONN 0 0 0.0.0.0:19132 0.0.0.0:* users:(("docker-proxy",pid=499539,fd=8))

udp UNCONN 0 0 0.0.0.0:25565 0.0.0.0:* users:(("docker-proxy",pid=499557,fd=8))

tcp LISTEN 0 4096 0.0.0.0:19132 0.0.0.0:* users:(("docker-proxy",pid=499533,fd=8))

tcp LISTEN 0 4096 0.0.0.0:25565 0.0.0.0:* users:(("docker-proxy",pid=499546,fd=8))

evankece325@evknz:~$

Keluaran ss sudah ideal: port 25565/TCP (Java/Velocity) dan 19132/UDP (Bedrock/Geyser) sama-sama mengikat ke 0.0.0.0 lewat docker-proxy. Artinya, localIP = "127.0.0.1" aman dipakai, tidak terpengaruh saat IP Wi-Fi kost berubah, dan tidak terblokir aturan ufw karena trafik lokal berjalan di antarmuka loopback. Munculnya 25565/UDP dan 19132/TCP hanya bawaan alokasi port Docker/Pterodactyl sehingga tidak perlu ikut diteruskan di frpc.

Jalankan langkah berikut langsung di terminal evknz yang sedang terbuka:

Unduh dan ekstrak biner frp v0.72.1 (linux_amd64):

Bash
sudo apt update && sudo apt install -y curl tar
curl -fL https://github.com/fatedier/frp/releases/download/v0.72.1/frp_0.72.1_linux_amd64.tar.gz -o /tmp/frp.tar.gz
sudo mkdir -p /opt/frp
sudo tar -xzf /tmp/frp.tar.gz --strip-components=1 -C /opt/frp
rm /tmp/frp.tar.gz
ls -l /opt/frp/frpc
Verifikasi: Terminal menampilkan file biner /opt/frp/frpc tanpa pesan error.

Buat konfigurasi /etc/frp/frpc.toml:

Bash
sudo mkdir -p /etc/frp
sudo tee /etc/frp/frpc.toml > /dev/null <<'EOF'
serverAddr = "85.211.177.143"
serverPort = 7000
auth.method = "token"
auth.token = "7a0a0af6d1d5f7f40fb976f656655449a6a893d234a15a96"

[[proxies]]
name = "mc-java"
type = "tcp"
localIP = "127.0.0.1"
localPort = 25565
remotePort = 25565

[[proxies]]
name = "mc-bedrock"
type = "udp"
localIP = "127.0.0.1"
localPort = 19132
remotePort = 19132
EOF
sudo chmod 600 /etc/frp/frpc.toml
Verifikasi: Jalankan sudo cat /etc/frp/frpc.toml dan pastikan serverAddr, auth.token, serta port 25565 (TCP) dan 19132 (UDP) tersimpan utuh tanpa baris yang terpotong.

Aktifkan frpc otomatis via systemd dan periksa log koneksi:

Bash
sudo tee /etc/systemd/system/frpc.service > /dev/null <<'EOF'
[Unit]
Description=frp client (Minecraft relay to Azure)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/opt/frp/frpc -c /etc/frp/frpc.toml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frpc
sleep 2
sudo journalctl -u frpc -n 20 --no-pager
Verifikasi: Log menampilkan login to server success, [mc-java] start proxy success, dan [mc-bedrock] start proxy success.

Pastikan port relay sudah aktif di VM Azure (network-relay):

Bash
sudo ss -tulpn | grep -E '25565|19132'
Verifikasi: Proses frps terlihat aktif mendengarkan di TCP 25565 dan UDP 19132.

Pindahkan DNS Cloudflare lalu uji koneksi Minecraft:
Buka Cloudflare evdev.my.id → DNS → Records, hapus record CNAME play lama jika masih ada, lalu buat/ubah record A dengan Name play, IPv4 address 85.211.177.143, dan Proxy status DNS only (ikon awan abu-abu).
Verifikasi: Klien Minecraft Java dapat masuk ke play.evdev.my.id (tanpa port) dan Minecraft Bedrock dapat masuk ke play.evdev.my.id port 19132. Setelah keduanya lolos uji, hapus record SRV _minecraft._tcp.play lama dan matikan playit.gg.

Tempelkan hasil sudo journalctl -u frpc -n 20 --no-pager dari evknz ke sini supaya kita pastikan tunnel sudah tersambung bersih—atau langsung kita telusuri jika ada baris error.

evankece325@evknz:~$ sudo tee /etc/systemd/system/frpc.service > /dev/null <<'EOF'

[Unit]

Description=frp client (Minecraft relay to Azure)

After=network-online.target

Wants=network-online.target



[Service]

Type=simple

ExecStart=/opt/frp/frpc -c /etc/frp/frpc.toml

Restart=always

RestartSec=5



[Install]

WantedBy=multi-user.target

EOF



sudo systemctl daemon-reload

sudo systemctl enable --now frpc

sleep 2

sudo journalctl -u frpc -n 20 --no-pager

Created symlink '/etc/systemd/system/multi-user.target.wants/frpc.service' → '/etc/systemd/system/frpc.service'.

Des 18 14:34:02 evknz systemd[1]: Started frpc.service - frp client (Minecraft relay to Azure).

Des 18 14:34:02 evknz frpc[567226]: 2026-12-18 14:34:02.499 [I] [sub/root.go:194] start frpc service for config file [/etc/frp/frpc.toml] with aggregated configuration

Des 18 14:34:02 evknz frpc[567226]: 2026-12-18 14:34:02.499 [I] [client/service.go:369] try to connect to server...

Des 18 14:34:02 evknz frpc[567226]: 2026-12-18 14:34:02.598 [I] [client/service.go:389] [205870baf2f70a18] login to server success, get run id [205870baf2f70a18]

Des 18 14:34:02 evknz frpc[567226]: 2026-12-18 14:34:02.598 [I] [proxy/proxy_manager.go:218] [205870baf2f70a18] proxy added: [mc-bedrock mc-java]

Des 18 14:34:02 evknz frpc[567226]: 2026-12-18 14:34:02.631 [I] [client/control.go:174] [205870baf2f70a18] [mc-bedrock] start proxy success

Des 18 14:34:02 evknz frpc[567226]: 2026-12-18 14:34:02.631 [I] [client/control.go:174] [205870baf2f70a18] [mc-java] start proxy success

Des 18 14:34:03 evknz frpc[567226]: 2026-12-18 14:34:03.131 [I] [proxy/udp.go:90] [205870baf2f70a18] [mc-bedrock] incoming a new work connection for udp proxy, 85.211.177.143:7000

evankece325@evknz:~$

Tunnel frpc di evknz sudah tersambung penuh ke VM Azure network-relay (85.211.177.143): baris login to server success selesai dalam 99 ms (termasuk handshake dan autentikasi), kedua proxy (mc-java dan mc-bedrock) berstatus start proxy success, dan baris incoming a new work connection for udp proxy adalah perilaku normal frp saat menyiapkan jalur penerusan UDP.

Lanjutkan lima langkah akhir berikut untuk memindahkan trafik play.evdev.my.id ke Azure:

Pastikan port relay aktif di VM Azure (network-relay)
Jalankan perintah berikut di terminal SSH Azure:

Bash
sudo ss -tulpn | grep -E '25565|19132'
Verifikasi: Proses frps terlihat aktif mendengarkan di TCP 25565 dan UDP 19132.

Perbarui record DNS play.evdev.my.id di Cloudflare
Buka dashboard Cloudflare domain evdev.my.id → DNS → Records. Hapus record CNAME play lama jika masih ada, lalu ubah atau buat record berikut (biarkan record SRV lama sementara sampai pengujian di langkah 3 lolos agar tidak ada gangguan bila perlu kembali):

Type: A

Name: play

IPv4 address: 85.211.177.143

Proxy status: DNS only (ikon awan abu-abu — wajib nonaktif karena proxy oranye Cloudflare tidak meneruskan trafik game TCP/UDP)

TTL: Auto

Setelah tersimpan, cek propagasi DNS dari Windows PowerShell di laptop:

PowerShell
ipconfig /flushdns
Resolve-DnsName play.evdev.my.id
Test-NetConnection 85.211.177.143 -Port 25565
Verifikasi: Resolve-DnsName mengembalikan 85.211.177.143 dan Test-NetConnection menampilkan TcpTestSucceeded : True.

Uji koneksi dari Minecraft Java dan Bedrock

Minecraft Java: sambungkan ke play.evdev.my.id (tanpa port). Jika record SRV lama masih sempat ter-cache oleh ISP/klien, uji langsung ke 85.211.177.143 dulu untuk memastikan relay Azure bekerja.

Minecraft Bedrock: sambungkan ke play.evdev.my.id dengan port 19132 (atau 85.211.177.143 port 19132).

Verifikasi: MOTD server muncul dan pemain bisa masuk ke dunia game tanpa error timeout di kedua edisi. (Jika gagal, pantau log real-time di evknz dengan sudo journalctl -u frpc -f saat mencoba masuk.)

Hapus jalur lama (SRV dan playit.gg) setelah pengujian lolos

Di Cloudflare evdev.my.id → DNS → Records, hapus record SRV _minecraft._tcp.play lama agar klien Java tidak lagi dialihkan ke alamat playit.gg.

Di terminal evknz, cek dan matikan layanan playit.gg jika masih berjalan (baik via systemd, container Docker, atau sesi background):

Bash
systemctl list-units --type=service | grep -i playit
docker ps | grep -i playit
Lalu hentikan dan nonaktifkan unit yang ditemukan (misalnya sudo systemctl disable --now playit).

Verifikasi: Record SRV _minecraft._tcp.play sudah tidak ada di daftar DNS Cloudflare, tidak ada proses playit yang aktif di evknz, dan koneksi Java/Bedrock ke play.evdev.my.id tetap berjalan lancar.

Langkah lanjutan yang disarankan (setelah server stabil)

Rotasi token frp: karena token saat ini sudah sempat tertulis di riwayat chat, buat token baru di Azure dengan openssl rand -hex 24, ganti nilai auth.token di /etc/frp/frps.toml (Azure) dan /etc/frp/frpc.toml (evknz), lalu jalankan sudo systemctl restart frps dan sudo systemctl restart frpc.

Pasang pengingat biaya Azure: buka Cost Management + Billing → Budgets → Add di Azure Portal, buat budget tahunan 100 dengan peringatan email di ambang 50%, 80%, dan 90% untuk memantau biaya IP publik statis serta trafik egress di atas kuota gratis 100 GB/bulan.

(Catatan: selama PROXY protocol dibiarkan nonaktif, semua pemain yang masuk melalui Azure akan tercatat dengan IP 127.0.0.1 di log Velocity, dan akses langsung lewat Tailscale 100.77.122.17:25565 tetap bisa digunakan tanpa kendala.)

Kalau hasil Test-NetConnection mengembalikan False atau salah satu edisi Minecraft gagal masuk setelah record DNS diperbarui, tempelkan keluaran sudo ss -tulpn | grep -E '25565|19132' dari Azure, hasil Resolve-DnsName, atau potongan log frpc saat dicoba koneksi.

trplmc : pakai domain

trpl mc : pakai ip vm azure langsung

Hasil pengujian ini langsung memastikan bahwa seluruh jalur server dan relay sudah normal: entri trpl mc (IP VM Azure langsung 85.211.177.143) sudah menampilkan A Velocity Server, 0/500, dan bar sinyal hijau. Artinya NSG Azure (25565/TCP), frps, frpc di evknz, serta Velocity berjalan sempurna.   
image_ee5d1f.png
+ 2

Masalah pada trplmc (Can't connect to server) murni berada di pengaturan DNS play.evdev.my.id atau cache DNS lokal. Penyebab paling sering ada dua:   
image_eed922.png

Record SRV lama (_minecraft._tcp.play) masih aktif: Klien Minecraft Java selalu memprioritaskan record SRV di atas record A, sehingga koneksi langsung dialihkan ke alamat playit.gg yang lama/mati walaupun record A sudah menunjuk ke Azure.

Status Proxy Cloudflare masih oranye (Proxied), masih ada record CNAME lama, atau hasil DNS lama masih tersimpan di cache Windows/ISP.

Ikuti langkah berikut secara berurutan untuk langsung menemukan dan memperbaikinya:

Cek apakah record A dan SRV yang terbaca oleh Windows sudah benar.
Buka Windows PowerShell lalu jalankan perintah ini:

PowerShell
ipconfig /flushdns
Resolve-DnsName play.evdev.my.id -Type A
Resolve-DnsName _minecraft._tcp.play.evdev.my.id -Type SRV
Bandingkan juga dengan DNS Cloudflare secara langsung (untuk membedakan salah setting di Cloudflare vs cache DNS ISP):

PowerShell
Resolve-DnsName play.evdev.my.id -Type A -Server 1.1.1.1
Resolve-DnsName _minecraft._tcp.play.evdev.my.id -Type SRV -Server 1.1.1.1
Verifikasi: Perintah -Type A harus mengembalikan 85.211.177.143 (bukan IP Cloudflare seperti 104.21.x.x / 172.67.x.x), dan perintah -Type SRV harus kosong/error (DNS name does not exist). Jika -Type SRV masih memunculkan alamat lama (misalnya playit.gg), itulah penyebab utamanya.   
image_ee5d1f.png

Rapikan record DNS di Cloudflare (evdev.my.id → DNS → Records).

Hapus record SRV _minecraft._tcp.play jika masih ada.

Hapus record CNAME play lama jika masih ada.

Pastikan hanya ada satu record A untuk subdomain play:

Type: A

Name: play

IPv4 address: 85.211.177.143   
image_ee5d1f.png

Proxy status: DNS only (ikon awan abu-abu, bukan oranye — proxy oranye memblokir trafik TCP Minecraft 25565)

TTL: Auto

Verifikasi: Di daftar DNS Cloudflare hanya tersisa satu entri play bertipe A berawan abu-abu ke 85.211.177.143, tanpa entri SRV _minecraft._tcp.play maupun CNAME play.

Pastikan penulisan alamat di entri trplmc sudah tepat, lalu uji ulang.
Di menu Multiplayer Minecraft, klik baris trplmc → Edit. Pastikan kolom Server Address berisi persis play.evdev.my.id (tanpa spasi, tanpa http://, dan tanpa :port lama dari playit.gg). Simpan, jalankan kembali ipconfig /flushdns di PowerShell, tunggu 1–2 menit bila baru mengubah Cloudflare, lalu klik Refresh di Minecraft.
Verifikasi: Entri trplmc berubah dari Can't connect to server menjadi A Velocity Server (0/500, sinyal hijau) sama seperti trpl mc.   
image_eed922.png

Atasi jika hasil -Server 1.1.1.1 sudah benar tetapi tanpa -Server masih salah.
Kondisi itu berarti router/ISP masih menyimpan cache DNS lama. Tunggu beberapa menit sampai masa berlaku cache (TTL) habis, atau ubah sementara pengaturan DNS IPv4 di adapter Wi-Fi/Ethernet Windows ke 1.1.1.1 (alternate 8.8.8.8) lalu jalankan ipconfig /flushdns lagi.
Verifikasi: Perintah Resolve-DnsName play.evdev.my.id -Type A (tanpa -Server 1.1.1.1) sudah menampilkan 85.211.177.143.   
image_ee5d1f.png

Jika setelah record SRV dihapus trplmc masih menampilkan Can't connect to server, tempelkan hasil keluaran perintah Resolve-DnsName di atas atau kirim tangkapan layar daftar DNS Records Cloudflare untuk evdev.my.id agar langsung kelihatan titik yang masih menahan.   
image_eed922.png

Penyebab trplmc masih gagal tersambung sudah terlihat di tangkapan layar Cloudflare: record play.evdev.my.id sebenarnya sudah tepat (A → 85.211.177.143, DNS only), tetapi di baris paling bawah masih ada record SRV _minecraft._tcp.... yang mengarah ke 5 32912 cheerleader-circa.t.... Klien Minecraft Java selalu memprioritaskan record SRV di atas record A, sehingga koneksi ke play.evdev.my.id dialihkan ke port 32912 pada alamat tunnel lama tersebut dan tidak menyentuh VM Azure 85.211.177.143 port 25565.   
image_eed922.png
+ 2

Seluruh 8 record Tunnel yang mengarah ke web node trpl (evdev.my.id, file, mcupdater, nginx, node, panel, status, dan www) sudah benar untuk homelab/website dan tidak perlu diubah.   
image_eedc88.jpg

Ikuti langkah berikut untuk membereskannya:

Periksa nama lengkap dan hapus record SRV lama.
Pada halaman DNS → Records yang sedang terbuka, klik Edit di baris paling bawah (_minecraft._tcp...., tipe SRV, isi 5 32912 cheerleader-circa.t...). Pastikan namanya adalah _minecraft._tcp.play (jika memang itu), lalu klik Delete dan konfirmasi penghapusan.
Verifikasi: Baris SRV _minecraft._tcp.play sudah hilang dari tabel DNS, sedangkan baris play.evdev.my.id (A → 85.211.177.143, DNS only) tetap ada. (Kalau ternyata nama lengkapnya bukan play melainkan mc, berarti masalah pada trplmc berasal dari cache DNS atau salah ketik alamat di Minecraft.)

Tentukan nasib record mc.evdev.my.id (opsional).
Record mc.evdev.my.id (CNAME → cheerleader-refusal.tun.ply.gg, DNS only) adalah sisa tunnel lama dan tidak memengaruhi play.evdev.my.id. Biarkan sementara jika masih dipakai untuk koneksi lama, atau hapus sekalian (bisa juga diubah menjadi A → 85.211.177.143 dengan DNS only) bila sudah sepenuhnya pindah ke Azure.
Verifikasi: Tabel DNS Cloudflare hanya memuat record yang memang masih ingin kamu gunakan, tanpa menyentuh 8 baris Tunnel.

Bersihkan cache DNS lokal dan pastikan resolusi sudah bersih.
Tunggu sekitar 30–60 detik setelah record SRV dihapus, lalu jalankan perintah ini di Windows PowerShell:

PowerShell
ipconfig /flushdns
Resolve-DnsName play.evdev.my.id -Type A
Resolve-DnsName _minecraft._tcp.play.evdev.my.id -Type SRV -Server 1.1.1.1
Verifikasi: Perintah -Type A mengembalikan 85.211.177.143, sedangkan perintah -Type SRV -Server 1.1.1.1 mengembalikan pesan error tidak ditemukan (DNS name does not exist). Jika -Type A tanpa -Server masih mengembalikan IP lama, berarti router/ISP masih menahan cache DNS—tunggu beberapa menit atau ubah sementara DNS adapter Windows ke 1.1.1.1.

Pastikan penulisan alamat di trplmc, lalu uji ulang Java & Bedrock.
Di menu Multiplayer Minecraft Java, klik trplmc → Edit dan pastikan kolom Server Address tertulis persis play.evdev.my.id (tanpa spasi dan tanpa :port lama), kemudian klik Refresh. Uji juga masuk dari Minecraft Bedrock ke play.evdev.my.id port 19132.
Verifikasi: Entri trplmc berubah dari Can't connect to server menjadi A Velocity Server (0/500, sinyal hijau) sama seperti trpl mc, dan kedua edisi bisa masuk ke server.

Hentikan layanan playit.gg lama di evknz setelah kedua pengujian lolos.
Jalankan pengecekan berikut di terminal server evknz, lalu hentikan/nonaktifkan layanan playit yang masih berjalan:

Bash
systemctl list-units --type=service | grep -i playit
docker ps | grep -i playit
Verifikasi: Tidak ada proses playit yang masih aktif di evknz, dan koneksi ke play.evdev.my.id tetap berjalan lancar melalui VM Azure.   
image_eed922.png
+ 1

Kalau setelah baris SRV dihapus dan cache DNS dibersihkan trplmc masih belum menyala (atau jika ternyata nama record SRV tersebut bukan _minecraft._tcp.play), kirimkan hasil keluaran perintah Resolve-DnsName di atas beserta isi lengkap baris SRV tersebut.

Susunan DNS evdev.my.id di Cloudflare sekarang sudah bersih: tersisa 9 dari 200 record, terdiri dari play.evdev.my.id bertipe A mengarah ke 85.211.177.143 dengan status DNS only, serta 8 record Tunnel ke web node trpl yang tetap Proxied. Baik record SRV lama (_minecraft._tcp....) maupun CNAME mc.evdev.my.id sudah terhapus dari daftar sebelumnya yang berjumlah 11 record. Peringatan email (MX, SPF, DKIM, DMARC) di atas tabel aman diabaikan jika domain ini tidak dipakai untuk menerima email, dan tulisan Showing 1-10 of 10 di bagian bawah hanyalah tampilan sebelum halaman dimuat ulang—jumlah aktif yang berlaku adalah 9 of 200.   
image_eee082.jpg
+ 2

Lanjutkan verifikasi dan penutupan jalur lama dengan empat langkah berikut:

Bersihkan cache DNS lokal dan pastikan resolusi domain sudah mengarah ke Azure.
Jalankan perintah berikut di Windows PowerShell:

PowerShell
ipconfig /flushdns
Resolve-DnsName play.evdev.my.id -Type A
Resolve-DnsName _minecraft._tcp.play.evdev.my.id -Type SRV -Server 1.1.1.1
Verifikasi: -Type A mengembalikan 85.211.177.143, sedangkan -Type SRV -Server 1.1.1.1 mengembalikan pesan error tidak ditemukan (DNS name does not exist). Jika -Type A tanpa -Server masih memunculkan IP lama, cek dengan tambahan -Server 1.1.1.1—bila yang itu sudah benar, artinya cache DNS router/ISP masih bertahan sehingga cukup tunggu beberapa menit atau ubah sementara DNS IPv4 adapter Windows ke 1.1.1.1 lalu ulangi ipconfig /flushdns.

Uji koneksi trplmc (Java) dan Bedrock.
Di menu Multiplayer Minecraft Java, klik trplmc → Edit untuk memastikan kolom Server Address berisi persis play.evdev.my.id (tanpa spasi atau :port), lalu klik Refresh dan coba masuk ke server. Pada Minecraft Bedrock, uji koneksi ke play.evdev.my.id port 19132.
Verifikasi: Entri trplmc berubah dari Can't connect to server menjadi A Velocity Server (0/500, sinyal hijau), dan kedua edisi bisa masuk tanpa error timeout.   
image_eed922.png

Matikan layanan playit.gg lama di server evknz.
Setelah pengujian Java dan Bedrock lewat domain lolos, cek proses playit yang masih aktif di terminal evknz:

Bash
systemctl list-units --type=service | grep -i playit
docker ps | grep -i playit
Hentikan unit atau container yang ditemukan (misalnya sudo systemctl disable --now playit atau docker stop NAMA_CONTAINER).
Verifikasi: Kedua perintah di atas tidak lagi menampilkan layanan playit aktif, sementara koneksi ke play.evdev.my.id tetap berjalan normal melalui relay Azure.

Rapikan pengamanan dan pemantauan biaya (disarankan setelah stabil).

Rotasi token frp: Karena token yang dipakai sekarang sempat tampil di percakapan sebelumnya, buat token baru di VM Azure dengan openssl rand -hex 24, perbarui nilai auth.token di /etc/frp/frps.toml (Azure) dan /etc/frp/frpc.toml (evknz), lalu jalankan sudo systemctl restart frps dan sudo systemctl restart frpc.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 87 dari 151
FILE-INI          : part_087_dari_151.md
KATA-GLOBAL       : #354,045 s.d. #358,617 dari 650,101 kata
SHA256-ISI        : 151e10004d5b
ID-KELUAR         : [BATAS-087]  --> cocokkan dengan ID-MASUK di awal part_088_dari_151.md
BERLANJUT-KE      : part_088_dari_151.md (dimulai di kata global #358,618)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... (Azure) dan /etc/frp/frpc.toml (evknz), lalu jalankan sudo systemctl restart frps dan sudo systemctl restart frpc."
AWAL-BAGIAN-BARU  : "Pasang alert budget Azure: Di Azure Portal, buka Cost Management + Billing → Budgets → ..."
=============================================================== -->
