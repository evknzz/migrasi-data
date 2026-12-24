<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 79 dari 151
FILE-INI          : part_079_dari_151.md
KATA-GLOBAL       : #317,421 s.d. #321,996 dari 650,101 kata (4,576 kata)
SHA256-ISI        : fed54bb25f03
ID-MASUK          : [BATAS-078]  <-- cocokkan dengan ID-KELUAR di akhir part_078_dari_151.md
TERSAMBUNG-DARI   : part_078_dari_151.md (berakhir di kata global #317,420)
AKHIR-BAGIAN-LALU : "... executor. [11:28:05] [Server thread/INFO]: [AuraSkills] Loaded 53 loot entries in 4 pools and 2 tables"
AWAL-BAGIAN-INI   : "[11:28:06] [Server thread/WARN]: [ViaVersion] There is a newer plugin version available: 5.13.2, you're on: 5.12.3 ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
[11:28:06] [Server thread/WARN]: [ViaVersion] There is a newer plugin version available: 5.13.2, you're on: 5.12.3

[15:14:12] [Server thread/INFO]: [HorriblePlayerLoginEventHack] You have plugins listening to the PlayerLoginEvent, this will cause re-configuration APIs to be unavailable: [LuckPerms, DeluxeMenus, ProtocolLib]

io.netty.channel.StacklessClosedChannelException

evankece325@evknz:~$

Dari log tersebut, beberapa penyebab sudah langsung tersingkir:

login-ratelimit = 0 di velocity.toml, sehingga pembatasan ping/login bawaan Velocity tidak aktif.

TAB v6.2.1 adalah versi yang benar-benar dimuat Paper (TAB v5.0.7.jar tidak ikut dijalankan, meski sebaiknya tetap dirapikan).

Error ToolStats v4.7.1 (IndexOutOfBoundsException) dan DiscordSRV (bot token belum diisi) tidak memengaruhi respons MOTD.

Di sisi lain, ada tiga petunjuk utama yang masih harus dipastikan: isi konfigurasi di bawah baris 118: [ping-passthrough] belum ikut tercetak, Velocity terhubung ke Paper lewat gateway Docker (172.17.0.1:25555) dan sempat mencatat read timed out dari /172.25.0.1, serta Paper berjalan di 26.3 (protokol 777) dengan ViaVersion hanya terpasang di Paper (bukan di Velocity).

Jalankan langkah berikut untuk mengisolasi apakah MOTD gagal di dalam Velocity/Paper atau di jalur jaringan luar:

1. Lihat Isi [ping-passthrough], Versi Velocity, Ikon MiniMOTD, dan Tunnel
Perintah baca-saja ini mengambil bagian yang belum tampil dari velocity.toml sekaligus mengecek apakah ada proses tunnel Minecraft yang berjalan:

Bash
sudo bash -c '
echo "=== ISI [ping-passthrough] ==="
nl -ba /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml | sed -n "115,135p"
echo "=== VERSI VELOCITY ==="
head -n 15 /var/lib/pterodactyl/volumes/f32b74ed*/logs/latest.log
echo "=== ICONS MINIMOTD ==="
ls -lh /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/MiniMOTD/icons 2>/dev/null || echo "tidak ada folder icons"
echo "=== PORT & TUNNEL ==="
ss -tlnp | grep -E "25565|25555"
ps aux | grep -i -E "playit|frp|ngrok|bore|rathole|tcpshield" | grep -v grep || echo "tidak ada proses tunnel terdeteksi"
'
Verifikasi: Terminal menampilkan keempat blok output, terutama nilai di bawah [ping-passthrough] dan daftar proses tunnel (jika ada).

2. Uji Ping MOTD Langsung (Velocity, Paper, dan Gateway Docker)
Skrip ini mengirim paket Status Ping protokol 777 (MC 26.3) langsung ke tiga titik jalur server tanpa melewati domain atau internet:

Bash
python3 - <<'PY'
import json, socket, struct

def vi(n):
    out = bytearray()
    while True:
        b = n & 0x7F
        n >>= 7
        out.append(b | (0x80 if n else 0))
        if not n:
            return bytes(out)

def rx(s, n):
    buf = b""
    while len(buf) < n:
        c = s.recv(n - len(buf))
        if not c:
            raise EOFError(f"koneksi ditutup pada {len(buf)}/{n} byte")
        buf += c
    return buf

def rvi(s):
    val = 0
    for i in range(5):
        b = rx(s, 1)[0]
        val |= (b & 0x7F) << (7 * i)
        if not (b & 0x80):
            return val
    raise ValueError("varint terlalu panjang")

targets = [
    ("127.0.0.1", 25565, "Velocity lokal"),
    ("127.0.0.1", 25555, "Paper lokal"),
    ("172.17.0.1", 25555, "Paper via Docker gateway"),
]

for host, port, label in targets:
    print(f"=== {label} ({host}:{port}) ===")
    try:
        with socket.create_connection((host, port), timeout=5) as s:
            s.settimeout(5)
            hb = host.encode()
            hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"
            s.sendall(vi(len(hs)) + hs + b"\x01\x00")
            plen = rvi(s)
            pid = rvi(s)
            slen = rvi(s)
            raw = rx(s, slen).decode("utf-8", "replace")
            try:
                data = json.loads(raw)
                fav = data.pop("favicon", None)
                print(f"OK | packet_len={plen} pid={pid} json_len={slen} favicon_len={len(fav) if fav else 0}")
                print(json.dumps(data, ensure_ascii=False))
            except json.JSONDecodeError:
                print("JSON RUSAK:", repr(raw[:300]))
    except Exception as e:
        print("ERROR:", repr(e))
PY
Verifikasi: Pastikan ketiga target mengembalikan status OK | ... beserta objek JSON (version, players, description).

3. Terapkan Tindakan Sesuai Hasil Langkah 2
Jika ketiganya OK, tetapi di Minecraft tetap Can't connect to server: Masalah berada di jalur antara laptop dan port 25565 (tunnel, SRV record, atau Tailscale/firewall), atau perbedaan versi client terhadap Velocity. Uji dengan menekan Add Server di Minecraft lalu isi alamat langsung 100.77.122.17:25565 (IP Tailscale) atau IP lokal LAN :25565 dan lihat apakah MOTD muncul.

Jika Velocity lokal ERROR sementara Paper lokal OK: Masalah berada di komunikasi Velocity → Paper (kemungkinan setelan [ping-passthrough] atau akses 172.17.0.1:25555). Cek hasil baris [ping-passthrough] dari Langkah 1; biasanya menonaktifkan passthrough sementara di velocity.toml lalu restart Velocity akan langsung membuat MOTD Velocity (A Velocity Server) tampil.

Jika Paper lokal ERROR atau JSON RUSAK: Matikan sementara fitur MiniMOTD dengan mengubah motd-enabled=false dan icon-enabled=false di /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/MiniMOTD/main.conf, lalu restart server Paper untuk memastikannya.

Verifikasi: Setelah salah satu penyesuaian di atas dilakukan, klik tombol Refresh di menu Multiplayer Minecraft dan pastikan bar sinyal hijau serta teks MOTD muncul.

4. Bersihkan Sisa File Plugin Duplikat (Opsional, Agar Folder Paper Rapi)
Karena log sudah memastikan TAB v6.2.1 yang dipakai, pindahkan duplikat lama dan file .filepart ke folder backup:

Bash
sudo mkdir -p /root/plugin-backup-9c4f24b6
sudo mv "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/TAB v5.0.7.jar" \
        "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/ViaVersionStatus.zip.filepart" \
        /root/plugin-backup-9c4f24b6/
Verifikasi: Jalankan ls /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/ | grep -iE "tab|viaversionstatus" dan pastikan hanya tersisa TAB v6.2.1.jar.

Tempelkan hasil output Langkah 1 dan Langkah 2 di sini, beserta alamat server yang tertulis di menu Edit entri trplmc (domain/tunnel, Tailscale, atau IP:port) agar titik putusnya bisa langsung diperbaiki.

evankece325@evknz:~$ sudo bash -c '

echo "=== ISI [ping-passthrough] ==="

nl -ba /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml | sed -n "115,135p"

echo "=== VERSI VELOCITY ==="

head -n 15 /var/lib/pterodactyl/volumes/f32b74ed*/logs/latest.log

echo "=== ICONS MINIMOTD ==="

ls -lh /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/MiniMOTD/icons 2>/dev/null || echo "tidak ada folder icons"

echo "=== PORT & TUNNEL ==="

ss -tlnp | grep -E "25565|25555"

ps aux | grep -i -E "playit|frp|ngrok|bore|rathole|tcpshield" | grep -v grep || echo "tidak ada proses tunnel terdeteksi"

'

=== ISI [ping-passthrough] ===

115 #-1 disables this check.

116 decompressed-bytes-per-second = 5242880

117

118 [ping-passthrough]

119 # Should Velocity pass the version number from the backend server when responding to server list ping requests?

120 version = false

121 # Should Velocity pass the player count from the backend server when responding to server list ping requests?

122 players = false

123 # Should Velocity pass the description from the backend server when responding to server list ping requests?

124 description = false

125 # Should Velocity pass the favicon (also known as the server icon) from the backend server when responding to server list ping requests?

126 favicon = false

127 # Should Velocity pass the mod list from the backend server when responding to server list ping requests?

128 modinfo = false

=== VERSI VELOCITY ===

[11:26:59] [main/INFO] [com.velocitypowered.proxy.VelocityServer]: Booting up Velocity 4.3.2-SNAPSHOT (git-eba7cf38-b54)...

[11:27:00] [main/INFO] [com.velocitypowered.proxy.network.ConnectionManager]: Connections will use epoll channels, libdeflate (Linux x86_64) compression, OpenSSL 3.x.x (Linux x86_64) ciphers

[11:27:00] [main/WARN] [com.velocitypowered.proxy.config.VelocityConfiguration]: The proxy is running in offline mode! This is a security risk and you will NOT receive any support!

[11:27:00] [main/INFO] [com.velocitypowered.proxy.VelocityServer]: Loading localizations...

[11:27:00] [main/INFO] [com.velocitypowered.proxy.VelocityServer]: Loading plugins...

[11:27:01] [main/INFO] [floodgate]: Took 334ms to boot Floodgate

[11:27:01] [main/INFO] [com.velocitypowered.proxy.plugin.VelocityPluginManager]: Loaded plugin floodgate 2.2.5-SNAPSHOT (b141-81b65cc) by GeyserMC

[11:27:01] [main/INFO] [com.velocitypowered.proxy.plugin.VelocityPluginManager]: Loaded plugin geyser 2.12.2-b1329 (git-master-1a2bab2) by GeyserMC

[11:27:01] [main/INFO] [com.velocitypowered.proxy.VelocityServer]: Loaded 3 plugins

[11:27:01] [floodgate - Task Executor #0/WARN] [com.velocitypowered.proxy.network.ConnectionManager]: The server channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[11:27:01] [floodgate - Task Executor #0/WARN] [com.velocitypowered.proxy.network.ConnectionManager]: The backend channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[11:27:03] [floodgate - Task Executor #0/INFO] [geyser]: Loading extensions...

[11:27:03] [floodgate - Task Executor #0/INFO] [geyser]: Loaded 0 extension(s)

[11:27:03] [Netty epoll Boss #0/INFO] [com.velocitypowered.proxy.network.ConnectionManager]: Listening on /[0:0:0:0:0:0:0:0]:25565

[11:27:03] [main/INFO] [com.velocitypowered.proxy.Velocity]: Done (4.42s)!

=== ICONS MINIMOTD ===

total 0

=== PORT & TUNNEL ===

LISTEN 0 4096 0.0.0.0:25555 0.0.0.0:* users:(("docker-proxy",pid=4148312,fd=8))

LISTEN 0 4096 0.0.0.0:25565 0.0.0.0:* users:(("docker-proxy",pid=4148616,fd=8))

playit 4146597 0.1 0.0 57280 10924 ? Ssl 18:24 0:18 /opt/playit/playitd --secret-path /etc/playit/playit.toml --socket-path /run/playit/playitd.sock -l /var/log/playit/playit.log

evankece325@evknz:~$

Ada dua temuan penting dari output barusan:

Tunnel playitd aktif (mulai 18:24), sementara Velocity memakai konfigurasi [ping-passthrough] serba false.
Artinya, Velocity seharusnya menjawab ping MOTD sendiri dengan teks A Velocity Server (dan tidak meneruskan permintaan ke MiniMOTD di Paper sama sekali; folder MiniMOTD/icons juga kosong).

Karena yang muncul di Minecraft adalah Can't connect to server (bukan A Velocity Server), permintaan Status Ping terputus atau gagal sebelum/saat dijawab oleh Velocity atau di jalur playit.gg / alamat domain—sementara langkah uji ping lokal (127.0.0.1:25565) tadi belum ikut dijalankan.

Lakukan 3 langkah cepat berikut untuk langsung memisahkan masalah Velocity vs playit.gg:

1. Jalankan Tes Ping Lokal ke Velocity (25565) dan Paper (25555)
Skrip ini memastikan apakah Velocity sendiri mampu membalas paket MOTD yang valid tanpa melewati internet maupun playit.gg:

Bash
python3 - <<'PY'
import json, socket, struct

def vi(n):
    out = bytearray()
    while True:
        b = n & 0x7F
        n >>= 7
        out.append(b | (0x80 if n else 0))
        if not n:
            return bytes(out)

def rx(s, n):
    buf = b""
    while len(buf) < n:
        c = s.recv(n - len(buf))
        if not c:
            raise EOFError(f"koneksi ditutup pada {len(buf)}/{n} byte")
        buf += c
    return buf

def rvi(s):
    val = 0
    for i in range(5):
        b = rx(s, 1)[0]
        val |= (b & 0x7F) << (7 * i)
        if not (b & 0x80):
            return val
    raise ValueError("varint terlalu panjang")

for host, port, label in [
    ("127.0.0.1", 25565, "Velocity lokal"),
    ("127.0.0.1", 25555, "Paper lokal"),
]:
    print(f"=== {label} ({host}:{port}) ===")
    try:
        with socket.create_connection((host, port), timeout=5) as s:
            s.settimeout(5)
            hb = host.encode()
            hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"
            s.sendall(vi(len(hs)) + hs + b"\x01\x00")
            plen = rvi(s)
            pid = rvi(s)
            slen = rvi(s)
            raw = rx(s, slen).decode("utf-8", "replace")
            try:
                data = json.loads(raw)
                fav = data.pop("favicon", None)
                print(f"OK | packet_len={plen} pid={pid} json_len={slen} favicon_len={len(fav) if fav else 0}")
                print(json.dumps(data, ensure_ascii=False))
            except json.JSONDecodeError:
                print("JSON RUSAK:", repr(raw[:300]))
    except Exception as e:
        print("ERROR:", repr(e))
PY
Verifikasi: Pastikan Velocity lokal mencetak OK | ... beserta JSON berisi version, players, dan description (A Velocity Server). Jika hasilnya OK, maka Velocity sehat dan masalah ada di luar Velocity (playit.gg, DNS/SRV, atau client).

2. Cek Pengaturan Ping/Proxy Velocity dan Log playitd
Cek opsi jaringan pada velocity.toml dan lihat apakah ada error koneksi atau timeout di log playitd (jangan buka atau tempelkan isi /etc/playit/playit.toml karena berisi secret key):

Bash
sudo bash -c '
echo "=== OPSI PROXY VELOCITY ==="
grep -n -i -E "haproxy-protocol|show-ping-requests|tcp-fast-open|force-key-authentication|show-max-players|motd" /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml
echo "=== LOG PLAYIT (30 BARIS TERAKHIR) ==="
tail -n 30 /var/log/playit/playit.log
'
Verifikasi: Terminal menampilkan kedua blok tersebut. Jika di log playit.log ada pesan error, disconnect, atau timeout saat jam kamu membuka daftar server Minecraft, penyebabnya berada di sisi tunnel playit.gg.

3. Uji Bypass playit.gg Langsung dari Minecraft (Via Tailscale / LAN)
Di menu Multiplayer Minecraft, klik Add Server.

Isi Server Address dengan IP Tailscale servermu: 100.77.122.17:25565 (atau IP LAN 192.168.x.x:25565 jika satu jaringan).

Klik Done, lalu klik Refresh satu kali.
Verifikasi: Jika entri 100.77.122.17:25565 langsung menampilkan bar hijau dan tulisan A Velocity Server sedangkan trplmc tetap Can't connect to server, berarti masalah 100% berada pada jalur domain / playit.gg (misalnya ping ter-timeout, SRV record, atau masalah forwarding pada alamat playit.gg), bukan pada Velocity maupun Paper.

(Tips diagnostik tambahan: jika show-ping-requests di Langkah 2 masih false, kamu bisa mengubahnya sementara ke true di velocity.toml lalu restart Velocity—setelah itu setiap kali kamu klik Refresh di Minecraft, Console Velocity akan mencatat apakah permintaan ping benar-benar sampai ke server atau tidak.)

Catatan untuk MiniMOTD (Setelah Can't connect to server Teratasi)
Begitu status ping sudah berhasil menampilkan A Velocity Server, jika kamu ingin menampilkan MOTD dari MiniMOTD (Paper) alih-alih teks default Velocity:

Edit /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml pada blok [ping-passthrough] dan ubah baris yang dibutuhkan menjadi true:

Ini, TOML
[ping-passthrough]
    version = true
    players = true
    description = true
    favicon = false
    modinfo = false
(Biarkan favicon = false selama folder MiniMOTD/icons masih kosong.)

Simpan file dan restart server Velocity (f32b74ed) dari panel.
Verifikasi: Klik Refresh pada daftar server Minecraft dan pastikan MOTD berganti mengikuti plugins/MiniMOTD/main.conf di Paper.

Kirimkan hasil output Langkah 1, Langkah 2, hasil uji 100.77.122.17:25565 pada Langkah 3, serta alamat yang tertulis di menu Edit pada entri trplmc (mis. domain custom, SRV record, atau alamat playit.gg) supaya titik putusnya langsung bisa diperbaiki.

evankece325@evknz:~$ python3 - <<'PY'

import json, socket, struct



def vi(n):

out = bytearray()

while True:

b = n & 0x7F

n >>= 7

out.append(b | (0x80 if n else 0))

if not n:

return bytes(out)



def rx(s, n):

buf = b""

while len(buf) < n:

c = s.recv(n - len(buf))

if not c:

raise EOFError(f"koneksi ditutup pada {len(buf)}/{n} byte")

buf += c

return buf



def rvi(s):

val = 0

for i in range(5):

b = rx(s, 1)[0]

val |= (b & 0x7F) << (7 * i)

if not (b & 0x80):

return val

raise ValueError("varint terlalu panjang")



for host, port, label in [

("127.0.0.1", 25565, "Velocity lokal"),

("127.0.0.1", 25555, "Paper lokal"),

]:

print(f"=== {label} ({host}:{port}) ===")

try:

with socket.create_connection((host, port), timeout=5) as s:

s.settimeout(5)

hb = host.encode()

hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"

s.sendall(vi(len(hs)) + hs + b"\x01\x00")

plen = rvi(s)

pid = rvi(s)

slen = rvi(s)

raw = rx(s, slen).decode("utf-8", "replace")

try:

data = json.loads(raw)

fav = data.pop("favicon", None)

print(f"OK | packet_len={plen} pid={pid} json_len={slen} favicon_len={len(fav) if fav else 0}")

print(json.dumps(data, ensure_ascii=False))

except json.JSONDecodeError:

print("JSON RUSAK:", repr(raw[:300]))

except Exception as e:

print("ERROR:", repr(e))

PY

=== Velocity lokal (127.0.0.1:25565) ===

OK | packet_len=166 pid=0 json_len=163 favicon_len=0

{"version": {"protocol": 777, "name": "Velocity 1.7.2-26.4"}, "players": {"online": 0, "max": 500, "sample": []}, "description": {"color": "#09ADD3", "text": "A Velocity Server"}}

=== Paper lokal (127.0.0.1:25555) ===

OK | packet_len=507 pid=0 json_len=504 favicon_len=0

{"description": {"text": "", "extra": [{"text": "Another ", "extra": [{"text": "MOTD", "color": "red", "bold": true}], "color": "blue"}, "\n", {"text": "", "extra": [{"text": "m", "color": "red"}, {"text": "u", "color": "#E76D55"}, {"text": "c", "color": "#CE8655"}, {"text": "h", "color": "#B69E55"}, {"text": " ", "color": "#9EB655"}, {"text": "w", "color": "#86CE55"}, {"text": "o", "color": "#6DE755"}, {"text": "w", "color": "green"}], "italic": true, "underlined": true}]}, "players": {"max": 69, "online": 0}, "version": {"name": "Paper 26.3", "protocol": 777}}

evankece325@evknz:~$

Hasil tes tersebut memastikan Velocity (127.0.0.1:25565) dan Paper (127.0.0.1:25555) sama-sama sehat di sisi lokal: keduanya membalas paket Status Ping protokol 777 dengan JSON valid (A Velocity Server dari Velocity dan Another MOTD / much wow dari MiniMOTD di Paper). Artinya, pesan Can't connect to server bukan berasal dari kerusakan internal Velocity, Paper, maupun MiniMOTD, melainkan dari jalur di luar localhost—paling besar kemungkinannya berada di tunnel playit.gg, resolusi DNS/SRV record, atau ping timeout saat client me-refresh daftar server.

Lakukan 3 langkah berikut untuk mengunci titik putusnya:

1. Uji Ping + Pong (Status & Bar Sinyal) ke Tailscale dan Alamat trplmc
Skrip ini menguji kedua tahap yang dipakai menu Multiplayer Minecraft (ambil JSON MOTD + tukar paket Ping/Pong untuk bar sinyal) sekaligus mengukur latensinya. Ganti nilai EXTRA_TARGET dengan alamat asli di menu Edit entri trplmc (misalnya "xxx.gl.joinmc.link" atau "play.domainkamu.id:25565"):

Bash
python3 - <<'PY'
import json, socket, struct, time

# Isi alamat asli trplmc di antara tanda kutip untuk ikut dites
EXTRA_TARGET = ""

def vi(n):
    out = bytearray()
    while True:
        b = n & 0x7F
        n >>= 7
        out.append(b | (0x80 if n else 0))
        if not n:
            return bytes(out)

def rx(s, n):
    buf = b""
    while len(buf) < n:
        c = s.recv(n - len(buf))
        if not c:
            raise EOFError(f"koneksi ditutup pada {len(buf)}/{n} byte")
        buf += c
    return buf

def rvi(s):
    val = 0
    for i in range(5):
        b = rx(s, 1)[0]
        val |= (b & 0x7F) << (7 * i)
        if not (b & 0x80):
            return val
    raise ValueError("varint terlalu panjang")

def parse_addr(addr):
    if ":" in addr:
        h, p = addr.rsplit(":", 1)
        return h.strip(), int(p)
    return addr.strip(), 25565

targets = [("100.77.122.17", 25565)]
if EXTRA_TARGET.strip():
    targets.append(parse_addr(EXTRA_TARGET))

for host, port in targets:
    print(f"=== Uji {host}:{port} ===")
    t0 = time.monotonic()
    try:
        with socket.create_connection((host, port), timeout=5) as s:
            s.settimeout(5)
            hb = host.encode()
            hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"
            s.sendall(vi(len(hs)) + hs + b"\x01\x00")
            rvi(s); pid = rvi(s); slen = rvi(s)
            d = json.loads(rx(s, slen).decode("utf-8", "replace"))
            t_status = int((time.monotonic() - t0) * 1000)

            payload = struct.pack(">q", int(time.time() * 1000))
            pkt = b"\x01" + payload
            t1 = time.monotonic()
            s.sendall(vi(len(pkt)) + pkt)
            rvi(s); ppid = rvi(s); pong = rx(s, 8)
            t_pong = int((time.monotonic() - t1) * 1000)

            print(f"STATUS OK ({t_status} ms) | PONG OK (pid={ppid}, match={pong == payload}, {t_pong} ms)")
            print("MOTD:", d.get("description"))
    except Exception as e:
        print(f"GAGAL setelah {int((time.monotonic() - t0) * 1000)} ms:", repr(e))
PY
Verifikasi: Jika 100.77.122.17:25565 mencetak STATUS OK dan PONG OK sementara alamat trplmc mencetak GAGAL atau latensinya sangat tinggi (mendekati ribuan ms / timeout), masalah sudah terkonfirmasi berada di jalur playit.gg atau DNS/SRV.

2. Periksa Konfigurasi Routing Velocity & Log playitd
Cek apakah ada aturan forced-hosts atau haproxy-protocol di Velocity, serta lihat error atau timeout terbaru di log playitd (perintah ini aman dan tidak menampilkan secret key playit.toml):

Bash
sudo bash -c '
echo "=== OPSI VELOCITY ==="
grep -n -i -E "haproxy-protocol|show-ping-requests|tcp-fast-open|forced-hosts" -A 3 /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml
echo "=== STATUS & LOG PLAYIT ==="
systemctl status "playit*" --no-pager -n 0
tail -n 30 /var/log/playit/playit.log
'
Verifikasi: Terminal menampilkan kedua blok output; perhatikan apakah playit.log mencatat error/disconnect/timeout dan apakah show-ping-requests bernilai false atau true.

(Tip cepat jika ingin melihat langsung apakah permintaan ping dari game benar-benar menyentuh Velocity: ubah sementara show-ping-requests = true di velocity.toml, restart Velocity, lalu klik Refresh di Minecraft—jika Console Velocity tetap sunyi, berarti paket ping sudah gugur di playit.gg sebelum mencapai server).

3. Tes Bypass playit.gg Langsung dari Client Minecraft
Di menu Multiplayer Minecraft, klik Add Server.

Masukkan alamat 100.77.122.17:25565 (atau IP LAN lokal :25565 jika satu jaringan), lalu klik Done.

Klik Refresh satu kali dan perhatikan entri baru tersebut.
Verifikasi: Jika entri 100.77.122.17:25565 langsung menampilkan sinyal hijau dan teks A Velocity Server, sedangkan trplmc tetap Can't connect to server, maka perbaikan difokuskan ke jalur tunnel/DNS:

Jika trplmc memakai domain custom dengan SRV record, pastikan record DNS tujuan tidak bermasalah dan periksa resolusinya di Windows dengan nslookup -type=srv _minecraft._tcp.<domainkamu>.

Jika log playit.log menunjukkan tunnel tersendat/putus atau ping timeout, coba restart layanan playit lalu ulangi Refresh (ingat juga beberapa entri duplikat yang mengarah ke alamat tunnel sama bisa memicu burst koneksi ping).

4. Menampilkan MiniMOTD dari Paper (Setelah Can't connect to server Beres)
Begitu bar sinyal hijau dan A Velocity Server sudah muncul normal di Minecraft, untuk menggantinya dengan Another MOTD / much wow (0/69) milik MiniMOTD yang tadi sudah terbukti valid di Paper:

Ubah blok [ping-passthrough] di /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml:

Ini, TOML
[ping-passthrough]
    version = true
    players = true
    description = true
    favicon = false
    modinfo = false
Simpan file dan restart container Velocity (f32b74ed) dari panel.
Verifikasi: Setelah menekan Refresh di Minecraft, MOTD berganti menjadi Another MOTD / much wow dengan jumlah maksimal pemain 69.

Kirimkan hasil output Langkah 1 (dengan EXTRA_TARGET terisi alamat trplmc), output Langkah 2, dan hasil tes 100.77.122.17:25565 di Minecraft agar penyebab pastinya bisa langsung diperbaiki.

=== Uji 100.77.122.17:25565 ===

STATUS OK (3 ms) | PONG OK (pid=1, match=True, 0 ms)

MOTD: {'color': '#09ADD3', 'text': 'A Velocity Server'}

evankece325@evknz:~$

Hasil STATUS OK (3 ms) dan PONG OK (0 ms, match=True) memastikan Velocity, Paper, dan jalur Tailscale (100.77.122.17:25565) sudah 100% sehat—sekaligus menyingkirkan kemungkinan haproxy-protocol = true (karena ping polos tanpa header PROXY langsung dijawab normal).

Artinya, penyebab Can't connect to server berada di luar localhost: pada jalur playit.gg / DNS (SRV record), aturan domain di velocity.toml, atau di sisi client Minecraft. Jalankan tiga langkah berikut untuk mengunci titik putusnya:

1. Uji Langsung Alamat trplmc (Otomatis Cek SRV Record)
Ganti GANTI_DENGAN_ALAMAT_TRPLMC dengan alamat persis dari menu Edit entri trplmc di Minecraft (misalnya xxxx.gl.joinmc.link atau mc.evdev.my.id), lalu jalankan:

Bash
ADDR="GANTI_DENGAN_ALAMAT_TRPLMC"
python3 - "$ADDR" <<'PY'
import json, shutil, socket, struct, subprocess, sys, time

addr = sys.argv[1].strip()
if ":" in addr:
    orig_host, port_str = addr.rsplit(":", 1)
    orig_host, port = orig_host.strip(), int(port_str)
else:
    orig_host, port = addr, 25565

target_host, target_port = orig_host, port
if ":" not in addr:
    if shutil.which("dig"):
        out = subprocess.check_output(
            ["dig", "+short", "SRV", f"_minecraft._tcp.{orig_host}"], text=True
        ).strip().splitlines()
        if out and len(out[0].split()) >= 4:
            parts = out[0].split()
            target_port = int(parts[2])
            target_host = parts[3].rstrip(".")
            print(f"SRV ditemukan -> {target_host}:{target_port}")
        else:
            print(f"Tidak ada SRV untuk {orig_host}, mencoba langsung port {target_port}")
    else:
        print("Perintah 'dig' tidak tersedia; jika pakai domain SRV, cek juga dengan: nslookup -type=srv _minecraft._tcp." + orig_host)

def vi(n):
    out = bytearray()
    while True:
        b = n & 0x7F
        n >>= 7
        out.append(b | (0x80 if n else 0))
        if not n:
            return bytes(out)

def rx(s, n):
    buf = b""
    while len(buf) < n:
        c = s.recv(n - len(buf))
        if not c:
            raise EOFError(f"koneksi ditutup pada {len(buf)}/{n} byte")
        buf += c
    return buf

def rvi(s):
    val = 0
    for i in range(5):
        b = rx(s, 1)[0]
        val |= (b & 0x7F) << (7 * i)
        if not (b & 0x80):
            return val
    raise ValueError("varint terlalu panjang")

print(f"=== Uji {target_host}:{target_port} ===")
t0 = time.monotonic()
try:
    with socket.create_connection((target_host, target_port), timeout=8) as s:
        s.settimeout(8)
        hb = target_host.encode()
        hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", target_port) + b"\x01"
        s.sendall(vi(len(hs)) + hs + b"\x01\x00")
        rvi(s); pid = rvi(s); slen = rvi(s)
        d = json.loads(rx(s, slen).decode("utf-8", "replace"))
        t_status = int((time.monotonic() - t0) * 1000)

        payload = struct.pack(">q", int(time.time() * 1000))
        pkt = b"\x01" + payload
        t1 = time.monotonic()
        s.sendall(vi(len(pkt)) + pkt)
        rvi(s); ppid = rvi(s); pong = rx(s, 8)
        t_pong = int((time.monotonic() - t1) * 1000)

        print(f"STATUS OK ({t_status} ms) | PONG OK (pid={ppid}, match={pong == payload}, {t_pong} ms)")
        print("MOTD:", d.get("description"))
except Exception as e:
    print(f"GAGAL setelah {int((time.monotonic() - t0) * 1000)} ms:", repr(e))
PY
Verifikasi: Terminal mencetak STATUS OK dan PONG OK beserta latensi (jika gagal atau latensi menembus ribuan ms, titik masalah ada pada DNS/SRV atau tunnel playit.gg).

2. Cek forced-hosts / show-ping-requests di Velocity & Log playitd
Jalankan perintah baca-saja ini untuk memeriksa apakah ada aturan domain di Velocity atau error/disconnect di log playitd (tidak menampilkan secret key playit.toml):

Bash
sudo bash -c '
echo "=== OPSI VELOCITY ==="
grep -n -i -E "show-ping-requests|tcp-fast-open|forced-hosts" -A 6 /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml
echo "=== STATUS & LOG PLAYIT ==="
systemctl status "playit*" --no-pager -n 0
tail -n 30 /var/log/playit/playit.log
'
Verifikasi: Terminal menampilkan blok konfigurasi velocity.toml dan 30 baris log terakhir dari playit.log.

3. Uji Tambah 100.77.122.17:25565 Langsung di Minecraft
Di menu Multiplayer Minecraft, klik Add Server.

Isi Server Address dengan 100.77.122.17:25565, klik Done, lalu klik Refresh satu kali.

Cocokkan hasilnya:

Jika 100.77.122.17:25565 menampilkan bar hijau + A Velocity Server, sedangkan trplmc tetap Can't connect to server: masalah 100% di jalur playit.gg atau DNS/SRV alamat trplmc.

Jika 100.77.122.17:25565 ikut Can't connect to server di game (padahal dari skrip tadi sukses 3 ms): masalah berada di client Minecraft / Windows (seperti firewall/Tailscale di laptop, cache DNS, atau mod/resource pack yang dipakai).

Verifikasi: Entri baru 100.77.122.17:25565 selesai memproses ping (berhenti di bar hijau atau menampilkan pesan gagal setelah beberapa detik).

Tempelkan output Langkah 1, output Langkah 2, serta hasil uji 100.77.122.17:25565 di game pada Langkah 3 supaya perbaikannya bisa langsung tepat sasaran.

Tidak ada SRV untuk GANTI_DENGAN_ALAMAT_TRPLMC, mencoba langsung port 25565

=== Uji GANTI_DENGAN_ALAMAT_TRPLMC:25565 ===

GAGAL setelah 6 ms: gaierror(-3, 'Temporary failure in name resolution')

evankece325@evknz:~$

Teks GANTI_DENGAN_ALAMAT_TRPLMC belum diganti, sehingga sistem mencoba mencari nama domain literal tersebut di DNS dan memunculkan Temporary failure in name resolution (kabar baiknya, perintah dig sudah tersedia di servermu sehingga pengecekan SRV record berjalan otomatis).

Lakukan langkah berikut secara berurutan:

Simpan alamat asli trplmc ke variabel ADDR
Di Minecraft, buka menu Multiplayer → pilih trplmc → Edit, salin isi kolom Server Address (misalnya mc.evdev.my.id atau xxxx.gl.joinmc.link), lalu jalankan perintah ini di terminal Ubuntu dengan mengganti isinya:

Bash
ADDR="tempel_alamat_asli_di_sini" && echo "ADDR=$ADDR"
Verifikasi: Terminal mencetak ADDR= diikuti alamat server aslimu (tanpa spasi di dalam tanda kutip).

Jalankan skrip uji SRV, Status MOTD, dan Pong
Setelah ADDR terisi benar pada langkah 1, jalankan perintah ini:

Bash
python3 - "$ADDR" <<'PY'
import json, socket, struct, subprocess, sys, time

addr = sys.argv[1].strip()
if not addr or addr in ("GANTI_DENGAN_ALAMAT_TRPLMC", "tempel_alamat_asli_di_sini"):
    sys.exit("ADDR belum diganti dengan alamat server asli.")

if ":" in addr:
    orig_host, port_str = addr.rsplit(":", 1)
    orig_host, target_host, target_port = orig_host.strip(), orig_host.strip(), int(port_str)
else:
    orig_host, target_host, target_port = addr, addr, 25565
    out = subprocess.check_output(["dig", "+short", "SRV", f"_minecraft._tcp.{orig_host}"], text=True).strip().splitlines()
    if out and len(out[0].split()) >= 4:
        p = out[0].split()
        target_port, target_host = int(p[2]), p[3].rstrip(".")
        print(f"SRV ditemukan -> {target_host}:{target_port}")
    else:
        print(f"Tidak ada SRV untuk {orig_host}, mencoba langsung port {target_port}")

def vi(n):
    out = bytearray()
    while True:
        b = n & 0x7F; n >>= 7
        out.append(b | (0x80 if n else 0))
        if not n: return bytes(out)

def rx(s, n):
    buf = b""
    while len(buf) < n:
        c = s.recv(n - len(buf))
        if not c: raise EOFError(f"putus di {len(buf)}/{n} byte")
        buf += c
    return buf

def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7F) << (7 * i)
        if not (b & 0x80): return v
    raise ValueError("varint invalid")

print(f"=== Uji {target_host}:{target_port} ===")
t0 = time.monotonic()
try:
    with socket.create_connection((target_host, target_port), timeout=8) as s:
        s.settimeout(8)
        hb = target_host.encode()
        hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", target_port) + b"\x01"
        s.sendall(vi(len(hs)) + hs + b"\x01\x00")
        rvi(s); rvi(s); slen = rvi(s)
        d = json.loads(rx(s, slen).decode("utf-8", "replace"))
        ts = int((time.monotonic() - t0) * 1000)
        payload = struct.pack(">q", int(time.time() * 1000))
        t1 = time.monotonic()
        s.sendall(vi(9) + b"\x01" + payload)
        rvi(s); ppid = rvi(s); pong = rx(s, 8)
        tp = int((time.monotonic() - t1) * 1000)
        print(f"STATUS OK ({ts} ms) | PONG OK (pid={ppid}, match={pong == payload}, {tp} ms)")
        print("MOTD:", d.get("description"))
except Exception as e:
    print(f"GAGAL setelah {int((time.monotonic() - t0) * 1000)} ms:", repr(e))
PY
Verifikasi: Terminal menampilkan baris SRV ditemukan -> ... (jika memakai SRV) atau langsung === Uji ... ===, diikuti STATUS OK + PONG OK beserta latensi (atau pesan GAGAL jika memang terputus di jalur tunnel/DNS).

Cek opsi routing Velocity dan log playitd
Sekalian jalankan perintah baca-saja ini untuk memeriksa apakah ada aturan forced-hosts atau error/timeout di sisi tunnel (perintah ini tidak membaca secret key playit.toml):

Bash
sudo bash -c '
echo "=== OPSI VELOCITY ==="
grep -n -i -E "show-ping-requests|tcp-fast-open|forced-hosts" -A 6 /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml
echo "=== STATUS & LOG PLAYIT ==="
systemctl status "playit*" --no-pager -n 0
tail -n 30 /var/log/playit/playit.log
'
Verifikasi: Terminal menampilkan blok konfigurasi velocity.toml dan 30 baris terakhir playit.log.

Uji tambah 100.77.122.17:25565 langsung di Minecraft
Buka Multiplayer → Add Server, isi Server Address dengan 100.77.122.17:25565, klik Done, lalu klik Refresh.
Verifikasi: Perhatikan apakah entri 100.77.122.17:25565 memunculkan bar sinyal hijau dan tulisan A Velocity Server (jika berhasil sementara trplmc tetap merah, masalah 100% berada di jalur DNS/playit.gg; jika ikut merah, masalahnya di client Minecraft/jaringan laptop).

(Kalau lebih mudah, kamu bisa langsung kirim teks alamat asli trplmc ke chat ini agar perintah pengujiannya langsung saya siapkan siap salin). Tempelkan hasil output langkah 2, langkah 3, dan hasil tes 100.77.122.17:25565 di Minecraft.

evankece325@evknz:~$ python3 - "$ADDR" <<'PY'

import json, socket, struct, subprocess, sys, time



addr = sys.argv[1].strip()

if not addr or addr in ("GANTI_DENGAN_ALAMAT_TRPLMC", "tempel_alamat_asli_di_sini"):

sys.exit("ADDR belum diganti dengan alamat server asli.")



if ":" in addr:

orig_host, port_str = addr.rsplit(":", 1)

orig_host, target_host, target_port = orig_host.strip(), orig_host.strip(), int(port_str)

else:

orig_host, target_host, target_port = addr, addr, 25565

out = subprocess.check_output(["dig", "+short", "SRV", f"_minecraft._tcp.{orig_host}"], text=True).strip().splitlines()

if out and len(out[0].split()) >= 4:

p = out[0].split()

target_port, target_host = int(p[2]), p[3].rstrip(".")

print(f"SRV ditemukan -> {target_host}:{target_port}")

else:

print(f"Tidak ada SRV untuk {orig_host}, mencoba langsung port {target_port}")



def vi(n):

out = bytearray()

while True:

b = n & 0x7F; n >>= 7

out.append(b | (0x80 if n else 0))

if not n: return bytes(out)



def rx(s, n):

buf = b""

while len(buf) < n:

c = s.recv(n - len(buf))

if not c: raise EOFError(f"putus di {len(buf)}/{n} byte")

buf += c

return buf



def rvi(s):

v = 0

for i in range(5):

b = rx(s, 1)[0]; v |= (b & 0x7F) << (7 * i)

if not (b & 0x80): return v

raise ValueError("varint invalid")



print(f"=== Uji {target_host}:{target_port} ===")

t0 = time.monotonic()

try:

with socket.create_connection((target_host, target_port), timeout=8) as s:

s.settimeout(8)

hb = target_host.encode()

hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", target_port) + b"\x01"

s.sendall(vi(len(hs)) + hs + b"\x01\x00")

rvi(s); rvi(s); slen = rvi(s)

d = json.loads(rx(s, slen).decode("utf-8", "replace"))

ts = int((time.monotonic() - t0) * 1000)

payload = struct.pack(">q", int(time.time() * 1000))

t1 = time.monotonic()

s.sendall(vi(9) + b"\x01" + payload)

rvi(s); ppid = rvi(s); pong = rx(s, 8)

tp = int((time.monotonic() - t1) * 1000)

print(f"STATUS OK ({ts} ms) | PONG OK (pid={ppid}, match={pong == payload}, {tp} ms)")

print("MOTD:", d.get("description"))

except Exception as e:

print(f"GAGAL setelah {int((time.monotonic() - t0) * 1000)} ms:", repr(e))

PY

SRV ditemukan -> cheerleader-circa.tun.ply.gg:32912

=== Uji cheerleader-circa.tun.ply.gg:32912 ===

STATUS OK (450 ms) | PONG OK (pid=1, match=True, 60 ms)

MOTD: {'color': '#09ADD3', 'text': 'A Velocity Server'}

evankece325@evknz:~$

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 79 dari 151
FILE-INI          : part_079_dari_151.md
KATA-GLOBAL       : #317,421 s.d. #321,996 dari 650,101 kata
SHA256-ISI        : fed54bb25f03
ID-KELUAR         : [BATAS-079]  --> cocokkan dengan ID-MASUK di awal part_080_dari_151.md
BERLANJUT-KE      : part_080_dari_151.md (dimulai di kata global #321,997)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... | PONG OK (pid=1, match=True, 60 ms) MOTD: {'color': '#09ADD3', 'text': 'A Velocity Server'} evankece325@evknz:~$"
AWAL-BAGIAN-BARU  : "Hasil uji tersebut memastikan jalur SRV record dan playit.gg (cheerleader-circa.tun.ply.gg:32912) sebenarnya sehat jika diakses dari ..."
=============================================================== -->
