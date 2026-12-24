<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 16 dari 151
FILE-INI          : part_016_dari_151.md
KATA-GLOBAL       : #60,254 s.d. #64,255 dari 650,101 kata (4,002 kata)
SHA256-ISI        : 6b3b12fae96c
ID-MASUK          : [BATAS-015]  <-- cocokkan dengan ID-KELUAR di akhir part_015_dari_151.md
TERSAMBUNG-DARI   : part_015_dari_151.md (berakhir di kata global #60,253)
AKHIR-BAGIAN-LALU : "... "full", "not charging") return {"available": True, "percent": percent, "status": status, "plugged": plugged} except Exception: pass"
AWAL-BAGIAN-INI   : "bat = psutil.sensors_battery() if bat: status = "Charging" if bat.power_plugged else "Discharging" return { "available": ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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

                    tps_data = await fetch_server_tps_rcon(state == "running") if role == "survival" else {"tps": None, "tps_5m": None, "mspt": None}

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
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu bangun ulang container status-monitor:

Bash
cd ~/homelab/status-page && docker compose up -d --build
Verifikasi: Container status-monitor berstatus Up tanpa pesan error.

Periksa Angka TPS & MSPT di Web dan Discord
Buka [http://10.80.0.75](http://10.80.0.75) (Homelab Gateway) dan [http://10.80.0.75:8090](http://10.80.0.75:8090) (Realtime Status Monitor), atau ketik !mc di Discord.
Verifikasi: Kartu TRPL Survival menampilkan nilai 20.00 TPS beserta rata-rata mspt, CPU, RAM, dan Network berdampingan dengan Proxy TRPL.

SAYA INGIN GUNAKAN 19132 SEBAGAI ALOKASI TAMBAHAN, BUKAN 25575

Tidak perlu membuat alokasi port baru 25575 di Pterodactyl Panel—kamu tetap memakai alokasi port yang sudah ada (25565, 25555, dan 19132 sebagai alokasi tambahan).

Karena Pterodactyl hanya mengizinkan satu server memegang satu nomor port pada Node Allocations, pilih salah satu dari dua pengaturan berikut sesuai kebutuhan 19132:

Opsi A — Memakai 19132 di TRPL Survival untuk RCON (tanpa Bedrock di Proxy): Pindahkan alokasi 0.0.0.0:19132 ke TRPL Survival dan atur rcon.port=19132.

Opsi B — Mempertahankan 19132 di Proxy TRPL untuk Bedrock GeyserMC (Direkomendasikan): Biarkan 0.0.0.0:19132 tetap menjadi alokasi tambahan di Proxy TRPL. Pada TRPL Survival, aktifkan enable-rcon=true (rcon.port=25575 internal) tanpa menambah alokasi port di Pterodactyl Panel—status-monitor akan terhubung langsung ke IP internal container Docker milik TRPL Survival lewat /var/run/docker.sock.

1. Atur Port 19132 & RCON pada TRPL Survival
Sesuaikan langkah di bawah dengan opsi yang kamu pilih:

Jika memilih Opsi A (19132 dipasang di TRPL Survival):

Buka [http://10.80.0.75:8080](http://10.80.0.75:8080) → Servers → Proxy TRPL → tab Network, hapus 0.0.0.0:19132 dari Proxy TRPL, lalu masuk ke TRPL Survival → tab Network → Assign Allocation dan pilih 0.0.0.0:19132 (biarkan 0.0.0.0:25555 tetap Primary).

Tutup akses luar TCP 19132 di firewall agar port RCON hanya bisa diakses lokal, lalu atur rcon.port=19132 pada server.properties:

Bash
sudo ufw delete allow 19132/tcp 2>/dev/null || true
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
sudo sed -i 's/^enable-rcon=.*/enable-rcon=true/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.port=.*/rcon.port=19132/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.password=.*/rcon.password=trplhomelab2026/' "$PAPER_VOL/server.properties"
grep -q '^broadcast-rcon-to-ops=' "$PAPER_VOL/server.properties" \
  && sudo sed -i 's/^broadcast-rcon-to-ops=.*/broadcast-rcon-to-ops=false/' "$PAPER_VOL/server.properties" \
  || echo 'broadcast-rcon-to-ops=false' | sudo tee -a "$PAPER_VOL/server.properties" >/dev/null
Verifikasi: Jalankan sudo grep -E 'enable-rcon|rcon\.' "$PAPER_VOL/server.properties" dan pastikan enable-rcon=true serta rcon.port=19132 tampil di terminal.

Jika memilih Opsi B (19132 tetap di Proxy TRPL, tanpa menambah alokasi baru di Panel):

Biarkan pengaturan Network di Proxy TRPL (25565 Primary + 19132 Additional) dan TRPL Survival (25555 Primary) apa adanya tanpa menambahkan port 25575 ke panel.

Aktifkan RCON internal pada server.properties milik TRPL Survival:

Bash
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
sudo sed -i 's/^enable-rcon=.*/enable-rcon=true/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.port=.*/rcon.port=25575/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.password=.*/rcon.password=trplhomelab2026/' "$PAPER_VOL/server.properties"
grep -q '^broadcast-rcon-to-ops=' "$PAPER_VOL/server.properties" \
  && sudo sed -i 's/^broadcast-rcon-to-ops=.*/broadcast-rcon-to-ops=false/' "$PAPER_VOL/server.properties" \
  || echo 'broadcast-rcon-to-ops=false' | sudo tee -a "$PAPER_VOL/server.properties" >/dev/null
Verifikasi: Jalankan sudo grep -E 'enable-rcon|rcon\.' "$PAPER_VOL/server.properties" dan pastikan enable-rcon=true serta rcon.port=25575 tampil di terminal.

Setelah selesai, Restart server TRPL Survival di Pterodactyl Panel (atau ketik !power restart di Discord).
Verifikasi: Tab Console pada TRPL Survival menampilkan pesan RCON running on 0.0.0.0:19132 (Opsi A) atau RCON running on 0.0.0.0:25575 (Opsi B).

2. Perbarui .env dan main.py pada status-monitor
Konfigurasi di bawah mendukung Opsi A (19132) maupun Opsi B (IP internal container Docker) secara otomatis tanpa perlu membuka port tambahan di Pterodactyl:

Tambahkan konfigurasi RCON ke ~/homelab/status-page/.env:

Bash
sed -i '/^RCON_/d' ~/homelab/status-page/.env
cat <<'EOF' >> ~/homelab/status-page/.env
RCON_HOST=host.docker.internal
RCON_PORT=19132
RCON_PASSWORD=trplhomelab2026
EOF
Verifikasi: Jalankan grep '^RCON_' ~/homelab/status-page/.env dan pastikan ketiga variabel RCON tercetak rapi.

Perbarui fungsi koneksi RCON di ~/homelab/status-page/main.py:
Buka nano ~/homelab/status-page/main.py, lalu pastikan fungsi fetch_server_tps_rcon dan pemanggilannya menggunakan kode berikut (yang otomatis mendeteksi port 19132 maupun IP internal container TRPL Survival):

Python
async def get_container_ip_by_uuid(uuid: str) -> str | None:
    if not uuid or not os.path.exists("/var/run/docker.sock"):
        return None
    try:
        transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
        async with httpx.AsyncClient(transport=transport, timeout=2.0) as client:
            res = await client.get("http://docker/containers/json")
            if res.status_code == 200:
                for c in res.json():
                    names = [n.lstrip("/") for n in c.get("Names", [])]
                    if any(uuid in n for n in names):
                        nets = c.get("NetworkSettings", {}).get("Networks", {})
                        for net_info in nets.values():
                            ip = net_info.get("IPAddress")
                            if ip:
                                return ip
    except Exception:
        pass
    return None


async def fetch_server_tps_rcon(uuid: str, is_running: bool) -> dict:
    if not is_running or not RCON_PASSWORD:
        return {"tps": None, "tps_5m": None, "mspt": None}
    now = time.time()
    if now - tps_cache["timestamp"] < 10.0 and tps_cache["data"]["tps"] is not None:
        return tps_cache["data"]

    result = {"tps": None, "tps_5m": None, "mspt": None}
    candidates = []
    container_ip = await get_container_ip_by_uuid(uuid)
    if container_ip:
        candidates.append((container_ip, RCON_PORT))
        if RCON_PORT != 25575:
            candidates.append((container_ip, 25575))
    candidates.append((RCON_HOST, RCON_PORT))

    for target_ip, target_port in dict.fromkeys(candidates):
        try:
            tps_out = await send_rcon_command(target_ip, target_port, RCON_PASSWORD, "tps")
            m_tps = re.search(r"TPS from last 1m, 5m, 15m:\s*\*?([0-9.]+),\s*\*?([0-9.]+)", tps_out)
            if m_tps:
                result["tps"] = min(20.0, round(float(m_tps.group(1)), 2))
                result["tps_5m"] = min(20.0, round(float(m_tps.group(2)), 2))

            mspt_out = await send_rcon_command(target_ip, target_port, RCON_PASSWORD, "mspt")
            m_mspt = re.findall(r"([0-9.]+)/[0-9.]+/[0-9.]+", mspt_out)
            if m_mspt:
                result["mspt"] = round(float(m_mspt[0]), 2)
            if result["tps"] is not None:
                break
        except Exception:
            continue

    tps_cache["timestamp"] = now
    tps_cache["data"] = result
    return result
(Pada bagian collect_all_data(), pastikan pemanggilannya tertulis tps_data = await fetch_server_tps_rcon(uuid, state == "running") if role == "survival" else {"tps": None, "tps_5m": None, "mspt": None}).
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu bangun ulang container:

Bash
cd ~/homelab/status-page && docker compose up -d --build
Verifikasi: Container status-monitor kembali berstatus Up tanpa pesan galat saat build.

Uji Hasil di Gateway, Status Monitor, dan Discord:
Muat ulang [http://10.80.0.75](http://10.80.0.75) dan [http://10.80.0.75:8090](http://10.80.0.75:8090), atau ketik !mc di Discord.
Verifikasi: Kartu TRPL Survival menampilkan nilai 20.00 TPS beserta rata-rata mspt, CPU, RAM, dan Network tanpa perlu menambahkan port 25575 pada Pterodactyl Panel.

SAYA MEMILIH OPSI B saja

Dengan Opsi B, pengaturan port pada Pterodactyl Panel tidak perlu diubah sama sekali—Proxy TRPL tetap memegang 0.0.0.0:25565 (Primary) dan 0.0.0.0:19132 (Additional untuk Bedrock), sedangkan TRPL Survival tetap memegang 0.0.0.0:25555 (Primary). status-monitor akan terhubung ke port RCON internal (25575) milik TRPL Survival melalui jaringan internal Docker (pterodactyl_nw).

Aktifkan RCON Internal pada TRPL Survival
Jalankan perintah berikut di terminal server Ubuntu untuk membersihkan folder sementara lama dan mengaktifkan RCON pada berkas server.properties milik TRPL Survival:

Bash
sudo rm -rf /tmp/tps-build
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

sudo sed -i 's/^enable-rcon=.*/enable-rcon=true/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.port=.*/rcon.port=25575/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.password=.*/rcon.password=trplhomelab2026/' "$PAPER_VOL/server.properties"
grep -q '^broadcast-rcon-to-ops=' "$PAPER_VOL/server.properties" \
  && sudo sed -i 's/^broadcast-rcon-to-ops=.*/broadcast-rcon-to-ops=false/' "$PAPER_VOL/server.properties" \
  || echo 'broadcast-rcon-to-ops=false' | sudo tee -a "$PAPER_VOL/server.properties" >/dev/null
Setelah selesai, buka [http://10.80.0.75:8080](http://10.80.0.75:8080) -> Servers -> TRPL Survival -> klik Restart (atau kirim !power restart di Discord).
Verifikasi: Tab Console pada TRPL Survival menampilkan pesan RCON running on 0.0.0.0:25575.

Tambahkan Kredensial RCON ke .env dan Hubungkan Jaringan pterodactyl_nw
Jalankan perintah berikut untuk memperbarui .env dan docker-compose.yml di direktori ~/homelab/status-page agar status-monitor dapat menjangkau IP internal container TRPL Survival:

Bash
cd ~/homelab/status-page
sed -i '/^RCON_/d' .env
cat <<'EOF' >> .env
RCON_HOST=host.docker.internal
RCON_PORT=25575
RCON_PASSWORD=trplhomelab2026
EOF

cat <<'EOF' > docker-compose.yml
services:
  status-monitor:
    build: .
    container_name: status-monitor
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "8090:8000"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /proc/net/fib_trie:/host/proc/net/fib_trie:ro
      - /sys/class/power_supply:/host/sys/class/power_supply:ro
      - /sys/class/thermal:/host/sys/class/thermal:ro
    networks:
      - default
      - pterodactyl_nw

networks:
  pterodactyl_nw:
    external: true
EOF
Verifikasi: Jalankan grep '^RCON_' ~/homelab/status-page/.env dan pastikan RCON_PORT=25575 serta RCON_PASSWORD=trplhomelab2026 tercetak di terminal.

Perbarui main.py dan Bangun Ulang Container status-monitor
Buka nano ~/homelab/status-page/main.py, ganti seluruh isinya dengan kode utuh berikut (sudah mencakup pembacaan TPS/MSPT via RCON internal, kecepatan jaringan KB/s, izin CORS untuk portal gateway, serta pengurutan kartu Proxy TRPL dan TRPL Survival):

Python
import os
import re
import glob
import time
import struct
import asyncio
from collections import deque
from contextlib import asynccontextmanager

import httpx
import psutil
import discord
from discord.ext import commands
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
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

RCON_HOST = os.getenv("RCON_HOST", "host.docker.internal")
RCON_PORT = int(os.getenv("RCON_PORT", "25575"))
RCON_PASSWORD = os.getenv("RCON_PASSWORD", "").strip()

DISCORD_WEBHOOK_URL = os.getenv("DISCORD_WEBHOOK_URL", "").strip()
DISCORD_BOT_TOKEN = os.getenv("DISCORD_BOT_TOKEN", "").strip()
DISCORD_OWNER_ID = os.getenv("DISCORD_OWNER_ID", "").strip()

CORE_KEYWORDS = ("pterodactyl", "nextcloud", "nginx", "npm", "mariadb", "mysql", "redis")

cache_data = {"timestamp": 0, "payload": {}}
history_buffer = deque(maxlen=60)
last_history_ts = 0.0
prev_net_stats: dict[str, tuple[float, int, int]] = {}
tps_cache = {"timestamp": 0.0, "data": {"tps": None, "tps_5m": None, "mspt": None}}

alert_state = {
    "initialized": False,
    "ac_plugged": None,
    "low_battery_sent": False,
    "high_temp_sent": False,
    "nodes": {},
    "mc_online": None,
    "containers": {},
}

heal_cooldowns: dict[str, float] = {}
manually_stopped: set[str] = set()


def pick_target_server(servers: list, target: str = "survival") -> dict | None:
    if not servers:
        return None
    want_proxy = target.lower().strip() in ("proxy", "velocity", "bungee")
    for s in servers:
        is_proxy = s.get("role") == "proxy"
        if want_proxy and is_proxy:
            return s
        if not want_proxy and not is_proxy:
            return s
    return servers[0]


async def get_container_ip_by_uuid(uuid: str) -> str | None:
    if not uuid or not os.path.exists("/var/run/docker.sock"):
        return None
    try:
        transport = httpx.AsyncHTTPTransport(uds="/var/run/docker.sock")
        async with httpx.AsyncClient(transport=transport, timeout=2.0) as client:
            res = await client.get("http://docker/containers/json")
            if res.status_code == 200:
                for c in res.json():
                    names = [n.lstrip("/") for n in c.get("Names", [])]
                    if any(uuid in n for n in names):
                        nets = c.get("NetworkSettings", {}).get("Networks", {})
                        if "pterodactyl_nw" in nets and nets["pterodactyl_nw"].get("IPAddress"):
                            return nets["pterodactyl_nw"]["IPAddress"]
                        for net_info in nets.values():
                            ip = net_info.get("IPAddress")
                            if ip:
                                return ip
    except Exception:
        pass
    return None


async def send_rcon_command(host: str, port: int, password: str, command: str) -> str:
    reader, writer = await asyncio.wait_for(asyncio.open_connection(host, port), timeout=2.0)
    try:
        async def write_pkt(req_id: int, pkt_type: int, text: str):
            data = text.encode("utf-8") + b"\x00\x00"
            header = struct.pack("<iii", 4 + 4 + len(data), req_id, pkt_type)
            writer.write(header + data)
            await writer.drain()

        async def read_pkt():
            raw_len = await asyncio.wait_for(reader.readexactly(4), timeout=2.0)
            (pkt_len,) = struct.unpack("<i", raw_len)
            body = await asyncio.wait_for(reader.readexactly(pkt_len), timeout=2.0)
            req_id, pkt_type = struct.unpack("<ii", body[:8])
            payload = body[8:-2].decode("utf-8", errors="replace")
            return req_id, pkt_type, payload

        await write_pkt(1, 3, password)
        r_id, r_type, _ = await read_pkt()
        if r_type != 2:
            r_id, r_type, _ = await read_pkt()
        if r_id == -1:
            return ""

        await write_pkt(2, 2, command)
        _, _, output = await read_pkt()
        return re.sub(r"§[0-9a-fk-or]", "", output)
    finally:
        writer.close()
        try:
            await writer.wait_closed()
        except Exception:
            pass


async def fetch_server_tps_rcon(uuid: str, is_running: bool) -> dict:
    if not is_running or not RCON_PASSWORD:
        return {"tps": None, "tps_5m": None, "mspt": None}
    now = time.time()
    if now - tps_cache["timestamp"] < 10.0 and tps_cache["data"]["tps"] is not None:
        return tps_cache["data"]

    result = {"tps": None, "tps_5m": None, "mspt": None}
    candidates = []
    container_ip = await get_container_ip_by_uuid(uuid)
    if container_ip:
        candidates.append((container_ip, RCON_PORT))
        if RCON_PORT != 25575:
            candidates.append((container_ip, 25575))
    candidates.append((RCON_HOST, RCON_PORT))

    for target_ip, target_port in dict.fromkeys(candidates):
        try:
            tps_out = await send_rcon_command(target_ip, target_port, RCON_PASSWORD, "tps")
            m_tps = re.search(r"TPS from last 1m, 5m, 15m:\s*\*?([0-9.]+),\s*\*?([0-9.]+)", tps_out)
            if m_tps:
                result["tps"] = min(20.0, round(float(m_tps.group(1)), 2))
                result["tps_5m"] = min(20.0, round(float(m_tps.group(2)), 2))

            mspt_out = await send_rcon_command(target_ip, target_port, RCON_PASSWORD, "mspt")
            m_mspt = re.findall(r"([0-9.]+)/[0-9.]+/[0-9.]+", mspt_out)
            if m_mspt:
                result["mspt"] = round(float(m_mspt[0]), 2)
            if result["tps"] is not None:
                break
        except Exception:
            continue

    tps_cache["timestamp"] = now
    tps_cache["data"] = result
    return result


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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 16 dari 151
FILE-INI          : part_016_dari_151.md
KATA-GLOBAL       : #60,254 s.d. #64,255 dari 650,101 kata
SHA256-ISI        : 6b3b12fae96c
ID-KELUAR         : [BATAS-016]  --> cocokkan dengan ID-MASUK di awal part_017_dari_151.md
BERLANJUT-KE      : part_017_dari_151.md (dimulai di kata global #64,256)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... False, f"Gagal (HTTP {res.status_code}): {res.text[:120]}" except Exception as e: return False, f"Kesalahan koneksi Docker: {e}""
AWAL-BAGIAN-BARU  : "async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6): if not DISCORD_WEBHOOK_URL: return payload ..."
=============================================================== -->
