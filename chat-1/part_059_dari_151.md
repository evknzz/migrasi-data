<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 59 dari 151
FILE-INI          : part_059_dari_151.md
KATA-GLOBAL       : #233,330 s.d. #237,407 dari 650,101 kata (4,078 kata)
SHA256-ISI        : 378b5377f6be
ID-MASUK          : [BATAS-058]  <-- cocokkan dengan ID-KELUAR di akhir part_058_dari_151.md
TERSAMBUNG-DARI   : part_058_dari_151.md (berakhir di kata global #233,329)
AKHIR-BAGIAN-LALU : "... wings Verifikasi: Pemeriksaan struktur mencetak YAML OK dan perintah systemctl is-active wings mengembalikan status active."
AWAL-BAGIAN-INI   : "Uji Respons Port Lokal (8443) dan Tunnel node.evdev.my.id Setelah wings berstatus active, pastikan daemon merespons ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Uji Respons Port Lokal (8443) dan Tunnel node.evdev.my.id
Setelah wings berstatus active, pastikan daemon merespons secara lokal maupun lewat Cloudflare Tunnel, lalu buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) dan tekan Ctrl+F5:

Bash
curl -s http://127.0.0.1:8443/api/system && echo ""
curl -s https://node.evdev.my.id/api/system && echo ""
Verifikasi: Kedua perintah curl mengembalikan teks JSON {"error":"The required authorization headers were not present in the request."} (bukan kosong atau error code: 502), dan indikator hati Main Node di Pterodactyl Panel berubah menjadi hijau. Jika wings masih gagal menyala setelah Langkah 2, tempelkan hasil output journalctl -u wings dari Langkah 1.

evankece325@evknz:~$ sudo journalctl -u wings -n 35 --no-pager

Des 13 18:09:47 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 13 18:09:47 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:09:55 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 13 18:09:55 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 13 18:09:55 evknz wings[507347]: 2026/12/13 18:09:55 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 13 18:09:55 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 13 18:09:55 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:10:04 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 2.

Des 13 18:10:04 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 13 18:10:04 evknz wings[507396]: 2026/12/13 18:10:04 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 13 18:10:04 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 13 18:10:04 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:10:12 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 3.

Des 13 18:10:12 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 13 18:10:12 evknz wings[507567]: 2026/12/13 18:10:12 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 13 18:10:12 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 13 18:10:12 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:10:16 evknz systemd[1]: Stopped wings.service - Pterodactyl Wings Daemon.

Des 13 18:10:16 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

Des 13 18:10:16 evknz wings[507927]: 2026/12/13 18:10:16 cmd/root: error while reading configuration file: yaml: line 118: could not find expected ':'

Des 13 18:10:16 evknz systemd[1]: wings.service: Main process exited, code=exited, status=1/FAILURE

Des 13 18:10:16 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:10:24 evknz systemd[1]: wings.service: Scheduled restart job, restart counter is at 1.

Des 13 18:10:24 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 13 18:10:24 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:10:24 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 13 18:11:11 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 13 18:11:11 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:11:11 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 13 18:12:21 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 13 18:12:21 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:12:21 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 13 18:13:21 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 13 18:13:21 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 13 18:13:21 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

evankece325@evknz:~$

Penyebab wings.service gagal menyala adalah galat sintaks YAML pada baris 118 di berkas /etc/pterodactyl/config.yml (yaml: line 118: could not find expected ':'), yang umumnya dipicu oleh sisa karakter atau baris rusak di sekitar blok allowed_origins, lalu tertahan pembatasan restart cepat systemd (Start request repeated too quickly).

Periksa Baris 110–130 pada /etc/pterodactyl/config.yml
Tampilkan nomor baris di sekitar baris 118 untuk memastikan bagian struktur YAML yang rusak:

Bash
sudo nl -ba /etc/pterodactyl/config.yml | sed -n '110,130p'
Verifikasi: Terminal menampilkan isi baris 110 hingga akhir berkas beserta posisi karakter atau baris tanpa tanda titik dua (:) di sekitar baris 118.

Perbaiki Struktur allowed_origins, Validasi YAML, dan Nyalakan Ulang wings
Jalankan skrip berikut untuk mencadangkan config.yml, menyusun ulang blok allowed_origins dengan format YAML yang valid, memvalidasi seluruh berkas sebelum disimpan, serta mereset status gagal systemd agar wings dapat menyala kembali:

Bash
sudo python3 - <<'PY'
from pathlib import Path
import shutil, yaml

p = Path("/etc/pterodactyl/config.yml")
shutil.copy2(p, "/etc/pterodactyl/config.yml.bak")
lines = p.read_text().splitlines()

new_lines = []
in_origins = False
for line in lines:
    if line.startswith("allowed_origins:"):
        in_origins = True
        new_lines.append("allowed_origins:")
        for origin in [
            "http://panel.evdev.my.id",
            "https://panel.evdev.my.id",
            "http://192.168.1.8:8080",
            "http://evknz.local:8080",
            "http://100.77.122.17:8080",
        ]:
            new_lines.append(f"- {origin}")
        continue
    if in_origins:
        if line and not line.startswith((" ", "-", "#")) and ":" in line:
            in_origins = False
            new_lines.append(line)
        continue
    new_lines.append(line)

fixed = "\n".join(new_lines) + "\n"
yaml.safe_load(fixed)
p.write_text(fixed)
print("YAML VALID & SAVED")
PY

sudo systemctl reset-failed wings
sudo systemctl restart wings
systemctl is-active wings
Verifikasi: Output mencetak YAML VALID & SAVED diikuti status active pada baris terakhir (jika Python masih melaporkan galat pada baris lain, tempelkan hasil nl dari Langkah 1).

Uji Jalur Lokal 8443 & Cloudflare Tunnel node.evdev.my.id, Lalu Cek Panel
Setelah wings berstatus active, pastikan API Wings merespons baik secara lokal maupun melalui subdomain Cloudflare Tunnel:

Bash
curl -s http://127.0.0.1:8443/api/system && echo ""
curl -s https://node.evdev.my.id/api/system && echo ""
Pastikan pada menu Admin → Nodes → Main Node → tab Settings di [https://panel.evdev.my.id](https://panel.evdev.my.id), pengaturan FQDN terisi node.evdev.my.id, Communicate Over SSL dipilih Use SSL Connection, Behind Proxy dipilih Behind Proxy, dan Daemon Port terisi 443.

Muat ulang halaman [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) di browser dengan menekan Ctrl+F5.

Verifikasi: Kedua perintah curl mengembalikan JSON {"error":"The required authorization headers were not present in the request."} (bukan error code: 502), dan ikon hati di sebelah Main Node pada Pterodactyl Panel berubah menjadi hijau.

evankece325@evknz:~$ sudo nl -ba /etc/pterodactyl/config.yml | sed -n '110,130p'

110 line_reset_interval: 100

111 remote: http://127.0.0.1:8080

112 remote_query:

113 timeout: 30

114 boot_servers_per_page: 50

115 allowed_mounts: []

116 allowed_origins:

117 - http://panel.evdev.my.id

118 - https://panel.evdev.my.id

119 - http://192.168.1.8:8080

120 - http://evknz.local:8080

121 - http://100.77.122.17:8080

122 - http://127.0.0.1:8080

123 allow_cors_private_network: true

124 ignore_panel_config_updates: false

evankece325@evknz:~$

Struktur YAML pada /etc/pterodactyl/config.yml baris 110–124 sebenarnya sudah valid, namun layanan wings.service masih terkunci dalam status failed akibat pembatasan restart cepat systemd (Start request repeated too quickly) dari kegagalan sebelumnya pada pukul 18:10.

Reset Status Gagal Systemd dan Jalankan Layanan wings
Bersihkan status failed pada systemd agar wings diizinkan menyala kembali, lalu periksa status layanannya:

Bash
sudo systemctl reset-failed wings && sudo systemctl restart wings && systemctl status wings --no-pager | head -n 15
Jika wings kembali berhenti karena gagal menghubungi remote: [http://127.0.0.1:8080](http://127.0.0.1:8080): Alihkan remote ke URL publik Panel dan nyalakan ulang:

Bash
sudo sed -i 's|^remote:.*|remote: https://panel.evdev.my.id|' /etc/pterodactyl/config.yml && sudo systemctl restart wings
Verifikasi: Output systemctl status wings menampilkan Active: active (running) tanpa pesan code=exited.

Uji Respons API Wings Secara Lokal (8443) dan Melalui Tunnel (node.evdev.my.id)
Pastikan daemon Wings sudah mendengarkan koneksi dan Cloudflare Tunnel meneruskannya dengan benar:

Bash
curl -s http://127.0.0.1:8443/api/system && echo ""
curl -s https://node.evdev.my.id/api/system && echo ""
(Jika baris kedua masih mengembalikan error code: 502, buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → Routes, lalu pastikan rute node.evdev.my.id memakai Service Type HTTP ke URL 127.0.0.1:8443.)

Verifikasi: Kedua perintah curl mencetak respons JSON {"error":"The required authorization headers were not present in the request."}.

Selaraskan Pengaturan SSL & Behind Proxy pada Pterodactyl Panel

Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan memakai https://), klik Main Node → tab Settings, lalu sesuaikan keempat kolom berikut:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes, kembali ke halaman Admin → Nodes, lalu tekan Ctrl+F5 untuk memuat ulang halaman.

Verifikasi: Ikon gembok pada kolom SSL dan ikon hati di sebelah Main Node berubah menjadi hijau, serta terminal console server Minecraft di dalam Panel dapat terhubung tanpa pesan galat.

evankece325@evknz:~$ sudo systemctl reset-failed wings && sudo systemctl restart wings && systemctl status wings --no-pager | head -n 15

● wings.service - Pterodactyl Wings Daemon

Loaded: loaded (/etc/systemd/system/wings.service; enabled; preset: enabled)

Drop-In: /etc/systemd/system/wings.service.d

└─oom-guard.conf, restart-backoff.conf

Active: active (running) since Mon 2026-12-14 11:44:13 WIB; 21ms ago

Invocation: a6e6445a17674881b26512291490a020

Main PID: 1082992 (wings)

Tasks: 5 (limit: 23036)

Memory: 1.6M (peak: 1.7M)

CPU: 14ms

CGroup: /system.slice/wings.service

└─1082992 /usr/local/bin/wings



Des 14 11:44:13 evknz systemd[1]: Started wings.service - Pterodactyl Wings Daemon.

evankece325@evknz:~$

wings.service sudah menyala (active (running)), namun karena status dicek 21 milidetik setelah restart, pastikan prosesnya tetap bertahan lalu uji jalur API lokal hingga ke Pterodactyl Panel.

Pastikan Wings Tetap Aktif & Uji Respons Lokal (8443) serta Tunnel (node.evdev.my.id)
Jalankan perintah berikut di terminal server Ubuntu untuk memastikan daemon Wings tidak berhenti setelah proses inisialisasi awal dan sudah merespons lewat Cloudflare Tunnel:

Bash
systemctl is-active wings
curl -s http://127.0.0.1:8443/api/system && echo ""
curl -s https://node.evdev.my.id/api/system && echo ""
Jika systemctl is-active wings kembali menjadi failed: Alihkan remote Wings ke domain publik Panel lalu nyalakan ulang:

Bash
sudo sed -i 's|^remote:.*|remote: https://panel.evdev.my.id|' /etc/pterodactyl/config.yml && sudo systemctl reset-failed wings && sudo systemctl restart wings
Jika baris curl kedua masih mengembalikan error code: 502: Buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes, lalu pastikan rute node.evdev.my.id memakai Service Type HTTP ke URL 127.0.0.1:8443.

Verifikasi: Baris pertama mencetak active, serta kedua perintah curl mengembalikan teks JSON {"error":"The required authorization headers were not present in the request."}.

Selaraskan Pengaturan SSL & Proxy pada Main Node di Pterodactyl Panel

Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan memakai https://, bukan http://), klik Main Node → tab Settings, lalu pastikan keempat kolom berikut terisi sesuai:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes, kembali ke menu Admin → Nodes, lalu muat ulang halaman dengan menekan Ctrl+F5.

Verifikasi: Ikon gembok pada kolom SSL dan ikon hati di sebelah Main Node berubah menjadi hijau, serta halaman console server Minecraft di dalam Panel langsung menampilkan log terminal tanpa pesan galat koneksi.

Cek Log Browser Jika Ikon Hati Masih Merah
Apabila kedua curl di Langkah 1 sudah mengembalikan JSON tetapi ikon hati di Panel tetap merah setelah Ctrl+F5, tekan F12 di browser pada halaman [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes), muat ulang halaman, lalu periksa pesan error merah pada tab Console atau Network (serta tempelkan hasil sudo journalctl -u wings -n 15 --no-pager jika ada galat baru).

Verifikasi: Tidak ada error CORS maupun Failed to fetch ke [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) di tab Console browser.

evankece325@evknz:~$ systemctl is-active wings

curl -s http://127.0.0.1:8443/api/system && echo ""

curl -s https://node.evdev.my.id/api/system && echo ""

active

{"error":"The required authorization heads were not present in the request."}

{"error":"The required authorization heads were not present in the request."}

evankece325@evknz:~$

Daemon Wings sudah berjalan aktif (active) dan respons JSON dari [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) membuktikan bahwa jalur dari internet melalui Cloudflare Tunnel menuju Wings lokal (127.0.0.1:8443) sudah tersambung dengan benar.

Selaraskan Pengaturan SSL & Proxy pada Main Node di Pterodactyl Panel

Buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) (pastikan menggunakan https://, bukan http://), klik Main Node, lalu buka tab Settings.

Pastikan keempat kolom berikut sudah terisi sesuai rute Cloudflare Tunnel:

FQDN: node.evdev.my.id

Communicate Over SSL: Pilih Use SSL Connection

Behind Proxy: Pilih Behind Proxy

Daemon Port: 443

Klik Save Changes jika ada bagian yang baru diubah.

Verifikasi: Kembali ke halaman Admin → Nodes; ikon gembok pada kolom SSL tampil berwarna hijau terkunci.

Muat Ulang Halaman Panel & Uji Koneksi WebSocket Console Server

Pada halaman [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes), tekan Ctrl+F5 (hard refresh) agar browser tidak memakai cache status node yang lama.

Buka salah satu server Minecraft Anda (Velocity atau PaperMC) melalui menu Servers untuk menguji koneksi terminal console serta pemantauan CPU/RAM secara real-time.

Verifikasi: Ikon hati di sebelah Main Node berubah menjadi hijau dan layar console server di dalam Panel langsung menampilkan log tanpa pesan galat koneksi.

Periksa Error Browser atau Log Wings (Hanya Jika Indikator Hati Masih Merah)

Apabila setelah Ctrl+F5 indikator hati masih merah atau perintah Start/Stop dari Panel tidak masuk ke server, tekan F12 di browser pada halaman Nodes lalu periksa pesan error merah di tab Console (atau cek log Wings di terminal Ubuntu dengan sudo journalctl -u wings -n 20 --no-pager).

Verifikasi: Tidak ada error CORS maupun galat HTTP 502/401 pada tab Console browser, dan MOTD server di Minecraft Java (play.evdev.my.id) maupun Bedrock (bedrock.evdev.my.id) juga sudah tampil normal.

tiba tiba jaringan ke node online dengan sendirinya

Hal itu terjadi karena proses wings yang baru dijalankan melalui perintah reset-failed dan restart sebelumnya langsung berhasil terhubung ke alamat remote Panel dan membuka port 127.0.0.1:8443. Halaman Admin → Nodes di Pterodactyl Panel menjalankan polling otomatis ke [https://node.evdev.my.id/api/system](https://node.evdev.my.id/api/system) setiap beberapa detik di latar belakang, sehingga begitu rute Cloudflare Tunnel (web node trpl) kembali mendapat respons dari Wings, ikon hati otomatis berubah hijau tanpa perlu memuat ulang halaman.

Untuk memastikan seluruh komponen jaringan dan manajemen server sudah berjalan stabil:

Uji Terminal Console WebSocket di Pterodactyl Panel
Buka salah satu server Minecraft Anda (Velocity atau PaperMC) melalui menu Servers di [https://panel.evdev.my.id](https://panel.evdev.my.id) dan periksa tampilan konsol maupun grafik penggunaan CPU/RAM.

Verifikasi: Log server tampil secara real-time tanpa pesan merah Websocket connection error atau Daemon offline.

Periksa Tampilan MOTD pada Minecraft Java dan Bedrock
Setelah seluruh opsi di bawah [ping-passthrough] pada velocity.toml diubah menjadi false, buka menu daftar server di Minecraft Java (play.evdev.my.id) maupun Bedrock (bedrock.evdev.my.id) lalu tekan Refresh.

Verifikasi: Teks MOTD (A Velocity Server) beserta jumlah pemain 0/500 langsung muncul di daftar server sebelum Anda menekan tombol masuk.

Pastikan Layanan wings dan playit Otomatis Menyala Saat Server Reboot
Jalankan pengecekan status autostart systemd di terminal server Ubuntu agar kedua layanan langsung aktif ketika laptop server menyala ulang:

Bash
systemctl is-enabled wings playit
Verifikasi: Terminal mencetak enabled pada kedua baris output.

sepertinya fitur ini saling bentrok, tolong hapus saja

Siklus berulang pada Discord #ubuntu-alert terjadi karena fitur Auto-Sleep / Wake-on-Connect (homelab-mc-hibernator) menjeda (pause) container TRPL Survival setelah 15 menit kosong, lalu langsung membangunkannya kembali dalam <100ms akibat probe koneksi berkala dari proxy Velocity atau Playit.gg. Selain memicu spam notifikasi setiap 15 menit, pembekuan proses Java (docker pause) juga membuat PaperMC mengalami lag spike dan memicu peringatan thread dump saat dibangunkan.   
image_871eac.png

Hentikan, Nonaktifkan, dan Hapus Service serta Skrip Auto-Sleep
Jalankan perintah berikut di terminal server Ubuntu untuk mematikan layanan systemd, menghapus unit service/timer beserta skripnya, dan memuat ulang konfigurasi systemd:

Bash
sudo systemctl stop 'homelab-mc-hibernator*' 2>/dev/null || true
sudo systemctl disable 'homelab-mc-hibernator*' 2>/dev/null || true
sudo rm -f /etc/systemd/system/homelab-mc-hibernator*
sudo rm -f /usr/local/bin/homelab-mc-hibernator*
sudo systemctl daemon-reload
sudo systemctl reset-failed
Verifikasi: Jalankan systemctl list-units --all | grep -i hibernat || echo "Service sudah terhapus" dan pastikan output mencetak Service sudah terhapus.

Pastikan Container PaperMC (TRPL Survival) Tidak Tertinggal dalam Status Paused
Apabila layanan dihapus tepat ketika server sedang dalam kondisi tidur (Auto-Sleep), container akan tetap membeku hingga dilepas secara manual:

Bash
docker unpause 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 2>/dev/null || true
docker ps --filter "name=9c4f24b6" --filter "name=f32b74ed" --format "table {{.Names}}\t{{.Status}}"
Verifikasi: Kolom STATUS pada kedua container (f32b74ed-cbe2-49fc-8e19-d5f192bb846e dan 9c4f24b6-2000-4ed1-82e4-d9a93460e8b9) menampilkan Up ... tanpa keterangan (Paused).

Periksa Sisa Referensi di Direktori Sistem dan Cron
Pastikan tidak ada tugas terjadwal (cron) atau skrip lain di /usr/local/bin/ yang masih memicu pesan Auto-Sleep maupun Wake-on-Connect:

Bash
grep -rnE 'hibernat|Wake-on-Connect|Auto-Sleep' /etc/cron* /usr/local/bin/ /etc/systemd/system/ 2>/dev/null || echo "Tidak ada sisa konfigurasi auto-sleep"
Verifikasi: Terminal menampilkan Tidak ada sisa konfigurasi auto-sleep, dan saluran Discord #ubuntu-alert berhenti menerima notifikasi tidur/bangun setiap 15 menit.

evankece325@evknz:~$ grep -rnE 'hibernat|Wake-on-Connect|Auto-Sleep' /etc/cron* /usr/local/bin/ /etc/systemd/system/ 2>/dev/null || echo "Tidak ada sisa konfigurasi auto-sleep"

/usr/local/bin/homelab-web-action-runner.py:70: msg = "Sinyal Wake-on-Connect dikirim & TRPL Survival dibangunkan."

/usr/local/bin/homelab-backup-config.sh:23: "/usr/local/bin/homelab-mc-hibernator.py"

/usr/local/bin/homelab-doctor:183: mc_state_txt = f"{C_YELLOW}TIDUR (Auto-Sleep){C_RESET}" if mc_paused else f"{C_GREEN}AKTIF (Awake){C_RESET}"

/usr/local/bin/homelab-mc-lag-profiler.py:157: "last_diagnosis": "Server dalam mode tidur (Auto-Sleep)",

/usr/local/bin/homelab-generate-docs.py:77: " - Minecraft `TRPL Survival` (`9c4f24b6-2000-4ed1-82e4-d9a93460e8b9`) + Velocity Proxy (`f32b74ed-cbe2-49fc-8e19-d5f192bb846e`) dengan Auto-Sleep & Auto-Profiler `spark`.\n\n"

/usr/local/bin/homelab-tune-mc.sh:24:systemctl stop homelab-mc-hibernator.service 2>/dev/null || true

/usr/local/bin/homelab-tune-mc.sh:118:systemctl start homelab-mc-hibernator.service

evankece325@evknz:~$

Layanan daemon dan skrip utama homelab-mc-hibernator sudah terhapus sehingga tidak ada lagi proses latar belakang yang menidurkan server, tetapi tiga skrip pemeliharaan di /usr/local/bin/ masih memanggil berkas yang sudah dihapus tersebut—terutama homelab-tune-mc.sh baris 118 (systemctl start homelab-mc-hibernator.service) yang akan memicu galat Unit not found saat skrip tuning dijalankan.

Bersihkan Referensi Mati pada Skrip Tuning, Backup, dan Generator Dokumen
Jalankan perintah berikut untuk mencadangkan ketiga skrip ke /tmp lalu menghapus referensi homelab-mc-hibernator dan Auto-Sleep dari homelab-tune-mc.sh, homelab-backup-config.sh, serta homelab-generate-docs.py:

Bash
sudo python3 - <<'PY'
from pathlib import Path
import shutil

tune_p = Path("/usr/local/bin/homelab-tune-mc.sh")
if tune_p.exists():
    shutil.copy2(tune_p, "/tmp/homelab-tune-mc.sh.bak")
    lines = [l for l in tune_p.read_text().splitlines() if "homelab-mc-hibernator" not in l]
    tune_p.write_text("\n".join(lines) + "\n")

backup_p = Path("/usr/local/bin/homelab-backup-config.sh")
if backup_p.exists():
    shutil.copy2(backup_p, "/tmp/homelab-backup-config.sh.bak")
    lines = [l for l in backup_p.read_text().splitlines() if "homelab-mc-hibernator.py" not in l]
    backup_p.write_text("\n".join(lines) + "\n")

docs_p = Path("/usr/local/bin/homelab-generate-docs.py")
if docs_p.exists():
    shutil.copy2(docs_p, "/tmp/homelab-generate-docs.py.bak")
    txt = docs_p.read_text().replace("dengan Auto-Sleep & Auto-Profiler", "dengan Auto-Profiler")
    docs_p.write_text(txt)

print("Skrip operasional berhasil dibersihkan.")
PY
Verifikasi: Terminal mencetak Skrip operasional berhasil dibersihkan. tanpa galat izin maupun sintaks.

Periksa Aksi Web pada homelab-web-action-runner.py
Dua skrip diagnostik (homelab-doctor dan homelab-mc-lag-profiler.py) hanya memuat label status cadangan jika container terdeteksi Paused, sehingga aman dibiarkan. Pastikan bagian aksi di homelab-web-action-runner.py tidak memanggil unit homelab-mc-hibernator.service:

Bash
sed -n '58,76p' /usr/local/bin/homelab-web-action-runner.py
Verifikasi: Potongan kode di sekitar baris 70 hanya menjalankan docker unpause atau mengirim pesan notifikasi tanpa memanggil systemctl start homelab-mc-hibernator.

Pastikan Tidak Ada Lagi Referensi Aktif di Direktori Sistem
Jalankan kembali pemindaian grep pada direktori sistem untuk memastikan hanya tiga baris status pasif di homelab-doctor, homelab-mc-lag-profiler.py, dan homelab-web-action-runner.py yang tersisa:

Bash
grep -rnE 'hibernat|Wake-on-Connect|Auto-Sleep' /etc/cron* /usr/local/bin/ /etc/systemd/system/ 2>/dev/null
Verifikasi: Output tidak lagi menampilkan homelab-tune-mc.sh, homelab-backup-config.sh, maupun homelab-generate-docs.py, dan tidak ada unit service hibernator di /etc/systemd/system/.

evankece325@evknz:~$ sed -n '58,76p' /usr/local/bin/homelab-web-action-runner.py

except Exception:

return



req_id = str(req.get("id", ""))

action = str(req.get("action", "")).strip()

ok = True

msg = "Selesai."



if action == "wake_mc":

with open("/var/run/homelab-mc-wake", "w", encoding="utf-8") as f:

f.write("1")

subprocess.run(["docker", "unpause", PAPER_CID], capture_output=True, check=False)

msg = "Sinyal Wake-on-Connect dikirim & TRPL Survival dibangunkan."

elif action == "save_mc":

subprocess.run(["docker", "unpause", PAPER_CID], capture_output=True, check=False)

time.sleep(1)

out = send_rcon("save-all")

msg = f"World disimpan: {out}"

elif action == "backup_now":

evankece325@evknz:~$

Potongan kode di homelab-web-action-runner.py tersebut aman dan tidak memanggil layanan homelab-mc-hibernator.service—aksi wake_mc hanya menulis berkas penanda /var/run/homelab-mc-wake serta menjalankan docker unpause jika tombol wake di dashboard web ditekan secara manual, sehingga tidak akan memicu siklus tidur otomatis lagi.

Bersihkan Sisa Berkas Penanda dan Pastikan Referensi Skrip Sudah Terhapus
Hapus berkas penanda /var/run/homelab-mc-wake jika masih tersisa di memori, lalu pastikan perintah pembersihan skrip pada langkah sebelumnya sudah menghapus referensi homelab-mc-hibernator di homelab-tune-mc.sh dan homelab-backup-config.sh:

Bash
sudo rm -f /var/run/homelab-mc-wake
grep -rnE 'hibernat|Auto-Sleep' /etc/cron* /usr/local/bin/ /etc/systemd/system/ 2>/dev/null
(Jika homelab-tune-mc.sh atau homelab-backup-config.sh masih muncul pada hasil grep karena belum dibersihkan, jalankan ulang blok perintah python3 dari balasan sebelumnya agar skrip tuning tidak menampilkan galat Unit not found saat dijalankan.)

Verifikasi: Output grep hanya menyisakan label status pasif pada homelab-doctor dan homelab-mc-lag-profiler.py, tanpa unit service di /etc/systemd/system/.

Pastikan Layanan Jaringan dan Container Minecraft Berjalan Stabil
Periksa kembali status wings, playit, serta kedua container Minecraft untuk memastikan server terus aktif tanpa jeda:

Bash
systemctl is-active wings playit && docker ps --filter "name=9c4f24b6" --filter "name=f32b74ed" --format "table {{.Names}}\t{{.Status}}"
Verifikasi: Terminal mencetak active pada wings dan playit, kedua container berstatus Up ... tanpa keterangan (Paused), serta saluran Discord #ubuntu-alert tidak lagi menerima notifikasi Auto-Sleep maupun Wake-on-Connect.

sekarang aku ingin membuat proyek baru. ini hanya gambaran kasarnya saja jadi jangan langsung dibuat. aku ingin website yang dapat mengupdate plugin otomatis ketika saya memasukkan file .rar atau .zip yang berisi folder mod client minecraft atau folder plugin server minecraft.

Konsep ini menyelesaikan masalah paling krusial dalam pengelolaan server maupun modpack Minecraft: memperbarui file .jar secara massal tanpa meninggalkan sisa versi lama dan memastikan setiap file mendarat di direktori yang tepat. Secara arsitektur, alur kerja website ini bisa dibagi menjadi dua jalur utama berdasarkan isi arsip .zip atau .rar yang diunggah, yakni pembaruan otomatis plugin ke direktori server (PaperMC maupun proxy Velocity) serta sinkronisasi daftar mod client agar pemain selalu memakai versi yang seragam.

Agar sistemnya benar-benar cerdas dan tidak sekadar mengekstrak file secara membabi buta, ada beberapa mekanisme inti yang perlu dirancang di balik layar:

Identifikasi Metadata Internal .jar (Anti-Duplikat): Nama file plugin atau mod hampir selalu berubah setiap rilis baru (misalnya dari ViaVersion-5.0.0.jar menjadi ViaVersion-5.1.0.jar), sehingga metode overwrite biasa akan menyisakan dua versi sekaligus dan memicu crash. Karena .jar pada dasarnya adalah arsip ZIP, backend dapat membaca berkas identitas di dalamnya (plugin.yml, paper-plugin.yml, velocity-plugin.json, fabric.mod.json, atau neoforge.mods.toml) untuk mencocokkan nama/ID asli, menghapus file versi lamanya secara otomatis, lalu menempatkan versi terbarunya.

Pemisahan Tujuan Otomatis (Smart Routing): Berbekal pembacaan metadata di atas, sistem otomatis mengenali mana file milik proxy Velocity, mana milik server backend PaperMC, dan mana yang merupakan mod client, meskipun semuanya digabung dalam satu file .rar atau .zip.

Ekstraksi Aman & Integrasi Pterodactyl: Di sisi server Linux, dukungan format .rar membutuhkan paket ekstraktor seperti unrar atau 7z di balik layar (disertai filter keamanan anti-Zip Slip). Untuk memindahkan file ke volume server, backend bisa berkomunikasi lewat Pterodactyl Client API atau menulis langsung ke direktori volume dengan penyesuaian kepemilikan file (pterodactyl:pterodactyl) agar tidak terjadi galat izin baca/tulis.

Pratinjau Perubahan (Diff Preview) & Cadangan Otomatis: Sebelum file benar-benar ditimpa, antarmuka web menampilkan daftar status (Baru, Update vX → vY, atau Sudah Terbaru) sekaligus membuat snapshot cadangan .jar lama untuk fitur one-click rollback. Mengingat mengganti .jar saat server menyala berisiko merusak kelas memori JVM, website juga dapat memicu graceful restart ke server terkait melalui API setelah proses pembaruan selesai.

Portal Sinkronisasi Mod Client: Khusus untuk unggahan folder mods client, website dapat menghitung checksum (SHA-256) tiap file untuk menghasilkan changelog otomatis serta menyediakan paket unduhan siap pakai (atau manifest pembaruan yang ramah untuk Prism Launcher) agar pemain tidak perlu memilah mod secara manual.

Untuk tahap perancangan awalnya nanti, apakah kamu ingin website ini difokuskan terlebih dahulu untuk mengotomatiskan pembaruan plugin ke server Pterodactyl (Velocity & PaperMC), atau langsung digabung dengan portal sinkronisasi mod client untuk para pemain?

saya tidak ingin mengintergrasi ke panel pterdactyl, tapi saya ingin membantu pemain untuk mendownload secara instant jika ada salah satu mod/plugin yang sudah update. jadi pada saat saya mengupload file .zip atau .rar, sistem akan mengenali atau membaca isi plugin tersebut, lalu mencari file serupa di web penyedia, lalu website akan mengunduhkan untuk kita dan dijadikan satu dalam satu file .zip atau .rar

Konsepnya menjadi jauh lebih bersih dan fokus karena berdiri sebagai web aggregator & auto-updater mandiri tanpa menyentuh server Pterodactyl. Alurnya bekerja layaknya package manager berbasis web: Anda cukup mengunggah arsip modpack/plugin lama, sistem mendeteksi dan menarik versi terbarunya langsung dari penyedia resmi, lalu membungkus ulang hasilnya agar Anda maupun pemain bisa langsung mengunduhnya dalam satu klik.

Agar proses pencarian dan pengunduhan otomatisnya akurat (tidak salah mengunduh versi atau tertukar mod yang namanya mirip), rancangan sistemnya bertumpu pada empat tahapan utama:

Deteksi Otomatis via Hash Fingerprint (Bukan Sekadar Nama File):

Modrinth & CurseForge Hash Lookup: Saat arsip .zip atau .rar diekstrak di backend, sistem menghitung nilai hash (SHA-1/SHA-512 dan Murmur2) dari setiap file .jar. API Modrinth dan CurseForge mendukung pencarian massal berbasis hash, sehingga sistem langsung tahu ID proyek asli dari setiap .jar secara presisi beserta daftar versi terbarunya.

Fallback Metadata & Provider Lain: Jika suatu .jar tidak ditemukan lewat hash (misalnya plugin khusus Paper/Velocity yang hanya dirilis di Hangar atau GitHub Releases), sistem membaca metadata internal di dalam .jar (plugin.yml, paper-plugin.yml, velocity-plugin.json, fabric.mod.json) untuk mencocokkan nama dan repositorinya.

Penguncian Versi Minecraft & Loader Tujuan:

Sebelum sistem mengunduh versi terbaru, perlu ada filter Target Versi Minecraft (misalnya otomatis mengikuti versi mayoritas .jar di dalam arsip atau dipilih manual lewat dropdown) dan Loader (Fabric, NeoForge, Forge, Paper, atau Velocity). Ini mencegah sistem mengunduh update mod untuk MC versi lain yang justru membuat client pemain crash.

Dua Opsi Unduhan Instan untuk Pemain:

Full Pack Archive (.zip): Menggabungkan seluruh mod/plugin (yang baru diunduh maupun yang memang sudah versi terbaru) menjadi satu file .zip siap pakai. (Catatan teknis: meskipun input unggahan mendukung .rar dan .zip, format keluaran sangat disarankan .zip karena terbuka langsung di semua OS tanpa aplikasi tambahan dan bisa langsung di-drag-and-drop ke Prism Launcher.)

Delta / Update-Only Pack (.zip): Opsi tambahan agar pemain tidak perlu mengunduh ulang ratusan megabyte mod lama—sistem hanya membungkus file-file yang benar-benar mengalami kenaikan versi beserta daftar changelog (Mod A: v1.2 → v1.4).

Penanganan File yang Tidak Tersedia di API Publik:

Terkadang ada mod/plugin privat atau dari situs pihak ketiga yang tidak memiliki API unduhan langsung. Sistem akan menandainya di layar pratinjau sebagai Dipertahankan (Versi Asli) dan tetap memasukkannya kembali ke dalam arsip akhir sehingga tidak ada mod yang hilang saat pemain mengunduh paket lengkapnya.

Untuk merancang alur halaman utamanya nanti, apakah website ini akan dibagi menjadi halaman publik khusus pemain (yang menampilkan rilis terbaru untuk langsung diunduh) dan halaman admin terproteksi untuk tempat Anda mengunggah arsip pembaruan, atau cukup satu antarmuka alat langsung tanpa sistem login?

jika ditambahkan seperti ini gimana, jadi nanti website akan menampilkan plugin yang ada update dan ada tombol unduh, jika tidak ada update maka tetap tampil di webnya. jadi sistemnya, website akan mengscan mod/plugin apa saja yang terdapat di file .zip/.rar tersebut, lalu menampilkan di website seluruh list mod/plugin yang terdeteksi. jika ada yang tidak dikenali, maka akan tampil sebagai tidak dikenal lengkap dengan nama file nya. lalu pengguna diberikan pilihan, ingin mendownload dalam 1 kali click atau mendownload satu-satu langsung pada tombol downloadnya

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 59 dari 151
FILE-INI          : part_059_dari_151.md
KATA-GLOBAL       : #233,330 s.d. #237,407 dari 650,101 kata
SHA256-ISI        : 378b5377f6be
ID-KELUAR         : [BATAS-059]  --> cocokkan dengan ID-MASUK di awal part_060_dari_151.md
BERLANJUT-KE      : part_060_dari_151.md (dimulai di kata global #237,408)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... diberikan pilihan, ingin mendownload dalam 1 kali click atau mendownload satu-satu langsung pada tombol downloadnya"
AWAL-BAGIAN-BARU  : "Alur ini membuat pengalaman pengguna jauh lebih transparan dan hemat kuota, karena pemain yang hanya ..."
=============================================================== -->
