<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 35 dari 151
FILE-INI          : part_035_dari_151.md
KATA-GLOBAL       : #136,879 s.d. #140,894 dari 650,101 kata (4,016 kata)
SHA256-ISI        : 129f052f66b0
ID-MASUK          : [BATAS-034]  <-- cocokkan dengan ID-KELUAR di akhir part_034_dari_151.md
TERSAMBUNG-DARI   : part_034_dari_151.md (berakhir di kata global #136,878)
AKHIR-BAGIAN-LALU : "... 1)) avail = mem.get("MemAvailable", 0) ram_pct = round(((total - avail) / total) * 100.0, 1)"
AWAL-BAGIAN-INI   : "zram_mb = 0.0 try: with open("/sys/block/zram0/mm_stat", "r", encoding="utf-8") as f: parts = [int(x) for x ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    zram_mb = 0.0
    try:
        with open("/sys/block/zram0/mm_stat", "r", encoding="utf-8") as f:
            parts = [int(x) for x in f.read().split()]
        zram_mb = round(parts[1] / (1024 ** 2), 1)
    except Exception:
        pass
    return ram_pct, zram_mb


def main():
    os.makedirs(os.path.dirname(DB_PATH), exist_ok=True)
    now_ts = int(time.time())

    cpu_pct = get_cpu_pct()
    ram_pct, zram_mb = get_ram_and_zram()
    io_st = read_json("/var/lib/homelab/iowait-state.json")
    th_st = read_json("/var/lib/homelab/cpu-thermal-state.json")
    dk_st = read_json("/var/lib/homelab/disk-health.json")
    bt_st = read_json("/var/lib/homelab/battery-state.json")
    tp_st = read_json("/var/lib/homelab/mc-tps-state.json")

    iowait_pct = float(io_st.get("iowait_pct", 0.0))
    cpu_temp = float(th_st.get("temp_c", 0.0))
    hdd_temp = float(dk_st.get("temp_c", 0.0))
    bat_pct = int(bt_st.get("capacity", 0))
    bat_watts = float(bt_st.get("effective_draw_w", 0.0))
    mc_tps = float(tp_st.get("tps_1m", 20.0))
    mc_players = int(tp_st.get("players", 0))

    conn = sqlite3.connect(DB_PATH, timeout=10.0)
    conn.execute("PRAGMA journal_mode=WAL;")
    conn.execute("""
        CREATE TABLE IF NOT EXISTS metrics (
            ts INTEGER PRIMARY KEY,
            cpu_pct REAL,
            ram_pct REAL,
            zram_mb REAL,
            iowait_pct REAL,
            cpu_temp REAL,
            hdd_temp REAL,
            bat_pct INTEGER,
            bat_watts REAL,
            mc_tps REAL,
            mc_players INTEGER
        )
    """)
    conn.execute(
        """
        INSERT OR REPLACE INTO metrics
        (ts, cpu_pct, ram_pct, zram_mb, iowait_pct, cpu_temp, hdd_temp, bat_pct, bat_watts, mc_tps, mc_players)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (now_ts, cpu_pct, ram_pct, zram_mb, iowait_pct, cpu_temp, hdd_temp, bat_pct, bat_watts, mc_tps, mc_players),
    )
    conn.execute("DELETE FROM metrics WHERE ts < ?", (now_ts - RETENTION_SECONDS,))
    conn.commit()
    conn.close()


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-telemetry-collect.py /usr/local/bin/homelab-telemetry-collect.py
sudo chmod +x /usr/local/bin/homelab-telemetry-collect.py
sudo /usr/local/bin/homelab-telemetry-collect.py

sudo tee /etc/systemd/system/homelab-telemetry.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab SQLite Telemetry Collector

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-collect.py
EOF

sudo tee /etc/systemd/system/homelab-telemetry.timer >/dev/null <<'EOF'
[Unit]
Description=Rekam Telemetri Sistem ke SQLite Setiap 2 Menit

[Timer]
OnBootSec=1min
OnUnitActiveSec=2min
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-telemetry.timer
Verifikasi: Jalankan python3 -c 'import sqlite3; c=sqlite3.connect("/var/lib/homelab/telemetry.db"); print(c.execute("SELECT * FROM metrics ORDER BY ts DESC LIMIT 1").fetchone())'; terminal mencetak satu baris data metrik sistem terkini.

4. Prioritas #21 & Grafik Telemetri (#24) — Upgrade Bot Discord ke Slash Commands (/) + Tombol Interaktif & Grafik Historis di :8090
Langkah terakhir memutakhirkan status-page (dimiliki oleh evankece325:evankece325) dengan tiga penambahan terintegrasi:

Discord Slash Commands (/) & Tombol Interaktif: Sinkronisasi otomatis perintah /status, /mc, /diag, /mute, dan /unmute beserta tombol klik langsung (🔄 Refresh Status, ☀️ Wake Minecraft, 💾 Save-All, 🔕 Mute 30m) sambil mempertahankan seluruh perintah ! lama.

Endpoint /api/telemetry & Grafik Tren Historis di :8090: Kartu grafik interaktif dengan tombol rentang waktu (6 Jam, 24 Jam, 3 Hari, 7 Hari) untuk memantau tren CPU, suhu prosesor, iowait HDD, dan TPS Minecraft.

Bash
cd /home/evankece325/homelab/status-page

cat <<'EOF' > /tmp/patch_wave6_ui.py
import os
import re

with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

# 1. Tambahkan API /api/telemetry untuk grafik historis
telemetry_api = '''@app.get("/api/telemetry")
def api_telemetry(hours: int = 24):
    import sqlite3
    hours = max(1, min(336, int(hours)))
    db_path = "/var/lib/homelab/telemetry.db"
    if not os.path.exists(db_path):
        return {"hours": hours, "points": []}
    cutoff = int(time.time()) - (hours * 3600)
    try:
        conn = sqlite3.connect(db_path, timeout=5.0)
        rows = conn.execute(
            "SELECT ts, cpu_pct, ram_pct, iowait_pct, cpu_temp, bat_pct, mc_tps FROM metrics WHERE ts >= ? ORDER BY ts ASC",
            (cutoff,),
        ).fetchall()
        conn.close()
    except Exception:
        return {"hours": hours, "points": []}

    # Downsample maksimal 140 titik agar ringan dirender di browser
    step = max(1, len(rows) // 140)
    sampled = rows[::step]
    points = [
        {
            "ts": r[0],
            "cpu": r[1],
            "ram": r[2],
            "iowait": r[3],
            "temp": r[4],
            "bat": r[5],
            "tps": r[6],
        }
        for r in sampled
    ]
    return {"hours": hours, "points": points}


'''

if '@app.get("/api/telemetry")' not in code:
    m_api = re.search(r'^@app\.get\(', code, flags=re.MULTILINE)
    if m_api:
        code = code[:m_api.start()] + telemetry_api + code[m_api.start():]

# 2. Tambahkan Slash Commands (/) & Interactive Buttons (discord.ui.View)
slash_block = '''
# === SLASH COMMANDS (/) & INTERACTIVE BUTTONS ===
try:
    from discord import app_commands

    def build_diag_embed() -> discord.Embed:
        def _rj(p):
            if os.path.exists(p):
                try:
                    with open(p, "r", encoding="utf-8") as f:
                        return json.load(f)
                except Exception:
                    pass
            return {}

        io_st = _rj("/var/lib/homelab/iowait-state.json")
        tp_st = _rj("/var/lib/homelab/mc-tps-state.json")
        dk_st = _rj("/var/lib/homelab/disk-health.json")
        bt_st = _rj("/var/lib/homelab/battery-state.json")

        emb = discord.Embed(title="🔬 Diagnostik Real-Time TRPL Homelab", color=0x38BDF8)
        emb.add_field(
            name="🎮 Minecraft & TPS",
            value=f"TPS 1m: `{tp_st.get('tps_1m', 20.0)}` | Status: `{'Aktif' if tp_st.get('awake', True) else 'Tidur'}`\\nDiagnosis: `{tp_st.get('last_diagnosis', 'Normal')}`",
            inline=False,
        )
        culprits = io_st.get("last_culprits", [])
        culp_txt = ", ".join(f"{c['owner']} ({c['total_mb_s']}MB/s)" for c in culprits[:2]) if culprits else "Tidak ada lonjakan"
        emb.add_field(
            name="💽 HDD & iowait",
            value=f"iowait: `{io_st.get('iowait_pct', 0)}%` | Suhu HDD: `{dk_st.get('temp_c', '-')}`°C\\nRiwayat Culprit: `{culp_txt}`",
            inline=False,
        )
        emb.add_field(
            name="🔋 Daya & Baterai",
            value=f"Kapasitas: `{bt_st.get('capacity', '-')}%` (`{bt_st.get('effective_draw_w', '-')}W`)\\nSisa s/d 15%: `~{bt_st.get('predicted_mins_to_15pct', '-')} mnt`",
            inline=False,
        )
        return emb

    class HomelabControlView(discord.ui.View):
        def __init__(self):
            super().__init__(timeout=300)

        @discord.ui.button(label="🔄 Refresh Diagnostik", style=discord.ButtonStyle.primary)
        async def btn_refresh(self, interaction: discord.Interaction, button: discord.ui.Button):
            await interaction.response.edit_message(embed=build_diag_embed(), view=self)

        @discord.ui.button(label="☀️ Wake Minecraft", style=discord.ButtonStyle.success)
        async def btn_wake(self, interaction: discord.Interaction, button: discord.ui.Button):
            with open("/var/run/homelab-mc-wake", "w", encoding="utf-8") as f:
                f.write("1")
            await interaction.response.send_message("☀️ Sinyal **Wake-on-Connect** dikirim ke `TRPL Survival`.", ephemeral=True)

        @discord.ui.button(label="🔕 Mute 30m", style=discord.ButtonStyle.secondary)
        async def btn_mute(self, interaction: discord.Interaction, button: discord.ui.Button):
            until_ts = int(time.time()) + 1800
            os.makedirs("/var/lib/homelab", exist_ok=True)
            with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
                json.dump({"until_ts": until_ts, "reason": "Tombol Quick Mute", "mute_critical": False}, f, indent=2)
            await interaction.response.send_message("🔕 **Mode Maintenance aktif 30 menit** (peringatan darurat tetap aktif).", ephemeral=True)

        @discord.ui.button(label="🔔 Unmute", style=discord.ButtonStyle.secondary)
        async def btn_unmute(self, interaction: discord.Interaction, button: discord.ui.Button):
            p = "/var/lib/homelab/maintenance-mute.json"
            if os.path.exists(p):
                os.remove(p)
            await interaction.response.send_message("🔔 **Mode Maintenance dimatikan.**", ephemeral=True)

    @bot.tree.command(name="diag", description="Tampilkan panel diagnostik interaktif & tombol kontrol homelab")
    async def slash_diag(interaction: discord.Interaction):
        await interaction.response.send_message(embed=build_diag_embed(), view=HomelabControlView())

    @bot.tree.command(name="wake", description="Bangunkan server Minecraft TRPL Survival dari mode tidur")
    async def slash_wake(interaction: discord.Interaction):
        with open("/var/run/homelab-mc-wake", "w", encoding="utf-8") as f:
            f.write("1")
        await interaction.response.send_message("☀️ Sinyal **Wake-on-Connect** dikirim ke server Minecraft (`TRPL Survival`).")

    @bot.tree.command(name="mute", description="Aktifkan mode maintenance untuk meredam notifikasi sementara")
    @app_commands.describe(menit="Durasi mute dalam menit (1-1440)", alasan="Catatan perawatan")
    async def slash_mute(interaction: discord.Interaction, menit: int = 30, alasan: str = "Maintenance via Slash Command"):
        menit = max(1, min(1440, menit))
        until_ts = int(time.time()) + (menit * 60)
        os.makedirs("/var/lib/homelab", exist_ok=True)
        with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
            json.dump({"until_ts": until_ts, "reason": alasan, "mute_critical": False}, f, indent=2)
        until_str = time.strftime("%H:%M WIB", time.localtime(until_ts))
        await interaction.response.send_message(f"🔕 **Mode Maintenance Aktif** selama `{menit} menit` (s/d `{until_str}`). Alasan: {alasan}")

    @bot.tree.command(name="unmute", description="Matikan mode maintenance dan aktifkan kembali semua notifikasi")
    async def slash_unmute(interaction: discord.Interaction):
        p = "/var/lib/homelab/maintenance-mute.json"
        if os.path.exists(p):
            os.remove(p)
        await interaction.response.send_message("🔔 **Mode Maintenance Dinonaktifkan.**")

    @bot.event
    async def setup_hook():
        await bot.tree.sync()
except Exception as _slash_err:
    print("Slash command setup skipped:", _slash_err)
'''

if "SLASH COMMANDS (/)" not in code and "bot.run(" in code:
    code = code.replace("bot.run(", slash_block + "\n\nbot.run(", 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)

# 3. Tambahkan Kartu Grafik Tren Telemetri SQLite ke static/index.html
with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

chart_card = '''
<div id="telemetry-history-card" style="max-width:1280px;margin:18px auto;padding:16px 18px;border-radius:14px;border:1px solid rgba(148,163,184,0.22);background:rgba(15,23,42,0.72);">
  <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;margin-bottom:12px;">
    <div>
      <div style="font-size:13px;font-weight:700;color:#f8fafc;">📈 Riwayat Telemetri Sistem (SQLite)</div>
      <div id="telemetry-meta" style="font-size:11px;color:#94a3b8;">Memuat riwayat metrik...</div>
    </div>
    <div style="display:flex;gap:6px;">
      <button onclick="loadTelemetryChart(6)" style="padding:4px 10px;font-size:11px;border-radius:8px;border:1px solid rgba(148,163,184,0.3);background:rgba(30,41,59,0.9);color:#e2e8f0;cursor:pointer;">6 Jam</button>
      <button onclick="loadTelemetryChart(24)" style="padding:4px 10px;font-size:11px;border-radius:8px;border:1px solid rgba(56,189,248,0.5);background:rgba(14,116,144,0.45);color:#f8fafc;cursor:pointer;">24 Jam</button>
      <button onclick="loadTelemetryChart(72)" style="padding:4px 10px;font-size:11px;border-radius:8px;border:1px solid rgba(148,163,184,0.3);background:rgba(30,41,59,0.9);color:#e2e8f0;cursor:pointer;">3 Hari</button>
      <button onclick="loadTelemetryChart(168)" style="padding:4px 10px;font-size:11px;border-radius:8px;border:1px solid rgba(148,163,184,0.3);background:rgba(30,41,59,0.9);color:#e2e8f0;cursor:pointer;">7 Hari</button>
    </div>
  </div>
  <canvas id="telemetry-canvas" width="1200" height="190" style="width:100%;height:190px;display:block;"></canvas>
  <div style="display:flex;flex-wrap:wrap;gap:16px;margin-top:8px;font-size:11px;color:#cbd5e1;">
    <span><strong style="color:#38bdf8;">━</strong> CPU (%)</span>
    <span><strong style="color:#f59e0b;">━</strong> Suhu CPU (°C)</span>
    <span><strong style="color:#f43f5e;">━</strong> HDD iowait (%)</span>
    <span><strong style="color:#34d399;">━</strong> MC TPS (x5)</span>
  </div>
</div>
<script>
async function loadTelemetryChart(hours) {
  try {
    const res = await fetch("/api/telemetry?hours=" + hours, { cache: "no-store" });
    const data = await res.json();
    const pts = data.points || [];
    const meta = document.getElementById("telemetry-meta");
    const canvas = document.getElementById("telemetry-canvas");
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    const W = canvas.width, H = canvas.height;
    ctx.clearRect(0, 0, W, H);

    ctx.strokeStyle = "rgba(148,163,184,0.14)";
    ctx.lineWidth = 1;
    for (let g = 1; g <= 3; g++) {
      const y = (H / 4) * g;
      ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke();
    }

    if (pts.length === 0) {
      if (meta) meta.textContent = "Belum ada sampel telemetri untuk rentang " + hours + " jam.";
      return;
    }

    const last = pts[pts.length - 1];
    if (meta) {
      meta.textContent = "Rentang " + hours + " jam (" + pts.length + " sampel) • Terakhir: CPU " + last.cpu + "%, Suhu " + last.temp + "°C, iowait " + last.iowait + "%, TPS " + last.tps;
    }

    function drawLine(key, scale, color) {
      ctx.strokeStyle = color;
      ctx.lineWidth = 2.2;
      ctx.beginPath();
      pts.forEach((p, idx) => {
        const x = pts.length === 1 ? W / 2 : (idx / (pts.length - 1)) * (W - 20) + 10;
        const val = Math.max(0, Math.min(100, (Number(p[key]) || 0) * scale));
        const y = H - 14 - ((val / 100) * (H - 28));
        if (idx === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
      });
      ctx.stroke();
    }

    drawLine("cpu", 1, "#38bdf8");
    drawLine("temp", 1, "#f59e0b");
    drawLine("iowait", 1, "#f43f5e");
    drawLine("tps", 5, "#34d399");
  } catch (e) {}
}
loadTelemetryChart(24);
setInterval(() => loadTelemetryChart(24), 60000);
</script>
'''

if "telemetry-history-card" not in html:
    if re.search(r'</body>', html, flags=re.IGNORECASE):
        html = re.sub(r'</body>', chart_card + '\n</body>', html, count=1, flags=re.IGNORECASE)
    else:
        html = html + chart_card

with open("static/index.html", "w", encoding="utf-8") as f:
    f.write(html)
EOF

python3 /tmp/patch_wave6_ui.py && rm -f /tmp/patch_wave6_ui.py
python3 -m py_compile main.py
docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh

# Daftarkan seluruh skrip gelombang 6 ke sistem backup & unggah snapshot ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/usr/local/bin/homelab-iowait-guard.py"
  "/usr/local/bin/homelab-mc-lag-profiler.py"
  "/usr/local/bin/homelab-telemetry-collect.py"'''

if "homelab-telemetry-collect.py" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-set-rtcwake.sh"', '  "/usr/local/bin/homelab-set-rtcwake.sh"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Ketik /diag di kolom chat Discord untuk memunculkan panel diagnostik interaktif lengkap dengan tombol 🔄 Refresh Diagnostik, ☀️ Wake Minecraft, dan 🔕 Mute 30m, lalu buka halaman Status Monitor (:8090) di browser untuk melihat kartu grafik Riwayat Telemetri Sistem (SQLite).

Dua puluh empat prioritas teratas (#1 s/d #24, separuh dari total 48 fitur) kini telah aktif dan tercadangkan ke Google Drive. Pengingat pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda memberi kabar sudah berada di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#25 s/d #28):

#25 Monitor Kualitas Sinyal Wi-Fi (wlp3s0) & Jitter

#26 Generator Buku Panduan Pemulihan (RECOVERY-MANUAL.md) & Konteks AI (AI-CONTEXT.md)

#27 Notifikasi Login SSH Real-Time (pam_exec Hook ke Channel Discord Terpisah)

#28 Audit Login Pemain & Whitelist Instan via Discord

prioritas 24: evankece325@evknz:~$ python3 -c 'import sqlite3; c=sqlite3.connect("/var/lib/homelab/telemetry.db"); print(c.execute("SELECT * FROM metrics ORDER BY ts DESC LIMIT 1").fetchone())'

Traceback (most recent call last):

File "<string>", line 1, in <module>

import sqlite3; c=sqlite3.connect("/var/lib/homelab/telemetry.db"); print(c.execute("SELECT * FROM metrics ORDER BY ts DESC LIMIT 1").fetchone())

~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

sqlite3.OperationalError: attempt to write a readonly database

evankece325@evknz:~$ python3 -c 'import sqlite3; c=sqlite3.connect("/var/lib/homelab/telemetry.db"); print(c.execute("SELECT * FROM metrics ORDER BY ts DESC LIMIT 1").fetchone())'

Traceback (most recent call last):

File "<string>", line 1, in <module>

import sqlite3; c=sqlite3.connect("/var/lib/homelab/telemetry.db"); print(c.execute("SELECT * FROM metrics ORDER BY ts DESC LIMIT 1").fetchone())

~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

sqlite3.OperationalError: attempt to write a readonly database





prioritas 21: command slash masih belum muncul dan tombol rentang waktu tidak bisa di pencect

Ketiga kendala tersebut berasal dari dua penyebab teknis berikut:

Database SQLite Terkunci Mode WAL (attempt to write a readonly database): Berkas /var/lib/homelab/telemetry.db dibuat oleh root dengan journal_mode=WAL, sehingga pembaca biasa (evankece325 maupun container) ditolak saat SQLite mencoba membuat berkas indeks sementara (-shm/-wal) di direktori /var/lib/homelab—hal ini juga membuat endpoint /api/telemetry selalu mengembalikan data kosong.

Skrip Slash Command Tidak Terpasang & Layer Tombol Tertutup: main.py menjalankan bot Discord secara asinkron di dalam FastAPI (bukan lewat bot.run()), sehingga blok perintah / belum masuk ke kode dan belum tersinkronisasi ke server Discord Anda, sementara kartu grafik di bagian bawah halaman belum memiliki z-index di atas layer latar belakang.

Jalankan tiga langkah perbaikan berikut:

Ubah Mode Jurnal telemetry.db ke DELETE agar Dapat Dibaca Semua Proses (Prioritas #24)
Perbarui homelab-telemetry-collect.py agar menggunakan PRAGMA journal_mode=DELETE;, hapus berkas sisa -wal/-shm, atur izin baca 0644, lalu uji kueri SELECT sebagai pengguna biasa:

Bash
sudo sed -i 's/PRAGMA journal_mode=WAL;/PRAGMA journal_mode=DELETE;/' /usr/local/bin/homelab-telemetry-collect.py
sudo rm -f /var/lib/homelab/telemetry.db-wal /var/lib/homelab/telemetry.db-shm
sudo /usr/local/bin/homelab-telemetry-collect.py
sudo chmod 0644 /var/lib/homelab/telemetry.db

python3 -c 'import sqlite3; c=sqlite3.connect("/var/lib/homelab/telemetry.db"); print(c.execute("SELECT * FROM metrics ORDER BY ts DESC LIMIT 1").fetchone())'
Verifikasi: Perintah python3 -c ... mencetak satu baris tuple berisi data telemetri terbaru tanpa galat readonly database.

Aktifkan Sinkronisasi Slash Command (/) Discord & Perbaiki Tombol Rentang Waktu (Prioritas #21 & #24)
Skrip berikut memastikan volume /var/lib/homelab terpasang di container status-monitor, membaca SQLite dalam mode read-only URI (?mode=ro), memasang perintah /diag, /wake, /mute, dan /unmute dengan sinkronisasi otomatis ke server Discord Anda saat bot terhubung (@bot.listen("on_ready")), serta menaikkan layer (z-index: 40) dan indikator aktif pada tombol 6 Jam, 24 Jam, 3 Hari, dan 7 Hari:

Bash
cd /home/evankece325/homelab/status-page

cat <<'EOF' > /tmp/fix_wave6_final.py
import re
import yaml

# 1. Pastikan volume /var/lib/homelab terpasang pada status-monitor
with open("docker-compose.yml", "r", encoding="utf-8") as f:
    dc = yaml.safe_load(f) or {}

for svc in dc.get("services", {}).values():
    vols = svc.setdefault("volumes", [])
    if "/var/lib/homelab:/var/lib/homelab" not in vols:
        vols.append("/var/lib/homelab:/var/lib/homelab")

with open("docker-compose.yml", "w", encoding="utf-8") as f:
    yaml.safe_dump(dc, f, sort_keys=False)

# 2. Perbarui main.py (read-only SQLite URI + Slash Commands dengan guild sync)
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

# Hapus blok lama jika sempat tersisip sebagian
code = re.sub(r'\n# === SLASH COMMANDS \(/\) & INTERACTIVE BUTTONS ===.*?(?=\n(?:@bot\.|@app\.|bot\.run|if __name__))', '', code, flags=re.DOTALL)

telemetry_api = '''@app.get("/api/telemetry")
def api_telemetry(hours: int = 24):
    import sqlite3
    hours = max(1, min(336, int(hours)))
    db_path = "/var/lib/homelab/telemetry.db"
    if not os.path.exists(db_path):
        return {"hours": hours, "points": []}
    cutoff = int(time.time()) - (hours * 3600)
    try:
        conn = sqlite3.connect(f"file:{db_path}?mode=ro", uri=True, timeout=5.0)
        rows = conn.execute(
            "SELECT ts, cpu_pct, ram_pct, iowait_pct, cpu_temp, bat_pct, mc_tps FROM metrics WHERE ts >= ? ORDER BY ts ASC",
            (cutoff,),
        ).fetchall()
        conn.close()
    except Exception as e:
        return {"hours": hours, "points": [], "error": str(e)}

    step = max(1, len(rows) // 140)
    sampled = rows[::step]
    points = [
        {
            "ts": r[0],
            "cpu": r[1],
            "ram": r[2],
            "iowait": r[3],
            "temp": r[4],
            "bat": r[5],
            "tps": r[6],
        }
        for r in sampled
    ]
    return {"hours": hours, "points": points}


'''

if '@app.get("/api/telemetry")' not in code:
    m_api = re.search(r'^@app\.get\(', code, flags=re.MULTILINE)
    if m_api:
        code = code[:m_api.start()] + telemetry_api + code[m_api.start():]
else:
    code = code.replace(
        'conn = sqlite3.connect(db_path, timeout=5.0)',
        'conn = sqlite3.connect(f"file:{db_path}?mode=ro", uri=True, timeout=5.0)',
    )

slash_block = '''# === SLASH COMMANDS (/) & INTERACTIVE BUTTONS ===
try:
    from discord import app_commands

    def build_diag_embed() -> discord.Embed:
        def _rj(p):
            if os.path.exists(p):
                try:
                    with open(p, "r", encoding="utf-8") as f:
                        return json.load(f)
                except Exception:
                    pass
            return {}

        io_st = _rj("/var/lib/homelab/iowait-state.json")
        tp_st = _rj("/var/lib/homelab/mc-tps-state.json")
        dk_st = _rj("/var/lib/homelab/disk-health.json")
        bt_st = _rj("/var/lib/homelab/battery-state.json")

        emb = discord.Embed(title="🔬 Diagnostik Real-Time TRPL Homelab", color=0x38BDF8)
        emb.add_field(
            name="🎮 Minecraft & TPS",
            value=f"TPS 1m: `{tp_st.get('tps_1m', 20.0)}` | Status: `{'Aktif' if tp_st.get('awake', True) else 'Tidur'}`\\nDiagnosis: `{tp_st.get('last_diagnosis', 'Normal')}`",
            inline=False,
        )
        culprits = io_st.get("last_culprits", [])
        culp_txt = ", ".join(f"{c['owner']} ({c['total_mb_s']}MB/s)" for c in culprits[:2]) if culprits else "Tidak ada lonjakan"
        emb.add_field(
            name="💽 HDD & iowait",
            value=f"iowait: `{io_st.get('iowait_pct', 0)}%` | Suhu HDD: `{dk_st.get('temp_c', '-')}`°C\\nRiwayat Culprit: `{culp_txt}`",
            inline=False,
        )
        emb.add_field(
            name="🔋 Daya & Baterai",
            value=f"Kapasitas: `{bt_st.get('capacity', '-')}%` (`{bt_st.get('effective_draw_w', '-')}W`)\\nSisa s/d 15%: `~{bt_st.get('predicted_mins_to_15pct', '-')} mnt`",
            inline=False,
        )
        return emb

    class HomelabControlView(discord.ui.View):
        def __init__(self):
            super().__init__(timeout=300)

        @discord.ui.button(label="🔄 Refresh Diagnostik", style=discord.ButtonStyle.primary)
        async def btn_refresh(self, interaction: discord.Interaction, button: discord.ui.Button):
            await interaction.response.edit_message(embed=build_diag_embed(), view=self)

        @discord.ui.button(label="☀️ Wake Minecraft", style=discord.ButtonStyle.success)
        async def btn_wake(self, interaction: discord.Interaction, button: discord.ui.Button):
            with open("/var/run/homelab-mc-wake", "w", encoding="utf-8") as f:
                f.write("1")
            await interaction.response.send_message("☀️ Sinyal **Wake-on-Connect** dikirim ke `TRPL Survival`.", ephemeral=True)

        @discord.ui.button(label="🔕 Mute 30m", style=discord.ButtonStyle.secondary)
        async def btn_mute(self, interaction: discord.Interaction, button: discord.ui.Button):
            until_ts = int(time.time()) + 1800
            os.makedirs("/var/lib/homelab", exist_ok=True)
            with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
                json.dump({"until_ts": until_ts, "reason": "Tombol Quick Mute", "mute_critical": False}, f, indent=2)
            await interaction.response.send_message("🔕 **Mode Maintenance aktif 30 menit** (peringatan darurat tetap aktif).", ephemeral=True)

        @discord.ui.button(label="🔔 Unmute", style=discord.ButtonStyle.secondary)
        async def btn_unmute(self, interaction: discord.Interaction, button: discord.ui.Button):
            p = "/var/lib/homelab/maintenance-mute.json"
            if os.path.exists(p):
                os.remove(p)
            await interaction.response.send_message("🔔 **Mode Maintenance dimatikan.**", ephemeral=True)

    @bot.tree.command(name="diag", description="Tampilkan panel diagnostik interaktif & tombol kontrol homelab")
    async def slash_diag(interaction: discord.Interaction):
        await interaction.response.send_message(embed=build_diag_embed(), view=HomelabControlView())

    @bot.tree.command(name="wake", description="Bangunkan server Minecraft TRPL Survival dari mode tidur")
    async def slash_wake(interaction: discord.Interaction):
        with open("/var/run/homelab-mc-wake", "w", encoding="utf-8") as f:
            f.write("1")
        await interaction.response.send_message("☀️ Sinyal **Wake-on-Connect** dikirim ke server Minecraft (`TRPL Survival`).")

    @bot.tree.command(name="mute", description="Aktifkan mode maintenance untuk meredam notifikasi sementara")
    @app_commands.describe(menit="Durasi mute dalam menit (1-1440)", alasan="Catatan perawatan")
    async def slash_mute(interaction: discord.Interaction, menit: int = 30, alasan: str = "Maintenance via Slash Command"):
        menit = max(1, min(1440, menit))
        until_ts = int(time.time()) + (menit * 60)
        os.makedirs("/var/lib/homelab", exist_ok=True)
        with open("/var/lib/homelab/maintenance-mute.json", "w", encoding="utf-8") as f:
            json.dump({"until_ts": until_ts, "reason": alasan, "mute_critical": False}, f, indent=2)
        until_str = time.strftime("%H:%M WIB", time.localtime(until_ts))
        await interaction.response.send_message(f"🔕 **Mode Maintenance Aktif** selama `{menit} menit` (s/d `{until_str}`). Alasan: {alasan}")

    @bot.tree.command(name="unmute", description="Matikan mode maintenance dan aktifkan kembali semua notifikasi")
    async def slash_unmute(interaction: discord.Interaction):
        p = "/var/lib/homelab/maintenance-mute.json"
        if os.path.exists(p):
            os.remove(p)
        await interaction.response.send_message("🔔 **Mode Maintenance Dinonaktifkan.**")

    @bot.listen("on_ready")
    async def _sync_slash_commands():
        if getattr(bot, "_slash_synced", False):
            return
        bot._slash_synced = True
        try:
            for g in bot.guilds:
                bot.tree.copy_global_to(guild=g)
                await bot.tree.sync(guild=g)
            await bot.tree.sync()
            print(f"Slash commands tersinkron ke {len(bot.guilds)} guild Discord.")
        except Exception as _sync_err:
            print("Slash sync error:", _sync_err)
except Exception as _slash_err:
    print("Slash command setup skipped:", _slash_err)


'''

if '@bot.command(name="mute")' in code:
    code = code.replace('@bot.command(name="mute")', slash_block + '@bot.command(name="mute")', 1)
elif '@bot.command(name="status")' in code:
    code = code.replace('@bot.command(name="status")', slash_block + '@bot.command(name="status")', 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)

# 3. Perbaiki z-index & tombol interaktif kartu grafik di static/index.html
with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

html = re.sub(
    r'\n<div id="telemetry-history-card".*?</script>\n',
    '\n',
    html,
    flags=re.DOTALL,
)

new_chart_card = '''
<div id="telemetry-history-card" style="position:relative;z-index:40;pointer-events:auto;max-width:1280px;margin:18px auto 28px auto;padding:16px 18px;border-radius:14px;border:1px solid rgba(148,163,184,0.24);background:rgba(15,23,42,0.82);">
  <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;margin-bottom:12px;">
    <div>
      <div style="font-size:13px;font-weight:700;color:#f8fafc;">📈 Riwayat Telemetri Sistem (SQLite)</div>
      <div id="telemetry-meta" style="font-size:11px;color:#94a3b8;">Memuat riwayat metrik...</div>
    </div>
    <div id="telemetry-btn-group" style="display:flex;gap:6px;position:relative;z-index:50;">
      <button type="button" data-hours="6" onclick="window.selectTelemetryRange(6)" style="padding:5px 11px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(148,163,184,0.35);background:rgba(30,41,59,0.95);color:#e2e8f0;cursor:pointer;">6 Jam</button>
      <button type="button" data-hours="24" onclick="window.selectTelemetryRange(24)" style="padding:5px 11px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(56,189,248,0.75);background:rgba(14,116,144,0.65);color:#f8fafc;cursor:pointer;">24 Jam</button>
      <button type="button" data-hours="72" onclick="window.selectTelemetryRange(72)" style="padding:5px 11px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(148,163,184,0.35);background:rgba(30,41,59,0.95);color:#e2e8f0;cursor:pointer;">3 Hari</button>
      <button type="button" data-hours="168" onclick="window.selectTelemetryRange(168)" style="padding:5px 11px;font-size:11px;font-weight:600;border-radius:8px;border:1px solid rgba(148,163,184,0.35);background:rgba(30,41,59,0.95);color:#e2e8f0;cursor:pointer;">7 Hari</button>
    </div>
  </div>
  <canvas id="telemetry-canvas" width="1200" height="190" style="width:100%;height:190px;display:block;"></canvas>
  <div style="display:flex;flex-wrap:wrap;gap:16px;margin-top:8px;font-size:11px;color:#cbd5e1;">
    <span><strong style="color:#38bdf8;">━</strong> CPU (%)</span>
    <span><strong style="color:#f59e0b;">━</strong> Suhu CPU (°C)</span>
    <span><strong style="color:#f43f5e;">━</strong> HDD iowait (%)</span>
    <span><strong style="color:#34d399;">━</strong> MC TPS (x5)</span>
  </div>
</div>
<script>
(function() {
  window.currentTelemetryHours = 24;

  function highlightRangeBtn(hours) {
    const btns = document.querySelectorAll("#telemetry-btn-group button");
    btns.forEach((btn) => {
      const active = Number(btn.getAttribute("data-hours")) === Number(hours);
      btn.style.borderColor = active ? "rgba(56,189,248,0.85)" : "rgba(148,163,184,0.35)";
      btn.style.background = active ? "rgba(14,116,144,0.72)" : "rgba(30,41,59,0.95)";
      btn.style.color = active ? "#ffffff" : "#cbd5e1";
    });
  }

  window.loadTelemetryChart = async function(hours) {
    window.currentTelemetryHours = hours;
    highlightRangeBtn(hours);
    const meta = document.getElementById("telemetry-meta");
    if (meta) meta.textContent = "Mengambil data rentang " + hours + " jam...";
    try {
      const res = await fetch("/api/telemetry?hours=" + hours, { cache: "no-store" });
      const data = await res.json();
      const pts = data.points || [];
      const canvas = document.getElementById("telemetry-canvas");
      if (!canvas) return;
      const ctx = canvas.getContext("2d");
      const W = canvas.width, H = canvas.height;
      ctx.clearRect(0, 0, W, H);

      ctx.strokeStyle = "rgba(148,163,184,0.16)";
      ctx.lineWidth = 1;
      for (let g = 1; g <= 3; g++) {
        const y = (H / 4) * g;
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke();
      }

      if (pts.length === 0) {
        if (meta) meta.textContent = "Belum ada sampel telemetri untuk rentang " + hours + " jam.";
        return;
      }

      const last = pts[pts.length - 1];
      if (meta) {
        meta.textContent = "Rentang " + hours + " jam (" + pts.length + " sampel) • Terakhir: CPU " + last.cpu + "%, Suhu " + last.temp + "°C, iowait " + last.iowait + "%, TPS " + last.tps;
      }

      function drawLine(key, scale, color) {
        ctx.strokeStyle = color;
        ctx.lineWidth = 2.4;
        ctx.beginPath();
        pts.forEach((p, idx) => {
          const x = pts.length === 1 ? W / 2 : (idx / (pts.length - 1)) * (W - 24) + 12;
          const val = Math.max(0, Math.min(100, (Number(p[key]) || 0) * scale));
          const y = H - 14 - ((val / 100) * (H - 28));
          if (idx === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
        });
        ctx.stroke();
      }

      drawLine("cpu", 1, "#38bdf8");
      drawLine("temp", 1, "#f59e0b");
      drawLine("iowait", 1, "#f43f5e");
      drawLine("tps", 5, "#34d399");
    } catch (e) {
      if (meta) meta.textContent = "Gagal memuat telemetri: " + e;
    }
  };

  window.selectTelemetryRange = function(hours) {
    window.loadTelemetryChart(hours);
  };

  window.loadTelemetryChart(24);
  setInterval(() => window.loadTelemetryChart(window.currentTelemetryHours), 60000);
})();
</script>
'''

if re.search(r'</body>', html, flags=re.IGNORECASE):
    html = re.sub(r'</body>', new_chart_card + '\n</body>', html, count=1, flags=re.IGNORECASE)
else:
    html = html + new_chart_card

with open("static/index.html", "w", encoding="utf-8") as f:
    f.write(html)
EOF

python3 /tmp/fix_wave6_final.py && rm -f /tmp/fix_wave6_final.py
python3 -m py_compile main.py
docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
Verifikasi: Tunggu ~25 detik lalu jalankan curl -s "[http://127.0.0.1:8090/api/telemetry?hours=24](http://127.0.0.1:8090/api/telemetry?hours=24)" dan docker logs --tail 10 status-monitor; endpoint mengembalikan array points berisi data metrik, log mencetak Slash commands tersinkron ke ... guild Discord, dan di Discord ketik / untuk memunculkan /diag, /wake, /mute, serta /unmute.

Simpan Snapshot Sehat Baru ke Lokal & Google Drive
Tandai perbaikan ini sebagai titik acuan rollback terbaru dan perbarui cadangan di Google Drive:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Muat ulang halaman Status Monitor (:8090) dengan Ctrl + Shift + R dan klik tombol 6 Jam, 24 Jam, 3 Hari, serta 7 Hari; tombol yang diklik langsung menyala biru dan teks ringkasan sampel di atas grafik ikut berubah.

sudah berjalan semuanya, tolong berikan langkah-langkah untuk 4 fitur selanjutnya yaitu dari prioritas 25 hingga prioritas 28

Penerapan gelombang ketujuh (Prioritas #25 hingga #28) difokuskan untuk memantau kualitas tautan nirkabel serta jitter jaringan secara real-time, menghasilkan buku panduan pemulihan darurat otomatis, mengirimkan peringatan setiap sesi login SSH ke channel keamanan Discord, serta mengaudit login pemain dan pengelolaan whitelist Minecraft langsung dari Discord.

1. Prioritas #25 — Monitor Kualitas Sinyal Wi-Fi (wlp3s0) & Jitter
Daemon berikut memantau kekuatan sinyal (dBm dan persentase kualitas), kecepatan tautan (Mbps), latensi rata-rata, jitter (ms), serta packet loss pada antarmuka Wi-Fi wlp3s0 setiap 30 detik. Layanan ini juga menjaga power_save off pada kartu Wi-Fi agar tidak terjadi lonjakan latensi saat idle, menyimpan metrik ke /var/lib/homelab/wifi-quality.json, dan mengirim peringatan ke channel network jika kualitas koneksi menurun selama 90 detik berturut-turut:

Bash
cat <<'EOF' > /tmp/homelab-wifi-quality.py
#!/usr/bin/env python3
import glob
import json
import os
import re
import shutil
import subprocess
import time

STATE_FILE = "/var/lib/homelab/wifi-quality.json"
NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"
ALERT_COOLDOWN_SEC = 1800


def detect_wifi_iface() -> str:
    if os.path.exists("/sys/class/net/wlp3s0/wireless"):
        return "wlp3s0"
    for path in sorted(glob.glob("/sys/class/net/*/wireless")):
        return path.split("/")[4]
    return "wlp3s0"


def get_default_gateway() -> str:
    res = subprocess.run(["ip", "route", "show", "default"], capture_output=True, text=True, check=False)
    m = re.search(r"default via ([0-9.]+)", res.stdout or "")
    return m.group(1) if m else "1.1.1.1"


def read_wireless_stats(iface: str) -> dict:
    signal_dbm = None
    quality_pct = None
    ssid = "-"
    bitrate = "-"
    freq_ghz = "-"

    if os.path.exists("/proc/net/wireless"):
        try:
            with open("/proc/net/wireless", "r", encoding="utf-8") as f:
                for line in f:
                    if line.strip().startswith(iface + ":"):
                        parts = line.split(":", 1)[1].split()
                        link_val = float(parts[1].rstrip("."))
                        level_val = float(parts[2].rstrip("."))
                        quality_pct = min(100, max(0, round((link_val / 70.0) * 100)))
                        signal_dbm = int(round(level_val)) if level_val < 0 else int(round(level_val - 256))
                        break
        except Exception:
            pass

    if shutil.which("iw"):
        subprocess.run(["iw", "dev", iface, "set", "power_save", "off"], capture_output=True, check=False)
        out = subprocess.run(["iw", "dev", iface, "link"], capture_output=True, text=True, check=False).stdout or ""
        m_ssid = re.search(r"SSID:\s*(.+)", out)
        if m_ssid:
            ssid = m_ssid.group(1).strip()
        m_sig = re.search(r"signal:\s*(-?\d+)\s*dBm", out)
        if m_sig:
            signal_dbm = int(m_sig.group(1))
            if quality_pct is None:
                quality_pct = min(100, max(0, 2 * (signal_dbm + 100)))
        m_rate = re.search(r"tx bitrate:\s*([0-9.]+\s*[MG]Bit/s)", out)
        if m_rate:
            bitrate = m_rate.group(1)
        m_freq = re.search(r"freq:\s*(\d+)", out)
        if m_freq:
            mhz = int(m_freq.group(1))
            freq_ghz = "5 GHz" if mhz >= 4900 else "2.4 GHz"

    return {
        "iface": iface,
        "ssid": ssid,
        "band": freq_ghz,
        "bitrate": bitrate,
        "signal_dbm": signal_dbm,
        "quality_pct": quality_pct,
    }


def measure_jitter(target: str) -> dict:
    res = subprocess.run(
        ["ping", "-c", "5", "-i", "0.2", "-W", "1", target],
        capture_output=True, text=True, check=False
    )
    rtts = [float(m) for m in re.findall(r"time=([0-9.]+)\s*ms", res.stdout or "")]
    loss_pct = round(((5 - len(rtts)) / 5.0) * 100.0, 1)
    if not rtts:
        return {"target": target, "avg_ms": None, "jitter_ms": None, "loss_pct": 100.0}
    avg_ms = round(sum(rtts) / len(rtts), 2)
    if len(rtts) >= 2:
        diffs = [abs(rtts[i] - rtts[i - 1]) for i in range(1, len(rtts))]
        jitter_ms = round(sum(diffs) / len(diffs), 2)
    else:
        jitter_ms = 0.0
    return {"target": target, "avg_ms": avg_ms, "jitter_ms": jitter_ms, "loss_pct": loss_pct}


def main():
    os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)
    degraded_streak = 0
    last_alert_ts = 0.0

    while True:
        iface = detect_wifi_iface()
        wifi = read_wireless_stats(iface)
        gw = get_default_gateway()
        gw_net = measure_jitter(gw)
        inet_net = measure_jitter("1.1.1.1")

        sig = wifi.get("signal_dbm")
        jit = inet_net.get("jitter_ms")
        loss = inet_net.get("loss_pct", 0.0)

        issues = []
        if sig is not None and sig <= -78:
            issues.append(f"Sinyal lemah (`{sig} dBm`)")
        if jit is not None and jit >= 45.0:
            issues.append(f"Jitter tinggi (`{jit} ms`)")
        if loss >= 20.0:
            issues.append(f"Packet loss (`{loss}%`)")

        if issues:
            degraded_streak += 1
        else:
            degraded_streak = 0

        if degraded_streak >= 3:
            now = time.time()
            if now - last_alert_ts >= ALERT_COOLDOWN_SEC and os.path.exists(NOTIFY_BIN):
                last_alert_ts = now
                desc = (
                    f"• **Antarmuka:** `{iface}` (SSID: `{wifi['ssid']}` • `{wifi['band']}`)\n"
                    f"• **Gangguan Terdeteksi:** {', '.join(issues)}\n"
                    f"• **Detail Tautan:** Sinyal `{sig} dBm` (`{wifi['quality_pct']}%`) • Ping Internet `{inet_net['avg_ms']} ms` • Jitter `{jit} ms`"
                )
                subprocess.run(
                    [NOTIFY_BIN, "📶 Degradasi Kualitas Sinyal Wi-Fi & Jitter", desc, "16098851", "network"],
                    check=False,
                )
            degraded_streak = 0

        payload = {
            **wifi,
            "gateway": gw_net,
            "internet": inet_net,
            "status": "degraded" if issues else "healthy",
            "updated_at": int(time.time()),
        }
        tmp = STATE_FILE + ".tmp"
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump(payload, f, indent=2)
        os.replace(tmp, STATE_FILE)
        time.sleep(30)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-wifi-quality.py /usr/local/bin/homelab-wifi-quality.py
sudo chmod +x /usr/local/bin/homelab-wifi-quality.py

sudo tee /etc/systemd/system/homelab-wifi-quality.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Wi-Fi Signal & Jitter Quality Monitor
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Restart=always
RestartSec=5
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-wifi-quality.py

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-wifi-quality.service
Verifikasi: Tunggu 5 detik lalu jalankan cat /var/lib/homelab/wifi-quality.json; JSON menampilkan signal_dbm, quality_pct, avg_ms, serta nilai jitter_ms.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 35 dari 151
FILE-INI          : part_035_dari_151.md
KATA-GLOBAL       : #136,879 s.d. #140,894 dari 650,101 kata
SHA256-ISI        : 129f052f66b0
ID-KELUAR         : [BATAS-035]  --> cocokkan dengan ID-MASUK di awal part_036_dari_151.md
BERLANJUT-KE      : part_036_dari_151.md (dimulai di kata global #140,895)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... Tunggu 5 detik lalu jalankan cat /var/lib/homelab/wifi-quality.json; JSON menampilkan signal_dbm, quality_pct, avg_ms, serta nilai jitter_ms."
AWAL-BAGIAN-BARU  : "2. Prioritas #26 — Generator Buku Panduan Pemulihan (RECOVERY-MANUAL.md) & Konteks AI (AI-CONTEXT.md) Skrip berikut ..."
=============================================================== -->
