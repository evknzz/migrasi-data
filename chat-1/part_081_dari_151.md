<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 81 dari 151
FILE-INI          : part_081_dari_151.md
KATA-GLOBAL       : #326,596 s.d. #331,175 dari 650,101 kata (4,580 kata)
SHA256-ISI        : cd22635d8efc
ID-MASUK          : [BATAS-080]  <-- cocokkan dengan ID-KELUAR di akhir part_080_dari_151.md
TERSAMBUNG-DARI   : part_080_dari_151.md (berakhir di kata global #326,595)
AKHIR-BAGIAN-LALU : "... di dalam cheerleader-circa.tun.ply.gg terlihat berbeda, kirimkan screenshot halaman tersebut agar langkahnya bisa langsung disesuaikan. image_a5b3ee.png"
AWAL-BAGIAN-INI   : "Dari halaman overview tunnel cheerleader-circa.tun.ply.gg, ada tombol oranye Change domain serta tab Origin Configuration dan ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Dari halaman overview tunnel cheerleader-circa.tun.ply.gg, ada tombol oranye Change domain serta tab Origin Configuration dan Protection yang perlu diperiksa terlebih dahulu sebelum memutuskan membuat tunnel baru. Biarkan tombol merah Disable tetap tidak disentuh selama pengujian agar koneksi pemain yang sudah memakai alamat tunnel bawaan tidak terputus.   
image_a60a62.png

1. Cek Tombol Change domain (Paling Cepat Jika Domain Eksternal Tersedia)
Klik tombol oranye Change domain di sebelah kanan kotak cheerleader-circa.tun.ply.gg.   
image_a60a62.png

Periksa pilihan yang tampil di dalam jendela tersebut:

Jika ada opsi untuk menghubungkan domain sendiri (external / custom domain) tanpa harus berlangganan Playit Premium, masukkan play.evdev.my.id lalu selesaikan verifikasi DNS di Cloudflare jika diminta.

Jika menu tersebut hanya menawarkan pilihan subdomain playit.gg atau meminta upgrade Playit Premium (seperti banner promo dan opsi lokasi $5/month di halaman ini), tutup jendela tersebut dan langsung beralih ke Langkah 3.
Verifikasi: Jika play.evdev.my.id berhasil terhubung melalui Change domain, jalankan ulang skrip uji Python dari pesan sebelumnya dengan HOST="cheerleader-circa.tun.ply.gg" dan PORT=32912—outputnya harus berubah menjadi OK: {'color': '#09ADD3', 'text': 'A Velocity Server'}.   
image_a60a62.png

2. Periksa Tab Origin Configuration dan Protection
Klik tab Origin Configuration dan pastikan alamat lokal tujuan mengarah ke 127.0.0.1 port 25565 (port Velocity) tanpa fitur PROXY protocol tambahan yang belum diaktifkan di velocity.toml.

Klik tab Protection untuk memastikan apakah ada pengaturan filter hostname atau proteksi koneksi yang bisa disesuaikan agar permintaan handshake dengan domain kustom tidak langsung di-reset.
Verifikasi: Pengaturan origin sudah sesuai ke 127.0.0.1:25565 dan kamu sudah mengetahui ada atau tidaknya opsi filter hostname di tab Protection.


image_a60a62.png
3. Beralih ke Tunnel TCP Polos (Jika Change domain Meminta Premium)
Jika Change domain tidak menyediakan opsi domain eksternal gratis dan tidak ada filter hostname yang bisa dimatikan di tab Protection, buat tunnel TCP murni yang tidak membaca isi paket handshake Minecraft:

Klik tab Tunnels di bilah navigasi atas, lalu klik tombol oranye + New Tunnel.   
image_a5b3ee.png
+ 1

Pilih agen from-key-5c7f dan tipe tunnel TCP (bukan Minecraft Java), lalu arahkan ke 127.0.0.1:25565. (Jika slot pembuatan tunnel penuh, hapus dulu tunnel Java mcgraw-protests.tun.ply.gg yang belum memiliki trafik).   
image_a5b3ee.png

Perbarui record CNAME play.evdev.my.id dan SRV _minecraft._tcp.play.evdev.my.id di Cloudflare DNS (tetap mode DNS only) ke hostname dan port tunnel TCP baru.
Verifikasi: Jalankan ipconfig /flushdns di PowerShell Windows, uji dengan skrip Python memakai HOST dan PORT tunnel baru hingga muncul OK, lalu tekan Refresh pada play.evdev.my.id di Minecraft untuk memastikan bar sinyal hijau dan MOTD langsung tampil.

Kirimkan screenshot isi jendela setelah kamu mengklik Change domain (dan isi tab Protection jika ada opsi yang relevan) agar langkah berikutnya bisa langsung diarahkan sesuai menu yang muncul di akunmu.   
image_a60a62.png

Pesan No domains on your account yet. pada jendela tersebut mengonfirmasi alasan playit.gg memutus koneksi saat paket handshake membawa play.evdev.my.id — domain itu memang belum terdaftar di akunmu.   
image_a60ddf.png

1. Tambahkan play.evdev.my.id Lewat Modal Ini
Klik kolom Search or enter a new domain name, ketik play.evdev.my.id, lalu klik tombol biru Add a custom domain (atau langsung klik Add a custom domain jika kolom tersebut hanya berfungsi untuk mencari domain yang sudah terdaftar).
Verifikasi: Layar berpindah ke halaman penambahan/verifikasi domain eksternal — atau menampilkan informasi paket jika fitur tersebut meminta upgrade berbayar / pembelian domain.

Jika opsi domain eksternal tersedia tanpa biaya tambahan, masukkan play.evdev.my.id lalu ikuti instruksi verifikasi DNS yang muncul di layar pada Cloudflare → DNS → Records untuk evdev.my.id. Pastikan record play.evdev.my.id yang mengarah ke server Minecraft tetap berstatus DNS only (awan abu-abu). Setelah verifikasi selesai, buka kembali menu Change domain pada tunnel cheerleader-circa.tun.ply.gg dan pilih play.evdev.my.id.
Verifikasi: Di jendela Change tunnel's domain, play.evdev.my.id sudah muncul sebagai domain terhubung (bukan lagi No domains on your account yet.).

Uji ulang koneksi handshake memakai hostname play.evdev.my.id dari terminal Ubuntu:

Bash
python3 - <<'PY'
import json, socket, struct
host, port, hdr = "cheerleader-circa.tun.ply.gg", 32912, "play.evdev.my.id"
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
        if not c: raise EOFError("koneksi ditutup")
        buf += c
    return buf
def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7F) << (7 * i)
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
Verifikasi: Output berubah dari ConnectionResetError(104) menjadi OK: {'color': '#09ADD3', 'text': 'A Velocity Server'}, dan saat menekan Refresh pada play.evdev.my.id di Minecraft, bar sinyal hijau beserta MOTD tampil normal.   
image_a60ddf.png

2. Alternatif Jika Add a custom domain Meminta Bayar / Upgrade
Kalau halaman setelah Add a custom domain mewajibkan langganan berbayar atau pembelian domain baru, tutup jendela tersebut dengan tombol × dan pindah ke tunnel TCP polos (tunnel TCP tidak memfilter nama domain di handshake Minecraft):

Buka tab Tunnels di bilah navigasi atas, lalu klik + New Tunnel. Jika slot tunnel penuh, hapus dulu tunnel Java mcgraw-protests.tun.ply.gg yang belum memiliki trafik (biarkan cheerleader-circa.tun.ply.gg dan cheerleader-refusal.tun.ply.gg:19132 tetap aktif selama pengujian).
Verifikasi: Formulir pembuatan tunnel baru terbuka.

Pilih agen from-key-5c7f, tipe tunnel TCP (bukan Minecraft Java), lalu arahkan ke 127.0.0.1:25565.
Verifikasi: Tunnel baru muncul di tab Tunnels dengan status hijau beserta hostname/IP dan port publik baru.

Di Cloudflare → DNS → Records, perbarui CNAME play.evdev.my.id (ganti ke A jika yang diberikan hanya IP angka) serta SRV _minecraft._tcp.play.evdev.my.id agar mengarah ke hostname/IP dan port baru tersebut dengan mode DNS only. Setelah itu, jalankan ipconfig /flushdns di PowerShell Windows dan uji ulang memakai skrip di atas dengan mengganti nilai host dan port ke alamat tunnel baru.
Verifikasi: dig +short SRV _minecraft._tcp.play.evdev.my.id mengembalikan alamat dan port tunnel baru, skrip mencetak OK, dan tombol Refresh di Minecraft menampilkan MOTD pada play.evdev.my.id.   
image_a5b3ee.png
+ 1

Kirimkan tangkapan layar halaman yang muncul setelah kamu mengklik Add a custom domain jika ada instruksi DNS verifikasi atau batasan paket yang perlu dicek bersama.

Halaman Get a Custom Domain yang terbuka saat ini hanya untuk membeli subdomain milik Playit (Playit Domains dan Game Servers seharga $6/yr, atau Playit Premium seharga $36/year yang sudah mencakup .playit.plus, .vtt.party, dan .mctun.net), bukan untuk menghubungkan domain milikmu sendiri seperti play.evdev.my.id. Kamu tidak perlu membeli apa pun di halaman ini.   
image_a6121d.png
+ 1

Solusi paling praktis tanpa biaya tambahan adalah berpindah dari tunnel bertipe Minecraft Java ke tunnel TCP polos agar playit.gg tidak lagi memeriksa atau mereset handshake yang membawa play.evdev.my.id:

Tutup halaman pembelian dan kembali ke tab Tunnels
Klik Tunnels di bilah navigasi atas (jika ingin memastikan sekali lagi apakah ada menu domain eksternal di akunmu, kamu bisa mengecek menu Account sebentar—kalau tidak ada opsi domain eksternal gratis, langsung kembali ke Tunnels).
Verifikasi: Daftar tunnel tampil kembali dan memuat cheerleader-refusal.tun.ply.gg:19132, cheerleader-circa.tun.ply.gg, serta mcgraw-protests.tun.ply.gg.   
image_a5b3ee.png

Buat tunnel baru bertipe TCP
Klik tombol oranye + New Tunnel, lalu isi konfigurasi berikut:

Agent: from-key-5c7f

Tunnel Type: TCP (generic TCP — jangan pilih Minecraft Java)

Local IP: 127.0.0.1

Local Port: 25565 (port Velocity)
(Jika muncul batas jumlah tunnel penuh, hapus dulu tunnel Java yang kosong mcgraw-protests.tun.ply.gg; biarkan cheerleader-circa.tun.ply.gg dan tunnel Bedrock cheerleader-refusal.tun.ply.gg:19132 tetap aktif selama pengujian).
Verifikasi: Di daftar Tunnels muncul entri baru bertipe TCP dengan titik status hijau beserta hostname/IP dan port publik baru.   
image_a5b3ee.png

Perbarui record DNS play.evdev.my.id di Cloudflare
Buka Cloudflare → DNS → Records untuk evdev.my.id dan perbarui dua record berikut (pastikan statusnya tetap DNS only / awan abu-abu):

CNAME play → arahkan ke hostname tunnel TCP baru (jika Playit hanya memberi IP angka, ganti record ini menjadi A yang mengarah ke IP tersebut).

SRV _minecraft._tcp.play → ubah Target dan Port ke alamat serta port tunnel TCP baru (Priority 0, Weight 5).
Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal Ubuntu dan pastikan keluarannya sudah menampilkan target dan port tunnel baru.

Bersihkan cache DNS Windows dan uji di Minecraft
Jalankan perintah berikut di PowerShell Windows:

PowerShell
ipconfig /flushdns
Setelah itu, buka menu Multiplayer di Minecraft lalu tekan Refresh pada entri play.evdev.my.id (kalau ingin menguji dari terminal Ubuntu dulu, jalankan ulang skrip uji Python sebelumnya dengan HOST dan PORT baru).
Verifikasi: Entri play.evdev.my.id menampilkan bar sinyal hijau dan MOTD A Velocity Server tanpa pesan Can't connect to server.

Hapus tunnel Java lama setelah stabil
Setelah play.evdev.my.id tampil normal dan bisa dimasuki, hapus cheerleader-circa.tun.ply.gg (serta mcgraw-protests.tun.ply.gg jika belum dihapus) dari halaman Tunnels.
Verifikasi: Halaman Tunnels hanya menyisakan tunnel Bedrock (cheerleader-refusal.tun.ply.gg:19132) dan tunnel TCP baru untuk Java.   
image_a5b3ee.png

Kalau saat mengklik + New Tunnel opsi TCP tidak tersedia atau meminta langganan berbayar, opsi tercepat tanpa biaya adalah mengganti alamat trplmc di Minecraft langsung menjadi cheerleader-circa.tun.ply.gg:32912 (yang sudah terbukti normal) — atau kirimkan tangkapan layar formulir + New Tunnel ke sini supaya kita sesuaikan langkahnya.   
image_a5b3ee.png

Langkah pertama (Where is your server running?) sudah benar karena mengarah ke from-key-5c7f · Online dengan Playit Agent 2.1.0. Pada langkah 2 (What are you hosting?), jangan memilih Minecraft Java—pilih kartu Other software (Any other game or program, over TCP or UDP) di bagian bawah agar tunnel tidak memfilter hostname play.evdev.my.id di paket handshake.   
image_a8549a.png

Lanjutkan pengaturan dengan urutan berikut:

Pilih Other software lalu klik Continue
Klik kotak Other software di bawah bagian Popular, pastikan pilihan sudah tersorot, lalu tekan tombol oranye Continue. (Biarkan Website (HTTPS) dilewati karena itu khusus web dan berlabel Premium).
Verifikasi: Halaman berpindah ke tahap pemilihan protokol/pengaturan port untuk tunnel baru.   
image_a8549a.png

Isi pengaturan tunnel TCP ke port Velocity
Pada halaman berikutnya, atur tunnel sebagai berikut lalu simpan:

Protocol / Tipe: pilih TCP saja (bukan UDP)

Local IP / Origin: 127.0.0.1

Local Port: 25565

(Jika muncul batas jumlah tunnel penuh, hapus dulu tunnel Java mcgraw-protests.tun.ply.gg yang belum ada trafiknya; biarkan cheerleader-circa.tun.ply.gg dan tunnel Bedrock cheerleader-refusal.tun.ply.gg:19132 tetap aktif selama pengujian.)
Verifikasi: Di tab Tunnels, muncul entri baru bertipe TCP dengan titik status hijau beserta hostname/IP dan port publik baru.   
image_a5b3ee.png

Perbarui record DNS play.evdev.my.id di Cloudflare
Buka Cloudflare → DNS → Records untuk evdev.my.id, lalu arahkan dua record berikut ke alamat tunnel TCP baru (pastikan statusnya tetap DNS only / awan abu-abu):

CNAME play → arahkan ke hostname tunnel baru (jika Playit hanya memberi IP angka, ganti record ini menjadi A ke IP tersebut).

SRV _minecraft._tcp.play → ubah Target dan Port ke alamat serta port tunnel baru (Priority 0, Weight 5).

Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id di terminal Ubuntu dan pastikan keluarannya sudah mengembalikan target dan port baru.

Bersihkan cache DNS Windows dan uji play.evdev.my.id
Jalankan perintah ini di PowerShell Windows:

PowerShell
ipconfig /flushdns
Setelah itu, klik Refresh pada entri play.evdev.my.id di menu Multiplayer Minecraft (atau jalankan ulang skrip uji Python dari pesan sebelumnya dengan mengganti HOST dan PORT ke alamat tunnel baru).
Verifikasi: Bar sinyal hijau dan MOTD A Velocity Server tampil di Minecraft tanpa Can't connect to server.

Bersihkan tunnel Java lama setelah stabil
Begitu play.evdev.my.id tampil normal dan berhasil dimasuki, hapus cheerleader-circa.tun.ply.gg (serta mcgraw-protests.tun.ply.gg jika belum dihapus) dari tab Tunnels.
Verifikasi: Daftar Tunnels hanya menyisakan tunnel Bedrock (cheerleader-refusal.tun.ply.gg:19132) dan tunnel TCP baru untuk Java.   
image_a5b3ee.png

Jika setelah menekan Continue opsi protokol TCP pada Other software ternyata terkunci di paket Playit Premium atau tampil pilihan tipe yang membingungkan, kirimkan tangkapan layar halaman berikutnya tersebut agar langsung disesuaikan (opsi gratis paling cepat tetap bisa memakai alamat langsung cheerleader-circa.tun.ply.gg:32912).

Dari jendela Other software tersebut, hanya koneksi UDP yang berstatus Free, sedangkan TCP dan TCP + UDP keduanya terkunci di paket Premium. Jangan memilih UDP karena Minecraft Java Edition (termasuk paket ping MOTD) wajib berjalan di atas protokol TCP—klik Cancel untuk menutup jendela tersebut.   
image_a857be.png

Karena tunnel TCP polos gratis tidak tersedia di playit.gg, berikut tiga opsi penyelesaian yang bisa kamu pilih:

Opsi 1 — Gratis & Langsung Jalan: Pakai Alamat Tunnel Playit Langsung
Klik Cancel di jendela Other software, lalu buka menu Multiplayer di Minecraft. Verifikasi: Jendela tertutup tanpa membuat tunnel UDP baru.

Pilih trplmc → klik Edit, ganti Server Address dari play.evdev.my.id menjadi cheerleader-circa.tun.ply.gg:32912, lalu klik Done. Verifikasi: Tekan Refresh dan pastikan bar sinyal hijau serta MOTD A Velocity Server tampil tanpa pesan Can't connect to server.

(Opsional) Hapus tunnel Java yang tidak memiliki trafik (mcgraw-protests.tun.ply.gg) dari tab Tunnels, dan biarkan tunnel Bedrock cheerleader-refusal.tun.ply.gg:19132 tetap aktif. Verifikasi: Tab Tunnels hanya menampilkan tunnel Bedrock dan tunnel Java aktif cheerleader-circa.tun.ply.gg.   
image_a5b3ee.png
+ 1

Opsi 2 — Gratis & Tetap Pakai play.evdev.my.id: Ganti Jalur di Luar playit.gg
Tailscale (cocok untuk pemain terbatas): Servermu sudah aktif di 100.77.122.17:25565 dan sebelumnya lolos ping dengan hostname play.evdev.my.id dalam 3 ms. Jika semua pemain berada dalam jaringan Tailscale yang sama, ubah CNAME play.evdev.my.id di Cloudflare menjadi record A (DNS only) ke 100.77.122.17, lalu hapus record SRV _minecraft._tcp.play.evdev.my.id agar client tidak tetap diarahkan ke playit.gg. Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id (harus kosong) lalu Refresh play.evdev.my.id dari perangkat yang terhubung ke Tailscale.

Port forwarding router atau alternatif tunnel TCP: Jika router jaringanmu memiliki IP publik non-CGNAT (atau kamu punya VPS kecil untuk relay/proxy TCP), teruskan port TCP 25565 ke server Ubuntu—atau gunakan layanan tunneling TCP lain yang tidak memfilter hostname Minecraft di handshake—lalu perbarui record A/CNAME dan SRV _minecraft._tcp.play.evdev.my.id di Cloudflare (DNS only). Verifikasi: Jalankan ulang skrip uji Python dengan alamat dan port baru hingga mencetak OK: {'color': '#09ADD3', 'text': 'A Velocity Server'}.

Catatan soal Cloudflare Tunnel (cloudflared): Jangan mengarahkan trafik Minecraft Java publik ke cloudflared, karena setiap pemain wajib memasang dan menjalankan cloudflared di komputernya masing-masing untuk meneruskan port 25565.

(Sebelum benar-benar meninggalkan pengaturan playit.gg, kamu juga bisa membuka tab Protection di halaman tunnel cheerleader-circa.tun.ply.gg sekali untuk memastikan tidak ada pengaturan filter hostname yang bisa dimatikan.)   
image_a60a62.png

Opsi 3 — Tetap Pakai play.evdev.my.id Lewat playit.gg (Berbayar)
Jika ingin tetap menggunakan playit.gg, tunnel TCP pada menu Other software terbuka lewat Playit Premium ($5/month atau $36/year). Setelah berlangganan, buat tunnel TCP ke port 25565, lalu perbarui record A/CNAME dan SRV play.evdev.my.id di Cloudflare (DNS only) ke hostname/IP dan port tunnel baru. Verifikasi: Jalankan ipconfig /flushdns di PowerShell Windows, lalu tekan Refresh pada play.evdev.my.id di Minecraft hingga bar hijau dan MOTD tampil normal.   
image_a6121d.png
+ 3

Langkah Lanjutan: Aktifkan MiniMOTD & Rapikan Plugin Paper
Selagi menentukan jalur domain di atas, kamu bisa langsung menampilkan MiniMOTD dari Paper (Another MOTD / much wow, max 69) sekaligus membersihkan sisa plugin duplikat:

Ubah [ping-passthrough] di velocity.toml:
Edit /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml pada bagian [ping-passthrough] menjadi:

Ini, TOML
[ping-passthrough]
    version = true
    players = true
    description = true
    favicon = false
    modinfo = false
Verifikasi: Jalankan sudo grep -A 5 "\[ping-passthrough\]" /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml dan pastikan version, players, serta description sudah bernilai true.

Pindahkan plugin duplikat dan file .filepart di Paper:

Bash
sudo mkdir -p /root/plugin-backup-9c4f24b6
sudo mv "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/TAB v5.0.7.jar" \
        "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/ViaVersionStatus.zip.filepart" \
        /root/plugin-backup-9c4f24b6/
Verifikasi: Jalankan ls /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/ | grep -iE "tab|viaversionstatus" dan pastikan hanya tersisa TAB v6.2.1.jar.

Restart Velocity dan Paper dari panel:
Buka [https://panel.evdev.my.id](https://panel.evdev.my.id), restart kedua server, lalu klik Refresh pada cheerleader-circa.tun.ply.gg:32912 (atau 100.77.122.17:25565) di Minecraft. Verifikasi: Bar sinyal hijau menampilkan Another MOTD / much wow dengan jumlah pemain 0/69.

Kalau ingin lanjut mengecek isi tab Protection dulu, beralih ke alternatif tunnel/Tailscale, atau kembali membereskan masalah upload file besar di Pterodactyl, kabari saja mau fokus ke yang mana.

ketiga opsi menurutku tidak cocok

Kalau syaratnya tetap pakai play.evdev.my.id, gratis, dan pemain umum tidak perlu memasang aplikasi tambahan, maka jalur yang tersisa di luar tiga opsi sebelumnya adalah memindahkan lapisan forwarding TCP ke alternatif gratis yang tidak memfilter hostname Minecraft di paket handshake — atau memanfaatkan koneksi IPv6 langsung jika tersedia.

1. Relay TCP Sendiri di VPS Cloud Free Tier (Paling Stabil & Tanpa :port)
Berbeda dari menyewa VPS berbayar, kamu bisa memanfaatkan tier gratis cloud VPS (misalnya Oracle Cloud Always Free, jika pendaftaran akun dan ketersediaan region mendukung) sebagai relay TCP statis untuk server Ubuntu di rumah:

Buat satu instance VM kecil dengan IP publik statis, lalu buka port TCP 25565 pada firewall cloud dan OS VPS. Verifikasi: Port 25565 tidak terblokir di aturan security list/firewall VPS.

Hubungkan server Ubuntu kamu ke VPS menggunakan reverse tunnel ringan seperti frp, rathole, autossh (ssh -R), atau WireGuard + port forwarding yang meneruskan trafik TCP 25565 VPS ke 127.0.0.1:25565 (Velocity). Verifikasi: Koneksi dari luar ke IP_VPS:25565 sampai ke Velocity lokal.

Di Cloudflare → DNS → Records, cukup buat satu record A play.evdev.my.id mengarah ke IP_VPS (status DNS only) dan hapus record SRV lama. Verifikasi: Jalankan dig +short A play.evdev.my.id hingga mengembalikan IP_VPS dan Refresh play.evdev.my.id di Minecraft (tidak perlu :port dan tidak ada filter hostname).

Keunggulannya dibanding layanan tunnel gratis: alamat dan port tidak berubah saat restart, tidak ada inspeksi hostname play.evdev.my.id, dan latensi ke region Asia Tenggara biasanya jauh lebih rendah daripada playit.gg.

2. Ganti ke Tunnel TCP Gratis Lain + SRV Cloudflare (Tanpa Daftar Cloud VPS)
Layanan raw TCP tunnel meneruskan byte TCP apa adanya tanpa menolak nama domain di handshake Minecraft, sehingga pemain tetap cukup mengetik play.evdev.my.id:

Tunnel TCP umum: kandidat seperti bore (bore.pub atau self-hosted), ngrok (TCP endpoint), pinggy, atau localtonet.

Proxy khusus Minecraft: Minekube Connect (dirancang khusus untuk jaringan Velocity/Paper tanpa port forwarding).

Sebelum memilih salah satunya sebagai alamat utama, cek dulu kebijakan paket gratis terbarunya (beberapa layanan mewajibkan verifikasi kartu, membatasi durasi sesi/kuota bandwidth, mengganti port secara acak setiap kali restart, atau membatasi dukungan domain kustom hanya di paket tertentu):

Jalankan client tunnel pilihanmu di server Ubuntu mengarah ke 127.0.0.1:25565 (Velocity). Verifikasi: Tunnel memberikan alamat host dan port publik yang aktif (dan jika pakai port dinamis, perhatikan apakah port berubah setiap layanan restart).

Arahkan CNAME play.evdev.my.id (atau A jika berupa IP angka) dan SRV _minecraft._tcp.play.evdev.my.id di Cloudflare (DNS only) ke alamat dan port tunnel tersebut. Verifikasi: Jalankan dig +short SRV _minecraft._tcp.play.evdev.my.id dan pastikan mengembalikan target serta port baru.

Jalankan ipconfig /flushdns di PowerShell Windows lalu uji ping play.evdev.my.id di Minecraft. Verifikasi: Bar sinyal hijau dan MOTD tampil normal tanpa ConnectionResetError(104). (Jika tunnel yang dipilih mengganti port setiap restart, pembaruan record SRV di Cloudflare masih bisa diotomasi dengan skrip API DNS Cloudflare.)

3. Akses Langsung Lewat IPv6 Publik (Tanpa Tunnel Sama Sekali)
Beberapa ISP tetap memberikan alamat IPv6 publik ke pelanggan meskipun IPv4-nya berada di balik CGNAT. Jika jaringan server dan akses pengaturan firewall router mendukungnya, kamu bisa melepas tunnel sama sekali:

Cek apakah server Ubuntu memiliki IPv6 publik yang aktif:

Bash
ip -6 addr show scope global && curl -6 -m 5 ifconfig.me
Verifikasi: Terminal menampilkan alamat IPv6 global (bukan diawali fe80:: atau fd::) dan curl -6 mengembalikan alamat IPv6 publik yang sama.

Buka port TCP 25565 masuk pada firewall router (IPv6 pinhole/firewall rule) dan firewall Ubuntu (ufw jika aktif) menuju alamat IPv6 server tersebut. Verifikasi: Port TCP 25565 pada alamat IPv6 publik dapat dijangkau dari luar jaringan.

Di Cloudflare DNS (DNS only), arahkan record AAAA play.evdev.my.id ke IPv6 publik tersebut, lalu hapus record CNAME dan SRV lama. Verifikasi: Jalankan dig +short AAAA play.evdev.my.id dan Refresh di Minecraft.

Catatan penting: jalur ini hanya bisa diakses oleh pemain yang jaringan internetnya juga mendukung IPv6 — pemain di jaringan IPv4-only tidak akan bisa terhubung.

4. Cek Satu Bagian Terakhir di playit.gg Sebelum Pindah
Penolakan play.evdev.my.id pada tunnel Minecraft Java gratis tidak bisa diakali hanya dengan mengubah record CNAME/SRV Cloudflare karena hostname itu dikirim oleh client Minecraft di dalam paket handshake. Sebelum benar-benar meninggalkan playit.gg, pastikan isi dua tab yang belum sempat diperiksa pada tunnel cheerleader-circa.tun.ply.gg:

Buka tab Origin Configuration dan Protection pada halaman overview tunnel cheerleader-circa.tun.ply.gg. Verifikasi: Pastikan memang tidak ada opsi izin hostname kustom, mode passthrough, atau filter handshake yang bisa dimatikan.

Dari keempat alternatif di atas, mana yang paling cocok dengan kondisimu — atau kendala spesifik apa yang membuat tiga opsi sebelumnya tidak cocok (misalnya wajib tetap memakai playit.gg, tidak punya kartu/akses ke router, atau pemain tidak boleh memakai aplikasi tambahan)? Setelah kamu pilih satu jalur, saya langsung buatkan perintah pemasangannya siap salin.

apa saja penyedia layanan vps free tier

Untuk kebutuhan self-hosting atau relay TCP seperti yang sedang kamu cari (misalnya untuk play.evdev.my.id), penyedia layanan VPS gratis terbagi ke dalam tiga kategori utama: permanen (Always Free), gratis sementara / berbasis kredit, dan program khusus mahasiswa.

Perhatikan juga perubahan besar per akhir 2026: beberapa penyedia memangkas kuota gratisnya (terutama Oracle Cloud dan AWS), jadi hindari panduan lama yang masih menyebut kuota 24 GB di Oracle atau 750 jam EC2 gratis di AWS.

1. VPS Permanen (Always Free, Tanpa Batas Waktu)
Penyedia	Spesifikasi & Kuota Gratis	Kartu Kredit?	Catatan Penting
Oracle Cloud Always Free	
Ampere A1 (Arm): 1.500 OCPU-jam & 9.000 GB-jam/bulan (setara 2 OCPU / 12 GB RAM always-on, bisa 1–2 VM)


AMD Micro: 2 VM (masing-masing 1/8 OCPU, 1 GB RAM)


Storage & Bandwidth: 200 GB Block Volume, 10 TB egress/bulan

Ya (verifikasi ketat, kartu debit ber-PIN/prabayar/virtual ditolak)	Kuota Arm dipangkas setengah dari 4 OCPU/24 GB menjadi 2 OCPU/12 GB sejak 15 Juni 2026. Kapasitas region populer sering penuh (out of host capacity), dan VM bisa diambil kembali (reclaim) jika selama 7 hari persentil ke-95 CPU, jaringan, dan memori (untuk A1) di bawah 20%.
Google Cloud Free Tier	1× e2-micro (shared-core, 1 GB RAM) + 30 GB standard persistent disk	Ya (akun billing aktif)	Hanya gratis di 3 region AS (us-west1, us-central1, us-east1). Jebakan biaya tersembunyi: IPv4 publik dikenai tarif $0.005/jam (~$3.65/bulan) karena gratis hanya 1 jam/bulan (IPv6 gratis), dan egress default Premium Tier hanya gratis 1 GB/bulan (atau 200 GiB/bulan jika pindah ke Standard Tier).
Ringkasan praktis untuk relay Minecraft: Untuk jalur TCP relay publik yang ringan dan bebas biaya bulanan tersembunyi, Oracle Cloud Always Free tetap paling kuat karena mencakup IPv4 publik gratis dan kuota egress 10 TB/bulan — selama kamu bisa lolos verifikasi kartu dan mendapat slot kapasitas di home region pilihan (region Singapura biasanya penuh, jadi pertimbangkan region Asia lain saat mendaftar).

2. Gratis Sementara (Berbasis Waktu atau Kredit)
Microsoft Azure Free Account (12 Bulan VM + $200 / 30 Hari): Akun baru mendapatkan kredit $200 selama 30 hari serta kuota bulanan 750 jam masing-masing untuk VM B1s, B2pts v2 (Arm), dan B2ats v2 (AMD) selama 12 bulan pertama — membutuhkan kartu verifikasi. Setelah bulan ke-12 berakhir, VM tidak lagi gratis dan akan ditagih tarif reguler.

AWS Free Tier (Hingga 6 Bulan / $200 Kredit): Sejak 15 Juli 2025, akun baru AWS tidak lagi mendapatkan paket khusus 750 jam/bulan t2.micro/t3.micro terpisah; gantinya adalah paket Free Account Plan dengan kredit $100 saat daftar (plus hingga $100 tambahan dari aktivitas onboarding) yang berlaku maksimal 6 bulan atau sampai kredit habis, tanpa tagihan otomatis sebelum di-upgrade ke paket berbayar.

Trial Cloud Pendek (30 Hari): Google Cloud Trial memberi kredit $300 (90 hari) dan Kamatera memberi kredit $100 (30 hari, dengan batas trafik 1 TB). Cocok untuk pengujian cepat, bukan untuk server permanen.

3. Opsi Mahasiswa (Tanpa Kartu Kredit!)
Jika kamu punya email kampus aktif (atau dokumen bukti status mahasiswa seperti KTM/surat keterangan aktif kuliah), ini adalah jalur termudah tanpa perlu kartu kredit:

Azure for Students: Gratis tanpa kartu kredit, memberikan kredit $100/tahun (bisa diperpanjang setiap tahun selama masih berstatus mahasiswa aktif) ditambah kuota bulanan 750 jam untuk VM burstable B1s, B2pts v2 (Arm), dan B2ats v2 (AMD). Jika kredit habis, layanan akan berhenti alih-alih menagih kartu.

GitHub Student Developer Pack: Mencakup akses Azure for Students ($100 kredit + layanan cloud) bagi pelajar/mahasiswa usia 18+. (Catatan: promo kredit $200 DigitalOcean dari GitHub Student Pack sudah berakhir di 2026.)

4. Alternatif Non-VPS (Hanya untuk Web / App, Bukan Relay TCP)
Layanan seperti Render (gratis dengan batas 750 jam/bulan, sleep setelah 15 menit idle), Cloudflare Workers, Google Cloud Run, dan Vercel gratis permanen untuk web atau API, tetapi tidak cocok untuk meneruskan port TCP mentah seperti Minecraft Java 25565.

(Hati-hati juga jika menemukan situs yang mengklaim "Hostinger VPS Gratis" — itu umumnya mengarah ke garansi uang kembali 30 hari, bukan free tier sejati.)

Untuk konteks play.evdev.my.id yang sedang kita bereskan tadi, Azure for Students (region terdekat ke Indonesia seperti Southeast Asia / Singapura) biasanya jauh lebih mudah didaftarkan dan langsung jalan tanpa kartu kredit dibanding Oracle Cloud yang ketat soal kartu dan kapasitas host. Kalau kamu berencana menggunakan salah satunya untuk relay TCP 25565, beri tahu penyedia mana yang mau dipakai supaya saya bantu siapkan konfigurasi frp/rathole atau WireGuard-nya.

Spesifikasi vps seperti apa yang diperlukan

Karena beban berat Minecraft (Paper, world generation, plugin, dan proxy Velocity) tetap diproses di server rumah, VPS tidak butuh spesifikasi tinggi. Fungsinya cukup menjadi gerbang depan (relay TCP/UDP) ber-IP publik statis yang meneruskan trafik lewat reverse tunnel seperti frp, rathole, atau WireGuard.

Perbandingan Spesifikasi yang Dibutuhkan
Komponen	Hanya Relay TCP/UDP (Direkomendasikan)	Sekalian Jalankan Velocity + Geyser di VPS
CPU	1 vCPU (bahkan shared/burstable sudah lebih dari cukup)	2 vCPU
RAM	512 MB – 1 GB (proses relay cuma makan ~5–30 MB)	2 GB – 4 GB (heap JVM + Geyser + OS)
Storage	10 – 20 GB SSD (cukup untuk OS Linux & log)	20 – 30 GB SSD
IP Publik	1 IPv4 statis (wajib untuk record A Cloudflare tanpa :port)	1 IPv4 statis
Bandwidth (Egress)	Minimal 100 GB/bulan (ideal 500 GB – 1 TB+ jika ramai)	Minimal 100 GB/bulan (ideal 500 GB – 1 TB+)
Lokasi Region	Jakarta atau Singapura (target ping ~10–40 ms)	Jakarta atau Singapura
Arsitektur CPU	x86_64 maupun ARM64 (semuanya didukung frp/rathole/WireGuard)	x86_64 atau ARM64
4 Hal Kritis yang Lebih Penting daripada CPU/RAM
Kuota Bandwidth (Egress) & Hitung-Hitungan Nyata:
CPU dan RAM jarang jadi bottleneck di server relay—justru kuota trafik keluar (egress) yang menentukan. Secara umum, Minecraft Java memakan sekitar 50–120 MB/jam per pemain aktif (bisa melonjak lebih tinggi saat banyak pemain menjelajah chunk baru secara bersamaan).

Simulasi: 8 pemain aktif × 3 jam/hari × 30 hari × 100 MB ≈ 72 GB/bulan (ditambah overhead tunnel dan pemain Bedrock). Untuk komunitas kecil-menengah, 100 GB sudah cukup tipis/ngepas; untuk server ramai sepanjang hari, cari minimal 500 GB–1 TB/bulan.

Lokasi Region (Bukan Sekadar "Gratis"):
Jangan tergoda VPS gratis ber-region Amerika Serikat karena setiap paket pemain harus bolak-balik lintas benua (ping bisa menembus 180–250 ms). Selalu prioritaskan Jakarta atau Singapura.

Port Firewall yang Harus Dibuka:
Selain TCP 25565 untuk Java, buka juga UDP 19132 di VPS supaya trafik Bedrock/Geyser ikut melewati relay sendiri—bonusnya, kamu bisa sekalian melepas tunnel playit.gg Bedrock (cheerleader-refusal.tun.ply.gg:19132). Sisakan satu port tambahan untuk kontrol tunnel (misalnya TCP 7000 untuk frp atau UDP 51820 untuk WireGuard).

Dukungan Penerusan IP Asli (Real IP):
Pada relay TCP mentah, Velocity di server rumah akan membaca semua pemain berasal dari satu IP (IP tunnel/VPS), sehingga fitur IP-ban, rate-limit, dan log anti-bot jadi tidak akurat. Pilih VPS yang bebas mengizinkan instalasi WireGuard atau frp dengan fitur PROXY protocol (proxy_protocol_version = v2 di sisi frp + haproxy-protocol = true di velocity.toml) agar IP asli pemain tetap diteruskan dengan utuh.

Kecocokan dengan Pilihan VPS Free Tier
Azure for Students (B2ats v2 x64 atau B2pts v2 Arm64 — 2 vCPU, 1 GiB RAM): Dari sisi compute sudah lebih dari cukup untuk relay dan tersedia region Indonesia Central (Jakarta) maupun Singapura (jika slot VM di Jakarta sedang dibatasi untuk kuota mahasiswa). Termasuk kuota egress gratis 100 GB/bulan, namun perhatikan dua pemotong kredit $100/tahun-nya: IPv4 statis Standard dikenai tarif $0.005/jam (~$3.65/bulan, alias sekitar $44/tahun), dan trafik di atas 100 GB di region Asia kena $0.12/GB (atau $0.11/GB jika mengubah routing preference ke jaringan Transit ISP/Internet). Ditambah pemilihan OS disk standar berukuran kecil, kredit $100/tahun masih bisa menahan biaya relay skala kecil selama setahun penuh tanpa keluar uang.

Oracle Cloud Always Free (AMD Micro 1 GB RAM atau Ampere A1): Secara spesifikasi jaringan tetap paling ideal untuk relay karena IPv4 publik gratis dan kuota egress jauh di atas 100 GB/bulan—cocok jika jumlah pemain aktif tinggi dan tidak mau pusing memikirkan batas kuota trafik bulanan. Tantangannya murni di verifikasi kartu dan antrean kapasitas region Asia.

Google Cloud Free Tier (e2-micro): Secara RAM (1 GB) sebenarnya cukup untuk relay, tetapi kurang layak karena region gratisnya hanya di AS (ping tinggi), ada biaya IPv4 publik bulanan, dan kuota egress gratis Premium Tier-nya sangat ketat.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 81 dari 151
FILE-INI          : part_081_dari_151.md
KATA-GLOBAL       : #326,596 s.d. #331,175 dari 650,101 kata
SHA256-ISI        : cd22635d8efc
ID-KELUAR         : [BATAS-081]  --> cocokkan dengan ID-MASUK di awal part_082_dari_151.md
BERLANJUT-KE      : part_082_dari_151.md (dimulai di kata global #331,176)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... (ping tinggi), ada biaya IPv4 publik bulanan, dan kuota egress gratis Premium Tier-nya sangat ketat."
AWAL-BAGIAN-BARU  : "Jika kamu berencana mendaftar Azure for Students atau Oracle Cloud, cukup kejar 1–2 vCPU, 1 ..."
=============================================================== -->
