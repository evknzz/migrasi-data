<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 57 dari 151
FILE-INI          : part_057_dari_151.md
KATA-GLOBAL       : #225,311 s.d. #229,321 dari 650,101 kata (4,011 kata)
SHA256-ISI        : 5c34d02f10b3
ID-MASUK          : [BATAS-056]  <-- cocokkan dengan ID-KELUAR di akhir part_056_dari_151.md
TERSAMBUNG-DARI   : part_056_dari_151.md (berakhir di kata global #225,310)
AKHIR-BAGIAN-LALU : "... klik tunnel Minecraft Java Anda (pastikan Local Address bernilai 127.0.0.1 dan Local Port bernilai 25565)."
AWAL-BAGIAN-INI   : "Salin alamat publik (Shareable Address) beserta nomor port 5 digit yang aktif di bagian atas ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Salin alamat publik (Shareable Address) beserta nomor port 5 digit yang aktif di bagian atas halaman tunnel tersebut (pada log terakhir Anda tercatat figure-receivers.gl.joinmc.link dengan port 32912).

Hapus tunnel lama/ganda yang tidak terpakai jika masih ada di daftar Tunnels agar tidak membingungkan.

Verifikasi: Uji masuk di Minecraft Java menggunakan alamat lengkap beserta portnya (figure-receivers.gl.joinmc.link:32912) dan pastikan daftar server langsung menampilkan MOTD server Anda.

Perbarui Target CNAME dan Port SRV di DNS Cloudflare (evdev.my.id)

Buka dashboard Cloudflare → domain evdev.my.id → DNS → Records, lalu ubah dua record berikut:

Record CNAME (play): Ubah kolom Target menjadi hostname publik Java dari Playit.gg (figure-receivers.gl.joinmc.link) dan pastikan Proxy status tetap DNS only (ikon awan abu-abu).

Record SRV (_minecraft._tcp.play): Ubah kolom Port dari 25565 menjadi nomor port 5 digit dari Playit.gg (misalnya 32912), sementara Priority tetap 0, Weight 5, dan Target play.evdev.my.id.

(Catatan untuk Minecraft Bedrock: Client Bedrock tidak membaca record SRV, sehingga pemain Bedrock harus memasukkan alamat play.evdev.my.id dan mengisi kolom Port di menu server Minecraft Bedrock dengan nomor port 5 digit tunnel Bedrock dari Playit.gg, bukan 19132.)

Verifikasi: Perubahan tersimpan di tabel DNS Cloudflare dan record play menampilkan status DNS only (awan abu-abu).

Verifikasi Propagasi DNS & Bersihkan Cache DNS di Windows

Tunggu sekitar 30–60 detik, lalu periksa kembali hasil resolusi DNS dari terminal server Ubuntu:

Bash
dig +short CNAME play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id
Pada PC Windows tempat Anda menjalankan Minecraft, buka Command Prompt atau PowerShell lalu jalankan ipconfig /flushdns agar Windows tidak menggunakan cache DNS port 25565 yang lama.

Verifikasi: Output dig mencetak figure-receivers.gl.joinmc.link. pada baris pertama dan 0 5 32912 play.evdev.my.id. (sesuai nomor port Playit Anda) pada baris kedua, dan Anda dapat langsung masuk ke server melalui alamat play.evdev.my.id di Minecraft Java tanpa mengetik port.

gambarnya cuma begini

Alamat cheerleader-circa.tun.ply.gg memang tampil tanpa nomor port di sampingnya karena Playit.gg menandainya sebagai domain—artinya Playit otomatis memasang record SRV internal di balik alamat tersebut sehingga pemain yang masuk langsung lewat cheerleader-circa.tun.ply.gg tidak perlu mengetik port. Namun, untuk menghubungkan subdomain kustom play.evdev.my.id di Cloudflare, Anda tetap membutuhkan angka port 5 digit asli di balik alamat tersebut, serta harus memperbarui target CNAME yang sebelumnya masih menunjuk ke tunnel lama (mcgraw-protests.tun.ply.gg).   
image_19346e.jpg

Ambil Nomor Port 5 Digit Asli & Periksa Tab Origin Configuration

Cek Port Asli Tunnel: Jalankan perintah berikut di terminal server Ubuntu untuk melihat port 5 digit yang tersembunyi di balik domain Playit tersebut (atau gulir halaman Overview Playit ke bawah hingga bagian detail koneksi/alokasi):   
image_19346e.jpg

Bash
dig +short SRV _minecraft._tcp.cheerleader-circa.tun.ply.gg
(Output akan berformat 0 1 <PORT_5_DIGIT> ...; catat angka 5 digit tersebut.)

Periksa Target Lokal Server: Pada halaman Playit.gg di browser Anda, klik tab Origin Configuration (di sebelah kanan tab Overview) dan pastikan Origin Address diisi 127.0.0.1 serta Origin Port diisi 25565.   
image_19346e.jpg

Uji Koneksi Awal: Buka Minecraft Java dan coba masuk langsung menggunakan alamat cheerleader-circa.tun.ply.gg (tanpa port).   
image_19346e.jpg

Verifikasi: Jika cheerleader-circa.tun.ply.gg berhasil memuat MOTD dan masuk ke server, jalur Playit menuju Velocity Anda sudah aktif sepenuhnya.

Perbarui CNAME dan Port SRV di DNS Cloudflare (evdev.my.id)
Buka dashboard Cloudflare → domain evdev.my.id → DNS → Records, lalu sesuaikan dua record berikut dengan tunnel terbaru Anda:

Record CNAME (play): Ubah Target dari tunnel lama menjadi cheerleader-circa.tun.ply.gg dan pastikan Proxy status tetap DNS only (ikon awan abu-abu).   
image_19346e.jpg

Record SRV (_minecraft._tcp.play): Ubah Port dari 25565 menjadi angka port 5 digit yang didapat dari hasil dig pada Langkah 1, sementara Priority tetap 0, Weight 5, dan Target play.evdev.my.id.

(Catatan untuk Bedrock: Jika Anda juga membuat tunnel Bedrock di Playit, gunakan alamat & port 5 digit tunnel Bedrock tersebut pada kolom Address dan Port di Minecraft Bedrock, karena client Bedrock tidak membaca record SRV.)

Verifikasi: Kedua record tersimpan di tabel DNS Cloudflare tanpa duplikasi record play lain.

Verifikasi Propagasi DNS & Bersihkan Cache DNS Windows

Jalankan pengecekan ulang di terminal server Ubuntu:

Bash
dig +short CNAME play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id
Pada PC Windows Anda, buka Command Prompt atau PowerShell lalu jalankan ipconfig /flushdns, kemudian uji masuk di Minecraft Java menggunakan alamat play.evdev.my.id.

Verifikasi: Perintah dig menampilkan cheerleader-circa.tun.ply.gg. pada baris pertama dan 0 5 <PORT_5_DIGIT> play.evdev.my.id. pada baris kedua, dan Anda langsung masuk ke server melalui play.evdev.my.id.

evankece325@evknz:~$ dig +short CNAME play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id

cheerleader-circa.tun.ply.gg.

0 5 32912 play.evdev.my.id.

evankece325@evknz:~$

Record CNAME dan SRV pada DNS Cloudflare untuk play.evdev.my.id sudah aktif dan terpropagasi. Namun, pastikan angka port 32912 pada record SRV benar-benar milik tunnel terbaru (cheerleader-circa.tun.ply.gg), bukan sisa port dari tunnel lama (figure-receivers.gl.joinmc.link) yang sempat tercatat di log sebelumnya.

Cocokkan Nomor Port Asli cheerleader-circa.tun.ply.gg & Origin Tunnel

Jalankan perintah berikut di terminal server Ubuntu untuk memeriksa nomor port 5 digit yang terpasang di balik domain Playit terbaru Anda:

Bash
dig +short SRV _minecraft._tcp.cheerleader-circa.tun.ply.gg
Jika output menampilkan nomor port yang berbeda dari 32912 (format: 0 1 <PORT_ASLI> ...), buka kembali dashboard Cloudflare → DNS → Records dan ubah kolom Port pada record SRV (_minecraft._tcp.play) agar sama persis dengan <PORT_ASLI> tersebut.

Jika output sudah menampilkan 32912, pengaturan DNS Anda sudah sepenuhnya tepat.

Pada dashboard Playit.gg tunnel Minecraft Java, klik tab Origin Configuration dan pastikan Origin Address terisi 127.0.0.1 serta Origin Port terisi 25565.

Verifikasi: Nomor port dari dig +short SRV _minecraft._tcp.cheerleader-circa.tun.ply.gg sama persis dengan nomor port pada dig +short SRV _minecraft._tcp.play.evdev.my.id.

Bersihkan Cache DNS Windows dan Uji Masuk ke Server

Pada komputer Windows tempat Anda bermain, buka Command Prompt atau PowerShell lalu jalankan perintah berikut agar cache DNS port 25565 yang lama terhapus:

PowerShell
ipconfig /flushdns
Buka Minecraft Java, pilih Multiplayer → Add Server, masukkan play.evdev.my.id pada kolom Server Address (tanpa mengetik port), lalu klik Done dan masuk ke server.

(Jika ingin pemain Minecraft Bedrock juga bisa masuk, buat satu tunnel lagi di Playit.gg bertipe Minecraft Bedrock (RakNet) dengan Origin 127.0.0.1:19132, lalu bagikan alamat hostname beserta port 5 digit tunnel Bedrock tersebut karena client Bedrock tidak membaca record SRV.)

Verifikasi: Daftar server menampilkan MOTD dan jumlah pemain server Anda, serta Anda dapat masuk ke dunia Minecraft tanpa pesan galat koneksi.

Sinkronkan Layanan playit dengan Failover Otomatis LAN ↔ Wi-Fi
Tambahkan perintah systemctl try-restart playit ke dalam skrip /usr/local/bin/homelab-sync-ip.sh agar setiap kali jaringan berpindah dari kabel LAN (enp2s0) ke Wi-Fi (wlp3s0), agen Playit langsung menyambung ulang tanpa menunggu sesi lama habis (timeout):

Bash
sudo python3 -c '
from pathlib import Path
p = Path("/usr/local/bin/homelab-sync-ip.sh")
txt = p.read_text()
target = "systemctl restart avahi-daemon >/dev/null 2>&1 || true"
if "playit" not in txt and target in txt:
    p.write_text(txt.replace(target, target + "\nsystemctl try-restart playit >/dev/null 2>&1 || true", 1))
' && grep -n 'playit' /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Terminal mencetak nomor baris beserta teks systemctl try-restart playit >/dev/null 2>&1 || true tepat di bawah baris avahi-daemon.

server masih tidak dapat terhubung

Kegagalan koneksi saat ini kemungkinan besar disebabkan oleh ketidakcocokan port pada record SRV (32912 berasal dari tunnel lama sebelum cheerleader-circa.tun.ply.gg), alamat cheerleader-circa.tun.ply.gg yang tidak memiliki record IPv4 (A) langsung, atau pengaturan Origin Configuration di dashboard Playit.gg.   
image_19346e.jpg

Periksa Port Asli cheerleader-circa.tun.ply.gg dan Jalur Lokal di Server Ubuntu
Jalankan satu blok perintah berikut di terminal server Ubuntu untuk melihat IPv4 dan nomor port 5 digit asli di balik cheerleader-circa.tun.ply.gg, mengecek koneksi ke port Velocity (25565 & 19132), serta membaca log terbaru agen playit:   
image_19346e.jpg

Bash
echo "=== A RECORD ===" && dig +short A cheerleader-circa.tun.ply.gg
echo "=== SRV RECORD ===" && dig +short SRV _minecraft._tcp.cheerleader-circa.tun.ply.gg
echo "=== CEK PORT LOKAL ===" && nc -zv -w 3 127.0.0.1 25565 && nc -zv -w 3 127.0.0.1 19132
echo "=== LOG PLAYIT TERBARU ===" && sudo tail -n 15 /var/log/playit/playit.log
Verifikasi: Terminal menampilkan nomor port 5 digit pada bagian SRV RECORD, pesan succeeded! pada kedua port lokal (25565 dan 19132), serta tidak ada galat koneksi pada log playit.

Cocokkan Target CNAME dan Port SRV di DNS Cloudflare (evdev.my.id)
Bandingkan output dari Langkah 1 dengan pengaturan di dashboard Cloudflare → domain evdev.my.id → DNS → Records:

Jika nomor port pada SRV RECORD berbeda dari 32912 (misalnya tampil 0 1 48123 ...): Ubah kolom Port pada record SRV (_minecraft._tcp.play) di Cloudflare agar sama persis dengan angka port 5 digit tersebut.

Jika bagian A RECORD kosong: Playit.gg tidak memasang IPv4 langsung pada domain .tun.ply.gg, melainkan pada target hostname di dalam hasil SRV RECORD (umumnya berakhiran .gl.joinmc.link). Ubah kolom Target pada record CNAME (play) di Cloudflare menjadi hostname target tersebut dengan status DNS only (ikon awan abu-abu).

Verifikasi: Jalankan dig +short A play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal Ubuntu dan pastikan perintah pertama mengembalikan IP publik Playit (147.185.221.x) serta perintah kedua mengembalikan nomor port yang sama persis dengan Langkah 1.

Periksa Origin Configuration di Playit.gg dan Log Proxy Velocity

Buka halaman tunnel Minecraft Java di dashboard Playit.gg ([https://playit.gg/account/tunnels](https://playit.gg/account/tunnels)), klik tab Origin Configuration, dan pastikan:   
image_19346e.jpg

Origin Address: 127.0.0.1

Origin Port: 25565

Proxy Protocol: Pastikan dalam keadaan Disabled / Off (jika diaktifkan sementara haproxy-protocol di velocity.toml bernilai false, Velocity otomatis memutus koneksi pemain).

Jika Anda mencoba masuk menggunakan Minecraft Bedrock (HP/Windows Bedrock), buat satu tunnel terpisah bertipe Minecraft Bedrock (RakNet) dengan Origin 127.0.0.1:19132, lalu masukkan alamat serta nomor port 5 digit tunnel Bedrock tersebut pada menu server Minecraft Bedrock (client Bedrock tidak membaca record SRV).

Cek log proxy Velocity untuk memastikan tidak ada penolakan versi atau hibernasi backend:

Bash
docker logs --tail 20 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Tab Origin Configuration mengarah ke 127.0.0.1:25565 dengan Proxy Protocol mati, dan log Velocity berjalan bersih tanpa galat Exception atau haproxy.

Uji Koneksi Langsung dari Game Client Minecraft

Di komputer Windows Anda, buka Command Prompt/PowerShell dan jalankan ipconfig /flushdns.

Buka Minecraft Java → Multiplayer → Direct Connection, lalu uji alamat cheerleader-circa.tun.ply.gg terlebih dahulu sebelum menguji play.evdev.my.id.   
image_19346e.jpg

Verifikasi: Jika cheerleader-circa.tun.ply.gg berhasil masuk tetapi play.evdev.my.id gagal, penyesuaian DNS di Langkah 2 belum tersimpan atau masih tertahan cache; jika keduanya gagal, tempelkan hasil output dari Langkah 1 beserta pesan galat persis yang muncul di layar Minecraft (serta apakah Anda mengujinya dari edisi Java atau Bedrock).

evankece325@evknz:~$ echo "=== A RECORD ===" && dig +short A cheerleader-circa.tun.ply.gg

echo "=== SRV RECORD ===" && dig +short SRV _minecraft._tcp.cheerleader-circa.tun.ply.gg

echo "=== CEK PORT LOKAL ===" && nc -zv -w 3 127.0.0.1 25565 && nc -zv -w 3 127.0.0.1 19132

echo "=== LOG PLAYIT TERBARU ===" && sudo tail -n 15 /var/log/playit/playit.log

=== A RECORD ===

147.185.221.220

=== SRV RECORD ===

1 1 32912 cheerleader-circa.tun.ply.gg.

=== CEK PORT LOKAL ===

Connection to 127.0.0.1 25565 port [tcp/*] succeeded!

Connection to 127.0.0.1 19132 port [tcp/*] succeeded!

=== LOG PLAYIT TERBARU ===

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

2026-12-13T15:08:36.167397Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.220:32912, peer_addr: 103.174.113.12:59046, data_center_id: 18, tunnel_id: 5284918, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43784, token: 2c006a93b9dddc809067ae710ce6a6094e65f1ab086b1eb4f400000000002d7f6b00000000006eabd5000000000050a4366cceab080000000012000000000000000100050024230089061c63686565726c65616465722d63697263612e74756e2e706c792e676763dd013d58e1d8dbd3590bb45c85a0f72f236f } } id=8

2026-12-13T15:08:41.814758Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.220:32912, peer_addr: 103.174.113.12:59047, data_center_id: 18, tunnel_id: 5284918, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43784, token: 2c008493b9dddc809067ae710ce6a75cc9c18bab086b1eb4f900000000002d7f6b00000000006eabd5000000000050a436c64eab08000000001200000000000000010001003e240089061d63686565726c65616465722d63697263612e74756e2e706c792e67672e80900218000645766b6e7a7a696f8001dc124b04b3ab11c759fc7b32bdd83794101a78d273b5218c721b2b7b } } id=9

2026-12-13T15:08:44.491390Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.220:32912, peer_addr: 103.174.113.12:59049, data_center_id: 18, tunnel_id: 5284918, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43784, token: 2c006a93b9dddc809067ae710ce6a91ccdd972ab086b1eb4fc00000000002d7f6b00000000006eabd5000000000050a4362f4fab080000000012000000000000000100070024230089061c63686565726c65616465722d63697263612e74756e2e706c792e676763dd01214529c63e956a77786c55567260bd80 } } id=10

2026-12-13T15:10:11.537636Z INFO playit_agent_core::network::tcp::tcp_clients: New TCP Client details=NewClient { connect_addr: 147.185.221.220:32912, peer_addr: 103.174.113.12:64515, data_center_id: 18, tunnel_id: 5284918, port_offset: 0, claim_instructions: ClaimInstructions { address: [2602:fbaf:80c::2]:43784, token: 2c006a93b9dddc809067ae710cfc03f6dd219aab086b1eb55300000000002d7f6b00000000006eabd5000000000050a436d077ab080000000012000000000000000100070024230089061c63686565726c65616465722d63697263612e74756e2e706c792e676763dd0195600d187a52c6157eb24aeba18605f4 } } id=11

evankece325@evknz:~$

Log playit.log menunjukkan jalur Playit.gg sudah berhasil meneruskan paket masuk dari akun Anda (Evknzz dari IP 103.174.113.12) ke tunnel cheerleader-circa.tun.ply.gg (147.185.221.220:32912). Artinya DNS dan tunnel publik sudah bekerja, dan koneksi terputus di dalam server antara playitd, proxy Velocity, atau backend PaperMC.

Periksa Log Velocity dan PaperMC untuk Melihat Alasan Penolakan
Jalankan perintah berikut untuk membaca log terakhir pada kedua container Minecraft saat percobaan masuk Evknzz terjadi:

Bash
echo "=== LOG VELOCITY ==="
docker logs --tail 30 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
echo "=== LOG PAPERMC ==="
docker logs --tail 30 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
Verifikasi: Terminal menampilkan baris pesan spesifik saat koneksi masuk atau ditolak (misalnya kegagalan autentikasi akun, perbedaan versi Minecraft, error HAProxy, atau server survival belum siap).

Periksa online-mode dan haproxy-protocol pada Konfigurasi Velocity
Cek pengaturan autentikasi dan protokol proxy yang sedang aktif di velocity.toml:

Bash
sudo grep -nE '^(bind|online-mode|player-info-forwarding-mode|haproxy-protocol|try\s*=)' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
Jika memakai launcher non-premium / offline: Pastikan online-mode = false di velocity.toml (jika bernilai true, pemain non-premium otomatis ditolak dengan pesan Unable to verify username).

Jika muncul error packet/HAProxy: Pastikan haproxy-protocol = false di velocity.toml dan opsi Proxy Protocol di tab Origin Configuration Playit.gg dalam kondisi mati (Disabled).

Verifikasi: Nilai online-mode dan haproxy-protocol pada output grep sesuai dengan jenis client Minecraft Anda dan pengaturan Playit.gg.

Pastikan Target Port di Playit.gg (Origin Configuration) Mengarah ke 25565

Buka dashboard Playit.gg ([https://playit.gg/account/tunnels](https://playit.gg/account/tunnels)), pilih tunnel Minecraft Java, lalu buka tab Origin Configuration.

Pastikan Origin Address terisi 127.0.0.1 dan Origin Port terisi 25565 (bukan 25555 atau port lain).

Verifikasi: Pengaturan Origin di dashboard Playit.gg tersimpan pada 127.0.0.1:25565.

Restart Velocity (Jika Konfigurasi Diubah) dan Uji Masuk Kembali
Jika Anda melakukan perubahan pada velocity.toml, muat ulang container Velocity agar pengaturan baru aktif:

Bash
docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Coba masuk kembali lewat play.evdev.my.id di Minecraft Java; jika masih gagal, tempelkan hasil output Langkah 1 dan Langkah 2 beserta teks pesan error yang tampil di layar Minecraft Anda.

evankece325@evknz:~$ echo "=== LOG VELOCITY ==="

docker logs --tail 30 f32b74ed-cbe2-49fc-8e19-d5f192bb846e

echo "=== LOG PAPERMC ==="

docker logs --tail 30 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

=== LOG VELOCITY ===

[11:13:34 INFO] [geyser]: Loaded 0 extension(s)

[11:13:35 INFO]: Listening on /[0:0:0:0:0:0:0:0]:25565

[11:13:35 INFO]: Done (3.95s)!

[11:13:36 INFO] [geyser]: ******************************************

[11:13:36 INFO] [geyser]:

[11:13:36 INFO] [geyser]: Loading Geyser version 2.12.2-b1329 (git-master-1a2bab2)

[11:13:36 INFO] [geyser]:

[11:13:36 INFO] [geyser]: ******************************************

[11:13:38 INFO] [geyser]: Registered 199 custom block overrides.

[11:13:38 INFO] [geyser]: Registered 2 custom block item overrides.

[11:13:38 INFO] [geyser]: Registered 7 custom blocks.

[11:13:42 INFO] [geyser]: Registered 1 custom items

[11:13:42 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: Running STUN discovery through stun.cloudflare.com:3478 on udp/19132

[11:13:42 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: Running STUN discovery through stun.l.google.com:19302 on udp/19132

[11:13:42 INFO] [geyser]: Built-in signaling started on http://0.0.0.0:19132

[11:13:42 INFO] [geyser]: Done (6.508s)! Run /geyser help for help!

[11:13:43 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.cloudflare.com:3478 maps this host to 182.9.1.68:36104, [2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

[11:13:43 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.l.google.com:19302 maps this host to 182.9.1.68:36104, [2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

[11:15:43 INFO]: [connected player] PlayitProbe (/172.25.0.1:48236) has connected

[11:15:44 INFO]: [server connection] PlayitProbe -> survival has connected

[11:16:06 INFO]: [connected player] PlayitProbe (/172.25.0.1:48236) has disconnected

[11:16:06 INFO]: [server connection] PlayitProbe -> survival has disconnected

[14:52:22 INFO]: [connected player] PlayitProbe (/172.25.0.1:45172) has connected

[14:52:23 INFO]: [server connection] PlayitProbe -> survival has connected

[14:52:44 INFO]: [connected player] PlayitProbe (/172.25.0.1:45172) has disconnected

[14:52:44 INFO]: [server connection] PlayitProbe -> survival has disconnected

[15:08:41 INFO]: [connected player] Evknzz (/172.25.0.1:35526) has connected

[15:08:42 INFO]: [server connection] Evknzz -> survival has connected

[15:10:03 INFO]: [connected player] Evknzz (/172.25.0.1:35526) has disconnected

[15:10:03 INFO]: [server connection] Evknzz -> survival has disconnected

=== LOG PAPERMC ===

[14:19:34 ERROR]: --- DO NOT REPORT THIS TO PAPER - THIS IS NOT A BUG OR A CRASH - 26.3-273-f9a9898 (MC: 26.3) ---

[14:19:34 ERROR]: The server has not responded for 13 seconds! Creating thread dump

[14:19:34 ERROR]: ------------------------------

[14:19:34 ERROR]: Server thread dump (Look for plugins here before reporting to Paper!):

[14:19:34 ERROR]: ------------------------------

[14:19:34 ERROR]: Current Thread: Server thread

[14:19:34 ERROR]: PID: 49 | Suspended: false | Native: false | State: TIMED_WAITING

[14:19:34 ERROR]: Stack:

[14:19:34 ERROR]: java.base@25.0.5.1/jdk.internal.misc.Unsafe.park(Native Method)

[14:19:34 ERROR]: java.base@25.0.5.1/java.util.concurrent.locks.LockSupport.parkNanos(LockSupport.java:271)

[14:19:34 ERROR]: net.minecraft.server.MinecraftServer.recordTaskExecutionTimeWhileWaiting(MinecraftServer.java:1233)

[14:19:34 ERROR]: net.minecraft.server.MinecraftServer.runServer(MinecraftServer.java:1340)

[14:19:34 ERROR]: net.minecraft.server.MinecraftServer.lambda$spin$0(MinecraftServer.java:300)

[14:19:34 ERROR]: net.minecraft.server.MinecraftServer$$Lambda/0x0000000051126038.run(Unknown Source)

[14:19:34 ERROR]: java.base@25.0.5.1/java.lang.Thread.runWith(Thread.java:1487)

[14:19:34 ERROR]: java.base@25.0.5.1/java.lang.Thread.run(Thread.java:1474)

[14:19:34 ERROR]: ------------------------------

[14:19:34 ERROR]: --- DO NOT REPORT THIS TO PAPER - THIS IS NOT A BUG OR A CRASH ---

[14:19:34 ERROR]: ------------------------------

[14:52:23 INFO]: UUID of player PlayitProbe is 1d651340-3f9a-3ce8-b055-56be6a133443

[14:52:24 INFO]: System chat: PlayitProbe joined the game

[14:52:24 INFO]: PlayitProbe[/172.25.0.1:54252] logged in with entity id 294 at ([minecraft:overworld]9.5, 63.0, 10.5)

[14:52:44 INFO]: PlayitProbe lost connection: Disconnected

[14:52:44 INFO]: System chat: PlayitProbe left the game

[15:08:42 INFO]: UUID of player Evknzz is 5b633988-23b1-3c00-92f3-1440c4df9661

[15:08:43 INFO]: System chat: Evknzz joined the game

[15:08:43 INFO]: Evknzz[/172.25.0.1:44066] logged in with entity id 587 at ([minecraft:overworld]-224.61604602021418, 76.0, -25.442168972224582)

[15:10:02 INFO]: Evknzz issued server command: /gmc

[15:10:03 INFO]: Evknzz lost connection: Disconnected

[15:10:03 INFO]: System chat: Evknzz left the game

evankece325@evknz:~$

Berdasarkan log Velocity, PaperMC, dan playit.log yang Anda tampilkan, jalur server dari Playit.gg ke Minecraft sebenarnya sudah berhasil: pada pukul 15:08:41 UTC (22:08 WIB), akun Evknzz tercatat masuk ke server survival melalui cheerleader-circa.tun.ply.gg (147.185.221.220:32912), menjalankan perintah /gmc, lalu keluar pada 15:10:03 UTC (22:10 WIB).

Kegagalan koneksi yang masih dialami biasanya disebabkan oleh status proxy Cloudflare pada play.evdev.my.id, percobaan masuk menggunakan edisi Bedrock tanpa tunnel UDP terpisah, atau timeout sesaat ketika server memuat chunk. Lakukan empat pemeriksaan berikut:

Pastikan play.evdev.my.id Mengembalikan IP Playit (147.185.221.220), Bukan IP Cloudflare
Jalankan perintah berikut di terminal Ubuntu untuk memastikan record CNAME play tidak terhalang proxy web Cloudflare:

Bash
dig +short A play.evdev.my.id
Jika yang muncul adalah dua alamat IP Cloudflare (misalnya 104.21.x.x atau 172.67.x.x), buka dashboard Cloudflare → evdev.my.id → DNS → Records, edit record CNAME bernama play, lalu matikan tombol proxy menjadi DNS only (ikon awan abu-abu).

Verifikasi: Perintah dig +short A play.evdev.my.id mengembalikan tepat satu baris IP: 147.185.221.220.

Hapus Cache DNS Lama di Perangkat Pemain
Perangkat Windows atau HP sering masih menyimpan cache DNS play.evdev.my.id yang lama sebelum record SRV diubah ke port 32912:

Di PC Windows: Buka Command Prompt atau PowerShell lalu jalankan:

PowerShell
ipconfig /flushdns
Di HP (Android/iOS): Aktifkan Mode Pesawat selama 5 detik lalu matikan kembali untuk menyegarkan resolver DNS jaringan.

Verifikasi: Pada menu Multiplayer Minecraft Java, alamat play.evdev.my.id (tanpa port) menampilkan ikon bar sinyal hijau dan MOTD server.

Buat Tunnel Terpisah Jika Masuk Menggunakan Minecraft Bedrock
Log playit.log saat ini hanya mencatat trafik TCP Java (25565) dan belum menerima trafik UDP Geyser (19132). Client Minecraft Bedrock tidak membaca record SRV dan tidak dapat melewati tunnel Java:

Buka [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels) → Add Tunnel, pilih tipe Minecraft Bedrock (RakNet), dan arahkan Origin Address ke 127.0.0.1 dengan Origin Port 19132.

Di aplikasi Minecraft Bedrock, masukkan alamat hostname tunnel Bedrock tersebut (atau play.evdev.my.id jika memakai IP yang sama) beserta nomor port 5 digit tunnel Bedrock dari Playit.gg pada kolom Port (jangan biarkan 19132).

Verifikasi: Daftar server di Minecraft Bedrock menampilkan status online dan pemain Bedrock dapat masuk melalui Geyser.

Ulangi Koneksi Jika Terkena Timeout Saat Server Baru Aktif
Pada log PaperMC tercatat peringatan The server has not responded for 13 seconds!. Karena server memakai skrip hibernasi (homelab-mc-hibernator.py) di atas penyimpanan HDD 500GB, percobaan masuk pertama kali setelah server lama kosong dapat mengalami Timed Out selagi server membangunkan proses dan memuat chunk. Tunggu 5–10 detik, klik Refresh, lalu sambungkan ulang.

Verifikasi: Percobaan kedua langsung masuk ke dalam dunia survival tanpa pesan Timed Out.

Jika masih gagal terhubung setelah empat langkah di atas, tuliskan pesan galat persis yang tampil di layar Minecraft Anda (misalnya Timed Out, Unknown Host, atau Incompatible Version) serta apakah Anda mengujinya dari Minecraft Java atau Minecraft Bedrock.

tetap tidak dapat terhubung

Akun Evknzz tercatat sempat berhasil masuk ke server survival melalui jalur Playit.gg (147.185.221.220:32912) pada pukul 22:08 WIB, sehingga masalah saat ini mengerucut pada tiga kemungkinan: proxy Cloudflare (awan oranye) masih aktif pada play.evdev.my.id, cache DNS ISP/Windows belum diperbarui, atau percobaan masuk dilakukan dari Minecraft Bedrock tanpa tunnel UDP terpisah.

Cek Resolusi play.evdev.my.id dan Pantau Paket Masuk Secara Real-Time
Jalankan perintah berikut di terminal server Ubuntu, lalu saat perintah masih berjalan, klik Refresh atau Join Server di game client Minecraft:

Bash
echo "=== CEK DNS ===" && dig +short A play.evdev.my.id && dig +short SRV _minecraft._tcp.play.evdev.my.id
echo "=== PANTAU PLAYIT (Tekan Ctrl+C setelah uji coba) ===" && sudo tail -n 5 -f /var/log/playit/playit.log
Jika tidak muncul baris baru di playit.log saat Anda menekan Join Server: Paket tidak pernah sampai ke Playit.gg (lanjut ke Langkah 2 untuk memperbaiki DNS/Cloudflare atau Langkah 3 jika memakai Minecraft Bedrock).

Jika muncul baris baru di playit.log tetapi game tetap menolak masuk: Cek pesan penolakan di proxy Velocity dengan perintah docker logs --tail 20 f32b74ed-cbe2-49fc-8e19-d5f192bb846e.

Verifikasi: Output dig menampilkan 147.185.221.220 beserta 0 5 32912 play.evdev.my.id., dan setiap percobaan Join memunculkan baris New TCP Client di terminal.

Matikan Awan Oranye Cloudflare dan Ubah DNS Perangkat ke 1.1.1.1

Periksa Status Proxy Cloudflare: Jika baris pertama output dig pada Langkah 1 menampilkan IP selain 147.185.221.220 (misalnya 104.21.x.x atau 172.67.x.x), buka dashboard Cloudflare → evdev.my.id → DNS → Records, edit record CNAME bernama play, dan matikan tombol proxy menjadi DNS only (ikon awan abu-abu).

Bandingkan Alamat Langsung vs Subdomain: Uji masuk di Minecraft Java menggunakan alamat cheerleader-circa.tun.ply.gg secara langsung. Jika alamat tersebut berhasil masuk sementara play.evdev.my.id gagal, resolver DNS ISP di perangkat Anda masih menahan data lama.

Segarkan DNS Perangkat: Pada PC Windows, jalankan ipconfig /flushdns di Command Prompt/PowerShell; jika masih tertahan cache ISP, atur DNS adapter jaringan Windows ke 1.1.1.1 (Cloudflare) atau 8.8.8.8 (Google).

Verifikasi: Alamat play.evdev.my.id menampilkan ikon bar sinyal hijau dan MOTD server di daftar Multiplayer Minecraft Java.

Buat Tunnel UDP Terpisah Jika Masuk Menggunakan Minecraft Bedrock
Log playit.log belum mencatat trafik UDP sama sekali. Client Minecraft Bedrock (HP/Windows Bedrock) tidak membaca record SRV dan tidak dapat masuk melalui port Java 32912:

Buka [https://playit.gg/account/tunnels](https://playit.gg/account/tunnels) → Add Tunnel, pilih tipe Minecraft Bedrock (RakNet), lalu isi Origin Address 127.0.0.1 dan Origin Port 19132.

Di menu Add Server Minecraft Bedrock, masukkan alamat hostname tunnel Bedrock tersebut dan ganti kolom Port dari 19132 menjadi nomor port 5 digit tunnel Bedrock yang tertera di dashboard Playit.gg.

Verifikasi: Status server di aplikasi Minecraft Bedrock berubah menjadi hijau dan pemain Bedrock dapat masuk melalui Geyser.

Kirimkan Detail Error Jika Koneksi Masih Ditolak
Jika setelah tiga langkah di atas masih gagal terhubung, bagikan tiga detail berikut:

Teks pesan error persis yang tampil di layar Minecraft (misalnya Connection timed out: getsockopt, Unknown host, atau Disconnected).

Edisi Minecraft & jaringan yang dipakai saat gagal masuk (Java atau Bedrock, serta apakah dari Wi-Fi lokal yang sama atau jaringan luar).

Hasil output dari Langkah 1 (dig dan baris terbaru playit.log).

waktu itu saya login menggunakan ip dari playit.gg bukan dari domainku

Berhasilnya koneksi melalui alamat Playit.gg (cheerleader-circa.tun.ply.gg / 147.185.221.220:32912) membuktikan bahwa tunnel Playit, proxy Velocity, dan server PaperMC sudah berjalan normal. Kegagalan saat memakai play.evdev.my.id murni terjadi pada tahap resolusi DNS/SRV di Cloudflare atau cache DNS pada jaringan/perangkat yang Anda gunakan untuk bermain.

Arahkan Target SRV Cloudflare Langsung ke cheerleader-circa.tun.ply.gg
Sesuai standar DNS (RFC 2782), target record SRV tidak disarankan menunjuk ke record CNAME lain (play.evdev.my.id), karena beberapa resolver DNS dan library jaringan Java gagal mengikuti rantai SRV → CNAME → A:

Buka dashboard Cloudflare → domain evdev.my.id → DNS → Records.

Pastikan record CNAME dengan nama play menunjuk ke cheerleader-circa.tun.ply.gg dengan status DNS only (ikon awan abu-abu, bukan oranye).

Edit record SRV dengan nama _minecraft._tcp.play, lalu ubah kolom Target dari play.evdev.my.id menjadi cheerleader-circa.tun.ply.gg (biarkan Priority 0, Weight 5, dan Port 32912), lalu klik Save.

Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal Ubuntu dan pastikan output menampilkan 0 5 32912 cheerleader-circa.tun.ply.gg..

Uji Resolusi DNS Langsung dari Perangkat Windows Anda
Resolver DNS bawaan router atau ISP lokal di Indonesia sering menyimpan cache lama (port 25565) atau tidak meneruskan query SRV dengan benar. Buka Command Prompt (CMD) di PC Windows Anda lalu jalankan:

DOS
ipconfig /flushdns
nslookup play.evdev.my.id
nslookup -type=SRV _minecraft._tcp.play.evdev.my.id
Jika hasil nslookup tidak menampilkan 147.185.221.220 atau port 32912: Ganti pengaturan DNS adapter Wi-Fi/LAN Windows Anda (atau pada router) ke 1.1.1.1 (Cloudflare) dan 8.8.8.8 (Google), lalu jalankan ipconfig /flushdns kembali.

Verifikasi: Perintah nslookup play.evdev.my.id mengembalikan IP 147.185.221.220 dan nslookup -type=SRV mengembalikan port 32912 ke cheerleader-circa.tun.ply.gg.

Pastikan Format Alamat Sesuai Edisi Minecraft (Java vs Bedrock)

Minecraft Java: Masukkan play.evdev.my.id tanpa port (karena port 32912 otomatis dibaca dari record SRV). Sebagai pengujian cadangan jika DNS ISP masih bermasalah dengan SRV, Anda juga bisa memasukkan play.evdev.my.id:32912.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 57 dari 151
FILE-INI          : part_057_dari_151.md
KATA-GLOBAL       : #225,311 s.d. #229,321 dari 650,101 kata
SHA256-ISI        : 5c34d02f10b3
ID-KELUAR         : [BATAS-057]  --> cocokkan dengan ID-MASUK di awal part_058_dari_151.md
BERLANJUT-KE      : part_058_dari_151.md (dimulai di kata global #229,322)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... Sebagai pengujian cadangan jika DNS ISP masih bermasalah dengan SRV, Anda juga bisa memasukkan play.evdev.my.id:32912."
AWAL-BAGIAN-BARU  : "Minecraft Bedrock: Client Bedrock tidak membaca record SRV dan tidak dapat melewati tunnel TCP Java ..."
=============================================================== -->
