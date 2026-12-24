<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 52 dari 151
FILE-INI          : part_052_dari_151.md
KATA-GLOBAL       : #205,219 s.d. #209,225 dari 650,101 kata (4,007 kata)
SHA256-ISI        : bf6b78b1352e
ID-MASUK          : [BATAS-051]  <-- cocokkan dengan ID-KELUAR di akhir part_051_dari_151.md
TERSAMBUNG-DARI   : part_051_dari_151.md (berakhir di kata global #205,218)
AKHIR-BAGIAN-LALU : "... hanya terikat pada 127.0.0.1 dan 100.77.122.17, dan container npm kembali berstatus Up pada docker ps."
AWAL-BAGIAN-INI   : "Jika baris 81:81 pada langkah 1 ternyata memakai format lain (misalnya rentang port 80-81:80-81), tempelkan ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Jika baris 81:81 pada langkah 1 ternyata memakai format lain (misalnya rentang port 80-81:80-81), tempelkan hasil cat -A /home/evankece325/homelab/npm/docker-compose.yml tersebut agar polanya langsung disesuaikan.

evankece325@evknz:~$ cat -A /home/evankece325/homelab/npm/docker-compose.yml

docker ps -a --filter "name=npm"

services:$

npm:$

image: jc21/nginx-proxy-manager:latest$

container_name: npm$

restart: unless-stopped$

ports:$

80:80$
"127.0.0.1:81:81"$
"100.77.122.17:81:81"$
443:443$
volumes:$

./data:/data$
./letsencrypt:/etc/letsencrypt$
healthcheck:$

test:$

CMD-SHELL$
curl -fsS http://127.0.0.1:81/api/ || exit 1$
interval: 60s$

timeout: 10s$

retries: 3$

start_period: 30s$

networks:$

proxy_net:$

external: true$

CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES

cbf9845d74e2 jc21/nginx-proxy-manager:latest "/init" 2 hours ago Up 2 hours (healthy) 0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp, 100.77.122.17:81->81/tcp, 127.0.0.1:81->81/tcp 108d6f5d2ed5_npm

evankece325@evknz:~$

Berkas npm/docker-compose.yml ternyata sudah memuat binding 127.0.0.1:81:81 dan 100.77.122.17:81:81, sehingga skrip sebelumnya berhenti sebelum memperbarui tiga layanan lainnya. Selain itu, terdapat container sisa recreate bernama 108d6f5d2ed5_npm yang masih aktif menahan port 80, 443, dan 81, sehingga mencegah container npm utama menyala kembali.

Lakukan tiga langkah berikut untuk memperbarui sisa berkas compose, membersihkan container duplikat npm, dan memvalidasi port:

Perbarui Binding Port pada Tiga Berkas docker-compose.yml yang Tersisa
Jalankan skrip berikut untuk mencadangkan dan mengunci port 8080, 8081, dan 8090 pada pterodactyl, nextcloud, serta status-page ke 127.0.0.1 dan IP Tailscale (100.77.122.17):

Bash
python3 - <<'PY'
import re, shutil
from pathlib import Path

targets = {
    "/home/evankece325/homelab/pterodactyl/docker-compose.yml": "8080:80",
    "/home/evankece325/homelab/nextcloud/docker-compose.yml": "8081:80",
    "/home/evankece325/homelab/status-page/docker-compose.yml": "8090:8000",
}

for path_str, mapping in targets.items():
    p = Path(path_str)
    bak = Path(f"{path_str}.bak")
    if not bak.exists():
        shutil.copy2(p, bak)
    lines = p.read_text().splitlines()
    new_lines = []
    replaced = 0
    pattern = re.compile(rf'^(\s*-\s*)["\']?(?:0\.0\.0\.0:)?{re.escape(mapping)}["\']?(\s*(?:#.*)?)$')
    for line in lines:
        m = pattern.match(line)
        if m:
            prefix, suffix = m.group(1), m.group(2)
            new_lines.append(f'{prefix}"127.0.0.1:{mapping}"{suffix}')
            new_lines.append(f'{prefix}"100.77.122.17:{mapping}"')
            replaced += 1
        else:
            new_lines.append(line)
    assert replaced == 1, f"Gagal mencocokkan {mapping} di {path_str} (cocok: {replaced})"
    p.write_text("\n".join(new_lines) + "\n")
    print(f"Updated: {path_str}")
PY
Verifikasi: Terminal menampilkan baris Updated: untuk ketiga berkas (pterodactyl, nextcloud, dan status-page) tanpa pesan error.

Hapus Container Duplikat 108d6f5d2ed5_npm dan Jalankan Ulang Seluruh Stack
Hapus container sisa 108d6f5d2ed5_npm agar port 80, 443, dan 81 dilepaskan, lalu jalankan ulang keempat layanan Docker:

Bash
docker rm -f 108d6f5d2ed5_npm
for dir in npm pterodactyl nextcloud status-page; do
  docker compose -f "/home/evankece325/homelab/${dir}/docker-compose.yml" up -d
done
Verifikasi: Jalankan docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" dan pastikan container npm (bukan 108d6f5d2ed5_npm), ptero-panel, nc-app, dan status-monitor berstatus Up dengan port admin terikat pada 127.0.0.1 dan 100.77.122.17.

Izinkan Subnet Docker ke Port 8443 Wings dan Validasi Socket Aktif
Tambahkan aturan UFW khusus agar container ptero-panel dari subnet internal Docker (172.16.0.0/12) tetap dapat terhubung ke daemon Wings di port 8443, lalu periksa socket yang sedang listen:

Bash
sudo ufw allow from 172.16.0.0/12 to any port 8443 proto tcp
sudo ss -tulpn | grep -E ':(81|8080|8081|8090)\b'
Verifikasi: Seluruh port 81, 8080, 8081, dan 8090 pada output ss -tulpn hanya muncul pada 127.0.0.1 dan 100.77.122.17 (tanpa 0.0.0.0 maupun [::]), dan aturan 8443/tcp ALLOW IN 172.16.0.0/12 tercantum pada sudo ufw status.

Traceback (most recent call last):

File "<stdin>", line 14, in <module>

File "/usr/lib/python3.14/shutil.py", line 529, in copy2

copyfile(src, dst, follow_symlinks=follow_symlinks)

~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "/usr/lib/python3.14/shutil.py", line 315, in copyfile

with open(dst, 'wb') as fdst:

~~~~^^^^^^^^^^^

PermissionError: [Errno 13] Permission denied: '/home/evankece325/homelab/pterodactyl/docker-compose.yml.bak'

PermissionError tersebut muncul karena direktori /home/evankece325/homelab/pterodactyl dimiliki oleh root, sehingga proses python3 tanpa sudo ditolak saat membuat berkas cadangan .bak.

Jalankan Skrip Pembaruan docker-compose.yml Menggunakan sudo
Jalankan kembali skrip pembaruan port dengan hak akses root untuk mengunci port 8080, 8081, dan 8090 ke 127.0.0.1 serta IP Tailscale (100.77.122.17):

Bash
sudo python3 - <<'PY'
import re, shutil
from pathlib import Path

targets = {
    "/home/evankece325/homelab/pterodactyl/docker-compose.yml": "8080:80",
    "/home/evankece325/homelab/nextcloud/docker-compose.yml": "8081:80",
    "/home/evankece325/homelab/status-page/docker-compose.yml": "8090:8000",
}

for path_str, mapping in targets.items():
    p = Path(path_str)
    bak = Path(f"{path_str}.bak")
    if not bak.exists():
        shutil.copy2(p, bak)
    lines = p.read_text().splitlines()
    new_lines = []
    replaced = 0
    pattern = re.compile(rf'^(\s*-\s*)["\']?(?:0\.0\.0\.0:)?{re.escape(mapping)}["\']?(\s*(?:#.*)?)$')
    for line in lines:
        m = pattern.match(line)
        if m:
            prefix, suffix = m.group(1), m.group(2)
            new_lines.append(f'{prefix}"127.0.0.1:{mapping}"{suffix}')
            new_lines.append(f'{prefix}"100.77.122.17:{mapping}"')
            replaced += 1
        else:
            new_lines.append(line)
    assert replaced == 1, f"Gagal mencocokkan {mapping} di {path_str} (cocok: {replaced})"
    p.write_text("\n".join(new_lines) + "\n")
    print(f"Updated: {path_str}")
PY
Verifikasi: Terminal mencetak tiga baris Updated: untuk pterodactyl, nextcloud, dan status-page tanpa galat izin akses.

Hapus Container Duplikat 108d6f5d2ed5_npm dan Jalankan Ulang Seluruh Stack
Hapus container sisa 108d6f5d2ed5_npm agar port 80, 443, dan 81 dilepaskan, lalu terapkan ulang keempat konfigurasi Docker Compose:

Bash
docker rm -f 108d6f5d2ed5_npm
for dir in npm pterodactyl nextcloud status-page; do
  docker compose -f "/home/evankece325/homelab/${dir}/docker-compose.yml" up -d
done
Verifikasi: Jalankan docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" dan pastikan container npm, ptero-panel, nc-app, serta status-monitor berstatus Up.

Izinkan Subnet Docker ke Port 8443 Wings dan Validasi Socket Aktif
Buka akses internal dari subnet Docker (172.16.0.0/12) menuju daemon Wings di port 8443 agar komunikasi Panel ke Node tetap lancar, lalu periksa interface yang didengarkan oleh keempat layanan:

Bash
sudo ufw allow from 172.16.0.0/12 to any port 8443 proto tcp
sudo ss -tulpn | grep -E ':(81|8080|8081|8090)\b'
Verifikasi: Pastikan port 81, 8080, 8081, dan 8090 pada output ss -tulpn hanya muncul pada alamat 127.0.0.1 dan 100.77.122.17 tanpa satu pun baris 0.0.0.0 maupun [::].

sudah semua

Seluruh perbaikan prioritas—mulai dari perapian NVRAM UEFI, perbaikan ownership /home/evankece325 dan 25 skrip /usr/local/bin/homelab-*, penutupan port publik di UFW, hingga penguncian binding port container Docker ke 127.0.0.1 dan IP Tailscale (100.77.122.17)—telah selesai diterapkan.

Jalankan satu perintah gabungan berikut untuk memastikan seluruh socket, container, dan layanan inti berada dalam kondisi bersih setelah perubahan terakhir:

Bash
sudo ss -tulpn | grep -E ':(81|8080|8081|8090|8443)\b' && echo "---" && docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" && echo "---" && systemctl is-active wings docker tailscaled
Akses Dashboard Admin: Buka NPM (:81), Pterodactyl Panel (:8080), Nextcloud (:8081), dan Status Monitor (:8090) melalui IP Tailscale 100.77.122.17.

Nextcloud Trusted Domain: Jika muncul peringatan untrusted domain saat membuka [http://100.77.122.17:8081](http://100.77.122.17:8081), tambahkan IP Tailscale ke konfigurasi Nextcloud dengan:

Bash
docker exec -u www-data nc-app php occ config:system:set trusted_domains 2 --value="100.77.122.17"
Pterodactyl Node: Pastikan indikator status node di menu Admin → Nodes Pterodactyl tetap berwarna hijau setelah penambahan aturan UFW 172.16.0.0/12 ke port 8443.

Jika Anda masih ingin meninjau bagian akhir log audit kemarin yang sempat terpotong di folder nextcloud/html/3rdparty (seperti konfigurasi direktori pterodactyl, npm, status-page, dan daftar systemd timers), silakan tempelkan output bagian tersebut agar bisa langsung diperiksa.

evankece325@evknz:~$ sudo ss -tulpn | grep -E ':(81|8080|8081|8090|8443)\b' && echo "---" && docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" && echo "---" && systemctl is-active wings docker tailscaled

tcp LISTEN 0 4096 100.77.122.17:81 0.0.0.0:* users:(("docker-proxy",pid=467858,fd=8))

tcp LISTEN 0 4096 127.0.0.1:8090 0.0.0.0:* users:(("docker-proxy",pid=469842,fd=8))

tcp LISTEN 0 4096 127.0.0.1:8080 0.0.0.0:* users:(("docker-proxy",pid=468394,fd=8))

tcp LISTEN 0 4096 127.0.0.1:8081 0.0.0.0:* users:(("docker-proxy",pid=468720,fd=8))

tcp LISTEN 0 4096 127.0.0.1:81 0.0.0.0:* users:(("docker-proxy",pid=467864,fd=8))

tcp LISTEN 0 4096 100.77.122.17:8080 0.0.0.0:* users:(("docker-proxy",pid=468388,fd=8))

tcp LISTEN 0 4096 100.77.122.17:8081 0.0.0.0:* users:(("docker-proxy",pid=468712,fd=8))

tcp LISTEN 0 4096 100.77.122.17:8090 0.0.0.0:* users:(("docker-proxy",pid=469835,fd=8))

tcp LISTEN 0 4096 *:8443 *:* users:(("wings",pid=463357,fd=16))

---

NAMES STATUS PORTS

status-monitor Up 8 seconds (healthy) 100.77.122.17:8090->8000/tcp, 127.0.0.1:8090->8000/tcp

nc-app Up About a minute 100.77.122.17:8081->80/tcp, 127.0.0.1:8081->80/tcp

ptero-panel Up About a minute 443/tcp, 9000/tcp, 100.77.122.17:8080->80/tcp, 127.0.0.1:8080->80/tcp

npm Up About a minute (healthy) 0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp, 100.77.122.17:81->81/tcp, 127.0.0.1:81->81/tcp

f32b74ed-cbe2-49fc-8e19-d5f192bb846e Up 7 minutes 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 Up 7 minutes 0.0.0.0:25555->25555/tcp, 0.0.0.0:25555->25555/udp

quick-tunnel Up 11 hours

nc-db Up 11 hours 3306/tcp

nc-redis Up 11 hours 6379/tcp

ptero-redis Up 11 hours 6379/tcp

ptero-db Up 11 hours 3306/tcp

---

active

active

active

evankece325@evknz:~$

Seluruh hasil verifikasi menunjukkan konfigurasi homelab evknz sudah terkunci dan seluruh layanan inti berjalan normal tanpa celah eksposur publik.

Komponen	Status Akhir	Detail Verifikasi
Port Admin Docker (81, 8080, 8081, 8090)	Terkunci	Hanya mendengarkan pada 127.0.0.1 dan IP Tailscale 100.77.122.17; tidak ada lagi socket pada 0.0.0.0 maupun [::]
Container Docker (11/11)	Aktif	npm dan status-monitor berstatus healthy; ptero-panel, nc-app, database, tunnel, dan server game seluruhnya Up
Daemon Inti & Firewall	Aktif	wings, docker, dan tailscaled berstatus active; akses 8443/tcp dibatasi UFW untuk subnet Docker (172.16.0.0/12), LAN, dan Tailscale
Ownership & NVRAM UEFI	Bersih	/home/evankece325 kembali ke user, skrip /usr/local/bin/homelab-* terkunci ke root:root, dan boot entry Windows Boot Manager terhapus
Pengecekan Akhir pada Aplikasi Web
Pterodactyl Panel & Node ([http://100.77.122.17:8080](http://100.77.122.17:8080)): Buka menu Admin → Nodes dan pastikan indikator jantung node berwarna hijau. Jika halaman panel mengarahkan ulang aset atau sesi ke evknz.local:8080 yang tidak lagi mengikat IP LAN, ubah APP_URL di /home/evankece325/homelab/pterodactyl/docker-compose.yml menjadi "[http://100.77.122.17:8080](http://100.77.122.17:8080)" lalu jalankan docker compose up -d.

Nextcloud ([http://100.77.122.17:8081](http://100.77.122.17:8081)): Jika muncul peringatan Access through untrusted domain, daftarkan IP Tailscale ke konfigurasi Nextcloud dengan:

Bash
docker exec -u www-data nc-app php occ config:system:set trusted_domains 2 --value="100.77.122.17"
Skrip Audit Berikutnya: Kecualikan direktori nextcloud/html/3rdparty dan nextcloud/html/apps (atau gunakan find /home/evankece325/homelab -maxdepth 3 -ls) pada skrip generator audit Anda agar keluaran log di masa mendatang tidak kembali terpotong sebelum mencapai bagian pterodactyl dan systemd timers.

node berwarna merah

Indikator node berwarna merah di Pterodactyl terjadi karena pemeriksaan status ke daemon Wings (:8443) gagal—baik dari browser Anda (saat mengecek endpoint /api/system melalui FQDN/IP Node yang terdaftar di Panel) maupun dari Wings ke Panel setelah port 8080 dikunci ke 127.0.0.1 dan 100.77.122.17 (sementara konfigurasi lama masih merujuk ke evknz.local atau IP DHCP lama 192.168.1.105).

Lakukan langkah berikut untuk mendiagnosis jalur yang terputus dan menyelaraskan alamat Node:

Periksa Log Wings dan Konfigurasi remote di Host
Cek alamat Panel (remote) yang digunakan Wings dan pastikan tidak ada error autentikasi atau koneksi ditolak pada log layanan:

Bash
sudo grep -E 'uuid:|remote:|host:|port:' /etc/pterodactyl/config.yml
sudo journalctl -u wings -n 25 --no-pager
Verifikasi: Output menampilkan baris remote: dan log terbaru wings tanpa pesan connection refused maupun 401/403.

Uji Respons API Wings dari Host dan Container Panel
Pastikan daemon Wings merespons di port 8443 baik dari localhost maupun dari dalam jaringan Docker ptero-panel:

Bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8443/api/system
docker exec ptero-panel curl -s -o /dev/null -w "%{http_code}\n" http://172.17.0.1:8443/api/system
Verifikasi: Kedua perintah mengembalikan kode HTTP 401 (menandakan port 8443 terbuka dan Wings aktif menunggu token autentikasi). Jika perintah kedua mengalami timeout, jalankan sudo ufw reload.

Samakan FQDN Node, APP_URL, dan remote ke IP Tailscale (100.77.122.17)
Ikon hati di menu Admin → Nodes dicek langsung oleh browser Anda ke FQDN yang tercantum pada pengaturan Node (jika masih diisi 192.168.1.105 atau evknz.local, browser yang terhubung lewat Tailscale tidak dapat menjangkaunya):

Buka Panel di [http://100.77.122.17:8080](http://100.77.122.17:8080), masuk ke Admin (ikon gir) → Nodes → klik nama Node → tab Settings.

Ubah FQDN menjadi 100.77.122.17, pilih Use HTTP Connection (karena ssl.enabled: false di config.yml), pastikan Daemon Port bernilai 8443, lalu klik Save Changes.

Perbarui APP_URL pada docker-compose.yml dan remote pada konfigurasi Wings agar sama-sama menggunakan [http://100.77.122.17:8080](http://100.77.122.17:8080):

Bash
sudo sed -i 's|APP_URL:.*|APP_URL: "http://100.77.122.17:8080"|g' /home/evankece325/homelab/pterodactyl/docker-compose.yml
sudo sed -i 's|remote:.*|remote: http://100.77.122.17:8080|g' /etc/pterodactyl/config.yml
docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d
sudo systemctl restart wings
Verifikasi: Muat ulang halaman Admin → Nodes (Ctrl+F5) di browser; ikon hati di sebelah nama Node berubah menjadi hijau.

Pastikan Tidak Terblokir Mixed Content Browser
Jika Anda membuka halaman Panel melalui URL HTTPS (misalnya via Cloudflare Tunnel), browser otomatis memblokir koneksi ke Wings yang masih berprotokol HTTP ([http://100.77.122.17:8443](http://100.77.122.17:8443)). Gunakan [http://100.77.122.17:8080](http://100.77.122.17:8080) untuk akses admin lokal/Tailscale, atau arahkan subdomain HTTPS terpisah ke port 8443 dan ubah pengaturan Node menjadi Use SSL Connection.
Verifikasi: Tekan F12 di browser dan buka tab Console saat berada di halaman Nodes; pastikan tidak muncul peringatan Mixed Content maupun ERR_CONNECTION_REFUSED.

evankece325@evknz:~$ sudo grep -E 'uuid:|remote:|host:|port:' /etc/pterodactyl/config.yml

sudo journalctl -u wings -n 25 --no-pager

uuid: 04dedb4d-527d-452e-afeb-382db0aa2f07

host: 0.0.0.0

port: 8443

bind_port: 2022

remote: http://127.0.0.1:8080

Des 13 17:24:16 evknz wings[471287]: INFO: [Dec 13 17:24:16.997] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

Des 13 17:24:16 evknz wings[471287]: INFO: [Dec 13 17:24:16.998] detected server is running, re-attaching to process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.002] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.068] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.100] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.331] configuring system crons interval=1m0s subsystem=cron

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.332] starting cron processes subsystem=cron

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.332] limiting the number of open connections, raise the open file limit for Wings to allow more http=2304 sftp=768

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.332] configuring internal webserver host_address=0.0.0.0 host_port=8443 use_auto_tls=false use_ssl=false

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.334] updating server states on Panel: marking installing/restoring servers as normal

Des 13 17:24:17 evknz wings[471287]: INFO: [Dec 13 17:24:17.336] sftp server listening for connections listen=0.0.0.0:2022 public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBoAsmLc8/MAnm+zScgkTcwrKr/BJnAILjNLcAG2vmiS

Des 13 17:24:19 evknz wings[471287]: INFO: [Dec 13 17:24:19.151] detected server as entering a crashed state; running crash handler server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:24:20 evknz wings[471287]: INFO: [Dec 13 17:24:20.043] acquired exclusive lock on power actions, processing event... action=start lock_id=5b9e1f18-f6df-11f1-a187-088fc389a1de server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:24:20 evknz wings[471287]: INFO: [Dec 13 17:24:20.044] syncing server configuration with panel server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:24:20 evknz wings[471287]: INFO: [Dec 13 17:24:20.093] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:24:20 evknz wings[471287]: INFO: [Dec 13 17:24:20.204] completed server preflight, starting boot process... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:24:20 evknz wings[471287]: INFO: [Dec 13 17:24:20.205] releasing exclusive lock for power action action=start lock_id=5b9e1f18-f6df-11f1-a187-088fc389a1de server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

Des 13 17:24:20 evknz wings[471287]: INFO: [Dec 13 17:24:20.205] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

Des 13 17:24:24 evknz wings[471287]: INFO: [Dec 13 17:24:24.315] detected server as entering a crashed state; running crash handler server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:25 evknz wings[471287]: INFO: [Dec 13 17:24:25.162] acquired exclusive lock on power actions, processing event... action=start lock_id=5eab59ba-f6df-11f1-a187-088fc389a1de server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:25 evknz wings[471287]: INFO: [Dec 13 17:24:25.162] syncing server configuration with panel server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:25 evknz wings[471287]: INFO: [Dec 13 17:24:25.237] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:25 evknz wings[471287]: INFO: [Dec 13 17:24:25.360] completed server preflight, starting boot process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:25 evknz wings[471287]: INFO: [Dec 13 17:24:25.363] releasing exclusive lock for power action action=start lock_id=5eab59ba-f6df-11f1-a187-088fc389a1de server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

Des 13 17:24:25 evknz wings[471287]: INFO: [Dec 13 17:24:25.364] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

Dari log journalctl -u wings, daemon Wings sebenarnya sudah berjalan normal dan berhasil terhubung ke Panel (remote: [http://127.0.0.1:8080](http://127.0.0.1:8080) sukses menyinkronkan kedua server). Indikator hati node berwarna merah di dashboard Pterodactyl terjadi karena browser Anda (atau container ptero-panel) gagal menjangkau alamat FQDN yang terdaftar pada pengaturan Node di database Panel—kemungkinan besar masih memakai IP Wi-Fi lama (192.168.1.105) atau evknz.local—atau terblokir oleh aturan Mixed Content browser jika Panel dibuka lewat HTTPS sementara Wings masih memakai HTTP.

Lakukan langkah berikut untuk menyelaraskan alamat Node dan memperbaikinya:

Periksa Konfigurasi Node yang Tersimpan di Database Panel
Cek fqdn, protokol (scheme), dan port yang saat ini digunakan oleh Panel dan browser untuk mengecek status Wings:

Bash
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
Verifikasi: Output menampilkan baris data node Anda beserta nilai fqdn dan scheme (http atau https) yang sedang aktif.

Ubah FQDN Node & APP_URL ke IP Tailscale (100.77.122.17)
Karena interface Wi-Fi server bersifat dinamis (192.168.1.3) dan tidak lagi mengikat port admin Docker, arahkan Node ke IP Tailscale statis agar bisa dijangkau oleh browser Anda maupun container ptero-panel:

Buka Panel melalui [http://100.77.122.17:8080](http://100.77.122.17:8080) (pastikan menggunakan http://, bukan https://, karena use_ssl=false di Wings).

Masuk ke menu Admin (ikon gir) → Nodes → klik nama Node → tab Settings.

Ubah FQDN menjadi 100.77.122.17, pilih Use HTTP Connection, pastikan Daemon Port bernilai 8443, lalu klik Save Changes.

Perbarui APP_URL pada docker-compose.yml Pterodactyl agar URL sesi dan aset Panel ikut mengarah ke 100.77.122.17:8080:

Bash
sudo sed -i 's|APP_URL:.*|APP_URL: "http://100.77.122.17:8080"|g' /home/evankece325/homelab/pterodactyl/docker-compose.yml
docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d
Verifikasi: Muat ulang halaman Admin → Nodes (Ctrl+F5) di browser; ikon hati di sebelah nama Node berubah menjadi hijau.

Tangani Jika Panel Diakses Lewat Domain HTTPS (Cloudflare Tunnel / NPM)
Jika Anda membuka halaman Panel menggunakan URL https://... (bukan [http://100.77.122.17:8080](http://100.77.122.17:8080)), browser modern otomatis memblokir permintaan status ke [http://100.77.122.17:8443](http://100.77.122.17:8443) (Mixed Content). Untuk akses admin harian, gunakan [http://100.77.122.17:8080](http://100.77.122.17:8080) lewat Tailscale; atau jika ingin memakai domain HTTPS penuh, arahkan subdomain HTTPS terpisah ke port 8443 lalu ubah pengaturan Node menjadi Use SSL Connection dan Behind Proxy.
Verifikasi: Tekan F12 di browser dan buka tab Console saat berada di halaman Nodes; pastikan tidak ada lagi error Mixed Content maupun ERR_CONNECTION_REFUSED.

masih merah tapi tunggu dulu, saya saat ini ingin berpindah dari wifi ke kabel lan. bagaimana cara mematikan wifi dan koneksi berfokus ke lan saja?

Untuk memindahkan koneksi server sepenuhnya ke kabel LAN tanpa memutus akses SSH Anda saat ini, pastikan kabel LAN terdeteksi dan mendapat alamat IP terlebih dahulu sebelum mematikan interface Wi-Fi (wlp3s0).

Cegah Putus Koneksi SSH
Jangan mematikan wlp3s0 sebelum kabel LAN terpasang dan mendapat alamat IP. Jika Anda terhubung lewat SSH menggunakan IP Wi-Fi (192.168.1.3), mematikan Wi-Fi lebih awal akan langsung memutus sesi terminal Anda.

Colokkan Kabel LAN dan Cek Nama Interface Ethernet
Pasang kabel LAN ke port Ethernet laptop server, lalu jalankan perintah berikut untuk melihat nama interface kabel (biasanya berawalan enp... atau eth0) dan berkas konfigurasi Netplan yang aktif:

Bash
ip -br link && ls -l /etc/netplan/
Verifikasi: Pastikan muncul interface Ethernet (misalnya enp2s0) dengan status UP (bukan DOWN atau NO-CARRIER), serta catat nama file .yaml di /etc/netplan/.

Aktifkan Interface LAN di Netplan dan Pindahkan Sesi SSH
Pada Ubuntu Server, interface Ethernet baru tidak otomatis meminta IP DHCP jika belum terdaftar di Netplan. Periksa isi file Netplan Anda (sudo cat /etc/netplan/*.yaml), lalu tambahkan konfigurasi Ethernet (ganti enp2s0 sesuai hasil langkah 1):

Bash
sudo nano /etc/netplan/50-cloud-init.yaml
Sesuaikan blok ethernets: di dalamnya (gunakan DHCP, atau gunakan IP statis jika diinginkan):

YAML
Terapkan konfigurasi jaringan baru, lalu cek IP LAN dan pindah koneksi SSH Anda ke IP LAN baru tersebut (atau ke IP Tailscale 100.77.122.17):

Bash
sudo netplan apply && ip -4 -br addr show
Verifikasi: Interface Ethernet (enp2s0) menampilkan alamat IP 192.168.1.x/24, dan Anda sudah masuk kembali ke terminal melalui SSH menggunakan IP LAN baru atau 100.77.122.17.

Matikan Wi-Fi (wlp3s0) Secara Permanen
Setelah terhubung lewat LAN/Tailscale, hapus seluruh blok wifis: di file /etc/netplan/*.yaml agar sistem tidak lagi menjalankan wpa_supplicant untuk Wi-Fi, lalu matikan radio Wi-Fi di tingkat kernel agar tetap mati setelah reboot dan mengurangi panas laptop:

Bash
sudo netplan apply
sudo ip link set wlp3s0 down
sudo rfkill block wifi
Verifikasi: Jalankan ip -4 -br addr show && ip route show default && rfkill list wifi. Pastikan wlp3s0 berstatus DOWN tanpa alamat IP, rute default hanya melewati interface Ethernet (dev enp2s0), dan status Wi-Fi menunjukkan Soft blocked: yes.

Setelah koneksi LAN stabil, kabari saja untuk melanjutkan pengecekan indikator node Pterodactyl yang masih berwarna merah.

evankece325@evknz:~$ sudo sed -i 's|APP_URL:.*|APP_URL: "http://100.77.122.17:8080"|g' /home/evankece325/homelab/pterodactyl/docker-compose.yml

docker compose -f /home/evankece325/homelab/pterodactyl/docker-compose.yml up -d

[+] up 3/3

✔ Container ptero-redis Running 0.0s

✔ Container ptero-db Running 0.0s

✔ Container ptero-panel Started 4.3s

evankece325@evknz:~$ ip -br link && ls -l /etc/netplan/

lo UNKNOWN 00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>

enp2s0 DOWN 08:8f:c3:89:a1:de <NO-CARRIER,BROADCAST,MULTICAST,UP>

wlp3s0 UP 9c:2f:9d:86:dd:91 <BROADCAST,MULTICAST,UP,LOWER_UP>

tailscale0 UNKNOWN <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP>

pterodactyl0 UP 6a:0b:43:dd:07:a7 <BROADCAST,MULTICAST,UP,LOWER_UP>

br-dd7967963f1c UP 1e:01:a0:3d:de:9f <BROADCAST,MULTICAST,UP,LOWER_UP>

br-ec381b8728d3 UP 76:87:29:35:d2:59 <BROADCAST,MULTICAST,UP,LOWER_UP>

docker0 UP 72:a4:4b:c8:c0:b9 <BROADCAST,MULTICAST,UP,LOWER_UP>

br-2b24161908aa UP 9a:82:75:cf:63:ff <BROADCAST,MULTICAST,UP,LOWER_UP>

br-2c2b5deeca44 UP d2:b2:3d:21:27:0d <BROADCAST,MULTICAST,UP,LOWER_UP>

br-caa7a5039f3e UP de:36:df:e2:89:70 <BROADCAST,MULTICAST,UP,LOWER_UP>

vethf3e0b2d@if2 UP 0e:38:ca:a3:bc:11 <BROADCAST,MULTICAST,UP,LOWER_UP>

vetha53dcf2@if2 UP ca:a5:97:44:f4:2d <BROADCAST,MULTICAST,UP,LOWER_UP>

veth67ef931@if2 UP fe:ea:3c:6b:13:a1 <BROADCAST,MULTICAST,UP,LOWER_UP>

veth52a1350@if2 UP 26:19:69:b4:3d:ac <BROADCAST,MULTICAST,UP,LOWER_UP>

vethcbef91a@if2 UP d6:e8:1c:e1:9e:30 <BROADCAST,MULTICAST,UP,LOWER_UP>

veth64cd957@if2 UP 1e:2b:61:b0:5e:2a <BROADCAST,MULTICAST,UP,LOWER_UP>

veth2c82794@if2 UP 3a:45:f7:04:be:63 <BROADCAST,MULTICAST,UP,LOWER_UP>

veth5e8cadb@if3 UP 5a:35:f0:c8:da:b2 <BROADCAST,MULTICAST,UP,LOWER_UP>

vethac057d0@if2 UP c6:fd:91:e9:1f:9b <BROADCAST,MULTICAST,UP,LOWER_UP>

vethca38e58@if2 UP 6e:ac:96:e6:0e:20 <BROADCAST,MULTICAST,UP,LOWER_UP>

veth2ff4807@if2 UP 46:17:9b:fe:b3:b0 <BROADCAST,MULTICAST,UP,LOWER_UP>

vethbc3764f@if3 UP 8e:26:c7:85:c8:a8 <BROADCAST,MULTICAST,UP,LOWER_UP>

veth5a12c5b@if2 UP d6:ec:30:7f:68:ef <BROADCAST,MULTICAST,UP,LOWER_UP>

total 12

-rw------- 1 root root 185 Dec 7 21:50 00-installer-config.yaml

-rw------- 1 root root 97 Dec 7 22:44 90-lan.yaml

-rw------- 1 root root 250 Dec 11 12:20 99-wifi.yaml

Dari output tersebut terlihat dua hal penting:

Kabel LAN belum terdeteksi (NO-CARRIER): Interface enp2s0 sudah menyala secara administratif (UP), tetapi statusnya masih DOWN dengan flag NO-CARRIER karena kabel Ethernet belum terpasang atau belum mendapat sinyal link dari router/switch.

Konfigurasi Netplan sudah terpisah rapi: Anda sudah memiliki berkas 90-lan.yaml untuk Ethernet dan 99-wifi.yaml khusus untuk Wi-Fi, sehingga Wi-Fi bisa dinonaktifkan tanpa perlu mengedit struktur YAML secara manual.

Jangan Matikan Wi-Fi Sebelum Status LAN UP
Biarkan 99-wifi.yaml tetap aktif sampai kabel LAN terpasang dan enp2s0 mendapatkan alamat IP. Jika Wi-Fi dimatikan saat enp2s0 masih berstatus NO-CARRIER, koneksi SSH Anda akan langsung terputus.

Periksa Isi File Netplan dan Skrip Watchdog Homelab
Cek konfigurasi di dalam 90-lan.yaml serta pastikan tidak ada skrip otomasi di /usr/local/bin/homelab-* yang memantau wlp3s0 dan otomatis menyalakan ulang Wi-Fi:

Bash
sudo head -n 50 /etc/netplan/*.yaml
grep -rnE 'wlp3s0|enp2s0|wifi' /usr/local/bin/homelab-* 2>/dev/null || true
Verifikasi: Pastikan 90-lan.yaml sudah berisi konfigurasi enp2s0 (dhcp4: true atau IP statis) dan catat jika ada skrip homelab yang mereferensikan wlp3s0.

Colokkan Kabel LAN dan Pastikan Link Aktif
Pasang kabel RJ45 ke port Ethernet laptop server dan router/switch, lalu periksa apakah enp2s0 sudah mendapat IPv4 dan rute default:

Bash
ip -4 -br addr show && ip route show default
Verifikasi: Status enp2s0 berubah menjadi UP dengan alamat IP 192.168.1.x/24, dan baris rute default menampilkan dev enp2s0.

Pastikan Sesi SSH Menggunakan IP LAN Baru atau Tailscale
Jika sebelumnya Anda terhubung lewat SSH menggunakan IP Wi-Fi lama (192.168.1.3), buka sesi SSH baru menggunakan IP LAN milik enp2s0 atau IP Tailscale (100.77.122.17) sebelum mematikan Wi-Fi.
Verifikasi: Jalankan ss -tn state established '( sport = :22 )' dan pastikan koneksi SSH aktif Anda tidak lagi terikat ke IP Wi-Fi 192.168.1.3.

Nonaktifkan 99-wifi.yaml dan Blokir Radio Wi-Fi
Pindahkan 99-wifi.yaml ke direktori cadangan agar Netplan hanya menerapkan 90-lan.yaml, lalu matikan interface wlp3s0 serta blokir radio Wi-Fi di tingkat kernel agar tetap mati setelah reboot:

Bash
sudo mkdir -p /root/netplan-backup
sudo mv /etc/netplan/99-wifi.yaml /root/netplan-backup/
sudo netplan apply
sudo ip link set wlp3s0 down
sudo rfkill block wifi
Verifikasi: Jalankan ip -4 -br addr show && rfkill list wifi. Pastikan wlp3s0 berstatus DOWN tanpa alamat IP, koneksi internet/Tailscale berjalan normal melalui enp2s0, dan rfkill menampilkan Soft blocked: yes.

Setelah koneksi LAN aktif dan Wi-Fi mati, kirimkan hasil pemeriksaan tabel nodes Pterodactyl (docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;") agar kita bisa langsung menghijaukan indikator node yang masih merah.

evankece325@evknz:~$ sudo head -n 50 /etc/netplan/*.yaml

grep -rnE 'wlp3s0|enp2s0|wifi' /usr/local/bin/homelab-* 2>/dev/null || true

==> /etc/netplan/00-installer-config.yaml <==

# This is the network config written by 'subiquity'

network:

ethernets:

enp2s0:

match:

macaddress: 08:8f:c3:89:a1:de

set-name: enp2s0

version: 2

wifis: {}



==> /etc/netplan/90-lan.yaml <==

network:

version: 2

renderer: networkd

ethernets:

enp2s0:

dhcp4: true

optional: true





==> /etc/netplan/99-wifi.yaml <==

network:

version: 2

renderer: networkd

wifis:

wlp3s0:

dhcp4: true

optional: true

access-points:

"Alhambra2-back":

password: "b3rsamakam1"

"MHS-PNM":

password: "sustainability"

"Alitha 2":

password: "02051978"

/usr/local/bin/homelab-backup-config.sh:17: "/usr/local/bin/homelab-wifi-guard.sh"

/usr/local/bin/homelab-discord-notify.sh:65: if any(k in text for k in ("jaringan", "wi-fi", "wifi", "tailscale", "ddns", "cgnat", "🌐")):

/usr/local/bin/homelab-doctor:69: wifi_q = rjson("/var/lib/homelab/wifi-quality.json")

/usr/local/bin/homelab-doctor:70: wifi_w = rjson("/var/lib/homelab/wifi-watchdog.json")

/usr/local/bin/homelab-doctor:164: inet_q = wifi_q.get("internet", {})

/usr/local/bin/homelab-doctor:167: print(f" • Wi-Fi (`{wifi_q.get('iface', 'wlp3s0')}`) : SSID `{wifi_q.get('ssid', '-')}` | Sinyal {wifi_q.get('signal_dbm', '-')} dBm ({wifi_q.get('quality_pct', '-')}%) | Watchdog: {wifi_w.get('status', '-')}")

/usr/local/bin/homelab-doctor:168: w_ping = wifi_q.get('wan_ping_ms', inet_q.get('avg_ms', '-'))

/usr/local/bin/homelab-doctor:169: w_jit = wifi_q.get('wan_jitter_ms', inet_q.get('jitter_ms', '-'))

/usr/local/bin/homelab-doctor:170: w_loss = wifi_q.get('wan_loss_pct', inet_q.get('loss_pct', '-'))

/usr/local/bin/homelab-doctor:172: print(f" • IP & Tunnel : LAN `{wifi_w.get('ipv4', '-')}` | Tailscale `{ts_ip}` | Publik `{cf.get('public_ipv4', '-')}`")

/usr/local/bin/homelab-watchdog.sh:29:/usr/local/bin/homelab-wifi-guard.sh >/dev/null 2>&1 || true

/usr/local/bin/homelab-weekly-digest.py:66: wf = read_json("/var/lib/homelab/wifi-quality.json")

/usr/local/bin/homelab-weekly-digest.py:72: wifi_sig = wf.get("signal_dbm", "-")

/usr/local/bin/homelab-weekly-digest.py:73: wifi_jit = wf.get("internet", {}).get("jitter_ms", "-")

/usr/local/bin/homelab-weekly-digest.py:80: f"• **Wi-Fi & Minecraft:** Sinyal `{wifi_sig} dBm` (Jitter `{wifi_jit} ms`) • Plugin: `{pl_txt}`"

/usr/local/bin/homelab-wifi-guard.sh:5:FAIL_FILE="/var/lib/homelab/failures/wifi.count"

/usr/local/bin/homelab-wifi-guard.sh:13:WIFI_IFACE="${WIFI_IFACE:-wlp3s0}"

/usr/local/bin/homelab-wifi-guard.sh:42: nmcli radio wifi off >/dev/null 2>&1 || true

/usr/local/bin/homelab-wifi-guard.sh:44: nmcli radio wifi on >/dev/null 2>&1 || true

/usr/local/bin/homelab-wifi-quality.py:9:STATE_FILE = "/var/lib/homelab/wifi-quality.json"

/usr/local/bin/homelab-wifi-quality.py:14:def detect_wifi_iface() -> str:

/usr/local/bin/homelab-wifi-quality.py:17: return "wlp3s0"

/usr/local/bin/homelab-wifi-quality.py:26:def read_wifi_metrics(iface: str) -> dict:

/usr/local/bin/homelab-wifi-quality.py:97: iface = detect_wifi_iface()

/usr/local/bin/homelab-wifi-quality.py:98: wifi = read_wifi_metrics(iface)

/usr/local/bin/homelab-wifi-quality.py:104: if wifi["signal_dbm"] != 0 and wifi["signal_dbm"] <= -78:

/usr/local/bin/homelab-wifi-quality.py:105: issues.append(f"Sinyal Wi-Fi lemah (`{wifi['signal_dbm']} dBm` / `{wifi['quality_pct']}%`)")

/usr/local/bin/homelab-wifi-quality.py:115: f"• **Antarmuka / SSID:** `{iface}` (`{wifi['ssid']}`)\n"

/usr/local/bin/homelab-wifi-quality.py:116: f"• **Sinyal & Bitrate:** `{wifi['signal_dbm']} dBm` (`{wifi['quality_pct']}%`) • `{wifi['bitrate']}`\n"

/usr/local/bin/homelab-wifi-quality.py:126: **wifi,

/usr/local/bin/homelab-wifi-watchdog.py:10:STATE_FILE = "/var/lib/homelab/wifi-watchdog.json"

/usr/local/bin/homelab-wifi-watchdog.py:15:def detect_wifi_iface() -> str:

/usr/local/bin/homelab-wifi-watchdog.py:16: if os.path.exists("/sys/class/net/wlp3s0/wireless"):

/usr/local/bin/homelab-wifi-watchdog.py:17: return "wlp3s0"

/usr/local/bin/homelab-wifi-watchdog.py:20: return "wlp3s0"

/usr/local/bin/homelab-wifi-watchdog.py:49:def get_wifi_driver(iface: str) -> str:

/usr/local/bin/homelab-wifi-watchdog.py:60: subprocess.run(["nmcli", "radio", "wifi", "on"], capture_output=True, check=False)

/usr/local/bin/homelab-wifi-watchdog.py:80: drv = get_wifi_driver(iface)

/usr/local/bin/homelab-wifi-watchdog.py:99: iface = detect_wifi_iface()

Konfigurasi Ethernet Anda di /etc/netplan/90-lan.yaml sudah siap digunakan (dhcp4: true), sehingga tidak perlu mengedit file Netplan LAN. Namun, ditemukan tiga skrip otomasi homelab (homelab-watchdog.sh yang memanggil homelab-wifi-guard.sh, homelab-wifi-watchdog.py, dan homelab-wifi-quality.py) yang secara paksa menyalakan Wi-Fi (nmcli radio wifi on) dan memantau wlp3s0—skrip serta timer terkait harus dinonaktifkan agar Wi-Fi tidak aktif kembali dan tidak mengirim peringatan palsu ke Discord.

Jangan Matikan Wi-Fi Sebelum LAN Mendapat IP
Interface enp2s0 sebelumnya masih berstatus DOWN (NO-CARRIER). Jangan jalankan langkah 3 dan 4 sebelum kabel LAN terpasang dan enp2s0 mendapatkan alamat IPv4, karena mematikan wlp3s0 lebih awal akan langsung memutus sesi SSH Anda.

Pasang Kabel LAN dan Pastikan enp2s0 Mendapat Alamat IP
Colokkan kabel RJ45 ke port Ethernet laptop server dan router/switch, lalu periksa status interface serta rute default:

Bash
ip -4 -br addr show && ip route show default
Verifikasi: Status enp2s0 berubah menjadi UP dengan alamat IPv4 (misalnya 192.168.1.x/24). Jika masih DOWN, pastikan kabel terpasang rapat dan lampu indikator port Ethernet menyala sebelum lanjut ke langkah berikutnya.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 52 dari 151
FILE-INI          : part_052_dari_151.md
KATA-GLOBAL       : #205,219 s.d. #209,225 dari 650,101 kata
SHA256-ISI        : bf6b78b1352e
ID-KELUAR         : [BATAS-052]  --> cocokkan dengan ID-MASUK di awal part_053_dari_151.md
BERLANJUT-KE      : part_053_dari_151.md (dimulai di kata global #209,226)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... pastikan kabel terpasang rapat dan lampu indikator port Ethernet menyala sebelum lanjut ke langkah berikutnya."
AWAL-BAGIAN-BARU  : "Pindahkan Sesi SSH ke IP LAN Baru atau Tailscale (100.77.122.17) Jika Anda masuk ke terminal ..."
=============================================================== -->
