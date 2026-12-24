<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 9 dari 151
FILE-INI          : part_009_dari_151.md
KATA-GLOBAL       : #32,098 s.d. #36,117 dari 650,101 kata (4,020 kata)
SHA256-ISI        : 45c360a7f855
ID-MASUK          : [BATAS-008]  <-- cocokkan dengan ID-KELUAR di akhir part_008_dari_151.md
TERSAMBUNG-DARI   : part_008_dari_151.md (berakhir di kata global #32,097)
AKHIR-BAGIAN-LALU : "... attr["memory"], "disk_total_mb": attr["disk"], }) except Exception as e: nodes_list.append({"name": "Panel Unreachable", "online": False, "error": str(e)})"
AWAL-BAGIAN-INI   : "# 2. Ambil daftar Server & telemetri resource realtime try: res_servers = await client.get(f"{PANEL_URL}/api/client", headers=client_headers) ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
        # 2. Ambil daftar Server & telemetri resource realtime
        try:
            res_servers = await client.get(f"{PANEL_URL}/api/client", headers=client_headers)
            if res_servers.status_code == 200:
                for srv in res_servers.json().get("data", []):
                    attr = srv["attributes"]
                    ident = attr["identifier"]
                    limits = attr["limits"]
                    res_usage = await client.get(
                        f"{PANEL_URL}/api/client/servers/{ident}/resources",
                        headers=client_headers
                    )
                    state = "offline"
                    resources = {}
                    if res_usage.status_code == 200:
                        u_attr = res_usage.json().get("attributes", {})
                        state = u_attr.get("current_state", "offline")
                        resources = u_attr.get("resources", {})

                    servers_list.append({
                        "id": ident,
                        "name": attr["name"],
                        "state": state,
                        "cpu_percent": round(resources.get("cpu_absolute", 0.0), 2),
                        "memory_mb": round(resources.get("memory_bytes", 0) / (1024 * 1024), 1),
                        "memory_limit_mb": limits.get("memory", 0),
                        "disk_mb": round(resources.get("disk_bytes", 0) / (1024 * 1024), 1),
                        "disk_limit_mb": limits.get("disk", 0),
                        "uptime_sec": int(resources.get("uptime", 0) / 1000),
                        "net_rx_mb": round(resources.get("network_rx_bytes", 0) / (1024 * 1024), 2),
                        "net_tx_mb": round(resources.get("network_tx_bytes", 0) / (1024 * 1024), 2),
                    })
        except Exception:
            pass

    # 3. Ambil status Minecraft Java secara langsung
    mc_info = {"online": False, "players_online": 0, "players_max": 0, "latency_ms": 0, "version": "-"}
    try:
        mc_srv = await JavaServer.async_lookup(f"{MC_HOST}:{MC_PORT}", timeout=2.0)
        status = await mc_srv.async_status()
        mc_info = {
            "online": True,
            "players_online": status.players.online,
            "players_max": status.players.max,
            "latency_ms": round(status.latency, 1),
            "version": status.version.name,
        }
    except Exception:
        pass

    # 4. Ambil metrik perangkat keras host Ubuntu
    vm = psutil.virtual_memory()
    du = psutil.disk_usage("/")
    host_info = {
        "cpu_percent": psutil.cpu_percent(interval=None),
        "ram_used_gb": round(vm.used / (1024**3), 2),
        "ram_total_gb": round(vm.total / (1024**3), 2),
        "disk_used_gb": round(du.used / (1024**3), 1),
        "disk_total_gb": round(du.total / (1024**3), 1),
    }

    return {
        "updated_at": int(time.time()),
        "host": host_info,
        "nodes": nodes_list,
        "servers": servers_list,
        "minecraft": mc_info,
    }

@app.get("/api/status")
async def get_status():
    now = time.time()
    if now - cache_data["timestamp"] > CACHE_TTL or not cache_data["payload"]:
        cache_data["payload"] = await fetch_ptero_data()
        cache_data["timestamp"] = now
    return cache_data["payload"]

@app.get("/")
async def index():
    return FileResponse("static/index.html")
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

Buat tampilan antarmuka publik static/index.html:

Bash
nano static/index.html
Tempel kode HTML + Tailwind CSS berikut untuk menampilkan kartu Node, metrik host, pemain Minecraft, dan konsumsi resource tiap server secara otomatis setiap 5 detik:

HTML
<!DOCTYPE html>
<html lang="id" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TRPL Homelab — Live Server Status</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen font-sans antialiased">
  <div class="max-w-5xl mx-auto px-4 py-8">
    <header class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800 pb-6 mb-8">
      <div>
        <h1 class="text-2xl font-bold tracking-tight text-white">TRPL Homelab & Game Server</h1>
        <p class="text-sm text-slate-400 mt-1">Pemantauan status Node dan telemetri server secara realtime</p>
      </div>
      <div class="flex items-center gap-2 text-xs bg-slate-900 border border-slate-800 px-3 py-2 rounded-lg">
        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
        <span id="last-updated" class="text-slate-300">Memuat data...</span>
      </div>
    </header>

    <!-- Ringkasan Host & Minecraft -->
    <section class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
      <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-5">
        <p class="text-xs uppercase tracking-wider text-slate-400">Host Server (Ubuntu)</p>
        <p id="host-cpu" class="text-2xl font-bold text-white mt-2">--% CPU</p>
        <p id="host-ram" class="text-xs text-slate-400 mt-1">RAM: -- / -- GB</p>
      </div>
      <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-5">
        <p class="text-xs uppercase tracking-wider text-slate-400">Penyimpanan Host</p>
        <p id="host-disk" class="text-2xl font-bold text-white mt-2">-- / -- GB</p>
        <p class="text-xs text-slate-400 mt-1">Partisi Utama (/)</p>
      </div>
      <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-5">
        <p class="text-xs uppercase tracking-wider text-slate-400">Minecraft Multiplayer</p>
        <p id="mc-players" class="text-2xl font-bold text-emerald-400 mt-2">Offline</p>
        <p id="mc-meta" class="text-xs text-slate-400 mt-1">Ping: -- ms | Versi: -</p>
      </div>
    </section>

    <!-- Status Nodes -->
    <section class="mb-8">
      <h2 class="text-lg font-semibold text-white mb-3">Status Node Infrastruktur</h2>
      <div id="nodes-container" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- Daftar Server & Resource -->
    <section>
      <h2 class="text-lg font-semibold text-white mb-3">Telemetri Server Game</h2>
      <div id="servers-container" class="space-y-4"></div>
    </section>
  </div>

  <script>
    function formatUptime(sec) {
      if (!sec) return "0m";
      const h = Math.floor(sec / 3600);
      const m = Math.floor((sec % 3600) / 60);
      return h > 0 ? `${h}j ${m}m` : `${m}m`;
    }

    async function refreshStatus() {
      try {
        const res = await fetch("/api/status");
        const data = await res.json();

        document.getElementById("last-updated").textContent =
          "Diperbarui: " + new Date(data.updated_at * 1000).toLocaleTimeString("id-ID");

        // Host
        document.getElementById("host-cpu").textContent = `${data.host.cpu_percent}% CPU`;
        document.getElementById("host-ram").textContent = `RAM: ${data.host.ram_used_gb} / ${data.host.ram_total_gb} GB`;
        document.getElementById("host-disk").textContent = `${data.host.disk_used_gb} / ${data.host.disk_total_gb} GB`;

        // Minecraft
        const mc = data.minecraft;
        const mcEl = document.getElementById("mc-players");
        if (mc.online) {
          mcEl.textContent = `${mc.players_online} / ${mc.players_max} Pemain`;
          mcEl.className = "text-2xl font-bold text-emerald-400 mt-2";
          document.getElementById("mc-meta").textContent = `Ping: ${mc.latency_ms} ms | ${mc.version}`;
        } else {
          mcEl.textContent = "Offline";
          mcEl.className = "text-2xl font-bold text-rose-400 mt-2";
          document.getElementById("mc-meta").textContent = "Server sedang mati atau tidak terjangkau";
        }

        // Nodes
        const nodesHTML = data.nodes.map(n => `
          <div class="bg-slate-900 border border-slate-800 rounded-xl p-4 flex items-center justify-between">
            <div>
              <h3 class="font-semibold text-white">${n.name}</h3>
              <p class="text-xs text-slate-400 mt-1">Alokasi: ${(n.memory_total_mb/1024).toFixed(1)} GB RAM • ${(n.disk_total_mb/1024).toFixed(0)} GB Disk</p>
            </div>
            <span class="px-3 py-1 text-xs font-medium rounded-full ${n.online ? 'bg-emerald-500/15 text-emerald-400 border border-emerald-500/30' : 'bg-rose-500/15 text-rose-400 border border-rose-500/30'}">
              ${n.online ? 'ONLINE' : 'OFFLINE'}
            </span>
          </div>
        `).join("");
        document.getElementById("nodes-container").innerHTML = nodesHTML || '<p class="text-sm text-slate-500">Tidak ada node terdaftar.</p>';

        // Servers
        const srvHTML = data.servers.map(s => {
          const isRun = s.state === "running";
          const ramPct = s.memory_limit_mb > 0 ? Math.min(100, (s.memory_mb / s.memory_limit_mb) * 100).toFixed(0) : 0;
          return `
            <div class="bg-slate-900 border border-slate-800 rounded-xl p-5">
              <div class="flex items-center justify-between mb-4">
                <div>
                  <h3 class="font-bold text-lg text-white">${s.name}</h3>
                  <p class="text-xs text-slate-400">ID: ${s.id} • Uptime: ${formatUptime(s.uptime_sec)}</p>
                </div>
                <span class="px-3 py-1 text-xs font-semibold uppercase rounded-full ${isRun ? 'bg-emerald-500/15 text-emerald-400' : 'bg-amber-500/15 text-amber-400'}">
                  ${s.state}
                </span>
              </div>
              <div class="grid grid-cols-2 md:grid-cols-4 gap-3 text-sm">
                <div class="bg-slate-950/70 p-3 rounded-lg border border-slate-800/80">
                  <span class="text-xs text-slate-400 block">Beban CPU</span>
                  <span class="font-semibold text-white">${s.cpu_percent}%</span>
                </div>
                <div class="bg-slate-950/70 p-3 rounded-lg border border-slate-800/80">
                  <span class="text-xs text-slate-400 block">Memori RAM (${ramPct}%)</span>
                  <span class="font-semibold text-white">${(s.memory_mb/1024).toFixed(2)} / ${(s.memory_limit_mb/1024).toFixed(1)} GB</span>
                </div>
                <div class="bg-slate-950/70 p-3 rounded-lg border border-slate-800/80">
                  <span class="text-xs text-slate-400 block">Penyimpanan</span>
                  <span class="font-semibold text-white">${(s.disk_mb/1024).toFixed(2)} / ${(s.disk_limit_mb/1024).toFixed(0)} GB</span>
                </div>
                <div class="bg-slate-950/70 p-3 rounded-lg border border-slate-800/80">
                  <span class="text-xs text-slate-400 block">Trafik Jaringan</span>
                  <span class="font-semibold text-white">↓${s.net_rx_mb} MB / ↑${s.net_tx_mb} MB</span>
                </div>
              </div>
            </div>
          `;
        }).join("");
        document.getElementById("servers-container").innerHTML = srvHTML || '<p class="text-sm text-slate-500">Belum ada server game yang dibuat.</p>';
      } catch (err) {
        document.getElementById("last-updated").textContent = "Gagal terhubung ke API";
      }
    }

    refreshStatus();
    setInterval(refreshStatus, 5000);
  </script>
</body>
</html>
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

Buat Dockerfile dan docker-compose.yml:

Bash
nano Dockerfile
Isi dengan:

Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
Simpan (Ctrl + O, Enter, Ctrl + X), lalu buat docker-compose.yml:

Bash
nano docker-compose.yml
Isi dengan:

YAML
Simpan (Ctrl + O, Enter, Ctrl + X), buka port 8090 di firewall UFW, dan jalankan container:

Bash
sudo ufw allow 8090/tcp
docker compose up -d --build
Verifikasi: Buka [http://10.80.0.75:8090](http://10.80.0.75:8090) di browser dan pastikan halaman status tampil dengan data Node serta metrik host yang terisi.

3. Buka Akses Publik dengan Cloudflare Tunnel (cloudflared)
Karena halaman status ini berbasis web HTTP, Cloudflare Tunnel adalah cara paling stabil untuk menayangkannya ke internet tanpa perlu port-forwarding router kampus/kost.

Opsi A — Memakai Domain Pribadi (Permanen & HTTPS Otomatis):

Masuk ke Cloudflare Zero Trust Dashboard ([https://one.dash.cloudflare.com](https://one.dash.cloudflare.com)), buka menu Networks -> Tunnels -> Create a tunnel, pilih Cloudflared, beri nama (misalnya homelab-status), lalu salin string token setelah --token.

Tambahkan layanan cloudflared ke berkas ~/homelab/status-page/docker-compose.yml milikmu:

YAML
Jalankan docker compose up -d di folder ~/homelab/status-page.

Kembali ke tab Public Hostname pada pengaturan tunnel di dashboard Cloudflare, arahkan subdomain pilihanmu (misalnya status.domainkamu.com) ke http://status-monitor:8000, lalu simpan.
Verifikasi: Halaman [https://status.domainkamu.com](https://status.domainkamu.com) terbuka dengan sertifikat SSL gembok hijau dari jaringan internet mana pun.

Opsi B — Tanpa Domain (Quick Tunnel Gratis untuk Uji Cepat):
Jika belum memiliki domain sendiri di Cloudflare, jalankan perintah berikut untuk mendapatkan tautan publik sementara https://*.trycloudflare.com:

Bash
docker run -d --name quick-tunnel --restart unless-stopped cloudflare/cloudflared:latest tunnel --no-autoupdate --url http://10.80.0.75:8090
docker logs quick-tunnel 2>&1 | grep trycloudflare.com
Verifikasi: Terminal mencetak tautan publik [https://nama-acak.trycloudflare.com](https://nama-acak.trycloudflare.com) yang langsung menampilkan halaman status servermu dari internet.

Apakah kamu sudah memiliki domain di Cloudflare untuk Opsi A, atau ingin menyesuaikan tampilan maupun data tambahan yang ditampilkan di halaman status tersebut?

cara cek client_api_key bagaimana

Kunci Client API (ptlc_...) berada di menu pengaturan akun pengguna (bukan di menu Admin), dan Pterodactyl hanya menampilkan teks lengkap kunci tersebut satu kali saat pertama kali dibuat. Jika kamu belum sempat menyalinnya, kamu perlu membuat kunci baru di halaman akun.

Buka Halaman API Credentials Akun
Buka langsung alamat [http://10.80.0.75:8080/account/api](http://10.80.0.75:8080/account/api) di browser (atau ketuk ikon profil akun di pojok kanan atas panel → pilih tab API Credentials).
Verifikasi: Halaman menampilkan kolom Create API Key dan daftar kunci API milik akunmu.

Buat Client API Key Baru
Jika di daftar sebelah kanan sudah ada entri lama yang kuncinya lupa disalin, hapus dulu menggunakan ikon tempat sampah merah, lalu buat yang baru:

Description: isi label bebas, misalnya Status-Monitor

Allowed IPs: biarkan kosong agar dapat diakses dari container Docker

Klik Create
Verifikasi: Muncul jendela popup Your API Key berisi kode yang diawali ptlc_....

Salin dan Simpan ke Berkas .env
Segera salin seluruh teks ptlc_... dari popup sebelum menutupnya, lalu tempel ke baris CLIENT_API_KEY= di dalam berkas ~/homelab/status-page/.env. (Jika sebelumnya sudah sempat disimpan ke .env, kamu bisa mengeceknya di terminal dengan grep CLIENT_API_KEY ~/homelab/status-page/.env).
Verifikasi: Baris CLIENT_API_KEY= pada berkas .env terisi kode lengkap berawalan ptlc_ tanpa spasi atau tanda kutip berlebih.

Galat additional properties 'cloudflared' not allowed muncul karena blok cloudflared: pada docker-compose.yml ditulis sejajar di paling kiri (sejajar dengan services:), padahal seharusnya menjorok 2 spasi ke dalam di bawah services:. Selain itu, terlihat dua berkas salah ketik (docker--compose.yml dan 'docker-compose.yml ' dengan spasi di belakang) di direktori proyekmu.   
a060be65-689a-49bc-bc9a-bec8e9c10dd8.jpg

Ikuti tiga langkah berikut untuk merapikan berkas dan menjalankan container halaman status:

Hapus Dua Berkas Salah Ketik di Direktori status-page
Pastikan terminal berada di ~/homelab/status-page, lalu hapus berkas ganda agar tidak membingungkan saat mengedit:

Bash
rm -f docker--compose.yml "docker-compose.yml "
ls
Verifikasi: Output ls hanya menampilkan satu berkas docker-compose.yml bersama Dockerfile, main.py, requirements.txt, dan static.

Perbaiki Indentasi cloudflared: di dalam docker-compose.yml
Buka berkas konfigurasi Compose dengan nano:

Bash
nano docker-compose.yml
Pastikan cloudflared: berada sejajar dengan status-monitor: (menjorok 2 spasi di bawah services:) seperti struktur berikut:

YAML
(Catatan: Ganti TOKEN_CLOUDFLARE_KAMU dengan token tunnel dari Cloudflare Zero Trust. Jika belum memiliki domain di Cloudflare dan ingin menguji secara lokal terlebih dahulu, hapus seluruh blok cloudflared: beserta isinya).
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu uji validitas sintaks YAML:

Bash
docker compose config --quiet
Verifikasi: Perintah selesai tanpa menampilkan pesan galat validasi di terminal.

Buka Port 8090 dan Jalankan Container

Bash
sudo ufw allow 8090/tcp
docker compose up -d --build
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Container status-monitor tampil berstatus Up pada port 0.0.0.0:8090->8000/tcp dan halaman dashboard terbuka saat mengakses [http://10.80.0.75:8090](http://10.80.0.75:8090) di browser.

sepertinya tidak perlu saya publish sampai publik

Jika halaman pemantauan hanya dipakai di jaringan lokal tanpa akses publik, hapus blok cloudflared dari docker-compose.yml dan jalankan layanan status-monitor saja pada port 8090.

Bersihkan Berkas Salah Ketik di Direktori status-page
Pastikan terminal berada di ~/homelab/status-page, lalu hapus dua berkas ganda yang sempat terbuat:

Bash
cd ~/homelab/status-page
rm -f docker--compose.yml "docker-compose.yml "
ls
Verifikasi: Output ls hanya menampilkan satu berkas docker-compose.yml bersama Dockerfile, main.py, requirements.txt, dan static.

Sisakan Layanan status-monitor di dalam docker-compose.yml
Buka berkas Compose dengan nano:

Bash
nano docker-compose.yml
Hapus blok cloudflared: sehingga isi seluruh berkas hanya seperti berikut:

YAML
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu periksa validitasnya:

Bash
docker compose config --quiet
Verifikasi: Perintah selesai tanpa pesan galat validasi di terminal.

Buka Port 8090 di Firewall UFW dan Jalankan Container

Bash
sudo ufw allow 8090/tcp
docker compose up -d --build
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Container status-monitor tampil berstatus Up dengan pemetaan port 0.0.0.0:8090->8000/tcp.

Buka Halaman Monitoring di Browser Lokal
Akses [http://10.80.0.75:8090](http://10.80.0.75:8090) dari perangkat yang terhubung ke Wi-Fi yang sama (atau http://localhost:8090 langsung dari browser laptop server).
Verifikasi: Halaman dashboard terbuka dan memperbarui status Node, penggunaan CPU/RAM/Disk host, serta status server Minecraft setiap 5 detik secara lokal.

oke fitur apa yang kamu sarankan pada proyekku ini>

Karena server berjalan di atas laptop yang berpindah jaringan Wi-Fi serta menjalankan beberapa layanan sekaligus (Pterodactyl, Minecraft, Nextcloud, dan Nginx Proxy Manager), pengembangan status-monitor paling efektif difokuskan pada pemantauan daya perangkat keras, deteksi IP otomatis, dan peringatan dini.

Kategori	Fitur yang Disarankan	Cara Kerja & Sumber Data
Perangkat Keras Laptop	Status Baterai, Charger & Suhu CPU	Membaca persentase baterai, status pengisian daya, dan suhu inti prosesor lewat psutil.sensors_battery() dan psutil.sensors_temperatures() untuk mencegah mati mendadak saat kabel daya terlepas atau overheating.
Jaringan Multi-Lokasi	Deteksi IP Aktif & Tautan Cepat	Mendeteksi IP Wi-Fi aktif secara otomatis setiap kali berpindah antara kost dan kampus, lalu menampilkan tombol copy sekali klik untuk alamat Minecraft (:25565), Panel (:8080), dan Nextcloud (:8081).
Kesehatan Stack Docker	Status Container Inti Homelab	Memeriksa status hidup/mati (Up/Down) dan uptime container Nextcloud, Nginx Proxy Manager, MariaDB, dan Redis melalui /var/run/docker.sock (read-only) atau pengecekan port internal.
Telemetri Minecraft	Daftar Pemain Online & Avatar	Mengambil daftar pemain yang sedang masuk dari status.players.sample (mcstatus) dan menampilkannya bersama avatar kepala karakter serta nilai latensi (ping).
Visualisasi Tren	Grafik Riwayat 5 Menit (In-Memory)	Menyimpan 60 sampel metrik terakhir di memori Python menggunakan collections.deque(maxlen=60) untuk merender grafik lonjakan CPU/RAM dengan Chart.js tanpa perlu memasang database tambahan.
Otomasi & Kendali	Notifikasi Webhook & Tombol Aksi	Mengirim peringatan ke Discord atau Telegram saat baterai turun di bawah 20%, suhu CPU di atas 85°C, atau server Minecraft offline, ditambah tombol Start/Restart yang dilindungi PIN.
Tiga Prioritas Paling Berdampak untuk Ditambahkan Pertama Kali
Indikator Baterai & Suhu CPU di Kartu Host
Laptop yang difungsikan sebagai server rentan mati mendadak jika adaptor daya tersenggol atau listrik kost padam. Dengan membaca /sys/class/power_supply dan /sys/class/thermal melalui psutil, kartu Host Server dapat menampilkan badge status seperti Charging (85%) atau peringatan merah Discharging (18%) beserta suhu prosesor dalam derajat Celcius.

Panel "Quick Access & Service Health" Dinamis
Saat berpindah dari jaringan kost (192.168.1.105) ke jaringan kampus (10.80.0.75), kamu tidak perlu lagi membuka terminal untuk mengecek IP baru. Dashboard dapat mendeteksi IP antarmuka wlp3s0 secara otomatis dan menyajikan kartu status hijau/merah untuk Nextcloud, Nginx Proxy Manager, Pterodactyl Panel, dan Wings lengkap dengan tombol salin alamat IP server Minecraft.

Peringatan Otomatis ke Discord atau Telegram
Tambahkan tugas latar belakang (background task) di FastAPI yang berjalan setiap 15 detik untuk mengirim pesan ke Webhook Discord atau Bot Telegram milikmu begitu terdeteksi kondisi kritis—seperti status daya berubah menjadi Discharging, penggunaan RAM menyentuh 95%, atau daemon Wings berhenti merespons.

Fitur mana yang ingin langsung kamu tambahkan ke main.py dan index.html terlebih dahulu—indikator baterai dan suhu laptop, deteksi IP otomatis beserta status container Docker, atau notifikasi peringatan ke Discord/Telegram?

saya setujui semua saranmu itu! untuk otomasi dan kendali cukup lewat discord saja

Seluruh fitur pemantauan perangkat keras laptop, deteksi IP Wi-Fi otomatis, status container Docker, grafik riwayat 5 menit, daftar pemain Minecraft, serta otomasi dan kendali eksklusif lewat Discord siap diterapkan ke proyek ~/homelab/status-page.

1. Siapkan Webhook & Bot Token di Discord
Sebelum memperbarui konfigurasi .env, siapkan dua kredensial dari Discord:

Webhook URL (untuk Notifikasi Peringatan Otomatis):

Buka server Discord pribadimu → klik ikon roda gigi pada channel pilihan (misalnya #server-alerts) → Integrations → Webhooks → New Webhook → klik Copy Webhook URL.

Bot Token & User ID (untuk Perintah Kendali !status, !mc, !power, !cmd):

Buka Discord Developer Portal → New Application → masuk ke tab Bot → klik Reset Token dan salin tokennya.

Masih di tab Bot, gulir ke bagian Privileged Gateway Intents dan aktifkan Message Content Intent, lalu klik Save Changes.

Undang bot ke server Discord milikmu melalui tab OAuth2 → URL Generator (centang bot, pilih izin Send Messages, Embed Links, Read Message History).

Aktifkan Developer Mode di pengaturan aplikasi Discord (Settings → Advanced → Developer Mode), klik kanan profilmu sendiri, lalu pilih Copy User ID.

2. Perbarui requirements.txt, .env, dan docker-compose.yml
Masuk ke direktori proyek di server Ubuntu:

Bash
cd ~/homelab/status-page
Tambahkan discord.py ke requirements.txt:

Bash
nano requirements.txt
Ganti isinya dengan:

Plaintext
fastapi==0.115.6
uvicorn==0.34.0
httpx==0.28.1
psutil==6.1.1
mcstatus==11.1.1
python-dotenv==1.0.1
discord.py==2.7.1
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

Tambahkan Kredensial Discord ke .env:

Bash
nano .env
Pertahankan empat baris kunci Pterodactyl yang sudah ada, lalu tambahkan tiga variabel Discord di bawahnya:

Cuplikan kode
PANEL_URL=http://host.docker.internal:8080
APP_API_KEY=ptla_KUNCI_APPLICATION_API_KAMU
CLIENT_API_KEY=ptlc_KUNCI_CLIENT_API_KAMU
MC_HOST=host.docker.internal
MC_PORT=25565

DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/ISI_WEBHOOK_URL_KAMU
DISCORD_BOT_TOKEN=ISI_BOT_TOKEN_DISCORD_KAMU
DISCORD_OWNER_ID=ISI_USER_ID_DISCORD_KAMU
(Catatan: Jika ingin menjalankan notifikasi webhook saja tanpa bot perintah, cukup kosongkan DISCORD_BOT_TOKEN=).
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

Pasang Akses Read-Only ke Sensor Laptop, Jaringan Host, dan Docker Socket di docker-compose.yml:

Bash
nano docker-compose.yml
Ganti seluruh isinya dengan:

YAML
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

3. Perbarui Backend Collector & Bot Discord (main.py)
Buka main.py dengan nano:

Bash
nano main.py
Hapus isi lama dan tempel kode lengkap berikut (mencakup pembacaan baterai/suhu laptop, deteksi IP Wi-Fi aktif, status container Docker, buffer grafik 5 menit, peringatan otomatis ke Discord Webhook, dan bot perintah Discord):

Python
import os
import glob
import time
import asyncio
from collections import deque
from contextlib import asynccontextmanager

import httpx
import psutil
import discord
from discord.ext import commands
from fastapi import FastAPI
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
from dotenv import load_dotenv
from mcstatus import JavaServer

load_dotenv()

PANEL_URL = os.getenv("PANEL_URL", "http://host.docker.internal:8080").rstrip("/")
APP_KEY = os.getenv("APP_API_KEY", "")
CLIENT_KEY = os.getenv("CLIENT_API_KEY", "")
MC_HOST = os.getenv("MC_HOST", "host.docker.internal")
MC_PORT = int(os.getenv("MC_PORT", "25565"))

DISCORD_WEBHOOK_URL = os.getenv("DISCORD_WEBHOOK_URL", "").strip()
DISCORD_BOT_TOKEN = os.getenv("DISCORD_BOT_TOKEN", "").strip()
DISCORD_OWNER_ID = os.getenv("DISCORD_OWNER_ID", "").strip()

cache_data = {"timestamp": 0, "payload": {}}
history_buffer = deque(maxlen=60)  # 60 sampel x 5 detik = riwayat 5 menit
last_history_ts = 0.0

alert_state = {
    "initialized": False,
    "ac_plugged": None,
    "low_battery_sent": False,
    "high_temp_sent": False,
    "nodes": {},
    "mc_online": None,
    "containers": {},
}


def get_host_wifi_ip() -> str:
    """Membaca IP LAN aktif laptop dari /host/proc/net/fib_trie (kost maupun kampus)."""
    fib_path = "/host/proc/net/fib_trie"
    if os.path.exists(fib_path):
        try:
            with open(fib_path, "r", encoding="utf-8") as f:
                lines = f.readlines()
            prev_ip = None
            candidates = []
            for line in lines:
                stripped = line.strip()
                if stripped.startswith("|-- "):
                    prev_ip = stripped.replace("|-- ", "").strip()
                elif "/32 host LOCAL" in stripped and prev_ip:
                    if not prev_ip.startswith("127.") and not prev_ip.startswith("172."):
                        candidates.append(prev_ip)
            if candidates:
                return candidates[0]
        except Exception:
            pass
    return "127.0.0.1"


def get_battery_info() -> dict:
    """Membaca status baterai dan charger laptop dari /host/sys/class/power_supply."""
    bat_dirs = sorted(glob.glob("/host/sys/class/power_supply/BAT*"))
    if bat_dirs:
        bdir = bat_dirs[0]
        try:
            with open(os.path.join(bdir, "capacity"), "r") as f:
                percent = int(f.read().strip())
            with open(os.path.join(bdir, "status"), "r") as f:
                status = f.read().strip()  # Charging, Discharging, Full, Not charging
            plugged = status.lower() in ("charging", "full", "not charging")
            return {"available": True, "percent": percent, "status": status, "plugged": plugged}
        except Exception:
            pass

    bat = psutil.sensors_battery()
    if bat:
        status = "Charging" if bat.power_plugged else "Discharging"
        return {
            "available": True,
            "percent": round(bat.percent),
            "status": status,
            "plugged": bool(bat.power_plugged),
        }
    return {"available": False, "percent": 100, "status": "AC Power", "plugged": True}


def get_cpu_temp() -> float | None:
    """Membaca suhu CPU (°C) dari /host/sys/class/thermal."""
    zones = sorted(glob.glob("/host/sys/class/thermal/thermal_zone*"))
    temps = []
    for z in zones:
        try:
            ztype = ""
            type_file = os.path.join(z, "type")
            if os.path.exists(type_file):
                with open(type_file, "r") as f:
                    ztype = f.read().strip().lower()
            with open(os.path.join(z, "temp"), "r") as f:
                val = int(f.read().strip()) / 1000.0
            if 10.0 < val < 120.0:
                if "x86_pkg" in ztype or "cpu" in ztype or "acpitz" in ztype:
                    return round(val, 1)
                temps.append(val)
        except Exception:
            continue
    if temps:
        return round(max(temps), 1)
    return None


async def fetch_docker_containers() -> list:
    """Mengambil daftar container Docker melalui Unix Socket read-only."""
    if not os.path.exists("/var/run/docker.sock"):
        return []
    try:
        transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
        async with httpx.AsyncClient(transport=transport, timeout=3.0) as client:
            res = await client.get("http://docker/containers/json?all=true")
            if res.status_code == 200:
                items = []
                for c in res.json():
                    raw_names = c.get("Names", ["/unknown"])
                    name = raw_names[0].lstrip("/")
                    state = c.get("State", "unknown")
                    status_text = c.get("Status", "-")
                    items.append({
                        "name": name,
                        "state": state,
                        "status": status_text,
                        "online": state == "running",
                    })
                items.sort(key=lambda x: x["name"])
                return items
    except Exception:
        pass
    return []


async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6):
    if not DISCORD_WEBHOOK_URL:
        return
    payload = {
        "embeds": [
            {
                "title": title,
                "description": description,
                "color": color,
                "footer": {"text": "TRPL Homelab Monitor"},
                "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
            }
        ]
    }
    try:
        async with httpx.AsyncClient(timeout=5.0) as client:
            await client.post(DISCORD_WEBHOOK_URL, json=payload)
    except Exception:
        pass


async def evaluate_alerts(data: dict):
    """Mengecek perubahan kondisi kritis dan mengirim notifikasi ke Discord Webhook."""
    bat = data["host"]["battery"]
    temp = data["host"]["cpu_temp"]
    nodes = {n["name"]: n["online"] for n in data["nodes"]}
    mc_online = data["minecraft"]["online"]
    containers = {c["name"]: c["online"] for c in data["containers"]}

    if not alert_state["initialized"]:
        alert_state["initialized"] = True
        alert_state["ac_plugged"] = bat["plugged"]
        alert_state["nodes"] = nodes
        alert_state["mc_online"] = mc_online
        alert_state["containers"] = containers
        return

    # 1. Alert Charger & Baterai
    if bat["available"]:
        if alert_state["ac_plugged"] is True and not bat["plugged"]:
            await send_discord_webhook(
                "⚡ Charger Laptop Terlepas!",
                f"Server berjalan menggunakan baterai (**{bat['percent']}%**). Segera periksa sambungan listrik.",
                color=0xF59E0B,
            )
        elif alert_state["ac_plugged"] is False and bat["plugged"]:
            await send_discord_webhook(
                "🔌 Charger Laptop Terhubung Kembali",
                f"Daya AC kembali masuk. Kapasitas baterai saat ini: **{bat['percent']}%**.",
                color=0x10B981,
            )
        alert_state["ac_plugged"] = bat["plugged"]

        if not bat["plugged"] and bat["percent"] <= 20 and not alert_state["low_battery_sent"]:
            alert_state["low_battery_sent"] = True
            await send_discord_webhook(
                "🪫 Peringatan Baterai Kritis (≤ 20%)",
                f"Baterai server tersisa **{bat['percent']}%** dan belum terhubung ke charger!",
                color=0xEF4444,
            )
        elif bat["percent"] > 25 or bat["plugged"]:
            alert_state["low_battery_sent"] = False

    # 2. Alert Suhu CPU
    if temp is not None:
        if temp >= 85.0 and not alert_state["high_temp_sent"]:
            alert_state["high_temp_sent"] = True
            await send_discord_webhook(
                "🌡️ Peringatan Suhu CPU Tinggi",
                f"Suhu prosesor laptop mencapai **{temp}°C**.",
                color=0xEF4444,
            )
        elif temp < 78.0:
            alert_state["high_temp_sent"] = False

    # 3. Alert Status Node Wings
    for name, is_up in nodes.items():
        prev = alert_state["nodes"].get(name)
        if prev is True and not is_up:
            await send_discord_webhook("🔴 Node Wings Offline", f"Node **{name}** tidak merespons.", 0xEF4444)
        elif prev is False and is_up:
            await send_discord_webhook("🟢 Node Wings Kembali Online", f"Node **{name}** telah terhubung kembali.", 0x10B981)
    alert_state["nodes"] = nodes

    # 4. Alert Minecraft Server
    if alert_state["mc_online"] is True and not mc_online:
        await send_discord_webhook("⛏️ Server Minecraft Offline", "Server Minecraft tidak dapat dijangkau.", 0xEF4444)
    elif alert_state["mc_online"] is False and mc_online:
        await send_discord_webhook("⛏️ Server Minecraft Online", f"Server aktif di `{data['host']['ip']}:{MC_PORT}`.", 0x10B981)
    alert_state["mc_online"] = mc_online

    # 5. Alert Container Docker
    for cname, is_up in containers.items():
        prev = alert_state["containers"].get(cname)
        if prev is True and not is_up:
            await send_discord_webhook("🐳 Container Docker Berhenti", f"Container **{cname}** berstatus `exited`.", 0xEF4444)
    alert_state["containers"] = containers


async def collect_all_data() -> dict:
    global last_history_ts
    app_headers = {"Authorization": f"Bearer {APP_KEY}", "Accept": "application/json"}
    client_headers = {"Authorization": f"Bearer {CLIENT_KEY}", "Accept": "application/json"}
    nodes_list = []
    servers_list = []

    async with httpx.AsyncClient(timeout=5.0) as client:
        # 1. Nodes Pterodactyl
        try:
            res_nodes = await client.get(f"{PANEL_URL}/api/application/nodes", headers=app_headers)
            if res_nodes.status_code == 200:
                for item in res_nodes.json().get("data", []):
                    attr = item["attributes"]
                    port = attr["daemon_listen"]
                    is_online = False
                    try:
                        ping_local = await client.get(f"http://host.docker.internal:{port}/api/system", timeout=2.0)
                        is_online = ping_local.status_code in (200, 401, 403)
                    except Exception:
                        is_online = False
                    nodes_list.append({
                        "id": attr["id"],
                        "name": attr["name"],
                        "online": is_online,
                        "memory_total_mb": attr["memory"],
                        "disk_total_mb": attr["disk"],
                    })
        except Exception as e:
            nodes_list.append({"name": "Panel Unreachable", "online": False, "error": str(e)})

        # 2. Servers Pterodactyl
        try:
            res_servers = await client.get(f"{PANEL_URL}/api/client", headers=client_headers)
            if res_servers.status_code == 200:
                for srv in res_servers.json().get("data", []):
                    attr = srv["attributes"]
                    ident = attr["identifier"]
                    limits = attr["limits"]
                    res_usage = await client.get(
                        f"{PANEL_URL}/api/client/servers/{ident}/resources",
                        headers=client_headers,
                    )
                    state = "offline"
                    resources = {}
                    if res_usage.status_code == 200:
                        u_attr = res_usage.json().get("attributes", {})
                        state = u_attr.get("current_state", "offline")
                        resources = u_attr.get("resources", {})
                    servers_list.append({
                        "id": ident,
                        "name": attr["name"],
                        "state": state,
                        "cpu_percent": round(resources.get("cpu_absolute", 0.0), 2),
                        "memory_mb": round(resources.get("memory_bytes", 0) / (1024 * 1024), 1),
                        "memory_limit_mb": limits.get("memory", 0),
                        "disk_mb": round(resources.get("disk_bytes", 0) / (1024 * 1024), 1),
                        "disk_limit_mb": limits.get("disk", 0),
                        "uptime_sec": int(resources.get("uptime", 0) / 1000),
                        "net_rx_mb": round(resources.get("network_rx_bytes", 0) / (1024 * 1024), 2),
                        "net_tx_mb": round(resources.get("network_tx_bytes", 0) / (1024 * 1024), 2),
                    })
        except Exception:
            pass

    # 3. Minecraft Java Status & Daftar Pemain
    mc_info = {
        "online": False,
        "players_online": 0,
        "players_max": 0,
        "latency_ms": 0,
        "version": "-",
        "player_list": [],
    }
    try:
        mc_srv = await JavaServer.async_lookup(f"{MC_HOST}:{MC_PORT}", timeout=2.0)
        status = await mc_srv.async_status()
        sample = []
        if status.players.sample:
            sample = [p.name for p in status.players.sample if p.name]
        mc_info = {
            "online": True,
            "players_online": status.players.online,
            "players_max": status.players.max,
            "latency_ms": round(status.latency, 1),
            "version": status.version.name,
            "player_list": sample,
        }
    except Exception:
        pass

    # 4. Host Hardware & Docker Containers
    vm = psutil.virtual_memory()
    du = psutil.disk_usage("/")
    cpu_pct = psutil.cpu_percent(interval=None)
    ram_pct = round(vm.percent, 1)
    host_ip = get_host_wifi_ip()
    battery = get_battery_info()
    cpu_temp = get_cpu_temp()
    containers = await fetch_docker_containers()

    now = time.time()
    if now - last_history_ts >= 4.5:
        history_buffer.append({
            "time": time.strftime("%H:%M:%S", time.localtime(now)),
            "cpu": cpu_pct,
            "ram": ram_pct,
        })
        last_history_ts = now

    payload = {
        "updated_at": int(now),
        "host": {
            "ip": host_ip,
            "cpu_percent": cpu_pct,
            "cpu_temp": cpu_temp,
            "ram_percent": ram_pct,
            "ram_used_gb": round(vm.used / (1024**3), 2),
            "ram_total_gb": round(vm.total / (1024**3), 2),
            "disk_used_gb": round(du.used / (1024**3), 1),
            "disk_total_gb": round(du.total / (1024**3), 1),
            "battery": battery,
        },
        "nodes": nodes_list,
        "servers": servers_list,
        "containers": containers,
        "minecraft": mc_info,
        "history": list(history_buffer),
    }

    cache_data["payload"] = payload
    cache_data["timestamp"] = now
    await evaluate_alerts(payload)
    return payload


# --- DISCORD BOT KENDALI & MONITORING ---
intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix="!", intents=intents, help_command=None)


def is_authorized(ctx) -> bool:
    if not DISCORD_OWNER_ID:
        return True
    return str(ctx.author.id) == DISCORD_OWNER_ID


@bot.command(name="help")
async def cmd_help(ctx):
    embed = discord.Embed(title="🤖 Perintah Kendali TRPL Homelab", color=0x3B82F6)
    embed.add_field(name="!status", value="Cek baterai, suhu CPU, IP Wi-Fi aktif, Node, dan container Docker", inline=False)
    embed.add_field(name="!mc", value="Cek status server Minecraft, ping, dan daftar pemain online", inline=False)
    embed.add_field(name="!power <start|restart|stop>", value="Kendalikan daya server Minecraft (khusus pemilik)", inline=False)
    embed.add_field(name="!cmd <perintah>", value="Kirim perintah konsol ke server Minecraft (khusus pemilik)", inline=False)
    await ctx.send(embed=embed)


@bot.command(name="status")
async def cmd_status(ctx):
    data = cache_data["payload"] or await collect_all_data()
    h = data["host"]
    bat = h["battery"]
    temp_str = f"{h['cpu_temp']}°C" if h["cpu_temp"] is not None else "N/A"
    bat_str = f"{bat['percent']}% ({bat['status']})"

    nodes_txt = "\n".join([f"{'🟢' if n['online'] else '🔴'} **{n['name']}**" for n in data["nodes"]]) or "-"
    running_c = sum(1 for c in data["containers"] if c["online"])
    total_c = len(data["containers"])

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 9 dari 151
FILE-INI          : part_009_dari_151.md
KATA-GLOBAL       : #32,098 s.d. #36,117 dari 650,101 kata
SHA256-ISI        : 45c360a7f855
ID-KELUAR         : [BATAS-009]  --> cocokkan dengan ID-MASUK di awal part_010_dari_151.md
BERLANJUT-KE      : part_010_dari_151.md (dimulai di kata global #36,118)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... data["nodes"]]) or "-" running_c = sum(1 for c in data["containers"] if c["online"]) total_c = len(data["containers"])"
AWAL-BAGIAN-BARU  : "embed = discord.Embed(title="📊 Status Homelab & Laptop Server", color=0x10B981) embed.add_field(name="🌐 IP Wi-Fi Aktif", value=f"`{h['ip']}`", inline=True) ..."
=============================================================== -->
