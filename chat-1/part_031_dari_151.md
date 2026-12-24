<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 31 dari 151
FILE-INI          : part_031_dari_151.md
KATA-GLOBAL       : #120,613 s.d. #124,654 dari 650,101 kata (4,042 kata)
SHA256-ISI        : 3791d8919893
ID-MASUK          : [BATAS-030]  <-- cocokkan dengan ID-KELUAR di akhir part_030_dari_151.md
TERSAMBUNG-DARI   : part_030_dari_151.md (berakhir di kata global #120,612)
AKHIR-BAGIAN-LALU : "... "%s\n" "${SUMMARY_LINES[@]}")" "$DUR") "$NOTIFY_BIN" "🗄️ Optimasi Database MariaDB Selesai" "$MSG" "3849720" || true fi EOF"
AWAL-BAGIAN-INI   : "sudo chmod +x /usr/local/bin/homelab-db-optimize.sh sudo /usr/local/bin/homelab-db-optimize.sh sudo tee /etc/systemd/system/homelab-db-optimize.service >/dev/null <<'EOF' [Unit] Description=TRPL Homelab MariaDB ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
sudo chmod +x /usr/local/bin/homelab-db-optimize.sh
sudo /usr/local/bin/homelab-db-optimize.sh

sudo tee /etc/systemd/system/homelab-db-optimize.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab MariaDB InnoDB Tuning & Table Optimization
After=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-db-optimize.sh
EOF

sudo tee /etc/systemd/system/homelab-db-optimize.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Optimasi Database MariaDB Setiap Tanggal 1 & 15 Pukul 03:45 WIB

[Timer]
OnCalendar=*-*-01,15 03:45:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-db-optimize.timer
Verifikasi: Jalankan cat /var/lib/homelab/db-optimize.json dan docker exec nc-db mariadb -u root -p"$(docker exec nc-db printenv MARIADB_ROOT_PASSWORD)" -e "SHOW VARIABLES LIKE 'innodb_buffer_pool_size';" (atau MYSQL_ROOT_PASSWORD); nilai innodb_buffer_pool_size terbaca 201326592 (192 MB).

3. Prioritas #15 — Fail2Ban Intrusion Guard (Blokir 10 Menit + Laporan Discord)
Konfigurasi berikut memasang Fail2Ban dengan durasi blokir tepat 10 menit (bantime = 600), mengecualikan jaringan lokal aman serta subnet Tailscale (100.64.0.0/10) agar Anda tidak pernah terkunci secara tidak sengaja, memblokir IP penyerang baik di tingkat firewall host (ufw) maupun rantai container Docker (DOCKER-USER), serta mengirimkan peringatan instan ke Discord:

Bash
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq fail2ban

# 1. Buat aksi blokir ganda (UFW + DOCKER-USER) disertai notifikasi Discord
sudo tee /etc/fail2ban/action.d/homelab-ban.conf >/dev/null <<'EOF'
[Definition]
actionstart =
actionstop =
actioncheck =

actionban = ufw insert 1 deny from <ip> to any comment "Fail2Ban-<name>" >/dev/null 2>&1 || true
            iptables -C DOCKER-USER -s <ip> -j DROP >/dev/null 2>&1 || iptables -I DOCKER-USER 1 -s <ip> -j DROP >/dev/null 2>&1 || true
            /usr/local/bin/homelab-discord-notify.sh "🛡️ Fail2Ban Memblokir IP Penyerang" "• **IP Penyerang:** \`<ip>\`\n• **Target Layanan (Jail):** \`<name>\`\n• **Percobaan Gagal:** \`<failures>x\`\n• **Durasi Blokir:** \`10 menit\`" "15158332" >/dev/null 2>&1 || true

actionunban = ufw delete deny from <ip> to any >/dev/null 2>&1 || true
              iptables -D DOCKER-USER -s <ip> -j DROP >/dev/null 2>&1 || true
EOF

# 2. Konfigurasi jail.local (blokir 10 menit = 600 detik, whitelist Tailscale & Docker)
sudo python3 - <<'PY'
import os

lines = [
    "[DEFAULT]",
    "ignoreip = 127.0.0.1/8 ::1 100.64.0.0/10 172.16.0.0/12",
    "bantime = 600",
    "findtime = 600",
    "maxretry = 5",
    "banaction = homelab-ban",
    "banaction_allports = homelab-ban",
    "",
    "[sshd]",
    "enabled = true",
    "port = 22",
    "backend = systemd",
    "maxretry = 5",
    "",
]

wings_log = "/var/log/pterodactyl/wings.log"
if os.path.exists(wings_log):
    with open("/etc/fail2ban/filter.d/pterodactyl-sftp.conf", "w", encoding="utf-8") as f:
        f.write(
            "[Definition]\n"
            "failregex = ^.*(?:failed to authenticate|authentication failed).*remote_addr[=: ]+\"?<HOST>\"?.*$\n"
            "ignoreregex =\n"
        )
    lines += [
        "[pterodactyl-sftp]",
        "enabled = true",
        "port = 2022",
        f"logpath = {wings_log}",
        "maxretry = 5",
        "",
    ]

npm_log_dir = "/home/evankece325/homelab/npm/data/logs"
if os.path.isdir(npm_log_dir):
    with open("/etc/fail2ban/filter.d/npm-proxy-auth.conf", "w", encoding="utf-8") as f:
        f.write(
            "[Definition]\n"
            "failregex = ^<HOST> - .* \"(?:GET|POST|HEAD) .* HTTP/[0-9.]+\" (?:401|403|444) .*$\n"
            "ignoreregex =\n"
        )
    lines += [
        "[npm-proxy-auth]",
        "enabled = true",
        "port = 80,443,81",
        f"logpath = {npm_log_dir}/*access*.log",
        "maxretry = 15",
        "findtime = 300",
        "",
    ]

with open("/etc/fail2ban/jail.local", "w", encoding="utf-8") as f:
    f.write("\n".join(lines))
PY

sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
Verifikasi: Jalankan sudo fail2ban-client status dan sudo fail2ban-client get sshd bantime; output menampilkan daftar jail aktif (sshd, dll.) serta angka 600 (10 menit).

4. Prioritas #16 — Unattended Security Upgrades (Tanpa Auto-Reboot) & Simpan Snapshot
Langkah terakhir mengaktifkan pembaruan keamanan otomatis khusus repositori keamanan inti Ubuntu (-security), mengunci Automatic-Reboot "false" serta mengecualikan paket Docker agar layanan tidak pernah restart mendadak, menambahkan laporan harian status tambalan keamanan ke Discord, dan memperbarui snapshot cadangan ke Google Drive:

Bash
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq unattended-upgrades

sudo tee /etc/apt/apt.conf.d/20auto-upgrades >/dev/null <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
APT::Periodic::Unattended-Upgrade "1";
EOF

sudo tee /etc/apt/apt.conf.d/52homelab-unattended-upgrades >/dev/null <<'EOF'
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}";
    "${distro_id}:${distro_codename}-security";
    "${distro_id}ESMApps:${distro_codename}-apps-security";
    "${distro_id}ESM:${distro_codename}-infra-security";
};

Unattended-Upgrade::Package-Blacklist {
    "docker-ce";
    "docker-ce-cli";
    "containerd.io";
    "docker-compose-plugin";
    "docker-buildx-plugin";
};

Unattended-Upgrade::DevRelease "false";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "false";
EOF

sudo tee /usr/local/bin/homelab-security-report.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"
LOG_FILE="/var/log/unattended-upgrades/unattended-upgrades.log"
STATE_FILE="/var/lib/homelab/last-sec-report.hash"
mkdir -p /var/lib/homelab

TODAY=$(date '+%Y-%m-%d')
YESTERDAY=$(date -d 'yesterday' '+%Y-%m-%d' 2>/dev/null || date '+%Y-%m-%d')

PATCHED=""
if [[ -f "$LOG_FILE" ]]; then
  PATCHED=$(grep -E "^(${TODAY}|${YESTERDAY}).*Packages that will be upgraded:" "$LOG_FILE" | tail -n 3 | sed 's/.*Packages that will be upgraded: //' || true)
fi

REBOOT_REQ="Tidak"
REBOOT_PKGS=""
if [[ -f /var/run/reboot-required ]]; then
  REBOOT_REQ="Ya (Menunggu jadwal reboot manual)"
  if [[ -f /var/run/reboot-required.pkgs ]]; then
    REBOOT_PKGS=$(tr '\n' ' ' < /var/run/reboot-required.pkgs | xargs)
  fi
fi

SIG=$(printf "%s|%s|%s" "$PATCHED" "$REBOOT_REQ" "$REBOOT_PKGS" | sha256sum | awk '{print $1}')
OLD_SIG=$(cat "$STATE_FILE" 2>/dev/null || true)

if [[ "$SIG" != "$OLD_SIG" && ( -n "$PATCHED" || "$REBOOT_REQ" != "Tidak" ) ]]; then
  echo "$SIG" > "$STATE_FILE"
  if [[ -x "$NOTIFY_BIN" ]]; then
    MSG="• **Paket Keamanan Ditambal:** \`${PATCHED:-Tidak ada paket baru}\`\n• **Perlu Reboot Manual:** \`${REBOOT_REQ}\`"
    [[ -n "$REBOOT_PKGS" ]] && MSG="${MSG}\n• **Pemicu Reboot:** \`${REBOOT_PKGS}\`"
    "$NOTIFY_BIN" "🔐 Laporan Tambalan Keamanan Ubuntu" "$MSG" "3849720" || true
  fi
fi
EOF

sudo chmod +x /usr/local/bin/homelab-security-report.sh
sudo /usr/local/bin/homelab-security-report.sh

sudo tee /etc/systemd/system/homelab-security-report.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Unattended Security Upgrades Reporter

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-security-report.sh
EOF

sudo tee /etc/systemd/system/homelab-security-report.timer >/dev/null <<'EOF'
[Unit]
Description=Periksa Laporan Tambalan Keamanan Setiap Hari Pukul 06:45 WIB

[Timer]
OnCalendar=*-*-* 06:45:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-security-report.timer

# Daftarkan seluruh skrip gelombang 4 ke sistem backup & simpan snapshot ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/usr/local/bin/homelab-tune-mc.sh"
  "/usr/local/bin/homelab-db-optimize.sh"
  "/usr/local/bin/homelab-security-report.sh"
  "/etc/fail2ban/jail.local"
  "/etc/fail2ban/action.d/homelab-ban.conf"'''

if "homelab-tune-mc.sh" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-mc-hibernator.py"', '  "/usr/local/bin/homelab-mc-hibernator.py"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Jalankan sudo unattended-upgrade --dry-run --debug | tail -n 10; perintah selesai tanpa galat dan tidak ada paket Docker di dalam daftar upgrade, serta snapshot baru berhasil diunggah ke Google Drive.

Enam belas prioritas teratas (#1 s/d #16) kini sudah aktif dan tercadangkan ke Google Drive, sementara pengingat pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda memberi kabar sudah berada di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#17 s/d #20):

#17 Audit Keamanan & Perubahan Konfigurasi Mingguan

#18 Docker Healthcheck Injection & Pembersih Image Menggantung

#19 Wake-on-LAN (WoL) & RTC Scheduled Wake-Up (rtcwake)

#20 Multi-Channel Discord Routing & Mode Maintenance (!mute)

pada prioritas 14, terdapat eror



evankece325@evknz:~$ docker exec nc-db mariadb -u root -p"$(docker exec nc-db printenv MARIADB_ROOT_PASSWORD)" -e "SHOW VARIABLES LIKE 'innodb_buffer_pool_size';" Enter password: ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO) evankece325@evknz:~$ docker exec nc-db mariadb -u root -p"$(docker exec nc-db printenv MARIADB_ROOT_PASSWORD)" -e "SHOW VARIABLES LIKE 'innodb_buffer_pool_size';" Enter password: ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO) evankece325@evknz:~$

Galat ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO) muncul karena variabel MARIADB_ROOT_PASSWORD di dalam container nc-db bernilai kosong—container tersebut menggunakan nama variabel lain (MYSQL_ROOT_PASSWORD, berkas secret *_FILE, autentikasi soket lokal unix_socket, atau kredensial pengguna aplikasi MYSQL_USER), sehingga argumen -p"" terbaca tanpa kata sandi.

Verifikasi Nilai innodb_buffer_pool_size pada nc-db dan ptero-db
Jalankan perintah berikut untuk memeriksa seluruh kemungkinan variabel autentikasi (MARIADB_ROOT_PASSWORD, MYSQL_ROOT_PASSWORD, berkas *_FILE, unix_socket, maupun pengguna aplikasi) tanpa menampilkan kata sandi di layar:

Bash
for cid in nc-db ptero-db; do
  echo "=== $cid ==="
  docker exec "$cid" sh -c '
    BIN=$(command -v mariadb || command -v mysql)
    PW="${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"
    [ -z "$PW" ] && [ -r "${MARIADB_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MARIADB_ROOT_PASSWORD_FILE")
    [ -z "$PW" ] && [ -r "${MYSQL_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MYSQL_ROOT_PASSWORD_FILE")
    if [ -n "$PW" ]; then
      MYSQL_PWD="$PW" "$BIN" -u root -e "SHOW VARIABLES LIKE '\''innodb_buffer_pool_size'\'';" 2>/dev/null && exit 0
    else
      "$BIN" -u root -e "SHOW VARIABLES LIKE '\''innodb_buffer_pool_size'\'';" 2>/dev/null && exit 0
    fi
    DB_USER="${MARIADB_USER:-${MYSQL_USER:-}}"
    DB_PASS="${MARIADB_PASSWORD:-${MYSQL_PASSWORD:-}}"
    [ -z "$DB_PASS" ] && [ -r "${MARIADB_PASSWORD_FILE:-/nonexistent}" ] && DB_PASS=$(cat "$MARIADB_PASSWORD_FILE")
    [ -z "$DB_PASS" ] && [ -r "${MYSQL_PASSWORD_FILE:-/nonexistent}" ] && DB_PASS=$(cat "$MYSQL_PASSWORD_FILE")
    MYSQL_PWD="$DB_PASS" "$BIN" -u "$DB_USER" -e "SHOW VARIABLES LIKE '\''innodb_buffer_pool_size'\'';"
  '
done
Verifikasi: Output menampilkan tabel innodb_buffer_pool_size bernilai 201326592 (192 MB) untuk nc-db dan 134217728 (128 MB) untuk ptero-db.

Perbarui homelab-db-optimize.sh agar Mendukung Semua Format Variabel Kredensial
Perbarui skrip optimasi terjadwal agar mariadb-admin dan mariadb-check memakai mekanisme MYSQL_PWD yang sama sehingga defragmentasi tabel berjalan tanpa gagal autentikasi:

Bash
sudo tee /usr/local/bin/homelab-db-optimize.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

REPORT_FILE="/var/lib/homelab/db-optimize.json"
NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"
CFG_DIR="/etc/homelab/mariadb"
mkdir -p "$CFG_DIR" /var/lib/homelab

cat <<'CNF' > "$CFG_DIR/nc-db.cnf"
[mysqld]
innodb_buffer_pool_size = 192M
innodb_flush_log_at_trx_commit = 2
innodb_flush_method = O_DIRECT
innodb_io_capacity = 150
innodb_io_capacity_max = 300
tmp_table_size = 32M
max_heap_table_size = 32M
CNF

cat <<'CNF' > "$CFG_DIR/ptero-db.cnf"
[mysqld]
innodb_buffer_pool_size = 128M
innodb_flush_log_at_trx_commit = 2
innodb_flush_method = O_DIRECT
innodb_io_capacity = 150
innodb_io_capacity_max = 300
tmp_table_size = 24M
max_heap_table_size = 24M
CNF

START_TS=$(date +%s)
SUMMARY_LINES=()
NEED_RESTART=0

for db_cid in "nc-db" "ptero-db"; do
  if ! docker ps --format '{{.Names}}' | grep -q "^${db_cid}$"; then
    continue
  fi

  CONF_TARGET=$(docker exec "$db_cid" sh -c 'if [ -d /etc/mysql/mariadb.conf.d ]; then echo /etc/mysql/mariadb.conf.d; else echo /etc/mysql/conf.d; fi')
  NEW_HASH=$(sha256sum "$CFG_DIR/${db_cid}.cnf" | awk '{print $1}')
  CUR_HASH=$(docker exec "$db_cid" sh -c "sha256sum ${CONF_TARGET}/zz-homelab-hdd.cnf 2>/dev/null | awk '{print \$1}'" || true)

  if [[ "$NEW_HASH" != "$CUR_HASH" ]]; then
    docker cp "$CFG_DIR/${db_cid}.cnf" "${db_cid}:${CONF_TARGET}/zz-homelab-hdd.cnf"
    docker restart -t 30 "$db_cid" >/dev/null
    NEED_RESTART=1
    sleep 4
  fi

  for _ in $(seq 1 15); do
    if docker exec "$db_cid" sh -c '
      PW="${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"
      [ -z "$PW" ] && [ -r "${MARIADB_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MARIADB_ROOT_PASSWORD_FILE")
      [ -z "$PW" ] && [ -r "${MYSQL_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MYSQL_ROOT_PASSWORD_FILE")
      [ -n "$PW" ] && export MYSQL_PWD="$PW"
      ADMIN=$(command -v mariadb-admin || command -v mysqladmin)
      "$ADMIN" ping -u root --silent
    ' >/dev/null 2>&1; then
      break
    fi
    sleep 2
  done

  if docker exec "$db_cid" sh -c '
    PW="${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"
    [ -z "$PW" ] && [ -r "${MARIADB_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MARIADB_ROOT_PASSWORD_FILE")
    [ -z "$PW" ] && [ -r "${MYSQL_ROOT_PASSWORD_FILE:-/nonexistent}" ] && PW=$(cat "$MYSQL_ROOT_PASSWORD_FILE")
    if [ -n "$PW" ]; then export MYSQL_PWD="$PW"; fi
    BIN=$(command -v mariadb-check || command -v mysqlcheck)
    if "$BIN" -u root --auto-repair --optimize --all-databases >/dev/null 2>&1; then
      exit 0
    fi
    DB_USER="${MARIADB_USER:-${MYSQL_USER:-}}"
    DB_PASS="${MARIADB_PASSWORD:-${MYSQL_PASSWORD:-}}"
    [ -z "$DB_PASS" ] && [ -r "${MARIADB_PASSWORD_FILE:-/nonexistent}" ] && DB_PASS=$(cat "$MARIADB_PASSWORD_FILE")
    [ -z "$DB_PASS" ] && [ -r "${MYSQL_PASSWORD_FILE:-/nonexistent}" ] && DB_PASS=$(cat "$MYSQL_PASSWORD_FILE")
    [ -n "$DB_USER" ] && MYSQL_PWD="$DB_PASS" "$BIN" -u "$DB_USER" --auto-repair --optimize --databases "${MARIADB_DATABASE:-${MYSQL_DATABASE:-}}" >/dev/null
  '; then
    SUMMARY_LINES+=("• **\`$db_cid\`**: Tuning InnoDB & optimasi tabel berhasil")
  else
    SUMMARY_LINES+=("• **\`$db_cid\`**: Tuning InnoDB aktif (optimasi tabel dilewati)")
  fi
done

if [[ "$NEED_RESTART" -eq 1 && -x /usr/local/bin/homelab-apply-guardrails.sh ]]; then
  /usr/local/bin/homelab-apply-guardrails.sh >/dev/null 2>&1 || true
fi

END_TS=$(date +%s)
DUR=$((END_TS - START_TS))

cat <<JSON > "$REPORT_FILE"
{
  "duration_sec": $DUR,
  "tuned_applied": $NEED_RESTART,
  "updated_at": $END_TS
}
JSON

if [[ -x "$NOTIFY_BIN" && "${#SUMMARY_LINES[@]}" -gt 0 ]]; then
  MSG=$(printf "%s\n• **Durasi Proses:** \`%s detik\`" "$(printf "%s\n" "${SUMMARY_LINES[@]}")" "$DUR")
  "$NOTIFY_BIN" "🗄️ Optimasi Database MariaDB Selesai" "$MSG" "3849720" || true
fi
EOF

sudo chmod +x /usr/local/bin/homelab-db-optimize.sh
sudo /usr/local/bin/homelab-db-optimize.sh
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
Verifikasi: Perintah selesai tanpa galat dan notifikasi Discord 🗄️ Optimasi Database MariaDB Selesai menampilkan status Tuning InnoDB & optimasi tabel berhasil pada kedua container database.

=== nc-db ===

Variable_name Value

innodb_buffer_pool_size 201326592

=== ptero-db ===

Variable_name Value

innodb_buffer_pool_size 134217728

Nilai konfigurasi memori InnoDB pada kedua container database sudah aktif dan sesuai dengan batas cgroup RAM masing-masing:

nc-db: 201326592 bytes (192 MiB)

ptero-db: 134217728 bytes (128 MiB)

Jika pembaruan skrip /usr/local/bin/homelab-db-optimize.sh beserta ekspor snapshot (--mark-good dan export-homelab-config.sh) pada Langkah 2 juga sudah dijalankan, maka seluruh 16 prioritas teratas (#1 s/d #16) telah aktif dan aman di Google Drive.

Pengingat pendaftaran kunci MOK Secure Boot untuk pengisian baterai 80% tetap tersimpan sampai Anda memberi kabar sudah berada di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#17 s/d #20):

#17 Audit Keamanan & Perubahan Konfigurasi Mingguan

#18 Docker Healthcheck Injection & Pembersih Image Menggantung

#19 Wake-on-LAN (WoL) & RTC Scheduled Wake-Up (rtcwake)

#20 Multi-Channel Discord Routing & Mode Maintenance (!mute)

sepertinya seluruh fungsi sudah bekerja dengan baik, mari kita lanjutkan ke fitur selanjutnya

Penerapan gelombang kelima (Prioritas #17 hingga #20) difokuskan untuk memperketat audit keamanan dan deteksi perubahan konfigurasi mingguan, menyuntikkan healthcheck serta pembersihan image Docker otomatis, menyiapkan pemulihan daya pasca-shutdown melalui Wake-on-LAN (WoL) dan RTC BIOS (rtcwake), serta memisahkan rute notifikasi Discord ke channel berbeda lengkap dengan Mode Maintenance (!mute).

1. Prioritas #20 (Fondasi Routing) — Multi-Channel Discord Routing & Mode Maintenance (!mute)
Pengaturan rute multi-channel dipasang lebih dulu agar seluruh auditor baru (keamanan, pemeliharaan Docker, dan jadwal wake-up) langsung dapat mengarahkan laporannya ke kategori channel masing-masing. Sistem ini otomatis mengekstrak webhook utama Anda sebagai fallback bawaan sehingga semua notifikasi tetap berjalan normal sebelum maupun sesudah Anda memisahkan webhook tiap channel:

Bash
sudo mkdir -p /etc/homelab /var/lib/homelab

# 1. Ekstrak webhook Discord yang sudah ada sebagai WEBHOOK_DEFAULT
sudo python3 - <<'PY'
import glob, os, re

pattern = re.compile(r'https://(?:canary\.|ptb\.)?discord(?:app)?\.com/api/webhooks/[0-9]+/[A-Za-z0-9_-]+')
found_url = ""

candidates = [
    "/usr/local/bin/homelab-discord-notify.sh",
    "/home/evankece325/homelab/status-page/.env",
    "/home/evankece325/homelab/status-page/main.py",
    "/home/evankece325/homelab/status-page/docker-compose.yml",
] + glob.glob("/etc/homelab/*")

for path in candidates:
    if os.path.isfile(path):
        try:
            with open(path, "r", encoding="utf-8", errors="ignore") as f:
                m = pattern.search(f.read())
            if m:
                found_url = m.group(0)
                break
        except Exception:
            pass

conf_path = "/etc/homelab/discord-channels.conf"
if not os.path.exists(conf_path):
    with open(conf_path, "w", encoding="utf-8") as f:
        f.write(
            f'WEBHOOK_DEFAULT="{found_url}"\n'
            'WEBHOOK_CRITICAL=""\n'
            'WEBHOOK_SECURITY=""\n'
            'WEBHOOK_NETWORK=""\n'
            'WEBHOOK_GAME=""\n'
            'WEBHOOK_SYSTEM=""\n'
        )
os.chmod(conf_path, 0o600)
PY

# 2. Perbarui homelab-discord-notify.sh dengan dukungan multi-channel, antrean offline, & !mute
sudo tee /usr/local/bin/homelab-discord-notify.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

CONF_FILE="/etc/homelab/discord-channels.conf"
MUTE_FILE="/var/lib/homelab/maintenance-mute.json"
QUEUE_FILE="/var/lib/homelab/discord-queue.jsonl"
MUTED_LOG="/var/log/homelab-muted.log"

mkdir -p /var/lib/homelab

MODE="${1:-}"
TITLE="${1:-Notifikasi Homelab}"
DESC="${2:-}"
COLOR="${3:-3849720}"
CATEGORY="${4:-auto}"

CONF_FILE="$CONF_FILE" MUTE_FILE="$MUTE_FILE" QUEUE_FILE="$QUEUE_FILE" MUTED_LOG="$MUTED_LOG" \
MODE="$MODE" TITLE="$TITLE" DESC="$DESC" COLOR="$COLOR" CATEGORY="$CATEGORY" python3 - <<'PY'
import json, os, re, time, urllib.error, urllib.request

conf_file = os.environ["CONF_FILE"]
mute_file = os.environ["MUTE_FILE"]
queue_file = os.environ["QUEUE_FILE"]
muted_log = os.environ["MUTED_LOG"]

mode = os.environ.get("MODE", "")
title = os.environ.get("TITLE", "")
desc = os.environ.get("DESC", "")
color_raw = os.environ.get("COLOR", "3849720")
category = os.environ.get("CATEGORY", "auto").strip().lower()

try:
    color = int(color_raw)
except Exception:
    color = 3849720


def load_webhooks() -> dict:
    cfg = {}
    if os.path.exists(conf_file):
        with open(conf_file, "r", encoding="utf-8") as f:
            for line in f:
                line = line.strip()
                if not line or line.startswith("#") or "=" not in line:
                    continue
                k, v = line.split("=", 1)
                cfg[k.strip()] = v.strip().strip('"').strip("'")
    default_url = cfg.get("WEBHOOK_DEFAULT", "")
    return {
        "default": default_url,
        "critical": cfg.get("WEBHOOK_CRITICAL") or default_url,
        "security": cfg.get("WEBHOOK_SECURITY") or default_url,
        "network": cfg.get("WEBHOOK_NETWORK") or default_url,
        "game": cfg.get("WEBHOOK_GAME") or default_url,
        "system": cfg.get("WEBHOOK_SYSTEM") or default_url,
    }


def detect_category(t: str, d: str) -> str:
    text = f"{t} {d}".lower()
    if any(k in text for k in ("darurat", "korupsi", "smart", "terputus", "gagal", "critical", "🚨")):
        return "critical"
    if any(k in text for k in ("fail2ban", "keamanan", "security", "ssh", "intrusi", "tambalan", "🔐")):
        return "security"
    if any(k in text for k in ("jaringan", "wi-fi", "wifi", "tailscale", "ddns", "cgnat", "🌐")):
        return "network"
    if any(k in text for k in ("minecraft", "tps", "spark", "tidur", "bangun", "whitelist", "plugin", "☀️", "💤")):
        return "game"
    return "system"


def is_muted(cat: str) -> tuple[bool, str]:
    if not os.path.exists(mute_file):
        return False, ""
    try:
        with open(mute_file, "r", encoding="utf-8") as f:
            st = json.load(f)
        until_ts = float(st.get("until_ts", 0))
        if time.time() < until_ts:
            mute_crit = bool(st.get("mute_critical", False))
            if cat == "critical" and not mute_crit:
                return False, ""
            return True, str(st.get("reason", "Maintenance"))
    except Exception:
        pass
    return False, ""


def post_webhook(url: str, payload: dict) -> bool:
    if not url:
        return False
    body = json.dumps(payload).encode("utf-8")
    req = urllib.request.Request(
        url,
        data=body,
        headers={
            "Content-Type": "application/json",
            "User-Agent": "TRPL-Homelab-Notifier/2.0",
        },
        method="POST",
    )
    try:
        with urllib.request.urlopen(req, timeout=8) as resp:
            return 200 <= resp.status < 300
    except Exception:
        return False


webhooks = load_webhooks()

if mode == "--flush":
    if not os.path.exists(queue_file):
        raise SystemExit(0)
    remaining = []
    with open(queue_file, "r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if not line:
                continue
            try:
                item = json.loads(line)
                cat = item.get("category", "system")
                target_url = webhooks.get(cat) or webhooks.get("default", "")
                if not post_webhook(target_url, item["payload"]):
                    remaining.append(line)
            except Exception:
                pass
    if remaining:
        with open(queue_file, "w", encoding="utf-8") as f:
            f.write("\n".join(remaining) + "\n")
    else:
        os.remove(queue_file)
    raise SystemExit(0)

if category in ("", "auto"):
    category = detect_category(title, desc)

muted, reason = is_muted(category)
if muted:
    with open(muted_log, "a", encoding="utf-8") as f:
        f.write(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] [MUTED:{category}] ({reason}) {title}\n")
    raise SystemExit(0)

cat_badge = {
    "critical": "CRITICAL",
    "security": "SECURITY",
    "network": "NETWORK",
    "game": "MINECRAFT",
    "system": "SYSTEM",
}.get(category, "SYSTEM")

payload = {
    "embeds": [
        {
            "title": title[:250],
            "description": desc[:4000],
            "color": color,
            "footer": {"text": f"TRPL Homelab • Channel: {cat_badge}"},
            "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
        }
    ]
}

target_url = webhooks.get(category) or webhooks.get("default", "")
if target_url and not post_webhook(target_url, payload):
    with open(queue_file, "a", encoding="utf-8") as f:
        f.write(json.dumps({"category": category, "payload": payload}) + "\n")
PY
EOF

sudo chmod +x /usr/local/bin/homelab-discord-notify.sh
Verifikasi: Jalankan sudo /usr/local/bin/homelab-discord-notify.sh "🧪 Uji Routing Multi-Channel" "Pengelompokan kategori notifikasi dan mode maintenance aktif." "3849720" "system"; notifikasi terkirim ke Discord dengan label Channel: SYSTEM di bagian bawah pesan.

2. Prioritas #17 — Audit Keamanan & Perubahan Konfigurasi Mingguan
Skrip berikut mengevaluasi status firewall UFW, port terbuka pada antarmuka jaringan, konfigurasi SSH, izin akses berkas sensitif (.env, config.yml, discord-channels.conf), serta mendeteksi perubahan hash SHA-256 pada file konfigurasi inti lalu mengirimkan skor keamanannya ke kategori channel security:

Bash
sudo tee /usr/local/bin/homelab-security-audit.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

REPORT_FILE="/var/lib/homelab/security-audit.json"
BASELINE_FILE="/var/lib/homelab/security-baseline.json"
NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"
mkdir -p /var/lib/homelab

UFW_OUT=$(ufw status verbose 2>/dev/null || echo "inactive")
SS_OUT=$(ss -tuln 2>/dev/null || true)
DOCKER_PS=$(docker ps --format '{{.Names}}|{{.Image}}|{{.Ports}}' 2>/dev/null || true)

UFW_OUT="$UFW_OUT" SS_OUT="$SS_OUT" DOCKER_PS="$DOCKER_PS" \
REPORT_FILE="$REPORT_FILE" BASELINE_FILE="$BASELINE_FILE" NOTIFY_BIN="$NOTIFY_BIN" python3 - <<'PY'
import glob, hashlib, json, os, re, stat, subprocess, time

ufw_out = os.environ.get("UFW_OUT", "")
ss_out = os.environ.get("SS_OUT", "")
docker_ps = os.environ.get("DOCKER_PS", "")
report_file = os.environ["REPORT_FILE"]
baseline_file = os.environ["BASELINE_FILE"]
notify_bin = os.environ["NOTIFY_BIN"]

score = 100
findings = []

# 1. Cek UFW Firewall
if "Status: active" not in ufw_out:
    score -= 25
    findings.append("Firewall UFW tidak aktif!")
elif "deny (incoming)" not in ufw_out:
    score -= 10
    findings.append("Kebijakan default incoming UFW bukan deny.")

# 2. Cek Port Terbuka pada 0.0.0.0 / ::
allowed_ports = {22, 53, 80, 81, 443, 2022, 5353, 8080, 8081, 8090, 8443, 19132, 25565}
unexpected_ports = set()
for line in ss_out.splitlines():
    parts = line.split()
    if len(parts) < 5:
        continue
    local_addr = parts[4]
    if local_addr.startswith(("127.", "[::1]", "172.")):
        continue
    m = re.search(r':(\d+)$', local_addr)
    if m:
        p = int(m.group(1))
        if p not in allowed_ports and p < 32768:
            unexpected_ports.add(p)

if unexpected_ports:
    score -= min(20, 5 * len(unexpected_ports))
    findings.append(f"Port publik tidak terdaftar terbuka: `{sorted(unexpected_ports)}`")

# 3. Cek Izin Berkas Sensitif (World-Readable / World-Writable)
sensitive_files = [
    "/etc/homelab/discord-channels.conf",
    "/etc/pterodactyl/config.yml",
] + glob.glob("/home/evankece325/homelab/**/.env", recursive=True)

loose_files = []
for fp in sensitive_files:
    if os.path.isfile(fp):
        st = os.stat(fp)
        mode = stat.S_IMODE(st.st_mode)
        if mode & (stat.S_IWOTH | stat.S_IROTH):
            # Amankan izin berkas .env & conf secara otomatis
            if fp.endswith((".env", ".conf")):
                os.chmod(fp, 0o600)
            loose_files.append(f"{os.path.basename(fp)} ({oct(mode)})")

if loose_files:
    score -= min(15, 5 * len(loose_files))
    findings.append(f"Izin berkas sensitif terlalu terbuka (diperketat): `{', '.join(loose_files)}`")

# 4. Cek Container Privileged
priv_containers = []
for line in docker_ps.splitlines():
    if not line.strip():
        continue
    cname = line.split("|", 1)[0]
    res = subprocess.run(
        ["docker", "inspect", "-f", "{{.HostConfig.Privileged}}", cname],
        capture_output=True, text=True, check=False
    )
    if res.stdout.strip() == "true":
        priv_containers.append(cname)

if priv_containers:
    score -= 10
    findings.append(f"Container berjalan mode privileged: `{', '.join(priv_containers)}`")

# 5. Deteksi Drift Konfigurasi Inti (SHA-256)
watched_files = [
    "/etc/ssh/sshd_config",
    "/etc/pterodactyl/config.yml",
    "/etc/ufw/user.rules",
    "/etc/fail2ban/jail.local",
] + sorted(glob.glob("/home/evankece325/homelab/*/docker-compose.yml"))

current_hashes = {}
for wf in watched_files:
    if os.path.isfile(wf):
        try:
            with open(wf, "rb") as f:
                current_hashes[wf] = hashlib.sha256(f.read()).hexdigest()[:16]
        except Exception:
            pass

prev_hashes = {}
if os.path.exists(baseline_file):
    try:
        with open(baseline_file, "r", encoding="utf-8") as f:
            prev_hashes = json.load(f)
    except Exception:
        pass

changed_files = []
if prev_hashes:
    for wf, h in current_hashes.items():
        if wf in prev_hashes and prev_hashes[wf] != h:
            changed_files.append(wf)

with open(baseline_file + ".tmp", "w", encoding="utf-8") as f:
    json.dump(current_hashes, f, indent=2)
os.replace(baseline_file + ".tmp", baseline_file)

score = max(0, score)
report = {
    "security_score": score,
    "findings": findings,
    "config_drift": changed_files,
    "updated_at": int(time.time()),
}

with open(report_file + ".tmp", "w", encoding="utf-8") as f:
    json.dump(report, f, indent=2)
os.replace(report_file + ".tmp", report_file)

if os.path.exists(notify_bin):
    badge = "🟢" if score >= 90 else ("🟡" if score >= 75 else "🔴")
    lines = [f"• **Skor Keamanan Sistem:** {badge} **`{score}/100`**"]
    if findings:
        lines.extend(f"• ⚠️ {item}" for item in findings)
    else:
        lines.append("• ✅ Firewall UFW, izin berkas sensitif, dan aturan port dalam kondisi aman.")
    if changed_files:
        lines.append(f"• 📝 **Perubahan Konfigurasi Terdeteksi:** `{', '.join(os.path.basename(x) for x in changed_files)}`")
    color = 1096065 if score >= 90 else (16098851 if score >= 75 else 15158332)
    subprocess.run([notify_bin, "🛡️ Audit Keamanan & Konfigurasi Mingguan", "\n".join(lines), str(color), "security"], check=False)
PY
EOF

sudo chmod +x /usr/local/bin/homelab-security-audit.sh
sudo /usr/local/bin/homelab-security-audit.sh

sudo tee /etc/systemd/system/homelab-security-audit.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Weekly Security & Config Drift Audit

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-security-audit.sh
EOF

sudo tee /etc/systemd/system/homelab-security-audit.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Audit Keamanan Mingguan Setiap Hari Minggu Pukul 04:00 WIB

[Timer]
OnCalendar=Sun *-*-* 04:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-security-audit.timer
Verifikasi: Jalankan cat /var/lib/homelab/security-audit.json; JSON menampilkan security_score serta daftar temuan, dan laporan masuk ke channel Discord berkategori SECURITY.

3. Prioritas #18 — Docker Healthcheck Injection & Pembersih Image Menggantung
Langkah berikut menyuntikkan blok healthcheck standar ke file docker-compose.yml pada layanan infrastruktur (dengan validasi docker compose config -q otomatis), mengaktifkan detektor container hang pada homelab-watchdog.sh (me-restart container jika statusnya unhealthy), serta menjadwalkan pembersihan mingguan untuk dangling images dan build cache Docker setiap Minggu pukul 04.15 WIB:

Bash
sudo tee /usr/local/bin/homelab-docker-maintenance.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

MODE="${1:-check}"
NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"

# 1. Suntikkan healthcheck ke docker-compose.yml layanan infrastruktur yang belum memilikinya
python3 - <<'PY'
import glob, os, shutil, subprocess, yaml

hc_templates = {
    "status-monitor": {
        "test": ["CMD-SHELL", "python3 -c 'import urllib.request; urllib.request.urlopen(\"http://127.0.0.1:8090/\", timeout=4)' || exit 1"],
        "interval": "45s",
        "timeout": "10s",
        "retries": 3,
        "start_period": "20s",
    },
    "nc-app": {
        "test": ["CMD-SHELL", "curl -fsS http://127.0.0.1/status.php || exit 1"],
        "interval": "60s",
        "timeout": "10s",
        "retries": 3,
        "start_period": "45s",
    },
    "ptero-panel": {
        "test": ["CMD-SHELL", "curl -fsS http://127.0.0.1/up || exit 1"],
        "interval": "60s",
        "timeout": "10s",
        "retries": 3,
        "start_period": "45s",
    },
    "npm": {
        "test": ["CMD-SHELL", "curl -fsS http://127.0.0.1:81/api/ || exit 1"],
        "interval": "60s",
        "timeout": "10s",
        "retries": 3,
        "start_period": "30s",
    },
}

for compose_file in sorted(glob.glob("/home/evankece325/homelab/*/docker-compose.yml")):
    try:
        with open(compose_file, "r", encoding="utf-8") as f:
            data = yaml.safe_load(f) or {}
        services = data.get("services")
        if not isinstance(services, dict):
            continue

        modified = False
        for svc_name, svc_cfg in services.items():
            if not isinstance(svc_cfg, dict):
                continue
            cname = svc_cfg.get("container_name", svc_name)
            if cname in hc_templates and "healthcheck" not in svc_cfg:
                svc_cfg["healthcheck"] = hc_templates[cname]
                modified = True

        if modified:
            bak_file = compose_file + ".hc.bak"
            shutil.copy2(compose_file, bak_file)
            with open(compose_file, "w", encoding="utf-8") as f:
                yaml.safe_dump(data, f, sort_keys=False)
            chk = subprocess.run(
                ["docker", "compose", "-f", compose_file, "config", "-q"],
                capture_output=True, text=True, check=False
            )
            if chk.returncode != 0:
                shutil.move(bak_file, compose_file)
            else:
                os.remove(bak_file)
    except Exception:
        pass
PY

# 2. Deteksi & pulihkan container yang berstatus unhealthy (hang)
UNHEALTHY=$(docker ps --filter "health=unhealthy" --format "{{.Names}}" 2>/dev/null || true)
if [[ -n "$UNHEALTHY" ]]; then
  for cname in $UNHEALTHY; do
    docker restart -t 25 "$cname" >/dev/null 2>&1 || true
    if [[ -x "$NOTIFY_BIN" ]]; then
      "$NOTIFY_BIN" "🩺 Container Unhealthy Dipulihkan" "• **Container:** \`$cname\`\n• **Penyebab:** Gagal merespons *healthcheck* internal.\n• **Tindakan:** Container di-restart otomatis." "16098851" "system" || true
    fi
  done
  /usr/local/bin/homelab-apply-guardrails.sh >/dev/null 2>&1 || true
fi

# 3. Pembersihan mingguan dangling images & build cache lama
if [[ "$MODE" == "--prune" ]]; then
  BEFORE_DF=$(df -h / | awk 'NR==2 {print $4}')
  IMG_OUT=$(docker image prune -f 2>/dev/null | tail -n 1 || echo "0B")
  BLD_OUT=$(docker builder prune -f --filter "until=168h" 2>/dev/null | tail -n 1 || echo "0B")
  AFTER_DF=$(df -h / | awk 'NR==2 {print $4}')

  if [[ -x "$NOTIFY_BIN" ]]; then
    "$NOTIFY_BIN" "🧹 Pembersihan Mingguan Image & Cache Docker" \
      "• **Dangling Images:** \`${IMG_OUT}\`\n• **Build Cache (>7 hari):** \`${BLD_OUT}\`\n• **Sisa Ruang HDD (`/`):** \`${BEFORE_DF}\` → \`${AFTER_DF}\`" \
      "3849720" "system" || true
  fi
fi
EOF

sudo chmod +x /usr/local/bin/homelab-docker-maintenance.sh
sudo /usr/local/bin/homelab-docker-maintenance.sh check

# Kaitkan pemeriksaan unhealthy ke homelab-watchdog.sh
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-watchdog.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

if "homelab-docker-maintenance.sh" not in txt:
    txt = txt.replace(
        "# Audit Port & Web Endpoints",
        "/usr/local/bin/homelab-docker-maintenance.sh check >/dev/null 2>&1 || true\n\n# Audit Port & Web Endpoints",
        1,
    )
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo tee /etc/systemd/system/homelab-docker-cleanup.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab Weekly Docker Dangling Image & Build Cache Pruner
After=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-docker-maintenance.sh --prune
EOF

sudo tee /etc/systemd/system/homelab-docker-cleanup.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Pembersihan Image Docker Mingguan Setiap Hari Minggu Pukul 04:15 WIB

[Timer]
OnCalendar=Sun *-*-* 04:15:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-docker-cleanup.timer
Verifikasi: Jalankan docker compose -f /home/evankece325/homelab/status-page/docker-compose.yml config | grep -A 5 healthcheck; blok healthcheck: tampil rapi dan systemctl is-active homelab-docker-cleanup.timer berstatus active.

4. Prioritas #19 — Wake-on-LAN (WoL) & RTC Scheduled Wake-Up (rtcwake)
Langkah berikut memasang ethtool, mengaktifkan Wake-on-LAN (wol g) pada port Ethernet fisik setiap kali boot serta mencatat alamat MAC-nya ke /var/lib/homelab/power-wake.json, membuat pengatur bangun terjadwal BIOS RTC (homelab-set-rtcwake.sh dengan jadwal bangun pagi pukul 06:00 WIB), dan menanamkannya ke homelab-battery-guard.py agar sebelum laptop mati darurat pada baterai ≤ 15%, alarm RTC otomatis dipasang di motherboard:

Bash
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq ethtool

# 1. Buat kebijakan default RTC Wake-Up (bangun otomatis pukul 06:00 WIB setelah shutdown darurat)
if [[ ! -f /var/lib/homelab/rtc-wake-policy.json ]]; then
  sudo tee /var/lib/homelab/rtc-wake-policy.json >/dev/null <<'EOF'
{
  "enabled": true,
  "wake_hour": 6,
  "wake_minute": 0
}
EOF
fi

# 2. Skrip aktivasi Wake-on-LAN (WoL) & pencatat MAC Address
sudo tee /usr/local/bin/homelab-wol-enable.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

STATE_FILE="/var/lib/homelab/power-wake.json"
mkdir -p /var/lib/homelab

STATE_FILE="$STATE_FILE" python3 - <<'PY'
import glob, json, os, subprocess, time

state_file = os.environ["STATE_FILE"]
eth_ifaces = []

for path in sorted(glob.glob("/sys/class/net/*")):
    iface = os.path.basename(path)
    if iface.startswith(("en", "eth")):
        mac = ""
        try:
            with open(os.path.join(path, "address"), "r", encoding="utf-8") as f:
                mac = f.read().strip()
        except Exception:
            pass
        subprocess.run(["ethtool", "-s", iface, "wol", "g"], check=False)
        out = subprocess.run(["ethtool", iface], capture_output=True, text=True, check=False).stdout
        wol_mode = "unknown"
        for line in out.splitlines():
            if "Wake-on:" in line and "Supports" not in line:
                wol_mode = line.split(":", 1)[1].strip()
        eth_ifaces.append({"iface": iface, "mac": mac, "wol": wol_mode})

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 31 dari 151
FILE-INI          : part_031_dari_151.md
KATA-GLOBAL       : #120,613 s.d. #124,654 dari 650,101 kata
SHA256-ISI        : 3791d8919893
ID-KELUAR         : [BATAS-031]  --> cocokkan dengan ID-MASUK di awal part_032_dari_151.md
BERLANJUT-KE      : part_032_dari_151.md (dimulai di kata global #124,655)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... and "Supports" not in line: wol_mode = line.split(":", 1)[1].strip() eth_ifaces.append({"iface": iface, "mac": mac, "wol": wol_mode})"
AWAL-BAGIAN-BARU  : "data = {} if os.path.exists(state_file): try: with open(state_file, "r", encoding="utf-8") as f: data = json.load(f) ..."
=============================================================== -->
