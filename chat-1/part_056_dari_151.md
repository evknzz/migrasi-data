<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 56 dari 151
FILE-INI          : part_056_dari_151.md
KATA-GLOBAL       : #221,307 s.d. #225,310 dari 650,101 kata (4,004 kata)
SHA256-ISI        : 7bb6eb8783a5
ID-MASUK          : [BATAS-055]  <-- cocokkan dengan ID-KELUAR di akhir part_055_dari_151.md
TERSAMBUNG-DARI   : part_055_dari_151.md (berakhir di kata global #221,306)
AKHIR-BAGIAN-LALU : "... [https://ping.playit.gg/](https://ping.playit.gg/) dari browser Anda untuk melihat latensi aktual dari jaringan ISP Anda menuju node Singapore."
AWAL-BAGIAN-INI   : "Cek Node Tunnel Aktif: Jika agen playit sudah terpasang, buka [http://ping.gl.ply.gg](http://ping.gl.ply.gg) dari perangkat pemain untuk ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Cek Node Tunnel Aktif: Jika agen playit sudah terpasang, buka [http://ping.gl.ply.gg](http://ping.gl.ply.gg) dari perangkat pemain untuk memastikan tunnel tidak nyasar ke luar Singapura.

Jika server hanya dimainkan bersama teman dekat atau anggota komunitas yang mau memasang aplikasi klien, Tailscale memberikan performa paling responsif tanpa tambahan biaya; gunakan Playit.gg apabila Anda ingin server terbuka untuk publik lewat play.evdev.my.id tanpa mewajibkan pemain menginstal VPN.

boleh gunakan playit.gg

Untuk menghubungkan server Minecraft (Velocity di port 25565 dan Geyser Bedrock di port 19132) ke publik melalui Playit.gg dan subdomain play.evdev.my.id, ikuti langkah instalasi dan konfigurasi berikut di server Ubuntu Anda:

Pasang Agen Resmi Playit.gg dan Aktifkan Layanan Systemd
Tambahkan repositori resmi Playit.gg untuk Debian/Ubuntu agar pembaruan paket terkelola otomatis lewat apt, lalu jalankan agennya sebagai layanan latar belakang (systemd):

Bash
curl -SsL https://packages.playit.gg/keys/playit.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/playit.gpg >/dev/null
sudo chmod 0644 /usr/share/keyrings/playit.gpg
sudo curl -fsSL -o /etc/apt/sources.list.d/playit.list https://packages.playit.gg/repo-files/playit-debian.list
sudo apt update && sudo apt install -y playit
sudo systemctl enable --now playit
Verifikasi: Jalankan systemctl is-active playit dan pastikan output menampilkan active.

Tautkan Server (Claim Agent) ke Akun Playit.gg
Ambil tautan klaim otomatis yang dicetak oleh layanan playit di log systemd, lalu buka tautan tersebut dari browser di PC atau HP Anda untuk menautkan server ke akun Playit.gg:

Bash
sudo journalctl -u playit -n 30 --no-pager | grep -iE 'claim|http'
(Jika URL belum muncul, jalankan playit secara interaktif di terminal, buka URL klaim yang tampil hingga muncul tulisan Agent registered, lalu tekan Ctrl+C dan jalankan sudo systemctl restart playit.)
Verifikasi: Server Anda (evknz) muncul dengan status Online pada menu Agents di dashboard [https://playit.gg/account](https://playit.gg/account).

Buat Dua Tunnel untuk Minecraft Java (25565) dan Bedrock (19132)
Di dashboard Playit.gg, buka menu Tunnels → Add Tunnel dan buat dua rute berikut yang mengarah ke container Velocity Anda:

Tunnel 1 (Minecraft Java): Pilih tipe Minecraft Java, isi Local Address 127.0.0.1 dan Local Port 25565, lalu klik Add Tunnel.   

Tunnel 2 (Minecraft Bedrock / Geyser): Pilih tipe Minecraft Bedrock (RakNet), isi Local Address 127.0.0.1 dan Local Port 19132, lalu klik Add Tunnel.   

Catat alamat hostname dan nomor port yang diberikan Playit untuk masing-masing tunnel (contoh: contoh-nama.gl.joinmc.link:12345 untuk Java, dan contoh-nama.gl.ply.gg:54321 untuk Bedrock).

Verifikasi: Kedua tunnel berstatus Active di dashboard Playit.gg dan mengarah ke 127.0.0.1:25565 serta 127.0.0.1:19132.

Hubungkan Subdomain play.evdev.my.id di DNS Cloudflare
Fitur External Domain bawaan Playit hanya tersedia pada paket Premium, sehingga pada paket Free Playit memberikan alamat statis beserta port acak. Anda tetap bisa mengarahkan play.evdev.my.id secara gratis di dashboard DNS Cloudflare (evdev.my.id → DNS → Records) dengan dua record berikut:

Record CNAME (Alamat Utama):

Type: CNAME | Name: play | Target: hostname Java dari Playit (misalnya contoh-nama.gl.joinmc.link)

Proxy status: Pastikan diubah ke DNS only (awan abu-abu) — jika dibiarkan oranye, proxy Cloudflare akan memblokir koneksi game.

Record SRV (Agar Pemain Java Tidak Perlu Mengetik Port):

Type: SRV | Name: _minecraft._tcp.play

Priority: 0 | Weight: 5 | Port: masukkan nomor port Java dari Playit (misalnya 12345) | Target: play.evdev.my.id

(Catatan Bedrock: Client Minecraft Bedrock tidak membaca record SRV, sehingga pemain Bedrock memasukkan alamat play.evdev.my.id — atau hostname Bedrock dari Playit jika alamatnya berbeda — beserta nomor port Bedrock yang diberikan Playit.)

Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal hingga mengembalikan port dan target Anda, lalu uji masuk lewat game client Minecraft menggunakan alamat play.evdev.my.id.

Selaraskan Playit dengan UFW & Failover LAN ↔ Wi-Fi
Anda tidak perlu membuka port tambahan di UFW karena agen playit membuat koneksi keluar (outbound) ke server Playit, sehingga firewall host tetap terkunci rapat. Agar tunnel langsung menyambung ulang tanpa menunggu timeout saat server berpindah dari kabel LAN (enp2s0) ke Wi-Fi (wlp3s0), tambahkan systemctl try-restart playit ke dalam skrip homelab-sync-ip.sh:

Bash
sudo sed -i 's|systemctl restart avahi-daemon >/dev/null 2>&1 \|\| true|systemctl restart avahi-daemon >/dev/null 2>&1 \|\| true\nsystemctl try-restart playit >/dev/null 2>&1 \|\| true|' /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Jalankan grep -n 'playit' /usr/local/bin/homelab-sync-ip.sh dan pastikan baris systemctl try-restart playit sudah terpasang di bawah baris avahi-daemon.

evankece325@evknz:~$ curl -SsL https://packages.playit.gg/keys/playit.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/playit.gpg >/dev/null

sudo chmod 0644 /usr/share/keyrings/playit.gpg

sudo curl -fsSL -o /etc/apt/sources.list.d/playit.list https://packages.playit.gg/repo-files/playit-debian.list

sudo apt update && sudo apt install -y playit

sudo systemctl enable --now playit

[sudo: authenticate] Password:

sudo: Authentication failed, try again.

[sudo: authenticate] Password:

Hit:1 https://download.docker.com/linux/ubuntu resolute InRelease

Get:2 https://pkgs.tailscale.com/stable/ubuntu resolute InRelease

Hit:3 http://security.ubuntu.com/ubuntu resolute-security InRelease

Hit:4 https://packages.playit.gg/data/debian ./ InRelease

Hit:5 https://pkg.cloudflare.com/cloudflared any InRelease

Hit:6 http://archive.ubuntu.com/ubuntu resolute InRelease

Hit:7 http://archive.ubuntu.com/ubuntu resolute-updates InRelease

Hit:8 http://archive.ubuntu.com/ubuntu resolute-backports InRelease

Ign:9 https://packagecloud.io/ookla/speedtest-cli/ubuntu resolute InRelease

Err:10 https://packagecloud.io/ookla/speedtest-cli/ubuntu resolute Release

404 Not Found [IP: 2600:1f1c:2e5:6901:a2de:ed5b:2afb:2531 443]

Error: The repository 'https://packagecloud.io/ookla/speedtest-cli/ubuntu resolute Release' does not have a Release file.

Notice: Updating from such a repository can't be done securely, and is therefore disabled by default.

Notice: See apt-secure(8) manpage for repository creation and user configuration details.

evankece325@evknz:~$

Repositori playit.gg sudah berhasil ditambahkan (Hit:4), tetapi sudo apt update berhenti sebelum menginstal playit karena repositori pihak ketiga ookla/speedtest-cli belum menyediakan paket untuk kode rilis Ubuntu resolute (26.04) dan hanya mendukung hingga rilis jammy.

Alihkan Kode Rilis Repositori Ookla ke jammy dan Pasang playit
Ubah kode rilis resolute menjadi jammy pada berkas sumber Ookla agar apt update berjalan bersih dan speedtest tetap berfungsi, lalu lanjutkan instalasi serta aktifkan layanan playit:

Bash
sudo sed -i 's/resolute/jammy/g' /etc/apt/sources.list.d/*speedtest* /etc/apt/sources.list.d/*ookla* 2>/dev/null || true
sudo apt update && sudo apt install -y playit
sudo systemctl enable --now playit
Verifikasi: Proses apt update selesai tanpa error 404 Not Found dan perintah systemctl is-active playit mengembalikan active.

Ambil Tautan Klaim Agen dari Log playit
Tampilkan URL registrasi yang dibuat oleh layanan playit, lalu buka tautan tersebut di browser Anda untuk menautkan server evknz ke akun Playit.gg:

Bash
sudo journalctl -u playit -n 30 --no-pager | grep -iE 'claim|http'
(Jika URL klaim belum muncul di log systemd, jalankan perintah playit secara interaktif di terminal, buka URL yang muncul di browser hingga tertulis terhubung, lalu tekan Ctrl+C dan jalankan sudo systemctl restart playit.)
Verifikasi: Server evknz tercatat berstatus Online pada menu Agents di dashboard Playit.gg.

Buat Tunnel Game dan Pasang Record DNS di Cloudflare (play.evdev.my.id)

Di dashboard Playit.gg (Tunnels → Add Tunnel), buat dua tunnel untuk agen evknz: Minecraft Java ke 127.0.0.1:25565 dan Minecraft Bedrock ke 127.0.0.1:19132, lalu salin alamat hostname dan port masing-masing.

Di dashboard DNS Cloudflare untuk domain evdev.my.id, tambahkan record CNAME dengan nama play yang mengarah ke hostname Java Playit dengan status DNS only (awan abu-abu), serta record SRV dengan nama _minecraft._tcp.play, Priority 0, Weight 5, Port sesuai port Java Playit, dan Target play.evdev.my.id.

Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id hingga mengembalikan nomor port dan target Playit, lalu uji koneksi masuk dari client Minecraft ke play.evdev.my.id.

Tumchya screenshot madhye tumhi Playit.gg chya Setup page (playit.gg/account/setup) var aahat, jithe + Create new tunnel, Get a custom domain, Host Foundry VTT, ani New Agent Wizard he पर्याय (options) disat aahet. Tumcha Ubuntu server (evknz) Minecraft Java (25565) ani Bedrock (19132) sathi jodnyasathi aadhi server agent link kara ani nantar tunnel tayar kara.   
image_18a5a5.png

Ubuntu Server var playit Agent Install ani Link Kara
Jar tumhi ajun terminal madhye Ookla repository fix karun playit install kele nasel, tar aadhi Ubuntu terminal madhye pudhil commands run kara:

Bash
sudo sed -i 's/resolute/jammy/g' /etc/apt/sources.list.d/*speedtest* /etc/apt/sources.list.d/*ookla* 2>/dev/null || true
sudo apt update && sudo apt install -y playit
sudo systemctl enable --now playit
sudo journalctl -u playit -n 30 --no-pager | grep -iE 'claim|http'
Terminal madhye disnari claim URL browser madhye ughada (kinva Playit.gg page var New Agent Wizard var click karun agent link kara).
Tapasani (Verification): Playit.gg dashboard chya varच्या Agents tab madhye tumcha evknz server Online status madhye disla pahije.   
image_18a5a5.png

Minecraft Java (25565) ani Bedrock (19132) sathi Don Tunnel Tayar Kara
Setup page var + Create new tunnel var click kara (kinva Tunnels tab madhe ja) ani pudhil don tunnels add kara:

Tunnel 1 (Minecraft Java): Tunnel type Minecraft Java nivada, Local Address 127.0.0.1 ani Local Port 25565 taka, ani save kara.

Tunnel 2 (Minecraft Bedrock / Geyser): Punha + Create new tunnel var click karun Minecraft Bedrock (RakNet) nivada, Local Address 127.0.0.1 ani Local Port 19132 taka, ani save kara.   
image_18a5a5.png

Get a custom domain ya option var click karu naka, karan tyasathi Playit Premium lagte; tumhi tumcha evdev.my.id domain Cloudflare DNS madhun fukat vapru shakta.
Tapasani (Verification): Tunnels tab madhye donhi tunnels Active disatil ani pratyek tunnel sathi ek public hostname (udaharanaarth ...joinmc.link) ani port number milel.

Cloudflare DNS Madhe play.evdev.my.id Joda
Cloudflare dashboard madhye evdev.my.id chya DNS → Records madhe jaun pudhil don records add kara:

CNAME Record: Name play, Target Playit ne dilela Java hostname taka, ani Proxy status DNS only (grey cloud) theva.

SRV Record (Java players na port type karava lagu naye mhanun): Name _minecraft._tcp.play, Priority 0, Weight 5, Port madhe Playit cha Java port number taka, ani Target play.evdev.my.id theva.

Tapasani (Verification): Ubuntu terminal madhye dig +short SRV _minecraft._tcp.play.evdev.my.id run kelyavar tumcha Playit port ani target hostname parat aala pahije, ani Minecraft client madhun play.evdev.my.id varun server join hota aala pahije.

b indo

Pada halaman Setup Playit.gg tersebut, tautkan agen server Ubuntu (evknz) terlebih dahulu sebelum membuat tunnel untuk Minecraft Java (25565) dan Bedrock (19132).   
image_18a5a5.png

Pasang dan Tautkan Agen playit di Server Ubuntu
Jika instalasi playit sebelumnya tertahan karena galat 404 pada repositori Ookla (resolute), ubah kode rilis repositori tersebut ke jammy, lanjutkan instalasi playit, lalu ambil tautan klaim agen dari log layanan:

Bash
sudo sed -i 's/resolute/jammy/g' /etc/apt/sources.list.d/*speedtest* /etc/apt/sources.list.d/*ookla* 2>/dev/null || true
sudo apt update && sudo apt install -y playit
sudo systemctl enable --now playit
sudo journalctl -u playit -n 30 --no-pager | grep -iE 'claim|http'
Buka tautan klaim yang muncul di terminal pada browser Anda (atau klik New Agent Wizard pada halaman Setup untuk menautkan agen).
Verifikasi: Buka tab Agents di bagian atas dashboard Playit.gg dan pastikan server evknz sudah tercatat dengan status Online.   
image_18a5a5.png

Buat Dua Tunnel untuk Minecraft Java (25565) dan Bedrock (19132)
Klik + Create new tunnel pada halaman Setup (atau masuk ke tab Tunnels), lalu buat dua rute berikut:

Tunnel 1 (Minecraft Java): Pilih tipe Minecraft Java, isi Local Address 127.0.0.1 dan Local Port 25565, lalu simpan.

Tunnel 2 (Minecraft Bedrock / Geyser): Klik + Create new tunnel kembali, pilih tipe Minecraft Bedrock (RakNet), isi Local Address 127.0.0.1 dan Local Port 19132, lalu simpan.

Abaikan menu Get a custom domain karena fitur tersebut memerlukan paket Playit Premium; Anda tetap bisa menghubungkan play.evdev.my.id secara gratis melalui DNS Cloudflare.
Verifikasi: Buka tab Tunnels dan pastikan kedua tunnel berstatus Active serta menampilkan alamat publik (misalnya ...joinmc.link) beserta nomor port masing-masing.   
image_18a5a5.png

Hubungkan Subdomain play.evdev.my.id di DNS Cloudflare
Buka dashboard Cloudflare untuk domain evdev.my.id → DNS → Records, lalu tambahkan dua record berikut:

Record CNAME: Isi Name dengan play, Target dengan alamat hostname Java dari Playit (contoh: ...joinmc.link), dan pastikan Proxy status diatur ke DNS only (awan abu-abu).

Record SRV (agar pemain Java tidak perlu memasukkan nomor port): Isi Name dengan _minecraft._tcp.play, Priority 0, Weight 5, Port sesuai nomor port Java yang diberikan Playit, dan Target play.evdev.my.id.

(Catatan Bedrock: Client Minecraft Bedrock tidak membaca record SRV, sehingga pemain Bedrock masuk menggunakan alamat play.evdev.my.id beserta nomor port Bedrock dari Playit.)
Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal Ubuntu hingga mengembalikan nomor port dan target Playit, lalu uji koneksi masuk dari client Minecraft menggunakan alamat play.evdev.my.id.

saya belum bisa terhubung ke servernya

Untuk mengetahui apakah koneksi tertahan di agen Playit.gg, container server Minecraft, atau pengaturan DNS Cloudflare, jalankan empat langkah pengecekan berurutan berikut:

Pastikan Agen playit dan Container Velocity/PaperMC Aktif di Server
Jalankan perintah berikut di terminal Ubuntu untuk memastikan layanan playit sudah terhubung ke akun Anda dan port Minecraft lokal (25565 & 19132) sedang mendengarkan koneksi:

Bash
systemctl status playit --no-pager | head -n 15
sudo ss -tulpn | grep -E '25565|19132|25555'
docker ps --filter "name=f32b74ed" --filter "name=9c4f24b6" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Layanan playit berstatus active (running) tanpa pesan galat autentikasi/klaim, kedua container berstatus Up, dan port 25565 (TCP) serta 19132 (UDP) muncul pada output ss.

Uji Koneksi Menggunakan Alamat Bawaan Playit.gg Terlebih Dahulu
Buka dashboard Playit.gg (Tunnels), salin alamat asli tunnel Anda beserta nomor portnya (contoh: nama-tunnel.gl.joinmc.link:12345 untuk Java, atau nama-tunnel.gl.ply.gg:54321 untuk Bedrock), lalu coba masuk langsung lewat alamat tersebut di game client Minecraft:

Jika alamat bawaan Playit.gg berhasil masuk: Tunnel dan server sudah berfungsi normal; penyebab gagalnya play.evdev.my.id ada pada record DNS Cloudflare (lanjut ke Langkah 3).

Jika alamat bawaan Playit.gg juga gagal: Periksa kembali pengaturan Local Address (127.0.0.1) dan Local Port (25565 untuk Java / 19132 untuk Bedrock) pada dashboard tunnel Playit.gg, atau jalankan sudo systemctl restart playit.

Verifikasi: Server menampilkan MOTD/jumlah pemain dan bisa dimasuki menggunakan alamat asli dari Playit.gg.

Periksa Record CNAME dan SRV di DNS Cloudflare (evdev.my.id)
Kesalahan paling sering saat menghubungkan Playit.gg ke subdomain sendiri terletak pada tiga pengaturan berikut:

Status Proxy (CNAME): Record CNAME dengan nama play wajib memakai status DNS only (awan abu-abu). Jika ikon awan berwarna oranye (Proxied), trafik game otomatis diblokir oleh proxy web Cloudflare.

Format Record SRV (Khusus Java): Pastikan Name diisi _minecraft._tcp.play (atau Service _minecraft, Protocol TCP, Name play jika form Cloudflare memisahkannya), Port diisi nomor port acak dari Playit.gg (bukan 25565), dan Target diisi play.evdev.my.id.

Khusus Pemain Bedrock (HP/Windows Bedrock): Client Bedrock tidak membaca record SRV, sehingga di menu Add Server Minecraft Bedrock Anda tetap wajib mengganti kolom Port dari 19132 menjadi nomor port Bedrock yang diberikan Playit.gg.

Cek hasil resolusi DNS dari terminal Ubuntu:

Bash
dig +short CNAME play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id
Verifikasi: Perintah pertama menampilkan alamat hostname Playit (...joinmc.link.) dan perintah kedua menampilkan 0 5 <port-playit> play.evdev.my.id..

Pantau Log Velocity Saat Mencoba Masuk
Jika layar Minecraft memunculkan pesan penolakan tertentu (bukan sekadar Can't connect to server), pantau log proxy Velocity secara real-time saat Anda menekan tombol Join Server:

Bash
docker logs -f --tail 25 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
(Tekan Ctrl+C untuk keluar dari tampilan log.)

Verifikasi: Muncul baris log percobaan koneksi masuk dari pemain beserta detail penyebabnya jika ditolak (misalnya perbedaan versi client atau server backend survival sedang dalam mode hibernasi/memuat dunia).

Jika masih belum terhubung setelah empat langkah di atas, pesan error apa yang muncul di layar Minecraft Anda (serta apakah Anda mengujinya dari edisi Java atau Bedrock), dan bagaimana hasil output dari Langkah 1 serta Langkah 3?

evankece325@evknz:~$ systemctl status playit --no-pager | head -n 15

sudo ss -tulpn | grep -E '25565|19132|25555'

docker ps --filter "name=f32b74ed" --filter "name=9c4f24b6" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

● playit.service - Playit Agent

Loaded: loaded (/usr/lib/systemd/system/playit.service; enabled; preset: enabled)

Active: active (running) since Sun 2026-12-13 06:01:44 WIB; 16h ago

Invocation: 3980dcec8ee842cb8dc168103783041d

Docs: https://playit.gg

Main PID: 1249 (playitd)

Tasks: 6 (limit: 23036)

Memory: 15.5M (peak: 16.1M)

CPU: 1min 22.714s

CGroup: /system.slice/playit.service

└─1249 /opt/playit/playitd --secret-path /etc/playit/playit.toml --socket-path /run/playit/playitd.sock -l /var/log/playit/playit.log



Des 13 06:01:44 evknz systemd[1]: Started playit.service - Playit Agent.

[sudo: authenticate] Password:

udp UNCONN 0 0 0.0.0.0:19132 0.0.0.0:* users:(("docker-proxy",pid=510146,fd=8))

udp UNCONN 0 0 0.0.0.0:25555 0.0.0.0:* users:(("docker-proxy",pid=509852,fd=8))

udp UNCONN 0 0 0.0.0.0:25565 0.0.0.0:* users:(("docker-proxy",pid=510164,fd=8))

tcp LISTEN 0 4096 0.0.0.0:19132 0.0.0.0:* users:(("docker-proxy",pid=510140,fd=8))

tcp LISTEN 0 4096 0.0.0.0:25555 0.0.0.0:* users:(("docker-proxy",pid=509845,fd=8))

tcp LISTEN 0 4096 0.0.0.0:25565 0.0.0.0:* users:(("docker-proxy",pid=510156,fd=8))

NAMES STATUS PORTS

f32b74ed-cbe2-49fc-8e19-d5f192bb846e Up 4 hours 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 Up 4 hours 0.0.0.0:25555->25555/tcp, 0.0.0.0:25555->25555/udp

evankece325@evknz:~$

Container Minecraft (Velocity di port 25565 dan 19132, serta PaperMC di port 25555) sudah berjalan normal dan mendengarkan koneksi lokal, sedangkan layanan playit.service ternyata sudah terpasang sebelumnya dengan berkas konfigurasi /etc/playit/playit.toml dan log /var/log/playit/playit.log. Penyebab gagal terhubung sekarang berada di antara status tautan agen pada /var/log/playit/playit.log atau record DNS play.evdev.my.id di Cloudflare.

Periksa Status Tautan Agen dan Log playitd
Baca isi log /var/log/playit/playit.log dan konfigurasi /etc/playit/playit.toml untuk memastikan agen playitd sudah tertaut ke akun Playit.gg yang sedang Anda buka di browser:

Bash
sudo tail -n 35 /var/log/playit/playit.log
echo "--- CONFIG ---"
sudo cat /etc/playit/playit.toml 2>/dev/null || true
Jika muncul tautan [https://playit.gg/claim/](https://playit.gg/claim/)... pada log (atau playit.toml masih kosong): Salin tautan klaim tersebut dan buka di browser yang sudah login ke Playit.gg hingga muncul konfirmasi tertaut, lalu jalankan sudo systemctl restart playit.

Jika playit.toml berisi kunci lama dari akun berbeda: Cadangkan berkas lama (sudo mv /etc/playit/playit.toml /etc/playit/playit.toml.bak), jalankan sudo systemctl restart playit, lalu ambil tautan claim baru dari /var/log/playit/playit.log.

Verifikasi: Log /var/log/playit/playit.log menampilkan status tunnel terhubung (tunnel running / control channel connected) tanpa pesan claim atau unauthorized, dan agen muncul berstatus Online di tab Agents Playit.gg.

Periksa Resolusi DNS play.evdev.my.id dan Konfigurasi Cloudflare
Uji apakah subdomain play.evdev.my.id sudah mengarah ke alamat tunnel Playit.gg yang aktif:

Bash
dig +short CNAME play.evdev.my.id
dig +short SRV _minecraft._tcp.play.evdev.my.id
Record CNAME: Pastikan di dashboard DNS Cloudflare (evdev.my.id) terdapat record CNAME bernama play yang mengarah ke alamat hostname tunnel Playit Anda (contoh: ...joinmc.link) dengan status DNS only (ikon awan abu-abu, bukan oranye).

Record SRV (Khusus Minecraft Java): Pastikan terdapat record SRV dengan Name _minecraft._tcp.play, Priority 0, Weight 5, Port diisi nomor port acak dari Playit.gg (bukan 25565), dan Target play.evdev.my.id.

Verifikasi: Perintah dig pertama mengembalikan alamat ...joinmc.link. dan perintah kedua mengembalikan 0 5 <port-playit> play.evdev.my.id..

Uji Masuk via Alamat Asli Playit.gg dan Pantau Log Velocity
Salin alamat publik langsung dari tab Tunnels di dashboard Playit.gg (misalnya nama-tunnel.gl.joinmc.link:12345 untuk Java, atau nama-tunnel.gl.ply.gg:54321 untuk Bedrock dengan kolom port diisi port Bedrock dari Playit), lalu uji masuk di Minecraft sambil memantau log proxy Velocity secara real-time:

Bash
docker logs -f --tail 20 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
(Tekan Ctrl+C untuk keluar dari tampilan log.)

Verifikasi: Muncul log koneksi masuk dari username Anda pada terminal Velocity. Jika masuk lewat alamat asli Playit.gg berhasil tetapi play.evdev.my.id gagal, tunggu 1–3 menit untuk propagasi DNS Cloudflare atau periksa kembali ikon awan abu-abu pada record CNAME; jika keduanya gagal, tempelkan output /var/log/playit/playit.log dari Langkah 1 dan pesan error yang tampil di layar Minecraft.

evankece325@evknz:~$ sudo tail -n 35 /var/log/playit/playit.log

echo "--- CONFIG ---"

sudo cat /etc/playit/playit.toml 2>/dev/null || true

2026-12-13T10:34:35.223686Z ERROR playit_agent_core::agent_control::maintained_control: failed to send ping error=IoError(Os { code: 101, kind: NetworkUnreachable, message: "Network unreachable" })

2026-12-13T11:09:34.474925Z WARN playit_agent_core::agent_control::maintained_control: control session expired; reconnecting reason=FlowChanged

2026-12-13T11:09:34.716649Z ERROR playit_agent_core::agent_control::connected_control: got unexpected response from register request other=Response(ControlRpcMessage { request_id: 1, content: Unauthorized })

2026-12-13T11:09:36.812573Z WARN playit_agent_core::agent_control::maintained_control: control session expired; reconnecting reason=SessionNotSetup

2026-12-13T11:09:40.202681Z WARN playit_agent_core::agent_control::maintained_control: control session expired; reconnecting reason=FlowChanged

2026-12-13T11:09:41.524710Z WARN playit_agent_core::agent_control::maintained_control: control session expired; reconnecting reason=SessionNotSetup

2026-12-13T11:15:43.257430Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.29:49972, peer_addr: 66.42.93.57:37720, data_center_id: 7, tunnel_id: 5248313, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43786, token: 2c006f93b9dd1dc334422a5d3993580e3b52c3ab0a6b1e7e5f00000000002d7f6b00000000006eabd50000000000501539399bab0a00000000070000000000000001000400292800ffffffff0f1e7761736861626c652d756e61626c652e676c2e6a6f696e6d632e6c696e6bc33401501df7c8b348e7b3c89c9739bda9bd2a } } id=4

2026-12-13T11:15:43.867157Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.29:49972, peer_addr: 66.42.93.57:37734, data_center_id: 7, tunnel_id: 5248313, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43786, token: 2c008a93b9dd1dc334422a5d399366b7bcbac7ab0a6b1e7e5f00000000002d7f6b00000000006eabd500000000005015393b84ab0a0000000007000000000000000100070044250089061e7761736861626c652d756e61626c652e676c2e6a6f696e6d632e6c696e6bc334021d000b506c6179697450726f626500000000000000000000000000000000ab82480761f51870ba096dc6cd42ec9f } } id=5

2026-12-13T14:46:06.138334Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:46:12.148627Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="email_not_verified"

2026-12-13T14:46:15.148365Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:46:18.151285Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="email_not_verified"

2026-12-13T14:46:27.145988Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:46:30.153525Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="email_not_verified"

2026-12-13T14:46:33.142979Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:46:54.145355Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="email_not_verified"

2026-12-13T14:46:57.154675Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:47:03.148740Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="email_not_verified"

2026-12-13T14:47:06.144771Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:47:27.143517Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="email_not_verified"

2026-12-13T14:47:30.156236Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:47:55.114949Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="email_not_verified"

2026-12-13T14:47:57.140623Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:48:03.146855Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=2 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:48:09.144998Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:48:12.152915Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=2 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:48:15.146146Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=1 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:48:21.135504Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=2 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:50:42.166044Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=3 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:50:48.143970Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=2 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:50:51.158271Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=3 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:50:54.143296Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=2 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:51:03.140009Z INFO playitd::daemon: playit tunnel state updated agent_id=b4db8152-9980-472b-83d7-bfde75d11963 tunnel_count=3 pending_tunnel_count=0 disabled_tunnel_count=0 account_status="verified"

2026-12-13T14:52:22.093951Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.220:32912, peer_addr: 66.42.93.57:40286, data_center_id: 7, tunnel_id: 5284918, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43786, token: 2c007093b9dddc8090422a5d399d5e515393f1ab0a6b1eb12500000000002d7f6b00000000006eabd5000000000050a43683c8ab0a00000000070000000000000001000d002a2900ffffffff0f1f6669677572652d7265636569766572732e676c2e6a6f696e6d632e6c696e6b809001317d4e1f8cda7324b4bb2dd5cd8578f2 } } id=6

2026-12-13T14:52:22.885514Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.220:32912, peer_addr: 66.42.93.57:40300, data_center_id: 7, tunnel_id: 5284918, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43786, token: 2c008b93b9dddc8090422a5d399d6c4c94b796ab0a6b1eb12600000000002d7f6b00000000006eabd5000000000050a436d752ab0a00000000070000000000000001000b0045260089061f6669677572652d7265636569766572732e676c2e6a6f696e6d632e6c696e6b8090021d000b506c6179697450726f626500000000000000000000000000000000a85574113fc91e670bb6b4ce01ca1cb0 } } id=7

--- CONFIG ---

secret_key = "fdab19c7a8372b79507108d095b92a69f2ca78280b7f96f71a1b377b0cce85b2"

evankece325@evknz:~$

Agen playitd di server Anda sudah terverifikasi (account_status="verified") dan log mencatat probe Playit.gg sudah masuk ke tunnel figure-receivers.gl.joinmc.link pada port 32912 (serta tunnel lama washable-unable.gl.joinmc.link:49972). Artinya jalur dari internet ke server Ubuntu sudah aktif, dan hambatan saat ini berada di DNS play.evdev.my.id, target port pada dashboard Playit.gg, atau penolakan di sisi Velocity/PaperMC.

Lakukan empat langkah berikut secara berurutan untuk menemukan titik putusnya:

Uji Masuk Langsung Menggunakan Alamat Bawaan Playit.gg
Buka game client Minecraft Anda dan coba sambungkan langsung menggunakan alamat tunnel aktif yang tercatat di log server:

Minecraft Java: Masukkan alamat figure-receivers.gl.joinmc.link:32912 (atau salin alamat + port terbaru dari menu Tunnels di dashboard Playit.gg).

Minecraft Bedrock: Salin alamat dan nomor port Bedrock dari menu Tunnels di dashboard Playit.gg, lalu masukkan ke kolom Server Address dan Port (jangan biarkan port tetap 19132).

Verifikasi: Jika alamat bawaan Playit.gg ini berhasil menampilkan MOTD dan masuk ke server, berarti tunnel sudah normal dan masalahnya murni ada pada pengaturan DNS Cloudflare di Langkah 2.

Periksa Record DNS play.evdev.my.id di Cloudflare dan Bersihkan Cache DNS
Di log Anda tercatat beberapa kali perubahan jumlah tunnel (tunnel_count=1 hingga 3), sehingga alamat/port tunnel bisa berbeda dari yang dimasukkan ke Cloudflare. Jalankan perintah berikut di terminal Ubuntu untuk melihat hasil DNS saat ini:

Bash
dig +short CNAME play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id
Pastikan pengaturan di dashboard Cloudflare (evdev.my.id → DNS → Records) sesuai dengan tunnel aktif di dashboard Playit.gg:

Record CNAME: Name play, Target figure-receivers.gl.joinmc.link (sesuaikan dengan hostname Java aktif di Playit), dan Proxy status wajib DNS only (ikon awan abu-abu, bukan oranye).

Record SRV (Khusus Java): Name _minecraft._tcp.play, Priority 0, Weight 5, Port 32912 (sesuaikan dengan port Java aktif di Playit), dan Target play.evdev.my.id.

Catatan Bedrock: Client Bedrock tidak membaca record SRV, sehingga pemain Bedrock harus mengisi alamat play.evdev.my.id dan mengganti kolom Port menjadi nomor port Bedrock dari Playit.

Di komputer Windows Anda, buka Command Prompt/PowerShell lalu jalankan ipconfig /flushdns sebelum mencoba ulang play.evdev.my.id.

Verifikasi: Perintah dig mengembalikan figure-receivers.gl.joinmc.link. dan 0 5 32912 play.evdev.my.id., serta alamat play.evdev.my.id dapat terhubung di Minecraft.

Pastikan Local Address dan Local Port di Dashboard Playit.gg Tidak Salah Sasaran
Buka [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels), hapus tunnel lama/ganda yang tidak terpakai agar tidak membingungkan, lalu periksa detail dua tunnel yang tersisa:

Tunnel Minecraft Java: Pastikan Local Address bernilai 127.0.0.1 dan Local Port bernilai 25565 (port Velocity).

Tunnel Minecraft Bedrock (RakNet): Pastikan Local Address bernilai 127.0.0.1 dan Local Port bernilai 19132 (port Geyser di Velocity).

Verifikasi: Kedua tunnel berstatus Active/Connected dan mengarah ke port 25565 serta 19132.

Pantau Log Velocity Saat Menekan tombol Join Server
Jika server sudah terbaca (ping hijau di daftar server) tetapi gagal masuk saat diklik, jalankan pemantauan log Velocity di terminal Ubuntu lalu coba masuk dari Minecraft:

Bash
docker logs -f --tail 25 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
(Tekan Ctrl+C untuk keluar dari log.)

Verifikasi: Terminal menampilkan log koneksi masuk Anda beserta alasan spesifik jika ditolak (misalnya perbedaan versi Minecraft client atau backend survival sedang dibangunkan dari mode hibernasi).

Jika masih gagal, tuliskan pesan error persis yang muncul di layar Minecraft (serta apakah Anda memakai Java atau Bedrock) dan tempelkan hasil perintah dig dari Langkah 2.

evankece325@evknz:~$ dig +short CNAME play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id

mcgraw-protests.tun.ply.gg.

0 5 25565 play.evdev.my.id.

evankece325@evknz:~$

Penyebab gagal terhubung sudah terlihat jelas pada hasil dig tersebut: record SRV Anda masih mengarah ke port 25565 (0 5 25565 play.evdev.my.id.), yang merupakan port lokal Velocity di Ubuntu, bukan port publik 5 digit yang dialokasikan oleh Playit.gg. Selain itu, berdasarkan log playit.log terakhir, alamat publik tunnel aktif Anda tercatat sebagai figure-receivers.gl.joinmc.link pada port 32912, sedangkan mcgraw-protests.tun.ply.gg adalah hostname alokasi internal tunnel. Karena Minecraft Java mengambil nomor port dari record SRV, client Anda mencoba menghubungi server relay Playit di port 25565 dan ditolak.

Pastikan Alamat & Nomor Port Publik Aktif di Dashboard Playit.gg

Buka [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels) dan klik tunnel Minecraft Java Anda (pastikan Local Address bernilai 127.0.0.1 dan Local Port bernilai 25565).

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 56 dari 151
FILE-INI          : part_056_dari_151.md
KATA-GLOBAL       : #221,307 s.d. #225,310 dari 650,101 kata
SHA256-ISI        : 7bb6eb8783a5
ID-KELUAR         : [BATAS-056]  --> cocokkan dengan ID-MASUK di awal part_057_dari_151.md
BERLANJUT-KE      : part_057_dari_151.md (dimulai di kata global #225,311)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... klik tunnel Minecraft Java Anda (pastikan Local Address bernilai 127.0.0.1 dan Local Port bernilai 25565)."
AWAL-BAGIAN-BARU  : "Salin alamat publik (Shareable Address) beserta nomor port 5 digit yang aktif di bagian atas ..."
=============================================================== -->
