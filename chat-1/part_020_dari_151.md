<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 20 dari 151
FILE-INI          : part_020_dari_151.md
KATA-GLOBAL       : #76,414 s.d. #80,425 dari 650,101 kata (4,012 kata)
SHA256-ISI        : 46e19429bef8
ID-MASUK          : [BATAS-019]  <-- cocokkan dengan ID-KELUAR di akhir part_019_dari_151.md
TERSAMBUNG-DARI   : part_019_dari_151.md (berakhir di kata global #76,413)
AKHIR-BAGIAN-LALU : "... langsung ke Minecraft Java (25565), Bedrock (19132), maupun seluruh dasbor web (80, 8080, 8081, 8090)."
AWAL-BAGIAN-INI   : "Instal & Aktifkan Tailscale di Laptop Ubuntu Server Jalankan perintah berikut di terminal laptop server ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Instal & Aktifkan Tailscale di Laptop Ubuntu Server
Jalankan perintah berikut di terminal laptop server untuk memasang Tailscale dan menautkannya ke akun milikmu:

Bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
Buka tautan login [https://login.tailscale.com/a/](https://login.tailscale.com/a/)... yang muncul di terminal pada browser lalu klik Connect.
Verifikasi: Jalankan tailscale ip -4 dan pastikan muncul alamat IP tetap berawalan 100. (contoh: 100.84.12.5).

Izinkan Antarmuka tailscale0 di Firewall UFW
Pastikan firewall laptop mengizinkan trafik masuk dari jaringan Tailscale ke seluruh layanan homelab:

Bash
sudo ufw allow in on tailscale0
sudo ufw reload
Verifikasi: Jalankan sudo ufw status dan pastikan baris ALLOW IN on tailscale0 tercatat aktif.

Bagikan Akses Laptop Server ke Teman (Node Sharing)
Buka [https://login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines), klik ikon titik tiga (...) di sebelah mesin laptop servermu → pilih Share... → salin tautan undangan (Share link) dan kirim ke temanmu (fitur node sharing ini tidak memakan kuota akun anggota tailnet). Teman cukup menginstal aplikasi Tailscale di HP atau PC mereka, login, dan mengaktifkan tombol koneksi.
Verifikasi: Jalankan tailscale status di terminal server saat teman sudah masuk; status koneksi ke perangkat teman tampil direct (langsung laptop-ke-perangkat) atau relay "sin" (Singapura).

Sambungkan Klien Minecraft & Browser Menggunakan IP Tailscale
Berikan alamat IP 100.x.y.z dari Langkah 1 kepada teman:

Minecraft Java: <IP_TAILSCALE>:25565

Minecraft Bedrock: Server Address <IP_TAILSCALE>, Port 19132

Portal & Web Dasbor: http://<IP_TAILSCALE> (Gateway), :8080 (Panel), :8081 (Nextcloud), :8090 (Status)
Verifikasi: Teman dari jaringan paket data seluler atau Wi-Fi berbeda langsung masuk ke TRPL Survival dengan ping rendah tanpa melalui server Amerika/Eropa.

Opsi 2 — Jalur Publik Region Singapura Tanpa Aplikasi di Sisi Teman (VPS SG + FRP)
Jika ingin teman dan pemain publik bisa bergabung langsung memakai domain atau IP publik tanpa menginstal Tailscale, gunakan VPS di region Singapore sebagai gerbang penerus paket TCP/UDP (FRP / Fast Reverse Proxy) ke laptop servermu.

Siapkan VPS Region Singapura & Buka Port Firewall
Buat satu instance Ubuntu (1 vCPU / 1 GB RAM sudah cukup, misalnya di Oracle Cloud Free Tier region Singapore atau penyedia VPS SG lokal), lalu buka port berikut pada firewall/Security List VPS tersebut:

7000/tcp (jalur kontrol tunnel FRP)

25565/tcp (Minecraft Java)

19132/udp (Minecraft Bedrock)
Verifikasi: Perintah nc -zv <IP_VPS_SINGAPURA> 22 dari terminal laptop berhasil terhubung.

Pasang & Jalankan Server FRP (frps) di VPS Singapura
Login SSH ke VPS Singapura, lalu jalankan perintah berikut untuk mengunduh FRP terbaru dan menjalankannya sebagai layanan systemd:

Bash
FRP_VER=$(curl -s https://api.github.com/repos/fatedier/frp/releases/latest | grep '"tag_name"' | cut -d'"' -f4 | sed 's/^v//')
curl -fL "https://github.com/fatedier/frp/releases/download/v${FRP_VER}/frp_${FRP_VER}_linux_amd64.tar.gz" -o /tmp/frp.tar.gz
sudo tar -xzf /tmp/frp.tar.gz -C /usr/local/bin --strip-components=1 "frp_${FRP_VER}_linux_amd64/frps"

sudo mkdir -p /etc/frp
sudo tee /etc/frp/frps.toml > /dev/null <<'EOF'
bindPort = 7000
auth.method = "token"
auth.token = "trplhomelab2026"
EOF

sudo tee /etc/systemd/system/frps.service > /dev/null <<'EOF'
[Unit]
Description=FRP Server Singapore
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/frps -c /etc/frp/frps.toml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frps
Verifikasi: Jalankan sudo systemctl is-active frps di VPS Singapura dan pastikan outputnya active.

Pasang & Jalankan Client FRP (frpc) di Laptop Ubuntu Server
Jalankan perintah berikut di terminal laptop servermu (ganti IP_PUBLIK_VPS_SINGAPURA dengan IP VPS Singapura dari Langkah 1) agar port 25565 dan 19132 otomatis diteruskan ke Singapura setiap kali Wi-Fi kost atau kampus aktif:

Bash
FRP_VER=$(curl -s https://api.github.com/repos/fatedier/frp/releases/latest | grep '"tag_name"' | cut -d'"' -f4 | sed 's/^v//')
curl -fL "https://github.com/fatedier/frp/releases/download/v${FRP_VER}/frp_${FRP_VER}_linux_amd64.tar.gz" -o /tmp/frp.tar.gz
sudo tar -xzf /tmp/frp.tar.gz -C /usr/local/bin --strip-components=1 "frp_${FRP_VER}_linux_amd64/frpc"

sudo mkdir -p /etc/frp
sudo tee /etc/frp/frpc.toml > /dev/null <<'EOF'
serverAddr = "IP_PUBLIK_VPS_SINGAPURA"
serverPort = 7000
auth.method = "token"
auth.token = "trplhomelab2026"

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

sudo tee /etc/systemd/system/frpc.service > /dev/null <<'EOF'
[Unit]
Description=FRP Client Homelab
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/frpc -c /etc/frp/frpc.toml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frpc
Verifikasi: Jalankan journalctl -u frpc -n 10 --no-pager di laptop server dan pastikan muncul pesan start proxy success untuk mc-java dan mc-bedrock.

Publikasikan Modul Web (80, 8080, 8081, 8090) via Cloudflare Tunnel
Untuk seluruh dasbor web pada Opsi 2, gunakan Cloudflare Tunnel (cloudflared) (yang otomatis merutekan trafik melalui data center terdekat di Jakarta/Singapura) dengan mengarahkan setiap subdomain publik ke [http://172.17.0.1:80](http://172.17.0.1:80), :8080, :8081, dan :8090 di dashboard Cloudflare Zero Trust → Networks → Tunnels.
Verifikasi: Teman dapat masuk ke Minecraft Java lewat <IP_VPS_SINGAPURA>:25565, Minecraft Bedrock lewat <IP_VPS_SINGAPURA> port 19132, dan membuka web portal lewat URL HTTPS Cloudflare tanpa perlu menginstal VPN.

jika saya tidak ingin memakai kedua saran diatas, bagaimana? apakah masih ada cara lainnya

Tanpa memakai Playit.gg, Tailscale, maupun menyewa VPS tambahan, ada tiga cara lain yang tetap memungkinkan teman masuk tanpa menginstal aplikasi VPN di perangkat mereka serta memberi kendali atas region Singapura atau jalur langsung ke laptopmu:

Metode Alternatif	Jalur & Region	Protokol yang Didukung	Catatan & Batasan Utama
1. Pinggy (ap.free.pinggy.io)	Bisa dikunci langsung ke Singapura (ap) memakai perintah ssh bawaan Ubuntu	TCP (25565 Java), HTTP (80 Web), dan UDP (19132 Bedrock via Pinggy CLI)	Paket gratis tidak butuh kartu kredit, namun sesi gratis terputus tiap 60 menit dan alamat port berubah saat tersambung ulang
2. Ngrok (--region=ap)	Bisa dikunci langsung ke Singapura (ap)	TCP (25565 Java) dan HTTP/HTTPS (80 Web)	Paket gratis butuh verifikasi kartu debit/kredit (tanpa biaya) untuk membuka tunnel TCP dan belum mendukung UDP Bedrock gratis
3. Port Forwarding Router + DDNS	100% langsung ke laptop tanpa server perantara	TCP & UDP penuh (25565, 19132, 80, 443)	Hanya berjalan jika kamu memiliki akses admin router dan ISP tidak memakai CGNAT
Cara 1 — Pinggy Region Singapura (ap.free.pinggy.io) + Cloudflare Tunnel Web
Metode ini paling praktis karena memakai ssh bawaan Ubuntu Server tanpa perlu menyewa server atau meminta teman menginstal aplikasi tambahan.

Buka Tunnel TCP Region Singapura untuk Proxy TRPL (25565)
Jalankan perintah berikut di terminal Ubuntu Server untuk meneruskan port 25565 langsung melalui node Singapura (ap.free.pinggy.io):

Bash
ssh -p 443 -o StrictHostKeyChecking=no -o ServerAliveInterval=30 -R0:localhost:25565 tcp@ap.free.pinggy.io
Jika ingin tunnel otomatis menyambung kembali saat sesi 60 menit berakhir (dengan alamat port baru), jalankan di dalam tmux dengan perulangan otomatis:

Bash
tmux new -d -s pinggy-mc 'while true; do ssh -p 443 -o StrictHostKeyChecking=no -o ServerAliveInterval=30 -R0:localhost:25565 tcp@ap.free.pinggy.io | tee /tmp/pinggy-mc.log; sleep 3; done'
sleep 4 && grep -oE '[a-z0-9.-]+\.pinggy\.link:[0-9]+' /tmp/pinggy-mc.log | head -n1
Verifikasi: Terminal menampilkan alamat publik seperti rnsej-xxx.a.free.pinggy.link:42289; teman dapat langsung masuk ke Minecraft Java menggunakan alamat tersebut tanpa awalan tcp://.

Tambahkan Tunnel UDP (19132) Jika Teman Memakai Minecraft Bedrock
Unduh Pinggy CLI dari situs resmi pinggy.io ke laptop server, lalu jalankan perintah tunnel UDP ke region Singapura (ap.free.pinggy.io):

Bash
pinggy --type udp -l 19132 ap.free.pinggy.io
Verifikasi: Terminal menampilkan domain dan port UDP publik yang dapat dimasukkan langsung ke menu Servers pada klien Minecraft Bedrock.

Publikasikan Seluruh Layanan Web Melalui Cloudflare Tunnel
Untuk akses web permanen tanpa batas waktu 60 menit, arahkan Homelab Gateway (172.17.0.1:80), Pterodactyl Panel (172.17.0.1:8080), Nextcloud (172.17.0.1:8081), dan Status Monitor (172.17.0.1:8090) melalui tunnel cloudflared (otomatis melewati edge Jakarta/Singapura). Jika memakai tunnel sementara yang sudah aktif di servermu, periksa URL publiknya lewat:

Bash
docker logs quick-tunnel 2>&1 | grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' | tail -n1
docker logs cloudflared-status 2>&1 | grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' | tail -n1
Verifikasi: Membuka tautan HTTPS tersebut dari browser HP dengan paket data seluler langsung menampilkan halaman layanan homelab.

Cara 2 — Ngrok dengan Region Singapura (--region=ap)
Jika lebih nyaman memakai Ngrok dan memiliki kartu debit/kredit untuk verifikasi akun gratis, kamu bisa mengunci jalur lalu lintas ke Singapura (ap):

Pasang Ngrok di Ubuntu Server & Masukkan Authtoken
Jalankan perintah berikut di terminal server (ganti TOKEN_NGROK_KAMU dengan token dari dashboard dashboard.ngrok.com):

Bash
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
echo "deb https://ngrok-agent.s3.amazonaws.com bookworm main" | sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt-get update && sudo apt-get install -y ngrok
ngrok config add-authtoken TOKEN_NGROK_KAMU
Verifikasi: Perintah ngrok version menampilkan versi agen Ngrok yang terpasang.

Jalankan Tunnel TCP & HTTP di Region Singapura (ap)
Buat berkas konfigurasi /etc/ngrok.yml agar satu proses Ngrok mempublikasikan Minecraft Java (25565) dan Homelab Gateway (80) sekaligus di Singapura:   

Bash
sudo tee /etc/ngrok.yml > /dev/null <<'EOF'
version: "2"
authtoken: TOKEN_NGROK_KAMU
region: ap
tunnels:
  minecraft-java:
    proto: tcp
    addr: 25565
  homelab-web:
    proto: http
    addr: 80
EOF
ngrok start --all --config /etc/ngrok.yml
Verifikasi: Layar terminal Ngrok menampilkan region: ap beserta alamat publik 0.tcp.ap.ngrok.io:xxxxx untuk Minecraft Java dan tautan [https://....ngrok-free.app](https://....ngrok-free.app) untuk portal web.

Cara 3 — Koneksi Langsung 100% ke Laptop (Port Forwarding Router + DDNS)
Jika kamu memiliki akses ke halaman pengaturan router (misalnya memakai modem/router pribadi atau pemilik kost mengizinkan port forwarding), trafik pemain masuk langsung ke laptopmu tanpa melewati server tunnel mana pun:

Periksa Apakah Router Mendapat IP Publik (Bukan CGNAT)
Buka halaman admin router (biasanya 192.168.1.1) → cek menu Status / WAN Information, lalu bandingkan WAN IPv4 Address pada router dengan hasil perintah curl -s ifconfig.me di terminal Ubuntu.
Verifikasi: Kedua alamat IP tersebut identik (jika berbeda, ISP memakai CGNAT sehingga port forwarding tidak bisa digunakan dan kamu harus memakai Cara 1 atau Cara 2).

Atur DHCP Reservation & Buka Port di Router

Kunci IP lokal laptop server (192.168.1.105) pada menu DHCP Address Reservation router berdasarkan MAC Address wlp3s0.

Tambahkan aturan Port Forwarding / Virtual Server di router yang mengarah ke 192.168.1.105 untuk port 25565 (TCP), 19132 (UDP), 80 (TCP), dan 443 (TCP).
Verifikasi: Teman dari luar jaringan dapat masuk langsung menggunakan alamat trplmc.ddns.net:25565 (Java) dan trplmc.ddns.net port 19132 (Bedrock).

saya juga tidak ingin memakai ketiga saran diatas, bagaimana? apakah masih ada cara lainnya

Terdapat tiga jalur alternatif lain di luar seluruh opsi sebelumnya—mulai dari koneksi 100% langsung ke laptop tanpa perantara pihak ketiga memakai IPv6 bawaan ISP, layanan tunnel dengan pilihan server Singapura/Jakarta, hingga jaringan peer-to-peer langsung:

Metode Alternatif	Jalur Koneksi & Region	Protokol yang Didukung	Kelebihan & Batasan Utama
1. Direct IPv6 ISP + DNS (AAAA)	100% langsung ke laptop tanpa server tunnel maupun port-forwarding router	TCP & UDP penuh (25565, 19132, 80, 443)	Tanpa batas waktu & 0 ms tambahan; hanya butuh jaringan ISP kost/kampus dan jaringan teman sama-sama mendukung IPv6
2. Localtonet	Bisa memilih langsung region Singapore atau Jakarta	TCP (25565 Java), UDP - TCP (19132 Bedrock), & HTTP/HTTPS (Web)	Mendukung Java & Bedrock dari Singapura/Jakarta tanpa kartu kredit; paket gratis dibatasi 1 tunnel & sesi 30 menit (perlu saldo pay-as-you-go untuk port permanen)
3. ZeroTier	Langsung laptop-ke-perangkat (P2P NAT hole-punching)	TCP & UDP penuh untuk semua game dan web	Gratis hingga 10 perangkat tanpa batas sesi; teman cukup menginstal klien ZeroTier dan memasukkan 16-digit Network ID
Cara 1 — Koneksi 100% Langsung ke Laptop via IPv6 Publik ISP (Tanpa Server Perantara)
Sebagian besar ISP dan jaringan kampus di Indonesia membagikan alamat IPv6 global (/64) langsung ke setiap perangkat tanpa NAT/CGNAT, sehingga paket dari teman (terutama yang memakai paket data seluler Telkomsel, XL, Indosat, atau Tri yang sudah aktif IPv6) dapat masuk langsung ke laptopmu tanpa melewati server tunnel mana pun.

Periksa Apakah Wi-Fi Kost/Kampus Memberikan IPv6 Global
Jalankan perintah berikut di terminal Ubuntu Server untuk mengecek apakah antarmuka wlp3s0 memiliki alamat IPv6 berawalan 2001: atau 240x: (scope global):

Bash
ip -6 addr show dev wlp3s0 scope global
ping6 -c 2 2606:4700:4700::1111
Verifikasi: Terminal menampilkan baris inet6 2xxx:... scope global dan perintah ping6 membalas paket dengan 0% packet loss.

Aktifkan Dual-Stack IPv6 pada Proxy TRPL dan Firewall UFW
Container web (80, 8080, 8081, 8090) di servermu sudah otomatis mendengarkan IPv6 ([::]), sehingga kamu hanya perlu memastikan Proxy TRPL dan UFW mengizinkan trafik IPv6 masuk:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo sed -i 's/^bind = .*/bind = "[::]:25565"/' "$PROXY_VOL/velocity.toml"
sudo grep -q '^IPV6=yes' /etc/default/ufw || echo 'IPV6=yes' | sudo tee -a /etc/default/ufw
sudo ufw allow 25565/tcp
sudo ufw allow 19132/udp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw reload
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Jalankan sudo ss -tulnp | grep -E '25565|80 ' dan pastikan proses mendengarkan pada alamat * atau [::].

Tautkan ke Subdomain DNS (AAAA) atau Uji Langsung

Akses Langsung: Teman dapat memasukkan [ALAMAT_IPV6_LAPTOP]:25565 (wajib memakai tanda kurung siku [...]) di Minecraft Java, atau http://[ALAMAT_IPV6_LAPTOP] di browser.

Pakai Subdomain Rapi (Cloudflare DNS): Buat record AAAA di Cloudflare DNS (misalnya mc.domainkamu.com → arahkan ke alamat IPv6 wlp3s0 dengan status awan abu-abu/DNS Only untuk Minecraft, dan awan oranye/Proxied untuk web portal.domainkamu.com agar tetap bisa dibuka dari jaringan IPv4 sekalipun).
Verifikasi: Teman dari jaringan seluler IPv6 masuk langsung ke mc.domainkamu.com:25565 dengan latensi terendah langsung ke laptopmu.

Cara 2 — Localtonet Region Singapura / Jakarta (Mendukung Java, Bedrock, & Web)
Jika jaringan Wi-Fi kost tidak memiliki IPv6 publik dan kamu membutuhkan server tunnel di Singapura atau Jakarta tanpa kartu kredit, gunakan Localtonet:

Daftar & Salin AuthToken di Dashboard Localtonet
Buat akun gratis di [https://localtonet.com](https://localtonet.com), buka menu My Tokens, lalu salin AuthToken milikmu.
Verifikasi: Token tampil di halaman dashboard dan siap ditempel ke terminal server.

Instal & Jalankan Agen Localtonet di Ubuntu Server
Jalankan skrip instalasi resmi Localtonet di terminal laptop server lalu tempelkan AuthToken saat diminta:

Bash
curl -fsSL https://localtonet.com/install.sh | sh
localtonet
(Untuk menjalankannya terus di latar belakang, gunakan tmux new -d -s localtonet 'localtonet').
Verifikasi: Pada dashboard web Localtonet menu My Tokens, status perangkat berubah menjadi Online / Connected.

Buat Tunnel Region Singapore / Jakarta
Buka menu My Tunnels → TCP - UDP pada dashboard web Localtonet:

Untuk Minecraft Java: Pilih Protocol TCP, Server Region Singapore (atau Jakarta), Local IP 127.0.0.1, dan Local Port 25565, lalu klik Create dan Start.

Untuk Minecraft Bedrock: Pilih Protocol UDP - TCP, Server Region Singapore, Local IP 192.168.1.105 (IP LAN wlp3s0), dan Local Port 19132, lalu klik Start.
Verifikasi: Kolom URL menampilkan alamat publik <subdomain>.localto.net:<port> yang langsung bisa dimasuki pemain dari luar jaringan kost.

Cara 3 — ZeroTier (Koneksi P2P Langsung Laptop-ke-Teman Tanpa Relay Pusat)
ZeroTier menghubungkan laptop server dan perangkat teman ke dalam satu jaringan virtual terenkripsi menggunakan jalur langsung (peer-to-peer) ke laptopmu tanpa membatasi region server.

Buat Jaringan Virtual & Instal ZeroTier di Laptop Server
Daftar gratis di [https://my.zerotier.com](https://my.zerotier.com) → klik Create A Network → salin 16-digit Network ID, lalu jalankan perintah berikut di terminal server (ganti NETWORK_ID_KAMU):

Bash
curl -s https://install.zerotier.com | sudo bash
sudo zerotier-cli join NETWORK_ID_KAMU
Buka kembali halaman network di my.zerotier.com dan centang kotak Auth di sebelah perangkat laptop servermu.
Verifikasi: Jalankan sudo zerotier-cli listnetworks dan pastikan statusnya OK serta mendapat IP virtual tetap (misalnya 10.147.17.10).

Izinkan Antarmuka ZeroTier di Firewall UFW & Bagikan Network ID ke Teman
Buka akses firewall untuk interface zt+ di laptop server, lalu berikan 16-digit Network ID tersebut ke temanmu (teman cukup menginstal aplikasi ZeroTier di Windows/Android/iOS, klik Join Network, dan kamu centang Auth di dashboard):

Bash
sudo ufw allow in on zt+
sudo ufw reload
Verifikasi: Teman langsung terhubung ke Minecraft Java (<IP_ZEROTIER>:25565), Bedrock (<IP_ZEROTIER> port 19132), maupun web gateway (http://<IP_ZEROTIER>) secara peer-to-peer langsung ke laptopmu.

saya juga tidak ingin memakai ketiga saran diatas, bagaimana? apakah masih ada cara lainnya

Di luar seluruh layanan yang sudah dibahas sebelumnya, masih ada tiga jalur alternatif yang tidak mewajibkan teman menginstal aplikasi tambahan dan tetap berjalan di balik Wi-Fi kost maupun kampus:

Layanan Alternatif	Jalur & Pilihan Region	Protokol yang Didukung	Kelebihan & Catatan Paket Gratis
1. Portwarp (portwarp.com)	Bebas pilih region gratis (termasuk Singapura/Asia)	TCP (25565 Java), UDP (19132 Bedrock), & HTTP (80 Web)	Dirancang khusus untuk server game tanpa batas durasi sesi, bandwidth unlimited, dan teman tidak perlu instal aplikasi
2. NetBird Reverse Proxy	Edge proxy publik atau P2P langsung ke laptop	Raw TCP (25565), UDP (19132), & HTTPS (80, 8080, 8081, 8090)	Fitur Layer 4 Reverse Proxy menerbitkan alamat publik langsung ke servermu tanpa aplikasi di sisi teman, plus proteksi PIN/password untuk web
3. Portmap.io (portmap.io)	Gateway OpenVPN publik (region terdekat di paket berbayar)	TCP, UDP, & HTTP/HTTPS	Bandwidth unlimited tanpa kartu kredit; paket gratis mendukung 1 aturan port forwarding aktif untuk Proxy TRPL (25565)
Cara 1 — Portwarp (Pilih Region Gratis + TCP/UDP Tanpa Aplikasi di Sisi Teman)
Portwarp menyediakan terowongan multi-region untuk game dan aplikasi web dengan dukungan TCP, UDP, dan HTTP sekaligus pada paket gratis tanpa pemutusan sesi per jam.

Instal CLI Portwarp di Ubuntu Server:
Jalankan perintah instalasi resmi di terminal laptop server:

Bash
curl -fsSL https://portwarp.com/install | bash
Login & Buat Tunnel di Dashboard portwarp.com:

Daftar akun gratis di [https://portwarp.com](https://portwarp.com), lalu hubungkan CLI server ke akunmu (portwarp login).

Di dashboard web Portwarp, pilih free region terdekat (Singapore / Asia) dan buat tunnel untuk TCP 127.0.0.1:25565 (Minecraft Java), UDP 127.0.0.1:19132 (Minecraft Bedrock), serta HTTP 127.0.0.1:80 (Homelab Gateway).

Jalankan Agen Portwarp di Latar Belakang (tmux):

Bash
tmux new -d -s portwarp 'portwarp start'
Verifikasi: Dashboard Portwarp menampilkan status tunnel aktif berwarna hijau beserta alamat publik <nama>.pwrp.cc:<port> yang langsung bisa dimasuki teman dari jaringan luar kost tanpa aplikasi tambahan.

Cara 2 — NetBird Layer 4 Reverse Proxy (Publik Tanpa VPN Klien atau P2P Laptop)
NetBird memiliki fitur Layer 4 Reverse Proxy bawaan yang meneruskan trafik mentah TCP, UDP, dan HTTPS ke domain publik (*.proxy.netbird.io) sehingga pemain publik bisa masuk tanpa menginstal VPN, sementara perangkatmu sendiri tetap bisa mengakses seluruh layanan secara peer-to-peer langsung ke laptop.

Instal & Hubungkan Laptop Server ke NetBird:
Buat akun gratis di [https://app.netbird.io](https://app.netbird.io), lalu jalankan perintah berikut di terminal Ubuntu Server:

Bash
curl -fsSL https://pkgs.netbird.io/install.sh | sh
sudo netbird up
Buka tautan autentikasi yang muncul di terminal pada browser untuk mendaftarkan laptop server sebagai Peer.

Terbitkan Port Minecraft (TCP/UDP) & Web (HTTP) via Reverse Proxy:
Buka dashboard [https://app.netbird.io](https://app.netbird.io) → menu Networking → Reverse Proxy → Services → Add Service:

Minecraft Java: Pilih mode TCP, arahkan target ke Peer laptop server port 25565.

Minecraft Bedrock: Pilih mode UDP, arahkan target ke Peer laptop server port 19132.

Homelab Gateway / Panel / Nextcloud: Pilih mode HTTP, arahkan ke port 80, 8080, 8081, dan 8090 (dapat dikunci memakai fitur PIN Code atau Password bawaan NetBird di tab Authentication).

Uji Akses dari Jaringan Luar Kost:
Salin alamat domain dan port publik yang ditampilkan pada setiap kartu Service di dashboard NetBird.
Verifikasi: Klien Minecraft dan browser dari paket data seluler terhubung langsung ke servermu melalui alamat *.proxy.netbird.io tanpa perlu memasang klien NetBird di perangkat teman.

Cara 3 — Portmap.io (Tunnel OpenVPN Port Tunggal untuk Proxy TRPL)
Jika ingin memakai terowongan berbasis OpenVPN standar yang terpasang langsung di sistem Ubuntu tanpa skrip tambahan:

Siapkan Profil OpenVPN di portmap.io:

Daftar akun gratis di [https://portmap.io](https://portmap.io) → buka Configurations → Create new configuration → pilih tipe OpenVPN, lalu klik Generate dan unduh berkas .ovpn.

Pada menu Mapping rules, buat aturan baru dengan protokol TCP (untuk Java 25565) atau UDP (untuk Bedrock 19132), lalu arahkan ke port lokal 25565 atau 19132.

Jalankan Koneksi OpenVPN di Ubuntu Server:
Simpan isi berkas .ovpn ke /etc/openvpn/client/portmap.conf dan aktifkan sebagai layanan otomatis:

Bash
sudo apt-get update && sudo apt-get install -y openvpn
sudo nano /etc/openvpn/client/portmap.conf
sudo systemctl enable --now openvpn-client@portmap
Gabungkan dengan Cloudflare Tunnel untuk Modul Web:
Karena paket gratis Portmap.io membatasi 1 aturan port forwarding untuk game, jalankan modul web (80, 8080, 8081, 8090) memakai container cloudflared yang sudah tersedia di servermu.
Verifikasi: Jalankan ip -4 addr show tun0 di terminal server hingga muncul antarmuka VPN aktif, lalu sambungkan Minecraft ke <username>.portmap.io:<port_eksternal> yang tertera di halaman Mapping rules.

dari ketiga pilihan diatas, tolong sebutkan kelebihan dan kelemahan serta cara kerjanya

Ketiga metode tersebut sama-sama membuka akses publik ke laptop server di balik NAT Wi-Fi kost tanpa mewajibkan teman menginstal aplikasi VPN, namun berbeda pada mekanisme terowongan, batas paket gratis, dan kendali lokasi servernya.

1. Portwarp (portwarp.com)
Cara Kerja: Agen CLI portwarp di Ubuntu Server membuka koneksi keluar terenkripsi menuju server relay Portwarp pada region yang kamu pilih. Saat pemain menghubungi alamat publik <nama>.pwrp.cc:<port>, server relay menerima paket TCP, UDP, atau HTTP tersebut dan langsung meneruskannya melalui terowongan terenkripsi ke 127.0.0.1 pada port lokal laptop servermu (25565, 19132, atau 80).

Kelebihan:

Mendukung protokol TCP, UDP, dan HTTP secara native dengan kuota bandwidth tanpa batas pada paket gratis, sehingga Minecraft Java (25565), Bedrock (19132), dan web portal bisa berjalan bersamaan.

Memungkinkan pemilihan region gratis secara manual (tidak diacak otomatis seperti Playit.gg) dan tidak memutus sesi setiap jam.

Teman cukup memasukkan alamat domain dan port publik di klien Minecraft atau browser tanpa perlu memasang perangkat lunak tambahan.

Kelemahan:

Pilihan lokasi server pada paket gratis terbatas pada daftar Free regions, sedangkan akses ke seluruh lokasi khusus (PRO regions) memerlukan paket berbayar.

Alamat publik bawaan menggunakan nomor port tinggi acak (:<port>) sehingga pemain Java/Bedrock harus mengetikkan nomor port secara manual kecuali kamu menautkannya dengan SRV record domain pribadi.

2. NetBird Layer 4 Reverse Proxy (netbird.io)
Cara Kerja: Agen NetBird di Ubuntu Server membentuk jaringan mesh terenkripsi berbasis WireGuard yang terhubung ke edge proxy publik NetBird. Melalui dukungan Layer 4 Proxy (TCP, UDP, dan TLS) di samping HTTP/HTTPS, server edge publik NetBird menerima trafik pemain dari internet lewat domain *.proxy.netbird.io lalu merutekannya lewat jalur terenkripsi ke port lokal laptop servermu—sementara perangkatmu sendiri yang terpasang klien NetBird dapat terhubung langsung (peer-to-peer) ke laptop.

Kelebihan:

Paket gratis sangat besar (mencakup hingga 5 pengguna dan 100 mesin/perangkat) dengan tumpukan open-source.

Satu sistem melayani dua mode sekaligus: akses publik tanpa aplikasi klien untuk teman melalui Reverse Proxy (TCP/UDP/HTTP) dan akses privat langsung ke laptop untuk keperluan administrasimu sendiri.

Layanan web (80, 8080, 8081, 8090) dapat dikunci langsung di lapisan proxy menggunakan PIN, kata sandi, atau grup pengguna sebelum permintaan menyentuh server lokal.

Kelemahan:

Fitur autentikasi PIN/kata sandi bawaan proxy hanya berlaku untuk mode HTTP/HTTPS; pada mode Layer 4 (TCP dan UDP), proxy hanya meneruskan paket mentah sehingga keamanan akun pemain Minecraft tetap wajib ditangani oleh plugin AuthMe di servermu.

Konfigurasi awal memiliki kurva belajar lebih tinggi dibanding layanan tunnel satu baris perintah karena perlu mendaftarkan Peer, membuat Service, dan memetakan port eksternal di dashboard.

3. Portmap.io (portmap.io)
Cara Kerja: Laptop Ubuntu Server bertindak sebagai klien OpenVPN standar yang terhubung ke server gateway publik Portmap.io memakai berkas konfigurasi .ovpn. Setelah antarmuka virtual tun0 aktif, aturan Mapping rules di dashboard Portmap.io memetakan satu nomor port eksternal pada IP publik server Portmap.io menuju port lokal di laptop servermu (25565 atau 19132) melalui terowongan OpenVPN tersebut.

Kelebihan:

Menggunakan protokol standar OpenVPN yang sudah tersedia di repositori resmi Ubuntu tanpa memerlukan aplikasi klien pihak ketiga yang tertutup, serta tidak butuh kartu kredit saat pendaftaran.

Koneksi tetap menyala terus-menerus tanpa batas durasi sesi per jam selama layanan openvpn-client aktif.

Kelemahan:

Paket gratis hanya memberikan 1 konfigurasi dan 1 aturan port forwarding aktif, sehingga kamu hanya bisa membuka salah satu antara TCP (25565 Java) atau UDP (19132 Bedrock)—tidak bisa keduanya sekaligus dan tidak menyisakan slot untuk web tanpa tambahan Cloudflare Tunnel.

Pemilihan server regional terdekat (regional servers) dan port kustom hanya tersedia pada paket Premium; akun gratis mendapat server bawaan dengan nomor port eksternal tinggi secara acak serta pembatasan kecepatan (rate-limited) yang berisiko menimbulkan rubberbanding saat beberapa pemain menjelajahi dunia bersamaan.

Dari ketiganya, Portwarp paling sesuai jika kamu membutuhkan pengaturan cepat dengan pilihan region gratis yang mendukung Java (TCP), Bedrock (UDP), dan Web sekaligus dalam satu alat, sedangkan NetBird lebih unggul jika kamu menginginkan kontrol keamanan penuh dengan akses P2P langsung ke laptop untuk admin dan reverse proxy publik untuk teman.

saya berpindah ke wifi kampus dan laptop sudah otomatis berpindah ke jaringan wifi kampus. tapi ini server minecraftnya tidak bisa, jadi saya ingin kamu memperbaiki hal ini dan bisakah buat sistem untuk bisa mengubah konfigurasi otomatis ketika berganti jaringan?

Server Minecraft gagal terhubung setelah berpindah ke Wi-Fi kampus karena tiga kemungkinan utama: konfigurasi allocation atau velocity.toml masih terikat ke IP kost lama (192.168.1.105), skrip sinkronisasi belum otomatis memastikan container Proxy TRPL dan TRPL Survival menyala dengan IP baru kampus, atau jaringan Wi-Fi kampus menerapkan Client/AP Isolation yang memblokir komunikasi langsung antar-laptop.

Bagian 1 — Perbaiki Koneksi Minecraft di Wi-Fi Kampus Saat Ini
Cek IP Wi-Fi Kampus & Status Container Minecraft di Terminal Server
Jalankan perintah berikut di terminal Ubuntu Server untuk melihat IP baru dari Wi-Fi kampus dan memeriksa apakah kedua container Minecraft berjalan atau gagal bind ke IP lama:

Bash
IP_BARU=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}')
echo "IP Wi-Fi Kampus Aktif: $IP_BARU"
docker ps -a --filter "name=f32b74ed" --filter "name=9c4f24b6" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Terminal menampilkan IP kampus (misalnya 10.80.x.x) dan kedua container (f32b74ed-cbe2-49fc-8e19-d5f192bb846e serta 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) berstatus Up dengan port 0.0.0.0:25565 dan 0.0.0.0:19132.

Kunci Pengikatan Port ke 0.0.0.0 & Jalankan Ulang Layanan
Jika status container Exited karena allocation Pterodactyl sebelumnya terikat ke 192.168.1.105 (bukan 0.0.0.0), buka http://[IP_BARU]:8080/admin/nodes → pilih Main Node → tab Allocation, tambahkan alokasi IP 0.0.0.0 dengan port 25565 dan 25555, lalu tetapkan ke masing-masing server. Setelah itu, jalankan perintah berikut di terminal server:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 20 dari 151
FILE-INI          : part_020_dari_151.md
KATA-GLOBAL       : #76,414 s.d. #80,425 dari 650,101 kata
SHA256-ISI        : 46e19429bef8
ID-KELUAR         : [BATAS-020]  --> cocokkan dengan ID-MASUK di awal part_021_dari_151.md
BERLANJUT-KE      : part_021_dari_151.md (dimulai di kata global #80,426)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... dan 25555, lalu tetapkan ke masing-masing server. Setelah itu, jalankan perintah berikut di terminal server:"
AWAL-BAGIAN-BARU  : "Bash PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e" PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9" sudo sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml" sudo sed -i ..."
=============================================================== -->
