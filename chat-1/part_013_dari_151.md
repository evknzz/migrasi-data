<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 13 dari 151
FILE-INI          : part_013_dari_151.md
KATA-GLOBAL       : #48,181 s.d. #52,191 dari 650,101 kata (4,011 kata)
SHA256-ISI        : 79f7e52bf5bd
ID-MASUK          : [BATAS-012]  <-- cocokkan dengan ID-KELUAR di akhir part_012_dari_151.md
TERSAMBUNG-DARI   : part_012_dari_151.md (berakhir di kata global #48,180)
AKHIR-BAGIAN-LALU : "... (status-monitor), browser memerlukan izin CORS agar empat kotak statistik di bagian atas portal terisi otomatis:"
AWAL-BAGIAN-INI   : "Buka main.py di direktori status-page: Bash nano ~/homelab/status-page/main.py Tambahkan CORSMiddleware tepat di bawah baris app ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Buka main.py di direktori status-page:

Bash
nano ~/homelab/status-page/main.py
Tambahkan CORSMiddleware tepat di bawah baris app = FastAPI(...):

Python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["GET"],
    allow_headers=["*"],
)
Simpan (Ctrl + O, Enter, Ctrl + X), lalu muat ulang container:

Bash
cd ~/homelab/status-page && docker compose up -d --build
3. Uji Portal Utama Homelab
Buka tab baru di browser dan ketik alamat IP server tanpa nomor port ([http://10.80.0.75](http://10.80.0.75)). Halaman portal interaktif akan langsung terbuka dengan data telemetri langsung, pintasan keyboard 1–4, serta tombol salin cepat alamat server Minecraft.

disini, di realtime status monitor, dan di discord, server minecraft terdeteksi offline. mungkin penyebabnya karena saya menambahkan server baru dan setingan port yang ku ubah. bagaimana cara memperbaikinya?

Status Offline pada kartu Minecraft Multiplayer di portal gateway ([http://10.80.0.75](http://10.80.0.75)), dashboard monitoring (:8090), dan bot Discord terjadi karena layanan status-monitor melakukan pengecekan ke host.docker.internal:25565. Setelah kamu menambahkan server baru (Proxy TRPL / Velocity) dan mengubah pengaturan port, ada tiga hal yang menyebabkan koneksi pengecekan gagal:   
image_1bf081.jpg

Konfigurasi bind Velocity masih di port bawaan (25577): Meskipun alokasi di Pterodactyl sudah diatur ke 25565, file velocity.toml bawaan sering kali masih mendengarkan di 0.0.0.0:25577 sehingga port 25565 kosong.

Alokasi IP menggunakan 10.80.0.75 alih-alih 0.0.0.0: Container Docker status-monitor menghubungi server melalui jembatan internal host.docker.internal (172.17.0.1), yang akan ditolak jika port hanya diikat ke IP Wi-Fi 10.80.0.75.

Urutan server di main.py berubah: Dengan adanya dua server (Proxy TRPL dan Paper), skrip perlu diarahkan agar tidak salah membaca status atau konsol antara proxy dan server utama.

Ikuti langkah-langkah perbaikan berikut secara berurutan:

1. Periksa Port yang Sedang Aktif di Terminal Server
Jalankan perintah berikut di terminal Ubuntu untuk melihat port mana saja yang benar-benar terbuka dan mendengarkan koneksi:

Bash
sudo ss -tulnp | grep -E '2556|2557|19132'
Perhatikan kolom Local Address:Port pada hasil terminal:

Pastikan port 25565 (atau port utama yang kamu inginkan) muncul dengan status LISTEN.

Pastikan alamat di depannya adalah 0.0.0.0:25565 atau *:25565 (bukan 10.80.0.75:25565).

Verifikasi: Terminal menampilkan baris LISTEN pada 0.0.0.0:25565 (serta port server Paper di belakangnya, misalnya 0.0.0.0:25566).

2. Sinkronkan Port pada Proxy TRPL (Velocity) dan Paper di Pterodactyl
Pastikan Alokasi IP Memakai 0.0.0.0:
Buka [http://10.80.0.75:8080/admin/nodes](http://10.80.0.75:8080/admin/nodes) → klik Main Node → tab Allocation. Pastikan port utama 25565 memakai IP 0.0.0.0 dan terpasang sebagai Primary Allocation pada Proxy TRPL, sedangkan server Paper memakai port terpisah pada 0.0.0.0 (misalnya 25566).

Periksa bind di velocity.toml milik Proxy TRPL:
Buka halaman kelola server Proxy TRPL di Pterodactyl → tab Files → buka velocity.toml, lalu pastikan baris paling atas tertulis:

Ini, TOML
bind = "0.0.0.0:25565"
Di bagian [servers] pada berkas yang sama, arahkan server backend ke IP jembatan Docker atau Wi-Fi beserta port Paper (misalnya lobby = "172.18.0.1:25566" atau "10.80.0.75:25566").

Izinkan port baru di firewall UFW dan nyalakan kedua server:

Bash
sudo ufw allow 25565/tcp
sudo ufw allow 25566/tcp
Klik Start atau Restart pada Proxy TRPL dan Paper di Pterodactyl Panel.

Verifikasi: Tab Console pada Proxy TRPL menampilkan pesan Listening on /0.0.0.0:25565 tanpa galat Address already in use.

3. Perbarui status-monitor agar Mendukung Multi-Server (Proxy + Paper)
Agar pengecekan status tetap berhasil baik lewat host.docker.internal maupun IP Wi-Fi aktif (10.80.0.75), serta perintah Discord (!logs, !power, !cmd) tetap mengarah ke server Paper (bukan tertukar ke Proxy TRPL):

Pastikan MC_PORT di .env sesuai port utama yang dibuka untuk pemain:

Bash
nano ~/homelab/status-page/.env
Pastikan kedua baris ini terisi sesuai port masuk utama (25565):

Cuplikan kode
MC_HOST=host.docker.internal
MC_PORT=25565
Simpan berkas (Ctrl + O, Enter, Ctrl + X).

Tambahkan Fallback IP & Filter Server Utama di ~/homelab/status-page/main.py:
Buka main.py menggunakan nano:

Bash
nano ~/homelab/status-page/main.py
Tambahkan fungsi pembantu berikut tepat di bawah definisi CORE_KEYWORDS:

Python
def pick_primary_server(servers: list) -> dict | None:
    if not servers:
        return None
    for s in servers:
        if not any(k in s["name"].lower() for k in ("proxy", "velocity", "bungee")):
            return s
    return servers[0]
Ganti pemanggilan cached_srvs[0] di dalam get_container_logs() dan data["servers"][0] di dalam cmd_power() / cmd_console() menjadi pick_primary_server(...) agar log dan perintah konsol otomatis memilih server Paper.

Pada bagian pengecekan Minecraft di dalam collect_all_data(), ubah blok try: JavaServer.async_lookup agar mencoba MC_HOST lalu otomatis mencoba IP Wi-Fi host (get_host_wifi_ip()) jika gagal:

Python
host_ip = get_host_wifi_ip()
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
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu bangun ulang container:

Bash
cd ~/homelab/status-page && docker compose up -d --build
Verifikasi: Perintah docker compose up -d --build selesai tanpa error dan container status-monitor kembali berstatus Up.

4. Uji Ulang Portal, Dashboard, dan Discord
Muat ulang halaman portal [http://10.80.0.75](http://10.80.0.75) dan dashboard [http://10.80.0.75:8090](http://10.80.0.75:8090), lalu ketik !mc di channel Discord. Kartu Minecraft Multiplayer akan berubah dari merah Offline menjadi hijau Online (0/20 Pemain) beserta informasi ping dan versi server.   
image_1bf081.jpg

Dari tabel alokasi pada tangkapan layar tersebut, Proxy TRPL memegang dua port (0.0.0.0:19132 dan 0.0.0.0:25565), sedangkan TRPL Survival berada di port 0.0.0.0:25555. Status Offline pada dashboard dan Discord muncul karena 0.0.0.0:19132 masih menjadi Primary Allocation di Proxy TRPL atau berkas velocity.toml belum diikat ke port 25565 dan diteruskan ke port 25555.   
image_1c51db.png

Lakukan empat langkah berikut untuk menyinkronkan jaringan Velocity dan Paper:

Jadikan 0.0.0.0:25565 sebagai Primary Allocation pada Proxy TRPL
Buka menu Servers → klik Proxy TRPL → masuk ke tab Network. Klik tombol Make Primary pada baris 0.0.0.0:25565 agar trafik Java Edition dan status-monitor masuk ke port 25565, sementara 0.0.0.0:19132 tetap terpasang sebagai alokasi tambahan untuk GeyserMC Bedrock.
Verifikasi: Label Primary pada tab Network Proxy TRPL berpindah ke baris 0.0.0.0:25565.

Izinkan Port 25555 di UFW dan Sesuaikan server.properties (TRPL Survival)
Jalankan perintah berikut di terminal server Ubuntu agar port milik TRPL Survival tidak diblokir firewall:

Bash
sudo ufw allow 25555/tcp
Buka Servers → TRPL Survival → tab Files → buka server.properties, lalu pastikan kedua baris berikut sesuai:

Properties
server-port=25555
online-mode=false
Simpan berkas lalu jalankan Start pada TRPL Survival.
Verifikasi: Tab Console pada TRPL Survival menampilkan Starting Minecraft server on 0.0.0.0:25555 dan memuat dunia hingga Done.

Arahkan velocity.toml (Proxy TRPL) ke Port 25565 dan Backend 25555
Buka Servers → Proxy TRPL → tab Files → buka velocity.toml, lalu sesuaikan bagian berikut:

Ini, TOML
bind = "0.0.0.0:25565"
player-info-forwarding-mode = "modern"

[servers]
survival = "172.18.0.1:25555"
try = ["survival"]
(Catatan: Jika 172.18.0.1:25555 gagal terhubung saat pemain masuk, ganti dengan IP Wi-Fi aktif 10.80.0.75:25555. Salin juga isi berkas forwarding.secret dari folder Proxy TRPL ke berkas config/paper-global.yml milik TRPL Survival pada bagian proxies.velocity.secret dengan enabled: true).
Simpan berkas dan lakukan Restart pada Proxy TRPL.
Verifikasi: Tab Console pada Proxy TRPL menampilkan Listening on /0.0.0.0:25565, dan perintah sudo ss -tulnp | grep -E '25565|25555' di terminal menunjukkan kedua port berstatus LISTEN.

Verifikasi Pengecekan Port di status-monitor
Pastikan MC_PORT=25565 di ~/homelab/status-page/.env sudah terpasang dan muat ulang container monitoring jika baru saja mengubah main.py:

Bash
grep MC_PORT ~/homelab/status-page/.env
cd ~/homelab/status-page && docker compose up -d --build
Verifikasi: Muat ulang halaman portal [http://10.80.0.75](http://10.80.0.75), dashboard [http://10.80.0.75:8090](http://10.80.0.75:8090), atau ketik !mc di Discord—status server Minecraft berubah menjadi Online (0/20 Pemain).

saya belum mengubah sama sekali main.py

Karena main.py belum diubah sama sekali, layanan status-monitor masih memeriksa status Minecraft hanya ke host.docker.internal:25565 (MC_PORT=25565) dan mengarahkan perintah Discord (!logs, !power, !cmd) ke server urutan pertama di Pterodactyl (Proxy TRPL, bukan TRPL Survival).

Status Offline muncul karena saat ini belum ada proses yang mendengarkan koneksi di port 25565 (baik karena Proxy TRPL belum dinyalakan, port 19132 masih menjadi Primary Allocation, maupun velocity.toml masih memakai port bawaan 25577).

1. Periksa dan Aktifkan Port 25565 pada Proxy TRPL
Langkah ini tidak memerlukan perubahan pada main.py dan langsung membuat status Minecraft berubah menjadi Online:

Cek port yang aktif di terminal server Ubuntu:

Bash
sudo ss -tulnp | grep -E '25565|25555|25577'
Verifikasi: Jika baris 0.0.0.0:25565 dengan status LISTEN belum muncul, lanjutkan ke langkah berikutnya.

Pastikan 0.0.0.0:25565 menjadi Primary Allocation di Proxy TRPL:
Buka [http://10.80.0.75:8080](http://10.80.0.75:8080) → menu Servers → klik Proxy TRPL → tab Network. Jika label Primary masih menempel pada 0.0.0.0:19132, klik Make Primary pada baris 0.0.0.0:25565.
Verifikasi: Baris 0.0.0.0:25565 berstatus Primary dan 0.0.0.0:19132 berada di bawahnya sebagai alokasi tambahan.

Sesuaikan velocity.toml dan nyalakan Proxy TRPL:
Buka tab Files pada Proxy TRPL → edit velocity.toml → pastikan baris paling atas tertulis bind = "0.0.0.0:25565", simpan berkas, lalu klik Start atau Restart pada tab Console milik Proxy TRPL.
Verifikasi: Konsol Proxy TRPL menampilkan Listening on /0.0.0.0:25565, dan memuat ulang [http://10.80.0.75](http://10.80.0.75) atau [http://10.80.0.75:8090](http://10.80.0.75:8090) langsung mengubah status Minecraft menjadi Online.

2. Perbarui main.py Secara Utuh (Dukungan Multi-Server & CORS Portal)
Agar status-monitor dapat memeriksa status Minecraft lewat host.docker.internal maupun IP Wi-Fi aktif (10.80.0.75), mengizinkan telemetri live tampil di portal Nginx Proxy Manager (:80), serta memastikan perintah Discord (!logs, !power, !cmd) tetap mengarah ke TRPL Survival (bukan tertukar ke Proxy TRPL), timpa seluruh isi main.py dengan kode utuh berikut:

Buka dan kosongkan main.py menggunakan nano:

Bash
cd ~/homelab/status-page
nano main.py
(Tekan Ctrl + K berulang kali atau hapus isi lama, lalu tempel seluruh kode di bawah ini).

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

heal_cooldowns: dict[str, float] = {}
manually_stopped: set[str] = set()


def pick_target_server(servers: list, target: str = "survival") -> dict | None:
    """Memilih server utama (TRPL Survival) secara default, atau Proxy jika diminta."""
    if not servers:
        return None
    want_proxy = target.lower().strip() in ("proxy", "velocity", "bungee")
    for s in servers:
        is_proxy = any(k in s["name"].lower() for k in ("proxy", "velocity", "bungee"))
        if want_proxy and is_proxy:
            return s
        if not want_proxy and not is_proxy:
            return s
    return servers[0]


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

    if target in ("minecraft", "survival", "proxy"):
        cached_srvs = cache_data.get("payload", {}).get("servers", [])
        if not cached_srvs:
            fresh = await collect_all_data()
            cached_srvs = fresh.get("servers", [])
        srv_choice = "proxy" if target == "proxy" else "survival"
        chosen_srv = pick_target_server(cached_srvs, srv_choice)
        mc_uuid = chosen_srv.get("uuid", "") if chosen_srv else ""
        match = next((c["name"] for c in containers if mc_uuid and mc_uuid in c["name"]), None)
        if not match:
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
    embed.add_field(name="!logs [baris] [survival|proxy]", value="Tampilkan log konsol terakhir (default: 20 baris Survival)", inline=False)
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


@app.get("/api/logs")
async def api_logs(target: str = Query("minecraft"), lines: int = Query(35, ge=5, le=100)):
    return await get_container_logs(target=target, tail=lines)


@app.get("/")
async def index():
    return FileResponse("static/index.html")
Simpan berkas (Ctrl + O, Enter, Ctrl + X).

Bangun ulang container status-monitor:

Bash
docker compose up -d --build
Verifikasi: Perintah docker ps --filter name=status-monitor menampilkan status Up, dan halaman portal [http://10.80.0.75](http://10.80.0.75) serta dashboard [http://10.80.0.75:8090](http://10.80.0.75:8090) langsung membaca status server dengan benar.

bisakah saya mengubah tampilan status dan Homelab Gateway dengan menambahkan proxy bersanding dengan server survival? lalu pantau tps, penggunaan cpu, ram serta network. lalu bisakah hilangkan console logs saya agar lebih simple?

Tampilan Realtime Status Monitor (:8090) dan Homelab Gateway (:80) dapat diperbarui agar Proxy TRPL dan TRPL Survival tampil berdampingan dalam dua kolom sejajar dengan metrik TPS, CPU, RAM, dan Network (total MB + kecepatan KB/s), sekaligus menghapus bagian Live Console Logs agar antarmuka lebih ringkas.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 13 dari 151
FILE-INI          : part_013_dari_151.md
KATA-GLOBAL       : #48,181 s.d. #52,191 dari 650,101 kata
SHA256-ISI        : 79f7e52bf5bd
ID-KELUAR         : [BATAS-013]  --> cocokkan dengan ID-MASUK di awal part_014_dari_151.md
BERLANJUT-KE      : part_014_dari_151.md (dimulai di kata global #52,192)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... (total MB + kecepatan KB/s), sekaligus menghapus bagian Live Console Logs agar antarmuka lebih ringkas."
AWAL-BAGIAN-BARU  : "Bagian 1: Aktifkan Pembacaan TPS Realtime di TRPL Survival Karena protokol ping standar Minecraft tidak ..."
=============================================================== -->
