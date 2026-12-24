<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 19 dari 151
FILE-INI          : part_019_dari_151.md
KATA-GLOBAL       : #72,282 s.d. #76,413 dari 650,101 kata (4,132 kata)
SHA256-ISI        : 1bac1606b89c
ID-MASUK          : [BATAS-018]  <-- cocokkan dengan ID-KELUAR di akhir part_018_dari_151.md
TERSAMBUNG-DARI   : part_018_dari_151.md (berakhir di kata global #72,281)
AKHIR-BAGIAN-LALU : "... r_type != 2: r_id, r_type, _ = await read_pkt() if r_id == -1: return """
AWAL-BAGIAN-INI   : "await write_pkt(2, 2, command) _, _, output = await read_pkt() return re.sub(r"§[0-9a-fk-or]", "", output) finally: ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
        await write_pkt(2, 2, command)
        _, _, output = await read_pkt()
        return re.sub(r"§[0-9a-fk-or]", "", output)
    finally:
        writer.close()
        try:
            await writer.wait_closed()
        except Exception:
            pass'''

new_block = '''rcon_conn = {"reader": None, "writer": None, "target": None}
rcon_lock = asyncio.Lock()

async def send_rcon_command(host: str, port: int, password: str, command: str) -> str:
    async with rcon_lock:
        for attempt in range(2):
            try:
                if rcon_conn["writer"] is None or rcon_conn["writer"].is_closing() or rcon_conn["target"] != (host, port):
                    if rcon_conn["writer"] is not None:
                        try:
                            rcon_conn["writer"].close()
                        except Exception:
                            pass
                    reader, writer = await asyncio.wait_for(asyncio.open_connection(host, port), timeout=2.0)
                    rcon_conn["reader"] = reader
                    rcon_conn["writer"] = writer
                    rcon_conn["target"] = (host, port)

                    data = password.encode("utf-8") + b"\\x00\\x00"
                    writer.write(struct.pack("<iii", 4 + 4 + len(data), 1, 3) + data)
                    await writer.drain()
                    raw_len = await asyncio.wait_for(reader.readexactly(4), timeout=2.0)
                    (pkt_len,) = struct.unpack("<i", raw_len)
                    body = await asyncio.wait_for(reader.readexactly(pkt_len), timeout=2.0)
                    r_id, r_type = struct.unpack("<ii", body[:8])
                    if r_type != 2:
                        raw_len = await asyncio.wait_for(reader.readexactly(4), timeout=2.0)
                        (pkt_len,) = struct.unpack("<i", raw_len)
                        body = await asyncio.wait_for(reader.readexactly(pkt_len), timeout=2.0)
                        r_id, r_type = struct.unpack("<ii", body[:8])
                    if r_id == -1:
                        rcon_conn["writer"] = None
                        return ""

                reader, writer = rcon_conn["reader"], rcon_conn["writer"]
                data = command.encode("utf-8") + b"\\x00\\x00"
                writer.write(struct.pack("<iii", 4 + 4 + len(data), 2, 2) + data)
                await writer.drain()
                raw_len = await asyncio.wait_for(reader.readexactly(4), timeout=2.0)
                (pkt_len,) = struct.unpack("<i", raw_len)
                body = await asyncio.wait_for(reader.readexactly(pkt_len), timeout=2.0)
                payload = body[8:-2].decode("utf-8", errors="replace")
                return re.sub(r"§[0-9a-fk-or]", "", payload)
            except Exception:
                rcon_conn["writer"] = None
                if attempt == 1:
                    raise
        return ""'''

assert old_block in code, "Blok send_rcon_command tidak ditemukan"
with open(path, "w", encoding="utf-8") as f:
    f.write(code.replace(old_block, new_block, 1))
print("Berhasil memperbarui koneksi RCON persisten.")
EOF

cd ~/homelab/status-page && docker compose up -d --build
Verifikasi: Konsol TRPL Survival hanya mencatat satu kali Thread RCON Client /172.25.0.2 started tanpa baris shutting down berulang, sementara angka 20.00 TPS tetap tampil di [http://192.168.1.105](http://192.168.1.105) dan [http://192.168.1.105:8090](http://192.168.1.105:8090).

2. Hubungkan Proxy TRPL ke TRPL Survival & Pasang GeyserMC Bedrock
Tampak pada tab browser kamu sudah membuka halaman Download | GeyserMC. Pasang Geyser-Velocity dan Floodgate-Velocity ke Proxy TRPL lalu tautkan ke TRPL Survival:   
Screenshot 2026-12-08 182322.png

Unduh Geyser & Floodgate untuk Velocity ke folder plugins/ milik Proxy TRPL:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo mkdir -p "$PROXY_VOL/plugins"
sudo curl -fL "https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/velocity" -o "$PROXY_VOL/plugins/Geyser-Velocity.jar"
sudo curl -fL "https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/velocity" -o "$PROXY_VOL/plugins/floodgate-velocity.jar"
sudo chown -R pterodactyl:pterodactyl "$PROXY_VOL/plugins"
sudo ufw allow 19132/udp
sudo ufw allow 19132/tcp
Pastikan velocity.toml (Proxy TRPL) dan config/paper-global.yml (TRPL Survival) sudah tertaut:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo cat "$PROXY_VOL/forwarding.secret" && echo ""
Pada Proxy TRPL → Files → velocity.toml, pastikan bind = "0.0.0.0:25565", player-info-forwarding-mode = "modern", dan di [servers] tertulis survival = "172.17.0.1:25555" dengan try = ["survival"].

Pada TRPL Survival → Files → config/paper-global.yml, isi proxies.velocity.enabled: true, online-mode: true, dan secret dengan teks dari forwarding.secret di atas (serta online-mode=false di server.properties).

Restart TRPL Survival dan Proxy TRPL di panel, lalu ubah auth-type: online menjadi auth-type: floodgate pada $PROXY_VOL/plugins/Geyser-Velocity/config.yml dan Restart Proxy TRPL sekali lagi.

Verifikasi: Pemain Minecraft Java dapat masuk lewat 192.168.1.105:25565 dan pemain Minecraft Bedrock dapat masuk ke dunia yang sama lewat 192.168.1.105 port 19132.

terdapat eror seperti ini:



[11:32:30 ERROR]: Unable to authenticate player

java.util.concurrent.CompletionException: javax.net.ssl.SSLHandshakeException: Remote host terminated the handshake

at java.base/java.util.concurrent.CompletableFuture.wrapInCompletionException(CompletableFuture.java:323) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture.encodeRelay(CompletableFuture.java:412) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture.completeRelay(CompletableFuture.java:421) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture$UniCompose.tryFire(CompletableFuture.java:1173) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture.postComplete(CompletableFuture.java:531) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture.completeExceptionally(CompletableFuture.java:2221) ~[?:?]

at java.net.http/jdk.internal.net.http.common.SSLFlowDelegate.stopOnError(SSLFlowDelegate.java:1021) ~[java.net.http:?]

at java.base/java.util.concurrent.CompletableFuture.uniExceptionally(CompletableFuture.java:1011) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture$UniExceptionally.tryFire(CompletableFuture.java:995) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture.postComplete(CompletableFuture.java:531) ~[?:?]

at java.base/java.util.concurrent.CompletableFuture.completeExceptionally(CompletableFuture.java:2221) ~[?:?]

at java.net.http/jdk.internal.net.http.common.SubscriberWrapper$DownstreamPusher.run1(SubscriberWrapper.java:295) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SubscriberWrapper$DownstreamPusher.run(SubscriberWrapper.java:259) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler$LockingRestartableTask.run(SequentialScheduler.java:182) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler$CompleteRestartableTask.run(SequentialScheduler.java:149) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler$SchedulableTask.run(SequentialScheduler.java:207) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler.runOrSchedule(SequentialScheduler.java:280) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler.runOrSchedule(SequentialScheduler.java:233) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SubscriberWrapper.errorCommon(SubscriberWrapper.java:421) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SSLFlowDelegate$Reader.errorCommon(SSLFlowDelegate.java:389) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SubscriberWrapper.onError(SubscriberWrapper.java:412) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.SocketTube$InternalReadPublisher$ReadSubscription.signalCompletion(SocketTube.java:649) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.SocketTube$InternalReadPublisher$InternalReadSubscription.read(SocketTube.java:859) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.SocketTube$SocketFlowTask.run(SocketTube.java:181) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler$SchedulableTask.run(SequentialScheduler.java:207) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler.runOrSchedule(SequentialScheduler.java:280) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SequentialScheduler.runOrSchedule(SequentialScheduler.java:233) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.SocketTube$InternalReadPublisher$InternalReadSubscription.signalReadable(SocketTube.java:812) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.SocketTube$InternalReadPublisher$ReadEvent.signalEvent(SocketTube.java:1002) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.SocketTube$SocketFlowEvent.handle(SocketTube.java:253) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.HttpClientImpl$SelectorManager.handleEvent(HttpClientImpl.java:1439) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.HttpClientImpl$SelectorManager.lambda$run$3(HttpClientImpl.java:1384) ~[java.net.http:?]

at java.base/java.util.ArrayList.forEach(ArrayList.java:1604) ~[?:?]

at java.net.http/jdk.internal.net.http.HttpClientImpl$SelectorManager.run(HttpClientImpl.java:1384) ~[java.net.http:?]

Caused by: javax.net.ssl.SSLHandshakeException: Remote host terminated the handshake

at java.net.http/jdk.internal.net.http.common.SSLTube.checkForHandshake(SSLTube.java:602) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SSLTube$SSLTubeFlowDelegate.checkForHandshake(SSLTube.java:158) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.common.SSLFlowDelegate$Reader.errorCommon(SSLFlowDelegate.java:388) ~[java.net.http:?]

... 14 more

Caused by: java.net.SocketException: Connection reset

at java.base/sun.nio.ch.SocketChannelImpl.throwConnectionReset(SocketChannelImpl.java:399) ~[?:?]

at java.base/sun.nio.ch.SocketChannelImpl.implRead(SocketChannelImpl.java:431) ~[?:?]

at java.base/sun.nio.ch.SocketChannelImpl.read(SocketChannelImpl.java:489) ~[?:?]

at java.net.http/jdk.internal.net.http.SocketTube.readAvailable(SocketTube.java:1215) ~[java.net.http:?]

at java.net.http/jdk.internal.net.http.SocketTube$InternalReadPublisher$InternalReadSubscription.read(SocketTube.java:871) ~[java.net.http:?]

... 11 more

[11:32:30 INFO]: [initial connection] /192.168.1.115:49680 has disconnected: multiplayer.disconnect.authservers_down

Galat SSLHandshakeException: Remote host terminated the handshake dan multiplayer.disconnect.authservers_down terjadi karena Proxy TRPL (Velocity) gagal melakukan jabat tangan SSL/TLS dengan sessionserver.mojang.com saat memverifikasi akun pemain. Hal ini biasanya disebabkan oleh pemblokiran SNI/TLS pada ISP Wi-Fi kost (seperti DPI/filter jaringan), jam sistem Ubuntu yang tidak sinkron, atau pemain yang masuk menggunakan akun non-premium saat online-mode = true.

Sesuaikan penyelesaian di bawah ini dengan tipe akun pemain yang masuk (akun resmi Microsoft/Mojang atau akun non-premium/offline):

Opsi A — Jika Pemain Menggunakan Akun Resmi Microsoft/Mojang (Perbaiki Koneksi SSL Mojang)
Uji Koneksi HTTPS ke Server Autentikasi Mojang dari Host & Container
Jalankan perintah berikut di terminal Ubuntu Server untuk memastikan apakah ISP Wi-Fi kost memblokir koneksi ke Mojang atau jam sistem tidak sinkron:

Bash
timedatectl status
curl -I --tlsv1.2 https://sessionserver.mojang.com
sudo docker exec f32b74ed-cbe2-49fc-8e19-d5f192bb846e curl -I https://sessionserver.mojang.com 2>/dev/null || echo "Test di dalam container"
Jika jam sistem salah: Aktifkan sinkronisasi waktu otomatis dengan sudo timedatectl set-ntp true.

Jika curl gagal (Connection reset): ISP Wi-Fi kost memblokir atau mereset trafik HTTPS ke sessionserver.mojang.com. Ubah DNS server ke Cloudflare/Google (1.1.1.1 / 8.8.8.8) pada Netplan (/etc/netplan/99-wifi.yaml) dengan menambahkan nameservers: { addresses: [1.1.1.1, 8.8.8.8] } di bawah wlp3s0, lalu jalankan sudo netplan apply.

Verifikasi: Perintah curl -I [https://sessionserver.mojang.com](https://sessionserver.mojang.com) mengembalikan status HTTP/2 200 atau HTTP/2 404 tanpa pesan Connection reset.

Paksa JVM Velocity Menggunakan TLS 1.2
Jika curl di host berhasil tetapi Java di dalam container Pterodactyl masih memutus handshake, buka [http://192.168.1.105:8080](http://192.168.1.105:8080) → Servers → Proxy TRPL → tab Startup, lalu tambahkan argumen -Djdk.tls.client.protocols=TLSv1.2 pada Startup Command sebelum -jar, kemudian Restart Proxy TRPL.

Verifikasi: Pemain dengan akun resmi masuk ke 192.168.1.105:25565 tanpa galat SSLHandshakeException di konsol.

Opsi B — Jika Pemain Menggunakan Akun Non-Premium / Offline (atau ISP Kost Memblokir Mojang)
Jika kamu dan teman bermain menggunakan akun non-premium (atau jaringan Wi-Fi kost tetap memblokir akses ke server Mojang), matikan verifikasi Mojang di Proxy TRPL dan aktifkan fitur login lokal seperti AuthMeVelocity atau nLogin:

Ubah online-mode di velocity.toml Menjadi false
Jalankan perintah berikut di terminal Ubuntu Server untuk mengubah pengaturan Proxy TRPL:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo sed -i 's/^online-mode = true/online-mode = false/' "$PROXY_VOL/velocity.toml"
sudo grep '^online-mode' "$PROXY_VOL/velocity.toml"
(Biarkan player-info-forwarding-mode = "modern" tetap aktif agar data UUID dan skin dari Geyser/Floodgate tetap diteruskan ke TRPL Survival).

Verifikasi: Terminal mencetak online-mode = false.

Restart Proxy TRPL & Uji Masuk Server
Buka [http://192.168.1.105:8080](http://192.168.1.105:8080) → pilih Proxy TRPL → klik Restart.

Verifikasi: Masuk ke 192.168.1.105:25565 dari klien Minecraft; karakter langsung terhubung ke dunia TRPL Survival tanpa memanggil sessionserver.mojang.com.

(Catatan keamanan: Jika online-mode = false diaktifkan dan server dibuka ke internet publik nanti, pasang plugin autentikasi /register dan /login seperti AuthMeReloaded di TRPL Survival beserta AuthMeVelocity di Proxy TRPL agar akun pemain tidak bisa dimasuki orang lain).

PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"

sudo sed -i 's/^online-mode = true/online-mode = false/' "$PROXY_VOL/velocity.toml"

sudo grep '^online-mode' "$PROXY_VOL/velocity.toml"

Perintah yang kamu kirimkan mengubah konfigurasi online-mode di velocity.toml milik Proxy TRPL (f32b74ed-cbe2-49fc-8e19-d5f192bb846e) menjadi false dan memverifikasi hasilnya agar pemain non-premium maupun jaringan yang memblokir sessionserver.mojang.com tetap dapat masuk.

Jalankan Perintah & Restart Proxy TRPL agar Perubahan Aktif:
Setelah mengeksekusi tiga baris perintah tersebut di terminal Ubuntu Server dan memastikan baris terakhir mencetak online-mode = false, restart container Proxy TRPL agar perubahan langsung dimuat:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo sed -i 's/^online-mode = true/online-mode = false/' "$PROXY_VOL/velocity.toml"
sudo grep '^online-mode' "$PROXY_VOL/velocity.toml"
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Terminal mencetak online-mode = false, dan tab Console pada Proxy TRPL ([http://192.168.1.105:8080](http://192.168.1.105:8080)) menampilkan status server kembali menyala dengan Listening on /0.0.0.0:25565.

Uji Masuk dari Klien Minecraft (Java & Bedrock):

Minecraft Java: Sambungkan ke alamat 192.168.1.105:25565.

Minecraft Bedrock: Sambungkan ke Server Address 192.168.1.105 dengan Port 19132.
Verifikasi: Karakter langsung terhubung ke dunia TRPL Survival tanpa galat authservers_down, dan jumlah pemain aktif bertambah di kartu TRPL Survival pada [http://192.168.1.105](http://192.168.1.105) maupun [http://192.168.1.105:8090](http://192.168.1.105:8090).

(Catatan: Jika baris online-mode pada velocity.toml sebelumnya memiliki spasi di awal baris sehingga grep tidak mengeluarkan output apa pun, jalankan sudo sed -i 's/online-mode = true/online-mode = false/' "$PROXY_VOL/velocity.toml" lalu restart ulang Proxy TRPL).

Pesan [PaperVersionFetcher] Error parsing json from Paper's downloads API (SocketTimeoutException: Read timed out) bukanlah kerusakan server—itu hanya proses pengecekan pembaruan otomatis PaperMC ke api.papermc.io di latar belakang yang kehabisan waktu tunggu (timeout) setelah server selesai menyala (Done (21.181s)!). Server TRPL Survival tetap berjalan normal dan spam log RCON di konsol juga sudah berhasil hilang sepenuhnya.   
image_37ab3a.jpg

Pastikan Konsol TRPL Survival Merespons Normal
Ketik perintah tps pada kolom Type a command... di bagian bawah konsol pada halaman tersebut lalu tekan Enter.   
image_37ab3a.jpg

Verifikasi: Konsol langsung membalas baris TPS from last 1m, 5m, 15m: 20.0, 20.0, 20.0 tanpa jeda dan tanpa galat baru.

(Opsional) Percepat Resolusi DNS Container Docker di Jaringan Wi-Fi Kost
Jika koneksi keluar dari container ke API eksternal (seperti api.papermc.io atau pembaruan plugin) sering melambat di Wi-Fi kost, arahkan DNS bawaan Docker ke Cloudflare dan Google DNS melalui terminal Ubuntu Server:

Bash
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
  "dns": ["1.1.1.1", "8.8.8.8"]
}
EOF
sudo systemctl restart docker
(Langkah ini opsional; jika dibiarkan tanpa perubahan pun, PaperVersionFetcher tidak memengaruhi performa dunia maupun pemain).

Verifikasi: Setelah Docker selesai menyala ulang, jalankan docker ps dan pastikan seluruh container kembali berstatus Up.

Uji Masuk ke Dunia TRPL Survival Melalui Proxy TRPL
Buka klien Minecraft Java dan sambungkan ke 192.168.1.105:25565, atau Minecraft Bedrock ke alamat 192.168.1.105 dengan port 19132.

Verifikasi: Karakter langsung masuk ke dunia TRPL Survival, pesan bergabung muncul di konsol, dan jumlah pemain online terbaca pada dashboard [http://192.168.1.105](http://192.168.1.105) serta [http://192.168.1.105:8090](http://192.168.1.105:8090).

tidak ada respon, di minecraftnya sendiri joining world tapi di kedua console tidak ada output sama sekali

Klien Minecraft yang tertahan di layar "Joining world..." tanpa memunculkan log apa pun di kedua konsol terjadi karena koneksi dari Proxy TRPL menuju TRPL Survival mengalami silent timeout—alamat backend di velocity.toml masih mengarah ke IP kampus lama (10.80.0.75:25555) atau paket internal dari container Docker menuju port 25555 diblokir secara diam-diam oleh firewall UFW.

Periksa Konfigurasi velocity.toml, Status Proxy TRPL, dan Aturan Firewall UFW
Jalankan perintah berikut di terminal Ubuntu Server untuk mengecek isi velocity.toml, kunci forwarding.secret, serta status firewall saat ini:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

sudo grep -E 'bind|online-mode|player-info-forwarding-mode|survival|try' "$PROXY_VOL/velocity.toml"
echo "Secret Proxy: $(sudo cat "$PROXY_VOL/forwarding.secret")"
sudo grep -A 4 'velocity:' "$PAPER_VOL/config/paper-global.yml"
sudo ufw status numbered
Verifikasi: Terminal menampilkan baris konfigurasi velocity.toml (periksa apakah survival masih berisi 10.80.0.75:25555 atau 127.0.0.1:25555) dan daftar port yang diizinkan di UFW.

Arahkan Backend Proxy TRPL ke Bridge Docker (172.17.0.1:25555) & Buka Jalur Internal UFW
Ubah tujuan server survival di velocity.toml ke IP jembatan host Docker (172.17.0.1:25555), pastikan online-mode = false dan player-info-forwarding-mode = "modern", lalu izinkan trafik antar-container Docker serta port masuk 25565 dan 19132 di UFW:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"

sudo sed -i 's/online-mode = true/online-mode = false/' "$PROXY_VOL/velocity.toml"
sudo sed -i 's/player-info-forwarding-mode = ".*"/player-info-forwarding-mode = "modern"/' "$PROXY_VOL/velocity.toml"
sudo sed -i 's|survival = ".*"|survival = "172.17.0.1:25555"|' "$PROXY_VOL/velocity.toml"

sudo ufw allow in on docker0 to any port 25555 proto tcp
sudo ufw allow in on pterodactyl0 to any port 25555 proto tcp 2>/dev/null || true
sudo ufw allow from 172.16.0.0/12 to any port 25555 proto tcp
sudo ufw allow 25565/tcp
sudo ufw allow 25565/udp
sudo ufw allow 19132/tcp
sudo ufw allow 19132/udp
Pastikan juga pada $PAPER_VOL/config/paper-global.yml bagian proxies.velocity sudah memiliki enabled: true, online-mode: true, dan secret yang sama persis dengan output Secret Proxy pada Langkah 1 (serta online-mode=false pada $PAPER_VOL/server.properties).
Verifikasi: Jalankan sudo grep -E 'online-mode|survival' "$PROXY_VOL/velocity.toml" dan pastikan tampil online-mode = false serta survival = "172.17.0.1:25555".

Restart Proxy TRPL dan Muat Ulang Halaman Konsol di Browser
Jalankan ulang container Proxy TRPL agar membaca velocity.toml yang baru, lalu tekan F5 pada tab browser Pterodactyl Panel agar koneksi WebSocket konsol menyambung ulang ke IP 192.168.1.105:

Bash
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
sudo docker logs --tail 20 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Log menampilkan Listening on /0.0.0.0:25565 tanpa pesan galat merah.

Sambungkan Klien Minecraft ke Alamat IP Wi-Fi Kost (192.168.1.105)
Periksa kembali daftar server di klien Minecraft (pastikan tidak memakai entri lama 10.80.0.75 atau port langsung 25555):

Minecraft Java: Gunakan alamat 192.168.1.105:25565.

Minecraft Bedrock: Gunakan Server Address 192.168.1.105 dan Port 19132.
Verifikasi: Konsol Proxy TRPL langsung mencatat [connected player] ... has connected, konsol TRPL Survival menampilkan UUID of player ... dan joined the game, dan karakter masuk ke dalam dunia.

[13:04:19 ERROR]: [connected player] Evknzz (/192.168.1.115:51167): disconnected while connecting to survival: This server requires you to connect with Velocity.

[13:04:19 INFO]: [connected player] Evknzz (/192.168.1.115:51167) has disconnected: Unable to connect to survival: This server requires you to connect with Velocity.

[13:04:28 INFO]: [connected player] Evknzz (/192.168.1.115:60837) has connected

[13:04:28 INFO]: [server connection] Evknzz -> survival has connected

[13:04:28 INFO]: [server connection] Evknzz -> survival has disconnected

[13:04:28 ERROR]: [connected player] Evknzz (/192.168.1.115:60837): disconnected while connecting to survival: This server requires you to connect with Velocity.

[13:04:28 INFO]: [connected player] Evknzz (/192.168.1.115:60837) has disconnected: Unable to connect to survival: This server requires you to connect with Velocity.

[13:04:35 INFO]: [connected player] Evknzz (/192.168.1.115:60838) has connected

[13:04:35 INFO]: [server connection] Evknzz -> survival has connected

[13:04:35 INFO]: [server connection] Evknzz -> survival has disconnected

[13:04:35 ERROR]: [connected player] Evknzz (/192.168.1.115:60838): disconnected while connecting to survival: This server requires you to connect with Velocity.

[13:04:35 INFO]: [connected player] Evknzz (/192.168.1.115:60838) has disconnected: Unable to connect to survival: This server requires you to connect with Velocity.





padahal saya sudah join lewat server velocity

Pesan This server requires you to connect with Velocity muncul meskipun kamu sudah masuk melalui Proxy TRPL karena pengaturan player-info-forwarding-mode di velocity.toml belum aktif sebagai "modern" (masih "none" atau "legacy"), atau nilai forwarding.secret pada Proxy TRPL belum cocok dengan config/paper-global.yml di TRPL Survival sehingga PaperMC menolak paket autentikasi dari Velocity.

Sinkronkan modern Forwarding & forwarding.secret Antar-Server
Jalankan blok perintah berikut di terminal Ubuntu Server untuk memastikan Proxy TRPL menggunakan mode "modern" dan menyalin kunci forwarding.secret secara persis ke TRPL Survival:

Bash
sudo python3 - <<'EOF'
import os, re, secrets

proxy_vol = "/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
paper_vol = "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

# 1. Baca atau buat forwarding.secret di Proxy TRPL
secret_path = os.path.join(proxy_vol, "forwarding.secret")
if os.path.exists(secret_path):
    with open(secret_path, "r", encoding="utf-8") as f:
        secret = f.read().strip()
else:
    secret = ""

if not secret:
    secret = secrets.token_urlsafe(12)
    with open(secret_path, "w", encoding="utf-8") as f:
        f.write(secret + "\n")

# 2. Perbarui velocity.toml (modern forwarding & backend IP)
vel_path = os.path.join(proxy_vol, "velocity.toml")
with open(vel_path, "r", encoding="utf-8") as f:
    vel = f.read()

vel = re.sub(r'(?m)^\s*online-mode\s*=.*', 'online-mode = false', vel)
vel = re.sub(r'(?m)^\s*player-info-forwarding-mode\s*=.*', 'player-info-forwarding-mode = "modern"', vel)
vel = re.sub(r'(?m)^\s*survival\s*=.*', 'survival = "172.17.0.1:25555"', vel)

with open(vel_path, "w", encoding="utf-8") as f:
    f.write(vel)

# 3. Perbarui config/paper-global.yml di TRPL Survival
paper_global_path = os.path.join(paper_vol, "config", "paper-global.yml")
with open(paper_global_path, "r", encoding="utf-8") as f:
    pg = f.read()

pg_new, count = re.subn(
    r'(?ms)(^\s*velocity:\s*\n)(?:\s+.*\n)*?(?=\S|\Z)',
    f'\\1    enabled: true\n    online-mode: false\n    secret: "{secret}"\n',
    pg,
    count=1
)
assert count == 1, "Blok proxies.velocity tidak ditemukan di paper-global.yml"

with open(paper_global_path, "w", encoding="utf-8") as f:
    f.write(pg_new)

# 4. Pastikan bungeecord: false di spigot.yml & online-mode=false di server.properties
spigot_path = os.path.join(paper_vol, "spigot.yml")
if os.path.exists(spigot_path):
    with open(spigot_path, "r", encoding="utf-8") as f:
        sp = f.read()
    sp = re.sub(r'(?m)^(\s*bungeecord:\s*).*', r'\1false', sp)
    with open(spigot_path, "w", encoding="utf-8") as f:
        f.write(sp)

props_path = os.path.join(paper_vol, "server.properties")
with open(props_path, "r", encoding="utf-8") as f:
    pr = f.read()
pr = re.sub(r'(?m)^online-mode=.*', 'online-mode=false', pr)
with open(props_path, "w", encoding="utf-8") as f:
    f.write(pr)

print("Forwarding secret tersinkron:", secret)
EOF

sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
Verifikasi: Terminal mencetak Forwarding secret tersinkron: <kode_kunci> tanpa pesan galat.

Periksa Hasil Pengaturan di Kedua Berkas Konfigurasi
Pastikan nilai player-info-forwarding-mode di velocity.toml dan bagian velocity: di paper-global.yml sudah identik:

Bash
sudo grep -E 'online-mode|player-info-forwarding-mode|survival' /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/velocity.toml
sudo grep -A 3 'velocity:' /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/config/paper-global.yml
Verifikasi: Output menampilkan player-info-forwarding-mode = "modern" pada velocity.toml serta enabled: true dan secret yang sama persis pada paper-global.yml.

Restart TRPL Survival dan Proxy TRPL
Muat ulang kedua container agar membaca konfigurasi modern forwarding yang baru:

Bash
sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9
sleep 5
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Tunggu sekitar 20–25 detik hingga tab Console pada TRPL Survival menampilkan Done (...)! For help, type "help" dan Proxy TRPL menampilkan Listening on /0.0.0.0:25565.

Uji Masuk Kembali ke 192.168.1.105:25565
Sambungkan klien Minecraft Java ke alamat 192.168.1.105:25565.
Verifikasi: Konsol Proxy TRPL mencatat [server connection] Evknzz -> survival has connected tanpa pesan disconnect, konsol TRPL Survival menampilkan Evknzz joined the game, dan karakter langsung masuk ke dunia Survival.

semuanya sudah berjalan lanca

Seluruh fondasi homelab dan jaringan Minecraft—mulai dari sinkronisasi IP otomatis antar-Wi-Fi, telemetri RCON TPS/MSPT di gateway, hingga modern forwarding dari Proxy TRPL ke TRPL Survival—sudah terhubung dengan stabil.

Jika nanti ingin melanjutkannya ke tahap operasional harian dan akses bersama teman dari luar jaringan kost, tiga penyempurnaan berikut siap dikerjakan kapan saja:

Operasional 24 Jam (Anti-Sleep): Mengatur HandleLidSwitch=ignore pada /etc/systemd/logind.conf agar server tetap menyala normal meskipun layar laptop ditutup.

Akses Publik Luar Kost: Menautkan Proxy TRPL (25565 Java & 19132 Bedrock) ke tunnel seperti playit.gg agar teman dari luar Wi-Fi kost bisa bergabung tanpa port-forwarding router.

Proteksi Akun (online-mode = false): Memasang AuthMeVelocity dan AuthMeReloaded sebelum server dibuka ke publik sehingga setiap pemain wajib memakai /register dan /login.

Beri tahu saja bagian mana yang ingin disiapkan berikutnya saat kamu siap.

saya ingin akses publik semua fitur yang telah kami buat, caranya bagaimana?

Karena laptop server berada di jaringan Wi-Fi kost/kampus tanpa akses port-forwarding router, seluruh layanan harus dipublikasikan menggunakan kombinasi dua jalur tunnel: Playit.gg untuk lalu lintas game mentah (TCP 25565 Minecraft Java dan UDP 19132 Minecraft Bedrock) serta Cloudflare Tunnel (cloudflared) untuk seluruh layanan web HTTPS (Homelab Gateway, Nextcloud, Status Monitor, dan Pterodactyl Panel).

1. Amankan Server Sebelum Dibuka ke Publik (AuthMe & UFW)
Karena Proxy TRPL memakai online-mode = false, siapa pun di internet yang mengetahui alamat publik server bisa masuk memakai username admin (Evknzz) jika tidak ada sistem kata sandi saat masuk.

Pasang Plugin Login (AuthMeReloaded & AuthMeVelocity):

Unduh AuthMeReloaded (versi terbaru untuk PaperMC) ke folder /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/ milik TRPL Survival.

Unduh AuthMeVelocity (versi 4.3.0+ untuk Velocity) dari Modrinth ke folder /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins/ milik Proxy TRPL.

Perbaiki kepemilikan file lalu Restart kedua server:

Bash
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e/plugins
sudo docker restart 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Saat masuk ke server Minecraft, muncul perintah /register <password> <password> di layar dan pemain tidak bisa bergerak atau mengetik perintah sebelum login.

Kunci Port Internal di Firewall UFW:
Pastikan port backend 25555 (PaperMC) dan 25575 (RCON) hanya bisa diakses dari jaringan internal Docker (172.16.0.0/12), bukan dari luar:

Bash
sudo ufw deny 25555/tcp
sudo ufw deny 25575/tcp
sudo ufw allow from 172.16.0.0/12 to any port 25555 proto tcp
sudo ufw allow from 172.16.0.0/12 to any port 25575 proto tcp
Verifikasi: Jalankan sudo ufw status dan pastikan aturan DENY untuk 25555 dan 25575 berada di bawah aturan ALLOW dari 172.16.0.0/12.

2. Publikasikan Minecraft Java (25565) & Bedrock (19132) via Playit.gg
Instal Agen Playit.gg di Ubuntu Server:
Jalankan skrip instalasi resmi repositori Playit di terminal laptop server:

Bash
curl -fsSL https://packages.playit.gg/install.sh | bash
Verifikasi: Perintah which playit menampilkan /usr/bin/playit tanpa galat.

Tautkan Agen ke Akun Playit & Jalankan sebagai Layanan 24 Jam:
Jalankan pengaturan awal untuk mendapatkan tautan klaim akun di terminal, lalu aktifkan layanan systemd agar otomatis menyala saat laptop boot:

Bash
playit setup
Buka URL klaim yang muncul di terminal pada browser, masuk ke akun Playit.gg milikmu, lalu tekan Ctrl + C di terminal setelah agen terhubung dan jalankan di latar belakang:

Bash
sudo systemctl enable --now playit
Verifikasi: Jalankan sudo systemctl is-active playit dan pastikan outputnya active.

Buat Dua Tunnel di Dashboard Web Playit.gg:
Di halaman dashboard [https://playit.gg](https://playit.gg), klik Add Tunnel sebanyak dua kali dengan pengaturan berikut:

Tunnel 1 (Minecraft Java): Pilih tipe Minecraft Java (TCP) → atur Local Address ke 127.0.0.1 dan Local Port ke 25565. Salin alamat publik yang diberikan (contoh: nama-kamu.gl.joinmc.link).

Tunnel 2 (Minecraft Bedrock): Pilih tipe Minecraft Bedrock (UDP) → atur Local Address ke 127.0.0.1 dan Local Port ke 19132. Salin alamat domain serta nomor port publik yang diberikan (contoh: nama-kamu.gl.at.ply.gg port xxxxx).

Verifikasi: Teman yang memakai jaringan internet berbeda (paket data seluler atau Wi-Fi rumah lain) dapat masuk ke TRPL Survival menggunakan alamat publik Java maupun Bedrock tersebut.

3. Publikasikan Semua Layanan Web via Cloudflare Tunnel
Agar Homelab Gateway, Nextcloud, Status Monitor, dan Pterodactyl Panel bisa dibuka melalui HTTPS dari mana saja tanpa terkena pemblokiran router kost:

Siapkan Subdomain di Cloudflare Zero Trust (Rekomendasi Permanen):
Jika kamu memiliki domain yang terhubung ke Cloudflare, buka [https://one.dash.cloudflare.com](https://one.dash.cloudflare.com) → Networks → Tunnels → Create a tunnel → Cloudflared, beri nama trpl-homelab, lalu jalankan perintah instalasi connector Docker yang ditampilkan di halaman tersebut pada terminal server. Tambahkan empat Public Hostnames berikut pada tunnel tersebut:

portal.domainkamu.com → Service: HTTP → 172.17.0.1:80 (Homelab Gateway)

panel.domainkamu.com → Service: HTTP → 172.17.0.1:8080 (Pterodactyl Panel)

cloud.domainkamu.com → Service: HTTP → 172.17.0.1:8081 (Nextcloud Storage)

status.domainkamu.com → Service: HTTP → 172.17.0.1:8090 (Realtime Status Monitor)

(Jika belum memakai domain sendiri, kamu tetap bisa memakai container quick-tunnel dan cloudflared-status yang sudah berjalan dengan mengecek URL sementara *.trycloudflare.com melalui docker logs quick-tunnel dan docker logs cloudflared-status).

Verifikasi: Status tunnel di dashboard Cloudflare Zero Trust berwarna hijau (Healthy).

Teruskan /api/status Melalui Port 80 agar Telemetri Gateway Berjalan di HTTPS:
Saat portal gateway dibuka melalui HTTPS publik, browser akan memblokir permintaan langsung ke http://...:8090/api/status. Arahkan jalur /api/status melalui Nginx Proxy Manager (172.17.0.1:8090) dengan mengedit bagian Custom HTML di [http://192.168.1.105:81/settings](http://192.168.1.105:81/settings) (tab Default Site):

Ganti baris const res = await fetch(\http://${currentHost}:8090/api/status`);menjadiconst res = await fetch("/api/status");`.

Tambahkan blok location /api/status pada konfigurasi Nginx default site atau tambahkan Custom Location /api/status → [http://172.17.0.1:8090/api/status](http://172.17.0.1:8090/api/status) pada Proxy Host portal.domainkamu.com di Nginx Proxy Manager.

Verifikasi: Buka alamat publik Gateway ([https://portal.domainkamu.com](https://portal.domainkamu.com)), dan pastikan kartu Proxy TRPL serta TRPL Survival langsung memuat angka TPS, CPU, RAM, dan Network secara langsung.

Daftarkan Domain Publik ke trusted_domains Nextcloud & APP_URL Pterodactyl:
Agar Nextcloud dan Pterodactyl tidak menolak akses dari domain publik baru:

Bash
sudo docker exec -u www-data nc-app php occ config:system:set trusted_domains 3 --value="cloud.domainkamu.com"
(Ganti cloud.domainkamu.com dengan domain atau alamat trycloudflare.com milik Nextcloud).
Untuk Pterodactyl, perbarui APP_URL=[https://panel.domainkamu.com](https://panel.domainkamu.com) pada berkas docker-compose.yml milik ptero-panel lalu jalankan docker compose up -d.
Verifikasi: Login ke Nextcloud dan Pterodactyl Panel melalui URL publik HTTPS berjalan lancar tanpa galat Access through untrusted domain atau CSRF token mismatch.

4. Pastikan Laptop Server Tetap Menyala 24 Jam Saat Layar Ditutup
Agar layanan publik di atas tidak terputus ketika layar laptop ditutup di kamar kost:

Bash
sudo sed -i 's/^#HandleLidSwitch=.*/HandleLidSwitch=ignore/' /etc/systemd/logind.conf
sudo sed -i 's/^#HandleLidSwitchExternalPower=.*/HandleLidSwitchExternalPower=ignore/' /etc/systemd/logind.conf
sudo systemctl restart systemd-logind
Verifikasi: Tutup layar laptop server selama 1 menit, lalu akses alamat publik Gateway dan server Minecraft dari HP menggunakan paket data seluler; seluruh layanan tetap merespons tanpa terputus.

jaringan internal Docker (172.16.0.0/12), ip nya apakah menyesuaikan ip router atau memang seperti itu?

Memang seperti itu secara bawaan—jaringan internal Docker dibuat secara mandiri oleh daemon Docker di dalam Ubuntu Server dan tidak menyesuaikan atau bergantung pada IP router Wi-Fi.

Cara kerja pemisahan antara jaringan internal Docker dan jaringan Wi-Fi router berjalan sebagai berikut:

Rentang IP Bawaan Docker (172.16.0.0/12): Docker secara otomatis memakai blok alamat privat RFC 1918 dari 172.17.0.0/16 hingga 172.31.0.0/16 (yang seluruhnya tercakup di dalam 172.16.0.0/12). Jembatan jaringan utama (docker0) selalu memegang alamat gateway 172.17.0.1, sedangkan setiap jaringan tambahan seperti pterodactyl_nw atau status-page mendapat subnet terpisah (misalnya 172.18.0.0/16 atau 172.25.0.0/16).

Tetap Konsisten Saat Pindah Wi-Fi: Baik laptop server tersambung ke Wi-Fi kost (192.168.1.105), Wi-Fi kampus (10.80.0.75), maupun tanpa koneksi internet sama sekali, IP internal Docker (172.17.0.1 beserta subnet container di dalamnya) tetap sama dan tidak berubah. Docker hanya memeriksa tabel routing host saat pertama kali membuat jaringan baru agar tidak memilih subnet yang bentrok dengan jaringan fisik yang sedang aktif.

Peran IP Router (wlp3s0): Alamat IP dari router Wi-Fi hanya bertugas di sisi luar (interface wlp3s0) sebagai pintu masuk bagi perangkat lain (laptop utama, HP, atau klien Minecraft). Begitu paket tiba di 192.168.1.105:25565, sistem NAT Docker otomatis menerjemahkan dan meneruskannya ke IP internal container di rentang 172.x.x.x.

Karena sifatnya yang tetap di segala jaringan inilah alamat 172.17.0.1 pada velocity.toml (172.17.0.1:25555), aturan UFW (172.16.0.0/12), dan Forward IP di Nginx Proxy Manager aman dipakai permanen tanpa perlu diubah setiap kali kamu berpindah antara kost dan kampus. Kamu bisa melihat langsung subnet internal yang aktif di servermu dengan perintah ip -4 addr show | grep 172..

saya tidak ingin memakai playit, apakah ada cara lain? karena jika menggunakan playit, tidak bisa bebas memilih region. aku ingin koneksi jika bisa dari laptopku atau dari singapura

Tanpa memakai Playit.gg, ada dua arsitektur pengganti yang bebas dari pembatasan region acak dan tetap bekerja di Wi-Fi kost maupun kampus tanpa port-forwarding router: Tailscale (koneksi peer-to-peer langsung ke laptop server) atau VPS Region Singapura + FRP (alamat publik permanen di Singapura tanpa mewajibkan teman menginstal aplikasi tambahan).

Opsi Jaringan	Jalur Lalu Lintas	Syarat di Perangkat Teman	Biaya & Kuota
Opsi 1: Tailscale (Direct Laptop)	Langsung ke laptop server (NAT hole-punching); jika router kost terlalu ketat, otomatis lewat relay terdekat di Singapura (sin)	Instal aplikasi Tailscale (Windows/Android/iOS) & terima tautan node share	Gratis selamanya (hingga 6 pengguna & perangkat tidak terbatas)
Opsi 2: VPS Singapura + FRP	Teman → IP Publik Singapura (15–30 ms) → Tunnel terenkripsi → Laptop server	Tidak perlu instal aplikasi apa pun (langsung masuk pakai IP/domain publik)	Gratis (Oracle Cloud Free Tier SG) atau VPS SG murah (~Rp 30–50 rb/bln)
Opsi 1 — Koneksi Langsung ke Laptop Server via Tailscale (Paling Cepat & Tanpa Sewa VPS)
Tailscale membuat jaringan virtual privat dengan alamat IP tetap (100.x.y.z) yang tidak pernah berubah meskipun laptop berpindah antara Wi-Fi kost dan kampus, serta membuka akses langsung ke Minecraft Java (25565), Bedrock (19132), maupun seluruh dasbor web (80, 8080, 8081, 8090).

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 19 dari 151
FILE-INI          : part_019_dari_151.md
KATA-GLOBAL       : #72,282 s.d. #76,413 dari 650,101 kata
SHA256-ISI        : 1bac1606b89c
ID-KELUAR         : [BATAS-019]  --> cocokkan dengan ID-MASUK di awal part_020_dari_151.md
BERLANJUT-KE      : part_020_dari_151.md (dimulai di kata global #76,414)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... langsung ke Minecraft Java (25565), Bedrock (19132), maupun seluruh dasbor web (80, 8080, 8081, 8090)."
AWAL-BAGIAN-BARU  : "Instal & Aktifkan Tailscale di Laptop Ubuntu Server Jalankan perintah berikut di terminal laptop server ..."
=============================================================== -->
