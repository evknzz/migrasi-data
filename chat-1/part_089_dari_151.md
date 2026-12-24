<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 89 dari 151
FILE-INI          : part_089_dari_151.md
KATA-GLOBAL       : #363,213 s.d. #367,809 dari 650,101 kata (4,597 kata)
SHA256-ISI        : aeb5cc368c3a
ID-MASUK          : [BATAS-088]  <-- cocokkan dengan ID-KELUAR di akhir part_088_dari_151.md
TERSAMBUNG-DARI   : part_088_dari_151.md (berakhir di kata global #363,212)
AKHIR-BAGIAN-LALU : "... one turns HAPROXY protocol on, so leave this empty unless you run such a proxy."
AWAL-BAGIAN-INI   : "# Built-in signaling reads HAPROXY headers from these proxies, and still accepts their connections without ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
# Built-in signaling reads HAPROXY headers from these proxies, and still accepts their connections without one.

# With the "both" transport, RakNet only accepts these proxies, and each connection has to start with a HAPROXY header.

# Proxies in this list are also not affected by built-in signaling's per-address connection limit.

# IP addresses, subnets, and links to plain text files are supported.

# IF YOU DON'T KNOW WHAT THIS IS, DON'T TOUCH IT!

haproxy-protocol-whitelisted-ips: []



# A list of reverse proxy addresses (for example, an HTTP load balancer) in front of built-in signaling.

# Built-in signaling reads the player's real address from the "X-Forwarded-For" header, and does not apply

# its per-address connection limit to them for all listed proxies. This is separate from HAPROXY protocol.

# With more than one proxy in front of signaling, such as a CDN in front of nginx, list every one of them,

# or have the last one send only the player's address in "X-Forwarded-For".

# IP addresses, subnets, and links to plain text files are supported.

# IF YOU DON'T KNOW WHAT THIS IS, DON'T TOUCH IT!

signaling-trusted-proxies: []



# UDP relays in front of the NetherNet media (WebRTC) port that send a PROXY protocol v2 header with each

# player's address, as IP addresses or subnets. Leave this empty unless you run such a relay.

# While set, players can only reach the media port through these relays, so "advertise-addresses" under

# "bedrock.signaling" should name the relays. Without any, the external signaling service does not start, and

# built-in signaling only works if something in front of it rewrites its answers to name the relays.

# This is separate from the two lists above, which only cover signaling, and RakNet with the "both" transport.

# IP addresses, subnets, and links to plain text files are supported.

# IF YOU DON'T KNOW WHAT THIS IS, DON'T TOUCH IT!

webrtc-proxy-protocol-relays: []



# Use the player address that built-in signaling's proxies send ("haproxy-protocol-whitelisted-ips" or

# "signaling-trusted-proxies") instead of the one the WebRTC connection comes from. Enable this when the WebRTC

# port is forwarded without PROXY protocol, so every player would otherwise show the forwarder's address.

# IF YOU DON'T KNOW WHAT THIS IS, DON'T TOUCH IT!

prefer-signaling-proxy-address: false



# Should be enabled if this Geyser instance is behind a WaterdogPE proxy. If enabled, Geyser will

# use the xuid / address sent from WaterdogPE and reject clients that do not send it.

use-waterdogpe-forwarding: false



# The internet supports a maximum MTU of 1492 but could cause issues with packet fragmentation.

# 1400 is the default.

mtu: 1400



# This option disables the auth step Geyser performs for connecting Bedrock players.

# It can be used to allow connections from ProxyPass and WaterdogPE. In these cases, make sure that users

# cannot directly connect to this Geyser instance. See https://www.spigotmc.org/wiki/firewall-guide/ for

# assistance - and use UDP instead of TCP.

evankece325@evknz:~$

Tes lokal curl langsung menjawab semuanya: balasan HTTP/1.1 404 Not Found (content-length: 0) membuktikan built-in signaling HTTP Geyser sudah hidup di 127.0.0.1:19132. Dua hal yang membuat Bedrock gagal muncul adalah:

Port 19132/TCP belum dibuka di Azure maupun diteruskan frpc: karena mode: builtin, klien Bedrock memulai koneksi melalui HTTP signaling di TCP 19132, bukan langsung UDP.

advertise-addresses: [] + stun-discovery: true mengirim alamat yang salah: Geyser saat ini menyuruh klien Bedrock menghubungkan media WebRTC ke IP kost (182.9.2.213:22533 / 15800), padahal jalur publik yang aktif dan stabil adalah IP Azure 85.211.177.143:19132.   
image_ee5d1f.png

Opsi di config.yml Geyser milikmu sudah mendukung penerusan lewat IP relay ini secara bawaan (advertise-addresses), jadi kita cukup tetap memakai transport: nethernet tanpa perlu mengubah alokasi port Docker maupun memasang TURN tambahan.

Lakukan empat langkah berikut secara berurutan:

Buka port 19132/TCP di Azure NSG (network-relay-nsg).
Di Azure Portal, buka VM network-relay → Networking → Network settings → + Create port rule → Inbound port rule. Biarkan aturan Allow-MC-Bedrock (19132/UDP) tetap ada, lalu tambahkan satu aturan baru:   
image_ee6bc4.png

Source: Any

Source port ranges: *

Destination: Any

Service: Custom

Destination port ranges: 19132

Protocol: TCP

Action: Allow

Priority: biarkan angka otomatis (biasanya 340)

Name: Allow-MC-Bedrock-TCP

Klik Add.

Verifikasi: Baris Allow-MC-Bedrock-TCP (19132, TCP, Allow) tampil di daftar Inbound port rules berdampingan dengan Allow-MC-Bedrock (19132, UDP).

Teruskan 19132/TCP di frpc pada server evknz.
File /etc/frp/frps.toml di Azure tidak perlu diubah karena allowPorts sudah mengizinkan port 19132. Jalankan blok perintah ini di terminal evknz (evankece325@evknz:~$) untuk menambahkan proxy TCP tanpa duplikasi, me-restart frpc, lalu menguji jalur publiknya:

Bash
sudo grep -q 'mc-bedrock-tcp' /etc/frp/frpc.toml || sudo tee -a /etc/frp/frpc.toml > /dev/null <<'EOF'

[[proxies]]
name = "mc-bedrock-tcp"
type = "tcp"
localIP = "127.0.0.1"
localPort = 19132
remotePort = 19132
EOF
sudo systemctl restart frpc
sleep 2
sudo journalctl -u frpc -n 15 --no-pager
curl -i --max-time 3 http://85.211.177.143:19132/
Verifikasi: Log frpc menampilkan [mc-bedrock-tcp] start proxy success (bersama mc-java dan mc-bedrock), dan curl ke 85.211.177.143:19132 membalas HTTP/1.1 404 Not Found dengan content-length: 0 (sama persis seperti tes lokal).

Arahkan advertise-addresses Geyser ke IP Azure dan matikan stun-discovery.
Ubah dua baris di bawah bedrock: → signaling: pada /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml menjadi seperti ini (biarkan address: 0.0.0.0, port: 19132, webrtc-port: 0, transport: nethernet, mode: builtin, serta seluruh opsi haproxy/proxy-protocol tetap seperti semula):

YAML
advertise-addresses: ["85.211.177.143"]
stun-discovery: false
Alasan memakai IP langsung daripada play.evdev.my.id: sesuai catatan di config.yml, jika nama domain gagal di-resolve saat startup, signaling tidak akan mau menyala. Karena webrtc-port: 0, Geyser otomatis memasangkan port UDP 19132.

Kamu bisa mengeditnya langsung lewat Panel Pterodactyl → Velocity → Files, atau lewat terminal evknz dengan perintah ini (membuat backup terlebih dahulu dan menulis ulang di inode yang sama agar izin pemilik pterodactyl tetap utuh):

Bash
CFG="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml"
sudo cp -p "$CFG" "$CFG.bak"
sudo python3 - "$CFG" <<'EOF'
import sys, re
p = sys.argv[1]
with open(p, 'r') as f:
    s = f.read()
s, n1 = re.subn(r'(?m)^(\s*advertise-addresses:)\s*\[\]', r'\1 ["85.211.177.143"]', s, count=1)
s, n2 = re.subn(r'(?m)^(\s*stun-discovery:)\s*true\b', r'\1 false', s, count=1)
assert n1 == 1 and n2 == 1, f"Gagal mencocokkan baris (n1={n1}, n2={n2})"
with open(p, 'w') as f:
    f.write(s)
EOF
sudo grep -nE 'advertise-addresses:|stun-discovery:' "$CFG"
Setelah perubahan tersimpan, Restart server Velocity dari panel Pterodactyl.

Verifikasi: Log Console Velocity setelah restart menampilkan Built-in signaling started on [http://0.0.0.0:19132](http://0.0.0.0:19132) dan Done (...)! Run /geyser help for help! tanpa lagi mencetak baris StunObserver (yang sebelumnya mengarah ke 182.9.2.213).

Uji dari klien Minecraft Bedrock.
Sambungkan ke play.evdev.my.id port 19132 (atau uji 85.211.177.143 port 19132 terlebih dahulu jika perangkat masih menyimpan cache DNS lama). Sambil menguji, kamu bisa memantau trafik masuk dengan sudo journalctl -u frpc -f di evknz (tekan Ctrl+C untuk keluar).   
image_ee5d1f.png

Verifikasi: Server terdeteksi di daftar Bedrock dan pemain berhasil masuk ke lobby/dunia game. (Karena built-in signaling masih memakai HTTP biasa, wajar jika muncul peringatan "trust on first use" saat koneksi pertama—lanjutkan saja; konfigurasi HTTPS/TLS di signaling.builtin.https opsional jika nanti ingin menghilangkan prompt tersebut.)

Catatan Bila Masih Belum Terhubung
Klien Bedrock versi lama (masih membutuhkan RakNet): transport: nethernet hanya melayani koneksi NetherNet. Jika klien yang dipakai ternyata masih memerlukan RakNet, ubah transport: both dan berikan webrtc-port terpisah (misalnya 19133/UDP di alokasi Pterodactyl, Azure NSG, dan frpc.toml), lalu biarkan 19132/UDP untuk RakNet.

Server sudah muncul tetapi macet saat masuk (connecting): itu tanda trafik UDP WebRTC perlu dicek langsung—jalankan sudo tcpdump -n -i any udp port 19132 di Azure sambil menekan Join dari Bedrock untuk memastikan paket UDP masuk dan dibalas.

Jika setelah empat langkah di atas Bedrock masih belum muncul atau gagal masuk, kirimkan hasil curl ke 85.211.177.143:19132, log startup Geyser setelah restart, serta pesan error persis yang tampil di layar Bedrock.

evankece325@evknz:~$ sudo grep -q 'mc-bedrock-tcp' /etc/frp/frpc.toml || sudo tee -a /etc/frp/frpc.toml > /dev/null <<'EOF'



[[proxies]]

name = "mc-bedrock-tcp"

type = "tcp"

localIP = "127.0.0.1"

localPort = 19132

remotePort = 19132

EOF

sudo systemctl restart frpc

sleep 2

sudo journalctl -u frpc -n 15 --no-pager

curl -i --max-time 3 http://85.211.177.143:19132/

Des 18 14:34:03 evknz frpc[567226]: 2026-12-18 14:34:03.131 [I] [proxy/udp.go:90] [205870baf2f70a18] [mc-bedrock] incoming a new work connection for udp proxy, 85.211.177.143:7000

Des 18 14:55:48 evknz systemd[1]: Stopping frpc.service - frp client (Minecraft relay to Azure)...

Des 18 14:55:48 evknz frpc[567226]:

Des 18 14:55:48 evknz systemd[1]: frpc.service: Deactivated successfully.

Des 18 14:55:48 evknz systemd[1]: Stopped frpc.service - frp client (Minecraft relay to Azure).

Des 18 14:55:48 evknz systemd[1]: frpc.service: Consumed 5.695s CPU time over 21min 46.243s wall clock time, 6.6M memory peak.

Des 18 14:55:48 evknz systemd[1]: Started frpc.service - frp client (Minecraft relay to Azure).

Des 18 14:55:48 evknz frpc[579036]: 2026-12-18 14:55:48.769 [I] [sub/root.go:194] start frpc service for config file [/etc/frp/frpc.toml] with aggregated configuration

Des 18 14:55:48 evknz frpc[579036]: 2026-12-18 14:55:48.769 [I] [client/service.go:369] try to connect to server...

Des 18 14:55:48 evknz frpc[579036]: 2026-12-18 14:55:48.869 [I] [client/service.go:389] [7ff6f038c6d3a7a2] login to server success, get run id [7ff6f038c6d3a7a2]

Des 18 14:55:48 evknz frpc[579036]: 2026-12-18 14:55:48.869 [I] [proxy/proxy_manager.go:218] [7ff6f038c6d3a7a2] proxy added: [mc-bedrock mc-bedrock-tcp mc-java]

Des 18 14:55:48 evknz frpc[579036]: 2026-12-18 14:55:48.901 [I] [client/control.go:174] [7ff6f038c6d3a7a2] [mc-java] start proxy success

Des 18 14:55:48 evknz frpc[579036]: 2026-12-18 14:55:48.901 [I] [client/control.go:174] [7ff6f038c6d3a7a2] [mc-bedrock] start proxy success

Des 18 14:55:48 evknz frpc[579036]: 2026-12-18 14:55:48.901 [I] [client/control.go:174] [7ff6f038c6d3a7a2] [mc-bedrock-tcp] start proxy success

Des 18 14:55:49 evknz frpc[579036]: 2026-12-18 14:55:49.402 [I] [proxy/udp.go:90] [7ff6f038c6d3a7a2] [mc-bedrock] incoming a new work connection for udp proxy, 85.211.177.143:7000

HTTP/1.1 404 Not Found

content-length: 0



evankece325@evknz:~$

Jalur TCP 19132 untuk built-in signaling NetherNet sudah tembus penuh dari internet publik sampai ke Geyser: frpc berhasil menyalakan ketiga proxy (mc-java, mc-bedrock, mc-bedrock-tcp), aturan 19132/TCP di NSG Azure sudah lolos, dan curl ke 85.211.177.143:19132 membalas HTTP/1.1 404 Not Found (content-length: 0) persis seperti tes lokal di evknz.

Sekarang tinggal dua langkah terakhir—mengubah alamat iklan WebRTC Geyser agar tidak lagi mengarahkan pemain ke IP kost 182.9.2.213, lalu menguji langsung dari klien Bedrock:

Ubah advertise-addresses dan stun-discovery di config.yml Geyser (lewati perintah edit jika sudah kamu ubah lewat Panel Pterodactyl).
Jalankan di terminal evknz (evankece325@evknz:~$):

Bash
CFG="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml"
sudo cp -p "$CFG" "$CFG.bak"
sudo python3 - "$CFG" <<'EOF'
import sys, re
p = sys.argv[1]
with open(p, 'r') as f:
    s = f.read()
s, n1 = re.subn(r'(?m)^(\s*advertise-addresses:)\s*\[\]', r'\1 ["85.211.177.143"]', s, count=1)
s, n2 = re.subn(r'(?m)^(\s*stun-discovery:)\s*true\b', r'\1 false', s, count=1)
assert n1 == 1 and n2 == 1, f"Gagal mencocokkan baris (n1={n1}, n2={n2})"
with open(p, 'w') as f:
    f.write(s)
EOF
sudo grep -nE 'advertise-addresses:|stun-discovery:' "$CFG"
Verifikasi: Dua baris paling bawah menampilkan advertise-addresses: ["85.211.177.143"] dan stun-discovery: false. (Jika assert gagal, cukup periksa dengan sudo grep -nE 'advertise-addresses:|stun-discovery:' "$CFG"—kemungkinan salah satu nilainya sudah berubah sebelumnya.)

Restart server Velocity dari Panel Pterodactyl.
Tunggu proses startup selesai di tab Console Velocity.
Verifikasi: Log menampilkan Built-in signaling started on [http://0.0.0.0:19132](http://0.0.0.0:19132) dan Done (...)! Run /geyser help for help!, serta tidak lagi memunculkan baris StunObserver yang mengarah ke 182.9.2.213.

Uji koneksi dari klien Minecraft Bedrock.
Masukkan alamat play.evdev.my.id port 19132 (atau 85.211.177.143 port 19132 dulu bila perangkat masih menyimpan cache DNS lama). Karena built-in signaling berjalan di HTTP biasa, konfirmasi dialog "trust on first use" jika muncul saat pertama kali tersambung.
Verifikasi: Server terdeteksi di daftar Bedrock dengan status aktif dan pemain berhasil masuk ke lobby/dunia game.

Jika masih gagal terhubung saat dicoba, tangkap jejak paket saat menekan Join.

Pantau trafik masuk di evknz dengan sudo journalctl -u frpc -f dan pantau paket UDP di Azure (network-relay) dengan sudo tcpdump -n -i any udp port 19132 (tekan Ctrl+C setelah selesai).

Jika perangkat Bedrock memakai Wi-Fi kost/kampus yang membatasi UDP 19132, uji juga menggunakan data seluler.

Verifikasi: Baris paket UDP dua arah muncul di tcpdump Azure (baik masuk dari IP klien maupun keluar kembali) dan log frpc menunjukkan koneksi baru pada mc-bedrock-tcp serta mc-bedrock.

Kabari hasil tes dari klien Bedrock setelah Velocity di-restart—beserta pesan error persisnya (atau tangkapan layar layar Bedrock dan cuplikan tcpdump/log Console Velocity) kalau masih gagal muncul atau macet di tahap connecting.

masalahnya nodenya selalu merah seperti ini, hampir selalu padahal server minecraft dapat di akses

Ikon hati merah pada Main Node (Error connecting to node! Check browser console for details.) tidak berarti server Minecraft mati. Status itu diperiksa langsung oleh browser kamu ke alamat API daemon Wings (/api/system), sedangkan container Docker Velocity dan Paper tetap berjalan terpisah dan tetap dapat diakses pemain lewat play.evdev.my.id (frpc → 127.0.0.1).

Pada setup kamu (panel.evdev.my.id dan node.evdev.my.id di belakang Cloudflare Tunnel web node trpl, serta skrip homelab-sync-ip.sh / sync-ptero-node.sh di evknz), penyebab terseringnya adalah ketidaksesuaian FQDN / port / SSL, allowed_origins yang belum pas atau tertimpa skrip sinkronisasi IP Wi-Fi, atau layanan wings sendiri yang sedang berhenti.

1. Cek Penyebab Pasti dari Browser Console
Di tab panel.evdev.my.id/admin/nodes, tekan F12 → buka tab Console dan Network, lalu tekan Ctrl+R untuk memuat ulang halaman.

Cari baris merah permintaan ke /api/system dan catat URL lengkap (https://...:port/api/system) beserta pesan errornya:

Error di Browser	Penyebab Utama
ERR_CERT_COMMON_NAME_INVALID / ERR_CERT_AUTHORITY_INVALID	SSL aktif (gembok hijau), tetapi FQDN mengarah ke IP lokal Wi-Fi (192.168.x.x) atau sertifikat TLS Wings tidak cocok dengan domain
ERR_CONNECTION_TIMED_OUT / ERR_CONNECTION_REFUSED / 502	Layanan wings mati, port masih 8080 di belakang Cloudflare proxy (Cloudflare tidak mem-proxy HTTPS di 8080, hanya 443, 2053, 2083, 2087, 2096, 8443), atau browser mengarah ke IP LAN yang tidak terjangkau dari jaringan saat ini
CORS / Access-Control-Allow-Origin / 403 Forbidden	allowed_origins di /etc/pterodactyl/config.yml belum memuat [https://panel.evdev.my.id](https://panel.evdev.my.id)
Mixed Content	Panel https:// mencoba menghubungi URL node http://
Verifikasi: Kamu mendapatkan satu URL tujuan (fqdn:port) dan satu pesan error spesifik pada permintaan /api/system.

2. Periksa Status wings dan Konfigurasi di evknz
Jalankan perintah berikut di terminal evknz (evankece325@evknz:~$) — perintah grep ini sengaja memfilter baris token agar aman jika hasilnya ditempel ke sini:

Bash
sudo systemctl status wings --no-pager | head -n 12
sudo journalctl -u wings -n 15 --no-pager
echo "=== PORT WINGS ==="
sudo ss -tlnp | grep wings
echo "=== CONFIG WINGS (AMAN TANPA TOKEN) ==="
sudo grep -nE 'host:|port:|enabled:|cert:|key:|remote:|allow_cors_private_network|ignore_panel_config_updates' /etc/pterodactyl/config.yml
sudo grep -nE -A 4 '^allowed_origins:' /etc/pterodactyl/config.yml
echo "=== TES JALUR TUNNEL ==="
curl -i --max-time 5 https://node.evdev.my.id/api/system | head -n 15
Verifikasi: systemctl status wings menampilkan active (running), ss menampilkan port lokal Wings (umumnya 8080), dan curl ke [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) mengembalikan respons JSON HTTP 401 (tanda Tunnel sampai ke Wings; 401 wajar tanpa token). Jika curl justru menampilkan 502/504/530, berarti aturan hostname node.evdev.my.id di Cloudflare Tunnel salah port atau wings belum aktif.

3. Perbaikan Permanen via node.evdev.my.id (Agar Tidak Tergantung IP Wi-Fi Kost)
Jika kamu ingin Main Node selalu hijau dari jaringan mana pun (tanpa rusak setiap IP Wi-Fi kost berubah), arahkan node lewat node.evdev.my.id yang sudah terpasang di Tunnel web node trpl:

Atur Main Node di Panel Pterodactyl.
Buka panel.evdev.my.id/admin/nodes → klik Main Node → tab Settings, lalu pastikan:

FQDN: node.evdev.my.id (tanpa https:// dan tanpa :port)

Communicate Over SSL: Use SSL Connection

Behind Proxy: Behind Proxy (diaktifkan karena HTTPS diakhiri oleh Cloudflare Tunnel)

Daemon Port: 443 (bukan 8080)
Klik Save Changes.
Verifikasi: Setelah tersimpan, tab Settings menampilkan FQDN node.evdev.my.id, SSL aktif, dan Daemon Port 443.

Pastikan rute node.evdev.my.id di Cloudflare Zero Trust.
Di dashboard Cloudflare Zero Trust → Networks → Tunnels → web node trpl → Public Hostname node.evdev.my.id, arahkan Service ke HTTP → 127.0.0.1:8080 (sesuaikan angka port dengan api.port hasil langkah 2). (SFTP tetap tidak bisa lewat Cloudflare Tunnel HTTP; untuk SFTP tetap gunakan IP Tailscale 100.77.122.17 port 2022 atau IP LAN.)
Verifikasi: curl -i --max-time 5 [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) langsung mengembalikan HTTP 401 JSON dari Wings (bukan error 502/530).

Sesuaikan /etc/pterodactyl/config.yml dan hentikan penimpaan dari sync-ptero-node.sh.
Pastikan bagian berikut sesuai di /etc/pterodactyl/config.yml (gunakan api.ssl.enabled: false karena TLS sudah ditangani Cloudflare Tunnel, dan pastikan origin Panel terdaftar):

YAML
Jika ada skrip sync-ptero-node.sh atau homelab-sync-ip.sh yang otomatis menimpa kolom fqdn node di database Pterodactyl ke IP Wi-Fi kost atau menimpa allowed_origins tiap kali IP berubah, nonaktifkan bagian update fqdn / allowed_origins tersebut supaya konfigurasi node.evdev.my.id tidak balik merah. Lalu restart Wings:

Bash
sudo systemctl restart wings
Verifikasi: Buka kembali panel.evdev.my.id/admin/nodes dan muat ulang (Ctrl+F5)—ikon hati di sebelah Main Node berubah menjadi hijau dan berdenyut normal.

Sebagai referensi visual alur Tunnel ke Panel dan Wings pada port 443, kamu bisa melihat panduan Installing Pterodactyl Panel and Wings Behind a Cloudflare Tunnel.

Jika ikonnya masih merah setelah pengecekan awal, tempelkan baris error merah dari tab Console (F12) beserta hasil perintah langkah 2 dari evknz (atau isi tab Settings Main Node) agar langsung bisa kita tunjuk titik yang salah.

Error CORS yang muncul di Console sebenarnya hanya akibat sampingan, bukan akar masalahnya. Di tab Network, setiap permintaan preflight ke [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) gagal dengan status 502 (Bad Gateway) dalam waktu 75–86 ms. Karena balasan 502 dari Cloudflare tidak membawa header Access-Control-Allow-Origin, browser memblokirnya dan melaporkannya sebagai error CORS.   
image_f8dcb3.jpg
+ 4

Respons 502 yang sangat cepat (~75–86 ms, bukan timeout) menandakan bahwa Cloudflare Tunnel web node trpl sendiri aktif—terbukti halaman panel.evdev.my.id/admin/nodes memuat normal dengan status 200—tetapi koneksi dari cloudflared ke layanan Wings langsung ditolak (connection refused), salah protokol HTTP/HTTPS, atau salah alamat/port tujuan.   
image_f8dcd1.png
+ 2

Ikuti langkah berikut secara berurutan di terminal evknz (evankece325@evknz:~$):

Periksa status Wings, lokasi cloudflared, dan log error persisnya
Jalankan satu blok perintah ini di evknz (baris token sudah difilter agar aman ditempel ke sini):

Bash
echo "=== STATUS & PORT WINGS ==="
sudo systemctl status wings --no-pager | head -n 12
sudo ss -tlnp | grep -E 'wings|8080|8443|2022'
echo "=== CONFIG WINGS (HOST/PORT/SSL/CORS) ==="
sudo grep -nE '^\s*(host:|port:|enabled:|cert:|key:|remote:|allow_cors_private_network:|ignore_panel_config_updates:)' /etc/pterodactyl/config.yml
sudo grep -nE -A 4 '^allowed_origins:' /etc/pterodactyl/config.yml
echo "=== CEK CLOUDFLARED (SYSTEMD & DOCKER) ==="
sudo systemctl status cloudflared --no-pager 2>/dev/null | head -n 10
sudo docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -i cloudflare
echo "=== LOG CLOUDFLARED TERBARU (ERROR 502 / NODE) ==="
sudo journalctl -u cloudflared -n 40 --no-pager 2>/dev/null | grep -iE 'node\.evdev|8080|8443|err|refused|tls|x509|bad gateway|502|https' | tail -n 20
Jika cloudflared muncul di daftar docker ps, periksa juga log containernya dengan mengganti NAMA_CONTAINER:

Bash
sudo docker logs NAMA_CONTAINER --tail 60 2>&1 | grep -iE 'node\.evdev|8080|8443|err|refused|tls|x509' | tail -n 20
Verifikasi: Keluaran menampilkan status wings (active atau gagal), port lokal yang benar-benar dibuka Wings, mode instalasi cloudflared (langsung di host systemd atau di dalam Docker), serta pesan error pasti di balik 502 tersebut.

Tentukan perbaikan sesuai pesan error di log cloudflared / status wings

Temuan di evknz	Penyebab 502	Tindakan Perbaikan
wings berstatus inactive / failed	Daemon Wings mati atau crash (Container Minecraft tetap jalan karena Docker terpisah)	Cek error dengan sudo journalctl -u wings -n 30 --no-pager, selesaikan penyebabnya, lalu jalankan sudo systemctl restart wings
Log cloudflared menampilkan connection refused ke IP Wi-Fi lama (mis. 192.168.x.x:8080)	Target Tunnel untuk node.evdev.my.id masih mengarah ke IP lokal sebelum IP DHCP berubah	Ubah URL target node.evdev.my.id di Cloudflare Tunnel menjadi [http://127.0.0.1:8080](http://127.0.0.1:8080) (jika cloudflared di host) agar kebal perubahan IP Wi-Fi
Log cloudflared menampilkan connection refused ke 127.0.0.1:8080, padahal Wings hidup di 0.0.0.0:8080 (atau port lain)	cloudflared berjalan di dalam container Docker (mode bridge), sehingga 127.0.0.1 menunjuk ke dirinya sendiri, bukan host evknz—atau port api.port berbeda	Sesuaikan port di Tunnel dengan api.port Wings. Jika cloudflared di Docker, arahkan ke IP host yang terjangkau (mis. [http://100.77.122.17:8080](http://100.77.122.17:8080) atau [http://172.17.0.1:8080](http://172.17.0.1:8080) bila diizinkan firewall) atau jalankan dengan network_mode: host
Log cloudflared menampilkan server gave HTTP response to HTTPS client, tls:, atau x509:	Tunnel memakai HTTPS padahal Wings disetel ssl.enabled: false, atau sertifikat lokal ditolak	Ubah Service node.evdev.my.id di Cloudflare Tunnel ke HTTP jika Wings ssl.enabled: false, atau aktifkan No TLS Verify di pengaturan TLS Tunnel jika Wings memakai ssl.enabled: true
Verifikasi: Penyebab spesifik dari tabel di atas sudah teridentifikasi dari log lokal evknz.

Sesuaikan rute node.evdev.my.id di Cloudflare Zero Trust & pastikan config.yml Wings cocok

Buka Cloudflare Zero Trust → Networks → Tunnels → web node trpl, buka tab Public Hostname (atau Published application routes), lalu klik Edit pada node.evdev.my.id.

Atur Service Type ke HTTP dan URL ke 127.0.0.1:8080 (ganti port jika api.port berbeda, atau ganti IP sesuai baris ketiga tabel jika cloudflared berada di Docker), lalu simpan.

Pastikan di /etc/pterodactyl/config.yml nilai api.host adalah 0.0.0.0, api.ssl.enabled adalah false (karena HTTPS diakhiri oleh Cloudflare Tunnel), dan allowed_origins memuat '[https://panel.evdev.my.id](https://panel.evdev.my.id)'. Jika ada yang diubah, jalankan sudo systemctl restart wings. (Periksa juga skrip sync-ptero-node.sh atau homelab-sync-ip.sh agar tidak menimpa kembali fqdn atau allowed_origins setiap kali IP Wi-Fi berubah.)

Uji langsung preflight CORS dari terminal evknz:

Bash
curl -i --max-time 5 -X OPTIONS https://node.evdev.my.id/api/system \
  -H "Origin: https://panel.evdev.my.id" \
  -H "Access-Control-Request-Method: GET"
Verifikasi: Balasan curl bukan lagi 502, melainkan status HTTP 200/204 dan memuat header Access-Control-Allow-Origin: [https://panel.evdev.my.id](https://panel.evdev.my.id).

Muat ulang halaman Nodes di browser
Kembali ke [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) lalu tekan Ctrl+Shift+R.
Verifikasi: Permintaan system di tab Network berubah dari 502 + CORS error menjadi status 200, error CORS di Console hilang, dan ikon hati Main Node berubah menjadi hijau.

Jika setelah langkah di atas statusnya masih 502, tempelkan keluaran penuh dari langkah 1 (bagian wings, ss, dan error cloudflared) ke sini agar langsung kita tunjuk baris konfigurasi yang perlu diperbaiki.   
image_f8dcd1.png
+ 1

evankece325@evknz:~$ echo "=== STATUS & PORT WINGS ==="

sudo systemctl status wings --no-pager | head -n 12

sudo ss -tlnp | grep -E 'wings|8080|8443|2022'

echo "=== CONFIG WINGS (HOST/PORT/SSL/CORS) ==="

sudo grep -nE '^\s*(host:|port:|enabled:|cert:|key:|remote:|allow_cors_private_network:|ignore_panel_config_updates:)' /etc/pterodactyl/config.yml

sudo grep -nE -A 4 '^allowed_origins:' /etc/pterodactyl/config.yml

echo "=== CEK CLOUDFLARED (SYSTEMD & DOCKER) ==="

sudo systemctl status cloudflared --no-pager 2>/dev/null | head -n 10

sudo docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -i cloudflare

echo "=== LOG CLOUDFLARED TERBARU (ERROR 502 / NODE) ==="

sudo journalctl -u cloudflared -n 40 --no-pager 2>/dev/null | grep -iE 'node\.evdev|8080|8443|err|refused|tls|x509|bad gateway|502|https' | tail -n 20

=== STATUS & PORT WINGS ===

× wings.service - Pterodactyl Wings Daemon

Loaded: loaded (/etc/systemd/system/wings.service; enabled; preset: enabled)

Drop-In: /etc/systemd/system/wings.service.d

└─oom-guard.conf, restart-backoff.conf

Active: failed (Result: exit-code) since Fri 2026-12-18 12:22:12 WIB; 2h 40min ago

Duration: 35ms

Invocation: 96ce2273cf4d42e897ab4e8c652b4758

Main PID: 497393 (code=exited, status=1/FAILURE)

Mem peak: 6.4M

CPU: 34ms



Des 18 12:22:12 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:* users:(("docker-proxy",pid=496354,fd=8))

LISTEN 0 4096 [::]:8080 [::]:* users:(("docker-proxy",pid=496360,fd=8))

=== CONFIG WINGS (HOST/PORT/SSL/CORS) ===

7: host: 0.0.0.0

8: port: 8443

10: enabled: false

11: cert: /etc/letsencrypt/live/192.168.1.105/fullchain.pem

12: key: /etc/letsencrypt/live/192.168.1.105/privkey.pem

28: enabled: false

34: enabled: false

37: enabled: true

52: enabled: true

91: enabled: true

108: enabled: true

111:remote: http://127.0.0.1:8080

123:allow_cors_private_network: true

124:ignore_panel_config_updates: false

116:allowed_origins:

117-- http://panel.evdev.my.id

118-- https://panel.evdev.my.id

119-- http://192.168.1.8:8080

120-- http://evknz.local:8080

=== CEK CLOUDFLARED (SYSTEMD & DOCKER) ===

● cloudflared.service - Cloudflare Tunnel client

Loaded: loaded (/etc/systemd/system/cloudflared.service; enabled; preset: enabled)

Active: active (running) since Sun 2026-12-13 06:02:03 WIB; 5 days ago

Invocation: e5fbaf3264ea4ebbb0ebaf46ad4437f8

Main PID: 1471 (cloudflared)

Tasks: 12 (limit: 23036)

Memory: 59.1M (peak: 70.9M)

CPU: 21min 55.407s

CGroup: /system.slice/cloudflared.service

└─1471 /usr/bin/cloudflared --no-autoupdate tunnel run --token-file /etc/cloudflared/token

cde5c153e2cb quick-tunnel cloudflare/cloudflared:latest

=== LOG CLOUDFLARED TERBARU (ERROR 502 / NODE) ===

Des 18 15:01:58 evknz cloudflared[1471]: 2026-12-18T08:01:58Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:01:58 evknz cloudflared[1471]: 2026-12-18T08:01:58Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 18 15:01:58 evknz cloudflared[1471]: 2026-12-18T08:01:58Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:01:58 evknz cloudflared[1471]: 2026-12-18T08:01:58Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 18 15:02:03 evknz cloudflared[1471]: 2026-12-18T08:02:03Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:03 evknz cloudflared[1471]: 2026-12-18T08:02:03Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 18 15:02:03 evknz cloudflared[1471]: 2026-12-18T08:02:03Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:03 evknz cloudflared[1471]: 2026-12-18T08:02:03Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 18 15:02:18 evknz cloudflared[1471]: 2026-12-18T08:02:18Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:18 evknz cloudflared[1471]: 2026-12-18T08:02:18Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 18 15:02:19 evknz cloudflared[1471]: 2026-12-18T08:02:19Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:19 evknz cloudflared[1471]: 2026-12-18T08:02:19Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 18 15:02:34 evknz cloudflared[1471]: 2026-12-18T08:02:34Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:34 evknz cloudflared[1471]: 2026-12-18T08:02:34Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 18 15:02:34 evknz cloudflared[1471]: 2026-12-18T08:02:34Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:34 evknz cloudflared[1471]: 2026-12-18T08:02:34Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

Des 18 15:02:50 evknz cloudflared[1471]: 2026-12-18T08:02:50Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:50 evknz cloudflared[1471]: 2026-12-18T08:02:50Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 event=0 ip=198.41.200.53 type=http

Des 18 15:02:50 evknz cloudflared[1471]: 2026-12-18T08:02:50Z ERR error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 event=1 ingressRule=6 originService=http://127.0.0.1:8443

Des 18 15:02:50 evknz cloudflared[1471]: 2026-12-18T08:02:50Z ERR Request failed error="Unable to reach the origin service. The service may be down or it may not be responding to traffic from cloudflared: dial tcp 127.0.0.1:8443: connect: connection refused" connIndex=3 dest=https://node.evdev.my.id/api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e event=0 ip=198.41.200.53 type=http

evankece325@evknz:~$

Akar masalahnya sudah pasti: konfigurasi Cloudflare Tunnel dan config.yml Wings sebenarnya sudah cocok, tetapi layanan wings.service sendiri mati (failed, status=1/FAILURE) sejak 12:22:12 WIB dan langsung keluar hanya dalam 35ms.

Rincian yang terkonfirmasi dari hasil pengecekanmu:

cloudflared (PID 1471) sudah meneruskan [https://node.evdev.my.id](https://node.evdev.my.id) ke [http://127.0.0.1:8443](http://127.0.0.1:8443), cocok dengan port: 8443 dan ssl.enabled: false (baris 10) di /etc/pterodactyl/config.yml.

allowed_origins sudah memuat [https://panel.evdev.my.id](https://panel.evdev.my.id).

Error 502 dan CORS terjadi murni karena tidak ada proses yang mendengarkan di port 8443 (connect: connection refused), sementara server Minecraft tetap hidup karena container Docker berjalan terpisah dari Wings.

Jalankan langkah berikut di terminal evknz (evankece325@evknz:~$):

Lihat alasan persis Wings keluar dalam 35ms dan isi file drop-in systemd-nya.

Bash
sudo journalctl -u wings -n 40 --no-pager
echo "=== DROP-IN WINGS ==="
sudo head -n 50 /etc/systemd/system/wings.service.d/*.conf
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 89 dari 151
FILE-INI          : part_089_dari_151.md
KATA-GLOBAL       : #363,213 s.d. #367,809 dari 650,101 kata
SHA256-ISI        : aeb5cc368c3a
ID-KELUAR         : [BATAS-089]  --> cocokkan dengan ID-MASUK di awal part_090_dari_151.md
BERLANJUT-KE      : part_090_dari_151.md (dimulai di kata global #367,810)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... -u wings -n 40 --no-pager echo "=== DROP-IN WINGS ===" sudo head -n 50 /etc/systemd/system/wings.service.d/*.conf"
AWAL-BAGIAN-BARU  : "Perhatikan juga restart-backoff.conf dan oom-guard.conf di atas—inilah yang mungkin membuat wings berhenti mencoba restart setelah ..."
=============================================================== -->
