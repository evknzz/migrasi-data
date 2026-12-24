<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 14 dari 151
FILE-INI          : part_014_dari_151.md
KATA-GLOBAL       : #52,192 s.d. #56,211 dari 650,101 kata (4,020 kata)
SHA256-ISI        : 1b14e583d0a2
ID-MASUK          : [BATAS-013]  <-- cocokkan dengan ID-KELUAR di akhir part_013_dari_151.md
TERSAMBUNG-DARI   : part_013_dari_151.md (berakhir di kata global #52,191)
AKHIR-BAGIAN-LALU : "... (total MB + kecepatan KB/s), sekaligus menghapus bagian Live Console Logs agar antarmuka lebih ringkas."
AWAL-BAGIAN-INI   : "Bagian 1: Aktifkan Pembacaan TPS Realtime di TRPL Survival Karena protokol ping standar Minecraft tidak ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Bagian 1: Aktifkan Pembacaan TPS Realtime di TRPL Survival
Karena protokol ping standar Minecraft tidak menyertakan angka TPS, pasang micro-plugin TpsExporter (30 baris kode Java tanpa dependensi luar) pada TRPL Survival agar menulis angka TPS dan MSPT ke berkas tps.json setiap 2 detik tanpa membanjiri konsol.

Kompilasi dan pasang TpsExporter.jar ke folder plugins/ milik TRPL Survival:
Jalankan blok perintah berikut di terminal server Ubuntu:

Bash
PAPER_VOL=$(sudo find /var/lib/pterodactyl/volumes -maxdepth 2 -name "server.properties" -exec dirname {} \; | head -n1)
echo "Direktori TRPL Survival: $PAPER_VOL"

rm -rf /tmp/tps-build
mkdir -p /tmp/tps-build/id/trpl/tpsexporter

cat <<'EOF' > /tmp/tps-build/id/trpl/tpsexporter/TpsExporter.java
package id.trpl.tpsexporter;

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;
import java.io.File;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.Locale;

public class TpsExporter extends JavaPlugin {
    @Override
    public void onEnable() {
        getDataFolder().mkdirs();
        File out = new File(getDataFolder(), "tps.json");
        Bukkit.getScheduler().runTaskTimer(this, () -> {
            try {
                double[] tps = Bukkit.getServer().getTPS();
                double mspt = Bukkit.getServer().getAverageTickTime();
                double tps1m = Math.min(20.0, Math.round(tps[0] * 100.0) / 100.0);
                double tps5m = Math.min(20.0, Math.round(tps[1] * 100.0) / 100.0);
                double msptRound = Math.round(mspt * 100.0) / 100.0;
                String json = String.format(
                    Locale.US,
                    "{\"tps\": %.2f, \"tps_5m\": %.2f, \"mspt\": %.2f, \"updated_at\": %d}",
                    tps1m, tps5m, msptRound, System.currentTimeMillis() / 1000L
                );
                Files.write(out.toPath(), json.getBytes(StandardCharsets.UTF_8));
            } catch (Exception ignored) {}
        }, 40L, 40L);
    }
}
EOF

cat <<'EOF' > /tmp/tps-build/plugin.yml
name: TpsExporter
version: 1.0.0
main: id.trpl.tpsexporter.TpsExporter
api-version: '1.20'
EOF

sudo docker run --rm \
  -v /tmp/tps-build:/src \
  -v "$PAPER_VOL":/srv:ro \
  --entrypoint bash \
  ghcr.io/pterodactyl/yolks:java_25 \
  -c 'CP=$(find /srv/versions /srv/libraries /srv/cache -name "*.jar" 2>/dev/null | tr "\n" ":"):/srv/server.jar && mkdir -p /src/out && javac -cp "$CP" -d /src/out /src/id/trpl/tpsexporter/TpsExporter.java && cp /src/plugin.yml /src/out/ && jar cf /src/TpsExporter.jar -C /src/out .'

sudo mkdir -p "$PAPER_VOL/plugins"
sudo cp /tmp/tps-build/TpsExporter.jar "$PAPER_VOL/plugins/TpsExporter.jar"
sudo chown -R pterodactyl:pterodactyl "$PAPER_VOL/plugins"
rm -rf /tmp/tps-build
Restart TRPL Survival di Pterodactyl Panel:
Buka halaman server TRPL Survival di panel lalu tekan Restart (atau ketik !power restart di Discord) agar plugin mulai menulis metrik TPS.
Verifikasi: Jalankan sudo cat "$PAPER_VOL/plugins/TpsExporter/tps.json" dan pastikan muncul output JSON seperti {"tps": 20.00, "tps_5m": 20.00, "mspt": 4.15, ...}.

Bagian 2: Perbarui status-monitor (Tanpa Console Logs & Kartu Server Sejajar)
Pastikan direktori volume Pterodactyl terpasang read-only di docker-compose.yml:

Bash
cd ~/homelab/status-page
nano docker-compose.yml
Pastikan bagian volumes: mencakup /var/lib/pterodactyl/volumes seperti berikut:

YAML
Simpan berkas (Ctrl + O, Enter, Ctrl + X).

Perbarui main.py untuk menghitung kecepatan jaringan (KB/s) dan membaca tps.json:

Bash
nano main.py
Ganti seluruh isinya dengan kode berikut:

Python
import os
import re
import glob
import json
import time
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

DISCORD_WEBHOOK_URL = os.getenv("DISCORD_WEBHOOK_URL", "").strip()
DISCORD_BOT_TOKEN = os.getenv("DISCORD_BOT_TOKEN", "").strip()
DISCORD_OWNER_ID = os.getenv("DISCORD_OWNER_ID", "").strip()

CORE_KEYWORDS = ("pterodactyl", "nextcloud", "nginx", "npm", "mariadb", "mysql", "redis")

cache_data = {"timestamp": 0, "payload": {}}
history_buffer = deque(maxlen=60)
last_history_ts = 0.0
prev_net_stats: dict[str, tuple[float, int, int]] = {}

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


def read_server_tps(uuid: str, is_running: bool) -> dict:
    if not is_running or not uuid:
        return {"tps": None, "tps_5m": None, "mspt": None}
    tps_path = f"/var/lib/pterodactyl/volumes/{uuid}/plugins/TpsExporter/tps.json"
    if not os.path.exists(tps_path):
        return {"tps": None, "tps_5m": None, "mspt": None}
    try:
        with open(tps_path, "r", encoding="utf-8") as f:
            raw = json.load(f)
        if time.time() - raw.get("updated_at", 0) > 20:
            return {"tps": None, "tps_5m": None, "mspt": None}
        return {
            "tps": raw.get("tps"),
            "tps_5m": raw.get("tps_5m"),
            "mspt": raw.get("mspt"),
        }
    except Exception:
        return {"tps": None, "tps_5m": None, "mspt": None}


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

                    tps_data = read_server_tps(uuid, state == "running") if role == "survival" else {"tps": None, "tps_5m": None, "mspt": None}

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

    # Urutkan agar Proxy tampil di kiri dan Survival di kanan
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
Simpan berkas (Ctrl + O, Enter, Ctrl + X).

Perbarui static/index.html (menampilkan Proxy & Survival berdampingan dan menghapus Live Console Logs):

Bash
nano static/index.html
Ganti seluruh isinya dengan kode berikut:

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
        <p class="text-sm text-slate-400 mt-1">Pemantauan perangkat keras laptop, Proxy Velocity, dan Server Survival</p>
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

    <!-- Minecraft Multiplayer & Pemain Online -->
    <section class="bg-slate-900/90 border border-slate-800 rounded-xl p-5 mb-6">
      <div class="flex flex-wrap items-center justify-between gap-4">
        <div>
          <p class="text-xs uppercase tracking-wider text-slate-400">Minecraft Multiplayer Gateway</p>
          <div class="flex items-center gap-3 mt-1">
            <h2 id="mc-status" class="text-xl font-bold text-rose-400">Offline</h2>
            <span id="mc-meta" class="text-xs text-slate-400">Ping: -- ms | Versi: -</span>
          </div>
        </div>
        <div id="mc-players-avatars" class="flex flex-wrap items-center gap-2"></div>
      </div>
    </section>

    <!-- Proxy TRPL Bersandingan dengan TRPL Survival -->
    <section class="mb-8">
      <h2 class="text-base font-semibold text-white mb-3">Arsitektur Jaringan Minecraft (Proxy & Backend Survival)</h2>
      <div id="servers-container" class="grid grid-cols-1 lg:grid-cols-2 gap-5"></div>
    </section>

    <!-- Grafik Riwayat 5 Menit -->
    <section class="bg-slate-900/90 border border-slate-800 rounded-xl p-5 mb-8">
      <div class="flex items-center justify-between mb-3">
        <h2 class="text-base font-semibold text-white">Tren Beban CPU & RAM Host (5 Menit Terakhir)</h2>
        <span class="text-xs text-slate-400">Update tiap 5 detik</span>
      </div>
      <div class="h-48">
        <canvas id="historyChart"></canvas>
      </div>
    </section>

    <!-- Status Nodes & Container Docker -->
    <section class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <div>
        <h2 class="text-base font-semibold text-white mb-3">Node Pterodactyl</h2>
        <div id="nodes-container" class="space-y-3"></div>
      </div>
      <div class="lg:col-span-2">
        <h2 class="text-base font-semibold text-white mb-3">Container Docker Homelab</h2>
        <div id="containers-container" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
      </div>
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
          { label: "Minecraft Java", val: `${h.ip}:25565`, copy: true },
          { label: "Pterodactyl Panel", val: `http://${h.ip}:8080`, copy: false },
          { label: "Nextcloud Storage", val: `http://${h.ip}:8081`, copy: false },
          { label: "Portal Gateway", val: `http://${h.ip}`, copy: false },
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

        // Kartu Proxy TRPL & TRPL Survival Bersandingan
        document.getElementById("servers-container").innerHTML = data.servers.map(s => {
          const isRun = s.state === "running";
          const isProxy = s.role === "proxy";
          const ramPct = s.memory_limit_mb > 0 ? Math.min(100, (s.memory_mb / s.memory_limit_mb) * 100).toFixed(0) : 0;

          let tpsColor = "text-slate-400";
          let tpsText = "N/A";
          if (s.tps !== null && s.tps !== undefined) {
            tpsText = `${s.tps.toFixed(2)} TPS`;
            tpsColor = s.tps >= 19.5 ? "text-emerald-400" : (s.tps >= 17.5 ? "text-amber-400" : "text-rose-400");
          }

          const firstBox = isProxy
            ? `<div class="bg-slate-950 p-3 rounded-lg border border-slate-800">
                 <span class="text-slate-400 block">Peran & Latency</span>
                 <span class="font-bold text-sky-400">Velocity • ${mc.online ? mc.latency_ms + ' ms' : '-'}</span>
               </div>`
            : `<div class="bg-slate-950 p-3 rounded-lg border border-slate-800">
                 <span class="text-slate-400 block">Performa TPS</span>
                 <span class="font-bold ${tpsColor}">${tpsText}</span>
                 <span class="text-[11px] text-slate-500 block">${s.mspt !== null ? s.mspt + ' mspt' : 'PaperMC'}</span>
               </div>`;

          return `
            <div class="bg-slate-900 border ${isProxy ? 'border-sky-500/30' : 'border-emerald-500/30'} rounded-xl p-5">
              <div class="flex items-center justify-between mb-4">
                <div>
                  <span class="text-[11px] uppercase tracking-wider font-semibold ${isProxy ? 'text-sky-400' : 'text-emerald-400'}">
                    ${isProxy ? 'Gateway Proxy (Port 25565 / 19132)' : 'Backend World Server (Port 25555)'}
                  </span>
                  <h3 class="font-bold text-lg text-white mt-0.5">${s.name}</h3>
                  <p class="text-xs text-slate-400">Uptime: ${formatUptime(s.uptime_sec)}</p>
                </div>
                <span class="px-3 py-1 text-xs font-semibold uppercase rounded-full ${isRun ? 'bg-emerald-500/15 text-emerald-400 border border-emerald-500/30' : 'bg-rose-500/15 text-rose-400 border border-rose-500/30'}">
                  ${s.state}
                </span>
              </div>
              <div class="grid grid-cols-2 gap-2.5 text-xs">
                ${firstBox}
                <div class="bg-slate-950 p-3 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block">Penggunaan CPU</span>
                  <span class="font-bold text-white text-sm">${s.cpu_percent}%</span>
                  <span class="text-[11px] text-slate-500 block">Alokasi vCPU</span>
                </div>
                <div class="bg-slate-950 p-3 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block">Memori RAM (${ramPct}%)</span>
                  <span class="font-bold text-white text-sm">${(s.memory_mb/1024).toFixed(2)} / ${(s.memory_limit_mb/1024).toFixed(1)} GB</span>
                  <span class="text-[11px] text-slate-500 block">${s.memory_mb.toFixed(0)} MiB terpakai</span>
                </div>
                <div class="bg-slate-950 p-3 rounded-lg border border-slate-800">
                  <span class="text-slate-400 block">Trafik Network</span>
                  <span class="font-bold text-white">↓${s.net_rx_mb} / ↑${s.net_tx_mb} MB</span>
                  <span class="text-[11px] text-slate-500 block">↓${s.net_rx_kbps} / ↑${s.net_tx_kbps} KB/s</span>
                </div>
              </div>
            </div>
          `;
        }).join("") || '<p class="text-sm text-slate-500">Belum ada server game.</p>';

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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 14 dari 151
FILE-INI          : part_014_dari_151.md
KATA-GLOBAL       : #52,192 s.d. #56,211 dari 650,101 kata
SHA256-ISI        : 1b14e583d0a2
ID-KELUAR         : [BATAS-014]  --> cocokkan dengan ID-MASUK di awal part_015_dari_151.md
BERLANJUT-KE      : part_015_dari_151.md (dimulai di kata global #56,212)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... text-slate-500">Tidak ada container terdeteksi.</p>'; } catch (err) { document.getElementById("last-updated").textContent = "Koneksi API terputus"; } }"
AWAL-BAGIAN-BARU  : "refreshStatus(); setInterval(refreshStatus, 5000); </script> </body> </html> Simpan berkas (Ctrl + O, Enter, Ctrl + X) ..."
=============================================================== -->
