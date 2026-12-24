<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 44 dari 151
FILE-INI          : part_044_dari_151.md
KATA-GLOBAL       : #173,133 s.d. #177,139 dari 650,101 kata (4,007 kata)
SHA256-ISI        : 52dcf5a96882
ID-MASUK          : [BATAS-043]  <-- cocokkan dengan ID-KELUAR di akhir part_043_dari_151.md
TERSAMBUNG-DARI   : part_043_dari_151.md (berakhir di kata global #173,132)
AKHIR-BAGIAN-LALU : "... -e "\n=== 5. NETWORK, FIREWALL & TUNNELS ===" ufw status verbose tailscale status ss -tulpn"
AWAL-BAGIAN-INI   : "echo -e "\n=== 6. HOMELAB-DOCTOR OUTPUT ===" command -v homelab-doctor >/dev/null && homelab-doctor || echo ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
  echo -e "\n=== 6. HOMELAB-DOCTOR OUTPUT ==="
  command -v homelab-doctor >/dev/null && homelab-doctor || echo "homelab-doctor not in PATH"
} > "$OUT" 2>&1
echo "Selesai. Ukuran file: $(du -h "$OUT" | cut -f1)"
'
Verifikasi: Pastikan terminal menampilkan pesan Selesai. Ukuran file: ... tanpa pesan error izin akses (Permission denied).

Tampilkan atau Unduh Hasil Audit untuk Dianalisis
Cetak isi laporan tersebut ke layar terminal (atau salin seluruh isinya ke dalam percakapan ini):

Bash
cat /tmp/evknz-full-audit.txt
Verifikasi: Pastikan keenam bagian (=== 1. SYSTEM, TIME & HARDWARE === hingga === 6. HOMELAB-DOCTOR OUTPUT ===) muncul lengkap dan setiap nilai kredensial sensitif sudah terganti menjadi [REDACTED].

Bersihkan File Sementara Setelah Selesai
Setelah hasil audit disalin, hapus file laporan dari /tmp agar direktori sementara tetap bersih:

Bash
sudo rm -f /tmp/evknz-full-audit.txt
Verifikasi: Jalankan ls /tmp/evknz-full-audit.txt dan pastikan muncul keterangan No such file or directory.

Tempelkan (paste) output dari langkah ke-2 di sini—saya akan membedah seluruh isi konfigurasi, urutan eksekusi skrip, dependensi systemd, hingga potensi bug tersembunyi di setiap lapisan server Anda.

evankece325@evknz:~$ sudo bash -c '

OUT="/tmp/evknz-full-audit.txt"

{

echo "=== 1. SYSTEM, TIME & HARDWARE ==="

hostnamectl

echo "--- TIMEDATECTL ---"

timedatectl

echo "--- RTC & WAKEALARM ---"

cat /sys/class/rtc/rtc0/wakealarm 2>/dev/null || echo "wakealarm empty"

cat /proc/driver/rtc 2>/dev/null | head -n 20

echo "--- ACPI WAKEUP ---"

cat /proc/acpi/wakeup

echo "--- BATTERY & POWER ---"

grep -H . /sys/class/power_supply/BAT*/* 2>/dev/null | grep -E "status|capacity|charge_|energy_|voltage_now"

echo "--- MEMORY, ZRAM & DISK ---"

free -h

swapon --show

df -h -x tmpfs -x devtmpfs



echo -e "\n=== 2. SYSTEMD SERVICES, TIMERS & GETTY ==="

systemctl list-units --type=service --state=failed --no-pager

systemctl list-units "homelab*" "ptero*" "wings*" "docker*" "cloudflared*" "tailscaled*" --all --no-pager

systemctl list-timers --all --no-pager

echo "--- GETTY@TTY1 OVERRIDE ---"

systemctl cat getty@tty1.service --no-pager

echo "--- HOMELAB UNIT FILES ---"

for u in /etc/systemd/system/homelab* /etc/systemd/system/sync-*; do

[ -f "$u" ] && echo ">>> $u <<<" && cat "$u"

done



echo -e "\n=== 3. CUSTOM SCRIPTS (/usr/local/bin) ==="

ls -la /usr/local/bin/

for s in /usr/local/bin/homelab* /usr/local/bin/sync-*; do

if [ -f "$s" ]; then

echo -e "\n>>> SCRIPT: $s <<<"

sed -E "s/(TOKEN|PASSWORD|SECRET|WEBHOOK|KEY|PASS)[[:space:]]*=[[:space:]]*[\"'\'']?[^\"'\''#]+/\\1=\"[REDACTED]\"/gi" "$s"

fi

done



echo -e "\n=== 4. DOCKER CONTAINERS, NETWORKS & VOLUMES ==="

docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"

docker network ls

docker volume ls



echo -e "\n=== 5. NETWORK, FIREWALL & TUNNELS ==="

ufw status verbose

tailscale status

ss -tulpn



echo -e "\n=== 6. HOMELAB-DOCTOR OUTPUT ==="

command -v homelab-doctor >/dev/null && homelab-doctor || echo "homelab-doctor not in PATH"

} > "$OUT" 2>&1

echo "Selesai. Ukuran file: $(du -h "$OUT" | cut -f1)"

'

Selesai. Ukuran file: 260K

evankece325@evknz:~$ cat /tmp/evknz-full-audit.txt

=== 1. SYSTEM, TIME & HARDWARE ===

Static hostname: evknz

Icon name: computer-laptop

Chassis: laptop 💻

Machine ID: ea8912b779ab4fb699c25ef664f1c11f

Boot ID: bdd6436af6c44affab658296b9c48dac

Product UUID: 52661ab4-8b8d-ed11-80ea-088fc389a1de

Operating System: Ubuntu 26.04.1 LTS

Kernel: Linux 7.0.0-48-generic

Architecture: x86-64

Hardware Vendor: Acer

Hardware Model: Aspire A514-54G

Hardware Serial: NXA1RSN0043020D0013400

Hardware SKU: 0000000000000000

Hardware Version: V1.34

Firmware Version: V1.34

Firmware Date: Fri 2023-04-21

Firmware Age: 3y 7month 3w 1d

--- TIMEDATECTL ---

Local time: Sab 2026-12-12 21:29:42 WIB

Universal time: Sab 2026-12-12 14:29:42 UTC

RTC time: Sab 2026-12-12 14:29:42

Time zone: Asia/Jakarta (WIB, +0700)

System clock synchronized: yes

NTP service: active

RTC in local TZ: no

--- RTC & WAKEALARM ---

1797116400

rtc_time : 14:29:42

rtc_date : 2026-12-12

alrm_time : 23:00:00

alrm_date : 2026-12-12

alarm_IRQ : yes

alrm_pending : no

update IRQ enabled : no

periodic IRQ enabled : no

periodic IRQ frequency : 1024

max user IRQ frequency : 64

24hr : yes

periodic_IRQ : no

update_IRQ : no

HPET_emulated : no

BCD : yes

DST_enable : no

periodic_freq : 1024

batt_status : okay

--- ACPI WAKEUP ---

Device S-state Status Sysfs node

PEG0 S4 *enabled pci:0000:00:06.0

PEGP S4 *disabled pci:0000:01:00.0

*disabled auxiliary:acpi.video_bus.0

PEG1 S4 *disabled

PEGP S4 *disabled

PEG2 S4 *disabled

PEGP S4 *disabled

XHCI S4 *enabled pci:0000:00:14.0

XDCI S4 *disabled

HDAS S4 *disabled pci:0000:00:1f.3

RP01 S4 *disabled

PXSX S4 *disabled

RP02 S4 *disabled

PXSX S4 *disabled

RP03 S4 *disabled

PXSX S4 *disabled

RP04 S4 *disabled

PXSX S4 *disabled

RP05 S4 *disabled

PXSX S4 *disabled

RP06 S4 *disabled

PXSX S4 *disabled

RP07 S4 *disabled

PXSX S4 *disabled

RP08 S4 *disabled

PXSX S4 *disabled

RP09 S4 *enabled pci:0000:00:1d.0

PXSX S4 *enabled pci:0000:02:00.0

RP10 S4 *enabled pci:0000:00:1d.1

PXSX S4 *disabled pci:0000:03:00.0

RP11 S4 *disabled

PXSX S4 *disabled

RP12 S4 *disabled

PXSX S4 *disabled

RP13 S4 *disabled

PXSX S4 *disabled

RP14 S4 *disabled

PXSX S4 *disabled

RP15 S4 *disabled

PXSX S4 *disabled

RP16 S4 *disabled

PXSX S4 *disabled

RP17 S4 *disabled

PXSX S4 *disabled

RP18 S4 *disabled

PXSX S4 *disabled

RP19 S4 *disabled

PXSX S4 *disabled

RP20 S4 *disabled

PXSX S4 *disabled

RP21 S4 *disabled

PXSX S4 *disabled

RP22 S4 *disabled

PXSX S4 *disabled

RP23 S4 *disabled

PXSX S4 *disabled

RP24 S4 *disabled

PXSX S4 *disabled

CNVW S4 *disabled

AWAC S4 *disabled

PWRB S4 *enabled platform:PNP0C0C:00

--- BATTERY & POWER ---

/sys/class/power_supply/BAT1/capacity:95

/sys/class/power_supply/BAT1/capacity_level:Normal

/sys/class/power_supply/BAT1/charge_full:2748000

/sys/class/power_supply/BAT1/charge_full_design:4200000

/sys/class/power_supply/BAT1/charge_now:2602000

/sys/class/power_supply/BAT1/status:Charging

/sys/class/power_supply/BAT1/voltage_now:12283000

--- MEMORY, ZRAM & DISK ---

total used free shared buff/cache available

Mem: 18Gi 1,6Gi 15Gi 82Mi 2,7Gi 17Gi

Swap: 10Gi 2,8Mi 10Gi

NAME TYPE SIZE USED PRIO

/swap.img file 8G 0B -1

/dev/zram0 partition 3G 2,8M 100

Filesystem Size Used Avail Use% Mounted on

/dev/sda4 312G 25G 272G 9% /

efivarfs 184K 169K 10K 95% /sys/firmware/efi/efivars

/dev/sda1 196M 38M 159M 20% /boot/efi

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/cde5c153e2cb1ac9ed62f12df41123ec76f7a06c2dc06d45ab4e27407d1382d4

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/108d6f5d2ed5385ca7fd1fc0c1883322e79ce4b5de2c25b1dc6305baba731d14

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/6185430265f739782c436c7a7cd89195a505242d84acafb4135ddc5d3cd135d0

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/79bd536055c28591141c614cba7459372fb9db26b1e4475909fa43053675d161

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/6d434c882cd53996ef0599c27aa7923328b0eb42c7c8d5e493600d6dbcbef38a

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/ded57da611600cab1165917a360c5509d1ee9f3035d49d9bb59af811a365a6c9

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/4e787bae8044c7e973c694171134291bd5247bf6b9f833ecb5e8de28ac6b122f

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/2f0a232442b9076c4d28db4d1d56226d42cb450d9881b2fa4ec5f4043ad021c8

overlay 312G 25G 272G 9% /var/lib/docker/rootfs/overlayfs/ed26e2062f7672fa0d4764667905a8d187349d49451441ff6fbba3274a978d5a



=== 2. SYSTEMD SERVICES, TIMERS & GETTY ===

UNIT LOAD ACTIVE SUB DESCRIPTION

● wings.service loaded failed failed Pterodactyl Wings Daemon



Legend: LOAD → Reflects whether the unit definition was properly loaded.

ACTIVE → The high-level unit activation state, i.e. generalization of SUB.

SUB → The low-level unit activation state, values depend on unit type.



1 loaded units listed.

UNIT LOAD ACTIVE SUB DESCRIPTION

homelab-web-action.path loaded active waiting Pantau Permintaan Tombol Kontrol Web Status Monitor

docker-108d6f5d2ed5385ca7fd1fc0c1883322e79ce4b5de2c25b1dc6305baba731d14.scope loaded active running libcontainer container 108d6f5d2ed5385ca7fd1fc0c1883322e79ce4b5de2c25b1dc6305baba731d14

docker-2f0a232442b9076c4d28db4d1d56226d42cb450d9881b2fa4ec5f4043ad021c8.scope loaded active running libcontainer container 2f0a232442b9076c4d28db4d1d56226d42cb450d9881b2fa4ec5f4043ad021c8

docker-4e787bae8044c7e973c694171134291bd5247bf6b9f833ecb5e8de28ac6b122f.scope loaded active running libcontainer container 4e787bae8044c7e973c694171134291bd5247bf6b9f833ecb5e8de28ac6b122f

docker-6185430265f739782c436c7a7cd89195a505242d84acafb4135ddc5d3cd135d0.scope loaded active running libcontainer container 6185430265f739782c436c7a7cd89195a505242d84acafb4135ddc5d3cd135d0

docker-6d434c882cd53996ef0599c27aa7923328b0eb42c7c8d5e493600d6dbcbef38a.scope loaded active running libcontainer container 6d434c882cd53996ef0599c27aa7923328b0eb42c7c8d5e493600d6dbcbef38a

docker-79bd536055c28591141c614cba7459372fb9db26b1e4475909fa43053675d161.scope loaded active running libcontainer container 79bd536055c28591141c614cba7459372fb9db26b1e4475909fa43053675d161

docker-cde5c153e2cb1ac9ed62f12df41123ec76f7a06c2dc06d45ab4e27407d1382d4.scope loaded active running libcontainer container cde5c153e2cb1ac9ed62f12df41123ec76f7a06c2dc06d45ab4e27407d1382d4

docker-ded57da611600cab1165917a360c5509d1ee9f3035d49d9bb59af811a365a6c9.scope loaded active running libcontainer container ded57da611600cab1165917a360c5509d1ee9f3035d49d9bb59af811a365a6c9

docker-ed26e2062f7672fa0d4764667905a8d187349d49451441ff6fbba3274a978d5a.scope loaded active running libcontainer container ed26e2062f7672fa0d4764667905a8d187349d49451441ff6fbba3274a978d5a

cloudflared-update.service loaded inactive dead Update cloudflared

cloudflared.service loaded active running Cloudflare Tunnel client

docker.service loaded active running Docker Application Container Engine

homelab-backup-retry.service loaded inactive dead TRPL Homelab Deferred Backup Retry Runner

homelab-battery-guard.service loaded active running TRPL Homelab Battery Charge Limiter, Runtime Predictor & 15% Shutdown Guard

homelab-cf-sync.service loaded inactive dead TRPL Homelab Cloudflare DDNS & Quick Tunnel Health Sync

homelab-container-guardrails.service loaded active exited TRPL Homelab Container Memory & CPU Guardrails

homelab-cpu-governor.service loaded active running TRPL Homelab Dynamic CPU Frequency & Thermal Governor

homelab-db-optimize.service loaded inactive dead TRPL Homelab MariaDB InnoDB Tuning & Table Optimization

homelab-ddos-guard.service loaded active exited TRPL Homelab Anti-DDoS & Connection Rate-Limit Guard

homelab-disk-health.service loaded inactive dead TRPL Homelab SMART HDD Health & Storage Cleaner

homelab-docker-cleanup.service loaded inactive dead TRPL Homelab Weekly Docker Dangling Image & Build Cache Pruner

homelab-docker-updates.service loaded inactive dead TRPL Homelab Safe Docker Image Digest Checker (Dry-Run)

homelab-docs-gen.service loaded inactive dead TRPL Homelab Recovery Manual & AI Context Generator

homelab-dr-drill.service loaded inactive dead TRPL Homelab Scheduled Disaster Recovery Archive Integrity Drill

homelab-fd-monitor.service loaded inactive dead TRPL Homelab Zombie Process & File Descriptor Leak Monitor

homelab-iowait-guard.service loaded active running TRPL Homelab HDD iowait Thrashing & Culprit Finder

homelab-ip-watchdog.service loaded inactive dead Sinkronisasi IP Homelab (Async & Watchdog)

homelab-log-vacuum.service loaded inactive dead TRPL Homelab Weekly Journal & Container Log Vacuum

homelab-mc-hibernator.service loaded active running TRPL Homelab Minecraft Auto-Sleep & Wake-on-Connect Daemon

homelab-mc-lag-profiler.service loaded active running TRPL Homelab Minecraft Auto-Profiler (Spark) & Lag Analyzer

homelab-mc-plugin-check.service loaded inactive dead TRPL Homelab Minecraft Plugin Update Checker (Modrinth & SpigotMC)

homelab-mc-world-audit.service loaded inactive dead TRPL Homelab Minecraft World Size & Integrity Auditor

homelab-monthly-report.service loaded inactive dead TRPL Homelab Monthly CSV & PDF Report Exporter

homelab-nc-cleanup.service loaded inactive dead TRPL Homelab Nextcloud Session, Trashbin & Version Cleaner

homelab-perm-guard.service loaded inactive dead TRPL Homelab Docker Volume Ownership & Permission Guard

homelab-security-audit.service loaded inactive dead TRPL Homelab Weekly Security & Config Drift Audit

homelab-security-report.service loaded inactive dead TRPL Homelab Unattended Security Upgrades Reporter

homelab-sqlite-audit.service loaded inactive dead TRPL Homelab SQLite Integrity Audit & Atomic Backup

homelab-ssl-check.service loaded inactive dead TRPL Homelab SSL Certificate & Domain Expiration Checker

homelab-sync-ip.service loaded inactive dead Auto-Sync IP Wi-Fi Homelab Services

homelab-telemetry.service loaded inactive dead TRPL Homelab SQLite Telemetry Collector

homelab-watchdog.service loaded inactive dead TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog

homelab-web-action.service loaded inactive dead TRPL Homelab Web Dashboard Action Executor

homelab-weekly-digest.service loaded inactive dead TRPL Homelab Weekly Health Digest Reporter

homelab-wifi-quality.service loaded active running TRPL Homelab Wi-Fi Signal & Jitter Quality Monitor

homelab-wifi-watchdog.service loaded active running TRPL Homelab NetworkManager Wi-Fi Watchdog & Auto-Reconnect

homelab-wol.service loaded active exited TRPL Homelab Enable Wake-on-LAN (Magic Packet)

homelab-zram-balancer.service loaded active running TRPL Homelab Dynamic Swap & ZRAM Pressure Balancer

homelab-zram.service loaded active exited TRPL Homelab ZRAM Compressed Swap (3GB zstd)

tailscaled.service loaded active running Tailscale node agent

● wings.service loaded failed failed Pterodactyl Wings Daemon

docker.socket loaded active running Docker Socket for the API

cloudflared-update.timer loaded active waiting Update cloudflared

homelab-backup-retry.timer loaded active waiting Periksa & Jalankan Ulang Backup Tertunda Setiap 15 Menit

homelab-cf-sync.timer loaded active waiting Sinkronisasi Cloudflare DDNS & Tunnel Health Setiap 10 Menit

homelab-db-optimize.timer loaded active waiting Jalankan Optimasi Database MariaDB Setiap Tanggal 1 & 15 Pukul 03:45 WIB

homelab-disk-health.timer loaded active waiting Jalankan Audit SMART HDD & Pembersihan Disk Setiap 6 Jam

homelab-docker-cleanup.timer loaded active waiting Jalankan Pembersihan Image Docker Mingguan Setiap Hari Minggu Pukul 04:15 WIB

homelab-docker-updates.timer loaded active waiting Periksa Pembaruan Image Docker (Dry-Run) Setiap Kamis & Minggu Pukul 06:30 WIB

homelab-docs-gen.timer loaded active waiting Perbarui Dokumentasi Pemulihan Setiap Hari Minggu Pukul 04:30 WIB

homelab-dr-drill.timer loaded active waiting Jalankan Simulasi Uji Pemulihan Bencana Setiap Minggu Pukul 07:15 WIB

homelab-fd-monitor.timer loaded active waiting Pantau Proses Zombie & Kebocoran FD Setiap 2 Menit

homelab-ip-watchdog.timer loaded active waiting Cek Perubahan IP Homelab Setiap 30 Detik

homelab-log-vacuum.timer loaded active waiting Jalankan Kompresi & Pembersihan Log Mingguan Setiap Minggu Pukul 05:45 WIB

homelab-mc-plugin-check.timer loaded active waiting Periksa Pembaruan Plugin Minecraft Setiap Rabu & Minggu Pukul 05:30 WIB

homelab-mc-world-audit.timer loaded active waiting Jalankan Audit Dunia Minecraft Setiap Hari Pukul 04:50 WIB

homelab-monthly-report.timer loaded active waiting Ekspor Laporan Bulanan CSV & PDF Setiap Tanggal 1 Pukul 07:00 WIB

homelab-nc-cleanup.timer loaded active waiting Jalankan Pembersihan Nextcloud Setiap Rabu & Minggu Pukul 06:15 WIB

homelab-perm-guard.timer loaded active waiting Audit Izin Volume Pterodactyl & Nextcloud Setiap Hari Pukul 06:45 WIB

homelab-security-audit.timer loaded active waiting Jalankan Audit Keamanan Mingguan Setiap Hari Minggu Pukul 04:00 WIB

homelab-security-report.timer loaded active waiting Periksa Laporan Tambalan Keamanan Setiap Hari Pukul 06:45 WIB

homelab-sqlite-audit.timer loaded active waiting Jalankan Audit Integritas SQLite Setiap Hari Pukul 03:15 WIB

homelab-ssl-check.timer loaded active waiting Periksa Masa Berlaku Sertifikat SSL Setiap Hari Pukul 05:10 WIB

homelab-telemetry.timer loaded active waiting Rekam Telemetri Sistem ke SQLite Setiap 2 Menit

homelab-watchdog.timer loaded active waiting Jalankan TRPL Homelab Watchdog setiap 1 menit

homelab-weekly-digest.timer loaded active waiting Kirim Laporan Kesehatan Mingguan Setiap Minggu Pukul 08:00 WIB



Legend: LOAD → Reflects whether the unit definition was properly loaded.

ACTIVE → The high-level unit activation state, i.e. generalization of SUB.

SUB → The low-level unit activation state, values depend on unit type.



77 loaded units listed.

To show all installed unit files use 'systemctl list-unit-files'.

NEXT LEFT LAST PASSED UNIT ACTIVATES

Sat 2026-12-12 21:29:51 WIB 9s Sat 2026-12-12 21:29:21 WIB 20s ago homelab-ip-watchdog.timer homelab-ip-watchdog.service

Sat 2026-12-12 21:30:00 WIB 17s Sat 2026-12-12 21:20:01 WIB 9min ago sysstat-collect.timer sysstat-collect.service

Sat 2026-12-12 21:30:36 WIB 54s Sat 2026-12-12 21:28:36 WIB 1min 5s ago homelab-fd-monitor.timer homelab-fd-monitor.service

Sat 2026-12-12 21:30:36 WIB 54s Sat 2026-12-12 21:28:36 WIB 1min 5s ago homelab-telemetry.timer homelab-telemetry.service

Sat 2026-12-12 21:30:36 WIB 54s Sat 2026-12-12 21:29:36 WIB 5s ago homelab-watchdog.timer homelab-watchdog.service

Sat 2026-12-12 21:36:36 WIB 6min Sat 2026-12-12 21:21:36 WIB 8min ago homelab-backup-retry.timer homelab-backup-retry.service

Sat 2026-12-12 21:37:03 WIB 7min Sat 2026-12-12 21:27:03 WIB 2min 38s ago homelab-cf-sync.timer homelab-cf-sync.service

Sat 2026-12-12 22:16:51 WIB 47min Sat 2026-12-12 16:16:51 WIB 5h 12min ago homelab-disk-health.timer homelab-disk-health.service

Sat 2026-12-12 22:23:10 WIB 53min Sat 2026-12-12 21:00:46 WIB 28min ago fwupd-refresh.timer fwupd-refresh.service

Sun 2026-12-13 00:00:00 WIB 2h 30min Sat 2026-12-12 10:14:19 WIB 11h ago dpkg-db-backup.timer dpkg-db-backup.service

Sun 2026-12-13 00:00:00 WIB 2h 30min - - sysstat-rotate.timer sysstat-rotate.service

Sun 2026-12-13 00:07:00 WIB 2h 37min - - sysstat-summary.timer sysstat-summary.service

Sun 2026-12-13 00:47:48 WIB 3h 18min Sat 2026-12-12 10:32:03 WIB 10h ago logrotate.timer logrotate.service

Sun 2026-12-13 01:37:09 WIB 4h 7min Sat 2026-12-12 17:02:26 WIB 4h 27min ago man-db.timer man-db.service

Sun 2026-12-13 02:12:38 WIB 4h 42min - - cloudflared-update.timer cloudflared-update.service

Sun 2026-12-13 03:10:29 WIB 5h 40min Mon 2026-12-07 21:55:42 WIB - xfs_scrub_all.timer xfs_scrub_all.service

Sun 2026-12-13 03:10:43 WIB 5h 41min Mon 2026-12-07 21:55:42 WIB - e2scrub_all.timer e2scrub_all.service

Sun 2026-12-13 03:15:00 WIB 5h 45min Sat 2026-12-12 10:15:00 WIB 11h ago homelab-sqlite-audit.timer homelab-sqlite-audit.service

Sun 2026-12-13 04:00:00 WIB 6h Thu 2026-12-10 12:14:26 WIB - homelab-security-audit.timer homelab-security-audit.service

Sun 2026-12-13 04:15:00 WIB 6h Thu 2026-12-10 12:14:44 WIB - homelab-docker-cleanup.timer homelab-docker-cleanup.service

Sun 2026-12-13 04:30:00 WIB 7h Thu 2026-12-10 15:22:18 WIB - homelab-docs-gen.timer homelab-docs-gen.service

Sun 2026-12-13 04:50:00 WIB 7h Sat 2026-12-12 11:50:16 WIB 9h ago homelab-mc-world-audit.timer homelab-mc-world-audit.service

Sun 2026-12-13 05:10:00 WIB 7h Sat 2026-12-12 12:10:22 WIB 9h ago homelab-ssl-check.timer homelab-ssl-check.service

Sun 2026-12-13 05:30:00 WIB 8h Thu 2026-12-10 17:15:51 WIB - homelab-mc-plugin-check.timer homelab-mc-plugin-check.service

Sun 2026-12-13 05:45:00 WIB 8h Thu 2026-12-10 17:22:46 WIB - homelab-log-vacuum.timer homelab-log-vacuum.service

Sun 2026-12-13 06:15:00 WIB 8h Fri 2026-12-11 12:09:14 WIB - homelab-nc-cleanup.timer homelab-nc-cleanup.service

Sun 2026-12-13 06:30:00 WIB 9h Fri 2026-12-11 12:13:52 WIB - homelab-docker-updates.timer homelab-docker-updates.service

Sun 2026-12-13 06:44:18 WIB 9h Sat 2026-12-12 13:54:21 WIB 7h ago apt-daily-upgrade.timer apt-daily-upgrade.service

Sun 2026-12-13 06:45:00 WIB 9h Sat 2026-12-12 13:45:26 WIB 7h ago homelab-perm-guard.timer homelab-perm-guard.service

Sun 2026-12-13 06:45:00 WIB 9h Sat 2026-12-12 13:45:26 WIB 7h ago homelab-security-report.timer homelab-security-report.service

Sun 2026-12-13 07:15:00 WIB 9h Fri 2026-12-11 12:16:41 WIB - homelab-dr-drill.timer homelab-dr-drill.service

Sun 2026-12-13 08:00:00 WIB 10h Thu 2026-12-10 17:23:09 WIB - homelab-weekly-digest.timer homelab-weekly-digest.service

Sun 2026-12-13 08:32:20 WIB 11h Sat 2026-12-12 21:26:29 WIB 3min 12s ago motd-news.timer motd-news.service

Sun 2026-12-13 10:19:06 WIB 12h Sat 2026-12-12 10:19:06 WIB 11h ago update-notifier-download.timer update-notifier-download.service

Sun 2026-12-13 10:28:51 WIB 12h Sat 2026-12-12 10:28:51 WIB 11h ago systemd-tmpfiles-clean.timer systemd-tmpfiles-clean.service

Sun 2026-12-13 10:31:16 WIB 13h Sat 2026-12-12 21:26:29 WIB 3min 12s ago apt-daily.timer apt-daily.service

Mon 2026-12-14 00:47:01 WIB 1 day 3h Mon 2026-12-07 21:55:42 WIB - fstrim.timer fstrim.service

Mon 2026-12-14 05:59:53 WIB 1 day 8h Mon 2026-12-07 21:55:47 WIB - update-notifier-motd.timer update-notifier-motd.service

Tue 2026-12-15 03:45:00 WIB 2 days Thu 2026-12-10 11:39:15 WIB - homelab-db-optimize.timer homelab-db-optimize.service

Fri 2027-01-01 07:00:00 WIB 2 weeks 5 days Fri 2026-12-11 12:14:46 WIB - homelab-monthly-report.timer homelab-monthly-report.service

- - - apport-autoreport.timer apport-autoreport.service
- - - snapd.snap-repair.timer snapd.snap-repair.service
- - - ua-timer.timer ua-timer.service


43 timers listed.

--- GETTY@TTY1 OVERRIDE ---

# /usr/lib/systemd/system/getty@.service

# SPDX-License-Identifier: LGPL-2.1-or-later

#

# This file is part of systemd.

#

# systemd is free software; you can redistribute it and/or modify it

# under the terms of the GNU Lesser General Public License as published by

# the Free Software Foundation; either version 2.1 of the License, or

# (at your option) any later version.



[Unit]

Description=Getty on %I

Documentation=man:agetty(8) man:systemd-getty-generator(8)

Documentation=https://0pointer.de/blog/projects/serial-console.html

After=systemd-user-sessions.service plymouth-quit-wait.service getty-pre.target

After=rc-local.service



# If additional gettys are spawned during boot then we should make

# sure that this is synchronized before getty.target, even though

# getty.target didn't actually pull it in.

Before=getty.target

IgnoreOnIsolate=yes



# IgnoreOnIsolate causes issues with sulogin, if someone isolates

# rescue.target or starts rescue.service from multi-user.target or

# graphical.target.

Conflicts=rescue.service

Before=rescue.service



# On systems without virtual consoles, don't start any getty. Note

# that serial gettys are covered by serial-getty@.service, not this

# unit.

ConditionPathExists=/dev/tty0



[Service]

ExecStart=-/usr/sbin/agetty --noreset --noclear --issue-file=/etc/issue:/etc/issue.d:/run/issue.d:/usr/lib/issue.d - ${TERM}

Type=idle

Restart=always

RestartSec=0

UtmpIdentifier=%I

StandardInput=tty

StandardOutput=tty

TTYPath=/dev/%I

TTYReset=yes

TTYVHangup=yes

TTYVTDisallocate=yes

IgnoreSIGPIPE=no

SendSIGHUP=yes

ImportCredential=tty.virtual.%I.agetty.*:agetty.

ImportCredential=tty.virtual.%I.login.*:login.

ImportCredential=agetty.*

ImportCredential=login.*

ImportCredential=shell.*



# Unset locale for the console getty since the console has problems

# displaying some internationalized messages.

UnsetEnvironment=LANG LANGUAGE LC_CTYPE LC_NUMERIC LC_TIME LC_COLLATE LC_MONETARY LC_MESSAGES LC_PAPER LC_NAME LC_ADDRESS LC_TELEPHONE LC_MEASUREMENT LC_IDENTIFICATION



[Install]

WantedBy=getty.target

DefaultInstance=tty1

--- HOMELAB UNIT FILES ---

>>> /etc/systemd/system/homelab-backup-retry.service <<<

[Unit]

Description=TRPL Homelab Deferred Backup Retry Runner

After=network-online.target



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-smart-backup.sh --retry-only

>>> /etc/systemd/system/homelab-backup-retry.timer <<<

[Unit]

Description=Periksa & Jalankan Ulang Backup Tertunda Setiap 15 Menit



[Timer]

OnBootSec=2min

OnUnitActiveSec=15min

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-battery-guard.service <<<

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

>>> /etc/systemd/system/homelab-cf-sync.service <<<

[Unit]

Description=TRPL Homelab Cloudflare DDNS & Quick Tunnel Health Sync

After=network-online.target docker.service



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-cf-sync.py

>>> /etc/systemd/system/homelab-cf-sync.timer <<<

[Unit]

Description=Sinkronisasi Cloudflare DDNS & Tunnel Health Setiap 10 Menit



[Timer]

OnBootSec=45s

OnUnitActiveSec=10min

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-container-guardrails.service <<<

[Unit]

Description=TRPL Homelab Container Memory & CPU Guardrails

After=docker.service

Requires=docker.service



[Service]

Type=oneshot

RemainAfterExit=yes

ExecStart=/usr/local/bin/homelab-apply-guardrails.sh



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-cpu-governor.service <<<

[Unit]

Description=TRPL Homelab Dynamic CPU Frequency & Thermal Governor

After=thermald.service



[Service]

Type=simple

Restart=always

RestartSec=5

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-cpu-governor.py



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-db-optimize.service <<<

[Unit]

Description=TRPL Homelab MariaDB InnoDB Tuning & Table Optimization

After=docker.service



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-db-optimize.sh

>>> /etc/systemd/system/homelab-db-optimize.timer <<<

[Unit]

Description=Jalankan Optimasi Database MariaDB Setiap Tanggal 1 & 15 Pukul 03:45 WIB



[Timer]

OnCalendar=*-*-01,15 03:45:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-ddos-guard.service <<<

[Unit]

Description=TRPL Homelab Anti-DDoS & Connection Rate-Limit Guard

After=docker.service ufw.service



[Service]

Type=oneshot

RemainAfterExit=yes

ExecStart=/usr/local/bin/homelab-ddos-guard.sh



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-disk-health.service <<<

[Unit]

Description=TRPL Homelab SMART HDD Health & Storage Cleaner



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-disk-health.sh

>>> /etc/systemd/system/homelab-disk-health.timer <<<

[Unit]

Description=Jalankan Audit SMART HDD & Pembersihan Disk Setiap 6 Jam



[Timer]

OnBootSec=3min

OnUnitActiveSec=6h

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-docker-cleanup.service <<<

[Unit]

Description=TRPL Homelab Weekly Docker Dangling Image & Build Cache Pruner

After=docker.service



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-docker-maintenance.sh --prune

>>> /etc/systemd/system/homelab-docker-cleanup.timer <<<

[Unit]

Description=Jalankan Pembersihan Image Docker Mingguan Setiap Hari Minggu Pukul 04:15 WIB



[Timer]

OnCalendar=Sun *-*-* 04:15:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-docker-updates.service <<<

[Unit]

Description=TRPL Homelab Safe Docker Image Digest Checker (Dry-Run)

After=docker.service network-online.target



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-docker-updates.py

>>> /etc/systemd/system/homelab-docker-updates.timer <<<

[Unit]

Description=Periksa Pembaruan Image Docker (Dry-Run) Setiap Kamis & Minggu Pukul 06:30 WIB



[Timer]

OnCalendar=Thu,Sun *-*-* 06:30:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-docs-gen.service <<<

[Unit]

Description=TRPL Homelab Recovery Manual & AI Context Generator



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-generate-docs.py

>>> /etc/systemd/system/homelab-docs-gen.timer <<<

[Unit]

Description=Perbarui Dokumentasi Pemulihan Setiap Hari Minggu Pukul 04:30 WIB



[Timer]

OnCalendar=Sun *-*-* 04:30:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-dr-drill.service <<<

[Unit]

Description=TRPL Homelab Scheduled Disaster Recovery Archive Integrity Drill

After=network-online.target



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-dr-drill.py

>>> /etc/systemd/system/homelab-dr-drill.timer <<<

[Unit]

Description=Jalankan Simulasi Uji Pemulihan Bencana Setiap Minggu Pukul 07:15 WIB



[Timer]

OnCalendar=Sun *-*-* 07:15:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-fd-monitor.service <<<

[Unit]

Description=TRPL Homelab Zombie Process & File Descriptor Leak Monitor

After=docker.service



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-fd-zombie-monitor.py

>>> /etc/systemd/system/homelab-fd-monitor.timer <<<

[Unit]

Description=Pantau Proses Zombie & Kebocoran FD Setiap 2 Menit



[Timer]

OnBootSec=90s

OnUnitActiveSec=2min

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-iowait-guard.service <<<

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

>>> /etc/systemd/system/homelab-ip-watchdog.service <<<

[Unit]

Description=Sinkronisasi IP Homelab (Async & Watchdog)

After=network-online.target docker.service



[Service]

Type=oneshot

ExecStartPre=/bin/sleep 2

ExecStart=/usr/bin/flock -n -E 0 /var/lock/homelab-master.lock /usr/local/bin/homelab-sync-ip.sh

>>> /etc/systemd/system/homelab-ip-watchdog.timer <<<

[Unit]

Description=Cek Perubahan IP Homelab Setiap 30 Detik



[Timer]

OnBootSec=15s

OnUnitActiveSec=30s

AccuracySec=5s



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-log-vacuum.service <<<

[Unit]

Description=TRPL Homelab Weekly Journal & Container Log Vacuum



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-log-optimize.sh

>>> /etc/systemd/system/homelab-log-vacuum.timer <<<

[Unit]

Description=Jalankan Kompresi & Pembersihan Log Mingguan Setiap Minggu Pukul 05:45 WIB



[Timer]

OnCalendar=Sun *-*-* 05:45:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-mc-hibernator.service <<<

[Unit]

Description=TRPL Homelab Minecraft Auto-Sleep & Wake-on-Connect Daemon

After=docker.service



[Service]

Type=simple

Restart=always

RestartSec=3

OOMScoreAdjust=-700

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-mc-hibernator.py



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-mc-lag-profiler.service <<<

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

>>> /etc/systemd/system/homelab-mc-plugin-check.service <<<

[Unit]

Description=TRPL Homelab Minecraft Plugin Update Checker (Modrinth & SpigotMC)

After=network-online.target



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-mc-plugin-check.py

>>> /etc/systemd/system/homelab-mc-plugin-check.timer <<<

[Unit]

Description=Periksa Pembaruan Plugin Minecraft Setiap Rabu & Minggu Pukul 05:30 WIB



[Timer]

OnCalendar=Wed,Sun *-*-* 05:30:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-mc-world-audit.service <<<

[Unit]

Description=TRPL Homelab Minecraft World Size & Integrity Auditor



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-mc-world-audit.py

>>> /etc/systemd/system/homelab-mc-world-audit.timer <<<

[Unit]

Description=Jalankan Audit Dunia Minecraft Setiap Hari Pukul 04:50 WIB



[Timer]

OnCalendar=*-*-* 04:50:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-monthly-report.service <<<

[Unit]

Description=TRPL Homelab Monthly CSV & PDF Report Exporter

After=network-online.target



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-monthly-report.py

>>> /etc/systemd/system/homelab-monthly-report.timer <<<

[Unit]

Description=Ekspor Laporan Bulanan CSV & PDF Setiap Tanggal 1 Pukul 07:00 WIB



[Timer]

OnCalendar=*-*-01 07:00:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-nc-cleanup.service <<<

[Unit]

Description=TRPL Homelab Nextcloud Session, Trashbin & Version Cleaner

After=docker.service



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-nc-cleanup.sh

>>> /etc/systemd/system/homelab-nc-cleanup.timer <<<

[Unit]

Description=Jalankan Pembersihan Nextcloud Setiap Rabu & Minggu Pukul 06:15 WIB



[Timer]

OnCalendar=Wed,Sun *-*-* 06:15:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-perm-guard.service <<<

[Unit]

Description=TRPL Homelab Docker Volume Ownership & Permission Guard

After=docker.service



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-perm-guard.py

>>> /etc/systemd/system/homelab-perm-guard.timer <<<

[Unit]

Description=Audit Izin Volume Pterodactyl & Nextcloud Setiap Hari Pukul 06:45 WIB



[Timer]

OnCalendar=*-*-* 06:45:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-security-audit.service <<<

[Unit]

Description=TRPL Homelab Weekly Security & Config Drift Audit



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-security-audit.sh

>>> /etc/systemd/system/homelab-security-audit.timer <<<

[Unit]

Description=Jalankan Audit Keamanan Mingguan Setiap Hari Minggu Pukul 04:00 WIB



[Timer]

OnCalendar=Sun *-*-* 04:00:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-security-report.service <<<

[Unit]

Description=TRPL Homelab Unattended Security Upgrades Reporter



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-security-report.sh

>>> /etc/systemd/system/homelab-security-report.timer <<<

[Unit]

Description=Periksa Laporan Tambalan Keamanan Setiap Hari Pukul 06:45 WIB



[Timer]

OnCalendar=*-*-* 06:45:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-sqlite-audit.service <<<

[Unit]

Description=TRPL Homelab SQLite Integrity Audit & Atomic Backup



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-sqlite-audit.sh

>>> /etc/systemd/system/homelab-sqlite-audit.timer <<<

[Unit]

Description=Jalankan Audit Integritas SQLite Setiap Hari Pukul 03:15 WIB



[Timer]

OnCalendar=*-*-* 03:15:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-ssl-check.service <<<

[Unit]

Description=TRPL Homelab SSL Certificate & Domain Expiration Checker



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-ssl-check.py

>>> /etc/systemd/system/homelab-ssl-check.timer <<<

[Unit]

Description=Periksa Masa Berlaku Sertifikat SSL Setiap Hari Pukul 05:10 WIB



[Timer]

OnCalendar=*-*-* 05:10:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-sync-ip.service <<<

[Unit]

Description=Auto-Sync IP Wi-Fi Homelab Services

After=network-online.target docker.service

Wants=network-online.target



[Service]

Type=oneshot

ExecStart=/usr/local/bin/homelab-sync-ip.sh



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-telemetry.service <<<

[Unit]

Description=TRPL Homelab SQLite Telemetry Collector



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-collect.py

>>> /etc/systemd/system/homelab-telemetry.timer <<<

[Unit]

Description=Rekam Telemetri Sistem ke SQLite Setiap 2 Menit



[Timer]

OnBootSec=1min

OnUnitActiveSec=2min

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-watchdog.service <<<

[Unit]

Description=TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog

After=network-online.target docker.service



[Service]

Type=oneshot

ExecStart=/usr/bin/flock -n /var/lock/homelab-master.lock /usr/local/bin/homelab-watchdog.sh

>>> /etc/systemd/system/homelab-watchdog.timer <<<

[Unit]

Description=Jalankan TRPL Homelab Watchdog setiap 1 menit



[Timer]

OnBootSec=20s

OnUnitActiveSec=60s

Unit=homelab-watchdog.service



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-web-action.path <<<

[Unit]

Description=Pantau Permintaan Tombol Kontrol Web Status Monitor



[Path]

PathChanged=/var/lib/homelab/web-action-req.json

MakeDirectory=yes



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-web-action.service <<<

[Unit]

Description=TRPL Homelab Web Dashboard Action Executor



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-web-action-runner.py

>>> /etc/systemd/system/homelab-weekly-digest.service <<<

[Unit]

Description=TRPL Homelab Weekly Health Digest Reporter



[Service]

Type=oneshot

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-weekly-digest.py

>>> /etc/systemd/system/homelab-weekly-digest.timer <<<

[Unit]

Description=Kirim Laporan Kesehatan Mingguan Setiap Minggu Pukul 08:00 WIB



[Timer]

OnCalendar=Sun *-*-* 08:00:00

Persistent=true



[Install]

WantedBy=timers.target

>>> /etc/systemd/system/homelab-wifi-quality.service <<<

[Unit]

Description=TRPL Homelab Wi-Fi Signal & Jitter Quality Monitor

After=network-online.target



[Service]

Type=simple

Restart=always

RestartSec=10

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-wifi-quality.py



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-wifi-watchdog.service <<<

[Unit]

Description=TRPL Homelab NetworkManager Wi-Fi Watchdog & Auto-Reconnect

After=network.target



[Service]

Type=simple

Restart=always

RestartSec=10

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-wifi-watchdog.py



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-wol.service <<<

[Unit]

Description=TRPL Homelab Enable Wake-on-LAN (Magic Packet)

After=network.target



[Service]

Type=oneshot

RemainAfterExit=yes

ExecStart=/usr/local/bin/homelab-wol-enable.sh



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-zram-balancer.service <<<

[Unit]

Description=TRPL Homelab Dynamic Swap & ZRAM Pressure Balancer

After=local-fs.target



[Service]

Type=simple

Restart=always

RestartSec=5

ExecStart=/usr/bin/python3 /usr/local/bin/homelab-zram-balancer.py



[Install]

WantedBy=multi-user.target

>>> /etc/systemd/system/homelab-zram.service <<<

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



=== 3. CUSTOM SCRIPTS (/usr/local/bin) ===

total 27960

drwxr-xr-x 3 root root 4096 Dec 12 00:10 .

drwxr-xr-x 11 root root 4096 Dec 12 00:10 ..

drwxr-xr-x 2 root root 4096 Dec 11 16:38 __pycache__

lrwxrwxrwx 1 root root 20 Dec 11 14:58 cloudflared -> /usr/bin/cloudflared

-rwxr-xr-x 1 root root 3410 Dec 9 21:25 export-homelab-config.sh

-rwxr-xr-x 1 root root 632 Dec 10 17:14 homelab-apply-guardrails.sh

-rwxr-xr-x 1 root root 1487 Dec 10 10:59 homelab-apply-hardening.sh

-rwxr-xr-x 1 root root 2459 Dec 11 12:16 homelab-backup-config.sh

-rwxr-xr-x 1 root root 13267 Dec 10 12:19 homelab-battery-guard.py

-rwxrwxr-x 1 evankece325 evankece325 5342 Dec 10 17:20 homelab-cf-sync.py

-rwxr-xr-x 1 root root 3840 Dec 10 11:01 homelab-cpu-governor.py

-rwxr-xr-x 1 root root 3836 Dec 10 12:09 homelab-db-optimize.sh

-rwxrwxr-x 1 evankece325 evankece325 1861 Dec 11 12:08 homelab-ddos-guard.sh

-rwxr-xr-x 1 root root 5431 Dec 10 12:13 homelab-discord-notify.sh

-rwxr-xr-x 1 root root 3248 Dec 10 10:55 homelab-disk-health.sh

-rwxr-xr-x 1 root root 3771 Dec 10 14:41 homelab-docker-maintenance.sh

-rwxrwxr-x 1 evankece325 evankece325 6239 Dec 11 12:13 homelab-docker-updates.py

-rwxrwxr-x 1 evankece325 evankece325 9798 Dec 11 16:31 homelab-doctor

-rwxrwxr-x 1 evankece325 evankece325 5564 Dec 11 16:28 homelab-dr-drill.py

-rwxrwxr-x 1 evankece325 evankece325 5866 Dec 11 12:14 homelab-fd-zombie-monitor.py

-rwxrwxr-x 1 evankece325 evankece325 5489 Dec 10 15:22 homelab-generate-docs.py

-rwxrwxr-x 1 evankece325 evankece325 5270 Dec 10 15:04 homelab-iowait-guard.py

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 44 dari 151
FILE-INI          : part_044_dari_151.md
KATA-GLOBAL       : #173,133 s.d. #177,139 dari 650,101 kata
SHA256-ISI        : 52dcf5a96882
ID-KELUAR         : [BATAS-044]  --> cocokkan dengan ID-MASUK di awal part_045_dari_151.md
BERLANJUT-KE      : part_045_dari_151.md (dimulai di kata global #177,140)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... evankece325 5489 Dec 10 15:22 homelab-generate-docs.py -rwxrwxr-x 1 evankece325 evankece325 5270 Dec 10 15:04 homelab-iowait-guard.py"
AWAL-BAGIAN-BARU  : "-rwxrwxr-x 1 evankece325 evankece325 5078 Dec 11 16:30 homelab-jvm-align.py -rwxrwxr-x 1 evankece325 evankece325 1491 Dec ..."
=============================================================== -->
