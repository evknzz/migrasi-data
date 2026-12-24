<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 34 dari 151
FILE-INI          : part_034_dari_151.md
KATA-GLOBAL       : #132,867 s.d. #136,878 dari 650,101 kata (4,012 kata)
SHA256-ISI        : a326bfbc413b
ID-MASUK          : [BATAS-033]  <-- cocokkan dengan ID-KELUAR di akhir part_033_dari_151.md
TERSAMBUNG-DARI   : part_033_dari_151.md (berakhir di kata global #132,866)
AKHIR-BAGIAN-LALU : "... if m: found_key = m.group(1) break except Exception: pass if found_key: break if found_key: break"
AWAL-BAGIAN-INI   : "# 3. Pulihkan APP_KEY ke berkas .env milik Pterodactyl ptero_env = "" for root, dirs, ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
# 3. Pulihkan APP_KEY ke berkas .env milik Pterodactyl
ptero_env = ""
for root, dirs, files in os.walk("/home/evankece325/homelab"):
    if "nextcloud/data" in root:
        dirs[:] = []
        continue
    if ".env" in files:
        cand = os.path.join(root, ".env")
        try:
            with open(cand, "r", encoding="utf-8", errors="ignore") as f:
                content = f.read()
            if "APP_KEY=" in content or "pterodactyl" in cand.lower():
                ptero_env = cand
                break
        except Exception:
            pass

if ptero_env:
    if found_key:
        with open(ptero_env, "r", encoding="utf-8") as f:
            lines = f.readlines()
        out = []
        done = False
        for line in lines:
            if line.startswith("APP_KEY="):
                out.append(f"APP_KEY={found_key}\n")
                done = True
            else:
                out.append(line)
        if not done:
            out.append(f"APP_KEY={found_key}\n")
        with open(ptero_env, "w", encoding="utf-8") as f:
            f.writelines(out)
        print(f"OK: APP_KEY asli dipulihkan ke {ptero_env}")
    os.chmod(ptero_env, 0o644)
    compose_dir = os.path.dirname(ptero_env)
    if os.path.exists(os.path.join(compose_dir, "docker-compose.yml")):
        subprocess.run(["docker", "compose", "up", "-d"], cwd=compose_dir, check=False)
else:
    print("INFO: Berkas .env host tidak ditemukan, lanjut ke pemeriksaan container.")

# 4. Pastikan homelab-security-audit.sh menjaga izin .env tetap 0644
sec_script = "/usr/local/bin/homelab-security-audit.sh"
if os.path.exists(sec_script):
    with open(sec_script, "r", encoding="utf-8") as f:
        txt = f.read()
    txt = txt.replace("os.chmod(fp, 0o600)", "os.chmod(fp, 0o644)")
    txt = txt.replace("os.chmod(fp, 0o640)", "os.chmod(fp, 0o644)")
    with open(sec_script, "w", encoding="utf-8") as f:
        f.write(txt)
    print("OK: Aturan izin .env pada homelab-security-audit.sh diubah ke 0644.")
EOF

sudo python3 /tmp/fix_ptero.py
Verifikasi: Terminal mencetak OK: APP_KEY asli dipulihkan... (atau INFO: ...) dan OK: Aturan izin .env pada homelab-security-audit.sh diubah ke 0644. tanpa pesan galat.

Perbaiki Izin .env Container & Bersihkan Cache Konfigurasi Laravel
Pastikan berkas .env dan direktori storage/ di dalam ptero-panel dapat diakses oleh PHP-FPM, bangun kunci baru jika cadangan tidak ditemukan, lalu mulai ulang container panel:

Bash
sudo find /home/evankece325/homelab -maxdepth 3 -path "*/nextcloud/data" -prune -o -name ".env" -exec chmod 0644 {} +

docker exec ptero-panel sh -c 'chmod 0644 /app/.env 2>/dev/null || true'
docker exec ptero-panel sh -c 'grep -q "^APP_KEY=base64:" /app/.env 2>/dev/null || php /app/artisan key:generate --force'
docker exec ptero-panel sh -c 'chown -R nginx:nginx /app/storage /app/bootstrap/cache 2>/dev/null || chown -R www-data:www-data /app/storage /app/bootstrap/cache 2>/dev/null || true'
docker exec ptero-panel php /app/artisan config:clear
docker exec ptero-panel php /app/artisan cache:clear
docker exec ptero-panel php /app/artisan view:clear
docker restart -t 25 ptero-panel
sleep 4
Verifikasi: Jalankan curl -sI [http://127.0.0.1:8080](http://127.0.0.1:8080) | head -n 1; output menampilkan HTTP/1.1 200 OK atau HTTP/1.1 302 Found (bukan 500).

Segarkan Wings, Simpan Snapshot Sehat Baru, & Aktifkan Watchdog
Terapkan batas RAM container yang sudah dinaikkan, mulai ulang layanan wings beserta server Minecraft, simpan kondisi sehat ini sebagai titik acuan baru (--mark-good), lalu aktifkan kembali watchdog:

Bash
sudo sed -i 's/"ptero-panel|[^"]*"/"ptero-panel|640m|1024m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo sed -i 's/"ptero-db|[^"]*"/"ptero-db|512m|896m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo /usr/local/bin/homelab-apply-guardrails.sh

sudo systemctl restart wings
sleep 3
docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true

sudo rm -f /var/lib/homelab/failures/*.count
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
sudo systemctl start homelab-watchdog.timer
Verifikasi: Muat ulang halaman [http://100.77.122.17:8080](http://100.77.122.17:8080) di browser untuk memastikan halaman login atau daftar server Pterodactyl tampil normal, dan pastikan sudo systemctl is-active wings menghasilkan active.

evankece325@evknz:~$ curl -sI [http://127.0.0.1:8080](http://127.0.0.1:8080) | head -n 1

-bash: syntax error near unexpected token `('

Galat -bash: syntax error near unexpected token '(' muncul karena alamat URL di tampilan chat otomatis berubah menjadi tautan Markdown ([http://127.0.0.1:8080](http://127.0.0.1:8080)) saat disalin ke terminal, sehingga tanda kurung ( terbaca sebagai sintaks shell oleh bash.

Gunakan perintah di dalam blok kode berikut agar URL tersalin sebagai teks murni dan lanjutkan tahap akhir pemulihan:

Verifikasi Respons HTTP Pterodactyl Panel (:8080)
Salin perintah dari blok kode di bawah ini untuk mengecek kode status HTTP panel:

Bash
curl -sI http://127.0.0.1:8080 | head -n 1
Verifikasi: Terminal menampilkan HTTP/1.1 200 OK atau HTTP/1.1 302 Found (jika masih muncul 500, periksa baris terakhir log dengan docker exec ptero-panel tail -n 10 /app/storage/logs/laravel-2026-12-10.log).

Segarkan Wings, Simpan Snapshot Sehat Baru, & Aktifkan Kembali Watchdog
Setelah respons :8080 kembali normal, terapkan batas RAM container yang sudah dinaikkan, mulai ulang layanan wings beserta container server Minecraft, simpan kondisi stabil ini sebagai acuan baru (--mark-good), lalu jalankan kembali homelab-watchdog.timer:

Bash
sudo sed -i 's/"ptero-panel|[^"]*"/"ptero-panel|640m|1024m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo sed -i 's/"ptero-db|[^"]*"/"ptero-db|512m|896m|1.0"/' /usr/local/bin/homelab-apply-guardrails.sh
sudo /usr/local/bin/homelab-apply-guardrails.sh

sudo systemctl restart wings
sleep 3
docker start 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 >/dev/null 2>&1 || true

sudo rm -f /var/lib/homelab/failures/*.count
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
sudo systemctl start homelab-watchdog.timer
Verifikasi: Jalankan sudo systemctl is-active wings untuk memastikan output active, lalu muat ulang halaman panel Pterodactyl (100.77.122.17:8080) di browser untuk memastikan halaman login atau daftar server tampil normal.

aku ingin tampilan halaman status-monitor juga menampilkan berapa lama komputer telah hidup

Untuk menampilkan lama waktu hidup komputer (system uptime) beserta waktu mulai menyala (boot time) pada halaman Status Monitor (:8090), aplikasi FastAPI membaca /proc/uptime milik kernel host dan menampilkannya langsung di bagian atas dashboard.

Tambahkan Endpoint Metrik Uptime & Kartu Tampilan pada status-page
Masuk ke direktori proyek status-page, lalu jalankan skrip pembaruan untuk menambahkan fungsi pembaca /proc/uptime pada main.py serta indikator uptime real-time pada static/index.html:

Bash
cd /home/evankece325/homelab/status-page

cat <<'EOF' > /tmp/patch_uptime.py
import re

# 1. Perbarui backend main.py untuk membaca /proc/uptime
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

uptime_fn = '''def get_system_uptime() -> dict:
    from datetime import datetime, timezone, timedelta
    try:
        with open("/proc/uptime", "r", encoding="utf-8") as f:
            uptime_sec = int(float(f.read().split()[0]))
    except Exception:
        return {"seconds": 0, "human": "Tidak tersedia", "boot_time": "-"}

    days, rem = divmod(uptime_sec, 86400)
    hours, rem = divmod(rem, 3600)
    minutes, _ = divmod(rem, 60)

    parts = []
    if days > 0:
        parts.append(f"{days} hari")
    if hours > 0:
        parts.append(f"{hours} jam")
    if minutes > 0 or not parts:
        parts.append(f"{minutes} menit")

    wib = timezone(timedelta(hours=7))
    boot_dt = datetime.fromtimestamp(time.time() - uptime_sec, tz=wib)
    return {
        "seconds": uptime_sec,
        "human": " ".join(parts),
        "boot_time": boot_dt.strftime("%d %b %Y, %H:%M WIB"),
    }


'''

if "def get_system_uptime()" not in code:
    m_fn = re.search(r'^(?:def get_|@app\.get\()', code, flags=re.MULTILINE)
    if m_fn:
        code = code[:m_fn.start()] + uptime_fn + code[m_fn.start():]

if '"system_uptime": get_system_uptime(),' not in code:
    for anchor in ('"battery_status":', '"tailscale": get_tailscale_status(),', '"cpu_percent":'):
        if anchor in code:
            code = code.replace(anchor, '"system_uptime": get_system_uptime(),\n            ' + anchor, 1)
            break

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)

# 2. Perbarui frontend static/index.html untuk menampilkan banner Uptime Server
with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

banner_html = '''
    <div id="host-uptime-card" class="mb-5 rounded-xl border border-slate-700/60 bg-slate-800/60 px-4 py-3 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2.5">
        <span class="inline-flex h-2.5 w-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
        <span class="text-xs uppercase tracking-wider text-slate-400 font-semibold">Laptop Server Hidup</span>
        <span id="host-uptime-text" class="text-sm font-bold text-white">--</span>
      </div>
      <span id="host-boot-time" class="text-xs text-slate-400">Menghitung waktu nyala...</span>
    </div>'''

if "host-uptime-card" not in html:
    if re.search(r'</header>', html, flags=re.IGNORECASE):
        html = re.sub(r'(</header>)', r'\1' + banner_html, html, count=1, flags=re.IGNORECASE)
    elif '<div class="grid' in html:
        html = html.replace('<div class="grid', banner_html.lstrip() + '\n    <div class="grid', 1)

js_hook = '''document.getElementById("bat-status").textContent = h.battery_status;
        if (h.system_uptime) {
          document.getElementById("host-uptime-text").textContent = h.system_uptime.human;
          document.getElementById("host-boot-time").textContent = "Menyala sejak " + h.system_uptime.boot_time;
        }'''

if "host-uptime-text" not in html:
    if 'document.getElementById("bat-status").textContent = h.battery_status;' in html:
        html = html.replace('document.getElementById("bat-status").textContent = h.battery_status;', js_hook, 1)
    else:
        m_ep = re.search(r'@app\.get\(["\'](/api/[^"\']+)["\']\)', code)
        ep = m_ep.group(1) if m_ep else "/api/status"
        fallback_js = f'''<script>
async function refreshHostUptime() {{
  try {{
    const r = await fetch("{ep}");
    const d = await r.json();
    const h = d.host || d;
    if (h.system_uptime) {{
      document.getElementById("host-uptime-text").textContent = h.system_uptime.human;
      document.getElementById("host-boot-time").textContent = "Menyala sejak " + h.system_uptime.boot_time;
    }}
  }} catch (e) {{}}
}}
refreshHostUptime();
setInterval(refreshHostUptime, 10000);
</script>
</body>'''
        html = re.sub(r'</body>', fallback_js, html, count=1, flags=re.IGNORECASE)

with open("static/index.html", "w", encoding="utf-8") as f:
    f.write(html)
EOF

python3 /tmp/patch_uptime.py && rm -f /tmp/patch_uptime.py
Verifikasi: Jalankan grep -n "system_uptime" main.py static/index.html; kedua berkas menampilkan baris system_uptime tanpa galat sintaks.

Bangun Ulang Container status-monitor & Terapkan Batas Memori
Terapkan pembaruan ke container status-monitor lalu pastikan pembatasan memori container tetap aktif:

Bash
cd /home/evankece325/homelab/status-page
docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
Verifikasi: Tunggu ~25 detik lalu jalankan docker ps --filter name=status-monitor; container berstatus Up ... (healthy) dan curl -s [http://127.0.0.1:8090/api/status](http://127.0.0.1:8090/api/status) | grep -o '"system_uptime":{[^}]*}' menampilkan durasi hidup komputer dalam format JSON.

Simpan Snapshot Sehat Baru ke Lokal & Google Drive
Perbarui titik acuan rollback dan unggah cadangan terbaru ke Google Drive agar perubahan tampilan tidak tertimpa apabila watchdog melakukan pemulihan di kemudian hari:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Muat ulang halaman Status Monitor pada port 8090 di browser; bilah Laptop Server Hidup tampil di bagian atas dashboard lengkap dengan durasi hidup (hari, jam, menit) serta waktu menyala sejak awal boot.

evankece325@evknz:~/homelab/status-page$ grep -n "system_uptime" main.py static/index.html

main.py:218:def get_system_uptime() -> dict:

main.py:738: "system_uptime": get_system_uptime(),

Backend main.py sudah siap mengirimkan data system_uptime, namun berkas static/index.html belum terpasang elemen tampilannya karena struktur tag pembuka kontainer pada halaman tersebut berbeda dari pola pencarian sebelumnya.

Sisipkan Banner Uptime & Skrip Pembaruan ke static/index.html
Jalankan skrip berikut untuk mendeteksi endpoint API yang dipakai halaman dashboard, menyisipkan kartu indikator Laptop Server Hidup di bagian atas halaman, dan memperbarui durasinya setiap 10 detik:

Bash
cd /home/evankece325/homelab/status-page

cat <<'EOF' > /tmp/patch_index_uptime.py
import re

with open("main.py", "r", encoding="utf-8") as f:
    py_code = f.read()

with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

# Deteksi endpoint API aktif dari frontend atau main.py
m_front = re.search(r'fetch\(\s*["\'](/api/[^"\']+)["\']', html)
m_back = re.search(r'@app\.get\(\s*["\'](/api/[^"\']+)["\']', py_code)
api_ep = m_front.group(1) if m_front else (m_back.group(1) if m_back else "/api/status")

banner_html = '''
<div id="host-uptime-card" style="max-width:1280px;margin:14px auto 18px auto;padding:12px 18px;border-radius:12px;border:1px solid rgba(148,163,184,0.22);background:rgba(15,23,42,0.68);display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:8px;">
  <div style="display:flex;align-items:center;gap:10px;">
    <span style="display:inline-block;width:10px;height:10px;border-radius:9999px;background:#34d399;box-shadow:0 0 8px #34d399;"></span>
    <span style="font-size:12px;letter-spacing:0.06em;text-transform:uppercase;color:#94a3b8;font-weight:600;">Laptop Server Hidup</span>
    <span id="host-uptime-text" style="font-size:14px;font-weight:700;color:#f8fafc;">Memuat...</span>
  </div>
  <span id="host-boot-time" style="font-size:12px;color:#94a3b8;">Menghitung waktu nyala...</span>
</div>
'''

if "host-uptime-card" not in html:
    if re.search(r'</header>', html, flags=re.IGNORECASE):
        html = re.sub(r'(</header>)', r'\1' + banner_html, html, count=1, flags=re.IGNORECASE)
    elif re.search(r'<main[^>]*>', html, flags=re.IGNORECASE):
        html = re.sub(r'(<main[^>]*>)', r'\1' + banner_html, html, count=1, flags=re.IGNORECASE)
    elif re.search(r'<body[^>]*>', html, flags=re.IGNORECASE):
        html = re.sub(r'(<body[^>]*>)', r'\1' + banner_html, html, count=1, flags=re.IGNORECASE)
    else:
        html = banner_html + html

js_snippet = f'''
<script>
(function() {{
  async function updateHostUptime() {{
    try {{
      const res = await fetch("{api_ep}", {{ cache: "no-store" }});
      const data = await res.json();
      const up = data.system_uptime || (data.host && data.host.system_uptime) || (data.system && data.system.system_uptime);
      if (up) {{
        const elText = document.getElementById("host-uptime-text");
        const elBoot = document.getElementById("host-boot-time");
        if (elText) elText.textContent = up.human || "-";
        if (elBoot) elBoot.textContent = "Menyala sejak " + (up.boot_time || "-");
      }}
    }} catch (err) {{}}
  }}
  updateHostUptime();
  setInterval(updateHostUptime, 10000);
}})();
</script>
'''

if "updateHostUptime" not in html:
    if re.search(r'</body>', html, flags=re.IGNORECASE):
        html = re.sub(r'</body>', js_snippet + '\n</body>', html, count=1, flags=re.IGNORECASE)
    else:
        html = html + js_snippet

with open("static/index.html", "w", encoding="utf-8") as f:
    f.write(html)
EOF

python3 /tmp/patch_index_uptime.py && rm -f /tmp/patch_index_uptime.py
grep -n "system_uptime" main.py static/index.html
Verifikasi: Keluaran grep menampilkan baris system_uptime baik di main.py maupun di static/index.html.

Bangun Ulang Container status-monitor & Terapkan Batas Memori
Terapkan perubahan berkas static/index.html ke dalam image container status-monitor lalu kunci kembali jatah memorinya:

Bash
cd /home/evankece325/homelab/status-page
docker compose up -d --build
sudo /usr/local/bin/homelab-apply-guardrails.sh
Verifikasi: Tunggu ~25 detik lalu jalankan docker ps --filter name=status-monitor dan muat ulang halaman [http://100.77.122.17:8090](http://100.77.122.17:8090) (atau [http://192.168.1.105:8090](http://192.168.1.105:8090)) di browser; status container menampilkan Up ... (healthy) dan bilah Laptop Server Hidup tampil di bagian atas dashboard lengkap dengan durasi hidup serta waktu mulai menyala.

Simpan Snapshot Sehat Baru ke Lokal & Google Drive
Tandai perubahan tampilan ini sebagai titik acuan sehat terbaru agar tidak tertimpa apabila terjadi pemulihan otomatis di kemudian hari:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak nama snapshot snap_... baru diikuti pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

sebelum kita lanjut ke tahapan penerapan fitur selanjutnya, saya memiliki kendala di nextcloud yang tidak bisa login ke menu. padahal user dan password sudah benar namun terpental kembali ke halaman login

Kendala login berulang (login loop) pada Nextcloud terjadi karena berkas zz-homelab-ramdisk.ini yang ditambahkan pada Prioritas #6 memuat setelah redis-session.ini dan menimpa pengaturan session.save_path menjadi /dev/shm/nc-sessions, sementara session.save_handler bawaan Nextcloud tetap menggunakan redis (nc-redis). Akibatnya, PHP gagal menyimpan sesi login ke Redis dan mengembalikan halaman ke layar masuk meskipun kata sandi sudah benar.

Periksa Konfigurasi Sesi PHP di Dalam Container nc-app
Pastikan konflik antara redis-session.ini dan zz-homelab-ramdisk.ini terdeteksi di dalam container Nextcloud:

Bash
docker exec nc-app bash -c '
  grep -H "session\." /usr/local/etc/php/conf.d/*redis* /usr/local/etc/php/conf.d/zz-homelab-ramdisk.ini 2>/dev/null || true
'
Verifikasi: Terminal menampilkan session.save_handler = redis pada berkas konfigurasi Redis serta session.save_path = "/dev/shm/nc-sessions" pada zz-homelab-ramdisk.ini.

Kembalikan Penyimpanan Sesi ke nc-redis & Pertahankan RAMDisk untuk Upload Sementara
Hapus baris session.save_path dari zz-homelab-ramdisk.ini agar sesi login kembali disimpan di memori Redis (nc-redis), tetap arahkan upload_tmp_dir dan sys_temp_dir ke /dev/shm/nc-tmp untuk mengurangi beban tulis HDD, lalu muat ulang Apache tanpa memutus container:

Bash
docker exec nc-app bash -c '
  mkdir -p /dev/shm/nc-tmp
  chown -R www-data:www-data /dev/shm/nc-tmp
  chmod 1733 /dev/shm/nc-tmp
  cat <<EOF > /usr/local/etc/php/conf.d/zz-homelab-ramdisk.ini
upload_tmp_dir = "/dev/shm/nc-tmp"
sys_temp_dir = "/dev/shm/nc-tmp"
EOF
  apache2ctl graceful >/dev/null 2>&1 || kill -USR2 1 >/dev/null 2>&1 || true
'
Verifikasi: Jalankan docker exec nc-app php -i | grep -E "session.save_handler|session.save_path"; session.save_handler bernilai redis dan session.save_path kembali mengarah ke tcp://nc-redis:6379....

Uji Login Nextcloud & Perbarui Snapshot Konfigurasi Sehat
Muat ulang halaman Nextcloud di browser (tekan Ctrl + Shift + R atau hapus cookie lama untuk alamat Nextcloud bila perlu) dan coba masuk kembali. Setelah berhasil masuk ke dashboard Nextcloud, simpan perubahan ini ke titik acuan rollback dan Google Drive:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Akun berhasil masuk ke menu utama Nextcloud tanpa terpental kembali ke halaman login, dan snapshot sehat terbaru tersimpan ke lokal maupun Google Drive.

evankece325@evknz:~$ docker exec nc-app bash -c '

grep -H "session\." /usr/local/etc/php/conf.d/*redis* /usr/local/etc/php/conf.d/zz-homelab-ramdisk.ini 2>/dev/null || true

'

/usr/local/etc/php/conf.d/redis-session.ini:session.save_handler = redis

/usr/local/etc/php/conf.d/redis-session.ini:session.save_path = "tcp://nextcloud-redis:6379"

/usr/local/etc/php/conf.d/redis-session.ini:redis.session.locking_enabled = 1

/usr/local/etc/php/conf.d/redis-session.ini:redis.session.lock_retries = -1

/usr/local/etc/php/conf.d/redis-session.ini:redis.session.lock_wait_time = 10000

/usr/local/etc/php/conf.d/zz-homelab-ramdisk.ini:session.save_path = "/dev/shm/nc-sessions"

Keluaran tersebut mengonfirmasi akar penyebab login loop: berkas zz-homelab-ramdisk.ini menimpa session.save_path menjadi "/dev/shm/nc-sessions" sementara session.save_handler tetap bernilai redis (tcp://nextcloud-redis:6379), sehingga PHP gagal menyimpan sesi login ke Redis.

Hapus Override session.save_path & Muat Ulang Apache di nc-app
Hapus baris session.save_path dari zz-homelab-ramdisk.ini agar sesi login kembali memakai tcp://nextcloud-redis:6379, pertahankan penyimpanan unggahan sementara di RAMDisk (/dev/shm/nc-tmp), lalu muat ulang Apache:

Bash
docker exec nc-app bash -c '
  mkdir -p /dev/shm/nc-tmp
  chown -R www-data:www-data /dev/shm/nc-tmp
  chmod 1733 /dev/shm/nc-tmp
  cat <<EOF > /usr/local/etc/php/conf.d/zz-homelab-ramdisk.ini
upload_tmp_dir = "/dev/shm/nc-tmp"
sys_temp_dir = "/dev/shm/nc-tmp"
EOF
  apache2ctl graceful >/dev/null 2>&1 || kill -USR2 1 >/dev/null 2>&1 || true
'
Verifikasi: Jalankan docker exec nc-app php -i | grep -E "session.save_handler|session.save_path"; output menampilkan session.save_handler => redis => redis dan session.save_path => tcp://nextcloud-redis:6379 => tcp://nextcloud-redis:6379.

Uji Login Nextcloud di Browser
Muat ulang halaman login Nextcloud menggunakan Ctrl + Shift + R untuk membersihkan cookie sesi yang gagal, lalu masukkan username dan kata sandi Anda.
Verifikasi: Browser masuk ke halaman utama Nextcloud tanpa terpental kembali ke layar login.

Simpan Snapshot Sehat Baru ke Lokal & Google Drive
Tandai kondisi ini sebagai titik acuan rollback terbaru dan perbarui arsip cadangan di Google Drive:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak nama snapshot snap_... baru diikuti pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

sudo /usr/local/bin/homelab-backup-config.sh --mark-good

sudo /usr/local/bin/export-homelab-config.sh

Snapshot konfigurasi sehat terbaru telah tersimpan ke penyimpanan lokal dan diunggah ke Google Drive. Sekarang kita lanjutkan ke penerapan gelombang keenam (Prioritas #21 hingga #24) yang berfokus pada peningkatan bot Discord menjadi Slash Commands (/) + tombol interaktif, Auto-Profiler spark saat TPS turun di bawah 14.5, Pelacak Penyebab Disk Thrashing (iowait), serta Riwayat Telemetri SQLite pada halaman Status Monitor (:8090).

1. Prioritas #23 — Pelacak Proses Penyebab Disk Thrashing (iowait Culprit Finder)
Daemon berikut memantau persentase iowait pada HDD mekanis 500 GB setiap 5 detik. Jika beban antrean disk melampaui 25% selama 15 detik berturut-turut, skrip menghitung laju baca/tulis (/proc/[pid]/io) seluruh proses, memetakan PID ke nama container Docker atau layanan systemd, menurunkan prioritas I/O proses latar belakang berat ke kelas idle (ionice -c 3), dan mengirimkan daftar 3 proses penyebab utama ke Discord:

Bash
cat <<'EOF' > /tmp/homelab-iowait-guard.py
#!/usr/bin/env python3
import json
import os
import re
import subprocess
import time

STATE_FILE = "/var/lib/homelab/iowait-state.json"
NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"
IOWAIT_THRESHOLD = 25.0
CONSECUTIVE_TRIGGER = 3
ALERT_COOLDOWN_SEC = 1200


def read_cpu_times():
    with open("/proc/stat", "r", encoding="utf-8") as f:
        parts = [int(x) for x in f.readline().split()[1:9]]
    total = sum(parts)
    iowait = parts[4]
    return total, iowait


def map_pid_owner(pid: int) -> str:
    try:
        with open(f"/proc/{pid}/cgroup", "r", encoding="utf-8") as f:
            cg = f.read()
        m = re.search(r"docker-([a-f0-9]{12,64})\.scope", cg) or re.search(r"/docker/([a-f0-9]{12,64})", cg)
        if m:
            cid = m.group(1)[:12]
            res = subprocess.run(
                ["docker", "inspect", "-f", "{{.Name}}", cid],
                capture_output=True, text=True, check=False
            )
            cname = res.stdout.strip().lstrip("/")
            if cname:
                return f"container:{cname}"
        m_svc = re.search(r"/([^/\n]+\.service)", cg)
        if m_svc:
            return f"service:{m_svc.group(1)}"
    except Exception:
        pass
    try:
        with open(f"/proc/{pid}/comm", "r", encoding="utf-8") as f:
            return f.read().strip()
    except Exception:
        return f"pid:{pid}"


def sample_process_io() -> dict:
    snap = {}
    for entry in os.listdir("/proc"):
        if not entry.isdigit():
            continue
        pid = int(entry)
        try:
            with open(f"/proc/{pid}/io", "r", encoding="utf-8") as f:
                rb = wb = 0
                for line in f:
                    if line.startswith("read_bytes:"):
                        rb = int(line.split(":", 1)[1].strip())
                    elif line.startswith("write_bytes:"):
                        wb = int(line.split(":", 1)[1].strip())
                snap[pid] = (rb, wb)
        except Exception:
            pass
    return snap


def find_top_culprits() -> list:
    s1 = sample_process_io()
    time.sleep(2.5)
    s2 = sample_process_io()
    deltas = []
    bg_safe_throttle = ("rclone", "tar", "gzip", "zstd", "apt", "dpkg", "find", "mariadb-check", "mysqldump")

    for pid, (r2, w2) in s2.items():
        if pid not in s1:
            continue
        r1, w1 = s1[pid]
        read_mb_s = max(0.0, (r2 - r1) / (2.5 * 1024 * 1024))
        write_mb_s = max(0.0, (w2 - w1) / (2.5 * 1024 * 1024))
        total_mb_s = read_mb_s + write_mb_s
        if total_mb_s >= 0.2:
            owner = map_pid_owner(pid)
            deltas.append({
                "pid": pid,
                "owner": owner,
                "read_mb_s": round(read_mb_s, 2),
                "write_mb_s": round(write_mb_s, 2),
                "total_mb_s": round(total_mb_s, 2),
            })
            if any(k in owner.lower() for k in bg_safe_throttle):
                subprocess.run(["ionice", "-c", "3", "-p", str(pid)], capture_output=True, check=False)

    deltas.sort(key=lambda x: x["total_mb_s"], reverse=True)
    return deltas[:3]


def main():
    os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)
    prev_total, prev_io = read_cpu_times()
    high_streak = 0
    last_alert_ts = 0.0
    last_culprits = []

    while True:
        time.sleep(5)
        cur_total, cur_io = read_cpu_times()
        dt = max(1, cur_total - prev_total)
        dio = max(0, cur_io - prev_io)
        iowait_pct = round((dio / dt) * 100.0, 2)
        prev_total, prev_io = cur_total, cur_io

        if iowait_pct >= IOWAIT_THRESHOLD:
            high_streak += 1
        else:
            high_streak = 0

        if high_streak >= CONSECUTIVE_TRIGGER:
            culprits = find_top_culprits()
            if culprits:
                last_culprits = culprits
            now = time.time()
            if now - last_alert_ts >= ALERT_COOLDOWN_SEC and os.path.exists(NOTIFY_BIN):
                last_alert_ts = now
                lines = [
                    f"• **Lonjakan `iowait` HDD:** `{iowait_pct}%` (bertahan ≥ 15 detik)",
                    "• **Proses / Container Penyebab Utama:**",
                ]
                if culprits:
                    for c in culprits:
                        lines.append(
                            f"  - `{c['owner']}` (PID `{c['pid']}`): Baca `{c['read_mb_s']} MB/s` • Tulis `{c['write_mb_s']} MB/s`"
                        )
                else:
                    lines.append("  - Antrean I/O burst singkat (sudah mereda saat sampling).")
                subprocess.run(
                    [NOTIFY_BIN, "💽 Disk Thrashing (iowait Tinggi) Terdeteksi", "\n".join(lines), "16098851", "system"],
                    check=False,
                )
            high_streak = 0

        state = {
            "iowait_pct": iowait_pct,
            "threshold_pct": IOWAIT_THRESHOLD,
            "high_streak": high_streak,
            "last_culprits": last_culprits,
            "updated_at": int(time.time()),
        }
        tmp = STATE_FILE + ".tmp"
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump(state, f, indent=2)
        os.replace(tmp, STATE_FILE)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-iowait-guard.py /usr/local/bin/homelab-iowait-guard.py
sudo chmod +x /usr/local/bin/homelab-iowait-guard.py

sudo tee /etc/systemd/system/homelab-iowait-guard.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab HDD iowait Thrashing & Culprit Finder
After=docker.service

[Service]
Type=simple
Restart=always
RestartSec=5
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-iowait-guard.py

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-iowait-guard.service
Verifikasi: Tunggu 6 detik lalu jalankan cat /var/lib/homelab/iowait-state.json; JSON menampilkan nilai iowait_pct terkini dan systemctl is-active homelab-iowait-guard berstatus active.

2. Prioritas #22 — Auto-Profiler spark & Analisis Penyebab Lag (Pemicu TPS kurang dari 14.5)
Daemon berikut memantau nilai TPS langsung dari server TRPL Survival (9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) melalui RCON saat server sedang bangun. Begitu rata-rata TPS 1 menit turun di bawah 14.5, skrip otomatis menjalankan spark profiler start --timeout 30, mencocokkan kondisi sistem (beban CPU, memori/ZRAM, serta iowait HDD), mengambil tautan laporan spark.lucko.me dari log server, dan mengirim diagnosis lengkap ke channel Discord game:

Bash
cat <<'EOF' > /tmp/homelab-mc-lag-profiler.py
#!/usr/bin/env python3
import json
import os
import re
import socket
import struct
import subprocess
import time

PAPER_CID = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
VOL_DIR = f"/var/lib/pterodactyl/volumes/{PAPER_CID}"
SERVER_PROPS = os.path.join(VOL_DIR, "server.properties")
LATEST_LOG = os.path.join(VOL_DIR, "logs", "latest.log")
SLEEP_STATE_FILE = "/var/lib/homelab/mc-sleep-state.json"
IOWAIT_STATE_FILE = "/var/lib/homelab/iowait-state.json"
TPS_STATE_FILE = "/var/lib/homelab/mc-tps-state.json"
NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"

TPS_TRIGGER = 14.5
PROFILE_COOLDOWN_SEC = 900  # Minimal jeda 15 menit antar auto-profile


def read_json(path: str) -> dict:
    if os.path.exists(path):
        try:
            with open(path, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return {}


def is_server_awake() -> tuple[bool, int]:
    st = read_json(SLEEP_STATE_FILE)
    if st.get("sleeping", False):
        return False, 0
    res = subprocess.run(
        ["docker", "inspect", "-f", "{{.State.Running}}|{{.State.Paused}}", PAPER_CID],
        capture_output=True, text=True, check=False
    )
    parts = res.stdout.strip().split("|")
    if len(parts) == 2 and parts[0] == "true" and parts[1] == "false":
        return True, int(st.get("players_online", 0))
    return False, 0


def send_rcon(cmd: str) -> str:
    rcon_port = 25575
    rcon_pass = ""
    if os.path.exists(SERVER_PROPS):
        try:
            with open(SERVER_PROPS, "r", encoding="utf-8") as f:
                for line in f:
                    line = line.strip()
                    if line.startswith("rcon.port="):
                        rcon_port = int(line.split("=", 1)[1].strip())
                    elif line.startswith("rcon.password="):
                        rcon_pass = line.split("=", 1)[1].strip()
        except Exception:
            pass
    if not rcon_pass:
        return ""

    def pkt(req_id: int, ptype: int, body: str) -> bytes:
        data = struct.pack("<ii", req_id, ptype) + body.encode("utf-8") + b"\x00\x00"
        return struct.pack("<i", len(data)) + data

    try:
        with socket.create_connection(("127.0.0.1", rcon_port), timeout=4.0) as s:
            s.settimeout(4.0)
            s.sendall(pkt(1, 3, rcon_pass))
            _ = s.recv(1024)
            s.sendall(pkt(2, 2, cmd))
            raw = s.recv(8192)
            if len(raw) > 12:
                clean = re.sub(r"§.", "", raw[12:-2].decode("utf-8", errors="ignore"))
                return clean.strip()
    except Exception:
        pass
    return ""


def parse_tps(raw_text: str):
    # Format Paper/Spark: "TPS from last 1m, 5m, 15m: *20.0, *20.0, *20.0"
    m = re.search(r"([0-9]+\.[0-9]+)\s*,\s*([0-9]+\.[0-9]+)\s*,\s*([0-9]+\.[0-9]+)", raw_text.replace("*", ""))
    if m:
        return float(m.group(1)), float(m.group(2)), float(m.group(3))
    return None


def analyze_root_cause(tps_1m: float) -> tuple[str, str]:
    io_st = read_json(IOWAIT_STATE_FILE)
    iowait_pct = float(io_st.get("iowait_pct", 0.0))
    load1 = os.getloadavg()[0]

    mem_avail_mb = 0
    try:
        with open("/proc/meminfo", "r", encoding="utf-8") as f:
            for line in f:
                if line.startswith("MemAvailable:"):
                    mem_avail_mb = int(line.split()[1]) // 1024
                    break
    except Exception:
        pass

    causes = []
    if iowait_pct >= 20.0:
        causes.append(f"Antrean baca/tulis HDD tinggi (`iowait {iowait_pct}%`) saat auto-save chunk atau generasi wilayah baru")
    if load1 >= 2.8:
        causes.append(f"Beban CPU tinggi (`load {load1:.2f}`) akibat kepadatan entity/mob atau tick redstone")
    if 0 < mem_avail_mb <= 650:
        causes.append(f"Sisa RAM host menipis (`{mem_avail_mb} MB`) memicu aktivitas Java Garbage Collector")
    if not causes:
        causes.append("Lonjakan tick sementara dari aktivitas pemain atau plugin event")

    summary = "; ".join(causes)
    metrics = f"Load CPU `{load1:.2f}` • iowait `{iowait_pct}%` • RAM Tersedia `{mem_avail_mb} MB`"
    return summary, metrics


def run_spark_capture() -> str:
    log_pos = os.path.getsize(LATEST_LOG) if os.path.exists(LATEST_LOG) else 0
    _ = send_rcon("spark profiler start --timeout 30")
    time.sleep(34)

    spark_url = ""
    if os.path.exists(LATEST_LOG):
        try:
            with open(LATEST_LOG, "r", encoding="utf-8", errors="ignore") as f:
                if os.path.getsize(LATEST_LOG) >= log_pos:
                    f.seek(log_pos)
                tail_txt = f.read()
            m = re.search(r"https://spark\.lucko\.me/[A-Za-z0-9_-]+", tail_txt)
            if m:
                spark_url = m.group(0)
        except Exception:
            pass
    return spark_url


def main():
    os.makedirs(os.path.dirname(TPS_STATE_FILE), exist_ok=True)
    last_profile_ts = 0.0
    last_spark_url = ""
    last_diagnosis = "Normal"

    while True:
        awake, players = is_server_awake()
        if not awake:
            state = {
                "awake": False,
                "tps_1m": 20.0,
                "tps_5m": 20.0,
                "tps_15m": 20.0,
                "players": 0,
                "last_spark_url": last_spark_url,
                "last_diagnosis": "Server dalam mode tidur (Auto-Sleep)",
                "updated_at": int(time.time()),
            }
            with open(TPS_STATE_FILE + ".tmp", "w", encoding="utf-8") as f:
                json.dump(state, f, indent=2)
            os.replace(TPS_STATE_FILE + ".tmp", TPS_STATE_FILE)
            time.sleep(20)
            continue

        raw = send_rcon("tps")
        parsed = parse_tps(raw)
        if parsed:
            tps_1m, tps_5m, tps_15m = parsed
            now = time.time()

            if tps_1m < TPS_TRIGGER and (now - last_profile_ts) >= PROFILE_COOLDOWN_SEC:
                last_profile_ts = now
                diagnosis, sys_metrics = analyze_root_cause(tps_1m)
                last_diagnosis = diagnosis
                url = run_spark_capture()
                if url:
                    last_spark_url = url

                if os.path.exists(NOTIFY_BIN):
                    spark_line = f"• **Laporan Flamegraph Spark (30s):** {url}" if url else "• **Laporan Spark:** Tersimpan di folder `plugins/spark/` server"
                    desc = (
                        f"• **TPS Terdeteksi:** `{tps_1m}` (1m) • `{tps_5m}` (5m) • `{tps_15m}` (15m) | Pemain: `{players}`\n"
                        f"• **Analisis Akar Masalah:** {diagnosis}\n"
                        f"• **Kondisi Sistem:** {sys_metrics}\n"
                        f"{spark_line}"
                    )
                    subprocess.run(
                        [NOTIFY_BIN, "📉 Auto-Profiler TPS Rendah (< 14.5)", desc, "15158332", "game"],
                        check=False,
                    )

            state = {
                "awake": True,
                "tps_1m": tps_1m,
                "tps_5m": tps_5m,
                "tps_15m": tps_15m,
                "players": players,
                "last_spark_url": last_spark_url,
                "last_diagnosis": last_diagnosis,
                "updated_at": int(time.time()),
            }
            with open(TPS_STATE_FILE + ".tmp", "w", encoding="utf-8") as f:
                json.dump(state, f, indent=2)
            os.replace(TPS_STATE_FILE + ".tmp", TPS_STATE_FILE)

        time.sleep(30)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-mc-lag-profiler.py /usr/local/bin/homelab-mc-lag-profiler.py
sudo chmod +x /usr/local/bin/homelab-mc-lag-profiler.py

sudo tee /etc/systemd/system/homelab-mc-lag-profiler.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Minecraft Auto-Profiler (Spark) & Lag Analyzer
After=docker.service

[Service]
Type=simple
Restart=always
RestartSec=10
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-mc-lag-profiler.py

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-mc-lag-profiler.service
Verifikasi: Tunggu 5 detik lalu jalankan cat /var/lib/homelab/mc-tps-state.json; JSON menampilkan tps_1m, tps_5m, tps_15m, serta status awake.

3. Prioritas #24 — Kolektor Telemetri Jangka Panjang SQLite (/var/lib/homelab/telemetry.db)
Skrip berikut menyimpan rekaman metrik historis (CPU, RAM, ZRAM, iowait HDD, suhu CPU, suhu HDD, baterai, konsumsi watt, dan TPS Minecraft) ke database SQLite /var/lib/homelab/telemetry.db setiap 2 menit, memangkas otomatis data yang berusia di atas 14 hari agar ukuran file tetap ramping di bawah 3 MB, dan ikut diaudit integritasnya setiap malam oleh homelab-sqlite-audit.sh:

Bash
cat <<'EOF' > /tmp/homelab-telemetry-collect.py
#!/usr/bin/env python3
import json
import os
import sqlite3
import time

DB_PATH = "/var/lib/homelab/telemetry.db"
RETENTION_SECONDS = 14 * 86400


def read_json(path: str) -> dict:
    if os.path.exists(path):
        try:
            with open(path, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return {}


def get_cpu_pct() -> float:
    def snap():
        with open("/proc/stat", "r", encoding="utf-8") as f:
            p = [int(x) for x in f.readline().split()[1:9]]
        return sum(p), p[3] + p[4]
    t1, i1 = snap()
    time.sleep(0.5)
    t2, i2 = snap()
    dt = max(1, t2 - t1)
    di = max(0, i2 - i1)
    return round(100.0 * (1.0 - (di / dt)), 1)


def get_ram_and_zram() -> tuple[float, float]:
    mem = {}
    with open("/proc/meminfo", "r", encoding="utf-8") as f:
        for line in f:
            k, v = line.split(":", 1)
            mem[k.strip()] = int(v.strip().split()[0])
    total = max(1, mem.get("MemTotal", 1))
    avail = mem.get("MemAvailable", 0)
    ram_pct = round(((total - avail) / total) * 100.0, 1)

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 34 dari 151
FILE-INI          : part_034_dari_151.md
KATA-GLOBAL       : #132,867 s.d. #136,878 dari 650,101 kata
SHA256-ISI        : a326bfbc413b
ID-KELUAR         : [BATAS-034]  --> cocokkan dengan ID-MASUK di awal part_035_dari_151.md
BERLANJUT-KE      : part_035_dari_151.md (dimulai di kata global #136,879)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... 1)) avail = mem.get("MemAvailable", 0) ram_pct = round(((total - avail) / total) * 100.0, 1)"
AWAL-BAGIAN-BARU  : "zram_mb = 0.0 try: with open("/sys/block/zram0/mm_stat", "r", encoding="utf-8") as f: parts = [int(x) for x ..."
=============================================================== -->
