<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 50 dari 151
FILE-INI          : part_050_dari_151.md
KATA-GLOBAL       : #197,182 s.d. #201,207 dari 650,101 kata (4,026 kata)
SHA256-ISI        : f1fd6efc9ef6
ID-MASUK          : [BATAS-049]  <-- cocokkan dengan ID-KELUAR di akhir part_049_dari_151.md
TERSAMBUNG-DARI   : part_049_dari_151.md (berakhir di kata global #197,181)
AKHIR-BAGIAN-LALU : "... homelab-battery-guard.py belum aktif karena modul kernel acer-wmi-battery menunggu pendaftaran kunci MOK Secure Boot secara fisik."
AWAL-BAGIAN-INI   : "Partisi UEFI NVRAM (/sys/firmware/efi/efivars) terisi 169K / 184K (95%, sisa hanya 10 KB). Risiko: Jika ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Partisi UEFI NVRAM (/sys/firmware/efi/efivars) terisi 169K / 184K (95%, sisa hanya 10 KB).

Risiko: Jika nanti Anda menjalankan mokutil untuk mendaftarkan kunci MOK saat NVRAM tersisa <10 KB, proses penulisan variabel UEFI bisa gagal (No space left on device) atau memicu masalah boot pada firmware Acer.

2. Bug Skrip & Celah Keamanan yang Ditemukan
No	Lokasi / Komponen	Temuan & Dampak
1	/usr/local/bin/homelab-*	Privilege Escalation Risk: 24 skrip yang dijalankan sebagai root oleh systemd (seperti homelab-ddos-guard.sh, homelab-zram-balancer.py, homelab-web-action-runner.py, homelab-wifi-watchdog.py) masih dimiliki oleh evankece325:evankece325 (775). Jika akun user biasa tersusupi, skrip tersebut bisa dimodifikasi untuk eksekusi kode sebagai root.
2	homelab-security-audit.sh vs homelab-perm-guard.py	Konflik Izin Berkas .env & .conf: Baris os.chmod(fp, 0o644) pada homelab-security-audit.sh justru membuat berkas sensitif (.env berisi password DB & .conf berisi token/webhook) menjadi world-readable (644), berlawanan dengan homelab-perm-guard.py yang menguncinya ke 0640.
3	Firewall UFW (22/tcp)	Rule Rate-Limit SSH Tidak Efektif: Pada ufw status verbose, aturan 22/tcp (OpenSSH) ALLOW IN Anywhere berada di urutan lebih atas daripada 22/tcp LIMIT IN # RateLimit-SSH. Karena UFW mengevaluasi dari atas ke bawah, paket SSH selalu lolos di aturan pertama tanpa pernah terkena rate-limit.
4	homelab-doctor & homelab-monthly-report.py	Salah Nama Key JSON SMART: homelab-disk-health.sh menyimpan status SMART ke key "smart_passed": true/false, tetapi homelab-doctor dan homelab-monthly-report.py membaca disk.get('smart_status', 'PASSED'). Akibatnya, status SMART akan selalu dilaporkan PASSED meskipun disk sebenarnya gagal.
5	homelab-generate-docs.py	Path & Perintah Rollback Salah: Skrip membaca snapshot dari /var/backups/homelab-snapshots (seharusnya /var/backups/homelab-configs) dan menulis perintah pemulihan homelab-backup-config.sh --rollback (seharusnya homelab-rollback.sh auto).
6	Container nc-app, ptero-panel, npm	Healthcheck Belum Aktif: homelab-docker-maintenance.sh telah menyuntikkan blok healthcheck ke docker-compose.yml, tetapi container-container tersebut belum di-recreate (Up 11 hours), sehingga baru status-monitor yang berstatus (healthy).
3. Langkah Perbaikan Terurut
Langkah 1: Diagnosa & Pulihkan wings.service + Minecraft
Cek penyebab pasti gagalnya wings (kemungkinan besar ketidaksesuaian API Docker / cgroup v2 pada Kernel 7.0.0 Ubuntu 26.04 atau format /etc/pterodactyl/config.yml):

Bash
sudo journalctl -u wings.service -n 50 --no-pager
Setelah penyebab di log diatasi (atau jika config sudah valid), reset counter gagal watchdog dan nyalakan ulang Wings serta container Minecraft:

Bash
sudo rm -f /var/lib/homelab/failures/wings_port.count /var/lib/homelab/failures/port_mc_*.count
sudo systemctl reset-failed wings.service
sudo systemctl start wings.service
(Setelah wings aktif, nyalakan server TRPL Survival dan Velocity dari Pterodactyl Panel :8080 agar Wings membuat ulang container 9c4f24b6... dan menjalankan f32b74ed....)

Langkah 2: Periksa & Bersihkan Sisa Crash Dump di efivarfs
Pastikan tidak ada log crash kernel (dump-*) yang memenuhi NVRAM UEFI sebelum pendaftaran MOK:

Bash
ls -lh /sys/firmware/efi/efivars/dump-* 2>/dev/null || echo "Tidak ada file dump EFI"
Jika ada file dump-*, hapus dengan aman (sudo rm -f /sys/firmware/efi/efivars/dump-*) agar ruang efivarfs kembali lega sebelum Anda mendaftarkan MOK acer-wmi-battery di depan layar laptop.

Langkah 3: Amankan Kepemilikan Skrip /usr/local/bin & Perbaiki Urutan UFW SSH
Bash
# 1. Kunci kepemilikan seluruh skrip otomasi ke root:root (0755)
sudo chown root:root /usr/local/bin/homelab-* /usr/local/bin/export-homelab-config.sh /usr/local/bin/sync-ptero-node.sh
sudo chmod 0755 /usr/local/bin/homelab-* /usr/local/bin/export-homelab-config.sh /usr/local/bin/sync-ptero-node.sh

# 2. Hapus aturan ALLOW OpenSSH yang menimpa RateLimit-SSH
sudo ufw delete allow OpenSSH
Langkah 4: Patch 4 Bug Skrip (security-audit, doctor, monthly-report, generate-docs)
Jalankan perintah berikut untuk memperbaiki izin .env (0640), pembacaan key smart_passed, path dokumentasi DR, dan deteksi container Minecraft pada homelab-doctor:

Bash
sudo python3 - <<'PY'
# 1. Perbaiki chmod 0644 -> 0640 di homelab-security-audit.sh
p = "/usr/local/bin/homelab-security-audit.sh"
s = open(p).read().replace("os.chmod(fp, 0o644)", "os.chmod(fp, 0o640)")
open(p, "w").write(s)

# 2. Perbaiki pembacaan smart_passed & pengecekan status container MC di homelab-doctor
p = "/usr/local/bin/homelab-doctor"
s = open(p).read()
s = s.replace("disk.get('smart_status', 'PASSED')", "('PASSED' if disk.get('smart_passed', True) else 'FAILED')")
s = s.replace(
    'mc_paused = run_cmd(["docker", "inspect", "-f", "{{.State.Paused}}", "f32b74ed-cbe2-49fc-8e19-d5f192bb846e"]) == "true"',
    'mc_st = run_cmd(["docker", "inspect", "-f", "{{.State.Status}}", "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"])'
)
s = s.replace(
    '"minecraft_state": "sleeping_paused" if mc_paused else "awake_running",',
    '"minecraft_state": "sleeping_paused" if mc_st == "paused" else ("awake_running" if mc_st == "running" else f"offline_{mc_st or \'missing\'}"),'
)
s = s.replace(
    'mc_state_txt = f"{C_YELLOW}TIDUR (Auto-Sleep){C_RESET}" if mc_paused else f"{C_GREEN}AKTIF (Awake){C_RESET}"',
    'mc_state_txt = f"{C_YELLOW}TIDUR (Auto-Sleep){C_RESET}" if mc_st == "paused" else (f"{C_GREEN}AKTIF (Awake){C_RESET}" if mc_st == "running" else f"{C_RED}MATI ({mc_st or \'Missing\'}{C_RESET})")'
)
open(p, "w").write(s)

# 3. Perbaiki pembacaan smart_passed di homelab-monthly-report.py
p = "/usr/local/bin/homelab-monthly-report.py"
s = open(p).read().replace("dk.get('smart_status', 'PASSED')", "('PASSED' if dk.get('smart_passed', True) else 'FAILED')")
open(p, "w").write(s)

# 4. Perbaiki path snapshot & perintah rollback di homelab-generate-docs.py
p = "/usr/local/bin/homelab-generate-docs.py"
s = open(p).read()
s = s.replace("/var/backups/homelab-snapshots", "/var/backups/homelab-configs")
s = s.replace("homelab-backup-config.sh --rollback", "homelab-rollback.sh auto")
open(p, "w").write(s)
PY
Langkah 5: Aktifkan Healthcheck pada Container Infrastruktur
Terapkan konfigurasi healthcheck yang sudah disuntikkan ke docker-compose.yml pada Nextcloud, Pterodactyl Panel, dan NPM:

Bash
for dir in /home/evankece325/homelab/npm /home/evankece325/homelab/nextcloud /home/evankece325/homelab/pterodactyl; do
  sudo docker compose -f "$dir/docker-compose.yml" up -d
done
sudo /usr/local/bin/homelab-apply-guardrails.sh
Evankece325@evknz:~$ sudo journalctl -u wings.service -n 50 --no-pager

[sudo: authenticate] Password:

Des 13 06:44:29 evknz wings[40783]: INFO: [Dec 13 06:44:29.764] configuring system crons interval=1m0s subsystem=cron

Des 13 06:44:29 evknz wings[40783]: INFO: [Dec 13 06:44:29.764] starting cron processes subsystem=cron

Des 13 06:44:29 evknz wings[40783]: INFO: [Dec 13 06:44:29.764] limiting the number of open connections, raise the open file limit for Wings to allow more http=2304 sftp=768

Des 13 06:44:29 evknz wings[40783]: INFO: [Dec 13 06:44:29.765] configuring internal webserver host_address=0.0.0.0 host_port=8443 use_auto_tls=false use_ssl=false

Des 13 06:44:29 evknz wings[40783]: INFO: [Dec 13 06:44:29.765] updating server states on Panel: marking installing/restoring servers as normal

Des 13 06:44:29 evknz wings[40783]: INFO: [Dec 13 06:44:29.769] sftp server listening for connections listen=0.0.0.0:2022 public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBoAsmLc8/MAnm+zScgkTcwrKr/BJnAILjNLcAG2vmiS

Des 13 06:45:24 evknz wings[40783]: INFO: [Dec 13 06:45:24.439] received signal, shutting down signal=terminated

Des 13 06:45:24 evknz systemd[1]: Stopping wings.service - Pterodactyl Wings Daemon...

Des 13 06:45:24 evknz systemd[1]: wings.service: Deactivated successfully.

Des 13 06:45:24 evknz systemd[1]: Stopped wings.service - Pterodactyl Wings Daemon.

Des 13 06:45:24 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.485] writing log files to disk path=/var/log/pterodactyl/wings.log

Des 13 06:45:24 evknz wings[42460]: ____

Des 13 06:45:24 evknz wings[42460]: __ Pterodactyl _____/___/_______ _______ ______

Des 13 06:45:24 evknz wings[42460]: \_____\ \/\/ / / / __ / ___/

Des 13 06:45:24 evknz wings[42460]: \___\ / / / / /_/ /___ /

Des 13 06:45:24 evknz wings[42460]: \___/\___/___/___/___/___ /______/

Des 13 06:45:24 evknz wings[42460]: /_______/ v1.13.6

Des 13 06:45:24 evknz wings[42460]: Copyright © 2018 - 2026 Dane Everitt & Contributors

Des 13 06:45:24 evknz wings[42460]: Website: https://pterodactyl.io

Des 13 06:45:24 evknz wings[42460]: Source: https://github.com/pterodactyl/wings

Des 13 06:45:24 evknz wings[42460]: License: https://github.com/pterodactyl/wings/blob/develop/LICENSE

Des 13 06:45:24 evknz wings[42460]: This software is made available under the terms of the MIT license.

Des 13 06:45:24 evknz wings[42460]: The above copyright notice and this permission notice shall be included

Des 13 06:45:24 evknz wings[42460]: in all copies or substantial portions of the Software.

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.486] loading configuration from file config_file=/etc/pterodactyl/config.yml

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.486] configured wings with system timezone timezone=Etc/UTC

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.486] checking for pterodactyl system user username=pterodactyl

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.486] configured system user successfully gid=982 uid=999 username=pterodactyl

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.490] fetching list of servers from API

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.536] processing servers returned by the API total_configs=2

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.536] creating new server object from API response server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.536] creating new server object from API response server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.537] finished processing server configurations duration=589.462µs

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.540] finished loading configuration for server server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.540] finished loading configuration for server server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.541] configuring server environment and restoring to previous state server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.542] configuring server environment and restoring to previous state server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.543] detected server is running, re-attaching to process... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.543] detected server is running, re-attaching to process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.544] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.548] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.572] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.580] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.790] configuring system crons interval=1m0s subsystem=cron

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.790] starting cron processes subsystem=cron

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.790] limiting the number of open connections, raise the open file limit for Wings to allow more http=2304 sftp=768

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.791] configuring internal webserver host_address=0.0.0.0 host_port=8443 use_auto_tls=false use_ssl=false

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.791] updating server states on Panel: marking installing/restoring servers as normal

Des 13 06:45:24 evknz wings[42460]: INFO: [Dec 13 06:45:24.796] sftp server listening for connections listen=0.0.0.0:2022 public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBoAsmLc8/MAnm+zScgkTcwrKr/BJnAILjNLcAG2vmiS

Log journalctl menunjukkan bahwa pada pukul 06:45:24, wings v1.13.6 (PID 42460) sebenarnya berhasil berjalan normal, mendeteksi kedua container Minecraft (9c4f24b6... dan f32b74ed...) dalam kondisi aktif, serta membuka port :8443 dan SFTP :2022.

Karena tidak ada pesan shutdown ataupun error setelah 06:45:24 di journalctl, proses wings terhenti secara mendadak (umumnya akibat OOM Killer / SIGKILL saat beban RAM melonjak, atau panic internal yang hanya tertulis ke /var/log/pterodactyl/wings.log).

Lakukan langkah berikut untuk memastikan penyebab matinya wings sekaligus memulihkannya:

Cek kode keluar terakhir wings, log internal Pterodactyl, dan jejak OOM Killer:

Bash
sudo systemctl status wings.service --no-pager -l && sudo tail -n 30 /var/log/pterodactyl/wings.log && sudo dmesg -T | grep -iE "oom|killed process|wings" | tail -n 10
Verifikasi: Output menampilkan waktu pasti berhentinya wings.service beserta penyebabnya (Result: oom-kill, exit-code, atau baris ERROR/FATAL di bagian akhir wings.log).

Reset counter kegagalan watchdog dan jalankan ulang wings.service:

Bash
sudo rm -f /var/lib/homelab/failures/wings_port.count /var/lib/homelab/failures/port_mc_*.count
sudo systemctl reset-failed wings.service
sudo systemctl start wings.service
Verifikasi: Jalankan sudo systemctl is-active wings.service && sudo ss -tlnp | grep 8443 dan pastikan hasilnya active serta port 0.0.0.0:8443 kembali mendengarkan koneksi.

Nyalakan ulang server Minecraft melalui Pterodactyl Panel:
Buka Pterodactyl Panel (:8080), masuk ke halaman konsol TRPL Survival (9c4f24b6) dan Velocity (f32b74ed), lalu tekan Start agar Wings membuat ulang container PaperMC yang hilang dan menjalankan container Velocity.
Verifikasi: Jalankan sudo docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" dan pastikan kedua container berstatus Up pada port 25565, 19132, dan 25555.

Sebentar, aku ingin kamu melakukan analisis ulang. bisakah kamu mengecek seluruh konfigurasi dan kode di dalam serverku?

Saya tidak memiliki akses SSH atau koneksi langsung ke server evknz, sehingga tidak bisa membaca file atau mengecek kondisi server secara otomatis tanpa data terbaru dari Anda.

Agar saya bisa melakukan audit ulang secara menyeluruh terhadap seluruh kode skrip, service systemd, konfigurasi Docker, izin file, dan log sistem terbaru, jalankan satu perintah di bawah ini pada terminal server Anda:

Bash
sudo bash -c '
OUT="/home/evankece325/homelab-full-audit.txt"
{
  echo "=== 1. SYSTEM, RESOURCES & FAILED SERVICES ==="
  date; uname -a; uptime
  free -h; zramctl 2>/dev/null
  df -h / /boot/efi /sys/firmware/efi/efivars 2>/dev/null
  systemctl --failed --no-pager
  systemctl status wings.service --no-pager -l 2>/dev/null
  dmesg -T | grep -iE "oom|killed process|wings|docker|error" | tail -n 30

  echo -e "\n=== 2. DOCKER, PORTS & FIREWALL ==="
  docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
  ss -tulpn
  ufw status verbose

  echo -e "\n=== 3. PERMISSIONS & DIRECTORY TREE ==="
  ls -la /usr/local/bin/homelab* /usr/local/bin/export-homelab-config.sh /usr/local/bin/sync-ptero-node.sh 2>/dev/null
  ls -laR /home/evankece325/homelab /etc/homelab /var/lib/homelab /etc/pterodactyl 2>/dev/null

  echo -e "\n=== 4. ALL CUSTOM SCRIPTS SOURCE CODE ==="
  for f in /usr/local/bin/homelab* /usr/local/bin/export-homelab-config.sh /usr/local/bin/sync-ptero-node.sh; do
    [ -f "$f" ] && echo -e "\n--- FILE: $f ---" && cat "$f"
  done

  echo -e "\n=== 5. SYSTEMD UNITS & TIMERS ==="
  for f in /etc/systemd/system/homelab* /etc/systemd/system/wings.service; do
    [ -f "$f" ] && echo -e "\n--- FILE: $f ---" && cat "$f"
  done

  echo -e "\n=== 6. DOCKER COMPOSE & CONFIGS (SECRETS MASKED) ==="
  find /home/evankece325/homelab /etc/homelab /etc/pterodactyl -maxdepth 3 -type f \( -name "*.yml" -o -name "*.yaml" -o -name "*.env" -o -name "*.conf" -o -name "*.json" \) 2>/dev/null | while read -r cfg; do
    echo -e "\n--- CONFIG: $cfg ---"
    sed -E "s/((PASSWORD|PASS|SECRET|TOKEN|API_KEY|WEBHOOK|KEY)[[:space:]]*[:=][[:space:]]*).*/\1[REDACTED]/Ig" "$cfg"
  done

  echo -e "\n=== 7. RECENT LOGS (WINGS & HOMELAB) ==="
  tail -n 50 /var/log/pterodactyl/wings.log 2>/dev/null
  tail -n 50 /var/log/homelab*.log 2>/dev/null
} > "$OUT"
chown evankece325:evankece325 "$OUT"
ls -lh "$OUT"
'
Cara Mengirim Hasilnya ke Sini
Upload file (paling praktis): Unduh file /home/evankece325/homelab-full-audit.txt ke perangkat Anda (melalui VS Code Remote-SSH, scp, atau SFTP), lalu lampirkan langsung ke chat ini. Perintah di atas sudah otomatis menyensor ([REDACTED]) nilai password, token, dan API key di dalam .env, .yml, maupun .conf.

Copy-paste manual: Jika ukurannya kecil atau Anda hanya ingin mengecek bagian tertentu terlebih dahulu, tampilkan isinya dengan cat ~/homelab-full-audit.txt lalu tempelkan ke chat ini.

Setelah file atau teks tersebut Anda kirimkan, saya akan membaca ulang setiap baris kode dan konfigurasinya dari awal secara menyeluruh.

Secara keseluruhan, server homelab evknz berjalan dalam kondisi stabil dengan penggunaan resource yang sangat ringan (RAM terpakai 3,6 GiB dari 18 GiB, disk root 8%, dan seluruh 11 container Docker aktif). Namun, hasil audit menunjukkan 3 temuan prioritas terkait kapasitas NVRAM UEFI, eksposur port jaringan, dan kepemilikan (ownership) file yang perlu segera ditangani.   
homelab-full-audit.txt

Ringkasan Hasil Audit
Komponen	Status	Temuan Utama
Resource & Container	Sehat	Load 0.33, RAM tersedia 15 GiB, ZRAM aktif, dan 11 container berjalan normal
Partisi UEFI (efivarfs)	Kritis	Terpakai 95% (170K / 184K, tersisa 9,6K); berisiko menggagalkan update kernel/GRUB
Firewall & Port Docker	Risiko Tinggi	Port admin NPM (81), Panel (8080), Nextcloud (8081), Status (8090), dan Wings non-SSL (8443) terbuka ke Anywhere
Permission & Ownership	Risiko Sedang	25 skrip /usr/local/bin/homelab-* masih milik evankece325 (risiko privilege escalation jika dijalankan root), dan /home/evankece325 dimiliki root:root
Systemd & Kernel Log	Minor	
session-c1.scope berstatus failed, path PIDFile Wings masih /var/run/, serta error ACPI BIOS kosmetik 
homelab-full-audit.txt

Langkah Perbaikan Prioritas
Kosongkan Ruang efivarfs yang Sudah 95%
Periksa apakah ada file crash dump kernel (dump-type0-*) yang menumpuk di NVRAM UEFI, lalu hapus hanya file dump tersebut (jangan menyentuh variabel Boot* atau db*):

Bash
ls -lh /sys/firmware/efi/efivars/dump-*
sudo rm -f /sys/firmware/efi/efivars/dump-type0-*
Verifikasi: Jalankan df -h /sys/firmware/efi/efivars dan pastikan persentase Use% turun jauh di bawah 80%.

Perbaiki Kepemilikan /home/evankece325 dan Skrip /usr/local/bin/homelab-*
Kembalikan kepemilikan direktori home user agar tidak mengganggu konfigurasi SSH/dotfiles, dan kunci seluruh skrip otomasi sistem menjadi milik root:root (sekalian perbarui aturan di homelab-perm-guard.py agar tidak tertimpa ulang):

Bash
sudo chown evankece325:evankece325 /home/evankece325
sudo chown root:root /usr/local/bin/homelab-*
sudo chmod 755 /usr/local/bin/homelab-*
Verifikasi: Jalankan ls -ld /home/evankece325 && ls -l /usr/local/bin/homelab-* dan pastikan /home/evankece325 dimiliki evankece325 serta seluruh skrip di /usr/local/bin/ dimiliki root:root dengan izin -rwxr-xr-x.

Tutup Eksposur Publik Port Admin & Backend
Karena LAN (192.168.0.0/16) dan Tailscale (100.64.0.0/10) sudah di-whitelist di UFW, hapus aturan ALLOW IN Anywhere untuk port internal/admin dan SSH publik:

Bash
for port in 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp 22/tcp; do
  sudo ufw delete allow "$port"
done
⚠️ PENTING: Docker Melewati Aturan INPUT UFW
Port yang dipublikasikan dengan 0.0.0.0:<port> di Docker tetap dapat diakses dari luar melalui aturan NAT iptables meskipun sudah dihapus dari UFW. Ubah mapping port di docker-compose.yml untuk NPM (81), Pterodactyl (8080), Nextcloud (8081), dan Status Monitor (8090) menjadi 127.0.0.1:<port>:<container_port> (atau IP Tailscale 100.77.122.17) lalu jalankan docker compose up -d.

Verifikasi: Jalankan sudo ufw status numbered dan ss -tulpn | grep -E '81|8080|8081|8090' untuk memastikan port tersebut tidak lagi berstatus ALLOW IN Anywhere dan hanya listen di 127.0.0.1 atau IP Tailscale.

Rapikan wings.service dan Reset session-c1.scope
Perbarui path legacy /var/run/ pada unit file Wings dan bersihkan status gagal pada sesi login lama:

Bash
sudo sed -i 's|/var/run/wings/daemon.pid|/run/wings/daemon.pid|g' /etc/systemd/system/wings.service
sudo systemctl daemon-reload
sudo systemctl reset-failed session-c1.scope
Verifikasi: Jalankan systemctl --failed dan pastikan hasilnya 0 loaded units listed.

Optimalkan Skrip Pengumpul Audit (homelab-full-audit.txt)
Output audit terpotong di tengah folder /home/evankece325/homelab/nextcloud/html/3rdparty/ karena perintah ls -laR menyertakan ribuan file library PHP Nextcloud. Kecualikan folder nextcloud/html/3rdparty dan nextcloud/html/apps (atau batasi kedalaman direktori dengan find ... -maxdepth 3) agar bagian akhir audit seperti pterodactyl, npm, status-page, dan systemd timers terbaca penuh.
Verifikasi: Jalankan ulang skrip audit dan pastikan bagian akhir file log menampilkan direktori pterodactyl serta status timer tanpa terpotong.   
homelab-full-audit.txt

Catatan Tambahan yang Aman Diabaikan
Kepemilikan pterodactyl:systemd-journal pada nextcloud/db: Ini normal dan jangan diubah. User mysql di dalam container mariadb:10.11 menggunakan UID/GID 999, yang kebetulan memetakan ke user pterodactyl (UID 999) di sistem host Ubuntu.

ACPI BIOS Error ... AE_ALREADY_EXISTS & UEFI:db di dmesg: Merupakan peringatan bawaan tabel firmware ACPI BIOS laptop saat boot dan tidak memengaruhi stabilitas sistem maupun Docker.


homelab-full-audit.txt
Evankece325@evknz:~$ ls -lh /sys/firmware/efi/efivars/dump-*

sudo rm -f /sys/firmware/efi/efivars/dump-type0-*

ls: cannot access '/sys/firmware/efi/efivars/dump-*': No such file or directory

evankece325@evknz:~$

Artinya tidak ada file crash dump kernel (dump-*) yang menumpuk di NVRAM UEFI Anda. Kapasitas total NVRAM pada firmware laptop memang sangat kecil (184 KB), sehingga penggunaan ~95% (170 KB) biasanya berasal dari database sertifikat Secure Boot (db/dbx), variabel OEM bawaan BIOS, atau sisa entry booting sistem operasi lama (seperti Windows).

Lakukan langkah berikut untuk memeriksa isi efivarfs dan membersihkan entry booting yang tidak terpakai dengan aman:

Cek 20 Variabel UEFI Terbesar dan Daftar Boot Entry
Jalankan perintah berikut untuk melihat variabel mana yang memakan ruang paling banyak dan daftar bootloader yang terdaftar:

Bash
ls -lhS /sys/firmware/efi/efivars/ | head -n 20
efibootmgr -v
Verifikasi: Terminal menampilkan daftar file di efivarfs yang diurutkan dari ukuran terbesar ke terkecil, diikuti daftar Boot0000, Boot0001, dan seterusnya.

Hapus Entry Booting Lama yang Tidak Dipakai (Jika Ada)
Periksa output efibootmgr -v. Jika terdapat entry bekas Windows Boot Manager, duplikat ubuntu lama, atau entry PXE/Network yang tidak ada di baris BootOrder, hapus menggunakan nomor heksadesimalnya (contoh 0002):

Bash
sudo efibootmgr -b 0002 -B
Verifikasi: Jalankan efibootmgr -v dan df -h /sys/firmware/efi/efivars untuk memastikan entry lama sudah terhapus dan ruang kosong bertambah.

⚠️ WARNING: Jangan Hapus Variabel efivars Secara Manual
Jangan pernah menghapus file seperti db-*, dbx-*, KEK-*, PK-*, atau variabel OEM di /sys/firmware/efi/efivars/ menggunakan rm atau chattr -i. Menghapus variabel firmware inti pada laptop dengan BIOS InsydeH2O dapat merusak konfigurasi NVRAM dan menyebabkan sistem gagal booting (soft-brick).

Penanganan Jika Penggunaan NVRAM Tetap di Kisaran 90–95%
Jika setelah mengecek efibootmgr ternyata tidak ada entry sisa dan semua file besar di efivarfs adalah variabel sistem/Secure Boot bawaan, biarkan apa adanya. Kondisi tersebut aman selama sudo update-grub tidak memunculkan error No space left on device. Jika suatu saat update GRUB gagal karena batas NVRAM, gunakan sudo grub-install --no-nvram agar pembaruan hanya ditulis ke disk /boot/efi.

Evankece325@evknz:~$ ls -lhS /sys/firmware/efi/efivars/ | head -n 20

efibootmgr -v

total 0

-rw-r--r-- 1 root root 21K Dec 13 06:01 dbx-d719b2cb-3d3a-4596-a3bc-dad00e67656f

-rw-r--r-- 1 root root 11K Dec 13 06:01 db-d719b2cb-3d3a-4596-a3bc-dad00e67656f

-rw-r--r-- 1 root root 6,6K Dec 13 06:01 dbDefault-8be4df61-93ca-11d2-aa0d-00e098032b8c

-rw-r--r-- 1 root root 4,6K Dec 13 06:01 WIFI_MANAGER_IFR_NVDATA-3441803e-5a88-4941-82f0-858a1085276c

-rw-r--r-- 1 root root 2,5K Dec 13 06:01 KEK-8be4df61-93ca-11d2-aa0d-00e098032b8c

-rw-r--r-- 1 root root 2,5K Dec 13 06:01 KEKDefault-8be4df61-93ca-11d2-aa0d-00e098032b8c

-rw-r--r-- 1 root root 2,4K Dec 13 06:01 Custom-ec87d643-eba4-4bb5-a1e5-3f3e36b20da9

-rw-r--r-- 1 root root 2,4K Dec 13 06:01 Setup-ec87d643-eba4-4bb5-a1e5-3f3e36b20da9

-rw-r--r-- 1 root root 1,8K Dec 13 06:01 Custom-4570b7f1-ade8-4943-8dc3-406472842384

-rw-r--r-- 1 root root 1,8K Dec 13 06:01 PchSetup-4570b7f1-ade8-4943-8dc3-406472842384

-rw-r--r-- 1 root root 1,6K Dec 13 06:01 dbxDefault-8be4df61-93ca-11d2-aa0d-00e098032b8c

-rw-r--r-- 1 root root 1,6K Dec 13 06:01 IP6_CONFIG_IFR_NVDATA-02eea107-98db-400e-9830-460a1542d799

-rw-r--r-- 1 root root 1,2K Dec 13 06:01 ASSN-89cb0e8d-393c-4830-bfff-65d9147e8c3b

-rw-r--r-- 1 root root 1,2K Dec 13 06:01 Custom-a04a27f4-df00-4d42-b552-39511302113d

-rw-r--r-- 1 root root 1,2K Dec 13 06:01 Setup-a04a27f4-df00-4d42-b552-39511302113d

-rw-r--r-- 1 root root 1,2K Dec 13 06:01 WBOA-89cb0e8d-393c-4830-bfff-65d9147e8c3b

-rw-r--r-- 1 root root 1,2K Dec 13 06:01 MokListRT-605dab50-e046-4300-abb6-3dd810dd8b23

-rw-r--r-- 1 root root 1,1K Dec 13 06:01 Custom-72c5e28c-7783-43a1-8767-fad73fccafa4

-rw-r--r-- 1 root root 1,1K Dec 13 06:01 SaSetup-72c5e28c-7783-43a1-8767-fad73fccafa4

BootCurrent: 0002

Timeout: 0 seconds

BootOrder: 0002,0001,2001,2002,2003

Boot0001* Windows Boot Manager HD(1,GPT,84c59471-5121-4844-9c28-07df9be3521a,0x800,0x64000)/\EFI\Microsoft\Boot\bootmgfw.efi57494e444f5753000100000088000000780000004200430044004f0042004a004500430054003d007b00390064006500610038003600320063002d0035006300640064002d0034006500370030002d0061006300630031002d006600330032006200330034003400640034003700390035007d00000000000100000010000000040000007fff0400

dp: 04 01 2a 00 01 00 00 00 00 08 00 00 00 00 00 00 00 40 06 00 00 00 00 00 71 94 c5 84 21 51 44 48 9c 28 07 df 9b e3 52 1a 02 02 / 04 04 46 00 5c 00 45 00 46 00 49 00 5c 00 4d 00 69 00 63 00 72 00 6f 00 73 00 6f 00 66 00 74 00 5c 00 42 00 6f 00 6f 00 74 00 5c 00 62 00 6f 00 6f 00 74 00 6d 00 67 00 66 00 77 00 2e 00 65 00 66 00 69 00 00 00 / 7f ff 04 00

data: 57 49 4e 44 4f 57 53 00 01 00 00 00 88 00 00 00 78 00 00 00 42 00 43 00 44 00 4f 00 42 00 4a 00 45 00 43 00 54 00 3d 00 7b 00 39 00 64 00 65 00 61 00 38 00 36 00 32 00 63 00 2d 00 35 00 63 00 64 00 64 00 2d 00 34 00 65 00 37 00 30 00 2d 00 61 00 63 00 63 00 31 00 2d 00 66 00 33 00 32 00 62 00 33 00 34 00 34 00 64 00 34 00 37 00 39 00 35 00 7d 00 00 00 00 00 01 00 00 00 10 00 00 00 04 00 00 00 7f ff 04 00

Boot0002* ubuntu HD(1,GPT,84c59471-5121-4844-9c28-07df9be3521a,0x800,0x64000)/\EFI\ubuntu\shimx64.efi

dp: 04 01 2a 00 01 00 00 00 00 08 00 00 00 00 00 00 00 40 06 00 00 00 00 00 71 94 c5 84 21 51 44 48 9c 28 07 df 9b e3 52 1a 02 02 / 04 04 34 00 5c 00 45 00 46 00 49 00 5c 00 75 00 62 00 75 00 6e 00 74 00 75 00 5c 00 73 00 68 00 69 00 6d 00 78 00 36 00 34 00 2e 00 65 00 66 00 69 00 00 00 / 7f ff 04 00

Boot2001* EFI USB Device RC

dp: 7f ff 04 00

data: 52 43

Boot2002* EFI DVD/CDROM RC

dp: 7f ff 04 00

data: 52 43

Boot2003* EFI Network RC

dp: 7f ff 04 00

data: 52 43

evankece325@evknz:~$

Semua file terbesar di /sys/firmware/efi/efivars/ tersebut adalah sertifikat Secure Boot (dbx, db, KEK) dan variabel konfigurasi bawaan BIOS InsydeH2O (Setup, Custom, PchSetup, SaSetup)—jangan hapus satu pun file di direktori tersebut. Penggunaan 95% (170K / 184K) adalah kondisi normal untuk chip NVRAM berkapasitas kecil dan aman dibiarkan apa adanya.

Satu-satunya entry NVRAM yang bisa dibersihkan secara opsional hanyalah sisa boot entry Windows lama pada efibootmgr, sebelum Anda lanjut ke perbaikan audit prioritas lainnya:

Hapus Sisa Entry Windows Boot Manager (Boot0001) (Opsional)
Jika server ini sudah murni menjalankan Ubuntu Server (Boot0002) dan tidak lagi memakai dual-boot Windows, hapus pointer Boot0001 (ini hanya mengosongkan ~250 byte dan merapikan BootOrder; sedangkan Boot2001–2003 tidak perlu dihapus karena otomatis dibuat ulang oleh BIOS InsydeH2O):

Bash
sudo efibootmgr -b 0001 -B
Verifikasi: Jalankan efibootmgr dan pastikan BootOrder hanya menampilkan 0002,2001,2002,2003 tanpa 0001.

Terapkan Perbaikan Ownership, Firewall UFW, dan Systemd
Setelah urusan NVRAM selesai, jalankan perbaikan untuk 3 temuan audit berikutnya (memperbaiki kepemilikan /home/evankece325 serta 25 skrip /usr/local/bin/homelab-*, menutup port publik di UFW, dan merapikan wings.service):

Bash
sudo chown evankece325:evankece325 /home/evankece325
sudo chown root:root /usr/local/bin/homelab-*
sudo chmod 755 /usr/local/bin/homelab-*

for port in 81/tcp 8080/tcp 8081/tcp 8090/tcp 8443/tcp 22/tcp; do
  sudo ufw delete allow "$port"
done

sudo sed -i 's|/var/run/wings/daemon.pid|/run/wings/daemon.pid|g' /etc/systemd/system/wings.service
sudo systemctl daemon-reload
sudo systemctl reset-failed session-c1.scope
Verifikasi: Jalankan ls -ld /home/evankece325 && sudo ufw status numbered && systemctl --failed untuk memastikan kepemilikan home kembali ke evankece325, port internal tidak lagi berstatus ALLOW IN Anywhere, dan unit gagal berjumlah 0.

Antisipasi Jika Update GRUB/Kernel Suatu Saat Penuh
Biarkan efivarfs tetap di 95%. Jika suatu hari proses apt upgrade atau update-grub memunculkan pesan error No space left on device saat menulis variabel EFI, jalankan instalasi bootloader tanpa menulis ulang ke NVRAM:

Bash
sudo grub-install --no-nvram && sudo update-grub
Verifikasi: Perintah selesai dengan status Installation finished. No error reported. tanpa pesan galat ruang penyimpanan.

Evankece325@evknz:~$ sudo efibootmgr -b 0001 -B

BootCurrent: 0002

Timeout: 0 seconds

BootOrder: 0002,2001,2002,2003

Boot0002* ubuntu HD(1,GPT,84c59471-5121-4844-9c28-07df9be3521a,0x800,0x64000)/\EFI\ubuntu\shimx64.efi

Boot2001* EFI USB Device RC

Boot2002* EFI DVD/CDROM RC

Boot2003* EFI Network RC

evankece325@evknz:~$

Entry Windows Boot Manager (Boot0001) sudah bersih terhapus dan urutan booting (BootOrder: 0002,2001,2002,2003) kini langsung mengarah ke Ubuntu. Urusan NVRAM UEFI sudah selesai.

Lanjutkan ke perbaikan tiga temuan audit berikutnya secara berurutan:

Perbaiki Kepemilikan Direktori Home dan Skrip /usr/local/bin/homelab-*
Kembalikan kepemilikan /home/evankece325 ke user Anda dan kunci seluruh skrip otomasi di /usr/local/bin/ agar dimiliki root:root:

Bash
sudo chown evankece325:evankece325 /home/evankece325
sudo chown root:root /usr/local/bin/homelab-*
sudo chmod 755 /usr/local/bin/homelab-*
Verifikasi: Jalankan ls -ld /home/evankece325 && ls -l /usr/local/bin/homelab-* | head -n 5 dan pastikan owner direktori home adalah evankece325:evankece325 serta owner skrip adalah root:root.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 50 dari 151
FILE-INI          : part_050_dari_151.md
KATA-GLOBAL       : #197,182 s.d. #201,207 dari 650,101 kata
SHA256-ISI        : f1fd6efc9ef6
ID-KELUAR         : [BATAS-050]  --> cocokkan dengan ID-MASUK di awal part_051_dari_151.md
BERLANJUT-KE      : part_051_dari_151.md (dimulai di kata global #201,208)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... head -n 5 dan pastikan owner direktori home adalah evankece325:evankece325 serta owner skrip adalah root:root."
AWAL-BAGIAN-BARU  : "Hapus Aturan UFW ALLOW IN Anywhere untuk Port Internal & SSH Publik Tutup eksposur publik ..."
=============================================================== -->
