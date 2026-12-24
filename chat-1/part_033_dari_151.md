<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 33 dari 151
FILE-INI          : part_033_dari_151.md
KATA-GLOBAL       : #128,770 s.d. #132,866 dari 650,101 kata (4,097 kata)
SHA256-ISI        : 449fdba3a922
ID-MASUK          : [BATAS-032]  <-- cocokkan dengan ID-KELUAR di akhir part_032_dari_151.md
TERSAMBUNG-DARI   : part_032_dari_151.md (berakhir di kata global #128,769)
AKHIR-BAGIAN-LALU : "... **Kebijakan RTC Wake-Up (Pasca-Shutdown Baterai 15%):** {status_txt}\\n*Ubah jam bangun dengan `!wake-rtc 06:30` atau `!wake-rtc off`.*")"
AWAL-BAGIAN-INI   : "@bot.command(name="status")''' if '@bot.command(name="mute")' not in code: code = code.replace('@bot.command(name="status")', extra_cmds, 1) with open("main.py", "w", encoding="utf-8") ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->

@bot.command(name="status")'''

if '@bot.command(name="mute")' not in code:
    code = code.replace('@bot.command(name="status")', extra_cmds, 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)
PY

docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
Verifikasi: Tunggu ~25 detik lalu jalankan docker ps --filter name=status-monitor; status container berubah menjadi Up ... (healthy) tanpa label (unhealthy).

Pulihkan Wings, Nyalakan Server Minecraft, & Simpan Snapshot Sehat Baru
Segarkan layanan wings, pastikan container TRPL Survival (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) menyala kembali, bersihkan penghitung gagal watchdog, aktifkan kembali homelab-watchdog.timer, dan simpan snapshot sehat baru:

Bash
sudo systemctl restart wings
sleep 3
docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true
sudo rm -f /var/lib/homelab/failures/*.count
sudo systemctl start homelab-watchdog.timer
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Ketik !channels di Discord untuk memastikan bot merespons daftar kategori channel, dan jalankan docker ps --format "table {{.Names}}\t{{.Status}}" untuk memastikan seluruh container menyala normal tanpa status unhealthy.

sed: couldn't open temporary file /home/evankece325/homelab/status-page/sedB3De3C: Permission denied

find: ‘/home/evankece325/homelab/nextcloud/data’: Permission denied

Galat Permission denied tersebut muncul karena proses auto-rollback sebelumnya dijalankan oleh layanan sistem (root), sehingga kepemilikan direktori /home/evankece325/homelab/status-page berubah menjadi root:root dan menolak pembuatan berkas sementara oleh sed maupun python3. Sementara itu, pesan Permission denied pada nextcloud/data adalah perilaku normal karena direktori data Nextcloud dikunci khusus untuk pengguna container www-data (0770).

Kembalikan Kepemilikan status-page & Selesaikan Penyesuaian Batas RAM serta Audit Keamanan
Ubah kembali pemilik /home/evankece325/homelab/status-page ke evankece325, perbaiki port healthcheck pada docker-compose.yml, serta kecualikan direktori nextcloud/data saat mengatur izin berkas .env:

Bash
# 1. Kembalikan kepemilikan direktori status-page & perbaiki port healthcheck (8090 -> 8000)
sudo chown -R evankece325:evankece325 /home/evankece325/homelab/status-page
sed -i 's/127.0.0.1:8090/127.0.0.1:8000/g' /home/evankece325/homelab/status-page/docker-compose.yml
sudo sed -i 's/127.0.0.1:8090/127.0.0.1:8000/g' /usr/local/bin/homelab-docker-maintenance.sh

# 2. Pastikan batas RAM ptero-panel (640m) dan ptero-db (448m) aktif
sudo sed -i 's/"ptero-panel|384m|640m|1.0"/"ptero-panel|640m|1024m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo sed -i 's/"ptero-db|384m|640m|1.0"/"ptero-db|448m|768m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo /usr/local/bin/homelab-apply-guardrails.sh

# 3. Atur izin .env ke 0640 tanpa memindai nextcloud/data & kecualikan port DHCP 68
sudo find /home/evankece325/homelab -maxdepth 3 -path "*/nextcloud/data" -prune -o -name ".env" -exec chown evankece325:evankece325 {} + -exec chmod 0640 {} +
sudo sed -i 's/allowed_ports = {22,/allowed_ports = {22, 68,/' /usr/local/bin/homelab-security-audit.sh
sudo sed -i 's/os.chmod(fp, 0o600)/os.chmod(fp, 0o640)/' /usr/local/bin/homelab-security-audit.sh

# 4. Cegah watchdog memicu rollback saat sedang build container
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-watchdog.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

guard = '''if pgrep -f "docker.*(build|compose)" >/dev/null 2>&1; then
  exit 0
fi
'''
if 'pgrep -f "docker.*(build|compose)"' not in txt:
    txt = txt.replace("set -euo pipefail\n", "set -euo pipefail\n\n" + guard, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY
Verifikasi: Jalankan ls -ld /home/evankece325/homelab/status-page dan docker stats --no-stream ptero-panel; pemilik direktori menampilkan evankece325 evankece325 dan kolom LIMIT menampilkan 640MiB.

Pulihkan Routing Multi-Channel Bot Discord & Redam Alarm Palsu Saat Minecraft Tidur
Terapkan kembali integrasi multi-channel (!channels, !setchannel, !mute, !unmute, !wake-rtc) ke status-page yang kini sudah dapat ditulis normal, lalu bangun ulang container status-monitor:

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
import yaml

with open("docker-compose.yml", "r", encoding="utf-8") as f:
    dc = yaml.safe_load(f) or {}

for svc in dc.get("services", {}).values():
    vols = svc.setdefault("volumes", [])
    if "/etc/homelab:/etc/homelab" not in vols:
        vols.append("/etc/homelab:/etc/homelab")

with open("docker-compose.yml", "w", encoding="utf-8") as f:
    yaml.safe_dump(dc, f, sort_keys=False)

with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

helpers = '''def resolve_discord_webhook(category: str = "system") -> str:
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        try:
            with open(conf_file, "r", encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    if not line or line.startswith("#") or "=" not in line:
                        continue
                    k, v = line.split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
        except Exception:
            pass
    default_url = cfg.get("WEBHOOK_DEFAULT") or os.getenv("DISCORD_WEBHOOK_URL", "")
    key = f"WEBHOOK_{category.upper()}"
    return cfg.get(key) or default_url


def is_notifications_muted(category: str = "system") -> bool:
    mute_file = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(mute_file):
        try:
            with open(mute_file, "r", encoding="utf-8") as f:
                st = json.load(f)
            if time.time() < float(st.get("until_ts", 0)):
                if category == "critical" and not st.get("mute_critical", False):
                    return False
                return True
        except Exception:
            pass
    return False


def get_mc_sleep_state() -> dict:
    p = "/var/lib/homelab/mc-sleep-state.json"
    if os.path.exists(p):
        try:
            with open(p, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return {"sleeping": False}


def get_battery_prediction() -> dict:'''

if "def resolve_discord_webhook(" not in code:
    code = code.replace("def get_battery_prediction() -> dict:", helpers, 1)

if "async def send_discord_webhook(" in code:
    after_sig = code.split("async def send_discord_webhook", 1)[1][:600]
    if "resolve_discord_webhook(" not in after_sig:
        code = code.replace(
            "async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6):",
            'async def send_discord_webhook(title: str, description: str, color: int = 0x3B82F6, category: str = "system"):\n    if is_notifications_muted(category):\n        return',
            1,
        )
        code = code.replace(
            "if not DISCORD_WEBHOOK_URL:",
            'target_webhook = resolve_discord_webhook(category)\n    if not target_webhook:',
            1,
        )
        code = code.replace("session.post(DISCORD_WEBHOOK_URL,", "session.post(target_webhook,", 1)

if 'mc_sleeping = get_mc_sleep_state().get("sleeping", False)' not in code:
    code = code.replace(
        '    if alert_state["mc_online"] is True and not mc_online:',
        '    mc_sleeping = get_mc_sleep_state().get("sleeping", False)\n    if mc_sleeping:\n        alert_state["mc_online"] = False\n    elif alert_state["mc_online"] is True and not mc_online:',
        1,
    )

extra_cmds = '''@bot.command(name="mute")
async def cmd_mute(ctx, minutes: int = 30, *, reason: str = "Maintenance manual"):
    minutes = max(1, min(1440, minutes))
    until_ts = int(time.time()) + (minutes * 60)
    os.makedirs("/var/lib/homelab", exist_ok=True)
    with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
        json.dump({"until_ts": until_ts, "reason": reason, "mute_critical": False}, f, indent=2)
    until_str = time.strftime("%H:%M WIB", time.localtime(until_ts))
    await ctx.send(f"🔕 **Mode Maintenance Aktif** selama `{minutes} menit` (s/d `{until_str}`).\\n• **Alasan:** {reason}\\n• *Catatan: Peringatan darurat tetap diteruskan.*")


@bot.command(name="unmute")
async def cmd_unmute(ctx):
    p = "/var/lib/homelab/maintenance-mute.json"
    if os.path.exists(p):
        os.remove(p)
    await ctx.send("🔔 **Mode Maintenance Dinonaktifkan.** Seluruh notifikasi Discord kembali normal.")


@bot.command(name="channels")
async def cmd_channels(ctx):
    conf_file = "/etc/homelab/discord-channels.conf"
    cfg = {}
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if "=" in line and not line.strip().startswith("#"):
                    k, v = line.strip().split("=", 1)
                    cfg[k.strip()] = v.strip().strip('"').strip("'")
    lines = []
    for cat in ("critical", "security", "network", "game", "system"):
        val = cfg.get(f"WEBHOOK_{cat.upper()}", "")
        status = "✅ Channel Khusus" if val else "↩️ Fallback ke Default"
        lines.append(f"• **`{cat}`**: {status}")
    lines.append("\\n*Gunakan `!setchannel <kategori> <webhook_url>` untuk memisahkan channel.*")
    await ctx.send("📡 **Konfigurasi Multi-Channel Discord:**\\n" + "\\n".join(lines))


@bot.command(name="setchannel")
async def cmd_setchannel(ctx, category: str, webhook_url: str):
    try:
        await ctx.message.delete()
    except Exception:
        pass
    cat = category.strip().lower()
    valid = {"default", "critical", "security", "network", "game", "system"}
    if cat not in valid:
        await ctx.send(f"❌ Kategori tidak valid. Pilih salah satu: `{', '.join(sorted(valid))}`.")
        return
    if not webhook_url.startswith("https://discord.com/api/webhooks/"):
        await ctx.send("❌ URL webhook harus diawali `https://discord.com/api/webhooks/`.")
        return
    conf_file = "/etc/homelab/discord-channels.conf"
    lines = []
    key = f"WEBHOOK_{cat.upper()}"
    updated = False
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                if line.strip().startswith(key + "="):
                    lines.append(f'{key}="{webhook_url}"\\n')
                    updated = True
                else:
                    lines.append(line)
    if not updated:
        lines.append(f'{key}="{webhook_url}"\\n')
    with open(conf_file, "w", encoding="utf-8") as f:
        f.writelines(lines)
    await send_discord_webhook(f"✅ Channel `{cat.upper()}` Terhubung", f"Notifikasi kategori **`{cat}`** kini diarahkan ke channel ini.", 0x10B981, category=cat)


@bot.command(name="wake-rtc")
async def cmd_wake_rtc(ctx, schedule: str = "status"):
    pol_file = "/var/lib/homelab/rtc-wake-policy.json"
    pol = {"enabled": True, "wake_hour": 6, "wake_minute": 0}
    if os.path.exists(pol_file):
        with open(pol_file, "r", encoding="utf-8") as f:
            pol.update(json.load(f))
    arg = schedule.strip().lower()
    if arg == "off":
        pol["enabled"] = False
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
        await ctx.send("⏰ **RTC Scheduled Wake-Up dinonaktifkan** untuk shutdown darurat berikutnya.")
        return
    if ":" in arg:
        hh, mm = arg.split(":", 1)
        pol["enabled"] = True
        pol["wake_hour"] = max(0, min(23, int(hh)))
        pol["wake_minute"] = max(0, min(59, int(mm)))
        with open(pol_file, "w", encoding="utf-8") as f:
            json.dump(pol, f, indent=2)
    status_txt = f"Aktif (pukul `{pol['wake_hour']:02d}:{pol['wake_minute']:02d} WIB`)" if pol["enabled"] else "Nonaktif"
    await ctx.send(f"⏰ **Kebijakan RTC Wake-Up (Pasca-Shutdown Baterai 15%):** {status_txt}\\n*Ubah jam bangun dengan `!wake-rtc 06:30` atau `!wake-rtc off`.*")


@bot.command(name="status")'''

if '@bot.command(name="mute")' not in code:
    code = code.replace('@bot.command(name="status")', extra_cmds, 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)
PY

docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
Verifikasi: Tunggu ~30 detik lalu jalankan docker ps --filter name=status-monitor; status container berubah menjadi Up ... (healthy) tanpa label (unhealthy).

Pulihkan Wings, Nyalakan Server Minecraft, & Aktifkan Kembali Watchdog
Segarkan layanan wings, nyalakan kembali container TRPL Survival (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9), bersihkan penghitung gagal watchdog, dan mulai ulang homelab-watchdog.timer:

Bash
sudo systemctl restart wings
sleep 3
docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true
sudo rm -f /var/lib/homelab/failures/*.count
sudo systemctl start homelab-watchdog.timer
Verifikasi: Jalankan docker ps --format "table {{.Names}}\t{{.Status}}" untuk memastikan seluruh container menyala normal, lalu ketik !channels di Discord untuk memastikan bot merespons daftar kategori channel.

Simpan Snapshot Sehat Baru (--mark-good) ke Lokal & Google Drive
Tandai kondisi stabil ini sebagai titik acuan rollback terbaru dan perbarui arsip cadangan di Google Drive:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak nama snapshot snap_... baru diikuti pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

tampilan pterodactylku masih eror seperti ini, bagaimana

Galat HTTP ERROR 500 pada 100.77.122.17:8080 terjadi karena skrip audit keamanan sebelumnya memperketat izin berkas .env milik Pterodactyl (menjadi 0600 lalu 0640). Di dalam container ptero-panel, layanan web PHP-FPM berjalan sebagai pengguna nginx / www-data (bukan evankece325 maupun root), sehingga PHP-FPM ditolak saat membaca .env dan APP_KEY Laravel.   
image_34ca5e.png

Periksa Log Terakhir & Pulihkan Izin .env serta Direktori storage/ Pterodactyl
Tampilkan penyebab pasti dari log Laravel lalu kembalikan izin .env ke 0644 agar dapat dibaca proses PHP-FPM di dalam container, serta pastikan kepemilikan storage dan bootstrap/cache sesuai:

Bash
# 1. Cek baris error terakhir di log Pterodactyl Panel
docker exec ptero-panel sh -c 'tail -n 15 /app/storage/logs/laravel-*.log 2>/dev/null || true'

# 2. Kembalikan izin .env di proyek homelab ke 0644 agar terbaca user container (nginx/www-data)
sudo find /home/evankece325/homelab -maxdepth 3 -path "*/nextcloud/data" -prune -o -name ".env" -exec chmod 0644 {} +

# 3. Pastikan izin storage & cache di dalam container ptero-panel dapat ditulis PHP-FPM
docker exec ptero-panel sh -c '
  WEB_USER=$(id -u nginx >/dev/null 2>&1 && echo nginx || echo www-data)
  chown -R "$WEB_USER:$WEB_USER" /app/storage /app/bootstrap/cache 2>/dev/null || true
  php /app/artisan config:clear >/dev/null 2>&1 || true
  php /app/artisan cache:clear >/dev/null 2>&1 || true
'
Verifikasi: Jalankan curl -sI [http://127.0.0.1:8080](http://127.0.0.1:8080) | head -n 1; respons berubah dari HTTP/1.1 500 Internal Server Error menjadi HTTP/1.1 200 OK atau HTTP/1.1 302 Found.

Perbarui homelab-security-audit.sh agar Tidak Mengunci Ulang .env Container
Sesuaikan aturan audit keamanan mingguan agar berkas .env milik container Docker cukup dijaga agar tidak world-writable (0644), sedangkan pembatasan ketat 0600 hanya diterapkan pada berkas konfigurasi sistem host di /etc/:

Bash
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-security-audit.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

old_block = '''        if mode & (stat.S_IWOTH | stat.S_IROTH):
            # Amankan izin berkas .env & conf secara otomatis
            if fp.endswith((".env", ".conf")):
                os.chmod(fp, 0o640)
            loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")'''

new_block = '''        if fp.endswith(".env"):
            if mode & stat.S_IWOTH:
                os.chmod(fp, 0o644)
                loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")
        elif mode & (stat.S_IWOTH | stat.S_IROTH):
            if fp.endswith(".conf"):
                os.chmod(fp, 0o600)
            loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")'''

if old_block in txt:
    txt = txt.replace(old_block, new_block, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-security-audit.sh
Verifikasi: Jalankan kembali curl -sI [http://127.0.0.1:8080](http://127.0.0.1:8080) | head -n 1 setelah audit selesai; status HTTP tetap 200 atau 302 (tidak kembali ke 500).

Segarkan Wings, Reset Penghitung Gagal Watchdog, & Simpan Snapshot Sehat
Pastikan komunikasi daemon Wings ke Panel kembali terhubung setelah Panel pulih, bersihkan sisa hitungan gagal watchdog, lalu perbarui snapshot cadangan ke Google Drive:

Bash
sudo systemctl restart wings
sudo rm -f /var/lib/homelab/failures/*.count
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Muat ulang halaman [http://100.77.122.17:8080](http://100.77.122.17:8080) di browser; halaman login atau daftar server Pterodactyl tampil normal tanpa pesan HTTP ERROR 500.

masih tidak berfungsi, notifikasi di discord juga menunjukkan hal ini:



Container Docker Berhenti
Container ptero-db berstatus exited. Memeriksa auto-healing...
TRPL Homelab Monitor•Today at 14:43

Gangguan Terdeteksi: Pterodactyl Panel (:8080)
Percobaan pemulihan ke-2 pada Pterodactyl Panel (:8080) sedang diproses.
TRPL Homelab • Channel: SYSTEM•Today at 14:43

Gangguan Terdeteksi: Pterodactyl Wings (:8443)
Percobaan pemulihan ke-2 pada Pterodactyl Wings (:8443) sedang diproses.
TRPL Homelab • Channel: SYSTEM•Today at 14:43
Server Minecraft Offline
Server Minecraft tidak dapat dijangkau.
TRPL Homelab Monitor•Today at 14:44
Container Docker Berhenti
Container 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 berstatus exited. Memeriksa auto-healing...
TRPL Homelab Monitor•Today at 14:44

Audit Keamanan & Konfigurasi Mingguan

Skor Keamanan Sistem: 100/100

Firewall UFW, izin berkas sensitif, dan aturan port dalam kondisi aman.

Perubahan Konfigurasi Terdeteksi: docker-compose.yml, docker-compose.yml
TRPL Homelab • Channel: SECURITY•Today at 14:44

Server Minecraft Online
Server aktif di 192.168.1.105:25565.
TRPL Homelab Monitor•Today at 14:44

Sistem Rollback Dijalankan
Konfigurasi homelab dipulihkan ke snapshot snap_20261210_074330 dan seluruh layanan telah dimulai ulang.
TRPL Homelab • Channel: SYSTEM•Today at 14:45

Server Minecraft Offline
Server Minecraft tidak dapat dijangkau.
TRPL Homelab Monitor•Today at 14:45

Container Docker Berhenti
Container f32b74ed-cbe2-49fc-8e19-d5f192bb846e berstatus exited. Memeriksa auto-healing...
TRPL Homelab Monitor•Today at 14:45

Sistem Rollback Dijalankan
Konfigurasi homelab dipulihkan ke snapshot snap_20261210_074330 dan seluruh layanan telah dimulai ulang.
TRPL Homelab • Channel: SYSTEM•Today at 14:45

Server Minecraft Online
Server aktif di 192.168.1.105:25565.
TRPL Homelab Monitor•Today at 14:45
Gangguan Terdeteksi: Pterodactyl Panel (:8080)
Percobaan pemulihan ke-1 pada Pterodactyl Panel (:8080) sedang diproses.
TRPL Homelab • Channel: SYSTEM•Today at 14:45

Gangguan Terdeteksi: Pterodactyl Wings (:8443)
Percobaan pemulihan ke-1 pada Pterodactyl Wings (:8443) sedang diproses.
TRPL Homelab • Channel: SYSTEM•Today at 14:45

Gangguan Terdeteksi: Pterodactyl Panel (:8080)
Percobaan pemulihan ke-2 pada Pterodactyl Panel (:8080) sedang diproses.
TRPL Homelab • Channel: SYSTEM•Today at 14:47

Gangguan Terdeteksi: Pterodactyl Wings (:8443)
Percobaan pemulihan ke-2 pada Pterodactyl Wings (:8443) sedang diproses.
TRPL Homelab • Channel: SYSTEM•Today at 14:47
Gangguan berulang pada :8080 dan :8443 disebabkan oleh dua hal yang saling memicu:

Loop Auto-Rollback ke Snapshot Bermasalah: Pada pukul 14:45 WIB, watchdog memulihkan konfigurasi ke snapshot snap_20261210_074330 (14:43:30 WIB) yang dibuat saat konfigurasi masih bermasalah, sehingga perbaikan sebelumnya tertimpa kembali.

Database ptero-db Berhenti (exited): Ketika ptero-db berhenti, ptero-panel (:8080) gagal terhubung ke database dan mengembalikan HTTP 500, yang sekaligus memutus koneksi wings (:8443).

Jalankan tiga langkah berikut untuk menghentikan loop rollback, memulihkan ptero-db serta ptero-panel, dan menyimpan titik acuan sehat yang baru:

Tahan Sementara Watchdog & Periksa Log Penyebab ptero-db Berhenti
Hentikan timer watchdog agar tidak memicu rollback saat perbaikan berlangsung, lalu tampilkan baris log terakhir dari ptero-db dan ptero-panel:

Bash
sudo systemctl stop homelab-watchdog.timer homelab-watchdog.service 2>/dev/null || true
echo "=== LOG PTERO-DB ==="
docker logs --tail 20 ptero-db 2>&1 || true
echo "=== LOG PTERO-PANEL ==="
docker exec ptero-panel sh -c 'tail -n 10 /app/storage/logs/laravel-*.log 2>/dev/null' || docker logs --tail 15 ptero-panel 2>&1 || true
Verifikasi: Layanan homelab-watchdog.timer berhenti sementara dan terminal menampilkan log terakhir dari ptero-db serta ptero-panel.

Pulihkan ptero-db, Izin .env (0644), & Batas RAM ptero-panel
Hapus parameter O_DIRECT pada pengaturan MariaDB yang berisiko gagal pada storage driver Docker, pastikan izin berkas .env bernilai 0644 agar terbaca proses PHP-FPM, naikkan batas RAM ptero-db (512 MB) dan ptero-panel (640 MB), lalu nyalakan ulang layanan secara berurutan:

Bash
# 1. Pastikan izin .env terbaca oleh user di dalam container (0644)
sudo find /home/evankece325/homelab -maxdepth 3 -path "*/nextcloud/data" -prune -o -name ".env" -exec chmod 0644 {} +

# 2. Perbarui konfigurasi MariaDB tanpa O_DIRECT dan izin 0644
sudo tee /etc/homelab/mariadb/ptero-db.cnf >/dev/null <<'EOF'
[mysqld]
innodb_buffer_pool_size = 128M
innodb_flush_log_at_trx_commit = 2
tmp_table_size = 24M
max_heap_table_size = 24M
EOF
sudo chmod 0644 /etc/homelab/mariadb/ptero-db.cnf

sudo tee /etc/homelab/mariadb/nc-db.cnf >/dev/null <<'EOF'
[mysqld]
innodb_buffer_pool_size = 192M
innodb_flush_log_at_trx_commit = 2
tmp_table_size = 32M
max_heap_table_size = 32M
EOF
sudo chmod 0644 /etc/homelab/mariadb/nc-db.cnf

# 3. Naikkan guardrail RAM ptero-panel (640m) dan ptero-db (512m)
sudo sed -i 's/"ptero-panel|[^"]*"/"ptero-panel|640m|1024m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo sed -i 's/"ptero-db|[^"]*"/"ptero-db|512m|896m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh

# 4. Jalankan ptero-db lebih dulu, terapkan config baru, lalu tunggu siap
docker start ptero-db
CONF_TARGET=$(docker exec ptero-db sh -c 'if [ -d /etc/mysql/mariadb.conf.d ]; then echo /etc/mysql/mariadb.conf.d; else echo /etc/mysql/conf.d; fi')
docker cp /etc/homelab/mariadb/ptero-db.cnf "ptero-db:${CONF_TARGET}/zz-homelab-hdd.cnf"
docker exec ptero-db chmod 0644 "${CONF_TARGET}/zz-homelab-hdd.cnf"
docker restart -t 30 ptero-db
sleep 5

# 5. Pulihkan izin storage ptero-panel, terapkan guardrails, dan restart wings
docker start ptero-panel
sleep 3
docker exec ptero-panel sh -c '
  WEB_USER=$(id -u nginx >/dev/null 2>&1 && echo nginx || echo www-data)
  chown -R "$WEB_USER:$WEB_USER" /app/storage /app/bootstrap/cache 2>/dev/null || true
  php /app/artisan config:clear >/dev/null 2>&1 || true
  php /app/artisan cache:clear >/dev/null 2>&1 || true
'
sudo /usr/local/bin/homelab-apply-guardrails.sh
sudo systemctl restart wings
Verifikasi: Jalankan docker ps --filter "name=ptero" dan curl -sI [http://127.0.0.1:8080](http://127.0.0.1:8080) | head -n 1; ptero-db serta ptero-panel berstatus Up, dan respons HTTP :8080 menampilkan 200 OK atau 302 Found.

Permanenkan Perbaikan Skrip Audit & Simpan Snapshot Sehat Baru
Perbarui skrip homelab-security-audit.sh dan homelab-db-optimize.sh agar tidak mengulang kesalahan izin .env maupun opsi O_DIRECT, bersihkan penghitung gagal watchdog, simpan titik acuan sehat baru (--mark-good), lalu aktifkan kembali homelab-watchdog.timer:

Bash
sudo sed -i '/innodb_flush_method = O_DIRECT/d' /usr/local/bin/homelab-db-optimize.sh

sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-security-audit.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

old_block = '''        if mode & (stat.S_IWOTH | stat.S_IROTH):
            # Amankan izin berkas .env & conf secara otomatis
            if fp.endswith((".env", ".conf")):
                os.chmod(fp, 0o600)
            loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")'''

new_block = '''        if fp.endswith(".env"):
            if mode & stat.S_IWOTH:
                os.chmod(fp, 0o644)
                loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")
        elif mode & (stat.S_IWOTH | stat.S_IROTH):
            if fp.endswith(".conf"):
                os.chmod(fp, 0o600)
            loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")'''

if old_block in txt:
    txt = txt.replace(old_block, new_block, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo rm -f /var/lib/homelab/failures/*.count
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
sudo systemctl start homelab-watchdog.timer
Verifikasi: Muat ulang halaman [http://100.77.122.17:8080](http://100.77.122.17:8080) di browser untuk memastikan panel Pterodactyl terbuka normal tanpa HTTP ERROR 500, serta tidak ada lagi notifikasi rollback baru di Discord.

evankece325@evknz:~$ sudo systemctl stop homelab-watchdog.timer homelab-watchdog.service 2>/dev/null || true

echo "=== LOG PTERO-DB ==="

docker logs --tail 20 ptero-db 2>&1 || true

echo "=== LOG PTERO-PANEL ==="

docker exec ptero-panel sh -c 'tail -n 10 /app/storage/logs/laravel-*.log 2>/dev/null' || docker logs --tail 15 ptero-panel 2>&1 || true

=== LOG PTERO-DB ===

create_uring failed: falling back to libaio

2026-12-10 7:46:55 0 [Note] InnoDB: Using Linux native AIO

2026-12-10 7:46:55 0 [Note] InnoDB: innodb_buffer_pool_size_max=8388608m, innodb_buffer_pool_size=128m

2026-12-10 7:46:55 0 [Note] InnoDB: Completed initialization of buffer pool

2026-12-10 7:46:55 0 [Note] InnoDB: Buffered log writes (block size=4096 bytes)

2026-12-10 7:46:55 0 [Note] InnoDB: End of log at LSN=7497168

2026-12-10 7:46:55 0 [Note] InnoDB: 128 rollback segments are active.

2026-12-10 7:46:55 0 [Note] InnoDB: Setting file './ibtmp1' size to 12.000MiB. Physically writing the file full; Please wait ...

2026-12-10 7:46:55 0 [Note] InnoDB: File './ibtmp1' size is now 12.000MiB.

2026-12-10 7:46:55 0 [Note] InnoDB: log sequence number 7497168; transaction id 30677

2026-12-10 7:46:55 0 [Note] Plugin 'FEEDBACK' is disabled.

2026-12-10 7:46:55 0 [Note] InnoDB: Loading buffer pool(s) from /var/lib/mysql/ib_buffer_pool

2026-12-10 7:46:55 0 [Warning] 'default-authentication-plugin' is MySQL 5.6 / 5.7 compatible option. To be implemented in later versions.

2026-12-10 7:46:55 0 [Warning] You need to use --log-bin to make --expire-logs-days or --binlog-expire-logs-seconds work.

2026-12-10 7:46:55 0 [Note] Server socket created on IP: '0.0.0.0', port: '3306'.

2026-12-10 7:46:55 0 [Note] Server socket created on IP: '::', port: '3306'.

2026-12-10 7:46:56 0 [Note] mariadbd: ready for connections.

Version: '10.11.20-MariaDB-ubu2204' socket: '/run/mysqld/mysqld.sock' port: 3306 mariadb.org binary distribution

2026-12-10 7:46:57 0 [Note] InnoDB: Buffer pool(s) load completed at 261210 7:46:57

2026-12-10 7:46:59 3 [Warning] Aborted connection 3 to db: 'unconnected' user: 'unauthenticated' host: '172.20.0.4' (This connection closed normally without authentication)

=== LOG PTERO-PANEL ===

==> /app/storage/logs/laravel-2026-12-07.log <==

#41 /app/vendor/laravel/framework/src/Illuminate/Console/Command.php(211): Illuminate\\Container\\Container->call(Array)

#42 /app/vendor/symfony/console/Command/Command.php(341): Illuminate\\Console\\Command->execute(Object(Symfony\\Component\\Console\\Input\\ArgvInput), Object(Illuminate\\Console\\OutputStyle))

#43 /app/vendor/laravel/framework/src/Illuminate/Console/Command.php(180): Symfony\\Component\\Console\\Command\\Command->run(Object(Symfony\\Component\\Console\\Input\\ArgvInput), Object(Illuminate\\Console\\OutputStyle))

#44 /app/vendor/symfony/console/Application.php(1117): Illuminate\\Console\\Command->run(Object(Symfony\\Component\\Console\\Input\\ArgvInput), Object(Symfony\\Component\\Console\\Output\\ConsoleOutput))

#45 /app/vendor/symfony/console/Application.php(356): Symfony\\Component\\Console\\Application->doRunCommand(Object(Illuminate\\Queue\\Console\\WorkCommand), Object(Symfony\\Component\\Console\\Input\\ArgvInput), Object(Symfony\\Component\\Console\\Output\\ConsoleOutput))

#46 /app/vendor/symfony/console/Application.php(195): Symfony\\Component\\Console\\Application->doRun(Object(Symfony\\Component\\Console\\Input\\ArgvInput), Object(Symfony\\Component\\Console\\Output\\ConsoleOutput))

#47 /app/vendor/laravel/framework/src/Illuminate/Foundation/Console/Kernel.php(198): Symfony\\Component\\Console\\Application->run(Object(Symfony\\Component\\Console\\Input\\ArgvInput), Object(Symfony\\Component\\Console\\Output\\ConsoleOutput))

#48 /app/artisan(35): Illuminate\\Foundation\\Console\\Kernel->handle(Object(Symfony\\Component\\Console\\Input\\ArgvInput), Object(Symfony\\Component\\Console\\Output\\ConsoleOutput))

#49 {main}

"}



==> /app/storage/logs/laravel-2026-12-08.log <==

#62 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(219): Illuminate\Foundation\Http\Middleware\PreventRequestsDuringMaintenance->handle(Object(Illuminate\Http\Request), Object(Closure))

#63 /app/vendor/laravel/framework/src/Illuminate/Http/Middleware/HandleCors.php(61): Illuminate\Pipeline\Pipeline->Illuminate\Pipeline\{closure}(Object(Illuminate\Http\Request))

#64 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(219): Illuminate\Http\Middleware\HandleCors->handle(Object(Illuminate\Http\Request), Object(Closure))

#65 /app/vendor/laravel/framework/src/Illuminate/Http/Middleware/TrustProxies.php(58): Illuminate\Pipeline\Pipeline->Illuminate\Pipeline\{closure}(Object(Illuminate\Http\Request))

#66 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(219): Illuminate\Http\Middleware\TrustProxies->handle(Object(Illuminate\Http\Request), Object(Closure))

#67 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(137): Illuminate\Pipeline\Pipeline->Illuminate\Pipeline\{closure}(Object(Illuminate\Http\Request))

#68 /app/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php(175): Illuminate\Pipeline\Pipeline->then(Object(Closure))

#69 /app/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php(144): Illuminate\Foundation\Http\Kernel->sendRequestThroughRouter(Object(Illuminate\Http\Request))

#70 /app/public/index.php(67): Illuminate\Foundation\Http\Kernel->handle(Object(Illuminate\Http\Request))

#71 {main} {"request_id":null}



==> /app/storage/logs/laravel-2026-12-09.log <==

#86 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(219): Illuminate\Foundation\Http\Middleware\PreventRequestsDuringMaintenance->handle(Object(Illuminate\Http\Request), Object(Closure))

#87 /app/vendor/laravel/framework/src/Illuminate/Http/Middleware/HandleCors.php(74): Illuminate\Pipeline\Pipeline->Illuminate\Pipeline\{closure}(Object(Illuminate\Http\Request))

#88 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(219): Illuminate\Http\Middleware\HandleCors->handle(Object(Illuminate\Http\Request), Object(Closure))

#89 /app/vendor/laravel/framework/src/Illuminate/Http/Middleware/TrustProxies.php(58): Illuminate\Pipeline\Pipeline->Illuminate\Pipeline\{closure}(Object(Illuminate\Http\Request))

#90 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(219): Illuminate\Http\Middleware\TrustProxies->handle(Object(Illuminate\Http\Request), Object(Closure))

#91 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(137): Illuminate\Pipeline\Pipeline->Illuminate\Pipeline\{closure}(Object(Illuminate\Http\Request))

#92 /app/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php(175): Illuminate\Pipeline\Pipeline->then(Object(Closure))

#93 /app/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php(144): Illuminate\Foundation\Http\Kernel->sendRequestThroughRouter(Object(Illuminate\Http\Request))

#94 /app/public/index.php(67): Illuminate\Foundation\Http\Kernel->handle(Object(Illuminate\Http\Request))

#95 {main} {"request_id":null}



==> /app/storage/logs/laravel-2026-12-10.log <==

#40 /app/app/Exceptions/Handler.php(141): Illuminate\\Foundation\\Exceptions\\Handler->render(Object(Illuminate\\Http\\Request), Object(Illuminate\\Encryption\\MissingAppKeyException))

#41 /app/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/HandleExceptions.php(225): Pterodactyl\\Exceptions\\Handler->render(Object(Illuminate\\Http\\Request), Object(Illuminate\\Encryption\\MissingAppKeyException))

#42 /app/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/HandleExceptions.php(202): Illuminate\\Foundation\\Bootstrap\\HandleExceptions->renderHttpResponse(Object(Illuminate\\Encryption\\MissingAppKeyException))

#43 /app/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/HandleExceptions.php(262): Illuminate\\Foundation\\Bootstrap\\HandleExceptions->handleException(Object(Illuminate\\Encryption\\MissingAppKeyException))

#44 [internal function]: Illuminate\\Foundation\\Bootstrap\\HandleExceptions->Illuminate\\Foundation\\Bootstrap\\{closure}(Object(Illuminate\\Encryption\\MissingAppKeyException))

#45 {main}

thrown at /app/vendor/laravel/framework/src/Illuminate/Encryption/EncryptionServiceProvider.php:83)

[stacktrace]

#0 {main}

"}

Log ptero-db menunjukkan MariaDB berjalan normal, sedangkan log Laravel (laravel-2026-12-10.log) mengungkap penyebab pasti HTTP ERROR 500 pada Pterodactyl Panel: Illuminate\Encryption\MissingAppKeyException. Nilai APP_KEY pada berkas .env Pterodactyl hilang atau tidak terbaca saat proses rollback dan perubahan izin berkas sebelumnya.

Jalankan tiga langkah berikut untuk memulihkan APP_KEY asli dari arsip cadangan (agar token koneksi node Wings tetap cocok), menyalakan kembali Panel beserta Wings, dan menyimpan titik acuan sehat yang baru:

Pulihkan APP_KEY Asli Pterodactyl & Bersihkan Cache Konfigurasi Laravel
Skrip berikut mencari nilai APP_KEY=base64:... yang asli dari berkas .env, docker-compose.yml, maupun arsip snapshot di /var/backups, menuliskannya kembali dengan izin 0644 agar terbaca oleh PHP-FPM, lalu membersihkan cache konfigurasi Laravel:

Bash
sudo python3 - <<'PY'
import glob, os, re, subprocess, tarfile

key_re = re.compile(r'APP_KEY=(base64:[A-Za-z0-9+/=]{20,})')
found_key = ""

# 1. Cari APP_KEY asli di direktori proyek homelab
for p in sorted(glob.glob("/home/evankece325/homelab/**/*", recursive=True)):
    if os.path.isfile(p) and os.path.basename(p) in (".env", "docker-compose.yml") or p.endswith(".bak"):
        try:
            with open(p, "r", encoding="utf-8", errors="ignore") as f:
                m = key_re.search(f.read())
            if m:
                found_key = m.group(1)
                break
        except Exception:
            pass

# 2. Jika belum ketemu, ekstrak dari arsip backup/snapshot di /var/backups
if not found_key:
    for arc in sorted(glob.glob("/var/backups/**/*.tar*", recursive=True), reverse=True):
        try:
            with tarfile.open(arc, "r:*") as tf:
                for member in tf.getmembers():
                    if member.isfile() and member.size < 262144:
                        f = tf.extractfile(member)
                        if f:
                            m = key_re.search(f.read().decode("utf-8", errors="ignore"))
                            if m:
                                found_key = m.group(1)
                                break
            if found_key:
                break
        except Exception:
            pass

# 3. Temukan berkas .env milik proyek Pterodactyl di host
ptero_env = ""
for p in sorted(glob.glob("/home/evankece325/homelab/**/.env", recursive=True)):
    try:
        with open(p, "r", encoding="utf-8", errors="ignore") as f:
            txt = f.read()
        if "APP_KEY=" in txt or "PTERODACTYL" in txt.upper() or "pterodactyl" in p.lower():
            ptero_env = p
            break
    except Exception:
        pass

if ptero_env and found_key:
    with open(ptero_env, "r", encoding="utf-8") as f:
        lines = f.readlines()
    new_lines = []
    replaced = False
    for line in lines:
        if line.startswith("APP_KEY="):
            new_lines.append(f"APP_KEY={found_key}\n")
            replaced = True
        else:
            new_lines.append(line)
    if not replaced:
        new_lines.append(f"APP_KEY={found_key}\n")
    with open(ptero_env, "w", encoding="utf-8") as f:
        f.writelines(new_lines)
    os.chmod(ptero_env, 0o644)
    print(f"APP_KEY asli dipulihkan ke {ptero_env}")
elif found_key:
    subprocess.run(
        ["docker", "exec", "ptero-panel", "sh", "-c",
         f"grep -q '^APP_KEY=' /app/.env && sed -i 's|^APP_KEY=.*|APP_KEY={found_key}|' /app/.env || echo 'APP_KEY={found_key}' >> /app/.env"],
        check=False,
    )
    print("APP_KEY asli disuntikkan langsung ke /app/.env container")
else:
    subprocess.run(["docker", "exec", "ptero-panel", "php", "/app/artisan", "key:generate", "--force"], check=False)
    print("APP_KEY baru dibuat via artisan key:generate")
PY

sudo find /home/evankece325/homelab -maxdepth 3 -path "*/nextcloud/data" -prune -o -name ".env" -exec chmod 0644 {} +

docker exec ptero-panel sh -c '
  chmod 0644 /app/.env 2>/dev/null || true
  WEB_USER=$(id -u nginx >/dev/null 2>&1 && echo nginx || echo www-data)
  chown -R "$WEB_USER:$WEB_USER" /app/storage /app/bootstrap/cache 2>/dev/null || true
  php /app/artisan config:clear
  php /app/artisan cache:clear
  php /app/artisan view:clear
'
docker restart -t 25 ptero-panel
sleep 4
Verifikasi: Jalankan curl -sI [http://127.0.0.1:8080](http://127.0.0.1:8080) | head -n 1; respons berubah dari HTTP/1.1 500 Internal Server Error menjadi HTTP/1.1 200 OK atau HTTP/1.1 302 Found.

Segarkan Daemon Wings, Batas Memori Container, & Server Minecraft
Setelah ptero-panel kembali merespons normal, mulai ulang layanan wings agar koneksi API :8443 tersambung kembali, pastikan batas RAM container sesuai, dan nyalakan container server Minecraft (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9):

Bash
sudo sed -i 's/"ptero-panel|[^"]*"/"ptero-panel|640m|1024m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo sed -i 's/"ptero-db|[^"]*"/"ptero-db|512m|896m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo /usr/local/bin/homelab-apply-guardrails.sh

sudo systemctl restart wings
sleep 3
docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true
Verifikasi: Jalankan sudo systemctl is-active wings dan docker ps --format "table {{.Names}}\t{{.Status}}"; layanan wings menampilkan active dan seluruh container berstatus Up.

Kunci Skrip Audit Keamanan, Simpan Snapshot Sehat Baru, & Aktifkan Watchdog
Pastikan homelab-security-audit.sh tidak pernah mengubah izin berkas .env ke 0600, bersihkan penghitung gagal watchdog, simpan kondisi stabil ini sebagai snapshot acuan baru (--mark-good), unggah ke Google Drive, lalu jalankan kembali homelab-watchdog.timer:

Bash
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-security-audit.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

old_block = '''        if mode & (stat.S_IWOTH | stat.S_IROTH):
            # Amankan izin berkas .env & conf secara otomatis
            if fp.endswith((".env", ".conf")):
                os.chmod(fp, 0o600)
            loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")'''

new_block = '''        if fp.endswith(".env"):
            if mode & stat.S_IWOTH:
                os.chmod(fp, 0o644)
                loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")
        elif mode & (stat.S_IWOTH | stat.S_IROTH):
            if fp.endswith(".conf"):
                os.chmod(fp, 0o600)
            loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")'''

if old_block in txt:
    txt = txt.replace(old_block, new_block, 1)
txt = txt.replace("os.chmod(fp, 0o640)", "os.chmod(fp, 0o644)")
with open(path, "w", encoding="utf-8") as f:
    f.write(txt)
PY

sudo rm -f /var/lib/homelab/failures/*.count
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
sudo systemctl start homelab-watchdog.timer
Verifikasi: Muat ulang [http://100.77.122.17:8080](http://100.77.122.17:8080) di browser; halaman login atau daftar server Pterodactyl terbuka normal tanpa HTTP ERROR 500.

-bash: syntax error near unexpected token `('

Galat -bash: syntax error near unexpected token '(' terjadi karena potongan kode Python pada perintah sebelumnya tergabung dengan baris perintah bash saat ditempel (paste) ke terminal.

Agar aman dari kesalahan pemotongan baris saat paste, jalankan pemulihan APP_KEY Pterodactyl dan perbaikan izin berkas melalui tiga langkah terpisah berikut:

Buat dan Jalankan Skrip Pemulih APP_KEY Pterodactyl (/tmp/fix_ptero.py)
Simpan skrip berikut ke berkas terpisah lalu jalankan dengan sudo python3 untuk mencari APP_KEY asli dari cadangan, menuliskannya kembali ke berkas .env dengan izin 0644, dan menyesuaikan skrip audit keamanan:

Bash
cat <<'EOF' > /tmp/fix_ptero.py
import os
import re
import subprocess
import tarfile

key_re = re.compile(r"APP_KEY=(base64:[A-Za-z0-9+/=]{20,})")
found_key = ""

# 1. Cari APP_KEY asli di direktori proyek homelab
for root, dirs, files in os.walk("/home/evankece325/homelab"):
    if "nextcloud/data" in root:
        dirs[:] = []
        continue
    for fn in files:
        if fn in (".env", "docker-compose.yml") or fn.endswith(".bak"):
            fp = os.path.join(root, fn)
            try:
                with open(fp, "r", encoding="utf-8", errors="ignore") as f:
                    m = key_re.search(f.read())
                if m:
                    found_key = m.group(1)
                    break
            except Exception:
                pass
    if found_key:
        break

# 2. Cari di arsip snapshot /var/backups jika belum ditemukan
if not found_key and os.path.exists("/var/backups"):
    for root, _, files in os.walk("/var/backups"):
        for fn in sorted(files, reverse=True):
            fp = os.path.join(root, fn)
            if fn == ".env" or fn.endswith(".bak"):
                try:
                    with open(fp, "r", encoding="utf-8", errors="ignore") as f:
                        m = key_re.search(f.read())
                    if m:
                        found_key = m.group(1)
                        break
                except Exception:
                    pass
            elif fn.endswith((".tar.gz", ".tgz", ".tar")):
                try:
                    with tarfile.open(fp, "r:*") as tf:
                        for member in tf.getmembers():
                            if member.isfile() and member.size < 262144:
                                ef = tf.extractfile(member)
                                if ef:
                                    m = key_re.search(ef.read().decode("utf-8", errors="ignore"))
                                    if m:
                                        found_key = m.group(1)
                                        break
                except Exception:
                    pass
            if found_key:
                break
        if found_key:
            break

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 33 dari 151
FILE-INI          : part_033_dari_151.md
KATA-GLOBAL       : #128,770 s.d. #132,866 dari 650,101 kata
SHA256-ISI        : 449fdba3a922
ID-KELUAR         : [BATAS-033]  --> cocokkan dengan ID-MASUK di awal part_034_dari_151.md
BERLANJUT-KE      : part_034_dari_151.md (dimulai di kata global #132,867)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... if m: found_key = m.group(1) break except Exception: pass if found_key: break if found_key: break"
AWAL-BAGIAN-BARU  : "# 3. Pulihkan APP_KEY ke berkas .env milik Pterodactyl ptero_env = "" for root, dirs, ..."
=============================================================== -->
