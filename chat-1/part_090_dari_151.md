<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 90 dari 151
FILE-INI          : part_090_dari_151.md
KATA-GLOBAL       : #367,810 s.d. #372,356 dari 650,101 kata (4,547 kata)
SHA256-ISI        : 538425deddf8
ID-MASUK          : [BATAS-089]  <-- cocokkan dengan ID-KELUAR di akhir part_089_dari_151.md
TERSAMBUNG-DARI   : part_089_dari_151.md (berakhir di kata global #367,809)
AKHIR-BAGIAN-LALU : "... -u wings -n 40 --no-pager echo "=== DROP-IN WINGS ===" sudo head -n 50 /etc/systemd/system/wings.service.d/*.conf"
AWAL-BAGIAN-INI   : "Perhatikan juga restart-backoff.conf dan oom-guard.conf di atas—inilah yang mungkin membuat wings berhenti mencoba restart setelah ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Perhatikan juga restart-backoff.conf dan oom-guard.conf di atas—inilah yang mungkin membuat wings berhenti mencoba restart setelah gagal pada 12:22:12 WIB (sehingga node terus tampak merah sampai dinyalakan manual).
Verifikasi: Keluaran menampilkan baris FATAL atau pesan error yang menghentikan PID 497393, beserta isi pengaturan di kedua file .conf.

Coba reset status gagal dan jalankan ulang Wings.
Restart wings tidak mematikan container Minecraft (Velocity/Paper) yang sedang berjalan; Wings hanya menyambung kembali ke container yang aktif.

Bash
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 2
sudo systemctl status wings --no-pager
sudo ss -tlnp | grep -E '8443|2022|wings'
Verifikasi: Jika masalahnya hanya karena timing boot saat Panel di 127.0.0.1:8080 belum siap waktu 12:22:12 WIB (PID Panel 496354 memang baru mulai sesaat sebelum Wings 497393), status Wings berubah menjadi active (running) dan ss menampilkan wings mendengar di 8443 (serta port SFTP 2022).

Jika masih langsung failed setelah restart, cocokkan pesan error di journalctl -u wings dengan tabel ini:

Pesan Error di Log Wings	Penyebab	Perbaikan
yaml: ... / gagal membaca /etc/pterodactyl/config.yml	Indentasi atau format YAML rusak (sering karena edit manual atau skrip sync-ptero-node.sh / homelab-sync-ip.sh)	Perbaiki baris yang disebut di error, lalu sudo systemctl restart wings
connection refused / timeout ke [http://127.0.0.1:8080](http://127.0.0.1:8080)	Panel belum siap atau gagal dihubungi lewat port 8080	Pastikan curl -i --max-time 3 [http://127.0.0.1:8080](http://127.0.0.1:8080) merespons normal sebelum me-restart Wings
401 / 403 / unauthorized / token	Token node di /etc/pterodactyl/config.yml tidak sinkron dengan Panel	Buka panel.evdev.my.id/admin/nodes → Main Node → Configuration → salin ulang config.yml (atau paste token), lalu pastikan port: 8443, ssl.enabled: false, dan allowed_origins tetap ada
address already in use di 8443 atau 2022	Port masih dipakai proses lain	Cek pemilik port lewat sudo ss -tlnp | grep -E '8443|2022' dan hentikan proses yang bentrok atau ubah portnya
Gagal karena batas memori/cgroup/restart	Pengaturan di oom-guard.conf atau restart-backoff.conf terlalu ketat	Sesuaikan nilainya, jalankan sudo systemctl daemon-reload, lalu sudo systemctl restart wings
Verifikasi: Setelah perbaikan diterapkan dan Wings di-restart, sudo systemctl status wings --no-pager bertahan di active (running) lebih dari beberapa detik tanpa error baru.

Uji ulang jalur Tunnel dan buka kembali halaman Nodes di browser.

Bash
curl -i --max-time 5 -X OPTIONS https://node.evdev.my.id/api/system \
  -H "Origin: https://panel.evdev.my.id" \
  -H "Access-Control-Request-Method: GET"
Lalu muat ulang [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) dengan Ctrl+Shift+R.
Verifikasi: Balasan curl berubah dari 502 menjadi HTTP 200/204 dengan header Access-Control-Allow-Origin: [https://panel.evdev.my.id](https://panel.evdev.my.id), dan ikon hati Main Node berubah menjadi hijau (termasuk akses ke Console Velocity/Paper kembali normal).

Jika setelah menjalankan langkah 2 Wings tetap gagal menyala, tempelkan hasil penuh dari langkah 1 (sudo journalctl -u wings -n 40 --no-pager dan isi file .conf di wings.service.d/) ke sini agar penyebabnya bisa langsung ditunjuk dan diperbaiki—sekalian pastikan juga biar masalah node merah ini tidak terus terulang.

evankece325@evknz:~$ sudo journalctl -u wings -n 40 --no-pager

echo "=== DROP-IN WINGS ==="

sudo head -n 50 /etc/systemd/system/wings.service.d/*.conf

[sudo: authenticate] Password:

Des 18 12:21:28 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:28 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:36 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 18 12:21:36 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:36 evknz wings[496951]: 2026/12/18 12:21:36 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:36 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:36 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:44 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 18 12:21:44 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:44 evknz wings[497014]: 2026/12/18 12:21:44 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:44 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:44 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:52 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 3.

Des 18 12:21:52 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:52 evknz wings[497045]: 2026/12/18 12:21:52 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:52 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:52 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:55 evknz systemd[1]: Stopped wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:55 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:55 evknz wings[497349]: 2026/12/18 12:21:55 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:55 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:55 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:22:04 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 18 12:22:04 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:22:04 evknz wings[497393]: 2026/12/18 12:22:04 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:22:04 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:22:04 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:22:12 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 18 12:22:12 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:22:12 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:22:12 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 18 12:23:09 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:23:09 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:23:09 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 18 12:23:14 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:23:14 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:23:14 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 18 12:24:11 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:24:11 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:24:11 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

=== DROP-IN WINGS ===

==> /etc/systemd/system/wings.service.d/oom-guard.conf <==

[Service]

OOMScoreAdjust=-700



==> /etc/systemd/system/wings.service.d/restart-backoff.conf <==

[Unit]

StartLimitIntervalSec=300

StartLimitBurst=6



[Service]

Restart=always

RestartSec=8s

TimeoutStopSec=30s

evankece325@evknz:~$

Penyebab pasti Main Node hampir selalu merah sudah ketemu di log wings:

Plaintext
cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'
File /etc/pterodactyl/config.yml mengalami error sintaks YAML tepat di sekitar baris 116–118 (bagian allowed_origins:). Karena gagal membaca konfigurasi setiap kali dinyalakan (status=1/FAILURE), aturan StartLimitBurst=6 dan StartLimitIntervalSec=300 di restart-backoff.conf menghentikan percobaan restart otomatis pada upaya ke-6 pukul 12:22:12 (Start request repeated too quickly), sehingga Wings dibiarkan mati permanen sementara container Minecraft tetap jalan.

Munculnya siklus Stopped → Started pada 12:21:55 di sela retry juga mengarah kuat ke skrip otomatis (seperti sync-ptero-node.sh atau homelab-sync-ip.sh) yang mengedit blok allowed_origins: saat IP Wi-Fi berubah—lalu meninggalkan format atau karakter rusak (seperti tab, \r, indentasi tidak rata, atau baris tepat di atas allowed_origins: yang tidak rapi).

Jalankan lima langkah berikut di terminal evknz (evankece325@evknz:~$):

Backup config.yml dan lihat isi asli baris 105–130 beserta karakter tersembunyi
nl -ba menyamakan nomor baris persis dengan pesan error YAML (line 118), sementara cat -A memperlihatkan tab (^I), carriage return (^M), dan spasi di ujung baris ($).

Bash
sudo cp -p /etc/pterodactyl/config.yml /etc/pterodactyl/config.yml.bak
sudo nl -ba /etc/pterodactyl/config.yml | sed -n '105,130p' | grep -viE 'token|password|secret' | cat -A
Verifikasi: Baris 105 sampai 130 tampil lengkap beserta nomor baris dan penanda karakter tersembunyi di sekitar allowed_origins: (116–120).

Rapikan format blok allowed_origins: (indentasi 2 spasi, tanda kutip tunggal, dan bersihkan \r)
Script ini hanya membersihkan \r dan menormalkan bagian allowed_origins: tanpa menyentuh token maupun pengaturan lain.

Bash
sudo python3 - <<'EOF'
import re
path = "/etc/pterodactyl/config.yml"
with open(path, "r", encoding="utf-8") as f:
    text = f.read().replace("\r\n", "\n").replace("\r", "\n")

lines = text.splitlines(keepends=True)
out = []
i = 0
while i < len(lines):
    if re.match(r'^allowed_origins:\s*(#.*)?$', lines[i]):
        out.append("allowed_origins:\n")
        i += 1
        while i < len(lines) and re.match(r'^\s*-\s+', lines[i]):
            val = re.sub(r'^\s*-\s+', '', lines[i]).strip().strip("'\"").replace("\xa0", "")
            if val:
                out.append(f"  - '{val}'\n")
            i += 1
        continue
    out.append(lines[i])
    i += 1

with open(path, "w", encoding="utf-8") as f:
    f.writelines(out)
EOF
sudo nl -ba /etc/pterodactyl/config.yml | sed -n '110,126p' | grep -viE 'token|password|secret'
Verifikasi: Baris allowed_origins: kini rapi memakai indentasi 2 spasi dan tanda kutip tunggal (  - '[https://panel.evdev.my.id](https://panel.evdev.my.id)', dst.) tanpa karakter aneh.

Reset status gagal dan nyalakan ulang Wings
Langkah ini tidak mematikan container Minecraft (Velocity/Paper) yang sedang berjalan; Wings hanya menyambung ulang ke container aktif.

Bash
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 2
sudo systemctl status wings --no-pager
sudo ss -tlnp | grep -E '8443|2022|wings'
Verifikasi: wings.service berstatus active (running) (tidak lagi failed), dan ss menampilkan proses wings mendengarkan di port 8443 serta 2022. (Jika ternyata masih muncul error yaml: line ..., berarti baris yang rusak berada di baris 105–116 atau selain allowed_origins:—lihat hasil langkah 1.)

Uji node.evdev.my.id lewat Tunnel dan cek kembali di browser

Bash
curl -i --max-time 5 -X OPTIONS https://node.evdev.my.id/api/system \
  -H "Origin: https://panel.evdev.my.id" \
  -H "Access-Control-Request-Method: GET"
Setelah itu, buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) dan tekan Ctrl+Shift+R.
Verifikasi: curl membalas HTTP 200 atau 204 (bukan 502) disertai header Access-Control-Allow-Origin: [https://panel.evdev.my.id](https://panel.evdev.my.id), dan ikon hati Main Node berubah menjadi hijau.

Cari skrip yang merusak config.yml supaya tidak terulang lagi
Cek apakah sync-ptero-node.sh atau homelab-sync-ip.sh menyentuh /etc/pterodactyl/config.yml atau me-restart wings:

Bash
sudo find / -maxdepth 4 \( -name "homelab-sync-ip.sh" -o -name "sync-ptero-node.sh" \) 2>/dev/null | xargs -r sudo grep -nE 'config\.yml|allowed_origins|wings|118|sed|awk|python'
Verifikasi: Jika salah satu skrip tersebut memodifikasi allowed_origins: di config.yml, barisnya akan langsung terlihat sehingga bagian edit config.yml-nya bisa dinonaktifkan atau diperbaiki (karena panel.evdev.my.id dan node.evdev.my.id sekarang berjalan lewat Cloudflare Tunnel, perubahan IP Wi-Fi kost seharusnya tidak lagi perlu menyentuh config.yml Wings maupun fqdn node).

Jika setelah langkah 3 wings masih melaporkan yaml: line ..., tempelkan hasil penuh dari langkah 1 (nl -ba ... | cat -A) dan langkah 5 ke sini supaya baris yang merusak dan penyebab berulangnya bisa langsung diperbaiki sekaligus—setelah Main Node hijau, kita lanjutkan juga pengecekan koneksi Bedrock bila masih diperlukan.

evankece325@evknz:~$ sudo cp -p /etc/pterodactyl/config.yml /etc/pterodactyl/config.yml.bak

sudo nl -ba /etc/pterodactyl/config.yml | sed -n '105,130p' | grep -viE 'token|password|secret' | cat -A

105^I max-size: 5m$

106^I mode: non-blocking$

107^Ithrottles:$

108^I enabled: true$

109^I lines: 2000$

110^I line_reset_interval: 100$

111^Iremote: http://127.0.0.1:8080$

112^Iremote_query:$

113^I timeout: 30$

114^I boot_servers_per_page: 50$

115^Iallowed_mounts: []$

116^Iallowed_origins:$

117^I- http://panel.evdev.my.id$

118^I- https://panel.evdev.my.id$

119^I- http://192.168.1.8:8080$

120^I- http://evknz.local:8080$

121^I- http://100.77.122.17:8080$

122^I- http://127.0.0.1:8080$

123^Iallow_cors_private_network: true$

124^Iignore_panel_config_updates: false$

evankece325@evknz:~$

Isi baris 115–124 pada hasil cat -A sebenarnya sudah bersih: tidak ada karakter tersembunyi, \r (^M), maupun spasi nyasar di ujung baris (simbol ^I tepat setelah nomor baris hanyalah pemisah tab bawaan perintah nl -ba).

Artinya, ada dua kemungkinan paling kuat di balik error yaml: line 118: could not find expected ':' pada log tadi:

File sempat berubah setelah 12:22:04 WIB, tetapi wings tidak pernah mencoba membacanya lagi karena sudah terkunci oleh StartLimitBurst=6 pada restart-backoff.conf (log 12:23:09–12:24:11 langsung ditolak systemd tanpa menjalankan wings).

Parser YAML milik Wings (go-yaml) bermasalah akibat daftar allowed_origins: tanpa indentasi (0 spasi) atau sintaks rusak di baris 1–104 (yang baru memicu error saat mencapai baris 118).

Jalankan empat langkah berikut secara berurutan di terminal evknz (evankece325@evknz:~$):

Cek waktu perubahan terakhir config.yml, tes sintaks YAML, lalu coba nyalakan ulang Wings langsung.
Langkah ini paling ringan dan tidak mematikan container Minecraft (Velocity/Paper) yang sedang berjalan.

Bash
stat -c '%y %n' /etc/pterodactyl/config.yml
sudo python3 -c "import yaml; yaml.safe_load(open('/etc/pterodactyl/config.yml', encoding='utf-8')); print('YAML OK')"
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 2
sudo systemctl status wings --no-pager
sudo ss -tlnp | grep -E '8443|2022|wings'
Verifikasi: Jika waktu stat lebih baru dari 12:22:04, atau wings.service langsung berubah menjadi active (running) dengan port 8443 dan 2022 aktif di ss, lanjut langsung ke Langkah 3.

Hanya jika Langkah 1 masih gagal dengan error yaml: — rapikan allowed_origins: dan periksa baris di atasnya.
Rapikan blok allowed_origins: dengan indentasi 2 spasi dan tanda kutip tunggal, lalu coba nyalakan kembali wings:

Bash
sudo python3 - <<'EOF'
import re
path = "/etc/pterodactyl/config.yml"
with open(path, "r", encoding="utf-8") as f:
    lines = f.read().replace("\r\n", "\n").replace("\r", "\n").splitlines()

out = []
i = 0
while i < len(lines):
    if re.match(r'^allowed_origins:\s*(#.*)?$', lines[i]):
        out.append("allowed_origins:")
        i += 1
        while i < len(lines) and re.match(r'^\s*-\s+', lines[i]):
            val = re.sub(r'^\s*-\s+', '', lines[i]).strip().strip("'")
            if val:
                out.append(f"  - '{val}'")
            i += 1
        continue
    out.append(lines[i])
    i += 1

with open(path, "w", encoding="utf-8") as f:
    f.write("\n".join(out) + "\n")
EOF
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 2
sudo systemctl status wings --no-pager
Jika wings masih gagal, jalankan perintah ini untuk melihat isi baris 1–104 dengan nilai rahasia yang sudah disamarkan agar titik pemicu error terlihat:

Bash
sudo journalctl -u wings -n 10 --no-pager
sudo sed -E 's/^([[:space:]]*(token|token_id|password|secret|uuid):).*/\1 [DISAMARKAN]/I' /etc/pterodactyl/config.yml | nl -ba | sed -n '1,105p'
Verifikasi: wings.service tampil active (running) tanpa error yaml: baru (atau jika masih gagal, pesan baris error terbaru beserta isi aman baris 1–105 sudah siap diperiksa).

Uji jalur Tunnel node.evdev.my.id dan muat ulang halaman Nodes di browser.

Bash
curl -i --max-time 5 -X OPTIONS https://node.evdev.my.id/api/system \
  -H "Origin: https://panel.evdev.my.id" \
  -H "Access-Control-Request-Method: GET"
Setelah itu, buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) lalu tekan Ctrl+Shift+R.
Verifikasi: Balasan curl berubah dari 502 menjadi HTTP 200 atau 204 disertai header Access-Control-Allow-Origin: [https://panel.evdev.my.id](https://panel.evdev.my.id), dan ikon hati Main Node di panel berubah menjadi hijau.

Periksa homelab-sync-ip.sh dan sync-ptero-node.sh supaya node tidak kembali merah saat IP Wi-Fi berubah.
Karena kedua skrip tersebut sebelumnya mengatur pembaruan config.yml (allowed_origins) serta restart wings ketika IP Wi-Fi kost berganti (dan log tadi juga menunjukkan siklus restart paksa di pukul 12:21:55), cek cara kedua skrip itu menulis config.yml:

Bash
sudo find / -maxdepth 4 \( -name "homelab-sync-ip.sh" -o -name "sync-ptero-node.sh" \) 2>/dev/null | xargs -r sudo grep -nE 'config\.yml|allowed_origins|wings|sed|awk|python|yaml|restart'
Verifikasi: Baris yang memodifikasi config.yml dan me-restart wings terlihat jelas; karena panel.evdev.my.id dan node.evdev.my.id kini sudah berjalan melalui Cloudflare Tunnel, bagian penulisan ulang config.yml dan fqdn tersebut bisa dirapikan atau dinonaktifkan agar tidak lagi memicu crash Wings saat IP DHCP berubah.

Tempelkan hasil Langkah 1 (serta keluaran Langkah 2 jika Wings masih gagal) dan hasil Langkah 4 ke sini—setelah Main Node hijau, kita lanjutkan juga pengecekan koneksi Bedrock bila masih belum masuk.

evankece325@evknz:~$ stat -c '%y %n' /etc/pterodactyl/config.yml

sudo python3 -c "import yaml; yaml.safe_load(open('/etc/pterodactyl/config.yml', encoding='utf-8')); print('YAML OK')"

sudo systemctl reset-failed wings

sudo systemctl restart wings

sleep 2

sudo systemctl status wings --no-pager

sudo ss -tlnp | grep -E '8443|2022|wings'

2026-12-17 22:10:59.017173613 +0700 /etc/pterodactyl/config.yml

YAML OK

● wings.service - Pterodactyl Wings Daemon

Loaded: loaded (/etc/systemd/system/wings.service; enabled; preset: enabled)

Drop-In: /etc/systemd/system/wings.service.d

└─oom-guard.conf, restart-backoff.conf

Active: active (running) since Fri 2026-12-18 15:29:21 WIB; 2s ago

Invocation: 5c88749c76fe4fe0818d0a3f5c24dc9c

Main PID: 596390 (wings)

Tasks: 10 (limit: 23036)

Memory: 8.6M (peak: 9.5M)

CPU: 68ms

CGroup: /system.slice/wings.service

└─596390 /usr/local/bin/wings



Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.337] starting resource polling for container conta…t=docker

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.337] starting resource polling for container conta…t=docker

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.362] performing server limit modification on-the-f…92bb846e

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.376] performing server limit modification on-the-f…3460e8b9

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.561] configuring system crons interval=1m0s subsystem=cron

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.562] starting cron processes subsystem=cron

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.562] limiting the number of open connections, rais…sftp=768

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.562] configuring internal webserver host_address=0…sl=false

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.563] updating server states on Panel: marking inst…s normal

Des 18 15:29:21 evknz wings[596390]: INFO: [Dec 18 15:29:21.567] sftp server listening for connections listen=…cAG2vmiS

Hint: Some lines were ellipsized, use -l to show in full.

LISTEN 0 4096 *:2022 *:* users:(("wings",pid=596390,fd=10))

LISTEN 0 4096 *:8443 *:* users:(("wings",pid=596390,fd=9))

evankece325@evknz:~$

Wings sudah kembali aktif (active (running), PID 596390), mendengarkan di port *:8443 (ssl=false) dan SFTP *:2022, serta sudah menyambung ulang ke kedua container Minecraft (f32b74ed...92bb846e dan 9c4f24b6...3460e8b9).

config.yml saat ini lolos validasi (YAML OK) dengan tanggal modifikasi 2026-12-17 22:10:59—kemungkinan besar error yaml: line 118 di pukul 12:21–12:22 dipicu oleh penulisan file sementara/tidak utuh (atau dipulihkan dari backup yang mempertahankan timestamp lama), lalu StartLimitBurst=6 di restart-backoff.conf mengunci wings dalam status failed sampai systemctl reset-failed wings tadi membukanya kembali.

Lanjutkan tiga langkah berikut untuk memastikan Main Node hijau, mencegah error ini terulang, dan menyelesaikan pengujian Bedrock:

Pastikan node.evdev.my.id sudah tembus dan Main Node berubah hijau
Jalankan pengujian preflight CORS berikut di terminal evknz:

Bash
curl -i --max-time 5 -X OPTIONS https://node.evdev.my.id/api/system \
  -H "Origin: https://panel.evdev.my.id" \
  -H "Access-Control-Request-Method: GET"
Setelah itu, buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) dan tekan Ctrl+Shift+R.
Verifikasi: curl membalas HTTP 200 atau 204 (bukan 502) disertai header Access-Control-Allow-Origin: [https://panel.evdev.my.id](https://panel.evdev.my.id), dan ikon hati Main Node di panel berubah menjadi hijau (akses Console/Files Velocity juga kembali terbuka).

Lacak pemicu error 12:21 supaya node tidak kembali merah saat IP Wi-Fi berubah
Jalankan perintah ini di evknz untuk melihat ctime asli config.yml, baris skrip sinkronisasi yang menyentuh config.yml/Wings, dan log tepat saat wings gagal pada 12:20–12:25:

Bash
stat /etc/pterodactyl/config.yml
sudo find /etc /usr/local /home /opt -maxdepth 4 \( -name "homelab-sync-ip.sh" -o -name "sync-ptero-node.sh" \) 2>/dev/null | xargs -r sudo grep -HnE 'config\.yml|allowed_origins|wings|fqdn|sed|awk|python|restart'
sudo journalctl --since "2026-12-18 12:20:00" --until "2026-12-18 12:25:00" --no-pager | grep -iE 'sync|ptero|wings|network|homelab|118'
Karena panel.evdev.my.id dan node.evdev.my.id sekarang berjalan di atas Cloudflare Tunnel (127.0.0.1:8080 dan 127.0.0.1:8443), skrip otomatis tidak perlu lagi mengubah fqdn, menulis ulang allowed_origins di config.yml, maupun me-restart wings setiap kali IP Wi-Fi kost berubah.
Verifikasi: Terlihat jelas layanan atau baris skrip mana yang memicu restart/penulisan config.yml pada pukul 12:21 (sekaligus Change: pada stat menunjukkan apakah file pernah diganti hari ini).

Lanjutkan perbaikan Bedrock (nethernet) lewat panel yang sudah normal
Karena Console dan File Manager Velocity di panel.evdev.my.id sudah bisa diakses kembali, pastikan dua baris di bawah bedrock.signaling pada plugins/Geyser-Velocity/config.yml sudah disetel ke advertise-addresses: ["85.211.177.143"] dan stun-discovery: false, lalu Restart Velocity dari panel dan uji masuk dari Minecraft Bedrock ke play.evdev.my.id port 19132.
Verifikasi: Log startup Velocity tidak lagi menampilkan StunObserver (IP 182.9.2.213), dan klien Bedrock berhasil mendeteksi serta masuk ke server.

Kabari apakah Main Node sudah hijau dan hasil tes Bedrock-nya; kalau ingin sekaligus merapikan skrip sinkronisasinya agar node tidak gampang mati lagi, tempelkan keluaran dari langkah 2.

evankece325@evknz:~$ stat /etc/pterodactyl/config.yml

sudo find /etc /usr/local /home /opt -maxdepth 4 \( -name "homelab-sync-ip.sh" -o -name "sync-ptero-node.sh" \) 2>/dev/null | xargs -r sudo grep -HnE 'config\.yml|allowed_origins|wings|fqdn|sed|awk|python|restart'

sudo journalctl --since "2026-12-18 12:20:00" --until "2026-12-18 12:25:00" --no-pager | grep -iE 'sync|ptero|wings|network|homelab|118'

File: /etc/pterodactyl/config.yml

Size: 2869 Blocks: 8 IO Block: 4096 regular file

Device: 8,4 Inode: 17171948 Links: 1

Access: (0600/-rw-------) Uid: ( 0/ root) Gid: ( 0/ root)

Access: 2026-12-18 15:29:52.621014797 +0700

Modify: 2026-12-18 15:29:21.332075040 +0700

Change: 2026-12-18 15:29:21.332075040 +0700

Birth: 2026-12-13 17:45:53.244567012 +0700

/usr/local/bin/sync-ptero-node.sh:4:NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)

/usr/local/bin/sync-ptero-node.sh:11:if [[ -f /etc/pterodactyl/config.yml ]]; then

/usr/local/bin/sync-ptero-node.sh:12: WINGS_PORT=$(NEW_IP="$NEW_IP" TS_IP="$TS_IP" python3 - <<'PY'

/usr/local/bin/sync-ptero-node.sh:17:with open("/etc/pterodactyl/config.yml", "r", encoding="utf-8") as f:

/usr/local/bin/sync-ptero-node.sh:33:origins_block = "allowed_origins:\n" + "\n".join(origins) + "\n"

/usr/local/bin/sync-ptero-node.sh:34:if re.search(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', txt):

/usr/local/bin/sync-ptero-node.sh:35: txt = re.sub(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', origins_block, txt, count=1)

/usr/local/bin/sync-ptero-node.sh:39:with open("/etc/pterodactyl/config.yml", "w", encoding="utf-8") as f:

/usr/local/bin/sync-ptero-node.sh:46: systemctl restart wings

/usr/local/bin/homelab-sync-ip.sh:11:NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)

/usr/local/bin/homelab-sync-ip.sh:12:IFACE=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="dev") print $(i+1)}' | head -n1)

/usr/local/bin/homelab-sync-ip.sh:53: sed -i 's/^bind = .*/bind = "0.0.0.0:25565"/' "$PROXY_VOL/velocity.toml"

/usr/local/bin/homelab-sync-ip.sh:54: sed -i 's|^\s*survival = .*|survival = "172.17.0.1:25555"|' "$PROXY_VOL/velocity.toml"

/usr/local/bin/homelab-sync-ip.sh:59: sed -i 's/^server-ip=.*/server-ip=0.0.0.0/' "$PAPER_VOL/server.properties"

/usr/local/bin/homelab-sync-ip.sh:74:systemctl restart avahi-daemon >/dev/null 2>&1 || true

/usr/local/bin/homelab-sync-ip.sh:75:systemctl try-restart playit >/dev/null 2>&1 || true

Des 18 12:20:16 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:20:18 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:20:18 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:20:49 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:20:49 evknz systemd[1]: Starting homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog...

Des 18 12:20:51 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:20:51 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:20:52 evknz systemd[1]: homelab-watchdog.service: Deactivated successfully.

Des 18 12:20:52 evknz systemd[1]: Finished homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog.

Des 18 12:20:52 evknz systemd[1]: homelab-watchdog.service: Consumed 2.077s CPU time over 3.400s wall clock time, 17.6M memory peak.

Des 18 12:21:08 evknz systemd-networkd[4145063]: enp2s0: Lost carrier

Des 18 12:21:08 evknz systemd-networkd[4145063]: enp2s0: DHCP lease lost

Des 18 12:21:08 evknz systemd-networkd[4145063]: enp2s0: DHCPv6 lease lost

Des 18 12:21:08 evknz tailscaled[1709]: LinkChange: major, rebinding: old: interfaces.State{defaultRoute=enp2s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] enp2s0:[192.168.1.3/24 2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} new: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] enp2s0:[192.168.1.3/24 2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} diff: DefaultRoute: "enp2s0"->"wlp3s0"; if enp2s0 flags: up|broadcast|multicast|running->up|broadcast|multicast rebind-reason=[default-if-changed]

Des 18 12:21:08 evknz tailscaled[1709]: [RATELIMIT] format("router: portUpdate(port=%v, network=%s)") (2 dropped)

Des 18 12:21:08 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp6)

Des 18 12:21:08 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp4)

Des 18 12:21:08 evknz tailscaled[1709]: Received error: PollNetMap: read tcp 192.168.1.3:45380->192.200.0.112:443: use of closed network connection

Des 18 12:21:09 evknz tailscaled[1709]: LinkChange: major, rebinding: old: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] enp2s0:[192.168.1.3/24 2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} new: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} diff: ips enp2s0: [192.168.1.3/24 2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 fe80::a8f:c3ff:fe89:a1de/64]->[fe80::a8f:c3ff:fe89:a1de/64] rebind-reason=[ips-changed]

Des 18 12:21:09 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp6)

Des 18 12:21:09 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp4)

Des 18 12:21:19 evknz systemd[1]: Starting homelab-fd-monitor.service - TRPL Homelab Zombie Process & File Descriptor Leak Monitor...

Des 18 12:21:19 evknz systemd[1]: Starting homelab-telemetry.service - TRPL Homelab SQLite Telemetry Collector...

Des 18 12:21:19 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:21:19 evknz systemd[1]: homelab-fd-monitor.service: Deactivated successfully.

Des 18 12:21:19 evknz systemd[1]: Finished homelab-fd-monitor.service - TRPL Homelab Zombie Process & File Descriptor Leak Monitor.

Des 18 12:21:20 evknz systemd[1]: homelab-telemetry.service: Deactivated successfully.

Des 18 12:21:20 evknz systemd[1]: Finished homelab-telemetry.service - TRPL Homelab SQLite Telemetry Collector.

Des 18 12:21:28 evknz wings[50129]: INFO: [Dec 18 12:21:28.197] received signal, shutting down signal=terminated

Des 18 12:21:28 evknz systemd[1]: Stopping wings.service - Pterodactyl Wings Daemon...

Des 18 12:21:28 evknz systemd[1]: wings.service: Deactivated successfully.

Des 18 12:21:28 evknz systemd[1]: Stopped wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:28 evknz systemd[1]: wings.service: Consumed 1min 7.154s CPU time over 14h 10min 29.289s wall clock time, 20.1M memory peak.

Des 18 12:21:28 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:28 evknz avahi-daemon[4146592]: Leaving mDNS multicast group on interface pterodactyl0.IPv6 with address fdba:17c8:6c94::1011.

Des 18 12:21:28 evknz avahi-daemon[4146592]: Leaving mDNS multicast group on interface pterodactyl0.IPv4 with address 172.25.0.1.

Des 18 12:21:28 evknz wings[496757]: 2026/12/18 12:21:28 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:28 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:28 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:28 evknz avahi-daemon[496764]: Joining mDNS multicast group on interface pterodactyl0.IPv6 with address fdba:17c8:6c94::1011.

Des 18 12:21:28 evknz avahi-daemon[496764]: New relevant interface pterodactyl0.IPv6 for mDNS.

Des 18 12:21:28 evknz avahi-daemon[496764]: Joining mDNS multicast group on interface pterodactyl0.IPv4 with address 172.25.0.1.

Des 18 12:21:28 evknz avahi-daemon[496764]: New relevant interface pterodactyl0.IPv4 for mDNS.

Des 18 12:21:28 evknz avahi-daemon[496764]: Network interface enumeration completed.

Des 18 12:21:28 evknz avahi-daemon[496764]: Registering new address record for fdba:17c8:6c94::1011 on pterodactyl0.*.

Des 18 12:21:28 evknz avahi-daemon[496764]: Registering new address record for 172.25.0.1 on pterodactyl0.IPv4.

Des 18 12:21:33 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:21:33 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:21:33 evknz systemd[1]: homelab-ip-watchdog.service: Consumed 3.879s CPU time over 13.823s wall clock time, 23.4M memory peak.

Des 18 12:21:36 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 18 12:21:36 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:36 evknz wings[496951]: 2026/12/18 12:21:36 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:36 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:36 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:44 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 18 12:21:44 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:44 evknz wings[497014]: 2026/12/18 12:21:44 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:44 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:44 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:52 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:21:52 evknz systemd[1]: Starting homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog...

Des 18 12:21:52 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 3.

Des 18 12:21:52 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:52 evknz wings[497045]: 2026/12/18 12:21:52 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:52 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:52 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:21:54 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:21:54 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:21:55 evknz flock[497346]: [2026-12-18 12:21:55] Peringatan (1): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

Des 18 12:21:55 evknz systemd[1]: Stopped wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:55 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:21:55 evknz wings[497349]: 2026/12/18 12:21:55 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:21:55 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:21:55 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:22:00 evknz systemd[1]: homelab-watchdog.service: Deactivated successfully.

Des 18 12:22:00 evknz systemd[1]: Finished homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog.

Des 18 12:22:00 evknz systemd[1]: homelab-watchdog.service: Consumed 1.858s CPU time over 8.417s wall clock time, 17.9M memory peak.

Des 18 12:22:04 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 18 12:22:04 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 18 12:22:04 evknz wings[497393]: 2026/12/18 12:22:04 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 18 12:22:04 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 18 12:22:04 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:22:12 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 18 12:22:12 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:22:12 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:22:12 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 18 12:22:27 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:22:29 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:22:29 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:22:35 evknz systemd-networkd[4145063]: enp2s0: Gained carrier

Des 18 12:22:36 evknz tailscaled[1709]: LinkChange: major, rebinding: old: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} new: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] enp2s0:[2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} diff: if enp2s0 flags: up|broadcast|multicast->up|broadcast|multicast|running; ips enp2s0: [fe80::a8f:c3ff:fe89:a1de/64]->[2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 fe80::a8f:c3ff:fe89:a1de/64] rebind-reason=[ips-changed]

Des 18 12:22:36 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp6)

Des 18 12:22:36 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp4)

Des 18 12:22:38 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:22:40 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:22:40 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:22:41 evknz systemd-networkd[4145063]: enp2s0: DHCPv4 address 192.168.1.3/24, gateway 192.168.1.1 acquired from 192.168.1.1

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 90 dari 151
FILE-INI          : part_090_dari_151.md
KATA-GLOBAL       : #367,810 s.d. #372,356 dari 650,101 kata
SHA256-ISI        : 538425deddf8
ID-KELUAR         : [BATAS-090]  --> cocokkan dengan ID-MASUK di awal part_091_dari_151.md
BERLANJUT-KE      : part_091_dari_151.md (dimulai di kata global #372,357)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... Watchdog). Des 18 12:22:41 evknz systemd-networkd[4145063]: enp2s0: DHCPv4 address 192.168.1.3/24, gateway 192.168.1.1 acquired from 192.168.1.1"
AWAL-BAGIAN-BARU  : "Des 18 12:22:41 evknz tailscaled[1709]: LinkChange: major, rebinding: old: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 ..."
=============================================================== -->
