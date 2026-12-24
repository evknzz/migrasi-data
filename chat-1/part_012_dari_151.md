<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 12 dari 151
FILE-INI          : part_012_dari_151.md
KATA-GLOBAL       : #44,155 s.d. #48,180 dari 650,101 kata (4,026 kata)
SHA256-ISI        : 1873e8e3c089
ID-MASUK          : [BATAS-011]  <-- cocokkan dengan ID-KELUAR di akhir part_011_dari_151.md
TERSAMBUNG-DARI   : part_011_dari_151.md (berakhir di kata global #44,154)
AKHIR-BAGIAN-LALU : "... os.listdir(vol_root): cand = os.path.join(vol_root, d) if os.path.isdir(os.path.join(cand, "world")) or os.path.isfile(os.path.join(cand, "server.properties")): src_dir = cand break"
AWAL-BAGIAN-INI   : "nc_user, bdir = get_nextcloud_backup_dir() if not src_dir or not bdir or not nc_user: await ctx.send("❌ ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    nc_user, bdir = get_nextcloud_backup_dir()
    if not src_dir or not bdir or not nc_user:
        await ctx.send("❌ Direktori volume Minecraft atau Nextcloud tidak ditemukan.")
        return

    status_msg = await ctx.send("⏳ Memulai proses backup dunia Minecraft ke Nextcloud...")
    data = cache_data["payload"] or await collect_all_data()
    srv = data["servers"][0] if data["servers"] else None
    headers = {"Authorization": f"Bearer {CLIENT_KEY}", "Accept": "application/json", "Content-Type": "application/json"}

    async def send_mc(cmd_str: str):
        if srv and CLIENT_KEY:
            try:
                async with httpx.AsyncClient(timeout=5.0) as client:
                    await client.post(
                        f"{PANEL_URL}/api/client/servers/{srv['id']}/command",
                        headers=headers,
                        json={"command": cmd_str},
                    )
            except Exception:
                pass

    archive_name = f"mc-backup-{time.strftime('%Y%m%d-%H%M%S')}.tar.gz"
    dest_path = os.path.join(bdir, archive_name)
    t0 = time.time()
    try:
        await send_mc("save-off")
        await send_mc("save-all flush")
        await asyncio.sleep(2)
        await asyncio.to_thread(create_tar_archive, src_dir, dest_path, bdir)
    finally:
        await send_mc("save-on")

    await trigger_nextcloud_scan(nc_user)
    dur = round(time.time() - t0, 1)
    size_mb = os.path.getsize(dest_path) / (1024 * 1024)
    await status_msg.edit(
        content=f"✅ Backup selesai dalam **{dur} detik**!\n• File: `{archive_name}` (**{size_mb:.1f} MB**)\n• Lokasi: Nextcloud `/Minecraft-Backups`"
    )
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

4. Bangun Ulang Container dan Uji Backup
Terapkan pembaruan status-monitor:

Bash
cd ~/homelab/status-page
docker compose up -d --build
Verifikasi: Container status-monitor kembali berjalan normal tanpa galat.

Uji Backup Lewat Discord & Periksa di Nextcloud:

Buka Discord dan ketik !backup, tunggu hingga bot membalas dengan ukuran file .tar.gz, lalu coba !backups.

Buka Nextcloud di browser (http://<IP-WIFI>:8081), masuk ke folder Minecraft-Backups, dan pastikan arsip .tar.gz hasil backup langsung muncul dan siap diunduh kapan saja.

Setelah backup otomatis berjalan, kita tinggal menyisakan Modul 4: Cross-Play Bedrock (GeyserMC + Floodgate) & Domain Lokal Nginx Proxy Manager. Kabari jika sudah siap melanjutkan!

lewati fitur ini, apa fitur selanjutnya

Fitur berikutnya adalah Modul 4: Cross-Play Minecraft Bedrock (GeyserMC + Floodgate) & Domain Lokal Nginx Proxy Manager agar pemain Minecraft HP/Bedrock dapat bergabung ke server PaperMC sekaligus mengganti akses nomor port layanan web (:8080, :8081, :8090) menjadi alamat domain lokal yang rapi.

Bagian A: Aktifkan Cross-Play Bedrock dengan GeyserMC & Floodgate
Agar pemain Minecraft Bedrock dapat masuk tanpa memerlukan akun Java Edition, pasang plugin GeyserMC dan Floodgate serta buka pemetaan port UDP 19132 pada container Pterodactyl.

Tambahkan Alokasi Port 19132 ke Server di Pterodactyl Panel
Meskipun UFW sudah mengizinkan port 19132, Docker tidak akan meneruskan trafik UDP ke dalam server Minecraft sebelum port tersebut didaftarkan di Pterodactyl:

Buka http://<IP-WIFI>:8080/admin/nodes -> pilih Main Node -> tab Allocation.

Pada kotak Assign New Allocations di sebelah kanan, isi IP Address dengan 0.0.0.0 dan Ports dengan 19132, lalu klik Submit.

Masuk ke menu Servers -> pilih server Minecraft milikmu -> tab Network -> klik Assign Allocation (atau pilih 0.0.0.0:19132 dari daftar alokasi) agar port 19132 terikat ke container server.

Pastikan aturan UDP di firewall host aktif dengan menjalankan sudo ufw allow 19132/udp di terminal.

Unduh Geyser-Spigot.jar dan Floodgate-Spigot.jar ke Folder plugins/
Jalankan perintah berikut di terminal server untuk mengunduh versi terbaru kedua plugin langsung ke direktori plugins server Minecraft dan menyesuaikan kepemilikan berkasnya untuk Pterodactyl (uid 999 / gid 988):

Bash
SERVER_VOL=$(sudo find /var/lib/pterodactyl/volumes -maxdepth 2 -name "server.properties" -exec dirname {} \; | head -n1)
sudo mkdir -p "${SERVER_VOL}/plugins"
sudo curl -fL "https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/spigot" -o "${SERVER_VOL}/plugins/Geyser-Spigot.jar"
sudo curl -fL "https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/spigot" -o "${SERVER_VOL}/plugins/Floodgate-Spigot.jar"
sudo chown -R pterodactyl:pterodactyl "${SERVER_VOL}/plugins"
Setelah unduhan selesai, Restart server Minecraft dari Pterodactyl Panel (atau ketik !power restart di Discord) agar kedua plugin menghasilkan berkas konfigurasinya.

Hubungkan Autentikasi GeyserMC ke Floodgate
Buka File Manager server di Pterodactyl Panel -> masuk ke folder plugins/Geyser-Spigot/ -> buka config.yml (atau edit via sudo nano "${SERVER_VOL}/plugins/Geyser-Spigot/config.yml"):

Di bawah bagian bedrock:, pastikan port: 19132 dan clone-remote-port: false.

Di bawah bagian remote:, ubah baris auth-type: online menjadi auth-type: floodgate agar pemain Bedrock tidak diminta login akun Java.

Simpan berkas lalu Restart kembali server Minecraft.

Uji Koneksi dari Minecraft Bedrock (Android / iOS / Windows)
Buka Minecraft Bedrock di HP atau laptop yang terhubung ke Wi-Fi yang sama, masuk ke tab Servers -> Add Server, isi Server Address dengan IP Wi-Fi aktif server (10.80.0.75 saat di kampus atau IP kost saat di kost) dan Port 19132, lalu tekan Play.

Bagian B: Atur Domain Lokal Rapi di Nginx Proxy Manager
Gunakan Nginx Proxy Manager (port 81) agar seluruh antarmuka web homelab dapat dibuka lewat nama host yang mudah diingat tanpa mengetik nomor port.

Tambahkan Proxy Host di Nginx Proxy Manager
Buka http://<IP-WIFI>:81 di browser, masuk ke menu Hosts -> Proxy Hosts -> Add Proxy Host, lalu buat tiga entri berikut (gunakan IP Wi-Fi server aktif pada kolom Forward Hostname / IP):

Domain Names	Scheme	Forward Hostname / IP	Forward Port	Opsi Tambahan
panel.homelab.local	http	<IP-WIFI>	8080	Aktifkan Websockets Support & Block Common Exploits
cloud.homelab.local	http	<IP-WIFI>	8081	Aktifkan Block Common Exploits
status.homelab.local	http	<IP-WIFI>	8090	Aktifkan Websockets Support
Daftarkan Nama Domain Lokal di Perangkat Klien (Laptop Utama)
Karena domain .local ini berjalan secara privat tanpa DNS publik, tambahkan pemetaannya pada berkas hosts di laptop utama yang kamu pakai mengakses dashboard:

Windows: Jalankan Notepad sebagai Administrator, buka C:\Windows\System32\drivers\etc\hosts, lalu tambahkan baris berikut di bagian paling bawah (ganti 10.80.0.75 sesuai IP Wi-Fi server saat ini):

Plaintext
10.80.0.75 panel.homelab.local cloud.homelab.local status.homelab.local
Linux Mint: Jalankan echo "10.80.0.75 panel.homelab.local cloud.homelab.local status.homelab.local" | sudo tee -a /etc/hosts.

Verifikasi Akses Tanpa Port
Buka [http://status.homelab.local](http://status.homelab.local), [http://panel.homelab.local](http://panel.homelab.local), dan [http://cloud.homelab.local](http://cloud.homelab.local) di browser laptop utamamu untuk memastikan seluruh layanan langsung terbuka tanpa nomor port.

Apakah kamu ingin langsung menerapkan dukungan Cross-Play Bedrock GeyserMC terlebih dahulu, atau ada kebutuhan optimasi performa server Minecraft (seperti Aikar's Flags untuk alokasi 13 GB RAM dan pre-generate world)?

tunggu sebentar, ini bagaimana?

Galat The allocation id field is required muncul karena kolom Default Allocation pada bagian Allocation Management masih kosong (Select a Default Allocation). Hal ini terjadi karena pilihan alokasi port belum diklik atau Main Node belum memiliki slot IP dan port kosong yang tersedia.   
image_1a171e.png

1
Periksa Pilihan pada Dropdown Default Allocation
1 menit
Klik kolom Default Allocation yang bertuliskan Select a Default Allocation di bawah bagian Allocation Management. Jika muncul pilihan alamat IP dan port (misalnya 0.0.0.0:25565), klik pilihan tersebut lalu gulir ke bawah untuk menekan Create Server. Jika daftar dropdown kosong atau tidak ada port yang bisa dipilih, lanjutkan ke langkah berikutnya.
Verifikasi: Kotak Default Allocation menampilkan pasangan IP dan port, bukan lagi tulisan Select a Default Allocation.

2
Tambahkan Alokasi Port Baru pada Main Node
2 menit
Buka menu Nodes di bilah kiri panel (Admin - Nodes), klik Main Node, lalu masuk ke tab Allocation. Pada kotak Assign New Allocations di sisi kanan, isi IP Address dengan 0.0.0.0 dan isi Ports dengan nomor port yang belum terpakai (misalnya 25565 untuk proxy, atau 25566 jika 25565 sudah dipakai server lain), lalu klik Submit.
Verifikasi: Baris alokasi 0.0.0.0 dengan port baru muncul di tabel Existing Allocations di sisi kiri dengan kolom Assigned To masih kosong.

3
Pilih Alokasi pada Formulir Create Server
2 menit
Kembali ke halaman Servers - Create New, isi ulang detail Proxy TRPL, lalu pilih port yang baru dibuat pada dropdown Default Allocation. Pastikan pengaturan batas memori, disk, Nest, dan Egg di bagian bawah sudah terisi lengkap, lalu klik Create Server.
Verifikasi: Peringatan merah hilang dan halaman berpindah ke daftar server dengan status Installing.

Karena server yang sedang dibuat adalah Proxy TRPL (seperti Velocity atau BungeeCord), gunakan port 25565 sebagai Default Allocation milik Proxy TRPL agar pemain bisa masuk tanpa mengetik nomor port, sedangkan server Minecraft backend di belakangnya memakai port terpisah seperti 25566 (pastikan port baru tersebut juga sudah diizinkan melalui sudo ufw allow di terminal server).

saya ingin java 25 ada dalam Docker Image, bagaimana cara pasangnya?

Untuk memunculkan Java 25 di dalam daftar pilihan Docker Image, tambahkan alamat image resmi Pterodactyl Yolks (ghcr.io/pterodactyl/yolks:java_25) ke pengaturan Egg yang digunakan melalui menu Nests di Admin Panel.

Buka Pengaturan Egg pada Menu Nests
Di bilah kiri Pterodactyl Panel ([http://10.80.0.75:8080/admin](http://10.80.0.75:8080/admin)), klik Nests di bawah bagian SERVICE MANAGEMENT, pilih kategori Nest yang dipakai (misalnya Minecraft untuk Paper/Purpur atau Proxy untuk Velocity/Bungeecord), lalu klik nama Egg-nya.
Verifikasi: Halaman terbuka pada tab Configuration milik Egg tersebut dan menampilkan kotak teks Docker Images.

Tambahkan Baris Java 25 ke Kotak Docker Images
Klik kotak Docker Images, tekan Enter di baris paling atas agar ada baris kosong, lalu tempel teks berikut:

Plaintext
Java 25|ghcr.io/pterodactyl/yolks:java_25
Biarkan baris versi lama (seperti Java 21 atau Java 17) tetap berada di bawahnya, lalu gulir ke pojok kanan bawah dan klik Save.
Verifikasi: Muncul pemberitahuan hijau di bagian atas layar bahwa konfigurasi Egg berhasil diperbarui.

Pilih Java 25 pada Konfigurasi Server

Saat membuat server baru: Buka Admin -> Servers -> Create New, pilih Nest dan Egg yang baru diubah, lalu buka dropdown Docker Image dan pilih Java 25.

Pada server yang sudah dibuat: Buka halaman kelola server -> tab Startup -> ganti pilihan Docker Image menjadi Java 25, lalu lakukan Restart server agar daemon Wings mengunduh image tersebut secara otomatis.
Verifikasi: Pilihan Java 25 tampil pada dropdown Docker Image dan server berjalan normal menggunakan runtime OpenJDK 25 saat dinyalakan.

yang mana pilihannya?

Pada tabel Nest Eggs di bagian bawah layar tersebut, klik nama Egg biru yang sesuai dengan server tujuanmu—karena di panelmu saat ini ada dua Egg yang memiliki masing-masing 1 server aktif (Paper dan Velocity):

Velocity (ID 15 — Servers: 1): Klik pilihan ini jika kamu ingin memasang Java 25 untuk server Proxy TRPL yang sedang dibuka di tab sebelah.

Paper (ID 4 — Servers: 1): Klik pilihan ini jika kamu ingin memasang Java 25 untuk server utama PaperMC.


image_1b6d7b.png
(Jika ingin keduanya mendukung Java 25, ulangi langkah di bawah untuk masing-masing Egg).

Tambahkan Image ke Kotak Docker Images
Setelah mengklik Velocity atau Paper, gulir ke kotak Docker Images pada tab Configuration, lalu tambahkan baris berikut di posisi paling atas:

Plaintext
Java 25|ghcr.io/pterodactyl/yolks:java_25
(Image resmi ghcr.io/pterodactyl/yolks:java_25 sudah memakai OpenJDK 25 LTS dan langsung kompatibel dengan Pterodactyl tanpa konfigurasi tambahan).

Simpan dan Pilih di Tab Startup Server
Klik Save di pojok kanan bawah halaman Egg, pindah kembali ke tab Proxy TRPL | Startup (atau halaman Startup server Paper), tekan F5 untuk memuat ulang halaman, lalu pilih Java 25 di dropdown Docker Image dan tekan Restart.   
image_1b6d7b.png

oke secarang mari lanjutkan ke modul 4. tolong jelaskan ulang langkah-langkahnya kepadaku

Modul 4 terdiri dari dua bagian utama: mengaktifkan Cross-Play Minecraft Bedrock (GeyserMC + Floodgate) pada jaringan proxy Velocity (Proxy TRPL) dan Paper, serta merapikan akses seluruh layanan web homelab menggunakan Nginx Proxy Manager tanpa mengetik nomor port.

Bagian A: Cross-Play Bedrock pada Velocity (Proxy TRPL) & Paper
Karena jaringan servermu memakai Velocity (Proxy TRPL) di depan server Paper, plugin Geyser hanya dipasang di Velocity (bukan di Paper), sedangkan Floodgate dipasang di Velocity untuk autentikasi akun Bedrock tanpa akun Java.

1. Buka Port 19132 (TCP & UDP) di Firewall dan Pterodactyl
Izinkan port 19132 di firewall UFW host Ubuntu:

Bash
sudo ufw allow 19132/udp
sudo ufw allow 19132/tcp
(Protokol UDP dan TCP keduanya diperlukan agar klien Bedrock modern maupun versi lama dapat mendeteksi server).

Tambahkan alokasi port 19132 ke Proxy TRPL di Pterodactyl Panel:

Buka [http://10.80.0.75:8080/admin/nodes](http://10.80.0.75:8080/admin/nodes) → pilih Main Node → tab Allocation.

Pada kotak Assign New Allocations di sisi kanan, isi IP Address dengan 0.0.0.0 dan Ports dengan 19132, lalu klik Submit.

Buka menu Servers → klik Proxy TRPL → tab Network → klik Assign Allocation (atau pilih 0.0.0.0:19132 pada daftar alokasi) agar port 19132 terikat ke container Velocity.

2. Pasang Geyser-Velocity dan Floodgate-Velocity ke Proxy TRPL
Unduh kedua plugin langsung ke folder plugins/ milik Proxy TRPL:

Bash
PROXY_VOL=$(sudo find /var/lib/pterodactyl/volumes -maxdepth 2 -name "velocity.toml" -exec dirname {} \; | head -n1)
echo "Direktori Velocity: $PROXY_VOL"
sudo mkdir -p "${PROXY_VOL}/plugins"
sudo curl -fL "https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/velocity" -o "${PROXY_VOL}/plugins/Geyser-Velocity.jar"
sudo curl -fL "https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/velocity" -o "${PROXY_VOL}/plugins/floodgate-velocity.jar"
sudo chown -R pterodactyl:pterodactyl "${PROXY_VOL}/plugins"
Verifikasi: Perintah ls -lh "${PROXY_VOL}/plugins" menampilkan Geyser-Velocity.jar dan floodgate-velocity.jar dengan ukuran lebih dari beberapa megabita.

Restart Proxy TRPL untuk membuat berkas konfigurasi:
Buka halaman server Proxy TRPL di Pterodactyl Panel lalu klik Restart agar folder plugins/Geyser-Velocity/ dan plugins/floodgate/ otomatis dibuat.

3. Sesuaikan Konfigurasi GeyserMC di Proxy TRPL
Edit config.yml milik Geyser-Velocity dengan nano:

Bash
sudo nano "${PROXY_VOL}/plugins/Geyser-Velocity/config.yml"
Periksa dan sesuaikan dua bagian berikut:

Di bawah bedrock:: pastikan port: 19132.

Di bawah remote:: ubah auth-type: online menjadi auth-type: floodgate.
Simpan berkas (Ctrl + O, Enter, Ctrl + X).

(Opsional) Sinkronkan Skin Bedrock ke Server Backend Paper:
Jika ingin skin pemain Bedrock tampil sempurna di server Paper di belakang Velocity:

Bash
PAPER_VOL=$(sudo find /var/lib/pterodactyl/volumes -maxdepth 2 -name "server.properties" -exec dirname {} \; | head -n1)
sudo mkdir -p "${PAPER_VOL}/plugins"
sudo curl -fL "https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/spigot" -o "${PAPER_VOL}/plugins/floodgate-spigot.jar"
sudo chown -R pterodactyl:pterodactyl "${PAPER_VOL}/plugins"
Restart server Paper sekali agar folder plugins/floodgate/ terbuat.

Buka sudo nano "${PROXY_VOL}/plugins/floodgate/config.yml", ubah send-floodgate-data: false menjadi send-floodgate-data: true, lalu simpan.

Salin kunci key.pem dari Velocity ke Paper:

Bash
sudo cp "${PROXY_VOL}/plugins/floodgate/key.pem" "${PAPER_VOL}/plugins/floodgate/key.pem"
sudo chown pterodactyl:pterodactyl "${PAPER_VOL}/plugins/floodgate/key.pem"
Restart Proxy TRPL dan Server Paper:
Nyalakan ulang kedua server dari Pterodactyl Panel, lalu uji masuk dari Minecraft Bedrock (HP / Windows) menggunakan Server Address 10.80.0.75 (atau IP kost saat di kost) dan Port 19132.

Bagian B: Domain Lokal Rapi dengan Nginx Proxy Manager
Gunakan Nginx Proxy Manager (port 81) untuk mengganti akses angka port (:8080, :8081, :8090) menjadi alamat domain lokal yang rapi.

1. Tambahkan Tiga Proxy Host di Nginx Proxy Manager
Buka [http://10.80.0.75:81](http://10.80.0.75:81) di browser, masuk ke menu Hosts → Proxy Hosts → Add Proxy Host, lalu buat tiga entri berikut (isi kolom Forward Hostname / IP dengan IP Wi-Fi aktif server 10.80.0.75):

Domain Names	Scheme	Forward Hostname / IP	Forward Port	Opsi di Tab Details
panel.homelab.local	http	10.80.0.75	8080	Aktifkan Websockets Support & Block Common Exploits
cloud.homelab.local	http	10.80.0.75	8081	Aktifkan Block Common Exploits
status.homelab.local	http	10.80.0.75	8090	Aktifkan Websockets Support
(Catatan: Websockets Support wajib diaktifkan pada panel.homelab.local dan status.homelab.local agar konsol live Pterodactyl serta pembaruan grafik dashboard berjalan lancar).

2. Daftarkan Pemetaan Domain di Laptop Utama (Klien)
Karena akhiran .local tidak terdaftar di DNS internet publik, tambahkan pemetaannya pada berkas hosts di laptop utama yang kamu gunakan mengakses dashboard:

Windows (jalankan Notepad sebagai Administrator):
Buka berkas C:\Windows\System32\drivers\etc\hosts lalu tambahkan satu baris berikut di bagian paling bawah:

Plaintext
10.80.0.75 panel.homelab.local cloud.homelab.local status.homelab.local
Linux Mint:

Bash
echo "10.80.0.75 panel.homelab.local cloud.homelab.local status.homelab.local" | sudo tee -a /etc/hosts
3. Verifikasi Akses Web Tanpa Port
Buka [http://status.homelab.local](http://status.homelab.local), [http://panel.homelab.local](http://panel.homelab.local), dan [http://cloud.homelab.local](http://cloud.homelab.local) di browser laptop utamamu untuk memastikan seluruh antarmuka terbuka normal tanpa nomor port.

Apakah kamu ingin langsung menerapkan Bagian A (GeyserMC + Floodgate di Velocity) terlebih dahulu, atau ada bagian konfigurasi Velocity → Paper yang perlu dicek bersama?

bolehkah pada halaman ini di seting dengan interaktif? kreasikan laman ini dengan intergrasi ke panel, cloud, serta status. tolong buatkan kode htmlnya kepadaku

Halaman Default Site di Nginx Proxy Manager tampil setiap kali kamu mengakses IP server secara langsung tanpa mengetik nomor port (misalnya [http://10.80.0.75](http://10.80.0.75)) atau membuka subdomain yang belum terdaftar, sehingga sangat ideal dijadikan Portal Utama Homelab yang terhubung langsung ke Panel, Nextcloud, dan Status Monitor.   
image_1b8324.png

Kode HTML di bawah ini sudah berdiri sendiri (self-contained tanpa bergantung pada CDN luar), mendeteksi alamat IP Wi-Fi server secara otomatis (window.location.hostname), memiliki sakelar pengalih antara Mode IP Port dan Mode Domain .local, tombol salin alamat Minecraft Java/Bedrock, serta menarik data realtime langsung dari API status-monitor (:8090).

1. Tempel Kode HTML ke Nginx Proxy Manager
Salin seluruh kode berikut, tempel ke dalam kotak Custom HTML pada halaman pengaturan Nginx Proxy Manager, lalu klik Save:   
image_1b8324.png

HTML
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TRPL Homelab — Control Portal</title>
  <style>
    :root {
      --bg-base: #070b14;
      --bg-card: rgba(15, 23, 42, 0.68);
      --bg-card-hover: rgba(30, 41, 59, 0.82);
      --border-glass: rgba(148, 163, 184, 0.16);
      --border-glow: rgba(56, 189, 248, 0.45);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --accent-blue: #38bdf8;
      --accent-indigo: #818cf8;
      --accent-emerald: #34d399;
      --accent-amber: #fbbf24;
      --accent-rose: #fb7185;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background-color: var(--bg-base);
      background-image:
        radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.14), transparent 38%),
        radial-gradient(circle at 85% 20%, rgba(129, 140, 248, 0.14), transparent 40%),
        radial-gradient(circle at 50% 90%, rgba(52, 211, 153, 0.08), transparent 45%);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 2rem 1.25rem;
      line-height: 1.5;
    }

    .container {
      width: 100%;
      max-width: 1040px;
    }

    /* Header */
    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      padding-bottom: 1.5rem;
      border-bottom: 1px solid var(--border-glass);
      margin-bottom: 1.75rem;
    }

    .brand h1 {
      font-size: 1.65rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      background: linear-gradient(135deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .brand p {
      font-size: 0.875rem;
      color: var(--text-muted);
      margin-top: 0.2rem;
    }

    .header-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.65rem;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: var(--bg-card);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid var(--border-glass);
      padding: 0.45rem 0.85rem;
      border-radius: 999px;
      font-size: 0.8rem;
      color: var(--text-main);
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-emerald);
      box-shadow: 0 0 10px var(--accent-emerald);
      animation: pulse 2s infinite;
    }

    .dot.offline {
      background: var(--accent-rose);
      box-shadow: 0 0 10px var(--accent-rose);
      animation: none;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.4; }
    }

    .mode-btn {
      cursor: pointer;
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: var(--accent-blue);
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .mode-btn:hover {
      background: rgba(56, 189, 248, 0.22);
      transform: translateY(-1px);
    }

    /* Live Telemetry Strip */
    .telemetry-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 0.85rem;
      margin-bottom: 1.75rem;
    }

    .stat-box {
      background: var(--bg-card);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid var(--border-glass);
      border-radius: 14px;
      padding: 0.95rem 1.1rem;
    }

    .stat-label {
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-muted);
    }

    .stat-value {
      font-size: 1.25rem;
      font-weight: 700;
      margin-top: 0.25rem;
      color: var(--text-main);
    }

    .stat-sub {
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-top: 0.15rem;
    }

    /* Main Service Cards */
    .section-title {
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      margin-bottom: 0.9rem;
      font-weight: 600;
    }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(235px, 1fr));
      gap: 1rem;
      margin-bottom: 1.75rem;
    }

    .service-card {
      position: relative;
      text-decoration: none;
      color: inherit;
      background: var(--bg-card);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid var(--border-glass);
      border-radius: 18px;
      padding: 1.35rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.22s ease, border-color 0.22s ease, background 0.22s ease;
    }

    .service-card:hover {
      transform: translateY(-4px);
      border-color: var(--border-glow);
      background: var(--bg-card-hover);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 1rem;
    }

    .icon-wrap {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.35rem;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--border-glass);
    }

    .shortcut-badge {
      font-size: 0.7rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      color: var(--text-muted);
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid var(--border-glass);
      padding: 0.18rem 0.5rem;
      border-radius: 6px;
    }

    .service-card h2 {
      font-size: 1.1rem;
      font-weight: 700;
      margin-bottom: 0.3rem;
    }

    .service-card p {
      font-size: 0.83rem;
      color: var(--text-muted);
      margin-bottom: 1rem;
    }

    .card-url {
      font-size: 0.78rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      color: var(--accent-blue);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-top: 0.75rem;
      border-top: 1px solid rgba(148, 163, 184, 0.1);
    }

    /* Game Server Quick Connect */
    .mc-panel {
      background: var(--bg-card);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid var(--border-glass);
      border-radius: 18px;
      padding: 1.35rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .mc-info h3 {
      font-size: 1.05rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 0.55rem;
    }

    .mc-info p {
      font-size: 0.83rem;
      color: var(--text-muted);
      margin-top: 0.25rem;
    }

    .mc-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
    }

    .copy-btn {
      cursor: pointer;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid var(--border-glass);
      color: var(--text-main);
      padding: 0.6rem 0.95rem;
      border-radius: 12px;
      font-size: 0.82rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      transition: all 0.2s ease;
    }

    .copy-btn:hover {
      border-color: var(--accent-emerald);
      color: var(--accent-emerald);
    }

    footer {
      margin-top: 2rem;
      text-align: center;
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    .toast {
      position: fixed;
      bottom: 1.5rem;
      right: 1.5rem;
      background: #0f172a;
      border: 1px solid var(--accent-emerald);
      color: var(--accent-emerald);
      padding: 0.7rem 1.1rem;
      border-radius: 12px;
      font-size: 0.83rem;
      font-weight: 600;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.45);
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
      transition: all 0.25s ease;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <h1>TRPL Homelab Gateway</h1>
        <p>Pusat navigasi infrastruktur pribadi, manajemen game server, dan cloud storage</p>
      </div>
      <div class="header-controls">
        <div class="pill">
          <span id="live-dot" class="dot"></span>
          <span id="host-ip-label">IP: Mendeteksi...</span>
        </div>
        <div class="pill" id="clock-pill">--:--:--</div>
        <button class="mode-btn" id="mode-toggle" onclick="toggleRouteMode()">Mode: IP & Port</button>
      </div>
    </header>

    <!-- Live Telemetry dari Status Monitor (Port 8090) -->
    <section class="telemetry-bar">
      <div class="stat-box">
        <div class="stat-label">Node & Wings</div>
        <div class="stat-value" id="stat-node">Memeriksa...</div>
        <div class="stat-sub" id="stat-node-sub">Pterodactyl Daemon</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Beban Host Laptop</div>
        <div class="stat-value" id="stat-cpu">--% CPU</div>
        <div class="stat-sub" id="stat-ram">RAM: -- / -- GB</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Daya & Suhu</div>
        <div class="stat-value" id="stat-bat">--%</div>
        <div class="stat-sub" id="stat-temp">Suhu CPU: -- °C</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Minecraft Multiplayer</div>
        <div class="stat-value" id="stat-mc">--</div>
        <div class="stat-sub" id="stat-mc-sub">Java 25565 • Bedrock 19132</div>
      </div>
    </section>

    <!-- Kartu Layanan Utama -->
    <div class="section-title">Layanan Homelab Terintegrasi (Tekan Tombol 1–4)</div>
    <section class="services-grid">
      <a id="link-panel" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">🎮</div>
            <span class="shortcut-badge">KEY [1]</span>
          </div>
          <h2>Pterodactyl Panel</h2>
          <p>Kelola server Minecraft Paper, Proxy Velocity TRPL, alokasi port, dan konsol.</p>
        </div>
        <div class="card-url">
          <span id="url-panel-text">--</span>
          <span>↗</span>
        </div>
      </a>

      <a id="link-cloud" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">☁️</div>
            <span class="shortcut-badge">KEY [2]</span>
          </div>
          <h2>Nextcloud Storage</h2>
          <p>Penyimpanan file pribadi, sinkronisasi perangkat, dan arsip dokumen kampus.</p>
        </div>
        <div class="card-url">
          <span id="url-cloud-text">--</span>
          <span>↗</span>
        </div>
      </a>

      <a id="link-status" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">📊</div>
            <span class="shortcut-badge">KEY [3]</span>
          </div>
          <h2>Realtime Status Monitor</h2>
          <p>Grafik CPU/RAM 5 menit, baterai laptop, live console logs, dan status container.</p>
        </div>
        <div class="card-url">
          <span id="url-status-text">--</span>
          <span>↗</span>
        </div>
      </a>

      <a id="link-npm" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">🛡️</div>
            <span class="shortcut-badge">KEY [4]</span>
          </div>
          <h2>Nginx Proxy Manager</h2>
          <p>Pengaturan reverse proxy domain lokal, akses host, dan perutean layanan web.</p>
        </div>
        <div class="card-url">
          <span id="url-npm-text">--</span>
          <span>↗</span>
        </div>
      </a>
    </section>

    <!-- Panel Koneksi Cepat Minecraft -->
    <section class="mc-panel">
      <div class="mc-info">
        <h3>⛏️ Koneksi Cepat Server Minecraft TRPL</h3>
        <p>Klik alamat di samping untuk menyalin IP otomatis sesuai jaringan Wi-Fi aktif saat ini.</p>
      </div>
      <div class="mc-actions">
        <button class="copy-btn" onclick="copyAddress('java')">
          <span>☕ Java:</span>
          <strong id="mc-java-addr">--:25565</strong>
        </button>
        <button class="copy-btn" onclick="copyAddress('bedrock')">
          <span>📱 Bedrock:</span>
          <strong id="mc-bedrock-addr">--:19132</strong>
        </button>
      </div>
    </section>

    <footer>
      TRPL Homelab Infrastructure • Ubuntu Server & Docker Stack
    </footer>
  </div>

  <div id="toast" class="toast">Alamat tersalin ke clipboard!</div>

  <script>
    const currentHost = window.location.hostname || "10.80.0.75";
    let useLocalDomain = false;

    function getUrls() {
      if (useLocalDomain) {
        return {
          panel: "http://panel.homelab.local",
          cloud: "http://cloud.homelab.local",
          status: "http://status.homelab.local",
          npm: `http://${currentHost}:81`
        };
      }
      return {
        panel: `http://${currentHost}:8080`,
        cloud: `http://${currentHost}:8081`,
        status: `http://${currentHost}:8090`,
        npm: `http://${currentHost}:81`
      };
    }

    function renderLinks() {
      const urls = getUrls();
      document.getElementById("host-ip-label").textContent = `Host: ${currentHost}`;

      document.getElementById("link-panel").href = urls.panel;
      document.getElementById("url-panel-text").textContent = urls.panel.replace("http://", "");

      document.getElementById("link-cloud").href = urls.cloud;
      document.getElementById("url-cloud-text").textContent = urls.cloud.replace("http://", "");

      document.getElementById("link-status").href = urls.status;
      document.getElementById("url-status-text").textContent = urls.status.replace("http://", "");

      document.getElementById("link-npm").href = urls.npm;
      document.getElementById("url-npm-text").textContent = urls.npm.replace("http://", "");

      document.getElementById("mc-java-addr").textContent = `${currentHost}:25565`;
      document.getElementById("mc-bedrock-addr").textContent = `${currentHost}:19132`;
    }

    function toggleRouteMode() {
      useLocalDomain = !useLocalDomain;
      document.getElementById("mode-toggle").textContent = useLocalDomain
        ? "Mode: Domain .local"
        : "Mode: IP & Port";
      renderLinks();
    }

    function showToast(msg) {
      const toast = document.getElementById("toast");
      toast.textContent = msg;
      toast.classList.add("show");
      setTimeout(() => toast.classList.remove("show"), 2000);
    }

    function copyAddress(type) {
      const text = type === "java" ? `${currentHost}:25565` : `${currentHost}:19132`;
      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text).then(() => showToast(`Tersalin: ${text}`));
      } else {
        const temp = document.createElement("textarea");
        temp.value = text;
        document.body.appendChild(temp);
        temp.select();
        document.execCommand("copy");
        document.body.removeChild(temp);
        showToast(`Tersalin: ${text}`);
      }
    }

    function updateClock() {
      const now = new Date();
      document.getElementById("clock-pill").textContent = now.toLocaleTimeString("id-ID");
    }

    async function fetchTelemetry() {
      try {
        const res = await fetch(`http://${currentHost}:8090/api/status`);
        if (!res.ok) throw new Error("HTTP error");
        const data = await res.json();

        document.getElementById("live-dot").classList.remove("offline");

        // Node Status
        const nodes = data.nodes || [];
        const onlineNodes = nodes.filter(n => n.online).length;
        const nodeEl = document.getElementById("stat-node");
        nodeEl.textContent = nodes.length ? `${onlineNodes}/${nodes.length} Online` : "Tidak ada node";
        nodeEl.style.color = onlineNodes > 0 ? "#34d399" : "#fb7185";
        document.getElementById("stat-node-sub").textContent = nodes[0] ? nodes[0].name : "Pterodactyl Wings";

        // Host CPU & RAM
        const h = data.host;
        document.getElementById("stat-cpu").textContent = `${h.cpu_percent}% CPU`;
        document.getElementById("stat-ram").textContent = `RAM: ${h.ram_used_gb} / ${h.ram_total_gb} GB`;

        // Battery & Temp
        const batEl = document.getElementById("stat-bat");
        batEl.textContent = `${h.battery.percent}% (${h.battery.plugged ? "AC" : "Bat"})`;
        batEl.style.color = h.battery.plugged ? "#34d399" : (h.battery.percent <= 20 ? "#fb7185" : "#fbbf24");
        document.getElementById("stat-temp").textContent = h.cpu_temp !== null ? `Suhu CPU: ${h.cpu_temp} °C` : "Suhu CPU: N/A";

        // Minecraft
        const mc = data.minecraft;
        const mcEl = document.getElementById("stat-mc");
        if (mc.online) {
          mcEl.textContent = `${mc.players_online}/${mc.players_max} Pemain`;
          mcEl.style.color = "#34d399";
          document.getElementById("stat-mc-sub").textContent = `Ping: ${mc.latency_ms} ms • ${mc.version}`;
        } else {
          mcEl.textContent = "Offline";
          mcEl.style.color = "#fb7185";
          document.getElementById("stat-mc-sub").textContent = "Server tidak aktif";
        }
      } catch (e) {
        document.getElementById("stat-node").textContent = "Portal Siap";
        document.getElementById("stat-node-sub").textContent = "Buka Status Monitor (:8090)";
      }
    }

    // Pintasan keyboard 1-4
    document.addEventListener("keydown", (e) => {
      if (["INPUT", "TEXTAREA"].includes(document.activeElement.tagName)) return;
      const urls = getUrls();
      if (e.key === "1") window.location.href = urls.panel;
      if (e.key === "2") window.location.href = urls.cloud;
      if (e.key === "3") window.location.href = urls.status;
      if (e.key === "4") window.location.href = urls.npm;
    });

    renderLinks();
    updateClock();
    fetchTelemetry();
    setInterval(updateClock, 1000);
    setInterval(fetchTelemetry, 5000);
  </script>
</body>
</html>
2. Aktifkan Izin CORS di status-monitor agar Telemetri Live Muncul
Karena halaman portal ini berjalan di port 80 (Nginx Proxy Manager) dan mengambil data dari port 8090 (status-monitor), browser memerlukan izin CORS agar empat kotak statistik di bagian atas portal terisi otomatis:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 12 dari 151
FILE-INI          : part_012_dari_151.md
KATA-GLOBAL       : #44,155 s.d. #48,180 dari 650,101 kata
SHA256-ISI        : 1873e8e3c089
ID-KELUAR         : [BATAS-012]  --> cocokkan dengan ID-MASUK di awal part_013_dari_151.md
BERLANJUT-KE      : part_013_dari_151.md (dimulai di kata global #48,181)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... (status-monitor), browser memerlukan izin CORS agar empat kotak statistik di bagian atas portal terisi otomatis:"
AWAL-BAGIAN-BARU  : "Buka main.py di direktori status-page: Bash nano ~/homelab/status-page/main.py Tambahkan CORSMiddleware tepat di bawah baris app ..."
=============================================================== -->
