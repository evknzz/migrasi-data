<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 88 dari 151
FILE-INI          : part_088_dari_151.md
KATA-GLOBAL       : #358,618 s.d. #363,212 dari 650,101 kata (4,595 kata)
SHA256-ISI        : 93a72a0e016a
ID-MASUK          : [BATAS-087]  <-- cocokkan dengan ID-KELUAR di akhir part_087_dari_151.md
TERSAMBUNG-DARI   : part_087_dari_151.md (berakhir di kata global #358,617)
AKHIR-BAGIAN-LALU : "... (Azure) dan /etc/frp/frpc.toml (evknz), lalu jalankan sudo systemctl restart frps dan sudo systemctl restart frpc."
AWAL-BAGIAN-INI   : "Pasang alert budget Azure: Di Azure Portal, buka Cost Management + Billing → Budgets → ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Pasang alert budget Azure: Di Azure Portal, buka Cost Management + Billing → Budgets → Add, lalu buat budget tahunan 100 dengan peringatan email di 50%, 80%, dan 90% untuk memantau biaya IP publik statis dan potensi pemakaian trafik keluar di atas kuota 100 GB/bulan.
Verifikasi: Log sudo journalctl -u frpc -n 10 --no-pager di evknz kembali mencetak login to server success dan start proxy success untuk mc-java serta mc-bedrock setelah restart, dan aturan budget sudah berstatus aktif di Azure Portal.

Kabari apakah trplmc sudah berubah hijau di Minecraft—atau tempelkan keluaran Resolve-DnsName jika masih tertahan.

Berhasil—entri trplmc yang memakai domain play.evdev.my.id kini sudah online dan menampilkan A Velocity Server, 0/500, serta sinyal hijau penuh. Penghapusan record SRV lama di Cloudflare langsung membereskan error Can't connect to server sebelumnya, sehingga jalur play.evdev.my.id → VM Azure 85.211.177.143 → frp → Velocity di evknz sudah berfungsi.   
image_f8c1e8.png
+ 4

Sementara itu, entri trpl mc di bawahnya belum menampilkan MOTD (sama seperti Minecraft Server), yang biasanya hanya karena proses ping belum selesai saat tangkapan layar diambil. Setelah domain terbukti lancar dipakai bermain, entri uji IP langsung itu boleh dihapus agar daftar server rapi.   
image_f8c1e8.png

Tinggal empat langkah penutup untuk memastikan seluruh setup aman dan bersih:

Uji masuk ke dunia game di Java dan Bedrock

Java: Klik trplmc lalu Join Server untuk memastikan handshake pemain dan perpindahan dari Velocity ke server Paper berjalan normal (tidak berhenti di MOTD).   
image_f8c1e8.png

Bedrock: Masuk ke play.evdev.my.id dengan port 19132.

Verifikasi: Pemain berhasil masuk ke world di kedua edisi tanpa timeout atau disconnected.

Matikan tunnel playit.gg lama di evknz
Jalankan pengecekan berikut di terminal evknz:

Bash
systemctl list-units --type=service | grep -i playit
docker ps | grep -i playit
Hentikan dan nonaktifkan layanan yang masih aktif (misalnya sudo systemctl disable --now playit atau docker stop NAMA_CONTAINER).
Verifikasi: Kedua perintah tidak lagi menampilkan playit aktif, sementara koneksi ke play.evdev.my.id tetap normal.

Rotasi token frp
Karena token saat ini sempat tampil di obrolan sebelumnya, buat token baru di VM Azure (network-relay) dengan openssl rand -hex 24, ganti nilai auth.token di /etc/frp/frps.toml (Azure) dan /etc/frp/frpc.toml (evknz), lalu jalankan sudo systemctl restart frps di Azure dan sudo systemctl restart frpc di evknz.
Verifikasi: sudo journalctl -u frpc -n 10 --no-pager di evknz kembali mencetak login to server success serta start proxy success untuk mc-java dan mc-bedrock.

Pasang alert budget $100 di Azure Portal
Buka Cost Management + Billing → Budgets → Add, buat budget tahunan 100 dengan peringatan email di 50%, 80%, dan 90% untuk memantau biaya IP publik statis serta potensi kelebihan trafik keluar di atas 100 GB/bulan.
Verifikasi: Aturan budget $100 tampil berstatus aktif dan mengarah ke email akunmu.

Kalau saat uji masuk dari Bedrock atau saat join ke server lewat trplmc muncul error tertentu, kirim saja tangkapan layar atau potongan log frpc/Velocity-nya.

sudah semua, untuk rotasi token tidak usah dan alert budget nanti saja. ini kenapa bedrock tidak mau muncul

Karena jalur Java lewat play.evdev.my.id sudah berjalan normal, masalah Bedrock yang tidak mau muncul hampir pasti berada di jalur UDP port 19132—bukan di DNS Cloudflare maupun koneksi kontrol frp. Aturan Allow-MC-Bedrock (19132/UDP) di NSG Azure sudah berstatus Allow, dan tampilan docker-proxy pada 0.0.0.0:19132 di evknz hanya menandakan Docker memetakan port—belum membuktikan bahwa Geyser benar-benar mendengarkan dan membalas paket UDP di dalam container.   
image_eee082.jpg
+ 1

Jalankan empat pengecekan berurutan berikut untuk langsung menemukan titik putusnya:

Uji ping Bedrock (RakNet) secara lokal di terminal evknz (tanpa lewat frp dan Azure).
Perintah ini mengirim paket ping resmi Bedrock langsung ke 127.0.0.1:19132:

Bash
python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"
Verifikasi: Jika berhasil, terminal akan mencetak teks diawali MCPE;... (berarti Geyser & Docker sehat, langsung lompat ke Langkah 3). Jika muncul TimeoutError: timed out, masalahnya ada di dalam Geyser/Velocity/Docker—lanjut ke Langkah 2 (sekalian uji angka 19132 diganti 25565 untuk mengecek apakah Geyser salah mengikat ke port 25565/UDP).

Periksa log startup dan config.yml Geyser di Pterodactyl (Velocity).
Buka Console server Velocity di panel Pterodactyl lalu cek log saat start atau jalankan perintah geyser version, kemudian buka file konfigurasi Geyser (plugins/Geyser-Velocity/config.yml) dan pastikan nilai berikut:

address: 0.0.0.0 (jangan 127.0.0.1, karena container Docker akan menolak trafik dari luar container)

port: 19132

clone-remote-port: false (jika true, Geyser berpindah ke 25565/UDP sehingga 19132/UDP kosong)

Opsi PROXY protocol (enable-proxy-protocol / haproxy) tetap false, karena frp tidak mengirimkan header PROXY protocol

Jika ada perubahan, simpan lalu restart Velocity, kemudian ulangi perintah di Langkah 1.
Verifikasi: Log startup Velocity memuat baris Started Geyser on UDP port 19132 (tanpa error BindException atau gagal memuat plugin) dan tes lokal Langkah 1 sudah mencetak MCPE;....

Pastikan frps di Azure mendengar di 19132/UDP, lalu uji jalur publik 85.211.177.143:19132.
Pertama, jalankan di terminal SSH Azure (network-relay):

Bash
sudo ss -ulnp | grep 19132
sudo journalctl -u frps -n 20 --no-pager
Lalu jalankan tes ping RakNet yang sama dari terminal evknz mengarah ke IP VM Azure:   
image_ee5d1f.png

Bash
python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('85.211.177.143',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"
Verifikasi: Perintah ss di Azure menampilkan frps pada 19132 UDP, dan tes Python ke 85.211.177.143 mencetak MCPE;....

Jika 127.0.0.1 lolos tetapi 85.211.177.143 timeout: cek apakah paket UDP sampai di Azure dengan menjalankan sudo tcpdump -n -i any udp port 19132 di Azure sambil mengulangi tes Python di atas, serta cek log sudo journalctl -u frpc -n 25 --no-pager di evknz apakah muncul error terkait mc-bedrock / udp.

Uji langsung dari klien Bedrock memakai IP VM Azure dan jaringan alternatif.
Pada aplikasi Minecraft Bedrock, tambahkan server memakai IP 85.211.177.143 port 19132 terlebih dahulu (bukan domain play.evdev.my.id, untuk menyingkirkan cache DNS lama di HP/PC). Jika tetap tidak muncul padahal Langkah 3 sudah mencetak MCPE;..., coba ganti koneksi perangkat Bedrock dari Wi-Fi ke data seluler (beberapa Wi-Fi kost atau ISP membatasi trafik UDP keluar pada port 19132).
Verifikasi: Status server Bedrock berubah hijau (ping & jumlah pemain tampil normal) ketika memakai IP langsung maupun setelah cache DNS diperbarui untuk play.evdev.my.id port 19132.   
image_ee5d1f.png

Kalau Bedrock masih belum muncul setelah dicek, tempelkan hasil kedua tes Python di atas (127.0.0.1 vs 85.211.177.143), keluaran sudo ss -ulnp | grep 19132 dari Azure, serta baris log Geyser saat startup di Velocity supaya bisa langsung dipastikan titik masalahnya.

PS C:\Users\evanb> python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"

Python was not found; run without arguments to install from the Microsoft Store, or disable this shortcut from Settings > Apps > Advanced app settings > App execution aliases.

PS C:\Users\evanb>

Error itu muncul karena perintah python3 tadi kamu jalankan di Windows PowerShell (PS C:\Users\evanb>), bukan di terminal server Ubuntu evknz. Di Windows, perintah python3 diarahkan ke pintasan Microsoft Store (kalau Python terpasang di Windows pun biasanya dipanggil dengan python atau py). Selain itu, alamat 127.0.0.1 di Windows mengarah ke laptopmu sendiri, bukan ke server Geyser di evknz.

Jalankan pengujian sesuai terminalnya:

Uji lokal Geyser dan Azure langsung di terminal SSH evknz (pastikan prompt-nya evankece325@evknz:~$, bukan PS C:\Users\evanb>):

Bash
python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"
Lalu uji jalur publik ke VM Azure dari terminal evknz yang sama:

Bash
python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('85.211.177.143',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"
Verifikasi: Jika Geyser dan jalur UDP normal, masing-masing perintah mencetak teks diawali MCPE;.... Jika hasil 127.0.0.1 memunculkan TimeoutError, ulangi dengan mengganti 19132 menjadi 25565 untuk mengecek apakah Geyser salah mengikat port.

Kalau ingin menguji langsung dari Windows PowerShell (PS C:\Users\evanb>), kamu tidak perlu Python—gunakan UDP bawaan PowerShell mengarah ke 85.211.177.143:

PowerShell
$u = New-Object System.Net.Sockets.UdpClient
try {
  $u.Client.ReceiveTimeout = 3000
  $p = [byte[]](0x01,0,0,0,0,0,0,0,0,0x00,0xff,0xff,0x00,0xfe,0xfe,0xfe,0xfe,0xfd,0xfd,0xfd,0xfd,0x12,0x34,0x56,0x78,0,0,0,0,0,0,0,0)
  $ep = New-Object System.Net.IPEndPoint ([System.Net.IPAddress]::Any, 0)
  $null = $u.Send($p, $p.Length, '85.211.177.143', 19132)
  $r = $u.Receive([ref]$ep)
  if ($r.Length -gt 35) { [System.Text.Encoding]::UTF8.GetString($r, 35, $r.Length - 35) } else { "Respon diterima ($($r.Length) byte)" }
} finally {
  $u.Close()
}
Verifikasi: Jika berhasil, PowerShell mencetak string MCPE;.... Jika muncul SocketException (did not properly respond), paket UDP belum mendapat balasan dari port 19132 Azure/Geyser.

Pastikan juga frps aktif mendengar di 19132/UDP pada VM Azure (prompt azureuser@network-relay:~$):

Bash
sudo ss -ulnp | grep 19132
Verifikasi: Terlihat baris proses frps pada port 19132 UDP.

Tempelkan hasil tes 127.0.0.1 dari evknz dan tes 85.211.177.143 (baik dari evknz atau PowerShell), serta keluaran ss -ulnp dari Azure ke sini—terutama kalau hasil 127.0.0.1 sudah TimeoutError (sekalian cek baris Started Geyser on UDP port ... di Console Velocity Pterodactyl).

evankece325@evknz:~$ python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"

Traceback (most recent call last):

File "<string>", line 1, in <module>

import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))

~~~~~~~~~~^^^^^^

TimeoutError: timed out

evankece325@evknz:~$





azureuser@network-relay:~$ python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('85.211.177.143',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"

Traceback (most recent call last):

File "<string>", line 1, in <module>

TimeoutError: timed out

azureuser@network-relay:~$

Hasil TimeoutError pada 127.0.0.1:19132 langsung di evknz memastikan titik masalahnya ada di sisi lokal evknz (Geyser / Velocity / binding Docker)—bukan di Cloudflare, frp, maupun NSG Azure. (Sebagai catatan, jangan menjalankan tes 85.211.177.143 dari dalam VM network-relay itu sendiri karena VM Azure umumnya tidak mengembalikan paket hairpin ke IP publiknya sendiri; tes ke 85.211.177.143 nanti harus dijalankan dari evknz atau PowerShell setelah tes lokal lolos.)

Jalankan tiga pengecekan berikut di terminal evknz (evankece325@evknz:~$) untuk langsung mengetahui penyebab pastinya:

Cek apakah Geyser ternyata mendengar di 25565/UDP (bukan 19132/UDP).
Ini sering terjadi kalau opsi clone-remote-port di Geyser aktif (true):

Bash
python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',25565)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"
Verifikasi: Jika mencetak teks diawali MCPE;..., berarti Geyser aktif di port 25565/UDP—bukan 19132/UDP. Jika tetap TimeoutError, lanjut ke langkah 2.

Cek socket UDP asli di dalam container Docker dan log Geyser.
Perintah ss sebelumnya hanya membuktikan docker-proxy memetakan port di host, belum membuktikan ada proses Geyser yang benar-benar listening di dalam container:

Bash
CID=$(sudo docker ps -q --filter "publish=19132" | head -n1)
sudo docker ps --filter "id=$CID" --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}"
sudo nsenter -t "$(sudo docker inspect -f '{{.State.Pid}}' "$CID")" -n ss -ulnp
sudo docker logs "$CID" 2>&1 | grep -iE 'geyser|bedrock|19132|bind|raknet' | tail -n 30
Verifikasi: Keluaran nsenter ... ss -ulnp memperlihatkan port dan IP mana yang benar-benar dibuka Geyser di dalam container (0.0.0.0:19132, 127.0.0.1:19132, 25565, atau kosong), dan log menampilkan status start Geyser atau pesan errornya.

Periksa lokasi plugin dan isi config.yml Geyser.

Bash
sudo find /var/lib/pterodactyl/volumes -maxdepth 5 -ipath "*geyser*"
sudo find /var/lib/pterodactyl/volumes -maxdepth 5 -ipath "*geyser*/config.yml" -exec grep -HniE "address:|port:|clone-remote-port:|proxy-protocol" {} +
Verifikasi: Terlihat lokasi folder Geyser (apakah ada di volume Velocity atau justru di Paper) beserta nilai address, port, clone-remote-port, dan proxy-protocol yang sedang dipakai.

Terapkan perbaikan sesuai temuan langkah 1–3, lalu restart Velocity.

Temuan di evknz	Penyebab	Perbaikan
ss di dalam container menampilkan 127.0.0.1:19132 atau IP Wi-Fi lama (192.168.x.x)	docker-proxy tidak bisa meneruskan paket dari host ke 127.0.0.1 milik container, atau IP di config.yml tidak ada di dalam container (cek juga apakah homelab-sync-ip.sh ikut mengubah baris address: Geyser)	Di config.yml Geyser bagian bedrock:, ubah address: 0.0.0.0 (dan pastikan homelab-sync-ip.sh tidak menimpa baris itu)
Langkah 1 mencetak MCPE;... di 25565/UDP, atau clone-remote-port: true	Geyser mengikat ke port Java (25565/UDP), sementara frpc dan NSG Azure meneruskan 19132/UDP	Set port: 19132 dan clone-remote-port: false di bagian bedrock:
enable-proxy-protocol: true	frp meneruskan paket UDP murni tanpa header PROXY protocol sehingga ping RakNet dibuang	Set enable-proxy-protocol: false
Tidak ada port UDP Geyser di dalam container atau log menampilkan error (BindException, gagal load plugin, atau Geyser tidak ditemukan)	Geyser gagal start, belum terpasang di Velocity, atau versinya tidak cocok	Perbaiki error yang muncul di log Console Velocity Pterodactyl (atau pasang/perbarui Geyser-Velocity di folder plugins/ Velocity)
Verifikasi: Setelah config.yml disimpan dan Velocity di-restart dari panel Pterodactyl, log Console menampilkan baris Started Geyser on UDP port 19132 tanpa error.

Uji ulang lokal lalu uji jalur Azure dari evknz.
Jalankan kedua tes berikut dari terminal evknz (bukan dari network-relay dan bukan PowerShell):

Bash
python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"
python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('85.211.177.143',19132)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"
Verifikasi: Keduanya harus mencetak teks diawali MCPE;.... Setelah keduanya lolos, coba sambungkan klien Minecraft Bedrock ke play.evdev.my.id port 19132.

Tempelkan hasil keluaran langkah 2 dan 3 dari evknz ke sini kalau penyebabnya masih belum jelas atau setelah diperbaiki tes ke 85.211.177.143:19132 masih timeout.

evankece325@evknz:~$ python3 -c "import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',25565)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))"

Traceback (most recent call last):

File "<string>", line 1, in <module>

import socket; s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM); s.settimeout(3); s.sendto(b'\x01'+b'\x00'*8+bytes.fromhex('00ffff00fefefefefdfdfdfd12345678')+b'\x00'*8,('127.0.0.1',25565)); print(s.recvfrom(4096)[0][35:].decode(errors='ignore'))

~~~~~~~~~~^^^^^^

TimeoutError: timed out

evankece325@evknz:~$

Hasil TimeoutError di 127.0.0.1:25565 menyingkirkan dugaan bahwa Geyser berpindah ke port Java akibat clone-remote-port. Karena baik 19132/UDP maupun 25565/UDP sama-sama tidak merespons di evknz, masalahnya hampir pasti di sisi internal container: Geyser belum berjalan/gagal memuat, mengikat ke IP yang salah (127.0.0.1 milik container atau IP Wi-Fi kost), mendengarkan di port lain, atau terpasang di volume server selain Velocity.

Jalankan satu blok perintah di bawah ini di terminal evknz (evankece325@evknz:~$) untuk langsung melihat penyebab pastinya sekaligus tanpa menebak-nebak:

Periksa socket UDP asli di dalam container, log Geyser, dan config.yml:

Bash
CID=$(sudo docker ps -q --filter "publish=19132" | head -n1)
echo "=== CONTAINER (CID=$CID) ==="
if [ -n "$CID" ]; then
  sudo docker ps --filter "id=$CID" --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}"
  echo "=== SOCKET UDP DI DALAM CONTAINER ==="
  sudo nsenter -t "$(sudo docker inspect -f '{{.State.Pid}}' "$CID")" -n ss -ulnp
  echo "=== LOG GEYSER ==="
  sudo docker logs "$CID" 2>&1 | grep -iE 'geyser|bedrock|19132|bind|raknet|error|exception' | tail -n 35
else
  echo "Tidak ada container aktif yang mem-publish port 19132."
  sudo docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}"
fi
echo "=== FILE & CONFIG GEYSER ==="
sudo find /var/lib/pterodactyl/volumes -maxdepth 5 -ipath "*geyser*"
sudo find /var/lib/pterodactyl/volumes -maxdepth 5 -ipath "*geyser*/config.yml" -exec grep -HniE "address:|port:|clone-remote-port:|proxy-protocol" {} +
Verifikasi: Keluaran menampilkan lima bagian jelas: container pemilik port 19132, daftar socket UDP aktif di dalam container tersebut, baris log Geyser, lokasi folder/file Geyser di Pterodactyl, dan nilai address: / port: / clone-remote-port: / proxy-protocol di config.yml.

Tentukan skenario dari hasil yang muncul (sebelum menguji ulang):

Jika bagian SOCKET UDP DI DALAM CONTAINER menampilkan 127.0.0.1:19132 atau IP LAN/Wi-Fi (seperti 192.168.x.x), ubah address: pada bagian bedrock: di config.yml Geyser menjadi 0.0.0.0 — lalu pastikan skrip homelab-sync-ip.sh tidak ikut menimpa baris tersebut saat IP Wi-Fi kost berubah.

Jika baris config.yml Geyser tidak muncul sama sekali, cek apakah Geyser-Velocity sudah terpasang di folder plugins/ milik Velocity atau justru hanya terpasang di backend Paper.

Jika LOG GEYSER menampilkan error (misalnya BindException, NoClassDefFoundError, atau Unsupported), penyebabnya ada pada error plugin tersebut — bukan di jaringan.
Verifikasi: Setelah perbaikan sesuai temuan dan Velocity di-restart dari Pterodactyl, log Console Velocity menampilkan Started Geyser on UDP port 19132 tanpa error, dan perintah ping Python 127.0.0.1:19132 sebelumnya langsung mencetak teks diawali MCPE;....

Tempelkan seluruh keluaran dari perintah langkah 1 di sini supaya kita bisa langsung tunjuk baris mana yang harus diubah (sekalian jika ternyata CID kosong atau Geyser gagal load).

evankece325@evknz:~$ CID=$(sudo docker ps -q --filter "publish=19132" | head -n1)

echo "=== CONTAINER (CID=$CID) ==="

if [ -n "$CID" ]; then

sudo docker ps --filter "id=$CID" --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}"

echo "=== SOCKET UDP DI DALAM CONTAINER ==="

sudo nsenter -t "$(sudo docker inspect -f '{{.State.Pid}}' "$CID")" -n ss -ulnp

echo "=== LOG GEYSER ==="

sudo docker logs "$CID" 2>&1 | grep -iE 'geyser|bedrock|19132|bind|raknet|error|exception' | tail -n 35

else

echo "Tidak ada container aktif yang mem-publish port 19132."

sudo docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}"

fi

echo "=== FILE & CONFIG GEYSER ==="

sudo find /var/lib/pterodactyl/volumes -maxdepth 5 -ipath "*geyser*"

sudo find /var/lib/pterodactyl/volumes -maxdepth 5 -ipath "*geyser*/config.yml" -exec grep -HniE "address:|port:|clone-remote-port:|proxy-protocol" {} +

=== CONTAINER (CID=ad4fccf71045) ===

CONTAINER ID NAMES PORTS

ad4fccf71045 f32b74ed-cbe2-49fc-8e19-d5f192bb846e 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

=== SOCKET UDP DI DALAM CONTAINER ===

State Recv-Q Send-Q Local Address:Port Peer Address:Port Process

UNCONN 0 0 127.0.0.11:42053 0.0.0.0:* users:(("dockerd",pid=2155,fd=95))

UNCONN 0 0 *:19132 *:* users:(("java",pid=499474,fd=93))

=== LOG GEYSER ===

[11:27:20 INFO] [geyser]: Done (16.076s)! Run /geyser help for help!

[11:27:21 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.cloudflare.com:3478 maps this host to 182.9.2.213:22533, [2404:c0:be01:4237:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

[11:27:21 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.l.google.com:19302 maps this host to 182.9.2.213:22533, [2404:c0:be01:4237:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

[12:02:06 ERROR]: [initial connection] /172.25.0.1:39142: read timed out

[05:21:18 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.cloudflare.com:3478 maps this host to 182.9.2.213:15800, [2404:c0:be01:4237:9e2f:9dff:fe86:dd91]:19132, a different port than udp/19132

[05:21:18 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.l.google.com:19302 maps this host to 182.9.2.213:15800, [2404:c0:be01:4237:9e2f:9dff:fe86:dd91]:19132, a different port than udp/19132

[05:23:03 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.cloudflare.com:3478 maps this host to 182.9.2.213:22533, [2404:c0:be01:4237:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

[05:23:03 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.l.google.com:19302 maps this host to 182.9.2.213:22533, [2404:c0:be01:4237:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

>....2026-12-18T05:24:19.865910585Z Log4j2-TF-1-AsyncLogger[AsyncContext@341d43cd]-1 ERROR An exception occurred processing Appender TerminalConsole

java.lang.IllegalStateException: Terminal has been closed

2026-12-18T05:24:19.867988628Z Log4j2-TF-1-AsyncLogger[AsyncContext@341d43cd]-1 ERROR An exception occurred processing Appender TerminalConsole

java.lang.IllegalStateException: Terminal has been closed

2026-12-18T05:24:19.872012943Z Log4j2-TF-1-AsyncLogger[AsyncContext@341d43cd]-1 ERROR An exception occurred processing Appender TerminalConsole

java.lang.IllegalStateException: Terminal has been closed

2026-12-18T05:24:19.888633618Z Log4j2-TF-1-AsyncLogger[AsyncContext@341d43cd]-1 ERROR An exception occurred processing Appender TerminalConsole

java.lang.IllegalStateException: Terminal has been closed

[05:24:25 INFO]: Loaded plugin floodgate 2.2.5-SNAPSHOT (b141-81b65cc) by GeyserMC

[05:24:25 INFO]: Loaded plugin geyser 2.12.2-b1329 (git-master-1a2bab2) by GeyserMC

[05:24:27 INFO] [geyser]: Loading extensions...

[05:24:27 INFO] [geyser]: Loaded 0 extension(s)

[05:24:28 INFO] [geyser]: ******************************************

[05:24:28 INFO] [geyser]:

[05:24:28 INFO] [geyser]: Loading Geyser version 2.12.2-b1329 (git-master-1a2bab2)

[05:24:28 INFO] [geyser]:

[05:24:28 INFO] [geyser]: ******************************************

[05:24:30 INFO] [geyser]: Registered 199 custom block overrides.

[05:24:30 INFO] [geyser]: Registered 2 custom block item overrides.

[05:24:30 INFO] [geyser]: Registered 7 custom blocks.

[05:24:37 INFO] [geyser]: Registered 1 custom items

[05:24:39 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: Running STUN discovery through stun.cloudflare.com:3478 on udp/19132

[05:24:39 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: Running STUN discovery through stun.l.google.com:19302 on udp/19132

[05:24:39 INFO] [geyser]: Built-in signaling started on http://0.0.0.0:19132

[05:24:39 INFO] [geyser]: Done (11.122s)! Run /geyser help for help!

[05:24:40 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.cloudflare.com:3478 maps this host to 182.9.2.213:22533, [2404:c0:be01:4237:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

[05:24:40 INFO] [org.cloudburstmc.netty.util.nethernet.StunObserver]: STUN discovery through stun.l.google.com:19302 maps this host to 182.9.2.213:22533, [2404:c0:be01:4237:a8f:c3ff:fe89:a1de]:19132, a different port than udp/19132

=== FILE & CONFIG GEYSER ===

/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/libraries/org/geysermc

/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/libraries/org/geysermc/configurate

/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/EconomyShopGUI/cache/geyser-items.json

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/extensions

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/packs

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/locales

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/locales/overrides

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/locales/en_us.json

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/locales/deprecated.json

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/cache

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/cache/GeyserIntegratedPack.mcpack

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/cache/client_jar.hash

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/cache/default_player_skins

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/cache/remote_packs

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/custom_mappings

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/nethernet

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/nethernet/identity.pem

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity.jar

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:18: address: 0.0.0.0

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:22: port: 19132

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:27: webrtc-port: 0

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:32: transport: nethernet

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:37: clone-remote-port: false

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:54: # With "webrtc-proxy-protocol-relays" set under "advanced.bedrock", list the relays here instead.

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:250: use-haproxy-protocol: false

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:269: broadcast-port: 0

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:282: haproxy-protocol-whitelisted-ips: []

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:301: webrtc-proxy-protocol-relays: []

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:303: # Use the player address that built-in signaling's proxies send ("haproxy-protocol-whitelisted-ips" or

/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml:307: prefer-signaling-proxy-address: false

evankece325@evknz:~$

Akar masalahnya langsung terlihat di keluaran config.yml dan log startup Geyser milikmu: Geyser 2.12.2-b1329 sedang berjalan dalam mode transport: nethernet, bukan RakNet.

Ada dua hal penting yang langsung menjelaskan semua gejalanya:

Port 19132/TCP belum dibuka di Azure maupun diteruskan frp. Baris Built-in signaling started on [http://0.0.0.0:19132](http://0.0.0.0:19132) berarti proses signaling awal NetherNet berjalan di HTTP/TCP port 19132, sedangkan 19132/UDP dipakai oleh WebRTC/STUN—itu sebabnya ping RakNet UDP Python tadi timeout bahkan di 127.0.0.1:19132. Docker di evknz sebenarnya sudah mem-publish 19132/tcp, tetapi network-relay-nsg di Azure baru membuka 19132/UDP dan /etc/frp/frpc.toml juga baru meneruskan type = "udp".   
image_ee6bc4.png

NAT Wi-Fi kost mengubah port UDP secara acak (StunObserver). Log menunjukkan udp/19132 di-NAT keluar menjadi 182.9.2.213:15800 lalu berubah ke 182.9.2.213:22533 (a different port than udp/19132). Karena NetherNet berbasis WebRTC, setelah signaling HTTP berhasil, koneksi data game akan mencoba menembak kandidat hasil STUN tersebut—sehingga meskipun 19132/TCP sudah dibuka, jalur media WebRTC di balik NAT seperti ini masih rawan gagal tanpa konfigurasi relay/TURN (kecuali transport diubah ke mode RakNet jika versi Geyser dan klien Bedrock kamu masih mendukungnya).

Lakukan empat langkah berikut secara berurutan:

Pastikan built-in signaling HTTP Geyser hidup secara lokal dan baca opsi lengkap config.yml.
Jalankan di terminal evknz (evankece325@evknz:~$):

Bash
curl -i --max-time 3 http://127.0.0.1:19132/
echo "=== BEDROCK CONFIG ==="
sudo sed -n '1,70p' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml
echo "=== ADVANCED BEDROCK / WEBRTC ==="
sudo sed -n '245,320p' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml
Verifikasi: curl mendapatkan balasan HTTP dari Geyser (status seperti 404, 405, atau 200, bukan Connection refused atau timeout), dan seluruh komentar opsi transport: serta WebRTC/relay di config.yml tampil jelas.

Buka 19132/TCP di Azure NSG (network-relay-nsg).
Di Azure Portal → VM network-relay → Networking → Network settings → + Create port rule → Inbound port rule, biarkan aturan Allow-MC-Bedrock (19132/UDP) yang lama tetap ada, lalu tambahkan satu aturan baru:   
image_ee6bc4.png

Source: Any

Source port ranges: *

Destination: Any

Service: Custom

Destination port ranges: 19132

Protocol: TCP

Action: Allow

Name: Allow-MC-Bedrock-TCP

Verifikasi: Baris Allow-MC-Bedrock-TCP (19132, TCP, Allow) muncul di daftar Inbound port rules berdampingan dengan Allow-MC-Bedrock (19132, UDP).

Tambahkan penerusan 19132/TCP di frpc (evknz).
File /etc/frp/frps.toml di Azure tidak perlu diubah karena allowPorts sudah mengizinkan port 19132 untuk TCP maupun UDP. Jalankan perintah ini sekali saja di terminal evknz:

Bash
sudo tee -a /etc/frp/frpc.toml > /dev/null <<'EOF'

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
Setelah itu, uji dari Windows PowerShell (atau dari evknz) apakah HTTP signaling di IP Azure sudah tembus:   
image_ee5d1f.png

Bash
curl.exe -i --max-time 3 http://85.211.177.143:19132/
(Di Linux/evknz gunakan curl -i --max-time 3 [http://85.211.177.143:19132/](http://85.211.177.143:19132/).)
Verifikasi: Log frpc mencetak [mc-bedrock-tcp] start proxy success (bersama mc-java dan mc-bedrock), dan curl ke 85.211.177.143:19132 mendapat balasan HTTP yang sama seperti tes lokal di langkah 1.

Uji dari klien Minecraft Bedrock lalu tentukan jalur permanennya.
Coba tambahkan/buka server di Bedrock memakai play.evdev.my.id port 19132 (atau 85.211.177.143 port 19132).

Jika langsung muncul dan bisa masuk: jalur NetherNet sudah tembus lewat signaling TCP 19132.

Jika status sudah muncul atau berhenti saat connecting/ICE: itu dampak port-mapping NAT kost (182.9.2.213:22533 / 15800) pada WebRTC. Ada dua opsi permanen setelah kita melihat komentar di config.yml dari langkah 1:

Mengubah transport ke raknet (hanya jika config.yml Geyser 2.12.2-b1329 dan versi klien Bedrock kamu masih mendukungnya—jalur ini langsung bekerja murni di atas frp UDP 19132 tanpa relay WebRTC tambahan).

Tetap di nethernet dengan menambahkan server TURN/relay (seperti coturn) di VM Azure 85.211.177.143 agar trafik UDP WebRTC selalu melalui IP Azure, bukan IP kost 182.9.2.213.   
image_ee5d1f.png

Verifikasi: Klien Bedrock tidak lagi stuck di status mencari server dan berhasil masuk ke lobby/world melalui play.evdev.my.id port 19132.

Tempelkan hasil keluaran langkah 1 (curl dan kedua bagian config.yml) beserta hasil uji curl ke 85.211.177.143:19132 dan gejala yang muncul di klien Bedrock (apakah masih tidak terdeteksi atau gagal saat joining), supaya saya bisa langsung berikan konfigurasi akhir yang tepat untuk build Geyser ini.

evankece325@evknz:~$ curl -i --max-time 3 http://127.0.0.1:19132/

echo "=== BEDROCK CONFIG ==="

sudo sed -n '1,70p' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml

echo "=== ADVANCED BEDROCK / WEBRTC ==="

sudo sed -n '245,320p' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/Geyser-Velocity/config.yml

HTTP/1.1 404 Not Found

content-length: 0



=== BEDROCK CONFIG ===

# --------------------------------

# Geyser Configuration File

#

# A bridge between Minecraft: Bedrock Edition and Minecraft: Java Edition.

#

# GitHub: https://github.com/GeyserMC/Geyser

# Discord: https://discord.gg/geysermc

# Wiki: https://geysermc.org/wiki

#

# NOTICE: See https://geysermc.org/wiki/geyser/setup/ for the setup guide. Many video tutorials are outdated.

# In most cases, especially with server hosting providers, further hosting-specific configuration is required.

# --------------------------------



# Network settings for the Bedrock listener

bedrock:

# The IP address that Geyser will bind on to listen for incoming Bedrock connections.

# Generally, you should only change this if you want to limit what IPs can connect to your server.

address: 0.0.0.0



# The port that Geyser will listen on for incoming Bedrock connections.

# Built-in signaling uses this port over TCP (and UDP if "webrtc-port" is not set), and RakNet uses it over UDP.

port: 19132



# The UDP port used for NetherNet connections. When set to 0, Geyser uses the "port" value set above.

# Players connect to it directly, so forward it when behind a router. With "nxs" signaling and

# assisted-joins off, they cannot connect otherwise.

webrtc-port: 0



# How Bedrock players can connect. Changes require a restart.

# "nethernet": the new connection method for Bedrock Edition. It needs signaling, see "signaling" below.

# "both": accepts NetherNet and RakNet. Each needs its own UDP port, see "port" and "webrtc-port".

transport: nethernet



# Some hosting services change your Java port everytime you start the server and require the same port to be used for Bedrock.

# This option makes the Bedrock port the same as the Java port every time you start the server.

# If you use this option, you will need to either have an additional signaling port, or use NXS as signaling cannot share a port with the Java server.

clone-remote-port: false



# Signaling is how Bedrock players find this server to set up a NetherNet WebRTC connection to it.

# Only used with the "nethernet" and "both" transports. Changes require a restart.

signaling:

# How Bedrock players find this server when using NetherNet.

# "builtin": Geyser runs its own signaling server on the Bedrock port, over TCP. This does not work if the Java server

# uses the same port (for example with "clone-remote-port"). In that case, Geyser automatically falls back to "nxs".

# "nxs": Geyser registers this server with the external signaling service configured in "nxs.endpoint" below.

# "hybrid": uses "builtin" and "nxs" at the same time.

mode: builtin



# The addresses sent to connecting players for the NetherNet WebRTC connection, by both built-in and external signaling,

# e.g. play.example.com, 198.51.100.1 or [2001:db8::1]:19133. If no port is given, the NetherNet UDP port is used.

# A host name is looked up when signaling starts, and signaling does not start if it does not resolve.

# You can list an address this machine does not have, such as your public IP, if your router forwards that port

# to this machine. You need to set up the port forwarding yourself.

# With "webrtc-proxy-protocol-relays" set under "advanced.bedrock", list the relays here instead.

# Leave empty to use this machine's own addresses, plus the public address found with "stun-discovery".

advertise-addresses: []



# Finds this server's public address through STUN when "advertise-addresses" is empty.

# Built-in signaling asks public STUN servers, and the external signaling service asks its own.

stun-discovery: true



# Settings for built-in signaling. Only used in the "builtin" and "hybrid" modes.

builtin:

# Settings for serving built-in signaling over HTTPS. When configured, HTTP will be rejected.

https:

# Path to a TLS certificate. This can be a PEM chain (put its key in "private-key"),

# or a PKCS12 file (leave "private-key" empty).

# Players connecting over HTTPS do not see the "trust on first use" prompt.

# Leave empty to only use HTTP.

certificate: ''

=== ADVANCED BEDROCK / WEBRTC ===

# Whether to enable HAPROXY protocol when connecting to the Java server.

# This is useful only when:

# 1) Your Java server supports HAPROXY protocol (it probably doesn't)

# 2) You run Velocity or BungeeCord with the option enabled in the proxy's main config.

# IF YOU DON'T KNOW WHAT THIS IS, DON'T TOUCH IT!

use-haproxy-protocol: false



# Whether to connect directly into the Java server without creating a TCP connection.

# This should only be disabled if a plugin that interfaces with packets or the network does not work correctly with Geyser.

# If enabled, the remote address and port sections are ignored.

# If disabled, expect performance decrease and latency increase.

use-direct-connection: true



# Whether Geyser should attempt to disable packet compression (from the Java Server to Geyser) for Bedrock players.

# This should be a benefit as there is no need to compress data when Java packets aren't being handled over the network.

# This requires use-direct-connection to be true.

disable-compression: true



# Advanced networking options for Geyser's Bedrock listener

bedrock:

# The port to broadcast to Bedrock clients with the MOTD that they should use to connect to the server.

# A value of 0 will broadcast the port specified above.

# DO NOT change this unless Geyser runs on a different port than the one that is used to connect.

# This option is no longer relevant with NetherNet, and will be removed once RakNet is no longer supported.

broadcast-port: 0



# How much to compress network traffic to the Bedrock client. The higher the number, the more CPU usage used, but

# the smaller the bandwidth used. Does not have any effect below -1 or above 9. Set to -1 to disable.

compression-level: 6



# A list of HAPROXY protocol speaking proxies in front of your Geyser instance.

# Listing one turns HAPROXY protocol on, so leave this empty unless you run such a proxy.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 88 dari 151
FILE-INI          : part_088_dari_151.md
KATA-GLOBAL       : #358,618 s.d. #363,212 dari 650,101 kata
SHA256-ISI        : 93a72a0e016a
ID-KELUAR         : [BATAS-088]  --> cocokkan dengan ID-MASUK di awal part_089_dari_151.md
BERLANJUT-KE      : part_089_dari_151.md (dimulai di kata global #363,213)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... one turns HAPROXY protocol on, so leave this empty unless you run such a proxy."
AWAL-BAGIAN-BARU  : "# Built-in signaling reads HAPROXY headers from these proxies, and still accepts their connections without ..."
=============================================================== -->
