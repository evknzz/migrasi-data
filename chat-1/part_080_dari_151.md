<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 80 dari 151
FILE-INI          : part_080_dari_151.md
KATA-GLOBAL       : #321,997 s.d. #326,595 dari 650,101 kata (4,599 kata)
SHA256-ISI        : c5de5f8caba3
ID-MASUK          : [BATAS-079]  <-- cocokkan dengan ID-KELUAR di akhir part_079_dari_151.md
TERSAMBUNG-DARI   : part_079_dari_151.md (berakhir di kata global #321,996)
AKHIR-BAGIAN-LALU : "... | PONG OK (pid=1, match=True, 60 ms) MOTD: {'color': '#09ADD3', 'text': 'A Velocity Server'} evankece325@evknz:~$"
AWAL-BAGIAN-INI   : "Hasil uji tersebut memastikan jalur SRV record dan playit.gg (cheerleader-circa.tun.ply.gg:32912) sebenarnya sehat jika diakses dari ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Hasil uji tersebut memastikan jalur SRV record dan playit.gg (cheerleader-circa.tun.ply.gg:32912) sebenarnya sehat jika diakses dari server Ubuntu (STATUS OK 450 ms, PONG OK 60 ms, MOTD A Velocity Server).

Karena masalah Can't connect to server sekarang tinggal terjadi di sisi Minecraft pada laptop Windows, sumbernya sudah mengerucut ke tiga kemungkinan: resolusi SRV/jaringan di Windows berbeda dari Ubuntu, pengiriman nama domain asli ($ADDR) di paket handshake memicu penolakan/timeout, atau client Minecraft (versi/mod/koneksi serentak ke 3 entri sekaligus) gagal memproses ping meskipun tetap bisa Join.

Lakukan 4 pengecekan singkat berikut untuk mengunci penyebab pastinya:

1. Uji Langsung Dua Alamat Pembanding di Menu Multiplayer Minecraft
Di laptop Windows, buka menu Multiplayer → Add Server, lalu tambahkan dua entri terpisah berikut (biarkan entri trplmc tetap ada):

cheerleader-circa.tun.ply.gg:32912 (melewati pencarian SRV di client, tetap lewat playit.gg).

100.77.122.17:25565 (melewati SRV dan playit.gg, langsung lewat Tailscale).

Klik Refresh satu kali dan tunggu sekitar 5 detik.

Verifikasi: Catat status masing-masing dari ketiga entri (trplmc, cheerleader-circa.tun.ply.gg:32912, dan 100.77.122.17:25565) — mana yang memunculkan bar sinyal hijau + A Velocity Server dan mana yang tetap Can't connect to server:

Jika cheerleader-circa.tun.ply.gg:32912 normal, tetapi trplmc gagal: masalahnya berada di SRV record / DNS Windows atau nama domain asli saat handshake.

Jika 100.77.122.17:25565 normal, tetapi cheerleader-circa.tun.ply.gg:32912 gagal: masalahnya berada di jalur laptop Windows → playit.gg (jaringan/ISP/IPv6/latensi).

Jika keduanya tetap Can't connect to server di game: masalahnya berada di client Minecraft itu sendiri (mod, versi client, atau firewall Java di Windows).

2. Uji Resolusi SRV dan Koneksi Port dari PowerShell Windows
Buka PowerShell di laptop Windows, lalu jalankan perintah ini (ganti DOMAIN_ASLI dengan alamat trplmc di menu Edit):

PowerShell
nslookup -type=srv _minecraft._tcp.DOMAIN_ASLI
Test-NetConnection cheerleader-circa.tun.ply.gg -Port 32912
Jika nslookup tidak menampilkan cheerleader-circa.tun.ply.gg port 32912, bersihkan cache DNS Windows dulu dengan:

PowerShell
ipconfig /flushdns
Verifikasi: nslookup menampilkan svr hostname = cheerleader-circa.tun.ply.gg dengan port = 32912, dan Test-NetConnection mencetak TcpTestSucceeded : True.

3. Uji Handshake dengan Domain Asli ($ADDR) dan Cek Log Velocity / playitd
Tadi skrip Python mengirim nama cheerleader-circa.tun.ply.gg pada paket handshake, sedangkan Minecraft mengirim nama domain asli $ADDR. Jalankan uji ulang di terminal Ubuntu sekaligus mengecek opsi velocity.toml dan log playitd (tidak membaca secret key playit.toml):

Bash
python3 - "$ADDR" <<'PY'
import json, socket, struct, sys, time

orig_host = sys.argv[1].strip().split(":", 1)[0]
target_host, target_port = "cheerleader-circa.tun.ply.gg", 32912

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
        if not c: raise EOFError(f"putus di {len(buf)}/{n}")
        buf += c
    return buf

def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7F) << (7 * i)
        if not (b & 0x80): return v
    raise ValueError("varint invalid")

for host_hdr, hs_port in ((orig_host, 25565), (orig_host, target_port), (target_host, target_port)):
    t0 = time.monotonic()
    try:
        with socket.create_connection((target_host, target_port), timeout=5) as s:
            s.settimeout(5)
            hb = host_hdr.encode()
            hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", hs_port) + b"\x01"
            s.sendall(vi(len(hs)) + hs + b"\x01\x00")
            rvi(s); rvi(s); slen = rvi(s)
            d = json.loads(rx(s, slen).decode("utf-8", "replace"))
            print(f"OK host={host_hdr}:{hs_port} ({int((time.monotonic()-t0)*1000)} ms) -> {d.get('description')}")
    except Exception as e:
        print(f"FAIL host={host_hdr}:{hs_port}: {e!r}")
PY
sudo bash -c '
echo "=== OPSI VELOCITY ==="
grep -n -i -E "show-ping-requests|tcp-fast-open|forced-hosts" -A 6 /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml
echo "=== LOG PLAYIT (20 BARIS TERAKHIR) ==="
tail -n 20 /var/log/playit/playit.log
'
Verifikasi: Ketiga kombinasi host=... mencetak OK, dan terminal menampilkan blok konfigurasi velocity.toml (khususnya forced-hosts dan show-ping-requests) beserta 20 baris akhir playit.log.

4. Ambil Baris Error Ping dari latest.log Client Minecraft
Setiap kali kamu menekan Refresh dan muncul Can't connect to server, Minecraft langsung menulis alasan persis kegagalannya di log client:

Di launcher Minecraft kamu (mis. klik kanan instance di Prism Launcher → Folder), buka file logs/latest.log.

Gulir ke bagian paling bawah tepat setelah kamu menekan tombol Refresh di menu Multiplayer, lalu cari baris yang memuat Can't ping, nama domain trplmc, atau cheerleader-circa.tun.ply.gg.

Verifikasi: Kamu mendapatkan 1–3 baris pesan error persis di bawah tulisan Can't ping ... (misalnya Unknown host, Connection refused, Connection reset, Read timed out, atau error JSON/class).

Kirimkan hasil status ketiga entri di Langkah 1, output Langkah 2 dan Langkah 3, serta baris Can't ping dari Langkah 4 (kalau muncul) dan versi Minecraft client yang kamu pakai — dari situ titik masalahnya langsung terlihat jelas.

cheerleader-circa.tun.ply.gg:32912 memunculkan motd yang

Karena cheerleader-circa.tun.ply.gg:32912 berhasil memunculkan MOTD di Minecraft (pesanmu tadi sempat terpotong di kata "yang"—seharusnya yang tampil adalah A Velocity Server), artinya Velocity, Paper, dan tunnel playit.gg semuanya sudah sehat.

Penyebab trplmc menampilkan Can't connect to server pada ping padahal tetap bisa join kini sudah terisolasi di lapisan domain / SRV record, biasanya karena salah satu dari empat hal ini:

DNS / ISP di laptop Windows lambat atau gagal menyelesaikan query _minecraft._tcp saat ping dijalankan.

Record DNS ganda atau konflik (ada SRV record lama yang masih tersisa, atau ada record A/CNAME berstatus Proxied / awan oranye di Cloudflare).

Hostname di paket handshake (domain asli trplmc vs cheerleader-circa.tun.ply.gg) ditangani berbeda oleh playit.gg atau aturan forced-hosts di Velocity.

Ping bersamaan dari beberapa entri yang mengarah ke domain yang sama (trplmc, trpl mc, wizzy anjay).

Lakukan pengecekan berurutan ini untuk mengunci dan memperbaikinya:

1. Cek Semua Record DNS & Uji Handshake Domain Asli (Terminal Ubuntu)
Skrip sebelumnya hanya membaca baris pertama SRV dan mengirim hostname cheerleader-circa.tun.ply.gg. Jalankan perintah ini untuk melihat semua record SRV/A/AAAA/CNAME, aturan forced-hosts Velocity, sekaligus menguji handshake dengan nama domain asli:

Bash
[ -n "$ADDR" ] || echo "ADDR kosong! Isi dulu dengan: ADDR=\"alamat.domain.kamu\""
echo "=== SEMUA RECORD SRV & A/CNAME ==="
dig +noall +answer SRV "_minecraft._tcp.$ADDR"
dig +noall +answer A "$ADDR"
dig +noall +answer AAAA "$ADDR"
dig +noall +answer CNAME "$ADDR"
echo "=== CEK FORCED-HOSTS VELOCITY ==="
sudo grep -n -i -A 8 -E "show-ping-requests|forced-hosts" /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml
echo "=== UJI HANDSHAKE DOMAIN ASLI ==="
python3 - "$ADDR" <<'PY'
import json, socket, struct, sys, time

orig = sys.argv[1].strip().split(":", 1)[0]
target_host, target_port = "cheerleader-circa.tun.ply.gg", 32912
if not orig:
    sys.exit("ADDR belum diisi.")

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
        if not c: raise EOFError(f"putus di {len(buf)}/{n}")
        buf += c
    return buf

def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7F) << (7 * i)
        if not (b & 0x80): return v
    raise ValueError("varint invalid")

for h, p in [(orig, 25565), (orig + ".", 25565), (orig, target_port), (target_host, target_port)]:
    t0 = time.monotonic()
    try:
        with socket.create_connection((target_host, target_port), timeout=5) as s:
            s.settimeout(5)
            hb = h.encode()
            hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", p) + b"\x01"
            s.sendall(vi(len(hs)) + hs + b"\x01\x00")
            rvi(s); rvi(s); slen = rvi(s)
            d = json.loads(rx(s, slen).decode("utf-8", "replace"))
            print(f"OK   host={h}:{p} ({int((time.monotonic()-t0)*1000)} ms) -> {d.get('description')}")
    except Exception as e:
        print(f"FAIL host={h}:{p}: {e!r}")
PY
Verifikasi: Pastikan hanya ada satu baris record SRV yang mengarah ke cheerleader-circa.tun.ply.gg port 32912, tidak ada IP proxy Cloudflare tak terduga di bagian A/AAAA, dan keempat baris handshake mencetak OK.

2. Bandingkan Resolusi DNS Bawaan Windows vs Cloudflare (1.1.1.1)
Buka PowerShell di laptop Windows lalu jalankan (ganti DOMAIN_ASLI dengan alamat trplmc):

PowerShell
nslookup -type=srv _minecraft._tcp.DOMAIN_ASLI
nslookup -type=srv _minecraft._tcp.DOMAIN_ASLI 1.1.1.1
ipconfig /flushdns
Jika perintah kedua (1.1.1.1) langsung mengembalikan cheerleader-circa.tun.ply.gg port 32912 sedangkan perintah pertama gagal, lambat, atau mengembalikan alamat lama, artinya DNS bawaan Wi-Fi/ISP bermasalah. Ubah DNS IPv4 adapter jaringan Windows ke 1.1.1.1 (Preferred) dan 1.0.0.1 (Alternate) di Settings → Network & internet → Wi-Fi/Ethernet → Hardware properties → DNS server assignment → Edit, lalu jalankan ipconfig /flushdns lagi.

Verifikasi: Perintah nslookup -type=srv _minecraft._tcp.DOMAIN_ASLI (tanpa tambahan 1.1.1.1) langsung menampilkan svr hostname = cheerleader-circa.tun.ply.gg dan port = 32912 tanpa jeda.

3. Rapikan Record Cloudflare DNS & Entri trplmc
Buka dashboard DNS domain kamu di Cloudflare → DNS → Records:

Pastikan hanya ada satu record SRV dengan nama _minecraft._tcp.(subdomain), Target cheerleader-circa.tun.ply.gg, Port 32912, Priority 0, dan Weight 5 (hapus SRV lama jika masih ada duplikat).

Jika ada record A atau CNAME untuk subdomain yang sama persis, ubah status proxy-nya menjadi DNS only (awan abu-abu), jangan Proxied (awan oranye), karena proxy Cloudflare standar tidak meneruskan trafik ping/game Minecraft.

Di menu Multiplayer Minecraft, buka Edit pada trplmc dan pastikan alamatnya ditulis bersih dalam huruf kecil tanpa spasi di depan/belakang dan tanpa :25565.

Jika trpl mc dan wizzy anjay juga mengarah ke domain yang sama, tes sementara dengan menekan Refresh pada satu entri saja (atau hapus duplikatnya) agar client tidak menembakkan 3 query SRV bersamaan ke playit.gg.

Verifikasi: Klik Refresh pada trplmc di Minecraft; jika masih muncul Can't connect to server, buka file logs/latest.log di folder instance launcher Minecraft kamu tepat setelah klik Refresh dan cek baris error yang memuat Can't ping.

Catatan: Jika Ingin Menampilkan MOTD dari MiniMOTD
Jika tadi maksud kalimatmu "memunculkan motd yang A Velocity Server" dan kamu sebenarnya ingin menggantinya ke MOTD milik MiniMOTD di Paper (Another MOTD / much wow), ubah blok [ping-passthrough] di /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml menjadi:

Ini, TOML
[ping-passthrough]
    version = true
    players = true
    description = true
    favicon = false
    modinfo = false
Simpan lalu restart server Velocity (f32b74ed) dari panel.

Verifikasi: Setelah Refresh di menu Multiplayer Minecraft, MOTD pada cheerleader-circa.tun.ply.gg:32912 (dan trplmc setelah DNS beres) berubah mengikuti konfigurasi plugins/MiniMOTD/main.conf.

Kalau trplmc masih gagal memunculkan MOTD setelah langkah 1–3, kirimkan output langkah 1 dan 2, baris Can't ping dari logs/latest.log client, serta lanjutan kalimatmu tadi soal MOTD apa yang muncul di cheerleader-circa.tun.ply.gg:32912.

=== SEMUA RECORD SRV & A/CNAME ===

_minecraft._tcp.play.evdev.my.id. 300 IN SRV 0 5 32912 cheerleader-circa.tun.ply.gg.

play.evdev.my.id. 300 IN CNAME cheerleader-circa.tun.ply.gg.

cheerleader-circa.tun.ply.gg. 300 IN A 147.185.221.220

play.evdev.my.id. 299 IN CNAME cheerleader-circa.tun.ply.gg.

cheerleader-circa.tun.ply.gg. 300 IN AAAA 2602:fbaf:800::dc

play.evdev.my.id. 299 IN CNAME cheerleader-circa.tun.ply.gg.

=== CEK FORCED-HOSTS VELOCITY ===

[sudo: authenticate] Password:

53:[forced-hosts]

54- # Configure your forced hosts here.

55-

56-[advanced]

57- # How large a Minecraft packet has to be before we compress it. Setting this to zero will

58- # compress all packets, and setting it to -1 will disable compression entirely.

59- compression-threshold = 256

60- # How much compression should be done (from 0-9). The default is -1, which uses the

61- # default level of 6.

--

78: show-ping-requests = false

79- # By default, Velocity will attempt to gracefully handle situations where the user unexpectedly

80- # loses connection to the server without an explicit disconnect message by attempting to fall the

81- # user back, except in the case of read timeouts. BungeeCord will disconnect the user instead. You

82- # can disable this setting to use the BungeeCord behavior.

83- failover-on-unexpected-server-disconnect = true

84- # Declares the proxy commands to 1.13+ clients.

85- announce-proxy-commands = true

86- # Enables the logging of commands

=== UJI HANDSHAKE DOMAIN ASLI ===

FAIL host=play.evdev.my.id:25565: ConnectionResetError(104, 'Connection reset by peer')

FAIL host=play.evdev.my.id.:25565: ConnectionResetError(104, 'Connection reset by peer')

FAIL host=play.evdev.my.id:32912: ConnectionResetError(104, 'Connection reset by peer')

OK host=cheerleader-circa.tun.ply.gg:32912 (139 ms) -> {'color': '#09ADD3', 'text': 'A Velocity Server'}

evankece325@evknz:~$

Penyebabnya sudah teridentifikasi: koneksi diputus (ConnectionResetError(104, 'Connection reset by peer')) hanya ketika isi paket handshake Minecraft membawa nama domain play.evdev.my.id.

Keempat uji tersebut terhubung ke alamat dan port TCP yang persis sama (cheerleader-circa.tun.ply.gg:32912), sehingga DNS bukan penyebab pemutusan koneksi (baris CNAME tampil tiga kali di output dig hanya karena perintah dijalankan terpisah untuk A, AAAA, dan CNAME, sedangkan IP 147.185.221.220 dan 2602:fbaf:800::dc memastikan subdomain sudah dalam mode DNS only dan tidak terproxy awan oranye Cloudflare). Begitu string host diganti dari play.evdev.my.id menjadi cheerleader-circa.tun.ply.gg, respons MOTD langsung kembali normal dalam 139 ms.

Karena [forced-hosts] di velocity.toml kosong, pemutusan ini hampir pasti dilakukan oleh sisi playit.gg yang menolak hostname play.evdev.my.id karena belum terdaftar/terhubung pada tunnel Minecraft Java tersebut (beberapa konfigurasi tunnel memfilter handshake berdasarkan hostname untuk routing domain).

1. Pastikan Penolakan Terjadi di playit.gg (Bukan di Velocity)
Jalankan uji pembanding ini di terminal Ubuntu untuk mengirim play.evdev.my.id langsung ke Velocity lokal (127.0.0.1:25565) tanpa melewati playit.gg:

Bash
python3 - <<'PY'
import json, socket, struct, time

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
        if not c: raise EOFError(f"putus di {len(buf)}/{n}")
        buf += c
    return buf

def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7F) << (7 * i)
        if not (b & 0x80): return v
    raise ValueError("varint invalid")

for addr, port, hdr in [
    ("127.0.0.1", 25565, "play.evdev.my.id"),
    ("cheerleader-circa.tun.ply.gg", 32912, "play.evdev.my.id"),
    ("cheerleader-circa.tun.ply.gg", 32912, "cheerleader-circa.tun.ply.gg"),
]:
    t0 = time.monotonic()
    try:
        with socket.create_connection((addr, port), timeout=5) as s:
            s.settimeout(5)
            hb = hdr.encode()
            hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"
            s.sendall(vi(len(hs)) + hs + b"\x01\x00")
            rvi(s); rvi(s); slen = rvi(s)
            d = json.loads(rx(s, slen).decode("utf-8", "replace"))
            print(f"OK   target={addr}:{port} hdr={hdr} ({int((time.monotonic()-t0)*1000)} ms) -> {d.get('description')}")
    except Exception as e:
        print(f"FAIL target={addr}:{port} hdr={hdr} -> {e!r}")
PY
Verifikasi: Jika baris pertama (127.0.0.1:25565 hdr=play.evdev.my.id) mencetak OK sementara baris kedua (cheerleader-circa.tun.ply.gg:32912 hdr=play.evdev.my.id) mencetak FAIL ConnectionResetError(104), berarti 100% terkonfirmasi playit.gg yang memutus paket dengan hostname play.evdev.my.id.

2. Perbaiki di Sisi playit.gg (Pilih Salah Satu Opsi)
Opsi A — Gunakan Alamat Resmi Tunnel (Paling Cepat, Tanpa Ubah Dashboard)
Di menu Multiplayer Minecraft, pilih trplmc → klik Edit.

Ubah Server Address dari play.evdev.my.id menjadi cheerleader-circa.tun.ply.gg:32912, lalu klik Done.

Verifikasi: Klik Refresh pada daftar server; bar sinyal hijau dan tulisan A Velocity Server langsung tampil tanpa Can't connect to server.

Opsi B — Tetap Pakai play.evdev.my.id Lewat Custom/External Domain di playit.gg
Masuk ke dashboard akun playit.gg, buka menu pengelolaan domain (Domains / External Domains) dan tambahkan domain play.evdev.my.id.

Selesaikan langkah verifikasi kepemilikan domain yang diminta di DNS Cloudflare (lalu tunggu propagasi DNS).

Buka konfigurasi tunnel cheerleader-circa.tun.ply.gg:32912 di dashboard playit.gg, lalu kaitkan/assign play.evdev.my.id ke tunnel tersebut. (Ketersediaan fitur domain kustom bergantung pada paket akun playit.gg yang aktif saat ini.)

Verifikasi: Jalankan ulang perintah uji di Langkah 1; baris target=cheerleader-circa.tun.ply.gg:32912 hdr=play.evdev.my.id berubah dari FAIL menjadi OK, dan play.evdev.my.id menampilkan MOTD di Minecraft.

Opsi C — Ganti ke Tunnel Tipe TCP Murni (Jika Custom Domain Tidak Tersedia)
Di dashboard playit.gg, buat tunnel baru bertipe TCP (bukan Minecraft Java) yang mengarah ke port lokal 25565 (127.0.0.1:25565). Tunnel TCP biasa tidak membaca/memfilter isi paket handshake Minecraft, sehingga play.evdev.my.id tidak akan memicu Connection Reset.

Perbarui record DNS di Cloudflare → DNS → Records untuk _minecraft._tcp.play.evdev.my.id (SRV) dan play.evdev.my.id (CNAME) agar mengarah ke alamat host dan port tunnel TCP baru tersebut (pertahankan status DNS only / awan abu-abu).

Hapus tunnel Minecraft Java lama hanya setelah tunnel TCP baru dipastikan berjalan normal.

Verifikasi: Uji alamat play.evdev.my.id di menu Multiplayer Minecraft setelah ipconfig /flushdns di Windows; MOTD tampil normal dan proses join berjalan lancar.

3. Opsional: Tampilkan MOTD dari MiniMOTD di Paper
Setelah trplmc sudah memunculkan MOTD A Velocity Server, jika ingin menggantinya ke tampilan MiniMOTD (Another MOTD / much wow dengan max player 69):

Edit /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml pada bagian [ping-passthrough]:

Ini, TOML
[ping-passthrough]
    version = true
    players = true
    description = true
    favicon = false
    modinfo = false
Simpan file dan restart container Velocity (f32b74ed) dari panel.

Verifikasi: Klik Refresh di daftar server Minecraft dan pastikan MOTD berubah mengikuti konfigurasi plugins/MiniMOTD/main.conf di Paper.

Jika setelah Langkah 1 baris pertama ternyata ikut FAIL (bukan hanya baris kedua), atau kalau opsi B/C tidak tampil di menu dashboard playit.gg kamu, tempelkan hasil output Langkah 1 di sini agar bisa langsung disesuaikan.

OK target=127.0.0.1:25565 hdr=play.evdev.my.id (3 ms) -> {'color': '#09ADD3', 'text': 'A Velocity Server'}

FAIL target=cheerleader-circa.tun.ply.gg:32912 hdr=play.evdev.my.id -> ConnectionResetError(104, 'Connection reset by peer')

OK target=cheerleader-circa.tun.ply.gg:32912 hdr=cheerleader-circa.tun.ply.gg (158 ms) -> {'color': '#09ADD3', 'text': 'A Velocity Server'}

evankece325@evknz:~$

Output tersebut memastikan 100% bahwa penyebabnya berada di sisi playit.gg, bukan Velocity, Paper, maupun konfigurasi DNS Cloudflare. Velocity lokal langsung membalas play.evdev.my.id dalam 3 ms, sedangkan cheerleader-circa.tun.ply.gg:32912 langsung memutus koneksi (ConnectionResetError(104)) begitu paket handshake membawa play.evdev.my.id alih-alih alamat tunnel bawaannya.

Tunnel bertipe Minecraft Java di playit.gg memeriksa nama domain di paket handshake, sehingga domain kustom yang belum terdaftar di sisi playit.gg langsung di-reset. Pilih salah satu dari tiga jalur berikut untuk menyelesaikannya (diurutkan dari yang paling cepat):

1. Paling Cepat: Ganti Alamat ke Alamat Bawaan Tunnel
Di menu Multiplayer Minecraft, pilih trplmc → klik Edit.

Ganti Server Address dari play.evdev.my.id menjadi cheerleader-circa.tun.ply.gg:32912, lalu simpan.
Verifikasi: Klik Refresh dan pastikan bar sinyal hijau serta tulisan A Velocity Server tampil tanpa Can't connect to server.

2. Tetap Pakai play.evdev.my.id: Daftarkan Domain di playit.gg
Buka dashboard akun playit.gg, masuk ke bagian pengelolaan domain kustom/eksternal (jika tersedia pada paket akunmu), lalu tambahkan play.evdev.my.id.

Ikuti verifikasi DNS yang diminta di dashboard Cloudflare (jika ada) dan kaitkan domain tersebut ke tunnel cheerleader-circa.tun.ply.gg:32912.
Verifikasi: Jalankan perintah uji di bawah menggunakan HOST="cheerleader-circa.tun.ply.gg" dan PORT=32912; hasil harus berubah menjadi OK.

3. Tetap Pakai play.evdev.my.id Tanpa Domain Kustom: Pindah ke Tunnel TCP Polos
Di dashboard playit.gg, buat tunnel baru bertipe TCP (bukan Minecraft Java) yang mengarah ke 127.0.0.1:25565. Tunnel TCP polos tidak memfilter hostname di paket handshake Minecraft. Biarkan tunnel UDP port 19132 untuk Geyser tetap aktif jika masih dipakai pemain Bedrock.

Di Cloudflare → DNS → Records, perbarui dua record berikut (tetap mode DNS only / awan abu-abu):

CNAME play.evdev.my.id → arahkan ke hostname tunnel TCP baru.

SRV _minecraft._tcp.play.evdev.my.id → ubah Target ke hostname baru dan Port ke port tunnel baru (Priority 0, Weight 5).

Jalankan ipconfig /flushdns di PowerShell Windows, lalu hapus tunnel Minecraft Java lama hanya setelah tunnel TCP baru dipastikan lancar.
Verifikasi: Jalankan perintah uji di bawah dengan HOST dan PORT baru, lalu tekan Refresh pada play.evdev.my.id di Minecraft.

Perintah Uji Cepat Setelah Perubahan (Langkah 2 atau 3)
Ganti nilai HOST dan PORT sesuai tunnel yang aktif, lalu jalankan di terminal Ubuntu:

Bash
HOST="cheerleader-circa.tun.ply.gg" PORT=32912 python3 - <<'PY'
import json, os, socket, struct
host, port, hdr = os.environ["HOST"], int(os.environ["PORT"]), "play.evdev.my.id"
vi = lambda n: b"".join([bytes([(n>>7*i)&0x7f | (0x80 if (n>>7*(i+1)) else 0)]) for i in range(5) if i==0 or (n>>7*i)])
def rx(s, n):
    b = b""
    while len(b) < n:
        c = s.recv(n - len(b))
        if not c: raise EOFError("koneksi ditutup")
        b += c
    return b
def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7f) << (7*i)
        if not (b & 0x80): return v
    raise ValueError("varint invalid")
try:
    with socket.create_connection((host, port), timeout=5) as s:
        s.settimeout(5)
        hb = hdr.encode()
        hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"
        s.sendall(vi(len(hs)) + hs + b"\x01\x00")
        rvi(s); rvi(s)
        d = json.loads(rx(s, rvi(s)).decode("utf-8", "replace"))
        print("OK:", d.get("description"))
except Exception as e:
    print("GAGAL:", repr(e))
PY
Verifikasi: Output menampilkan OK: {'color': '#09ADD3', 'text': 'A Velocity Server'} (atau tampilan MiniMOTD jika [ping-passthrough] nanti sudah diaktifkan).

Jika kamu menemui kendala di dashboard playit.gg (misalnya opsi domain kustom terkunci atau ingin memastikan tunnel TCP baru sudah benar), beri tahu pilihan mana yang ingin dipakai—atau jika play.evdev.my.id sudah beres, kita bisa lanjut merapikan TAB v5.0.7.jar dan ViaVersionStatus.zip.filepart serta mengaktifkan passthrough MiniMOTD.

Dari halaman playit.gg/account/setup yang kamu buka, ada tiga titik navigasi yang relevan untuk menyelesaikan masalah ConnectionResetError(104) pada play.evdev.my.id: tab Tunnels di bilah atas, tombol + Create new tunnel, dan tombol Get a custom domain. Banner Get more from Playit with Premium masih tampil, yang biasanya menandakan akun belum memakai paket berbayar—jadi opsi paling aman untuk dicoba terlebih dahulu adalah jalur tunnel TCP polos (atau mengecek apakah akunmu mengizinkan external domain secara gratis).   
image_a5b0c5.png

Jangan klik New Agent Wizard karena agen playitd di server Ubuntu kamu sudah berjalan aktif.   
image_a5b0c5.png

Cara 1: Buat Tunnel TCP Polos Lewat + Create new tunnel (Paling Disarankan Jika Gratis)
Tunnel bertipe TCP murni meneruskan paket tanpa memeriksa nama domain di handshake Minecraft, sehingga play.evdev.my.id tidak akan diputus oleh playit.gg.

Cek daftar tunnel yang sedang aktif terlebih dahulu.
Klik tab Tunnels di bilah menu atas. Lihat berapa tunnel yang saat ini terpakai (termasuk cheerleader-circa.tun.ply.gg:32912 dan tunnel UDP Bedrock/Geyser 19132 jika ada), serta apakah ada menu pengaturan domain langsung di dalam tunnel Minecraft Java tersebut. Jangan hapus tunnel lama dulu kecuali slot pembuatan tunnel penuh.
Verifikasi: Kamu dapat melihat status tunnel aktif (cheerleader-circa.tun.ply.gg:32912) dan tahu apakah slot tunnel baru masih tersedia.   
image_a5b0c5.png

Buka formulir pembuatan tunnel baru.
Kembali ke tab Setup, lalu klik + Create new tunnel.
Verifikasi: Halaman formulir pembuatan tunnel muncul dan menampilkan pilihan agen serta tipe tunnel (Tunnel Type).   
image_a5b0c5.png

Isi konfigurasi tunnel TCP ke port Velocity.

Agent: Pilih agen Ubuntu yang sudah aktif (sama dengan yang dipakai tunnel Minecraft Java saat ini).

Tunnel Type: Pilih TCP (atau Generic TCP — jangan pilih Minecraft Java).

Local IP / Origin: 127.0.0.1

Local Port: 25565 (port proxy Velocity kamu).
Simpan/buat tunnel tersebut dan tunggu hingga alamat publik barunya selesai dialokasikan.
Verifikasi: Tunnel baru berstatus aktif/terhubung di tab Tunnels dan menampilkan hostname + port baru (formatnya biasanya nama-acak.ply.gg:PORT).

Perbarui record DNS di Cloudflare (mode DNS only).
Buka dashboard Cloudflare → DNS → Records untuk domain evdev.my.id, lalu ubah dua record berikut agar mengarah ke hostname dan port tunnel TCP baru:

CNAME play (play.evdev.my.id) → ganti Target ke hostname tunnel TCP baru (pastikan tetap awan abu-abu / DNS only).

SRV _minecraft._tcp.play → ganti Target ke hostname baru dan Port ke port tunnel baru (Priority 0, Weight 5).
Biarkan tunnel dan record UDP port 19132 untuk Geyser/Bedrock tetap apa adanya.
Verifikasi: Setelah menyimpan perubahan, jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal Ubuntu dan pastikan outputnya sudah mengembalikan hostname serta port baru.

Bersihkan cache DNS dan uji koneksi dengan hostname play.evdev.my.id.
Jalankan perintah ini di PowerShell Windows:

PowerShell
ipconfig /flushdns
Lalu jalankan uji handshake di terminal Ubuntu (ganti HOST_BARU dan PORT_BARU sesuai alamat tunnel TCP baru):

Bash
HOST="HOST_BARU" PORT=PORT_BARU python3 - <<'PY'
import json, os, socket, struct
host, port, hdr = os.environ["HOST"], int(os.environ["PORT"]), "play.evdev.my.id"
vi = lambda n: b"".join([bytes([(n>>7*i)&0x7f | (0x80 if (n>>7*(i+1)) else 0)]) for i in range(5) if i==0 or (n>>7*i)])
def rx(s, n):
    b = b""
    while len(b) < n:
        c = s.recv(n - len(b))
        if not c: raise EOFError("koneksi ditutup")
        b += c
    return b
def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7f) << (7*i)
        if not (b & 0x80): return v
    raise ValueError("varint invalid")
try:
    with socket.create_connection((host, port), timeout=5) as s:
        s.settimeout(5)
        hb = hdr.encode()
        hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"
        s.sendall(vi(len(hs)) + hs + b"\x01\x00")
        rvi(s); rvi(s)
        d = json.loads(rx(s, rvi(s)).decode("utf-8", "replace"))
        print("OK:", d.get("description"))
except Exception as e:
    print("GAGAL:", repr(e))
PY
Verifikasi: Terminal mencetak OK: {'color': '#09ADD3', 'text': 'A Velocity Server'}, dan saat menekan Refresh pada play.evdev.my.id di Minecraft, bar sinyal hijau beserta MOTD langsung tampil. Baru setelah ini kamu boleh menghapus tunnel Minecraft Java lama jika sudah tidak terpakai.

Cara 2: Cek Opsi Get a custom domain (Jika Ingin Tetap di Tunnel Minecraft Java)
Di halaman Setup, klik tombol Get a custom domain.
Verifikasi: Layar menampilkan opsi untuk memilih domain bawaan playit.gg, menghubungkan domain sendiri (external domain), atau penawaran paket Premium.   
image_a5b0c5.png

Jika tersedia pilihan menghubungkan domain eksternal (play.evdev.my.id) tanpa wajib upgrade berbayar, tambahkan play.evdev.my.id, selesaikan verifikasi DNS yang diminta di Cloudflare, lalu kaitkan ke tunnel cheerleader-circa.tun.ply.gg:32912. Jika layar justru meminta langganan Premium atau pembelian domain baru, kembali ke halaman Setup dan gunakan Cara 1.
Verifikasi: Setelah domain terverifikasi dan terhubung ke tunnel, jalankan ulang skrip uji di langkah 5 Cara 1 dengan HOST="cheerleader-circa.tun.ply.gg" dan PORT=32912 hingga hasilnya berubah menjadi OK.

Jika di halaman Tunnels, formulir + Create new tunnel, atau Get a custom domain ada opsi TCP / slot tunnel yang terkunci atau tampilannya berbeda, kirimkan screenshot halaman tersebut supaya langkahnya bisa langsung disesuaikan dengan isi menu di akunmu.

Dari halaman Tunnels tersebut, terlihat ada tiga tunnel aktif yang semuanya berjalan di bawah agen from-key-5c7f:

Minecraft Bedrock: cheerleader-refusal.tun.ply.gg:19132 (147.185.221.216:9029, trafik 317.5 KB today) — biarkan tetap aktif jika server masih mendukung pemain Bedrock.

Minecraft Java (aktif): cheerleader-circa.tun.ply.gg (trafik 7.7 MB today) — tunnel yang saat ini terhubung ke DNS play.evdev.my.id.

Minecraft Java (tanpa trafik): mcgraw-protests.tun.ply.gg (tidak ada angka trafik today) — kemungkinan tunnel Java ganda/sisa percobaan lama.   
image_a5b3ee.png

Untuk memperbaiki play.evdev.my.id agar tidak lagi diputus (ConnectionResetError(104)), ikuti langkah berikut secara berurutan:

1. Cek Isi Tunnel cheerleader-circa.tun.ply.gg Terlebih Dahulu
Klik baris cheerleader-circa.tun.ply.gg di halaman Tunnels.   
image_a5b3ee.png

Pastikan apakah ada opsi untuk menambahkan external/custom domain langsung ke tunnel tersebut (kalau tersedia gratis tanpa meminta upgrade Premium, kamu cukup mendaftarkan play.evdev.my.id di sana lalu lewati Langkah 2–3).

Catat juga apakah alokasi port yang tampil di dalam tunnel ini memang 32912 dan mengarah ke port lokal 25565.

Verifikasi: Kamu sudah memastikan apakah ada opsi domain gratis di dalam tunnel cheerleader-circa.tun.ply.gg atau harus memakai jalur tunnel TCP polos di Langkah 2.

2. Buat Tunnel TCP Baru via + New Tunnel
Jika fitur domain kustom meminta paket Premium (atau tidak tersedia), buat tunnel bertipe TCP murni supaya playit.gg tidak membaca atau menolak hostname play.evdev.my.id pada paket handshake:

Kembali ke halaman Tunnels, lalu klik tombol oranye + New Tunnel.   
image_a5b3ee.png

Pilih pengaturan berikut:

Agent: from-key-5c7f (sama dengan ketiga tunnel yang aktif sekarang).   
image_a5b3ee.png

Tunnel Type: Pilih TCP (generic TCP — jangan pilih Minecraft Java).

Local IP: 127.0.0.1

Local Port: 25565 (port Velocity).

Simpan dan tunggu sampai playit.gg mengalokasikan alamat publik (hostname/IP dan port baru).
(Catatan: Jika muncul batas jumlah tunnel penuh, hapus dulu tunnel Java yang kosong mcgraw-protests.tun.ply.gg, lalu ulangi pembuatan tunnel TCP baru. Jangan hapus cheerleader-circa.tun.ply.gg sebelum tunnel baru teruji).   
image_a5b3ee.png

Verifikasi: Di halaman Tunnels, muncul entri baru bertipe TCP dengan titik status hijau serta hostname/IP dan port publik baru.

3. Perbarui Record DNS play.evdev.my.id di Cloudflare
Buka Cloudflare → DNS → Records untuk evdev.my.id, lalu arahkan dua record berikut ke alamat tunnel TCP baru (pastikan tetap DNS only / awan abu-abu):

Record alamat untuk play (play.evdev.my.id):

Jika tunnel baru memberikan hostname (mis. contoh.tun.ply.gg), ubah target record CNAME play ke hostname tersebut.

Jika tunnel baru hanya memberikan IP angka, hapus/ganti record CNAME tersebut menjadi record A yang mengarah ke IP angka itu.

Record SRV _minecraft._tcp.play:

Priority: 0, Weight: 5

Port: ganti dari 32912 ke port tunnel TCP baru

Target: ganti dari cheerleader-circa.tun.ply.gg ke hostname/target tunnel TCP baru

Biarkan tunnel cheerleader-refusal.tun.ply.gg:19132 (Bedrock) dan record DNS-nya tidak diubah.   
image_a5b3ee.png

Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal Ubuntu dan pastikan outputnya sudah menampilkan hostname/target serta port tunnel TCP baru.

4. Uji Handshake play.evdev.my.id dan Refresh di Minecraft
Di PowerShell Windows, bersihkan cache DNS:

PowerShell
ipconfig /flushdns
Di terminal Ubuntu, uji ping handshake dengan mengganti HOST_BARU dan PORT_BARU sesuai alamat tunnel TCP baru:

Bash
HOST="HOST_BARU" PORT=PORT_BARU python3 - <<'PY'
import json, os, socket, struct
host, port, hdr = os.environ["HOST"], int(os.environ["PORT"]), "play.evdev.my.id"
vi = lambda n: b"".join([bytes([(n>>7*i)&0x7f | (0x80 if (n>>7*(i+1)) else 0)]) for i in range(5) if i==0 or (n>>7*i)])
def rx(s, n):
    b = b""
    while len(b) < n:
        c = s.recv(n - len(b))
        if not c: raise EOFError("koneksi ditutup")
        b += c
    return b
def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7f) << (7*i)
        if not (b & 0x80): return v
    raise ValueError("varint invalid")
try:
    with socket.create_connection((host, port), timeout=5) as s:
        s.settimeout(5)
        hb = hdr.encode()
        hs = b"\x00" + vi(777) + vi(len(hb)) + hb + struct.pack(">H", port) + b"\x01"
        s.sendall(vi(len(hs)) + hs + b"\x01\x00")
        rvi(s); rvi(s)
        d = json.loads(rx(s, rvi(s)).decode("utf-8", "replace"))
        print("OK:", d.get("description"))
except Exception as e:
    print("GAGAL:", repr(e))
PY
Buka menu Multiplayer Minecraft, lalu klik Refresh pada entri play.evdev.my.id.

Verifikasi: Terminal mencetak OK: {'color': '#09ADD3', 'text': 'A Velocity Server'}, dan di Minecraft muncul bar sinyal hijau beserta MOTD tanpa pesan Can't connect to server.

5. Rapikan Tunnel Lama Setelah Berhasil
Setelah play.evdev.my.id berjalan stabil lewat tunnel TCP baru:

Hapus tunnel Minecraft Java lama cheerleader-circa.tun.ply.gg dan mcgraw-protests.tun.ply.gg (jika memang sudah tidak dipakai) dari halaman Tunnels.


image_a5b3ee.png
Verifikasi: Daftar Tunnels hanya menyisakan tunnel Minecraft Bedrock (cheerleader-refusal.tun.ply.gg:19132) dan tunnel TCP baru untuk Java agar tidak ada konflik maupun tunnel menganggur.   
image_a5b3ee.png

Jika saat mengklik + New Tunnel opsi TCP tidak muncul, meminta Upgrade Premium, atau isi menu di dalam cheerleader-circa.tun.ply.gg terlihat berbeda, kirimkan screenshot halaman tersebut agar langkahnya bisa langsung disesuaikan.   
image_a5b3ee.png

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 80 dari 151
FILE-INI          : part_080_dari_151.md
KATA-GLOBAL       : #321,997 s.d. #326,595 dari 650,101 kata
SHA256-ISI        : c5de5f8caba3
ID-KELUAR         : [BATAS-080]  --> cocokkan dengan ID-MASUK di awal part_081_dari_151.md
BERLANJUT-KE      : part_081_dari_151.md (dimulai di kata global #326,596)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... di dalam cheerleader-circa.tun.ply.gg terlihat berbeda, kirimkan screenshot halaman tersebut agar langkahnya bisa langsung disesuaikan. image_a5b3ee.png"
AWAL-BAGIAN-BARU  : "Dari halaman overview tunnel cheerleader-circa.tun.ply.gg, ada tombol oranye Change domain serta tab Origin Configuration dan ..."
=============================================================== -->
