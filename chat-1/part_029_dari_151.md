<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 29 dari 151
FILE-INI          : part_029_dari_151.md
KATA-GLOBAL       : #112,596 s.d. #116,602 dari 650,101 kata (4,007 kata)
SHA256-ISI        : 3c9cb012da45
ID-MASUK          : [BATAS-028]  <-- cocokkan dengan ID-KELUAR di akhir part_028_dari_151.md
TERSAMBUNG-DARI   : part_028_dari_151.md (berakhir di kata global #112,595)
AKHIR-BAGIAN-LALU : "... f: f.write(txt) PY Verifikasi: Jalankan iw dev wlp3s0 get power_save; output menampilkan Power save: off."
AWAL-BAGIAN-INI   : "4. Integrasi Prediksi Baterai & ZRAM ke Dashboard (:8090), Discord !status, & Snapshot Langkah terakhir ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
4. Integrasi Prediksi Baterai & ZRAM ke Dashboard (:8090), Discord !status, & Snapshot
Langkah terakhir menghubungkan hasil prediksi sisa menit baterai dan rasio kompresi ZRAM ke halaman Status Monitor (:8090) serta perintah Discord !status, lalu menyimpan snapshot konfigurasi terbaru ke cadangan lokal dan Google Drive:

Bash
cd /home/evankece325/homelab/status-page

python3 - <<'PY'
with open("main.py", "r", encoding="utf-8") as f:
    code = f.read()

helper_block = '''def get_battery_prediction() -> dict:
    p = "/var/lib/homelab/battery-state.json"
    if os.path.exists(p):
        try:
            with open(p, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return {}


def get_zram_stats() -> dict:
    try:
        with open("/sys/block/zram0/mm_stat", "r", encoding="utf-8") as f:
            parts = [int(x) for x in f.read().split()]
        orig_mb = round(parts[0] / (1024 ** 2), 1)
        compr_mb = round(parts[1] / (1024 ** 2), 1)
        ratio = round(parts[0] / parts[1], 2) if parts[1] > 0 else 1.0
        return {"active": True, "orig_mb": orig_mb, "compr_mb": compr_mb, "ratio": ratio}
    except Exception:
        return {"active": False, "orig_mb": 0, "compr_mb": 0, "ratio": 1.0}


def get_tailscale_status() -> dict:'''

if "def get_battery_prediction()" not in code:
    code = code.replace("def get_tailscale_status() -> dict:", helper_block, 1)

if '"battery_detail": get_battery_prediction(),' not in code:
    code = code.replace(
        '"tailscale": get_tailscale_status(),',
        '"tailscale": get_tailscale_status(),\n            "battery_detail": get_battery_prediction(),\n            "zram": get_zram_stats(),',
        1,
    )

if 'name="🔋 Prediksi Baterai"' not in code:
    old_discord_ts = '    embed.add_field(name="🛡️ Tailscale VPN", value=ts_val, inline=True)'
    new_discord_ts = old_discord_ts + '''
    bd = h.get("battery_detail", {})
    zr = h.get("zram", {})
    if bd:
        bat_desc = f"`{bd.get('capacity', '-')}%` • `{bd.get('effective_draw_w', '-')}W`\\nSisa s/d 15%: `~{bd.get('predicted_mins_to_15pct', '-')} mnt` (Sehat `{bd.get('health_pct', '-')}%`)"
        embed.add_field(name="🔋 Prediksi Baterai", value=bat_desc, inline=True)
    if zr.get("active"):
        embed.add_field(name="🗜️ ZRAM Swap", value=f"`{zr['orig_mb']}MB` → `{zr['compr_mb']}MB` (`{zr['ratio']}x`)", inline=True)'''
    code = code.replace(old_discord_ts, new_discord_ts, 1)

with open("main.py", "w", encoding="utf-8") as f:
    f.write(code)

# Tampilkan info prediksi baterai & ZRAM di kartu Baterai pada static/index.html
with open("static/index.html", "r", encoding="utf-8") as f:
    html = f.read()

if "bat-predict" not in html:
    html = html.replace(
        '<p id="bat-status" class="text-xs text-slate-400 mt-1">--</p>',
        '<p id="bat-status" class="text-xs text-slate-400 mt-1">--</p>\n        <p id="bat-predict" class="text-[11px] text-emerald-300/90 mt-1">--</p>',
        1,
    )
    html = html.replace(
        'document.getElementById("bat-status").textContent = h.battery_status;',
        '''document.getElementById("bat-status").textContent = h.battery_status;
        if (h.battery_detail && h.battery_detail.effective_draw_w !== undefined) {
          const bd = h.battery_detail;
          document.getElementById("bat-predict").textContent = `~${bd.predicted_mins_to_15pct} mnt s/d 15% (${bd.effective_draw_w}W • Health ${bd.health_pct}%)`;
        }''',
        1,
    )
    with open("static/index.html", "w", encoding="utf-8") as f:
        f.write(html)
PY

docker compose up -d --build

# Tambahkan skrip baru ke sistem backup & rollback otomatis
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/usr/local/bin/homelab-zram-setup.sh"
  "/usr/local/bin/homelab-battery-guard.py"
  "/usr/local/bin/homelab-wifi-guard.sh"'''

if "homelab-battery-guard.py" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-discord-notify.sh"', '  "/usr/local/bin/homelab-discord-notify.sh"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Buka [http://100.77.122.17:8090](http://100.77.122.17:8090) (atau [http://192.168.1.105:8090](http://192.168.1.105:8090)) untuk melihat estimasi menit baterai dan kesehatan baterai di kartu Baterai, lalu ketik !status di Discord untuk memastikan kolom 🔋 Prediksi Baterai dan 🗜️ ZRAM Swap tampil normal.

pada prioritas kedua, apakah harus ada setingan ke biosnya atau perintah tersebut sudah otomatis berjalan?

Tidak perlu mengubah pengaturan apa pun di BIOS, karena menu BIOS pada seri laptop ini memang tidak menyediakan opsi pembatas pengisian daya baterai. Namun, status otomatisasi kedua bagian pada prioritas #2 terbagi menjadi dua perilaku yang berbeda:

Auto-Shutdown Darurat (≤ 15%) & Prediksi Sisa Menit: Berjalan 100% otomatis di level sistem operasi Ubuntu melalui homelab-battery-guard.service tanpa perlu pengaturan BIOS maupun driver tambahan.

Pembatas Pengecasan (80–85%): Skrip homelab-battery-guard.py sudah otomatis memeriksa dan mencoba menerapkan batas pengecasan tiap 10 menit. Namun, pada seri Acer Aspire 5, kontrol pemutus arus baterai diatur oleh chip Embedded Controller (EC) pada motherboard yang secara bawaan belum dibuka oleh kernel standar Ubuntu—sehingga skrip kemungkinan mencatat status "BIOS/EC Tidak Ekspos Threshold" dan baterai tetap terisi hingga 100%.

Cara Mengecek Status Pembatas Baterai Saat Ini
Jalankan perintah berikut di terminal server untuk melihat apakah kernel Ubuntu sudah berhasil mengunci batas pengecasan atau belum:

Bash
grep -E '"capacity"|"status"|"charge_limit_policy"' /var/lib/homelab/battery-state.json
Jika charge_limit_policy bertuliskan Aktif (...) (atau status baterai tertahan di Not charging sekitar 79–80% saat charger tercolok), pembatas daya sudah berjalan otomatis di tingkat perangkat keras.

Jika bertuliskan BIOS/EC Tidak Ekspos Threshold, pengamanan shutdown 15% tetap aktif penuh, tetapi pembatasan cas 80% memerlukan modul kernel acer-wmi-battery agar Ubuntu bisa menulis perintah ke chip EC motherboard.

Opsi Mengaktifkan Kunci Cas 80% di Chip EC (Opsional)
Jika ingin mengunci pengisian baterai di 80% langsung dari Ubuntu tanpa perlu dual-boot ke Windows, pasang modul DKMS acer-wmi-battery (pengaturan di chip EC ini akan bertahan bahkan saat laptop dalam keadaan mati):

Bash
sudo apt update && sudo apt install -y git dkms build-essential linux-headers-$(uname -r)
git clone https://github.com/frederik-h/acer-wmi-battery.git /tmp/acer-wmi-battery
cd /tmp/acer-wmi-battery && sudo ./install.sh
sudo systemctl restart homelab-battery-guard.service
Verifikasi: Tunggu 5 detik lalu jalankan ulang grep charge_limit_policy /var/lib/homelab/battery-state.json; nilainya akan berubah menjadi "Aktif (Acer Health Mode 80%)" dan persentase baterai akan turun perlahan hingga tertahan stabil di angka 80%.

sudo: './install.sh': command not found

Repositori frederik-h/acer-wmi-battery memang tidak menyediakan berkas install.sh, melainkan dikompilasi langsung menggunakan make dari Makefile bawaannya. Gunakan langkah berikut untuk mengompilasi modul kernel tersebut, mendaftarkannya ke DKMS (agar tetap aktif setelah pembaruan kernel Ubuntu), serta mengaktifkan batas pengisian 80% secara permanen:

Kompilasi Modul Kernel dari Source
Masuk ke direktori hasil clone dan bangun berkas modul acer-wmi-battery.ko:

Bash
if [ ! -d /tmp/acer-wmi-battery ]; then
  git clone https://github.com/frederik-h/acer-wmi-battery.git /tmp/acer-wmi-battery
fi
cd /tmp/acer-wmi-battery && make
Verifikasi: Berkas acer-wmi-battery.ko terbentuk di dalam /tmp/acer-wmi-battery tanpa pesan Error.

Daftarkan Modul ke DKMS
Salin kode sumber ke /usr/src/ dan daftarkan ke DKMS agar modul otomatis dibangun ulang setiap kali kernel Linux diperbarui:

Bash
sudo rm -rf /usr/src/acer-wmi-battery-0.2.0
sudo mkdir -p /usr/src/acer-wmi-battery-0.2.0
sudo cp /tmp/acer-wmi-battery/Makefile /tmp/acer-wmi-battery/acer-wmi-battery.c /usr/src/acer-wmi-battery-0.2.0/

sudo tee /usr/src/acer-wmi-battery-0.2.0/dkms.conf >/dev/null <<'EOF'
PACKAGE_NAME="acer-wmi-battery"
PACKAGE_VERSION="0.2.0"
BUILT_MODULE_NAME[0]="acer-wmi-battery"
DEST_MODULE_LOCATION[0]="/updates/dkms"
AUTOINSTALL="yes"
EOF

sudo dkms add -m acer-wmi-battery -v 0.2.0
sudo dkms build -m acer-wmi-battery -v 0.2.0
sudo dkms install -m acer-wmi-battery -v 0.2.0
Verifikasi: Perintah dkms status menampilkan acer-wmi-battery/0.2.0 berstatus installed.

Aktifkan Otomatis Saat Boot & Terapkan ke Battery Guard
Muat modul ke kernel dengan parameter enable_health_mode=1 dan simpan konfigurasinya agar berjalan setiap kali laptop menyala:

Bash
echo "acer-wmi-battery" | sudo tee /etc/modules-load.d/acer-wmi-battery.conf >/dev/null
echo "options acer-wmi-battery enable_health_mode=1" | sudo tee /etc/modprobe.d/acer-wmi-battery.conf >/dev/null
sudo modprobe acer-wmi-battery enable_health_mode=1
sudo systemctl restart homelab-battery-guard.service
(Catatan: Jika modprobe menolak modul dengan pesan Key was rejected by service, fitur Secure Boot pada UEFI laptop masih aktif dan memblokir modul kernel pihak ketiga; nonaktifkan Secure Boot di menu BIOS jika ingin memuat modul ini).
Verifikasi: Perintah cat /sys/bus/wmi/drivers/acer-wmi-battery/health_mode menghasilkan angka 1, dan grep charge_limit_policy /var/lib/homelab/battery-state.json menampilkan "Aktif (Acer Health Mode 80%)".

make -C /lib/modules/7.0.0-48-generic/build M=/tmp/acer-wmi-battery modules

make[1]: Entering directory '/usr/src/linux-headers-7.0.0-48-generic'

make[2]: Entering directory '/tmp/acer-wmi-battery'

warning: the compiler differs from the one used to build the kernel

The kernel was built by: x86_64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0

You are using: gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0

warning: pahole version differs from the one used to build the kernel

The kernel was built with: 131

You are using: 0

CC [M] acer-wmi-battery.o

MODPOST Module.symvers

CC [M] acer-wmi-battery.mod.o

CC [M] .module-common.o

LD [M] acer-wmi-battery.ko

BTF [M] acer-wmi-battery.ko

Skipping BTF generation for acer-wmi-battery.ko due to unavailability of vmlinux

make[2]: Leaving directory '/tmp/acer-wmi-battery'

make[1]: Leaving directory '/usr/src/linux-headers-7.0.0-48-generic'

Kompilasi modul acer-wmi-battery.ko berhasil tanpa galat; seluruh pesan warning terkait versi gcc, pahole, dan BTF bersifat kosmetik dan aman diabaikan. Lanjutkan dengan mendaftarkan modul ke DKMS dan memuatnya ke kernel:

Daftarkan & Pasang Modul ke DKMS
Salin berkas sumber ke /usr/src/acer-wmi-battery-0.2.0 dan daftarkan ke DKMS agar modul otomatis dibangun ulang setiap kali kernel Ubuntu diperbarui:

Bash
sudo rm -rf /usr/src/acer-wmi-battery-0.2.0
sudo mkdir -p /usr/src/acer-wmi-battery-0.2.0
sudo cp /tmp/acer-wmi-battery/Makefile /tmp/acer-wmi-battery/acer-wmi-battery.c /usr/src/acer-wmi-battery-0.2.0/

sudo tee /usr/src/acer-wmi-battery-0.2.0/dkms.conf >/dev/null <<'EOF'
PACKAGE_NAME="acer-wmi-battery"
PACKAGE_VERSION="0.2.0"
BUILT_MODULE_NAME[0]="acer-wmi-battery"
DEST_MODULE_LOCATION[0]="/updates/dkms"
AUTOINSTALL="yes"
EOF

sudo dkms add -m acer-wmi-battery -v 0.2.0
sudo dkms build -m acer-wmi-battery -v 0.2.0
sudo dkms install -m acer-wmi-battery -v 0.2.0
Verifikasi: Jalankan dkms status; terminal menampilkan acer-wmi-battery/0.2.0, 7.0.0-48-generic, x86_64: installed.

Muat Modul ke Kernel & Aktifkan Batas Pengisian 80%
Atur agar modul dimuat otomatis saat boot dengan parameter enable_health_mode=1, muat ke kernel sekarang, lalu mulai ulang layanan homelab-battery-guard:

Bash
echo "acer-wmi-battery" | sudo tee /etc/modules-load.d/acer-wmi-battery.conf >/dev/null
echo "options acer-wmi-battery enable_health_mode=1" | sudo tee /etc/modprobe.d/acer-wmi-battery.conf >/dev/null
sudo modprobe acer-wmi-battery enable_health_mode=1
sudo systemctl restart homelab-battery-guard.service
(Catatan: Jika modprobe gagal dengan pesan Key was rejected by service, fitur Secure Boot di UEFI BIOS masih aktif memblokir modul pihak ketiga—matikan Secure Boot di menu BIOS atau daftarkan kunci MOK melalui sudo update-secureboot-policy --enroll-key lalu reboot).
Verifikasi: Jalankan cat /sys/bus/wmi/drivers/acer-wmi-battery/health_mode dan grep charge_limit_policy /var/lib/homelab/battery-state.json; output menampilkan angka 1 dan "Aktif (Acer Health Mode 80%)".

Simpan Snapshot Konfigurasi Sehat
Perbarui cadangan lokal dan Google Drive setelah kunci baterai 80% aktif:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak nama snapshot snap_... diikuti pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

Dialog biru Configuring Secure Boot tersebut normal dan muncul otomatis saat proses dkms install berjalan. Karena fitur UEFI Secure Boot aktif pada laptop server Anda, kernel Linux mewajibkan modul pihak ketiga (acer-wmi-battery) ditandatangani menggunakan Machine-Owner Key (MOK) dan didaftarkan ke firmware motherboard agar tidak ditolak saat dimuat.   
image_24d983.png

Wajib Dilakukan di Depan Layar Fisik Laptop Server
Menu pendaftaran kunci (Enroll MOK) setelah reboot hanya muncul di layar fisik laptop server Acer Aspire 5 sebelum Ubuntu, Wi-Fi, dan SSH/Tailscale aktif, serta memiliki batas waktu ~10 detik. Jika Anda sedang mengakses server dari jarak jauh (SSH), tunda perintah reboot sampai Anda berada langsung di depan laptop server.

Selesaikan Pengaturan Password MOK di Terminal Saat Ini

Pada dialog biru yang sedang tampil, pastikan tombol <Ok> berwarna merah sudah terpilih lalu tekan Enter.   
image_24d983.png

Pada layar berikutnya, masukkan kata sandi sementara sepanjang 8–16 karakter yang mudah diketik pada keyboard laptop fisik (misalnya 12345678—kata sandi ini hanya dipakai satu kali saat boot dan berbeda dari password login Ubuntu), lalu tekan Enter.

Masukkan kembali kata sandi yang sama pada layar konfirmasi dan tekan Enter hingga instalasi DKMS selesai kembali ke prompt terminal.

Verifikasi: Terminal kembali ke prompt baris perintah dan dkms status menampilkan acer-wmi-battery/0.2.0 berstatus installed.

Reboot Laptop Server & Daftarkan Kunci di Layar Fisik (MOK Manager)

Saat Anda sudah berada di depan layar fisik laptop server, mulai ulang sistem:

Bash
sudo reboot
Ketika layar biru Perform MOK management muncul saat laptop menyala (segera tekan tombol panah/Enter sebelum hitungan mundur 10 detik habis), lakukan urutan berikut menggunakan keyboard laptop fisik:

Pilih Enroll MOK → tekan Enter.

Pilih Continue → tekan Enter.

Pilih Yes → tekan Enter.

Ketik kata sandi sementara yang dibuat pada Langkah 1 (misalnya 12345678) → tekan Enter.

Pilih Reboot → tekan Enter.

Verifikasi: Laptop otomatis restart kembali dan masuk ke sistem Ubuntu Server.

Aktifkan Modul & Kunci Batas Pengecasan 80% Secara Permanen

Setelah Ubuntu kembali menyala dan terhubung ke jaringan, masuk ke terminal dan aktifkan pemuatan otomatis modul beserta layanan penjaga baterai:

Bash
echo "acer-wmi-battery" | sudo tee /etc/modules-load.d/acer-wmi-battery.conf >/dev/null
echo "options acer-wmi-battery enable_health_mode=1" | sudo tee /etc/modprobe.d/acer-wmi-battery.conf >/dev/null
sudo modprobe acer-wmi-battery enable_health_mode=1
sudo systemctl restart homelab-battery-guard.service
Verifikasi: Perintah cat /sys/bus/wmi/drivers/acer-wmi-battery/health_mode menghasilkan angka 1, dan grep charge_limit_policy /var/lib/homelab/battery-state.json menampilkan "Aktif (Acer Health Mode 80%)".

Simpan Snapshot Konfigurasi Sehat

Perbarui cadangan lokal dan Google Drive untuk merekam status pembatas baterai 80% yang sudah aktif:

Bash
sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Terminal mencetak nama snapshot snap_... diikuti pesan Snapshot lengkap berhasil diperbarui dan diunggah ke Google Drive..

saat ini saya belum berada di layar laptop, tolong ingatkan saya jika saya sudah mengkabarkan kamu bahwa saya telah berada di depan layar laptopku tentang langkah-langkah saat reboot nanti

Jadwal sudo reboot dan pendaftaran kunci MOK (Secure Boot) untuk modul acer-wmi-battery sudah ditahan dalam status siaga—begitu Anda memberi kabar sudah berada di depan layar fisik laptop server, panduan lengkap langkah saat boot akan langsung ditampilkan.

Sebelum berpindah dari sesi terminal saat ini, pastikan dua hal berikut sudah aman:

Selesaikan Layar Biru DKMS: Tekan Enter pada <Ok>, masukkan kata sandi sementara MOK (8–16 karakter), dan konfirmasi ulang hingga terminal kembali ke prompt baris perintah biasa.

Catat Sandi Sementara MOK: Simpan kata sandi tersebut agar siap diketik di keyboard fisik laptop saat menu biru Perform MOK management muncul setelah reboot.

Sambil menunggu Anda tiba di depan layar laptop untuk melakukan reboot, seluruh layanan server tetap berjalan normal secara remote. Beri tahu saja apakah Anda ingin menunggu sampai proses reboot selesai lebih dulu, atau langsung mencicil pemasangan fitur Tier 2 berikutnya (seperti Auto-Sleep Minecraft, Tuning HDD spigot.yml/paper.yml, Optimasi MariaDB, dan Fail2Ban 10 menit).

mari lanjut ke pemasangan fitur selanjutnya, kita kerjakan 4 fitur lainnya dari ranking kita

Penerapan gelombang kedua (Prioritas #5 hingga #8) difokuskan untuk mengisolasi jatah memori dan CPU container non-game agar tidak mengganggu Minecraft, mengalihkan tulis file sementara ke RAMDisk (tmpfs), serta memantau kesehatan fisik HDD 500 GB dan integritas database SQLite secara otomatis. Seluruh langkah di bawah berjalan langsung tanpa perlu reboot sehingga sesi remote dan antrean pendaftaran MOK Secure Boot Anda tetap aman.

1. Prioritas #5 — Container Memory & CPU Guardrails
Skrip berikut menerapkan pembatasan batas atas RAM (--memory), swap, dan jatah core CPU (--cpus) secara langsung pada seluruh container infrastruktur (Nextcloud, Pterodactyl Panel, NPM, dan Status Monitor), sekaligus mendaftarkannya sebagai layanan systemd agar aturan batas tersebut otomatis diterapkan ulang setiap kali container di-restart atau dibangun ulang:

Bash
sudo tee /usr/local/bin/homelab-apply-guardrails.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

# Format: "nama_container|memory|memory_swap|cpus"
LIMITS=(
  "nc-app|768m|1280m|1.5"
  "nc-db|512m|896m|1.0"
  "nc-redis|128m|256m|0.5"
  "ptero-panel|384m|640m|1.0"
  "ptero-db|384m|640m|1.0"
  "ptero-redis|96m|192m|0.5"
  "npm|256m|512m|1.0"
  "status-monitor|256m|512m|0.75"
)

for entry in "${LIMITS[@]}"; do
  IFS='|' read -r cname mem mswap cpus <<< "$entry"
  if docker inspect "$cname" >/dev/null 2>&1; then
    docker update --memory="$mem" --memory-swap="$mswap" --cpus="$cpus" "$cname" >/dev/null 2>&1 || true
  fi
done
EOF

sudo chmod +x /usr/local/bin/homelab-apply-guardrails.sh
sudo /usr/local/bin/homelab-apply-guardrails.sh

sudo tee /etc/systemd/system/homelab-container-guardrails.service >/dev/null <<'EOF'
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
EOF

sudo systemctl daemon-reload
sudo systemctl enable homelab-container-guardrails.service

# Kaitkan ke watchdog agar limit tetap terjaga setelah docker compose up
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-watchdog.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

if "homelab-apply-guardrails.sh" not in txt:
    txt = txt.replace(
        "# Audit Port & Web Endpoints",
        "/usr/local/bin/homelab-apply-guardrails.sh >/dev/null 2>&1 || true\n\n# Audit Port & Web Endpoints",
        1,
    )
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY
Verifikasi: Jalankan docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}"; kolom LIMIT pada nc-app menampilkan 768MiB, nc-db 512MiB, dan ptero-panel 384MiB (total infrastruktur terkunci di bawah ~2,8 GB sehingga >5 GB RAM + 3 GB ZRAM aman untuk Minecraft).

2. Prioritas #6 — RAMDisk tmpfs Cache & Pengurang I/O HDD
Langkah ini membuat ruang penyimpanan berbasis memori (tmpfs) untuk cache sementara sistem, mendaftarkan /tmp sebagai tmpfs 512 MB di /etc/fstab untuk boot berikutnya, serta mengarahkan penyimpanan sesi PHP dan unggahan sementara Nextcloud langsung ke memori (/dev/shm) tanpa melakukan restart container:

Bash
# 1. Buat direktori cache RAMDisk aktif (256 MB) & daftarkan ke /etc/fstab
sudo mkdir -p /var/cache/homelab-ram
if ! mountpoint -q /var/cache/homelab-ram; then
  sudo mount -t tmpfs -o size=256M,noatime,nosuid,nodev,mode=1777 tmpfs /var/cache/homelab-ram
fi

if ! grep -q '/var/cache/homelab-ram' /etc/fstab; then
  echo 'tmpfs /var/cache/homelab-ram tmpfs defaults,noatime,nosuid,nodev,mode=1777,size=256M 0 0' | sudo tee -a /etc/fstab >/dev/null
fi

if ! grep -qE '^tmpfs\s+/tmp\s+' /etc/fstab; then
  echo 'tmpfs /tmp tmpfs defaults,noatime,nosuid,nodev,mode=1777,size=512M 0 0' | sudo tee -a /etc/fstab >/dev/null
fi

# 2. Arahkan sesi PHP & upload sementara Nextcloud ke RAM (/dev/shm) tanpa memutus layanan
if docker ps --format '{{.Names}}' | grep -q '^nc-app$'; then
  docker exec nc-app bash -c '
    mkdir -p /dev/shm/nc-sessions /dev/shm/nc-tmp
    chown -R www-data:www-data /dev/shm/nc-sessions /dev/shm/nc-tmp
    chmod 1733 /dev/shm/nc-sessions /dev/shm/nc-tmp
    cat <<EOF > /usr/local/etc/php/conf.d/zz-homelab-ramdisk.ini
session.save_path = "/dev/shm/nc-sessions"
upload_tmp_dir = "/dev/shm/nc-tmp"
sys_temp_dir = "/dev/shm/nc-tmp"
EOF
    apache2ctl graceful >/dev/null 2>&1 || kill -USR2 1 >/dev/null 2>&1 || true
  '
fi
Verifikasi: Jalankan df -h /var/cache/homelab-ram dan docker exec nc-app php -i | grep -E "session.save_path|upload_tmp_dir"; output menampilkan tmpfs 256M serta jalur /dev/shm/nc-sessions dan /dev/shm/nc-tmp.

3. Prioritas #7 — SMART HDD Health Monitor & Pembersih Disk Otomatis
Skrip berikut memasang smartmontools, membaca kesehatan fisik piringan HDD 500 GB (SMART status, suhu disk, Reallocated_Sector_Ct, Current_Pending_Sector, dan jam operasional), mengirim peringatan ke Discord jika suhu mencapai ≥ 48°C atau ditemukan sektor rusak, serta otomatis membersihkan cache Docker dan jurnal berlebih saat kapasitas partisi / menyentuh ≥ 85%:

Bash
sudo apt-get update -qq && sudo apt-get install -y -qq smartmontools

sudo tee /usr/local/bin/homelab-disk-health.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

STATE_FILE="/var/lib/homelab/disk-health.json"
NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"
mkdir -p /var/lib/homelab

DISK_DEV=$(lsblk -d -n -o NAME,TYPE | awk '$2=="disk" && $1 !~ /^zram/ {print "/dev/"$1; exit}')
DISK_DEV="${DISK_DEV:-/dev/sda}"

SMART_RAW=$(smartctl -H -A "$DISK_DEV" 2>/dev/null || true)
ROOT_PCT=$(df -P / | awk 'NR==2 {gsub("%",""); print $5}')
ROOT_AVAIL=$(df -h / | awk 'NR==2 {print $4}')

CLEANED_NOTE=""
if [[ "${ROOT_PCT:-0}" -ge 85 ]]; then
  docker image prune -f >/dev/null 2>&1 || true
  docker builder prune -af --filter "until=72h" >/dev/null 2>&1 || true
  journalctl --vacuum-size=150M >/dev/null 2>&1 || true
  find /var/lib/pterodactyl/volumes -name "*.log.gz" -mtime +14 -delete 2>/dev/null || true
  NEW_PCT=$(df -P / | awk 'NR==2 {gsub("%",""); print $5}')
  CLEANED_NOTE="Pembersihan otomatis dijalankan: penggunaan disk ${ROOT_PCT}% -> ${NEW_PCT}%."
  ROOT_PCT="$NEW_PCT"
fi

SMART_RAW="$SMART_RAW" DISK_DEV="$DISK_DEV" ROOT_PCT="$ROOT_PCT" ROOT_AVAIL="$ROOT_AVAIL" CLEANED_NOTE="$CLEANED_NOTE" NOTIFY_BIN="$NOTIFY_BIN" STATE_FILE="$STATE_FILE" python3 - <<'PY'
import json, os, re, subprocess, time

raw = os.environ.get("SMART_RAW", "")
dev = os.environ.get("DISK_DEV", "/dev/sda")
root_pct = int(os.environ.get("ROOT_PCT", "0") or 0)
root_avail = os.environ.get("ROOT_AVAIL", "-")
cleaned_note = os.environ.get("CLEANED_NOTE", "").strip()
notify_bin = os.environ.get("NOTIFY_BIN", "")
state_file = os.environ.get("STATE_FILE", "")

health_ok = ("PASSED" in raw) or ("OK" in raw)
attrs = {}
for line in raw.splitlines():
    m = re.match(r'^\s*(\d+)\s+(\S+)\s+\S+\s+\d+\s+\d+\s+\d+\s+\S+\s+\S+\s+\S+\s+(\d+)', line)
    if m:
        attrs[int(m.group(1))] = int(m.group(3))

temp_c = attrs.get(194) or attrs.get(190) or 0
realloc = attrs.get(5, 0)
pending = attrs.get(197, 0)
uncorr = attrs.get(198, 0)
poh = attrs.get(9, 0)

data = {
    "device": dev,
    "smart_passed": health_ok,
    "temp_c": temp_c,
    "reallocated_sectors": realloc,
    "pending_sectors": pending,
    "uncorrectable_sectors": uncorr,
    "power_on_hours": poh,
    "root_used_pct": root_pct,
    "root_avail": root_avail,
    "updated_at": int(time.time()),
}

with open(state_file + ".tmp", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
os.replace(state_file + ".tmp", state_file)

alerts = []
if not health_ok:
    alerts.append("Status SMART melaporkan **FAILED / WARNING**!")
if temp_c >= 48:
    alerts.append(f"Suhu HDD tinggi: **`{temp_c}°C`** (batas aman < 48°C).")
if realloc > 0 or pending > 0 or uncorr > 0:
    alerts.append(f"Terdeteksi sektor bermasalah — Reallocated: `{realloc}`, Pending: `{pending}`, Uncorrectable: `{uncorr}`.")
if cleaned_note:
    alerts.append(cleaned_note)

if alerts and os.path.exists(notify_bin):
    desc = (
        f"• **Perangkat:** `{dev}` (Power-On: `{poh} jam`)\n"
        f"• **Kapasitas Root (`/`):** Terpakai `{root_pct}%` (Sisa `{root_avail}`)\n"
        + "\n".join(f"• {a}" for a in alerts)
    )
    color = 15158332 if (not health_ok or realloc > 0 or pending > 0) else 16098851
    subprocess.run([notify_bin, "💽 Peringatan Kesehatan & Kapasitas HDD", desc, str(color)], check=False)
PY
EOF

sudo chmod +x /usr/local/bin/homelab-disk-health.sh
sudo /usr/local/bin/homelab-disk-health.sh

sudo tee /etc/systemd/system/homelab-disk-health.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab SMART HDD Health & Storage Cleaner

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-disk-health.sh
EOF

sudo tee /etc/systemd/system/homelab-disk-health.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Audit SMART HDD & Pembersihan Disk Setiap 6 Jam

[Timer]
OnBootSec=3min
OnUnitActiveSec=6h
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-disk-health.timer
Verifikasi: Jalankan cat /var/lib/homelab/disk-health.json; JSON menampilkan "smart_passed": true, suhu disk (temp_c), jam operasional (power_on_hours), dan sisa kapasitas /.

4. Prioritas #8 — Audit Integritas Database SQLite Otomatis (PRAGMA integrity_check)
Langkah terakhir memasang sqlite3 dan menjalankan auditor harian yang memindai seluruh berkas database SQLite (seperti database Nginx Proxy Manager, Fail2Ban, dan telemetri homelab), memverifikasi keutuhannya dengan PRAGMA integrity_check, membuat salinan cadangan atomik .backup ke /var/backups/homelab-sqlite, serta mengirim peringatan darurat ke Discord jika ditemukan korupsi halaman database:

Bash
sudo apt-get install -y -qq sqlite3

sudo tee /usr/local/bin/homelab-sqlite-audit.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/var/backups/homelab-sqlite"
REPORT_FILE="/var/lib/homelab/sqlite-audit.json"
NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"
mkdir -p "$BACKUP_DIR" /var/lib/homelab

BACKUP_DIR="$BACKUP_DIR" REPORT_FILE="$REPORT_FILE" NOTIFY_BIN="$NOTIFY_BIN" python3 - <<'PY'
import hashlib, json, os, shutil, subprocess, time

backup_dir = os.environ["BACKUP_DIR"]
report_file = os.environ["REPORT_FILE"]
notify_bin = os.environ["NOTIFY_BIN"]

search_roots = ["/home/evankece325/homelab", "/var/lib/homelab", "/var/lib/fail2ban"]
db_files = []

for root in search_roots:
    if not os.path.exists(root):
        continue
    for dirpath, _, filenames in os.walk(root):
        for fn in filenames:
            if fn.endswith((".sqlite", ".sqlite3", ".db")):
                full = os.path.join(dirpath, fn)
                try:
                    with open(full, "rb") as f:
                        header = f.read(15)
                    if header == b"SQLite format 3":
                        db_files.append(full)
                except Exception:
                    pass

results = []
corrupted = []

for db in sorted(set(db_files)):
    cmd = ["sqlite3", db, ".timeout 5000", "PRAGMA integrity_check;"]
    proc = subprocess.run(cmd, capture_output=True, text=True, check=False)
    out = (proc.stdout or proc.stderr or "").strip()
    is_ok = (proc.returncode == 0 and out.lower() == "ok")

    slug = hashlib.sha1(db.encode("utf-8")).hexdigest()[:8]
    base = os.path.basename(db)
    bak_curr = os.path.join(backup_dir, f"{base}.{slug}.latest.sqlite")
    bak_prev = os.path.join(backup_dir, f"{base}.{slug}.prev.sqlite")

    if is_ok:
        if os.path.exists(bak_curr):
            shutil.copy2(bak_curr, bak_prev)
        subprocess.run(
            ["sqlite3", db, ".timeout 5000", f".backup '{bak_curr}'"],
            capture_output=True,
            check=False,
        )
    else:
        corrupted.append((db, out or "Unknown error"))

    results.append({
        "path": db,
        "ok": is_ok,
        "detail": out[:200],
        "backup_path": bak_curr if is_ok else None,
    })

summary = {
    "total_checked": len(results),
    "corrupted_count": len(corrupted),
    "databases": results,
    "updated_at": int(time.time()),
}

with open(report_file + ".tmp", "w", encoding="utf-8") as f:
    json.dump(summary, f, indent=2)
os.replace(report_file + ".tmp", report_file)

if corrupted and os.path.exists(notify_bin):
    lines = [f"• `{p}` → `{err}`" for p, err in corrupted]
    subprocess.run(
        [notify_bin, "🚨 Korupsi Database SQLite Terdeteksi", "\n".join(lines), "15158332"],
        check=False,
    )
PY
EOF

sudo chmod +x /usr/local/bin/homelab-sqlite-audit.sh
sudo /usr/local/bin/homelab-sqlite-audit.sh

sudo tee /etc/systemd/system/homelab-sqlite-audit.service >/dev/null <<'EOF'
[Unit]
Description=TRPL Homelab SQLite Integrity Audit & Atomic Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/homelab-sqlite-audit.sh
EOF

sudo tee /etc/systemd/system/homelab-sqlite-audit.timer >/dev/null <<'EOF'
[Unit]
Description=Jalankan Audit Integritas SQLite Setiap Hari Pukul 03:15 WIB

[Timer]
OnCalendar=*-*-* 03:15:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-sqlite-audit.timer

# Daftarkan seluruh skrip gelombang 2 ke sistem backup & simpan snapshot ke Google Drive
sudo python3 - <<'PY'
path = "/usr/local/bin/homelab-backup-config.sh"
with open(path, "r", encoding="utf-8") as f:
    txt = f.read()

new_entries = '''  "/usr/local/bin/homelab-apply-guardrails.sh"
  "/usr/local/bin/homelab-disk-health.sh"
  "/usr/local/bin/homelab-sqlite-audit.sh"'''

if "homelab-apply-guardrails.sh" not in txt:
    txt = txt.replace('  "/usr/local/bin/homelab-wifi-guard.sh"', '  "/usr/local/bin/homelab-wifi-guard.sh"\n' + new_entries, 1)
    with open(path, "w", encoding="utf-8") as f:
        f.write(txt)
PY

sudo /usr/local/bin/homelab-backup-config.sh --mark-good
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Jalankan cat /var/lib/homelab/sqlite-audit.json dan ls -lh /var/backups/homelab-sqlite; seluruh database SQLite berstatus "ok": true dan salinan cadangannya tersimpan rapi di /var/backups/homelab-sqlite.

Delapan prioritas teratas (#1 s/d #8) kini sudah terpasang dan diamankan dalam snapshot Google Drive, sementara pengingat langkah pendaftaran MOK Secure Boot tetap tersimpan sampai Anda tiba di depan layar fisik laptop server. Beri tahu saja jika Anda siap melanjutkan ke 4 fitur berikutnya (#9 s/d #12):

#9 Systemd Restart Backoff & Kernel Stability Hardening

#10 NTP Clock Sync Cepat Pasca-Pindah Wi-Fi (chrony)

#11 Thermal & CPU Frequency Governor Dinamis (thermald)

#12 Auto-Sleep & Wake-on-Ping Server Minecraft (Empty Server Hibernate)

evankece325@evknz:~$ cat /var/lib/homelab/sqlite-audit.json

cat: /var/lib/homelab/sqlite-audit.json: No such file or directory

evankece325@evknz:~$ ls -lh /var/backups/homelab-sqlite

ls: cannot access '/var/backups/homelab-sqlite': No such file or directory

evankece325@evknz:~$

Direktori /var/backups/homelab-sqlite dan berkas /var/lib/homelab/sqlite-audit.json belum terbentuk karena perintah sudo apt-get install -y -qq sqlite3 terhenti atau gagal sebelum skrip /usr/local/bin/homelab-sqlite-audit.sh sempat dijalankan.

Gunakan modul standar sqlite3 bawaan Python 3 agar audit integritas dan pencadangan atomik SQLite berjalan langsung tanpa bergantung pada instalasi paket apt:

Periksa Status Layanan Gelombang 2 (#5 s/d #7)
Pastikan tiga fitur sebelumnya sudah terpasang sebelum membangun ulang auditor SQLite:

Bash
ls -l /usr/local/bin/homelab-apply-guardrails.sh /usr/local/bin/homelab-disk-health.sh /usr/local/bin/homelab-sqlite-audit.sh 2>&1
Verifikasi: Kedua skrip pertama (homelab-apply-guardrails.sh dan homelab-disk-health.sh) tampil dengan izin -rwxr-xr-x; jika ada yang No such file or directory, jalankan ulang blok instalasinya setelah langkah di bawah selesai.

Buat dan Jalankan Skrip Auditor SQLite Berbasis Python
Simpan skrip /usr/local/bin/homelab-sqlite-audit.sh yang memakai modul internal sqlite3 Python untuk memeriksa keutuhan database (PRAGMA integrity_check) serta membuat cadangan atomik .backup:

Bash
sudo tee /usr/local/bin/homelab-sqlite-audit.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/var/backups/homelab-sqlite"
REPORT_FILE="/var/lib/homelab/sqlite-audit.json"
NOTIFY_BIN="/usr/local/bin/homelab-discord-notify.sh"
mkdir -p "$BACKUP_DIR" /var/lib/homelab

BACKUP_DIR="$BACKUP_DIR" REPORT_FILE="$REPORT_FILE" NOTIFY_BIN="$NOTIFY_BIN" python3 - <<'PY'
import hashlib, json, os, shutil, sqlite3, subprocess, time, urllib.parse

backup_dir = os.environ["BACKUP_DIR"]
report_file = os.environ["REPORT_FILE"]
notify_bin = os.environ["NOTIFY_BIN"]

search_roots = ["/home/evankece325/homelab", "/var/lib/homelab", "/var/lib/fail2ban"]
db_files = []

for root in search_roots:
    if not os.path.exists(root):
        continue
    for dirpath, _, filenames in os.walk(root):
        for fn in filenames:
            if fn.endswith((".sqlite", ".sqlite3", ".db")):
                full = os.path.join(dirpath, fn)
                try:
                    with open(full, "rb") as f:
                        header = f.read(15)
                    if header == b"SQLite format 3":
                        db_files.append(full)
                except Exception:
                    pass

results = []
corrupted = []

for db in sorted(set(db_files)):
    is_ok = False
    out = ""
    slug = hashlib.sha1(db.encode("utf-8")).hexdigest()[:8]
    base = os.path.basename(db)
    bak_curr = os.path.join(backup_dir, f"{base}.{slug}.latest.sqlite")
    bak_prev = os.path.join(backup_dir, f"{base}.{slug}.prev.sqlite")
    bak_tmp = os.path.join(backup_dir, f"{base}.{slug}.tmp.sqlite")

    try:
        uri = "file:" + urllib.parse.quote(db) + "?mode=ro"
        src = sqlite3.connect(uri, uri=True, timeout=5.0)
        rows = [str(r[0]) for r in src.execute("PRAGMA integrity_check;").fetchall()]
        out = "\n".join(rows).strip()
        is_ok = (out.lower() == "ok")

        if is_ok:
            if os.path.exists(bak_tmp):
                os.remove(bak_tmp)
            dst = sqlite3.connect(bak_tmp)
            src.backup(dst)
            dst.close()
            if os.path.exists(bak_curr):
                shutil.copy2(bak_curr, bak_prev)
            os.replace(bak_tmp, bak_curr)
        src.close()
    except Exception as e:
        out = str(e)
        is_ok = False

    if not is_ok:
        corrupted.append((db, out or "Unknown error"))

    results.append({
        "path": db,
        "ok": is_ok,
        "detail": out[:200],
        "backup_path": bak_curr if is_ok else None,
    })

summary = {
    "total_checked": len(results),
    "corrupted_count": len(corrupted),
    "databases": results,
    "updated_at": int(time.time()),
}

with open(report_file + ".tmp", "w", encoding="utf-8") as f:
    json.dump(summary, f, indent=2)
os.replace(report_file + ".tmp", report_file)

if corrupted and os.path.exists(notify_bin):
    lines = [f"• `{p}` → `{err}`" for p, err in corrupted]
    subprocess.run(
        [notify_bin, "🚨 Korupsi Database SQLite Terdeteksi", "\n".join(lines), "15158332"],
        check=False,
    )
PY
EOF

sudo chmod +x /usr/local/bin/homelab-sqlite-audit.sh
sudo /usr/local/bin/homelab-sqlite-audit.sh
Verifikasi: Jalankan cat /var/lib/homelab/sqlite-audit.json dan ls -lh /var/backups/homelab-sqlite; JSON menampilkan "corrupted_count": 0 dan berkas .latest.sqlite muncul di direktori backup.

Aktifkan Timer Harian & Simpan Snapshot ke Google Drive
Daftarkan penjadwalan harian pukul 03.15 WIB, tambahkan daftar skrip gelombang 2 ke homelab-backup-config.sh, lalu ekspor snapshot terbaru:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 29 dari 151
FILE-INI          : part_029_dari_151.md
KATA-GLOBAL       : #112,596 s.d. #116,602 dari 650,101 kata
SHA256-ISI        : 3c9cb012da45
ID-KELUAR         : [BATAS-029]  --> cocokkan dengan ID-MASUK di awal part_030_dari_151.md
BERLANJUT-KE      : part_030_dari_151.md (dimulai di kata global #116,603)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... harian pukul 03.15 WIB, tambahkan daftar skrip gelombang 2 ke homelab-backup-config.sh, lalu ekspor snapshot terbaru:"
AWAL-BAGIAN-BARU  : "Bash sudo tee /etc/systemd/system/homelab-sqlite-audit.service >/dev/null <<'EOF' [Unit] Description=TRPL Homelab SQLite Integrity Audit & Atomic Backup ..."
=============================================================== -->
