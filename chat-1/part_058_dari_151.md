<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 58 dari 151
FILE-INI          : part_058_dari_151.md
KATA-GLOBAL       : #229,322 s.d. #233,329 dari 650,101 kata (4,008 kata)
SHA256-ISI        : 516ce1fdb5b7
ID-MASUK          : [BATAS-057]  <-- cocokkan dengan ID-KELUAR di akhir part_057_dari_151.md
TERSAMBUNG-DARI   : part_057_dari_151.md (berakhir di kata global #229,321)
AKHIR-BAGIAN-LALU : "... Sebagai pengujian cadangan jika DNS ISP masih bermasalah dengan SRV, Anda juga bisa memasukkan play.evdev.my.id:32912."
AWAL-BAGIAN-INI   : "Minecraft Bedrock: Client Bedrock tidak membaca record SRV dan tidak dapat melewati tunnel TCP Java ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Minecraft Bedrock: Client Bedrock tidak membaca record SRV dan tidak dapat melewati tunnel TCP Java 32912. Anda wajib membuat satu tunnel terpisah di Playit.gg bertipe Minecraft Bedrock (RakNet) dengan Origin 127.0.0.1:19132, lalu memasukkan alamat hostname tunnel Bedrock tersebut beserta nomor port 5 digit tunnel Bedrock di menu server Minecraft Bedrock.

Verifikasi: Daftar server di game client menampilkan bar sinyal hijau dan MOTD server Anda saat memakai play.evdev.my.id.

Jika setelah mengubah target SRV dan DNS Windows koneksi ke play.evdev.my.id masih gagal, apa pesan error persis yang muncul di layar Minecraft dan bagaimana hasil output dari dua perintah nslookup pada Langkah 2?

Dari kedua tangkapan layar pengaturan DNS Cloudflare tersebut, terdapat dua hal yang menyebabkan play.evdev.my.id gagal tersambung di Minecraft Java:

Target SRV menunjuk ke CNAME (play.evdev.my.id): Pada record _minecraft._tcp.play, kolom Target masih diisi play.evdev.my.id yang berstatus CNAME, padahal standar DNS dan client Minecraft Java mewajibkan target SRV menunjuk langsung ke hostname asli yang memiliki record IP (cheerleader-circa.tun.ply.gg), bukan ke alias CNAME lain.   
Screenshot 2026-12-14 002359.png

Terdapat dua hostname Playit berbeda (mc vs play): Di daftar DNS tercatat dua subdomain berbeda—mc.evdev.my.id mengarah ke cheerleader-refusal.tun.ply.gg dan play.evdev.my.id mengarah ke cheerleader-circa.tun.ply.gg—sehingga hostname dan nomor portnya perlu dipastikan cocok dengan tunnel yang sedang aktif di tab Minecraft Java - playit.gg.   
Screenshot 2026-12-14 002351.png

Pastikan Alamat & Nomor Port Tunnel Aktif di Tab Minecraft Java - playit.gg

Buka tab Minecraft Java - playit.gg di browser Anda dan periksa alamat publik yang tampil (cheerleader-circa.tun.ply.gg atau cheerleader-refusal.tun.ply.gg).   
Screenshot 2026-12-14 002351.png

Jalankan perintah berikut di terminal server Ubuntu untuk memastikan nomor port 5 digit di balik alamat tersebut (ganti nama domainnya jika yang aktif di tab Playit adalah cheerleader-refusal.tun.ply.gg):

Bash
dig +short SRV _minecraft._tcp.cheerleader-circa.tun.ply.gg
Verifikasi: Terminal menampilkan baris 1 1 <PORT_5_DIGIT> <hostname>.tun.ply.gg. yang mengonfirmasi alamat dan nomor port aktif tunnel Anda.

Ubah Target Record SRV di Cloudflare ke Hostname Playit

Kembali ke tab DNS | Records | evdev.my.id pada bagian edit record _minecraft._tcp.play yang sedang terbuka.   
Screenshot 2026-12-14 002359.png

Ubah kolom Target dari play.evdev.my.id menjadi cheerleader-circa.tun.ply.gg (sesuaikan dengan hostname aktif dari Langkah 1), pastikan Port terisi nomor port 5 digit yang sesuai (32912), lalu klik Save.   
Screenshot 2026-12-14 002359.png

Pada record CNAME bernama play, pastikan Target juga memakai hostname yang sama (cheerleader-circa.tun.ply.gg) dengan status DNS only (awan abu-abu). Jika record mc hanya sisa tunnel lama yang tidak dipakai, Anda bisa menghapusnya agar tidak membingungkan.   
Screenshot 2026-12-14 002351.png

Verifikasi: Baris _minecraft._tcp.play di tabel DNS Cloudflare berubah menjadi 5 32912 cheerleader-circa.tun.ply.gg (tidak lagi menunjuk ke play.evdev.my.id).   
Screenshot 2026-12-14 002359.png

Atur DNS Windows ke 1.1.1.1 & Uji Masuk di Minecraft Java
Resolver DNS bawaan ISP di Indonesia sering kali gagal meneruskan query record SRV atau masih menahan cache port 25565 yang lama:

Di Windows, buka Settings → Network & internet → Wi-Fi (atau Ethernet) → Hardware properties → DNS server assignment → Edit, pilih Manual, aktifkan IPv4, lalu isi Preferred DNS 1.1.1.1 dan Alternate DNS 8.8.8.8, kemudian klik Save.

Buka Command Prompt (CMD) di Windows dan jalankan ipconfig /flushdns.

Buka Minecraft Java → Multiplayer, lalu sambungkan ke play.evdev.my.id. (Sebagai pengujian pembanding, Anda juga bisa mencoba play.evdev.my.id:32912 — jika memakai :32912 langsung berhasil sementara tanpa port gagal, masalahnya murni cache SRV di jaringan/router lokal.)

Verifikasi: Server menampilkan bar sinyal hijau dan MOTD di menu Multiplayer Minecraft Java, serta Anda dapat masuk ke dalam game tanpa pesan galat koneksi.

Bagikan Teks Error Jika Koneksi Masih Ditolak
Jika setelah mengubah target SRV dan DNS Windows koneksi masih gagal, tuliskan teks pesan error persis yang muncul di layar Minecraft (atau unggah foto layar error Minecraft beserta tab Minecraft Java - playit.gg) agar sumber penolakannya dapat langsung ditelusuri.

bagaimana untuk setup bedrock

Plugin Geyser di container Velocity Anda sudah aktif dan mendengarkan koneksi lokal pada port 19132 (UDP), sehingga Anda hanya perlu membuat tunnel UDP terpisah di Playit.gg, menghubungkannya ke DNS Cloudflare, dan memastikan mode autentikasi Geyser sesuai.

Buat Tunnel Baru Khusus Minecraft Bedrock (UDP) di Playit.gg
Tunnel Minecraft Java (25565/tcp) tidak bisa dipakai untuk Bedrock karena Minecraft Bedrock menggunakan protokol UDP (RakNet):

Buka [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels) dan klik Add Tunnel (atau buka menu Setup → + Create new tunnel).

Pada pilihan Tunnel Type, pilih Minecraft Bedrock (RakNet) (pastikan protokolnya UDP, bukan TCP).

Pilih agen server evknz, lalu isi Origin Address dengan 127.0.0.1 dan Origin Port dengan 19132, kemudian klik Add Tunnel.

Catat alamat hostname publik (misalnya nama-tunnel.gl.ply.gg) dan nomor port 5 digit yang diberikan Playit untuk tunnel Bedrock tersebut.

Verifikasi: Tunnel Bedrock muncul di daftar Tunnels Playit.gg dengan status Active/Connected dan mengarah ke 127.0.0.1:19132.

Tambahkan Record DNS di Cloudflare untuk Subdomain Bedrock
Client Minecraft Bedrock (HP maupun Windows) tidak membaca record SRV, sehingga pemain Bedrock tetap harus memasukkan nomor port 5 digit dari Playit.gg secara manual di menu server:

Buka dashboard Cloudflare → domain evdev.my.id → DNS → Records → Add record.

Buat record baru dengan pengaturan berikut agar alamatnya rapi dan terpisah dari Java:

Type: CNAME

Name: bedrock (menghasilkan alamat bedrock.evdev.my.id)

Target: tempelkan alamat hostname tunnel Bedrock dari Playit.gg (misalnya nama-tunnel.gl.ply.gg)

Proxy status: Matikan proxy menjadi DNS only (ikon awan abu-abu)

Klik Save.

Verifikasi: Jalankan dig +short A bedrock.evdev.my.id di terminal Ubuntu dan pastikan output mengembalikan IP publik relay Playit (147.185.221.x), bukan IP proxy Cloudflare (104.21.x.x atau 172.67.x.x).

Periksa Mode Autentikasi Geyser (auth-type) di Velocity
Pastikan mode login Geyser cocok dengan pengaturan online-mode pada Velocity agar pemain Bedrock tidak tertolak saat masuk:

Bash
sudo grep -nE '^(online-mode|player-info-forwarding-mode)' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
sudo grep -n 'auth-type:' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml
Jika online-mode di velocity.toml bernilai false (server mengizinkan akun non-premium/offline) dan Anda belum memakai plugin Floodgate, pastikan auth-type: di config.yml Geyser diatur ke offline (atau floodgate jika plugin Floodgate-Velocity sudah terpasang), lalu jalankan docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e apabila ada perubahan.

Verifikasi: Output grep menampilkan auth-type: offline atau auth-type: floodgate sesuai konfigurasi Velocity Anda.

Uji Masuk dari Aplikasi Minecraft Bedrock

Buka Minecraft Bedrock di HP atau PC Windows, masuk ke menu Play → Servers → Add Server.

Isi kolom Server Name bebas, Server Address dengan bedrock.evdev.my.id, dan ubah kolom Port dari 19132 menjadi nomor port 5 digit tunnel Bedrock dari Langkah 1.

Pantau log masuknya di terminal Ubuntu:

Bash
docker logs -f --tail 20 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
(Tekan Ctrl+C untuk keluar dari tampilan log.)

Verifikasi: Status server di Minecraft Bedrock menampilkan ikon sinyal hijau dan pemain Bedrock berhasil masuk ke dunia survival serta tercatat pada log Velocity ([geyser] ... has connected).

server sudah berhasil saya masuki dan ping pun stabil. tetapi muncul masalah, motd server tidak muncul dan node pada panel masih merah

Dua masalah tersebut berasal dari dua jalur terpisah: MOTD tidak muncul karena konfigurasi Server List Ping (ping-passthrough / motd) pada Velocity atau filter ping di Playit.gg belum meneruskan status server, sedangkan indikator Node masih merah karena rute subdomain Wings (node.evdev.my.id) dan pengaturan SSL/Proxy pada Pterodactyl Panel belum tersambung sepenuhnya lewat Cloudflare Tunnel.

1. Memperbaiki MOTD Server yang Tidak Muncul
Periksa Pengaturan motd dan ping-passthrough di velocity.toml
Jika ping-passthrough di Velocity diatur ke "ALL" atau "MODS", Velocity akan meneruskan permintaan ping ke backend PaperMC—dan saat PaperMC sedang hibernasi atau lambat merespons, MOTD di daftar server klien menjadi kosong. Pastikan Velocity menampilkan MOTD-nya sendiri secara langsung dengan memeriksa konfigurasi berikut:

Bash
sudo grep -nE '^(motd|show-max-players|ping-passthrough|announce-forge)' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
Jika ping-passthrough bernilai "ALL" atau motd masih kosong/bermasalah, ubah ping-passthrough menjadi "DISABLED" dan isi teks MOTD langsung pada velocity.toml, lalu muat ulang Velocity (docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e).

(Khusus Bedrock: Jika Anda juga memakai Geyser, buka /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml dan atur passthrough-motd: true atau isi motd1 dan motd2 sesuai keinginan.)

Verifikasi: Output grep menampilkan baris motd = ... yang valid dan ping-passthrough = "DISABLED".

Periksa Filter Ping di Playit.gg dan Cache Klien Minecraft

Buka dashboard [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels), klik tunnel Minecraft Java Anda, lalu buka tab Protection. Jika fitur proteksi ping/anti-bot sedang memblokir paket Server List Ping awal, sesuaikan pengaturannya ke mode standar agar paket ping status tidak ditahan.

Di menu Multiplayer Minecraft Java pada PC Anda, hapus entri server lama jika perlu, lalu tambahkan ulang dengan alamat play.evdev.my.id (pastikan tidak ada spasi di depan/belakang alamat) dan klik Refresh.

Verifikasi: Daftar server di Minecraft Java menampilkan ikon bar sinyal hijau beserta teks MOTD dan jumlah slot pemain sebelum Anda menekan Join Server.

2. Menghijaukan Indikator Node di Pterodactyl Panel
Pastikan Rute node.evdev.my.id Sudah Terpasang di Cloudflare Tunnel
Daemon Wings (127.0.0.1:8443) harus memiliki rute publik sendiri di Cloudflare Tunnel web node trpl, terpisah dari panel.evdev.my.id:

Buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes → Add a route → Published application.

Isi Subdomain: node, Domain: evdev.my.id, Service Type: HTTP, URL: 127.0.0.1:8443, lalu klik Save (lewati jika node.evdev.my.id sudah ada di daftar Routes).

Verifikasi: Jalankan curl -s [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) di terminal Ubuntu; output wajib mengembalikan JSON {"error":"The required authorization headers were not present in the request."} (bukan error 1033 atau 502).

Ubah Pengaturan Main Node ke SSL & Behind Proxy di Pterodactyl Panel
Pada konfigurasi Panel Anda, kolom SSL di daftar Nodes masih menunjukkan gembok merah terbuka (mode HTTP port 8443), sehingga browser memblokir koneksi dari halaman Panel:

Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan memakai https://, bukan http:// yang bertuliskan Not secure), klik Main Node, lalu buka tab Settings.

Sesuaikan keempat kolom berikut:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes.

Verifikasi: Kembali ke menu Admin → Nodes; ikon gembok di kolom SSL berubah menjadi hijau terkunci.

Pastikan Wings Mengizinkan Origin HTTPS dan Muat Ulang Halaman Panel
Jalankan pemeriksaan cepat di terminal Ubuntu untuk memastikan [https://panel.evdev.my.id](https://panel.evdev.my.id) sudah terdaftar pada allowed_origins Wings:

Bash
sudo grep -A 5 'allowed_origins:' /etc/pterodactyl/config.yml && sudo systemctl restart wings
Jika [https://panel.evdev.my.id](https://panel.evdev.my.id) belum tercantum di bawah allowed_origins:, tambahkan baris - [https://panel.evdev.my.id](https://panel.evdev.my.id) lalu jalankan sudo systemctl restart wings.

Muat ulang halaman [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) di browser dengan menekan Ctrl+F5.

Verifikasi: Ikon hati di sebelah Main Node berubah menjadi hijau dan terminal console server Minecraft di dalam Panel dapat terhubung tanpa pesan error. Jika hati masih merah setelah semua langkah di atas, tekan F12 di browser pada halaman Nodes dan bagikan pesan error yang muncul di tab Console.

evankece325@evknz:~$ sudo grep -nE '^(motd|show-max-players|ping-passthrough|announce-forge)' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml

[sudo: authenticate] Password:

7:motd = "<#09add3>A Velocity Server"

10:show-max-players = 500

39:announce-forge = false

evankece325@evknz:~$

Pada hasil grep tersebut, ping-passthrough tidak muncul karena berada di dalam blok [advanced] dengan indentasi di velocity.toml. Ketika ping-passthrough bernilai "ALL" atau "MODS", Velocity meneruskan paket Server List Ping ke backend PaperMC—dan jika PaperMC sedang hibernasi atau lambat merespons dalam hitungan milidetik, batas waktu (timeout) ping di Playit.gg habis sehingga MOTD tidak tampil di daftar server meskipun tombol Join tetap bisa dipakai.

1. Tampilkan MOTD Secara Instan dari Velocity & Geyser
Periksa ping-passthrough di velocity.toml dan MOTD Geyser (Bedrock)
Jalankan perintah berikut di terminal Ubuntu untuk melihat pengaturan ping-passthrough pada Velocity serta MOTD pada Geyser:

Bash
sudo grep -n 'ping-passthrough' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
sudo grep -nE '^(motd1|motd2|passthrough-motd):' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml
Verifikasi: Terminal menampilkan baris nilai ping-passthrough milik Velocity serta konfigurasi motd1, motd2, dan passthrough-motd milik Geyser.

Setel ping-passthrough = "DISABLED" agar Velocity Langsung Menjawab Ping
Ubah ping-passthrough menjadi "DISABLED" (dan pastikan passthrough-motd: true pada Geyser agar klien Bedrock ikut membaca MOTD Velocity), lalu muat ulang container Velocity:

Bash
sudo sed -i 's/ping-passthrough = .*/ping-passthrough = "DISABLED"/' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
sudo sed -i 's/passthrough-motd: false/passthrough-motd: true/' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml
docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
(Anda juga dapat mengganti teks motd = "<#09add3>A Velocity Server" pada baris ke-7 velocity.toml sesuai nama server Anda sebelum me-restart Velocity.)
Verifikasi: Buka menu Multiplayer di Minecraft Java (play.evdev.my.id) atau Servers di Bedrock (bedrock.evdev.my.id), klik Refresh, dan pastikan teks MOTD beserta jumlah slot 0/500 langsung muncul.

Periksa Tab Protection pada Tunnel Playit.gg (Jika MOTD Masih Kosong)
Buka dashboard [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels), klik tunnel Minecraft Java Anda, lalu buka tab Protection. Jika opsi anti-bot/ping filter menahan paket status awal, turunkan ke pengaturan standar agar paket Server List Ping diteruskan ke Velocity.
Verifikasi: Ikon bar sinyal di sebelah alamat play.evdev.my.id pada daftar server Minecraft berubah menjadi hijau dan menampilkan MOTD.

2. Menghijaukan Indikator Node di Pterodactyl Panel
Verifikasi Rute node.evdev.my.id di Cloudflare Tunnel (web node trpl)
Jalankan pengujian berikut dari terminal server Ubuntu untuk memastikan subdomain Wings sudah terhubung ke port lokal 8443 melalui Cloudflare Tunnel:

Bash
curl -i -s https://node.evdev.my.id/api/system | head -n 10
Jika muncul kode HTTP/2 401 atau JSON {"error":"The required authorization headers were not present in the request."}, rute tunnel sudah aktif.

Jika muncul galat Cloudflare 502 atau 1033, buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes → Add a route → Published application, lalu isi Subdomain: node, Domain: evdev.my.id, Service Type: HTTP, URL: 127.0.0.1:8443, dan klik Save.

Verifikasi: Perintah curl -s [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) mengembalikan respons JSON dari daemon Wings.

Ubah Pengaturan Main Node ke SSL & Behind Proxy di Pterodactyl Panel
Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan memakai https://, bukan http://), klik Main Node → tab Settings, lalu sesuaikan keempat kolom berikut:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes.

Verifikasi: Kembali ke halaman Admin → Nodes; ikon gembok di kolom SSL berubah menjadi hijau terkunci.

Pastikan allowed_origins Wings Memuat [https://panel.evdev.my.id](https://panel.evdev.my.id)
Jalankan perintah berikut untuk memastikan domain HTTPS Panel terdaftar di konfigurasi Wings lalu muat ulang layanan Wings:

Bash
sudo grep -A 5 'allowed_origins:' /etc/pterodactyl/config.yml && sudo systemctl restart wings
Jika [https://panel.evdev.my.id](https://panel.evdev.my.id) belum tercantum di bawah allowed_origins:, tambahkan baris - [https://panel.evdev.my.id](https://panel.evdev.my.id) pada /etc/pterodactyl/config.yml dan jalankan sudo systemctl restart wings.

Muat ulang halaman [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) dengan menekan Ctrl+F5.

Verifikasi: Ikon hati di sebelah Main Node berubah menjadi hijau dan terminal console server di dalam Panel dapat terhubung normal. Jika indikator hati masih merah, tekan F12 di browser dan bagikan pesan error merah yang tampil pada tab Console.

evankece325@evknz:~$ sudo grep -n 'ping-passthrough' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml

sudo grep -nE '^(motd1|motd2|passthrough-motd):' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml

37:# If your network runs one modpack consistently, consider using ping-passthrough.modinfo = true

118:[ping-passthrough]

evankece325@evknz:~$

Pada versi Velocity terbaru yang terpasang di server Anda, ping-passthrough berbentuk blok tabel [ping-passthrough] (baris 118) dengan opsi terpisah (version, players, description, favicon, dan modinfo), sehingga perintah sed sebelumnya tidak mencocokkan baris tersebut. Ketika description atau players bernilai true, Velocity menunggu respons ping dari backend PaperMC—dan saat PaperMC sedang hibernasi atau lambat merespons, MOTD di daftar server klien menjadi kosong.

1. Tampilkan MOTD Server dari Velocity & Geyser
Periksa Isi Blok [ping-passthrough] di velocity.toml dan Konfigurasi MOTD Geyser
Jalankan perintah berikut di terminal server Ubuntu untuk melihat status kunci di bawah [ping-passthrough] serta pengaturan MOTD yang menjorok (indented) pada Geyser:

Bash
sudo sed -n '118,132p' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
sudo grep -nE '^\s*(motd1|motd2|passthrough-motd):' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml
Verifikasi: Terminal menampilkan nilai version, players, description, favicon, dan modinfo pada velocity.toml, serta baris motd1, motd2, dan passthrough-motd pada Geyser.

Nonaktifkan Passthrough Ping Backend dan Muat Ulang Velocity
Jalankan skrip berikut untuk menyetel seluruh kunci di dalam [ping-passthrough] menjadi false (agar Velocity langsung membalas permintaan ping menggunakan motd dan show-max-players miliknya tanpa menunggu PaperMC bangun), mengaktifkan passthrough-motd: true pada Geyser, lalu me-restart container Velocity:

Bash
sudo python3 - <<'PY'
import re
from pathlib import Path

vel_p = Path("/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml")
lines = vel_p.read_text().splitlines()
in_pp = False
out = []
for line in lines:
    stripped = line.strip()
    if stripped.startswith("[") and stripped.endswith("]"):
        in_pp = (stripped == "[ping-passthrough]")
    if in_pp and re.match(r"^(version|players|description|favicon|modinfo)\s*=", stripped):
        line = re.sub(r"=\s*true", "= false", line)
    out.append(line)
vel_p.write_text("\n".join(out) + "\n")

geyser_p = Path("/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml")
if geyser_p.exists():
    g_txt = geyser_p.read_text()
    g_txt = re.sub(r"(?m)^(\s*passthrough-motd:\s*)false", r"\1true", g_txt)
    geyser_p.write_text(g_txt)
PY
docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
(Jika MOTD masih belum muncul di menu Multiplayer setelah langkah ini, buka [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels) → pilih tunnel Minecraft Java → tab Protection dan pastikan filter anti-bot tidak memblokir paket ping status awal.)
Verifikasi: Klik Refresh pada daftar server di Minecraft Java (play.evdev.my.id) dan Bedrock (bedrock.evdev.my.id); teks MOTD (A Velocity Server) beserta jumlah pemain 0/500 langsung tampil.

2. Hijaukan Indikator Node di Pterodactyl Panel
Pastikan Rute node.evdev.my.id Aktif di Cloudflare Tunnel
Uji terlebih dahulu apakah subdomain node.evdev.my.id sudah diteruskan ke daemon Wings (127.0.0.1:8443):

Bash
curl -s https://node.evdev.my.id/api/system
Jika muncul error Cloudflare 1033 atau 502, buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes → Add a route → Published application, isi Subdomain: node, Domain: evdev.my.id, Service Type: HTTP, URL: 127.0.0.1:8443, lalu klik Save.

Verifikasi: Perintah curl -s [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) mengembalikan JSON {"error":"The required authorization headers were not present in the request."}.

Ubah Pengaturan Main Node ke SSL & Behind Proxy
Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan memakai https://, bukan http://), klik Main Node → tab Settings, lalu atur keempat kolom berikut:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes.

Verifikasi: Kembali ke menu Admin → Nodes; ikon gembok pada kolom SSL berubah menjadi hijau terkunci.

Sinkronkan allowed_origins Wings dan Muat Ulang Panel
Pastikan [https://panel.evdev.my.id](https://panel.evdev.my.id) tercantum di /etc/pterodactyl/config.yml dan muat ulang layanan Wings:

Bash
sudo grep -A 5 'allowed_origins:' /etc/pterodactyl/config.yml && sudo systemctl restart wings
Jika [https://panel.evdev.my.id](https://panel.evdev.my.id) belum ada di bawah allowed_origins:, tambahkan baris - [https://panel.evdev.my.id](https://panel.evdev.my.id) ke /etc/pterodactyl/config.yml lalu jalankan sudo systemctl restart wings.

Muat ulang halaman [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) dengan menekan Ctrl+F5.

Verifikasi: Ikon hati di sebelah Main Node berubah menjadi hijau dan terminal console server Minecraft di dalam Panel dapat terhubung normal.

evankece325@evknz:~$ sudo sed -n '118,132p' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml

sudo grep -nE '^\s*(motd1|motd2|passthrough-motd):' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml

[ping-passthrough]

# Should Velocity pass the version number from the backend server when responding to server list ping requests?

version = true

# Should Velocity pass the player count from the backend server when responding to server list ping requests?

players = true

# Should Velocity pass the description from the backend server when responding to server list ping requests?

description = true

# Should Velocity pass the favicon (also known as the server icon) from the backend server when responding to server list ping requests?

favicon = true

# Should Velocity pass the mod list from the backend server when responding to server list ping requests?

modinfo = false

101: passthrough-motd: true

evankece325@evknz:~$

Penyebab MOTD tidak muncul sudah terkonfirmasi dari hasil pemeriksaan tersebut: opsi version, players, description, dan favicon di bawah blok [ping-passthrough] pada velocity.toml seluruhnya bernilai true. Konfigurasi ini memaksa Velocity meneruskan setiap permintaan Server List Ping ke backend PaperMC terlebih dahulu—dan saat PaperMC sedang hibernasi atau lambat merespons lewat relay Playit.gg, permintaan status kehabisan waktu (timeout) sebelum MOTD sempat dikirim ke pemain. Sementara itu, Geyser sudah memiliki passthrough-motd: true, sehingga begitu Velocity menjawab ping secara langsung, MOTD akan otomatis tampil di Minecraft Java maupun Bedrock.

1. Ubah [ping-passthrough] Velocity ke false agar MOTD Langsung Muncul
Nonaktifkan Passthrough Ping Backend dan Restart Velocity
Jalankan perintah berikut di terminal server Ubuntu untuk mengubah seluruh opsi di bawah [ping-passthrough] menjadi false dan memuat ulang container Velocity:

Bash
sudo python3 - <<'PY'
import re
from pathlib import Path

vel_p = Path("/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml")
lines = vel_p.read_text().splitlines()
in_pp = False
out = []
for line in lines:
    stripped = line.strip()
    if stripped.startswith("[") and stripped.endswith("]"):
        in_pp = (stripped == "[ping-passthrough]")
    if in_pp and re.match(r"^(version|players|description|favicon|modinfo)\s*=", stripped):
        line = re.sub(r"=\s*true", "= false", line)
    out.append(line)
vel_p.write_text("\n".join(out) + "\n")
PY
sudo sed -n '118,129p' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Output sed menampilkan version = false, players = false, description = false, dan favicon = false, lalu klik Refresh di daftar server Minecraft Java (play.evdev.my.id) dan Bedrock (bedrock.evdev.my.id) hingga teks A Velocity Server dan slot 0/500 muncul.

Periksa Tab Protection di Playit.gg (Jika MOTD Masih Kosong)
Jika setelah Velocity di-restart MOTD masih belum terbaca di klien Java, buka [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels) → pilih tunnel Minecraft Java → tab Protection, lalu pastikan filter proteksi ping/anti-bot tidak sedang memblokir paket status awal.
Verifikasi: Ikon bar sinyal di sebelah play.evdev.my.id berubah menjadi hijau dan menampilkan MOTD server.

2. Pastikan Indikator Node pada Pterodactyl Panel Sudah Hijau
Jika indikator hati Main Node di Panel masih merah, pastikan ketiga titik berikut sudah terhubung:

Verifikasi Rute node.evdev.my.id dan allowed_origins Wings
Jalankan perintah berikut di terminal server Ubuntu:

Bash
curl -s https://node.evdev.my.id/api/system && echo ""
sudo grep -A 5 'allowed_origins:' /etc/pterodactyl/config.yml
Jika curl mengembalikan error Cloudflare 1033 atau 502, tambahkan rute baru di Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes → Add a route → Published application dengan Subdomain: node, Domain: evdev.my.id, Service Type: HTTP, dan URL: 127.0.0.1:8443.

Jika [https://panel.evdev.my.id](https://panel.evdev.my.id) belum tercantum di bawah allowed_origins:, tambahkan baris - [https://panel.evdev.my.id](https://panel.evdev.my.id) pada /etc/pterodactyl/config.yml lalu jalankan sudo systemctl restart wings.

Verifikasi: Perintah curl mengembalikan JSON {"error":"The required authorization headers were not present in the request."} dan [https://panel.evdev.my.id](https://panel.evdev.my.id) tercantum di allowed_origins.

Sesuaikan Pengaturan SSL & Proxy di Panel
Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan menggunakan https://), klik Main Node → tab Settings, atur FQDN ke node.evdev.my.id, Communicate Over SSL ke Use SSL Connection, Behind Proxy ke Behind Proxy, dan Daemon Port ke 443, lalu klik Save Changes dan muat ulang halaman dengan Ctrl+F5.

Verifikasi: Ikon gembok SSL dan ikon hati Main Node pada halaman Admin → Nodes berubah menjadi hijau. Jika hati masih merah, tekan F12 di browser pada halaman tersebut dan kirimkan pesan error merah yang muncul di tab Console.

evankece325@evknz:~$ curl -s https://node.evdev.my.id/api/system && echo ""

sudo grep -A 5 'allowed_origins:' /etc/pterodactyl/config.yml

error code: 502



allowed_origins:

http://panel.evdev.my.id
https://panel.evdev.my.id
http://192.168.1.8:8080
http://evknz.local:8080
http://100.77.122.17:8080
evankece325@evknz:~$

Respons error code: 502 pada [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) menandakan subdomain sudah terhubung ke Cloudflare Tunnel, tetapi cloudflared gagal meneruskan trafik ke daemon Wings lokal di 127.0.0.1:8443—umumnya karena ketidakcocokan protokol HTTP vs HTTPS antara rute Cloudflare dan pengaturan ssl pada Wings.

Pastikan Wings Aktif dan Berjalan dalam Mode HTTP Lokal di 127.0.0.1:8443
Jalankan perintah berikut di terminal server Ubuntu untuk mengecek status wings serta apakah port 8443 merespons lewat HTTP atau HTTPS:

Bash
systemctl is-active wings
sudo grep -A 8 '^api:' /etc/pterodactyl/config.yml
curl -s http://127.0.0.1:8443/api/system && echo ""
Jika curl -s [http://127.0.0.1:8443/api/system](http://127.0.0.1:8443/api/system) tidak mengeluarkan balasan JSON (dan pada output grep terlihat enabled: true di bawah ssl:), matikan SSL internal Wings agar cloudflared bisa terhubung lewat HTTP lokal (enkripsi HTTPS tetap ditangani oleh Cloudflare di port 443):

Bash
sudo python3 - <<'PY'
from pathlib import Path
import re
p = Path("/etc/pterodactyl/config.yml")
txt = p.read_text()
txt = re.sub(r"(?ms)(^api:.*?^\s*ssl:\s*\n\s*enabled:\s*)true", r"\1false", txt, count=1)
p.write_text(txt)
PY
sudo systemctl restart wings
Verifikasi: Perintah curl -s [http://127.0.0.1:8443/api/system](http://127.0.0.1:8443/api/system) mengembalikan teks JSON {"error":"The required authorization headers were not present in the request."}.

Selaraskan Rute node.evdev.my.id di Cloudflare Tunnel ke HTTP + 127.0.0.1:8443

Buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes, lalu klik Edit pada baris node.evdev.my.id.

Pastikan Service Type dipilih HTTP (memilih HTTPS ke port HTTP 8443 atau tanpa No TLS Verify akan memicu error code: 502) dan URL diisi 127.0.0.1:8443 (gunakan IP 127.0.0.1, bukan localhost), lalu klik Save changes.

Verifikasi: Jalankan curl -s [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) && echo "" di terminal Ubuntu dan pastikan keluar JSON {"error":"The required authorization headers were not present in the request."} (bukan lagi error code: 502).

Ubah Pengaturan Main Node di Pterodactyl Panel ke SSL & Behind Proxy

Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan memakai https://, bukan http://), klik Main Node → tab Settings, lalu sesuaikan keempat pengaturan berikut:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes, kembali ke halaman Admin → Nodes, lalu muat ulang halaman dengan Ctrl+F5.

Verifikasi: Ikon gembok di kolom SSL dan ikon hati di sebelah Main Node berubah menjadi hijau, serta terminal console server Minecraft di dalam Panel dapat terhubung tanpa pesan galat.

evankece325@evknz:~$ systemctl is-active wings

sudo grep -A 8 '^api:' /etc/pterodactyl/config.yml

curl -s http://127.0.0.1:8443/api/system && echo ""

failed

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

Status failed pada systemctl is-active wings menunjukkan bahwa layanan daemon Wings berhenti atau gagal menyala saat dijalankan, sehingga tidak ada proses yang mendengarkan pada port 127.0.0.1:8443 dan memicu galat 502 di Cloudflare Tunnel.

Periksa Pesan Error Penyebab Kegagalan wings
Jalankan perintah berikut di terminal server Ubuntu untuk melihat baris galat spesifik yang membuat wings.service berhenti (misalnya galat format YAML di /etc/pterodactyl/config.yml, gagal terhubung ke URL remote Panel, atau bentrok port):

Bash
sudo journalctl -u wings -n 35 --no-pager
Verifikasi: Terminal menampilkan pesan Error atau FATAL yang menyebutkan alasan pasti layanan wings gagal berjalan.

Validasi Sintaks YAML dan Selaraskan Alamat remote di /etc/pterodactyl/config.yml
Saat Wings menyala, daemon wajib berhasil menghubungi alamat remote milik Pterodactyl Panel terlebih dahulu; jika alamat remote gagal diakses atau struktur YAML rusak, Wings langsung keluar (exit). Periksa struktur berkas dan alamat remote:

Bash
sudo python3 -c 'import yaml; yaml.safe_load(open("/etc/pterodactyl/config.yml")); print("YAML OK")'
sudo grep -nE '^(debug|uuid|token_id|remote):' /etc/pterodactyl/config.yml
Jika baris remote: masih mengarah ke alamat lama atau http://, perbarui menjadi [https://panel.evdev.my.id](https://panel.evdev.my.id) lalu nyalakan ulang wings:

Bash
sudo sed -i 's|^remote:.*|remote: https://panel.evdev.my.id|g' /etc/pterodactyl/config.yml
sudo systemctl restart wings
systemctl is-active wings
Verifikasi: Pemeriksaan struktur mencetak YAML OK dan perintah systemctl is-active wings mengembalikan status active.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 58 dari 151
FILE-INI          : part_058_dari_151.md
KATA-GLOBAL       : #229,322 s.d. #233,329 dari 650,101 kata
SHA256-ISI        : 516ce1fdb5b7
ID-KELUAR         : [BATAS-058]  --> cocokkan dengan ID-MASUK di awal part_059_dari_151.md
BERLANJUT-KE      : part_059_dari_151.md (dimulai di kata global #233,330)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... wings Verifikasi: Pemeriksaan struktur mencetak YAML OK dan perintah systemctl is-active wings mengembalikan status active."
AWAL-BAGIAN-BARU  : "Uji Respons Port Lokal (8443) dan Tunnel node.evdev.my.id Setelah wings berstatus active, pastikan daemon merespons ..."
=============================================================== -->
