<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 91 dari 151
FILE-INI          : part_091_dari_151.md
KATA-GLOBAL       : #372,357 s.d. #376,945 dari 650,101 kata (4,589 kata)
SHA256-ISI        : deeb50dee695
ID-MASUK          : [BATAS-090]  <-- cocokkan dengan ID-KELUAR di akhir part_090_dari_151.md
TERSAMBUNG-DARI   : part_090_dari_151.md (berakhir di kata global #372,356)
AKHIR-BAGIAN-LALU : "... Watchdog). Des 18 12:22:41 evknz systemd-networkd[4145063]: enp2s0: DHCPv4 address 192.168.1.3/24, gateway 192.168.1.1 acquired from 192.168.1.1"
AWAL-BAGIAN-INI   : "Des 18 12:22:41 evknz tailscaled[1709]: LinkChange: major, rebinding: old: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Des 18 12:22:41 evknz tailscaled[1709]: LinkChange: major, rebinding: old: interfaces.State{defaultRoute=wlp3s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] enp2s0:[2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} new: interfaces.State{defaultRoute=enp2s0 ifs={br-2b24161908aa:[172.19.0.1/16 llu6] br-2c2b5deeca44:[172.18.0.1/16 llu6] br-80bfc8a91599:[172.23.0.1/16 llu6] br-caa7a5039f3e:[172.22.0.1/16 llu6] br-dd7967963f1c:[172.20.0.1/16 llu6] br-ec381b8728d3:[172.21.0.1/16 llu6] docker0:[172.17.0.1/16 llu6] enp2s0:[192.168.1.3/24 2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 llu6] pterodactyl0:[172.25.0.1/16 fdba:17c8:6c94::1011/64 llu6] tailscale0:[100.77.122.17/32 fd7a:115c:a1e0::2b01:7af2/128 llu6] wlp3s0:[192.168.1.2/24 2404:c0:be01:4237:9e2f:9dff:fe86:dd91/64 llu6]} v4=true v6=true} diff: DefaultRoute: "wlp3s0"->"enp2s0"; ips enp2s0: [2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 fe80::a8f:c3ff:fe89:a1de/64]->[192.168.1.3/24 2404:c0:be01:4237:a8f:c3ff:fe89:a1de/64 fe80::a8f:c3ff:fe89:a1de/64] rebind-reason=[default-if-changed,ips-changed]

Des 18 12:22:41 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp6)

Des 18 12:22:41 evknz tailscaled[1709]: router: portUpdate(port=41641, network=udp4)

Des 18 12:22:41 evknz tailscaled[1709]: Received error: PollNetMap: read tcp [2404:c0:be01:4237:9e2f:9dff:fe86:dd91]:46960->[2606:b740:49::112]:80: use of closed network connection

Des 18 12:23:02 evknz systemd[1]: Starting homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog...

Des 18 12:23:08 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:23:09 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:23:09 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:23:09 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 18 12:23:09 evknz avahi-daemon[496764]: Leaving mDNS multicast group on interface pterodactyl0.IPv6 with address fdba:17c8:6c94::1011.

Des 18 12:23:09 evknz avahi-daemon[496764]: Leaving mDNS multicast group on interface pterodactyl0.IPv4 with address 172.25.0.1.

Des 18 12:23:09 evknz avahi-daemon[498195]: Joining mDNS multicast group on interface pterodactyl0.IPv6 with address fdba:17c8:6c94::1011.

Des 18 12:23:09 evknz avahi-daemon[498195]: New relevant interface pterodactyl0.IPv6 for mDNS.

Des 18 12:23:09 evknz avahi-daemon[498195]: Joining mDNS multicast group on interface pterodactyl0.IPv4 with address 172.25.0.1.

Des 18 12:23:09 evknz avahi-daemon[498195]: New relevant interface pterodactyl0.IPv4 for mDNS.

Des 18 12:23:09 evknz avahi-daemon[498195]: Network interface enumeration completed.

Des 18 12:23:09 evknz avahi-daemon[498195]: Registering new address record for fdba:17c8:6c94::1011 on pterodactyl0.*.

Des 18 12:23:09 evknz avahi-daemon[498195]: Registering new address record for 172.25.0.1 on pterodactyl0.IPv4.

Des 18 12:23:10 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:23:10 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:23:14 evknz flock[498529]: [2026-12-18 12:23:14] Peringatan (2): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

Des 18 12:23:14 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:23:14 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:23:14 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 18 12:23:20 evknz systemd[1]: Starting homelab-fd-monitor.service - TRPL Homelab Zombie Process & File Descriptor Leak Monitor...

Des 18 12:23:20 evknz systemd[1]: Starting homelab-telemetry.service - TRPL Homelab SQLite Telemetry Collector...

Des 18 12:23:20 evknz systemd[1]: homelab-fd-monitor.service: Deactivated successfully.

Des 18 12:23:20 evknz systemd[1]: Finished homelab-fd-monitor.service - TRPL Homelab Zombie Process & File Descriptor Leak Monitor.

Des 18 12:23:20 evknz systemd[1]: homelab-watchdog.service: Deactivated successfully.

Des 18 12:23:20 evknz systemd[1]: Finished homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog.

Des 18 12:23:20 evknz systemd[1]: homelab-watchdog.service: Consumed 4.560s CPU time over 17.779s wall clock time, 18.1M memory peak.

Des 18 12:23:20 evknz systemd[1]: homelab-telemetry.service: Deactivated successfully.

Des 18 12:23:20 evknz systemd[1]: Finished homelab-telemetry.service - TRPL Homelab SQLite Telemetry Collector.

Des 18 12:23:39 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:23:41 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:23:41 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:24:09 evknz systemd[1]: Starting homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog...

Des 18 12:24:09 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:24:11 evknz flock[499060]: [2026-12-18 12:24:11] Peringatan (3): Pterodactyl Wings (:8443) bermasalah. Menjalankan pemulihan otomatis...

Des 18 12:24:11 evknz flock[499063]: [2026-12-18 12:24:11] Pemulihan gagal 3x untuk Pterodactyl Wings (:8443). Memicu auto-rollback!

Des 18 12:24:11 evknz systemd[1]: wings.service: Start request repeated too quickly.

Des 18 12:24:11 evknz systemd[1]: wings.service: Failed with result 'exit-code'.

Des 18 12:24:11 evknz systemd[1]: Failed to start wings.service - Pterodactyl Wings Daemon.

Des 18 12:24:11 evknz systemctl[499074]: Job for wings.service failed because the control process exited with error code.

Des 18 12:24:11 evknz systemctl[499074]: See "systemctl status wings.service" and "journalctl -xeu wings.service" for details.

Des 18 12:24:11 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:24:11 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

Des 18 12:24:15 evknz kernel: pterodactyl0: port 3(vethd39630a) entered disabled state

Des 18 12:24:15 evknz systemd-networkd[4145063]: vethd39630a: Lost carrier

Des 18 12:24:15 evknz networkd-dispatcher[1248]: WARNING:Unknown index 1409 seen, reloading interface list

Des 18 12:24:15 evknz kernel: pterodactyl0: port 3(vethd39630a) entered disabled state

Des 18 12:24:15 evknz systemd-networkd[4145063]: vethd39630a: Link DOWN

Des 18 12:24:15 evknz kernel: pterodactyl0: port 3(vethd39630a) entered disabled state

Des 18 12:24:15 evknz networkctl[499158]: Interface "vethd39630a" not found.

Des 18 12:24:15 evknz networkd-dispatcher[1248]: ERROR:Failed to get interface "vethd39630a" status: Command '['/usr/bin/networkctl', 'status', '--no-pager', '--no-legend', '--lines=0', '--', 'vethd39630a']' returned non-zero exit status 1.

Des 18 12:24:16 evknz kernel: pterodactyl0: port 3(veth2aa8846) entered blocking state

Des 18 12:24:16 evknz networkd-dispatcher[1248]: WARNING:Unknown index 1410 seen, reloading interface list

Des 18 12:24:16 evknz kernel: pterodactyl0: port 3(veth2aa8846) entered disabled state

Des 18 12:24:16 evknz systemd-networkd[4145063]: veth2aa8846: Link UP

Des 18 12:24:16 evknz kernel: pterodactyl0: port 3(veth2aa8846) entered blocking state

Des 18 12:24:16 evknz systemd-networkd[4145063]: veth2aa8846: Gained carrier

Des 18 12:24:16 evknz kernel: pterodactyl0: port 3(veth2aa8846) entered forwarding state

Des 18 12:24:16 evknz dockerd[2155]: time="2026-12-18T12:24:16.340166504+07:00" level=info msg="Skipping check for route to send NA, EMSGSIZE" eid=a35208f48d61 ep=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 net=pterodactyl_nw nid=cb3db662fa60

Des 18 12:24:16 evknz dockerd[2155]: time="2026-12-18T12:24:16.404112793+07:00" level=info msg="sbJoin: gwep4 ''->'a35208f48d61', gwep6 ''->'a35208f48d61'" eid=a35208f48d61 ep=9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 net=pterodactyl_nw nid=cb3db662fa60

Des 18 12:24:17 evknz systemd-networkd[4145063]: veth2aa8846: Gained IPv6LL

Des 18 12:24:20 evknz systemd-networkd[4145063]: vethb4cee11: Lost carrier

Des 18 12:24:20 evknz kernel: pterodactyl0: port 2(vethb4cee11) entered disabled state

Des 18 12:24:20 evknz networkd-dispatcher[1248]: WARNING:Unknown index 1411 seen, reloading interface list

Des 18 12:24:20 evknz kernel: pterodactyl0: port 2(vethb4cee11) entered disabled state

Des 18 12:24:20 evknz systemd-networkd[4145063]: vethb4cee11: Link DOWN

Des 18 12:24:20 evknz kernel: pterodactyl0: port 2(vethb4cee11) entered disabled state

Des 18 12:24:20 evknz networkctl[499431]: Interface "vethb4cee11" not found.

Des 18 12:24:20 evknz networkd-dispatcher[1248]: ERROR:Failed to get interface "vethb4cee11" status: Command '['/usr/bin/networkctl', 'status', '--no-pager', '--no-legend', '--lines=0', '--', 'vethb4cee11']' returned non-zero exit status 1.

Des 18 12:24:21 evknz networkd-dispatcher[1248]: WARNING:Unknown index 1412 seen, reloading interface list

Des 18 12:24:21 evknz kernel: pterodactyl0: port 2(veth52133e4) entered blocking state

Des 18 12:24:21 evknz kernel: pterodactyl0: port 2(veth52133e4) entered disabled state

Des 18 12:24:21 evknz systemd-networkd[4145063]: veth52133e4: Link UP

Des 18 12:24:21 evknz kernel: pterodactyl0: port 2(veth52133e4) entered blocking state

Des 18 12:24:21 evknz systemd-networkd[4145063]: veth52133e4: Gained carrier

Des 18 12:24:21 evknz kernel: pterodactyl0: port 2(veth52133e4) entered forwarding state

Des 18 12:24:21 evknz dockerd[2155]: time="2026-12-18T12:24:21.417643703+07:00" level=info msg="Skipping check for route to send NA, EMSGSIZE" eid=eed2b9346ee0 ep=f32b74ed-cbe2-49fc-8e19-d5f192bb846e net=pterodactyl_nw nid=cb3db662fa60

Des 18 12:24:21 evknz dockerd[2155]: time="2026-12-18T12:24:21.474611472+07:00" level=info msg="sbJoin: gwep4 ''->'eed2b9346ee0', gwep6 ''->'eed2b9346ee0'" eid=eed2b9346ee0 ep=f32b74ed-cbe2-49fc-8e19-d5f192bb846e net=pterodactyl_nw nid=cb3db662fa60

Des 18 12:24:22 evknz systemd-networkd[4145063]: veth52133e4: Gained IPv6LL

Des 18 12:24:28 evknz systemd[1]: homelab-watchdog.service: Deactivated successfully.

Des 18 12:24:28 evknz systemd[1]: Finished homelab-watchdog.service - TRPL Homelab Port, Web, Discord Queue & Rollback Watchdog.

Des 18 12:24:28 evknz systemd[1]: homelab-watchdog.service: Consumed 1.881s CPU time over 19.090s wall clock time, 36.7M memory peak.

Des 18 12:24:44 evknz systemd[1]: Starting homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog)...

Des 18 12:24:46 evknz systemd[1]: homelab-ip-watchdog.service: Deactivated successfully.

Des 18 12:24:46 evknz systemd[1]: Finished homelab-ip-watchdog.service - Sinkronisasi IP Homelab (Async & Watchdog).

evankece325@evknz:~$

Kronologi lengkap kenapa Main Node hampir selalu merah akhirnya ketemu dari log pukul 12:21–12:24 WIB: bukan karena Wings bermasalah, melainkan karena skrip otomatis /usr/local/bin/sync-ptero-node.sh menulis ulang /etc/pterodactyl/config.yml dan me-restart Wings setiap kali kabel LAN (enp2s0) dan Wi-Fi (wlp3s0) berganti rute.

Berikut urutan kejadiannya di log kamu:

12:21:08 — Antarmuka enp2s0 (192.168.1.3) sempat putus (Lost carrier), sehingga rute default berpindah ke Wi-Fi wlp3s0 (192.168.1.2).

12:21:19–12:21:28 — homelab-ip-watchdog.service berjalan dan memanggil /usr/local/bin/sync-ptero-node.sh. Skrip itu menimpa blok allowed_origins: di /etc/pterodactyl/config.yml lewat regex Python (baris 33–39) lalu langsung menjalankan systemctl restart wings (baris 46).

12:21:28–12:22:12 — Tepat sesudah restart tersebut, Wings langsung gagal membaca konfigurasi dengan yaml: line 118: could not find expected ':'. Setelah gagal berulang kali melewati batas StartLimitBurst=6 dalam jendela StartLimitIntervalSec=300 di restart-backoff.conf, systemd mengunci layanan dengan Start request repeated too quickly dan berhenti mencoba restart.

12:24:11–12:24:21 — homelab-watchdog.service mencatat gagal 3× dan memicu auto-rollback. Besar kemungkinan rollback inilah yang mengembalikan config.yml ke salinan sehat (sehingga mtime-nya sempat terlihat 2026-12-17 22:10:59, sebelum Wings sendiri memperbaruinya saat boot sukses pukul 15:29:21)—sekaligus memicu restart kedua container Minecraft (9c4f24b6... dan f32b74ed...). Namun karena systemd masih mengunci batas restart dan tidak ada systemctl reset-failed wings, Wings tetap mati sampai tadi di-reset manual.

(Catatan kecil: di /usr/local/bin/homelab-sync-ip.sh baris 75 masih ada systemctl try-restart playit >/dev/null 2>&1 || true. Selama layanan playit sudah nonaktif, baris itu tidak menjalankan apa pun, tapi nanti bisa ikut dibersihkan.)

Langkah Perbaikan Permanen
Karena akses Panel dan Node sekarang sudah lewat Cloudflare Tunnel (panel.evdev.my.id → 127.0.0.1:8080, node.evdev.my.id → 127.0.0.1:8443), sync-ptero-node.sh sebenarnya tidak perlu lagi mengedit allowed_origins: di config.yml maupun me-restart wings setiap kali IP LAN/Wi-Fi berubah—perilaku itulah yang selama ini membuat Main Node sering merah (dan bahkan sempat memicu auto-rollback yang me-restart server Minecraft).

Cek isi penuh sync-ptero-node.sh dan lokasi skrip watchdog supaya kita bisa mematikan penulisan ulang yang rusak dengan aman (tanpa menyentuh bagian lain yang mungkin masih dipakai):

Bash
echo "=== /usr/local/bin/sync-ptero-node.sh ==="
sudo nl -ba /usr/local/bin/sync-ptero-node.sh | sed -E 's/(TOKEN|PASS|PASSWORD|SECRET|KEY)=.*/\1=[DISAMARKAN]/I'
echo "=== EXECSTART WATCHDOG ==="
systemctl cat homelab-watchdog.service homelab-ip-watchdog.service | grep -E '^# |^ExecStart='
Verifikasi: Seluruh baris sync-ptero-node.sh (termasuk bug pembentukan origins yang memicu error baris 118) serta nama skrip yang dijalankan homelab-watchdog.service dan homelab-ip-watchdog.service tampil jelas.

Pastikan Main Node saat ini sudah kembali hijau.
Jalankan tes singkat di evknz, lalu muat ulang [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) dengan Ctrl+Shift+R:

Bash
curl -i --max-time 5 -X OPTIONS https://node.evdev.my.id/api/system \
  -H "Origin: https://panel.evdev.my.id" \
  -H "Access-Control-Request-Method: GET"
Verifikasi: Balasan curl mengembalikan status HTTP 200/204 dengan header Access-Control-Allow-Origin: [https://panel.evdev.my.id](https://panel.evdev.my.id), dan ikon hati Main Node berwarna hijau.

Tempelkan hasil keluaran langkah 1 ke sini nanti saya buatkan revisi aman untuk sync-ptero-node.sh (dan watchdog-nya bila perlu, agar selalu bersih saat LAN/Wi-Fi gonta-ganti)—sekaligus kabari apakah Main Node sudah hijau dan hasil tes Bedrock setelah advertise-addresses: ["85.211.177.143"] serta stun-discovery: false diterapkan.

evankece325@evknz:~$ echo "=== /usr/local/bin/sync-ptero-node.sh ==="

sudo nl -ba /usr/local/bin/sync-ptero-node.sh | sed -E 's/(TOKEN|PASS|PASSWORD|SECRET|KEY)=.*/\1=[DISAMARKAN]/I'

echo "=== EXECSTART WATCHDOG ==="

systemctl cat homelab-watchdog.service homelab-ip-watchdog.service | grep -E '^# |^ExecStart='

=== /usr/local/bin/sync-ptero-node.sh ===

1 #!/usr/bin/env bash

2 set -euo pipefail

3

4 NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)

5 [[ -z "${NEW_IP:-}" ]] && exit 0

6 TS_IP=$(tailscale ip -4 2>/dev/null | head -n1 || true)

7

8 PANEL_CID=$(docker ps --filter "publish=8080" --format "{{.ID}}" | head -n1)

9 # FQDN Node dikelola via domain Cloudflare Tunnel (node.evdev.my.id)

10

11 if [[ -f /etc/pterodactyl/config.yml ]]; then

12 WINGS_PORT=$(NEW_IP="$NEW_IP" TS_IP="$TS_IP" python3 - <<'PY'

13 import os, re

14 new_ip = os.environ["NEW_IP"]

15 ts_ip = os.environ.get("TS_IP", "").strip()

16

17 with open("/etc/pterodactyl/config.yml", "r", encoding="utf-8") as f:

18 txt = f.read()

19

20 m = re.search(r'(?m)^\s*port:\s*(\d+)', txt)

21 port = m.group(1) if m else "8443"

22

23 origins = [

24 "http://panel.evdev.my.id",

25 "https://panel.evdev.my.id",

26 f"- http://{new_ip}:8080",

27 "- http://evknz.local:8080",

28 ]

29 if ts_ip:

30 origins.append(f"- http://{ts_ip}:8080")

31 origins.append("- http://127.0.0.1:8080")

32

33 origins_block = "allowed_origins:\n" + "\n".join(origins) + "\n"

34 if re.search(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', txt):

35 txt = re.sub(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', origins_block, txt, count=1)

36 else:

37 txt += "\n" + origins_block

38

39 with open("/etc/pterodactyl/config.yml", "w", encoding="utf-8") as f:

40 f.write(txt)

41 print(port)

42 PY

43 )

44 ufw allow from 172.16.0.0/12 to any port "${WINGS_PORT}" proto tcp >/dev/null 2>&1 || true

45 ufw allow in on tailscale0 >/dev/null 2>&1 || true

46 systemctl restart wings

47 fi

=== EXECSTART WATCHDOG ===

# /etc/systemd/system/homelab-watchdog.service

ExecStart=/usr/bin/flock -n /var/lock/homelab-master.lock /usr/local/bin/homelab-watchdog.sh

# /etc/systemd/system/homelab-ip-watchdog.service

ExecStart=/usr/bin/flock -n -E 0 /var/lock/homelab-master.lock /usr/local/bin/homelab-sync-ip.sh

evankece325@evknz:~$

Bug-nya ada tepat di baris 24–25 /usr/local/bin/sync-ptero-node.sh: kedua entri panel.evdev.my.id tidak memiliki awalan list YAML -  (berbeda dengan baris 26–31).

Python
origins = [
    "http://panel.evdev.my.id",     # <- tidak ada "- "
    "https://panel.evdev.my.id",    # <- tidak ada "- " (pemicu error line 118)
    f"- http://{new_ip}:8080",
    "- http://evknz.local:8080",
]
Setiap kali rute LAN (enp2s0) dan Wi-Fi (wlp3s0) berubah, homelab-ip-watchdog.service menjalankan skrip itu dan menulis format YAML rusak ke /etc/pterodactyl/config.yml, lalu langsung memanggil systemctl restart wings (baris 46). Akibatnya Wings gagal di baris 118 ([https://panel.evdev.my.id](https://panel.evdev.my.id): could not find expected ':'), terkunci oleh StartLimitBurst=6, lalu memicu auto-rollback di homelab-watchdog.sh (yang mengembalikan config.yml sehat tetapi ikut me-restart container Minecraft, sementara Wings tetap terkunci sampai tadi di-reset manual).

Terapkan perbaikan permanen berikut di terminal evknz (evankece325@evknz:~$):

Perbaiki /usr/local/bin/sync-ptero-node.sh (dengan backup, validasi YAML, dan guard restart)
Versi di bawah menambahkan indentasi list YAML yang benar (  - '...'), memvalidasi isi YAML lewat yaml.safe_load() sebelum menulis secara atomik (tetap menjaga izin file 0600), menghapus variabel PANEL_CID yang tidak terpakai, serta hanya menjalankan reset-failed dan restart wings jika isi config.yml benar-benar berubah.

Bash
sudo cp -p /usr/local/bin/sync-ptero-node.sh /usr/local/bin/sync-ptero-node.sh.bak
sudo tee /usr/local/bin/sync-ptero-node.sh > /dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)
[[ -z "${NEW_IP:-}" ]] && exit 0
TS_IP=$(tailscale ip -4 2>/dev/null | head -n1 || true)

# FQDN Node dikelola via domain Cloudflare Tunnel (node.evdev.my.id)
if [[ -f /etc/pterodactyl/config.yml ]]; then
  RESULT=$(NEW_IP="$NEW_IP" TS_IP="$TS_IP" python3 - <<'PY'
import os, re, stat, tempfile, yaml

cfg_path = "/etc/pterodactyl/config.yml"
new_ip = os.environ["NEW_IP"]
ts_ip = os.environ.get("TS_IP", "").strip()

with open(cfg_path, "r", encoding="utf-8") as f:
    txt = f.read()

m = re.search(r'(?m)^\s*port:\s*(\d+)', txt)
port = m.group(1) if m else "8443"

origins = [
    "  - 'http://panel.evdev.my.id'",
    "  - 'https://panel.evdev.my.id'",
    f"  - 'http://{new_ip}:8080'",
    "  - 'http://evknz.local:8080'",
]
if ts_ip:
    origins.append(f"  - 'http://{ts_ip}:8080'")
origins.append("  - 'http://127.0.0.1:8080'")

origins_block = "allowed_origins:\n" + "\n".join(origins) + "\n"
if re.search(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', txt):
    new_txt = re.sub(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', origins_block, txt, count=1)
else:
    new_txt = txt.rstrip("\n") + "\n" + origins_block

# Batalkan penulisan jika struktur YAML tidak valid
yaml.safe_load(new_txt)

changed = "1" if new_txt != txt else "0"
if changed == "1":
    mode = stat.S_IMODE(os.stat(cfg_path).st_mode)
    fd, tmp_path = tempfile.mkstemp(prefix=".config.yml.", dir=os.path.dirname(cfg_path))
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            f.write(new_txt)
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, cfg_path)
    except Exception:
        if os.path.exists(tmp_path):
            os.unlink(tmp_path)
        raise

print(f"{port} {changed}")
PY
)
  read -r WINGS_PORT CONFIG_CHANGED <<< "$RESULT"
  ufw allow from 172.16.0.0/12 to any port "${WINGS_PORT}" proto tcp >/dev/null 2>&1 || true
  ufw allow in on tailscale0 >/dev/null 2>&1 || true
  if [[ "$CONFIG_CHANGED" == "1" ]]; then
    systemctl reset-failed wings >/dev/null 2>&1 || true
    systemctl restart wings
  fi
fi
EOF
sudo chmod +x /usr/local/bin/sync-ptero-node.sh
bash -n /usr/local/bin/sync-ptero-node.sh && echo "SCRIPT SYNTAX OK"
Verifikasi: Terminal mencetak SCRIPT SYNTAX OK tanpa pesan error.

Uji eksekusi sync-ptero-node.sh dan pastikan Wings tetap hidup
Jalankan skrip dua kali berturut-turut untuk menguji penulisan YAML valid dan memastikan eksekusi ulang saat IP sama tidak ikut me-restart Wings:

Bash
sudo /usr/local/bin/sync-ptero-node.sh
sleep 2
sudo nl -ba /etc/pterodactyl/config.yml | sed -n '115,126p'
sudo stat -c '%a %U:%G %n' /etc/pterodactyl/config.yml
sudo systemctl show wings -p ActiveState -p MainPID
sudo /usr/local/bin/sync-ptero-node.sh
sudo systemctl show wings -p ActiveState -p MainPID
Verifikasi: Semua baris di bawah allowed_origins: diawali   - 'http...', izin file tetap 600 root:root, ActiveState bernilai active, dan angka MainPID pada pengecekan pertama dan kedua sama persis.

Pastikan node.evdev.my.id normal dan Main Node berubah hijau

Bash
curl -i --max-time 5 -X OPTIONS https://node.evdev.my.id/api/system \
  -H "Origin: https://panel.evdev.my.id" \
  -H "Access-Control-Request-Method: GET"
Lalu buka [https://panel.evdev.my.id/admin/nodes](https://panel.evdev.my.id/admin/nodes) di browser dan tekan Ctrl+Shift+R.
Verifikasi: curl membalas status HTTP 200 atau 204 disertai header Access-Control-Allow-Origin: [https://panel.evdev.my.id](https://panel.evdev.my.id), dan ikon hati Main Node di panel berubah menjadi hijau (akses Console/Files Velocity ikut pulih).

Lanjutkan pengaturan Bedrock (Geyser-Velocity/config.yml)
Setelah Main Node kembali hijau, selesaikan perubahan yang tertunda agar Bedrock dapat terhubung lewat relay Azure: pastikan di bawah bedrock.signaling nilainya advertise-addresses: ["85.211.177.143"] dan stun-discovery: false, lalu Restart server Velocity dari Panel Pterodactyl dan uji masuk dari Minecraft Bedrock ke play.evdev.my.id port 19132 (setujui dialog trust on first use bila muncul).
Verifikasi: Log Console Velocity tidak lagi menampilkan baris StunObserver (IP 182.9.2.213), dan klien Bedrock mendeteksi serta berhasil masuk ke server.

(Catatan bersih-bersih opsional: baris systemctl try-restart playit >/dev/null 2>&1 || true di /usr/local/bin/homelab-sync-ip.sh aman dibiarkan atau dihapus karena layanan playit sudah nonaktif, dan bila nanti ingin memeriksa logika auto-rollback agar tidak ikut me-restart container Minecraft saat Wings sempat mati, kamu bisa cek isi /usr/local/bin/homelab-watchdog.sh.)

Kabari hasil keluaran langkah 2–3 apakah Main Node sudah hijau stabil, serta hasil uji koneksi Bedrock setelah Velocity di-restart.

cara extract ini gimana

Opsi Unarchive tidak muncul di menu ... milik ViaVersionStatus.zip (hanya tersedia Rename, Move, Permissions, Copy, Archive, Download, dan Delete) karena Pterodactyl/Wings tidak mengenali file itu sebagai arsip standar yang didukung—terlihat juga dari ikonnya yang berupa dokumen biasa, bukan ikon arsip. Kondisi ini biasanya terjadi karena proses upload file 1.32 GiB belum tuntas (1 minute ago), format aslinya bukan ZIP standar (misalnya .tar.gz, .rar, .7z, atau Zip64 hasil rename), atau cache tampilan browser belum diperbarui.   
image_fa9f9e.png

Karena kamu memiliki akses terminal ke server evknz, cara tercepat dan paling aman untuk mengekstrak file sebesar ini adalah lewat SSH (tidak melalui browser):

Cek ulang di panel terlebih dahulu (opsional, paling cepat).
Tekan Ctrl+R untuk memuat ulang halaman panel.evdev.my.id/server/9c4f24b6/files#/plugins, lalu klik kembali tombol ... pada ViaVersionStatus.zip.
Verifikasi: Jika Unarchive muncul, kamu bisa langsung klik opsi tersebut dari panel. Jika tetap tidak ada, lanjut ke langkah terminal di bawah.   
image_fa9f9e.png

Periksa format asli, sisa ruang disk, dan isi ViaVersionStatus.zip di terminal evknz.
Karena ukurannya mencapai 1.32 GiB (jauh lebih besar dari plugin biasa), cek dulu isinya sebelum diekstrak agar tidak menimpa file plugin aktif atau menumpuk backup penuh di dalam /plugins:   
image_fa9f9e.png

Bash
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
sudo ls -lh "$DIR/ViaVersionStatus.zip"
sudo df -h "$DIR"
sudo file "$DIR/ViaVersionStatus.zip"
sudo unzip -l "$DIR/ViaVersionStatus.zip" | head -n 40
(Jika muncul unzip: command not found, pasang dulu dengan sudo apt update && sudo apt install -y unzip.)
Verifikasi: Keluaran sudo file menampilkan Zip archive data dan unzip -l menampilkan daftar isi file tanpa error.

Jika sudo file menampilkan gzip compressed data atau POSIX tar archive, berarti file itu sebenarnya arsip .tar.gz/.tar (gunakan perintah tar di langkah 3).

Jika sudo file hanya menampilkan data atau unzip -l memunculkan error End-of-central-directory signature not found, berarti file rusak atau proses upload-nya terpotong—hapus lalu upload ulang (lebih stabil memakai SFTP ke port 2022).

Ekstrak ke subfolder sementara agar isi /plugins tetap rapi.

Bash
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
sudo mkdir -p "$DIR/_hasil_extract"
sudo unzip -q "$DIR/ViaVersionStatus.zip" -d "$DIR/_hasil_extract"
sudo chown -R --reference="$DIR" "$DIR/_hasil_extract"
sudo ls -la "$DIR/_hasil_extract"
(Jika hasil langkah 2 ternyata gzip compressed data, ganti baris unzip dengan sudo tar -xzf "$DIR/ViaVersionStatus.zip" -C "$DIR/_hasil_extract". Jika POSIX tar archive, gunakan sudo tar -xf .... Untuk arsip 7-Zip/RAR, ekstrak menggunakan 7z x atau unrar x ke folder _hasil_extract yang sama.)
Verifikasi: Perintah selesai tanpa error, ls -la memperlihatkan file/folder hasil ekstraksi di dalam _hasil_extract, dan pemilik (owner) folder tersebut sudah sama dengan pemilik folder plugins (sehingga bisa dibuka, dipindah, dan dihapus lewat Panel Pterodactyl).

Pindahkan hasil ekstraksi ke lokasi yang sesuai, lalu hapus file arsip.
Muat ulang halaman /plugins di Panel Pterodactyl, buka folder _hasil_extract, lalu pindahkan file/folder yang memang dibutuhkan ke lokasi tujuannya memakai menu Move (atau sudo mv dari terminal). Setelah seluruh isi yang dibutuhkan selesai dipindahkan, hapus ViaVersionStatus.zip dan folder kosong _hasil_extract supaya menghemat ruang disk.
Verifikasi: File yang dibutuhkan sudah muncul di lokasi tujuan pada Panel Pterodactyl dan ukuran 1.32 GiB dari arsip sementara sudah tidak memakan ruang disk.

Catatan tambahan dari tampilan folder /plugins kamu: terlihat ada beberapa plugin dengan versi ganda sekaligus, yaitu TAB v5.0.7.jar bersama TAB v6.2.1.jar, serta worldedit-bukkit-7.4.6.jar bersama worldedit-bukkit-7.4.7-beta-01.jar. Sebaiknya hapus salah satu versi lamanya agar tidak bentrok saat server TRPL Survival dinyalakan.   
image_fa9f9e.png

Kalau keluaran sudo file atau sudo unzip -l di langkah 2 memunculkan format lain atau error tertentu, tempelkan hasilnya ke sini supaya bisa langsung dikasih perintah ekstraksi yang pas.

evankece325@evknz:~$ DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"

sudo ls -lh "$DIR/ViaVersionStatus.zip"

sudo df -h "$DIR"

sudo file "$DIR/ViaVersionStatus.zip"

sudo unzip -l "$DIR/ViaVersionStatus.zip" | head -n 40

-rw-r--r-- 1 pterodactyl pterodactyl 1,4G Dec 18 15:57 /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/ViaVersionStatus.zip

Filesystem Size Used Avail Use% Mounted on

/dev/sda4 312G 31G 266G 11% /

/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/ViaVersionStatus.zip: data

Archive: /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/ViaVersionStatus.zip

Length Date Time Name

--------- ---------- ----- ----

0 2026-12-16 11:19 ViaVersionStatus/

1147 2026-07-25 12:50 ViaVersionStatus/config.yml

0 2026-12-16 11:19 Geyser-Spigot/

231096 2026-01-02 12:44 Geyser-Spigot/archive-2024-11-01T104347Z.tar.gz

0 2026-12-16 11:19 Geyser-Spigot/cache/

40 2026-07-19 17:38 Geyser-Spigot/cache/client_jar.hash

0 2026-12-16 11:19 Geyser-Spigot/cache/default_player_skins/

0 2026-12-16 11:19 Geyser-Spigot/cache/default_player_skins/slim/

958 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/alex.png

850 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/ari.png

959 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/efe.png

1093 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/kai.png

1072 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/makena.png

823 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/noor.png

838 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/steve.png

947 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/sunny.png

878 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/slim/zuri.png

0 2026-12-16 11:19 Geyser-Spigot/cache/default_player_skins/wide/

968 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/alex.png

859 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/ari.png

969 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/efe.png

1101 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/kai.png

1063 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/makena.png

832 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/noor.png

848 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/steve.png

951 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/sunny.png

890 2026-07-19 17:38 Geyser-Spigot/cache/default_player_skins/wide/zuri.png

86499 2026-07-24 10:01 Geyser-Spigot/cache/GeyserIntegratedPack.mcpack

13406 2026-07-19 17:37 Geyser-Spigot/config.yml

1541 2026-01-02 12:45 Geyser-Spigot/custom-skulls.yml

0 2026-12-16 11:19 Geyser-Spigot/locales/

27841 2026-07-19 17:38 Geyser-Spigot/locales/deprecated.json

519377 2026-07-19 17:38 Geyser-Spigot/locales/en_us.json

525763 2026-01-06 20:23 Geyser-Spigot/locales/id_id.json

0 2026-12-16 11:19 Geyser-Spigot/packs/

10918843 2026-01-02 12:45 Geyser-Spigot/packs/elitemobs_resource_pack_bedrock.zip

0 2026-12-16 11:19 SayanVanish/

evankece325@evknz:~$

Menu Unarchive tidak muncul di Pterodactyl karena pemeriksaan tipe file (sudo file) mendeteksi arsip ini sebagai data, bukan Zip archive data—biasanya akibat header awal file tidak standar sehingga panel mengabaikannya. Meski begitu, unzip -l berhasil membaca daftar isinya dengan normal (karena unzip membaca indeks di bagian akhir file), dan sisa ruang disk 266G (terpakai 11%) sangat aman untuk mengekstrak file 1,4G ini.

Hal penting sebelum mengekstrak: isi arsip ini ternyata bukan hanya ViaVersionStatus, melainkan beberapa folder data plugin sekaligus—termasuk ViaVersionStatus/, Geyser-Spigot/ (bertanggal Januari–Juli 2026 lengkap dengan archive-2024-11-01T104347Z.tar.gz dan elitemobs_resource_pack_bedrock.zip), serta SayanVanish/. Jadi jangan ekstrak langsung ke folder plugins/ agar konfigurasi server TRPL Survival yang aktif tidak tertimpa.

Jalankan empat langkah berikut di terminal evknz (evankece325@evknz:~$):

Lihat semua folder tingkat atas dan file terbesar di dalam arsip
Ini memastikan plugin apa saja yang ikut tersimpan dan file mana yang membuat ukurannya mencapai 1,4G.

Bash
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
echo "=== FOLDER UTAMA ==="
sudo unzip -l "$DIR/ViaVersionStatus.zip" | awk 'NR>3 && NF>=4 && $4 ~ /^[^\/]+\/$/ {print $4}'
echo "=== 15 FILE TERBESAR (BYTE) ==="
sudo unzip -l "$DIR/ViaVersionStatus.zip" | awk 'NR>3 && NF>=4 && $1 ~ /^[0-9]+$/ {sz=$1; $1=$2=$3=""; sub(/^[ \t]+/,""); print sz, $0}' | sort -rn | head -n 15
Verifikasi: Terminal menampilkan seluruh daftar folder plugin di dalam arsip beserta 15 file berukuran paling besar.

Ekstrak ke subfolder sementara _hasil_extract

Bash
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
sudo mkdir -p "$DIR/_hasil_extract"
sudo unzip -q "$DIR/ViaVersionStatus.zip" -d "$DIR/_hasil_extract"
sudo chown -R pterodactyl:pterodactyl "$DIR/_hasil_extract"
sudo du -h --max-depth=1 "$DIR/_hasil_extract" | sort -hr | head -n 20
Proses ekstraksi 1,4 GB di HDD biasanya memakan waktu beberapa puluh detik hingga sekitar 1–2 menit—tunggu sampai prompt terminal kembali. Jika muncul error seperti bad zipfile offset atau metode kompresi tidak didukung saat unzip, ekstrak menggunakan 7z (sudo apt install -y p7zip-full && sudo 7z x "$DIR/ViaVersionStatus.zip" -o"$DIR/_hasil_extract").
Verifikasi: Perintah selesai tanpa error, du menampilkan ukuran tiap folder di dalam _hasil_extract, dan pemiliknya sudah pterodactyl:pterodactyl sehingga bisa diakses dari Panel Pterodactyl.

Pindahkan hanya folder yang memang dibutuhkan ke plugins/

Muat ulang halaman /plugins di Panel Pterodactyl (Ctrl+R), buka folder _hasil_extract, lalu pindahkan folder plugin yang memang kamu perlukan (misalnya ViaVersionStatus/) menggunakan menu Move (cek dulu apakah folder bernama sama sudah ada di /plugins/ agar tidak menimpa konfigurasi aktif).

Lewati folder Geyser-Spigot/ karena Geyser milikmu sekarang berjalan di proxy Velocity (Geyser-Velocity pada server f32b74ed), bukan di backend Paper (TRPL Survival). Jika kamu masih memakai elitemobs_resource_pack_bedrock.zip, salin file .zip itu saja ke folder packs/ milik Geyser-Velocity.

Verifikasi: Folder yang dipindahkan sudah tampil langsung di /plugins/ pada Panel Pterodactyl dan isinya bisa dibuka serta diedit.

Hapus arsip dan folder sementara setelah selesai
Pastikan semua folder yang dibutuhkan sudah dipindahkan terlebih dahulu, karena perintah ini menghapus file secara permanen:

Bash
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
sudo rm -rf "$DIR/ViaVersionStatus.zip" "$DIR/_hasil_extract"
Verifikasi: Setelah halaman /plugins di Panel Pterodactyl dimuat ulang, ViaVersionStatus.zip dan _hasil_extract sudah hilang sehingga tidak lagi memakan ruang 1,4G di server.

Kalau saat menjalankan langkah 2 muncul pesan error dari unzip, atau kamu ragu folder mana saja dari hasil langkah 1 yang perlu dipindahkan vs dibuang, tempelkan keluarannya ke sini.

evankece325@evknz:~$ DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"

echo "=== FOLDER UTAMA ==="

sudo unzip -l "$DIR/ViaVersionStatus.zip" | awk 'NR>3 && NF>=4 && $4 ~ /^[^\/]+\/$/ {print $4}'

echo "=== 15 FILE TERBESAR (BYTE) ==="

sudo unzip -l "$DIR/ViaVersionStatus.zip" | awk 'NR>3 && NF>=4 && $1 ~ /^[0-9]+$/ {sz=$1; $1=$2=$3=""; sub(/^[ \t]+/,""); print sz, $0}' | sort -rn | head -n 15

=== FOLDER UTAMA ===

ViaVersionStatus/

Geyser-Spigot/

SayanVanish/

BroadcastPlusPlus/

AuroraCollections/

AuroraLevels/

BetterRTP/

Chunky/

DeathChest/

FastAsyncWorldEdit/

Multiverse-Inventories/

SimpleVoice-Geyser/

SyntaxPhoenixStats/

WorldGuard/

GeyserUpdater/

InventoryRollbackPlus/

Minepacks/

Citizens/

RewardsLite/

AuroraQuests/

bStats/

GeyserExtras/

Geyser-Recipe-Fix/

InvSeePlusPlus/

Multiverse-Core/

ProtocolLib/

Strings/

TerraformGenerator/

EliteMobs/

RandomChallenge/

AdvancedRedeem/

AxAPI/

cAFKZone/

DecentHolograms/

Terra/

ViaBackwards/

InteractiveChatDiscordSrvAddon/

AutoFishing/

BedrockGUI-Paper/

GSit/

MiniMOTD/

NBTAPI/

PlaceholderAPI/

RedProtect/

Shopkeepers/

Vault/

voicechat/

Veinminer/

floodgate/

ToolStats/

AuroraQuestss/

PluginPortal/

SCore/

UltimateShop/

WorldEdit/

ImageFrame/

LuckPerms/

Multiverse-NetherPortals/

ShopkeepersAddon/

TAB/

Sleeper/

ajLeaderboards/

ControlPlayer/

SimpleScore/

CoreProtect/

Orebfuscator/

BedrockGUI/

CommandWhitelist/

faststats/

LibsDisguises/

MobsToEggs/

PatPatPlugin/

SinglePlayerSleep/

SkinsRestorer/

ViaVersion/

VoiceBridgeHelper/

Vouchers/

Aurora/

BetterTeams/

CalcMod/

ConditionalEvents/

EconomyShopGUI/

Essentials/

FeatherMorph/

HoloMobHealth/

HoloMobHealth-PacketEvents/

InteractionVisualizer/

InteractiveChat/

Multiverse-Portals/

spark/

stickynote/

UltimateAutoRestart/

voicechat-discord/

AxGraves/

ExecutableItems/

SmoothTimber/

AuraSkills/

DeluxeMenus/

DiscordSRV/

EvenMoreFish/

LagFixer/

LPC/

Plan/

ResourcePackManager/

UberEnchant/

.paper-remapped/

=== 15 FILE TERBESAR (BYTE) ===

2606952448 CoreProtect/database.db

29231637 ResourcePackManager/output/ResourcePackManager_RSP.zip

28967395 .paper-remapped/remap-classpath/26497746D7FC93D28184C7DF5796F122443753FA3AC920FD4F2E0984547A8821.jar

23657481 stickynote/org/sayandev/stickynote-core/1.10.5.22/stickynote-core-1.10.5.22.jar-relocated-642790536.jar

23376043 InteractiveChatDiscordSrvAddon/libs/fastutil-8.5.9.jar

23223615 InteractiveChatDiscordSrvAddon/libs/fastutil-8.5.9-remapped.jar

23145343 stickynote/org/sayandev/stickynote-core/1.10.5.22/stickynote-core-1.10.5.22.jar

18459078 ResourcePackManager/mixer/EliteMobs_resource_pack.zip

18459078 EliteMobs/exports/elitemobs_resource_pack.zip

14614109 InteractiveChatDiscordSrvAddon/libs/icu4j-71.1-remapped.jar

13963762 InteractiveChatDiscordSrvAddon/libs/icu4j-71.1.jar

13030925 Plan/libraries/org.xerial-sqlite-jdbc-3.42.0.1.jar

11690003 .paper-remapped/floodgate-spigot.jar

10985472 EliteMobs/world_blueprints/em_id_the_city/em_id_the_city/region/r.-1.0.mca

10918843 ResourcePackManager/mixer/elitemobs_resource_pack_bedrock.zip

evankece325@evknz:~$

Isi ViaVersionStatus.zip ternyata bukan satu plugin saja, melainkan cadangan penuh sekitar 100 folder data dari direktori plugins/ lama (namanya kebetulan ikut folder pertama). File terbesar di dalamnya adalah CoreProtect/database.db sebesar 2,61 GB (2,43 GiB) saat diekstrak—itu sebabnya ukuran .zip mencapai 1,4 GB. Dengan sisa disk 266G, ruang penyimpanan di evknz masih sangat lega.

Ikuti empat langkah ini di terminal evknz (evankece325@evknz:~$) agar proses ekstraksi aman dan tidak menimpa data aktif server TRPL Survival:

Ekstrak ke folder sementara _hasil_extract (lewati cache .paper-remapped/).

Bash
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
sudo mkdir -p "$DIR/_hasil_extract"
sudo unzip -q "$DIR/ViaVersionStatus.zip" -x ".paper-remapped/*" -d "$DIR/_hasil_extract"
sudo chown -R pterodactyl:pterodactyl "$DIR/_hasil_extract"
sudo du -sh "$DIR/_hasil_extract"
sudo ls -1 "$DIR/_hasil_extract" | wc -l
(Jika kamu tidak butuh riwayat log blok lama CoreProtect, tambahkan "CoreProtect/database.db" tepat setelah ".paper-remapped/*" pada baris unzip supaya ekstraksi jauh lebih cepat dan hemat ~2,43 GiB.)
Verifikasi: Tidak ada pesan error saat unzip, du -sh menampilkan ukuran hasil ekstraksi (sekitar 3 GiB lebih jika database.db ikut diekstrak), dan ls -1 | wc -l menampilkan jumlah folder plugin hasil ekstrak.

Pilah folder sebelum dipindahkan — jangan langsung salin semua ke /plugins/.
Gunakan panduan ini untuk menentukan mana yang dibuang, dicek dulu, atau aman dipakai:

Kategori	Folder di _hasil_extract	Tindakan
Lewati / jangan dipindah	.paper-remapped/, bStats/, faststats/, SyntaxPhoenixStats/, spark/, stickynote/	Cache, statistik, dan library sementara; akan dibuat ulang otomatis oleh Paper/plugin.
Lewati (khusus proxy)	Geyser-Spigot/, GeyserExtras/, GeyserUpdater/, Geyser-Recipe-Fix/, SimpleVoice-Geyser/	Geyser sekarang berjalan di server Velocity (f32b74ed), bukan di TRPL Survival. Jika butuh elitemobs_resource_pack_bedrock.zip dari ResourcePackManager/mixer/ atau Geyser-Spigot/packs/, salin file .zip itu saja ke packs/ milik Geyser-Velocity.
Cek dulu (rawan bentrok)	floodgate/	Jangan timpa key.pem baru yang sudah dipasangkan dengan Velocity/Floodgate; samakan dulu isinya jika backend Paper ikut memasang Floodgate.
Cek dulu (ukuran / duplikat)	CoreProtect/, AuroraQuests/ & AuroraQuestss/, WorldEdit/ & FastAsyncWorldEdit/	CoreProtect/database.db berukuran 2,43 GiB (ambil hanya jika butuh rollback lama). Ada folder duplikat/typo AuroraQuestss/, serta pastikan tidak mencampur folder config FastAsyncWorldEdit dengan plugin WorldEdit biasa.
Aman dipindah sesuai kebutuhan	Data plugin aktif seperti ViaVersionStatus/, ViaVersion/, ViaBackwards/, Essentials/, LuckPerms/, Multiverse-Core/, WorldGuard/, TAB/, DecentHolograms/, ajLeaderboards/, EconomyShopGUI/, Shopkeepers/, Citizens/, EliteMobs/, SkinsRestorer/, voicechat/, dll.	Pindahkan hanya folder untuk plugin yang benar-benar terpasang di TRPL Survival.
Verifikasi: Kamu sudah memisahkan folder mana yang memang akan dipindah dan mana yang dibiarkan di dalam _hasil_extract.

Hentikan TRPL Survival, cek nama folder yang bertabrakan, lalu pindahkan.
Klik Stop pada server TRPL Survival di Panel Pterodactyl terlebih dahulu agar tidak ada file database (SQLite) atau konfigurasi YAML yang rusak saat ditimpa. Setelah server benar-benar Offline, cek folder mana saja yang namanya sudah ada di /plugins/:

Bash
sudo bash -c '
DIR="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins"
comm -12 \
  <(find "$DIR" -mindepth 1 -maxdepth 1 -type d ! -name "_hasil_extract" -printf "%f\n" | sort) \
  <(find "$DIR/_hasil_extract" -mindepth 1 -maxdepth 1 -type d -printf "%f\n" | sort)
'
Muat ulang /plugins di Panel Pterodactyl (Ctrl+R), buka _hasil_extract, lalu pindahkan folder yang dipilih memakai menu Move (untuk folder yang namanya sudah muncul di daftar tabrakan di atas, cadangkan atau rename dulu folder lamanya jika masih ingin disimpan). Kamu juga bisa langsung memindahkannya lewat sudo mv di terminal.
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 91 dari 151
FILE-INI          : part_091_dari_151.md
KATA-GLOBAL       : #372,357 s.d. #376,945 dari 650,101 kata
SHA256-ISI        : deeb50dee695
ID-KELUAR         : [BATAS-091]  --> cocokkan dengan ID-MASUK di awal part_092_dari_151.md
BERLANJUT-KE      : part_092_dari_151.md (dimulai di kata global #376,946)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... lamanya jika masih ingin disimpan). Kamu juga bisa langsung memindahkannya lewat sudo mv di terminal."
AWAL-BAGIAN-BARU  : "Verifikasi: Semua folder plugin yang kamu pilih sudah berada langsung di /plugins/ (sejajar dengan file ..."
=============================================================== -->
