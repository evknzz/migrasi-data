<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 10 dari 151
FILE-INI          : part_010_dari_151.md
KATA-GLOBAL       : #36,118 s.d. #40,151 dari 650,101 kata (4,034 kata)
SHA256-ISI        : b1fee69dbfb6
ID-MASUK          : [BATAS-009]  <-- cocokkan dengan ID-KELUAR di akhir part_009_dari_151.md
TERSAMBUNG-DARI   : part_009_dari_151.md (berakhir di kata global #36,117)
AKHIR-BAGIAN-LALU : "... data["nodes"]]) or "-" running_c = sum(1 for c in data["containers"] if c["online"]) total_c = len(data["containers"])"
AWAL-BAGIAN-INI   : "embed = discord.Embed(title="📊 Status Homelab & Laptop Server", color=0x10B981) embed.add_field(name="🌐 IP Wi-Fi Aktif", value=f"`{h['ip']}`", inline=True) ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    embed = discord.Embed(title="📊 Status Homelab & Laptop Server", color=0x10B981)
    embed.add_field(name="🌐 IP Wi-Fi Aktif", value=f"`{h['ip']}`", inline=True)
    embed.add_field(name="🔋 Baterai", value=bat_str, inline=True)
    embed.add_field(name="🌡️ Suhu CPU", value=temp_str, inline=True)
    embed.add_field(name="⚙️ CPU & RAM Host", value=f"CPU: **{h['cpu_percent']}%**\nRAM: **{h['ram_used_gb']}/{h['ram_total_gb']} GB**", inline=True)
    embed.add_field(name="🐳 Docker Stack", value=f"**{running_c}/{total_c}** Container Aktif", inline=True)
    embed.add_field(name="🖥️ Node Wings", value=nodes_txt, inline=True)
    await ctx.send(embed=embed)


@bot.command(name="mc")
async def cmd_mc(ctx):
    data = cache_data["payload"] or await collect_all_data()
    mc = data["minecraft"]
    ip = data["host"]["ip"]
    if not mc["online"]:
        await ctx.send("🔴 Server Minecraft sedang **Offline**.")
        return
    players = ", ".join(mc["player_list"]) if mc["player_list"] else "Tidak ada pemain"
    embed = discord.Embed(title="⛏️ Status Server Minecraft", color=0x10B981)
    embed.add_field(name="Alamat Lokal", value=f"`{ip}:{MC_PORT}`", inline=True)
    embed.add_field(name="Pemain", value=f"**{mc['players_online']} / {mc['players_max']}**", inline=True)
    embed.add_field(name="Ping & Versi", value=f"{mc['latency_ms']} ms • {mc['version']}", inline=True)
    embed.add_field(name="Daftar Pemain Online", value=players, inline=False)
    await ctx.send(embed=embed)


@bot.command(name="power")
async def cmd_power(ctx, action: str = ""):
    if not is_authorized(ctx):
        await ctx.send("⛔ Akses ditolak. Perintah ini hanya untuk pemilik server.")
        return
    action = action.lower().strip()
    if action not in ("start", "restart", "stop", "kill"):
        await ctx.send("Gunakan format: `!power start`, `!power restart`, atau `!power stop`")
        return

    data = cache_data["payload"] or await collect_all_data()
    if not data["servers"]:
        await ctx.send("⚠️ Tidak ada server terdaftar di Pterodactyl.")
        return

    srv = data["servers"][0]
    headers = {"Authorization": f"Bearer {CLIENT_KEY}", "Accept": "application/json", "Content-Type": "application/json"}
    async with httpx.AsyncClient(timeout=5.0) as client:
        res = await client.post(
            f"{PANEL_URL}/api/client/servers/{srv['id']}/power",
            headers=headers,
            json={"signal": action},
        )
    if res.status_code == 204:
        await ctx.send(f"✅ Sinyal **`{action.upper()}`** berhasil dikirim ke server **{srv['name']}**.")
    else:
        await ctx.send(f"❌ Gagal mengirim perintah (HTTP {res.status_code}).")


@bot.command(name="cmd")
async def cmd_console(ctx, *, command: str = ""):
    if not is_authorized(ctx):
        await ctx.send("⛔ Akses ditolak. Perintah ini hanya untuk pemilik server.")
        return
    if not command.strip():
        await ctx.send("Gunakan format: `!cmd <perintah minecraft>` (contoh: `!cmd whitelist add Steve`)")
        return

    data = cache_data["payload"] or await collect_all_data()
    if not data["servers"]:
        await ctx.send("⚠️ Tidak ada server terdaftar di Pterodactyl.")
        return

    srv = data["servers"][0]
    headers = {"Authorization": f"Bearer {CLIENT_KEY}", "Accept": "application/json", "Content-Type": "application/json"}
    async with httpx.AsyncClient(timeout=5.0) as client:
        res = await client.post(
            f"{PANEL_URL}/api/client/servers/{srv['id']}/command",
            headers=headers,
            json={"command": command.strip()},
        )
    if res.status_code == 204:
        await ctx.send(f"📟 Perintah `{command.strip()}` dijalankan di konsol **{srv['name']}**.")
    else:
        await ctx.send(f"❌ Gagal mengirim perintah konsol (HTTP {res.status_code}). Pastikan server sedang menyala.")


async def background_poller():
    while True:
        try:
            await collect_all_data()
        except Exception:
            pass
        await asyncio.sleep(15)


@asynccontextmanager
async def lifespan(app: FastAPI):
    poller_task = asyncio.create_task(background_poller())
    bot_task = None
    if DISCORD_BOT_TOKEN:
        bot_task = asyncio.create_task(bot.start(DISCORD_BOT_TOKEN))
    yield
    poller_task.cancel()
    if bot_task:
        await bot.close()
        bot_task.cancel()


app = FastAPI(title="TRPL Homelab Realtime Status", lifespan=lifespan)
app.mount("/static", StaticFiles(directory="static"), name="static")


@app.get("/api/status")
async def get_status():
    now = time.time()
    if now - cache_data["timestamp"] > 5 or not cache_data["payload"]:
        return await collect_all_data()
    return cache_data["payload"]


@app.get("/")
async def index():
    return FileResponse("static/index.html")
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

4. Perbarui Tampilan Web Dashboard (static/index.html)
Buka static/index.html dengan nano:

Bash
nano static/index.html
Ganti isinya dengan kode berikut yang menambahkan kartu baterai/suhu laptop, tombol salin cepat IP Wi-Fi aktif, grafik tren 5 menit Chart.js, daftar container Docker, dan avatar pemain Minecraft:

HTML
<!DOCTYPE html>
<html lang="id" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TRPL Homelab — Realtime Monitor</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen font-sans antialiased">
  <div class="max-w-6xl mx-auto px-4 py-8">
    <!-- Header -->
    <header class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800 pb-6 mb-6">
      <div>
        <h1 class="text-2xl font-bold tracking-tight text-white">TRPL Homelab & Server Monitor</h1>
        <p class="text-sm text-slate-400 mt-1">Telemetri perangkat keras laptop, Docker stack, dan server game</p>
      </div>
      <div class="flex flex-wrap items-center gap-3">
        <button onclick="copyText(currentHostIp, this)" class="text-xs bg-indigo-500/15 hover:bg-indigo-500/25 text-indigo-300 border border-indigo-500/30 px-3 py-2 rounded-lg transition">
          IP Wi-Fi: <strong id="header-ip">--</strong> (Salin)
        </button>
        <div class="flex items-center gap-2 text-xs bg-slate-900 border border-slate-800 px-3 py-2 rounded-lg">
          <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
          <span id="last-updated" class="text-slate-300">Memuat...</span>
        </div>
      </div>
    </header>

    <!-- Tautan Cepat Dinamis (Otomatis ikut IP Kost / Kampus) -->
    <section class="grid grid-cols-2 md:grid-cols-4 gap-3 mb-8" id="quick-links"></section>

    <!-- Metrik Laptop Server -->
    <section class="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
      <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-5">
        <p class="text-xs uppercase tracking-wider text-slate-400">Prosesor & Suhu</p>
        <p id="host-cpu" class="text-2xl font-bold text-white mt-2">--%</p>
        <p id="host-temp" class="text-xs text-slate-400 mt-1">Suhu CPU: -- °C</p>
      </div>
      <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-5">
        <p class="text-xs uppercase tracking-wider text-slate-400">Memori RAM Host</p>
        <p id="host-ram" class="text-2xl font-bold text-white mt-2">-- / -- GB</p>
        <p id="host-ram-pct" class="text-xs text-slate-400 mt-1">Terpakai: --%</p>
      </div>
      <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-5">
        <p class="text-xs uppercase tracking-wider text-slate-400">Daya & Baterai Laptop</p>
        <p id="host-bat" class="text-2xl font-bold text-emerald-400 mt-2">--%</p>
        <p id="host-bat-status" class="text-xs text-slate-400 mt-1">Status: --</p>
      </div>
      <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-5">
        <p class="text-xs uppercase tracking-wider text-slate-400">Penyimpanan Host</p>
        <p id="host-disk" class="text-2xl font-bold text-white mt-2">-- / -- GB</p>
        <p class="text-xs text-slate-400 mt-1">Partisi Utama (/)</p>
      </div>
    </section>

    <!-- Grafik Riwayat 5 Menit -->
    <section class="bg-slate-900/90 border border-slate-800 rounded-xl p-5 mb-8">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-base font-semibold text-white">Tren Beban CPU & RAM (5 Menit Terakhir)</h2>
        <span class="text-xs text-slate-400">Update tiap 5 detik</span>
      </div>
      <div class="h-52">
        <canvas id="historyChart"></canvas>
      </div>
    </section>

    <!-- Minecraft Multiplayer & Pemain Online -->
    <section class="bg-slate-900/90 border border-slate-800 rounded-xl p-5 mb-8">
      <div class="flex flex-wrap items-center justify-between gap-4">
        <div>
          <p class="text-xs uppercase tracking-wider text-slate-400">Minecraft Java Server</p>
          <div class="flex items-center gap-3 mt-1">
            <h2 id="mc-status" class="text-xl font-bold text-rose-400">Offline</h2>
            <span id="mc-meta" class="text-xs text-slate-400">Ping: -- ms | Versi: -</span>
          </div>
        </div>
        <div id="mc-players-avatars" class="flex flex-wrap items-center gap-2"></div>
      </div>
    </section>

    <!-- Status Nodes & Server Pterodactyl -->
    <section class="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-8">
      <div>
        <h2 class="text-base font-semibold text-white mb-3">Node Pterodactyl</h2>
        <div id="nodes-container" class="space-y-3"></div>
      </div>
      <div class="lg:col-span-2">
        <h2 class="text-base font-semibold text-white mb-3">Resource Server Game</h2>
        <div id="servers-container" class="space-y-3"></div>
      </div>
    </section>

    <!-- Status Container Docker -->
    <section>
      <h2 class="text-base font-semibold text-white mb-3">Status Container Docker Homelab</h2>
      <div id="containers-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>
    </section>
  </div>

  <script>
    let currentHostIp = "127.0.0.1";

    function copyText(text, btn) {
      navigator.clipboard.writeText(text);
      const orig = btn.innerHTML;
      btn.innerHTML = "Tersalin!";
      setTimeout(() => { btn.innerHTML = orig; }, 1200);
    }

    function formatUptime(sec) {
      if (!sec) return "0m";
      const h = Math.floor(sec / 3600);
      const m = Math.floor((sec % 3600) / 60);
      return h > 0 ? `${h}j ${m}m` : `${m}m`;
    }

    // Inisialisasi Chart.js
    const ctx = document.getElementById("historyChart").getContext("2d");
    const historyChart = new Chart(ctx, {
      type: "line",
      data: {
        labels: [],
        datasets: [
          {
            label: "CPU Host (%)",
            data: [],
            borderColor: "#38bdf8",
            backgroundColor: "rgba(56, 189, 248, 0.12)",
            tension: 0.3,
            fill: true,
            pointRadius: 1.5,
          },
          {
            label: "RAM Host (%)",
            data: [],
            borderColor: "#a855f7",
            backgroundColor: "rgba(168, 85, 247, 0.12)",
            tension: 0.3,
            fill: true,
            pointRadius: 1.5,
          },
        ],
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        animation: false,
        scales: {
          y: { min: 0, max: 100, grid: { color: "#1e293b" }, ticks: { color: "#94a3b8" } },
          x: { grid: { display: false }, ticks: { color: "#64748b", maxTicksLimit: 8 } },
        },
        plugins: { legend: { labels: { color: "#cbd5e1" } } },
      },
    });

    async function refreshStatus() {
      try {
        const res = await fetch("/api/status");
        const data = await res.json();
        const h = data.host;
        currentHostIp = h.ip;

        document.getElementById("header-ip").textContent = h.ip;
        document.getElementById("last-updated").textContent =
          "Update: " + new Date(data.updated_at * 1000).toLocaleTimeString("id-ID");

        // Quick Links
        const links = [
          { label: "Minecraft Server", val: `${h.ip}:25565`, copy: true },
          { label: "Pterodactyl Panel", val: `http://${h.ip}:8080`, copy: false },
          { label: "Nextcloud Storage", val: `http://${h.ip}:8081`, copy: false },
          { label: "Nginx Proxy Manager", val: `http://${h.ip}:81`, copy: false },
        ];
        document.getElementById("quick-links").innerHTML = links.map(l => l.copy
          ? `<button onclick="copyText('${l.val}', this)" class="text-left bg-slate-900 hover:bg-slate-800/80 border border-slate-800 rounded-xl p-3.5 transition">
               <span class="text-xs text-slate-400 block">${l.label} (Klik Salin)</span>
               <span class="text-sm font-semibold text-emerald-400 truncate block mt-0.5">${l.val}</span>
             </button>`
          : `<a href="${l.val}" target="_blank" class="bg-slate-900 hover:bg-slate-800/80 border border-slate-800 rounded-xl p-3.5 transition block">
               <span class="text-xs text-slate-400 block">${l.label} ↗</span>
               <span class="text-sm font-semibold text-sky-400 truncate block mt-0.5">${l.val}</span>
             </a>`
        ).join("");

        // Host Cards
        document.getElementById("host-cpu").textContent = `${h.cpu_percent}%`;
        document.getElementById("host-temp").textContent = h.cpu_temp !== null ? `Suhu CPU: ${h.cpu_temp} °C` : "Suhu CPU: N/A";
        document.getElementById("host-ram").textContent = `${h.ram_used_gb} / ${h.ram_total_gb} GB`;
        document.getElementById("host-ram-pct").textContent = `Terpakai: ${h.ram_percent}%`;
        document.getElementById("host-disk").textContent = `${h.disk_used_gb} / ${h.disk_total_gb} GB`;

        const batEl = document.getElementById("host-bat");
        batEl.textContent = `${h.battery.percent}%`;
        batEl.className = `text-2xl font-bold mt-2 ${h.battery.plugged ? "text-emerald-400" : (h.battery.percent <= 20 ? "text-rose-400" : "text-amber-400")}`;
        document.getElementById("host-bat-status").textContent = `Status: ${h.battery.status}`;

        // Update Chart
        if (data.history && data.history.length > 0) {
          historyChart.data.labels = data.history.map(item => item.time);
          historyChart.data.datasets[0].data = data.history.map(item => item.cpu);
          historyChart.data.datasets[1].data = data.history.map(item => item.ram);
          historyChart.update();
        }

        // Minecraft
        const mc = data.minecraft;
        const mcEl = document.getElementById("mc-status");
        if (mc.online) {
          mcEl.textContent = `Online (${mc.players_online}/${mc.players_max} Pemain)`;
          mcEl.className = "text-xl font-bold text-emerald-400";
          document.getElementById("mc-meta").textContent = `Ping: ${mc.latency_ms} ms • ${mc.version}`;
          document.getElementById("mc-players-avatars").innerHTML = mc.player_list.map(name => `
            <div class="flex items-center gap-2 bg-slate-950 border border-slate-800 px-2.5 py-1.5 rounded-lg">
              <img src="https://mc-heads.net/avatar/${name}/24" alt="${name}" class="w-5 h-5 rounded" />
              <span class="text-xs font-medium text-slate-200">${name}</span>
            </div>
          `).join("");
        } else {
          mcEl.textContent = "Offline";
          mcEl.className = "text-xl font-bold text-rose-400";
          document.getElementById("mc-meta").textContent = "Server sedang mati atau tidak terjangkau";
          document.getElementById("mc-players-avatars").innerHTML = "";
        }

        // Nodes
        document.getElementById("nodes-container").innerHTML = data.nodes.map(n => `
          <div class="bg-slate-900 border border-slate-800 rounded-xl p-4 flex items-center justify-between">
            <div>
              <h3 class="font-semibold text-white">${n.name}</h3>
              <p class="text-xs text-slate-400 mt-1">${(n.memory_total_mb/1024).toFixed(1)} GB RAM • ${(n.disk_total_mb/1024).toFixed(0)} GB Disk</p>
            </div>
            <span class="px-2.5 py-1 text-xs font-semibold rounded-full ${n.online ? 'bg-emerald-500/15 text-emerald-400' : 'bg-rose-500/15 text-rose-400'}">
              ${n.online ? 'ONLINE' : 'OFFLINE'}
            </span>
          </div>
        `).join("") || '<p class="text-sm text-slate-500">Tidak ada node.</p>';

        // Servers
        document.getElementById("servers-container").innerHTML = data.servers.map(s => {
          const isRun = s.state === "running";
          const ramPct = s.memory_limit_mb > 0 ? Math.min(100, (s.memory_mb / s.memory_limit_mb) * 100).toFixed(0) : 0;
          return `
            <div class="bg-slate-900 border border-slate-800 rounded-xl p-4">
              <div class="flex items-center justify-between mb-3">
                <div>
                  <h3 class="font-bold text-white">${s.name}</h3>
                  <p class="text-xs text-slate-400">Uptime: ${formatUptime(s.uptime_sec)}</p>
                </div>
                <span class="px-2.5 py-1 text-xs font-semibold uppercase rounded-full ${isRun ? 'bg-emerald-500/15 text-emerald-400' : 'bg-amber-500/15 text-amber-400'}">
                  ${s.state}
                </span>
              </div>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                <div class="bg-slate-950 p-2.5 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block">CPU</span>
                  <span class="font-semibold text-white">${s.cpu_percent}%</span>
                </div>
                <div class="bg-slate-950 p-2.5 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block">RAM (${ramPct}%)</span>
                  <span class="font-semibold text-white">${(s.memory_mb/1024).toFixed(2)}/${(s.memory_limit_mb/1024).toFixed(1)} GB</span>
                </div>
                <div class="bg-slate-950 p-2.5 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block">Disk</span>
                  <span class="font-semibold text-white">${(s.disk_mb/1024).toFixed(2)}/${(s.disk_limit_mb/1024).toFixed(0)} GB</span>
                </div>
                <div class="bg-slate-950 p-2.5 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block">Jaringan</span>
                  <span class="font-semibold text-white">↓${s.net_rx_mb} / ↑${s.net_tx_mb} MB</span>
                </div>
              </div>
            </div>
          `;
        }).join("") || '<p class="text-sm text-slate-500">Belum ada server game.</p>';

        // Containers
        document.getElementById("containers-container").innerHTML = data.containers.map(c => `
          <div class="bg-slate-900 border border-slate-800 rounded-xl p-3.5 flex items-center justify-between">
            <div class="truncate pr-2">
              <p class="text-sm font-semibold text-white truncate">${c.name}</p>
              <p class="text-xs text-slate-400 truncate mt-0.5">${c.status}</p>
            </div>
            <span class="w-2.5 h-2.5 rounded-full shrink-0 ${c.online ? 'bg-emerald-400' : 'bg-rose-400'}"></span>
          </div>
        `).join("") || '<p class="text-sm text-slate-500">Tidak ada container terdeteksi.</p>';
      } catch (err) {
        document.getElementById("last-updated").textContent = "Koneksi API terputus";
      }
    }

    refreshStatus();
    setInterval(refreshStatus, 5000);
  </script>
</body>
</html>
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

5. Bangun Ulang Container dan Uji Coba
Build ulang image Docker dan jalankan container:

Bash
cd ~/homelab/status-page
docker compose up -d --build
docker logs -f status-monitor
(Tekan Ctrl + C setelah log menampilkan Uvicorn running on [http://0.0.0.0:8000](http://0.0.0.0:8000) dan pesan login bot Discord).
Verifikasi: Tidak ada pesan traceback galat di terminal dan container status-monitor berjalan stabil.

Uji Dashboard Web & Bot Discord:

Buka [http://10.80.0.75:8090](http://10.80.0.75:8090) di browser untuk melihat metrik baterai, suhu CPU, grafik 5 menit, dan daftar container Docker.

Buka channel Discord tempat bot berada, lalu ketik !help, !status, atau !mc untuk memastikan bot merespons perintahmu secara langsung.

semua fitur sudah berjalan, mari kita lanjutkan ke fitur berikutnya

Dengan dashboard monitoring, sensor laptop, dan bot kendali Discord yang sudah aktif, pengembangan homelab berikutnya paling efektif diarahkan untuk mengurangi perawatan manual saat berpindah jaringan serta menambah ketahanan layanan.

Modul Lanjutan	Masalah yang Diselesaikan	Target Komponen
1. Auto-Sync IP Wi-Fi (Kost ↔ Kampus)	Menghilangkan kewajiban mengedit manual docker-compose.yml, config.php Nextcloud, dan config.yml Wings setiap kali laptop berpindah Wi-Fi.	Script systemd / NetworkManager dispatcher di host Ubuntu
2. Live Console Logs & Auto-Healing	Memantau log konsol Minecraft secara langsung di web/Discord (!logs) serta me-restart otomatis container Docker atau Wings jika mendadak mati.	main.py, index.html, dan Bot Discord (!docker, !logs)
3. Backup Otomatis Dunia ke Nextcloud	Mengamankan world server Minecraft 120 GB secara terjadwal langsung ke folder penyimpanan Nextcloud lengkap dengan laporan ukuran file di Discord.	Cronjob / Task FastAPI + volume Nextcloud + Discord Webhook
4. Cross-Play Bedrock & Domain Lokal NPM	Membuka akses pemain Minecraft HP (Bedrock) via GeyserMC/Floodgate serta mengganti akses port (:8080, :8081, :8090) menjadi alamat rapi lewat Nginx Proxy Manager.	Pterodactyl PaperMC + Nginx Proxy Manager (81)
Rincian Kemampuan Tiap Modul
Auto-Sync IP Wi-Fi Otomatis: Memanfaatkan hook NetworkManager (/etc/NetworkManager/dispatcher.d/) yang langsung berjalan setiap kali antarmuka wlp3s0 mendapat IP baru, lalu memperbarui IP di konfigurasi Wings, Nextcloud, serta mengirim pemberitahuan alamat IP baru ke Discord.

Live Console Logs & Auto-Healing: Menambahkan endpoint streaming log di status-monitor agar baris konsol server tampil realtime di halaman web maupun lewat perintah !logs <jumlah_baris> di Discord, disertai perintah !docker restart <nama_container> dan mekanisme auto-restart jika container inti berhenti.

Backup Dunia Minecraft ke Nextcloud: Mengarsipkan folder world, world_nether, dan world_the_end secara berkala (dengan retensi 3 backup terakhir agar disk 120 GB tidak penuh), memindahkannya ke direktori data Nextcloud agar bisa diunduh kapan saja, dan mengirim ringkasan status backup ke Discord.

Cross-Play Bedrock & Domain Lokal: Memasang plugin GeyserMC dan Floodgate pada server PaperMC (memanfaatkan port UDP 19132 yang sudah terbuka di UFW) serta mengatur reverse proxy di Nginx Proxy Manager agar seluruh layanan cukup diakses lewat nama host lokal.

Modul nomor berapa yang ingin langsung kita kerjakan dan terapkan sekarang?

Ayo ke pengembangan berikutnya

Kita mulai dengan Modul 1: Auto-Sync IP Wi-Fi (Kost ↔ Kampus) agar seluruh konfigurasi Pterodactyl Panel, Wings, dan Nextcloud otomatis menyesuaikan alamat IP setiap kali laptop berpindah jaringan tanpa perlu edit manual, sekaligus mengirim tautan akses baru ke Discord.

1. Buat Skrip Sinkronisasi Utama (/usr/local/bin/homelab-sync-ip.sh)
Buat berkas skrip sistem memakai nano:

Bash
sudo nano /usr/local/bin/homelab-sync-ip.sh
Tempel kode berikut:

Bash
#!/usr/bin/env bash
set -e

# 1. Deteksi IP aktif pada rute utama atau antarmuka Wi-Fi wlp3s0
NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)
if [ -z "$NEW_IP" ]; then
    NEW_IP=$(ip -4 -o addr show wlp3s0 2>/dev/null | awk '{print $4}' | cut -d/ -f1 | head -n1)
fi

# Keluar jika belum mendapat IPv4 yang valid
if ! [[ "$NEW_IP" =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
    exit 0
fi

# 2. Bandingkan dengan IP terakhir agar tidak restart berulang jika IP sama
STATE_FILE="/var/tmp/homelab_last_ip"
OLD_IP=""
if [ -f "$STATE_FILE" ]; then
    OLD_IP=$(cat "$STATE_FILE")
fi

if [ "$NEW_IP" = "$OLD_IP" ] && [ "$1" != "--force" ]; then
    exit 0
fi

echo "$NEW_IP" > "$STATE_FILE"

# 3. Perbarui konfigurasi Pterodactyl Wings & restart layanan
if [ -f /etc/pterodactyl/config.yml ]; then
    sed -i -E "s|http://[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+:8080|http://${NEW_IP}:8080|g" /etc/pterodactyl/config.yml
    systemctl restart wings || true
fi

# 4. Perbarui APP_URL Pterodactyl Panel & FQDN Main Node
PTERO_DIR="/home/evankece325/homelab/pterodactyl"
if [ -f "${PTERO_DIR}/docker-compose.yml" ]; then
    sed -i -E "s|APP_URL: \"http://[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+:8080\"|APP_URL: \"http://${NEW_IP}:8080\"|g" "${PTERO_DIR}/docker-compose.yml"
    (cd "${PTERO_DIR}" && docker compose up -d) >/dev/null 2>&1 || true
fi

PANEL_CONTAINER=$(docker ps --format '{{.Names}}' | grep -E 'pterodactyl.*panel' | head -n1)
if [ -n "$PANEL_CONTAINER" ]; then
    docker exec "$PANEL_CONTAINER" php artisan tinker --execute="\Pterodactyl\Models\Node::where('id', 1)->update(['fqdn' => '${NEW_IP}']);" >/dev/null 2>&1 || true
fi

# 5. Perbarui trusted_domains & overwrite.cli.url Nextcloud
NC_CONTAINER=$(docker ps --format '{{.Names}}' | grep -E 'nextcloud.*(app|web|nextcloud)' | grep -vE 'db|redis|cron' | head -n1)
if [ -n "$NC_CONTAINER" ]; then
    docker exec -u www-data "$NC_CONTAINER" php occ config:system:set trusted_domains 1 --value="${NEW_IP}:8081" >/dev/null 2>&1 || true
    docker exec -u www-data "$NC_CONTAINER" php occ config:system:set overwrite.cli.url --value="http://${NEW_IP}:8081" >/dev/null 2>&1 || true
fi

# 6. Kirim notifikasi IP baru ke Discord Webhook
ENV_FILE="/home/evankece325/homelab/status-page/.env"
if [ -f "$ENV_FILE" ]; then
    WEBHOOK_URL=$(grep -E '^DISCORD_WEBHOOK_URL=' "$ENV_FILE" | cut -d'=' -f2- | tr -d '"' | tr -d "'")
    if [ -n "$WEBHOOK_URL" ]; then
        JSON_PAYLOAD=$(cat <<EOF
{
  "embeds": [
    {
      "title": "🌐 IP Wi-Fi Server Tersinkronisasi",
      "description": "Seluruh layanan homelab otomatis disesuaikan ke alamat jaringan terbaru.",
      "color": 3899894,
      "fields": [
        {"name": "IP Wi-Fi Aktif", "value": "\`${NEW_IP}\`", "inline": true},
        {"name": "Minecraft Java", "value": "\`${NEW_IP}:25565\`", "inline": true},
        {"name": "Dashboard Monitor", "value": "http://${NEW_IP}:8090", "inline": false},
        {"name": "Pterodactyl Panel", "value": "http://${NEW_IP}:8080", "inline": true},
        {"name": "Nextcloud", "value": "http://${NEW_IP}:8081", "inline": true}
      ]
    }
  ]
}
EOF
)
        curl -s -H "Content-Type: application/json" -X POST -d "$JSON_PAYLOAD" "$WEBHOOK_URL" >/dev/null || true
    fi
fi
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu beri izin eksekusi:

Bash
sudo chmod +x /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Jalankan ls -l /usr/local/bin/homelab-sync-ip.sh dan pastikan izin berkas menampilkan -rwxr-xr-x.

2. Pasang Pemicu Otomatis saat Wi-Fi Tersambung & saat Booting
Agar skrip berjalan seketika setiap kali Wi-Fi berganti IP (baik melalui NetworkManager maupun systemd-networkd), daftarkan kait (hook) pada sistem:

Daftarkan ke NetworkManager Dispatcher (jika aktif):

Bash
if [ -d /etc/NetworkManager/dispatcher.d ]; then
  sudo tee /etc/NetworkManager/dispatcher.d/99-homelab-sync-ip > /dev/null <<'EOF'
#!/usr/bin/env bash
if [ "$2" = "up" ] || [ "$2" = "dhcp4-change" ]; then
    /usr/local/bin/homelab-sync-ip.sh &
fi
EOF
  sudo chmod +x /etc/NetworkManager/dispatcher.d/99-homelab-sync-ip
fi
Daftarkan ke networkd-dispatcher (jika aktif):

Bash
if [ -d /etc/networkd-dispatcher/routable.d ]; then
  sudo ln -sf /usr/local/bin/homelab-sync-ip.sh /etc/networkd-dispatcher/routable.d/99-homelab-sync-ip
fi
Buat layanan systemd agar ikut berjalan setiap kali laptop dinyalakan:

Bash
sudo tee /etc/systemd/system/homelab-sync-ip.service > /dev/null <<'EOF'
[Unit]
Description=Auto-Sync IP Wi-Fi Homelab Services
After=network-online.target docker.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-sync-ip.sh

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable homelab-sync-ip.service
Verifikasi: Terminal menampilkan Created symlink /etc/systemd/system/multi-user.target.wants/homelab-sync-ip.service.

3. Uji Paksa Skrip Sinkronisasi
Jalankan skrip secara manual dengan parameter --force untuk memastikan seluruh layanan dan notifikasi Discord bekerja tanpa galat:

Bash
sudo /usr/local/bin/homelab-sync-ip.sh --force
cat /var/tmp/homelab_last_ip
Verifikasi: Terminal mencetak IP aktif laptop saat ini, layanan wings tetap active (running), dan channel Discord menerima pesan embed berisi IP baru beserta tautan Panel, Nextcloud, dan Dashboard Monitor.

Setelah pengujian Modul 1 berhasil, kita bisa langsung lanjut ke Modul 2: Live Console Logs & Auto-Healing (menambahkan tampilan log konsol Minecraft secara langsung di web maupun perintah !logs dan !docker di Discord). Kabari jika langkah di atas sudah berjalan lancar!

Mari kita lanjutkan

Modul 2: Live Console Logs & Auto-Healing menambahkan pembacaan log konsol server langsung dari Docker Engine Unix Socket, pemulihan otomatis (auto-healing) saat container infrastruktur berhenti mendadak, serta perintah !logs dan !docker di Discord.

1. Ubah Izin docker.sock Menjadi Read-Write di docker-compose.yml
Agar layanan status-monitor dapat me-restart container yang berhenti secara otomatis maupun melalui perintah !docker, hapus akhiran :ro pada baris /var/run/docker.sock.

Buka docker-compose.yml di direktori status-page:

Bash
cd ~/homelab/status-page
nano docker-compose.yml
Pastikan bagian volumes: tertulis seperti berikut:

YAML
Simpan berkas (Ctrl + O, Enter, Ctrl + X).

2. Perbarui main.py (Endpoint /api/logs, Auto-Healing & Bot Discord)
Buka main.py dengan nano:

Bash
nano main.py
Ganti seluruh isinya dengan kode berikut:

Python
import os
import re
import glob
import time
import asyncio
from collections import deque
from contextlib import asynccontextmanager

import httpx
import psutil
import discord
from discord.ext import commands
from fastapi import FastAPI, Query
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

ANSI_ESCAPE = re.compile(r"\x1B(?:[@-Z\\-_]|\[[0-?]*[ -/]*[@-~])")
CORE_KEYWORDS = ("pterodactyl", "nextcloud", "nginx", "npm", "mariadb", "mysql", "redis")

cache_data = {"timestamp": 0, "payload": {}}
history_buffer = deque(maxlen=60)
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

# Menyimpan status Auto-Healing & daftar container yang dimatikan manual oleh pemilik
heal_cooldowns: dict[str, float] = {}
manually_stopped: set[str] = set()


def get_host_wifi_ip() -> str:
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
    bat_dirs = sorted(glob.glob("/host/sys/class/power_supply/BAT*"))
    if bat_dirs:
        bdir = bat_dirs[0]
        try:
            with open(os.path.join(bdir, "capacity"), "r") as f:
                percent = int(f.read().strip())
            with open(os.path.join(bdir, "status"), "r") as f:
                status = f.read().strip()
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


def decode_docker_logs(raw: bytes) -> list[str]:
    """Membersihkan header frame Docker (non-TTY) dan kode warna ANSI."""
    if not raw:
        return []
    n = len(raw)
    is_multiplexed = n >= 8 and raw[0] in (1, 2) and raw[1:4] == b"\x00\x00\x00"
    if is_multiplexed:
        idx = 0
        chunks = []
        while idx + 8 <= n:
            frame_len = int.from_bytes(raw[idx + 4 : idx + 8], "big")
            idx += 8
            if idx + frame_len > n:
                chunks.append(raw[idx:])
                break
            chunks.append(raw[idx : idx + frame_len])
            idx += frame_len
        text = b"".join(chunks).decode("utf-8", errors="replace")
    else:
        text = raw.decode("utf-8", errors="replace")

    clean_text = ANSI_ESCAPE.sub("", text)
    return [line for line in clean_text.splitlines() if line.strip()]


async def fetch_docker_containers() -> list:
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
                        "id": c.get("Id", "")[:12],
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


async def docker_container_action(container_name: str, action: str) -> tuple[bool, str]:
    if action not in ("start", "stop", "restart"):
        return False, "Aksi tidak valid."
    if not os.path.exists("/var/run/docker.sock"):
        return False, "Docker socket tidak tersedia."
    try:
        transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
        async with httpx.AsyncClient(transport=transport, timeout=15.0) as client:
            res = await client.post(f"http://docker/containers/{container_name}/{action}")
            if res.status_code in (204, 304):
                if action == "stop":
                    manually_stopped.add(container_name)
                else:
                    manually_stopped.discard(container_name)
                return True, f"Container `{container_name}` berhasil di-{action}."
            return False, f"Gagal (HTTP {res.status_code}): {res.text[:120]}"
    except Exception as e:
        return False, f"Kesalahan koneksi Docker: {e}"


async def get_container_logs(target: str = "minecraft", tail: int = 35) -> dict:
    tail = max(5, min(tail, 100))
    containers = await fetch_docker_containers()
    resolved_name = target

    if target == "minecraft":
        # Cocokkan UUID server dari data cache Pterodactyl dengan nama container Docker
        cached_srvs = cache_data.get("payload", {}).get("servers", [])
        mc_uuid = cached_srvs[0].get("uuid", "") if cached_srvs else ""
        match = None
        if mc_uuid:
            match = next((c["name"] for c in containers if mc_uuid in c["name"]), None)
        if not match:
            # Fallback: cari container UUID 36 karakter milik Pterodactyl Wings
            uuid_pat = re.compile(r"^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$")
            match = next((c["name"] for c in containers if uuid_pat.match(c["name"])), None)
        if not match:
            return {"target": target, "container": None, "lines": ["Container server Minecraft belum ditemukan."]}
        resolved_name = match

    if not os.path.exists("/var/run/docker.sock"):
        return {"target": target, "container": resolved_name, "lines": ["Docker socket tidak tersedia."]}

    try:
        transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
        async with httpx.AsyncClient(transport=transport, timeout=5.0) as client:
            res = await client.get(
                f"http://docker/containers/{resolved_name}/logs",
                params={"stdout": "true", "stderr": "true", "tail": str(tail)},
            )
            if res.status_code == 200:
                lines = decode_docker_logs(res.content)
                return {"target": target, "container": resolved_name, "lines": lines or ["(Belum ada output log)"]}
            return {"target": target, "container": resolved_name, "lines": [f"Gagal membaca log (HTTP {res.status_code})."]}
    except Exception as e:
        return {"target": target, "container": resolved_name, "lines": [f"Error membaca log: {e}"]}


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


async def auto_heal_containers(containers: list):
    """Memulihkan otomatis container infrastruktur inti yang berhenti mendadak."""
    now = time.time()
    for c in containers:
        cname = c["name"]
        if c["online"] or cname in manually_stopped or cname == "status-monitor":
            continue
        # Hanya pulihkan container infrastruktur inti (bukan server game yang sengaja dimatikan)
        is_core = any(k in cname.lower() for k in CORE_KEYWORDS)
        if not is_core:
            continue

        last_attempt = heal_cooldowns.get(cname, 0.0)
        if now - last_attempt < 300:  # Cooldown 5 menit per container
            continue

        heal_cooldowns[cname] = now
        ok, msg = await docker_container_action(cname, "restart")
        if ok:
            await send_discord_webhook(
                "🩺 Auto-Healing Berhasil",
                f"Container inti **{cname}** terdeteksi mati dan berhasil dinyalakan ulang otomatis.",
                color=0x10B981,
            )
        else:
            await send_discord_webhook(
                "🚨 Auto-Healing Gagal",
                f"Gagal memulihkan container **{cname}**: {msg}",
                color=0xEF4444,
            )


async def evaluate_alerts(data: dict):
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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 10 dari 151
FILE-INI          : part_010_dari_151.md
KATA-GLOBAL       : #36,118 s.d. #40,151 dari 650,101 kata
SHA256-ISI        : b1fee69dbfb6
ID-KELUAR         : [BATAS-010]  --> cocokkan dengan ID-MASUK di awal part_011_dari_151.md
BERLANJUT-KE      : part_011_dari_151.md (dimulai di kata global #40,152)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... belum terhubung ke charger!", color=0xEF4444, ) elif bat["percent"] > 25 or bat["plugged"]: alert_state["low_battery_sent"] = False"
AWAL-BAGIAN-BARU  : "if temp is not None: if temp >= 85.0 and not alert_state["high_temp_sent"]: alert_state["high_temp_sent"] = True ..."
=============================================================== -->
