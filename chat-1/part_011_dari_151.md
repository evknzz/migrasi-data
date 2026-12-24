<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 11 dari 151
FILE-INI          : part_011_dari_151.md
KATA-GLOBAL       : #40,152 s.d. #44,154 dari 650,101 kata (4,003 kata)
SHA256-ISI        : db3541580977
ID-MASUK          : [BATAS-010]  <-- cocokkan dengan ID-KELUAR di akhir part_010_dari_151.md
TERSAMBUNG-DARI   : part_010_dari_151.md (berakhir di kata global #40,151)
AKHIR-BAGIAN-LALU : "... belum terhubung ke charger!", color=0xEF4444, ) elif bat["percent"] > 25 or bat["plugged"]: alert_state["low_battery_sent"] = False"
AWAL-BAGIAN-INI   : "if temp is not None: if temp >= 85.0 and not alert_state["high_temp_sent"]: alert_state["high_temp_sent"] = True ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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

    for name, is_up in nodes.items():
        prev = alert_state["nodes"].get(name)
        if prev is True and not is_up:
            await send_discord_webhook("🔴 Node Wings Offline", f"Node **{name}** tidak merespons.", 0xEF4444)
        elif prev is False and is_up:
            await send_discord_webhook("🟢 Node Wings Kembali Online", f"Node **{name}** telah terhubung kembali.", 0x10B981)
    alert_state["nodes"] = nodes

    if alert_state["mc_online"] is True and not mc_online:
        await send_discord_webhook("⛏️ Server Minecraft Offline", "Server Minecraft tidak dapat dijangkau.", 0xEF4444)
    elif alert_state["mc_online"] is False and mc_online:
        await send_discord_webhook("⛏️ Server Minecraft Online", f"Server aktif di `{data['host']['ip']}:{MC_PORT}`.", 0x10B981)
    alert_state["mc_online"] = mc_online

    for cname, is_up in containers.items():
        prev = alert_state["containers"].get(cname)
        if prev is True and not is_up and cname not in manually_stopped:
            await send_discord_webhook("🐳 Container Docker Berhenti", f"Container **{cname}** berstatus `exited`. Memeriksa auto-healing...", 0xF59E0B)
    alert_state["containers"] = containers


async def collect_all_data() -> dict:
    global last_history_ts
    app_headers = {"Authorization": f"Bearer {APP_KEY}", "Accept": "application/json"}
    client_headers = {"Authorization": f"Bearer {CLIENT_KEY}", "Accept": "application/json"}
    nodes_list = []
    servers_list = []

    async with httpx.AsyncClient(timeout=5.0) as client:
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
                        "uuid": attr.get("uuid", ""),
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
    await auto_heal_containers(containers)
    return payload


# --- DISCORD BOT KENDALI & LIVE LOGS ---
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
    embed.add_field(name="!logs [baris] [container]", value="Tampilkan log konsol terakhir (default: 20 baris Minecraft)", inline=False)
    embed.add_field(name="!docker <list|start|restart|stop> [nama]", value="Kelola container Docker homelab", inline=False)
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


@bot.command(name="logs")
async def cmd_logs(ctx, lines: int = 20, target: str = "minecraft"):
    result = await get_container_logs(target=target, tail=lines)
    text_block = "\n".join(result["lines"])
    if len(text_block) > 1850:
        text_block = "...\n" + text_block[-1840:]
    header = f"📜 **Log Terakhir (`{result['container'] or target}`)**"
    await ctx.send(f"{header}\n```log\n{text_block}\n```")


@bot.command(name="docker")
async def cmd_docker(ctx, action: str = "list", container_name: str = ""):
    action = action.lower().strip()
    if action == "list":
        containers = await fetch_docker_containers()
        if not containers:
            await ctx.send("⚠️ Tidak ada container Docker yang terdeteksi.")
            return
        lines = [f"{'🟢' if c['online'] else '🔴'} `{c['name']}` — {c['status']}" for c in containers]
        embed = discord.Embed(title="🐳 Daftar Container Docker", description="\n".join(lines), color=0x3B82F6)
        await ctx.send(embed=embed)
        return

    if not is_authorized(ctx):
        await ctx.send("⛔ Akses ditolak. Perintah ini hanya untuk pemilik server.")
        return
    if not container_name:
        await ctx.send("Sebutkan nama container. Contoh: `!docker restart nextcloud-app-1`")
        return

    ok, msg = await docker_container_action(container_name.strip(), action)
    await ctx.send(f"{'✅' if ok else '❌'} {msg}")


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


@app.get("/api/logs")
async def api_logs(target: str = Query("minecraft"), lines: int = Query(35, ge=5, le=100)):
    return await get_container_logs(target=target, tail=lines)


@app.get("/")
async def index():
    return FileResponse("static/index.html")
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

3. Tambahkan Panel Live Server Console di static/index.html
Buka static/index.html dengan nano:

Bash
nano static/index.html
Ganti seluruh isinya dengan kode berikut (menambahkan pemirsa Live Server Console di bawah bagian Minecraft dengan pemilih sumber log dan tombol jeda/muat ulang):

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
        <p class="text-sm text-slate-400 mt-1">Telemetri perangkat keras laptop, Docker stack, dan live console server</p>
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

    <!-- Tautan Cepat Dinamis -->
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

    <!-- Live Console Logs -->
    <section class="bg-slate-900/90 border border-slate-800 rounded-xl p-5 mb-8">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-3">
        <div>
          <h2 class="text-base font-semibold text-white">Live Console Logs</h2>
          <p id="log-container-label" class="text-xs text-slate-400">Sumber: Minecraft Server</p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <select id="log-target-select" onchange="refreshLogs()" class="bg-slate-950 border border-slate-700 text-xs text-slate-200 rounded-lg px-2.5 py-1.5 focus:outline-none">
            <option value="minecraft">Minecraft Server (Otomatis)</option>
          </select>
          <button id="btn-toggle-log" onclick="toggleLogStream()" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-1.5 rounded-lg border border-slate-700 transition">
            Jeda Auto-Refresh
          </button>
          <button onclick="refreshLogs()" class="text-xs bg-sky-500/15 hover:bg-sky-500/25 text-sky-300 px-3 py-1.5 rounded-lg border border-sky-500/30 transition">
            Muat Ulang
          </button>
        </div>
      </div>
      <pre id="live-log-box" class="bg-slate-950 border border-slate-800 rounded-lg p-3.5 text-xs font-mono text-slate-300 h-64 overflow-y-auto whitespace-pre-wrap leading-relaxed">Memuat log konsol...</pre>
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
      <h2 class="text-base font-semibold text-white mb-3">Status Container Docker Homelab (Auto-Healing Aktif)</h2>
      <div id="containers-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>
    </section>
  </div>

  <script>
    let currentHostIp = "127.0.0.1";
    let logAutoRefresh = true;
    let containerOptionsLoaded = false;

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

    function toggleLogStream() {
      logAutoRefresh = !logAutoRefresh;
      const btn = document.getElementById("btn-toggle-log");
      btn.textContent = logAutoRefresh ? "Jeda Auto-Refresh" : "Lanjutkan Auto-Refresh";
    }

    async function refreshLogs() {
      const select = document.getElementById("log-target-select");
      const target = select.value || "minecraft";
      const box = document.getElementById("live-log-box");
      const wasAtBottom = box.scrollHeight - box.scrollTop <= box.clientHeight + 40;

      try {
        const res = await fetch(`/api/logs?target=${encodeURIComponent(target)}&lines=40`);
        const data = await res.json();
        document.getElementById("log-container-label").textContent =
          `Container: ${data.container || target}`;
        box.textContent = (data.lines || []).join("\n");
        if (wasAtBottom) {
          box.scrollTop = box.scrollHeight;
        }
      } catch (e) {
        box.textContent = "Gagal mengambil data log dari server.";
      }
    }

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

        document.getElementById("host-cpu").textContent = `${h.cpu_percent}%`;
        document.getElementById("host-temp").textContent = h.cpu_temp !== null ? `Suhu CPU: ${h.cpu_temp} °C` : "Suhu CPU: N/A";
        document.getElementById("host-ram").textContent = `${h.ram_used_gb} / ${h.ram_total_gb} GB`;
        document.getElementById("host-ram-pct").textContent = `Terpakai: ${h.ram_percent}%`;
        document.getElementById("host-disk").textContent = `${h.disk_used_gb} / ${h.disk_total_gb} GB`;

        const batEl = document.getElementById("host-bat");
        batEl.textContent = `${h.battery.percent}%`;
        batEl.className = `text-2xl font-bold mt-2 ${h.battery.plugged ? "text-emerald-400" : (h.battery.percent <= 20 ? "text-rose-400" : "text-amber-400")}`;
        document.getElementById("host-bat-status").textContent = `Status: ${h.battery.status}`;

        if (data.history && data.history.length > 0) {
          historyChart.data.labels = data.history.map(item => item.time);
          historyChart.data.datasets[0].data = data.history.map(item => item.cpu);
          historyChart.data.datasets[1].data = data.history.map(item => item.ram);
          historyChart.update();
        }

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

        document.getElementById("containers-container").innerHTML = data.containers.map(c => `
          <div class="bg-slate-900 border border-slate-800 rounded-xl p-3.5 flex items-center justify-between">
            <div class="truncate pr-2">
              <p class="text-sm font-semibold text-white truncate">${c.name}</p>
              <p class="text-xs text-slate-400 truncate mt-0.5">${c.status}</p>
            </div>
            <span class="w-2.5 h-2.5 rounded-full shrink-0 ${c.online ? 'bg-emerald-400' : 'bg-rose-400'}"></span>
          </div>
        `).join("") || '<p class="text-sm text-slate-500">Tidak ada container terdeteksi.</p>';

        if (!containerOptionsLoaded && data.containers.length > 0) {
          const sel = document.getElementById("log-target-select");
          data.containers.forEach(c => {
            const opt = document.createElement("option");
            opt.value = c.name;
            opt.textContent = `Container: ${c.name}`;
            sel.appendChild(opt);
          });
          containerOptionsLoaded = true;
        }
      } catch (err) {
        document.getElementById("last-updated").textContent = "Koneksi API terputus";
      }
    }

    refreshStatus();
    refreshLogs();
    setInterval(refreshStatus, 5000);
    setInterval(() => {
      if (logAutoRefresh) refreshLogs();
    }, 3000);
  </script>
</body>
</html>
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

4. Terapkan Pembaruan dan Uji Modul 2
Muat ulang container status-monitor:

Bash
cd ~/homelab/status-page
docker compose up -d --build
Verifikasi: Container status-monitor kembali berstatus Up tanpa galat build.

Uji Live Console & Perintah Discord Baru:

Muat ulang halaman dashboard di port 8090 untuk memastikan kotak Live Console Logs menampilkan baris output server secara langsung.

Buka Discord dan coba perintah !logs 25 (melihat 25 baris log terakhir server Minecraft) serta !docker list (melihat status seluruh container Docker).

Jika Modul 2 sudah berjalan mulus, kabari kapan siap lanjut ke Modul 3: Backup Otomatis Dunia Minecraft ke Nextcloud!

sudah jalan semua fiturnya, kita lanjut ke selanjutnya

Modul 3: Backup Otomatis Dunia Minecraft ke Nextcloud mengarsipkan folder world, nether, the end, dan konfigurasi server secara aman (menghentikan sementara penyimpanan chunk saat proses kompresi berlangsung agar file tidak korup), menyimpannya ke direktori file Nextcloud dengan retensi 3 backup terakhir, memindai indeks Nextcloud otomatis, serta menyediakan perintah !backup dan !backups di Discord.

1. Periksa Direktori Data Nextcloud dan Volume Pterodactyl
Jalankan perintah berikut di terminal server untuk memastikan nama folder pengguna Nextcloud dan direktori volume server Minecraft terdeteksi:

Bash
ls -la ~/homelab/nextcloud/html/data/
sudo ls -la /var/lib/pterodactyl/volumes/
Verifikasi: Pada folder data/ Nextcloud terlihat folder nama akun Nextcloud milikmu (selain appdata_* dan files_external), dan pada /var/lib/pterodactyl/volumes/ terlihat satu folder UUID milik server Minecraft.

2. Buat Skrip Backup Terjadwal (/usr/local/bin/homelab-mc-backup.sh)
Buat berkas skrip backup menggunakan nano:

Bash
sudo nano /usr/local/bin/homelab-mc-backup.sh
Tempel kode berikut:

Bash
#!/usr/bin/env bash
set -e

ENV_FILE="/home/evankece325/homelab/status-page/.env"
VOLUMES_DIR="/var/lib/pterodactyl/volumes"
NC_DATA_DIR="/home/evankece325/homelab/nextcloud/html/data"
KEEP_COUNT=3

CLIENT_KEY=""
WEBHOOK_URL=""
if [ -f "$ENV_FILE" ]; then
    CLIENT_KEY=$(grep -E '^CLIENT_API_KEY=' "$ENV_FILE" | cut -d'=' -f2- | tr -d '"' | tr -d "'")
    WEBHOOK_URL=$(grep -E '^DISCORD_WEBHOOK_URL=' "$ENV_FILE" | cut -d'=' -f2- | tr -d '"' | tr -d "'")
fi

# 1. Temukan folder volume server Minecraft
SERVER_DIR=""
for d in "$VOLUMES_DIR"/*; do
    if [ -d "$d/world" ] || [ -f "$d/server.properties" ]; then
        SERVER_DIR="$d"
        break
    fi
done

if [ -z "$SERVER_DIR" ]; then
    echo "Direktori volume Minecraft tidak ditemukan."
    exit 1
fi

# 2. Temukan folder pengguna Nextcloud aktif
NC_USER=""
for u in "$NC_DATA_DIR"/*; do
    base=$(basename "$u")
    if [ -d "$u/files" ] && [[ "$base" != appdata_* ]] && [[ "$base" != "files_external" ]] && [[ "$base" != "__groupfolders" ]]; then
        NC_USER="$base"
        break
    fi
done

if [ -z "$NC_USER" ]; then
    echo "Folder pengguna Nextcloud tidak ditemukan."
    exit 1
fi

BACKUP_DIR="${NC_DATA_DIR}/${NC_USER}/files/Minecraft-Backups"
mkdir -p "$BACKUP_DIR"

# 3. Ambil ID pendek server dari Pterodactyl Client API untuk perintah save-off/save-on
SERVER_ID=""
if [ -n "$CLIENT_KEY" ]; then
    SERVER_ID=$(curl -s -H "Authorization: Bearer ${CLIENT_KEY}" -H "Accept: application/json" \
        "http://127.0.0.1:8080/api/client" | grep -oE '"identifier":"[^"]+"' | head -n1 | cut -d'"' -f4 || true)
fi

send_mc_cmd() {
    if [ -n "$CLIENT_KEY" ] && [ -n "$SERVER_ID" ]; then
        curl -s -o /dev/null -X POST \
            -H "Authorization: Bearer ${CLIENT_KEY}" \
            -H "Accept: application/json" \
            -H "Content-Type: application/json" \
            -d "{\"command\":\"$1\"}" \
            "http://127.0.0.1:8080/api/client/servers/${SERVER_ID}/command" || true
    fi
}

# Pastikan auto-save selalu menyala kembali setelah skrip selesai/gagal
cleanup() {
    send_mc_cmd "save-on"
}
trap cleanup EXIT

send_mc_cmd "save-off"
send_mc_cmd "save-all flush"
sleep 3

# 4. Arsipkan dunia dan konfigurasi penting
TIMESTAMP=$(date +"%Y%m%d-%H%M%S")
ARCHIVE_NAME="mc-backup-${TIMESTAMP}.tar.gz"
ARCHIVE_PATH="${BACKUP_DIR}/${ARCHIVE_NAME}"

cd "$SERVER_DIR"
TARGETS=()
for item in world world_nether world_the_end plugins server.properties whitelist.json ops.json; do
    [ -e "$item" ] && TARGETS+=("$item")
done

START_TS=$(date +%s)
tar -czf "$ARCHIVE_PATH" "${TARGETS[@]}"
END_TS=$(date +%s)
DURATION=$((END_TS - START_TS))

# 5. Sesuaikan hak akses www-data (UID 33) dan hapus backup lama (sisakan 3 terbaru)
chown -R 33:33 "$BACKUP_DIR"
cd "$BACKUP_DIR"
ls -1t mc-backup-*.tar.gz 2>/dev/null | tail -n +$((KEEP_COUNT + 1)) | xargs -r rm -f

# 6. Pindai ulang folder Nextcloud agar file langsung muncul di web/HP
NC_CONTAINER=$(docker ps --format '{{.Names}}' | grep -E 'nextcloud.*(app|web|nextcloud)' | grep -vE 'db|redis|cron' | head -n1)
if [ -n "$NC_CONTAINER" ]; then
    docker exec -u www-data "$NC_CONTAINER" php occ files:scan --path="/${NC_USER}/files/Minecraft-Backups" >/dev/null 2>&1 || true
fi

# 7. Kirim laporan hasil backup ke Discord Webhook
FILE_SIZE=$(du -h "$ARCHIVE_PATH" | awk '{print $1}')
DISK_FREE=$(df -h / | awk 'NR==2 {print $4}')

if [ -n "$WEBHOOK_URL" ]; then
    JSON_PAYLOAD=$(cat <<EOF
{
  "embeds": [
    {
      "title": "💾 Backup Dunia Minecraft Selesai",
      "description": "Arsip dunia berhasil disimpan ke Nextcloud (\`/Minecraft-Backups\`).",
      "color": 1096065,
      "fields": [
        {"name": "Nama File", "value": "\`${ARCHIVE_NAME}\`", "inline": false},
        {"name": "Ukuran Arsip", "value": "**${FILE_SIZE}**", "inline": true},
        {"name": "Durasi", "value": "${DURATION} detik", "inline": true},
        {"name": "Sisa Ruang Disk", "value": "${DISK_FREE}", "inline": true}
      ]
    }
  ]
}
EOF
)
    curl -s -H "Content-Type: application/json" -X POST -d "$JSON_PAYLOAD" "$WEBHOOK_URL" >/dev/null || true
fi
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu beri izin eksekusi:

Bash
sudo chmod +x /usr/local/bin/homelab-mc-backup.sh
Aktifkan Jadwal Backup Otomatis Harian (Pukul 03:00 WIB) Memakai systemd Timer:

Bash
sudo tee /etc/systemd/system/homelab-mc-backup.service > /dev/null <<'EOF'
[Unit]
Description=Backup Dunia Minecraft ke Nextcloud
After=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-mc-backup.sh
EOF

sudo tee /etc/systemd/system/homelab-mc-backup.timer > /dev/null <<'EOF'
[Unit]
Description=Jadwal Harian Backup Dunia Minecraft (03:00 WIB)

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-mc-backup.timer
sudo systemctl list-timers homelab-mc-backup.timer --no-pager
(Pengaturan Persistent=true memastikan jika laptop sedang mati pada pukul 03:00, backup yang terlewat otomatis dijalankan sesaat setelah laptop dinyalakan).
Verifikasi: Terminal menampilkan jadwal homelab-mc-backup.timer berstatus aktif beserta waktu eksekusi berikutnya.

3. Tambahkan Perintah !backup & !backups ke status-monitor
Agar kamu juga bisa memicu backup secara manual dan mengecek daftar file backup langsung dari Discord:

Tambahkan mount volume Minecraft dan Nextcloud ke docker-compose.yml:

Bash
cd ~/homelab/status-page
nano docker-compose.yml
Perbarui bagian volumes: menjadi seperti berikut:

YAML
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

Tambahkan fungsi backup & perintah Discord ke main.py:
Buka main.py dengan nano:

Bash
nano main.py
Tambahkan import tarfile di bagian paling atas bersama baris import os, import re, dst.

Tambahkan fungsi pembuat backup dan pemindai Nextcloud sebelum baris # --- DISCORD BOT KENDALI & LIVE LOGS ---:

Python
def get_nextcloud_backup_dir() -> tuple[str | None, str | None]:
    nc_root = "/nextcloud-data"
    if not os.path.exists(nc_root):
        return None, None
    for entry in sorted(os.listdir(nc_root)):
        full = os.path.join(nc_root, entry)
        if (
            os.path.isdir(os.path.join(full, "files"))
            and not entry.startswith("appdata_")
            and entry not in ("files_external", "__groupfolders")
        ):
            bdir = os.path.join(full, "files", "Minecraft-Backups")
            os.makedirs(bdir, exist_ok=True)
            os.chown(bdir, 33, 33)
            return entry, bdir
    return None, None


def create_tar_archive(src_dir: str, dest_path: str, backup_dir: str):
    targets = ["world", "world_nether", "world_the_end", "plugins", "server.properties", "whitelist.json", "ops.json"]
    with tarfile.open(dest_path, "w:gz") as tar:
        for item in targets:
            full_item = os.path.join(src_dir, item)
            if os.path.exists(full_item):
                tar.add(full_item, arcname=item)
    os.chown(dest_path, 33, 33)
    # Sisakan 3 backup terbaru
    archives = sorted(
        [os.path.join(backup_dir, f) for f in os.listdir(backup_dir) if f.startswith("mc-backup-") and f.endswith(".tar.gz")],
        key=os.path.getmtime,
        reverse=True,
    )
    for old_file in archives[3:]:
        try:
            os.remove(old_file)
        except Exception:
            pass


async def trigger_nextcloud_scan(nc_user: str):
    containers = await fetch_docker_containers()
    nc_cname = next(
        (c["name"] for c in containers if "nextcloud" in c["name"].lower() and not any(x in c["name"].lower() for x in ("db", "redis", "cron"))),
        None,
    )
    if not nc_cname or not os.path.exists("/var/run/docker.sock"):
        return
    transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
    async with httpx.AsyncClient(transport=transport, timeout=15.0) as client:
        res = await client.post(
            f"http://docker/containers/{nc_cname}/exec",
            json={
                "User": "www-data",
                "Cmd": ["php", "occ", "files:scan", f"--path=/{nc_user}/files/Minecraft-Backups"],
            },
        )
        if res.status_code == 201:
            exec_id = res.json().get("Id")
            await client.post(f"http://docker/exec/{exec_id}/start", json={"Detach": True})
Tambahkan dua perintah bot berikut tepat di bawah @bot.command(name="cmd") (dan tambahkan keterangannya di @bot.command(name="help")):

Python
@bot.command(name="backups")
async def cmd_list_backups(ctx):
    _, bdir = get_nextcloud_backup_dir()
    if not bdir or not os.path.exists(bdir):
        await ctx.send("⚠️ Direktori backup Nextcloud belum ditemukan.")
        return
    files = sorted(
        [f for f in os.listdir(bdir) if f.endswith(".tar.gz")],
        key=lambda x: os.path.getmtime(os.path.join(bdir, x)),
        reverse=True,
    )
    if not files:
        await ctx.send("📂 Belum ada file backup di Nextcloud (`/Minecraft-Backups`).")
        return
    lines = []
    for fname in files:
        fpath = os.path.join(bdir, fname)
        size_mb = os.path.getsize(fpath) / (1024 * 1024)
        mtime = time.strftime("%d %b %Y %H:%M", time.localtime(os.path.getmtime(fpath)))
        lines.append(f"• `{fname}` — **{size_mb:.1f} MB** ({mtime})")
    embed = discord.Embed(title="💾 Daftar Backup Dunia di Nextcloud", description="\n".join(lines), color=0x10B981)
    await ctx.send(embed=embed)


@bot.command(name="backup")
async def cmd_run_backup(ctx):
    if not is_authorized(ctx):
        await ctx.send("⛔ Akses ditolak. Perintah ini hanya untuk pemilik server.")
        return

    vol_root = "/var/lib/pterodactyl/volumes"
    src_dir = None
    if os.path.exists(vol_root):
        for d in os.listdir(vol_root):
            cand = os.path.join(vol_root, d)
            if os.path.isdir(os.path.join(cand, "world")) or os.path.isfile(os.path.join(cand, "server.properties")):
                src_dir = cand
                break

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 11 dari 151
FILE-INI          : part_011_dari_151.md
KATA-GLOBAL       : #40,152 s.d. #44,154 dari 650,101 kata
SHA256-ISI        : db3541580977
ID-KELUAR         : [BATAS-011]  --> cocokkan dengan ID-MASUK di awal part_012_dari_151.md
BERLANJUT-KE      : part_012_dari_151.md (dimulai di kata global #44,155)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... os.listdir(vol_root): cand = os.path.join(vol_root, d) if os.path.isdir(os.path.join(cand, "world")) or os.path.isfile(os.path.join(cand, "server.properties")): src_dir = cand break"
AWAL-BAGIAN-BARU  : "nc_user, bdir = get_nextcloud_backup_dir() if not src_dir or not bdir or not nc_user: await ctx.send("❌ ..."
=============================================================== -->
