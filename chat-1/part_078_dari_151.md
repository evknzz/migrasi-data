<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 78 dari 151
FILE-INI          : part_078_dari_151.md
KATA-GLOBAL       : #312,822 s.d. #317,420 dari 650,101 kata (4,599 kata)
SHA256-ISI        : 65eeb9f3ec2c
ID-MASUK          : [BATAS-077]  <-- cocokkan dengan ID-KELUAR di akhir part_077_dari_151.md
TERSAMBUNG-DARI   : part_077_dari_151.md (berakhir di kata global #312,821)
AKHIR-BAGIAN-LALU : "... instantiate server instances INFO: [Dec 17 22:10:07.907] creating new server object from API response server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
AWAL-BAGIAN-INI   : "DEBUG: [Dec 17 22:10:07.907] registering event listeners: console, state, resources... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 INFO: [Dec 17 22:10:07.908] ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
DEBUG: [Dec 17 22:10:07.907] registering event listeners: console, state, resources... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:07.908] creating new server object from API response server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

DEBUG: [Dec 17 22:10:07.908] registering event listeners: console, state, resources... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 22:10:07.908] finished processing server configurations duration=1.468067ms

INFO: [Dec 17 22:10:07.911] finished loading configuration for server server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:07.911] finished loading configuration for server server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 22:10:07.912] configuring server environment and restoring to previous state server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:07.913] configuring server environment and restoring to previous state server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 22:10:07.914] detected server is running, re-attaching to process... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

DEBUG: [Dec 17 22:10:07.914] saw server status change event server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 status=running

INFO: [Dec 17 22:10:07.914] detected server is running, re-attaching to process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

DEBUG: [Dec 17 22:10:07.914] saw server status change event server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e status=running

DEBUG: [Dec 17 22:10:07.915] re-syncing server configuration for already running server server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

DEBUG: [Dec 17 22:10:07.915] making request to external HTTP endpoint endpoint=http://127.0.0.1:8080/api/remote/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 headers=map[Accept:[application/vnd.pterodactyl.v1+json] Authorization:[(redacted)] Content-Type:[application/json] User-Agent:[Pterodactyl Wings/vv1.13.6 (id:07puufo7sMJqZLbo)]] method=GET

INFO: [Dec 17 22:10:07.916] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

INFO: [Dec 17 22:10:07.916] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

DEBUG: [Dec 17 22:10:07.916] re-syncing server configuration for already running server server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

DEBUG: [Dec 17 22:10:07.916] making request to external HTTP endpoint endpoint=http://127.0.0.1:8080/api/remote/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e headers=map[Accept:[application/vnd.pterodactyl.v1+json] Authorization:[(redacted)] Content-Type:[application/json] User-Agent:[Pterodactyl Wings/vv1.13.6 (id:07puufo7sMJqZLbo)]] method=GET

DEBUG: [Dec 17 22:10:07.943] syncing server settings with environment server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

DEBUG: [Dec 17 22:10:07.943] syncing stop configuration with configured docker environment server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:07.943] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

DEBUG: [Dec 17 22:10:07.944] updated container cpu burst burst_us=0 container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

DEBUG: [Dec 17 22:10:07.953] syncing server settings with environment server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

DEBUG: [Dec 17 22:10:07.953] syncing stop configuration with configured docker environment server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 22:10:07.953] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

DEBUG: [Dec 17 22:10:07.954] updated container cpu burst burst_us=0 container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

INFO: [Dec 17 22:10:08.143] configuring system crons interval=1m0s subsystem=cron

INFO: [Dec 17 22:10:08.144] starting cron processes subsystem=cron

DEBUG: [Dec 17 22:10:08.144] sending internal activity events to Panel cron=activity subsystem=cron

INFO: [Dec 17 22:10:08.144] limiting the number of open connections, raise the open file limit for Wings to allow more http=392447 sftp=130815

DEBUG: [Dec 17 22:10:08.144] sending sftp events to Panel cron=sftp subsystem=cron

INFO: [Dec 17 22:10:08.144] configuring internal webserver host_address=0.0.0.0 host_port=8443 use_auto_tls=false use_ssl=false

INFO: [Dec 17 22:10:08.145] updating server states on Panel: marking installing/restoring servers as normal

DEBUG: [Dec 17 22:10:08.145] making request to external HTTP endpoint endpoint=http://127.0.0.1:8080/api/remote/servers/reset headers=map[Accept:[application/vnd.pterodactyl.v1+json] Authorization:[(redacted)] Content-Type:[application/json] User-Agent:[Pterodactyl Wings/vv1.13.6 (id:07puufo7sMJqZLbo)]] method=POST

INFO: [Dec 17 22:10:08.149] sftp server listening for connections listen=0.0.0.0:2022 public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBoAsmLc8/MAnm+zScgkTcwrKr/BJnAILjNLcAG2vmiS

DEBUG: [Dec 17 22:10:08.460] GET /api/servers/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 client_ip=127.0.0.1 latency=297.004µs request_id=92581c40-efe0-452e-960c-2842b6c86763 status=200

DEBUG: [Dec 17 22:10:08.822] GET /api/servers/f32b74ed-cbe2-49fc-8e19-d5f192bb846e client_ip=127.0.0.1 latency=102.682µs request_id=87cc7dc1-9774-48d9-8f79-4ddd139e7212 status=200

Penyebabnya sudah jelas dari dua log tersebut:

Mengapa Wings mati dan node merah sejak 18:24: Saat itu /etc/pterodactyl/config.yml mengalami error sintaks YAML di baris 118 (could not find expected ':'). Wings gagal start berulang kali sampai systemd menguncinya dengan status Start request repeated too quickly—itu sebabnya percobaan start ulang pada 18:25:41 dan 18:26:46 langsung ditolak systemd tanpa mencoba menjalankan Wings lagi.

Kondisi sekarang: Saat kamu menjalankan sudo wings --debug pada 22:10, konfigurasi YAML-nya sudah valid dan Wings langsung berjalan normal—kedua server (9c4f24b6 dan f32b74ed) berhasil terhubung ulang, port 8443 & SFTP 2022 aktif, dan request dari cloudflared (127.0.0.1) langsung dibalas status=200.

Karena sekarang Wings masih berjalan di foreground (sesi debug di terminal), pindahkan kembali ke systemd agar tidak mati saat terminal SSH ditutup:

Hentikan proses wings --debug di terminal
Tekan Ctrl + C di terminal yang sedang menampilkan log debug tersebut.
Verifikasi: Prompt shell (evankece325@evknz:~$) kembali muncul dan tidak ada log debug baru yang tercetak.

Reset kunci failed systemd dan jalankan wings.service

Bash
sudo systemctl reset-failed wings
sudo systemctl start wings
sudo systemctl status wings --no-pager
(Jika muncul error port 8443 atau 2022 sudah terpakai, bersihkan sisa proses debug dengan sudo pkill -f "wings --debug" lalu jalankan ulang sudo systemctl start wings.)
Verifikasi: Baris Active: pada status menampilkan active (running).

Pastikan endpoint node.evdev.my.id dan panel kembali hijau

Bash
curl -i https://node.evdev.my.id/api/system
Verifikasi: Respons HTTP mengembalikan kode 401 (JSON yang menyatakan header otorisasi tidak ada), lalu saat halaman Admin -> Nodes di panel di-refresh, ikon status node berubah menjadi hijau.

Cegah error sintaks serupa saat edit config.yml berikutnya
Setiap kali selesai mengubah /etc/pterodactyl/config.yml, validasi dulu sintaks YAML sebelum me-restart Wings (dan cek baris sekitar 118 jika ingin memastikan nilainya sudah sesuai):

Bash
sudo python3 -c "import yaml; yaml.safe_load(open('/etc/pterodactyl/config.yml'))"
sudo nl -ba /etc/pterodactyl/config.yml | sed -n '112,125p'
Verifikasi: Perintah python3 selesai tanpa mencetak pesan error apa pun; jika suatu saat systemd sempat mengunci lagi dengan Start request repeated too quickly, jalankan sudo systemctl reset-failed wings sebelum start.

Catatan tambahan: setelah wings kembali aktif, jika status node di panel masih merah atau nanti sempat turun lagi, cek juga apakah file /etc/pterodactyl/config.yml yang sedang valid ini sudah terhindar dari perubahan otomatis/typo, dan baru kita lanjutkan ke pengecekan MOTD server trplmc tadi.

evankece325@evknz:~$ sudo systemctl reset-failed wings

sudo systemctl start wings

sudo systemctl status wings --no-pager

● wings.service - Pterodactyl Wings Daemon

Loaded: loaded (/etc/systemd/system/wings.service; enabled; preset: enabled)

Drop-In: /etc/systemd/system/wings.service.d

└─oom-guard.conf, restart-backoff.conf

Active: active (running) since Thu 2026-12-17 22:10:58 WIB; 55ms ago

Invocation: 72b5c178efa940fd93f4987e9f9c0810

Main PID: 50129 (wings)

Tasks: 9 (limit: 23036)

Memory: 6.9M (peak: 7.1M)

CPU: 46ms

CGroup: /system.slice/wings.service

└─50129 /usr/local/bin/wings



Des 17 22:10:58 evknz wings[50129]: Source: https://github.com/pterodactyl/wings

Des 17 22:10:58 evknz wings[50129]: License: https://github.com/pterodactyl/wings/blob/develop/LICENSE

Des 17 22:10:58 evknz wings[50129]: This software is made available under the terms of the MIT license.

Des 17 22:10:58 evknz wings[50129]: The above copyright notice and this permission notice shall be included

Des 17 22:10:58 evknz wings[50129]: in all copies or substantial portions of the Software.

Des 17 22:10:58 evknz wings[50129]: INFO: [Dec 17 22:10:58.957] loading configuration from file config_file=/e…nfig.yml

Des 17 22:10:58 evknz wings[50129]: INFO: [Dec 17 22:10:58.960] configured wings with system timezone timezone=Etc/UTC

Des 17 22:10:58 evknz wings[50129]: INFO: [Dec 17 22:10:58.960] checking for pterodactyl system user username=…rodactyl

Des 17 22:10:58 evknz wings[50129]: INFO: [Dec 17 22:10:58.960] configured system user successfully gid=982 ui…rodactyl

Des 17 22:10:58 evknz wings[50129]: INFO: [Dec 17 22:10:58.966] fetching list of servers from API

Hint: Some lines were ellipsized, use -l to show in full.

evankece325@evknz:~$

wings.service sekarang sudah berstatus active (running) dan lolos dari tahap pembacaan /etc/pterodactyl/config.yml. Karena status tersebut diambil hanya 55 ms setelah start—tepat saat Wings masih di baris fetching list of servers from API—lakukan verifikasi singkat berikut untuk memastikan layanan tetap stabil dan node kembali hijau:

Pastikan Wings tidak berhenti setelah selesai mengambil daftar server:

Bash
sudo systemctl status wings --no-pager && sudo tail -n 15 /var/log/pterodactyl/wings.log
Verifikasi: Status tetap active (running) dengan waktu jalan sudah lebih dari beberapa detik, dan baris akhir log menampilkan Wings aktif di host_port=8443 serta SFTP di 0.0.0.0:2022.

Uji respons node.evdev.my.id melewati Cloudflare Tunnel:

Bash
curl -i https://node.evdev.my.id/api/system
Verifikasi: Respons HTTP mengembalikan kode 401 (JSON yang menyatakan header otorisasi tidak ada), bukan 502, 530, atau connection refused.

Cek tampilan Panel Pterodactyl:
Muat ulang halaman Admin -> Nodes di panel.evdev.my.id (gunakan Ctrl+F5 jika perlu), lalu buka salah satu server seperti TRPL Minecraft.
Verifikasi: Ikon hati node berubah dari merah menjadi hijau dan halaman Console serta Files dapat dimuat tanpa error koneksi.

Jika suatu saat node kembali merah dan sering terulang, periksa langsung sudo journalctl -u wings -n 20 --no-pager—error sebelumnya murni berasal dari salah sintaks YAML di baris 118 /etc/pterodactyl/config.yml dan penguncian restart oleh restart-backoff.conf.

Kalau status node di panel sekarang sudah hijau dan stabil, kita bisa lanjut ke masalah MOTD trplmc tadi—cukup kirimkan potongan log Console saat kamu klik Refresh di Minecraft serta info apakah trplmc memakai domain/tunnel atau IP:port langsung.

evankece325@evknz:~$ sudo systemctl status wings --no-pager && sudo tail -n 15 /var/log/pterodactyl/wings.log

● wings.service - Pterodactyl Wings Daemon

Loaded: loaded (/etc/systemd/system/wings.service; enabled; preset: enabled)

Drop-In: /etc/systemd/system/wings.service.d

└─oom-guard.conf, restart-backoff.conf

Active: active (running) since Thu 2026-12-17 22:10:58 WIB; 24s ago

Invocation: 72b5c178efa940fd93f4987e9f9c0810

Main PID: 50129 (wings)

Tasks: 10 (limit: 23036)

Memory: 9.5M (peak: 10.3M)

CPU: 128ms

CGroup: /system.slice/wings.service

└─50129 /usr/local/bin/wings



Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.023] starting resource polling for container contai…t=docker

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.025] starting resource polling for container contai…t=docker

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.055] performing server limit modification on-the-fl…92bb846e

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.069] performing server limit modification on-the-fl…3460e8b9

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.273] configuring system crons interval=1m0s subsystem=cron

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.273] starting cron processes subsystem=cron

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.273] limiting the number of open connections, raise…sftp=768

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.274] configuring internal webserver host_address=0.…sl=false

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.274] updating server states on Panel: marking insta…s normal

Des 17 22:10:59 evknz wings[50129]: INFO: [Dec 17 22:10:59.278] sftp server listening for connections listen=0…cAG2vmiS

Hint: Some lines were ellipsized, use -l to show in full.

INFO: [Dec 17 22:10:59.019] finished loading configuration for server server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:59.020] configuring server environment and restoring to previous state server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 22:10:59.022] detected server is running, re-attaching to process... server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 22:10:59.022] configuring server environment and restoring to previous state server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:59.023] detected server is running, re-attaching to process... server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:59.023] starting resource polling for container container_id=f32b74ed-cbe2-49fc-8e19-d5f192bb846e environment=docker

INFO: [Dec 17 22:10:59.025] starting resource polling for container container_id=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 environment=docker

INFO: [Dec 17 22:10:59.055] performing server limit modification on-the-fly server=f32b74ed-cbe2-49fc-8e19-d5f192bb846e

INFO: [Dec 17 22:10:59.069] performing server limit modification on-the-fly server=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9

INFO: [Dec 17 22:10:59.273] configuring system crons interval=1m0s subsystem=cron

INFO: [Dec 17 22:10:59.273] starting cron processes subsystem=cron

INFO: [Dec 17 22:10:59.274] limiting the number of open connections, raise the open file limit for Wings to allow more http=2304 sftp=768

INFO: [Dec 17 22:10:59.274] configuring internal webserver host_address=0.0.0.0 host_port=8443 use_auto_tls=false use_ssl=false

INFO: [Dec 17 22:10:59.274] updating server states on Panel: marking installing/restoring servers as normal

INFO: [Dec 17 22:10:59.278] sftp server listening for connections listen=0.0.0.0:2022 public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBoAsmLc8/MAnm+zScgkTcwrKr/BJnAILjNLcAG2vmiS

evankece325@evknz:~$

Wings sudah benar-benar aktif dan stabil—kedua container server (9c4f24b6 dan f32b74ed) berhasil tersambung ulang, resource polling dan cron berjalan, web server internal mendengarkan di 0.0.0.0:8443, dan SFTP aktif di 0.0.0.0:2022.

Tinggal dua verifikasi terakhir untuk memastikan jalur dari internet ke node sudah kembali normal:

Uji node.evdev.my.id melalui Cloudflare Tunnel:

Bash
curl -i https://node.evdev.my.id/api/system
Verifikasi: Kode status HTTP mengembalikan 401 Unauthorized (JSON berisi pesan header otorisasi tidak ada), yang menandakan Cloudflare Tunnel berhasil terhubung ke Wings di port 8443.

Muat ulang Panel Pterodactyl:
Buka [https://panel.evdev.my.id](https://panel.evdev.my.id) → Admin → Nodes, lalu tekan Ctrl+F5. Setelah itu buka tab Console pada server TRPL Minecraft (9c4f24b6).
Verifikasi: Ikon status node sudah berubah menjadi hijau dan layar Console/Files langsung termuat tanpa error koneksi.

Jika hasil curl belum 401 atau node masih merah, tempelkan output curl tersebut di sini. Kalau sudah hijau, kita bisa langsung lanjut cek masalah MOTD trplmc—cukup kirimkan potongan log Console saat kamu menekan Refresh di menu Multiplayer Minecraft serta info apakah alamat trplmc memakai domain/tunnel (Cloudflare, playit.gg, SRV record) atau IP:port langsung.

evankece325@evknz:~$ curl -i https://node.evdev.my.id/api/system

HTTP/2 401

date: Thu, 17 Dec 2026 15:12:22 GMT

content-type: application/json; charset=utf-8

content-length: 77

access-control-allow-credentials: true

access-control-allow-headers: Accept, Accept-Encoding, Authorization, Cache-Control, Content-Type, Content-Length, Origin, X-Real-IP, X-CSRF-Token

access-control-allow-methods: GET, POST, PATCH, PUT, DELETE, OPTIONS

access-control-allow-origin: http://127.0.0.1:8080

access-control-allow-private-network: true

access-control-max-age: 7200

www-authenticate: Bearer

x-request-id: 820565a6-82bc-4fe3-a6ad-e73ad9903beb

cf-cache-status: DYNAMIC

report-to: {"group":"cf-nel","max_age":604800,"endpoints":[{"url":"https://a.nel.cloudflare.com/report/v4?s=I8Vymjii8FtK1wFRXSFNZoBWLZo2kyOC7hGyTqdQ%2F4dfFf%2Ba%2FNvM6Lecm2b6KiTuFgQ3OUUrJk0uqfbOi18i1vPb28FwuGU70mSYE9KyZCDMrSwb%2Frr64rtRqdxzvn2rF9sWtn8w6Ie%2FIL4AGzw2"}]}

nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}

server: cloudflare

cf-ray: a6b6dd9be8a8f938-SIN

alt-svc: h3=":443"; ma=86400



{"error":"The required authorization heads were not present in the request."}evankece325@evknz:~$

Hasil HTTP/2 401 dengan pesan The required authorization heads were not present in the request. memastikan bahwa jalur node.evdev.my.id → Cloudflare Tunnel → Wings (127.0.0.1:8443) sudah hidup dan berfungsi normal.

Satu hal yang perlu dicek dari header tersebut adalah baris ini:

Plaintext
access-control-allow-origin: http://127.0.0.1:8080
Karena perintah curl tadi dikirim tanpa header Origin, Wings menampilkan nilai fallback dari alamat remote: ([http://127.0.0.1:8080](http://127.0.0.1:8080)). Itu belum tentu error, tetapi jika [https://panel.evdev.my.id](https://panel.evdev.my.id) belum terdaftar di allowed_origins, permintaan dari browser (seperti upload file di File Manager atau koneksi API panel) akan diblokir CORS.

Lakukan 3 pengecekan singkat ini untuk memastikan semuanya beres:

Uji header CORS dengan Origin asli panel:

Bash
curl -i -H "Origin: https://panel.evdev.my.id" https://node.evdev.my.id/api/system | grep -i -E "HTTP/|access-control-allow-origin"
Verifikasi: Output menampilkan HTTP/2 401 dan access-control-allow-origin: [https://panel.evdev.my.id](https://panel.evdev.my.id). Jika sudah begitu, CORS sudah aman dan langsung lompat ke langkah 3.

Tambahkan [https://panel.evdev.my.id](https://panel.evdev.my.id) ke allowed_origins (hanya jika langkah 1 masih menampilkan [http://127.0.0.1:8080](http://127.0.0.1:8080)):
Cek isi saat ini:

Bash
sudo grep -n -A 5 -E "^remote:|^allowed_origins:" /etc/pterodactyl/config.yml
Buka file dengan sudo nano /etc/pterodactyl/config.yml, lalu ubah baris allowed_origins menjadi salah satu bentuk berikut (pastikan tidak ada [] yang tersisa dan pakai spasi, bukan Tab):

YAML
allowed_origins:
  - https://panel.evdev.my.id
Setelah disimpan (Ctrl+O, Enter, Ctrl+X), wajib validasi YAML sebelum restart agar error baris 118 tidak terulang:

Bash
sudo python3 -c "import yaml; yaml.safe_load(open('/etc/pterodactyl/config.yml')); print('YAML OK')" && sudo systemctl restart wings && sudo systemctl status wings --no-pager
Verifikasi: Muncul tulisan YAML OK, status wings tetap active (running), dan saat perintah di langkah 1 diulang, header berubah menjadi access-control-allow-origin: [https://panel.evdev.my.id](https://panel.evdev.my.id).

Cek tampilan Panel Pterodactyl:
Buka [https://panel.evdev.my.id](https://panel.evdev.my.id) → Admin → Nodes lalu tekan Ctrl+F5, kemudian buka tab Console server TRPL Minecraft.
Verifikasi: Ikon hati node sudah berubah menjadi hijau dan Console/Files langsung termuat tanpa pesan error koneksi.

Jika status node di panel sekarang sudah hijau, kita bisa langsung lanjut bereskan masalah MOTD trplmc tadi—kirimkan potongan log Console saat kamu menekan Refresh di daftar server Minecraft dan info apakah alamat trplmc memakai domain/tunnel (Cloudflare, playit.gg, SRV record) atau IP:port langsung.

evankece325@evknz:~$ access-control-allow-origin: http://127.0.0access-control-allow-origin: http://127.0.0.1:8080

access-control-allow-origin:: command not found

evankece325@evknz:~$

Baris access-control-allow-origin: [http://127.0.0.1:8080](http://127.0.0.1:8080) tadi adalah contoh teks header dari output sebelumnya—bukan perintah Linux—jadi terminal menganggapnya sebagai nama program dan memunculkan command not found. Tidak ada file atau konfigurasi server yang berubah.

Salin dan jalankan perintah berikut satu per satu:

Jalankan pengecekan CORS dengan header Origin panel:

Bash
curl -i -H "Origin: https://panel.evdev.my.id" https://node.evdev.my.id/api/system | grep -i -E "HTTP/|access-control-allow-origin"
Verifikasi: Terminal menampilkan HTTP/2 401 dan satu baris access-control-allow-origin: .... Jika nilainya sudah [https://panel.evdev.my.id](https://panel.evdev.my.id), CORS aman dan langsung lompat ke langkah 3.

Cek isi allowed_origins di /etc/pterodactyl/config.yml (hanya jika hasil langkah 1 masih [http://127.0.0.1:8080](http://127.0.0.1:8080)):

Bash
sudo grep -n -A 5 -E "^remote:|^allowed_origins:" /etc/pterodactyl/config.yml
Verifikasi: Terminal menampilkan nomor baris beserta nilai remote: dan allowed_origins: saat ini. Tempelkan hasilnya ke sini jika kamu ingin langsung dibuatkan perintah edit aman agar tidak salah spasi YAML lagi.

Cek status node di browser:
Buka [https://panel.evdev.my.id](https://panel.evdev.my.id) → Admin → Nodes, lalu tekan Ctrl+F5.
Verifikasi: Ikon hati di samping nama node berubah menjadi hijau dan tab Console server TRPL Minecraft bisa dimuat normal.

Setelah langkah di atas selesai, beri tahu hasil curl dan apakah ikon node sudah hijau (kalau masih merah, atau sudah siap lanjut ke masalah MOTD trplmc, langsung kabari saja).

evankece325@evknz:~$ curl -i -H "Origin: https://panel.evdev.my.id" https://node.evdev.my.id/api/system | grep -i -E "HTTP/|access-control-allow-origin"

% Total % Received % Xferd Average Speed Time Time Time Current

Dload Upload Total Spent Left Speed

100 77 100 77 0 0 407 0 0

HTTP/2 401

access-control-allow-origin: https://panel.evdev.my.id

evankece325@evknz:~$

Konfigurasi CORS dan jalur node.evdev.my.id sudah sepenuhnya benar—tidak ada perubahan lagi yang perlu dilakukan di /etc/pterodactyl/config.yml. Output HTTP/2 401 memastikan Cloudflare Tunnel terhubung normal ke Wings, dan access-control-allow-origin: [https://panel.evdev.my.id](https://panel.evdev.my.id) memastikan browser diizinkan mengakses API node tanpa terblokir CORS.

Lakukan verifikasi terakhir di browser:

Buka [https://panel.evdev.my.id](https://panel.evdev.my.id) → Admin → Nodes, lalu muat ulang dengan Ctrl+F5.
Verifikasi: Ikon status di samping nama node sudah berubah menjadi hijau.

Buka server TRPL Minecraft, lalu periksa tab Console dan Files.
Verifikasi: Log console muncul normal tanpa error koneksi ke node (dan unggahan file di bawah 100 MB lewat browser berjalan tanpa Network Error; untuk file di atas 100 MB tetap terbatasi oleh Cloudflare Tunnel).

Kalau ikon node di panel sekarang sudah hijau dan stabil, silakan kirimkan apakah kita bisa lanjut membedah masalah MOTD trplmc tadi (beserta log Console saat tombol Refresh di Minecraft ditekan dan jenis alamat yang dipakai trplmc: domain/tunnel atau IP:port langsung).

ayo kita lanjutkan permasalahan kita tadi

Kita lanjutkan ke masalah MOTD trplmc tidak muncul (Can't connect to server) padahal bisa join. Dari output docker.service sebelumnya, terlihat ada dua container Minecraft yang aktif di servermu (9c4f24b6 dan f32b74ed) pada port 25565 dan 25555.

Daripada menebak-nebak dari menu client, jalankan 3 pemeriksaan singkat berikut di terminal Ubuntu untuk langsung memastikan apakah paket Server List Ping (MOTD) gagal di dalam server Minecraft/plugin/ikon atau di jalur jaringan/tunnel di depannya:

1. Cek Konfigurasi MOTD, Ikon, & Plugin di Kedua Container
Perintah ini bersifat baca-saja (read-only) untuk melihat enable-status, connection-throttle, velocity.toml, plugin yang memengaruhi ping, dan keabsahan file server-icon.png:

Bash
sudo bash -c '
for d in /var/lib/pterodactyl/volumes/9c4f24b6* /var/lib/pterodactyl/volumes/f32b74ed*; do
  echo "=== $d ==="
  if [ -f "$d/server-icon.png" ]; then
    ls -lh "$d/server-icon.png"
    file "$d/server-icon.png"
  else
    echo "tidak ada server-icon.png"
  fi
  [ -f "$d/server.properties" ] && grep -E "^(enable-status|motd|server-port|enable-query|online-mode|hide-online-players)=" "$d/server.properties"
  [ -f "$d/bukkit.yml" ] && grep -n "connection-throttle" "$d/bukkit.yml"
  [ -f "$d/velocity.toml" ] && grep -E "^(bind|motd|ping-passthrough|login-ratelimit|online-mode|show-max-players)" "$d/velocity.toml"
  [ -d "$d/plugins" ] && ls "$d/plugins" | grep -i -E "motd|status|via|protocol|geyser|floodgate|sonar|antibot|tab|icon" || true
done
'
Verifikasi: Terminal menampilkan blok konfigurasi dan daftar plugin terkait untuk masing-masing folder volume (9c4f24b6... dan f32b74ed...) tanpa pesan Permission denied.

2. Uji Respons Ping MOTD Langsung di Localhost
Skrip Python bawaan ini mengirim paket Status Ping Minecraft asli langsung ke port 25565 dan 25555 tanpa melewati internet, domain, atau tunnel:

Bash
python3 - <<'PY'
import json, socket, struct

def varint(n):
    out = bytearray()
    while True:
        b = n & 0x7F
        n >>= 7
        if n:
            out.append(b | 0x80)
        else:
            out.append(b)
            return bytes(out)

def read_exact(s, n):
    buf = b""
    while len(buf) < n:
        c = s.recv(n - len(buf))
        if not c:
            raise EOFError(f"koneksi ditutup pada {len(buf)}/{n} byte")
        buf += c
    return buf

def read_varint(s):
    val = 0
    for i in range(5):
        b = read_exact(s, 1)[0]
        val |= (b & 0x7F) << (7 * i)
        if not (b & 0x80):
            return val
    raise ValueError("varint terlalu panjang")

for port in (25565, 25555):
    print(f"=== Ping 127.0.0.1:{port} ===")
    try:
        with socket.create_connection(("127.0.0.1", port), timeout=5) as s:
            s.settimeout(5)
            host = b"127.0.0.1"
            hs = b"\x00" + varint(767) + varint(len(host)) + host + struct.pack(">H", port) + b"\x01"
            s.sendall(varint(len(hs)) + hs + b"\x01\x00")
            plen = read_varint(s)
            pid = read_varint(s)
            slen = read_varint(s)
            raw = read_exact(s, slen).decode("utf-8", "replace")
            try:
                data = json.loads(raw)
                fav = data.pop("favicon", None)
                print(f"packet_len={plen} packet_id={pid} json_len={slen} favicon_len={len(fav) if fav else 0}")
                print(json.dumps(data, ensure_ascii=False, indent=2))
            except json.JSONDecodeError:
                print("JSON TIDAK VALID:", repr(raw[:300]))
    except Exception as e:
        print("ERROR:", repr(e))
PY
Verifikasi: Jika server sehat di sisi lokal, terminal mencetak JSON berisi version, players, dan description serta favicon_len (bukan ERROR: atau JSON TIDAK VALID:). Jika lokal sudah berhasil tetapi di game tetap Can't connect to server, berarti sumber masalahnya ada di jalur domain/tunnel/client; jika lokal langsung error, penyebabnya ada di konfigurasi/plugin server.

3. Cek Port Listening & Proses Tunnel Minecraft
Bash
sudo ss -tlnp | grep -E "25565|25555" && ps aux | grep -i -E "playit|frp|ngrok|bore|rathole|tcpshield" | grep -v grep || true
Verifikasi: Terminal menampilkan layanan yang membuka port 25565/25555 serta apakah ada client tunnel tambahan yang berjalan di background.

Tempelkan hasil output dari ketiga perintah di atas, lalu sertakan juga:

Format alamat yang tertulis di menu Edit pada trplmc (misalnya memakai domain/SRV record, playit.gg, Tailscale, atau IP:port langsung).

Apakah setelah perbaikan tadi ikon status node di panel (panel.evdev.my.id) sudah hijau? (Jika nanti ingin lanjut bereskan masalah upload file besar/SFTP juga, kabari setelah MOTD ini selesai.)

evankece325@evknz:~$ sudo bash -c '

for d in /var/lib/pterodactyl/volumes/9c4f24b6* /var/lib/pterodactyl/volumes/f32b74ed*; do

echo "=== $d ==="

if [ -f "$d/server-icon.png" ]; then

ls -lh "$d/server-icon.png"

file "$d/server-icon.png"

else

echo "tidak ada server-icon.png"

fi

[ -f "$d/server.properties" ] && grep -E "^(enable-status|motd|server-port|enable-query|online-mode|hide-online-players)=" "$d/server.properties"

[ -f "$d/bukkit.yml" ] && grep -n "connection-throttle" "$d/bukkit.yml"

[ -f "$d/velocity.toml" ] && grep -E "^(bind|motd|ping-passthrough|login-ratelimit|online-mode|show-max-players)" "$d/velocity.toml"

[ -d "$d/plugins" ] && ls "$d/plugins" | grep -i -E "motd|status|via|protocol|geyser|floodgate|sonar|antibot|tab|icon" || true

done

'

=== /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 ===

tidak ada server-icon.png

enable-query=false

enable-status=true

hide-online-players=false

motd=A Minecraft Server

online-mode=false

server-port=25555

18: connection-throttle: 4000

MiniMOTD

ProtocolLib

ProtocolLib-5.4.0.jar

TAB

TAB v5.0.7.jar

TAB v6.2.1.jar

ViaBackwards

ViaBackwards-5.12.3.jar

ViaVersion

ViaVersion-5.12.3.jar

ViaVersionStatus.zip.filepart

floodgate

floodgate-spigot.jar

minimotd-paper-2.2.5.jar

=== /var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e ===

tidak ada server-icon.png

bind = "0.0.0.0:25565"

motd = "<#09add3>A Velocity Server"

show-max-players = 500

online-mode = false

Geyser-Velocity

Geyser-Velocity.jar

floodgate

floodgate-velocity.jar

evankece325@evknz:~$

Dari hasil pemeriksaan tersebut, penyebab enable-status=false dan server-icon.png rusak sudah bisa dicoret karena enable-status=true dan kedua server tidak memakai server-icon.png.

Ada beberapa temuan penting yang langsung terlihat dari struktur kedua server kamu:

Velocity (f32b74ed) memegang port publik 25565, sementara Paper (9c4f24b6) berada di belakangnya pada port 25555 — artinya MiniMOTD, ViaVersion, ProtocolLib, dan TAB hanya berjalan di Paper, bukan di Velocity.

Dua file plugin TAB bertabrakan di Paper (9c4f24b6): terdapat TAB v5.0.7.jar sekaligus TAB v6.2.1.jar, ditambah sisa unduhan tidak lengkap ViaVersionStatus.zip.filepart.

Pengaturan ping-passthrough dan login-ratelimit di velocity.toml belum tertangkap oleh perintah grep tadi (karena adanya indentasi atau komentar di dalam file). Jika ping-passthrough meneruskan permintaan ping ke backend Paper yang sedang memasang connection-throttle: 4000, ping beruntun dari IP proxy bisa ditahan.

Lakukan 3 langkah berikut untuk memastikan sumber kegagalan MOTD:

1. Baca Bagian Penting velocity.toml, Config MiniMOTD, dan Log Error
Perintah ini bersifat baca-saja untuk melihat setelan ping-passthrough / login-ratelimit di Velocity sekaligus memeriksa error pada kedua server (termasuk melihat versi TAB mana yang gagal atau aktif):

Bash
sudo bash -c '
echo "=== VELOCITY.TOML ==="
grep -n -i -E "ping-passthrough|login-ratelimit|player-info-forwarding|announce-forge|connection-timeout|motd|25555" /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml | head -n 40
echo "=== MINIMOTD ==="
head -n 40 /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/MiniMOTD/main.conf 2>/dev/null || echo "main.conf tidak ditemukan"
echo "=== LOG VELOCITY ==="
grep -i -E "error|warn|exception|ping|motd|ratelimit|throttle" /var/lib/pterodactyl/volumes/f32b74ed*/logs/latest.log 2>/dev/null | tail -n 20
echo "=== LOG PAPER ==="
grep -i -E "This server is running|TAB|MiniMOTD|ProtocolLib|ViaVersion|error|exception|ServerListPing|throttle" /var/lib/pterodactyl/volumes/9c4f24b6*/logs/latest.log 2>/dev/null | tail -n 30
'
Verifikasi: Terminal menampilkan keempat blok output (VELOCITY.TOML, MINIMOTD, LOG VELOCITY, dan LOG PAPER) agar kita bisa memastikan apakah ping error di Velocity atau di Paper.

2. Jalankan Tes Ping Lokal (25565 & 25555) dan Cek Jalur Tunnel
Jika tadi Langkah 2 & 3 dari pesan sebelumnya belum dijalankan, jalankan versi ringkas ini untuk langsung memastikan apakah server lokal membalas paket MOTD dengan JSON yang valid, sekaligus mengecek apakah ada tunnel Minecraft yang aktif:

Bash
python3 - <<'PY'
import json, socket, struct
vi = lambda n: b"".join([bytes([(n>>7*i)&0x7f | (0x80 if (n>>7*(i+1)) else 0)]) for i in range(5) if i==0 or (n>>7*i)])
def rx(s, n):
    b = b""
    while len(b) < n:
        c = s.recv(n - len(b))
        if not c: raise EOFError(f"putus di {len(b)}/{n}")
        b += c
    return b
def rvi(s):
    v = 0
    for i in range(5):
        b = rx(s, 1)[0]; v |= (b & 0x7f) << (7*i)
        if not b & 0x80: return v
    raise ValueError("varint invalid")
for port in (25565, 25555):
    try:
        with socket.create_connection(("127.0.0.1", port), timeout=5) as s:
            s.settimeout(5)
            h = b"\x00" + vi(767) + vi(9) + b"127.0.0.1" + struct.pack(">H", port) + b"\x01"
            s.sendall(vi(len(h)) + h + b"\x01\x00")
            rvi(s); pid = rvi(s); slen = rvi(s)
            d = json.loads(rx(s, slen).decode("utf-8", "replace"))
            d.pop("favicon", None)
            print(f"PORT {port} OK (pid={pid}):", json.dumps(d, ensure_ascii=False))
    except Exception as e:
        print(f"PORT {port} ERROR:", repr(e))
PY
sudo ss -tlnp | grep -E "25565|25555" && ps aux | grep -i -E "playit|frp|ngrok|bore|rathole|tcpshield" | grep -v grep || true
Verifikasi: Output mencetak PORT 25565 OK dan PORT 25555 OK beserta isi version, players, dan description (jika salah satu memunculkan ERROR, titik masalahnya langsung terisolasi di port tersebut).

3. Rapikan File Plugin Duplikat di Paper (9c4f24b6)
Pindahkan sisa unduhan yang tidak lengkap keluar dari folder plugins (aman dan bisa dikembalikan), lalu setelah output LOG PAPER di Langkah 1 memastikan versi TAB mana yang gagal/tidak dipakai, pindahkan salah satu file TAB yang duplikat dan restart server Paper:

Bash
sudo mkdir -p /root/plugin-backup-9c4f24b6
sudo mv "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/ViaVersionStatus.zip.filepart" /root/plugin-backup-9c4f24b6/
Contoh jika nantinya log menunjukkan versi lama tidak terpakai:

Bash
sudo mv "/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/TAB v5.0.7.jar" /root/plugin-backup-9c4f24b6/
Verifikasi: Jalankan ls /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/ | grep -iE "tab|viaversionstatus" dan pastikan hanya tersisa satu jar TAB serta tidak ada lagi file .filepart, lalu restart server 9c4f24b6 dari panel.

Kirimkan hasil output Langkah 1 dan Langkah 2 di atas beserta alamat yang tertulis di menu Edit entri trplmc (misalnya domain/SRV record, playit.gg, Tailscale, atau IP:port langsung) agar penyebab pastinya bisa langsung diselesaikan.

evankece325@evknz:~$ sudo bash -c '

echo "=== VELOCITY.TOML ==="

grep -n -i -E "ping-passthrough|login-ratelimit|player-info-forwarding|announce-forge|connection-timeout|motd|25555" /var/lib/pterodactyl/volumes/f32b74ed*/velocity.toml | head -n 40

echo "=== MINIMOTD ==="

head -n 40 /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/MiniMOTD/main.conf 2>/dev/null || echo "main.conf tidak ditemukan"

echo "=== LOG VELOCITY ==="

grep -i -E "error|warn|exception|ping|motd|ratelimit|throttle" /var/lib/pterodactyl/volumes/f32b74ed*/logs/latest.log 2>/dev/null | tail -n 20

echo "=== LOG PAPER ==="

grep -i -E "This server is running|TAB|MiniMOTD|ProtocolLib|ViaVersion|error|exception|ServerListPing|throttle" /var/lib/pterodactyl/volumes/9c4f24b6*/logs/latest.log 2>/dev/null | tail -n 30

'

=== VELOCITY.TOML ===

5:# What should be the MOTD? This gets displayed when the player adds your server to

7:motd = "<#09add3>A Velocity Server"

30:player-info-forwarding-mode = "modern"

37:# If your network runs one modpack consistently, consider using ping-passthrough.modinfo = true

39:announce-forge = false

49:survival = "172.17.0.1:25555"

65: login-ratelimit = 0

67: connection-timeout = 5000

118:[ping-passthrough]

=== MINIMOTD ===

# MiniMOTD Main Configuration



# The list of MOTDs to display

#

# - Supported placeholders: <online_players>, <max_players>

# - Putting more than one will cause one to be randomly chosen each refresh

motds=[

{

line1="<rainbow>MiniMOTD Default"

line2="MiniMessage <gradient:blue:red>Gradients"

# Set the icon to use with this MOTD

# Either use 'random' to randomly choose an icon, or use the name

# of a file in the icons folder (excluding the '.png' extension)

# ex: icon="myIconFile"

icon=random

},

{

line1="<blue>Another <bold><red>MOTD"

line2="<italic><underlined><gradient:red:green>much wow"

# Set the icon to use with this MOTD

# Either use 'random' to randomly choose an icon, or use the name

# of a file in the icons folder (excluding the '.png' extension)

# ex: icon="myIconFile"

icon=random

}

]

# Enable MOTD-related features

motd-enabled=true

# Enable server list icon related features

icon-enabled=true

player-count-settings {

# Enable modification of the max player count

max-players-enabled=true

# Changes the Max Players value

max-players=69

# Setting this to true will disable the hover text showing online player usernames

disable-player-list-hover=false

# Setting this to true will disable the player list hover (same as 'disable-player-list-hover'),

# but will also cause the player count to appear as '???'

hide-player-count=false

=== LOG VELOCITY ===

[11:27:00] [main/WARN] [com.velocitypowered.proxy.config.VelocityConfiguration]: The proxy is running in offline mode! This is a security risk and you will NOT receive any support!

[11:27:01] [floodgate - Task Executor #0/WARN] [com.velocitypowered.proxy.network.ConnectionManager]: The server channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[11:27:01] [floodgate - Task Executor #0/WARN] [com.velocitypowered.proxy.network.ConnectionManager]: The backend channel initializer has been replaced by java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)

[12:02:06] [Netty epoll Worker #2/ERROR] [com.velocitypowered.proxy.connection.MinecraftConnection]: [initial connection] /172.25.0.1:39142: read timed out

=== LOG PAPER ===

[11:27:34] [Server thread/INFO]: [ViaVersion] Enabling ViaVersion v5.12.3

[11:27:34] [Server thread/INFO]: [ViaVersion] ViaVersion detected server version: 26.3 (777)

[11:27:34] [Server thread/INFO]: [ViaVersion] The Vanilla protocol of Minecraft 1.20.5-1.21.4 is easily exploitable. If you don't need to support these versions, consider adding them to block-versions in the ViaVersion config: "1.20.5-1.20.6", "1.21-1.21.1", "1.21.2-1.21.3", "1.21.4"

[11:27:38] [Server thread/INFO]: [Essentials] ServerListPingEvent: Spigot iterator API

[11:27:41] [Server thread/INFO]: [RedProtect] Server version: 26.3.build.273-stable

[11:27:42] [Server thread/INFO]: [RedProtect] Auto-save Scheduler: Saving file database every 60 minutes!

[11:27:42] [Server thread/INFO]: [RedProtect] There are 0 regions on (file) database!

[11:27:44] [Server thread/INFO]: [AuraSkills] Successfully registered hook ProtocolLib

[11:27:44] [Server thread/INFO]: [AuraSkills] [ACF] Enabled Asynchronous Tab Completion Support!

[11:27:45] [Server thread/INFO]: [TAB] Enabling TAB v6.2.1

[11:27:45] [Server thread/INFO]: [TAB] Found NMS implementation: me.neznamy.tab.platforms.bukkit.paper_26_2.NMSImplementationProvider

[11:27:45] [Server thread/INFO]: [TAB] Enabled in 310ms

[11:27:45] [Server thread/INFO]: [AdvancedRedeem] SQLite database initialized

[11:27:45] [DiscordSRV - Initialization/ERROR]: [DiscordSRV] No bot token has been set in the config; a bot token is required to connect to Discord.

[11:27:49] [Server thread/INFO]: [MiniMOTD] Enabling MiniMOTD v2.2.5

[11:27:49] [Server thread/ERROR]: Error occurred while enabling ToolStats v4.7.1 (Is it up to date?)

java.lang.IndexOutOfBoundsException: Index 3 out of bounds for length 3

at org.bukkit.plugin.java.JavaPlugin.setEnabled(JavaPlugin.java:280) ~[paper-api-26.3.build.273-stable.jar:?]

at org.bukkit.plugin.SimplePluginManager.enablePlugin(SimplePluginManager.java:519) ~[paper-api-26.3.build.273-stable.jar:?]

[11:27:50] [Server thread/INFO]: [EvenMoreFish] Database is disabled in config

[11:27:56] [Server thread/INFO]: [InteractionVisualizer] Opened Sqlite database successfully

[11:27:59] [Server thread/INFO]: [voicechat] Initializing compatibility for version 26.3.build.273-stable

[11:27:59] [Server thread/INFO]: [voicechat] Successfully added ViaVersion mappings

[11:28:00] [Server thread/INFO]: [ImageFrame] ImageFrame has hooked into ViaVersion!

[11:28:04] [Server thread/INFO]: [ImageFrame] Registered ImageMapLoader imageframe:non_updatable_static

[11:28:05] [Craft Scheduler Thread - 5 - ViaVersion/INFO]: [ViaVersion] Finished mapping loading, shutting down loader executor.

[11:28:05] [Server thread/INFO]: [AuraSkills] Loaded 53 loot entries in 4 pools and 2 tables

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 78 dari 151
FILE-INI          : part_078_dari_151.md
KATA-GLOBAL       : #312,822 s.d. #317,420 dari 650,101 kata
SHA256-ISI        : 65eeb9f3ec2c
ID-KELUAR         : [BATAS-078]  --> cocokkan dengan ID-MASUK di awal part_079_dari_151.md
BERLANJUT-KE      : part_079_dari_151.md (dimulai di kata global #317,421)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... executor. [11:28:05] [Server thread/INFO]: [AuraSkills] Loaded 53 loot entries in 4 pools and 2 tables"
AWAL-BAGIAN-BARU  : "[11:28:06] [Server thread/WARN]: [ViaVersion] There is a newer plugin version available: 5.13.2, you're on: 5.12.3 ..."
=============================================================== -->
