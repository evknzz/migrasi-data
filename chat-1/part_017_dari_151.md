<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 17 dari 151
FILE-INI          : part_017_dari_151.md
KATA-GLOBAL       : #64,256 s.d. #68,279 dari 650,101 kata (4,024 kata)
SHA256-ISI        : 610916a16784
ID-MASUK          : [BATAS-016]  <-- cocokkan dengan ID-KELUAR di akhir part_016_dari_151.md
TERSAMBUNG-DARI   : part_016_dari_151.md (berakhir di kata global #64,255)
AKHIR-BAGIAN-LALU : "... False, f"Gagal (HTTP {res.status_code}): {res.text[:120]}" except Exception as e: return False, f"Kesalahan koneksi Docker: {e}""
AWAL-BAGIAN-INI   : "async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6): if not DISCORD_WEBHOOK_URL: return payload ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->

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
    now = time.time()
    for c in containers:
        cname = c["name"]
        if c["online"] or cname in manually_stopped or cname == "status-monitor":
            continue
        is_core = any(k in cname.lower() for k in CORE_KEYWORDS)
        if not is_core:
            continue

        last_attempt = heal_cooldowns.get(cname, 0.0)
        if now - last_attempt < 300:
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
                now_net = time.time()
                for srv in res_servers.json().get("data", []):
                    attr = srv["attributes"]
                    ident = attr["identifier"]
                    uuid = attr.get("uuid", "")
                    limits = attr["limits"]
                    name = attr["name"]
                    is_proxy = any(k in name.lower() for k in ("proxy", "velocity", "bungee"))
                    role = "proxy" if is_proxy else "survival"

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

                    rx_bytes = resources.get("network_rx_bytes", 0)
                    tx_bytes = resources.get("network_tx_bytes", 0)
                    if ident in prev_net_stats:
                        p_ts, p_rx, p_tx = prev_net_stats[ident]
                        dt = max(0.5, now_net - p_ts)
                        rx_kbps = max(0.0, round((rx_bytes - p_rx) / 1024.0 / dt, 1))
                        tx_kbps = max(0.0, round((tx_bytes - p_tx) / 1024.0 / dt, 1))
                    else:
                        rx_kbps, tx_kbps = 0.0, 0.0
                    prev_net_stats[ident] = (now_net, rx_bytes, tx_bytes)

                    tps_data = await fetch_server_tps_rcon(uuid, state == "running") if role == "survival" else {"tps": None, "tps_5m": None, "mspt": None}

                    servers_list.append({
                        "id": ident,
                        "uuid": uuid,
                        "name": name,
                        "role": role,
                        "state": state,
                        "tps": tps_data["tps"],
                        "tps_5m": tps_data["tps_5m"],
                        "mspt": tps_data["mspt"],
                        "cpu_percent": round(resources.get("cpu_absolute", 0.0), 2),
                        "memory_mb": round(resources.get("memory_bytes", 0) / (1024 * 1024), 1),
                        "memory_limit_mb": limits.get("memory", 0),
                        "disk_mb": round(resources.get("disk_bytes", 0) / (1024 * 1024), 1),
                        "disk_limit_mb": limits.get("disk", 0),
                        "uptime_sec": int(resources.get("uptime", 0) / 1000),
                        "net_rx_mb": round(rx_bytes / (1024 * 1024), 2),
                        "net_tx_mb": round(tx_bytes / (1024 * 1024), 2),
                        "net_rx_kbps": rx_kbps,
                        "net_tx_kbps": tx_kbps,
                    })
        except Exception:
            pass

    servers_list.sort(key=lambda s: 0 if s["role"] == "proxy" else 1)

    host_ip = get_host_wifi_ip()
    mc_info = {
        "online": False,
        "players_online": 0,
        "players_max": 0,
        "latency_ms": 0,
        "version": "-",
        "player_list": [],
    }
    for target_host in dict.fromkeys([MC_HOST, host_ip]):
        try:
            mc_srv = await JavaServer.async_lookup(f"{target_host}:{MC_PORT}", timeout=2.0)
            status = await mc_srv.async_status()
            sample = [p.name for p in (status.players.sample or []) if p.name]
            mc_info = {
                "online": True,
                "players_online": status.players.online,
                "players_max": status.players.max,
                "latency_ms": round(status.latency, 1),
                "version": status.version.name,
                "player_list": sample,
            }
            break
        except Exception:
            continue

    vm = psutil.virtual_memory()
    du = psutil.disk_usage("/")
    cpu_pct = psutil.cpu_percent(interval=None)
    ram_pct = round(vm.percent, 1)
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
    embed.add_field(name="!mc", value="Cek status Proxy, TPS Survival, CPU/RAM/Network, dan pemain online", inline=False)
    embed.add_field(name="!docker <list|start|restart|stop> [nama]", value="Kelola container Docker homelab", inline=False)
    embed.add_field(name="!power <start|restart|stop> [survival|proxy]", value="Kendalikan daya server Minecraft atau Proxy", inline=False)
    embed.add_field(name="!cmd <perintah>", value="Kirim perintah konsol ke server TRPL Survival", inline=False)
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
    players = ", ".join(mc["player_list"]) if mc["player_list"] else "Tidak ada pemain"

    embed = discord.Embed(
        title="⛏️ Status Proxy & Survival Server",
        description=f"Alamat: `{ip}:{MC_PORT}` • Pemain: **{mc['players_online']}/{mc['players_max']}** • Ping: **{mc['latency_ms']} ms**",
        color=0x10B981 if mc["online"] else 0xEF4444,
    )
    for s in data["servers"]:
        tps_line = f"TPS: **{s['tps']}** ({s['mspt']} ms) | " if s["tps"] is not None else ""
        val = (
            f"Status: **{s['state'].upper()}**\n"
            f"{tps_line}CPU: **{s['cpu_percent']}%** | RAM: **{round(s['memory_mb']/1024, 2)} GB**\n"
            f"Net: ↓{s['net_rx_mb']} MB ({s['net_rx_kbps']} KB/s) / ↑{s['net_tx_mb']} MB ({s['net_tx_kbps']} KB/s)"
        )
        embed.add_field(name=f"{'🛡️' if s['role']=='proxy' else '🌲'} {s['name']}", value=val, inline=True)

    embed.add_field(name="Daftar Pemain Online", value=players, inline=False)
    await ctx.send(embed=embed)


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
async def cmd_power(ctx, action: str = "", target: str = "survival"):
    if not is_authorized(ctx):
        await ctx.send("⛔ Akses ditolak. Perintah ini hanya untuk pemilik server.")
        return
    action = action.lower().strip()
    if action not in ("start", "restart", "stop", "kill"):
        await ctx.send("Gunakan format: `!power start`, `!power restart`, atau `!power stop` (opsional: tambah `proxy`)")
        return

    data = cache_data["payload"] or await collect_all_data()
    srv = pick_target_server(data["servers"], target)
    if not srv:
        await ctx.send("⚠️ Tidak ada server terdaftar di Pterodactyl.")
        return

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
    srv = pick_target_server(data["servers"], "survival")
    if not srv:
        await ctx.send("⚠️ Tidak ada server terdaftar di Pterodactyl.")
        return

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
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["GET"],
    allow_headers=["*"],
)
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
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu bangun ulang container:

Bash
cd ~/homelab/status-page && docker compose up -d --build
Verifikasi: Container status-monitor kembali berstatus Up tanpa pesan galat saat build.

Pastikan Tampilan HTML static/index.html dan Portal Gateway Sudah Diperbarui

Pastikan ~/homelab/status-page/static/index.html dan Custom HTML di [http://10.80.0.75:81/settings](http://10.80.0.75:81/settings) memakai kode tampilan dua kolom sejajar (Proxy TRPL dan TRPL Survival tanpa kotak Live Console Logs) dari bagian sebelumnya.

Buka [http://10.80.0.75](http://10.80.0.75) dan [http://10.80.0.75:8090](http://10.80.0.75:8090), atau ketik !mc di Discord.

Verifikasi: Kartu TRPL Survival menampilkan nilai 20.00 TPS beserta rata-rata mspt, CPU, RAM, dan Network berdampingan dengan Proxy TRPL.

saya belum mengubah kode pada http://10.80.0.75:81/settings

Ganti isi Custom HTML pada pengaturan Default Site di Nginx Proxy Manager agar halaman utama portal ([http://10.80.0.75](http://10.80.0.75)) menampilkan kartu Proxy TRPL dan TRPL Survival secara berdampingan lengkap dengan metrik TPS, CPU, RAM, dan Network.

Buka Pengaturan Default Site di Nginx Proxy Manager
Buka [http://10.80.0.75:81/settings](http://10.80.0.75:81/settings) di browser (ganti IP jika sedang berada di jaringan kost), pastikan tab Default Site di sisi kiri aktif, lalu pilih opsi radio Custom HTML hingga kotak editor teks terbuka.
Verifikasi: Kotak teks Custom HTML dan tombol hijau Save di pojok kanan bawah terlihat siap diisi.

Tempel Kode HTML Portal Gateway Terbaru
Hapus seluruh kode lama di dalam kotak Custom HTML, tempel seluruh kode HTML di bawah ini, lalu klik tombol Save:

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
      --bg-card: rgba(15, 23, 42, 0.72);
      --bg-card-hover: rgba(30, 41, 59, 0.85);
      --bg-sub: rgba(7, 11, 20, 0.65);
      --border-glass: rgba(148, 163, 184, 0.16);
      --border-glow: rgba(56, 189, 248, 0.45);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --accent-blue: #38bdf8;
      --accent-emerald: #34d399;
      --accent-amber: #fbbf24;
      --accent-rose: #fb7185;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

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

    .container { width: 100%; max-width: 1060px; }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      padding-bottom: 1.4rem;
      border-bottom: 1px solid var(--border-glass);
      margin-bottom: 1.5rem;
    }

    .brand h1 {
      font-size: 1.65rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      background: linear-gradient(135deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .brand p { font-size: 0.875rem; color: var(--text-muted); margin-top: 0.2rem; }

    .header-controls { display: flex; flex-wrap: wrap; align-items: center; gap: 0.65rem; }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: var(--bg-card);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border-glass);
      padding: 0.45rem 0.85rem;
      border-radius: 999px;
      font-size: 0.8rem;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-emerald);
      box-shadow: 0 0 10px var(--accent-emerald);
      animation: pulse 2s infinite;
    }

    .dot.offline { background: var(--accent-rose); box-shadow: none; animation: none; }

    @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.4; } }

    .mode-btn {
      cursor: pointer;
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: var(--accent-blue);
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
    }

    /* Host Telemetry Strip */
    .telemetry-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 0.85rem;
      margin-bottom: 1.5rem;
    }

    .stat-box {
      background: var(--bg-card);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border-glass);
      border-radius: 14px;
      padding: 0.9rem 1.1rem;
    }

    .stat-label { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--text-muted); }
    .stat-value { font-size: 1.2rem; font-weight: 700; margin-top: 0.2rem; }
    .stat-sub { font-size: 0.75rem; color: var(--text-muted); margin-top: 0.12rem; }

    .section-title {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      margin-bottom: 0.8rem;
      font-weight: 600;
    }

    /* Side-by-Side Proxy & Survival Grid */
    .mc-servers-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 1rem;
      margin-bottom: 1.75rem;
    }

    .mc-server-card {
      background: var(--bg-card);
      backdrop-filter: blur(16px);
      border: 1px solid var(--border-glass);
      border-radius: 16px;
      padding: 1.2rem;
    }

    .mc-server-card.proxy { border-color: rgba(56, 189, 248, 0.3); }
    .mc-server-card.survival { border-color: rgba(52, 211, 153, 0.3); }

    .mc-card-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 0.9rem;
    }

    .role-tag { font-size: 0.68rem; text-transform: uppercase; letter-spacing: 0.07em; font-weight: 700; }
    .role-tag.proxy { color: var(--accent-blue); }
    .role-tag.survival { color: var(--accent-emerald); }

    .mc-card-head h3 { font-size: 1.08rem; font-weight: 700; margin-top: 0.15rem; }
    .mc-card-head small { font-size: 0.75rem; color: var(--text-muted); }

    .state-badge {
      font-size: 0.7rem;
      font-weight: 700;
      text-transform: uppercase;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      background: rgba(251, 113, 133, 0.15);
      color: var(--accent-rose);
      border: 1px solid rgba(251, 113, 133, 0.3);
    }

    .state-badge.running {
      background: rgba(52, 211, 153, 0.15);
      color: var(--accent-emerald);
      border-color: rgba(52, 211, 153, 0.3);
    }

    .metrics-2x2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 0.6rem;
    }

    .metric-cell {
      background: var(--bg-sub);
      border: 1px solid rgba(148, 163, 184, 0.12);
      border-radius: 10px;
      padding: 0.65rem 0.8rem;
    }

    .metric-cell span { display: block; font-size: 0.7rem; color: var(--text-muted); }
    .metric-cell strong { display: block; font-size: 0.92rem; margin-top: 0.15rem; }
    .metric-cell em { display: block; font-style: normal; font-size: 0.68rem; color: var(--text-muted); margin-top: 0.1rem; }

    /* Services Grid */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 1rem;
      margin-bottom: 1.6rem;
    }

    .service-card {
      text-decoration: none;
      color: inherit;
      background: var(--bg-card);
      backdrop-filter: blur(16px);
      border: 1px solid var(--border-glass);
      border-radius: 16px;
      padding: 1.25rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .service-card:hover { transform: translateY(-3px); border-color: var(--border-glow); background: var(--bg-card-hover); }

    .card-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.85rem; }
    .icon-wrap {
      width: 40px; height: 40px; border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.25rem; background: rgba(255,255,255,0.05); border: 1px solid var(--border-glass);
    }
    .shortcut-badge {
      font-size: 0.68rem; font-family: monospace; color: var(--text-muted);
      background: rgba(15,23,42,0.85); border: 1px solid var(--border-glass); padding: 0.15rem 0.45rem; border-radius: 6px;
    }
    .service-card h2 { font-size: 1.05rem; font-weight: 700; margin-bottom: 0.25rem; }
    .service-card p { font-size: 0.8rem; color: var(--text-muted); margin-bottom: 0.9rem; }
    .card-url {
      font-size: 0.76rem; font-family: monospace; color: var(--accent-blue);
      display: flex; justify-content: space-between; padding-top: 0.65rem; border-top: 1px solid rgba(148,163,184,0.1);
    }

    /* Quick Connect Footer Box */
    .mc-panel {
      background: var(--bg-card);
      border: 1px solid var(--border-glass);
      border-radius: 16px;
      padding: 1.15rem 1.35rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .mc-info h3 { font-size: 1rem; font-weight: 700; }
    .mc-info p { font-size: 0.8rem; color: var(--text-muted); margin-top: 0.15rem; }
    .mc-actions { display: flex; flex-wrap: wrap; gap: 0.6rem; }

    .copy-btn {
      cursor: pointer;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid var(--border-glass);
      color: var(--text-main);
      padding: 0.55rem 0.9rem;
      border-radius: 10px;
      font-size: 0.8rem;
      font-family: monospace;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
    }

    .copy-btn:hover { border-color: var(--accent-emerald); color: var(--accent-emerald); }

    footer { margin-top: 1.75rem; text-align: center; font-size: 0.75rem; color: var(--text-muted); }

    .toast {
      position: fixed; bottom: 1.5rem; right: 1.5rem;
      background: #0f172a; border: 1px solid var(--accent-emerald); color: var(--accent-emerald);
      padding: 0.65rem 1rem; border-radius: 10px; font-size: 0.82rem; font-weight: 600;
      opacity: 0; transform: translateY(10px); pointer-events: none; transition: all 0.25s ease;
    }
    .toast.show { opacity: 1; transform: translateY(0); }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <h1>TRPL Homelab Gateway</h1>
        <p>Pusat navigasi infrastruktur, jaringan Proxy Velocity, dan Survival Server</p>
      </div>
      <div class="header-controls">
        <div class="pill">
          <span id="live-dot" class="dot"></span>
          <span id="host-ip-label">Host: --</span>
        </div>
        <div class="pill" id="clock-pill">--:--:--</div>
        <button class="mode-btn" id="mode-toggle" onclick="toggleRouteMode()">Mode: IP & Port</button>
      </div>
    </header>

    <!-- Host Telemetry Strip -->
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
        <div class="stat-label">Pemain Online</div>
        <div class="stat-value" id="stat-mc">--</div>
        <div class="stat-sub" id="stat-mc-sub">Ping: -- ms</div>
      </div>
    </section>

    <!-- Proxy TRPL Bersandingan dengan TRPL Survival -->
    <div class="section-title">Telemetri Live Minecraft (Proxy & Backend Survival)</div>
    <section class="mc-servers-grid" id="gateway-mc-grid">
      <div class="mc-server-card">
        <p style="font-size:0.85rem;color:var(--text-muted)">Memuat telemetri Proxy & Survival...</p>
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
          <p>Kelola Proxy TRPL, TRPL Survival, alokasi port, dan pengaturan server.</p>
        </div>
        <div class="card-url"><span id="url-panel-text">--</span><span>↗</span></div>
      </a>

      <a id="link-cloud" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">☁️</div>
            <span class="shortcut-badge">KEY [2]</span>
          </div>
          <h2>Nextcloud Storage</h2>
          <p>Penyimpanan file pribadi, sinkronisasi perangkat, dan dokumen kuliah.</p>
        </div>
        <div class="card-url"><span id="url-cloud-text">--</span><span>↗</span></div>
      </a>

      <a id="link-status" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">📊</div>
            <span class="shortcut-badge">KEY [3]</span>
          </div>
          <h2>Realtime Status Monitor</h2>
          <p>Grafik CPU/RAM 5 menit, baterai laptop, serta status container Docker.</p>
        </div>
        <div class="card-url"><span id="url-status-text">--</span><span>↗</span></div>
      </a>

      <a id="link-npm" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">🛡️</div>
            <span class="shortcut-badge">KEY [4]</span>
          </div>
          <h2>Nginx Proxy Manager</h2>
          <p>Pengaturan reverse proxy domain lokal dan perutean layanan web.</p>
        </div>
        <div class="card-url"><span id="url-npm-text">--</span><span>↗</span></div>
      </a>
    </section>

    <!-- Panel Koneksi Cepat Minecraft -->
    <section class="mc-panel">
      <div class="mc-info">
        <h3>⛏️ Koneksi Cepat Server Minecraft TRPL</h3>
        <p>Salin alamat server otomatis sesuai jaringan Wi-Fi aktif (Kost / Kampus).</p>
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

    <footer>TRPL Homelab Infrastructure • Ubuntu Server & Docker Stack</footer>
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
      document.getElementById("mode-toggle").textContent = useLocalDomain ? "Mode: Domain .local" : "Mode: IP & Port";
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

    function formatUptime(sec) {
      if (!sec) return "0m";
      const h = Math.floor(sec / 3600);
      const m = Math.floor((sec % 3600) / 60);
      return h > 0 ? `${h}j ${m}m` : `${m}m`;
    }

    function updateClock() {
      document.getElementById("clock-pill").textContent = new Date().toLocaleTimeString("id-ID");
    }

    async function fetchTelemetry() {
      try {
        const res = await fetch(`http://${currentHost}:8090/api/status`);
        if (!res.ok) throw new Error("HTTP error");
        const data = await res.json();

        document.getElementById("live-dot").classList.remove("offline");

        const nodes = data.nodes || [];
        const onlineNodes = nodes.filter(n => n.online).length;
        const nodeEl = document.getElementById("stat-node");
        nodeEl.textContent = nodes.length ? `${onlineNodes}/${nodes.length} Online` : "0 Node";
        nodeEl.style.color = onlineNodes > 0 ? "#34d399" : "#fb7185";
        document.getElementById("stat-node-sub").textContent = nodes[0] ? nodes[0].name : "Pterodactyl Wings";

        const h = data.host;
        document.getElementById("stat-cpu").textContent = `${h.cpu_percent}% CPU`;
        document.getElementById("stat-ram").textContent = `RAM: ${h.ram_used_gb} / ${h.ram_total_gb} GB`;

        const batEl = document.getElementById("stat-bat");
        batEl.textContent = `${h.battery.percent}% (${h.battery.plugged ? "AC" : "Bat"})`;
        batEl.style.color = h.battery.plugged ? "#34d399" : (h.battery.percent <= 20 ? "#fb7185" : "#fbbf24");
        document.getElementById("stat-temp").textContent = h.cpu_temp !== null ? `Suhu CPU: ${h.cpu_temp} °C` : "Suhu CPU: N/A";

        const mc = data.minecraft;
        const mcEl = document.getElementById("stat-mc");
        if (mc.online) {
          mcEl.textContent = `${mc.players_online}/${mc.players_max} Pemain`;
          mcEl.style.color = "#34d399";
          document.getElementById("stat-mc-sub").textContent = `Ping: ${mc.latency_ms} ms • ${mc.version}`;
        } else {
          mcEl.textContent = "Offline";
          mcEl.style.color = "#fb7185";
          document.getElementById("stat-mc-sub").textContent = "Gateway tidak aktif";
        }

        const servers = data.servers || [];
        if (servers.length > 0) {
          document.getElementById("gateway-mc-grid").innerHTML = servers.map(s => {
            const isRun = s.state === "running";
            const isProxy = s.role === "proxy";
            const ramPct = s.memory_limit_mb > 0 ? Math.min(100, (s.memory_mb / s.memory_limit_mb) * 100).toFixed(0) : 0;

            let tpsColor = "#94a3b8";
            let tpsLabel = "N/A";
            if (s.tps !== null && s.tps !== undefined) {
              tpsLabel = `${s.tps.toFixed(2)} TPS`;
              tpsColor = s.tps >= 19.5 ? "#34d399" : (s.tps >= 17.5 ? "#fbbf24" : "#fb7185");
            }

            const firstCell = isProxy
              ? `<div class="metric-cell">
                   <span>Peran & Ping</span>
                   <strong style="color:#38bdf8">Velocity Proxy</strong>
                   <em>${mc.online ? 'Latency: ' + mc.latency_ms + ' ms' : 'Port 25565 / 19132'}</em>
                 </div>`
              : `<div class="metric-cell">
                   <span>Performa TPS</span>
                   <strong style="color:${tpsColor}">${tpsLabel}</strong>
                   <em>${s.mspt !== null ? s.mspt + ' mspt' : 'Backend PaperMC'}</em>
                 </div>`;

            return `
              <div class="mc-server-card ${isProxy ? 'proxy' : 'survival'}">
                <div class="mc-card-head">
                  <div>
                    <div class="role-tag ${isProxy ? 'proxy' : 'survival'}">
                      ${isProxy ? 'Proxy Gateway' : 'Survival World'}
                    </div>
                    <h3>${s.name}</h3>
                    <small>Uptime: ${formatUptime(s.uptime_sec)}</small>
                  </div>
                  <span class="state-badge ${isRun ? 'running' : ''}">${s.state}</span>
                </div>
                <div class="metrics-2x2">
                  ${firstCell}
                  <div class="metric-cell">
                    <span>Penggunaan CPU</span>
                    <strong>${s.cpu_percent}%</strong>
                    <em>Beban prosesor</em>
                  </div>
                  <div class="metric-cell">
                    <span>Memori RAM (${ramPct}%)</span>
                    <strong>${(s.memory_mb/1024).toFixed(2)} / ${(s.memory_limit_mb/1024).toFixed(1)} GB</strong>
                    <em>${s.memory_mb.toFixed(0)} MiB aktif</em>
                  </div>
                  <div class="metric-cell">
                    <span>Trafik Network</span>
                    <strong>↓${s.net_rx_mb} / ↑${s.net_tx_mb} MB</strong>
                    <em>↓${s.net_rx_kbps} / ↑${s.net_tx_kbps} KB/s</em>
                  </div>
                </div>
              </div>
            `;
          }).join("");
        }
      } catch (e) {
        document.getElementById("live-dot").classList.add("offline");
      }
    }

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
Verifikasi: Muncul pemberitahuan hijau di pojok kanan atas Nginx Proxy Manager yang menandakan pengaturan Default Site berhasil disimpan.

Buka Halaman Utama Portal ([http://10.80.0.75](http://10.80.0.75))
Buka tab baru di browser dan akses alamat IP server tanpa nomor port ([http://10.80.0.75](http://10.80.0.75)). Pastikan pembaruan Opsi B pada status-monitor (:8090) sudah dijalankan terlebih dahulu agar data TPS dan KB/s langsung terisi ke dalam dua kartu yang berdampingan.
Verifikasi: Kartu Proxy TRPL (kiri) dan TRPL Survival (kanan) tampil berdampingan dengan angka TPS, CPU, RAM, dan Network yang terbarui otomatis setiap 5 detik.

Saya berpindah koneksi ke wifi kost, sepertinya sistem otomatisnya tidak bekerja karena internetnya tidak muncul sepertinya. tolong perbaiki

Saat laptop berpindah dari Wi-Fi kampus (10.80.0.75) ke Wi-Fi kost, ada dua hal yang biasanya macet bersamaan: antarmuka wlp3s0 belum mendapat lease DHCP/gateway baru (atau masih menyimpan rute/DNS lama dari kampus), dan pemicu otomatis /usr/local/bin/homelab-sync-ip.sh terpanggil sebelum IPv4 Wi-Fi kost selesai diberikan oleh router sehingga sinkronisasi dilewati.

Pastikan wlp3s0 Terhubung ke Wi-Fi Kost dan Menyegarkan Rute Internet
Jalankan pemeriksaan antarmuka, rute gateway, dan koneksi internet di terminal laptop Ubuntu:

Bash
nmcli device status
ip -4 addr show wlp3s0
ip route
ping -c 2 1.1.1.1 && ping -c 2 google.com
Jika wlp3s0 belum tersambung ke SSID kost: Pindai dan sambungkan ulang secara manual (profil tersimpan otomatis diperbarui):

Bash
sudo nmcli dev wifi rescan
sudo nmcli dev wifi connect "NAMA_WIFI_KOST" password "PASSWORD_WIFI_KOST"
Jika wlp3s0 sudah mendapat IP kost (192.168.x.x), tetapi ping gagal: Bersihkan sisa lease DHCP kampus dan segarkan DNS resolver:

Bash
sudo nmcli device reapply wlp3s0
sudo resolvectl flush-caches
sudo systemctl restart systemd-resolved
Verifikasi: Perintah ip -4 addr show wlp3s0 menampilkan IP baru jaringan kost (misalnya 192.168.x.x) dan ping -c 2 google.com berhasil dengan 0% packet loss.

Picu Sinkronisasi IP Secara Manual & Cek Penyebab Otomatisasinya Gagal
Jalankan skrip sinkronisasi IP secara langsung agar konfigurasi Pterodactyl Panel, Wings, Nextcloud, dan status-monitor langsung menyesuaikan IP Wi-Fi kost, sekaligus periksa log dispatcher-nya:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 17 dari 151
FILE-INI          : part_017_dari_151.md
KATA-GLOBAL       : #64,256 s.d. #68,279 dari 650,101 kata
SHA256-ISI        : 610916a16784
ID-KELUAR         : [BATAS-017]  --> cocokkan dengan ID-MASUK di awal part_018_dari_151.md
BERLANJUT-KE      : part_018_dari_151.md (dimulai di kata global #68,280)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... Pterodactyl Panel, Wings, Nextcloud, dan status-monitor langsung menyesuaikan IP Wi-Fi kost, sekaligus periksa log dispatcher-nya:"
AWAL-BAGIAN-BARU  : "Bash sudo /usr/local/bin/homelab-sync-ip.sh ls -la /etc/NetworkManager/dispatcher.d/ /etc/networkd-dispatcher/routable.d/ 2>/dev/null journalctl -u NetworkManager-dispatcher --since "1 hour ago" ..."
=============================================================== -->
