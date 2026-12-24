<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 28 dari 151
FILE-INI          : part_028_dari_151.md
KATA-GLOBAL       : #108,539 s.d. #112,595 dari 650,101 kata (4,057 kata)
SHA256-ISI        : ed000aa18479
ID-MASUK          : [BATAS-027]  <-- cocokkan dengan ID-KELUAR di akhir part_027_dari_151.md
TERSAMBUNG-DARI   : part_027_dari_151.md (berakhir di kata global #108,538)
AKHIR-BAGIAN-LALU : "... bawaan (Steve/Alex). Menambahkan penyimpanan cache skin lokal mempercepat waktu masuk pemain lintas platform secara signifikan."
AWAL-BAGIAN-INI   : "Sandbox Hosting Node.js & Python di Pterodactyl Panel Memanfaatkan panel Pterodactyl (:8080) yang sudah berjalan ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Sandbox Hosting Node.js & Python di Pterodactyl Panel
Memanfaatkan panel Pterodactyl (:8080) yang sudah berjalan untuk menambahkan Egg khusus Node.js dan Python ringan. Anda dapat menjalankan, memantau penggunaan RAM, dan me-restart proyek bot Discord (discord.js) atau aplikasi tugas kuliah langsung dari panel web yang sama tanpa menyewa VPS tambahan.

Pelacak Proses Penyebab Disk Thrashing (iowait Culprit Finder)
Berbeda dari profiler spark yang hanya memeriksa beban di dalam game Minecraft, skrip pemantau tingkat kernel ini aktif saat indikator iowait Linux melonjak di atas 25%—langsung mengidentifikasi proses sistem atau container mana (misalnya mysqld, php-fpm, atau dockerd) yang sedang membebani HDD dan melaporkannya ke Discord.

Pre-Flight Config Syntax Validator (yamllint + nginx -t + compose config)
Menambahkan tahap pemeriksaan sintaks otomatis sebelum layanan di-reload oleh skrip sinkronisasi jaringan maupun setelah penyuntingan manual pada velocity.toml, config.yml, atau docker-compose.yml. Jika ditemukan kesalahan format, sistem membatalkan restart agar container tidak terjebak crash-loop dan langsung mengirim peringatan baris error-nya ke Discord.

Audit Integritas Database SQLite Otomatis (PRAGMA integrity_check)
Selain MariaDB, beberapa komponen penting homelab menyimpan datanya dalam format SQLite (seperti database aturan Nginx Proxy Manager, Fail2Ban, dan riwayat telemetri status-monitor). Penjadwal mingguan menjalankan pemeriksaan integritas baca-saja serta pencadangan atomik .backup agar gangguan listrik mendadak tidak pernah merusak database proxy secara diam-diam.

Smart Universal Redirector (/go/<layanan>) pada Gateway Portal (:80)
Karena alamat akses server berubah tergantung lokasi Anda (IP Wi-Fi kost, IP Wi-Fi kampus, evknz.local, atau IP Tailscale 100.77.122.17), menambahkan rute pengalihan pintar seperti /go/panel, /go/cloud, dan /go/status pada portal utama memungkinkan Anda menyimpan satu bookmark universal di browser HP maupun laptop yang otomatis menyesuaikan port dan alamat host aktif.

1, boleh dilakukan
2, boleh banget
3, boleh kamu buat prediksi seperti ini. prediksi berdasarkan kapasitas real baterai dan karakter baterai selama sistem atau server bekerja atau hidup
4, boleh, lalu saranku buatkan juga buku panduan untuk ai dalam format .md agar ai bisa cepat memahami keadaannya dan saya di masa depan dapat lebih mudah dalam menyelesaikan masalah
5, sangat boleh di implementasikan
6, bolehh
7, bolehh
9, sangat boleh dilakukan
10, sangat boleh dilakukan


Mungkin cukup untuk saran-sarannya, sekarang aku berikan kamu kebebasan untuk berpendapat terkait seluruh fiturku dan tolong rekap seluruh fiturku dalam bentuk format .md dan tabel dalam kolom chat ini. tolong urutkan dari priotitas tertinggi hingga terrendah

Secara keseluruhan, kumpulan 48 fitur yang telah Anda seleksi membentuk arsitektur homelab yang sangat matang dan realistis karena berfokus langsung pada titik lemah perangkat keras laptop server (Intel Core i3-1115G4, RAM 8 GB, HDD mekanis 500 GB) serta dinamika jaringan Wi-Fi kost/kampus.

Beberapa catatan teknis penting sebelum seluruh fitur ini dieksekusi bertahap:

Disiplin Anggaran Memori 8 GB: Kunci keberhasilan 48 fitur ini terletak pada urutan pemasangan. ZRAM, Container Memory Guardrails, dan Auto-Sleep Minecraft wajib dipasang di gelombang pertama sebelum menambahkan layanan baru seperti AdGuard Home (~70 MB), FileBrowser (~15 MB), ttyd (~15 MB), maupun Sandbox Node.js/Python di Pterodactyl. Tanpa pembatasan RAM dan tidur otomatis saat server kosong, kombinasi PaperMC + Velocity + Nextcloud + MariaDB + container tambahan akan memicu OOM killer atau thrashing pada HDD.

Catatan Perangkat Keras NVIDIA GeForce MX350: Pada lini GPU laptop seri MX berbasis arsitektur Pascal (GP107), chip NVENC dinonaktifkan secara fisik oleh pabrikan sehingga MX350 tidak mendukung hardware video encoding. Sebagai solusinya, tugas transcoding video dan pembuatan thumbnail dapat dialihkan ke Intel Quick Sync Video (QSV) pada iGPU Core i3-1115G4 (/dev/dri/renderD128), sementara MX350 tetap difungsikan untuk komputasi CUDA ringan atau dikunci dalam mode hemat daya (Runtime D3) agar suhu bodi laptop tetap rendah.

Sinergi Observabilitas & Dokumentasi AI: Kombinasi SQLite Telemetry, Auto-Profiler spark (< 14.5 TPS), iowait Culprit Finder, dan generator RECOVERY-MANUAL.md + AI-CONTEXT.md merupakan keputusan paling berdampak untuk pemeliharaan jangka panjang—setiap gangguan performa memiliki jejak data objektif dan konteks sistem siap pakai untuk sesi troubleshooting berikutnya.

Penerapan Bertahap (4 Gelombang): Untuk mencegah konflik konfigurasi dan memudahkan rollback, 48 fitur di bawah ini sebaiknya dieksekusi dalam empat gelombang berdasarkan tingkat urgensi: Tier 1 (Stabilitas Hardware & Daya) → Tier 2 (Performa Server & Keamanan Inti) → Tier 3 (Otomasi Discord, Diagnostik, & Dokumentasi) → Tier 4 (Portal Web, Akses Remote, & Fitur Ekstra).

Rekapitulasi Prioritas Fitur TRPL Homelab (48 Fitur Terpilih)
Prioritas	Tier	Nama Fitur	Kategori	Spesifikasi & Catatan Khusus Anda
1	Tier 1 — Kritis	ZRAM Compressed Swap & OOM Priority Guard	Memori & Stabilitas	Kompresi swap di RAM (zstd/lz4) + proteksi oom_score_adj untuk sshd, tailscaled, dan wings
2	Tier 1 — Kritis	Proteksi Baterai & Emergency Graceful Shutdown	Daya & Hardware	Batas pengisian daya baterai 80–90%, pemicu shutdown aman darurat di kapasitas ≤ 15%
3	Tier 1 — Kritis	Prediksi Sisa Menit Baterai & Power-Flicker Debouncer	Daya & Hardware	Prediksi durasi hidup berbasis kapasitas real baterai & karakter beban server + peredam kedip listrik
4	Tier 1 — Kritis	Wi-Fi Anti-Sleep & Smart Auto-Reconnect	Jaringan	Nonaktifkan penghemat daya (wifi.powersave = 2) pada wlp3s0 + reset otomatis saat gateway putus
5	Tier 1 — Kritis	Container Memory & CPU Guardrails	Resource Isolation	Pembatasan mem_limit & cpus pada container non-game agar tidak menyita RAM server Minecraft
6	Tier 1 — Kritis	RAMDisk tmpfs Cache & Pengurang I/O HDD	Storage & Memori	Partisi tmpfs terbatas untuk /tmp dan sesi PHP Nextcloud guna menekan tulis acak di HDD 500 GB
7	Tier 1 — Kritis	SMART HDD Health Monitor & Pembersih Otomatis	Storage & Hardware	Pemantauan suhu dan reallocated sectors HDD via smartmontools + pembersihan cache Docker otomatis
8	Tier 1 — Kritis	Audit Integritas Database SQLite Otomatis	Integritas Data	Pemeriksaan PRAGMA integrity_check & backup atomik berkala untuk database NPM, Fail2Ban, dan monitor
9	Tier 1 — Kritis	Systemd Restart Backoff & Kernel Stability Hardening	Sistem Inti	Kebijakan restart backoff bertingkat pada layanan inti; diterapkan khusus pada jam sepi
10	Tier 1 — Kritis	NTP Clock Sync Cepat Pasca-Pindah Wi-Fi (chrony)	Jaringan & Auth	Sinkronisasi waktu sistem dalam milidetik setelah pindah Wi-Fi untuk menjaga kestabilan Tailscale & Xbox Auth
11	Tier 1 — Kritis	Thermal & CPU Frequency Governor Dinamis (thermald)	Suhu & Performa	Pengaturan frekuensi prosesor dan manajemen termal otomatis sesuai beban aktif server
12	Tier 2 — Tinggi	Auto-Sleep & Wake-on-Ping Server Minecraft	Performa Game	Mode hibernasi otomatis (Empty Server Hibernate) saat 0 pemain untuk menghemat CPU dan RAM
13	Tier 2 — Tinggi	Tuning Entity Activation & Chunk Save HDD	Performa Game	Penyetelan spigot.yml & paper-world-defaults.yml untuk meringankan antrean baca/tulis HDD 500 GB
14	Tier 2 — Tinggi	Optimasi Otomatis Database MariaDB	Database	Penjadwalan mysqlcheck --optimize & penyetelan buffer pool InnoDB pada ptero-db dan nc-db
15	Tier 2 — Tinggi	Fail2Ban Intrusion Guard	Keamanan	Pemblokiran otomatis IP penyerang (SSH/SFTP/NPM) selama 10 menit disertai laporan ke Discord
16	Tier 2 — Tinggi	Unattended Security Upgrades (Tanpa Auto-Reboot)	Keamanan	Pembaruan otomatis tambalan keamanan inti Ubuntu dengan pengaman agar tidak reboot paksa
17	Tier 2 — Tinggi	Audit Keamanan & Perubahan Konfigurasi Mingguan	Keamanan	Pemeriksaan izin file sensitif (.env, config.yml), aturan port UFW, dan skor keamanan ke Discord
18	Tier 2 — Tinggi	Docker Healthcheck Injection & Pembersih Image	Infrastruktur	Deteksi container hang via healthcheck + pembersihan mingguan dangling images
19	Tier 2 — Tinggi	Wake-on-LAN (WoL) & RTC Scheduled Wake-Up	Pemulihan Daya	Bangun otomatis via jadwal RTC BIOS (rtcwake) atau Magic Packet LAN setelah shutdown baterai 15%
20	Tier 3 — Menengah	Multi-Channel Discord Routing & Mode Maintenance	ChatOps Discord	Pengelompokan notifikasi dan perintah ke channel Discord berbeda agar rapi + perintah !mute
21	Tier 3 — Menengah	Upgrade Bot Discord ke Slash Commands (/) & Tombol	ChatOps Discord	Migrasi perintah bot ke / dengan autocomplete serta tombol kontrol interaktif (Start/Restart/Stop)
22	Tier 3 — Menengah	Auto-Profiler spark & Analisis Penyebab Lag	Diagnostik Game	Dipicu otomatis saat TPS < 14.5, menganalisis akar penyebab turunnya TPS, dan melapor ke Discord
23	Tier 3 — Menengah	Pelacak Proses Penyebab Disk Thrashing (iowait)	Diagnostik Sistem	Identifikasi otomatis proses Linux/container penyebab lonjakan beban baca/tulis HDD
24	Tier 3 — Menengah	Riwayat Telemetri Jangka Panjang SQLite	Monitoring	Penyimpanan metrik historis (CPU, suhu, RAM, TPS, uptime) di status-monitor untuk grafik 24 jam–7 hari
25	Tier 3 — Menengah	Monitor Kualitas Sinyal Wi-Fi (wlp3s0) & Jitter	Monitoring Jaringan	Pelacakan kekuatan sinyal (dBm), bitrate, dan fluktuasi ping jitter pada dashboard status
26	Tier 3 — Menengah	Generator Buku Panduan Pemulihan & Konteks AI	Dokumentasi	Pembuatan otomatis RECOVERY-MANUAL.md serta buku panduan konteks sistem format .md khusus AI
27	Tier 3 — Menengah	Notifikasi Login SSH Real-Time (pam_exec Hook)	Keamanan & Audit	Peringatan langsung ke channel Discord terpisah setiap sesi SSH dibuka atau ditutup
28	Tier 3 — Menengah	Audit Login Pemain & Whitelist Instan via Discord	Manajemen Game	Pencatatan riwayat masuk pemain Java/Bedrock + tombol cepat whitelist/blokir di Discord
29	Tier 3 — Menengah	Pelacak Update Otomatis Plugin Minecraft	Pemeliharaan Game	Pemindaian update seluruh plugin di semua server dari sumber modrinth.com dan spigotmc.org
30	Tier 3 — Menengah	Pemindai Update Image Docker & Celah Keamanan	Pemeliharaan Sistem	Pengecekan berkala rilis image baru (Diun / digest check) dengan notifikasi tanpa menimpa otomatis
31	Tier 3 — Menengah	Daily Morning Digest (Laporan Harian 07.00 WIB)	Reporting	Ringkasan terpadu uptime, suhu puncak, aktivitas pemain, sisa HDD, dan update tertunda setiap pagi
32	Tier 3 — Menengah	Nextcloud Background Cron & Thumbnail Pre-Gen	Cloud Storage	Eksekusi cron.php tiap 5 menit & pembuatan thumbnail di latar belakang agar galeri responsif
33	Tier 3 — Menengah	Integrasi Folder Backup ke Nextcloud (Read-Only)	Cloud & Backup	Mount /var/backups/homelab-configs ke Nextcloud lengkap dengan sistem rotasi otomatis
34	Tier 3 — Menengah	Pemangkas Chunk Tak Terpakai Otomatis	Storage Game	Pembersihan berkala wilayah peta yang hanya dilewati sesaat agar ukuran world di HDD tetap ramping
35	Tier 3 — Menengah	Optimasi Cache Skin & Geometri Cross-Play	Performa Game	Penyimpanan cache skin lokal (GeyserSkinManager) agar login pemain Bedrock lebih cepat
36	Tier 3 — Menengah	Auto-Host Minecraft Resource Pack & Hash SHA-1	Kustomisasi Game	Penyajian resource pack lewat NPM dengan sinkronisasi hash SHA-1 otomatis ke server.properties
37	Tier 4 — Ekstra	Local DNS & Ad-Blocker Jaringan (AdGuard Home)	Jaringan & DNS	Pemblokir iklan tingkat DNS + Split DNS domain lokal untuk Wi-Fi maupun klien Tailscale
38	Tier 4 — Ekstra	Tunnel Publik Tanpa Biaya (Rp 0)	Akses Publik	Peningkatan akses publik memakai opsi gratis tanpa biaya domain (subdomain gratis / Tailscale Funnel)
39	Tier 4 — Ekstra	DDNS Auto-Updater & Detektor Status CGNAT	Jaringan	Deteksi otomatis ketersediaan IP publik vs CGNAT serta pembaruan catatan Dynamic DNS
40	Tier 4 — Ekstra	Smart Universal Redirector (/go/<layanan>)	Gateway Portal	Rute pintasan cerdas di portal :80 yang menyesuaikan host aktif (lokal, mDNS, maupun Tailscale)
41	Tier 4 — Ekstra	Monitor Layanan Eksternal di Gateway Portal (:80)	Gateway Portal	Indikator status Mojang, Xbox Live/Geyser, Discord API, dan waktu respons layanan lokal
42	Tier 4 — Ekstra	Runbook Troubleshooting Interaktif di Portal (:80)	Gateway Portal	Panel panduan perintah pemulihan darurat siap salin yang tetap bisa diakses secara offline
43	Tier 4 — Ekstra	Quick File-Drop Portal (Kedaluwarsa Kustom)	Berbagi Berkas	Portal berbagi file cepat dengan pilihan waktu kedaluwarsa oleh pengguna (1 jam hingga 1 minggu)
44	Tier 4 — Ekstra	Web File & Config Quick-Editor (FileBrowser)	Manajemen Jarak Jauh	Penyunting berkas konfigurasi berbasis browser yang dikunci khusus pada IP Tailscale (:8085)
45	Tier 4 — Ekstra	Browser-Based Web Terminal (ttyd) via Tailscale	Manajemen Jarak Jauh	Akses terminal shell langsung dari browser khusus melalui jaringan pribadi Tailscale (:7681)
46	Tier 4 — Ekstra	Benchmark Kecepatan Internet & Bufferbloat	Diagnostik Jaringan	Pengukuran otomatis kecepatan unduh/unggah dan latensi beban saat server kosong (0 pemain)
47	Tier 4 — Ekstra	Sandbox Hosting Node.js & Python di Pterodactyl	Pengembangan	Penambahan Egg Node.js & Python di panel :8080 untuk menjalankan bot atau proyek kuliah
48	Tier 4 — Ekstra	Offloading Video Intel QSV & Manajemen Daya MX350	Akselerasi Hardware	Pemanfaatan Intel Quick Sync untuk transcoding + kontrol daya/CUDA pada NVIDIA GeForce MX350
Seluruh daftar prioritas di atas tetap dalam status siap tunggu (standby) sampai Anda memberikan instruksi gelombang mana yang ingin dieksekusi lebih dulu.

mari kita kerjakan 4 teratas terlebih dahulu

Penerapan gelombang pertama (4 prioritas teratas) difokuskan untuk mengamankan memori RAM 8 GB, mencegah kerusakan data dan degradasi baterai laptop saat listrik padam, memprediksi sisa waktu hidup baterai berdasarkan beban aktual server, serta menghilangkan lag spike akibat mode hemat daya Wi-Fi.

1. Prioritas #1 — ZRAM Compressed Swap (zstd) & OOM Priority Guard
Konfigurasi berikut membuat perangkat swap terkompresi 3 GB di dalam RAM dengan prioritas tertinggi (pri=100) agar lonjakan memori Java 25 dan PHP tidak langsung membebani HDD mekanis 500 GB, sekaligus mengunci skor perlindungan OOMScoreAdjust pada proses krusial (sshd, tailscaled, wings, docker):

Bash
# 1. Buat layanan systemd ZRAM 3GB (kompresi zstd)
sudo tee /usr/local/bin/homelab-zram-setup.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

ACTION="${1:-start}"

if [[ "$ACTION" == "stop" ]]; then
  swapoff /dev/zram0 2>/dev/null || true
  if [[ -e /sys/block/zram0/reset ]]; then
    echo 1 > /sys/block/zram0/reset
  fi
  exit 0
fi

if swapon --show=NAME --noheadings | grep -q '^/dev/zram0$'; then
  exit 0
fi

modprobe zram num_devices=1
if [[ -e /sys/block/zram0/reset ]]; then
  echo 1 > /sys/block/zram0/reset
fi

if grep -q 'zstd' /sys/block/zram0/comp_algorithm 2>/dev/null; then
  echo zstd > /sys/block/zram0/comp_algorithm
else
  echo lz4 > /sys/block/zram0/comp_algorithm
fi

echo 3G > /sys/block/zram0/disksize
mkswap -L homelab-zram /dev/zram0 >/dev/null
swapon -p 100 /dev/zram0
EOF

sudo chmod +x /usr/local/bin/homelab-zram-setup.sh

sudo tee /etc/systemd/system/homelab-zram.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab ZRAM Compressed Swap (3GB zstd)
DefaultDependencies=no
After=local-fs.target
Before=swap.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/homelab-zram-setup.sh start
ExecStop=/usr/local/bin/homelab-zram-setup.sh stop

[Install]
WantedBy=swap.target
EOF

# 2. Optimasi parameter paging kernel khusus ZRAM
sudo tee /etc/sysctl.d/99-homelab-opt.conf >/dev/null <<'EOF'
vm.swappiness=40
vm.page-cluster=0
vm.vfs_cache_pressure=50
vm.dirty_background_ratio=5
vm.dirty_ratio=15
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.core.rmem_max=4194304
net.core.wmem_max=4194304
EOF
sudo sysctl --system >/dev/null

# 3. Pasang OOM Priority Guard untuk layanan krusial
apply_oom_guard() {
  local svc="$1"
  local score="$2"
  if systemctl list-unit-files "${svc}.service" >/dev/null 2>&1; then
    sudo mkdir -p "/etc/systemd/system/${svc}.service.d"
    sudo tee "/etc/systemd/system/${svc}.service.d/oom-guard.conf" >/dev/null <<EOF
[Service]
OOMScoreAdjust=${score}
EOF
    local pid
    pid=$(systemctl show -p MainPID --value "${svc}.service" 2>/dev/null || echo "0")
    if [[ "$pid" -gt 1 && -w "/proc/${pid}/oom_score_adj" ]]; then
      echo "$score" | sudo tee "/proc/${pid}/oom_score_adj" >/dev/null
    fi
  fi
}

apply_oom_guard "ssh" "-900"
apply_oom_guard "tailscaled" "-900"
apply_oom_guard "NetworkManager" "-900"
apply_oom_guard "wings" "-700"
apply_oom_guard "docker" "-500"

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-zram.service
Verifikasi: Jalankan zramctl dan swapon --show; /dev/zram0 tampil berukuran 3G dengan algoritma zstd dan prioritas 100.

2. Prioritas #2 & #3 — Proteksi Baterai (80–90% & Shutdown ≤ 15%), Prediksi Sisa Menit, & Debouncer
Daemon latar belakang homelab-battery-guard.service memeriksa kondisi baterai setiap 15 detik dengan fitur berikut:

Pembatasan Pengisian 80–85%: Menerapkan charge_control_start_threshold=80 dan charge_control_end_threshold=85 (atau acer-wmi health mode bila didukung EC BIOS laptop).

Power-Flicker Debouncer: Memverifikasi ulang selama 10 detik sebelum menyatakan listrik padam agar kedipan listrik sesaat tidak memicu spam notifikasi ke Discord.

Prediksi Sisa Menit Real: Menghitung sisa waktu hidup baterai berdasarkan kapasitas penuh aktual (energy_full / kesehatan baterai %), daya watt saat ini, serta rata-rata beban server yang tersimpan di /var/lib/homelab/battery-state.json—menampilkan estimasi menit menuju batas darurat 15% maupun menuju 0%.

Emergency Graceful Shutdown (≤ 15%): Menyimpan world Minecraft (save-all), menghentikan seluruh container secara berurutan, lalu mematikan laptop dengan aman (systemctl poweroff).

Bash
sudo tee /usr/local/bin/homelab-battery-guard.py >/dev/null <<'EOF'
#!/usr/bin/env python3
import glob
import json
import os
import subprocess
import time

STATE_PATH = "/var/lib/homelab/battery-state.json"
NOTIFY_BIN = "/usr/local/bin/homelab-discord-notify.sh"
SHUTDOWN_THRESHOLD = 15
CHARGE_START = 80
CHARGE_END = 85
DEBOUNCE_SECONDS = 10


def read_int(path: str):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return int(f.read().strip())
    except Exception:
        return None


def read_str(path: str):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return f.read().strip()
    except Exception:
        return None


def find_battery_dir():
    for d in sorted(glob.glob("/sys/class/power_supply/BAT*")):
        if os.path.isdir(d):
            return d
    return None


def apply_charge_limits(bat_dir: str) -> str:
    start_p = os.path.join(bat_dir, "charge_control_start_threshold")
    end_p = os.path.join(bat_dir, "charge_control_end_threshold")
    acer_p = "/sys/bus/wmi/drivers/acer-wmi-battery/health_mode"

    if os.path.exists(end_p):
        try:
            if os.path.exists(start_p):
                with open(start_p, "w", encoding="utf-8") as f:
                    f.write(str(CHARGE_START))
            with open(end_p, "w", encoding="utf-8") as f:
                f.write(str(CHARGE_END))
            return f"Aktif ({CHARGE_START}%-{CHARGE_END}%)"
        except Exception as e:
            return f"Gagal set threshold ({e})"

    if os.path.exists(acer_p):
        try:
            with open(acer_p, "w", encoding="utf-8") as f:
                f.write("1")
            return "Aktif (Acer Health Mode 80%)"
        except Exception as e:
            return f"Gagal set Acer health_mode ({e})"

    return "BIOS/EC Tidak Ekspos Threshold"


def get_battery_metrics(bat_dir: str) -> dict:
    status = read_str(os.path.join(bat_dir, "status")) or "Unknown"
    cap = read_int(os.path.join(bat_dir, "capacity"))

    voltage_uv = read_int(os.path.join(bat_dir, "voltage_now")) or 11400000
    energy_now_uwh = read_int(os.path.join(bat_dir, "energy_now"))
    energy_full_uwh = read_int(os.path.join(bat_dir, "energy_full"))
    energy_design_uwh = read_int(os.path.join(bat_dir, "energy_full_design"))
    power_now_uw = read_int(os.path.join(bat_dir, "power_now"))

    if energy_now_uwh is None:
        charge_now = read_int(os.path.join(bat_dir, "charge_now"))
        if charge_now is not None:
            energy_now_uwh = int((charge_now * voltage_uv) / 1_000_000)

    if energy_full_uwh is None:
        charge_full = read_int(os.path.join(bat_dir, "charge_full"))
        if charge_full is not None:
            energy_full_uwh = int((charge_full * voltage_uv) / 1_000_000)

    if energy_design_uwh is None:
        charge_design = read_int(os.path.join(bat_dir, "charge_full_design"))
        if charge_design is not None:
            energy_design_uwh = int((charge_design * voltage_uv) / 1_000_000)

    if power_now_uw is None:
        current_ua = read_int(os.path.join(bat_dir, "current_now"))
        if current_ua is not None:
            power_now_uw = int((abs(current_ua) * voltage_uv) / 1_000_000)

    energy_now_wh = round((energy_now_uwh or 0) / 1_000_000, 2)
    energy_full_wh = round((energy_full_uwh or 0) / 1_000_000, 2)
    energy_design_wh = round((energy_design_uwh or 0) / 1_000_000, 2)
    power_now_w = round(abs(power_now_uw or 0) / 1_000_000, 2)

    if cap is None and energy_full_wh > 0:
        cap = max(0, min(100, round((energy_now_wh / energy_full_wh) * 100)))

    health_pct = 100.0
    if energy_design_wh > 0 and energy_full_wh > 0:
        health_pct = round(min(100.0, (energy_full_wh / energy_design_wh) * 100), 1)

    return {
        "status": status,
        "capacity": cap if cap is not None else -1,
        "energy_now_wh": energy_now_wh,
        "energy_full_wh": energy_full_wh,
        "energy_design_wh": energy_design_wh,
        "health_pct": health_pct,
        "power_now_w": power_now_w,
    }


def get_system_load_factor() -> float:
    try:
        load1 = os.getloadavg()[0]
        # Core i3-1115G4 memiliki 4 logical threads
        return round(min(4.0, load1 / 4.0), 2)
    except Exception:
        return 0.25


def load_state() -> dict:
    if os.path.exists(STATE_PATH):
        try:
            with open(STATE_PATH, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return {
        "ema_discharge_w": 9.5,
        "on_battery": False,
        "outage_start_ts": None,
        "outage_start_cap": None,
        "outage_start_wh": None,
        "flicker_count": 0,
        "warned_30": False,
        "warned_20": False,
    }


def save_state(state: dict):
    os.makedirs(os.path.dirname(STATE_PATH), exist_ok=True)
    tmp = STATE_PATH + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(state, f, indent=2)
    os.replace(tmp, STATE_PATH)


def notify(title: str, desc: str, color: int):
    if os.path.exists(NOTIFY_BIN):
        subprocess.run([NOTIFY_BIN, title, desc, str(color)], check=False)


def emergency_shutdown(metrics: dict, mins_to_zero: int):
    msg = (
        f"• **Kapasitas Baterai:** `{metrics['capacity']}%` (`{metrics['energy_now_wh']} Wh` / `{metrics['energy_full_wh']} Wh`)\n"
        f"• **Beban Daya Saat Ini:** `{metrics['power_now_w']} W` (Sisa estimasi ke 0%: `~{mins_to_zero} menit`)\n"
        f"• **Tindakan:** Menyimpan world Minecraft, menghentikan seluruh container database/web, dan mematikan laptop secara aman."
    )
    notify("🚨 DARURAT BATERAI ≤ 15% — AUTO SHUTDOWN", msg, 15158332)

    subprocess.run(
        ["docker", "exec", "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9", "rcon-cli", "save-all"],
        timeout=10,
        check=False,
    )
    time.sleep(2)
    subprocess.run(
        ["docker", "stop", "-t", "25", "f32b74ed-cbe2-49fc-8e19-d5f192bb846e", "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"],
        timeout=35,
        check=False,
    )
    subprocess.run(
        ["docker", "stop", "-t", "20", "nc-app", "nc-db", "nc-redis", "ptero-panel", "ptero-db", "ptero-redis", "npm", "status-monitor"],
        timeout=30,
        check=False,
    )
    subprocess.run(["sync"], check=False)
    subprocess.run(["systemctl", "poweroff"], check=False)


def main():
    bat_dir = find_battery_dir()
    if not bat_dir:
        return

    limit_status = apply_charge_limits(bat_dir)
    state = load_state()
    last_limit_check = time.time()

    while True:
        now = time.time()
        if now - last_limit_check >= 600:
            limit_status = apply_charge_limits(bat_dir)
            last_limit_check = now

        m = get_battery_metrics(bat_dir)
        status = m["status"]
        cap = m["capacity"]
        load_factor = get_system_load_factor()

        # Debouncer perubahan status AC <-> Baterai
        if status == "Discharging" and not state.get("on_battery", False):
            time.sleep(DEBOUNCE_SECONDS)
            m_recheck = get_battery_metrics(bat_dir)
            if m_recheck["status"] != "Discharging":
                state["flicker_count"] = int(state.get("flicker_count", 0)) + 1
                save_state(state)
                time.sleep(5)
                continue
            m = m_recheck
            status = m["status"]
            cap = m["capacity"]
            state["on_battery"] = True
            state["outage_start_ts"] = time.time()
            state["outage_start_cap"] = cap
            state["outage_start_wh"] = m["energy_now_wh"]
            state["warned_30"] = False
            state["warned_20"] = False

            eff_w = max(5.0, float(state.get("ema_discharge_w", 9.5)))
            if m["power_now_w"] >= 3.0:
                eff_w = round(0.5 * m["power_now_w"] + 0.5 * eff_w, 2)

            usable_wh = max(0.0, m["energy_now_wh"] - (SHUTDOWN_THRESHOLD / 100.0) * m["energy_full_wh"])
            mins_cutoff = int((usable_wh / eff_w) * 60) if eff_w > 0 else 0
            mins_zero = int((m["energy_now_wh"] / eff_w) * 60) if eff_w > 0 else 0

            notify(
                "⚡ Listrik Padam — Server Beralih ke Baterai",
                (
                    f"• **Kapasitas Saat Ini:** `{cap}%` (`{m['energy_now_wh']} Wh` / `{m['energy_full_wh']} Wh`)\n"
                    f"• **Kesehatan Baterai:** `{m['health_pct']}%` (Desain `{m['energy_design_wh']} Wh`)\n"
                    f"• **Konsumsi Daya Aktif:** `{eff_w} W` (Load CPU `{int(load_factor*100)}%`)\n"
                    f"• **Prediksi Bertahan (s/d Shutdown 15%):** `~{mins_cutoff} menit` (Total ke 0%: `~{mins_zero} menit`)"
                ),
                16098851,
            )

        elif status != "Discharging" and state.get("on_battery", False):
            time.sleep(5)
            m_recheck = get_battery_metrics(bat_dir)
            if m_recheck["status"] != "Discharging":
                dur_mins = max(1, int((time.time() - (state.get("outage_start_ts") or time.time())) / 60))
                used_pct = max(0, (state.get("outage_start_cap") or cap) - m_recheck["capacity"])
                state["on_battery"] = False
                state["outage_start_ts"] = None
                notify(
                    "🔌 Daya Listrik AC Kembali Normal",
                    (
                        f"• **Durasi Pemadaman:** `~{dur_mins} menit` (Baterai terpakai `{used_pct}%`)\n"
                        f"• **Kapasitas Baterai Kini:** `{m_recheck['capacity']}%` (`{m_recheck['status']}`)"
                    ),
                    1096065,
                )

        # Pembaruan model konsumsi daya & prediksi runtime real
        ema_w = float(state.get("ema_discharge_w", 9.5))
        if status == "Discharging":
            # Hitung laju debit aktual sejak listrik padam jika durasi > 2 menit
            session_w = None
            if state.get("outage_start_ts") and state.get("outage_start_wh"):
                elapsed_h = (time.time() - state["outage_start_ts"]) / 3600.0
                delta_wh = state["outage_start_wh"] - m["energy_now_wh"]
                if elapsed_h >= 0.033 and delta_wh > 0.05:
                    session_w = delta_wh / elapsed_h

            inst_w = m["power_now_w"] if m["power_now_w"] >= 3.0 else (7.5 + load_factor * 8.0)
            blended_w = (0.55 * session_w + 0.45 * inst_w) if session_w else inst_w
            ema_w = round(0.75 * ema_w + 0.25 * blended_w, 2)
            state["ema_discharge_w"] = max(4.5, min(35.0, ema_w))
        else:
            # Saat tercolok AC, sesuaikan baseline watt dengan karakter beban CPU saat ini
            estimated_baseline = round(7.0 + load_factor * 8.5, 2)
            ema_w = round(0.9 * ema_w + 0.1 * estimated_baseline, 2)
            state["ema_discharge_w"] = max(5.0, min(30.0, ema_w))

        eff_w = state["ema_discharge_w"]
        usable_wh = max(0.0, m["energy_now_wh"] - (SHUTDOWN_THRESHOLD / 100.0) * m["energy_full_wh"])
        mins_to_cutoff = int((usable_wh / eff_w) * 60) if eff_w > 0 else 0
        mins_to_zero = int((m["energy_now_wh"] / eff_w) * 60) if eff_w > 0 else 0

        state.update(
            {
                "status": status,
                "capacity": cap,
                "energy_now_wh": m["energy_now_wh"],
                "energy_full_wh": m["energy_full_wh"],
                "energy_design_wh": m["energy_design_wh"],
                "health_pct": m["health_pct"],
                "power_now_w": m["power_now_w"],
                "effective_draw_w": eff_w,
                "predicted_mins_to_15pct": mins_to_cutoff,
                "predicted_mins_to_0pct": mins_to_zero,
                "charge_limit_policy": limit_status,
                "shutdown_threshold_pct": SHUTDOWN_THRESHOLD,
                "updated_at": int(time.time()),
            }
        )
        save_state(state)

        # Peringatan bertingkat & pemicu shutdown darurat 15%
        if status == "Discharging" and cap >= 0:
            if cap <= 30 and not state.get("warned_30"):
                state["warned_30"] = True
                save_state(state)
                notify(
                    "🔋 Baterai Mencapai 30%",
                    f"Sisa estimasi sebelum *auto-shutdown* (15%): **~{mins_to_cutoff} menit** (`{eff_w} W`).",
                    16098851,
                )
            if cap <= 20 and not state.get("warned_20"):
                state["warned_20"] = True
                save_state(state)
                notify(
                    "⚠️ Baterai Kritis 20%",
                    f"Sisa estimasi sebelum *auto-shutdown* (15%): **~{mins_to_cutoff} menit**. Siapkan penyimpanan pekerjaan.",
                    15158332,
                )
            if cap <= SHUTDOWN_THRESHOLD:
                emergency_shutdown(m, mins_to_zero)
                return

        time.sleep(15)


if __name__ == "__main__":
    main()
EOF

sudo chmod +x /usr/local/bin/homelab-battery-guard.py

sudo tee /etc/systemd/system/homelab-battery-guard.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Battery Charge Limiter, Runtime Predictor & 15% Shutdown Guard
After=docker.service

[Service]
Type=simple
Restart=always
RestartSec=5
OOMScoreAdjust=-900
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-battery-guard.py

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-battery-guard.service
Verifikasi: Tunggu 3 detik lalu jalankan cat /var/lib/homelab/battery-state.json; JSON menampilkan health_pct, effective_draw_w, predicted_mins_to_15pct, serta status charge_limit_policy.

3. Prioritas #4 — Wi-Fi Anti-Sleep (wifi.powersave = 2) & Smart Auto-Reconnect
Konfigurasi ini menonaktifkan fitur penghemat daya kartu Wi-Fi secara permanen (baik melalui NetworkManager maupun iw), serta menambahkan penjaga koneksi otomatis ke homelab-watchdog.sh agar kartu Wi-Fi langsung menyambung ulang dan menyinkronkan IP saat gateway router terputus:

Bash
# 1. Nonaktifkan Wi-Fi Power Saving secara permanen
if [[ -d /etc/NetworkManager/conf.d ]]; then
  sudo tee /etc/NetworkManager/conf.d/wifi-powersave-off.conf >/dev/null <<'EOF'
[connection]
wifi.powersave = 2
EOF
fi

sudo tee /usr/local/bin/homelab-wifi-guard.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="/var/log/homelab-watchdog.log"
FAIL_FILE="/var/lib/homelab/failures/wifi.count"
mkdir -p /var/lib/homelab/failures

log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] [WIFI] $*" | tee -a "$LOG_FILE"
}

WIFI_IFACE=$(iw dev 2>/dev/null | awk '$1=="Interface"{print $2; exit}')
WIFI_IFACE="${WIFI_IFACE:-wlp3s0}"

# Pastikan power_save selalu OFF setiap siklus
iw dev "$WIFI_IFACE" set power_save off >/dev/null 2>&1 || true

GW_IP=$(ip -4 route show default dev "$WIFI_IFACE" 2>/dev/null | awk '/default/ {print $3; exit}')
if [[ -z "${GW_IP:-}" ]]; then
  GW_IP=$(ip -4 route show default 2>/dev/null | awk '/default/ {print $3; exit}')
fi

if [[ -n "${GW_IP:-}" ]] && ping -c 2 -W 2 "$GW_IP" >/dev/null 2>&1; then
  if [[ -f "$FAIL_FILE" ]]; then
    rm -f "$FAIL_FILE"
    log "Koneksi Wi-Fi ($WIFI_IFACE -> $GW_IP) kembali normal."
    /usr/local/bin/homelab-sync-ip.sh --force >/dev/null 2>&1 || true
  fi
  exit 0
fi

COUNT=0
[[ -f "$FAIL_FILE" ]] && COUNT=$(cat "$FAIL_FILE")
COUNT=$((COUNT + 1))
echo "$COUNT" > "$FAIL_FILE"
log "Gateway Wi-Fi tidak merespons (percobaan pemulihan ke-$COUNT pada $WIFI_IFACE)..."

if command -v nmcli >/dev/null 2>&1; then
  if [[ "$COUNT" -le 2 ]]; then
    nmcli device connect "$WIFI_IFACE" >/dev/null 2>&1 || true
  else
    nmcli radio wifi off >/dev/null 2>&1 || true
    sleep 3
    nmcli radio wifi on >/dev/null 2>&1 || true
    sleep 4
    nmcli device connect "$WIFI_IFACE" >/dev/null 2>&1 || true
  fi
else
  ip link set "$WIFI_IFACE" down >/dev/null 2>&1 || true
  sleep 2
  ip link set "$WIFI_IFACE" up >/dev/null 2>&1 || true
  wpa_cli -i "$WIFI_IFACE" reconfigure >/dev/null 2>&1 || true
  systemctl restart systemd-networkd >/dev/null 2>&1 || true
fi

sleep 3
/usr/local/bin/homelab-sync-ip.sh --force >/dev/null 2>&1 || true
EOF

sudo chmod +x /usr/local/bin/homelab-wifi-guard.sh
sudo /usr/local/bin/homelab-wifi-guard.sh

# 2. Integrasikan ke homelab-watchdog.sh
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-watchdog.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

if "/usr/local/bin/homelab-wifi-guard.sh" not in txt:
    txt = txt.replace(
        "# 2. Pastikan IP sinkron jika networkd-dispatcher terlewat",
        "# 1b. Pastikan Wi-Fi anti-sleep aktif & auto-reconnect jika gateway putus\n/usr/local/bin/homelab-wifi-guard.sh >/dev/null 2>&1 || true\n\n# 2. Pastikan IP sinkron jika networkd-dispatcher terlewat",
        1,
    )
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY
Verifikasi: Jalankan iw dev wlp3s0 get power_save; output menampilkan Power save: off.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 28 dari 151
FILE-INI          : part_028_dari_151.md
KATA-GLOBAL       : #108,539 s.d. #112,595 dari 650,101 kata
SHA256-ISI        : ed000aa18479
ID-KELUAR         : [BATAS-028]  --> cocokkan dengan ID-MASUK di awal part_029_dari_151.md
BERLANJUT-KE      : part_029_dari_151.md (dimulai di kata global #112,596)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... f: f.write(txt) PY Verifikasi: Jalankan iw dev wlp3s0 get power_save; output menampilkan Power save: off."
AWAL-BAGIAN-BARU  : "4. Integrasi Prediksi Baterai & ZRAM ke Dashboard (:8090), Discord !status, & Snapshot Langkah terakhir ..."
=============================================================== -->
